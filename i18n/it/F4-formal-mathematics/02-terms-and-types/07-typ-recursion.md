---
title: Ricorsione e induzione
source: content/F4-formal-mathematics/02-terms-and-types/07-typ-recursion.md
source_hash: "57527801"
translator: agent
reviewed_by: ""
---

Una funzione su `ℕ` definita con un caso per `0` e uno per `n + 1` è una ricorsione: il caso per `n + 1` usa il valore in `n`. F1 ha dimostrato che una definizione di questo tipo determina esattamente una funzione (il @thm:recursion-theorem). In Lean il teorema è integrato in ogni tipo induttivo, come suo ricursore. Questa sezione presenta il ricursore e ci trova dentro l'induzione.

## Ricorsione strutturale

Il fattoriale ha un caso per ogni costruttore di `ℕ`.

```lean
def F4.fact : ℕ → ℕ
  | 0 => 1
  | n + 1 => (n + 1) * F4.fact n

#eval F4.fact 4
```

```text
24
```

La chiamata `F4.fact n` nel secondo caso è su `n`, che è un argomento del costruttore `succ` nello schema `n + 1`. Una ricorsione in cui ogni chiamata è su un argomento del costruttore è una **ricorsione strutturale**. Finisce sempre, perché ogni chiamata scende di un costruttore nell'albero dell'argomento, e l'albero è finito. La @fig:typ-recursor-flow segue il calcolo di `F4.fact 4`.

::: figure fig:typ-recursor-flow {fig=f4-typ-recursor-flow width=1.0}
Il calcolo di `F4.fact 4`. Scendendo, ogni passo usa il caso `n + 1` e chiede il valore in `n`, finché il caso `0` restituisce `1`. Salendo, ogni passo moltiplica: `1`, `1`, `2`, `6`, `24`.
:::

Anche le funzioni `BTree.sum` e `BTree.mirror` della @sec:typ-inductive sono strutturali: ciascuna si chiama su sottoalberi `l` e `r`, che sono argomenti del costruttore `node`.

## Il ricursore

Per ogni tipo induttivo, Lean costruisce una funzione, il ricursore, dalla quale si costruisce ogni ricorsione strutturale sul tipo. Per `ℕ` è `Nat.rec`.

```lean
#check @Nat.rec
```

```text
@Nat.rec : {motive : ℕ → Sort u_1} → motive Nat.zero → ((n : ℕ) → motive n → motive n.succ) → (t : ℕ) → motive t
```

::: definition def:typ-recursor (Ricursore) {lean="none: Lean makes a recursor for each inductive type, and no one declaration defines the notion"}
Il **ricursore** di un tipo induttivo $T$ prende una famiglia di tipi `motive : T → Sort u` e una funzione per ogni costruttore. La funzione associata a un costruttore dà un valore di `motive` in un termine costruito con quel costruttore, a partire dai valori negli argomenti in $T$. Restituisce una funzione dipendente `(t : T) → motive t`. Su un termine costruito con un costruttore, calcola tramite la funzione data per quel costruttore.
:::

Per `ℕ`, il ricursore prende un valore `z` in `0` e un passo `s`, e restituisce la funzione `f` con `f 0 = z` e `f (n + 1) = s n (f n)`. Queste due equazioni valgono per calcolo. Quando `motive` non dipende da `n`, è un tipo `α`, e si ottiene il teorema di ricorsione di F1, con un passo che può vedere anche `n`.

::: theorem thm:typ-nat-rec (Il ricursore di ℕ)
Sia `α` un tipo, `z : α` e `s : ℕ → α → α`. La funzione `f = Nat.rec z s` soddisfa `f 0 = z` e `f (n + 1) = s n (f n)` per ogni `n`. Ogni funzione `g : ℕ → α` con `g 0 = z` e `g (n + 1) = s n (g n)` per ogni `n` è uguale a `f`.
:::

