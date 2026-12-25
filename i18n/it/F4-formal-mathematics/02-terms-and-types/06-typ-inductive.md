---
title: Tipi induttivi
source: content/F4-formal-mathematics/02-terms-and-types/06-typ-inductive.md
source_hash: "b18a82f8"
translator: agent
reviewed_by: ""
---

I tipi finora sono arrivati con Lean: `ℕ`, `Bool`, i tipi funzione. Questa sezione costruisce nuovi tipi. Una forma di definizione, il tipo induttivo, dà i numeri naturali, le liste, gli alberi e anche i connettivi della @sec:typ-propositions.

## Costruttori

In la @sec:numbers-in-lean ha fatto una copia dei numeri naturali con due righe, una per `zero` e una per `succ`. Ogni riga dà un nome a un modo di costruire un termine del nuovo tipo. La stessa forma funziona per qualsiasi lista finita di modi.

```lean
namespace F4

inductive Day where
  | mon | tue | wed | thu | fri | sat | sun
  deriving Repr

def Day.next : Day → Day
  | mon => tue | tue => wed | wed => thu | thu => fri
  | fri => sat | sat => sun | sun => mon

#eval Day.next Day.sun

end F4
```

```text
F4.Day.mon
```

::: definition def:typ-inductive-type (Tipo induttivo) {lean="none: a form of definition of the type theory, not one declaration"}
Un **tipo induttivo** $T$ è dato da una lista finita di **costruttori**. Ogni costruttore è una funzione il cui tipo termina in $T$ e i cui argomenti possono essere termini di $T$ stesso. I termini di $T$ sono i termini costruiti con un numero finito di applicazioni dei costruttori. I termini costruiti con costruttori diversi sono diversi, e ogni costruttore è iniettivo.
:::

Il tipo `Day` ha sette costruttori senza argomenti. Il tipo `Bool` di Lean è lo stesso con due, `false` e `true`. I numeri naturali hanno un costruttore con un argomento del tipo che si sta definendo: `Nat.succ` prende un numero naturale e ne dà uno. Il comando `#print` mostra la definizione.

```lean
#print Nat
```

```text
inductive Nat : Type
number of parameters: 0
constructors:
Nat.zero : ℕ
Nat.succ : ℕ → ℕ
```

Il numerale `3` sta per `Nat.succ (Nat.succ (Nat.succ Nat.zero))`, anche se il kernel di Lean memorizza i numerali in binario per velocità. La @fig:typ-nat-tree disegna il termine come una catena di costruttori.

::: figure fig:typ-nat-tree {fig=f4-typ-nat-tree width=1.0}
Il termine `3 : ℕ` come albero di costruttori: `succ` applicato tre volte, con `zero` alla base. Un termine di un tipo induttivo è un albero finito i cui nodi sono costruttori.
:::

L'ultima frase della @def:typ-inductive-type è il contenuto degli assiomi di Peano: `succ n ≠ zero`, e `succ m = succ n` dà `m = n`. Lean dimostra entrambi dalla definizione del tipo, senza alcun assioma.

```lean
example (n : ℕ) : n + 1 ≠ 0 := Nat.succ_ne_zero n
example (m n : ℕ) (h : m + 1 = n + 1) : m = n := Nat.succ.inj h
```

## Parametri: liste e opzioni

Un tipo induttivo può prendere un tipo come parametro. Il tipo delle liste di termini di `α` ha due costruttori: la lista vuota, e un termine messo davanti a una lista.

```lean
namespace F4

inductive MyList (α : Type) where
  | nil : MyList α
  | cons (a : α) (l : MyList α) : MyList α

#check MyList.cons 1 (MyList.cons 2 MyList.nil)

end F4
```

```text
MyList.cons 1 (MyList.cons 2 MyList.nil) : MyList ℕ
```

La `List` di Lean ha gli stessi due costruttori, `List.nil` e `List.cons`, scritti `[]` e `a :: l`. Quindi `[1, 2, 3]` è `1 :: 2 :: 3 :: []`, l'albero della @fig:typ-list-tree.

