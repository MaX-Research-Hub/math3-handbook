---
title: Soluzioni
source: content/D3-graph-theory/10-graphs-and-matrices/solutions.md
source_hash: "31a87662"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gmx-matrices
1. $\sum \lambda_i^2 = 8 = 2m$, quindi $m = 4$. $\sum \lambda_i^3 = 8 - 8 = 0$, quindi non ci sono triangoli.
2. $L = nI - J$. Manda $\mathbf{1}$ in $\mathbf{0}$ e ogni vettore ortogonale a $\mathbf{1}$ in $n$ volte se stesso. Quindi lo spettro è $0$ una volta e $n$ con molteplicità $n - 1$.
3. Ogni arco con i suoi due estremi è $K_2$, con autovalori $1$ e $-1$. La matrice di adiacenza è a blocchi diagonali, quindi lo spettro è $1, 1, -1, -1$.
:::

::: answer chk:gmx-matrix-tree
1. $\tau = (1 \cdot 1 \cdot 4)/4 = 1$.
2. Se $G$ non è connesso, 0 è autovalore di $L$ almeno due volte per il @thm:laplacian-components. Quindi $\mu_2 = 0$ e il prodotto è 0.
3. $L_5$ è la matrice $4 \times 4$ con $2$ sulla diagonale e $-1$ accanto ad essa. Sviluppando lungo la prima riga si ottengono i determinanti $2, 3, 4, 5$ per le dimensioni $1, 2, 3, 4$. Quindi $\tau(C_5) = 5$: togli uno qualsiasi dei cinque archi.
:::

::: answer chk:gmx-best
1. Gli archi uscenti dai vertici $v \ne r$ formano la sola arborescenza, quindi $\tau_r = 1$, e l'@eq:gmx-best dà $1 \cdot (0!)^n = 1$. Il ciclo è l'unico circuito euleriano.
2. L'insieme vuoto è la sola arborescenza, e $\operatorname{ec} = 1 \cdot 1! = 1$: i due ordini dei lacci sono rotazioni l'uno dell'altro.
3. Siano $a, b$ da 1 a 2 e $c, d$ da 2 a 1. Un'arborescenza convergente a 1 è $\{c\}$ oppure $\{d\}$, quindi $\tau_1 = 2$. Ogni grado uscente è 2, quindi $\operatorname{ec} = 2$. I circuiti sono $a, c, b, d$ e $a, d, b, c$.
:::

::: answer chk:gmx-tutte-matrix
1. $\det T = \det T^{\mathsf T} = \det(-T) = (-1)^n \det T$. Per $n$ dispari questo dà $\det T = -\det T$, quindi $\det T = 0$.
2. L'unico accoppiamento perfetto di $P_4$ è $\{12, 34\}$. Per la dimostrazione del @thm:gmx-tutte-matrix, $\det T = (x_{12}x_{34})^2$.
3. $f(3) = f(2) + f(1) = 3$. Nel @thm:gmx-kasteleyn con $m = 2$ e $n = 3$, i fattori sono $1 + 4\cos^2(\pi/4) = 3$ e $1 + 4\cos^2(\pi/2) = 1$, con prodotto $3$.
:::

::: answer chk:gmx-eigenvalues
1. Esattamente i grafi senza archi: se $m > 0$, allora $\lambda_1 \ge 2m/n > 0$ per il @thm:gmx-degree-bounds.
2. Per il @thm:gmx-diameter, il diametro è al più 2. Il grafo di Petersen e $K_{p,q}$ con $p + q \ge 3$ lo raggiungono.
3. Lo spettro non è simmetrico rispetto a 0: contiene $2$ ma non $-2$. Per il @thm:gmx-bipartite-symmetric, $C_5$ non è bipartito.
:::

::: answer chk:gmx-bounds
1. La stima è $8 \cdot 3/(3 + 3) = 4$. Le quattro parole di $\{0, 1\}^3$ con un numero pari di uni sono indipendenti, quindi la stima è esatta.
2. La stima di Wilf dà $\chi \le 1 + \sqrt{pq}$, molto maggiore di 2 quando $p$ e $q$ sono grandi.
3. Per $K_n$, $\lambda_1 = n - 1$ e $\lambda_n = -1$. La stima di Wilf dà $1 + (n - 1) = n$, e la stima di Hoffman dà $1 + (n - 1) = n$. Quindi sono esatte tutte e due.
:::

