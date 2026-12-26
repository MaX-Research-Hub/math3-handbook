---
title: Note
source: content/A7-commutative-algebra/10-valuations-dedekind/notes.md
source_hash: "812b20f0"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1847 Kummer scompose gli interi costruiti a partire dalle radici dell'unità di ordine primo, introducendo fattori primi ideali dove quelli effettivi mancavano [@kummer1847]. Dedekind sostituì i fattori ideali di Kummer con insiemi di numeri, gli ideali, nel Supplemento X alle lezioni di Dirichlet del 1871 [@dedekind1871]. Tornò su questa teoria nel Supplemento XI dell'edizione del 1894 [@dedekind1894]. A Noether si attribuiscono gli assiomi, tra cui la condizione della catena e la chiusura integrale, e la dimostrazione che da essi segue la fattorizzazione unica degli ideali, in un articolo del 1927 [@noether1927].

A Steinitz si attribuisce la struttura dei moduli finitamente generati su un anello degli interi, in un articolo del 1911 [@steinitz1911]. Il @thm:dede-steinitz la enuncia per moduli privi di torsione su ogni dominio di Dedekind.

L'articolo di Krull del 1932 sulle valutazioni generali ammetteva valori in un qualsiasi gruppo abeliano ordinato [@krull1932]. Prima di allora, i valori erano numeri reali. Nello stesso anno Prüfer studiò la divisibilità nei campi [@prufer1932]. I domini i cui ideali finitamente generati non nulli sono invertibili portano il suo nome. Il secondo volume di Zariski e Samuel dedica un lungo capitolo alle valutazioni [@zariskisamuel1960].

## Dove porta questo capitolo

Il Capitolo 8 completa l'anello in un ideale. Il Capitolo 11 generalizza i DVR agli anelli locali regolari, il cui ideale massimale ha un numero di generatori pari al minimo consentito dalla dimensione. T2 parte dalla @prop:dede-closure e dal @thm:dede-factorization, dimostra che il gruppo delle classi di un campo numerico è finito e studia i primi sopra un numero primo. In G7 i DVR sono gli anelli locali nei punti lisci di una curva, e il gruppo delle classi diventa il gruppo delle classi di divisori. G25 e A13 tornano alle valutazioni e ai moduli sugli anelli di Dedekind.

In Mathlib [@mathlib2026] un anello di valutazione è `ValuationRing`, oppure `ValuationSubring` come sottoanello di un campo, e una valutazione è `Valuation`, con notazione moltiplicativa per i valori. Il @thm:dede-existence è `LocalSubring.exists_le_valuationSubring`, e il @cor:dede-intersection è `iInf_valuationSubring_superset`. Un DVR è `IsDiscreteValuationRing`, e il @thm:dede-dvr è `IsDiscreteValuationRing.TFAE`. Un dominio di Dedekind è `IsDedekindDomain`, con la condizione di dimensione `Ring.DimensionLEOne`, quindi sono compresi anche i campi. La @prop:dede-local è `isDedekindDomain_iff_isDiscreteValuationRing_atPrime`, e la @prop:dede-closure è `integralClosure.isDedekindDomain`. Un ideale frazionario è `FractionalIdeal`, e il @thm:dede-invertible è `isDedekindDomain_iff_mul_inv_cancel`. Per la scomposizione esistono `Ideal.uniqueFactorizationMonoid` e `Ideal.prod_normalizedFactors_eq_self`. Un primo non nullo è un `IsDedekindDomain.HeightOneSpectrum`, il punto 1 della @prop:dede-crt è `IsDedekindDomain.exists_forall_sub_mem_ideal`, e la @prop:dede-two-generators è `IsDedekindDomain.exists_eq_span_pair`. Il gruppo delle classi è `ClassGroup`, e `card_classGroup_eq_one_iff` è parte della @prop:dede-class-trivial. La @prop:dede-sum, il @thm:dede-steinitz e la @prop:dede-class-z-sqrt-5 nella libreria non ci sono ancora.

## Altri libri

[@atiyahmacdonald1969, Capitolo 9] tratta anelli di valutazione discreta e domini di Dedekind in poche pagine, e il suo Capitolo 5 contiene gli anelli di valutazione. [@matsumura1986] e [@eisenbud1995] inseriscono gli uni e gli altri nella teoria generale. [@swansonhuneke2006] tratta in dettaglio le valutazioni e la chiusura integrale. [@zariskisamuel1958] presenta la teoria classica degli ideali dei domini di Dedekind.
