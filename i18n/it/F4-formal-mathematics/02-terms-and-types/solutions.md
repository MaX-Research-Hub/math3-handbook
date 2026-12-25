---
title: Soluzioni
source: content/F4-formal-mathematics/02-terms-and-types/solutions.md
source_hash: "4f2dacfe"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:typ-terms
1. `1 / 3 : ℚ` e `[1, 2] : List ℝ`. Nella lista, il tipo della prima voce determina il tipo della seconda.
2. `ℕ` è un tipo, non un insieme, e `3 : ℕ` è un giudizio sul termine, non un enunciato. Il simbolo `∈` richiede un termine di `Set ℕ` a destra, e `{n : ℕ | n < 5}` lo è, quindi `3 ∈ {n : ℕ | n < 5}` è un enunciato di `Prop`.
3. In `a` e `b`: l'enunciato è `↑a - ↑b < 0`, con entrambi i numeri convertiti in `ℤ` prima della sottrazione.
:::

::: answer chk:typ-functions
1. `ℕ → Bool → ℕ`.
2. `f a b + c` è `((f a) b) + c`: l'applicazione è associata a sinistra e lega più strettamente di `+`. `α → β → γ` è `α → (β → γ)`.
3. `7`. Il termine applica `fun x => x + 3` due volte a `1`.
:::

::: answer chk:typ-dependent
1. `(n : ℕ) → Fin (n + 1)`. È un tipo di funzione dipendente: il tipo del valore in `n` è `Fin (n + 1)`, che dipende da `n`.
2. `(x : ℝ) → 0 ≤ x ^ 2`.
3. Il primo argomento è `ℕ`, il tipo `α`. Senza `@`, Lean lo trova per unificazione: la funzione `fun n => n + 3` e il numero `10` devono avere rispettivamente i tipi `α → α` e `α`, e `10` è un numero naturale.
:::

::: answer chk:typ-universes
1. `ℕ → Prop : Type`, `Prop → Prop : Type` e `Type → Prop : Type 1`.
2. Entrambi sono in `Type 1`, e sono lo stesso termine. I valori `α → α` sono tipi in `Type`, non enunciati, quindi la regola per `Prop` non si applica; l'argomento varia su `Type`, che sta in `Type 1`.
3. Il termine `Type` ha tipo `Type 1`. Una regola `Type : Type` renderebbe la teoria incoerente (la @prop:typ-no-type-in-type).
:::

::: answer chk:typ-propositions
1. `fun hpq hnq hp => hnq (hpq hp)`.
2. `p ∧ q → p`.
3. Un enunciato `P h₁` su una dimostrazione `h₁ : p` si può riscrivere con `proof_irrel h₁ h₂` per ottenere `P h₂`. Quindi ogni enunciato che vale per una dimostrazione vale per ogni dimostrazione di `p`.
:::

::: answer chk:typ-inductive
1. Tre: `a`, `b` e `c`. Costruttori diversi danno termini diversi, e non ci sono altri termini.
2. I costruttori sono `none` e `some`. I termini sono `none`, `some false` e `some true`.
3. Una definizione per casi richiede un caso per ogni costruttore, e `False` non ne ha nessuno. Quindi la lista dei casi è vuota e la definizione è completa.
:::

::: answer chk:typ-recursion
1. Su `l` e `r`, gli argomenti di tipo `BTree`. Il numero `a` ha tipo `ℕ`, non `BTree`.
2. Il `motive` è `fun _ => ℕ`, il valore in `0` è `1`, e il passo è `fun _ r => 2 * r`.
3. Altrimenti una definizione come `f n = f n + 1` sarebbe accettata. Allora `f 0 = f 0 + 1`, che dà `0 = 1`, una dimostrazione di `False`.
:::

::: answer chk:typ-defeq
1. Solo `3 * 1 = 3`. In `1 * n` il secondo argomento è la variabile `n`, quindi il calcolo si ferma. In `n * 1`, un passo dà `n * 0 + n` e poi `0 + n`, dove si ferma come nella @sec:typ-defeq.
2. Il calcolo su `0 + n` guarda il secondo argomento, `n`, che non è un costruttore. L'enunciato vale per ogni valore di `n`, ma la dimostrazione richiede induzione su `n`.
3. No. `decide` richiede un algoritmo che decida l'enunciato, e Lean non ne ha uno per un enunciato su tutti i numeri naturali. Segnala che non trova un'istanza di `Decidable`.
:::

