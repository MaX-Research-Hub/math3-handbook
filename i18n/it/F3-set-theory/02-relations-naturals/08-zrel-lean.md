---
title: Coppie, funzioni e omega in Lean
source: content/F3-set-theory/02-relations-naturals/08-zrel-lean.md
source_hash: "828c985b"
translator: agent
reviewed_by: ""
---

La Sezione 1.8 ha presentato gli assiomi come teoremi sul tipo `ZFSet` di Mathlib. Questa sezione mostra come vi compaiono le costruzioni di questo capitolo: la coppia di Kuratowski, il prodotto, l'insieme delle funzioni e i numeri naturali come ordinali di von Neumann. Come prima, puoi leggere la sezione senza eseguire Lean. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Coppie e prodotti

```lean
example (a b : ZFSet) : ZFSet.pair a b = {{a}, {a, b}} :=
  rfl

example (a b c d : ZFSet) : ZFSet.pair a b = ZFSet.pair c d ↔ a = c ∧ b = d :=
  ZFSet.pair_inj

example (A B z : ZFSet) : z ∈ ZFSet.prod A B ↔ ∃ a ∈ A, ∃ b ∈ B, z = ZFSet.pair a b :=
  ZFSet.mem_prod

example (A B : ZFSet) :
    ZFSet.prod A B = ZFSet.pairSep (fun _ _ => True) A B :=
  rfl
```

La prima riga dice che la coppia di Mathlib è la coppia di Kuratowski della @def:zrel-kuratowski-pair. La dimostrazione `rfl` significa che i due membri sono uguali per definizione, senza nulla da dimostrare. La seconda riga è il @thm:zrel-pair, e la terza dice che gli elementi di `ZFSet.prod A B` sono le coppie con prima coordinata in `A` e seconda coordinata in `B`, come nella @def:zrel-product.

L'ultima riga mostra come Mathlib costruisce il prodotto. L'insieme `ZFSet.pairSep p A B` è $\{(a, b) : a \in A, b \in B, p(a, b)\}$, e Mathlib lo definisce per separazione da `ZFSet.powerset (ZFSet.powerset (A ∪ B))`, che è $\mathcal{P}(\mathcal{P}(A \cup B))$. Questa è la dimostrazione della @prop:zrel-product-set. Il prodotto è il caso in cui la proprietà `p` vale sempre.

## Funzioni

```lean
example (A B f : ZFSet) :
    f ∈ ZFSet.funs A B ↔ f ⊆ ZFSet.prod A B ∧ ∀ z ∈ A, ∃! w, ZFSet.pair z w ∈ f :=
  ZFSet.mem_funs

example (A B : ZFSet) : ZFSet.funs A B = ZFSet.sep (ZFSet.IsFunc A B) (ZFSet.powerset (ZFSet.prod A B)) :=
  rfl

example (B : ZFSet) : (∅ : ZFSet) ∈ ZFSet.funs ∅ B := by
  rw [ZFSet.mem_funs]
  constructor
  · intro z hz
    exact absurd hz (ZFSet.notMem_empty z)
  · intro z hz
    exact absurd hz (ZFSet.notMem_empty z)
```

L'insieme `ZFSet.funs A B` è $B^A$. Il primo listato dice che i suoi elementi sono i sottoinsiemi `f` di $A \times B$ nei quali ogni `z ∈ A` ha esattamente un `w` tale che $(z, w) \in f$. Questa è la @def:zrel-function, con il dominio e il codominio nominati. La proprietà è `ZFSet.IsFunc A B f`, e la seconda riga mostra che `ZFSet.funs A B` si ricava da $\mathcal{P}(A \times B)$ per separazione con essa, come nella dimostrazione della @prop:zrel-functions-set.

Il terzo listato è il punto 2 dell'@ex:zrel-small-exponents: l'insieme vuoto è una funzione da $\emptyset$ a $B$. È una breve dimostrazione con le tattiche. La tattica `rw` sostituisce l'appartenenza con la proprietà `IsFunc`, e `constructor` la suddivide nelle sue due parti. Ciascuna parte è un enunciato sugli elementi `z` di $\emptyset$, e `ZFSet.notMem_empty z` dice che non ce ne sono.

## I numeri naturali

Mathlib ha un tipo `Ordinal` di ordinali, che il Capitolo 3 studia, e un'applicazione `Ordinal.toZFSet` che manda ogni ordinale nel suo insieme di von Neumann. Sui numeri naturali dà gli insiemi della Sezione 2.4.

```lean
example : Ordinal.toZFSet 0 = ∅ :=
  Ordinal.toZFSet_zero

example : Ordinal.toZFSet 1 = {∅} := by
  rw [show (1 : Ordinal) = 0 + 1 by simp, Ordinal.toZFSet_add_one, Ordinal.toZFSet_zero]
  rfl

example (o : Ordinal) : Ordinal.toZFSet (o + 1) = insert o.toZFSet o.toZFSet :=
  Ordinal.toZFSet_add_one o

example (a b : Ordinal) : a.toZFSet ∈ b.toZFSet ↔ a < b :=
  Ordinal.toZFSet_mem_toZFSet_iff

example : ZFSet.IsOrdinal (Ordinal.toZFSet 3) :=
  ZFSet.isOrdinal_toZFSet 3

example : (Ordinal.toZFSet 3).IsTransitive :=
  (ZFSet.isOrdinal_toZFSet 3).isTransitive
```

Le prime tre righe sono la definizione dei naturali: $0 = \emptyset$, $1 = \{\emptyset\}$, e l'insieme di $o + 1$ è `insert o o`, che è $o \cup \{o\} = S(o)$. La dimostrazione per $1$ riscrive $1$ come $0 + 1$ e poi usa le due righe precedenti. La quarta riga è il punto 1 della @prop:zrel-order-membership, per tutti gli ordinali: $a < b$ se e solo se l'insieme di $a$ è un elemento dell'insieme di $b$.

Le ultime due righe dicono che l'insieme $3 = \{0, 1, 2\}$ è un ordinale nel senso di `ZFSet.IsOrdinal` di Mathlib, e quindi è transitivo, come dice la @prop:zrel-nat-transitive. Il Capitolo 3 definisce gli ordinali, e la sua sezione in Lean presenta `ZFSet.IsOrdinal` in modo completo. L'insieme `ZFSet.omega` della Sezione 1.8 è $\omega$, l'insieme di questi naturali.

::: check chk:zrel-lean
1. Scrivi l'enunciato Lean che $(a, b) \in A \times B$ se e solo se $a \in A$ e $b \in B$. Mathlib lo dimostra come `ZFSet.pair_mem_prod`.
2. Quale assioma del Capitolo 1 usa la definizione di `ZFSet.funs`, oltre all'assioma dell'insieme delle parti?
3. A che cosa è uguale `Ordinal.toZFSet 2`, scritto con `∅` e graffe?
:::
