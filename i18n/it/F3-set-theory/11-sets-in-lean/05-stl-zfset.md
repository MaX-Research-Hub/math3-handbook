---
title: "ZFSet, un modello di ZFC in Lean"
source: content/F3-set-theory/11-sets-in-lean/05-stl-zfset.md
source_hash: "45286f64"
translator: agent
reviewed_by: ""
---

I tipi di Lean non sono insiemi di ZFC. Ma Lean può costruire gli insiemi di ZFC come oggetti, e Mathlib lo fa. Il risultato è un tipo `ZFSet`, i cui elementi soddisfano gli assiomi di ZFC. È il tipo che le sezioni di Lean dei Capitoli 1, 2 e 10 hanno usato.

## Pre-insiemi

Un insieme di ZFC è determinato dai suoi elementi, che sono a loro volta insiemi. Un albero descrive un insieme di questo tipo: la radice è l'insieme, e i figli di un nodo sono i suoi elementi. Mathlib assume questa come definizione.

::: definition def:stl-pre-set (Pre-insieme)
Un **pre-insieme** nell'universo `u` è `PSet.mk α A`, dove `α` è un tipo in `Type u` e `A : α → PSet` assegna un pre-insieme a ogni indice. I pre-insiemi `A a` sono gli elementi. Due pre-insiemi `PSet.mk α A` e `PSet.mk β B` sono uguali per estensione, scritto $\approx$, quando ogni `A a` è uguale per estensione a qualche `B b`, e ogni `B b` a qualche `A a`.
:::

::: lean def:stl-pre-set
:::

La definizione di $\approx$ è una ricorsione sugli alberi, che è ben fondata poiché gli alberi non hanno rami infiniti verso il basso. La @fig:stl-pset-tree mostra due pre-insiemi che differiscono come alberi ma sono uguali per estensione.

::: figure fig:stl-pset-tree {fig=f3-stl-pset-tree width=0.7}
Pre-insiemi come alberi i cui figli sono indicizzati da un tipo. A sinistra, il tipo di indici è `Bool`, ed entrambi i figli sono il pre-insieme vuoto. A destra, il tipo di indici è `Unit`, con un solo figlio. I due sono uguali per estensione, quindi danno lo stesso `ZFSet`, $\{\emptyset\}$.
:::

```lean
example : PSet.{0} := PSet.mk PEmpty (fun e => e.elim)
example (α : Type) (A : α → PSet.{0}) : PSet.{0} := PSet.mk α A
example (x : PSet) : PSet.mk x.Type x.Func = x := PSet.eta x
example : PSet.{0} := PSet.omega
```

Il primo esempio è il pre-insieme vuoto: il suo tipo di indici `PEmpty` non ha elementi, quindi non ha figli. Il terzo dice che ogni pre-insieme è `PSet.mk` del suo tipo di indici `x.Type` e della sua famiglia `x.Func`. `PSet.omega` è il pre-insieme di $\omega$, indicizzato dai numeri naturali.

## Il quoziente

Un pre-insieme non è ancora un insieme di ZFC, poiché due pre-insiemi con gli stessi elementi possono differire, come nella @fig:stl-pset-tree. Il tipo `ZFSet` è il quoziente dei pre-insiemi per $\approx$.

```lean
example (α β : Type) (A : α → PSet.{0}) (B : β → PSet.{0}) :
    PSet.Equiv (PSet.mk α A) (PSet.mk β B) ↔
      (∀ a, ∃ b, PSet.Equiv (A a) (B b)) ∧ (∀ b, ∃ a, PSet.Equiv (A a) (B b)) := Iff.rfl
example : Type 1 := ZFSet.{0}
example (x y : PSet) : ZFSet.mk x = ZFSet.mk y ↔ PSet.Equiv x y := ZFSet.eq

example : ZFSet.mk (PSet.mk Bool (fun _ => ∅)) = ZFSet.mk (PSet.mk Unit (fun _ => ∅)) :=
  ZFSet.sound ⟨fun _ => ⟨(), PSet.Equiv.rfl⟩, fun _ => ⟨true, PSet.Equiv.rfl⟩⟩
```

`PSet.Equiv` è la relazione $\approx$, e il primo esempio è la sua definizione. `ZFSet.mk` manda un pre-insieme nella sua classe. L'ultimo esempio è la @fig:stl-pset-tree in Lean. La dimostrazione dà, per ogni figlio da una parte, un figlio dall'altra con lo stesso valore.

## Gli assiomi come teoremi

::: theorem thm:stl-zfset-axioms (ZFSet è un modello di ZFC)
Con l'appartenenza che i pre-insiemi danno, il tipo `ZFSet.{u}` soddisfa ogni assioma di ZFC (@def:zfc-zfc). Mathlib dimostra ogni assioma come teorema su `ZFSet`.
:::

