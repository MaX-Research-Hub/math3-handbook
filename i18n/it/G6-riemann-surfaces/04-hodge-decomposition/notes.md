---
title: Note
source: content/G6-riemann-surfaces/04-hodge-decomposition/notes.md
source_hash: "820a5b82"
translator: agent
reviewed_by: ""
---

## Storia

Green nel 1828 ragionò partendo dalla fisica e concluse che il potenziale di cui aveva bisogno esiste, poiché una carica elettrica su un conduttore deve trovare un equilibrio [@green1828]. Riemann fece del principio del minimo la base della sua teoria delle funzioni nella dissertazione del 1851 e nell'articolo sulle funzioni abeliane del 1857 [@riemann1851; @riemann1857], e diede al principio il nome di Dirichlet. Weierstrass lesse la sua obiezione all'Accademia di Berlino il 14 luglio 1870, con l'esempio dell'@ex:hodg-weierstrass [@weierstrass1870]. Nello stesso anno Schwarz risolse il problema di Dirichlet su molte regioni con un metodo alternante che non usa un minimo [@schwarz1870].

Hilbert tornò al minimo nel 1900 [@hilbert1900]. Il libro di Weyl del 1913 costruì la teoria delle superfici di Riemann sul metodo di Hilbert [@weyl1913]. Nel 1940 Weyl sostituì il minimo con la proiezione ortogonale e dimostrò il lemma che porta il suo nome [@weyl1940]. Il libro di Hodge del 1941 tratta le forme armoniche di ogni grado su varietà di ogni dimensione [@hodge1941]. Il libro di Courant descrive il principio e i suoi usi [@courant1950].

## Dove porta

Il Capitolo 5 usa le funzioni del @thm:hodg-functions-exist per trovare divisori e fibrati in rette. Il Capitolo 6 dimostra il teorema di Riemann-Roch dal @cor:hodg-dbar. Il Capitolo 7 studia i periodi dei $g$ differenziali olomorfi e usa differenziali del terzo tipo. Il Capitolo 8 dimostra che ogni superficie di Riemann compatta è una curva algebrica. Il Capitolo 9 parte dal dipolo del @thm:hodg-singularities su una superficie semplicemente connessa.

In Mathlib [@mathlib2026], il completamento di uno spazio normato è `UniformSpace.Completion`. Il teorema di proiezione si trova nei file su `Submodule.HasOrthogonalProjection`. Non abbiamo trovato lì il lemma di Weyl, l'operatore stella su una superficie di Riemann né la decomposizione di Hodge.

## Altri libri

Donaldson [@donaldson2011] risolve l'equazione $\Delta \varphi = \rho$ su una superficie compatta con il teorema di rappresentazione di Riesz e il lemma di Weyl, nel modo abbozzato nella Sezione 4.8. Forster [@forster1981] risolve l'equazione $\bar\partial f = \eta$ su dischi e usa invece la coomologia dei fasci.
