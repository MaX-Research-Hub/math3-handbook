---
title: Connettività algebrica
source: content/D3-graph-theory/10-graphs-and-matrices/07-gmx-algebraic-connectivity.md
source_hash: "fe1584f0"
translator: agent
reviewed_by: ""
---

L'autovalore laplaciano $\mu_1$ è sempre 0, e $\mu_2 > 0$ esattamente quando $G$ è connesso. M. Fiedler osservò che il valore di $\mu_2$ misura quanto bene $G$ è connesso [@fiedler1973]. Il suo autovettore indica un buon punto in cui tagliare il grafo in due.

## Il secondo autovalore laplaciano

::: definition def:gmx-algebraic-connectivity (Connettività algebrica)
La **connettività algebrica** di un grafo $G$ è il suo secondo autovalore laplaciano $\mu_2$, in ordine crescente. Un **autovettore di Fiedler** di $G$ è un autovettore di $L$ relativo a $\mu_2$.
:::

::: lean def:gmx-algebraic-connectivity
:::

Per il @thm:laplacian-components, la molteplicità dell'autovalore 0 di $L$ è il numero di componenti connesse di $G$. Quindi $\mu_2 > 0$ se e solo se $G$ è connesso. Il vettore $\mathbf{1}$ è un autovettore relativo a $\mu_1 = 0$, quindi possiamo prendere $\mathbf{1}/\sqrt n$ come primo vettore di una base ortonormale di autovettori di $L$. Gli altri generano lo spazio dei vettori ortogonali a $\mathbf{1}$. Come nell'@eq:gmx-rayleigh-sum, con l'ordine degli autovalori invertito, si ottiene
$$ \mu_2 = \min \left\{ \frac{\sum_{ij \in E} (x_i - x_j)^2}{\sum_i x_i^2} : \mathbf{x} \ne \mathbf{0}, \ \sum_i x_i = 0 \right\} , $$ {#eq:gmx-fiedler-min}
e il minimo è raggiunto esattamente negli autovettori di Fiedler. Un vettore $\mathbf{x}$ ortogonale a $\mathbf{1}$ colloca i vertici su una retta, e il rapporto è piccolo quando gli archi sono corti rispetto alla dispersione dei vertici.

Alcuni valori di $\mu_2$ seguono dalla @prop:gmx-spectra-examples, poiché $\mu_i = k - \lambda_i$ per un grafo $k$-regolare:

- $K_n$ ha $\mu_2 = n$;
- il cubo $Q_d$ e il grafo di Petersen hanno $\mu_2 = 2$;
- il ciclo $C_n$ ha $\mu_2 = 2 - 2\cos(2\pi/n)$;
- la stella $K_{1,n-1}$ ha lo spettro laplaciano $0$, $1$ con molteplicità $n - 2$, e $n$, quindi $\mu_2 = 1$.

Il cammino $P_n$ non è regolare. I suoi autovalori laplaciani sono $2 - 2\cos(\pi j/n)$ per $j = 0, \dots, n - 1$, con autovettori $x_v = \cos((2v - 1)\pi j/(2n))$. Per verificarlo, poni $x_0 = x_1$ e $x_{n+1} = x_n$; allora l'equazione a un estremo diventa l'equazione in un vertice interno. Quindi $\mu_2(P_n) = 2 - 2\cos(\pi/n)$, che è circa $\pi^2/n^2$.

## Connettività algebrica e connettività per vertici

::: theorem thm:gmx-fiedler (Stima di Fiedler) {lean="none: needs the algebraic connectivity and the vertex connectivity; the proof is long"}
Se $G$ non è un grafo completo, allora $\mu_2 \le \kappa(G)$.
:::

::: proof
Sia $S$ un insieme separatore con $\kappa(G)$ vertici, e dividi $V - S$ in due insiemi non vuoti $X$ e $Y$ senza archi tra loro. Sia $\mathbf{x}$ uguale a $|Y|$ su $X$, $-|X|$ su $Y$ e 0 su $S$. Allora $\sum_i x_i = |X||Y| - |Y||X| = 0$. Nell'@eq:gmx-fiedler-min, solo gli archi da $X$ a $S$ e da $Y$ a $S$ contribuiscono al numeratore. Ce ne sono al più $|X||S|$ e $|Y||S|$ rispettivamente, quindi
$$ \sum_{ij \in E} (x_i - x_j)^2 \le |S| \big( |X||Y|^2 + |Y||X|^2 \big) = |S| \sum_i x_i^2 . $$
:::

Con la disuguaglianza di Whitney (@thm:kcon-whitney-inequality), ogni grafo non completo ha $\mu_2 \le \kappa \le \kappa' \le \delta$. La stella ha $\mu_2 = \kappa = 1$, quindi la stima è esatta. Il ciclo $C_n$ ha $\kappa = 2$ e $\mu_2 \to 0$, quindi $\mu_2$ può essere molto più piccolo di $\kappa$.

## Tagliare un grafo in due

Per un insieme $X$ di vertici, sia $e(X, \bar X)$ il numero di archi da $X$ al suo complemento. Il numero isoperimetrico è
$$ h(G) = \min \left\{ \frac{e(X, \bar X)}{|X|} : 0 < |X| \le n/2 \right\} . $$
Un $h(G)$ piccolo indica un taglio piccolo che stacca una parte grande, un collo di bottiglia. La [disuguaglianza di Cheeger discreta]{.idx} confronta $h(G)$ con $\mu_2$.

::: theorem thm:gmx-cheeger (Disuguaglianza di Cheeger discreta) {lean="none: the discrete Cheeger inequality is not in Mathlib; the proof is long"}
Per ogni grafo $G$, $\mu_2 \le 2h(G)$. Se $G$ è $k$-regolare, allora $h(G) \le \sqrt{2k\mu_2}$.
:::

Dimostriamo solo la prima disuguaglianza. Sia $X$ un insieme che raggiunge il minimo, con $s = |X|$, e sia $\mathbf{x} = \mathbf{1}_X - \frac{s}{n}\mathbf{1}$. Allora $\sum_i x_i = 0$, e $x_i - x_j$ vale $\pm 1$ sugli archi da $X$ a $\bar X$ e 0 sugli altri. Quindi l'@eq:gmx-fiedler-min dà
$$ \mu_2 \le \frac{e(X, \bar X)}{s(n - s)/n} \le \frac{2\,e(X, \bar X)}{s} = 2h(G) , $$
poiché $n - s \ge n/2$. La seconda disuguaglianza è più difficile; la enunciamo senza dimostrazione, e D22 la riprende [@alon1986]. Insieme dicono che un grafo non ha colli di bottiglia se e solo se $\mu_2$ non è piccolo. I grafi con grado limitato e $\mu_2$ maggiore di una costante positiva sono gli [espansori]{.idx}.

La dimostrazione della seconda disuguaglianza dà anche un metodo. Ordina i vertici secondo le loro componenti in un autovettore di Fiedler, e prendi come $X$ il migliore tra gli $n - 1$ insiemi dei primi $j$ vertici. Questa è la partizione spettrale. La @fig:gmx-fiedler la mostra su un grafo con due grappoli.

::: figure fig:gmx-fiedler {fig=d3-gmx-fiedler width=0.85}
Primo riquadro: un grafo con due grappoli di sette vertici, uniti da due archi. I vertici sono colorati secondo il segno della loro componente nell'autovettore di Fiedler. Secondo riquadro: le componenti dell'autovettore di Fiedler, ordinate. Il cambio di segno, un grande salto nelle componenti ordinate, taglia i due archi tra i grappoli.
:::

::: check chk:gmx-algebraic-connectivity
1. Calcola $\mu_2$ di $K_{1,3}$ dal suo spettro laplaciano e confrontalo con $\kappa$.
2. Per il cammino $P_n$ con $n$ pari, trova un insieme $X$ che mostri $h(P_n) \le 2/n$. Confronta il risultato con $\mu_2(P_n)$ e la prima disuguaglianza del @thm:gmx-cheeger.
3. Perché il @thm:gmx-fiedler non vale per $K_n$?
:::
