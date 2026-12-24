---
title: "Che cosa dice un evento di un altro: probabilità condizionata"
source: content/S21-counting-and-probability/08-given-information/index.md
source_hash: "0fd01d59"
translator: agent
reviewed_by: ""
---

Una famiglia ha due figli. Non sai se sono maschi o femmine, ma la madre ti dice: «Almeno uno di loro è una femmina». Qual è la probabilità che i figli siano tutte e due femmine? La maggior parte delle persone risponde $\frac{1}{2}$, perché l'altro figlio è maschio o femmina. La risposta è $\frac{1}{3}$.

::: figure fig:cnd-opening {fig=s21-cnd-opening width=0.6}
Le quattro famiglie equiprobabili con due figli, con il figlio maggiore per primo. La notizia «almeno uno è una femmina» elimina la famiglia MM. Restano tre famiglie e solo una di queste, FF, ha due femmine.
:::

La @fig:cnd-opening mostra perché. Con il figlio maggiore per primo, M per maschio e F per femmina, le quattro famiglie MM, MF, FM e FF sono equiprobabili. La notizia elimina solo MM. Restano tre famiglie, equiprobabili, e «due femmine» è una sola di queste. La notizia ha cambiato lo spazio campionario, e quindi ha cambiato la probabilità. Questo capitolo mostra come calcolare una probabilità quando si viene a sapere che un certo evento si è verificato.

::: note {for=teachers}
La @sec:cnd-restrict parte dal conteggio: quando sappiamo che $B$ si è verificato, $B$ diventa il nuovo spazio campionario. La @sec:cnd-definition trasforma questo fatto nella definizione $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$, che vale anche per tabelle di frequenze e per modelli i cui esiti non sono equiprobabili. La @sec:cnd-product riscrive la definizione come prodotto e spiega i numeri sui rami di un diagramma ad albero. La @sec:cnd-total somma i cammini di un albero: è la formula della probabilità totale. La @sec:cnd-reverse mostra che $P(A \mid B)$ e $P(B \mid A)$ sono numeri diversi, e prepara il teorema di Bayes nel Capitolo 10. L'errore tipico è leggere $P(A \mid B)$ come $P(B \mid A)$. Chiedi agli studenti di dire ogni probabilità condizionata a parole, con «tra quelli che».
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare una probabilità condizionata contando nel nuovo spazio campionario, oppure a partire da una tabella di frequenze;
2. usare la definizione $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ e le regole che valgono per le probabilità condizionate;
3. calcolare la probabilità di «$A$ e $B$» con la regola del prodotto e un diagramma ad albero, anche per estrazioni senza reinserimento;
4. calcolare la probabilità di un evento che può verificarsi in diversi modi con la formula della probabilità totale;
5. distinguere $P(A \mid B)$ da $P(B \mid A)$ e ricavare una dall'altra.

## Che cosa ti serve

Dal Capitolo 7 servono lo [[sample-space-school|spazio campionario]], gli [[event-school|eventi]], la regola $P(A) = \frac{|A|}{|\Omega|}$ per esiti equiprobabili, la [[addition-rule-probability|regola della somma]] per eventi [[mutually-exclusive-events|incompatibili]] e la regola del complementare. Da S13, Capitolo 9, serve il [[tree-diagram|diagramma ad albero]] di un esperimento in fasi ed estrazioni [[without-replacement|senza reinserimento]].
