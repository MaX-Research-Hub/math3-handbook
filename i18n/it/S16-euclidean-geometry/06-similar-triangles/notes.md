---
title: Note
source: content/S16-euclidean-geometry/06-similar-triangles/notes.md
source_hash: "3835fef4"
translator: agent
reviewed_by: ""
---

## Storia

Talete di Mileto visse circa 600 anni prima di Cristo e i Greci lo considerano il loro primo matematico. Non ci è giunto alcun suo scritto [@oconnor1999ts]. La storia della piramide proviene da autori molto posteriori. Diogene Laerzio racconta che Talete misurò le piramidi dalle loro ombre nell'ora in cui l'ombra di un uomo è lunga quanto l'uomo. Plutarco racconta la versione con un bastone a un'ora qualsiasi, che richiede le proporzioni uguali di questo capitolo [@heath1921v1]. In tedesco il teorema di Talete è chiamato teorema delle semirette; in Francia, come in Italia, porta il nome di Talete [@mathlog2018].

La teoria dei triangoli simili è il Libro VI degli *Elementi* di Euclide [@heath1908]. La sua prima proposizione è il @lem:smr-same-height: i triangoli con la stessa altezza stanno tra loro come le loro basi. La seconda è il teorema di Talete e il suo inverso, dimostrato con le aree come nella @sec:smr-intercept [@joyce1996vi2]. La terza è il teorema della bisettrice, la quarta il criterio AA [@joyce1996vi4], la quinta il criterio LLL e la sesta il criterio LAL. La Proposizione 19 afferma che i triangoli simili stanno tra loro nel «rapporto duplicato» dei loro lati, il rapporto $k^2$ del @thm:smr-area-ratio.

Euclide poté fare questo solo dopo il Libro V, la teoria delle proporzioni [@joyce1996v]. I Greci avevano scoperto che la diagonale e il lato di un quadrato non hanno una misura comune: nessun pezzo entra un numero intero di volte in entrambi. Quindi un rapporto tra due lunghezze non deve essere un rapporto tra due numeri interi. Eudosso di Cnido, un contemporaneo più giovane di Platone [@oconnor1999eu], definì quando due rapporti sono uguali confrontandoli con tutti i rapporti tra numeri interi: è lo stringere tra frazioni dell'@rem:smr-not-fractions. Più di 2000 anni dopo Richard Dedekind usò la stessa idea per definire i numeri reali [@oconnor1998de].

John Wallis dimostrò nel 1663 che l'assioma delle parallele si ricava supponendo che per ogni triangolo esista un triangolo simile di qualsiasi grandezza [@oconnor1996ne]. Nella geometria di Lobačevskij e Bolyai, descritta nelle note del Capitolo 3, non esistono triangoli simili tranne quelli congruenti: lì, tre angoli fissano la grandezza di un triangolo.

Hilbert costruì per i suoi assiomi una teoria delle proporzioni che non richiede né approssimazioni né numeri reali, con un teorema di Pascal su sei punti su due rette [@hilbert1902]. Birkhoff seguì la strada opposta. I suoi assiomi contengono i numeri reali attraverso il righello e il goniometro, e tra i suoi quattro assiomi mise il criterio LAL per i triangoli simili [@birkhoff1932]. I nostri Assiomi da 1 a 6 si collocano tra i due: prendiamo i numeri reali dal righello, come fece Birkhoff, e dimostriamo il LAL per i triangoli simili dall'assioma delle parallele.

## Dove porta questo capitolo

Il Capitolo 7 aggiunge le due equazioni dell'@ex:smr-altitude e dimostra il teorema di Pitagora. Il Capitolo 8 usa i triangoli simili per corde e secanti che si intersecano: i prodotti delle loro parti sono uguali. Il Capitolo 9 mostra che le mediane di un triangolo si incontrano in un punto che le divide ciascuna nel rapporto $2 : 1$, con la corda dei punti medi e una coppia di triangoli simili. Il Capitolo 12 introduce le coordinate nel piano, dove un ingrandimento dall'origine con fattore $k$ è la funzione $(x, y) \mapsto (kx, ky)$.

In S19 i rapporti dei lati di un triangolo rettangolo diventano il seno, il coseno e la tangente di un angolo. Questi rapporti dipendono solo dall'angolo, non dalla grandezza del triangolo, perché due triangoli rettangoli con un angolo acuto uguale sono simili per il @thm:smr-aa. Mappe e planimetrie, i disegni in scala di S9, Capitolo 10, si basano sugli stessi teoremi.

## Altri libri

Kiselev [@kiselev2006] dimostra il teorema di Talete prima per le frazioni e poi per un limite, nell'ordine dell'@rem:smr-not-fractions, e ha una sezione sui poligoni simili. Jacobs [@jacobs2003] propone molti problemi di misura con ombre, specchi e mappe. Hadamard [@hadamard2008] tratta le proporzioni con cura e ha esercizi difficili sul teorema della bisettrice e sulla divisione in un dato rapporto. Rusczyk [@rusczyk2006] ha un capitolo di problemi di gara con triangoli simili, nello stile dell'@exr:smr-poles e dell'@exr:smr-square-in-triangle.
