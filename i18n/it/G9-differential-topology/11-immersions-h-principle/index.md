---
title: Immersioni, h-principio ed eversione della sfera
source: content/G9-differential-topology/11-immersions-h-principle/index.md
source_hash: "7b5a5b8f"
translator: agent
reviewed_by: ""
---

Dipingi di rosso il lato esterno di una sfera e di blu quello interno. Ora fai muovere la sfera nello spazio. Può attraversare se stessa, ma deve restare liscia e non deve mai avere una piega o uno spigolo vivo. Riesci a portare fuori il lato blu? Con una circonferenza nel piano è impossibile, e una breve dimostrazione con un intero lo mostra. Con la sfera è possibile, ma i primi tentativi falliscono. La @fig:hpri-opening mostra ciò che resta se spingi due metà l'una attraverso l'altra.

::: figure fig:hpri-opening {fig=g9-hpri-opening width=1.0}
Due tentativi che falliscono. (a) Una circonferenza le cui parti superiore e inferiore vengono spinte l'una attraverso l'altra. Restano due lacci piccoli, che dovrebbero stringersi in punti prima che la curva torni a essere una circonferenza. (b) Una sfera le cui metà vengono spinte l'una attraverso l'altra, aperta. Il lato rosso ora è dentro, ma un laccio stretto percorre tutto l'equatore.
:::

La prima dimostrazione è nata da un teorema generale, non da una figura. Il teorema dice che le immersioni in una varietà di dimensione maggiore sono flessibili: se non c'è ostruzione nell'algebra lineare delle derivate, allora non c'è nessuna ostruzione. Questo capitolo dimostra il teorema con la corrugazione. Piccole onde rapide danno alla superficie le pendenze che vogliamo, e non spostano lontano nessun punto. Alla fine scriviamo anche una formula per un'eversione della sfera, e un programma verifica che non ha pieghe.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare il numero di rotazione di una curva chiusa e decidere se due curve nel piano sono regolarmente omotope;
- descrivere una condizione sulle derivate prime come relazione, e distinguere le soluzioni formali dalle soluzioni;
- trovare un laccio liscio in un aperto con un punto iniziale dato e una media data;
- corrugare un'applicazione in una direzione e limitare la variazione dell'applicazione e delle sue derivate;
- decidere se una relazione è ampia e dimostrare l'h-principio per le relazioni aperte ampie;
- classificare le immersioni con omomorfismi di fibrati iniettivi e dimostrare che la sfera si può girare al rovescio;
- nominare altri problemi flessibili, e uno che non lo è;
- dimostrare con l'aritmetica degli intervalli che una famiglia di applicazioni non ha pieghe.

## Prerequisiti

Da G4 ti servono [[immersion|immersioni]] e [[submersion|submersioni]] (@def:sie-immersion, @def:sie-submersion), [[smooth-homotopy|omotopie lisce]] (@def:pou-smooth-homotopy), [[smooth-partition-of-unity|partizioni dell'unità]] (@thm:pou-partition-exists) e [[bundle-homomorphism|omomorfismi di fibrati]]. Da G5 ti serve il sollevamento di un cammino sulla retta reale (@prop:fgrp-path-lifting), il [[loop-degree|grado di un laccio]] (@def:fgrp-loop-degree) e [[covering-map|rivestimenti]]. Dal Capitolo 1 ti servono gli embedding chiusi in $\mathbb{R}^K$ (@thm:msrd-whitney), e dal Capitolo 2 i getti (@def:trnv-jet) e l'approssimazione di applicazioni continue con applicazioni lisce (@thm:trnv-whitney-approximation). I Capitoli 3-8 non servono.

Se studi senza un corso, leggi le sezioni dalla @sec:hpri-opening alla @sec:hpri-immersions in ordine: sono il percorso principale. Una prima volta puoi prendere per buono il @lem:hpri-loop e la parte globale della dimostrazione del @thm:hpri-ample, e tornarci dopo aver visto l'eversione nella @sec:hpri-immersions. La @sec:hpri-flexible e la @sec:hpri-computing possono aspettare, e non dipendono l'una dall'altra.
