---
title: Note
source: content/G2-classical-geometry/08-projective-plane/notes.md
source_hash: "be58f145"
translator: agent
reviewed_by: ""
---

## Storia

I pittori del Rinascimento italiano impararono a disegnare un pavimento in modo che i suoi lati paralleli si incontrassero all'orizzonte. Girard Desargues, architetto a Lione e a Parigi, trasformò questa pratica in geometria. Nel 1639 trattò le rette parallele come rette che si incontrano in un punto all'infinito e studiò le coniche come immagini di una circonferenza mediante proiezione centrale. Il suo teorema sui due triangoli apparve nel 1648 in un libro di prospettiva di Abraham Bosse. Gli scritti di Desargues furono quasi perduti; Field e Gray li riportano in inglese con un commento [@field1987]. Pappo di Alessandria dimostrò il teorema del @thm:rpp-pappus nella sua *Collezione*, intorno al 320, come lemma nel piano reale [@heath1921].

Gino Fano scrisse assiomi per la geometria proiettiva nel 1892 e li verificò con modelli, tra cui il piano di sette punti della @fig:rpp-fano [@fano1892]. David Hilbert dimostrò nel 1899 che il teorema di Desargues permette di costruire coordinate a partire dal piano e che le coordinate sono commutative esattamente quando vale il teorema di Pappo [@hilbert1902]. Forest Ray Moulton presentò il suo piano nel 1902 [@moulton1902] e Gerhard Hessenberg dimostrò nel 1905 che il teorema di Pappo implica il teorema di Desargues [@hessenberg1905]. Nello stesso anno Joseph Wedderburn dimostrò che un anello a divisione finito è un campo [@wedderburn1905]. William Rowan Hamilton aveva trovato i quaternioni nel 1844 [@hamilton1844] e August Ferdinand Möbius descrisse la sua fascia nel 1865 [@mobius1865].

## Dove porta questo capitolo

Il Capitolo 9 studia le applicazioni di $\mathbf{P}^2(F)$ che mandano rette in rette e il birapporto che esse conservano. Estende il pacchetto `examples/G2/projective` con queste applicazioni e con il teorema di Pascal per le coniche. Il Capitolo 7 incontra di nuovo $\mathbb{RP}^2$ come la sfera con punti antipodali identificati e le dà una distanza, il piano ellittico. Il Capitolo 12 costruisce il modello di Klein del piano iperbolico dentro una conica di $\mathbb{RP}^2$, con le corde come rette e una distanza ricavata dal birapporto del Capitolo 9. I piani finiti portano ai disegni sperimentali e ai codici, e la matrice di incidenza dell'@exr:rpp-incidence-matrix è il punto di partenza di quella teoria.

## Altri libri

Hartshorne legge Euclide con gli assiomi di Hilbert e costruisce un campo di coordinate a partire dai segmenti di un piano di Hilbert [@hartshorne2000]. Questo è un parente delle coordinate dell'@rem:rpp-coordinatization. Stillwell costruisce il piano proiettivo dalla prospettiva e dimostra Pappo e Desargues con le coordinate e con lo spazio nei Capitoli 5 e 6 [@stillwell2005]. Coxeter e Greitzer presentano i teoremi classici del piano reale con molte figure, nel Capitolo 3 [@coxeter1967].

Mathlib ha gli spazi proiettivi come `Projectivization`, con punti costruiti tramite `Projectivization.mk` e il criterio `Projectivization.mk_eq_mk_iff` per due vettori che danno lo stesso punto. I suoi sottospazi sono `Projectivization.Subspace`. In dimensione $3$ il prodotto vettoriale dà la congiungente, come `Projectivization.cross`, e il criterio del @thm:rpp-join-meet è `Projectivization.mk_eq_mk_iff_crossProduct_eq_zero`. Il numero di punti su un campo finito è `Projectivization.card`. Mathlib non contiene l'enunciato dei teoremi di Desargues e di Pappo [@mathlib2026].