::: proof
Le due equazioni valgono per calcolo, quindi `rfl` le dimostra. Per l'unicità, dimostra `g n = f n` per ogni `n` per induzione su `n`. In `0` entrambi i membri sono `z`. Se `g k = f k`, allora `g (k + 1) = s k (g k) = s k (f k) = f (k + 1)`. A questo punto `funext` trasforma l'uguaglianza in ogni `n` nell'uguaglianza delle funzioni.

```lean
theorem F4.nat_rec_unique {α : Type} (z : α) (s : ℕ → α → α)
    (g : ℕ → α) (h0 : g 0 = z) (hs : ∀ n, g (n + 1) = s n (g n)) :
    g = fun n => Nat.rec (motive := fun _ => α) z s n := by
  funext n
  induction n with
  | zero => exact h0
  | succ k ih => exact (hs k).trans (congrArg (s k) ih)
```
:::

Il fattoriale è `Nat.rec 1 (fun n r => (n + 1) * r)`. Lean costruisce la definizione di `F4.fact` a partire dai due casi, tramite il ricursore, con qualche passaggio intermedio. Una definizione tramite ricursore è breve da scrivere, ma difficile da leggere; le equazioni sono facili da leggere. Ecco perché scrivi tu i casi ed è Lean a scrivere il ricursore.

## L'induzione è ricorsione in Prop

Prendi come `motive` una famiglia i cui valori sono enunciati: `motive = P` con `P : ℕ → Prop`. Allora `Nat.rec` prende una dimostrazione di `P 0` e, per ogni `n`, una funzione da una dimostrazione di `P n` a una dimostrazione di `P (n + 1)`. Restituisce una dimostrazione di `P n` per ogni `n`. Questo è il principio di induzione di F1, Capitolo 7.

```lean
theorem F4.induction (P : ℕ → Prop) (h0 : P 0)
    (hs : ∀ n, P n → P (n + 1)) : ∀ n, P n :=
  fun n => Nat.rec (motive := P) h0 hs n
```

Quindi una dimostrazione per induzione è una ricorsione i cui valori sono dimostrazioni. La tattica `induction` di F1 costruisce questo termine: il suo caso `zero` dà il primo argomento e il suo caso `succ` dà il passo, con `ih` come valore in `k`. Ogni tipo induttivo ha il proprio principio di induzione nello stesso modo. Il ricursore di `BTree` è un'induzione sugli alberi. Ha un caso per `leaf` e un caso per `node` con due ipotesi, una per ciascun sottoalbero.

## Ricorsione per una misura

Non tutte le ricorsioni scendono di un costruttore. L'algoritmo di Euclide si chiama su `n % m`, che è più piccolo di `m` ma non ne è una parte. Lean chiede allora una misura, un numero naturale che decresce a ogni chiamata, e una dimostrazione che decresce davvero.

```lean
def F4.gcd : ℕ → ℕ → ℕ
  | 0, n => n
  | m + 1, n => F4.gcd (n % (m + 1)) (m + 1)
termination_by m _ => m
decreasing_by exact Nat.mod_lt _ (Nat.succ_pos m)

#eval F4.gcd 84 36
```

```text
12
```

La riga `termination_by` indica la misura, il primo argomento. La riga `decreasing_by` dimostra che il primo argomento della chiamata, `n % (m + 1)`, è minore di `m + 1`. Lean costruisce allora la funzione tramite una ricorsione sulla misura, che in fondo è una ricorsione strutturale. Senza una misura che Lean trovi o che tu dia, Lean rifiuta la definizione: una funzione di Lean deve terminare su ogni argomento, altrimenti si potrebbe dimostrare `False`. L'@exr:typ-ackermann richiede una misura di due numeri, ordinata rispetto al primo e poi al secondo.

::: check chk:typ-recursion
1. Su quali argomenti di `BTree.node l a r` una ricorsione strutturale su `BTree` può chiamare sé stessa?
2. Scrivi `motive` e i due argomenti di `Nat.rec` per la funzione $n \mapsto 2^n$.
3. Perché ogni funzione di Lean deve terminare su ogni argomento?
:::
