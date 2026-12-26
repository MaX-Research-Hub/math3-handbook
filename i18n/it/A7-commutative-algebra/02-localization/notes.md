---
title: Note
source: content/A7-commutative-algebra/02-localization/notes.md
source_hash: "b26840d6"
translator: agent
reviewed_by: ""
---

## Storia

Krull costruì la teoria della dimensione sugli anelli noetheriani con un solo ideale massimale, che chiamò **Stellenringe**, anelli di un luogo [@krull1938]. Chevalley adottò per essi il nome inglese di anello locale e studiò la topologia che le potenze dell'ideale massimale definiscono [@chevalley1943]. Zariski e Samuel trattarono gli anelli di frazioni e il passaggio dagli ideali di un anello a quelli dell'altro [@zariskisamuel1958]. La condizione $u(at - bs) = 0$ dell'@eq:lclz-equivalence è ciò che fa funzionare la costruzione anche con i divisori dello zero.

## Dove porta questo capitolo

Il Capitolo 4 usa la localizzazione per separare le componenti primarie di un ideale. Il Capitolo 5 dimostra che essere integralmente chiuso è una proprietà locale per i domini, e il Capitolo 7 dà una limitazione superiore di $\dim A_{\mathfrak{p}}$ attraverso il numero di generatori di un ideale. I Capitoli da 8 a 11 studiano gli anelli locali: i loro completamenti, la loro dimensione e quelli regolari. Il Capitolo 10 dimostra che gli ideali di un dominio di Dedekind sono localmente liberi, e il Capitolo 12 dimostra che la piattezza è locale.

In Mathlib [@mathlib2026], la localizzazione è `Localization`, con il predicato `IsLocalization` e l'applicazione `IsLocalization.lift` del @thm:lclz-universal. I casi della @sec:lclz-examples sono `Localization.Away` e `Localization.AtPrime`, e la @prop:lclz-local è `Localization.AtPrime.isLocalRing`. Il @thm:lclz-prime-correspondence è `IsLocalization.orderIsoOfPrime` con `IsLocalization.isPrime_iff_isPrime_disjoint`. La @prop:lclz-height è `IsLocalization.AtPrime.ringKrullDim_eq_height`, e la @prop:lclz-noetherian è `IsLocalization.isNoetherianRing`. I moduli sono `LocalizedModule` e `IsLocalizedModule`. La @prop:lclz-exact-local è `Module.eq_zero_of_localization_maximal` con `injective_of_localized_maximal`, `surjective_of_localized_maximal` e `exact_of_localized_maximal`. L'annullatore è `Module.annihilator`, il supporto è `Module.support`, e il @thm:lclz-support è `Module.support_eq_zeroLocus`. La @prop:lclz-fitting-generators non si trova in Mathlib in questa forma.

## Altri libri

[@atiyahmacdonald1969, Capitolo 3] tratta anelli e moduli di frazioni, proprietà locali e primi di una localizzazione, con il supporto nei suoi esercizi. [@eisenbud1995, Capitolo 2] sviluppa la localizzazione pensando alla geometria dello spettro. [@matsumura1986, Sezione 4] tratta la localizzazione insieme al supporto e allo spettro.
