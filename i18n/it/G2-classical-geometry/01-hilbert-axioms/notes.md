---
title: Note
source: content/G2-classical-geometry/01-hilbert-axioms/notes.md
source_hash: "0b72e967"
translator: agent
reviewed_by: ""
---

## Storia

Euclide scrisse gli Elementi ad Alessandria intorno al 300 a.C., e l'edizione che citiamo è la traduzione inglese di Thomas Heath [@heath1908]. Per duemila anni i lettori cercarono di dimostrare il quinto postulato a partire dagli altri quattro. Girolamo Saccheri studiò il suo quadrilatero nel 1733 [@saccheri1733]. Dimostrò che gli angoli alla sommità sono entrambi retti, entrambi acuti o entrambi ottusi, escluse il caso ottuso e poi dichiarò, nel caso acuto, una contraddizione che non c'è. Adrien-Marie Legendre dimostrò nel 1794 che la somma degli angoli di un triangolo è al massimo di due angoli retti [@legendre1794], il che è il @thm:hax-saccheri-legendre. John Playfair formulò il postulato delle parallele nella forma della @def:hax-playfair nella sua edizione degli Elementi di Euclide del 1795 [@playfair1795].

Moritz Pasch nel 1882 notò che Euclide usa fatti sull'ordine che nessun postulato enuncia, e scrisse i primi assiomi d'ordine, con l'assioma che oggi porta il suo nome [@pasch1882]. Gino Fano descrisse nel 1892 una geometria con un numero finito di punti, il piano a sette punti della @fig:hax-fano [@fano1892]. David Hilbert pubblicò le Grundlagen der Geometrie nel 1899, tradotte nel 1902 [@hilbert1902]. I suoi assiomi sono raggruppati in cinque gruppi, ed egli costruì modelli per mostrare quali assiomi richiede ogni teorema, come facciamo nella @sec:hax-incidence e nella @sec:hax-cartesian. Eugene Krause scrisse un libro sul piano del taxi della @fig:hax-taxicab per studenti nel 1975 [@krause1975].

## Dove porta questo capitolo

Il Capitolo 2 trova tutte le isometrie del piano cartesiano e mostra che ciascuna è prodotto di al massimo tre riflessioni. Il Capitolo 5 elimina gli assiomi di congruenza e studia la geometria affine, dove il piano su ogni campo è un modello. Il Capitolo 7 studia la sfera, dove l'assioma di Playfair non vale perché due circonferenze massime si incontrano sempre. Il Capitolo 8 aggiunge punti all'infinito al piano affine, e lì il piano di Fano è il piano proiettivo su $\mathbb{F}_{2}$. I Capitoli 10 e 11 costruiscono modelli di un piano di Hilbert in cui la somma degli angoli di ogni triangolo è minore di $180$, quindi l'assioma di Playfair non vale lì. Il Capitolo 12 mette in relazione queste geometrie attraverso i loro gruppi di moti.

## Altri libri

[@hartshorne2000, Capitoli 1, 2 e 7] tratta Euclide, gli assiomi di Hilbert e il postulato delle parallele al livello di questo capitolo, con molti esercizi in più. [@greenberg2010] fa una rassegna dei risultati sui fondamenti della geometria euclidea e non euclidea del piano a partire da Hilbert. Mathlib non enuncia gli assiomi di Hilbert. Lavora in uno spazio affine euclideo sui numeri reali, quindi ogni teorema di questo capitolo è un enunciato sul modello cartesiano [@mathlib2026]. «Stare fra» è `Wbtw` e «stare strettamente fra» è `Sbtw`. I teoremi di congruenza sono `EuclideanGeometry.side_angle_side`, `EuclideanGeometry.angle_side_angle`, `EuclideanGeometry.angle_angle_side` e `EuclideanGeometry.side_side_side`, e la congruenza di due coppie di punti è `Congruent`. La somma degli angoli è `EuclideanGeometry.angle_add_angle_add_angle_eq_pi`, e il teorema del coseno è `EuclideanGeometry.law_cos`.
