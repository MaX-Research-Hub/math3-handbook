---
title: Funtori, trasformazioni naturali e automazione
source: content/F6-category-theory/13-mathlib/03-ctml-automation.md
source_hash: "8cea1925"
translator: agent
reviewed_by: ""
---

Questa sezione scrive in Lean i funtori e le trasformazioni naturali. I loro assiomi sono equazioni di morfismi e Mathlib ne dimostra la maggior parte per automazione. La sezione mostra la tattica che lo fa, i lemmi `simp` che usa e l'attributo `reassoc`.

## Funtori

Un [[functor|funtore]] (@def:fnt-functor) è una struttura.

```lean
structure Functor (C : Type u₁) [Category.{v₁} C] (D : Type u₂) [Category.{v₂} D] :
    Type max v₁ v₂ u₁ u₂ where
  obj : C → D
  map : ∀ {X Y : C}, (X ⟶ Y) → ((obj X) ⟶ (obj Y))
  map_id : ∀ X : C, map (𝟙 X) = 𝟙 (obj X) := by cat_disch
  map_comp : ∀ {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z), map (f ≫ g) = map f ≫ map g := by cat_disch
```

Il tipo dei funtori si scrive `C ⥤ D`. Il $F(X)$ e il $F(f)$ del libro sono `F.obj X` e `F.map f`, il composto $G \circ F$ è `F ⋙ G`, di nuovo nell'ordine delle frecce, e `𝟭 C` è il funtore identità. Ecco tre funtori.

1. *Option.* Il tipo `Option X` aggiunge un nuovo elemento `none` a `X`, e `Option.map f` applica `f` agli altri elementi. Bisogna dare solo i dati:
   ```lean
   def optionF : Type u ⥤ Type u where
     obj X := Option X
     map f := ↾(Option.map f)
   ```
   I campi `map_id` e `map_comp` sono omessi, quindi Lean li dimostra con `cat_disch`. Mathlib ha lo stesso funtore come `ofTypeFunctor Option`, le cui dimostrazioni dei due campi sono scritte a mano.
2. *Successore.* L'applicazione $n \mapsto n + 1$ è monotona su $\mathbb{N}$, quindi è un funtore `ℕ ⥤ ℕ` della categoria del preordine. La @sec:ctml-project lo costruisce con `Monotone.functor`.
3. *Dimenticare.* Il funtore `forget GrpCat : GrpCat ⥤ Type u` della @sec:ctml-bundled manda un gruppo nel suo sostegno.

## Trasformazioni naturali

Una [[natural-transformation|trasformazione naturale]] (@def:fnt-natural) è anche una struttura.

```lean
structure NatTrans (F G : C ⥤ D) : Type max u₁ v₂ where
  app (X : C) : F.obj X ⟶ G.obj X
  naturality ⦃X Y : C⦄ (f : X ⟶ Y) : F.map f ≫ app Y = app X ≫ G.map f := by cat_disch
```

I funtori `C ⥤ D` formano una categoria, e i suoi morfismi `F ⟶ G` sono le trasformazioni naturali. La componente $\alpha_X$ è `α.app X`. Il quadrato di naturalità ha la dimostrazione predefinita `cat_disch`, quindi una trasformazione che è visibilmente naturale richiede solo le sue componenti. Sia `f : X ⟶ Y` un morfismo di `C`. I funtori costanti `(Functor.const J).obj X` e `(Functor.const J).obj Y` mandano ogni oggetto di `J` rispettivamente in `X` e in `Y`, e ogni morfismo in un'identità. Il morfismo `f` dà una trasformazione tra i due, con ogni componente uguale a `f`.

```lean
def constNat {C : Type*} [Category C] {X Y : C} (f : X ⟶ Y) (J : Type*) [Category J] :
    (Functor.const J).obj X ⟶ (Functor.const J).obj Y where
  app _ := f
```

Il quadrato di naturalità si legge `𝟙 X ≫ f = f ≫ 𝟙 Y`, e `cat_disch` lo dimostra. Altri due esempi sono l'identità `𝟙 F` di un funtore e le inclusioni `X → Option X`, che formano una trasformazione da `𝟭 (Type u)` a `optionF`. Due trasformazioni naturali sono uguali quando le loro componenti sono uguali. Per i morfismi `F ⟶ G` della categoria di funtori, il lemma `NatTrans.ext'` con l'attributo `@[ext]` ne fa la regola della tattica `ext`.

```lean
example {C D : Type*} [Category C] [Category D] {F G : C ⥤ D} (a b : F ⟶ G)
    (h : ∀ X, a.app X = b.app X) : a = b := by
  ext X
  exact h X
