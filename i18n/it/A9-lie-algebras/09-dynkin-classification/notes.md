---
title: Note
source: content/A9-lie-algebras/09-dynkin-classification/notes.md
source_hash: "2bf50fd0"
translator: agent
reviewed_by: ""
---

## Storia

Killing trovò l'elenco delle algebre di Lie semplici. La sua serie di articoli iniziò nel 1888 [@killing1888]. Il secondo [@killing1888b] lavora con gli interi di una base, che oggi chiamiamo interi di Cartan, e contiene l'algebra $G_2$. Le sue dimostrazioni avevano lacune, e il suo elenco conteneva due algebre eccezionali di rango $4$ che sono la stessa algebra. Nella sua tesi del 1894 Cartan diede dimostrazioni complete e vide che le due algebre sono isomorfe [@cartan1894]. Hawkins racconta questa storia in dettaglio [@hawkins2000] e Coleman descrive l'articolo con la classificazione [@coleman1989].

I grafi arrivarono quarant'anni dopo. Coxeter li usò per i gruppi generati da riflessioni [@coxeter1934]. Van der Waerden classificò i sistemi di radici per via geometrica nel 1933 [@waerden1933]. Dynkin introdusse le radici semplici e disegnò il diagramma di una base [@dynkin1947]. Con essi la classificazione divenne breve, e la dimostrazione del @thm:dynk-diagrams segue il suo metodo.

Killing e Cartan dovettero trattare ogni algebra eccezionale separatamente. Serre mostrò nel 1966 che le relazioni della @def:dynk-serre-relations definiscono l'algebra per ogni matrice di Cartan [@serre1966]. Geck diede una costruzione breve per mezzo di matrici nel 2017 [@geck2017]. Gabriel trovò di nuovo i diagrammi A, D ed E nel suo teorema sui quiver [@gabriel1972]. Baez spiega come gli ottetti siano collegati a tutte e cinque le algebre eccezionali [@baez2002].

## Dove porta questo capitolo

Il Capitolo 11 trova i moduli delle algebre dell'elenco, e il Capitolo 12 calcola i loro caratteri e le loro dimensioni. Entrambi usano la matrice di Cartan. Per matrici a interi più generali, relazioni simili portano ad algebre di dimensione infinita, le algebre di Kac-Moody del volume *Algebre di Kac-Moody*. Il volume *Rappresentazioni di quiver* dimostra il teorema di Gabriel.

In Mathlib [@mathlib2026] la matrice della @def:dynk-cartan-matrix è `RootPairing.Base.cartanMatrix`, con lo stesso ordine degli indici. Mathlib enuncia il @thm:dynk-cartan-determines come `RootPairing.Base.equivOfCartanMatrixEq`. Le matrici `CartanMatrix.A`, `CartanMatrix.B`, `CartanMatrix.C`, `CartanMatrix.D`, `CartanMatrix.E` e `CartanMatrix.F₄` coincidono con le nostre, con i numeri spostati di $1$ perché Lean parte da $0$. La matrice `CartanMatrix.G₂` è la trasposta della nostra, quindi la sua prima radice è quella lunga.

`Matrix.ToLieAlgebra` definisce un'algebra di Lie tramite le relazioni di Serre di una matrice $A$, ma con $[H_i, E_j] = A_{ij}E_j$. Nella nostra notazione questa è $L(C)$ dove $C$ è la trasposta di $A$. Quindi `CartanMatrix.B` con $n \geq 3$ dà lì le relazioni del nostro tipo $C_n$. `RootPairing.GeckConstruction.lieAlgebra` è la costruzione di Geck. Nella versione che usiamo, la classificazione dei diagrammi, il teorema di Serre e la classificazione delle algebre semplici non sono in Mathlib. Una versione successiva contiene la classificazione dei diagrammi, come `Matrix.IsFiniteCartan.hasDynkinType`.

## Altri libri

[@humphreys1972, Capitolo III] ha la stessa dimostrazione della classificazione dei diagrammi, e la sua Sezione 18 dimostra il teorema di Serre. [@erdmannwildon2006] dà la classificazione dei diagrammi con molti dettagli ed enuncia il teorema di Serre senza la dimostrazione. [@serre1966] è la fonte delle relazioni. [@fultonharris1991] contiene la classificazione dei diagrammi e costruzioni di algebre eccezionali. Le tabelle di [@bourbaki1968] elencano per ogni tipo le radici, la radice massima e la matrice di Cartan.
