---
title: Note
source: content/A9-lie-algebras/01-lie-algebras/notes.md
source_hash: "83b7d73d"
translator: agent
reviewed_by: ""
---

## Cenni storici

Sophus Lie studiò i gruppi continui di trasformazioni a partire dagli anni settanta dell'Ottocento. Scoprì che le loro trasformazioni infinitesime sono chiuse rispetto a una parentesi. Sviluppò la teoria in tre volumi con Friedrich Engel, e il primo apparve nel 1888 [@lie1888]. Wilhelm Killing prese l'algebra delle trasformazioni infinitesime come oggetto di studio, senza i gruppi. In quattro articoli tra il 1888 e il 1890 studiò la struttura di queste algebre e trovò quelle semplici su $\mathbb{C}$ [@killing1888]. L'espressione «algebra di Lie» comparve negli anni trenta del Novecento; prima di allora gli oggetti erano gruppi infinitesimi. Hawkins fa risalire la disciplina a Lie e Killing e poi a Cartan e Weyl [@hawkins2000], mentre Stillwell la costruisce a partire dai gruppi di matrici [@stillwell2008].

## Dove porta questo capitolo

Il Capitolo 2 determina tutti i moduli di dimensione finita di $\mathfrak{sl}_2$ su $\mathbb{C}$. Il Capitolo 3 studia le algebre risolubili e nilpotenti, come $\mathfrak{b}_n$, $\mathfrak{n}_n$ e l'algebra di Heisenberg. Il Capitolo 4 introduce la forma di Killing, dimostra che ogni derivazione di un'algebra semisemplice è interna e distingue le algebre reali $\mathfrak{so}_3$ e $\mathfrak{sl}_2(\mathbb{R})$. Il Capitolo 10 costruisce l'algebra inviluppante universale, i cui moduli sinistri sono i moduli di Lie della Sezione 1.7.

In Mathlib [@mathlib2026], un'algebra di Lie è un `LieRing` dotato di una struttura `LieAlgebra` su un anello commutativo, e l'identità di Jacobi è `lie_jacobi`. La parentesi di un anello associativo è `Ring.lie_def`, che dà la @prop:lalg-associative. Il prodotto vettoriale è `crossProduct`, con `jacobi_cross`, `leibniz_cross`, `cross_anticomm` e l'istanza `Cross.lieRing`. Le algebre classiche sono `LieAlgebra.SpecialLinear.sl`, `LieAlgebra.Orthogonal.so` e `LieAlgebra.Symplectic.sp`. Altri nomi sono `LieSubalgebra`, `LieIdeal`, `LieHom`, `LieAlgebra.center`, `LieDerivation` con `LieDerivation.ad`, `LieModule`, `LieModule.IsIrreducible`, `LieAlgebra.IsSimple` e `IsLieAbelian`. Il @thm:lalg-sl2-simple, la @prop:lalg-dim-two e la @prop:lalg-so4 non sono presenti in Mathlib in questa forma, così come l'algebra di Heisenberg e le costanti di struttura.

## Altri libri

[@humphreys1972, Capitolo 1] tratta questo capitolo in quattordici pagine. [@erdmannwildon2006, Capitolo 3] classifica le algebre di Lie di dimensione al più $3$ su $\mathbb{C}$, argomento dell'@exr:lalg-dim-three. [@fultonharris1991] parte dai gruppi, e [@hall2015, Capitolo 3] definisce l'algebra di Lie di un gruppo di Lie matriciale tramite l'esponenziale, come nella Sezione 1.8.