::: proof
Descriviamo le costruzioni; i listati seguenti riportano i nomi dei teoremi. L'estensionalità vale poiché `ZFSet` è un quoziente per l'uguaglianza per estensione. L'insieme vuoto è il pre-insieme vuoto. La coppia di $x$ e $y$ è indicizzata da un tipo con due elementi, e l'unione di `PSet.mk α A` è indicizzata dalle coppie di un indice di `A` e un indice del suo elemento. L'insieme delle parti di `PSet.mk α A` è indicizzato da `Set α`: ogni sottoinsieme degli indici dà un pre-insieme. La separazione conserva gli indici il cui elemento ha la proprietà. L'infinito vale per `ZFSet.omega`. Per il rimpiazzamento, l'immagine di un insieme sotto una funzione $f$ è indicizzata dagli indici dell'insieme. Mathlib lo enuncia per ogni funzione $f$ che riesce a trasportare in pre-insiemi, e con la scelta sono tutte le funzioni. La fondazione segue dall'induzione sugli alberi. La scelta segue da `Classical.choice`.
:::

::: lean thm:stl-zfset-axioms
:::

```lean
example (x y : ZFSet) (h : ∀ z : ZFSet, z ∈ x ↔ z ∈ y) : x = y := ZFSet.ext h
example (x : ZFSet) : x ∉ (∅ : ZFSet) := ZFSet.notMem_empty x
example (a b z : ZFSet) : z ∈ ({a, b} : ZFSet) ↔ z = a ∨ z = b := ZFSet.mem_pair
example (A y : ZFSet) : y ∈ A.sUnion ↔ ∃ z ∈ A, y ∈ z := ZFSet.mem_sUnion
example (A y : ZFSet) : y ∈ A.powerset ↔ y ⊆ A := ZFSet.mem_powerset
example (A y : ZFSet) (p : ZFSet → Prop) : y ∈ ZFSet.sep p A ↔ y ∈ A ∧ p y := ZFSet.mem_sep
```

Questi sono l'estensionalità, l'insieme vuoto, la coppia, l'unione, l'insieme delle parti e la separazione, nell'ordine del Capitolo 1. Sono di nuovo i listati della Sezione 1.8.

```lean
example : ∅ ∈ ZFSet.omega := ZFSet.omega_zero
example (n : ZFSet) (h : n ∈ ZFSet.omega) : insert n n ∈ ZFSet.omega := ZFSet.omega_succ h
example (f : ZFSet → ZFSet) [ZFSet.Definable₁ f] (x y : ZFSet) :
    y ∈ ZFSet.image f x ↔ ∃ z ∈ x, f z = y := ZFSet.mem_image
example (x : ZFSet) (h : x ≠ ∅) : ∃ y ∈ x, x ∩ y = ∅ := ZFSet.regularity x h
example (x : ZFSet) (h : ∅ ∉ x) : ZFSet.IsFunc x x.sUnion (ZFSet.choice x) :=
  ZFSet.choice_isFunc x h
```

I primi due esempi dicono che `ZFSet.omega` è induttivo (@def:zfc-inductive), cioè l'assioma dell'infinito. Il terzo è il rimpiazzamento; l'istanza `Definable₁ f` dice che `f` proviene da una funzione su pre-insiemi. Il quarto è la fondazione, e il quinto è la scelta: se nessun elemento di $x$ è vuoto, `ZFSet.choice x` è una funzione da $x$ a $\bigcup x$ che sceglie un elemento da ogni elemento di $x$.

## Classi e ordinali

```lean
example : ZFClass.{0} = Set ZFSet.{0} := rfl
open ZFClass in
example : (Set.univ : ZFClass.{0}) ᶜ∉ Set.univ := ZFClass.univ_notCMem_univ
example (o : Ordinal) : o.toZFSet.IsOrdinal := ZFSet.isOrdinal_toZFSet o
example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b := Ordinal.toZFSet_mem_toZFSet_iff
```

Una classe di ZFC è una raccolta di insiemi data da una formula (@def:zfc-class). Mathlib prende tutte le raccolte: `ZFClass` è `Set ZFSet`. Una classe è elemento di una classe, scritto `A ᶜ∈ B`, quando `A` è la classe degli elementi di un insieme che sta in `B`. Il secondo esempio dice che la classe di tutti gli insiemi non è elemento di sé stessa. L'applicazione `Ordinal.toZFSet` manda ogni ordinale della Sezione 11.3 nel suo insieme di von Neumann in `ZFSet`. Gli ultimi due esempi dicono che il risultato è un ordinale nel senso del Capitolo 3, e che trasforma l'ordine degli ordinali in appartenenza. Quindi le due definizioni di ordinale coincidono.

::: check chk:stl-zfset
1. Disegna due pre-insiemi, come alberi, che danno il `ZFSet` $\{\emptyset, \{\emptyset\}\}$.
2. Perché `ZFSet` è un quoziente e non il tipo dei pre-insiemi stesso?
3. Quale assioma di ZFC dà `ZFSet.regularity`?
:::
