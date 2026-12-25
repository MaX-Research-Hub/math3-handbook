---
title: Categorie incapsulate
source: content/F6-category-theory/13-mathlib/02-ctml-bundled.md
source_hash: "7b222b6d"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce in Mathlib le categorie di gruppi, anelli, moduli e spazi. Ogni oggetto racchiude un tipo con la sua struttura, e ogni morfismo racchiude un omomorfismo. La sezione mostra poi quanto costa questo incapsulamento in una dimostrazione.

## Oggetti incapsulati

La maggior parte di Mathlib enuncia fatti sui gruppi nella forma *semi-incapsulata*: un tipo `G` con un'istanza `[Group G]`, e un omomorfismo `φ : G →* H`. Gli oggetti di una categoria sono i termini di un tipo, quindi una categoria di gruppi richiede un tipo i cui termini siano gruppi. Mathlib racchiude ogni gruppo in una struttura.

```lean
structure GrpCat : Type (u + 1) where
  (carrier : Type u)
  [str : Group carrier]

structure GrpCat.Hom (A B : GrpCat.{u}) where
  hom' : A →* B
```

Le parentesi quadre attorno a `str` rendono la struttura di gruppo un'istanza, così Lean la trova da sé. Un oggetto `G : GrpCat` viene usato come tipo, il suo sostegno, e `GrpCat.of M` racchiude un tipo `M` con un'istanza `[Group M]`. Un morfismo `f : G ⟶ H` è una struttura con un solo campo. L'espressione `f.hom` dà l'omomorfismo `G →* H`, e `GrpCat.ofHom φ` racchiude un omomorfismo `φ : M →* N` come morfismo `GrpCat.of M ⟶ GrpCat.of N`.

::: definition def:ctml-bundled (Categoria incapsulata)
Sia data una classe di strutture su tipi, come gruppi, anelli o spazi topologici, con i relativi omomorfismi. Una **categoria incapsulata** per la classe ha come oggetti le strutture che racchiudono un tipo con un'istanza della classe, e come morfismi le strutture che racchiudono un omomorfismo della classe.
:::

::: lean def:ctml-bundled
:::

Il tipo `GrpCat.{u}` vive in `Type (u + 1)` e i suoi morfismi in `Type u`, quindi `GrpCat` è una categoria grande, come `Type u`. Mathlib ha anche una struttura generale `Bundled c`, con un tipo `α` e un'istanza `str : c α`, per qualsiasi classe `c`. Le categorie di questa sezione ripetono quello schema, ciascuna con una struttura propria. La @fig:ctml-bundled disegna un oggetto e un morfismo di `GrpCat`.

::: figure fig:ctml-bundled {fig=f6-ctml-bundled width=0.95}
La categoria incapsulata `GrpCat`. A sinistra: l'oggetto `GrpCat.of (Multiplicative (ZMod 4))`, una struttura che contiene il tipo dei $4$ resti modulo $4$ e l'istanza di `Group` su di esso. A destra: un morfismo da esso a `GrpCat.of (Multiplicative (ZMod 2))`, una struttura che contiene l'omomorfismo che riduce modulo $2$. L'omomorfismo manda i resti $0, 1, 2, 3$ in $0, 1, 0, 1$, e rispetta l'operazione su tutte le $16$ coppie.
:::

Lo stesso schema dà le categorie dei Capitoli 1 e 2.

| Categoria | Oggetti | Il campo di un morfismo |
| --- | --- | --- |
| `GrpCat` | gruppi | `hom' : A →* B` |
| `AddCommGrpCat` | gruppi abeliani, scritti con `+` | `hom' : A →+ B` |
| `RingCat` | anelli | `hom' : R →+* S` |
| `ModuleCat R` | moduli su un anello `R` | `hom' : M →ₗ[R] N` |
| `TopCat` | spazi topologici | `hom' : C(X, Y)` |

Quindi i gruppi abeliani formano la categoria `AddCommGrpCat`, gli anelli `RingCat` e gli spazi `TopCat`, con le applicazioni continue `C(X, Y)` come omomorfismi fra spazi. Ecco tre fatti ricavati dal campo `hom'`.

