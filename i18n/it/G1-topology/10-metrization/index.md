---
title: Teoremi di metrizzazione
source: content/G1-topology/10-metrization/index.md
source_hash: "d2c7a669"
translator: agent
reviewed_by: ""
---

Una metrica induce una topologia: gli insiemi aperti sono le unioni di palle aperte. In questo capitolo affrontiamo il problema inverso. Dato uno spazio topologico, c'è una metrica le cui palle danno quella topologia? Gli insiemi aperti devono allora avere le stesse qualità che hanno in uno spazio metrico: ogni punto ha una base di intorni numerabile fatta di palle una dentro l'altra, come nella @fig:metz-opening, e insiemi chiusi disgiunti hanno intorni disgiunti.

::: figure fig:metz-opening {fig=g1-metz-opening width=0.9}
(a) In uno spazio metrico le palle $B(x, 2^{-n})$ formano una base di intorni numerabile in $x$, e ogni aperto $U$ che contiene $x$ ne contiene una. (b) La retta di Sorgenfrey ha la base numerabile $[x, x + 2^{-n})$ in ogni punto, ma la sua topologia non viene da nessuna metrica.
:::

La Sezione 1 elenca le proprietà che deve avere uno spazio metrizzabile e mostra spazi che non le hanno. La Sezione 2 dimostra il teorema di Urysohn: uno spazio regolare con base numerabile è metrizzabile. La Sezione 3 tratta i prodotti. Le Sezioni 4 e 5 vanno oltre le basi numerabili. Introducono le famiglie localmente finite e gli spazi paracompatti, dimostrano il teorema di A. H. Stone (gli spazi metrici sono paracompatti) ed enunciano il teorema di Nagata e Smirnov, che caratterizza gli spazi metrizzabili.

## Obiettivi

Dopo questo capitolo saprai:

- dire quali proprietà ha uno spazio metrizzabile e usarle per dimostrare che uno spazio non è metrizzabile;
- dimostrare il teorema di metrizzazione di Urysohn con un'immersione nel cubo $[0, 1]^{\mathbb{N}}$;
- scrivere una metrica per un prodotto numerabile di spazi metrici e dimostrare che un prodotto non numerabile non è metrizzabile;
- dimostrare che uno spazio di Hausdorff paracompatto è normale e che uno spazio metrico è paracompatto;
- enunciare i teoremi di metrizzazione di Nagata e Smirnov, Bing e Smirnov e usare la retta lunga per mostrare che la paracompattezza è necessaria.

## Prerequisiti

Da N3 ti servono gli spazi metrici, la compattezza negli spazi metrici e il cubo di Hilbert (@thm:cpt-sequential-equivalence, @def:cpt-hilbert-cube). Dal Capitolo 6 ti servono gli assiomi di numerabilità e di separazione (@def:sax-first-countable, @def:sax-second-countable, @def:sax-regular, @def:sax-normal, @thm:sax-second-countable, @thm:sax-lindelof-normal, @thm:sax-metric-normal). Dai Capitoli 7 e 9 ti servono il lemma di Urysohn, l'immersione in un cubo e il teorema di Tychonoff (@thm:ury-urysohn, @thm:ury-cube-embedding, @thm:tych-tychonoff).
