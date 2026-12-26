---
title: Note
source: content/N7-functional-analysis/01-banach-spaces/notes.md
source_hash: "fdc80d48"
translator: agent
reviewed_by: ""
---

## Storia

La tesi di Maurice Fréchet del 1906 definì una distanza su un insieme astratto attraverso le sue proprietà e studiò spazi di funzioni con distanze di questo tipo [@frechet1906]. Frigyes Riesz introdusse gli spazi $L^p$ nel 1910 [@riesz1910].

La tesi di Stefan Banach del 1922 prese come punto di partenza gli assiomi di uno spazio normato completo [@banach1922]. Hans Hahn e Norbert Wiener diedero definizioni simili più o meno nello stesso periodo [@pietsch2007]. Il libro di Banach del 1932 [@banach1932] raccoglie gli spazi di successioni e di funzioni di questo capitolo. Chiede se ogni spazio di Banach separabile ha una base e quali spazi sono isomorfi.

Juliusz Schauder definì le basi nel 1927 e dimostrò che i cappelli della @sec:bsp-bases ne formano una per $C[0, 1]$ [@schauder1927]. James Clarkson definì gli spazi uniformemente convessi nel 1936 e dimostrò le sue disuguaglianze per $L^p$ [@clarkson1936]. Pascual Jordan e John von Neumann dimostrarono nel 1935 che una norma viene da un prodotto scalare esattamente quando soddisfa la legge del parallelogramma [@jordanvonneumann1935]; il Capitolo 2 usa questo fatto. Per Enflo costruì uno spazio di Banach separabile senza la proprietà di approssimazione nel 1973, e quindi senza base [@enflo1973]. Il libro di Pietsch racconta tutta la storia [@pietsch2007].

## Dove porta

Il Capitolo 2 studia gli spazi la cui norma viene da un prodotto scalare, dove il @thm:bsp-nearest-point diventa il teorema di proiezione. Il Capitolo 3 studia gli operatori limitati tra gli spazi di questo capitolo e i loro duali, e il Capitolo 4 estende i funzionali con il teorema di Hahn-Banach. Il Capitolo 5 applica il teorema di Baire agli spazi di Banach, e la Sezione 5.6 torna sui sottospazi complementati. La Sezione 7.7 studia i punti estremi e dimostra che $c_0$ non è isometrico a uno spazio duale.

## Altri libri

[@folland1999, Capitolo 5] è una breve introduzione agli spazi normati e agli operatori limitati. [@brezis2011, Capitoli 3 e 4] dimostra la convessità uniforme di $L^p$ e la usa per la riflessività. [@albiackalton2016, Capitoli 1 e 2] studia le basi di Schauder e poi gli spazi $c_0$ e $\ell^p$ attraverso le loro basi.

In Mathlib [@mathlib2026], lo spazio $\ell^p$ è `lp`, completo per `lp.completeSpace`, e $c_0$ è lo spazio `ZeroAtInftyContinuousMap` su $\mathbb{N}$. La norma quoziente è `Submodule.Quotient.normedAddCommGroup`, con `quotient_norm_mk_eq` per la norma di una classe, e `Submodule.Quotient.completeSpace` dà il @thm:bsp-quotient-banach. Il completamento è `UniformSpace.Completion`, con la sua istanza `NormedSpace`. Gli spazi strettamente e uniformemente convessi sono `StrictConvexSpace` e `UniformConvexSpace`, i sottospazi complementati sono `Submodule.ClosedComplemented`, le basi di Schauder sono `SchauderBasis` e gli isomorfismi sono `ContinuousLinearEquiv`. Mathlib non ha ancora un sistema di Faber-Schauder.
