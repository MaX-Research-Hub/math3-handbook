---
title: Il teorema strutturale di Gallai-Edmonds
source: content/D3-graph-theory/02-general-matchings/05-gmat-gallai-edmonds.md
source_hash: "d53d5bae"
translator: agent
reviewed_by: ""
---

Un grafo può avere molti accoppiamenti massimi e molte barriere. Gallai ed Edmonds hanno trovato una partizione dei vertici che tutti gli accoppiamenti massimi rispettano, e una barriera che se ne ricava.

## Gli insiemi D, A e C

::: definition def:gmat-gallai-edmonds-sets (Insiemi di Gallai-Edmonds)
Sia $G$ un grafo. L'insieme $D(G)$ contiene i vertici che almeno un accoppiamento massimo di $G$ lascia liberi. L'insieme $A(G)$ contiene i vertici esterni a $D(G)$ che hanno un vicino in $D(G)$. L'insieme $C(G)$ contiene tutti gli altri vertici. La partizione $D(G), A(G), C(G)$ è la **decomposizione di Gallai-Edmonds** di $G$.
:::

::: lean def:gmat-gallai-edmonds-sets
:::

Scriviamo $D$, $A$ e $C$ quando il grafo è chiaro, e $c(D)$ per il numero di componenti connesse di $G[D]$. Se $G$ ha un accoppiamento perfetto, allora $D = A = \emptyset$ e $C = V(G)$. Se $G$ è fattor-critico, allora $D = V(G)$. Un vertice di $A$ o $C$ è coperto da ogni accoppiamento massimo. La @fig:gmat-gallai-edmonds mostra i tre insiemi.

::: figure fig:gmat-gallai-edmonds {fig=d3-gmat-gallai-edmonds width=0.65}
Gli insiemi di Gallai-Edmonds di un grafo con undici vertici. L'insieme $D$ contiene il triangolo $d_1 d_2 d_3$ e i vertici isolati $d_4$ e $d_5$. L'insieme $A$ è $\{a_1, a_2\}$, e $C$ è il 4-ciclo $c_1 c_2 c_3 c_4$.
:::

::: theorem thm:gmat-gallai-edmonds (Teorema strutturale di Gallai-Edmonds) {lean="none: rests on Gallai's lemma and the Tutte-Berge formula; the proof is long"}
Sia $G$ un grafo con $n$ vertici e con gli insiemi $D$, $A$ e $C$.

1. Ogni componente connessa di $G[D]$ è fattor-critica.
2. Il grafo $G[C]$ ha un accoppiamento perfetto.
3. Le componenti connesse dispari di $G - A$ sono le componenti connesse di $G[D]$, e $A$ è una barriera. Quindi $\nu(G) = \bigl( n - c(D) + \lvert A \rvert \bigr)/2$.
4. Ogni accoppiamento massimo di $G$ è formato da un accoppiamento quasi perfetto di ogni componente connessa di $G[D]$, un accoppiamento perfetto di $G[C]$, e un arco in ogni vertice di $A$. Questi archi vanno verso $D$, in componenti connesse diverse di $G[D]$.
:::

Qui un accoppiamento quasi perfetto di un grafo con un numero dispari di vertici copre tutti i vertici tranne uno. La dimostrazione toglie i vertici di $A$ uno alla volta. Il lemma seguente dice che questo non cambia né $D$ né $C$.

::: lemma lem:gmat-stability (Lemma di stabilità) {lean="none: needs the Gallai-Edmonds sets D, A and C, which are not in Mathlib"}
Sia $a \in A(G)$. Allora $\nu(G - a) = \nu(G) - 1$, e
$$ D(G - a) = D(G), \qquad A(G - a) = A(G) - a, \qquad C(G - a) = C(G) . $$
:::

La dimostrazione è l'@exr:gmat-stability.

::: proof (Dimostrazione del @thm:gmat-gallai-edmonds)
Applica il @lem:gmat-stability ai vertici di $A$, uno alla volta. Il grafo $G' = G - A$ ha $D(G') = D$, $A(G') = \emptyset$, $C(G') = C$ e $\nu(G') = \nu(G) - \lvert A \rvert$. Poiché $A(G')$ è vuoto, nessun arco di $G'$ unisce $D$ a $C$. Quindi ogni componente connessa di $G'$ sta in $D$ oppure in $C$.

Un accoppiamento massimo di $G'$ è formato da accoppiamenti massimi delle sue componenti connesse. Sia $K$ una componente connessa di $G'$ dentro $D$. Ogni vertice di $K$ è lasciato libero da un accoppiamento massimo di $G'$, quindi anche da un accoppiamento massimo di $K$. Per il @lem:gmat-gallai, $K$ è fattor-critica. Quindi le componenti connesse di $G[D]$ sono le componenti connesse di $G'$ dentro $D$, e sono fattor-critiche. Questa è la prima parte. Un accoppiamento massimo di $G'$ copre ogni vertice di $C$, quindi le componenti connesse di $G'$ dentro $C$ hanno accoppiamenti perfetti. Questa è la seconda parte.

Conta gli archi: $\nu(G') = \bigl( \lvert D \rvert - c(D) + \lvert C \rvert \bigr)/2 = \bigl( n - \lvert A \rvert - c(D) \bigr)/2$. Quindi $\nu(G) = \bigl( n + \lvert A \rvert - c(D) \bigr)/2$. Le componenti connesse dispari di $G - A$ sono le $c(D)$ componenti connesse di $G[D]$, quindi $2\nu(G) = n - \operatorname{odd}(G - A) + \lvert A \rvert$. Per il @cor:gmat-barrier-maximum, $A$ è una barriera. Questa è la terza parte. La seconda parte di quel corollario, per la barriera $A$, è la quarta parte.
:::

::: example
Nella @fig:gmat-gallai-edmonds, $\nu = (11 - 3 + 2)/2 = 5$. L'accoppiamento $\{a_1 d_4, a_2 d_5, d_2 d_3, c_1 c_2, c_3 c_4\}$ lascia libero $d_1$, e $\{a_1 d_1, a_2 d_4, d_2 d_3, c_1 c_2, c_3 c_4\}$ lascia libero $d_5$. Gli archi $a_1 c_1$ e $a_2 c_4$ non appartengono a nessun accoppiamento massimo, per la quarta parte.
:::

Il teorema trasforma il @thm:gmat-tutte-berge in un disegno. L'insieme $A$ è una barriera canonica: ogni vertice di $A$ deve usare una componente connessa dispari, e ogni componente connessa dispari rimasta costa un vertice libero. La @sec:gmat-blossom calcola $D$, $A$ e $C$ a partire da un accoppiamento massimo.

::: check chk:gmat-gallai-edmonds
1. Trova $D$, $A$ e $C$ per la stella $K_{1,3}$ e per il cammino $P_4$.
2. Un grafo ha $D$ composto da due triangoli, $A = \{a\}$, e $C$ un singolo arco. Trova $\nu$ per la terza parte del teorema.
3. Nella @fig:gmat-gallai-edmonds, trova un accoppiamento massimo che lascia libero $d_2$.
:::
