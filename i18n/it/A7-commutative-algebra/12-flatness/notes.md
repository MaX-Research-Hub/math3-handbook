---
title: Note
source: content/A7-commutative-algebra/12-flatness/notes.md
source_hash: "2efa9a8c"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Serre del 1956 definisce i moduli piatti, per confrontare gli anelli locali di una varietà algebrica su $\mathbb{C}$ con anelli di serie di potenze convergenti [@serre1956]. Verificò la piattezza sugli ideali. In un'appendice dimostrò che un anello locale noetheriano e il suo completamento formano quello che chiamò una coppia piatta, cioè la nostra applicazione fedelmente piatta. Gli *Éléments de géométrie algébrique* di Grothendieck trattano la piattezza per i moduli e per le applicazioni tra schemi. Il criterio locale dell'@exr:flt-local-criterion si trova nel capitolo preliminare della terza parte [@grothendieck1961, Capitolo 0, Sezione 10.2]. La quarta parte contiene il going down per le applicazioni piatte e la formula della dimensione [@grothendieck1965, Sezione 2.3 e Sezione 6.1]. L'articolo di Lazard del 1969 dimostra che i moduli piatti sono i limiti diretti di moduli liberi finitamente generati [@lazard1969].

## Dove porta questo capitolo

A10 definisce i moduli $\operatorname{Tor}$, che misurano quanto un modulo è lontano dall'essere piatto. Per gli schemi, in G13 servono le applicazioni piatte e fedelmente piatte, il going down e il @thm:flt-hilbert-polynomial.

In Mathlib [@mathlib2026] un modulo piatto è `Module.Flat` e un anello piatto è `RingHom.Flat`. I moduli liberi e proiettivi sono piatti per `Module.Flat.of_free` e `Module.Flat.of_projective`. Il @thm:flt-ideal-criterion è `Module.Flat.iff_rTensor_injective` per gli ideali finitamente generati, `Module.Flat.iff_rTensor_injective'` per tutti gli ideali e `Module.Flat.iff_lTensor_injective` per l'altro lato. Il passaggio attraverso il modulo dei caratteri è `Module.Flat.iff_characterModule_baer`, oppure `Module.Flat.iff_characterModule_injective`. La @prop:flt-dedekind è `IsDedekindDomain.flat_iff_torsion_eq_bot`, e la @prop:flt-pid segue da `Module.Flat.flat_iff_torsion_eq_bot_of_isBezout`. Una relazione banale è `Module.IsTrivialRelation`, e il @thm:flt-equational è `Module.Flat.iff_forall_isTrivialRelation`. Il punto 2 dell'@exr:flt-equational è `Module.Flat.exists_factorization_of_finitePresentation`. La @prop:flt-local è `Module.flat_of_isLocalized_maximal`, con `Module.Flat.of_isLocalizedModule`, e una localizzazione è piatta per `IsLocalization.flat`. Il @thm:flt-local-free è `Module.free_of_flat_of_isLocalRing`, per i moduli finitamente generati come qui. Nella @prop:flt-projective, `Module.Flat.projective_of_finitePresentation` passa da piatto a proiettivo, e `Module.projective_of_localization_maximal` dagli ideali massimali ad $A$. La @prop:flt-base-change è `Module.Flat.baseChange` e `Module.Flat.trans`.

Un modulo fedelmente piatto è `Module.FaithfullyFlat`, con i criteri `Module.FaithfullyFlat.iff_flat_and_proper_ideal`, `Module.FaithfullyFlat.iff_flat_and_rTensor_faithful` e `Module.FaithfullyFlat.lTensor_reflects_exact`. Il @thm:flt-faithful è `PrimeSpectrum.comap_surjective_of_faithfullyFlat` con il viceversa `Module.FaithfullyFlat.of_comap_surjective`. Il @cor:flt-local-faithful è `Module.FaithfullyFlat.of_flat_of_isLocalHom`, e l'@eq:flt-contract è `Ideal.comap_map_eq_self_of_faithfullyFlat`. Il @thm:flt-going-down è `Algebra.HasGoingDown.of_flat`. La formula della dimensione nella forma dell'@eq:flt-height, per ogni applicazione con going down, è `Ideal.height_eq_height_add_of_liesOver_of_hasGoingDown`. Il punto 1 della @prop:flt-completion è `AdicCompletion.flat_of_isNoetherian`.

## Altri libri

Il secondo capitolo di [@matsumura1980] tratta la piattezza. [@matsumura1986] contiene un capitolo «Flatness revisited». Il criterio locale si trova anche nel capitolo «Flat Families» di [@eisenbud1995]. Per la geometria, [@mumford1999, Sezione III.10] tratta le applicazioni piatte e lisce, e [@hartshorne1977, Sezione III.9] le applicazioni piatte, con il @thm:flt-hilbert-polynomial.
