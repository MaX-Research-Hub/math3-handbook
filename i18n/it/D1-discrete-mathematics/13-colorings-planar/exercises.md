---
title: Esercizi
source: content/D1-discrete-mathematics/13-colorings-planar/exercises.md
source_hash: "6812cf0b"
translator: agent
reviewed_by: ""
---

::: exercise exr:col-small-graphs {level=1}
Trova il numero cromatico di ciascun grafo. In ogni caso da' una colorazione e un ragionamento per la stima dal basso.

1. Il grafo bipartito completo $K_{2,3}$.
2. La ruota $W_6$: un centro unito ai sei vertici di un ciclo $C_6$.
3. Il grafo di Petersen. (Ha i vertici esterni $0, \dots, 4$ con gli archi $\{i, i+1 \bmod 5\}$, i vertici interni $5, \dots, 9$ con gli archi $\{5 + i, 5 + (i + 2 \bmod 5)\}$, e i raggi $\{i, 5 + i\}$.)
4. Il complementare di $C_5$, in cui due vertici sono uniti quando non sono vicini nel ciclo.
:::

::: exercise exr:col-greedy-run {level=1}
Il grafo $G$ ha i vertici $1, \dots, 6$ e gli archi $12, 13, 23, 34, 45, 46, 56$.

1. Esegui l'@alg:greedy-coloring nell'ordine $1, 2, 3, 4, 5, 6$ e nell'ordine $5, 6, 4, 1, 2, 3$. Quanti colori usa ciascun ordine?
2. Trova $\chi(G)$.
3. Ordina i vertici come fanno Welsh e Powell, e calcola la stima dell'@eq:col-welsh-powell.
:::

::: exercise exr:col-euler-check {level=1}
1. Un grafo piano connesso ha 8 vertici e ogni faccia ha lunghezza 3. Quanti archi e quante facce ha?
2. Un grafo piano connesso ha 12 archi e 5 facce. Quanti vertici ha?
3. Disegna un grafo piano con 5 vertici e 7 archi, elenca le sue facce con le loro lunghezze, e verifica che le lunghezze diano $2e$ e che $v - e + f = 2$.
:::

::: exercise exr:col-edge-small {level=1}
Trova l'indice cromatico di ciascun grafo, con una colorazione degli archi e una stima dal basso.

1. Il cammino con 6 vertici.
2. Il grafo completo $K_4$ e il grafo completo $K_5$.
3. Il grafo bipartito completo $K_{2,3}$.
4. La ruota $W_4$: un centro unito ai quattro vertici di un ciclo $C_4$.
:::

::: exercise exr:col-euler-components {level=2}
Sia $G$ un grafo piano con $v$ vertici, $e$ archi, $f$ facce e $k$ componenti connesse.

