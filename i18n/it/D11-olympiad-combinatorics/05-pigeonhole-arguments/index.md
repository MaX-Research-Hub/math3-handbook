---
title: Il principio dei cassetti a livello olimpico
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/index.md
source_hash: "d04bfecd"
translator: agent
reviewed_by: ""
---

Prendi i dieci numeri 12, 23, 31, 38, 45, 57, 64, 71, 86 e 99. hanno $2^{10} - 1 = 1023$ sottoinsiemi non vuoti, e la @fig:php-opening ordina i sottoinsiemi per somma. Le somme sono comprese tra 12 e 526, quindi 1023 sottoinsiemi condividono al più 515 valori, e molti valori sono presi più di una volta. Dieci numeri qualsiasi a due cifre hanno somme dei sottoinsiemi al più $90 + 91 + \dots + 99 = 945$. Quindi due sottoinsiemi diversi hanno sempre la stessa somma. È il Problema 1 delle Olimpiadi del 1972, e il conteggio è tutta la dimostrazione.

::: figure fig:php-opening {fig=d11-php-opening}
I 1023 sottoinsiemi non vuoti di 12, 23, 31, 38, 45, 57, 64, 71, 86, 99, contati per somma. Ogni barra si trova a una somma, e la sua altezza è il numero di sottoinsiemi con quella somma. Compaiono solo 354 somme diverse, tutte al più 526, e 249 di esse appartengono a due o più sottoinsiemi.
:::

Il principio stesso è quello del Capitolo 4 di D1. Se più oggetti entrano nei cassetti di quanti sono i cassetti, qualche cassetto riceve due oggetti. A livello olimpico il principio non cambia. Ciò che cambia è la scelta degli oggetti e dei cassetti. Una buona scelta è spesso nascosta: i cassetti sono resti, o pezzi di un quadrato, o i colori degli archi di un grafo. A volte non ci sono cassetti affatto, solo una media.

La Sezione 1 richiama il principio e risolve il problema dei sottoinsiemi, con un programma che esegue la dimostrazione. La Sezione 2 prende medie, intorno a una circonferenza, lungo un cammino su una scacchiera, e in una tabella di 21 ragazze e 21 ragazzi. La Sezione 3 taglia il piano in quadrati, e dimostra il lemma di Blichfeldt e il teorema di Minkowski sui punti a coordinate intere. La Sezione 4 usa i resti, e dimostra il teorema di Erdős, Ginzburg e Ziv per piccoli $n$. La Sezione 5 colora numeri e archi, per la società dell'IMO 1978. La Sezione 6 trova configurazioni monotone in successioni e in punti del piano.

## Obiettivi

Dopo questo capitolo potrai:

- identificare gli oggetti e i cassetti di un ragionamento con i cassetti, e contare entrambi;
- risolvere il Problema 1 dell'IMO 1972 e dire perché lo stesso conteggio non funziona per nove numeri;
- usare medie intorno a una circonferenza, lungo un cammino e sulle righe e colonne di una tabella, come nell'IMO 2001, Problema 3;
- dimostrare il lemma di Blichfeldt e il teorema di Minkowski tagliando il piano in quadrati di lato 1;
- dimostrare il teorema di Erdős-Ginzburg-Ziv per $n = 2, 3, 4$, e usare lo stesso accoppiamento per l'IMO 1985, Problema 4;
- risolvere il Problema 6 dell'IMO 1978 colorando gli archi di un grafo completo;
- trovare coppe e cappucci tra punti nel piano, e dimostrare che cinque punti in posizione generale contengono un quadrilatero convesso.

## Prerequisiti

Ti servono il [[pigeonhole-principle|principio dei cassetti]] del Capitolo 10 di F1, e dal Capitolo 4 di D1 il [[general-pigeonhole|principio dei cassetti generalizzato]] e il [[erdos-szekeres-theorem|teorema di Erdős-Szekeres]]. La Sezione 4 usa le [[congruence|congruenze]] e le [[residue-class|classi di resto]] modulo $n$, dal Capitolo 9 di F1. La Sezione 5 usa il [[complete-graph|grafo completo]], le [[edge-coloring|colorazioni degli archi]], i [[ramsey-number|numeri di Ramsey]] e gli [[sum-free-set|insiemi privi di somme]] dai Capitoli 9, 13 e 14 di D1. La Sezione 3 usa l'area di una regione nel piano.
