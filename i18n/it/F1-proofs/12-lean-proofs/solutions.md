---
title: Soluzioni
source: content/F1-proofs/12-lean-proofs/solutions.md
source_hash: "c7708aee"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lp-read
1. Per ogni $f \colon A \to B$ e $g \colon B \to C$: se $\forall y \in B \; \exists x \in A \; f(x) = y$ e $\forall z \in C \; \exists y \in B \; g(y) = z$, allora $\forall z \in C \; \exists x \in A \; g(f(x)) = z$.
2. «Supponiamo che $p \leq n$» la apre, «il che è impossibile per un primo» la chiude, e «Quindi $p > n$» enuncia ciò che ha dimostrato.
3. $m = 6! + 1 = 721 = 7 \cdot 103$. Il divisore primo minore è $p = 7 > 6$; la dimostrazione funziona anche con $p = 103$.
:::

::: answer chk:lp-write
1. «Sia $n$ dispari. Allora $n = 2k + 1$ per un intero $k$. Perciò $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, e $2k^2 + 2k$ è un intero, quindi $n^2$ è dispari.»
2. «Supponiamo che» (con «per assurdo») la annuncia, e «questo contraddice» la chiude.
3. La terza frase: «Poiché $f$ è suriettiva, esiste $x \in A$ con $f(x) = y$.»
:::

::: answer chk:lp-faults
1. Dimostra il viceversa: «se $n$ è pari, allora $n^2$ è pari». L'enunciato richiede il contronominale: se $n$ è dispari, allora $n^2$ è dispari.
2. Il primo 2 è pari. La dimostrazione dimentica che il divisore 2 di $2k$ può essere il numero stesso.
3. La prima è vera: prendi $\delta = \varepsilon / 2$. La seconda è falsa: per ogni $\delta > 0$, la scelta $\varepsilon = \delta$ non funziona.
:::

::: answer chk:lp-lean
1. L'obiettivo è `x ∈ A ∩ B`, con `hA : x ∈ A` e `hB : x ∈ B` nel contesto.
2. Dopo `rw [hk]` non cambia nulla, poiché `b` non compare nell'obiettivo `c = a * (k * l)`, e `rw` fallisce quando non trova nulla da riscrivere. Prima `hl` deve portare `b` nell'obiettivo.
3. `use 3`.
:::

::: answer chk:lp-find
1. `mul_comm` e `le_of_lt`.
2. Il suo enunciato è `Nat.succ_le_of_lt : n < m → n.succ ≤ m`: se $n < m$, allora $n + 1 \leq m$.
3. Cambia l'obiettivo: dimostra un enunciato più generale, oppure dividi l'obiettivo in parti con `constructor` o `have`. Prova `apply?`, che elenca i lemmi che lasciano nuovi obiettivi. Cerca nella documentazione, su Loogle o LeanSearch per la forma dell'enunciato. Se Mathlib non ha il lemma, dimostralo tu come un `theorem` a parte.
:::

::: answer chk:lp-checks
1. No. Per $n = 0$, `0 - 1` è `0` in `ℕ`, e `0 < 0` è falso. Un enunciato corretto è `∀ n : ℕ, 0 < n → n - 1 < n`, che `omega` dimostra.
2. Per esempio `theorem all_primes_odd : ∃ p : ℕ, p.Prime ∧ p % 2 = 1 := ⟨3, by norm_num⟩`. Dice che qualche primo è dispari, non che lo siano tutti.
3. Il numero 1. Il numero 0 non è accettato: 2 divide 0, e 2 non è né 1 né 0.
:::

## Soluzioni

::: solution exr:lp-find-goal
1. Siano $a, b \in \mathbb{Z}$ con $a \mid b$. Allora $a^2 \mid b^2$. Una dimostrazione diretta. Prima frase: «Sia $a \mid b$, cioè $b = ak$ con $k \in \mathbb{Z}$.» Ultima frase: «Quindi $b^2 = a^2 k^2$, e $a^2 \mid b^2$.»
2. Sia $f(x) = 3x - 7$. Allora $f$ è iniettiva e suriettiva. Due dimostrazioni dirette, oppure una dimostrazione con l'inversa $g(y) = (y + 7)/3$. Prima frase: «Mostriamo che $g(y) = (y + 7)/3$ è un'inversa di $f$.» Ultima: «Quindi $f$ ha un'inversa, e $f$ è una biiezione.»
3. Sia $n \geq 1$. Allora $1 + 3 + \dots + (2n - 1) = n^2$. Induzione su $n$. Prima: «Usiamo l'induzione su $n$, partendo da $n = 1$.» Ultima: «Per induzione, la formula vale per ogni $n \geq 1$.»
4. Non esiste un $m$ pari con $m \geq n$ per ogni $n$ pari. Una dimostrazione per assurdo. Prima: «Supponiamo che $m$ sia il più grande numero pari.» Ultima: «Ciò contraddice la scelta di $m$, poiché $m + 2$ è pari e maggiore.»
:::