## Soluzioni

::: solution exr:typ-check-ten
Lean risponde come segue.

```text
7 : ℕ
7 - 10 : ℤ
(1, 2) : ℕ × ℝ
[true, false] : List Bool
fun n => n = 0 : ℕ → Prop
∃ n, n > 3 : Prop
Nat.succ : ℕ → ℕ
(Nat.succ, Nat.pred) : (ℕ → ℕ) × (ℕ → ℕ)
ℕ × Bool : Type
Fin (n : ℕ) : Type
```

Il numerale `7` prende il tipo `ℕ` quando nient'altro lo determina. `Fin` è una funzione da `ℕ` ai tipi, quindi sta in `ℕ → Type`; Lean lo stampa con l'argomento nominato, come `Fin (n : ℕ) : Type`.
:::

::: solution exr:typ-five-funs
Ad esempio, con un valore ciascuno:

```lean
#eval (fun (x : ℤ) => 3 * x + 1) (-2)
#eval (fun (p : ℕ × Bool) => (p.2, p.1)) (3, true)
#eval (fun (f : ℕ → ℕ) => f 0 + f 1) (fun n => n + 10)
#eval (fun (g f : ℕ → ℕ) => g ∘ f) (· + 1) (2 * ·) 5
#eval (fun (n : ℕ) => [n, n, n]) 4
```

```text
-5
(true, 3)
21
11
[4, 4, 4]
```
:::

::: hint exr:typ-tautologies
Inizia ogni termine con `fun` e un nome per ogni ipotesi. Per `¬`, ricorda che `¬p` è `p → False`.
:::

::: solution exr:typ-tautologies
```lean
example (p q : Prop) : p → q → p := fun hp _ => hp
example (p q : Prop) : p ∧ q → p ∨ q := fun h => Or.inl h.1
example (p q r : Prop) : (p → q → r) → (p → q) → p → r :=
  fun f g hp => f hp (g hp)
example (p : Prop) : ¬(p ∧ ¬p) := fun h => h.2 h.1
example (p q : Prop) : (p ∨ q) ∧ ¬p → q :=
  fun h => h.1.elim (fun hp => (h.2 hp).elim) (fun hq => hq)
```

Il terzo termine è la regola S della logica combinatoria. Nell'ultimo termine, il caso `p` dà `False`, e `False.elim` lo trasforma in `q`.
:::

::: solution exr:typ-universe-of
```lean
#check Bool
#check Bool → Prop
#check Prop → Bool
#check Type → Type
#check ∀ n : ℕ, n = n
#check List Prop
#check List Type
```

```text
Bool : Type
Bool → Prop : Type
Prop → Bool : Type
Type → Type : Type 1
∀ (n : ℕ), n = n : Prop
List Prop : Type
List Type : Type 1
```

Solo `∀ n : ℕ, n = n` sta in `Prop`. È un tipo di funzione dipendente i cui valori sono enunciati, quindi è un enunciato. Il tipo `Bool → Prop` è un tipo di funzioni i cui valori sono enunciati; il tipo di funzione sta in `Type`, poiché `Prop` è un termine di `Type`.
:::

::: solution exr:typ-curry
```lean
example (p q r : Prop) : (p ∧ q → r) ↔ (p → q → r) :=
  ⟨fun h hp hq => h ⟨hp, hq⟩, fun h hpq => h hpq.1 hpq.2⟩
```

Una funzione di una coppia, `α × β → γ`, corrisponde a una funzione che prende le due parti una alla volta, `α → β → γ`. L'equivalenza è questa corrispondenza per i tipi `p ∧ q` e `p → q → r`: la prima direzione separa la coppia in due argomenti, la seconda li riunisce.
:::

::: hint exr:typ-de-morgan
Nella terza legge, se `p` vale, allora `q` deve essere falso, quindi dimostra `¬q`.
:::

