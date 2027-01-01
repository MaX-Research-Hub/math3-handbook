---
title: Migliore approssimazione in uno spazio normato
source: content/C1-numerical-analysis/04-best-approximation/01-bap-normed.md
source_hash: "c53a3e50"
translator: agent
reviewed_by: ""
---

Quale retta è più vicina a $e^{x}$ su $[-1, 1]$? La domanda non ha risposta finché non diciamo come misurare la distanza tra due funzioni. La @fig:bap-norms mostra gli errori di tre rette, ciascuna la migliore per una norma diversa.

::: figure fig:bap-norms {fig=c1-bap-norms width=0.9}
Gli errori $e^{x} - p(x)$ su $[-1, 1]$ di tre rette $p$. La prima è la retta migliore nella norma del massimo, $1.2643 + 1.1752 x$ (linea tratteggiata in colore, indicata con $\infty$). Le altre due sono la retta migliore nella norma 2, $\sinh 1 + (3/e) x$ (indicata con 2), e la retta migliore nella norma 1, $1.1276 + 1.0422 x$ (linea tratteggiata, indicata con 1). Gli errori massimi sono $0.2788$, $0.4394$ e $0.5485$. I punti contrassegnano i tre punti in cui il primo errore raggiunge $\pm 0.2788$.
:::

La retta nella norma del massimo ha l'errore massimo più piccolo. La retta dei minimi quadrati ha l'integrale dell'errore quadratico più piccolo, e la terza retta ha l'integrale di $\lvert e^{x} - p \rvert$ più piccolo, $0.2660$ contro $0.2766$ della retta dei minimi quadrati. Ciascuna retta vince nella propria norma e perde nelle altre.

## Tre norme su C[a, b]

Sullo spazio $C[a, b]$ delle funzioni reali continue usiamo tre norme:
$$ \lVert f \rVert_1 = \int_a^b \lvert f(x) \rvert \, dx , \qquad \lVert f \rVert_2 = \Bigl( \int_a^b f(x)^2 \, dx \Bigr)^{1/2} , \qquad \lVert f \rVert_\infty = \max_{a \le x \le b} \lvert f(x) \rvert . $$ {#eq:bap-norms}
Ciascuna soddisfa gli assiomi di una [[norm]] (@def:rn-norm); per la norma 2 la disuguaglianza triangolare è la disuguaglianza di Cauchy-Schwarz del prodotto interno $\langle f, g \rangle = \int_a^b f g \, dx$. La norma del massimo è la [[uniform-norm|norma uniforme]] di N1. La disuguaglianza di Cauchy-Schwarz e la stima $\lvert f \rvert \le \lVert f \rVert_\infty$ danno
$$ \lVert f \rVert_1 \le \sqrt{b - a} \, \lVert f \rVert_2 \le (b - a) \lVert f \rVert_\infty . $$
Nel verso opposto non c'è nessuna disuguaglianza di questo tipo. Un caso contrario: la funzione a tenda di altezza 1 su un intervallo di lunghezza $\varepsilon$ ha $\lVert f \rVert_\infty = 1$ e $\lVert f \rVert_1 = \varepsilon/2$. Quindi sullo spazio di dimensione infinita $C[a, b]$ le tre norme non sono equivalenti, a differenza del @thm:norms-equivalent su $\mathbb{R}^{m}$. Un piccolo errore nella norma 2 può consentire un errore grande in alcuni punti.

## La migliore approssimazione

::: definition def:bap-best (Migliore approssimazione)
Sia $V$ uno spazio normato, sia $W$ un sottospazio lineare di $V$ e sia $f \in V$. La distanza da $f$ a $W$ è $\operatorname{dist}(f, W) = \inf_{w \in W} \lVert f - w \rVert$. Un elemento $w^* \in W$ con $\lVert f - w^* \rVert = \operatorname{dist}(f, W)$ è una **migliore approssimazione** di $f$ **da un sottospazio** $W$. Per $V = C[a, b]$ con la norma del massimo e $W = \mathcal{P}_n$ scriviamo
$$ E_n(f) = \min_{p \in \mathcal{P}_n} \lVert f - p \rVert_\infty . $$
:::

::: lean def:bap-best
:::

Poiché $\mathcal{P}_n \subseteq \mathcal{P}_{n + 1}$, i numeri $E_n(f)$ decrescono al crescere di $n$. Per il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation) tendono a $0$ per ogni $f$ continua. Il teorema non dice niente sulla velocità; la @sec:bap-series lo mette in relazione con la regolarità di $f$. Il fatto che il minimo nella definizione di $E_n(f)$ sia raggiunto è l'enunciato del teorema successivo.

::: theorem thm:bap-existence (Esistenza di una migliore approssimazione)
Sia $W$ un sottospazio di dimensione finita di uno spazio normato $V$. Allora ogni $f \in V$ ha una migliore approssimazione da $W$.
:::

