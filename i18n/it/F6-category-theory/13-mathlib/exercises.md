---
title: Esercizi
source: content/F6-category-theory/13-mathlib/exercises.md
source_hash: "9883d00f"
translator: agent
reviewed_by: ""
---

::: exercise exr:ctml-assoc-check {level=1}
Il comando `#check @Category.assoc` stampa
```lean
@Category.assoc : ∀ {obj : Type u_2} [self : Category.{u_1, u_2} obj] {W X Y Z : obj}
  (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h
```
Indica gli argomenti impliciti, l'argomento di istanza e gli argomenti espliciti. A quale livello di universo appartengono gli oggetti e a quale i morfismi? Scrivi l'equazione nella notazione del libro con $\circ$.
:::

::: exercise exr:ctml-preorder-instance {level=1}
Nella categoria del preordine `Fin 3`, elenca i morfismi e contale. Scrivi il morfismo `(0 : Fin 3) ⟶ 2` con `homOfLE`. Spiega con `leOfHom` perché il tipo `(2 : Fin 3) ⟶ 0` non ha elementi. Fai lo stesso conteggio per i sottoinsiemi di un insieme con $2$ elementi, ordinati per $\subseteq$.
:::

::: exercise exr:ctml-op-op {level=1}
Per un oggetto `X` di `C`, spiega perché l'equazione `op (op X) = X` non è nemmeno un enunciato ben tipizzato in Lean. Che cosa danno invece `opOp C` e `opOpEquivalence C`? Per un preordine `α`, descrivi i morfismi di `αᵒᵖ`.
:::

::: exercise exr:ctml-forget-grp {level=1}
Siano `G = GrpCat.of (Multiplicative (ZMod 4))` e `H = GrpCat.of (Multiplicative (ZMod 2))`, e sia `f : G ⟶ H` la riduzione modulo $2$ della @fig:ctml-bundled. Descrivi `(forget GrpCat).obj G` e `(forget GrpCat).map f`. Dimostra che `forget GrpCat` è fedele, e dai una funzione tra i due sostegni che non è l'immagine di un morfismo.
:::

::: exercise exr:ctml-double-direct {level=2}
Definisci il funtore `ℕ ⥤ ℕ` con `obj n := 2 * n` direttamente, con i campi `obj` e `map` e senza `Monotone.functor`. Usa `leOfHom`, `homOfLE` e `omega` per `map`, e spiega perché i campi `map_id` e `map_comp` possono essere omessi.
:::

::: exercise exr:ctml-iso-epi {level=2}
Dimostra in Lean che un isomorfismo è un epimorfismo. In Mathlib, `Epi f` è una classe con il campo `left_cancellation : ∀ g h, f ≫ g = f ≫ h → g = h`. Il termine `inv f` è l'inverso di `f` quando esiste un'istanza `[IsIso f]`.

```lean
example {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) [IsIso f] : Epi f := by
  sorry
```
:::

::: exercise exr:ctml-const-nat {level=2}
Sia `constNat f J` la trasformazione naturale della @sec:ctml-automation tra i funtori costanti in `X` e in `Y`. Dimostra che `constNat (𝟙 X) J = 𝟙 _` e che `constNat (f ≫ g) J = constNat f J ≫ constNat g J`. Deduci che `X ↦ (Functor.const J).obj X` è un funtore da `C` a `J ⥤ C`, e trova quel funtore in Mathlib.
:::

::: exercise exr:ctml-map-comp {level=2}
Dimostra che un funtore composto conserva i composti, cioè `(F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g`. Usa `simp only` solo con i due lemmi `Functor.comp_map` e `Functor.map_comp`. Scrivi la stessa dimostrazione nella notazione del libro.
:::

::: exercise exr:ctml-reassoc-read {level=2}
Il comando `#check @NatTrans.naturality_assoc` stampa l'enunciato `F.map f ≫ self.app Y ≫ h = self.app X ≫ G.map f ≫ h` per `h : G.obj Y ⟶ Z`. Ricavalo da `NatTrans.naturality` a mano, e di' perché `simp` può usarlo dove non può usare il semplice quadrato di naturalità. Verifica `square_assoc` della @fig:ctml-reassoc su tutti i $4$ elementi di $W$.
:::

::: exercise exr:ctml-floor {level=3}
Dimostra il @thm:ctml-galois-adjunction per l'inclusione $\mathbb{Z} \to \mathbb{Q}$ e la parte intera $\mathbb{Q} \to \mathbb{Z}$: mostra che $n \le x$ esattamente quando $n \le \lfloor x \rfloor$, per $n \in \mathbb{Z}$ e $x \in \mathbb{Q}$. Descrivi l'unità e la counità dell'aggiunzione `(Int.gc_coe_floor (α := ℚ)).adjunction`, e di' quale delle due è un isomorfismo. La parte intera è anche un aggiunto sinistro dell'inclusione?
:::

