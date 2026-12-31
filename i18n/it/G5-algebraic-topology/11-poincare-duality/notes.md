---
title: Note
source: content/G5-algebraic-topology/11-poincare-duality/notes.md
source_hash: "c6d4bbbe"
translator: agent
reviewed_by: ""
---

## Storia

Poincaré enunciò la dualità $b_k = b_{n-k}$ per le varietà chiuse orientabili nel suo Analysis situs del 1895 [@poincare1895]. Heegaard criticò la dimostrazione e le definizioni nel 1898. Poincaré rispose nel suo primo complemento del 1899 con le celle duali della Sezione 11.1, e confrontò le matrici di incidenza di una triangolazione e della sua duale [@poincare1899b]. I coefficienti di torsione seguirono nel suo secondo complemento, e con questi la dualità di torsione nei gradi $k$ e $n - k - 1$ che il @cor:pdual-betti-symmetry dimostra.

Le lezioni del Colloquium di Veblen del 1922 diedero il primo resoconto sistematico della teoria combinatoria, con la dualità per le varietà date da complessi [@veblen1922]. Nello stesso anno Alexander dimostrò una dualità per il complementare di un complesso in una sfera, che generalizza il teorema di separazione di Jordan e Brouwer [@alexander1922]. Lefschetz costruì l'intersezione di cicli nel 1926, estese la dualità alle varietà con bordo e la usò per contare i punti fissi [@lefschetz1926]. De Rham dimostrò nel 1931 che i periodi delle forme chiuse danno la coomologia reale di una varietà differenziabile [@derham1931], il teorema della Sezione 11.7.

Il prodotto cap apparve insieme al prodotto cup nell'articolo di Whitney del 1938 [@whitney1938b]. La dimostrazione della Sezione 11.5, con supporti compatti e induzione sugli insiemi aperti, funziona per le varietà topologiche che non ammettono triangolazione.

## Dove porta

Il Capitolo 12 conta i punti fissi con le tracce. Su una varietà chiusa orientabile il numero di Lefschetz di un'applicazione è il numero di intersezione del suo grafico con la diagonale, per dualità su $M \times M$. G6 usa la forma di intersezione su $H_1$ di una superficie chiusa per i periodi delle forme olomorfe. La topologia differenziale definisce il grado e i numeri di intersezione delle sottovarietà con la trasversalità, e li identifica con gli accoppiamenti di questo capitolo. L'isomorfismo di Thom di un fibrato vettoriale generalizza il @thm:pdual-duality, e la segnatura della forma di intersezione è un numero caratteristico di una varietà $4$-dimensionale.

In Mathlib [@mathlib2026], il determinante è `Matrix.det` e le forme bilineari non degeneri sono `LinearMap.BilinForm.Nondegenerate`. Gli orientamenti di uno spazio vettoriale reale, cioè la situazione locale della @def:pdual-orientation, sono `Orientation`. La coomologia singolare, il prodotto cap, la classe fondamentale e la dualità di Poincaré non sono ancora in Mathlib.

## Altri libri

Hatcher [@hatcher2002, Sezione 3.3] dimostra la dualità con supporti compatti, come fa questo capitolo, e tratta gli orientamenti con il rivestimento $M_R$. Bredon [@bredon1993, Capitolo VI] tratta il prodotto cap e la dualità, con il prodotto di intersezione e il teorema del punto fisso di Lefschetz nello stesso capitolo.
