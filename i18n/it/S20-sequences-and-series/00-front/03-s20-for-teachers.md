---
title: Una nota per insegnanti e genitori
source: content/S20-sequences-and-series/00-front/03-s20-for-teachers.md
source_hash: "d06bdb6b"
translator: agent
reviewed_by: ""
---

Questo libro è destinato agli studenti della scuola superiore, di circa 16 o 17 anni. Viene dopo S18, quindi gli studenti conoscono potenze, logaritmi e interesse composto. Da S17 conoscono le funzioni, e da S15 risolvono equazioni di secondo grado.

## Che cosa insegna il libro

Il libro tratta una successione come una funzione sull'insieme dei numeri interi. I Capitoli da 1 a 5 studiano i due tipi più semplici, le successioni con differenza fissa e le successioni con rapporto fisso, e trovano formule per le loro somme. Le dimostrazioni sono quelle classiche: la somma scritta in ordine diretto e inverso per una progressione aritmetica, e la somma moltiplicata per la ragione e sottratta per una progressione geometrica. Il Capitolo 5 applica la somma geometrica ai piani di risparmio e ai prestiti, e si basa sull'interesse composto di S18.

I Capitoli da 6 a 9 forniscono gli strumenti di un primo corso di matematica discreta: il simbolo $\sum$, le successioni definite per ricorsione e la dimostrazione per induzione. Il Capitolo 8 è il centro del libro. Mostra prima che uno schema in una tabella non è una dimostrazione, e poi che l'induzione trasforma uno schema del genere in una dimostrazione. Il Capitolo 9 usa l'induzione e una somma telescopica per le somme di quadrati e di cubi.

I Capitoli 10 e 11 incontrano l'infinito. Definiscono la somma di una serie infinita tramite le sue somme parziali, e dimostrano la formula $\frac{a}{1 - r}$ per $|r| < 1$ con una stima esplicita del resto. I limiti in generale trovano posto in N1, *Analisi*, quindi questo libro non li definisce. Spiega che cosa significa la somma per le serie geometriche e per alcune serie che possono essere confrontate con esse.

## Quattro difficoltà abituali

### L'errore di uno

Quanti termini ci sono da $a_5$ a $a_{20}$? Molti studenti rispondono 15. La risposta è 16, poiché i numeri interi da $a$ a $b$ sono $b - a + 1$. Il Capitolo 2 disegna i pali di una staccionata per mostrare il motivo, e il Capitolo 6 ci ritorna quando sposta l'indice di una somma.

### Un passo induttivo che dà per vero ciò che deve dimostrare

Gli studenti spesso scrivono «supponiamo la formula per ogni $n$» nel passo induttivo, e poi la verificano per $n + 1$. Così danno per vero il risultato. Il passo induttivo suppone la formula per un $n$ e la dimostra per $n + 1$. Il Capitolo 8 chiede agli studenti di scrivere i due enunciati, per $n$ e per $n + 1$, prima di iniziare.

### Un passo base dimenticato

Un passo induttivo può essere corretto per un enunciato falso. Per esempio, se $n = n + 1$, allora $n + 1 = n + 2$. Senza un passo base non si dimostra niente. Il Capitolo 8 mostra questo esempio e la ben nota «dimostrazione» che tutti i cavalli hanno lo stesso colore, in cui il passo induttivo non funziona per un valore di $n$.

### Una serie geometrica con ragione 1 o maggiore

La formula $\frac{a}{1 - r}$ dà $1 + 2 + 4 + 8 + \dots = -1$ se uno studente la usa per $r = 2$. Il Capitolo 11 mostra perché la formula richiede $|r| < 1$: per le altre ragioni i termini non diventano piccoli e le somme parziali non tendono a un valore. Chiedi agli studenti di controllare prima il valore della ragione, ogni volta.

## Calcolatrici e dati

Una calcolatrice scientifica è necessaria nei Capitoli 4, 5 e 11. Un foglio di calcolo è utile nei Capitoli 5 e 7: un piano di ammortamento o i numeri di Fibonacci riempiono una colonna con una sola formula. I progetti di «Parliamone» chiedono agli studenti di raccogliere dati, per esempio le altezze di una palla che rimbalza, e di confrontarli con una progressione geometrica.
