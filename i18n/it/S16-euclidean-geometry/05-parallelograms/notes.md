---
title: Note
source: content/S16-euclidean-geometry/05-parallelograms/notes.md
source_hash: "00eb51f6"
translator: agent
reviewed_by: ""
---

## Storia

Euclide dimostra le proprietà del parallelogramma nel Libro I degli *Elementi*. La Proposizione 33 afferma che i segmenti che uniscono gli estremi di due segmenti uguali e paralleli sono a loro volta uguali e paralleli, ed è il nostro criterio (d). La Proposizione 34 afferma che i lati opposti e gli angoli di un parallelogramma sono uguali, e che la diagonale ne divide a metà l'area [@heath1908, Volume 1]. La parola di Euclide per un parallelogramma è «area parallelogrammica», e Heath osserva che la Proposizione 34 è il primo posto in cui compare. Euclide non afferma che le diagonali si dimezzino a vicenda, e non dimostra che le diagonali si intersecano. Come la maggior parte degli autori prima del XIX secolo, ricavò fatti di posizione come questi dalla figura.

Moritz Pasch, nel 1882, fu il primo a studiare in dettaglio gli assiomi che servono per i fatti di posizione [@hilbert1902]. Il suo assioma afferma che una retta che entra in un triangolo attraverso un lato deve uscire attraverso un altro lato. Hilbert lo usò nei suoi *Fondamenti della geometria* [@hilbert1902]. Il nostro Assioma 3, sulle due parti di una retta, è equivalente all'assioma di Pasch, e il @lem:pgm-diagonals è uno dei fatti che ne derivano.

Il teorema della corda dei punti medi non si trova in Euclide in questa forma. Segue immediatamente dalla Proposizione 2 del Libro VI, su una retta parallela a un lato di un triangolo, che Euclide dimostra con aree e proporzioni. I libri scolastici successivi lo espongono da solo, spesso con la dimostrazione di questo capitolo, che passa per un parallelogramma. Pierre Varignon (1654-1722) insegnò matematica a Parigi e si occupò di meccanica. Il suo teorema sul parallelogramma dei punti medi apparve nei suoi *Éléments de mathématique*, stampati nel 1731, dopo la sua morte [@oconnor2007v]. Coxeter e Greitzer lo dimostrano in poche righe con il teorema della corda dei punti medi, e lo usano per altri risultati sui quadrilateri [@coxeter1967].

## Dove porta questo capitolo

Il Capitolo 6 usa il @thm:pgm-equal-intercepts per dimostrare che una retta parallela a un lato di un triangolo divide gli altri due lati nello stesso rapporto. Da qui parte la teoria dei triangoli simili. Lo stesso capitolo generalizza il teorema della corda dei punti medi: una retta che taglia due lati nel rapporto $1 : k$ è parallela al terzo lato, e l'@exr:pgm-third ne è un caso. Le mediani di un triangolo, che si incontrano in un punto per l'@exr:pgm-centroid, tornano con gli altri centri del triangolo nel Capitolo 9. Il Capitolo 10 dimostra l'altra affermazione di Euclide, cioè che una diagonale divide un parallelogramma in due parti di area uguale, e calcola l'area di un parallelogramma.

Nel Capitolo 12 il punto medio del segmento da $(x_1, y_1)$ a $(x_2, y_2)$ è $\left(\tfrac{x_1 + x_2}{2}, \tfrac{y_1 + y_2}{2}\right)$. Con questa formula, il criterio (c) e il teorema di Varignon diventano brevi calcoli. Nel linguaggio dei vettori di S23, $ABCD$ è un parallelogramma quando i vettori da $A$ a $B$ e da $D$ a $C$ sono uguali. Il teorema della corda dei punti medi afferma che il vettore da $M$ a $N$ è la metà del vettore da $B$ a $C$.

## Altri libri

Kiselev [@kiselev2006] espone le proprietà e i criteri dei parallelogrammi in poche pagine, con il teorema della corda dei punti medi per triangoli e trapezi, e molti problemi di costruzione. Hadamard [@hadamard2008] aggiunge problemi più difficili sui quadrilateri speciali. Jacobs [@jacobs2003] dedica un intero capitolo ai quadrilateri, con dimostrazioni su due colonne, e tratta con cura gli inversi falsi. Nessuno di questi libri dimostra che le diagonali di un parallelogramma si intersecano.
