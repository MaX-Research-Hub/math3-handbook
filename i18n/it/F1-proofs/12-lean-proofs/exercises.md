---
title: Esercizi
source: content/F1-proofs/12-lean-proofs/exercises.md
source_hash: "60b551a7"
translator: agent
reviewed_by: ""
---

::: exercise exr:lp-find-goal {level=1}
Per ogni enunciato, scrivi l'obiettivo nella forma «Sia ... Allora ...», indica il metodo di dimostrazione adatto e scrivi la prima e l'ultima frase di una dimostrazione.

1. Per tutti gli interi $a$ e $b$, se $a \mid b$, allora $a^2 \mid b^2$.
2. La funzione $f : \mathbb{R} \to \mathbb{R}$, $f(x) = 3x - 7$, è una biiezione.
3. Per ogni $n \geq 1$, $1 + 3 + \dots + (2n - 1) = n^2$.
4. Non esiste un numero pari massimo.
:::

::: exercise exr:lp-find-fault {level=1}
Ogni dimostrazione contiene un errore. Trova la riga con l'errore, dagli un nome con le parole della @sec:common-faults e di' se l'enunciato è vero.

1. Enunciato: se $n^2$ è dispari, allora $n$ è dispari. «Dimostrazione: sia $n$ dispari, $n = 2k + 1$. Allora $n^2 = 4k^2 + 4k + 1$ è dispari.»
2. Enunciato: per tutti gli insiemi $A$, $B$, $C$, se $A \cup B = A \cup C$, allora $B = C$. «Dimostrazione: togli $A$ da entrambi i lati.»
3. Enunciato: $x^2 - 5x + 6 = 0$ ha come soluzioni 2 e 3, e nessun'altra. «Dimostrazione: $x^2 - 5x + 6 = (x - 2)(x - 3)$. Dividi per $x - 2$ e ottieni $x = 3$, e dividi per $x - 3$ e ottieni $x = 2$.»
4. Enunciato: per ogni numero reale $x > 0$ esiste un numero reale $y > 0$ con $y < x$, quindi esiste un numero reale positivo minimo. «Dimostrazione: sia $x > 0$ e $y = x / 2$.»
:::

::: exercise exr:lp-words {level=1}
Riscrivi la dimostrazione qui sotto con le parole della @sec:writing-proofs: un enunciato per ogni frase, un motivo per ogni passo e nessun simbolo al posto delle parole. «$m$ dispari $\Rightarrow$ $m = 2k+1$, $n$ dispari $\Rightarrow$ $n = 2k+1$, $m + n = 4k + 2 = 2(2k+1)$ $\therefore$ pari.» Poi trova il secondo errore, che non riguarda le parole.
:::

::: exercise exr:lp-lean-odd-square {level=1 lean=true}
Completa la dimostrazione che il quadrato di un intero dispari è dispari. Mathlib scrive `Odd n` come «esiste un `k` tale che `n = 2 * k + 1`».

```lean
example (n : ℤ) (h : Odd n) : Odd (n ^ 2) := by
  rcases h with ⟨k, hk⟩
  use sorry
  rw [hk]
  ring
```

Trova prima il testimone su carta.
:::

::: exercise exr:lp-lean-subset-trans {level=1 lean=true}
Dimostra in Lean che $A \subseteq B$ e $B \subseteq C$ implicano $A \subseteq C$. Scrivi prima la dimostrazione su carta, poi usa `intro` e `exact`.

```lean
example {α : Type} (A B C : Set α) (h1 : A ⊆ B) (h2 : B ⊆ C) : A ⊆ C := by
  sorry
```

Suggerimento: `h1` è una funzione che prende una dimostrazione di `x ∈ A` e produce una dimostrazione di `x ∈ B`.
:::

::: exercise exr:lp-rewrite-proof {level=2}
Ecco una prima stesura di una dimostrazione. Riscrivila in buona forma, seguendo l'ordine della @sec:writing-proofs.

«Enunciato: $\sqrt{3}$ è irrazionale. Serve $\sqrt3 \neq a/b$. Quindi $3b^2 = a^2$, il che significa $3 \mid a^2$, quindi $3 \mid a$ (primo), quindi $a = 3c$, $3b^2 = 9c^2$, $b^2 = 3c^2$, stessa cosa, quindi $3 \mid b$, ma la frazione è ai minimi termini. Fatto.»

Di' quale passo usa un fatto del Capitolo 8 o del Capitolo 9, e quale fatto.
:::

::: exercise exr:lp-converse-proof {level=2}
Uno studente dimostra «per ogni numero reale $x$, $x^2 + 1 \geq 2x$» con la catena: «$x^2 + 1 \geq 2x$, quindi $x^2 - 2x + 1 \geq 0$, quindi $(x - 1)^2 \geq 0$, vero.»

1. Che cosa ha dimostrato lo studente?
2. Scrivi una dimostrazione corretta nell'ordine giusto.
3. Trova un enunciato della stessa forma, con una catena dello stesso tipo che termina con un'affermazione vera, ma in cui l'enunciato è falso.
:::

::: exercise exr:lp-lean-dvd-trans {level=2 lean=true}
Modifica la dimostrazione dell'@ex:lp-dvd-trans in modo che dimostri: se $a \mid b$, allora $a \mid bc$, per tutti gli interi $a$, $b$ e $c$.

```lean
example (a b c : ℤ) (h : a ∣ b) : a ∣ b * c := by
  sorry
```

Quale testimone dai con `use`?
:::

