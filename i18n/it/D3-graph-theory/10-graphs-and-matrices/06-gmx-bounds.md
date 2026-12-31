---
title: Colorazione e indipendenza dallo spettro
source: content/D3-graph-theory/10-graphs-and-matrices/06-gmx-bounds.md
source_hash: "a0efd451"
translator: agent
reviewed_by: ""
---

Il numero cromatico e il numero di indipendenza sono difficili da calcolare, ma gli autovalori sono facili da calcolare e danno stime di entrambi. La sezione si conclude con una forma spettrale del teorema di Turán.

## Una stima dall'alto del numero cromatico

L'algoritmo goloso colora ogni grafo con $\Delta + 1$ colori. H. S. Wilf sostituì $\Delta$ con $\lambda_1$, che non è mai maggiore [@wilf1967].

::: theorem thm:gmx-wilf (Stima di Wilf) {lean="none: needs the Rayleigh quotient for the largest eigenvalue and critical subgraphs; the proof is long"}
Ogni grafo $G$ soddisfa $\chi(G) \le 1 + \lambda_1(G)$.
:::

::: proof
Per il teorema di Szekeres e Wilf (@thm:vcol-szekeres-wilf), $\chi(G) \le 1 + \max_H \delta(H)$, con il massimo su tutti i sottografi indotti $H$ di $G$. Per ogni $H$ di questo tipo, il grado minimo è al più la media dei gradi, che è al più $\lambda_1(H)$ per il @thm:gmx-degree-bounds. Per il @thm:gmx-interlacing con $i = 1$, $\lambda_1(H) \le \lambda_1(G)$.
:::

Per $K_n$ e per i cicli dispari la stima è esatta: $\lambda_1 = n - 1$ e $\lambda_1 = 2$. Per la stella $K_{1,n-1}$ dà $1 + \sqrt{n - 1}$, molto meglio di $\Delta + 1 = n$, ma ancora lontano da $\chi = 2$.

## Stime dal basso

Una colorazione con $k$ colori suddivide $V$ in $k$ insiemi indipendenti. A. J. Hoffman dimostrò che gli autovalori pongono un vincolo a questa suddivisione [@hoffman1970].

::: theorem thm:gmx-hoffman (Stima di Hoffman) {lean="none: rests on the interlacing of eigenvalues, which is not in Mathlib"}
Ogni grafo $G$ con almeno un arco soddisfa
$$ \chi(G) \ge 1 - \frac{\lambda_1}{\lambda_n} . $$
:::

::: proof
Poiché $\operatorname{tr} A = 0$ e $A \ne 0$, si ha $\lambda_n < 0$. Per l'@eq:gmx-perron-chain, $\lambda_1$ ha un autovettore unitario $\mathbf{x}$ con $x_v \ge 0$ per ogni $v$. Siano $V_1, \dots, V_k$ le classi di colore di una colorazione con $k = \chi(G)$ colori. Sia $S$ la matrice $n \times k$ la cui colonna $j$ è $\mathbf{x}$ su $V_j$ e 0 altrove. Togli le colonne nulle; restano $k' \le k$ colonne. Hanno supporti disgiunti, quindi $S^{\mathsf T}S$ è una matrice diagonale $E$ a elementi positivi. La matrice $Q = SE^{-1/2}$ ha colonne ortonormali, e $C = Q^{\mathsf T}AQ$ è simmetrica di ordine $k'$.