::: solution exr:typ-de-morgan
```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q :=
  ⟨fun h => ⟨fun hp => h (Or.inl hp), fun hq => h (Or.inr hq)⟩,
   fun h hpq => hpq.elim h.1 h.2⟩
example (p q : Prop) : ¬p ∨ ¬q → ¬(p ∧ q) :=
  fun h hpq => h.elim (fun hnp => hnp hpq.1) (fun hnq => hnq hpq.2)
example (p q : Prop) : ¬(p ∧ q) → ¬p ∨ ¬q :=
  fun h => (Classical.em p).elim
    (fun hp => Or.inr (fun hq => h ⟨hp, hq⟩))
    (fun hnp => Or.inl hnp)
```

Le prime due leggi non richiedono alcun assioma. Nella terza, il termine deve scegliere tra `¬p` e `¬q`, e solo il terzo escluso dice quale.
:::

::: solution exr:typ-exists
```lean
example (P Q : ℕ → Prop) : (∃ x, P x ∧ Q x) → (∃ x, P x) ∧ (∃ x, Q x) :=
  fun ⟨x, hp, hq⟩ => ⟨⟨x, hp⟩, ⟨x, hq⟩⟩
example (P : ℕ → Prop) : (¬∃ x, P x) ↔ ∀ x, ¬P x :=
  ⟨fun h x hx => h ⟨x, hx⟩, fun h ⟨x, hx⟩ => h x hx⟩
```

Il viceversa del primo enunciato non vale per `P x := x = 0` e `Q x := x = 1`. Ciascuno ha un testimone, ma nessun numero è sia `0` sia `1`.
:::

::: solution exr:typ-compose
```lean
def compose {α β γ : Type} (g : β → γ) (f : α → β) : α → γ :=
  fun x => g (f x)
#check @compose
#eval compose (· + 1) (2 * ·) 5
```

```text
@compose : {α β γ : Type} → (β → γ) → (α → β) → α → γ
11
```

I tre tipi sono impliciti. Lean li trova dai tipi di `g` e `f`: `f : α → β` determina `α` e `β`, e `g : β → γ` determina `γ`.
:::

::: hint exr:typ-tree-size
Nel caso `node l a r`, le due ipotesi induttive riguardano `l` e `r`. Dopo `simp only` con le definizioni e le ipotesi, l'obiettivo è un'equazione tra somme.
:::

::: solution exr:typ-tree-size
```lean
namespace F4

inductive BTree where
  | leaf : BTree
  | node (l : BTree) (a : ℕ) (r : BTree) : BTree

def BTree.mirror : BTree → BTree
  | leaf => leaf
  | node l a r => node r.mirror a l.mirror

def BTree.size : BTree → ℕ
  | leaf => 0
  | node l _ r => l.size + 1 + r.size

theorem BTree.size_mirror (t : BTree) : t.mirror.size = t.size := by
  induction t with
  | leaf => rfl
  | node l a r ihl ihr =>
    simp only [BTree.mirror, BTree.size, ihl, ihr]
    omega

end F4
```

Il caso `leaf` vale per calcolo. Nel caso `node`, l'obiettivo diventa `r.size + 1 + l.size = l.size + 1 + r.size`, e `omega` lo dimostra.
:::

::: solution exr:typ-append
```lean
namespace F4

inductive MyList (α : Type) where
  | nil : MyList α
  | cons (a : α) (l : MyList α) : MyList α

def MyList.append {α : Type} : MyList α → MyList α → MyList α
  | nil, l => l
  | cons a k, l => cons a (append k l)

theorem MyList.nil_append {α : Type} (l : MyList α) :
    append nil l = l := rfl

theorem MyList.append_nil {α : Type} (l : MyList α) :
    append l nil = l := by
  induction l with
  | nil => rfl
  | cons a k ih => rw [MyList.append, ih]

end F4
```

`append nil l = l` è il primo caso della definizione, quindi `rfl` lo dimostra. In `append l nil` la ricorsione è su `l`, una variabile, quindi il calcolo si ferma, e la dimostrazione richiede induzione su `l`, come era per `0 + n = n` nella @sec:typ-defeq.
:::

::: solution exr:typ-option
```lean
def F4.head? {α : Type} : List α → Option α
  | [] => none
  | a :: _ => some a

example {α : Type} (a : α) (l : List α) : F4.head? (a :: l) = some a := rfl

example {α : Type} (l : List α) : F4.head? l = none ↔ l = [] := by
  cases l with
  | nil => simp [F4.head?]
  | cons a k => simp [F4.head?]
```

