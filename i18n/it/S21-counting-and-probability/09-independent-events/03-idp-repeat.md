---
title: "Prove ripetute"
source: content/S21-counting-and-probability/09-independent-events/03-idp-repeat.md
source_hash: "4bea5245"
translator: agent
reviewed_by: ""
---

Di solito l'indipendenza si usa con più di due eventi: dieci lanci di una moneta, quattro lanci di un dado, cento pezzi di una macchina. Questa sezione estende la definizione a molti eventi e poi risolve il problema di de Méré.

## Tre o più eventi

Per tre eventi non basta verificare ogni coppia. L'esempio seguente mostra perché.

::: example ex:idp-pairwise (Le coppie non bastano)
Lancia due monete equilibrate. Sia $A$ l'evento «la prima moneta mostra testa», $B$ l'evento «la seconda moneta mostra testa» e $C$ l'evento «le due monete mostrano facce diverse». I quattro esiti TT, TC, CT, CC sono equiprobabili, quindi
$$ P(A) = P(B) = P(C) = \tfrac{1}{2}, \quad P(A \cap B) = P(\{\text{TT}\}) = \tfrac{1}{4}, \quad P(A \cap C) = P(\{\text{TC}\}) = \tfrac{1}{4}, \quad P(B \cap C) = P(\{\text{CT}\}) = \tfrac{1}{4}. $$
Quindi ogni coppia è indipendente. Ma $A \cap B \cap C = \emptyset$: se le due monete mostrano testa, le facce non sono diverse. Perciò $P(A \cap B \cap C) = 0$, non $\frac{1}{8}$. Se conosciamo $A$ e $B$, sappiamo che $C$ non si è verificato.
:::

Quindi per tre eventi chiediamo la regola del prodotto per ogni coppia e anche per tutti e tre insiemi. Per $n$ eventi la chiediamo per ogni gruppo di due o più.

::: definition def:idp-mutual (Eventi mutuamente indipendenti) {lean="none: the school form of ProbabilityTheory.iIndepSet for finitely many events"}
Gli eventi $A_1, A_2, \ldots, A_n$ sono mutuamente indipendenti quando, per ogni scelta di due o più di essi, la probabilità che tutti gli eventi scelti si verifichino è il prodotto delle loro probabilità. Per tre eventi $A$, $B$, $C$ ciò significa quattro equazioni:
$$ P(A \cap B) = P(A) P(B), \quad P(A \cap C) = P(A) P(C), \quad P(B \cap C) = P(B) P(C), \quad P(A \cap B \cap C) = P(A) P(B) P(C). $$
:::

In questo libro, «indipendenti» per più di due eventi significa sempre mutuamente indipendenti.

## Prove indipendenti

Una [[trial|prova]] è una singola ripetizione di un esperimento: il lancio di una moneta, il lancio di un dado, un tiro a canestro. In un buon modello di lanci ripetuti, nessun lancio dipende dagli altri.

::: definition def:idp-trials (Prove indipendenti) {lean="none: a finite product of probability spaces, ProbabilityTheory.iIndepFun of the coordinates"}
Una successione di prove è una successione di **prove indipendenti** quando ogni elenco di eventi $A_1, A_2, \ldots, A_n$, dove $A_i$ dipende solo dalla prova $i$, è mutuamente indipendente. Allora
$$ P(A_1 \cap A_2 \cap \cdots \cap A_n) = P(A_1) \cdot P(A_2) \cdots P(A_n). $$
:::

Per un modello finito questo coincide con il conteggio. Quattro lanci di un dado hanno $6^4 = 1296$ esiti equiprobabili (Capitolo 7). Gli esiti senza un sei sono le successioni di quattro numeri da 1 a 5, quindi ce ne sono $5^4 = 625$, e $\frac{625}{1296} = \left(\frac{5}{6}\right)^4$. La regola del prodotto per le prove dà la stessa risposta con meno lavoro.

## Almeno uno

La domanda più comune sulle prove è: qual è la probabilità di almeno un successo? Il metodo diretto fa sommare molti casi. Il complementare è veloce.