::: exercise exr:lp-lean-decide-omega {level=2 lean=true}
Per ogni enunciato, stabilisci se `decide`, `omega` o nessuno dei due lo dimostra, poi verifica la tua risposta in Lean.

1. `∀ n < 10, n ^ 2% 3 ≠ 2`
2. `∀ n : ℕ, n % 6 = 5 → n % 3 = 2`
3. `∀ n : ℕ, n ^ 2% 3 ≠ 2`
4. `(2 : ℕ) ^ 10 = 1024`

Per l'enunciato che nessuno dei due dimostra, scrivi una dimostrazione su carta.
:::

::: exercise exr:lp-lean-fix-statement {level=2 lean=true}
Ognuno degli enunciati Lean qui sotto non dice ciò che dice il suo commento. Di' perché e correggilo.

```lean
-- n - 2 + 2 = n for each natural number n
theorem s1 (n : ℕ) : n - 2 + 2 = n := sorry
-- the square of each real number is at least 0, and 0 only for 0
theorem s2 (x : ℝ) : 0 ≤ x ^ 2 := sorry
-- there are infinitely many even numbers
theorem s3 : ∃ n : ℕ, Even n := sorry
-- a / b * b = a for rational numbers
theorem s4 (a b : ℚ) : a / b * b = a := sorry
```
:::

::: exercise exr:lp-formalize-three {level=3 lean=true}
Scrivi ogni enunciato in Lean e dimostralo.

1. Per ogni numero naturale $n$, $3 \mid n^3 + 2n$. Usa l'induzione, come nel Capitolo 7.
2. Per ogni numero naturale $n$, $n^2 \bmod 3 \neq 2$. Usa i tre casi del resto di $n$, come nel @thm:division-algorithm.
3. Per tutti gli interi $d$, $a$, $b$, $u$ e $v$, se $d \mid a$ e $d \mid b$, allora $d \mid ua + vb$. Questa è il punto 3 della @prop:divides-rules.

Scrivi ogni dimostrazione prima su carta, poi confronta le due versioni.
:::

::: exercise exr:lp-intent {level=3}
Per ogni enunciato, scrivi che cosa dice a parole e se dice ciò che dice il suo nome. Se non è così, scrivi un enunciato migliore.

1. `theorem sqrt_two_irrational : ¬ ∃ q : ℚ, q = 2 * q`
2. `theorem cantor (f : ℕ → Set ℕ) : ∃ A : Set ℕ, A = A`
3. `theorem pigeonhole (f : Fin 5 → Fin 4) : ∃ i j, f i = f j`
4. `theorem div_cancel (a b : ℕ) : a * b / b = a`
:::

::: exercise exr:lp-find-lemmas {level=3 lean=true}
Usa `exact?`, `#check` o la documentazione per trovare i nomi Mathlib di questi fatti, e verifica ognuno con `#check`.

1. Se $a \mid b$ e $b \mid a$ per numeri naturali, allora $a = b$.
2. Per interi, $\gcd(a, b) \mid a$.
3. Il prodotto di due numeri reali positivi è positivo.
4. Ogni numero naturale $n \geq 2$ ha un divisore primo.
5. Se $f$ e $g$ sono iniettive, allora anche $g \circ f$ lo è.
:::

::: exercise exr:lp-infinitely-many-primes {level=4 lean=true source=joyce1996b}
Dimostra in Lean che ci sono infiniti numeri primi, senza usare `Nat.exists_infinite_primes` e senza `Nat.infinite_setOf_prime`. Segui Euclide (*Elementi*, Libro IX, Proposizione 20) nella forma dell'@ex:lp-euclid.

1. Dimostra `∃ p, n < p ∧ p.Prime` per ogni `n`. Prendi `p` come il più piccolo fattore primo `(n.factorial + 1).minFac`. Puoi usare `Nat.minFac_prime`, `Nat.minFac_dvd`, `Nat.dvd_factorial`, `Nat.dvd_add_right` e `Nat.dvd_one`.
2. Dimostra che l'insieme `{p : ℕ | p.Prime}` è infinito. Usa `Set.infinite_of_not_bddAbove`, che dice che un insieme di numeri naturali privo di maggioranti è infinito.
:::

::: exercise exr:lp-my-prime {level=4 lean=true}
Correggi la definizione `MyPrime` della @sec:what-lean-checks aggiungendo la condizione $2 \leq p$, e dimostra che la nuova definizione coincide con quella di Mathlib:

```lean
def MyPrime' (p : ℕ) : Prop := 2 ≤ p ∧ ∀ d, d ∣ p → d = 1 ∨ d = p

example (p : ℕ) : MyPrime' p ↔ p.Prime := by
  sorry
```

Trova il lemma `Nat.prime_def` e leggi prima il suo enunciato. Poi enuncia e dimostra in Lean che `MyPrime` e `MyPrime'` differiscono solo per $p = 1$.
:::

## Parliamone

- Prendi una dimostrazione di un capitolo precedente. Una persona la legge ad alta voce, riga per riga, e l'altra dice dopo ogni riga perché vale. Poi si scambiano i ruoli.
- Ognuno scrive una dimostrazione sbagliata con un errore della @sec:common-faults. Scambiatevi le dimostrazioni e trovate ciascuno l'errore dell'altro.
- Che cosa è più difficile per te: scrivere una dimostrazione su carta o far accettare a Lean una dimostrazione che capisci? Perché?
- Lean controlla le dimostrazioni ma non gli enunciati. Chi controlla gli enunciati di una libreria Lean, e come?
