---
title: Soluzioni integrali
source: content/N9-partial-differential-equations/10-conservation-laws/02-pcs-integral.md
source_hash: "bb7c9bf7"
translator: agent
reviewed_by: ""
---

Come nella @sec:pfo-generalized, moltiplichiamo l'equazione per una funzione $\psi \in C^1(\mathbb{R} \times [0, \infty))$ a supporto compatto, i cui valori per $t = 0$ possono essere diversi da $0$. Se $u$ è una soluzione di classe $C^1$ su $\mathbb{R} \times [0, \infty)$, l'integrazione per parti sposta tutte le derivate su $\psi$. L'equazione che resta ha senso per funzioni limitate.

::: definition def:pcs-integral-solution (Soluzione integrale)
Sia $f \in C^1(\mathbb{R})$ e sia $g$ limitata e misurabile su $\mathbb{R}$. Una funzione limitata e misurabile $u$ su $\mathbb{R} \times (0, \infty)$ è una **soluzione integrale** dell'@eq:pcs-law se
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt + \int_{-\infty}^\infty g(x)\psi(x, 0) \, dx = 0 $$ {#eq:pcs-integral}
per ogni funzione $\psi$ di classe $C^1$ su $\mathbb{R} \times [0, \infty)$ a supporto compatto.
:::

::: lean def:pcs-integral-solution
:::

Molti testi dicono *soluzione debole*. La definizione ignora le modifiche di $u$ su un insieme di misura $0$. Una soluzione integrale di classe $C^1$ su un aperto risolve lì l'equazione: per funzioni test $\psi$ su questo aperto l'@eq:pcs-integral dà $\iint (u_t + f(u)_x)\psi = 0$, quindi la funzione continua $u_t + f(u)_x$ è $0$.

In pratica verifichiamo l'equazione per $t > 0$ e il dato separatamente. Per una funzione $w(t)$ scriviamo $w(t) \to c$ per $t \to 0$ *per quasi ogni $t$* se esiste un insieme $N \subset (0, \infty)$ di misura $0$ tale che $w(t) \to c$ per $t \to 0$ con $t \notin N$.

::: lemma lem:pcs-start (I dati) {lean="none: needs a cutoff in time with integrals of the data over bounded intervals, a computation not done here"}
Sia $u$ limitata e misurabile, sia $\iint (u\psi_t + f(u)\psi_x) \, dx \, dt = 0$ per ogni funzione test $\psi$ su $\mathbb{R} \times (0, \infty)$, e sia
$$ \int_{-R}^R |u(x, t) - g(x)| \, dx \to 0 \quad \text{per } t \to 0 \text{ per quasi ogni } t , \text{ per ogni } R > 0 . $$ {#eq:pcs-data}
Allora $u$ è una soluzione integrale dell'@eq:pcs-law.
:::

::: proof
Sia $\psi$ come nella definizione e sia $\chi_\delta \in C^1(\mathbb{R})$ una funzione non decrescente che vale $0$ per $t \le \delta$ e $1$ per $t \ge 2\delta$. Allora $\psi\chi_\delta$ è una funzione test, quindi
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \chi_\delta \, dx \, dt + \int_\delta^{2\delta} \chi_\delta'(t) \Big( \int u\psi \, dx \Big) dt = 0 . $$
Per $\delta \to 0$, il primo termine tende all'integrale senza $\chi_\delta$, per la convergenza dominata. Per l'@eq:pcs-data l'integrale interno del secondo termine tende a $\int g(x)\psi(x, 0) \, dx$ per $t \to 0$ per quasi ogni $t$. Poiché $\chi_\delta' \ge 0$ e $\int \chi_\delta' = 1$, il secondo termine è una media di questi valori su $[\delta, 2\delta]$ e ha lo stesso limite.
:::

## La velocità di un salto

Ora supponi che $u$ salti lungo una curva $x = \sigma(t)$, dove $\sigma$ è di classe $C^1$ su un intervallo aperto $I$. Sia $D \subset \mathbb{R} \times I$ un aperto che contiene un pezzo della curva, e siano $D_-$ e $D_+$ le parti di $D$ con $x < \sigma(t)$ e $x > \sigma(t)$. Diciamo che $u$ ha un salto lungo la curva in $D$ se

- $u$ è limitata, ed è di classe $C^1$ con $u_t + f(u)_x = 0$ in $D_-$ e in $D_+$;
- i limiti $u_-(t)$ e $u_+(t)$ di $u(x, t)$ per $x \to \sigma(t)$ da sinistra e da destra esistono in ogni punto della curva in $D$, e sono continui in $t$.

Il salto può essere $0$: ammettiamo $u_- = u_+$. Per una quantità $q$ scriviamo $[q] = q_+ - q_-$ per il valore a destra meno il valore a sinistra. Per esempio $[f(u)] = f(u_+) - f(u_-)$. La @fig:pcs-jump mostra la situazione.

::: figure fig:pcs-jump {fig=n9-pcs-jump width=0.6}
Una curva $x = \sigma(t)$ nel piano $(x, t)$, con i limiti $u_-$ a sinistra e $u_+$ a destra. Il vettore $(1, -\sigma'(t))$ è normale alla curva. Il disco è il supporto di una funzione test.
:::

::: theorem thm:pcs-rankine-hugoniot (La velocità di un salto) {lean="none: needs the divergence theorem on the two sides of a C1 curve in the plane, which Mathlib does not have"}
Sia $f \in C^1(\mathbb{R})$ e supponi che $u$ abbia un salto lungo la curva $x = \sigma(t)$ in $D$. Allora
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt = \int_I \big( \sigma'(t) \, [u] - [f(u)] \big) \, \psi(\sigma(t), t) \, dt $$ {#eq:pcs-jump-integral}
per ogni funzione test $\psi$ su $D$. Quindi il primo membro è $0$ per tutte queste $\psi$ se e solo se
$$ \sigma'(t) \, [u] = [f(u)] $$ {#eq:pcs-rankine-hugoniot}
in ogni punto della curva in $D$.
:::

::: proof
Il piano: integra prima su $x < \sigma(t) - \varepsilon$, poi fai tendere $\varepsilon \to 0$, e fai lo stesso a destra.

Sia $\psi$ una funzione test su $D$ e poni $u\psi = 0$ fuori da $D$. Su $D_-$ l'equazione dà $u\psi_t + f(u)\psi_x = (u\psi)_t + (f(u)\psi)_x$.

Per $\varepsilon > 0$ e $t \in I$ sia $m(t) = \int_{-\infty}^{\sigma(t) - \varepsilon} u\psi \, dx$. La funzione $u\psi$ è di classe $C^1$ per $x < \sigma(t)$ ed è $0$ per $|x|$ grande. Quindi $m$ è derivabile ed è $0$ vicino agli estremi di $I$. La derivata è
$$ m'(t) = \int_{-\infty}^{\sigma(t) - \varepsilon} (u\psi)_t \, dx + \sigma'(t) \, (u\psi)(\sigma(t) - \varepsilon, t) . $$
L'integrale di $(f(u)\psi)_x$ sulla stessa semiretta è $(f(u)\psi)(\sigma(t) - \varepsilon, t)$. Somma i due termini e integra rispetto a $t$. Poiché $\int_I m' \, dt = 0$,
$$ \int_I \int_{-\infty}^{\sigma(t) - \varepsilon} \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt = \int_I \big( f(u) - \sigma'(t)u \big) \, \psi \, \Big|_{x = \sigma(t) - \varepsilon} \, dt . $$
Ora fai tendere $\varepsilon \to 0$. Tutte le funzioni integrande sono limitate, e sono $0$ fuori da un compatto fissato. Quindi la convergenza dominata dà l'integrale su $x < \sigma(t)$ nel primo membro e l'integrale di $(f(u_-) - \sigma'u_-)$ moltiplicato per $\psi(\sigma(t), t)$ nel secondo membro.

Sulla semiretta $x > \sigma(t)$ i termini di bordo hanno segni opposti, quindi questa parte dà $-(f(u_+) - \sigma'u_+)$. La somma è l'@eq:pcs-jump-integral. Se la parentesi nell'@eq:pcs-jump-integral è $0$, lo è anche il primo membro. Se la parentesi non è $0$ in un punto della curva, ha un segno fisso vicino a quel punto, perché è continua. Per una funzione test $\psi \ge 0$ con supporto piccolo intorno al punto, e con $\psi > 0$ nel punto, l'integrale non è $0$.
:::

L'@eq:pcs-rankine-hugoniot è la **condizione di Rankine-Hugoniot**. Per $[u] \ne 0$ dice che la velocità $s = \sigma'$ di un salto è
$$ s = \frac{f(u_+) - f(u_-)}{u_+ - u_-} , $$ {#eq:pcs-speed}
cioè la pendenza della corda del grafico di $f$ tra $u_-$ e $u_+$. Per il teorema di Lagrange è la velocità $f'(w)$ in un valore $w$ compreso tra $u_-$ e $u_+$.

::: example ex:pcs-speeds (Due flussi)
1. Per l'equazione di Burgers $s = \frac{u_+^2 - u_-^2}{2(u_+ - u_-)} = \frac12 (u_- + u_+)$, la media dei due valori. Il dato $1$ per $x < 0$ e $0$ per $x > 0$ ha la soluzione integrale $u = 1$ per $x < \frac t2$ e $u = 0$ per $x > \frac t2$. Il dato vale nel senso dell'@eq:pcs-data, poiché $\int |u(x, t) - g| \, dx = \frac t2$.
2. Per il flusso del traffico $s = 1 - u_- - u_+$. Con $u_- = \alpha$ e $u_+ = 1$ questo dà $-\alpha$, la velocità della coda nella @sec:pcs-opening.
:::

Se $[u] = 0$, la condizione vale per ogni curva. Quindi una funzione continua che risolve l'equazione su entrambi i lati di una curva soddisfa l'equazione integrale, anche se le sue derivate saltano.

Più avanti, più curve si incontreranno in un punto $p$. Un singolo punto non crea problemi. Sia $u$ limitata e supponi che l'equazione integrale valga per tutte le funzioni test il cui supporto evita $p$. Sia $\omega_r$ una funzione di classe $C^1$ che vale $0$ sul disco di raggio $r$ intorno a $p$ e $1$ fuori dal disco di raggio $2r$, con $0 \le \omega_r \le 1$ e $|\nabla \omega_r| \le \frac2r$. Usiamo $\psi\omega_r$. I termini con $\nabla \omega_r$ sono al più una costante moltiplicata per $\frac1r$ su un insieme di area al più $4\pi r^2$, quindi tendono a $0$ per $r \to 0$. Segue l'equazione integrale per $\psi$. Lo stesso ragionamento funziona per le disuguaglianze della @sec:pcs-entropy.

::: pitfall pit:pcs-multiply (La stessa equazione liscia, un'altra legge)
Moltiplica l'equazione di Burgers per $u$. Per $u$ liscia il risultato $(\frac12 u^2)_t + (\frac13 u^3)_x = 0$ è equivalente dove $u \ne 0$. Per i salti è un'altra legge, con un'altra velocità (@exr:pcs-other-law). La quantità conservata decide quale legge è quella giusta.
:::

::: check chk:pcs-integral
1. Calcola la velocità di un salto da $u_- = 2$ a $u_+ = -1$ per i flussi $\frac12 u^2$ e $u^3$.
2. Sia $f(u) = bu$. Quali velocità sono possibili? Confronta con l'@ex:pfo-jump.
3. È $u = 0$ per $x < \frac t2$ e $u = 1$ per $x > \frac t2$ una soluzione integrale dell'equazione di Burgers?
:::
