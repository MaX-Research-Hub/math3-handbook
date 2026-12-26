---
title: Assiomi di numerabilità e di separazione
source: content/G1-topology/06-countability-separation/index.md
source_hash: "d354ba50"
translator: agent
reviewed_by: ""
---

Uno spazio metrico ha due qualità che uno spazio topologico può non avere. Ogni punto ha le sue palle di raggio $1/n$, che sono numerabili, e due insiemi chiusi disgiunti stanno in aperti disgiunti. La @fig:sax-opening mostra tre passi del secondo tipo: due punti, un punto e un insieme chiuso, e due insiemi chiusi, ogni volta in aperti disgiunti.

::: figure fig:sax-opening {fig=g1-sax-opening width=0.95}
Tre proprietà di separazione. A sinistra: due punti $x$ e $y$ in aperti disgiunti, come in uno spazio di Hausdorff. Al centro: un punto $x$ e un insieme chiuso $F$ in aperti disgiunti, come in uno spazio regolare. A destra: due insiemi chiusi disgiunti $F$ e $G$ in aperti disgiunti, come in uno spazio normale.
:::

In questo capitolo diamo un nome a queste proprietà e le confrontiamo. Gli assiomi di numerabilità chiedono famiglie numerabili di aperti: attorno a ogni punto, per tutta la topologia, oppure dentro ogni ricoprimento aperto. Gli assiomi di separazione chiedono aperti che tengano separati punti e insiemi chiusi. Gli spazi metrici soddisfano tutti gli assiomi di separazione, e per loro gli assiomi di numerabilità sono quasi equivalenti. In generale si separano, e la retta di Sorgenfrey, il piano di Sorgenfrey e il piano di Moore mostrano come. Il capitolo si chiude con una tabella di quindici spazi e dieci proprietà, che puoi usare come guida agli esempi del volume.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se uno spazio soddisfa il primo e il secondo assioma di numerabilità, la separabilità e la proprietà di Lindelöf, e usare le successioni in uno spazio primo numerabile;
- enunciare gli assiomi $T_0$, $T_1$, di Hausdorff, di regolarità e di normalità, e metterli in ordine di forza;
- dimostrare che gli spazi compatti di Hausdorff, glgli spazi di Lindelöf regolari, gli spazi metrici e gli insiemi ben ordinati sono normali;
- riconoscere quali assiomi passano ai sottospazi e ai prodotti;
- usare il lemma di Jones per dimostrare che il piano di Sorgenfrey e il piano di Moore non sono normali;
- trovare nella tabella della @sec:sax-table uno spazio con le proprietà che ti servono.

## Prerequisiti

Da N3 ti servono gli spazi metrici separabili e la separazione di insiemi chiusi in uno spazio metrico (@def:mtop-separable, @exr:mtop-countable-base, @cor:mcont-closed-sets). Da F1 e F3 ti servono il teorema di Cantor e il cardinale $\mathfrak{c} = 2^{\aleph_0}$ (@thm:cantor-power-set, @prop:crd-continuum), e il primo ordinale non numerabile (@sec:wo-countable). Dai Capitoli da 1 a 5 ti servono basi, chiusure, convergenza, topologia d'ordine, sottospazi, prodotti, spazi compatti e spazi di Hausdorff (@def:tsp-basis, @def:tsp-closure, @def:tsp-convergence, @def:tsp-order-topology, @def:spq-subspace, @def:spq-product, @def:tcpt-compact, @def:tcpt-hausdorff).
