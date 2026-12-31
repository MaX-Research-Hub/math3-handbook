---
title: Sfere esotiche
source: content/G9-differential-topology/10-exotic-spheres/index.md
source_hash: "df95b53d"
translator: agent
reviewed_by: ""
---

Hai due varietà lisce e qualcuno ti dà un omeomorfismo tra loro. Esiste sempre anche un diffeomorfismo? Per curve e superfici la risposta è sì. Per la sfera di dimensione $7$ è no. Come puoi dimostrare che qualcosa di così flessibile come un diffeomorfismo non esiste, quando tutti gli strumenti della topologia dicono che le due varietà sono la stessa? La @fig:exot-opening mostra la prima difficoltà.

::: figure fig:exot-opening {fig=g9-exot-opening width=1.0}
Una sfera topologica con due reti di coordinate. (a) Le coordinate solite. (b) Coordinate che ruotano quando attraversano l'equatore, e la rotazione ha uno spigolo lì. Sulla 2-sfera un omeomorfismo ripara questo. Su $S^7$ esistono atlanti che nessun omeomorfismo ripara.
:::

La dimostrazione usa quasi tutto ciò che c'è in questo libro: fibrati, una funzione di Morse con due punti critici, varietà incollate lungo un bordo, la segnatura e il teorema dell'h-cobordismo. Un fatto viene da fuori, il teorema della segnatura in dimensione $8$. Afferma che una certa combinazione di interi è divisibile per $7$. Per le varietà di Milnor non lo sarebbe.

Dopo la dimostrazione ci chiediamo quante sfere esotiche esistano. Le sfere di omotopia di una dimensione formano un gruppo, e in dimensione $7$ ha $28$ elementi.

Se studi senza un corso, leggi prima dalla @sec:exot-opening alla @sec:exot-invariant: contengono una dimostrazione completa dell'esistenza delle sfere esotiche, a parte il riquadro dei fatti sulle classi di Pontryagin. Puoi saltare la dimostrazione della @prop:exot-p1-bundle all'inizio. La @sec:exot-plumbing è una seconda dimostrazione con un'altra varietà. La @sec:exot-group richiede il Capitolo 9 e può aspettare, così come la sua dimostrazione del @lem:exot-sum-cobordism. La @sec:exot-table è un resoconto senza dimostrazioni e la puoi leggere in qualsiasi momento.

## Obiettivi

Dopo questo capitolo potrai:

- incollare i fibrati di Milnor su $S^4$ con i quaternioni e calcolare la loro omologia;
- dimostrare con una funzione esplicita che una varietà di questo tipo è omeomorfa a $S^7$;
- spiegare come il teorema della segnatura esclude un diffeomorfismo con $S^7$ e calcolare il numero modulo $7$;
- fare il plumbing di fibrati in dischi lungo un albero e leggere l'omologia del bordo da una matrice;
- sommare sfere di omotopia e dimostrare che formano un gruppo;
- descrivere una sfere di omotopia con un diffeomorfismo di una sfera di dimensione inferiore;
- leggere la tabella degli ordini di questi gruppi e calcolare la parte che deriva dai numeri di Bernoulli;
- dire che cosa si sa e che cosa è aperto sulle strutture lisce delle sfere.

## Prerequisiti

Dal Capitolo 9 ti servono le sfere di omotopia e gli h-cobordismi (@def:hcob-homotopy-sphere, @prop:hcob-homology-form, @thm:hcob-poincare, @cor:hcob-diffeomorphic). Dal Capitolo 8 ti serve il teorema della segnatura come è enunciato lì (@eq:cobd-l-genus). Dal Capitolo 7 ti servono i manici (@lem:hndl-side), la decomposizione duale (@prop:hndl-dual), la forma di intersezione di una varietà con bordo (@def:hndl-form-boundary, @prop:hndl-radical) e la matrice $E_8$ (@ex:hndl-e8). Dal Capitolo 6 ti serve il teorema di Reeb (@thm:mrse-reeb). Dal Capitolo 5 ti servono l'incollaggio e il teorema del disco (@prop:tubn-gluing, @thm:tubn-disc) e le somme connesse (@thm:tubn-connected-sum). Dal Capitolo 4 ti servono i numeri di Eulero (@def:oint-euler-number). Da G5 ti servono la coomologia con prodotti e la dualità (@thm:cup-kunneth, @thm:pdual-duality) e la successione di Mayer-Vietoris (@thm:exc-mayer-vietoris). Da G4 ti servono i fibrati vettoriali da applicazioni di incollaggio (@thm:vbd-cocycle).
