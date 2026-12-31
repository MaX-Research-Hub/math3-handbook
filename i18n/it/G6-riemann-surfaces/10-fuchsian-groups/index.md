---
title: Superfici iperboliche e gruppi fuchsiani
source: content/G6-riemann-surfaces/10-fuchsian-groups/index.md
source_hash: "df3a2ca2"
translator: agent
reviewed_by: ""
---

Quasi ogni superficie di Riemann è un quoziente del disco per un gruppo di automorfismi. Questo capitolo studia questi gruppi. Una tassellazione del disco con copie di un poligono (@fig:fuch-opening) mostra un gruppo: i suoi elementi spostano le piastrelle, e una piastrella con i lati incollati è la superficie. Gli angoli della piastrella determinano l'area e il genere. Gli stessi metodi si applicano al gruppo modulare e ai suoi sottogruppi, i cui quozienti sono le curve modulari.

::: figure fig:fuch-opening {fig=g6-fuch-opening width=0.75}
La tassellazione del disco con ottagoni regolari con angoli $\frac{\pi}{4}$. Tutti gli ottagoni sono congruenti nella metrica iperbolica. L'ottagono ombreggiato con i lati incollati è una superficie di genere $2$.
:::

La Sezione 10.1 calcola le aree dei poligoni e costruisce l'ottagono. La Sezione 10.2 definisce i gruppi fuchsiani. La Sezione 10.3 trova una piastrella per ogni gruppo, e la Sezione 10.4 un gruppo per ogni poligono con gli angoli giusti. La Sezione 10.5 calcola l'area di una piastrella e trova quella minima. La Sezione 10.6 trasforma i quozienti in superfici di Riemann e calcola il genere delle curve modulari. La Sezione 10.7 si chiede quante superfici di genere $g$ esistono. La Sezione 10.8 è un collegamento con le forme modulari, e la Sezione 10.9 con le tassellazioni di G2.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare l'area di un poligono geodetico a partire dai suoi angoli;
- determinare il tipo di un elemento di $\operatorname{PSL}(2, \mathbb{R})$ e spiegare che cos'è un gruppo discreto;
- trovare domini di Dirichlet e ridurre un punto al dominio modulare a mano e con il pacchetto Go `fuchsian`;
- usare il teorema di Poincaré per dimostrare che un poligono con un accoppiamento dei lati è una piastrella;
- calcolare l'area dalla segnatura e dimostrare con essa la disuguaglianza di Hurwitz;
- calcolare il genere di una curva modulare;
- descrivere l'insieme di tutti i tori e contare i parametri delle superfici di genere superiore.

## Prerequisiti

Da questo volume servono la metrica iperbolica e l'elenco dei quozienti (@prop:unfm-hyperbolic-metric, @thm:unfm-quotients), la formula di Riemann-Hurwitz (@thm:brc-riemann-hurwitz), l'elenco dei casi per la disuguaglianza di Hurwitz (@thm:brc-hurwitz-bound) e il teorema di Riemann-Roch per i gradi grandi (@prop:rroc-large-degree). Da N5 servono i tipi di applicazioni di Möbius (@thm:conf-types) e l'invariante $j$ con i suoi reticoli (@def:ell-j-invariant, @prop:ell-similar-lattices). Da G5 servono le applicazioni di rivestimento e i sollevamenti (@cor:covr-simply-connected-lift) e le superfici incollate da poligoni (@prop:svk-surfaces, @thm:cw-classification). Un esercizio, @exr:fuch-klein-modular, usa anche il Capitolo 8 (@prop:acrv-genus-three).
