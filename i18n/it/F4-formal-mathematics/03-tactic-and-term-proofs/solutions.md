---
title: Soluzioni
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/solutions.md
source_hash: "6a4688ef"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:tac-state
1. Due: `?left : p` e `?right : q`, gli argomenti di `And.intro ?left ?right`. Ognuno ha il contesto `p q : Prop`, `hp : p`, `hq : q`, e Lean li mostra come `case left` e `case right`.
2. Un errore. `exact` agisce sull'obiettivo principale, che è `p`, e `hq` ha tipo `q`. Lean non cerca un altro obiettivo a cui `hq` si adatti.
3. L'enunciato è `∀ (p q : Prop), p → q → p ∧ q`, e il termine della dimostrazione è una funzione di `p`, `q`, `hp` e `hq`. Il contesto di un obiettivo elenca ogni nome che il termine può usare in quel punto, di qualsiasi tipo, quindi anche le variabili di tipo `Prop` ci sono.
:::

::: answer chk:tac-basic
1. Due obiettivi, `p` e `q`, in quest'ordine: `apply h` scrive `h ?m₁ ?m₂`.
2. Nulla. `use 3` lascia l'obiettivo `3 + 2 = 5`, e poi prova `rfl`, che lo chiude, dato che `3 + 2` si calcola in `5`.
3. `obtain ⟨hp, hq⟩ | hr := h`. La barra divide la `∨`, e le parentesi angolari dividono la `∧` nel caso sinistro.
:::

::: answer chk:tac-terms
1. `fun h => Or.inl h.1`.
2. Con il tipo atteso `∃ n : ℕ, n > 3`, è `Exists.intro x hx`, dove `hx : x > 3`: una dimostrazione. Con `{n : ℕ // n > 3}`, è `Subtype.mk x hx`: un numero naturale con una dimostrazione che è maggiore di $3$, un termine di un tipo in `Type`.
3. Dal tipo atteso. Lean elabora le parentesi angolari rispetto a `∃ z, x < z ∧ z < y`, con testimone `(x + y) / 2`. Quindi la seconda parte deve avere tipo `x < (x + y) / 2 ∧ (x + y) / 2 < y`, e il primo blocco `by` prende la sua metà sinistra.
:::

::: answer chk:tac-translate
1. In nessun punto. `assumption` ha provato le ipotesi e ha trovato `hp` per il primo obiettivo e `hq` per il secondo. Solo le ipotesi che ha trovato entrano nel termine.
2. Una ricerca richiede tempo, e Lean la rifà ogni volta che controlla il file. Il suggerimento nomina anche il lemma, così chi legge vede il motivo del passaggio. Inoltre una versione successiva di Mathlib potrebbe far trovare alla ricerca un altro lemma, o nessuno.
3. Gli obiettivi `p` e `r`, in quest'ordine. Le parentesi angolari stanno per `⟨?_, ⟨hq, ?_⟩⟩`.
:::

::: answer chk:tac-rewrite
1. Il `motive` è `fun _a => f _a = f (2 * a)`, e il nuovo obiettivo è `f (2 * a) = f (2 * a)`, che `rfl` chiude.
2. `rw [h]` cerca il membro sinistro `x` nell'obiettivo, e l'obiettivo non ha alcun `x`, quindi la riscrittura fallisce con un errore. `rw [← h]` riscrive `y` in `x`, e l'obiettivo diventa `x + 1 = 3`.
3. `a < d`. Un passaggio con `<` tra passaggi con `=` e `≤` rende la catena un `<`.
:::

::: answer chk:tac-structure
1. Con `have`, il fatto viene prima e l'uso viene dopo:

```lean
example (n : ℕ) (h : 3 ≤ n) : 9 ≤ n ^ 2 := by
  have h' : 3 * 3 ≤ n * n := Nat.mul_le_mul h h
  rw [sq]
  exact h'
```

2. `constructor <;> assumption` esegue `assumption` su ciascuno degli obiettivi che `constructor` ha prodotto. In `constructor; assumption` il `;` separa solo due tattiche, come una nuova riga, quindi `assumption` agisce sul primo obiettivo e il secondo resta aperto.
3. `h : Even ((2 * k + 1) ^ 2)`. Il pattern `rfl` ha messo `2 * k + 1` al posto di `n` in tutte le ipotesi e nell'obiettivo.
:::