::: answer chk:gmx-algebraic-connectivity
1. Lo spettro è $0, 1, 1, 4$, quindi $\mu_2 = 1$. Il centro separa la stella, quindi $\kappa = 1$, e il @thm:gmx-fiedler vale con uguaglianza.
2. Sia $X$ l'insieme dei primi $n/2$ vertici. Un solo arco esce da $X$, quindi $h(P_n) \le 1/(n/2) = 2/n$. La prima metà del @thm:gmx-cheeger dice $\mu_2 \le 4/n$, mentre $\mu_2(P_n)$ è circa $\pi^2/n^2$, molto più piccolo.
3. $K_n$ non ha insieme separatore, e la dimostrazione ne richiede uno. Infatti $\mu_2(K_n) = n > n - 1 = \kappa(K_n)$.
:::

## Esercizi

::: solution exr:gmx-star-spectrum
Per la @prop:gmx-spectra-examples con $p = 1$ e $q = 3$, lo spettro è $\sqrt3, 0, 0, -\sqrt3$. Per la matrice laplaciana, un vettore che vale 0 al centro e ha somma 0 sulle foglie soddisfa $L\mathbf{x} = \mathbf{x}$, poiché ogni foglia ha grado 1 e il centro vede la somma 0. Questo dà l'autovalore 1 due volte. La traccia di $L$ è 6, quindi l'ultimo autovalore è $6 - 0 - 1 - 1 = 4$.
:::

::: solution exr:gmx-kite-trees
Sia $34$ l'arco mancante. I gradi sono $3, 3, 2, 2$, e $L_4$ ha le righe $(3, -1, -1)$, $(-1, 3, -1)$ e $(-1, -1, 2)$. Il suo determinante è $3 \cdot 5 - 1 \cdot 3 - 1 \cdot 4 = 8$. Dallo spettro, $\tau = (2 \cdot 4 \cdot 4)/4 = 8$.
:::

::: solution exr:gmx-tutte-c4
La matrice ha le righe $(0, x_{12}, 0, x_{14})$, $(-x_{12}, 0, x_{23}, 0)$, $(0, -x_{23}, 0, x_{34})$ e $(-x_{14}, 0, -x_{34}, 0)$. Il suo determinante è
$$ (x_{12}x_{34} + x_{14}x_{23})^2 = x_{12}^2x_{34}^2 + 2x_{12}x_{23}x_{34}x_{14} + x_{14}^2x_{23}^2 . $$
Gli accoppiamenti $\{12, 34\}$ e $\{14, 23\}$ danno il primo e l'ultimo termine. Il termine centrale viene dalle due permutazioni che percorrono il ciclo, una in ciascun verso.
:::

::: solution exr:gmx-complete-bipartite-trees
Il lato $P$ abbia $p$ vertici di grado $q$. Sia $\mathbf{x}$ uguale a 0 sull'altro lato $Q$, con somma 0 su $P$. Un vertice di $P$ non ha vicini in $P$, e un vertice di $Q$ vede la somma 0. Quindi $L\mathbf{x} = q\mathbf{x}$, su uno spazio di dimensione $p - 1$. Allo stesso modo $p$ ha molteplicità $q - 1$. Con $\mu_1 = 0$ e la traccia $2pq$, l'ultimo autovalore è $2pq - q(p - 1) - p(q - 1) = p + q$. Per il @thm:gmx-laplacian-eigenvalues-trees, $\tau = q^{p-1}p^{q-1}(p + q)/(p + q)$.
:::

::: solution exr:gmx-star-lambda
La stella è $K_{1,n-1}$, quindi $\lambda_1 = \sqrt{n - 1}$ per la @prop:gmx-spectra-examples. Per un grafo $G$, sia $v$ un vertice di grado $\Delta$, e sia $\mathbf{x}$ uguale a $\sqrt\Delta$ in $v$, 1 nei vicini di $v$ e 0 altrove. Gli archi incidenti in $v$ danno $\mathbf{x}^{\mathsf T}A\mathbf{x} \ge 2\Delta\sqrt\Delta$, e gli altri archi aggiungono termini non negativi. Poiché $\mathbf{x}^{\mathsf T}\mathbf{x} = 2\Delta$, il @thm:rayleigh dà $\lambda_1 \ge R(\mathbf{x}) \ge \sqrt\Delta$.
:::

::: solution exr:gmx-petersen-trees
Il grafo è 3-regolare, quindi $\mu_i = 3 - \lambda_i$: $0$ una volta, $2$ cinque volte e $5$ quattro volte. Allora $\tau = 2^5 \cdot 5^4/10 = 2000$.
:::

