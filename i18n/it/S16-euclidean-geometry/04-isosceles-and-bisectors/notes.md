---
title: Note
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/notes.md
source_hash: "4812d8f4"
translator: agent
reviewed_by: ""
---

## Storia

L'inverso del teorema sugli angoli alla base è la Proposizione 6 del Libro I degli *Elementi* [@heath1908]. Euclide lo dimostra per assurdo: se $AB > AC$, taglia da $AB$ una parte uguale ad $AC$ e trova un triangolo uguale a una parte di sé stesso. La nostra dimostrazione nella @sec:iso-converse confronta il triangolo con la propria immagine simmetrica. Proclo attribuisce questa idea a Pappo, che la usò per il teorema sugli angoli alla base. Le Proposizioni 18 e 19 sono il nostro @thm:iso-larger-side, e la Proposizione 20 è la disuguaglianza triangolare.

Proclo, che scrisse un commento al Libro I nel quinto secolo, racconta che gli epicurei ridevano della Proposizione 20. Anche un asino lo sa, dicevano: metti il fieno in un angolo e l'asino nell'altro, e l'asino cammina lungo un solo lato, non lungo due. Proclo rispondeva che vedere che un enunciato è vero non è la stessa cosa che sapere perché è vero [@heath1908]. La dimostrazione mostra il perché, e mostra quali assiomi sono necessari.

Erone di Alessandria, nel primo secolo, risolse il problema dell'@exr:iso-heron-reflection nel suo libro sugli specchi [@oconnor1999he; @heath1921]. Lo usò per spiegare perché un raggio di luce forma angoli uguali con uno specchio: la luce segue il percorso più breve. Molto dopo, Fermat costruì la legge della rifrazione su un'idea simile, che la luce segue il percorso più rapido [@oconnor2002f].

Nel 1840 C. L. Lehmus chiese una dimostrazione che un triangolo con due bisettrici uguali è isoscele, e Jakob Steiner fu uno dei primi a darne una [@coxeter1967; @simon1906]. L'enunciato sembra facile come l'inverso nell'@exr:iso-equal-altitudes, ma non ammette una breve dimostrazione diretta, e molte dimostrazioni sono state date da allora. L'@exr:iso-steiner-lehmus ne traccia una per assurdo.

## Dove porta questo capitolo

Il Capitolo 8 usa l'asse del segmento per trovare il centro di una circonferenza a partire da una corda. Il Capitolo 9 usa entrambi i luoghi geometrici di questo capitolo. Gli assi dei lati di un triangolo si incontrano in un punto, il centro della circonferenza circoscritta, e le bisettrici si incontrano nel centro della circonferenza inscritta. Il Capitolo 11 trasforma i luoghi geometrici in costruzioni con riga e compasso.

La disuguaglianza triangolare è la proprietà fondamentale della distanza. Più avanti, nel corso di analisi, una *distanza* su un insieme qualsiasi è definita come una funzione con le proprietà $d(A, B) = d(B, A) \ge 0$, $d(A, B) = 0$ solo quando $A = B$, e $d(A, C) \le d(A, B) + d(B, C)$. Con questa definizione, le idee di distanza funzionano anche per insiemi di funzioni o di parole. I luoghi geometrici tornano con le coniche in S24: una parabola è il luogo geometrico dei punti equidistanti da un punto e da una retta.

## Altri libri

Kiselev [@kiselev2006] dimostra i risultati di questo capitolo nello stesso ordine, con le dimostrazioni sui luoghi geometrici scritte nei due versi. Jacobs [@jacobs2003] ha molti esercizi sulla disuguaglianza triangolare e sui luoghi geometrici. Hadamard [@hadamard2008] ha una lunga sezione sui luoghi geometrici e problemi più difficili sulle disuguaglianze in un triangolo. Rusczyk [@rusczyk2006] usa la disuguaglianza triangolare in problemi di gara.