::: exercise exr:ctml-product-types {level=3}
Siano `X Y : Type u`. Descrivi le sezioni del funtore `pair X Y`, e costruisci una biiezione tra `(Types.limitCone (pair X Y)).pt` e `X × Y`. Sotto la biiezione, che cosa sono le gambe del cono e il sollevamento di un cono con vertice `W` e gambe `a : W ⟶ X` e `b : W ⟶ Y`?
:::

::: exercise exr:ctml-right-triangle {level=3}
Enuncia l'identità triangolare destra di `GrpCat.adj` per un gruppo `G`, nella notazione del libro e in Lean. Calcola entrambi i membri su un elemento $g \in G$. L'unità nel sostegno di `G` manda $g$ nel generatore $g$ del gruppo libero sull'insieme $G$, e la counità moltiplica una parola in $G$. Poi dimostra l'identità in Lean con il campo `right_triangle_components`.
:::

::: exercise exr:ctml-terminal-iso {level=3}
Siano `h : IsTerminal T` e `h' : IsTerminal T'`. Scrivi l'isomorfismo `T ≅ T'` con `IsTerminal.uniqueUpToIso`, e dimostra con `IsTerminal.hom_ext` che è l'unico isomorfismo. In `Type u`, dai due oggetti terminali e l'isomorfismo tra i due.
:::

::: exercise exr:ctml-yoneda {level=3}
Enuncia il lemma di Yoneda con `yonedaEquiv` per il prefascio `F = yoneda.obj X'`, e mostra che la biiezione manda una trasformazione naturale `η` nel morfismo `η.app (op X) (𝟙 X) : X ⟶ X'`. Per la categoria del preordine `Fin 3`, con `X = 1` e `X' = 2`, conta entrambi i membri.
:::

::: exercise exr:ctml-design {level=4 source=mathlib2020}
L'articolo su Mathlib chiama una definizione dei gruppi *incapsulata* quando un gruppo è un'unica struttura con il suo sostegno. La chiama *non incapsulata* quando il sostegno e l'operazione sono entrambi parametri, e *semi-incapsulata* quando solo il sostegno è un parametro, come in `Group G`. Classifica l'istanza `[Group G]`, l'oggetto `G : GrpCat` e il tipo di morfismo `G →* H` in questi termini. L'articolo preferisce i morfismi incapsulati, poiché un composto di applicazioni incapsulate non richiede ricerca di classi di tipo per dimostrare che è un omomorfismo, e poiché il tipo delle applicazioni può avere una struttura. Illustra entrambi i motivi con `GrpCat` e con le applicazioni lineari `M →ₗ[R] N` di `ModuleCat R`. Perché gli oggetti di `GrpCat` devono essere completamente incapsulati?
:::

::: exercise exr:ctml-gaft {level=4 source=mathlib2026}
Leggi la dimostrazione di `isRightAdjoint_of_preservesLimits_of_solutionSetCondition` nel file `Adjunction/AdjointFunctorTheorems.lean` confrontandola con la dimostrazione del @thm:aft-general. Abbina a ogni passo della dimostrazione del libro un nome di Mathlib. Spiega perché la dimostrazione richiede `LocallySmall.{w} D`, e dove il libro usa la stessa ipotesi senza nominarla.
:::

::: exercise exr:ctml-compute {level=2 compute=true}
Cambia la radice dello script della @sec:ctml-library in `Mathlib/CategoryTheory/Limits`, e stampa il numero di file Lean alla sua radice e in ciascuna delle sue sottocartelle. Quali tre sottocartelle sono le più grandi, e i conteggi danno in tutto i $214$ file della @fig:ctml-folders? Ripeti per `Mathlib/Algebra/Category`, che contiene le categorie incapsulate della @sec:ctml-bundled. Su una versione successiva di Mathlib, i numeri saranno diversi.
:::

::: exercise exr:ctml-lean {level=2 lean=true}
Costruisci il funtore `ℕ ⥤ ℕ` con `obj n = 2 * n` tramite `Monotone.functor`, a partire da una dimostrazione che $n \mapsto 2n$ è monotona, e verifica che manda $3$ in $6$.

```lean
import Mathlib.CategoryTheory.Category.Preorder
open CategoryTheory

def double : ℕ ⥤ ℕ := Monotone.functor (f := fun n : ℕ => 2 * n) (by sorry)

example : double.obj 3 = 6 := rfl
```
:::

::: lean exr:ctml-lean
:::

## Parliamone

- Lean scrive `f ≫ g` per il $g \circ f$ del libro. Quale ordine si legge meglio in una lunga ricerca su un diagramma, e quale in una formula con funtori applicati ad argomenti?
- La proposizione `HasLimit F` e il dato `IsLimit t` dicono rispettivamente «esiste un limite» e «questo è un limite». Trova un teorema del Capitolo 5 che richiede solo il primo, e uno che richiede il secondo.
- Un piccolo progetto: costruisci l'aggiunzione tra i sottoinsiemi di `Fin 3` e i sottoinsiemi di `Fin 2` data dall'immagine e dalla controimmagine lungo un'applicazione `Fin 3 → Fin 2`. Usa `Monotone.functor` e `GaloisConnection.adjunction`, e verifica le identità triangolari.
