---
title: Note
source: content/A7-commutative-algebra/06-nullstellensatz/notes.md
source_hash: "dda0122e"
translator: agent
reviewed_by: ""
---

## Storia

Hilbert dimostrò il teorema degli zeri nel 1893, in un articolo sugli invarianti [@hilbert1893]. Lo enunciò per polinomi omogenei ed eliminò le variabili una dopo l'altra con i risultanti, come fa l'@exr:nlst-hilbert. Lo stesso articolo contiene una forma omogenea della normalizzazione di Noether. [@stevens2023] segue questa dimostrazione e le altre dimostrazioni dei primi tempi in dettaglio.

Rabinowitsch dedusse la forma forte da quella debole in un articolo di tredici righe [@rabinowitsch1930]. Noether usò la normalizzazione per gli invarianti di gruppi finiti in caratteristica $p$ [@noether1926]. Nel 1947 Zariski diede la dimostrazione che si basa sul suo lemma [@zariski1947b]. Nel 1951 Krull [@krull1951] e Goldman [@goldman1951] studiarono in modo indipendente gli anelli in cui ogni ideale primo è intersezione di ideali massimali, e dimostrarono la @prop:nlst-jacobson. Krull li chiamò anelli di Jacobson, Goldman anelli di Hilbert. [@goelpatilverma2018] fa una rassegna di questi teoremi, con la dimostrazione dell'@exr:nlst-uncountable.

L'articolo di Hermann del 1926 diede la prima limitazione per i gradi in un certificato [@hermann1926]. La biografia [@reid1970] racconta la storia di Hilbert e del suo tempo.

## Dove porta questo capitolo

Il Capitolo 7 studia l'altezza di un ideale primo tramite il numero di equazioni che lo definiscono. Il Capitolo 9 misura la dimensione di un anello locale in altri due modi, e il Capitolo 13 sostituisce la ricerca dell'@alg:nlst-certificate con le basi di Gröbner.

In Mathlib [@mathlib2026] un'algebra affine è `Algebra.FiniteType`, e il @thm:nlst-zariski è `finite_of_finite_type_of_isJacobsonRing`, per un anello di Jacobson qualsiasi come base. Il punto 1 del @thm:nlst-weak è `MvPolynomial.isMaximal_iff_eq_vanishingIdeal_singleton`, e il @thm:nlst-strong è `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`. La @prop:nlst-finite-field-normalization è `exists_finite_inj_algHom_of_fg`. Il grado di trascendenza è `Algebra.trdeg`, e un anello di Jacobson è `IsJacobsonRing`. I cambi lineari di variabili nel @thm:nlst-noether-normalization, e il @thm:nlst-dimension, la @prop:nlst-catenary e la @prop:nlst-z-residue così come stanno qui, non sono nella libreria.

## Altri libri

[@atiyahmacdonald1969] dimostra il lemma di Zariski nel testo e lascia agli esercizi la normalizzazione e la forma forte. Il capitolo «Integral Dependence and the Nullstellensatz» di [@eisenbud1995] lavora con gli anelli di Jacobson fin dall'inizio. [@matsumura1986] tratta il teorema insieme alla dimensione delle algebre affini.
