---
title: I sistemi numerici in Lean
source: content/F1-proofs/11-n-to-q/07-numbers-in-lean.md
source_hash: "8bafad73"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce in Lean una copia dei numeri naturali, definisce su di essa l'addizione per ricorsione e dimostra due regole della @sec:nat-arithmetic. Poi mostra come Mathlib conserva i numeri razionali, ed enuncia e dimostra la lacuna della @prop:rationals-gap. Come nella @sec:cardinality-in-lean, puoi leggere la sezione senza eseguire Lean. Tutti i listati sono stati verificati con Lean 4 e Mathlib.

## Un sistema di Peano come tipo induttivo

Lean ha i suoi numeri naturali, il tipo `ℕ` della @sec:induction-in-lean. Per vedere gli assiomi all'opera, facciamo una copia di questo tipo sotto un nuovo nome, e non usiamo nulla che Lean sappia su `ℕ`:

```lean
inductive MyNat where
  | zero : MyNat
  | succ (n : MyNat) : MyNat
  deriving Repr
```

La parola `inductive` dice che gli elementi di `MyNat` sono esattamente quelli che le due righe costruiscono: `zero` e `succ n` per ogni elemento `n`. Quindi gli elementi sono `zero`, `succ zero`, `succ (succ zero)` e così via. La riga `deriving Repr` permette a Lean di stampare gli elementi.

Il tipo `MyNat` con l'inizio `zero` e il passo `succ` è un sistema di Peano (@def:peano-system), e Lean dimostra i tre assiomi dalla definizione. Due costruttori diversi danno elementi diversi, quindi `succ n ≠ zero`: questo è l'assioma 2. Ogni costruttore è iniettivo, e Lean dà il nome `MyNat.succ.inj` al lemma: questo è l'assioma 1. E Lean crea un principio di induzione `MyNat.rec`, che la tattica `induction` usa: questo è l'assioma 3. In Lean gli assiomi non si suppongono. Vengono con la definizione del tipo.

## Definizioni per ricorsione

Il teorema di ricorsione (@thm:recursion-theorem) è anch'esso integrato. Una funzione su `MyNat` può essere definita con una riga per `zero` e una riga per `succ n` che usa il valore in `n`. Ecco l'addizione, con le due regole dell'@eq:nq-add:

```lean
namespace MyNat

def add : MyNat → MyNat → MyNat
  | m, zero => m
  | m, succ n => succ (add m n)

def toNat : MyNat → Nat
  | zero => 0
  | succ n => toNat n + 1

#eval add (succ (succ zero)) (succ zero)
-- MyNat.succ (MyNat.succ (MyNat.succ (MyNat.zero)))
#eval toNat (add (succ (succ zero)) (succ zero))   -- 3
```

La riga `namespace MyNat` mette i nomi che seguono sotto `MyNat`, così che `add` abbia il nome completo `MyNat.add`, e non entri in conflitto con l'addizione di Lean. La funzione `toNat` trasforma un elemento di `MyNat` in un numero usuale, così che possiamo leggere il risultato: $2 + 1 = 3$. Lean controlla che ogni chiamata ricorsiva sia su un argomento più piccolo, qui `n` invece di `succ n`. Poi trasforma le due righe in un uso di `MyNat.rec`, che gioca il ruolo del teorema di ricorsione.

## Dimostrazioni per induzione

Le regole dell'@eq:nq-add valgono per definizione, quindi Lean le dimostra con `rfl`, che controlla che entrambi i membri calcolino la stessa cosa. Le regole del @lem:nq-add-left e della @prop:nat-add-comm richiedono induzione:

```lean
theorem add_zero (m : MyNat) : add m zero = m := rfl

theorem add_succ (m n : MyNat) : add m (succ n) = succ (add m n) := rfl

theorem zero_add (n : MyNat) : add zero n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih]

theorem succ_add (m n : MyNat) : add (succ m) n = succ (add m n) := by
  induction n with
  | zero => rfl
  | succ k ih => rw [add_succ, ih, add_succ]

theorem add_comm (m n : MyNat) : add m n = add n m := by
  induction n with
  | zero => rw [add_zero, zero_add]
  | succ k ih => rw [add_succ, succ_add, ih]
```

Ogni dimostrazione è la dimostrazione del testo. La tattica `induction n with` suddivide l'obiettivo nel caso base `zero` e nel passo `succ k`, dove `ih` è l'ipotesi induttiva per `k`. La tattica `rw` riscrive l'obiettivo con un'equazione, da sinistra a destra. In `zero_add`, il passo ha obiettivo `add zero (succ k) = succ k`. La riscrittura con `add_succ` lo trasforma in `succ (add zero k) = succ k`, e la riscrittura con `ih : add zero k = k` lo trasforma in `succ k = succ k`, che `rw` chiude da solo. In `add_comm`, il passo usa l'@eq:nq-add, il punto 2 del @lem:nq-add-left e l'ipotesi induttiva, nell'ordine della dimostrazione della @prop:nat-add-comm.

La moltiplicazione segue nello stesso modo, con le regole dell'@eq:nq-mul:

```lean
def mul : MyNat → MyNat → MyNat
  | _, zero => zero
  | m, succ n => add (mul m n) m

theorem zero_mul (n : MyNat) : mul zero n = zero := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul zero k) zero = zero
    rw [ih]
    rfl

end MyNat
```

La riga `show` scrive l'obiettivo nella forma che dà la definizione di `mul`, così che la riscrittura con `ih` possa trovare `mul zero k`. Gli esercizi proseguono con l'associatività, la regola $s(m) \cdot n = mn + n$ e la cancellazione. Il Natural Number Game dimostra in questo modo tutte le regole della @sec:nat-arithmetic, un livello alla volta [@buzzard2023].

