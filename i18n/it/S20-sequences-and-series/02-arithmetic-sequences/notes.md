---
title: Note
source: content/S20-sequences-and-series/02-arithmetic-sequences/notes.md
source_hash: "e70b300a"
translator: agent
reviewed_by: ""
---

## Storia

Il papiro di Rhind, un antico rotolo egizio di problemi, usa già le progressioni aritmetiche. Il suo Problema 40 chiede di dividere 100 pani tra 5 uomini. Le quote devono formare una progressione aritmetica, e un settimo delle tre quote più grandi deve essere uguale alle due quote più piccole. Lo scriba prima prova con la ragione $5\frac12$, con le quote $23, 17\frac12, 12, 6\frac12, 1$. Queste soddisfano la condizione, ma il loro totale è 60, quindi lo scriba le ingrandisce tutte in proporzione, fino a un totale di 100 [@chace1927, p. 84]. Puoi verificare che le quote sono $1\frac23, 10\frac56, 20, 29\frac16, 38\frac13$, con la ragione $9\frac16$.

L'@exr:ari-primes mostra che una progressione aritmetica di numeri interi con $d \ge 1$ non può contenere solo numeri primi. Ma può contenerne infiniti. Nel 1837 Dirichlet dimostrò che se il primo termine e la ragione sono numeri interi senza fattori comuni, la progressione contiene infiniti numeri primi [@dirichlet1837]. Per esempio, $3, 7, 11, 15, \dots$ contiene infiniti numeri primi. Nella direzione opposta, Ben Green e Terence Tao dimostrarono che per ogni lunghezza $k$ esistono $k$ numeri primi che formano una progressione aritmetica [@greentao2008]. Il loro articolo è uscito nel 2008.

## Dove porta questo capitolo

Il Capitolo 3 somma i termini di una progressione aritmetica, con le coppie della @prop:ari-pairs. Il Capitolo 4 studia le successioni con lo stesso fattore a ogni passo, e il Capitolo 7 le successioni definite da una regola a partire dal termine precedente, come $a_{n+1} = a_n + d$. Il Capitolo 8 dimostra affermazioni per ogni $n$ per induzione. La dimostrazione della @prop:ari-nth è un primo esempio di questo tipo di ragionamento.

In S21, *Calcolo combinatorio e probabilità*, l'errore di uno ritorna quando conti elenchi e disposizioni. I numeri con lo stesso resto conducono all'aritmetica dei resti, che si studia nei volumi successivi di teoria dei numeri. Gelfand e Shen [@gelfand1993] e Rusczyk e Crawford [@rusczyk2008] offrono altri problemi sulle progressioni aritmetiche.
