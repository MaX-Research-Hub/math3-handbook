---
title: Aggiunzioni, Yoneda e il teorema generale del funtore aggiunto
source: content/F6-category-theory/13-mathlib/05-ctml-adjunctions.md
source_hash: "cb4c7a4a"
translator: agent
reviewed_by: ""
---

Questa sezione legge le aggiunzioni del Capitolo 6 in Mathlib, con il gruppo libero come esempio principale. Poi enuncia il lemma di Yoneda del Capitolo 4 e il teorema generale del funtore aggiunto del Capitolo 7 così come li enuncia Mathlib.

## Aggiunzioni

Un'[[adjunction|aggiunzione]] $F \dashv G$ (@def:adj-adjunction) è una struttura in Mathlib, data dalla sua unità e dalla sua counità (@thm:adj-unit-counit).

```lean
structure Adjunction (F : C ⥤ D) (G : D ⥤ C) where
  unit : 𝟭 C ⟶ F.comp G
  counit : G.comp F ⟶ 𝟭 D
  left_triangle_components (X : C) :
    dsimp% F.map (unit.app X) ≫ counit.app (F.obj X) = 𝟙 (F.obj X) := by cat_disch
  right_triangle_components (Y : D) :
    dsimp% unit.app (G.obj Y) ≫ G.map (counit.app Y) = 𝟙 (G.obj Y) := by cat_disch
```

Il tipo `F ⊣ G` è `Adjunction F G`, e `F.comp G` è `F ⋙ G`. I due campi dopo la counità sono le identità triangolari, una componente per volta. Nella notazione del libro si scrivono $\varepsilon_{FX} \circ F(\eta_X) = 1_{FX}$ e $G(\varepsilon_Y) \circ \eta_{GY} = 1_{GY}$. Il marcatore `dsimp%` chiede a Lean di semplificare prima l'enunciato per definizione, così che `(F ⋙ G).obj X` appaia come `G.obj (F.obj X)`.

La definizione della @def:adj-adjunction usa invece una biiezione naturale tra insiemi Hom. La funzione `Adjunction.mkOfHomEquiv` trasforma una simile biiezione in un'aggiunzione. Il suo dato in ingresso è una struttura con un campo `homEquiv X Y : (F.obj X ⟶ Y) ≃ (X ⟶ G.obj Y)` e due equazioni di naturalità. Dalla biiezione costruisce l'unità, come immagine di `𝟙 (F.obj X)`, e la counità. Un termine `adj : F ⊣ G` restituisce la biiezione come `adj.homEquiv X Y`.

## Il gruppo libero

Il gruppo libero su un tipo `α` è `FreeGroup α`, e la sua proprietà universale è la biiezione `FreeGroup.lift : (α → G) ≃ (FreeGroup α →* G)` per ogni gruppo `G`. Il funtore `GrpCat.free : Type u ⥤ GrpCat` manda `α` in `GrpCat.of (FreeGroup α)`.

