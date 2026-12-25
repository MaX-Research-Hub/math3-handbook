---
title: Riepilogo
source: content/F6-category-theory/13-mathlib/summary.md
source_hash: "01699c87"
translator: agent
reviewed_by: ""
---

- Una categoria in Mathlib è un'istanza di `Category.{v} C` per `C : Type u`, con morfismi `X ⟶ Y : Type v` (@def:ctml-category). Ha identità `𝟙 X` e composti `f ≫ g`, scritti nell'ordine delle frecce. Le categorie piccole hanno `v = u`, mentre quelle grandi, come `Type u`, hanno gli oggetti in un universo più in alto.
- Un preordine è una categoria sottile, per `homOfLE` e `leOfHom` (@prop:ctml-preorder-thin). Un monoide dà `SingleObj M`, e la categoria opposta è `Cᵒᵖ`, con `op` e `unop`.
- Gruppi, anelli, moduli e spazi formano categorie incapsulate come `GrpCat`, `RingCat`, `ModuleCat R` e `TopCat`, i cui oggetti racchiudono un tipo con un'istanza e i cui morfismi incapsulano un omomorfismo (@def:ctml-bundled). La classe `ConcreteCategory` dà `f.hom` e il funtore `forget`.
- Funtori e trasformazioni naturali sono strutture. La tattica `cat_disch` dimostra i loro assiomi per impostazione predefinita, con i lemmi `simp` `Category.assoc`, `Functor.map_comp` e i lemmi `_assoc` prodotti da `@[reassoc]`.
- Un cono limite porta il dato `IsLimit`, mentre `HasLimit F` è una proposizione, dalla quale si sceglie `limit F` (@def:ctml-has-limit). I limiti di tipi sono i tipi delle sezioni, per `Types.limitCone` (@prop:ctml-types-limits).
- Un'aggiunzione è una struttura con un'unità, una counità e le identità triangolari. L'aggiunzione del gruppo libero è `GrpCat.adj` (@thm:ctml-free-group-adjunction), il lemma di Yoneda è `yonedaEquiv` (@thm:ctml-yoneda), e il teorema generale del funtore aggiunto richiede inoltre che `D` sia localmente piccola.
- La cartella `Mathlib/CategoryTheory` contiene $1140$ file al pin del libro. I nomi dei Capitoli da 8 a 12 sono in `Monad`, `Preadditive`, `Abelian`, `Monoidal`, `Functor/KanExtension`, `Sites` e `Mathlib/Topology/Sheaves`.
- Un'applicazione monotona è un funtore per `Monotone.functor` (@prop:ctml-functor-monotone), e una connessione di Galois è un'aggiunzione per `GaloisConnection.adjunction` (@thm:ctml-galois-adjunction). Le sue identità triangolari valgono per `Subsingleton.elim`.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f \gg g$ | il composto di due morfismi di una categoria nell'ordine delle frecce, prima quello di sinistra e poi quello di destra | @sec:ctml-categories |
