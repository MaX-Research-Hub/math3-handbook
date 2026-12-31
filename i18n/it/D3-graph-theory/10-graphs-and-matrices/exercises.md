---
title: Esercizi
source: content/D3-graph-theory/10-graphs-and-matrices/exercises.md
source_hash: "fe1407c4"
translator: agent
reviewed_by: ""
---

::: exercise exr:gmx-star-spectrum {level=1 compute=true}
Trova a mano lo spettro e lo spettro laplaciano della stella $K_{1,3}$. Verifica entrambi con `Eigenvalues` in `examples/D3/spectral`.
:::

::: exercise exr:gmx-kite-trees {level=1 compute=true}
Sia $G$ il grafo $K_4$ senza un arco. Trova $\tau(G)$ come $\det L_v$, e poi di nuovo dallo spettro laplaciano $0, 2, 4, 4$. Verifica il numero con `TreeCount`.
:::

::: exercise exr:gmx-tutte-c4 {level=1}
Scrivi la matrice di Tutte del ciclo $1, 2, 3, 4$ e calcola il suo determinante. Quali monomi vengono dai due accoppiamenti perfetti?
:::

::: exercise exr:gmx-complete-bipartite-trees {level=2}
Dimostra che lo spettro laplaciano di $K_{p,q}$ è $0$, $q$ con molteplicità $p - 1$, $p$ con molteplicità $q - 1$, e $p + q$. Deduci che $\tau(K_{p,q}) = p^{q-1}q^{p-1}$.
:::

::: exercise exr:gmx-star-lambda {level=2}
Dimostra che $\lambda_1(K_{1,n-1}) = \sqrt{n - 1}$. Poi dimostra che $\lambda_1(G) \ge \sqrt{\Delta(G)}$ per ogni grafo $G$, usando un vettore di prova nel @thm:rayleigh.
:::

::: exercise exr:gmx-petersen-trees {level=2 compute=true}
Trova lo spettro laplaciano del grafo di Petersen dal suo spettro, e dimostra che ha 2000 alberi ricoprenti. Verifica il numero con `TreeCount`.
:::

::: exercise exr:gmx-cube-ratio {level=2}
Usa il @thm:gmx-ratio-bound per dimostrare $\alpha(Q_d) \le 2^{d-1}$, e trova un insieme indipendente di questa dimensione. Che cosa dà il @thm:gmx-hoffman per $Q_d$?
:::

::: exercise exr:gmx-complement-laplacian {level=2}
Dimostra che $L(\bar G) = nI - J - L(G)$, e che gli autovalori laplaciani di $\bar G$ sono $0$ e i numeri $n - \mu_i$ per $i = 2, \dots, n$. Usa questo risultato per dimostrare $\tau(K_n - e) = (n - 2)n^{n-3}$.
:::

::: exercise exr:gmx-lagrange {level=3}
Applica il @thm:gmx-cauchy-binet alla matrice $M$ di dimensioni $2 \times m$ con righe $(a_1, \dots, a_m)$ e $(b_1, \dots, b_m)$, e a $N = M^{\mathsf T}$. Deduci l'identità di Lagrange
$$ \Big( \sum_i a_i^2 \Big) \Big( \sum_i b_i^2 \Big) - \Big( \sum_i a_ib_i \Big)^2 = \sum_{i < j} (a_ib_j - a_jb_i)^2 , $$
e da questa la disuguaglianza di Cauchy-Schwarz.
:::

::: exercise exr:gmx-complete-digraph-circuits {level=3 compute=true}
Sia $K_n^{*}$ il grafo orientato con $n$ vertici con entrambi gli archi fra ogni coppia di vertici. Dimostra che $\operatorname{ec}(K_n^{*}) = n^{n-2}\big((n-2)!\big)^n$. Verifica i casi $n = 3$ e $n = 4$ con `EulerCircuits`.
:::

::: exercise exr:gmx-find-matching {level=3}
Trova un accoppiamento perfetto con l'@alg:gmx-tutte-test: scorri gli archi una volta e togli un arco quando il grafo senza quell'arco supera ancora il test. Dimostra che, quando tutte le risposte ai test sono corrette, gli archi che restano formano un accoppiamento perfetto. Dimostra che la probabilità di un errore è al più circa $mn/q$.
:::

::: exercise exr:gmx-odd-cycle-bounds {level=3}
Sia $n$ dispari. Calcola la stima di Hoffman e la stima del rapporto per $C_n$, e confrontale con $\chi(C_n) = 3$ e $\alpha(C_n) = (n - 1)/2$.
:::

::: exercise exr:gmx-three-eigenvalues {level=3}
1. Dimostra che un grafo connesso con esattamente due autovalori distinti è completo.
2. Sia $G$ connesso e $k$-regolare con esattamente tre autovalori distinti $k$, $\theta$ ed $\eta$. Dimostra che $(A - \theta I)(A - \eta I) = \frac{(k - \theta)(k - \eta)}{n} J$, e deduci che $G$ ha diametro 2.
:::

::: exercise exr:gmx-kirchhoff {level=4}
Siano $u$ e $v$ due vertici di un grafo connesso $G$, e sia $G_{uv}$ il multigrafo ottenuto identificando $u$ e $v$ in un unico vertice e togliendo gli archi tra loro.

1. Dimostra che la matrice $L$ di $G$ con le righe e le colonne di $u$ e $v$ tolte ha determinante $\tau(G_{uv})$.
2. Se ogni arco è una resistenza di 1 ohm, le leggi di Kirchhoff [@kirchhoff1847] danno la resistenza $\tau(G_{uv})/\tau(G)$ fra $u$ e $v$. Verifica il risultato per due vertici adiacenti di $C_4$ con le regole per resistenze in serie e in parallelo.
:::

::: exercise exr:gmx-kasteleyn-8 {level=4 compute=true}
Calcola il prodotto del @thm:gmx-kasteleyn per la scacchiera $8 \times 8$ con un breve programma, e dimostra che dà 12 988 816. L'articolo di Kasteleyn [@kasteleyn1961] fece per primo questo conteggio.
:::

::: exercise exr:gmx-schwartz-degrees {level=4}
Sia $p$ un polinomio, non nullo, di grado al più $d_i$ nella variabile $x_i$, e scegli ogni $s_i$ uniformemente da un insieme finito $S_i$. Adatta la dimostrazione del @thm:gmx-schwartz-zippel per dimostrare $\Pr[p(s_1, \dots, s_m) = 0] \le \sum_i d_i/|S_i|$. Schwartz dimostrò una stima di questo tipo [@schwartz1980].
:::

::: exercise exr:gmx-wilf-equality {level=4}
Sia $G$ connesso. Dimostra che $\chi(G) = 1 + \lambda_1(G)$ se e solo se $G$ è completo o un ciclo dispari [@wilf1967]. Prima dimostra che un sottografo indotto proprio $H$ di $G$ soddisfa $\lambda_1(H) < \lambda_1(G)$, usando la @prop:gmx-perron-graph.
:::

::: exercise exr:gmx-fiedler-paper {level=4}
Questi fatti si trovano nell'articolo di Fiedler [@fiedler1973].

1. Dimostra che aggiungere un arco a $G$ non diminuisce $\mu_2$.
2. Dimostra che $\mu_2 \le \frac{n}{n-1}\,\delta(G)$, con un vettore di prova nell'@eq:gmx-fiedler-min.
3. Deduci che $\mu_2 \le n$, con uguaglianza solo per $K_n$.
:::
