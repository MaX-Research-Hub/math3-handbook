---
title: Note
source: content/S11-expressions-and-equations/10-inequalities/notes.md
source_hash: "8d3ce82b"
translator: agent
reviewed_by: ""
---

## Storia

I simboli $<$ e $>$ compaiono per la prima volta a stampa nel libro *Artis Analyticae Praxis ad Aequationes Algebraicas Resolvendas* del 1631. Il libro contiene l'algebra del matematico inglese Thomas Harriot, che visse dal 1560 al 1621. Fu stampato dieci anni dopo la sua morte [@oconnor2000b]. Per questo i due simboli si chiamano spesso simboli di Harriot.

::: note {for=history}
Lo sapevi? Forse non fu Harriot a inventare i simboli $<$ e $>$. Nei suoi scritti usò simboli diversi. I simboli del libro del 1631 erano probabilmente opera del suo curatore [@oconnor2000b]. Quindi i primi a usare i nostri simboli, per quanto sappiamo, furono le persone che prepararono il libro per la stampa.
:::

I simboli non si imposero subito. Per molti anni gli autori usarono altri segni per «maggiore» e «minore», e alcuni scrivevano le parole per esteso. Cajori ricostruisce questi segni, e quelli successivi per «minore o uguale» e «maggiore o uguale», nella sua storia dei simboli matematici [@cajori1928, Volume 1]. Oggi si usano $\le$ e $\ge$. Alcuni libri li stampano con due trattini sotto l'angolo.

## Dove porta questo capitolo

Le disequazioni sono ovunque nella matematica successiva. Nel Capitolo 12 incontrerai equazioni senza soluzioni o con ogni numero come soluzione, e le disequazioni possono comportarsi allo stesso modo. Volumi successivi risolvono disequazioni con $x^2$, come quella che hai visto nella @sec:solving-inequalities, e disequazioni con due lettere, i cui insiemi delle soluzioni sono regioni del piano. Le disequazioni dicono anche quanto un numero è vicino a un altro numero, e questo è l'inizio dello studio dei limiti. Nella libreria Lean Mathlib, le mosse della @prop:ine-moves sono lemmi sui campi ordinati. Uno strumento chiamato `linarith` verifica catene di passi del tipo che hai fatto in questo capitolo [@mathlib2026].

## Altri libri

Rusczyk [@rusczyk2007] ha un capitolo sulle disequazioni di primo grado, con molti problemi dal facile al difficile. Wu [@wu2020] scrive per insegnanti. Definisce l'ordine dei numeri sulla retta dei numeri e dimostra con cura le regole per le mosse sulle disequazioni.