::: answer chk:tac-kernel
1. La tattica costruisce un termine, e il kernel lo controlla quando la dichiarazione finisce. Il controllo fallisce, Lean segnala un errore sulla dichiarazione, e il teorema non entra nell'ambiente. Il difetto costa una dimostrazione fallita, non un teorema falso.
2. Un termine sbagliato può avere un tipo, ma quello sbagliato. Il termine di `Trust` è una dimostrazione di $p \to q \to q$, non di $p \to q \to r$. Un controllo che si limita a chiedere se il termine ha un tipo accetterebbe una dimostrazione di un altro enunciato.
3. No. `#print axioms` elenca gli assiomi di tutti i lemmi che la dimostrazione usa, e un lemma può usare la scelta dove esiste una dimostrazione costruttiva. `F4.prime_97` è un calcolo fatto con `decide`, ma il suo elenco contiene `Classical.choice`, che viene da lemmi di Mathlib sui numeri primi. L'elenco dice che cosa usa questa dimostrazione, non cosa ogni dimostrazione dell'enunciato deve usare.
:::

## Soluzioni

::: solution exr:tac-ten-facts
In modalità tattica:

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
  constructor
  · exact hq
  · exact hp
example (p q : Prop) (h : p ∧ q) : p := by
  obtain ⟨hp, _⟩ := h
  exact hp
example (p q : Prop) (hp : p) : p ∨ q := by
  left
  exact hp
example (p q : Prop) (h : p ∨ q) : q ∨ p := by
  rcases h with hp | hq
  · right
    exact hp
  · left
    exact hq
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := by
  intro hp
  exact h' (h hp)
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := by
  intro hp
  exact hnq (h hp)
example (p : Prop) (hp : p) : ¬¬p := by
  intro hnp
  exact hnp hp
example (p q : Prop) : p ∧ q ↔ q ∧ p := by
  constructor
  · rintro ⟨hp, hq⟩
    exact ⟨hq, hp⟩
  · rintro ⟨hq, hp⟩
    exact ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := by
  exact h 5
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n := by
  obtain ⟨n, _, hq⟩ := h
  exact ⟨n, hq⟩
