---
title: Il teorema di Tutte
source: content/D1-discrete-mathematics/12-matchings/06-tutte-theorem.md
source_hash: "dc8c296b"
translator: agent
reviewed_by: ""
---

Il teorema di Hall riguarda i grafi bipartiti. Per un grafo qualsiasi, gli ostacoli a un accoppiamento perfetto provengono dalle componenti dispari. Per un grafo $H$ sia $\operatorname{odd}(H)$ il numero di componenti di $H$ con un numero dispari di vertici. Per un insieme $S$ di vertici di $G$, il grafo $G - S$ è $G$ privato dei vertici di $S$ e dei loro archi.

## Condizione di Tutte

Sia $G$ un grafo che ammette un accoppiamento perfetto $M$, e sia $S$ un insieme di vertici. Una componente $H$ di $G - S$ con un numero dispari di vertici non può essere coperta da archi interni a $H$. Quindi qualche vertice di $H$ ha il suo partner fuori da $H$, e tale partner appartiene a $S$, poiché nessun arco collega due componenti distinte di $G - S$. Componenti dispari distinte usano vertici di $S$ distinti. Perciò
$$ \operatorname{odd}(G - S) \le \lvert S \rvert \quad \text{per ogni insieme } S \text{ di vertici di } G . $$ {#eq:match-tutte-condition}
Per $S = \emptyset$ la condizione afferma che ogni componente di $G$ ha un numero pari di vertici. Tutte dimostrò nel 1947 che la condizione è anche sufficiente [@tutte1947].

::: theorem thm:tutte (Teorema di Tutte)
Un grafo $G$ ammette un accoppiamento perfetto se e solo se vale l'@eq:match-tutte-condition.
:::

::: lean thm:tutte
:::

Abbiamo già dimostrato che la condizione è necessaria. La dimostrazione che è sufficiente è più lunga e la rimandiamo ai testi nelle note di questo capitolo. Per un grafo bipartito, il @thm:hall dà una via più breve (@exr:match-tutte-hall).

La @fig:tutte-odd mostra un'applicazione del teorema. Il grafo ha 16 vertici e ogni vertice ha grado 3. Sia $S = \{s\}$ il vertice centrale. Allora $G - S$ ha tre componenti con 5 vertici ciascuna, quindi $\operatorname{odd}(G - S) = 3 > 1 = \lvert S \rvert$. Perciò il grafo non ha accoppiamento perfetto. Ciascuno dei tre archi incidenti in $s$ è un [ponte]{.idx}: se lo togli, il grafo si sconnette (@def:bridge).

::: figure fig:tutte-odd {fig=d1-tutte-odd width=0.45}
Un grafo in cui ogni vertice ha grado 3, senza accoppiamento perfetto. Togliendo il vertice centrale $s$ restano tre componenti con 5 vertici ciascuna. Al più una di esse può essere accoppiata a $s$.
:::

::: pitfall pit:match-even-not-enough (Un numero pari di vertici non basta)
Un grafo connesso con un numero pari di vertici soddisfa la condizione per $S = \emptyset$, ma potrebbe non soddisfarla per altri insiemi. La stella $K_{1,3}$ ha quattro vertici, e togliendo il vertice centrale restano tre componenti con un vertice ciascuna. Perciò $K_{1,3}$ non ha accoppiamento perfetto. Allo stesso modo, la @fig:tutte-odd mostra che un grafo regolare non necessariamente ammette un accoppiamento perfetto, mentre un grafo bipartito regolare lo ammette (@cor:match-regular).
:::

## Teorema di Petersen

Il grafo della @fig:tutte-odd ha ponti. Petersen dimostrò nel 1891 che senza ponti questo non può accadere [@petersen1891].

::: theorem thm:match-petersen (Teorema di Petersen) {lean="none: Mathlib has Tutte's theorem, but the parity count of the edges from each odd component is a proof of about 200 lines"}
Ogni grafo in cui ogni vertice ha grado 3 e nessun arco è un ponte ammette un accoppiamento perfetto.
:::

::: proof
Verifichiamo l'@eq:match-tutte-condition e usiamo il @thm:tutte. Sia $S$ un insieme di vertici e sia $H$ una componente dispari di $G - S$, con $k$ vertici e $m_H$ archi verso $S$. I gradi dei vertici di $H$ hanno somma $3k$. Ogni arco interno ad $H$ aggiunge 2 a questa somma e ogni arco da $H$ a $S$ ne aggiunge 1. Quindi $3k = 2 e + m_H$, dove $e$ è il numero di archi interni ad $H$. Poiché $k$ è dispari, $m_H$ è dispari, quindi $m_H \ge 1$. Se $m_H = 1$, allora questo arco è un ponte, poiché $H$ incontra il resto di $G$ solo attraverso di esso. Quindi $m_H \ge 3$.

Ciascun vertice di $S$ è estremo di al più 3 archi, quindi al più $3 \lvert S \rvert$ archi hanno un estremo in $S$. Gli archi dalle componenti dispari a $S$ sono tra questi, quindi
$$ 3 \operatorname{odd}(G - S) \le \sum_{H} m_H \le 3 \lvert S \rvert . $$
Perciò $\operatorname{odd}(G - S) \le \lvert S \rvert$.
:::

Il grafo di Petersen (@def:graph-petersen) non ha ponti, quindi ammette un accoppiamento perfetto. I cinque archi che collegano il ciclo esterno alla stella interna ne formano uno.

La dimostrazione del @thm:tutte che abbiamo omesso dà anche una formula per $\nu(G)$. È la [formula di Tutte-Berge]{.idx}: un accoppiamento massimo lascia esattamente $\max_S \bigl( \operatorname{odd}(G - S) - \lvert S \rvert \bigr)$ vertici non accoppiati. L'algoritmo di Edmonds (@pit:match-odd-cycles) trova un accoppiamento massimo e un insieme $S$ che realizza questo massimo.

::: check chk:match-tutte
1. Usa l'@eq:match-tutte-condition per dimostrare che la stella $K_{1,5}$ e il cammino $P_5$ non ammettono accoppiamento perfetto.
2. Nel grafo di Petersen sia $S$ l'insieme dei cinque vertici del ciclo esterno. Calcola $\operatorname{odd}(G - S)$.
3. Sia $G$ un grafo connesso con un numero pari di vertici, e sia $v$ un vertice. Dimostra che $\operatorname{odd}(G - v)$ è dispari.
:::
