---
title: Note
source: content/A6-modules/10-semisimple-modules/notes.md
source_hash: "64b3740a"
translator: agent
reviewed_by: ""
---

## Storia

Maschke dimostrò nel 1899 che un gruppo finito di sostituzioni lineari a coefficienti complessi che lascia fisso un sottospazio lascia fisso anche un suo complemento [@maschke1899]. Il suo articolo del 1898 dimostrava un caso particolare di questo risultato [@maschke1898]. Schur diede nel 1905 un nuovo fondamento per i caratteri dei gruppi finiti [@schur1905]. Il primo passo è il lemma del @thm:ssm-schur, enunciato per matrici: una matrice $P$ con $P\rho(g) = \sigma(g)P$ per ogni $g$, dove $\rho$ e $\sigma$ sono rappresentazioni irriducibili, è $0$ oppure invertibile.

Wedderburn studiò le algebre di dimensione finita su un campo qualsiasi nel 1908 [@wedderburn1908]. Dimostrò che un'algebra priva di ideali nilpotenti è un prodotto di algebre di matrici su algebre a divisione, cioè il viceversa della @prop:ssm-matrix-ring per le algebre. Noether riformulò la teoria nel 1929 nel linguaggio dei moduli [@noether1929]. Una rappresentazione divenne un modulo sull'algebra di gruppo, e la riducibilità completa divenne la semisemplicità del @thm:ssm-equivalent.

## Dove porta questo capitolo

Il Capitolo 11 dimostra il teorema di Artin-Wedderburn: un anello semisemplice è un prodotto finito di anelli di matrici su anelli a divisione. Il Capitolo 12 introduce il radicale di Jacobson, che misura quanto un anello è lontano dall'essere semisemplice. A8 dimostra il teorema di Maschke per ogni gruppo finito e scompone le rappresentazioni su $\mathbb{C}$ con l'aiuto dei caratteri. Inoltre la @prop:ssm-schur-closed è il passo principale nella dimostrazione dell'ortogonalità dei caratteri.

In Mathlib [@mathlib2026], `IsSimpleModule` è la @def:ssm-simple-module, e `IsSemisimpleModule` è la @def:ssm-semisimple-module nella forma dei complementi, punto 3 del @thm:ssm-equivalent. `sSup_simples_eq_top_iff_isSemisimpleModule` è l'equivalenza con il punto 1, e `isSemisimpleModule_of_isSemisimpleModule_submodule` mostra che una somma di sottomoduli semisemplici è semisemplice. `LinearMap.bijective_or_eq_zero` e `LinearMap.bijective_of_ne_zero` sono il @thm:ssm-schur, e l'istanza `Module.End.instDivisionRing` rende $\operatorname{End}_R(S)$ un anello a divisione. `Module.End.IsSemisimple` è un operatore semisemplice, definito come un modulo semisemplice sull'anello dei polinomi. `Module.End.IsSemisimple.minpoly_squarefree` e `Module.End.isSemisimple_of_squarefree_aeval_eq_zero` danno le due direzioni del @thm:ssm-operator. `isotypicComponent` è la @def:ssm-isotypic. `IsSemisimpleRing` è la @def:ssm-semisimple-ring, `IsSemisimpleRing.isSemisimpleModule` e `Module.projective_of_isSemisimpleRing` danno il punto 2 e il punto 3 del @thm:ssm-ring-modules, e `MonoidAlgebra.Submodule.exists_isCompl` è il teorema di Maschke. Il file `Mathlib/RepresentationTheory/Maschke.lean` dà inoltre le istanze `IsSemisimpleModule k[G] V` e `IsSemisimpleRing k[G]` con l'ipotesi `[NeZero (Nat.card G : k)]`. Danno la metà «se» del punto 1 e del punto 2 del @thm:ssm-cyclic-group. Solo il viceversa del punto 1 e la scomposizione su $\mathbb{Q}$ del punto 3 sono nuovi.

## Altri libri

[@lam2001] tratta i moduli e gli anelli semisemplici con il lemma di Schur, e dimostra il teorema di Maschke come Teorema 6.1 nella Sezione 6. [@andersonfuller1992] tratta i moduli semisemplici, il soccolo e le componenti isotipiche.
