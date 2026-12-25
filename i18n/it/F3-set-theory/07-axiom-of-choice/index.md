---
title: L'assioma della scelta, il lemma di Zorn e il teorema del buon ordinamento
source: content/F3-set-theory/07-axiom-of-choice/index.md
source_hash: "d605da97"
translator: agent
reviewed_by: ""
---

Quattro enunciati sembrano diversi. Ogni famiglia di insiemi non vuoti ha una funzione che sceglie un punto da ogni insieme. Ogni insieme ha un buon ordinamento. Ogni ordine parziale in cui ogni catena ha un maggiorante ha un elemento massimale. Due qualsiasi insieme hanno grandezze confrontabili. Rispetto agli assiomi di ZF, questi quattro enunciati sono equivalenti: da uno di essi si possono dimostrare gli altri tre. La @fig:cho-opening mostra le frecce che questo capitolo dimostra.

::: figure fig:cho-opening {fig=f3-cho-opening width=0.8}
L'assioma della scelta, il teorema del buon ordinamento, il lemma di Zorn e la confrontabilità degli insiemi. Ogni freccia è un'implicazione in ZF, con la sezione che la dimostra. Un percorso di frecce porta da ogni riquadro a ogni altro riquadro, quindi i quattro enunciati sono equivalenti.
:::

Il Capitolo 1 ha enunciato l'assioma della scelta insieme agli altri assiomi di ZFC (@def:zfc-choice). Questo capitolo ne presenta le forme equivalenti e gli usi. Il teorema del buon ordinamento di Zermelo segue dalla scelta mediante una ricorsione transfinita, e il teorema di Hartogs del Capitolo 6 fa terminare la ricorsione. Il lemma di Zorn segue nello stesso modo. Il lemma di Zorn è la forma che usa più spesso l'algebra: dà un ordine totale che estende un ordine parziale, un insieme indipendente massimale in un grafo e una base di ogni spazio vettoriale. Le ultime sezioni esaminano forme più deboli della scelta, ciò che dimostrano, e Mathlib, dove la scelta è un assioma della logica.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare l'assioma della scelta come funzione di scelta, come prodotto non vuoto, come inversa destra di una suriezione e come insieme che interseca ogni insieme di una famiglia disgiunta esattamente una volta;
- dimostrare il teorema del buon ordinamento e il lemma di Zorn dall'assioma della scelta, mediante ricorsione transfinita;
- dimostrare che scelta, buon ordinamento, lemma di Zorn e confrontabilità sono equivalenti in ZF;
- usare il lemma di Zorn, il lemma di Tukey e il principio di massimalità di Hausdorff per dimostrare che esistono oggetti massimali;
- calcolare un'estensione lineare e una catena massimale di un insieme parzialmente ordinato finito, con l'@alg:cho-linear-extension e l'@alg:cho-maximal-chain;
- dire che cosa dimostrano la scelta numerabile e la scelta dipendente, e dove una dimostrazione effettua infinite scelte;
- leggere gli enunciati di Mathlib `Classical.choice`, `zorn_le`, `zorn_subset` e `Function.Embedding.total`.

## Prerequisiti

Ti servono gli ordini parziali e totali, i maggioranti e gli elementi massimali del Capitolo 6 di F1 (@def:partial-order, @def:total-order, @def:upper-bound, @def:maximal-element), e le inverse destre del Capitolo 5 di F1 (@def:left-inverse). Ti servono l'assioma della scelta del Capitolo 1 (@def:zfc-choice), i buoni ordinamenti e gli ordinali del Capitolo 3 (@def:wo-well-order, @thm:wo-ordinal-type), la ricorsione transfinita del Capitolo 4 (@thm:tfr-recursion), e il teorema di Hartogs e i cardinali del Capitolo 6 (@thm:crd-hartogs, @def:crd-cardinal).