::: solution exr:gmx-cube-ratio
$Q_d$ ha $n = 2^d$, $k = d$ e $\lambda_n = -d$, quindi la stima è $2^d d/(2d) = 2^{d-1}$. Le parole con un numero pari di uni formano un insieme indipendente di questa dimensione, poiché due vicini differiscono in una sola posizione. La stima di Hoffman dà $1 - d/(-d) = 2$, che è esatta.
:::

::: solution exr:gmx-complement-laplacian
Il complemento ha $A(\bar G) = J - I - A$ e $D(\bar G) = (n - 1)I - D$, quindi $L(\bar G) = nI - J - L$. Prendi una base ortonormale di autovettori di $L$ con $\mathbf{q}_1 = \mathbf{1}/\sqrt n$. Per $i \ge 2$, $J\mathbf{q}_i = \mathbf{0}$ e $L(\bar G)\mathbf{q}_i = (n - \mu_i)\mathbf{q}_i$, e $L(\bar G)\mathbf{1} = \mathbf{0}$. Ora $K_n - e$ è il complemento del grafo formato da un arco e $n - 2$ vertici isolati. Quel grafo ha spettro laplaciano $0$ con molteplicità $n - 1$, e $2$. Quindi $K_n - e$ ha $0$, $n$ con molteplicità $n - 2$, e $n - 2$, e $\tau = n^{n-2}(n - 2)/n$.
:::

::: solution exr:gmx-lagrange
$MM^{\mathsf T}$ ha le righe $(\sum a_i^2, \sum a_ib_i)$ e $(\sum a_ib_i, \sum b_i^2)$, quindi il suo determinante è il primo membro. Per $S = \{i, j\}$ con $i < j$, $\det M_S = a_ib_j - a_jb_i$ e $N^S = M_S^{\mathsf T}$. Quindi ogni termine dell'@eq:gmx-cauchy-binet è $(a_ib_j - a_jb_i)^2$. Il secondo membro è almeno 0, che è la disuguaglianza di Cauchy-Schwarz $(\sum a_ib_i)^2 \le \sum a_i^2 \sum b_i^2$.
:::

::: solution exr:gmx-complete-digraph-circuits
Ogni vertice ha grado uscente $n - 1$, il che dà il fattore $((n - 2)!)^n$. Ogni albero ricoprente di $K_n$ ha un'unica orientazione dei suoi archi verso $r$, quindi le arborescenze convergenti a $r$ corrispondono agli alberi ricoprenti di $K_n$, e $\tau_r = n^{n-2}$ per la formula di Cayley. Quindi $\operatorname{ec}(K_3^{*}) = 3$ e $\operatorname{ec}(K_4^{*}) = 16 \cdot 2^4 = 256$.
:::

::: solution exr:gmx-find-matching
Un «sì» è sempre corretto, quindi il grafo corrente ha sempre un accoppiamento perfetto. Sia $e$ un arco che resta alla fine. Quando $e$ è stato testato, il grafo senza $e$ non aveva accoppiamento perfetto, e il grafo finale senza $e$ è più piccolo, quindi non ne ha nemmeno uno. Quindi ogni arco del grafo finale appartiene a ogni accoppiamento perfetto di esso, e il grafo finale è un accoppiamento perfetto. Con un primo test su $G$ si eseguono $m + 1$ test, ciascuno errato con probabilità al più $n/q$, quindi la disuguaglianza di Boole dà circa $mn/q$.
:::

::: solution exr:gmx-odd-cycle-bounds
Per la @prop:gmx-spectra-examples, $\lambda_1 = 2$ e $\lambda_n = 2\cos(\pi(n - 1)/n) = -2\cos(\pi/n)$. La stima di Hoffman è $1 + 1/\cos(\pi/n)$, che è maggiore di 2, quindi $\chi \ge 3$, ed è esatta. La stima del rapporto è $n\cos(\pi/n)/(1 + \cos(\pi/n))$, che è minore di $n/2$. Poiché $n$ è dispari e $\alpha$ è un intero, $\alpha \le (n - 1)/2$, che è il valore esatto.
:::

::: solution exr:gmx-three-eigenvalues
1. Per il @thm:gmx-diameter il diametro è al più 1, quindi due vertici qualsiasi sono adiacenti.
2. Sia $p(x) = (x - \theta)(x - \eta)$. Qui $\lambda_1 = k$, con autovettore $\mathbf{1}$, ed è semplice per la @prop:gmx-perron-graph. Quindi gli autovettori ortogonali a $\mathbf{1}$ hanno autovalori $\theta$ oppure $\eta$, e $p(A)$ li manda in $\mathbf{0}$. Inoltre $p(A)\mathbf{1} = p(k)\mathbf{1}$. La matrice $\frac{p(k)}{n}J$ fa lo stesso su questa base, quindi le due matrici sono uguali. Per due vertici non adiacenti $u \ne v$, l'elemento $(u, v)$ dà $(A^2)_{uv} = p(k)/n > 0$, quindi $u$ e $v$ hanno un vicino comune. Il grafo non è completo, poiché $K_n$ ha due autovalori distinti. Quindi il suo diametro è 2.
:::

