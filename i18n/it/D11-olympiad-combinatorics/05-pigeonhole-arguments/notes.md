---
title: Note
source: content/D11-olympiad-combinatorics/05-pigeonhole-arguments/notes.md
source_hash: "3d5874fd"
translator: agent
reviewed_by: ""
---

## Storia

Il principio dei cassetti ha un vecchio nome tedesco, Schubfachprinzip, cioè «principio del cassetto», ed è legato al nome di P. G. L. Dirichlet. Dirichlet lo usò nel 1842 per approssimare numeri reali con frazioni, ed è il risultato che la Sezione 3 ritrova attraverso il teorema di Minkowski. I problemi delle Olimpiadi di questo capitolo provengono da quattro Olimpiadi Internazionali di Matematica. Il Problema 1 delle XIV Olimpiadi, tenutesi a Toruń nel 1972, è il problema dei dieci numeri [@imo1972]. Il Problema 6 delle XX Olimpiadi, tenutesi a Bucarest nel 1978, è il problema della società di 1978 membri [@imo1978]. Il Problema 4 delle XXVI Olimpiadi, tenutesi a Joutsa nel 1985, è il problema delle quarte potenze [@imo1985]. I Problemi 3 e 4 delle XLII Olimpiadi, tenutesi a Washington nel 2001, sono i problemi dei 21 ragazzi e delle 21 ragazze e quello dell'@exr:php-imo2001-p4 [@imo2001].

H. Minkowski trovò il suo teorema sugli insiemi convessi e i punti a coordinate intere negli anni 1890, e il suo libro del 1896 diede alla geometria dei numeri il suo nome [@minkowski1896]. H. F. Blichfeldt dimostrò il suo lemma nel 1914 [@blichfeldt1914]. Con il lemma, il teorema di Minkowski si dimostra in poche righe, e Blichfeldt lo usò per migliorare le stime di Minkowski sui valori delle forme quadratiche.

P. Erdős, A. Ginzburg e A. Ziv pubblicarono il loro teorema nel 1961 in un breve articolo di tre pagine [@egz1961]. È oggi il punto di partenza della teoria a somma zero, che pone la stessa domanda in altri gruppi abeliani. Il lemma del ciclo fu dimostrato da A. Dvoretzky e Th. Motzkin nel 1947, in un articolo sullo spoglio dei voti [@dvoretzky1947]. G. N. Raney lo ritrovò nel 1960 e lo usò per ricavare i coefficienti dell'inversa di una serie di potenze [@raney1960].

I. Schur dimostrò il suo teorema nel 1916, come passo verso un risultato sull'equazione di Fermat modulo un primo [@schur1916]. Il valore $S(5) = 160$ richiese un lungo calcolo con un risolutore SAT, e la sua dimostrazione fu verificata da un programma separato [@heule2018].

All'inizio degli anni Trenta, a Budapest, Esther Klein pose la domanda sui cinque punti e un quadrilatero convesso. P. Erdős e G. Szekeres le risposero con il teorema su coppe e cappucci e con la stima del @cor:php-convex-polygon [@erdos1935]. Klein e Szekeres si sposarono qualche anno dopo, ed Erdős chiamò la domanda «problema del lieto fine». Erdős e Szekeres si chiedevano se $2^{n-2} + 1$ punti in posizione generale contengano sempre un $n$-gono convesso. La risposta è sì per $n \le 6$, e il caso $n = 6$ ha richiesto una ricerca al calcolatore. A. Suk dimostrò nel 2017 che $2^{n + o(n)}$ punti bastano, quindi la domanda è ormai quasi risolta, ma il conteggio esatto è ancora aperto.

## Dove porta

Il Capitolo 6 calcola i totali contandoli in due modi, il passo su cui si reggono le medie della Sezione 2. Il Capitolo 9 usa le medie dei gradi nei grafi, e il Capitolo 10 ritorna ai punti in posizione generale, ai poligoni convessi e alle aree. Il metodo probabilistico è una media sotto altra veste: se la media di un conteggio su scelte casuali è minore di 1, allora una scelta la rende 0.

Il lemma di Blichfeldt e il teorema di Minkowski valgono in tutte le dimensioni, con un reticolo di volume 1 e il fattore $2^n$ al posto di 4. sono i primi teoremi della geometria dei numeri, con applicazioni alle somme di quadrati, alle unità dei campi numerici e ai reticoli della crittografia moderna. Il teorema di Erdős, Ginzburg e Ziv vale in ogni gruppo abeliano finito con $n$ elementi, e la stessa domanda per la griglia delle coppie di resti modulo $n$ fu risolta da C. Reiher nel 2007.

## Altri libri

[@engel1998, Capitolo 4] è una lunga raccolta di problemi sul principio dei cassetti a livello olimpico, molti dei quali provenienti dalle vecchie olimpiadi dell'Europa orientale. [@zeitz2017] tratta il principio dei cassetti come una delle tattiche principali, accanto al principio dell'estremo, con molti problemi al livello di questo capitolo.