::: solution exr:lp-find-fault
1. La dimostrazione dimostra il viceversa, «se $n$ è dispari, allora $n^2$ è dispari». L'affermazione è vera: il suo contronominale, «se $n$ è pari, allora $n^2$ è pari», ha una dimostrazione diretta.
2. «Togliere $A$» non è una regola per le unioni; cancella come se $\cup$ fosse $+$. L'affermazione è falsa: $A = \{1\}$, $B = \{1\}$, $C = \varnothing$ danno $A \cup B = A \cup C = \{1\}$, ma $B \neq C$.
3. Dividere per $x - 2$ suppone $x \neq 2$, e dividere per $x - 3$ suppone $x \neq 3$. L'affermazione è vera. Una dimostrazione corretta: un prodotto è 0 esattamente quando un fattore è 0, quindi $x = 2$ oppure $x = 3$.
4. I quantificatori sono nell'ordine sbagliato. La dimostrazione mostra $\forall x > 0 \; \exists y > 0 \; y < x$, che è vero. Non dà un numero reale positivo minore di tutti, e un numero così non esiste: la stessa dimostrazione mostra che ogni numero positivo ne ha uno più piccolo.
:::

::: solution exr:lp-words
«Siano $m$ e $n$ interi dispari. Allora $m = 2k + 1$ e $n = 2l + 1$ per alcuni interi $k$ e $l$. Perciò $m + n = 2k + 2l + 2 = 2(k + l + 1)$. Poiché $k + l + 1$ è un intero, $m + n$ è pari.» Il secondo errore è la lettera $k$ usata per entrambi i numeri, che dimostra l'affermazione solo quando $m = n$ (@pit:pf-same-letter).
:::

::: solution exr:lp-lean-odd-square
Su carta, $(2k + 1)^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, quindi il testimone è $2k^2 + 2k$:

```lean
example (n : ℤ) (h : Odd n) : Odd (n ^ 2) := by
  rcases h with ⟨k, hk⟩
  use 2 * k ^ 2 + 2 * k
  rw [hk]
  ring
```
:::

::: solution exr:lp-lean-subset-trans
Su carta: sia $x \in A$. Allora $x \in B$, poiché $A \subseteq B$, e così $x \in C$, poiché $B \subseteq C$.

```lean
example {α : Type} (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  intro x hx
  exact h2 (h1 hx)
```

Qui `h1 hx` è una dimostrazione di `x ∈ B`, e `h2 (h1 hx)` una dimostrazione di `x ∈ C`.
:::

::: solution exr:lp-rewrite-proof
*Affermazione.* $\sqrt3$ è irrazionale.

*Dimostrazione.* Supponiamo, per assurdo, che $\sqrt3 = \frac{a}{b}$ con $a$ e $b$ interi e $b > 0$, e che la frazione sia ridotta ai minimi termini. Allora $a^2 = 3b^2$, quindi $3 \mid a^2$. Poiché 3 è primo, segue che $3 \mid a$. Sia $a = 3c$. Allora $9c^2 = 3b^2$, quindi $b^2 = 3c^2$, e nello stesso modo $3 \mid b$. Dunque 3 divide sia $a$ sia $b$, il che contraddice la scelta dei minimi termini. Perciò $\sqrt3$ è irrazionale.

Il passo «$3 \mid a^2$ dà $3 \mid a$» usa il fatto che un primo che divide un prodotto divide un fattore (@thm:euclid-lemma). Senza di esso si possono controllare i tre resti di $a$ modulo 3, come nel @thm:division-algorithm: il quadrato di un numero che non è multiplo di 3 ha resto 1. L'esistenza dei minimi termini usa il massimo comun divisore del Capitolo 8.
:::

::: solution exr:lp-converse-proof
1. Lo studente ha dimostrato: se $x^2 + 1 \geq 2x$, allora $(x - 1)^2 \geq 0$.
2. *Dimostrazione.* Sia $x \in \mathbb{R}$. Allora $(x - 1)^2 \geq 0$, poiché un quadrato non è negativo. Sviluppando si ottiene $x^2 - 2x + 1 \geq 0$, e aggiungendo $2x$ si ottiene $x^2 + 1 \geq 2x$.
3. Affermazione: per ogni numero reale $x$, $x = -x$. Catena: «$x = -x$, quindi $x^2 = (-x)^2$, quindi $x^2 = x^2$, vero». Ogni passo è corretto, ma l'affermazione è falsa per $x = 1$. Il primo passo non è invertibile: $a^2 = b^2$ non dà $a = b$. Un passo che moltiplica entrambi i membri per 0 fallisce nello stesso modo.
:::

