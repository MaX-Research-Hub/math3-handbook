---
title: Note
source: content/D11-olympiad-combinatorics/04-extremal/notes.md
source_hash: "91543ae8"
translator: agent
reviewed_by: ""
---

## Storia

J. J. Sylvester propose la sua domanda sui punti e le rette nel 1893, sull'Educational Times, e all'epoca non arrivò nessuna soluzione. P. Erdős incontrò di nuovo la questione nel 1943 e la propose come problema sull'American Mathematical Monthly. T. Gallai diede la prima soluzione pubblicata nel 1944, e per questo il teorema porta entrambi i nomi. E. Melchior aveva dimostrato un enunciato equivalente, nella forma duale per le rette, qualche anno prima. La breve dimostrazione della Sezione 3, con un punto e una retta alla distanza minima, è di L. M. Kelly. Apparve per la prima volta in un articolo di H. S. M. Coxeter, che raccontò anche la storia del problema [@coxeter1948]. Oggi è la dimostrazione standard, e [@aigner2018, Capitolo 11] la dà insieme al conteggio di de Bruijn ed Erdős dell'@exr:xtr-de-bruijn-erdos.

Sui numeri complessi il teorema non vale, e i nove punti dell'@exr:xtr-hesse lo mostrano. J.-P. Serre chiese se un insieme finito di punti dello spazio complesso in cui ogni retta per due punti contiene un terzo debba stare in un piano. Kelly dimostrò nel 1986 che è così [@kelly1986].

Il Problema 6 delle XXIX Olimpiadi Internazionali di Matematica, tenutesi a Canberra nel 1988, è il problema della Sezione 4 [@imo1988]. Pochi concorrenti lo risolsero, e il metodo della soluzione si chiama oggi salto di Viète. Il Problema 5 delle XLVIII Olimpiadi, tenutesi ad Hanoi nel 2007, @exr:xtr-imo2007, si presta allo stesso metodo [@imo2007]. I punti rossi e blu della Sezione 5 erano il Problema A4 della 40ª gara Putnam, nel 1979 [@alexanderson1985].

## Dove porta

I ragionamenti basati sul principio dei cassetti del Capitolo 5 spesso iniziano con una scelta estremale, e i problemi sui grafi del Capitolo 9 usano più volte cammini di lunghezza massima e vertici di grado massimo. In D3, Teoria dei grafi, un cammino di lunghezza massima dà le prime condizioni per un ciclo hamiltoniano.

In geometria computazionale, una coppia di punti più vicini si trova in tempo $O(n \log n)$. Il cerchio vuoto dell'@exr:xtr-empty-circle è il primo passo verso la triangolazione di Delaunay, in cui ogni triangolo ha un cerchio circoscritto vuoto. L'accoppiamento di lunghezza totale minima della Sezione 5 è un problema di assegnamento. La programmazione lineare e il metodo ungherese lo trovano in tempo polinomiale, mentre il processo che elimina gli incroci dà solo un accoppiamento senza incroci.

## Altri libri

[@engel1998, Capitolo 3] è un lungo capitolo di problemi estremali di livello olimpico, con molti di geometria. [@zeitz2017] tratta il principio dell'estremo come una delle sue principali strategie, accanto al principio dei cassetti. [@aigner2018, Capitolo 11] dimostra il teorema di Sylvester-Gallai e altri risultati vicini.