Il primo fatto è un caso della definizione. Per il secondo, si distingue sui due costruttori di `List`. Per `[]` entrambi i membri sono veri; per `a :: k` entrambi sono falsi, poiché `some a ≠ none` e `a :: k ≠ []`.
:::

::: solution exr:typ-rfl-or-not
`rfl` dimostra (a), (c), (f) e (g). Ciascuno degli altri ha la variabile `n` dove la definizione guarda, il secondo argomento, e richiede un lemma.

```lean
example (n : ℕ) : n + 1 = Nat.succ n := rfl
example (n : ℕ) : 1 + n = Nat.succ n := Nat.one_add n
example (n : ℕ) : n * 0 = 0 := rfl
example (n : ℕ) : 0 * n = 0 := Nat.zero_mul n
example (n : ℕ) : n * 1 = n := Nat.mul_one n
example : 2 * 3 = 6 := rfl
example : [1, 2] ++ [3] = [1, 2, 3] := rfl
```

In (e), un passo di calcolo dà `n * 0 + n`, poi `0 + n`, e lì si ferma. Quindi `Nat.mul_one` è in fondo il lemma `Nat.zero_add`.
:::

::: hint exr:typ-add-left
Dimostra prima `add zero n = n` e `add (succ m) n = succ (add m n)`, per induzione su `n`. Poi dimostra l'enunciato principale per induzione su `m`.
:::

::: solution exr:typ-add-left
Per `rfl`: `add m zero = m`, `add m (succ n) = succ (add m n)`, `add' zero n = n` e `add' (succ m) n = succ (add' m n)`. I due lemmi del suggerimento spostano `zero` e `succ` nel primo argomento di `add`.

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat

namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def add' : MyNat → MyNat → MyNat
  | zero, n => n
  | succ m, n => succ (add' m n)

theorem add_succ (m n : MyNat) : add m (succ n) = succ (add m n) := rfl
theorem add'_zero (n : MyNat) : add' zero n = n := rfl
theorem add'_succ (m n : MyNat) : add' (succ m) n = succ (add' m n) := rfl

theorem zero_add (n : MyNat) : add zero n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih]

theorem succ_add (m n : MyNat) : add (succ m) n = succ (add m n) := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih, add_succ]

