---
title: Tipi e insiemi
source: content/F3-set-theory/11-sets-in-lean/01-stl-types-sets.md
source_hash: "2988c662"
translator: agent
reviewed_by: ""
---

In ZFC tutto è un insieme, e ogni coppia di insiemi $x$ e $y$ dà un enunciato $x \in y$. Lean funziona in modo diverso. Ogni termine ha un tipo, e un enunciato su un termine deve avere senso per il suo tipo. Il numero `3 : ℕ` e il numero reale `π : ℝ` sono termini di tipi diversi, e `3 ∈ π` non è affatto un enunciato. Quindi un tipo non è un insieme a ZFC. È più vicino a una specie di oggetti, come «numero naturale» o «numero reale» nella matematica quotidiana.

## Gli insiemi come predicati

Lean ha comunque bisogno di insiemi di numeri naturali, di insiemi di reali e così via. Mathlib definisce `Set α`, per un tipo `α`, come una struttura con un solo campo: un predicato su `α`, cioè una funzione da `α` a `Prop`, il tipo degli enunciati. Il costruttore `Set.ofPred` costruisce un insieme da un predicato `p`, e `x ∈ A` è l'enunciato dato dal predicato di `A` in `x`. La @fig:stl-set-as-predicate mostra l'insieme dei numeri pari come funzione di questo tipo.

::: figure fig:stl-set-as-predicate {fig=f3-stl-set-as-predicate width=0.6}
Un sottoinsieme di $\mathbb{N}$ come funzione in `Prop`. L'insieme dei numeri pari manda $n$ nell'enunciato `n % 2 = 0`. Gli elementi, in colore, sono i numeri il cui enunciato è vero.
:::

```lean
example (p : ℕ → Prop) (n : ℕ) : n ∈ Set.ofPred p ↔ p n := Iff.rfl

def evens : Set ℕ := {n | n % 2 = 0}

example : 4 ∈ evens := show 4 % 2 = 0 from rfl

example : 3 ∉ evens := by simp [evens]
```

La prima riga dice che gli elementi di `Set.ofPred p` sono gli `n` per cui vale `p n`; la dimostrazione `Iff.rfl` chiede a Lean di sviluppare le definizioni. La notazione di comprensione `{n | n % 2 = 0}` è `Set.ofPred` del predicato che manda `n` in `n % 2 = 0`. Quindi `4 ∈ evens` è l'enunciato `4 % 2 = 0`, e `rfl` lo dimostra per calcolo. Per `3 ∉ evens`, la tattica `simp` sviluppa `evens` e calcola `3 % 2`.

## Le operazioni

Le operazioni sugli insiemi sono le operazioni sugli enunciati, punto per punto.

```lean
variable {α : Type} (A B C : Set α) (x : α)

example : x ∈ A ∩ B ↔ x ∈ A ∧ x ∈ B := Iff.rfl
example : x ∈ A ∪ B ↔ x ∈ A ∨ x ∈ B := Iff.rfl
example : x ∈ A \ B ↔ x ∈ A ∧ x ∉ B := Iff.rfl
example : x ∈ Aᶜ ↔ x ∉ A := Iff.rfl
example : A ⊆ B ↔ ∀ y, y ∈ A → y ∈ B := Iff.rfl
```

Ogni dimostrazione è `Iff.rfl`: i due membri sono uguali per definizione. L'intersezione è «e», l'unione è «o», la differenza è «e non», e il complementare `Aᶜ` è «non». Il complementare qui ha senso, a differenza di quanto accade in ZFC, perché un insieme di tipo `Set α` vive dentro il tipo fisso `α`.

## Estensionalità e insieme delle parti

```lean
example (h : ∀ y, y ∈ A ↔ y ∈ B) : A = B := Set.ext h
example : A ∈ 𝒫 B ↔ A ⊆ B := Set.mem_powerset_iff A B
example : A ∩ (B ∪ C) = A ∩ B ∪ A ∩ C := Set.inter_union_distrib_left A B C
```

Il primo esempio è l'assioma di estensionalità (la @def:zfc-extensionality) per `Set α`. In Lean è un teorema, `Set.ext`, che segue da due assiomi di Lean: le funzioni con gli stessi valori sono uguali, e gli enunciati equivalenti sono uguali. L'insieme delle parti `𝒫 B` ha tipo `Set (Set α)`. L'ultimo esempio è una legge distributiva, che Mathlib dimostra una volta per tutti i tipi.

## Appartenenza con i tipi

```lean
example : evens ∈ ({evens, Set.univ} : Set (Set ℕ)) := Or.inl rfl
example (s : Set ℕ) : s ∈ (Set.univ : Set (Set ℕ)) := trivial
```

Un insieme di insiemi di numeri naturali ha tipo `Set (Set ℕ)`, e i suoi elementi sono insiemi di numeri naturali. I tipi tengono separati i livelli. Un insieme di tipo `Set ℕ` contiene numeri, mai un insieme di numeri, quindi una domanda come «è $3 \in 3$?» non può presentarsi. Il Capitolo 12 di F1 ha dimostrato fatti su `Set α` con `intro`, `exact` ed `ext`; questa sezione spiega che cosa sono quegli insiemi. Il prezzo è che l'insieme universo `Set.univ : Set α` esiste per ogni tipo `α`, mentre ZFC non ha un insieme universo (@thm:zfc-no-universal-set). I due fatti non sono in conflitto: `Set.univ` contiene solo i termini di `α`.

::: check chk:stl-types-sets
1. Qual è il tipo di `{n | n % 3 = 0}`, e quale enunciato è, per definizione, `6 ∈ {n | n % 3 = 0}`?
2. Perché Lean può formare il complementare `Aᶜ` di un insieme, mentre ZFC non ha il complementare di un insieme?
3. Puoi scrivere `evens ∈ evens` in Lean? Di' perché sì o perché no.
:::
