---
title: Funzioni
source: content/F4-formal-mathematics/02-terms-and-types/02-typ-functions.md
source_hash: "e7f7823c"
translator: agent
reviewed_by: ""
---

In F1 una funzione da $A$ a $B$ era un insieme di coppie, un sottoinsieme di $A \times B$ con una coppia per ogni elemento di $A$ (la @def:function). In Lean una funzione è un oggetto a sé, un termine con un tipo proprio. Questa sezione mostra come scrivere funzioni, applicarle e leggere i loro tipi.

## Tipi funzione

::: definition def:typ-function-type (Tipo funzione) {lean="none: the arrow is a primitive of the type theory"}
Per tipi $\alpha$ e $\beta$, il **tipo funzione** $\alpha \to \beta$ è il tipo delle funzioni da $\alpha$ a $\beta$. Se $f : \alpha \to \beta$ e $a : \alpha$, allora l'applicazione $f\,a$ ha tipo $\beta$.
:::

Lean scrive l'applicazione di `f` a `a` come `f a`, con uno spazio e senza parentesi. Le parentesi servono solo a raggruppare: `f (a + 1)` applica `f` a `a + 1`, mentre `f a + 1` aggiunge $1$ a `f a`.

Una funzione si scrive con `fun`. Il termine `fun x => x ^ 2 + 1` è la funzione che manda `x` in $x^2 + 1$. Questa è una **lambda-astrazione**: costruisce una funzione a partire da un termine `x ^ 2 + 1` che contiene la variabile `x`. (Il nome viene dalla notazione di Church $\lambda x.\, x^2 + 1$ [@church1940].) Lean stampa `fun x => ...`, e l'editor accetta `↦` al posto di `=>`.

```lean
#check fun (x : ℕ) => x ^ 2 + 1
#eval (fun (x : ℕ) => x ^ 2 + 1) 3
def sq1 (x : ℕ) : ℕ := x ^ 2 + 1
#check sq1
#print sq1
```

```text
fun x => x ^ 2 + 1 : ℕ → ℕ
10
sq1 (x : ℕ) : ℕ
def sq1 : ℕ → ℕ :=
fun x => x ^ 2 + 1
```

Il comando `def sq1 (x : ℕ) : ℕ := ...` è un modo abbreviato di scrivere `def sq1 : ℕ → ℕ := fun x => ...`, e `#print` mostra la forma estesa. La variabile `x` è legata: `fun x => x ^ 2 + 1` e `fun y => y ^ 2 + 1` sono la stessa funzione, come $\sum_i a_i$ e $\sum_j a_j$ sono la stessa somma.

## Funzioni di due argomenti

Una funzione di due argomenti prende il primo argomento e restituisce una funzione che prende il secondo. Quindi il tipo dell'addizione su `ℕ` è `ℕ → ℕ → ℕ`, che Lean legge come `ℕ → (ℕ → ℕ)`: la freccia si raggruppa a destra. Questo modo di scrivere funzioni di molti argomenti si chiama *currying*, da Haskell Curry. La @fig:typ-function-arrow lo disegna.

::: figure fig:typ-function-arrow {fig=f4-typ-function-arrow width=1.0}
Il tipo `ℕ → ℕ → ℕ` come scatole annidate. La funzione `Nat.add` prende `3` e restituisce la funzione `Nat.add 3`, di tipo `ℕ → ℕ`. Quella funzione prende `4` e restituisce `7`. Quindi `Nat.add 3 4` è `(Nat.add 3) 4`.
:::

L'applicazione si raggruppa a sinistra, in modo opposto alla freccia: `Nat.add 3 4` è `(Nat.add 3) 4`. Ciascuna delle due regole rende facile leggere l'altra. Una funzione di due argomenti può prendere un argomento e aspettare il secondo.

```lean
#check Nat.add
#check Nat.add 3
#eval Nat.add 3 4
#eval List.map (Nat.add 10) [1, 2, 3]
```

```text
Nat.add : ℕ → ℕ → ℕ
Nat.add 3 : ℕ → ℕ
7
[11, 12, 13]
```

L'ultima riga dà la funzione `Nat.add 10` a `List.map`, che la applica a ogni elemento della lista. Una funzione è un termine come gli altri, quindi può essere un argomento e un risultato.

## Composizione e calcolo

La composizione $g \circ f$ di F1 è `g ∘ f` in Lean (si scrive `\circ`). È anch'essa una funzione, definita da `fun x => g (f x)`.

```lean
#eval ((fun (x : ℕ) => x + 1) ∘ (fun x => 2 * x)) 5
#reduce fun (f g : ℕ → ℕ) => g ∘ f
```

```text
11
fun f g x => g (f x)
```

Il comando `#eval` esegue un termine come programma e stampa il valore. Il comando `#reduce` calcola con il termine secondo le regole della logica e stampa il risultato come termine. La regola principale è la *riduzione beta*: un'applicazione `(fun x => t) a` si riduce a `t` con `a` al posto di `x`. Qui `#reduce` sviluppa `∘` e riduce l'applicazione, e si ferma a `fun f g x => g (f x)`, poiché non conosce `f` e `g`. I due comandi concordano sui numeri. Differiscono nel modo in cui ci arrivano, e la @sec:typ-defeq torna sul calcolo dentro la logica.

::: example ex:typ-two-ways (Una funzione di due argomenti, scritta in due modi)
La funzione che prende $a$ e $b$ e restituisce $a^2 + b$ si può scrivere con due variabili o con `fun` annidati.

```lean
def f2 (a b : ℕ) : ℕ := a ^ 2 + b
def f2' : ℕ → ℕ → ℕ := fun a => fun b => a ^ 2 + b
example : f2 = f2' := rfl
example : f2 3 = fun b => 9 + b := rfl
```

La terza riga dice che le due definizioni danno la stessa funzione, e `rfl` lo dimostra sviluppando entrambe. La quarta riga applica `f2` a un argomento e ottiene una funzione di `b`.
:::

La maggior parte delle funzioni in Lean calcola il proprio valore, e `#eval` le esegue come programmi. Mathlib ha anche funzioni che nessun programma calcola, come la scelta di una base o il limite di una successione. Sono costruite con un assioma, e Lean segna con la parola `noncomputable` le definizioni che lo usano. Il Capitolo 3 torna sugli assiomi.

::: check chk:typ-functions
1. Qual è il tipo di `fun (x : ℕ) (b : Bool) => if b then x else 0`?
2. Come legge Lean `f a b + c`, e come legge `α → β → γ`?
3. Che cosa stampa `#reduce (fun (f : ℕ → ℕ) => f (f 1)) (fun x => x + 3)`?
:::