```

## Automazione

La tattica `cat_disch` dimostra le equazioni facili della teoria delle categorie. Per impostazione predefinita, esegue `aesop_cat`: una ricerca con la tattica `aesop` e con un insieme di regole per le categorie, che applica `simp` e i lemmi di estensionalità. Quando l'opzione `mathlib.tactic.category.grind` è attiva, esegue invece la tattica `grind`, e $9$ file di Mathlib attivano quell'opzione. Le versioni precedenti di Mathlib scrivevano `aesop_cat` nelle dimostrazioni predefinite, e la tattica esiste ancora.

I lemmi `simp` svolgono la maggior parte del lavoro. Alcuni sono proprio gli assiomi: `Category.id_comp`, `Category.comp_id` e `Category.assoc`. Quest'ultimo riscrive `(f ≫ g) ≫ h` in `f ≫ g ≫ h`, quindi `simp` sposta tutte le parentesi a destra. Anche gli assiomi dei funtori `Functor.map_id` e `Functor.map_comp` sono lemmi `simp`, così come `Functor.comp_map`, che dice che `(F ⋙ G).map f = G.map (F.map f)`. Con essi, `simp` dimostra che un funtore composto conserva i composti.

```lean
example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    {X Y Z : C} (f : X ⟶ Y) (g : Y ⟶ Z) :
    (F ⋙ G).map (f ≫ g) = (F ⋙ G).map f ≫ (F ⋙ G).map g := by simp
```

La tattica `simp` sposta tutte le parentesi a destra. Quindi un'equazione `f ≫ g = h ≫ k` non si riconosce più all'interno di un composto più lungo `f ≫ g ≫ l`, che significa `f ≫ (g ≫ l)`. L'attributo `@[reassoc]` rimedia a ciò. Su un lemma `square` con conclusione `f ≫ g = h ≫ k`, aggiunge un secondo lemma `square_assoc`:
```lean
square_assoc : ∀ {Z'} (l : Z ⟶ Z'), f ≫ g ≫ l = h ≫ k ≫ l
```
Il nuovo lemma enuncia lo stesso quadrato con una freccia in più alla fine, con le parentesi che `simp` produce. Mathlib contrassegna in questo modo i suoi quadrati di naturalità, quindi `NatTrans.naturality_assoc` esiste accanto a `NatTrans.naturality`. La @fig:ctml-reassoc disegna un quadrato e la sua forma `reassoc`, e le verifica entrambe su applicazioni tra insiemi finiti.

::: figure fig:ctml-reassoc {fig=f6-ctml-reassoc width=0.95}
Un'equazione e la sua forma `reassoc`, verificate su applicazioni tra insiemi finiti. A sinistra: il quadrato `f ≫ g = h ≫ k`, con $W = \{0, 1, 2, 3\}$, $X = \{0, 1\}$, $Y = \{0, \dots, 9\}$ e $Z = \{0, 1, 2\}$. Le applicazioni sono $f(w) = w \bmod 2$, $g(x) = 2x$, $h(w) = 3w$ e $k(y) = 2 (y \bmod 2)$, ed entrambi i cammini mandano $0, 1, 2, 3$ in $0, 2, 0, 2$. A destra: il lemma `square_assoc` aggiunge un'applicazione $l \colon Z \to \{0, 1\}$ dopo il quadrato, con $l(0) = 0$ e $l(1) = l(2) = 1$. Entrambi i cammini seguiti da $l$ mandano $0, 1, 2, 3$ in $0, 1, 0, 1$.
:::

Il lemma `square_assoc` si applica a `f ≫ g ≫ l` così come `simp` lo lascia, e lo riscrive in `h ≫ k ≫ l`. Senza di esso, la dimostrazione dovrebbe prima riassociare il composto a mano.

::: check chk:ctml-automation
1. Nella notazione di Lean, qual è il funtore composto che applica prima `G` e poi `F`?
2. Quale lemma aggiunge `@[reassoc]` a un lemma `foo : f ≫ g = h`?
3. Perché il quadrato di naturalità di `constNat` è vero per ogni `f`?
:::
