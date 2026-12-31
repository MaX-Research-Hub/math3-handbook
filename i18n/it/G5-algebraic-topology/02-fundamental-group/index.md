---
title: Il gruppo fondamentale
source: content/G5-algebraic-topology/02-fundamental-group/index.md
source_hash: "71e2f0cb"
translator: agent
reviewed_by: ""
---

Metti un elastico sulla superficie di una ciambella e fallo scivolare, ma tienilo sulla superficie. Un elastico piccolo attorno a un punto della superficie si riduce a un punto. Un elastico attorno al tubo, il meridiano, sembra non ridursi, e un elastico che avvolge una volta il foro, la longitudine, sembra non trasformarsi nel meridiano. La @fig:fgrp-opening mostra i tre elastici. Questo capitolo trasforma queste osservazioni in teoremi. Associa a uno spazio e a un punto un gruppo, il gruppo fondamentale, i cui elementi sono i lacci nel punto a meno di deformazione. Per il toro il gruppo è $\mathbb{Z}^2$, e il meridiano e la longitudine sono due suoi generatori.

::: figure fig:fgrp-opening {fig=g5-fgrp-opening width=0.95}
Tre lacci sul toro. (a) Un piccolo laccio $c$ vicino al punto base $x_0$ si riduce al punto $x_0$. (b) Il meridiano $a$ avvolge una volta il tubo. (c) La longitudine $b$ avvolge una volta il foro della ciambella. Né $a$ né $b$ si riducono a un punto sulla superficie, e $a$ non si deforma in $b$.
:::

La Sezione 2.1 espone il problema e richiama i cammini. La Sezione 2.2 definisce l'omotopia di cammini con estremi fissi, e la Sezione 2.3 mostra che le classi di lacci formano un gruppo, che cambia solo a meno di isomorfismo quando si sposta il punto base. La Sezione 2.4 mostra che le applicazioni inducono omomorfismi e che spazi omotopicamente equivalenti hanno gruppi isomorfi. La Sezione 2.5 calcola il gruppo della circonferenza sollevando i lacci alla retta reale, e con esso il gruppo del toro. Si conclude con due programmi che calcolano il grado di un laccio poligonale. La Sezione 2.6 trae le prime conseguenze. Non esiste una retrazione del disco sul suo bordo, e il teorema del punto fisso di Brouwer vale nel piano. Il teorema fondamentale dell'algebra e il teorema di Borsuk-Ulam per la sfera $S^2$ ne seguono. La Sezione 2.7 collega il grado di un laccio al numero di avvolgimento di N2.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere omotopie di cammini con formule e dimostrare le leggi del gruppo dei lacci per riparametrizzazione;
- calcolare i gruppi fondamentali degli insiemi convessi, della circonferenza, del toro, del piano privato dell'origine e delle sfere;
- usare gli omomorfismi indotti per dimostrare che un'applicazione non esiste, come per una retrazione del disco sulla circonferenza;
- calcolare il grado di un laccio poligonale con passi angolari e intersezioni con segno, a mano e con il pacchetto Go `winding`.

## Prerequisiti

Dal Capitolo 1 ti servono [[homotopy-rel|omotopie relative a un sottospazio]] (@def:htpy-rel), [[homotopy-equivalence|equivalenze omotopiche]] e [[contractible-space|spazi contraibili]] (@def:htpy-equivalence, @def:htpy-contractible), [[topological-retraction|retrazioni]] (@def:htpy-retraction) e l'omotopia rettilinea (@prop:htpy-convex). Da G1 ti servono [[path-connected-space|spazi connessi per archi]] (@def:tcon-path-connected), la circonferenza e il toro come quozienti (@prop:spq-circle), [[product-topology|prodotti]] (@thm:spq-product-universal) e [[topological-group|gruppi topologici]] (@def:spq-topological-group). Da N3 ti servono i cammini (@def:mcon-path) e il lemma del [[lebesgue-number|numero di Lebesgue]] (@thm:cpt-lebesgue-number). Da A3 ti servono [[group|gruppi]], [[group-homomorphism|omomorfismi]] e [[group-isomorphism|isomorfismi]]. La Sezione 2.7 usa il numero di avvolgimento di N2, e nomina l'indice di N5 e il grado di un'applicazione della circonferenza di N10.
