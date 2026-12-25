---
title: Note
source: content/G2-classical-geometry/10-hyperboloid/notes.md
source_hash: "d5e6d635"
translator: agent
reviewed_by: ""
---

## Storia

Girolamo Saccheri studiò il caso dell'angolo acuto nel 1733 e credette di averlo confutato [@saccheri1733]. Nikolaj Lobačevskij pubblicò nel 1829 una geometria con molte parallele, e il suo riepilogo tedesco del 1840 dà l'angolo di parallelismo del @thm:hyb-angle-of-parallelism [@lobachevsky1840]. János Bolyai trovò la stessa geometria e la stampò nel 1832 come appendice di un libro di suo padre [@bolyai1832]. Nessuno dei due aveva un modello, quindi nessuno dei due poteva dimostrare che la geometria è priva di contraddizioni.

Felix Klein costruì il modello proiettivo del disco nel 1871 [@klein1871], mostrando che la geometria è priva di contraddizioni quanto la geometria euclidea. Wilhelm Killing fece calcoli con i punti dell'iperboloide nel 1880 [@killing1880], e Henri Poincaré utilizzò l'iperboloide e il gruppo di Lorentz nel 1881 per studiare le forme quadratiche [@poincare1881]. Hermann Minkowski portò la forma nella fisica nella sua lezione del 1908 [@minkowski1909]. William Reynolds scrisse nel 1993 [@reynolds1993] una breve esposizione del modello per studenti e le nostre dimostrazioni ne seguono lo spirito.

## Dove porta questo capitolo

Il Capitolo 11 porta il piano al disco di Poincaré e al semipiano superiore, dove gli angoli sono quelli veri, e dimostra che l'area di un triangolo è uguale al suo difetto. Il Capitolo 12 prende le corde della @sec:hyb-parallels come modello di Klein e colloca tutte e tre le geometrie nel programma di Klein. G3 ritrova $\mathbf{H}^2$ come superficie completa di curvatura $-1$.

## Altri libri

Ratcliffe (2019) sviluppa il modello dell'iperboloide in qualsiasi dimensione, con il gruppo di Lorentz, nei Capitoli 3 e 4 [@ratcliffe2019]. Cannon, Floyd, Kenyon e Parry (1997) confrontano cinque modelli del piano iperbolico con formule per passare da uno all'altro [@cannon1997]. Stillwell (2005) arriva al piano iperbolico dalla sfera, come facciamo noi [@stillwell2005].

Mathlib ha `Real.arcosh` con `Real.cosh_arcosh`, la segnatura di una forma quadratica tramite `QuadraticForm.sigPos` e `QuadraticForm.sigNeg`, e le riflessioni come `Module.reflection`. Ha il semipiano superiore con la sua distanza, `UpperHalfPlane.dist_eq`. Non ha ancora un modello dell'iperboloide né un gruppo di Lorentz [@mathlib2026].
