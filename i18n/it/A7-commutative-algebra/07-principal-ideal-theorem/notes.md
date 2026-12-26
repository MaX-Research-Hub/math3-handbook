---
title: Note
source: content/A7-commutative-algebra/07-principal-ideal-theorem/notes.md
source_hash: "68fc0c31"
translator: agent
reviewed_by: ""
---

## Storia

Krull dimostrò il teorema dell'ideale principale nel 1928, in un articolo sulle catene di ideali primi [@krull1928b]. La sua dimostrazione usava potenze simboliche, come la dimostrazione nella @sec:kpit-principal. Dieci anni dopo introdusse gli anelli locali sotto il nome di *Stellenringe* e ne studiò la dimensione [@krull1938]. Beachy e Weakley seguono il ragionamento di Krull in anelli non necessariamente noetheriani [@beachyweakley1984], come fa l'@exr:kpit-krull-argument. L'anello noetheriano di dimensione infinita nella @sec:kpit-examples è di Nagata [@nagata1962].

## Dove porta questo capitolo

Il Capitolo 9 dimostra che la dimensione di un anello locale noetheriano è il numero minimo di generatori di un ideale di definizione. Gli elementi del punto 2 del @thm:kpit-converse vi si chiamano sistema di parametri. Il Capitolo 11 studia gli anelli locali per cui nell'@eq:kpit-embedding-bound vale l'uguaglianza, cioè gli anelli locali regolari. Il Capitolo 12 dimostra l'uguaglianza nella @prop:kpit-fibre-dimension per applicazioni piatte.

In Mathlib [@mathlib2026] l'altezza di un ideale è `Ideal.height`, con valori in `ℕ∞`. L'altezza di un primo è la stessa funzione, poiché la definizione di altezza di un ideale primo è privata. `Ideal.finiteHeight_of_isNoetherianRing` dà altezze finite in un anello noetheriano. La @prop:kpit-avoidance è `Ideal.subset_union_prime`, nella forma più forte dell'@exr:kpit-avoidance. Il @thm:kpit-principal è `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`, e l'@exr:kpit-nonzerodivisor è `Ideal.height_span_singleton_eq_one_of_mem_nonZeroDivisors`. Il @thm:kpit-height è `Ideal.height_le_card_of_mem_minimalPrimes_span_finset`, con `Ideal.height_le_spanFinrank` e `Ideal.height_le_spanRank` per il numero di generatori `Submodule.spanFinrank`. Il @cor:kpit-local-finite è `ringKrullDim_le_spanFinrank_maximalIdeal`, con `IsLocalRing.maximalIdeal_height_eq_ringKrullDim`. Il caso $i = n$ dell'@exr:kpit-converse-ideals è `Ideal.exists_spanRank_eq_and_height_eq`. Il @thm:kpit-polynomial è `Polynomial.ringKrullDim_of_isNoetherianRing`, e un dominio a ideali principali che non è un campo ha dimensione $1$ per `IsPrincipalIdealRing.ringKrullDim_eq_one`. La disuguaglianza della @prop:kpit-fibre-dimension è `Ideal.height_le_height_add_of_liesOver`, e l'uguaglianza con il going down è `Ideal.height_eq_height_add_of_liesOver_of_hasGoingDown`. La @prop:kpit-ufd è `UniqueFactorizationMonoid.iff_forall_isPrincipal_of_height_eq_one`. In Mathlib non abbiamo trovato un enunciato della @prop:kpit-height-dim per ideali.

## Altri libri

[@atiyahmacdonald1969] tratta il teorema come parte della teoria della dimensione degli anelli locali noetheriani. [@eisenbud1995] ha un capitolo sul teorema dell'ideale principale e sui sistemi di parametri. [@matsumura1986] ha un capitolo sulla teoria della dimensione.
