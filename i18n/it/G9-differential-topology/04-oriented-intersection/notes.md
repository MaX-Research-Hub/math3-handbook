---
title: Note
source: content/G9-differential-topology/04-oriented-intersection/notes.md
source_hash: "11538a92"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré contò nel 1885 i punti singolari di un campo di direzioni su una superficie chiusa di genere $p$. I nodi e i fuochi meno le selle sono $2 - 2p$ [@poincare1885]. Nelle nostre parole, questi sono gli indici $1$ e $-1$. Brouwer definì il grado di un'applicazione tra varietà di qualsiasi dimensione [@brouwer1911]. Hopf lo usò in due articoli che si susseguono nello stesso volume dei *Mathematische Annalen*. Il primo classifica le applicazioni di una varietà chiusa orientata nella sfera con il grado [@hopf1927c]. Il secondo dimostra il teorema sui campi vettoriali in ogni dimensione [@hopf1927]. Lefschetz contò le intersezioni di cicli e in questo modo i punti fissi di un'applicazione, nel 1926 [@lefschetz1926].

L'integrale @eq:oint-gauss è più antico di tutto questo. Gauss lo scrisse in una nota datata 22 gennaio 1833. La nota apparve dopo la sua morte, nel quinto volume delle sue opere raccolte [@gauss1867]. Lì lo chiama un problema principale al confine tra la geometria di posizione e la geometria di grandezza, consistente nel contare come due curve chiuse si avvolgono l'una attorno all'altra.

La formula dell'@exr:oint-calugareanu è dovuta a Călugăreanu [@calugareanu1961]. Fuller [@fuller1971] diede al *writhe* il suo nome e il suo significato di valore medio. È la media, su tutte le direzioni, della somma dei segni degli incroci della curva con se stessa che si vedono da quella direzione. Aveva in mente il DNA chiuso, le cui due catene formano un nastro.

## Dove porta

Un esercizio del Capitolo 5 tratta il teorema di Poincaré e Hopf per una varietà con bordo e un campo che vi punta verso l'esterno. Il Capitolo 6 trova funzioni i cui gradienti hanno pochi zeri, e il Capitolo 7 annulla due zeri di segno opposto con una modifica della funzione. Il Capitolo 8 sostituisce i punti del @thm:oint-hopf-degree con sottovarietà munite di un campo di riferimenti del fibrato normale, e questo dà tutte le classi di omotopia di applicazioni in una sfera. La Sezione 8.4 confronta l'invariante di Hopf di G5 con un numero di allacciamento. Il Capitolo 9 elimina due incroci di segno opposto con un'isotopia di una sottovarietà, il che richiede più di un'omotopia.

La dimostrazione del @thm:oint-lefschetz-count usa una varietà. Il risultato @thm:lef-lefschetz vale per poliedri compatti ma dà solo l'esistenza di un punto fisso. G11 ritorna al numero di Eulero: lì è l'integrale di una forma costruita dalla curvatura del fibrato. Per una superficie è il teorema di Gauss e Bonnet di G3. F3 tratta il numero di avvolgimento nel piano con integrali complessi. Il nostro @alg:oint-planar-index conta gli zeri di un polinomio complesso in un rettangolo, con moltiplicità, e usa solo frazioni esatte.

Mathlib [@mathlib2026] ha l'integrale sulla circonferenza dell'@exr:oint-lean-index, ma nessuna trasversalità di un'applicazione a una sottovarietà, nessun numero di intersezione, nessun grado di applicazioni tra varietà e nessun teorema di Poincaré e Hopf.

## Altri libri

Guillemin e Pollack [@guillemin1974, Capitolo 3] definiscono il numero orientato nello stesso modo, con la stessa regola per la controimmagine, e conducono ai teoremi di Lefschetz, Poincaré e Hopf. Milnor [@milnor1965, Sezioni 5-7] è la via più breve al grado e agli zeri di un campo. Bott e Tu [@bott1982, Sezioni 6 e 11] trattano la parte con le forme differenziali e proseguono con la classe di Eulero di un fibrato.
