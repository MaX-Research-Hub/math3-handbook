---
title: "Probabilità con esiti equiprobabili"
source: content/S21-counting-and-probability/07-equally-likely/index.md
source_hash: "108206e6"
translator: agent
reviewed_by: ""
---

Una classe ha 23 alunni. È probabile che due di loro abbiano lo stesso compleanno? La maggior parte delle persone pensa che non sia probabile. Un anno ha 365 giorni e 23 è un numero piccolo rispetto a 365. Eppure la probabilità è un po' più di $\frac{1}{2}$. In una classe di 30 alunni è circa 0.71 e in un gruppo di 57 persone è più di 0.99.

::: figure fig:eql-opening {fig=s21-eql-opening width=0.9}
La probabilità che almeno due persone in un gruppo di $n$ persone abbiano lo stesso compleanno, da $n = 1$ a 60. La curva attraversa $\frac{1}{2}$ tra $n = 22$ e $n = 23$, ed è vicina a 1 per $n = 57$.
:::

La @fig:eql-opening mostra la probabilità per gruppi fino a 60 persone. In S13 hai trovato le probabilità con un elenco o una tabella di tutti gli esiti. Qui un elenco non è possibile. I compleanni di 23 persone danno $365^{23}$ esiti, un numero di 59 cifre. In questo capitolo usiamo i conteggi dei Capitoli 1-3 e troviamo queste probabilità con poche righe di aritmetica. Rendiamo anche precise le parole di S13: un esito, un evento e la probabilità di un evento.

::: note {for=teachers}
La @sec:eql-space definisce uno spazio campionario finito e un evento come un suo sottoinsieme. Le parole «o», «e» e «non» diventano l'unione, l'intersezione e il complementare del Capitolo 6. La @sec:eql-rules dimostra le regole della probabilità a partire dai conteggi: la regola della somma per eventi incompatibili, la regola per l'unione di due eventi qualsiasi e la regola del complementare. La @sec:eql-counting usa permutazioni e combinazioni per carte, comitati e compleanni. La @sec:eql-model assegna un peso a ciascun esito, così gli esiti possono anche non essere equiprobabili, e mostra che tutte le regole restano valide. L'errore tipico del capitolo è uno spazio campionario i cui esiti non sono equiprobabili, come le 11 somme di due dadi. Chiedi agli studenti di indicare gli esiti e di dire perché sono equiprobabili prima di contare.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere come insiemi lo spazio campionario di un esperimento e i suoi eventi;
2. scrivere «A o B», «A e B» e «non A» con l'unione, l'intersezione e il complementare;
3. dimostrare e usare la regola della somma, la regola per l'unione di due eventi e la regola del complementare;
4. contare gli esiti di un evento con permutazioni e combinazioni, e calcolare la sua probabilità;
5. verificare che gli esiti di uno spazio campionario siano equiprobabili e usare un modello di probabilità quando non lo sono.

## Che cosa ti serve

Da S13, Capitolo 7, ti serve la [[probability-of-event|probabilità]] di un evento quando gli esiti sono [[equally-likely-outcomes|equiprobabili]], e il [[complementary-event|complementare]]. Da S13, Capitolo 9, ti serve la [[table-of-outcomes|tabella degli esiti]] di due fasi. Dai Capitoli 1-3 ti servono il [[multiplication-principle|principio di moltiplicazione]], le [[k-permutation|permutazioni]] e i [[binomial-coefficient-school|coefficienti binomiali]] $\binom{n}{k}$. Dal Capitolo 6 ti servono l'[[count-union|unione]] e l'[[count-intersection|intersezione]] di due insiemi e il [[inclusion-exclusion-school|principio di inclusione-esclusione]] per due insiemi.