```lean
example (G H : GrpCat) (f : G ⟶ H) : G →* H := f.hom
example (R S : RingCat) (f : R ⟶ S) : R →+* S := f.hom
example (X Y : TopCat) (f : X ⟶ Y) : Continuous f := f.hom.continuous
```

## Categorie concrete e il funtore dimenticante

Ciascuna di queste categorie è una [[concrete-category|categoria concreta]] (@def:fnt-concrete): i suoi oggetti hanno elementi e i suoi morfismi sono funzioni. Mathlib registra ciò mediante una classe.

```lean
class ConcreteCategory (C : Type u) [Category.{v} C]
    (FC : outParam <| C → C → Type*) {CC : outParam <| C → Type w}
    [outParam <| ∀ X Y, FunLike (FC X Y) (CC X) (CC Y)] where
  (hom : ∀ {X Y}, (X ⟶ Y) → FC X Y)
  (ofHom : ∀ {X Y}, FC X Y → (X ⟶ Y))
```

Il resto della classe, omesso qui, afferma che `hom` e `ofHom` sono inversi l'uno dell'altro e che `hom` manda identità e composti in identità e composti di funzioni. Qui `FC X Y` è il tipo degli omomorfismi, `X →* Y` per i gruppi, e `FunLike` afferma che un omomorfismo si applica agli elementi. L'istanza `ConcreteCategory GrpCat (· →* ·)` prende `hom f` come `f.hom`. Il [[forgetful-functor|funtore dimenticante]] è quindi un'unica definizione per tutte le categorie concrete.

```lean
abbrev forget : C ⥤ Type w where
  obj X := ToType X
  map f := ↾f
```

L'oggetto `ToType X` è il tipo degli elementi di `X`, e il morfismo `↾f` è la funzione sottostante a `f`. Quindi `forget GrpCat : GrpCat ⥤ Type u` manda un gruppo nel suo sostegno e un morfismo nella sua funzione sottostante. La stessa definizione dà `forget RingCat` e `forget TopCat`.

## Il costo degli involucri

Per un morfismo `f : G ⟶ H` di gruppi e `x y : G`, l'espressione `f x` attraversa tre livelli. Il gruppo `G` sta per il suo sostegno, `f` sta per l'omomorfismo `f.hom`, e l'omomorfismo sta per la sua funzione. Lean inserisce da sé le tre conversioni, e le righe seguenti verificano che `f` rispetti i prodotti.

```lean
example (G H : GrpCat) (f : G ⟶ H) (x y : G) : f (x * y) = f x * f y := by simp
example (G H : GrpCat) (f : G ⟶ H) (x y : G) : f (x * y) = f x * f y := map_mul f.hom x y
example (G H : GrpCat) (f : G ⟶ H) (x : G) : (forget GrpCat).map f x = f x := rfl
```

La tattica `simp` svolge le conversioni e usa il lemma `map_mul`. La seconda dimostrazione nomina `f.hom` esplicitamente, poiché `map_mul` è un lemma sugli omomorfismi, non sui morfismi di `GrpCat`. La terza riga mostra che il funtore dimenticante non cambia nulla: restituisce la stessa funzione sottostante. Il costo emerge quando un lemma della biblioteca non incapsulata incontra un morfismo di una categoria. La dimostrazione deve passare attraverso `f.hom`, oppure affidarsi a `simp` per farlo. Per lo stesso motivo un composto `f ≫ g` si applica come `(f ≫ g) x = g (f x)` grazie al lemma `simp` `comp_apply`, dimostrato a partire dal campo `ConcreteCategory.comp_apply`.

::: check chk:ctml-bundled
1. Qual è il tipo di `GrpCat.{2}`, e in quale universo vivono i suoi morfismi?
2. Per `f : R ⟶ S` in `RingCat`, qual è il tipo di `f.hom`?
3. Per un anello `R`, che cos'è `(forget RingCat).obj (RingCat.of R)`?
:::
