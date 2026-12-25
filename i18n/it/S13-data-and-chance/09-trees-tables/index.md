---
title: "Alberi e tabelle: due fasi"
source: content/S13-data-and-chance/09-trees-tables/index.md
source_hash: "e83f340a"
translator: agent
reviewed_by: ""
---

Alla fiera della scuola, Mai lancia una moneta e poi fa girare una ruota con tre parti uguali: rosso, blu e verde. Vince un premio se esce testa e rosso. «Devono accadere due cose», dice Leo, «testa con probabilità $\tfrac{1}{2}$ e rosso con probabilità $\tfrac{1}{3}$. Quindi la probabilità è $\tfrac{1}{2} + \tfrac{1}{3} = \tfrac{5}{6}$.» Questo non può essere giusto: è più difficile che accadano due cose che una sola. La @fig:tre-opening elenca tutti gli esiti in due modi.

::: figure fig:tre-opening {fig=s13-tre-opening width=0.95}
Una moneta (T o C) e una ruota (R, B o V). (a) Una tabella con una cella per ogni esito. (b) Un albero con un percorso per ogni esito. Entrambi mostrano gli stessi sei esiti.
:::

I sei esiti sono equiprobabili e solo TR vince, quindi la probabilità è $\tfrac{1}{6}$. Nota che $\tfrac{1}{6} = \tfrac{1}{2} \times \tfrac{1}{3}$: le probabilità si moltiplicano, non si sommano. In questo capitolo elenchiamo gli esiti di due e tre fasi con tabelle e alberi. Dimostriamo la regola del prodotto per contare gli esiti, e verifichiamo una probabilità di tre fasi con un esperimento.

::: note {for=teachers}
Il capitolo riguarda gli esperimenti in fasi. La prima sezione costruisce una tabella degli esiti per due fasi e la usa per due dadi e per le ruote. La seconda sezione disegna diagrammi ad albero, che funzionano anche quando la seconda fase dipende dalla prima, come quando prendiamo due gettoni da un sacchetto senza reinserimento. La terza sezione dimostra la regola del prodotto per contare gli esiti e, per le coppie equiprobabili, la moltiplicazione delle probabilità. L'ultima sezione estende la regola a tre fasi e verifica le probabilità di tre monete con l'esperimento di una classe; questa verifica è l'abilità di tappa del capitolo. Gli errori più comuni sono sommare probabilità che andrebbero moltiplicate, e contare le coppie (1, 2) e (2, 1) come un solo esito. Gli alunni dimenticano anche che un gettone estratto non è più nel sacchetto, e trattano 0, 1, 2 e 3 teste come equiprobabili.
:::

## Obiettivi

Dopo questo capitolo saprai:

- elencare gli esiti di un esperimento in due fasi in una tabella, e ricavarne le probabilità;
- disegnare un diagramma ad albero per due o tre fasi, con e senza reinserimento;
- contare gli esiti delle fasi con la regola del prodotto, e moltiplicare le probabilità di due fasi con esiti equiprobabili;
- trovare le probabilità del numero di teste con tre monete;
- verificare una probabilità da un albero con le frequenze relative di un esperimento.

## Prima di cominciare

Dal Capitolo 7 ti servono la [[probability-of-event|probabilità di un evento]] per gli [[equally-likely-outcomes|esiti equiprobabili]], l'[[complementary-event|evento contrario]] e le 36 coppie di due dadi. Dal Capitolo 8 ti serve la [[relative-frequency|frequenza relativa]], un'[[experimental-probability|probabilità sperimentale]] e una [[simulation|simulazione]] con cifre casuali. Da S5 ti serve saper moltiplicare le frazioni.
