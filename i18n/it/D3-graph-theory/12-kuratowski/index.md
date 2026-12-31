---
title: Il teorema di Kuratowski
source: content/D3-graph-theory/12-kuratowski/index.md
source_hash: "3232665d"
translator: agent
reviewed_by: ""
---

Alcuni grafi possono essere disegnati nel piano senza intersezioni, altri no. Un disegno con intersezioni non risolve la questione, poiché potrebbe esistere un disegno migliore. La @fig:kur-opening mostra il cubo disegnato due volte, prima con intersezioni e poi senza. Per $K_{3,3}$ ogni disegno ha un'intersezione, come abbiamo dimostrato in D1 con la formula di Eulero.

::: figure fig:kur-opening {fig=d3-kur-opening width=1.0}
(a) Il cubo $Q_3$ disegnato come una scatola vista in prospettiva: due dei suoi archi ne intersecano altri due. (b) Lo stesso grafo disegnato come un quadrato dentro un quadrato, senza intersezioni. (c) Il grafo $K_{3,3}$, con un'intersezione cerchiata. Nessun disegno di $K_{3,3}$ evita ogni intersezione.
:::

Nel 1930 K. Kuratowski trovò la risposta completa [@kuratowski1930]. Un grafo può essere disegnato senza intersezioni esattamente quando non contiene né una suddivisione di $K_5$ né una suddivisione di $K_{3,3}$. In D1 abbiamo enunciato questo teorema senza dimostrazione. In questo capitolo lo dimostriamo, e usiamo la dimostrazione per altri risultati: un disegno con archi rettilinei e facce convesse, un test di planarità che è un algoritmo, e colorazioni di carte.

Il teorema dei quattro colori afferma che ogni grafo planare ha una colorazione con quattro colori. Le sue dimostrazioni usano un computer, e nel 2005 G. Gonthier ha verificato una dimostrazione completa con un assistente alla dimostrazione [@gonthier2008]. Il capitolo termina con questa dimostrazione formale.

## Obiettivi

Dopo questo capitolo potrai:

- lavorare con il duale di un grafo piano e con le triangolazioni piane;
- trovare suddivisioni e minori di $K_5$ e $K_{3,3}$ in un grafo, e passare da un tipo all'altro;
- dimostrare il teorema di Kuratowski e la sua forma di Wagner;
- disegnare un grafo planare 3-connesso con archi rettilinei e facce convesse con il metodo di Tutte;
- stabilire se un grafo è planare, e dare come prova un disegno oppure una suddivisione di $K_5$ o $K_{3,3}$;
- spiegare il metodo dello scaricamento per il teorema dei quattro colori;
- trovare le facce e il genere di un sistema di rotazione, e dimostrare la stima di Heawood per le colorazioni su superfici.

## Prerequisiti

Da D1 servono i [[plane-graph|grafi piani]] e i [[planar-graph|grafi planari]] (@def:plane-graph), le [[face-of-plane-graph|facce]] (@def:face) e il teorema della curva di Jordan per i poligoni (@thm:col-jordan). Servono anche la formula di Eulero (@thm:euler-formula), la stima del numero di archi (@prop:planar-edge-bound) e il teorema dei cinque colori con le [[kempe-chain|catene di Kempe]] (@thm:five-color). Da questo volume servono i grafi 3-connessi (@def:kcon-k-connected), le contrazioni con il lemma di Thomassen (@def:kcon-contraction, @thm:kcon-contractible-edge), le decomposizioni in orecchie (@def:kcon-ear-decomposition), i grafi critici (@thm:vcol-critical-degree) e il teorema di Tait (@thm:ecol-tait). La Sezione 4 usa la forma quadratica laplaciana, l'@eq:gmx-laplacian-form.

Tutti i grafi sono finiti e semplici, salvo diversa indicazione. I grafi $K_5$ e $K_{3,3}$ sono i [grafi di Kuratowski]{.idx}.
