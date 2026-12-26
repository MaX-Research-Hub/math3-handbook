---
title: Spazi topologici e basi
source: content/G1-topology/01-spaces-and-bases/index.md
source_hash: "72ab5d79"
translator: agent
reviewed_by: ""
---

In N3 un insieme di uno spazio metrico è aperto quando ogni suo punto è centro di una palla contenuta nell'insieme stesso. Questi insiemi aperti obbediscono a tre regole: l'insieme vuoto e l'intero spazio sono aperti, ogni unione di insiemi aperti è aperta e ogni intersezione finita di insiemi aperti è aperta (@thm:mtop-open-set-algebra). Molti risultati di N3, Capitolo 2 usano queste regole e mai la distanza.

::: figure fig:tsp-opening {fig=g1-tsp-opening width=0.8}
Le topologie su tre punti, a meno di un cambio di nome dei punti. La forma grigia è lo spazio intero, e ogni contorno colorato è un insieme aperto diverso dall'insieme vuoto e dallo spazio intero. Sotto ogni disegno è indicato il numero di topologie di quella forma. La somma dei nove numeri è 29.
:::

Questo capitolo prende le tre regole come assiomi. Una topologia su un insieme è una famiglia di sottoinsiemi che le obbedisce, e i suoi elementi sono gli insiemi aperti. Alcune topologie non vengono da nessuna metrica. Su un insieme finito le topologie si possono elencare e contare, come nella @fig:tsp-opening. Il capitolo definisce insiemi chiusi, chiusure, intorni e limiti di successioni in questo contesto, e mostra come una piccola famiglia di insiemi, una base o una sottobase, fissi una topologia.

## Obiettivi

Dopo questo capitolo saprai:

- verificare gli assiomi di una topologia e lavorare con le topologie discreta, indiscreta, cofinita, conumerabile e d'ordine;
- trovare la chiusura, l'interno, il bordo e i punti di accumulazione di un insieme;
- descrivere una topologia tramite i suoi insiemi chiusi, il suo operatore di chiusura, i suoi intorni o una base;
- confrontare due topologie tramite le loro basi;
- dare uno spazio in cui le successioni non bastano a trovare la chiusura di un insieme;
- contare al calcolatore le topologie su un piccolo insieme finito.

## Prerequisiti

Da N3, Capitolo 2 ti servono gli insiemi aperti e chiusi di uno spazio metrico, i punti di accumulazione, l'interno, la chiusura e il bordo, e i limiti di successioni (@def:mtop-open-set, @thm:mtop-open-set-algebra, @def:mtop-closed-set, @def:mtop-limit-point, @def:mtop-closure, @thm:mtop-closure-limits, @def:mtop-limit, @thm:mtop-closed-sequential). Da F1 ti servono i complementi e le leggi di De Morgan, gli insiemi numerabili e gli ordini totali (@def:complement, @prop:sets-de-morgan-families, @def:countable, @def:total-order). La @sec:tsp-subbases usa gli ordinali di F3, Capitolo 3 (@def:wo-ordinal, @def:wo-successor, @def:wo-limit).
