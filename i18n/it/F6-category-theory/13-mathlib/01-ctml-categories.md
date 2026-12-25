---
title: Categorie in Lean
source: content/F6-category-theory/13-mathlib/01-ctml-categories.md
source_hash: "e4d7ca64"
translator: agent
reviewed_by: ""
---

Questa sezione legge la classe `Category` di Mathlib, la sua notazione e i suoi due livelli di universo. Poi presenta quattro categorie in Lean: la categoria dei tipi, la categoria di un preordine, la categoria di un monoide e la categoria opposta.

## La classe `Category`

Mathlib conserva la sua teoria delle categorie nel namespace `CategoryTheory`, e ogni riga di Lean di questo capitolo sta dopo `open CategoryTheory Opposite`. Ecco la classe delle categorie, dal file `Mathlib/CategoryTheory/Category/Basic.lean`, senza i suoi commenti.

```lean
class Category (obj : Type u) : Type max u (v + 1) extends CategoryStruct.{v} obj where
  id_comp : ∀ {X Y : obj} (f : X ⟶ Y), 𝟙 X ≫ f = f := by cat_disch
  comp_id : ∀ {X Y : obj} (f : X ⟶ Y), f ≫ 𝟙 Y = f := by cat_disch
  assoc : ∀ {W X Y Z : obj} (f : W ⟶ X) (g : X ⟶ Y) (h : Y ⟶ Z), (f ≫ g) ≫ h = f ≫ g ≫ h := by
    cat_disch
```

La struttura `CategoryStruct` contiene i dati: i morfismi, le identità e la composizione. La classe aggiunge i tre assiomi.

::: definition def:ctml-category (Categoria in Mathlib)
Sia `C : Type u` un tipo. Una [[category|categoria]] su `C` in Mathlib è un'istanza della classe `Category.{v} C`. Fornisce un tipo `X ⟶ Y : Type v` di morfismi per tutti gli oggetti `X` e `Y`, e un'identità `𝟙 X : X ⟶ X`. Fornisce inoltre una composizione `f ≫ g : X ⟶ Z` per `f : X ⟶ Y` e `g : Y ⟶ Z`. Gli assiomi `id_comp`, `comp_id` e `assoc` affermano che $f \circ 1_X = f$, $1_Y \circ f = f$ e $h \circ (g \circ f) = (h \circ g) \circ f$.
:::

::: lean def:ctml-category
:::

Il composto `f ≫ g` è il $g \circ f$ del libro, scritto nell'ordine delle frecce: prima $f$, poi $g$. È la notazione $f \gg g$ delle pagine iniziali. La freccia lunga `⟶` dei morfismi differisce dalla freccia `→` dei tipi funzione. Il composto `≫` è associato a destra, quindi `f ≫ g ≫ h` significa `f ≫ (g ≫ h)`. Ogni assioma ha la dimostrazione predefinita `by cat_disch`, una tattica della @sec:ctml-automation, quindi un'istanza può omettere gli assiomi quando la tattica li dimostra. La @fig:ctml-notation mette a confronto la notazione del libro con quella di Lean.

::: figure fig:ctml-notation {fig=f6-ctml-notation width=0.95}
La notazione del libro confrontata con la notazione di Mathlib, per $12$ nozioni dei Capitoli da 1 a 6. Lean scrive il composto di $f$ e $g$ come `f ≫ g`, nell'ordine delle frecce. Scrive il valore di un funtore in un oggetto come `F.obj X` e in un morfismo come `F.map f`. Una trasformazione naturale in Lean è un morfismo della categoria di funtori, quindi ha la freccia lunga dei morfismi.
:::

## Livelli di universo

Un tipo in Lean vive in un universo `Type u`, e `Type u : Type (u + 1)` (@def:stl-universe-level). La classe `Category.{v} C` ha due [[universe-level|livelli di universo]], `u` per gli oggetti e `v` per i morfismi: `C : Type u` e `X ⟶ Y : Type v`. Mathlib nomina due casi.

- Una *categoria piccola* ha `v = u`: `SmallCategory C` per `C : Type u` è un'abbreviazione (`abbrev`) di `Category.{u} C`.
- Una *categoria grande* ha gli oggetti in un universo più in alto: `LargeCategory C` per `C : Type (u + 1)` è un'abbreviazione di `Category.{u} C`.

La categoria dei tipi è grande. I suoi oggetti sono i tipi `X : Type u`, quindi il tipo degli oggetti è `Type u`, che vive in `Type (u + 1)`. I morfismi da `X` a `Y` sono le funzioni da `X` a `Y`, e queste vivono in `Type u`. Con un singolo livello di universo, Mathlib dovrebbe sollevare ogni tipo di funzioni in `Type (u + 1)`, e ogni funzione porterebbe il sollevamento. Due livelli lo evitano, e i teoremi di Mathlib sono enunciati per ogni `v` e `u`. La @fig:ctml-universes disegna tre casi: una categoria piccola, una categoria grande e una categoria i cui morfismi vivono più in alto degli oggetti.

::: figure fig:ctml-universes {fig=f6-ctml-universes width=0.95}
Oggetti in `Type u` e morfismi in `Type v`, in tre casi. A sinistra: la categoria del preordine $\mathbb{N}$, con oggetti e morfismi in `Type 0`, quindi $u = v = 0$. Al centro: la categoria dei tipi, con oggetti `X : Type 0` e morfismi `X ⟶ Y : Type 0`. Il tipo degli oggetti è `Type 0` stesso, che vive in `Type 1`, quindi $u = 1$ e $v = 0$. A destra: la categoria a un oggetto di un monoide `M : Type 1`, con il suo oggetto in `Type 0` e i suoi morfismi in `Type 1`, quindi $u = 0$ e $v = 1$.
:::