::: solution exr:lp-lean-dvd-trans
Su carta: se $b = ak$, allora $bc = a(kc)$, quindi il testimone è $kc$.

```lean
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  rcases h with ⟨k, hk⟩
  use k * c
  rw [hk]
  ring
```
:::

::: solution exr:lp-lean-decide-omega
1. `decide` lo dimostra: ci sono dieci casi, e ciascuno è un calcolo.
2. `omega` lo dimostra: è aritmetica lineare con resti, e $n \bmod 6 = 5$ dà $n = 6q + 5 = 3(2q + 1) + 2$.
3. Nessuno dei due: `decide` non può controllare infiniti casi, e `omega` non gestisce $n^2$, che non è lineare. Su carta: $n$ ha resto 0, 1 o 2 modulo 3, e allora $n^2$ ha resto 0, 1 o 1.
4. `decide` lo dimostra, poiché entrambi i membri vengono calcolati. (`norm_num` lo fa altrettanto.)
:::

::: solution exr:lp-lean-fix-statement
1. `s1` è falso per $n = 0$ e $n = 1$, dove `n - 2` è 0. Aggiungi l'ipotesi `(h : 2 ≤ n)`; allora `omega` lo dimostra.
2. `s2` dice solo la prima metà. Aggiungi la seconda: `0 ≤ x ^ 2 ∧ (x ^ 2 = 0 ↔ x = 0)`.
3. `s3` dice che esiste un numero pari. Per dire che sono infiniti: `∀ n : ℕ, ∃ m, n < m ∧ Even m`.
4. `s4` è falso per $b = 0$, dove `a / 0 * 0 = 0`. Aggiungi l'ipotesi `(hb : b ≠ 0)`.

Gli enunciati corretti, con le dimostrazioni:

```lean
theorem s1 (n : ℕ) (h : 2 ≤ n) : n - 2 + 2 = n := by omega
theorem s2 (x : ℝ) : 0 ≤ x ^ 2 ∧ (x ^ 2 = 0 ↔ x = 0) := ⟨sq_nonneg x, by simp⟩
theorem s3 : ∀ n : ℕ, ∃ m, n < m ∧ Even m :=
  fun n => ⟨2 * n + 2, by omega, ⟨n + 1, by ring⟩⟩
theorem s4 (a b : ℚ) (hb : b ≠ 0) : a / b * b = a := by field_simp
```
:::

## Suggerimenti

::: hint exr:lp-formalize-three
1. Su carta, $(k + 1)^3 + 2(k + 1) = (k^3 + 2k) + 3(k^2 + k + 1)$. In Lean, dopo `rcases ih with ⟨c, hc⟩`, usa `use c + k ^ 2 + k + 1` e riscrivi con questa identità, dimostrata da `ring`:

```lean
theorem three_dvd (n : ℕ) : 3 ∣ n ^ 3 + 2 * n := by
  induction n with
  | zero => norm_num
  | succ k ih =>
    rcases ih with ⟨c, hc⟩
    use c + k ^ 2 + k + 1
    rw [show (k + 1) ^ 3 + 2 * (k + 1) = (k ^ 3 + 2 * k) + 3 * (k ^ 2 + k + 1) by ring, hc]
    ring
```

2. Dividi nei tre resti con `omega`, e semplifica con `Nat.pow_mod`:

```lean
theorem sq_mod_three (n : ℕ) : n ^ 2 % 3 ≠ 2 := by
  rcases (by omega : n % 3 = 0 ∨ n % 3 = 1 ∨ n % 3 = 2) with h | h | h <;>
    simp [Nat.pow_mod, h]
```

Il simbolo `<;>` esegue la tattica successiva su ciascuno dei tre obiettivi.

3. La dimostrazione dell'@ex:lp-dvd-trans con due testimoni e `use u * k + v * l`:

```lean
theorem dvd_lin (d a b u v : ℤ) (ha : d ∣ a) (hb : d ∣ b) : d ∣ u * a + v * b := by
  rcases ha with ⟨k, hk⟩
  rcases hb with ⟨l, hl⟩
  use u * k + v * l
  rw [hk, hl]
  ring
```
:::

