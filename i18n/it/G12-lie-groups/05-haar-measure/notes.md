---
title: Note
source: content/G12-lie-groups/05-haar-measure/notes.md
source_hash: "0a1e719a"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1897 Hurwitz costruì invarianti di un gruppo continuo mediante integrazione sul gruppo, prendendo come esempio principale i gruppi di rotazione [@hurwitz1897]. Weyl usò questi integrali per le rappresentazioni dei gruppi semisemplici [@weyl1925]. Haar costruì una misura invariante su ogni gruppo localmente compatto con base numerabile [@haar1933]. Weil dimostrò esistenza e unicità per tutti i gruppi localmente compatti [@weil1940].

Crofton studiò rette tratteggiate a caso in un piano [@crofton1868]. Stewart scrisse matrici ortogonali casuali come prodotti di riflessioni di Householder [@stewart1980]. Diaconis e Shahshahani diedero un algoritmo che usa una catena di sottogruppi di un gruppo compatto [@diaconisshahshahani1987]. Per $n$ grande, Weingarten confrontò le medie di prodotti di elementi con quelle di numeri normali indipendenti [@weingarten1978]. Collins e Śniady hanno formule esatte per polinomi negli elementi di una matrice unitaria casuale, per ogni $n$ [@collinssniady2006].

## Altri libri

[@knapp2023, Chapter VIII] e [@lee2013, Chapter 16] trattano l'integrazione sui gruppi di Lie e sulle varietà. Per i gruppi compatti vedi [@broeckertomdieck1985, Chapter I] e [@duistermaatkolk2000, Chapter 3].

Alcuni autori chiamano l'inverso del nostro $\Delta_G$ la funzione modulare. Mathlib lo fa in `MeasureTheory.Measure.modularCharacter` [@mathlib2026]. Contiene anche `MeasureTheory.Measure.haarMeasure` e `haarMeasure_unique`, e misure sui quozienti in `Haar/Quotient.lean`.

Il Capitolo 6 usa le medie per $SU(2)$, e il Capitolo 7 per tutti i gruppi compatti.
