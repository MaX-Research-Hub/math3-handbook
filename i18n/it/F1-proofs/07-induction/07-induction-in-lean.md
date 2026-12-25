---
title: Induzione in Lean
source: content/F1-proofs/07-induction/07-induction-in-lean.md
source_hash: "d38bc82b"
translator: agent
reviewed_by: ""
---

Questa sezione presenta due dimostrazioni del capitolo in Lean: la somma di Gauss e la somma dei numeri dispari. Come nella @sec:functions-in-lean, non è necessario eseguire Lean per leggerla. Lo scopo è che tu veda il caso base e il passo induttivo in una forma che una macchina verifica. Impari anche la forma dei due obiettivi che Lean ti dà.

## I numeri naturali in Lean

Lean definisce i numeri naturali come nella @def:natural-numbers, mediante lo zero e il successore:

```lean
inductive Nat where
  | zero : Nat
  | succ (n : Nat) : Nat
```

Cioè: un numero naturale è oppure `zero`, oppure `succ n` per un numero naturale `n`, e non ce ne sono altri. Lean scrive `ℕ` per `Nat`, `0` per `zero` e `n + 1` per `succ n`. Le parole «non ce ne sono altri» sono l'assioma di induzione. Da questa definizione Lean ricava da sé un principio di induzione, `Nat.rec`, e accetta definizioni per ricorsione su `ℕ`.

## Una somma definita per ricorsione

Ecco la somma $0 + 1 + \dots + n$, definita per ricorsione come nella @def:sum-notation:

```lean
def sumTo : ℕ → ℕ
  | 0 => 0
  | n + 1 => sumTo n + (n + 1)

#eval sumTo 100   -- 5050
```

Le due righe con `|` sono le due equazioni della ricorsione: il valore in 0, e il valore in $n + 1$ a partire dal valore in $n$. Lean verifica che ogni chiamata di `sumTo` a destra sia su un numero più piccolo, quindi la definizione fissa un'unica funzione, come afferma la @prop:recursion-unique. Il comando `#eval` calcola il valore 5050 della storia della @sec:induction-proofs.

## La tattica induction

Ora la somma di Gauss, la @prop:gauss-sum, per questa funzione. La enunciamo senza divisione, come $2 \cdot \operatorname{sumTo}(n) = n(n + 1)$, poiché la divisione in `ℕ` arrotonda per difetto:

```lean
theorem two_mul_sumTo (n : ℕ) : 2 * sumTo n = n * (n + 1) := by
  induction n with
  | zero => rfl
  | succ k ih =>
    rw [sumTo, mul_add, ih]
    ring
```

La tattica `induction n` applica il @thm:induction all'obiettivo. Lascia due obiettivi, uno per ogni riga della definizione di `ℕ`.

- L'obiettivo `zero` è il caso base: `2 * sumTo 0 = 0 * (0 + 1)`. Entrambi i membri valgono 0, e `rfl` (da «riflessività») verifica che sono uguali calcolandoli.
- L'obiettivo `succ k ih` è il passo induttivo. Lean gli dà un numero `k` e l'ipotesi induttiva `ih : 2 * sumTo k = k * (k + 1)`. L'obiettivo è `2 * sumTo (k + 1) = (k + 1) * (k + 1 + 1)`.

I nomi `k` e `ih` dopo `succ` sono una nostra scelta. Svolgono il ruolo di «sia $k \in \mathbb{N}$ e supponiamo $P(k)$» nello schema della @sec:induction-proofs.

Nel passo induttivo, `rw [sumTo]` riscrive `sumTo (k + 1)` mediante la seconda equazione della definizione, quindi l'obiettivo diventa `2 * (sumTo k + (k + 1)) = ...`. Poi `mul_add` sviluppa la parentesi, ottenendo `2 * sumTo k + 2 * (k + 1)`. Ora `rw [ih]` usa l'ipotesi induttiva e sostituisce `2 * sumTo k` con `k * (k + 1)`. Ciò che resta è l'equazione
$$ k(k + 1) + 2(k + 1) = (k + 1)(k + 2) , $$
che è algebra elementare. La tattica `ring` dimostra le equazioni che seguono dalle regole di un anello commutativo, e chiude l'obiettivo. Questa è la catena di passi della dimostrazione della @prop:gauss-sum.

## Somme in Mathlib

Mathlib scrive la somma $\sum_{i=0}^{n-1} f(i)$ come `∑ i ∈ Finset.range n, f i`. Qui `Finset.range n` è l'insieme finito $\{0, 1, \dots, n - 1\}$, con $n$ elementi. Il lemma `Finset.sum_range_succ` è la regola ricorsiva della @def:sum-notation:
$$ \sum_{i=0}^{n} f(i) = \left( \sum_{i=0}^{n-1} f(i) \right) + f(n) . $$
Con esso, la dimostrazione della somma di Gauss per la somma di Mathlib ha la stessa forma:

```lean
theorem gauss_sum (n : ℕ) :
    2 * (∑ i ∈ Finset.range (n + 1), i) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

Il caso base ora è `2 * (∑ i ∈ Finset.range 1, i) = 0 * (0 + 1)`, e la tattica `simp` semplifica entrambi i membri a 0. La somma dei numeri dispari, l'@ex:ind-odd-sum, è la stessa dimostrazione con un termine diverso:

```lean
theorem odd_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Qui la somma ha $n$ termini, $1 + 3 + \dots + (2n - 1)$, quindi l'enunciato non richiede di spostare gli indici di uno. Nel passo induttivo, dopo le due riscritture l'obiettivo è $k^2 + (2k + 1) = (k + 1)^2$, e `ring` lo dimostra.

Mathlib contiene molti dei risultati di questo capitolo con nomi loro. La somma di Gauss è `Finset.sum_range_id_mul_two`, nella forma $(\sum_{i < n} i) \cdot 2 = n(n - 1)$; la somma geometrica della @prop:finite-geometric-sum è `geom_sum_eq`; il teorema del binomio è `add_pow`. Il fattoriale, i numeri di Fibonacci e i coefficienti binomiali sono `Nat.factorial`, `Nat.fib` e `Nat.choose`. Mathlib definisce `Nat.choose` mediante la regola di Pascal, come fa la @def:binomial-coefficient, e la regola di Pascal è il lemma `Nat.choose_succ_succ`. L'induzione a partire da un numero iniziale $m$, come nel @cor:ind-start-at-m, è `Nat.le_induction`, e l'induzione forte è `Nat.strong_induction_on`. Il minimo elemento del @thm:well-ordering, per una proprietà soddisfatta da almeno un numero naturale, è `Nat.find`.

::: check chk:ind-lean
1. Quali sono i due obiettivi che `induction n` lascia per l'enunciato `P n`?
2. Nella dimostrazione `two_mul_sumTo`, che cosa dice l'obiettivo dopo `rw [sumTo, mul_add, ih]`?
3. Perché l'enunciato di `two_mul_sumTo` usa $2 \cdot \operatorname{sumTo}(n)$ e non $\operatorname{sumTo}(n) = n(n + 1)/2$?
:::