theorem add'_eq_add (m n : MyNat) : add' m n = add m n := by
  induction m with
  | zero => rw [add'_zero, zero_add]
  | succ k ih => rw [add'_succ, ih, succ_add]

end MyNat
```
:::

::: hint exr:typ-even
Da sinistra a destra, il caso `step` dà `n % 2 = 0` e chiede `(n + 2) % 2 = 0`, che `omega` dimostra. Da destra a sinistra, scrivi `n = 2 * k` e usa l'induzione su `k`.
:::

::: solution exr:typ-even
```lean
inductive Ev : ℕ → Prop where
  | zero : Ev 0
  | step (n : ℕ) : Ev n → Ev (n + 2)

theorem ev_iff (n : ℕ) : Ev n ↔ n % 2 = 0 := by
  constructor
  · intro h
    induction h with
    | zero => rfl
    | step k _ ih => omega
  · intro h
    obtain ⟨k, rfl⟩ : ∃ k, n = 2 * k := ⟨n / 2, by omega⟩
    clear h
    induction k with
    | zero => exact Ev.zero
    | succ j ih =>
      have e : 2 * (j + 1) = 2 * j + 2 := by ring
      rw [e]
      exact Ev.step _ ih
```

La prima direzione è un'induzione sulla dimostrazione `h`, che è un termine di una famiglia induttiva: i suoi casi sono i due costruttori di `Ev`.
:::

::: solution exr:typ-btree-rec
Il ricursore prende `motive`, un valore per `leaf`, e per `node l a r` una funzione di `l`, `a`, `r` e dei due valori in `l` e `r`.

```lean
namespace F4

def BTree.sum : BTree → ℕ
  | leaf => 0
  | node l a r => l.sum + a + r.sum

#check @BTree.rec

noncomputable def BTree.sum' (t : BTree) : ℕ :=
  BTree.rec (motive := fun _ => ℕ) 0 (fun _ a _ sl sr => sl + a + sr) t

theorem BTree.sum'_eq (t : BTree) : t.sum' = t.sum := by
  induction t with
  | leaf => rfl
  | node l a r ihl ihr =>
    show l.sum' + a + r.sum' = l.sum + a + r.sum
    rw [ihl, ihr]

end F4
```

```text
@BTree.rec : {motive : BTree → Sort u_1} →
  motive BTree.leaf →
    ((l : BTree) → (a : ℕ) → (r : BTree) → motive l → motive r → motive (l.node a r)) → (t : BTree) → motive t
```

La parola `noncomputable` è necessaria perché il generatore di codice di Lean non tratta il ricursore `BTree.rec`. Il kernel calcola comunque con esso, che è ciò che usa `show`.
:::

::: hint exr:typ-ackermann
Scrivi `termination_by m n => (m, n)`. Lean ordina le coppie dal primo componente, poi dal secondo.
:::

::: solution exr:typ-ackermann
```lean
def F4.ack : ℕ → ℕ → ℕ
  | 0, n => n + 1
  | m + 1, 0 => F4.ack m 1
  | m + 1, n + 1 => F4.ack m (F4.ack (m + 1) n)
termination_by m n => (m, n)

#eval F4.ack 2 3
```

```text
9
```

Le chiamate `F4.ack m 1` e `F4.ack m (...)` scendono nel primo componente, da `m + 1` a `m`, qualunque sia il secondo. La chiamata `F4.ack (m + 1) n` mantiene il primo componente e scende nel secondo. Con questo ordine, una catena che scende a ogni passo può scendere nel secondo componente solo un numero finito di volte prima che il primo scenda. Il primo componente può scendere solo un numero finito di volte. Quindi ogni catena è finita e la ricorsione termina. Lean dimostra le tre decrescenze da solo, una volta che ha la misura. I valori crescono rapidamente: $A(4, 2) = 2^{65536} - 3$ ha 19 729 cifre.
:::

::: solution exr:typ-girard
L'argomento di Hurkens [@hurkens1995] segue Girard. Con `U : U`, il tipo di tutti gli «ordini» (un tipo in `U` con una relazione ben fondata su di esso) è esso stesso un termine di `U`. Quindi anche questi ordini si possono ordinare: si mette un ordine sotto un altro quando è isomorfo a una parte iniziale propria dell'altro. Questa relazione è ben fondata, quindi la collezione di tutti gli ordini, con essa, è uno degli ordini. Allora è sotto sé stesso, cosa che una relazione ben fondata non consente. Ogni passo è un termine, e l'ultimo passo è un termine di `False`.

La regola `U : U` entra in gioco nel punto in cui il tipo di tutti gli ordini, che quantifica su `U`, viene rimesso dentro `U`. Nella teoria degli insiemi, il paradosso di Burali-Forti ha la stessa forma: gli ordinali sono ben ordinati, quindi la collezione di tutti gli ordinali sarebbe un ordinale maggiore di ogni ordinale, compreso sé stesso. La teoria degli insiemi di Zermelo lo evita perché gli ordinali non formano un insieme; Lean lo evita con la sua gerarchia di universi, che mette il tipo di tutti gli ordini un livello sopra `U`.
:::

::: solution exr:typ-go-checker
Il verificatore in `examples/F4/stlc` prende termini costruiti con `Var`, `Fun`, `App`, `Pair`, `Fst`, `Snd`, `Inl`, `Inr` e `Case`. Per i fallimenti, le tre regole dell'@alg:typ-type-check producono i messaggi: una variabile sconosciuta, un'applicazione di un termine che non è una funzione e un argomento di tipo sbagliato. Il termine per l'ultima parte applica `f` alla prima parte della coppia e mantiene la seconda.

```go file=examples/F4/stlc/stlc_test.go region=pair-map
term := Fun("f", Arrow(p, q), Fun("h", Prod(p, r),
    Pair(App(Var("f"), Fst(Var("h"))), Snd(Var("h")))))
want := Arrow(Arrow(p, q), Arrow(Prod(p, r), Prod(q, r)))
```

Il test `TestPairMap` verifica che il tipo di `term` sia `want`.
:::
