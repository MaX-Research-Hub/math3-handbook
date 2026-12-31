---
title: Complessi CW e classificazione delle superfici
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/index.md
source_hash: "163b2135"
translator: agent
reviewed_by: ""
---

Parti da un punto. Incolla due archi, con tutti i loro estremi nel punto, e ottieni la figura a otto. Incolla un quadrato lungo il laccio $a b a^{-1} b^{-1}$, e ottieni il toro (@fig:cw-opening). Ogni passo incolla un disco di una dimensione in più lungo il suo bordo. Sfere, spazi proiettivi, grafi e tutte le superfici chiuse sono costruiti in questo modo. Questo capitolo rende precisa questa idea come complesso CW. Poi usa parole di poligoni per elencare tutte le superfici chiuse e dimostra che due superfici diverse dell'elenco non sono mai omeomorfe.

::: figure fig:cw-opening {fig=g5-cw-opening width=0.95}
Il toro dalle sue celle. (a) Un punto $v$, lo $0$-scheletro. (b) Due lati $a$ e $b$ con gli estremi in $v$, lo $1$-scheletro, che è la figura a otto. (c) Un quadrato attaccato lungo $a b a^{-1} b^{-1}$, che dà il toro.
:::

Il conteggio alternato delle celle, qui $1 - 2 + 1 = 0$, e l'orientabilità decidono quale superficie chiusa è uno spazio.

La Sezione 5.1 attacca celle e con queste costruisce le sfere. La Sezione 5.2 definisce i complessi CW, i loro scheletri e sottocomplessi, e dà le celle degli spazi proiettivi reale e complesso. La Sezione 5.3 dimostra che un insieme compatto incontra solo un numero finito di celle, che le coppie CW hanno la proprietà di estensione dell'omotopia e che $S^\infty$ è contraibile. La Sezione 5.4 legge una presentazione del gruppo fondamentale dalle celle. La Sezione 5.5 trasforma parole di poligoni in superfici chiuse e introduce la somma connessa. La Sezione 5.6 dimostra la classificazione delle superfici chiuse per taglio e incollaggio. La Sezione 5.7 la confronta con il genere delle superfici differenziabili.

## Obiettivi

Dopo questo capitolo potrai:

- costruire spazi attaccando celle e riconoscere il risultato con un'applicazione dalle celle;
- esporre la definizione di complesso CW, con i suoi scheletri, le applicazioni caratteristiche e i sottocomplessi, e dare strutture cellulari su sfere, spazi proiettivi e prodotti;
- usare la finitezza degli insiemi compatti e la proprietà di estensione dell'omotopia delle coppie CW;
- scrivere una presentazione del gruppo fondamentale di un complesso CW dalle sue celle;
- calcolare la caratteristica di Eulero e il tipo di una parola di un poligono, a mano e con il pacchetto Go `surfaces`;
- ridurre una parola alla sua forma normale per taglio e incollaggio, e identificare la sua superficie;
- decidere se due superfici chiuse sono omeomorfe.

## Prerequisiti

Dal Capitolo 3 ti servono grafi e alberi massimali (@def:svk-graph, @lem:svk-maximal-tree, @thm:svk-graph-free), [[cell-attachment|attaccare una cella]] e il suo effetto sul gruppo (@thm:svk-attach-cell, @prop:svk-higher-cells), e i gruppi delle superfici con le loro abelianizzazioni (@prop:svk-surfaces, @cor:svk-abelianization-distinguishes). Dal Capitolo 2 ti servono l'invarianza per omotopia (@thm:fgrp-homotopy-invariance) e i gruppi della circonferenza e delle sfere (@thm:fgrp-circle, @prop:fgrp-sphere). Dal Capitolo 1 ti servono la proprietà di estensione dell'omotopia del disco (@thm:htpy-disc-hep), le omotopie sui quozienti (@lem:htpy-quotient-product) e la contrazione di un sottospazio contraibile (@thm:htpy-collapse). Da G1 ti servono [[quotient-topology|spazi quoziente]] e spazi di aggiunzione (@thm:spq-quotient-universal, @def:spq-adjunction), la topologia finale (@def:tmap-final), gli insiemi compatti negli spazi di Hausdorff (@thm:tcpt-compact-closed, @thm:tcpt-homeomorphism) e [[topological-manifold|varietà]] (@def:ury-manifold).
