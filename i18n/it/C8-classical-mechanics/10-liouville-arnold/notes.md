---
title: Note
source: content/C8-classical-mechanics/10-liouville-arnold/notes.md
source_hash: "17ab15aa"
translator: agent
reviewed_by: ""
---

## Storia

Liouville presentò una nota al Bureau des Longitudes nel giugno 1853, e fu pubblicata nel 1855 [@liouville1855]. La nota afferma che $n$ integrali le cui parentesi si annullano sono sufficienti: gli $n$ integrali rimanenti si ottengono da una funzione con delle derivate. Questo è l'@exr:larn-liouville-note, e i tori non compaiono. Le lezioni di Jacobi trattano molti problemi che si possono risolvere in questo modo, tra cui le geodetiche su un ellissoide [@jacobi1866] (@exr:larn-ellipsoid).

Prima che la meccanica quantistica assumesse la sua forma attuale, i fisici ammettevano solo quei tori di un atomo le cui azioni sono multipli interi di una costante. Per il problema di Keplero con $E = -mk^2/(2\Lambda^2)$ questo dà i livelli energetici dell'idrogeno.

Henri Mineur pubblicò un articolo sui sistemi con $n$ integrali in involuzione nel 1936 [@mineur1936]. La rassegna [@pelayovungoc2011] afferma che Mineur enunciò il teorema sui tori e le variabili azione-angolo per $\mathbb{R}^n \times \mathbb{R}^n$ negli anni trenta. Afferma anche che Arnold non conosceva questo lavoro e dimostrò il caso generale nel 1963. La sua rassegna del 1963 studia sistemi perturbati e il moto dei pianeti [@arnold1963b], e il suo libro dà il teorema con una dimostrazione [@arnold1989].

## Dove porta

Le dimostrazioni vengono da G4, capitoli 3, 5, 9 e 10, dal toro e dal cambio di variabili in N2, da A1, capitolo 9, e dai capitoli 5, 7 e 8 di questo volume. Le forme $d\varphi_j$ sul toro e i loro integrali lungo $\gamma_j$ sono alla base di $H^1(T^2)$ nella @prop:drc-torus per $n = 2$. I campi in commutazione possono anche essere raddrizzati localmente con il @thm:frb-commuting-frame. La @prop:hjac-kepler risolve il problema di Keplero per separazione delle variabili, e la @prop:hjac-delaunay trova coordinate canoniche con le azioni $\Lambda$, $M$ e $M_3$. Il Capitolo 11 aggiunge un termine piccolo a $E(I)$. Parte dalla @def:larn-frequency-map e richiede i piccoli divisori $\langle z, \nu\rangle$ dell'@eq:larn-weyl-rate nella @prop:kam-homological e nel @thm:kam-kam. G16 prosegue con la geometria simplettica.

## Altri libri

[@arnold1989, §§49-51] è la fonte classica: il teorema, le variabili azione-angolo e le medie. [@josesaletan1998, Capitolo 6] lavora con molti esempi di fisica. [@goldsteinpoolesafko2002, Capitolo 10] deriva le azioni dall'equazione di Hamilton-Jacobi e tratta in dettaglio il problema di Keplero.
