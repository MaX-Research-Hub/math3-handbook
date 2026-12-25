---
title: Note
source: content/S16-euclidean-geometry/10-area-of-polygons/notes.md
source_hash: "9b44bb74"
translator: agent
reviewed_by: ""
---

## Storia

Euclide non assegnò mai un numero a un'area. Nel Libro I degli *Elementi* due figure sono «uguali» quando hanno la stessa dimensione, e le sue regole per questa uguaglianza sono vicine all'Assioma 7 (b) e (c) [@heath1908]. Figure congruenti sono uguali; cose uguali aggiunte a cose uguali danno cose uguali; cose uguali tolte da cose uguali lasciano cose uguali. Le proposizioni da 35 a 41 del Libro I sono i teoremi della @sec:ara-formulas e della @sec:ara-same-base in questo linguaggio. I parallelogrammi sulla stessa base e tra le stesse parallele sono uguali, e così i triangoli sulla stessa base e tra le stesse parallele. Un triangolo è la metà di un parallelogramma sulla stessa base tra le stesse parallele [@joyce1996c]. Le proposizioni da 42 a 45 costruiscono un parallelogramma uguale a un dato poligono, e la Proposizione 14 del Libro II ne fa un quadrato uguale. Questo è il passo da un poligono a un quadrato che la @sec:ara-bolyai fa con i pezzi.

La dimostrazione di Euclide della Proposizione 35 usa la sottrazione: da due figure uguali toglie una parte comune [@joyce1996i35]. La Proposizione 37 ne segue [@joyce1996i37]. È la dimostrazione del @thm:ara-parallelogram, dove abbiamo aggiunto un triangolo comune invece di sottrarne uno. Mostra che le due figure hanno area uguale, ma non che una si possa tagliare in pezzi che formino l'altra. Hilbert studiò con cura la differenza nelle sue *Fondamenti della geometria* [@hilbert1902]. Chiamò le figure equiscomponibili quando si possono tagliare in pezzi congruenti, e «uguali per contenuto» quando diventano equiscomponibili aggiungendo a entrambe pezzi congruenti. Nel piano, con i nostri assiomi, le due idee coincidono, ed è questo il teorema di Bolyai e Gerwien. Hilbert dimostrò inoltre che la somma di metà base per altezza sui triangoli di un taglio non dipende dal taglio, quindi esiste una funzione area.

La questione della @sec:ara-bolyai risale a William Wallace, che la pose nel 1807, e John Lowry diede la prima dimostrazione nel 1814 [@ciesielska2018]. Farkas Bolyai, il padre di János Bolyai delle note al Capitolo 3, pubblicò una dimostrazione nel 1832 [@oconnor2004b], e Paul Gerwien ne pubblicò un'altra nel 1833 [@gerwien1833]. La conferenza di Hilbert del 1900 pose la stessa domanda nello spazio, come suo terzo problema [@hilbert1902b], e Max Dehn la risolse subito [@oconnor2014d; @dehn1901]. L'invariante di Dehn usa le lunghezze degli spigoli di un solido e gli angoli tra le sue facce. Nel 1965 Jean-Pierre Sydler dimostrò che due solidi con lo stesso volume e lo stesso invariante di Dehn sono equiscomponibili [@sydler1965].

Assiomi dell'area come i nostri, con un numero per ogni regione poligonale e la formula del rettangolo come assioma, provengono dai corsi di geometria della scuola secondaria degli anni Sessanta negli Stati Uniti [@smsg1961]. Kiselev [@kiselev2006] dimostra la formula del rettangolo con un confronto, come nell'@rem:ara-rectangle-axiom, e le altre formule da essa. Jacobs [@jacobs2003] prende le proprietà dell'area come postulati, come facciamo noi. Hadamard [@hadamard2008] tratta l'area nello stesso ordine e aggiunge molti problemi.

## Dove porta questo capitolo

Il Capitolo 11 chiede quali lunghezze si possono costruire con riga e compasso. La costruzione di Euclide di un quadrato uguale a un poligono è una risposta: il lato del quadrato è una lunghezza costruibile. Con il cerchio è un'altra faccenda. Nessun taglio finito trasforma un cerchio in un quadrato, e in un volume successivo incontrerai la dimostrazione che $\pi$ non è un numero costruibile. Perciò nessuna costruzione con riga e compasso produce un quadrato con la stessa area di un cerchio dato.

Il Capitolo 12 calcola le aree con le coordinate. La formula dell'@exr:ara-shoelace diventa l'area di qualsiasi poligono dalle coordinate dei suoi vertici. In S23 il numero $x_1 y_2 - x_2 y_1$ è il determinante di una matrice $2 \times 2$, e l'area dell'immagine di un quadrato mediante un'applicazione lineare è il valore assoluto del determinante. Per regioni con bordi curvi, l'area richiede un limite. Il confronto dell'@rem:ara-rectangle-axiom, con rettangoli interni ed esterni a una regione, è l'inizio dell'integrale in analisi.