```

Come termini:

```lean
example (p q : Prop) (hp : p) (hq : q) : q ∧ p := ⟨hq, hp⟩
example (p q : Prop) (h : p ∧ q) : p := h.1
example (p q : Prop) (hp : p) : p ∨ q := Or.inl hp
example (p q : Prop) (h : p ∨ q) : q ∨ p := h.elim Or.inr Or.inl
example (p q r : Prop) (h : p → q) (h' : q → r) : p → r := fun hp => h' (h hp)
example (p q : Prop) (h : p → q) (hnq : ¬q) : ¬p := fun hp => hnq (h hp)
example (p : Prop) (hp : p) : ¬¬p := fun hnp => hnp hp
example (p q : Prop) : p ∧ q ↔ q ∧ p :=
  ⟨fun ⟨hp, hq⟩ => ⟨hq, hp⟩, fun ⟨hq, hp⟩ => ⟨hp, hq⟩⟩
example (P : ℕ → Prop) (h : ∀ n, P n) : P 5 := h 5
example (P Q : ℕ → Prop) (h : ∃ n, P n ∧ Q n) : ∃ n, Q n :=
  let ⟨n, _, hq⟩ := h
  ⟨n, hq⟩
```

Il quarto termine usa `Or.elim` con le due iniezioni nell'altro ordine. Nell'ultimo termine, `let` con un pattern prende il posto di `obtain`.
:::

::: solution exr:tac-read-state
(a) La tattica `induction n with`, nel caso `succ k ih`. L'enunciato era `∀ n : ℕ, 2 ∣ n * (n + 1)`, e l'obiettivo è l'enunciato per `k + 1`. (b) Il tipo di `ih` è l'enunciato per `k`. È l'ipotesi induttiva: il passo del ricursore riceve la dimostrazione per `k` come argomento. (c) Un obiettivo, il caso `succ`. Il caso `zero` è chiuso, oppure sta nel proprio blocco di `induction n with`, e Lean mostra solo gli obiettivi del blocco in cui si trova il cursore. (d) Fallisce. Il tipo di `ih` riguarda `k * (k + 1)`, e l'obiettivo riguarda `(k + 1) * (k + 1 + 1)`, e i due tipi non sono uguali per definizione. Una dimostrazione scrive prima l'obiettivo come una somma:

```lean
example (n : ℕ) : 2 ∣ n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    have h : (k + 1) * (k + 1 + 1) = k * (k + 1) + 2 * (k + 1) := by ring
    rw [h]
    exact dvd_add ih (dvd_mul_right 2 _)
```
:::

::: solution exr:tac-intro-apply
```lean
theorem F4.ex_s (p q r : Prop) : (p → q → r) → (p → q) → p → r := by
  intro hpqr hpq hp
  apply hpqr
  · exact hp
  · apply hpq
    exact hp
#print F4.ex_s
theorem F4.ex_all (P Q : ℕ → Prop) (h : ∀ n, P n → Q n) (hP : ∀ n, P n) : ∀ n, Q n := by
  intro n
  apply h
  exact hP n
#print F4.ex_all
theorem F4.ex_neg (p q : Prop) (h : p → ¬q) : q → ¬p := by
  intro hq hp
  apply h hp
  exact hq
#print F4.ex_neg
```

```text
theorem F4.ex_s : ∀ (p q r : Prop), (p → q → r) → (p → q) → p → r :=
fun p q r hpqr hpq hp => hpqr hp (hpq hp)
theorem F4.ex_all : ∀ (P Q : ℕ → Prop), (∀ (n : ℕ), P n → Q n) → (∀ (n : ℕ), P n) → ∀ (n : ℕ), Q n :=
fun P Q h hP n => h n (hP n)
theorem F4.ex_neg : ∀ (p q : Prop), (p → ¬q) → q → ¬p :=
fun p q h hq hp => h hp hq
```

In `F4.ex_s`, `intro` ha scritto `fun hpqr hpq hp =>`, `apply hpqr` ha scritto `hpqr ?_ ?_`, il primo `exact` ha riempito il primo buco con `hp`, e `apply hpq` con il suo `exact` ha riempito il secondo buco con `hpq hp`. In `F4.ex_neg`, l'obiettivo `¬p` è `p → False`, quindi `intro` prende anche `hp`, e `apply h hp` scrive `h hp ?_`, con un buco di tipo `q`.
:::

::: solution exr:tac-rcases
```lean
example (P Q : ℕ → Prop) (h : ∃ x, P x ∧ Q x) : ∃ x, Q x ∧ P x := by
  obtain ⟨x, hp, hq⟩ := h
  exact ⟨x, hq, hp⟩
example (p q r : Prop) (h : (p ∧ q) ∨ (p ∧ r)) : p := by
  obtain ⟨hp, _⟩ | ⟨hp, _⟩ := h
  · exact hp
  · exact hp
example (h : ∃ n : ℕ, 0 < n ∧ n < 1) : False := by
  obtain ⟨n, h0, h1⟩ := h
  omega
```

Nell'ultima dimostrazione, `omega` scopre che nessun numero naturale $n$ ha $0 < n$ e $n < 1$. Il Capitolo 7 spiega come lo fa.
:::

::: solution exr:tac-show-term
Lean stampa questi cinque termini.

```text
Try this:
  [apply] exact And.casesOn h fun hp hq => ⟨hq, hp⟩
Try this:
  [apply] exact fun a => hq
Try this:
  [apply] exact Or.casesOn h (fun h1 => absurd h1 hp) fun h2 => h2
Try this:
  [apply] exact Eq.refl (n + 0)
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => b = _a) h)) (Eq.refl b)
```

(1) `obtain` ha scritto `And.casesOn h fun hp hq =>`, e `exact` ha scritto la coppia. (2) `intro _` ha scritto `fun a =>`, con un nome creato da Lean, e `exact` ha scritto `hq`. (3) `rcases` ha scritto `Or.casesOn h` e le due funzioni, e ogni `exact` ha scritto il corpo di una funzione. (4) `rfl` ha scritto `Eq.refl (n + 0)`: il kernel lo accetta perché `n + 0` si riduce a `n`. (5) `rw [h]` ha scritto tutto il termine. Il `motive` è `fun _a => b = _a`, e dopo la riscrittura l'obiettivo `b = b` è stato chiuso da `Eq.refl b`.
:::

::: solution exr:tac-calc
```lean
example (a b : ℝ) : (a + b) ^ 2 ≤ 2 * (a ^ 2 + b ^ 2) := by
  calc (a + b) ^ 2 = 2 * (a ^ 2 + b ^ 2) - (a - b) ^ 2 := by ring
    _ ≤ 2 * (a ^ 2 + b ^ 2) := by
      have h := sq_nonneg (a - b)
      linarith
