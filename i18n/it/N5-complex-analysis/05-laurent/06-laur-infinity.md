---
title: Il punto all'infinito
source: content/N5-complex-analysis/05-laurent/06-laur-infinity.md
source_hash: "8debc0d6"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha aggiunto il punto $\infty$ al piano e ha definito la [[riemann-sphere|sfera di Riemann]] (@def:hol-riemann-sphere). Un intorno di $\infty$ è l'esterno di un disco grande. L'applicazione $w = 1/z$ lo manda in un piccolo disco privato del centro attorno a $0$, come mostra la @fig:laur-infinity, e questo ci permette di classificare il comportamento di una funzione in $\infty$.

::: figure fig:laur-infinity {fig=n5-laur-infinity width=0.9}
(a) L'esterno $|z| > 2$ del disco di raggio $2$, con i punti $2.5$, $3i$ e $-4 - 2i$. (b) La sua immagine $0 < |w| < 0.5$ tramite $w = 1/z$, con le immagini $0.4$, $-i/3$ e $-0.2 + 0.1i$. I punti lontani da $0$ vanno in punti vicini a $0$, e la circonferenza $|z| = 2$ va nella circonferenza $|w| = 0.5$.
:::

## Singolarità all'infinito

::: definition def:laur-infinity (Singolarità all'infinito)
Sia $f$ olomorfa su $\{ |z| > R \}$ per un qualche $R \ge 0$. Allora $f$ ha una singolarità isolata in $\infty$. Poniamo $g(w) = f(1/w)$ per $0 < |w| < 1/R$. La singolarità di $f$ in $\infty$ è eliminabile, un polo di ordine $m$ o essenziale a seconda di com'è la singolarità di $g$ in $0$.
:::

::: lean def:laur-infinity
:::

Se $f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$ è la serie di Laurent su $|z| > R$, allora $g(w) = \sum_n c_n w^{-n}$, e la parte principale di $g$ in $0$ proviene dai termini con $n \ge 1$. Quindi i ruoli delle due parti si scambiano. La parte principale di $f$ in $\infty$ è $\sum_{n \ge 1} c_n z^n$, la parte con potenze positive. Il punto $\infty$ è eliminabile quando $c_n = 0$ per ogni $n \ge 1$, il che, per il @thm:laur-riemann-removable, accade esattamente quando $f$ è limitata per $|z|$ grande. Allora $f(z) \to c_0$ per $z \to \infty$, e poniamo $f(\infty) = c_0$.

::: example ex:laur-at-infinity (Tre funzioni in $\infty$)
1. La funzione $\frac{z}{z - 1} = \frac{1}{1 - 1/z} = 1 + z^{-1} + z^{-2} + \cdots$ su $|z| > 1$ ha una singolarità eliminabile in $\infty$, con valore $1$.
2. Un polinomio di grado $m \ge 1$ ha un polo di ordine $m$ in $\infty$.
3. La funzione $e^z = \sum_n z^n/n!$ ha una singolarità essenziale in $\infty$, poiché la sua parte principale lì ha infiniti termini.
:::

## Funzioni intere

La serie di Taylor $f(z) = \sum_{n \ge 0} a_n z^n$ di una funzione intera converge su tutto il piano (@thm:cif-analytic). È anche la serie di Laurent su $|z| > 0$. Quindi la parte principale di $f$ in $\infty$ è $\sum_{n \ge 1} a_n z^n$, e i tre tipi danno subito il teorema seguente.

::: theorem thm:laur-entire-polynomial (Funzioni intere all'infinito) {lean="none: needs the growth of an entire function at infinity from its order at the inverse point; the proof is long"}
Sia $f$ intera.

1. Il punto $\infty$ è una singolarità eliminabile di $f$ esattamente quando $f$ è costante.
2. Il punto $\infty$ è un polo di ordine $m$ di $f$ esattamente quando $f$ è un polinomio di grado $m$.
3. In tutti gli altri casi $\infty$ è una singolarità essenziale di $f$.
:::

Il punto 1 insieme al @thm:laur-riemann-removable dà di nuovo il [[liouville-theorem|teorema di Liouville]]. Per il @thm:laur-casorati-weierstrass, una funzione intera non costante che non è un polinomio si avvicina a ogni numero complesso su ogni insieme $\{ |z| > R \}$. Per esempio, $e^z$ assume il valore $w \neq 0$ nei punti $\operatorname{Log} w + 2\pi i k$ per tutti gli interi $k$, che tendono a $\infty$.

## Funzioni meromorfe sulla sfera

Una funzione $f$ è meromorfa su $\hat{\mathbb{C}}$ quando è meromorfa su $\mathbb{C}$, olomorfa su un qualche insieme $\{ |z| > R \}$, e ha una singolarità eliminabile o un polo in $\infty$. Una funzione razionale $P/Q$ è di questo tipo. I suoi poli in $\mathbb{C}$ sono fra gli zeri di $Q$, e in $\infty$ ha un polo di ordine $\deg P - \deg Q$ se questo numero è positivo, e una singolarità eliminabile altrimenti. Il viceversa è il risultato principale della sezione.

::: theorem thm:laur-rational (Le funzioni meromorfe sulla sfera sono razionali) {lean="none: rests on thm:laur-entire-polynomial"}
Sia $f$ meromorfa su $\hat{\mathbb{C}}$. Allora $f$ è una funzione razionale. Più precisamente, siano $a_1, \dots, a_k$ i poli di $f$ in $\mathbb{C}$, sia $P_j$ la parte principale di $f$ in $a_j$, e sia $P_\infty$ la parte principale di $f$ in $\infty$. Allora esiste una costante $c$ tale che
$$ f(z) = c + P_\infty(z) + \sum_{j = 1}^{k} P_j(z) . $$ {#eq:laur-rational}
:::

::: proof
Scegli $R$ tale che $f$ sia olomorfa su $\{ |z| > R \}$. I poli di $f$ stanno nel disco compatto $\bar D(0, R)$ e non hanno punto di accumulazione in $\mathbb{C}$. Quindi sono in numero finito, per il teorema di Bolzano e Weierstrass. Ciascun $P_j$ è un polinomio in $1/(z - a_j)$ e $P_\infty$ è un polinomio in $z$, poiché le singolarità sono poli o eliminabili.

Sia $h = f - P_\infty - \sum_j P_j$. Vicino a $a_j$, la funzione $f - P_j$ ha una singolarità eliminabile, e gli altri termini sono olomorfi. Quindi $h$ si estende a una funzione intera. Per $|z|$ grande, ogni $P_j(z)$ tende a $0$, e $f - P_\infty$ ha una singolarità eliminabile in $\infty$, quindi è limitata lì. Dunque $h$ è limitata su $\{ |z| > R' \}$ per un qualche $R'$, e sul disco compatto $\bar D(0, R')$ per continuità. Per il @thm:cif-liouville, $h$ è una costante $c$.
:::

Nel linguaggio del Capitolo 1, una funzione meromorfa su $\hat{\mathbb{C}}$ è un'applicazione continua dalla sfera di Riemann a se stessa, con valore $\infty$ nei suoi poli. Il teorema dice che le funzioni razionali sono le uniche applicazioni di questo tipo che sono olomorfe vicino a ogni punto, nel senso delle carte $z$ e $1/z$.

::: check chk:laur-infinity
1. Classifica la singolarità in $\infty$ di $\frac{z^3 + 1}{z - 2}$, di $\sin z$ e di $e^{1/z}$.
2. Sia $f$ intera con $|f(z)| \le 5 |z|^3$ per $|z| \ge 1$. Usa il @thm:laur-entire-polynomial per dimostrare che $f$ è un polinomio di grado al più $3$.
3. Trova la parte principale in $\infty$ di $\frac{z^3}{z^2 - 1}$.
:::
