---
title: Note
source: content/G4-manifolds/05-vector-fields-flows/notes.md
source_hash: "8681d63d"
translator: agent
reviewed_by: ""
---

## Storia

La parentesi è più antica della varietà. Jacobi lavorò intorno al 1840 su sistemi di equazioni alle derivate parziali del primo ordine e formò la combinazione $A(B(f)) - B(A(f))$ di due operatori lineari, in cui le derivate seconde si cancellano. Nella stessa memoria dimostrò l'identità per tre parentesi di Poisson che oggi porta il suo nome. La memoria apparve dopo la sua morte, a cura di Clebsch [@jacobi1862] (@exr:vff-jacobi).

Lie trasformò questi operatori in geometria. Una trasformazione infinitesimale $Xf = \sum_i \xi_i \, \partial f/\partial x_i$ è un campo vettoriale, il suo gruppo a un parametro è il flusso, e una famiglia di campi genera un gruppo quando è chiusa rispetto alla parentesi. Lie ed Engel esposero la teoria nei tre volumi della *Theorie der Transformationsgruppen*, il primo del 1888 [@lie1888] (@exr:vff-lie). I flussi che commutano del @thm:vff-commuting-flows e le parentesi di rotazione della @prop:vff-rotation-brackets sono tra i loro primi esempi.

Poincaré studiò le curve di un campo nel piano e sulle superfici per la loro forma, non per le loro formule. Nella terza parte della sua memoria sulle curve definite da equazioni differenziali contò i punti singolari di un campo su una superficie per tipo. Trovò la relazione con il genere che la @sec:vff-link-g3 richiama [@poincare1885]. Hopf dimostrò il teorema generale nel 1927 [@hopf1927]. I flussi di Kronecker della @prop:vff-kronecker prendono il nome dal teorema di Kronecker del 1884 sulla densità dei multipli di un numero irrazionale modulo $1$.

## Dove porta

Il Capitolo 6 tratta $TM$ come un fibrato vettoriale e un campo vettoriale come una sua sezione. Si chiede quando $n$ campi possono formare una base in ogni punto, come su $S^3$ nell'@exr:vff-s3-frame. Il Capitolo 7 definisce la derivata di Lie dei tensori mediante la formula @eq:vff-lie-derivative. Il Capitolo 10 dimostra che ogni campo su una sfera di dimensione pari ha uno zero. Il Capitolo 11 dimostra il teorema di Frobenius: una famiglia di campi chiusa rispetto alla parentesi è tangente a una famiglia di sottovarietà, e questo estende il @thm:vff-flow-box da uno a più campi. Il Capitolo 12 trova i campi invarianti a sinistra di un gruppo di Lie, la cui parentesi è l'algebra di Lie, e le parentesi della @prop:vff-rotation-brackets come quelle di $SO(3)$. N10 studia il comportamento a lungo termine dei flussi, con i punti singolari della @sec:vff-canonical come punto di partenza.

## Altri libri

[@lee2013, Capitolo 8 e Capitolo 9] è la fonte più vicina a questo capitolo: campi vettoriali, la parentesi, curve integrali, flussi, il teorema del flusso e flussi che commutano, con la dimostrazione della dipendenza liscia nell'Appendice D. [@tu2011, Capitolo 14] tratta i campi vettoriali come derivazioni e la parentesi con prerequisiti più ridotti, e propone più esempi di curve integrali e flussi locali.

Mathlib definisce le curve integrali su varietà con `IsMIntegralCurve γ v` e la sua forma locale `IsMIntegralCurveAt` [@mathlib2026]. L'esistenza locale per un campo liscio su una varietà senza bordo è `exists_isMIntegralCurveAt_of_contMDiffAt_boundaryless`, l'unicità è `isMIntegralCurve_eq_of_contMDiff`, e `exists_isMIntegralCurve_of_isMIntegralCurveOn` costruisce una curva su tutto $\mathbb{R}$ a partire da un tempo uniforme, l'idea del @thm:vff-compact-complete. La parentesi su uno spazio normato è `VectorField.lieBracket`, e su una varietà è `VectorField.mlieBracket`, con `mlieBracket_swap` e l'identità di Jacobi `leibniz_identity_mlieBracket_apply`. Il pullback di un campo con un'applicazione è `VectorField.mpullback`. Mathlib non ha ancora il flusso di un campo vettoriale su una varietà né il teorema del flusso.