Ogni $V_j$ è indipendente, quindi gli elementi sulla diagonale di $C$ sono 0, e $\operatorname{tr} C = 0$. Sia $\mathbf{w} = E^{1/2}\mathbf{1}$. Allora $Q\mathbf{w} = S\mathbf{1} = \mathbf{x}$, quindi $C\mathbf{w} = Q^{\mathsf T}A\mathbf{x} = \lambda_1 Q^{\mathsf T}Q\mathbf{w} = \lambda_1\mathbf{w}$. Quindi $\lambda_1$ è un autovalore di $C$. Per un vettore unitario $\mathbf{y}$ anche il vettore $Q\mathbf{y}$ è unitario, e $\mathbf{y}^{\mathsf T}C\mathbf{y} = (Q\mathbf{y})^{\mathsf T}A(Q\mathbf{y}) \ge \lambda_n$ per il @thm:rayleigh. Quindi gli altri $k' - 1$ autovalori di $C$ sono almeno $\lambda_n$, e
$$ 0 = \operatorname{tr} C \ge \lambda_1 + (k' - 1)\lambda_n . $$
Dividi per $-\lambda_n > 0$: $k \ge k' \ge 1 - \lambda_1/\lambda_n$.
:::

Per un grafo bipartito $\lambda_n = -\lambda_1$, e la stima è 2. Per il grafo di Petersen è $1 + 3/2$, quindi $\chi \ge 3$. Il teorema di Brooks (@thm:vcol-brooks) dà $\chi \le 3$, quindi $\chi = 3$.

Per un grafo regolare, un breve ragionamento dà una stima del numero di indipendenza. È la **stima del rapporto**, dovuta anch'essa a Hoffman.

::: theorem thm:gmx-ratio-bound (Stima del rapporto) {lean="none: needs the Rayleigh quotient on the sorted eigenvalues of a graph; the proof is long"}
Sia $G$ un grafo $k$-regolare con $n$ vertici, con almeno un arco. Allora
$$ \alpha(G) \le \frac{n\,(-\lambda_n)}{k - \lambda_n} . $$ {#eq:gmx-ratio-bound}
:::

::: proof
Sia $S$ un insieme indipendente con $s$ vertici e sia $\mathbf{x} = \mathbf{1}_S - \frac{s}{n}\mathbf{1}$, dove $\mathbf{1}_S$ vale 1 su $S$ e 0 altrove. Poiché $S$ è indipendente, $\mathbf{1}_S^{\mathsf T}A\mathbf{1}_S = 0$. Poiché $G$ è $k$-regolare, $A\mathbf{1} = k\mathbf{1}$. Quindi
$$ \mathbf{x}^{\mathsf T}A\mathbf{x} = 0 - 2\frac{s}{n} \cdot ks + \frac{s^2}{n^2} \cdot kn = -\frac{ks^2}{n} , \qquad \mathbf{x}^{\mathsf T}\mathbf{x} = s - \frac{s^2}{n} = \frac{s(n - s)}{n} . $$
Per il @thm:rayleigh, $\mathbf{x}^{\mathsf T}A\mathbf{x} \ge \lambda_n\mathbf{x}^{\mathsf T}\mathbf{x}$. Quindi $-ks \ge \lambda_n(n - s)$, cioè $s(k - \lambda_n) \le -\lambda_n n$.
:::

Il grafo di Petersen ha $n = 10$, $k = 3$ e $\lambda_n = -2$. La stima del rapporto dà $\alpha \le 20/5 = 4$, e $\alpha = 4$. Per $C_7$, $\lambda_7 = 2\cos(6\pi/7) \approx -1.80$, e la stima $3.32$ dà $\alpha \le 3$, che è esatta. Poiché $\chi \ge n/\alpha$, la stima del rapporto dà $\chi \ge 1 - k/\lambda_n$ per un grafo regolare, la stima di Hoffman ancora una volta.

## Un teorema spettrale di Turán

Il teorema di Turán (@thm:tur-turan) dà una stima del numero di archi di un grafo senza $K_{r+1}$. Wilf dimostrò $\lambda_1 \le n\left(1 - \frac1\omega\right)$, dove $\omega$ è il numero di clique, con il teorema di Motzkin-Straus (@thm:tur-motzkin-straus) [@wilf1986]. V. Nikiforov dimostrò la stima più forte $\lambda_1^2 \le 2m\left(1 - \frac1\omega\right)$ [@nikiforov2002]. Enunciamo entrambi senza dimostrazione. Poiché $\lambda_1 \ge 2m/n$, ciascuno di essi dà $m \le \left(1 - \frac1\omega\right)\frac{n^2}{2}$, la stima del teorema di Turán.

::: check chk:gmx-bounds
1. Calcola la stima del rapporto per il cubo $Q_3$, con $\lambda_8 = -3$. È esatta?
2. La stima di Hoffman per $K_{p,q}$ è 2. Che cosa dà la stima di Wilf?
3. Dimostra che la stima di Wilf e la stima di Hoffman coincidono per $K_n$.
:::
