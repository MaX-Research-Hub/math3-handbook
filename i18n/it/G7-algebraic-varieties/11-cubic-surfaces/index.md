---
title: Superfici cubiche e le loro 27 rette
source: content/G7-algebraic-varieties/11-cubic-surfaces/index.md
source_hash: "1abb2147"
translator: agent
reviewed_by: ""
---

Quante rette possono stare su una superficie curva? Una sfera non ne contiene nessuna, e un cono ne contiene infinite. Nel 1849 Cayley e Salmon scoprirono che per equazioni di grado tre la risposta è un numero fisso: ogni superficie cubica liscia sui numeri complessi contiene esattamente 27 rette (@fig:cubs-clebsch).

::: figure fig:cubs-clebsch {fig=g7-cubs-clebsch width=0.72}
Un pezzo di una superficie cubica, la superficie diagonale di Clebsch, con le sue 27 rette. Su questa superficie tutte e 27 le rette sono reali. La superficie continua fuori dalla sfera, e anche le rette. L'equazione è nella @sec:cubs-real.
:::

## Obiettivi

Dopo questo capitolo potrai:

- trovare tutte le rette su una data superficie cubica, partendo da una di queste, e dire perché una superficie liscia ne ha esattamente 27;
- descrivere le rette per un punto e i piani che incontrano una superficie cubica liscia in tre rette;
- parametrizzare una superficie cubica liscia a partire da due rette sghembe;
- passare da una superficie cubica liscia a sei punti del piano, e viceversa;
- stabilire nella notazione di Schläfli quali delle 27 rette si incontrano, e contare piani tritangenti, bisestuple e simmetrie;
- trovare le rette reali e i punti speciali delle superfici di Fermat, Clebsch e Cayley, e contare i punti su un campo finito.

## Prerequisiti

Da questo libro servono:

- Capitolo 2: applicazioni proiettive, rette e coniche nel piano, la conica per cinque punti.
- Capitolo 3: morfismi, prodotti di spazi proiettivi e applicazioni [[birational-equivalence|birazionali]].
- Capitolo 4: la dimensione delle fibre di un morfismo (@thm:vdim-fibres), solo per l'@exr:cubs-four-parameters.
- Capitolo 5: lo spazio tangente proiettivo e le forme lisce (@prop:tspc-smooth-form).
- Capitolo 6: una curva piana senza fattori ripetuti ha solo un numero finito di punti singolari (@prop:pcrv-finite-singular), solo per il @chk:cubs-points.
- Capitolo 7: il teorema di Bézout per le coniche (@sec:cubs-six-points, solo quello).
- Capitolo 9: lo [[blow-up-at-point|scoppiamento]] di un punto e le classi di curve nel piano con punti scoppiati (@sec:cubs-six-points e @sec:cubs-configuration, solo quelli).
- Capitolo 10: ogni superficie cubica contiene una retta (@thm:grsm-lines-surfaces).

Da A3 serve l'azione di un gruppo su un insieme finito.
