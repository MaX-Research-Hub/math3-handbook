---
title: L'autovalore massimo e l'interlacciamento
source: content/D3-graph-theory/10-graphs-and-matrices/05-gmx-eigenvalues.md
source_hash: "fd5e8e53"
translator: agent
reviewed_by: ""
---

L'autovalore massimo $\lambda_1$ misura quanto è denso un grafo. In questa sezione stimiamo $\lambda_1$, leggiamo dallo spettro se un grafo è bipartito e quanto è grande il suo diametro, e confrontiamo lo spettro di un grafo con quelli dei suoi sottografi indotti.

In tutta la sezione $\mathbf{q}_1, \dots, \mathbf{q}_n$ è una base ortonormale di autovettori di $A$, con $A\mathbf{q}_i = \lambda_i\mathbf{q}_i$, e $R(\mathbf{x}) = \mathbf{x}^{\mathsf T}A\mathbf{x}/\mathbf{x}^{\mathsf T}\mathbf{x}$ è il quoziente di Rayleigh (@def:rayleigh-quotient). Se $\mathbf{x} = \sum_i c_i\mathbf{q}_i$, allora
$$ R(\mathbf{x}) = \frac{\sum_i c_i^2\lambda_i}{\sum_i c_i^2} . $$ {#eq:gmx-rayleigh-sum}
È così che si dimostra il @thm:rayleigh. Questa scrittura dice di più: $R(\mathbf{x}) = \lambda_1$ solo se $c_i = 0$ per ogni $\lambda_i < \lambda_1$, cioè solo se $\mathbf{x}$ è un autovettore relativo a $\lambda_1$. Sullo spazio generato da $\mathbf{q}_i, \dots, \mathbf{q}_n$ si ha $R \le \lambda_i$, e su quello generato da $\mathbf{q}_1, \dots, \mathbf{q}_i$ si ha $R \ge \lambda_i$.

## L'autovalore massimo

::: theorem thm:gmx-degree-bounds (Stime con i gradi) {lean="none: Mathlib has the Rayleigh quotient, but not its link to the largest eigenvalue of the adjacency matrix"}
Sia $G$ di grado medio $\bar d = 2m/n$ e di grado massimo $\Delta$. Allora $\bar d \le \lambda_1 \le \Delta$. Inoltre $\lambda_1 = \bar d$ se e solo se $G$ è regolare.
:::

::: proof
Si ha $R(\mathbf{1}) = \mathbf{1}^{\mathsf T}A\mathbf{1}/n = 2m/n$, e $\lambda_1 \ge R(\mathbf{1})$ per il @thm:rayleigh. Per la stima dall'alto, sia $A\mathbf{x} = \lambda_1\mathbf{x}$ con $\mathbf{x} \ne \mathbf{0}$ e sia $|x_v|$ il più grande tra i $|x_u|$. Allora
$$ \lambda_1 |x_v| = \Big| \sum_{u \sim v} x_u \Big| \le \deg(v)\, |x_v| \le \Delta |x_v| . $$
Se $G$ è $k$-regolare, allora $\bar d = \Delta = k$. Se $\lambda_1 = \bar d = R(\mathbf{1})$, allora $\mathbf{1}$ è un autovettore relativo a $\lambda_1$, quindi ogni grado $(A\mathbf{1})_v$ vale $\lambda_1$.
:::

Per la stella $K_{1,n-1}$ si ha $\bar d < 2$ e $\Delta = n - 1$, ma $\lambda_1 = \sqrt{n - 1}$. Il risultato seguente è il teorema di Perron e Frobenius per i grafi; A2 lo dimostra per tutte le matrici a elementi non negativi. Per i grafi la dimostrazione è breve.

::: proposition prop:gmx-perron-graph (Teorema di Perron per i grafi) {lean="none: A2 has the Perron-Frobenius theorem, but its link to the sorted eigenvalues of a graph is long"}
Sia $G$ un grafo connesso. Allora:

1. $\lambda_1$ ha un autovettore con tutte le componenti positive;
2. $\lambda_1$ è un autovalore semplice;
3. $|\lambda_i| \le \lambda_1$ per ogni $i$.
:::

::: proof
Sia $A\mathbf{x} = \lambda\mathbf{x}$ con $\mathbf{x} \ne \mathbf{0}$ e sia $\mathbf{y}$ il vettore dei numeri $|x_v|$. Allora
$$ |\lambda|\, \mathbf{y}^{\mathsf T}\mathbf{y} = |\mathbf{x}^{\mathsf T}A\mathbf{x}| = \Big| \sum_{u, v} a_{uv}x_ux_v \Big| \le \sum_{u, v} a_{uv}|x_u||x_v| = \mathbf{y}^{\mathsf T}A\mathbf{y} \le \lambda_1 \mathbf{y}^{\mathsf T}\mathbf{y} . $$ {#eq:gmx-perron-chain}
Questo dimostra la parte 3. Per $\lambda = \lambda_1$ tutte le disuguaglianze sono uguaglianze, quindi $R(\mathbf{y}) = \lambda_1$ e $\mathbf{y}$ è un autovettore relativo a $\lambda_1$. Se $y_v = 0$, allora $0 = \lambda_1 y_v = \sum_{u \sim v} y_u$, quindi $y_u = 0$ per ogni vicino $u$. Poiché $G$ è connesso, $\mathbf{y} = \mathbf{0}$, il che è falso. Quindi ogni autovettore $\mathbf{x}$ relativo a $\lambda_1$ non ha componenti nulle, e questo dimostra la parte 1. Se l'autospazio di $\lambda_1$ avesse dimensione 2, conterrebbe un vettore $\mathbf{x} \ne \mathbf{0}$ con $x_1 = 0$, combinazione di due autovettori indipendenti. Questo dimostra la parte 2.
:::

L'autovettore positivo unitario relativo a $\lambda_1$ è il [vettore di Perron]{.idx} di $G$. Dice quando si raggiunge la stima dall'alto del @thm:gmx-degree-bounds: un grafo connesso ha $\lambda_1 = \Delta$ se e solo se è regolare. Sia $\mathbf{x}$ il vettore di Perron e sia $x_v$ la sua componente più grande. Allora $\lambda_1 x_v = \sum_{u \sim v} x_u \le \deg(v)\, x_v \le \Delta x_v$. Se $\lambda_1 = \Delta$, allora $\deg(v) = \Delta$ e $x_u = x_v$ per ogni vicino $u$ di $v$. Anche in ogni vicino la componente è massima, quindi, poiché $G$ è connesso, tutte le componenti sono uguali e tutti i gradi valgono $\Delta$.

## Grafi bipartiti e diametro

::: theorem thm:gmx-bipartite-symmetric (I grafi bipartiti hanno spettri simmetrici) {lean="none: needs the multiplicities of eigenvalues and the traces of powers; the proof is long"}
Un grafo $G$ è bipartito se e solo se il suo spettro è simmetrico rispetto a 0: per ogni $\lambda$, le molteplicità di $\lambda$ e di $-\lambda$ sono uguali. Un grafo connesso $G$ è bipartito se e solo se $\lambda_n = -\lambda_1$.
:::

::: proof
Sia $G$ bipartito con lati $X$ e $Y$. Se $A\mathbf{x} = \lambda\mathbf{x}$, cambia il segno di $\mathbf{x}$ su $Y$. Ogni arco unisce $X$ e $Y$, quindi il nuovo vettore $\mathbf{x}'$ soddisfa $A\mathbf{x}' = -\lambda\mathbf{x}'$. L'applicazione $\mathbf{x} \mapsto \mathbf{x}'$ è lineare e invertibile, quindi gli autospazi di $\lambda$ e di $-\lambda$ hanno la stessa dimensione.

Se lo spettro è simmetrico, allora $\operatorname{tr} A^k = \sum_i \lambda_i^k = 0$ per ogni $k$ dispari. Per il @thm:walks, $G$ non ha alcuna passeggiata chiusa di lunghezza dispari, quindi non ha cicli dispari, ed è bipartito per il @thm:bipartite-odd-cycle.

Sia $G$ connesso con $\lambda_n = -\lambda_1$ e sia $\mathbf{x}$ un autovettore relativo a $\lambda_n$. Con $\lambda = \lambda_n$, l'@eq:gmx-perron-chain è una catena di uguaglianze. Come nella dimostrazione della @prop:gmx-perron-graph, nessuna componente di $\mathbf{x}$ è nulla. L'uguaglianza nella disuguaglianza triangolare, con $\sum a_{uv}x_ux_v = \lambda_n\mathbf{x}^{\mathsf T}\mathbf{x} < 0$, significa che $x_ux_v < 0$ per ogni arco $uv$. Quindi i segni di $\mathbf{x}$ dividono $V$ in due parti senza archi interni a ciascuna.
:::

::: theorem thm:gmx-diameter (Diametro e autovalori distinti) {lean="none: needs the minimal polynomial of the adjacency matrix and counts of walks; the proof is long"}
Un grafo connesso di diametro $D$ ha almeno $D + 1$ autovalori distinti.
:::

::: proof
Siano $\theta_1, \dots, \theta_s$ gli autovalori distinti. La matrice $(A - \theta_1 I) \cdots (A - \theta_s I)$ manda ogni $\mathbf{q}_i$ in $\mathbf{0}$, quindi è la matrice nulla. Quindi $A^s$ è una combinazione di $I, A, \dots, A^{s-1}$. Moltiplica per $A$ e ripeti: ogni potenza $A^k$ è una combinazione di $I, A, \dots, A^{s-1}$. Siano $u$ e $v$ a distanza $D$. Per il @thm:walks, l'elemento $(u, v)$ di $A^k$ vale 0 per $k < D$ ed è positiva per $k = D$. Se $s \le D$, allora $A^D$ è una combinazione di potenze il cui elemento $(u, v)$ è 0, il che è falso. Quindi $s \ge D + 1$.
:::

La stima è esatta per $K_n$, per il grafo di Petersen e per i cubi $Q_d$.

## Interlacciamento

Togliere un vertice non può spostare molto gli autovalori. Gli autovalori di $G - v$ stanno negli intervalli tra quelli di $G$. Questo **interlacciamento** vale per ogni sottografo indotto, con uno spostamento pari al numero di vertici tolti.

::: theorem thm:gmx-interlacing (Interlacciamento) {lean="none: Mathlib has no Courant-Fischer theorem and no interlacing of eigenvalues"}
Sia $H$ un sottografo indotto di $G$ con $n - k$ vertici e siano $\theta_1 \ge \dots \ge \theta_{n-k}$ i suoi autovalori. Allora
$$ \lambda_i \ge \theta_i \ge \lambda_{i+k} \qquad (1 \le i \le n - k) . $$
In particolare, gli autovalori di $G - v$ si interlacciano con quelli di $G$: $\lambda_1 \ge \theta_1 \ge \lambda_2 \ge \theta_2 \ge \dots \ge \theta_{n-1} \ge \lambda_n$.
:::

::: proof
La matrice di adiacenza $B$ di $H$ è la sottomatrice principale di $A$ su $V(H)$. Siano $\mathbf{y}_1, \dots, \mathbf{y}_{n-k}$ una base ortonormale di autovettori di $B$ e sia $\mathbf{z}_j \in \mathbb{R}^n$ il vettore $\mathbf{y}_j$ con zeri nei vertici tolti. Allora $\mathbf{z}^{\mathsf T}A\mathbf{z} = \mathbf{y}^{\mathsf T}B\mathbf{y}$ per ogni vettore esteso in questo modo, quindi il quoziente $R_A(\mathbf{z})$ coincide con $R_B(\mathbf{y})$.

Lo spazio generato da $\mathbf{z}_1, \dots, \mathbf{z}_i$ ha dimensione $i$, e su di esso $R_A \ge \theta_i$. Lo spazio generato da $\mathbf{q}_i, \dots, \mathbf{q}_n$ ha dimensione $n - i + 1$, e su di esso $R_A \le \lambda_i$. La somma delle dimensioni è $n + 1$, quindi i due spazi hanno in comune un vettore $\mathbf{z} \ne \mathbf{0}$. Allora $\theta_i \le R_A(\mathbf{z}) \le \lambda_i$.

Allo stesso modo, lo spazio generato da $\mathbf{z}_i, \dots, \mathbf{z}_{n-k}$, su cui $R_A \le \theta_i$, e quello generato da $\mathbf{q}_1, \dots, \mathbf{q}_{i+k}$, su cui $R_A \ge \lambda_{i+k}$, hanno dimensioni la cui somma è $n + 1$. Un vettore comune dà $\lambda_{i+k} \le \theta_i$.
:::

La @fig:gmx-interlacing mostra il cammino $P_5$ e il cammino $P_4$ che si ottiene togliendo un estremo.

::: figure fig:gmx-interlacing {fig=d3-gmx-interlacing width=0.7}
Gli autovalori di $P_5$, sulla riga superiore, sono $\pm\sqrt3$, $\pm 1$ e $0$. Quelli di $P_4$, sulla riga inferiore, sono $\pm 1.618$ e $\pm 0.618$. Ciascun autovalore di $P_4$ è compreso tra due autovalori contigui di $P_5$.
:::

L'interlacciamento dà una stima del numero di indipendenza $\alpha(G)$. Un insieme indipendente $S$ di cardinalità $\alpha$ induce un sottografo con $A = 0$, i cui autovalori sono tutti nulli. Con $k = n - \alpha$, il @thm:gmx-interlacing dà $\lambda_\alpha \ge 0$ e $\lambda_{n - \alpha + 1} \le 0$. Quindi $\alpha(G)$ è al più il numero di autovalori $\ge 0$ e al più il numero di autovalori $\le 0$. Per il grafo di Petersen gli autovalori $\le 0$ sono i quattro numeri $-2$, quindi $\alpha \le 4$. Due vertici esterni e due interni si possono scegliere senza archi tra loro, quindi $\alpha = 4$.

::: check chk:gmx-eigenvalues
1. Quali grafi hanno $\lambda_1 = 0$?
2. Qual è il diametro massimo di un grafo connesso con esattamente tre autovalori distinti? Indica un grafo che lo raggiunge.
3. Lo spettro di $C_5$ è $2$, $0.618$ due volte e $-1.618$ due volte. Usalo per dimostrare che $C_5$ non è bipartito.
:::