## La categoria dei tipi

L'istanza `CategoryTheory.types` rende `Type u` una categoria.

```lean
example : Category.{u} (Type u) := inferInstance
example : LargeCategory (Type u) := inferInstance
example (X Y : Type u) (f : X → Y) : X ⟶ Y := ↾f
```

Il termine `inferInstance` chiede a Lean di trovare l'istanza, come fa la tattica `infer_instance`, e le prime due righe dicono la stessa cosa. Al pin del libro, un morfismo `X ⟶ Y` di tipi non è il tipo funzione `X → Y` stesso. È una struttura `TypeCat.Hom` attorno a `TypeCat.Fun`, una struttura a un campo che contiene la funzione. La notazione `↾f`, scritta `\upr`, trasforma una funzione `f : X → Y` in un morfismo, e un morfismo `f : X ⟶ Y` si applica ancora a `x : X` come `f x`. La biiezione tra i due tipi è `TypeCat.homEquiv : (X ⟶ Y) ≃ (X → Y)`. Questo involucro fa sì che `Type u` si comporti come le categorie incapsulate della @sec:ctml-bundled.

## Preordini, monoidi e opposti

Un preordine è una categoria con al massimo un morfismo tra due oggetti (@ex:cat-preorder-category). In Mathlib, l'istanza `Preorder.smallCategory` dà a ogni preordine `α` una categoria piccola, con
```lean
Hom U V := ULift (PLift (U ≤ V))
```
La proposizione `U ≤ V` vive in `Prop`, quindi `PLift` la trasforma in un tipo, e `ULift` solleva quel tipo nell'universo di `α`. Le funzioni `homOfLE` e `leOfHom` passano tra le dimostrazioni di `U ≤ V` e i morfismi `U ⟶ V`.

::: proposition prop:ctml-preorder-thin (I preordini sono categorie sottili)
Sia `α` un preordine. Nella categoria `Preorder.smallCategory α`, esiste un morfismo `U ⟶ V` esattamente quando `U ≤ V`, e due morfismi `U ⟶ V` qualsiasi sono uguali.
:::

::: proof
La funzione `homOfLE` manda una dimostrazione di `U ≤ V` in un morfismo, e `leOfHom` manda un morfismo in una dimostrazione. Un morfismo è una dimostrazione di `U ≤ V` dentro due involucri. Due dimostrazioni di una proposizione sono uguali in Lean, quindi due morfismi sono uguali, e Mathlib lo registra come istanza `Preorder.subsingleton_hom`.
:::

::: lean prop:ctml-preorder-thin
:::

```lean
example (m n : ℕ) (h : m ≤ n) : m ⟶ n := homOfLE h
example (m n : ℕ) (f : m ⟶ n) : m ≤ n := leOfHom f
example (m n : ℕ) (f g : m ⟶ n) : f = g := Subsingleton.elim f g
```

La proposizione vale per i numeri naturali con `≤`, per gli insiemi `Set X` di un tipo con `⊆`, e per `Fin n`, i numeri minori di $n$. Il progetto della @sec:ctml-project usa `Fin 4` e `Fin 8`.

Un monoide $M$ è una categoria $\mathsf{B}M$ con un solo oggetto (@ex:cat-monoid-category). Mathlib la chiama `SingleObj M`, con l'oggetto `SingleObj.star M` e gli elementi di $M$ come morfismi. Il lemma `SingleObj.comp_as_mul` dice che `f ≫ g = g * f`, la regola del libro $g \circ f = gf$ nell'ordine di Lean. Il tipo `SingleObj M` ha un solo elemento, quindi i suoi oggetti vivono in `Type 0`, mentre i morfismi vivono nell'universo di $M$. Per il monoide additivo $\mathbb{N}$, Lean scrive `SingleObj (Multiplicative ℕ)`, poiché `SingleObj` usa il prodotto `*`. Altri due esempi sono il gruppo ciclico `Multiplicative (ZMod 3)` e il monoide `Function.End X` delle applicazioni `X → X`.

La categoria opposta $\mathcal{C}^{\mathrm{op}}$ (@def:cat-opposite) è `Cᵒᵖ`. I suoi oggetti sono una copia degli oggetti di `C`: la struttura `Opposite C` avvolge un oggetto `X` come `op X`, e `unop` lo disavvolge. Un morfismo `f : X ⟶ Y` dà `f.op : op Y ⟶ op X`.

```lean
example (C : Type u) [Category.{v} C] (X : C) : unop (op X) = X := rfl
example (C : Type u) [Category.{v} C] {X Y : C} (f : X ⟶ Y) : op Y ⟶ op X := f.op
```

La dimostrazione `rfl` significa che entrambi i membri sono uguali per definizione. L'opposta dell'opposta è una copia di una copia: `op (op X)` è un oggetto di `Cᵒᵖᵒᵖ`, non di `C`. Il funtore `opOp C : C ⥤ Cᵒᵖᵒᵖ` e l'equivalenza `opOpEquivalence C` mettono in relazione le due categorie.

::: check chk:ctml-categories
1. In quali universi vivono gli oggetti e i morfismi di `Category.{2, 3} C`?
2. Scrivi $k \circ (h \circ g)$ nella notazione di Lean, con il minor numero di parentesi.
3. Per `f : (3 : ℕ) ⟶ 5` nella categoria del preordine $\mathbb{N}$, che cosa dimostra `leOfHom f`?
:::
