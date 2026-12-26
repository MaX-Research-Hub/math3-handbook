---
title: Note
source: content/A7-commutative-algebra/04-primary-decomposition/notes.md
source_hash: "baff9dd1"
translator: agent
reviewed_by: ""
---

## Storia

Lasker dimostrò nel 1905 che ogni ideale di un anello di polinomi a coefficienti complessi o interi è un'intersezione finita di ideali primari [@lasker1905]. Il trattato di Macaulay del 1916 studiò queste decomposizioni per gli ideali polinomiali, che chiamava sistemi modulari [@macaulay1916]. Diede una nuova dimostrazione del teorema di Lasker secondo cui un ideale di rango $r$ generato da $r$ polinomi è non misto, il tema dell'@exr:pdec-macaulay. L'articolo di Noether del 1921 liberò la teoria dai polinomi [@noether1921]. Dalla condizione della catena ascendente dedusse la decomposizione in ideali irriducibili e dimostrò che gli ideali irriducibili sono primari. Il suo articolo dimostra inoltre che i radicali e le componenti isolate di una decomposizione minimale sono unici.

## Dove porta questo capitolo

Il Capitolo 7 dimostra il teorema dell'ideale principale di Krull con le potenze simboliche della @def:pdec-symbolic-power e le lunghezze del Capitolo 3. Il Capitolo 13 calcola intersezioni di ideali con basi di Gröbner, il passo su cui si basano gli algoritmi generali di decomposizione. I primi minimali della @sec:prsp-irreducible riappaiono qui come i primi isolati, e i supporti della @sec:lclz-support come le chiusure dei primi associati.

In Mathlib [@mathlib2026] un ideale primario è `Ideal.IsPrimary`, con `Ideal.isPrimary_iff`, e il suo radicale è primo per `Ideal.isPrime_radical`. Il @lem:pdec-intersection per due ideali è `Ideal.IsPrimary.inf`, e la @prop:pdec-maximal-radical è `Ideal.isPrimary_of_isMaximal_radical`. Un sottomodulo primario è `Submodule.IsPrimary`, e uno irriducibile soddisfa `InfIrred`. Il punto 2 della @prop:pdec-irreducible-primary è `InfIrred.isPrimary`, e il punto 1 segue da `exists_infIrred_decomposition`. L'esistenza delle decomposizioni è `IsLasker`, con `Submodule.isLasker` per moduli noetheriani, e `Submodule.IsLasker.exists_isMinimalPrimaryDecomposition` le rende minimali, nel senso di `Submodule.IsMinimalPrimaryDecomposition`. Il @thm:pdec-first-uniqueness, nella forma del @cor:pdec-modules, è `Submodule.IsMinimalPrimaryDecomposition.image_radical_eq_associated_primes`. La libreria ha la versione dell'@exr:pdec-second-uniqueness per gli insiemi isolati come `Submodule.IsMinimalPrimaryDecomposition.comap_localized₀_eq_iInf`. I primi associati sono `IsAssociatedPrime` e `associatedPrimes`, con `associatedPrimes.nonempty` e `associatedPrimes.finite`. Lì $\mathfrak{p}$ è il radicale di un annullatore $\operatorname{Ann}(x)$. Su un anello noetheriano questa è la nozione della @def:pdec-associated-prime, per `isAssociatedPrime_iff`. Il @thm:pdec-zero-divisors è `biUnion_associatedPrimes_eq_zero_divisors`, e il punto 1 della @prop:pdec-ass-exact è `associatedPrimes.subset_of_injective` con `associatedPrimes.subset_union_of_exact`. Un caso della @prop:pdec-ass-decomposition è `associatedPrimes.eq_singleton_of_isPrimary`. Per il @thm:pdec-ass-supp, `Ideal.IsMinimalPrimaryDecomposition.minimalPrimes_subset_image_radical` dà un'inclusione per gli ideali.

## Altri libri

[@atiyahmacdonald1969, Capitolo 4] tratta la decomposizione primaria ed entrambi i teoremi di unicità senza condizioni sulle catene, e [@atiyahmacdonald1969, Capitolo 7] aggiunge il caso noetheriano. Il capitolo «Associated Primes and Primary Decomposition» di [@eisenbud1995] parte dai primi associati e lavora con i moduli dall'inizio alla fine. [@matsumura1986] tratta i primi associati e la decomposizione primaria dei moduli in poche pagine.