## I numeri razionali in Mathlib

Mathlib non costruisce `ℚ` come insieme quoziente. Usa invece la @prop:nq-lowest-terms: un numero razionale è una struttura con un numeratore `num : ℤ`, un denominatore `den : ℕ`, una dimostrazione che `den ≠ 0` e una dimostrazione che `num` e `den` non hanno fattori comuni. Ogni classe di coppie della @def:rat-pair ha esattamente un rappresentante di questo tipo, quindi le due descrizioni danno gli stessi numeri. La forma ridotta rende facile verificare l'uguaglianza: due razionali sono uguali quando lo sono i loro numeratori e i loro denominatori. Il prezzo è che ogni operazione deve ridurre il risultato:

```lean
#eval (1 : ℚ) / 3 + 1 / 6      -- 1 / 2
#eval ((6 : ℚ) / 8).num        -- 3
#eval ((6 : ℚ) / 8).den        -- 4

example : (2 : ℚ) / 4 = 1 / 2 := by norm_num
```

La tattica `norm_num` calcola con i numerali e dimostra l'equazione. Mathlib invece costruisce i numeri reali come quoziente: un numero reale è una classe di successioni di Cauchy di razionali, come nella @sec:reals-preview.

## La lacuna in Lean

Ecco la @prop:rationals-gap in Lean. L'enunciato `IsLUB S b` dice che `b` è un estremo superiore dell'insieme `S`. Il primo teorema è il @thm:no-rational-square-two, preso da `irrational_sqrt_two` di Mathlib.

```lean
theorem no_rat_sq_two (q : ℚ) : q * q ≠ 2 := by
  intro h
  apply irrational_sqrt_two
  refine ⟨|q|, ?_⟩
  have h2 : (q : ℝ) * q = 2 := by exact_mod_cast h
  rw [Rat.cast_abs, ← Real.sqrt_mul_self_eq_abs, h2]

theorem rationals_gap : ¬ ∃ b : ℚ, IsLUB {q : ℚ | q * q < 2} b := by
  rintro ⟨b, hub, hlub⟩
  have h1 : (1 : ℚ) ≤ b := hub (show (1 : ℚ) * 1 < 2 by norm_num)
  have hb : 0 < b := by linarith
  rcases lt_trichotomy (b * b) 2 with h | h | h
  · -- b is in the set, and 4b/(b^2+2) is a larger element
    have hd : 0 < b * b + 2 := by positivity
    have hp : 4 * b / (b * b + 2) * (4 * b / (b * b + 2)) < 2 := by
      rw [div_mul_div_comm, div_lt_iff₀ (by positivity)]
      nlinarith [mul_pos (sub_pos.mpr h) (sub_pos.mpr h)]
    have hle := hub hp
    rw [div_le_iff₀ hd] at hle
    nlinarith [mul_pos hb (sub_pos.mpr h)]
  · exact no_rat_sq_two b h
  · -- (b^2+2)/(2b) is a smaller upper bound
    have hc0 : 0 < (b * b + 2) / (2 * b) := by positivity
    have hc2 : 2 < (b * b + 2) / (2 * b) * ((b * b + 2) / (2 * b)) := by
      rw [div_mul_div_comm, lt_div_iff₀ (by positivity)]
      nlinarith [mul_pos (sub_pos.mpr h) (sub_pos.mpr h)]
    have hc : (b * b + 2) / (2 * b) ∈ upperBounds {q : ℚ | q * q < 2} := by
      intro q hq
      simp only [Set.mem_ofPred_eq] at hq
      by_contra hqc
      push Not at hqc
      have := mul_lt_mul'' hqc hqc hc0.le hc0.le
      linarith
    have hbc := hlub hc
    rw [le_div_iff₀ (by positivity)] at hbc
    nlinarith
```

La dimostrazione `no_rat_sq_two` trasforma un razionale $q$ con $q^2 = 2$ nell'enunciato che $\sqrt2 = \lvert q \rvert$ è razionale, che Mathlib confuta. La dimostrazione `rationals_gap` segue la dimostrazione del testo. Suppone l'esistenza di un estremo superiore `b`, con `hub` che dice che `b` è un maggiorante e `hlub` che dice che è il minore. Poiché $1$ sta nell'insieme, $b \geq 1 > 0$. La tattica `rcases lt_trichotomy` suddivide nei tre casi $b^2 < 2$, $b^2 = 2$ e $b^2 > 2$.

- Se $b^2 < 2$, il numero $\frac{4b}{b^2 + 2}$ del punto 2 sta nell'insieme, quindi è al massimo $b$, e `nlinarith` trova la contraddizione con $b^2 < 2$.
- Il caso $b^2 = 2$ è escluso da `no_rat_sq_two`.
- Se $b^2 > 2$, il numero $c = N(b) = \frac{b^2 + 2}{2b}$ del punto 3 è un maggiorante, quindi $b \leq c$ per `hlub`, e `nlinarith` trova la contraddizione con $c < b$.

Le tattiche `positivity`, `linarith` e `nlinarith` dimostrano i passi di algebra: `positivity` mostra che un'espressione è positiva, `linarith` combina disuguaglianze lineari, e `nlinarith` moltiplica anche le ipotesi tra loro. I lemmi `div_lt_iff₀` e i suoi simili eliminano i denominatori. Il lavoro che il testo fa a mano con l'@eq:nq-newton, le tattiche lo fanno per ricerca.

::: check chk:nq-lean
1. Quale dei tre assiomi di Peano esprime il lemma `MyNat.succ.inj`?
2. Nella dimostrazione `succ_add`, qual è l'obiettivo nel passo `succ k` prima della prima riscrittura?
3. Che cosa stampa `#eval ((10 : ℚ) / (-4)).den`, e perché non è $-4$?
:::
