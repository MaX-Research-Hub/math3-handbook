---
title: Note
source: content/G2-classical-geometry/02-plane-isometries/notes.md
source_hash: "b18aa35d"
translator: agent
reviewed_by: ""
---

## Storia

Euclide dimostra il primo teorema di congruenza, la Proposizione 4 del Libro I, sovrapponendo un triangolo all'altro, e la traduzione di Thomas Heath discute a lungo questo metodo di sovrapposizione [@heath1908]. I movimenti che Euclide usa senza dare loro un nome sono le isometrie di questo capitolo. Michel Chasles dimostrò nel 1830 che ogni spostamento di un corpo rigido nello spazio è un moto elicoidale, una rotazione attorno a un asse seguita da una traslazione lungo lo stesso asse [@chasles1830]. La sua forma piana è il @thm:ipl-chasles, mentre la forma nello spazio è l'@exr:ipl-chasles-motion.

Stanisław Mazur e Stanisław Ulam dimostrarono nel 1932 che ogni isometria di uno spazio normato reale su un altro è affine [@mazurulam1932]. Nel piano con il prodotto scalare la dimostrazione del @thm:ipl-affine è più breve. Hermann Weyl diede alla lista dei gruppi finiti di isometrie del piano il nome di Leonardo da Vinci nelle sue lezioni del 1952 sulla simmetria [@weyl1952]. Leonardo aveva usato questi gruppi per disporre cappelle attorno a un edificio centrale. Il libro di Weyl tratta anche i fregi e i motivi da carta da parati che compaiono nel Capitolo 4.

## Dove porta questo capitolo

Il Capitolo 3 trova le isometrie dello spazio, dove servono al massimo quattro riflessioni e compaiono i moti elicoidali dell'@exr:ipl-chasles-motion. Il Capitolo 4 trova i gruppi discreti di isometrie del piano con traslazioni in due direzioni, i diciassette gruppi cristallografici piani. Il Capitolo 5 elimina la condizione di ortogonalità su $A$ e studia tutte le trasformazioni affini $x \mapsto Ax + b$. Il Capitolo 7 studia le isometrie della sfera, che sono gli elementi di $O(3)$. Il Capitolo 11 aggiunge alle riflessioni rispetto a rette le inversioni rispetto a circonferenze e ottiene le trasformazioni di Möbius, che generalizzano la forma complessa della @prop:ipl-complex-form. Il Capitolo 12 mostra che il teorema delle tre riflessioni vale anche nei piani iperbolico ed ellittico.

## Altri libri

[@armstrong1988] tratta le isometrie del piano e i gruppi finiti di simmetrie dal punto di vista della teoria dei gruppi. [@martin1982] costruisce la geometria del piano tramite composizioni di riflessioni, con molti esercizi nello stile della @sec:ipl-composition. [@hartshorne2000, S17], «Moti rigidi e LAL», collega i moti rigidi del piano all'assioma di congruenza lato-angolo-lato. In Mathlib [@mathlib2026] la riflessione rispetto a un sottospazio affine è `EuclideanGeometry.reflection`, con `EuclideanGeometry.reflection_reflection` e `EuclideanGeometry.dist_reflection`. Il teorema di Mazur e Ulam è `IsometryEquiv.toRealAffineIsometryEquiv`, e i gruppi $O(n)$ e $SO(n)$ di matrici sono `Matrix.orthogonalGroup` e `Matrix.specialOrthogonalGroup`. Un'omotetia è `AffineMap.homothety`.