::: theorem thm:idp-at-least-one (Almeno un successo)
In $n$ prove indipendenti, ciascuna con probabilità di successo $p$, la probabilità di almeno un successo è
$$ 1 - (1 - p)^n. $$
:::

::: proof
Il complementare di «almeno un successo» è «nessun successo», cioè un insuccesso in ogni prova. Ogni insuccesso ha probabilità $1 - p$. Per indipendenza, la probabilità di $n$ insuccessi è $(1 - p)^n$. La sottraiamo da 1.
:::

::: example ex:idp-de-mere (Il problema di de Méré)
Un dado, quattro lanci: $p = \frac{1}{6}$, quindi la probabilità di almeno un sei è
$$ 1 - \left(\tfrac{5}{6}\right)^4 = 1 - \tfrac{625}{1296} = \tfrac{671}{1296} \approx 0.518. $$
È lo stesso valore dell'@ex:eql-four-rolls. Due dadi, 24 lanci: un doppio sei ha probabilità $p = \frac{1}{36}$, quindi
$$ 1 - \left(\tfrac{35}{36}\right)^{24} \approx 1 - 0.509 = 0.491. $$
La prima scommessa è favorevole e la seconda sfavorevole. Con 25 lanci di due dadi la probabilità è $1 - \left(\frac{35}{36}\right)^{25} \approx 0.506$, quindi 25 è il numero minimo di lanci che rende favorevole la seconda scommessa.
:::

La proporzione di de Méré non vale perché $1 - (1 - p)^n$ non è proporzionale a $n$. Per $n$ piccolo è vicino a $np$, ma non supera mai $np$ e non supera mai 1. La @fig:idp-opening mostra come si piegano le due curve.

## Diagrammi ad albero per le prove

Un diagramma ad albero mostra gli esiti di poche prove. Ogni livello è una prova e, per indipendenza, le probabilità sui rami sono le stesse a ogni livello.

::: example ex:idp-three-shots (Tre calci di rigore)
Un giocatore segna un rigore con probabilità $p = 0.8$, in modo indipendente a ogni tiro, e tira tre volte (@fig:idp-trials). Sia $q = 1 - p = 0.2$. Scriviamo G per un gol e F per un rigore fallito. Si ha esattamente un gol su tre cammini: GFF, FGF e FFG. Ogni cammino ha probabilità $p q^2 = 0.8 \cdot 0.04 = 0.032$. Quindi
$$ P(\text{esattamente un gol}) = 3 p q^2 = 0.096. $$
:::

::: figure fig:idp-trials {fig=s21-idp-trials width=0.8}
Un diagramma ad albero per tre calci di rigore indipendenti, con gol G di probabilità $p$ e tiro fallito F di probabilità $q = 1 - p$. La probabilità di un cammino è il prodotto dei suoi rami. I tre cammini con esattamente un gol sono contrassegnati. Ciascuno ha probabilità $p q^2$.
:::

L'albero ha otto cammini. Il Capitolo 12 conta i cammini con $k$ successi in $n$ prove mediante un coefficiente binomiale.

::: pitfall pit:idp-due (La fallacia del giocatore)
Una moneta equilibrata mostra cinque volte testa di fila. Molte persone hanno la sensazione che ora la croce sia «in ritardo». Ma le prove sono indipendenti, quindi la probabilità di croce al lancio successivo resta $\frac{1}{2}$. Una [[streak|serie]] non cambia la moneta. La sensazione opposta, cioè che la serie continuerà, è sbagliata per lo stesso motivo. Sequenze lunghe di risultati uguali si verificano più spesso di quanto ci si aspetti: in 100 lanci di una moneta equilibrata, la probabilità di una serie di 5 o più facce uguali è circa 0.97.
:::

::: check chk:idp-repeat
1. Una moneta equilibrata viene lanciata 6 volte. Calcola la probabilità di almeno una testa.
2. Un dado viene lanciato 3 volte. Calcola la probabilità che escano tre numeri pari e la probabilità che esca esattamente un sei.
3. Tre eventi sono indipendenti a due a due. Puoi dire che sono mutuamente indipendenti?
:::
