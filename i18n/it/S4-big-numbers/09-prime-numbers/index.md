---
title: "Numeri primi: i numeri che non si scompongono"
source: content/S4-big-numbers/09-prime-numbers/index.md
source_hash: "60739878"
translator: agent
reviewed_by: ""
---

Lan e Ben aiutano la loro maestra a sistemare delle tessere quadrate sui tavoli dell'aula. Su ogni tavolo le tessere devono formare un rettangolo pieno, senza buchi, e non ne deve avanzare nessuna. Lan riceve 12 tessere. Le mette in 3 righe di 4, poi prova con 2 righe di 6. Tutti e due i modi vanno bene. Ben riceve 7 tessere. Prova con 2 righe, ma avanza una tessera. Prova con 3 righe, e di nuovo avanza una tessera. Guarda la @fig:prime-opening.

::: figure fig:prime-opening {fig=s4-prime-opening width=1}
Due gruppi di tessere. (a) Le 12 tessere di Lan formano 3 righe di 4, e anche 2 righe di 6. (b) Le 7 tessere di Ben formano una sola riga lunga, di 7. In 2 righe di 3, avanza una tessera.
:::

«Sette è un numero testardo», dice Ben. «Forma solo una riga lunga». Kim conta sulle dita. «Allora anche 5 è testardo, e anche 11. Invece 12 no». Quali numeri sono testardi, e perché? In questo capitolo lo scopri. Questi numeri hanno un nome: si chiamano numeri primi. Sono i mattoncini di tutti gli altri numeri, come vedrai alla fine del capitolo.

## Obiettivi

In questo capitolo impari a:

- trovare tutti i rettangoli che si possono formare con un certo numero di tessere, e collegarli ai divisori del numero;
- dire quando un numero è primo e quando è composto, e sapere perché 1 non è né l'uno né l'altro;
- verificare se un numero è primo provando a dividerlo per numeri piccoli;
- sapere che 2 è l'unico numero primo pari;
- trovare tutti i numeri primi fino a 100 con il crivello di Eratostene;
- scomporre un numero composto in fattori primi, passo per passo, come $60 = 2 \times 2 \times 3 \times 5$.

## Prima di cominciare

Conosci le tabelline (S3, Capitolo 5) e la divisione con il resto (S3, Capitoli 6 e 7). Sai che in $3 \times 7 = 21$ i numeri 3 e 7 sono i fattori (S3, Capitolo 4). Sai fare schieramenti di gettoni in righe e colonne (S3, Capitolo 2). Nel Capitolo 8 hai trovato a coppie tutti i divisori di un numero, e hai conosciuto i multipli di un numero. Questo capitolo usa tutte queste idee.

::: note {for=parents}
Un numero primo ha esattamente due divisori: 1 e sé stesso. Questo capitolo costruisce l'idea a partire dai rettangoli di tessere, così il bambino vede un numero primo come un numero che forma un solo rettangolo, una riga sola. I due errori più comuni sono chiamare 1 un numero primo e pensare che ogni numero dispari sia primo: 9, 15 e 21 sono dispari ma non sono primi. Il crivello di Eratostene trova i numeri primi fino a 100 cancellando i multipli, ed è una buona attività per un pomeriggio tranquillo, con una matita. La quarta sezione scompone i numeri in fattori primi; il nome di questa scomposizione, e la dimostrazione che i primi sono sempre gli stessi, arrivano in S10. A casa, chiedi: «Riesci a fare un rettangolo con 15 monete? E con 13?».
:::