::: hint exr:lp-intent
1. Dice che nessun razionale $q$ ha $q = 2q$, il che è falso ($q = 0$), e non riguarda $\sqrt2$. Meglio: `Irrational (Real.sqrt 2)`, oppure `¬ ∃ q : ℚ, q * q = 2`.
2. È vero, poiché $A = A$ per ogni insieme $A$, e non dice nulla su $f$. Meglio: `∃ A : Set ℕ, ∀ n, f n ≠ A`, oppure `¬ Function.Surjective f`.
3. È vero con $i = j$. Meglio: `∃ i j, i ≠ j ∧ f i = f j`.
4. È falso per $b = 0$, dove `a * 0 / 0 = 0`. Meglio: aggiungi `(hb : 0 < b)`.
:::

::: hint exr:lp-find-lemmas
I nomi, con gli enunciati che `#check` stampa:

```text
@Nat.dvd_antisymm : ∀ {m n : ℕ}, m ∣ n → n ∣ m → m = n
Int.gcd_dvd_left : ∀ (a b : ℤ), ↑(a.gcd b) ∣ a
@mul_pos : ∀ {α : Type u_1} [inst : MulZeroClass α] {a b : α} [inst_1 : Preorder α]
  [PosMulStrictMono α], 0 < a → 0 < b → 0 < a * b
@Nat.exists_prime_and_dvd : ∀ {n : ℕ}, n ≠ 1 → ∃ p, Nat.Prime p ∧ p ∣ n
@Function.Injective.comp : ∀ {α : Sort u_1} {β : Sort u_2} {γ : Sort u_3} {g : β → γ}
  {f : α → β}, Function.Injective g → Function.Injective f → Function.Injective (g ∘ f)
```

Nel punto 2, il massimo comun divisore di due interi in Mathlib è un numero naturale, e la freccia `↑` lo trasforma in un intero. Nel punto 3, il lemma vale in ogni anello ordinato, quindi ha molti argomenti tra parentesi quadre, che Lean trova da solo. Nel punto 4, l'ipotesi è $n \neq 1$, che è più debole di $n \geq 2$: anche il numero 0 ha un divisore primo.
:::

::: hint exr:lp-infinitely-many-primes
Il punto 1 è la dimostrazione dell'@ex:lp-euclid, passo per passo. La tattica `by_contra h` dà `h : ¬ n < p`, e `not_lt.mp h` la trasforma in `p ≤ n`:

```lean
theorem exists_prime_gt' (n : ℕ) : ∃ p, n < p ∧ p.Prime := by
  have hm : n.factorial + 1 ≠ 1 := by
    have := Nat.factorial_pos n
    omega
  have hp := Nat.minFac_prime hm
  refine ⟨(n.factorial + 1).minFac, ?_, hp⟩
  by_contra h
  have h1 : (n.factorial + 1).minFac ∣ n.factorial :=
    Nat.dvd_factorial hp.pos (not_lt.mp h)
  have h2 : (n.factorial + 1).minFac ∣ n.factorial + 1 := Nat.minFac_dvd _
  have h3 : (n.factorial + 1).minFac ∣ 1 := (Nat.dvd_add_right h1).mp h2
  exact hp.one_lt.ne' (Nat.dvd_one.mp h3)
```

La riga `refine ⟨(n.factorial + 1).minFac, ?_, hp⟩` dà il testimone e la dimostrazione di primalità, e lascia la disuguaglianza come obiettivo. Per il punto 2, supponiamo che l'insieme abbia un maggiorante $N$, e applica il punto 1 a $N$:

```lean
theorem primes_infinite' : {p : ℕ | p.Prime}.Infinite := by
  apply Set.infinite_of_not_bddAbove
  rintro ⟨N, hN⟩
  rcases exists_prime_gt' N with ⟨p, hlt, hp⟩
  have := hN hp
  omega
```

`#print axioms primes_infinite'` mostra solo i tre assiomi standard.
:::

::: hint exr:lp-my-prime
`Nat.prime_def` dice che `p.Prime` è `2 ≤ p ∧ ∀ m, m ∣ p → m = 1 ∨ m = p`. Quindi `rw [Nat.prime_def]` trasforma l'obiettivo nella definizione di `MyPrime'`, e `rfl` lo chiude. Per la seconda parte, `MyPrime 0` fallisce con $d = 2$:

```lean
theorem myPrime_iff (p : ℕ) (hp : p ≠ 1) : MyPrime p ↔ MyPrime' p := by
  constructor
  · intro h
    refine ⟨?_, h⟩
    by_contra h2
    have h0 : p = 0 := by omega
    have h3 := h 2 (by rw [h0]; exact dvd_zero 2)
    omega
  · intro h
    exact h.2
```
:::