example (a b : ℝ) (ha : 0 ≤ a) (h : a ≤ b) : a ^ 3 ≤ b ^ 3 := by
  have hb : 0 ≤ b := ha.trans h
  calc a ^ 3 = a * a * a := by ring
    _ ≤ b * b * b := by gcongr
    _ = b ^ 3 := by ring
```

Nella seconda dimostrazione, `gcongr` richiede $0 \le b$ e $0 \le b \cdot b$ per il passaggio, perché una moltiplicazione tra due disuguaglianze vale solo per fattori non negativi. Senza la riga `have hb`, lascia aperti questi due obiettivi collaterali.
:::

::: solution exr:tac-ext
```lean
example (f : ℕ → ℕ) (A B : Set ℕ) : f ⁻¹' (A ∩ B) = f ⁻¹' A ∩ f ⁻¹' B := by
  ext x
  constructor
  · rintro ⟨ha, hb⟩
    exact ⟨ha, hb⟩
  · rintro ⟨ha, hb⟩
    exact ⟨ha, hb⟩
```

Dopo `ext x`, l'obiettivo è `x ∈ f ⁻¹' (A ∩ B) ↔ x ∈ f ⁻¹' A ∩ f ⁻¹' B`. Entrambi i membri si sviluppano in `f x ∈ A ∧ f x ∈ B`, quindi le due direzioni hanno la stessa dimostrazione. La dimostrazione su carta di F1 ha le stesse due direzioni.
:::

::: solution exr:tac-rw-term
```lean
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 :=
  Eq.mpr (congrArg (fun x => x * 2 = b * 2) h) rfl
example (a b : ℕ) (h : a = b) : a * 2 = b * 2 := by
  show_term rw [h]
```

```text
Try this:
  [apply] exact Eq.mpr (id (congrArg (fun _a => _a * 2 = b * 2) h)) (Eq.refl (b * 2))
```

I due termini hanno lo stesso `motive`, con un nome diverso per la variabile. Il termine di `rw` ha un `id` in più, e chiude l'obiettivo `b * 2 = b * 2` con `Eq.refl (b * 2)` al posto di `rfl`.
:::

::: solution exr:tac-structure
```lean
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) := by
  obtain ⟨hp, hq | hr⟩ := h
  · left
    exact ⟨hp, hq⟩
  · right
    exact ⟨hp, hr⟩
example (p q r : Prop) (h : p ∧ (q ∨ r)) : (p ∧ q) ∨ (p ∧ r) :=
  match h with
  | ⟨hp, .inl hq⟩ => .inl ⟨hp, hq⟩
  | ⟨hp, .inr hr⟩ => .inr ⟨hp, hr⟩
```

I punti mostrano che `obtain` ha prodotto due obiettivi e che ogni caso ha una dimostrazione di due righe. Il `match` mostra gli stessi due casi come pattern.
:::

::: solution exr:tac-term-or-tactic
```lean
example (p q r : Prop) : (p ∧ q → r) → p → q → r := by
  intro h hp hq
  exact h ⟨hp, hq⟩
example (P : ℕ → Prop) (h : ∀ n, P n → P (n + 1)) (h0 : P 0) : P 2 :=
  h 1 (h 0 h0)
```

Il termine del primo enunciato è più breve, e dice tutta la dimostrazione su una riga: forma la coppia e le applica `h`. Il termine del secondo è anch'esso breve, ma chi legge deve trovare gli argomenti `1` e `0`, che `apply` ha trovato per unificazione. Per una catena lunga di passaggi simili, la dimostrazione con tattiche è più facile da leggere, perché ogni passaggio mostra il proprio obiettivo.
:::

::: hint exr:tac-push-neg
Dopo `push Not`, l'ipotesi è `y < x`. Applica `h` alla metà del divario, $(x - y)/2$.
:::

::: solution exr:tac-push-neg
Su carta: supponi $x > y$. Sia $\varepsilon = (x - y)/2 > 0$. Allora $x \le y + (x - y)/2$, quindi $x - y \le (x - y)/2$, e questo è falso per $x - y > 0$.

```lean
example (x y : ℝ) (h : ∀ ε > 0, x ≤ y + ε) : x ≤ y := by
  by_contra hxy
  push Not at hxy
  have h1 := h ((x - y) / 2) (by linarith)
  linarith
```

