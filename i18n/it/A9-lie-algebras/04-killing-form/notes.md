---
title: Note
source: content/A9-lie-algebras/04-killing-form/notes.md
source_hash: "132da481"
translator: agent
reviewed_by: ""
---

## Storia

Killing studiò l'equazione caratteristica di $\operatorname{ad} x$ e gli invarianti che i suoi coefficienti forniscono [@killing1888]. Quando $L = [L, L]$, il secondo coefficiente è $-\tfrac12\kappa(x, x)$ (@exr:kill-char-poly). La tesi di Cartan del 1894 diede dimostrazioni complete della classificazione delle algebre semplici di Killing. Usava questa forma quadratica per i due criteri di questo capitolo [@cartan1894]. Più tardi Cartan classificò anche le forme reali [@hawkins2000].

## Dove porta questo capitolo

Il Capitolo 5 usa le forme di traccia di altri moduli per costruire l'elemento di Casimir e per dimostrare il teorema di Weyl. Il Capitolo 6 restringe $\kappa$ a una sottoalgebra di Cartan e ottiene lo spazio euclideo delle radici.

In Mathlib [@mathlib2026] le forme sono `LieModule.traceForm` e `killingForm`. Il teorema `LieModule.isNilpotent_derivedSeries_of_traceForm_eq_zero` è vicino al @thm:kill-cartan-solvable. Suppone che l'intera forma di traccia sia $0$ e conclude che $[L, L]$ agisce tramite applicazioni nilpotenti. Il @cor:kill-solvable-killing è `LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero`. La classe `LieAlgebra.IsKilling` afferma che $\kappa$ è non degenere, e il @thm:kill-cartan-semisimple è `LieAlgebra.hasTrivialRadical_iff_isKilling`. Il @thm:kill-derivations-inner è `LieDerivation.IsKilling.exists_eq_ad`. La @prop:kill-sl-n e la @prop:kill-solvable-converse non sono ancora in Mathlib.

## Altri libri

[@humphreys1972, Capitolo II] dimostra i risultati delle Sezioni 4.4-4.7 nelle sue Sezioni 4 e 5, con lo stesso lemma sulla traccia. [@erdmannwildon2006, Capitolo 9] dà i criteri di Cartan su $\mathbb{C}$ con il coniugio complesso, come nell'@exr:kill-trace-lemma. [@jacobson1962, Capitolo III] lavora su un campo qualsiasi di caratteristica $0$.
