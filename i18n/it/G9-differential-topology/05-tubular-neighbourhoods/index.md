---
title: Intorni tubolari
source: content/G9-differential-topology/05-tubular-neighbourhoods/index.md
source_hash: "dcdd8503"
translator: agent
reviewed_by: ""
---

Taglia una striscia di carta e unisci i suoi estremi. Con un mezzo giro ottieni un nastro di Möbius, senza un giro ottieni un anello. La @fig:tubn-opening mostra tutti e due, con la curva mediana. Ora leggi le figure nella direzione opposta: prendi una curva su una superficie e guarda solo una striscia sottile attorno ad essa. Che cosa sa la striscia della superficie, riesci a farla scorrere in un altro punto e che cosa puoi costruire se tagli lungo il bordo e incolla di nuovo?

::: figure fig:tubn-opening {fig=g9-tubn-opening width=0.95}
Due strisce attorno a una curva chiusa. (a) Un anello. Il suo bordo è fatto dalle due circonferenze. (b) Un nastro di Möbius. Il suo bordo è una circonferenza, che compie due giri.
:::

Questo capitolo costruisce gli strumenti per tagliare e incollare. Una sottovarietà ha un intorno che è una copia del suo fibrato normale. Un movimento di una sottovarietà compatta si prolunga a un movimento della varietà intera. Perciò un tubo, un collare e un disco incorporato sono ognuno unico a meno di un simile movimento. Per questo motivo le varietà incollate, i doppi e le somme connesse sono ben definiti.

## Obiettivi

Dopo questo capitolo potrai:

- trovare un tubo attorno a una sottovarietà e scrivere una sottovarietà con fibrato normale banale come insieme di livello;
- prolungare un'isotopia alla varietà intera e usarlo per dimostrare che due sottovarietà hanno complementari diffeomorfi;
- incollare due varietà lungo i loro bordi e decidere quali applicazioni di incollaggio danno lo stesso risultato;
- calcolare l'omologia di una somma connessa e dire quando le orientazioni dei pezzi contano;
- arrotondare un angolo di un prodotto di due varietà con bordo;
- dimostrare che una submersione propria è un fibrato e trovare il motivo se una data submersione non lo è;
- calcolare il raggio massimo di un tubo dalle curvature e dai colli di bottiglia e limitarlo con un programma.

## Prerequisiti

Dal Capitolo 1 ti serve il teorema di embedding di Whitney (@thm:msrd-whitney). Dal Capitolo 2 ti servono la retrazione su una sottovarietà (@lem:trnv-retraction) e il tubo di una sottovarietà compatta (@lem:trnv-compact-tube), e dal Capitolo 3 le curve a un lato (@prop:mint-one-sided). Da G4 ti servono il [[normal-bundle|fibrato normale]] e i [[tubular-neighbourhood|tubi]] in $\mathbb{R}^N$ (@thm:vbd-tubular), il [[flow-of-vector-field|flusso]] di un campo vettoriale (@thm:vff-fundamental-flows) e le [[smooth-partition-of-unity|partizioni dell'unità]] (@thm:pou-partition-exists). Da G5 ti servono i [[homology-group|gruppi di omologia]] con la successione di Mayer e Vietoris (@thm:exc-mayer-vietoris) e la [[connected-sum|somma connessa]] di superfici. Due esercizi usano il teorema di Poincaré e Hopf e i numeri di allacciamento dal Capitolo 4.
