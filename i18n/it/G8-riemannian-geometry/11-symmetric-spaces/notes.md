---
title: Note
source: content/G8-riemannian-geometry/11-symmetric-spaces/notes.md
source_hash: "80b4c619"
translator: agent
reviewed_by: ""
---

## Storia

Cartan [@cartan1926] studiò gli spazi riemanniani la cui curvatura è conservata dal trasporto parallelo e si propose di trovare tutti quelli che non sono prodotti. Scrive che un problema di Schouten e suo sul parallelismo assoluto lo portò a questi spazi. Levy aveva cercato questi spazi in modo indipendente e nominò solo quelli di curvatura costante. Cartan dimostra che uno spazio di questo tipo ha una simmetria in ogni punto, e il viceversa, che è il @thm:rsym-parallel-curvature. Uno dei suoi due metodi usa l'elenco dei gruppi reali semplici che aveva elaborato nel 1914. La dimostrazione del @thm:rsym-maximal-flats risale alla breve nota di Hunt [@hunt1956b] sui gruppi compatti. Il libro di Helgason [@helgason2001] è l'esposizione standard della teoria.

Karcher [@karcher2014] racconta la storia del centro di massa. Riporta che Cartan usò minimi di funzioni convesse su varietà di curvatura negativa molto prima. Grove e Karcher diedero la costruzione nel 1973 per insiemi piccoli in varietà generali, e [@karcher1977] ha stime migliori. Moakher [@moakher2005] confronta le due medie di matrici: la media aritmetica appartiene alla metrica euclidea, e la media geometrica alla metrica @eq:rsym-spd-metric.

## Dove porta

Il Capitolo 12 trova le forme armoniche e i campi di Killing di una varietà compatta, e gli spazi simmetrici ne sono i casi di prova. Il volume G30 pianificato studia quozienti degli spazi di tipo non compatto con volume finito. G12 prende da qui i tori massimali e il rango.

## Altri libri

[@helgason2001, Capitolo IV] introduce gli spazi simmetrici, il Capitolo V li scompone, e i Capitoli VI e VII trattano il tipo non compatto e quello compatto. [@oneill1983, Capitoli 8 e 11] e [@petersen2016, Capitolo 10] sono più brevi. [@milnor1963, Parte IV] usa la simmetria per le geodetiche dei gruppi compatti. [@kobayashinomizu1963] dimostra il teorema di de Rham.

Mathlib ha le algebre di Lie come `LieAlgebra`, i loro omomorfismi come `LieHom`, e le matrici definite positive come `Matrix.PosDef`. Non contiene ancora spazi simmetrici [@mathlib2026].