::: proof
Sia $\varphi_1, \dots, \varphi_m$ una base di $W$ e poni $\nu(c) = \lVert c_1 \varphi_1 + \dots + c_m \varphi_m \rVert$ per $c \in \mathbb{R}^{m}$. Poiché le $\varphi_i$ sono indipendenti, $\nu$ è una norma su $\mathbb{R}^{m}$, quindi è equivalente alla norma euclidea (@thm:norms-equivalent). La funzione $g(c) = \lVert f - \sum c_i \varphi_i \rVert$ soddisfa $\lvert g(c) - g(d) \rvert \le \nu(c - d)$, quindi è continua. L'insieme $K = \{ c : \nu(c) \le 2 \lVert f \rVert \}$ è chiuso e limitato per l'equivalenza delle norme, quindi è compatto (@thm:heine-borel). Allora $g$ ha minimo su $K$ in un punto $c^*$. Per $c \notin K$,
$$ g(c) \ge \nu(c) - \lVert f \rVert > \lVert f \rVert = g(0) \ge g(c^*) , $$
poiché $0 \in K$. Quindi $c^*$ dà il valore minimo su tutto $\mathbb{R}^{m}$.
:::

::: lean thm:bap-existence
:::

La dimostrazione usa la finitezza della dimensione in un punto: gli insiemi chiusi e limitati sono compatti. Senza questa ipotesi il teorema non vale; esistono sottospazi chiusi di dimensione infinita nei quali nessun punto è il più vicino a una data $f$.

## Unicità

In uno spazio con prodotto interno la risposta è unica ed è la proiezione ortogonale.

::: proposition prop:bap-unique-2-norm (Unicità nella norma 2)
Sia $V$ uno spazio con prodotto interno e $W$ un sottospazio di dimensione finita. Allora ogni $f \in V$ ha esattamente una migliore approssimazione $w^*$ da $W$. È la [[orthogonal-projection|proiezione ortogonale]] di $f$ su $W$, quindi $\langle f - w^*, w \rangle = 0$ per ogni $w \in W$.
:::

::: proof
Siano $w_1$ e $w_2$ due migliori approssimazioni, con $\lVert f - w_1 \rVert = \lVert f - w_2 \rVert = d$. La legge del parallelogramma per $u = f - w_1$ e $v = f - w_2$ dà
$$ \Bigl\lVert f - \frac{w_1 + w_2}{2} \Bigr\rVert^2 = \frac{2 \lVert u \rVert^2 + 2 \lVert v \rVert^2 - \lVert u - v \rVert^2}{4} = d^2 - \frac{\lVert w_1 - w_2 \rVert^2}{4} . $$
Poiché $(w_1 + w_2)/2 \in W$, il primo membro vale almeno $d^2$, quindi $w_1 = w_2$. Per Gram-Schmidt $W$ ha una base ortonormale, quindi la proiezione esiste e per il @thm:best-approximation è più vicina a $f$ di ogni altro punto di $W$.
:::

::: lean prop:bap-unique-2-norm
:::

Per la retta della @fig:bap-norms, le condizioni $\langle e^{x} - a - bx, 1 \rangle = 0$ e $\langle e^{x} - a - bx, x \rangle = 0$ su $[-1, 1]$ danno $2a = e - e^{-1}$ e $\frac{2}{3} b = 2 e^{-1}$, quindi $a = \sinh 1 = 1.1752$ e $b = 3/e = 1.1036$.

Nella norma 1 e nella norma del massimo l'unicità può fallire. Prendi $f = 1$ su $[-1, 1]$ e $W = \operatorname{span}\{x\}$. Per $\lvert c \rvert \le 1$ la funzione $1 - cx$ è non negativa, quindi
$$ \lVert 1 - cx \rVert_1 = \int_{-1}^{1} (1 - cx) \, dx = 2 , $$
mentre per $\lvert c \rvert > 1$ l'integrale di $\lvert 1 - cx \rvert$ è maggiore di quello di $1 - cx$, quindi maggiore di 2. Ogni $cx$ con $\lvert c \rvert \le 1$ è una migliore approssimazione. Un esercizio fornisce un esempio analogo per la norma del massimo con la stessa $W$.

Il problema è che $x$ si annulla all'interno dell'intervallo. Un sottospazio $W \subseteq C[a, b]$ di dimensione $m$ soddisfa la condizione di Haar se ogni $w \in W$ non nulla ha al più $m - 1$ zeri in $[a, b]$. Lo spazio $\mathcal{P}_n$ la soddisfa con $m = n + 1$; $\operatorname{span}\{x\}$ su $[-1, 1]$ no. A. Haar dimostrò nel 1918 che le migliori approssimazioni nella norma del massimo da $W$ sono uniche per ogni $f$ esattamente quando $W$ soddisfa la condizione di Haar [@haar1918]. Per $\mathcal{P}_n$, la @sec:bap-minimax dimostra l'unicità direttamente.

::: pitfall pit:bap-not-projection
Nella norma del massimo la migliore approssimazione non è una proiezione e non è lineare in $f$: la retta migliore per $f + g$ non è la somma delle rette migliori per $f$ e per $g$. Non ci sono equazioni normali da risolvere. La @sec:bap-minimax dà invece un metodo iterativo.
:::

::: check chk:bap-normed
1. Calcola $\lVert x \rVert_1$, $\lVert x \rVert_2$ e $\lVert x \rVert_\infty$ su $[-1, 1]$, e verifica la catena di disuguaglianze qui sopra.
2. Perché la dimostrazione del @thm:bap-existence non vale se $W$ non ha dimensione finita?
3. Trova la migliore approssimazione di $x^2$ da $\operatorname{span}\{1\}$ su $[-1, 1]$ nella norma 2.
:::
