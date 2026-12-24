---
title: Note
source: content/S17-functions-and-graphs/01-function-machine/notes.md
source_hash: "64018de6"
translator: agent
reviewed_by: ""
---

## Storia

La parola «funzione» ha una lunga storia. Leibniz la usò nell'agosto 1673, ancora nel suo senso quotidiano, per linee che «svolgono una funzione» in una figura. In una lettera a Leibniz del 2 settembre 1694, Johann Bernoulli chiamò una funzione «una quantità formata in qualche modo da quantità indeterminate e costanti» [@oconnor2005fn].

Eulero fece della funzione l'oggetto centrale del suo libro *Introductio in analysin infinitorum* del 1748. Scrisse che «una funzione di una quantità variabile è un'espressione analitica composta in qualsiasi modo dalla quantità variabile e da numeri o quantità costanti» [@oconnor2005fn; @euler1748]. Per Eulero, dunque, una funzione era una formula.

Lo studio del calore cambiò questa visione. Nel 1822 Fourier scrisse che «la funzione $f(x)$ rappresenta una successione di valori o ordinate, ciascuno dei quali è arbitrario». Nel 1837 Dirichlet accettò questa idea ampia. Diede una funzione su $[0, 1]$ che vale 0 nei numeri razionali e 1 nei numeri irrazionali, una regola senza formula e senza disegno [@oconnor2005fn]. Questa è la funzione dell'@exr:dom-dirichlet. La definizione di questo capitolo, una regola che assegna un'uscita a ogni ingresso di un insieme, è vicina alla visione di Fourier e Dirichlet. Kleiner [@kleiner1989] racconta tutta la storia.

Nel 1960 Suppes definì una funzione usando solo insiemi. Una funzione è un insieme di coppie $(x, y)$ in cui non ci sono due coppie con lo stesso $x$ e $y$ diversi [@oconnor2005fn]. Questo è il grafico della @def:dom-graph, e la condizione è il criterio della retta verticale del @thm:dom-vertical-line.

## Dove porta questo capitolo

Ogni capitolo di questo libro usa le idee di questo capitolo. Il Capitolo 2 muove grafici, il Capitolo 5 unisce due funzioni in una, e il Capitolo 6 inverte una funzione. Il metodo della Sezione 5, «risolvi $f(x) = y$ rispetto a $x$», ritorna nel Capitolo 6 come metodo per la funzione inversa. La dimostrazione in due parti dell'immagine ritorna nel Capitolo 11, dove i valori mancanti di una funzione razionale diventano asintoti.

Il rapporto $\frac{f(x + h) - f(x)}{h}$ della Sezione 2 è l'inizio dell'analisi. N1 studia cosa gli succede quando $h$ si avvicina a 0. La definizione di funzione tramite insiemi è l'inizio del volume F1 sugli insiemi e le funzioni.

## Altri libri

Gelfand, Glagoleva e Shnol [@gelfand1990b] insegnano le funzioni attraverso i loro grafici, con molti problemi che chiedono al lettore di disegnare e leggere grafici. Rusczyk e Crawford [@rusczyk2008] trattano le funzioni, i loro domini e le loro immagini con molti problemi del tipo delle gare. Il libro giapponese per il decimo anno di scuola [@kodaira1996] tratta le funzioni e i loro grafici, inclusa la funzione di secondo grado e il suo valore massimo e minimo su un intervallo.