Il primo `linarith` dimostra $(x - y)/2 > 0$ da `hxy`, e il secondo trova la contraddizione in `hxy` e `h1`.
:::

::: solution exr:tac-odd-sum
```lean
theorem F4.odd_sum (n : ℕ) : ∑ i ∈ Finset.range n, (2 * i + 1) = n ^ 2 := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

L'albero ha la stessa forma della @fig:tac-goal-tree. `induction` produce due obiettivi. `simp` chiude il caso `zero`, dove la somma è vuota. Nel caso `succ`, la riscrittura trasforma l'obiettivo in `k ^ 2 + (2 * k + 1) = (k + 1) ^ 2`, e `ring` lo chiude.
:::

::: hint exr:tac-bernoulli
Nel passo, moltiplica l'ipotesi induttiva per $1 + x \ge 0$. Il termine aggiuntivo $k x^2$ non è negativo.
:::

::: solution exr:tac-bernoulli
```lean
theorem F4.bernoulli (x : ℝ) (hx : -1 ≤ x) (n : ℕ) : 1 + n * x ≤ (1 + x) ^ n := by
  induction n with
  | zero => simp
  | succ k ih =>
    have h1 : 0 ≤ 1 + x := by linarith
    have h2 : 0 ≤ (k : ℝ) * x ^ 2 := by positivity
    calc 1 + ((k + 1 : ℕ) : ℝ) * x ≤ (1 + k * x) * (1 + x) := by
          push_cast
          nlinarith
      _ ≤ (1 + x) ^ k * (1 + x) := by gcongr
      _ = (1 + x) ^ (k + 1) := by ring
```

Il primo passaggio è $1 + (k+1)x \le 1 + (k+1)x + kx^2 = (1 + kx)(1 + x)$. `push_cast` trasforma la conversione di `k + 1` in `k + 1` in `ℝ`, e `nlinarith` usa `h2`. Il secondo passaggio moltiplica `ih` per $1 + x$, e `gcongr` usa `h1` per l'obiettivo collaterale.
:::

::: solution exr:tac-axioms
```lean
#print axioms Nat.mul_comm
#print axioms Finset.sum_range_succ
#print axioms Nat.exists_infinite_primes
#print axioms funext
#print axioms Set.ext
```

```text
'Nat.mul_comm' does not depend on any axioms
'Finset.sum_range_succ' depends on axioms: [propext, Classical.choice, Quot.sound]
'Nat.exists_infinite_primes' depends on axioms: [propext, Classical.choice, Quot.sound]
'funext' depends on axioms: [Quot.sound]
'Set.ext' depends on axioms: [propext, Quot.sound]
```

`Nat.mul_comm` è una dimostrazione per induzione dalle definizioni, quindi non ha bisogno di alcun assioma. `funext` è un teorema in Lean, dimostrato da `Quot.sound`: una funzione è la stessa della sua classe rispetto alla relazione di uguaglianza dei valori. `Set.ext` usa `funext` per i predicati, e `propext` per rendere uguali due proposizioni equivalenti. Gli altri due usano lemmi di Mathlib che usano `Classical.choice` da qualche parte. Una dimostrazione di ciascuno senza scelta esiste, ma `#print axioms` mostra che cosa usa questa dimostrazione, come nel @chk:tac-kernel.
:::

::: hint exr:tac-diaconescu
Per (a), dividi sia `U u` sia `V v`. Se `u = True` e `v = False`, allora `u ≠ v`. In ciascuno degli altri casi, `p` vale. Per (b), dopo `U = V`, i due termini di `Classical.choose` differiscono solo in una dimostrazione, e due dimostrazioni di una stessa proposizione sono uguali.
:::

::: solution exr:tac-diaconescu
```lean
theorem F4.em' (p : Prop) : p ∨ ¬p := by
  let U (x : Prop) : Prop := x = True ∨ p
  let V (x : Prop) : Prop := x = False ∨ p
  have exU : ∃ x, U x := ⟨True, Or.inl rfl⟩
  have exV : ∃ x, V x := ⟨False, Or.inl rfl⟩
  have u_def : U (Classical.choose exU) := Classical.choose_spec exU
  have v_def : V (Classical.choose exV) := Classical.choose_spec exV
  have not_uv_or_p : Classical.choose exU ≠ Classical.choose exV ∨ p := by
    rcases u_def with hut | hp
    · rcases v_def with hvf | hp
      · left
        rw [hut, hvf]
        exact true_ne_false
      · exact Or.inr hp
    · exact Or.inr hp
  have p_implies_uv : p → Classical.choose exU = Classical.choose exV := by
    intro hp
    have hpred : U = V := by
      funext x
      exact propext ⟨fun _ => Or.inr hp, fun _ => Or.inr hp⟩
    have h₀ : ∀ eU eV, @Classical.choose _ U eU = @Classical.choose _ V eV := by
      rw [hpred]
      intros
      rfl
    exact h₀ _ _
  rcases not_uv_or_p with hne | hp
  · exact Or.inr (fun hp => hne (p_implies_uv hp))
  · exact Or.inl hp
#print axioms F4.em'
```

