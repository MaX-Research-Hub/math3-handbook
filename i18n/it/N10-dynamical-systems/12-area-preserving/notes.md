---
title: Note
source: content/N10-dynamical-systems/12-area-preserving/notes.md
source_hash: "6819ca16"
translator: agent
reviewed_by: ""
---

## Storia

La memoria di Poincaré sul problema dei tre corpi [@poincare1890] introdusse le sezioni di un flusso, la ricorrenza e i punti omoclinici. Il suo ultimo articolo [@poincare1912] enuncia il teorema del punto fisso per le applicazioni a torsione dell'annulo, che Birkhoff dimostrò [@birkhoff1913a]; il libro di Birkhoff [@birkhoff1927] trovò le orbite periodiche del biliardo come massimi del perimetro. Kolmogorov [@kolmogorov1954] annunciò la persistenza dei tori invarianti, Arnold [@arnold1963] lo dimostrò per hamiltoniane analitiche e Moser [@moser1962] per applicazioni a torsione lisce. Hénon e Heiles [@henon1964] osservarono al calcolatore la rottura dei tori. Chirikov [@chirikov1979] studiò l'applicazione standard e la sovrapposizione delle risonanze, e Greene [@greene1979] trovò il punto in cui si rompe la circonferenza aurea. MacKay e Percival [@mackay1985] e Mather [@mather1984] dimostrarono per quali valori non esistono circonferenze invarianti. Bunimovich [@bunimovich1979] dimostrò l'ergodicità dello stadio. Meiss ha scritto una rassegna sull'argomento [@meiss1992].

## Dove porta

C20, *Matematica della Terra e del cielo*, usa il teorema KAM al moto dei pianeti. La teoria ergodica dello stadio e dei biliardi iperbolici fa parte di N16.

## Altri libri

[@arnold1989] tratta la meccanica hamiltoniana, la geometria simplettica e il teorema KAM. [@moser1973] dimostra il teorema della torsione e parla di moti stabili e casuali. [@katok1995] tratta le applicazioni a torsione e biliardi, [@tabachnikov2005] i biliardi e [@guckenheimer1983] le applicazioni di Poincaré degli oscillatori forzati.

In Mathlib [@mathlib2026], `Matrix.symplecticGroup` è il gruppo della @def:apm-symplectic-matrix, con $J$ di segno opposto. `SymplecticGroup.mem_iff'` dà la condizione $M^{\mathsf T} J M = J$, e `SymplecticGroup.symplectic_det` dice che $\det M$ è un'unità. `Matrix.det_fin_two` e `Matrix.det_fin_two_of` calcolano i determinanti $2 \times 2$ (@exr:apm-lean). Il @thm:apm-recurrence è `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem`, e la sua stima di $n$ è `MeasureTheory.MeasurePreserving.exists_mem_iterate_mem_of_measure_univ_lt_mul_measure`. Il @thm:apm-generating-function e il @thm:apm-kam non sono ancora in Mathlib.