::: solution exr:gmx-kirchhoff
1. Sia $z$ il vertice fuso. Gli altri vertici mantengono i loro gradi, poiché i loro archi verso $u$ e $v$ diventano archi verso $z$, e gli archi tra loro non cambiano. Quindi la matrice laplaciana di $G_{uv}$ senza la riga e la colonna di $z$ è la matrice laplaciana di $G$ senza le righe e le colonne di $u$ e $v$. Per il @thm:gmx-matrix-tree per i multigrafi, il suo determinante è $\tau(G_{uv})$.
2. $\tau(C_4) = 4$, e fondere due vertici adiacenti dà un triangolo, con $\tau = 3$. Il circuito è una resistenza in parallelo con tre in serie, e $1 \cdot 3/(1 + 3) = 3/4$.
:::

::: solution exr:gmx-kasteleyn-8
Una doppia somma su $j, k = 1, \dots, 4$ che moltiplica i fattori in `float64` dà un numero che dista meno di $10^{-6}$ da $12988816$.
:::

::: solution exr:gmx-schwartz-degrees
Procedi per induzione su $m$. Scrivi $p = \sum_{i=0}^{t} x_1^i q_i$ con $q_t \ne 0$ e $t \le d_1$. Il polinomio $q_t$ ha grado al più $d_i$ in $x_i$ per $i \ge 2$, quindi si annulla con probabilità al più $\sum_{i \ge 2} d_i/|S_i|$. In caso contrario $p(x_1, s_2, \dots, s_m)$ ha grado $t \le d_1$ in $x_1$ e si annulla con probabilità al più $d_1/|S_1|$.
:::

::: solution exr:gmx-wilf-equality
I grafi completi e i cicli dispari raggiungono la stima. Per il viceversa, sia prima $H$ un sottografo indotto proprio. Prendi un autovettore unitario di $H$ per $\lambda_1(H)$ a componenti non negative, che esiste per l'@eq:gmx-perron-chain, ed estendilo con zeri a un vettore $\mathbf{z}$. Allora $R_A(\mathbf{z}) = \lambda_1(H)$. Se $\lambda_1(H) = \lambda_1(G)$, allora $\mathbf{z}$ è un autovettore di $G$ per $\lambda_1$ con una componente nulla, contro la @prop:gmx-perron-graph. Quindi $\lambda_1(H) < \lambda_1(G)$.

Ora sia $\chi(G) = 1 + \lambda_1(G)$. Per il @thm:vcol-szekeres-wilf qualche sottografo indotto $H$ ha $\chi(G) \le 1 + \delta(H)$. Quindi $\delta(H) \ge \lambda_1(G) \ge \lambda_1(H) \ge \bar d(H) \ge \delta(H)$, e tutti sono uguali. Allora $H = G$, e $G$ è regolare di grado $\lambda_1$, con $\chi = \Delta + 1$. Per il teorema di Brooks (@thm:vcol-brooks), $G$ è completo o un ciclo dispari.
:::

::: solution exr:gmx-fiedler-paper
1. Aggiungere l'arco $ij$ aggiunge $(x_i - x_j)^2 \ge 0$ al numeratore dell'@eq:gmx-fiedler-min per ogni $\mathbf{x}$. Quindi il minimo non diminuisce.
2. Sia $v$ un vertice di grado $\delta$, e sia $\mathbf{x} = \mathbf{e}_v - \frac1n\mathbf{1}$. Allora $\sum_i x_i = 0$ e, poiché $L\mathbf{1} = \mathbf{0}$, $\mathbf{x}^{\mathsf T}L\mathbf{x} = \mathbf{e}_v^{\mathsf T}L\mathbf{e}_v = \delta$. Inoltre $\mathbf{x}^{\mathsf T}\mathbf{x} = 1 - \frac1n$. Quindi $\mu_2 \le \delta n/(n - 1)$.
3. $\delta \le n - 1$, quindi $\mu_2 \le n$. L'uguaglianza richiede $\delta = n - 1$, quindi $G = K_n$, e $\mu_2(K_n) = n$.
:::