::: figure fig:typ-list-tree {fig=f4-typ-list-tree width=1.0}
La lista `[1, 2, 3]` come albero di costruttori. Ogni nodo `cons` ha due figli: la testa, un termine di `ℕ`, e la coda, un termine di `List ℕ`. L'ultima coda è `nil`.
:::

Il tipo `Option α` ha i costruttori `none` e `some a`. È il tipo di un valore che può mancare, come il predecessore di un numero naturale, che `0` non ha.

```lean
def F4.pred? : ℕ → Option ℕ
  | 0 => none
  | n + 1 => some n

#eval (F4.pred? 0, F4.pred? 5)
```

```text
(none, some 4)
```

## Correspondenza per casi

Una funzione con dominio un tipo induttivo è definita con un caso per ogni costruttore, come `Day.next` e `F4.pred?`. Lean controlla che i casi coprano ogni costruttore e segnala come errore quello che manca. Un albero binario con un numero in ogni nodo mostra la forma con due argomenti ricorsivi.

```lean
namespace F4

inductive BTree where
  | leaf : BTree
  | node (l : BTree) (a : ℕ) (r : BTree) : BTree

def BTree.sum : BTree → ℕ
  | leaf => 0
  | node l a r => l.sum + a + r.sum

def BTree.mirror : BTree → BTree
  | leaf => leaf
  | node l a r => node r.mirror a l.mirror

#eval (BTree.node (.node .leaf 1 .leaf) 2 .leaf).sum

end F4
```

```text
3
```

Le funzioni `sum` e `mirror` si chiamano da sole, sui sottoalberi `l` e `r`. Una definizione così è una ricorsione, e la @sec:typ-recursion spiega perché Lean la accetta.

## La logica come tipi induttivi

Anche i connettivi della @sec:typ-propositions sono tipi induttivi, in `Prop`. Il tipo `Or a b` ha due costruttori, e `False` non ne ha nessuno.

```lean
#print Or
#print False
```

```text
inductive Or : Prop → Prop → Prop
number of parameters: 2
constructors:
Or.inl : ∀ {a b : Prop}, a → a ∨ b
Or.inr : ∀ {a b : Prop}, b → a ∨ b
inductive False : Prop
number of parameters: 0
constructors:
```

Questo spiega le regole. Una dimostrazione di `a ∨ b` è stata costruita con uno dei due costruttori, quindi per usarla dai un caso per ciascuno (la @fig:typ-or-cases). Una dimostrazione di `False` sarebbe stata costruita con un costruttore, e non ce n'è nessuno; quindi una funzione con dominio `False` non ha bisogno di casi e ha ogni tipo. Il tipo `And a b` ha un costruttore con due argomenti, e `Exists P` ha un costruttore che prende un testimone `w` e una dimostrazione di `P w`. L'uguaglianza è un tipo induttivo con l'unico costruttore `Eq.refl`, che `rfl` usa.

::: figure fig:typ-or-cases {fig=f4-typ-or-cases width=1.0}
Una dimostrazione di `a ∨ b` è una di due scatole: `Or.inl ha` oppure `Or.inr hb`. Per ricavarne `c`, dai una funzione da ogni scatola a `c`. Le due frecce si incontrano in `c`, ed è `Or.elim`.
:::

Un tipo con un solo costruttore è una *struttura*. I suoi argomenti sono i suoi campi, e Lean dà a ogni campo un nome e una proiezione, come `h.1` e `h.2` per `And`. Il Capitolo 4 costruisce così le strutture dell'algebra.

Un tipo induttivo può anche essere una famiglia di tipi, indicizzata da termini. L'ordine `m ≤ n` su `ℕ` è la famiglia `Nat.le m n` con due costruttori: `n ≤ n`, e da `n ≤ m` a `n ≤ m + 1`. L'@exr:typ-even definisce in questo modo i numeri pari.

::: check chk:typ-inductive
1. Quanti termini ha un tipo induttivo con i costruttori `a`, `b` e `c`, nessuno con argomenti?
2. Dai i costruttori di `Option Bool` ed elenca tutti i suoi termini.
3. Perché una funzione con dominio `False` si può definire senza alcun caso?
:::
