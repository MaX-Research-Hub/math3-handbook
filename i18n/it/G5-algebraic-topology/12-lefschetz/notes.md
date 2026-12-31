---
title: Note
source: content/G5-algebraic-topology/12-lefschetz/notes.md
source_hash: "b03141cf"
translator: agent
reviewed_by: ""
---

## Storia

Brouwer dimostrò nel 1911 che ogni applicazione di una palla chiusa in sé ha un punto fisso [@brouwer1911], con il grado che definì nello stesso articolo. In quel lavoro approssimò anche le applicazioni continue con applicazioni simpliciali. Alexander usò l'approssimazione simpliciale nel 1915 [@alexander1915] per dimostrare che i numeri di Betti di un complesso dipendono solo dal suo spazio. Il teorema della Sezione 12.3 è la forma del loro metodo che si trova nei libri di oggi.

Lefschetz dimostrò il suo teorema nel 1926 per le varietà chiuse orientabili [@lefschetz1926]. Contò i punti fissi come intersezioni del grafico di $f$ con la diagonale di $M \times M$, e calcolò quel numero di intersezione con le tracce sull'omologia. Hopf dimostrò la formula di traccia del @thm:lef-hopf-trace nel 1929 [@hopf1929], e con essa estese il teorema a tutti i poliedri finiti, per la via della Sezione 12.4. Due anni prima aveva mostrato che gli indici di un campo vettoriale su una varietà chiusa hanno per somma la caratteristica di Eulero [@hopf1927].

Artin e Mazur introdussero la funzione zeta dei punti periodici di un'applicazione nel 1965 [@artin1965]. Smale chiese nel 1967 se sia razionale per i diffeomorfismi del suo Assioma A [@smale1967], e Manning dimostrò nel 1971 che lo è [@manning1971]. Per le applicazioni lineari dei tori, i numeri di Lefschetz della Sezione 12.7 danno già una funzione razionale.

## Dove porta

L'indice di punto fisso è la forma locale del teorema. Per un punto fisso isolato è un grado locale, e la sua somma sui punti fissi di $f$ è $L(f)$. Il teorema di Hopf sui campi vettoriali è il caso di un'applicazione vicina all'identità, come suggerisce il viceversa citato dopo il @thm:lef-euler. Su una varietà chiusa, il numero di Lefschetz è il numero di intersezione del grafico con la diagonale, ed è il punto di vista della dimostrazione dello stesso Lefschetz. La dualità di Poincaré (@thm:pdual-closed) e la forma di intersezione (@def:pdual-intersection-form) rendono preciso questo fatto. Il numero di Nielsen della Sezione 12.5 è l'inizio di una teoria del numero minimo di punti fissi in una classe di omotopia.

In Mathlib [@mathlib2026], un punto fisso è `Function.IsFixedPt`, l'insieme dei punti fissi è `Function.fixedPoints`, e un punto periodico è `Function.IsPeriodicPt`, con `Function.minimalPeriod` per il suo periodo minimo. La formula $\det A = a d - b c$ di una matrice $2 \times 2$ è `Matrix.det_fin_two`, che l'@exr:lef-lean-cat usa per l'applicazione del gatto. L'approssimazione simpliciale, il numero di Lefschetz e i teoremi di punto fisso di Brouwer e Lefschetz non sono ancora in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezione 2.C] dimostra il teorema per approssimazione simpliciale e la formula di traccia, come fa questo capitolo, e la sua appendice mostra che una varietà compatta è un retratto di un complesso simpliciale finito. Brown [@brown1971] tratta l'indice di punto fisso e il numero di Nielsen della Sezione 12.5.