::: theorem thm:ctml-free-group-adjunction (L'aggiunzione del gruppo libero in Mathlib)
Il funtore `GrpCat.free` è aggiunto sinistro del funtore dimenticante `forget GrpCat`. In Mathlib l'aggiunzione è `GrpCat.adj : GrpCat.free ⊣ forget GrpCat.{u}`.
:::

::: proof
Mathlib applica `Adjunction.mkOfHomEquiv` a una biiezione
```lean
(GrpCat.free.obj α ⟶ G) ≃ (α ⟶ (forget GrpCat).obj G)
```
È costruita in tre passi. Un morfismo di `GrpCat` diventa un omomorfismo `FreeGroup α →* G` tramite `ConcreteCategory.homEquiv`, un omomorfismo diventa una funzione `α → G` tramite `FreeGroup.lift.symm`, e una funzione diventa un morfismo di tipi tramite `TypeCat.homEquiv.symm`. La naturalità in `α` vale perché due omomorfismi da un gruppo libero che coincidono sui generatori sono uguali, cioè `FreeGroup.ext_hom`. Questa è la dimostrazione della @prop:adj-free-group.
:::

::: lean thm:ctml-free-group-adjunction
:::

Altri due funtori liberi di Mathlib hanno la stessa forma. `AddCommGrpCat.adj` è l'aggiunzione per il gruppo abeliano libero, e `CommRingCat.adj` è l'aggiunzione per l'anello commutativo `MvPolynomial α ℤ` dei polinomi nelle variabili `α` a coefficienti in $\mathbb{Z}$. Si tratta degli oggetti liberi dell'@ex:adj-free-three. Le identità triangolari di un'aggiunzione sono campi, quindi sono disponibili per ciascuno di essi.

```lean
example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C} (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  adj.right_triangle_components Y
```

## Il lemma di Yoneda

L'immersione di Yoneda (@def:yon-embedding) è `yoneda : C ⥤ Cᵒᵖ ⥤ Type v₁`, per una categoria `C` con morfismi in `Type v₁`. Manda `X` nel prefascio `yoneda.obj X` con valori `unop Y ⟶ X`. Poiché i morfismi di `C` vivono in `Type v₁`, il prefascio ha valori in `Type v₁`, e la condizione che `C` sia localmente piccola è garantita dai livelli di universo.

::: theorem thm:ctml-yoneda (Il lemma di Yoneda in Mathlib)
Per un oggetto `X` di `C` e un prefascio `F : Cᵒᵖ ⥤ Type v₁`, Mathlib ha la biiezione
```lean
yonedaEquiv : (yoneda.obj X ⟶ F) ≃ F.obj (op X)
```
che manda una trasformazione naturale `η` in `η.app (op X) (𝟙 X)`. La sua inversa manda `ξ` nella trasformazione con componenti `f ↦ F.map f.op ξ`.
:::

::: proof
Questo è il punto 1 del @thm:yon-lemma, con $\alpha \mapsto \alpha_X(1_X)$ e la sua inversa $\alpha^x_Y(f) = F(f)(x)$. In Mathlib, la dimostrazione che le due applicazioni sono inverse l'una dell'altra è `ext` seguito da `simp`, con la naturalità di `η` nella forma `NatTrans.naturality_apply`.
:::

::: lean thm:ctml-yoneda
:::

Il $\operatorname{Hom}(-, X)$ del libro è `yoneda.obj X`, il $F(X)$ del libro è `F.obj (op X)`, e il morfismo $f \colon Y \to X$ del libro appare in `Cᵒᵖ` come `f.op`. Tre esempi del lemma: per `F = yoneda.obj X'` dà la biiezione tra le trasformazioni naturali tra prefasci rappresentabili e i morfismi `X ⟶ X'`, l'immersione di Yoneda del @thm:yon-embedding. Per la categoria di un preordine dice che `U ≤ V` esattamente quando ogni `W ≤ U` ha `W ≤ V`. Per la categoria a un oggetto di un monoide dice che le applicazioni di $M$-insiemi destri da $M$ a un $M$-insieme destro $S$ corrispondono agli elementi di $S$.

## Il teorema generale del funtore aggiunto

Il teorema generale del funtore aggiunto (@thm:aft-general) si trova nel file `Adjunction/AdjointFunctorTheorems.lean`. La condizione dell'insieme delle soluzioni (@def:aft-solution-set) è una definizione, `SolutionSetCondition G`, in cui il tipo di indici `ι` dell'insieme delle soluzioni vive in un universo fisso `Type w`. Il teorema si legge come segue.

```lean
lemma isRightAdjoint_of_preservesLimits_of_solutionSetCondition [HasLimitsOfSize.{w, w} D]
    [PreservesLimitsOfSize.{w, w} G] (hG : SolutionSetCondition.{w} G)
    [LocallySmall.{w} D] : G.IsRightAdjoint
```

Il «completo» del libro è `HasLimitsOfSize.{w, w} D`, i limiti dei diagrammi la cui forma è piccola in `Type w`. Gli insiemi del libro sono i tipi di `Type w`, e `LocallySmall.{w} D` chiede che ogni tipo Hom di `D` sia equivalente a un tipo di `Type w`. La conclusione `G.IsRightAdjoint` è una proposizione: dice che esiste un aggiunto sinistro, e `G.leftAdjoint` ne prende uno con l'assioma della scelta. L'implicazione inversa del @thm:aft-general è nello stesso file come `solutionSetCondition_of_isRightAdjoint`, e il fatto che gli aggiunti destri conservano i limiti (@thm:adj-preserves-limits) è `Adjunction.rightAdjoint_preservesLimits`, nel file `Adjunction/Limits.lean`. La dimostrazione in Mathlib segue la dimostrazione del libro: un oggetto debolmente iniziale dall'insieme delle soluzioni e dai prodotti, poi un oggetto iniziale da questo e dagli equalizzatori ampi, in ciascuna categoria comma.

::: check chk:ctml-adjunctions
1. Qual è il tipo di `GrpCat.adj.unit.app α`, per un tipo `α`?
2. Per `F = yoneda.obj X'`, qual è il tipo `F.obj (op X)` del @thm:ctml-yoneda?
3. Quale ipotesi del teorema generale del funtore aggiunto in Mathlib non ha corrispondente nell'enunciato del libro, e perché?
:::