```text
'F4.em'' depends on axioms: [propext, Classical.choice, Quot.sound]
```

In (b), `rw [hpred]` trasforma `U` in `V` nell'enunciato `h₀`, che riguarda tutte le dimostrazioni `eU` e `eV`. Dopo di ciò, entrambi i membri sono `Classical.choose` di `V` con due dimostrazioni di `∃ x, V x`, e `rfl` chiude l'obiettivo per l'uguaglianza definizionale delle dimostrazioni. Per (c): se `u ≠ v`, allora `p` è falsa, perché `p` dà `u = v`. Anche la dimostrazione di `Classical.em` in Lean segue lo stesso schema.
:::

::: solution exr:tac-native-decide
```lean
theorem F4.prime_nd : Nat.Prime 1000003 := by native_decide
theorem F4.prime_nn : Nat.Prime 1000003 := by norm_num
#print axioms F4.prime_nd
#print axioms F4.prime_nn
```

```text
'F4.prime_nd' depends on axioms: [propext, Classical.choice, Quot.sound, F4.prime_nd._native.native_decide.ax_1_1]
'F4.prime_nn' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Con `decide`, Lean si ferma:

```text
error: maximum recursion depth has been reached
use `set_option maxRecDepth <num>` to increase limit
use `set_option diagnostics true` to get diagnostic information
```

`decide` chiede al kernel di ridurre il test di primalità a `true` con le sue regole di uguaglianza definizionale. Il test prova molti divisori uno alla volta. Ogni passaggio è lento sui termini del kernel, e la riduzione supera il limite di ricorsione. `native_decide` compila il test in codice macchina e lo esegue. Il kernel non può controllare quell'esecuzione: vede solo un nuovo assioma, qui `F4.prime_nd._native.native_decide.ax_1_1`, che dice che il test ha dato `true`. Per accettare la dimostrazione devi fidarti del compilatore di Lean, del codice che chiama, e della macchina. `norm_num` costruisce una dimostrazione a partire da lemmi di Mathlib e piccoli passi di aritmetica, e il kernel la controlla tutta. Perciò il suo elenco contiene solo i tre assiomi abituali.
:::

::: solution exr:tac-goal-engine
La tattica cerca nelle ipotesi dall'ultima alla prima, come fa `assumption` in Lean.

```go file=examples/F4/goals/goals.go region=assumption
// Assumption closes the first goal with a hypothesis whose type is the
// target. It searches the context from the last hypothesis to the first.
func (s *State) Assumption() error {
    g, err := s.first()
    if err != nil {
        return err
    }
    for i := len(g.Hyps) - 1; i >= 0; i-- {
        if stlc.Equal(g.Hyps[i].Type, g.Target) {
            s.fill[g.Hole] = stlc.Var(g.Hyps[i].Name)
            s.Goals = s.Goals[1:]
            return nil
        }
    }
    return fmt.Errorf("assumption: no hypothesis has type %s", g.Target)
}
```

```go file=examples/F4/goals/goals_test.go region=assumption-run
target := stlc.Arrow(stlc.Prod(p, q), stlc.Arrow(p, p))
s := Start(target)
s.Intro("h")
s.Intro("hp")
err := s.Assumption()
term, _ := s.Term()
a, _ := stlc.Check(stlc.Context{}, term)
fmt.Println(err, Show(term), stlc.Equal(a, target))
```

```text
<nil> fun h => fun hp => hp true
```

Il motore non ha bisogno di una dimostrazione che `Assumption` sia corretta, perché l'ultimo passaggio controlla il termine con `stlc.Check`. Se `Assumption` mettesse un nome sbagliato nel buco, il controllo fallirebbe o darebbe un altro tipo, come nel test `trust` della @sec:tac-kernel.
:::