1. Dimostra che $v - e + f = 1 + k$. (Suggerimento: usa l'induzione su $e$ come nel @thm:euler-formula, e nota dove la dimostrazione cambia.)
2. Dimostra che la stima $e \le 3v - 6$ della @prop:planar-edge-bound vale per tutti i grafi planari con $v \ge 3$, connessi o meno. (Suggerimento: applicala a ogni componente con almeno 3 vertici, e tratta direttamente i grafi le cui componenti hanno tutte al più 2 vertici.)
:::

::: exercise exr:col-petersen-nonplanar {level=2}
La calibro di un grafo che contiene un ciclo è la lunghezza del suo ciclo più breve.

1. Sia $G$ un grafo planare connesso che contiene un ciclo, di calibro $g \ge 3$. Dimostra che $e \le \frac{g}{g - 2}(v - 2)$.
2. Verifica che i casi $g = 3$ e $g = 4$ danno le due stime della @prop:planar-edge-bound.
3. Il grafo di Petersen ha $v = 10$, $e = 15$ e calibro 5. Dimostra che non è planare.
:::

::: exercise exr:col-random-orders {level=2 compute=true}
Scrivi un programma che esegue l'@alg:greedy-coloring su un grafo nell'ordine di Welsh-Powell e in $T$ ordini casuali generati da un generatore con seme, e riporta il minor numero di colori trovato, come fa `BestOfRandomOrders` in `examples/D1/coloring`.

1. Esegui il programma sul grafo a corona con $2m$ vertici per $m = 4, 8, 16$ e $T = 100$. Trova 2 colori?
2. Esegui il programma sul grafo di Petersen e sul grafo di Mycielski di $C_5$ (vedi l'@exr:col-mycielski), i cui numeri cromatici sono 3 e 4. Con che frequenza un ordine casuale trova il numero cromatico?
3. Per grafi casuali con 50 vertici, in cui ogni coppia di vertici è unita da un arco con probabilità $1/2$, confronta il numero migliore trovato con $\Delta + 1$ e con la stima dell'@eq:col-welsh-powell.
:::

::: exercise exr:col-lean-cycle {level=2 lean=true}
In Lean con Mathlib, `SimpleGraph.cycleGraph n` è il ciclo su `Fin n`, e `G.chromaticNumber` è il numero cromatico in `ℕ∞`. Il teorema `SimpleGraph.chromaticNumber_cycleGraph_of_odd` afferma che `(cycleGraph n).chromaticNumber = 3` quando `2 ≤ n` e `Odd n`.

1. Enuncia e dimostra in Lean che `(SimpleGraph.cycleGraph 7).chromaticNumber = 3`.
2. Il teorema `SimpleGraph.Colorable.mono_left` afferma che un sottografo `G ≤ G'` di un grafo `G'` colorabile con `n` colori è colorabile con `n` colori. Usa questo risultato per dimostrare che un grafo `G ≤ completeGraph (Fin 5)` su `Fin 5` è colorabile con 5 colori.
3. Spiega come la parte 2 corrisponde all'osservazione dopo l'@ex:col-wheel.
:::

::: lean exr:col-lean-cycle
:::

::: exercise exr:col-lean-bipartite {level=3 lean=true}
Il teorema `SimpleGraph.Walk.three_le_chromaticNumber_of_odd_loop` afferma che un grafo con una passeggiata chiusa di lunghezza dispari ha numero cromatico almeno 3.

1. Trova questo teorema e la definizione di `SimpleGraph.Walk` in Mathlib, e scrivi a parole che cos'è una passeggiata chiusa di lunghezza dispari.
2. Dimostra in Lean che il grafo completo su `Fin 3` ha numero cromatico almeno 3, con una passeggiata chiusa di lunghezza 3.
3. Una passeggiata chiusa di lunghezza dispari non è necessariamente un ciclo. Dimostra su carta che ogni passeggiata chiusa di lunghezza dispari contiene un ciclo di lunghezza dispari, così che il teorema sia coerente con il @cor:col-three-odd-cycle.
:::

::: lean exr:col-lean-bipartite
:::

::: exercise exr:col-degeneracy {level=3}
Un grafo $G$ è $d$-degenere se ogni suo sottografo con almeno un vertice ha un vertice di grado al più $d$.

1. Dimostra che un grafo $d$-degenere ha $\chi(G) \le d + 1$. (Suggerimento: togli più volte un vertice di grado minimo, e colora nell'ordine inverso.)
2. Dimostra che i grafi planari sono 5-degeneri, e deduci di nuovo la @prop:col-six-colors.
3. Dimostra che gli alberi sono 1-degeneri, e che un grafo $d$-degenere con $n$ vertici ha al più $dn$ archi.
4. Mostra che la stima della parte 1 è buona almeno quanto quella del @thm:greedy-bound per ogni grafo.
:::

::: exercise exr:col-five-color {level=3}
Scrivi la dimostrazione del @thm:five-color in tutti i dettagli.

1. Spiega perché $G - v$ è planare e perché l'ordine orario dei vicini di $v$ è ben definito.
2. Nel caso $v_3 \in K$, dimostra che il cammino $P$ e gli archi $v v_1$ e $v v_3$ formano un ciclo.
3. Spiega perché $v_2$ e $v_4$ non appartengono a $C$, e perché ogni cammino da $v_2$ a $v_4$ in $G - v$ incontra $C$.
4. Dove la dimostrazione usa che la catena $K$ è nei colori 1 e 3, e non 1 e 2?
5. Trasforma la dimostrazione in un algoritmo che colora con 5 colori un grafo piano, e stima il numero dei suoi passi.
:::

::: exercise exr:col-platonic {level=3}
Un solido platonico ha facce che sono poligoni regolari con $p \ge 3$ lati, e $q \ge 3$ facce si incontrano in ogni vertice. Il suo grafo è un grafo piano connesso che è $q$-regolare, con ogni faccia di lunghezza $p$.

1. Dimostra che $qv = 2e = pf$.
2. Usa il @thm:euler-formula per dimostrare che $\frac{1}{p} + \frac{1}{q} = \frac12 + \frac1e$.
3. Deduci che $(p, q)$ è una delle coppie $(3, 3)$, $(3, 4)$, $(4, 3)$, $(3, 5)$ e $(5, 3)$, e trova $v$, $e$ e $f$ in ogni caso. Confronta con la @fig:platonic-graphs.
4. Un pallone da calcio è cucito con pentagoni ed esagoni, con tre facce in ogni vertice. Dimostra che ha esattamente 12 pentagoni.
:::

::: exercise exr:col-konig-edge {level=3}
Sia $G$ un grafo bipartito in cui ogni vertice ha grado $d \ge 1$.

1. Usa il teorema di Hall (@thm:hall) per dimostrare che $G$ ha un accoppiamento perfetto.
2. Togli l'accoppiamento perfetto e usa l'induzione su $d$ per dimostrare che $\chi'(G) = d$.
3. Usa la parte 2 per trovare una colorazione degli archi del grafo del cubo $Q_3$ con 3 colori.
:::

::: exercise exr:col-mycielski {level=4 source=mycielski1955}
Sia $G$ un grafo con i vertici $x_1, \dots, x_n$. Il grafo di Mycielski $M(G)$ ha i vertici $x_1, \dots, x_n$, i nuovi vertici $y_1, \dots, y_n$, e un altro vertice $z$. I suoi archi sono gli archi di $G$, un arco $y_i x_j$ per ogni arco $x_i x_j$ di $G$, e gli archi $y_i z$ per ogni $i$.

1. Disegna $M(K_2)$ e mostra che è il ciclo $C_5$. Il grafo $M(C_5)$ ha 11 vertici e si chiama grafo di Grötzsch.
2. Dimostra che se $G$ non ha triangoli, allora $M(G)$ non ha triangoli.
3. Dimostra che $\chi(M(G)) \le \chi(G) + 1$.
4. Dimostra che $\chi(M(G)) \ge \chi(G) + 1$. (Suggerimento: supponi che $M(G)$ ammetta una colorazione con $k = \chi(G)$ colori, e sia $z$ colorato con il colore $k$. Riassegna a ogni $x_i$ di colore $k$ il colore di $y_i$, e mostra che così si ottiene una colorazione di $G$ con $k - 1$ colori.)
5. Deduci che per ogni $k \ge 2$ esiste un grafo senza triangoli con numero cromatico $k$.
:::

## Parliamone

- L'algoritmo goloso guarda ogni vertice una sola volta e non cambia mai un colore. Discuti che cosa si guadagna e che cosa si perde con questa regola, prendendo come esempio il grafo a corona della @fig:greedy-order.
- Il teorema dei quattro colori fu dimostrato per la prima volta con l'aiuto di un computer. Alcuni matematici non accettarono la dimostrazione all'epoca. Discuti che cosa rende convincente per te una dimostrazione, e se la verifica in un assistente di dimostrazione cambi la risposta.
- Un orario scolastico è un problema di colorazione. Trova un altro problema di pianificazione che è un problema di colorazione, e indica quali sono i vertici, gli archi e i colori.
