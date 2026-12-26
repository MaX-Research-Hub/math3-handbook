---
title: Note
source: content/A7-commutative-algebra/08-completion-artin-rees/notes.md
source_hash: "6387544e"
translator: agent
reviewed_by: ""
---

## Storia

Hensel introdusse i numeri $p$-adici in una nota del 1897, come sviluppi in potenze di un primo per analogia con le serie di potenze [@hensel1897]. Nel 1938 Krull studiò gli anelli noetheriani con un solo ideale massimale e li chiamò *Stellenringe* [@krull1938]. L'articolo di Chevalley del 1943 usò il nome inglese *local ring* e studiò la topologia che le potenze dell'ideale massimale definiscono, insieme al completamento [@chevalley1943]. Cohen dimostrò il suo teorema di struttura per gli anelli locali completi nel 1946 [@cohen1946].

L'articolo di Rees del 1956 dà dimostrazioni brevi di due teoremi di Krull, il teorema dell'intersezione e il teorema dell'ideale principale [@rees1956]. Il suo primo lemma è il lemma di Artin-Rees per gli ideali, dimostrato tramite l'anello $A[It, t^{-1}]$ dell'@exr:acmp-rees. Il necrologio scritto da Sharp racconta come Rees spiegò il nome. Rees aveva la sua dimostrazione già nel 1954 e inviò l'articolo nel maggio 1955. Emil Artin trovò lo stesso ragionamento in modo indipendente e lo espose in un convegno in Giappone. Si chiese a Nagata chi dovesse avere il merito, e lui rispose che è il lemma di Artin-Rees [@sharp2016].

## Dove porta questo capitolo

Il Capitolo 9 usa l'anello graduato associato e il lemma di Artin-Rees per misurare come cresce la lunghezza di $A/\mathfrak{m}^n$, e dimostra che il grado di questa crescita è la dimensione dell'anello locale. Il Capitolo 11 confronta un anello locale regolare con il suo completamento. Il Capitolo 12 deduce dal @thm:acmp-exact e dalla @prop:acmp-tensor che $\hat{A}$ è piatto su un anello noetheriano $A$.

In Mathlib [@mathlib2026] le filtrazioni sono `Ideal.Filtration` e `Ideal.Filtration.Stable`, con `Ideal.stableFiltration` per $(I^nM)$. La @prop:acmp-same-topology è `Ideal.Filtration.Stable.bounded_difference`. La topologia di un anello è `Ideal.adicTopology`. Il completamento è `AdicCompletion`, con l'applicazione `AdicCompletion.of`. Il predicato `IsAdicComplete` unisce `IsHausdorff` e `IsPrecomplete`, e la @prop:acmp-complete è `AdicCompletion.isAdicComplete`, per un ideale finitamente generato. Per un anello locale $A$, il punto 2 della @prop:acmp-local è `AdicCompletion.isLocalRing_of_fg`, con `AdicCompletion.maximalIdeal_eq_map_of_fg` e `AdicCompletion.isAdicComplete_of_fg`. L'algebra di Rees è `reesAlgebra`, il @lem:acmp-stable-finite è `Ideal.Filtration.submodule_fg_iff_stable`, e il @thm:acmp-artin-rees è `Ideal.exists_pow_inf_eq_pow_smul`. Il @thm:acmp-exact è `AdicCompletion.map_exact`, con `AdicCompletion.map_injective` e `AdicCompletion.map_surjective`. La @prop:acmp-tensor è `AdicCompletion.ofTensorProduct_bijective_of_finite_of_isNoetherian`. Le serie di potenze sono `PowerSeries` e `MvPowerSeries`, e il @cor:acmp-power-series è `MvPowerSeries.isNoetherianRing`. I punti del @thm:acmp-krull-intersection sono `Ideal.mem_iInf_smul_pow_eq_bot_iff`, `Ideal.iInf_pow_smul_eq_bot_of_le_jacobson` e `Ideal.iInf_pow_eq_bot_of_isDomain`, con `Ideal.iInf_pow_eq_bot_of_isLocalRing` per gli anelli locali. La @prop:acmp-hensel è `IsAdicComplete.henselianRing`, un'istanza della classe `HenselianRing`, per polinomi monici e senza l'unicità. Gli interi $p$-adici sono `PadicInt`, con `hensels_lemma`. Nella libreria non abbiamo trovato una forma del @thm:acmp-noetherian per un anello noetheriano qualsiasi.

## Altri libri

[@atiyahmacdonald1969, Capitolo 10] passa dai gruppi topologici ai completamenti e dimostra nello stesso ordine che il completamento è esatto e che è noetheriano. [@eisenbud1995] tratta prima l'anello graduato associato e il lemma di Artin-Rees, poi i completamenti con il lemma di Hensel. [@matsumura1986] unisce completamento e lemma di Artin-Rees in una sezione.
