---
title: "Gruppi delle classi di applicazioni"
source: content/G17-geometric-group-theory/10-mapping-class-groups/index.md
source_hash: "a9be1aa0"
translator: agent
reviewed_by: ""
---

Taglia una cintura lungo la sua linea mediana, ruota una metà di un giro completo e riincolla. Ogni punto dei bordi torna esattamente al suo posto, ma una linea tracciata attraverso la cintura ora le gira attorno una volta (@fig:mcgs-opening). Riesci ad annullare questo twist facendo scorrere i punti della cintura, mentre i bordi restano fissi?

::: figure fig:mcgs-opening {fig=g17-mcgs-opening width=1.0}
Un anello con tre segmenti dalla circonferenza interna a quella esterna, e le loro immagini con un twist. Chi cammina lungo un segmento gira a sinistra sulla circonferenza centrale colorata, fa un giro completo e poi prosegue.
:::

La risposta è no, e un numero intero lo dimostra. Per ogni superficie gli omeomorfismi formano un gruppo se ne consideriamo due uguali quando uno si può deformare nell'altro. Questo è il *gruppo delle classi di applicazioni*. Per il toro è $\mathrm{SL}(2, \mathbb{Z})$. Per genere maggiore studiamo gli elementi attraverso quello che fanno alle curve.

## Obiettivi

Dopo questo capitolo potrai:

- contare le intersezioni che due curve su una superficie non possono evitare;
- calcolare con i twist di Dehn, come applicazioni, come parole e come matrici;
- dimostrare che un numero finito di twist genera il gruppo;
- dimostrare che un grafo di archi è iperbolico;
- decidere dalla sua traccia che cosa fa una classe di applicazioni del toro.

## Prerequisiti

Dal Capitolo 1 servono i gruppi di matrici intere (@prop:wmet-integer-matrices), dal Capitolo 4 gli spazi iperbolici (@def:hypg-hyperbolic), il lemma del ping-pong (@lem:hypg-ping-pong) e il @cor:hypg-no-plane, e dal Capitolo 6 la struttura di $\mathrm{SL}(2, \mathbb{Z})$ (@thm:bsth-sl2). Da G5 usiamo i rivestimenti (@thm:covr-lifting-criterion, @thm:covr-universal), la classificazione delle superfici chiuse (@cor:cw-distinct-surfaces) e la prima omologia (@thm:shom-hurewicz).

I prodotti di applicazioni si leggono da destra a sinistra: $fg$ significa prima $g$, poi $f$. Tutte le superfici sono orientate, e nelle figure l'orientamento è quella della pagina. Le curve sono *docili*: vicino a ogni suo punto una curva assomiglia a una retta, e vicino a un incrocio due curve assomigliano a due rette.
