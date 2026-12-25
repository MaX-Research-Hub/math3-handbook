---
title: "È un caso? I test di significatività"
source: content/S22-statistics/10-significance-tests/index.md
source_hash: "6a16804e"
translator: agent
reviewed_by: ""
---

Un degustatore afferma di riconoscere dal sapore se nella tazza è stato versato prima il latte o il tè. Prepariamo 8 tazze di tè, 4 di ciascun tipo, e le presentiamo al degustatore in ordine casuale. Il compito è individuare le 4 tazze in cui è stato versato prima il latte, e il degustatore le trova tutte e 4. La @fig:tst-opening mostra con quale frequenza ci riesce una persona che tira a indovinare.

::: figure fig:tst-opening {fig=s22-tst-opening width=1}
Il numero di tazze in cui è stato versato prima il latte che una persona individua tirando a indovinare, tra le 4 tazze scelte. Delle 70 scelte equiprobabili, 1 non ne trova nessuna, 16 ne trovano una, 36 ne trovano due, 16 ne trovano tre e 1 trova tutte e quattro.
:::

Una persona che tira a indovinare trova tutte e 4 le tazze in una sola scelta su 70. Quindi o il degustatore è stato fortunato, con una probabilità di circa l'1.4%, oppure il degustatore sa distinguere la differenza. Il risultato è dovuto al caso, o è qualcosa di più? Un test di significatività risponde a questa domanda con un numero, il valore p. In questo capitolo calcoliamo valori p, impariamo che cosa significano e che cosa non significano, e colleghiamo i test agli intervalli di confidenza del Capitolo 9.

::: note {for=teachers}
La Sezione 1 imposta un test con le tazze di tè, in cui tutte le probabilità si trovano contando. La Sezione 2 definisce il valore p e ne enuncia la lettura corretta in una frase; chiedi a ogni studente di dire quella frase con parole proprie prima della Sezione 3. La Sezione 3 presenta il test $z$ per una proporzione, con una simulazione, e la Sezione 4 il test per una media. La Sezione 4 dimostra inoltre che un test bilaterale al 5% rifiuta un valore esattamente quando l'intervallo al 95% lo esclude. La Sezione 5 tratta i due tipi di errore e la potenza. La Sezione 6 distingue «significativo» da «importante». L'errore più comune è leggere un valore p di 0.03 come una probabilità del 3% che l'ipotesi nulla sia vera.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. enunciare un'ipotesi nulla e un'ipotesi alternativa per una domanda relativa a una popolazione;
2. calcolare un valore p per conteggio, per simulazione e con la curva normale, per una proporzione e per una media;
3. dire in una frase che cos'è un valore p e spiegare che cosa non è;
4. dimostrare che un test bilaterale al livello del 5% rifiuta un valore esattamente quando l'intervallo di confidenza al 95% non lo contiene;
5. nominare i due tipi di errore e calcolare la potenza di un test;
6. distinguere un risultato statisticamente significativo da uno importante, e spiegare il pericolo di molti test.

## Che cosa ti serve

Dal Capitolo 8 ti servono la [[sample-proportion|proporzione campionaria]], lo [[standard-error-school|errore standard]] e il [[central-limit-theorem-school|teorema del limite centrale]]. Dal Capitolo 9 ti servono l'[[confidence-interval-school|intervallo di confidenza]], la @prop:cfi-turn e il @thm:cfi-cover. Dal Capitolo 4 ti serve la [[standard-normal-curve|curva normale standard]] e le regole per le aree della @prop:nor-rules. Da S21 ti serve il [[binomial-coefficient-school|numero di scelte]] $\binom{n}{k}$ e la [[binomial-distribution-school|distribuzione binomiale]].
