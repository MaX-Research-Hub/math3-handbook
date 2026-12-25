---
title: Esercizi
source: content/F4-formal-mathematics/07-automation/exercises.md
source_hash: "8a7c0ada"
translator: agent
reviewed_by: ""
---

::: exercise exr:auto-one-tactic {level=1 lean=true}
Dimostra ciascun obiettivo con una sola tattica di questo capitolo. Per ciascuno indica quale tattica hai scelto e perché.

```text
example (x : ℝ) : (x + 1) ^ 2 = x ^ 2 + 2 * x + 1 := sorry
example : (7 : ℝ) / 2 - 1 / 2 = 3 := sorry
example (n : ℕ) (h : n % 4 = 3) : n % 2 = 1 := sorry
example (x y z : ℝ) (h1 : x < y) (h2 : y < z) : x < z + 1 := sorry
example (x : ℝ) : 0 < Real.exp x + x ^ 2 := sorry
example (p q : Prop) : p ∧ q → q ∧ p := sorry
example : Continuous (fun x : ℝ => Real.exp x * x) := sorry
example : Nat.Prime 101 := sorry
example (x : ℝ) (hx : x ≠ 0) : 1 / x * x = 1 := sorry
example (a b c : ℝ) (h : a ≤ b) : a + c ≤ b + c := sorry
```
:::

::: exercise exr:auto-simp-question {level=1 lean=true}
Prima di eseguire `simp?` su questi obiettivi, indovina quali lemmi stamperà. Poi eseguilo e confronta. Le variabili sono numeri naturali, `xs` è una lista di numeri naturali e `s` è un insieme.

```text
example (xs : List ℕ) : xs ++ [] = xs := by simp?
example (a : ℕ) : (a * 1 + 0) ^ 1 = a := by simp?
example (n : ℕ) : 0 < n + 1 := by simp?
example {α : Type*} (s : Set α) : s ∩ s = s := by simp?
example (a b : ℕ) : ¬ (a ≠ b) ↔ a = b := by simp?
```
:::

::: exercise exr:auto-which-tactic {level=2 lean=true}
Per ciascun obiettivo, indica quale tra `ring`, `linarith`, `omega` e `positivity` lo dimostra, con una ragione per ogni risposta. Poi verifica le risposte in Lean. Per l'obiettivo che nessuna di queste dimostra, trova una tattica che lo dimostri.

```text
(a b : ℝ) : (a + b) ^ 2 = a ^ 2 + 2 * a * b + b ^ 2
(x y : ℝ) (h : x ≤ y) : 2 * x ≤ x + y
(n : ℕ) : n - 3 ≤ n
(x y : ℝ) : 0 ≤ x ^ 2 + y ^ 2
(n : ℤ) : n % 2 = 0 ∨ n % 2 = 1
(x : ℤ) (h : x < 3) : x ≤ 2
(n : ℕ) : 0 < 2 ^ n
(a : ℝ) : a / 2 + a / 2 = a
(x : ℝ) : 0 ≤ x ^ 2 - 2 * x + 1
(n : ℕ) : n * 0 + 5 = 5
```
:::

::: exercise exr:auto-simp-lemma {level=2 lean=true}
Definisci `F4.triple (n : ℕ) : ℕ := 3 * n`. Dichiara e dimostra il lemma `F4.triple_add` che afferma `F4.triple (a + b) = F4.triple a + F4.triple b`, e contrassegnalo con `@[simp]`. Poi dimostra `F4.triple (a + b + c) = F4.triple a + F4.triple b + F4.triple c` con `simp`, e leggi la riga che `simp?` stampa. Perché questa direzione del lemma è quella giusta per `simp`, e che cosa succederebbe con la direzione opposta nello stesso insieme di simp?
:::

::: exercise exr:auto-linear-combination {level=2 lean=true}
Trova i coefficienti e dimostra ciascun obiettivo con `linear_combination`. (a) Da $x + 2y = 5$ e $3x - y = 1$, dimostra $x = 1$. (b) Da $a = b + 1$ e $b^2 = 4$, dimostra $a^2 - 2a + 1 = 4$. In (b) un coefficiente non è un numero.
:::

::: exercise exr:auto-casts {level=2 lean=true}
Dimostra ciascuna affermazione per `n : ℕ`. (a) `((n * (n + 1) : ℕ) : ℝ) = (n : ℝ) ^ 2 + n`. (b) `((n - 1 : ℕ) : ℤ) = (n : ℤ) - 1` con l'ipotesi `1 ≤ n`, una volta con `push_cast` e una volta con `omega`. (c) Mostra che (b) è falsa senza l'ipotesi. (d) Da `h : ((n : ℝ) - 1) ^ 2 = 0`, dimostra `n = 1`.
:::

::: exercise exr:auto-gcongr {level=2 lean=true}
Dimostra con `gcongr`: (a) $x^3 + 1 \le y^3 + 1$ da $0 \le x$ e $x \le y$; (b) $1/c \le 1/b$ da $0 < b$ e $b \le c$; (c) $e^x \le e^y$ da $x \le y$. In (b), rimuovi l'ipotesi $0 < b$ e leggi l'obiettivo che `gcongr` lascia. L'affermazione è ancora vera senza di essa?
:::

::: exercise exr:auto-congruence-by-hand {level=2 lean=true}
Sia $f : \mathbb{N} \to \mathbb{N}$ con $f(f(f(a))) = a$ e $f(f(f(f(f(a))))) = a$. Dimostra $f(a) = a$ su carta, usando solo la regola che argomenti uguali danno valori uguali. Poi dimostralo con `grind`, e ancora una volta con due riscritture.
:::

::: exercise exr:auto-farkas-two {level=3 lean=true}
(a) Trova coefficienti non negativi che diano una contraddizione $c \le 0$ con $c > 0$ da $2x \ge 3$ e $x \le 1$. (b) Fai lo stesso per $x + y \ge 4$, $x - y \le 0$ e $y \le 1$. (c) Elimina $y$ dal sistema (b) con il metodo di Fourier e Motzkin, a mano, e vedi la contraddizione in $x$. Verifica (a) e (b) con `linarith`.
:::

::: exercise exr:auto-simp-loop {level=3 lean=true}
Il lemma `add_comm` riscrive `a + b` in `b + a`, quindi sembra che `simp [add_comm]` vada in ciclo. Verifica che `simp [add_comm]` dimostri `a + b = b + a` per numeri naturali, e spiega perché si ferma. Poi spiega perché questo non aiuta con `F4.f_eq` e `F4.g_eq` della Sezione 7.1, e dimostra `F4.f n = n` con `simp` e un insieme di lemmi che non vada in ciclo.
:::

::: exercise exr:auto-omega-linarith {level=3 lean=true}
Prova sia con `omega` sia con `linarith` ciascun obiettivo per numeri naturali $a, b$: (a) $a \le (a - b) + b$; (b) $(a - b) + b = a$ con l'ipotesi $b \le a$; (c) $a - (a - b) = \min(a, b)$. Spiega i risultati in base a ciò che ogni tattica sa sulla sottrazione tra numeri naturali. Quale lemma di Mathlib dimostra (b) in un solo passo?
:::

::: exercise exr:auto-ringnf-compute {level=3 compute=true}
Con il programma `examples/F4/ringnf` della Sezione 7.3, calcola il numero di monomi e la somma dei coefficienti della forma normale di $(x_1 + \dots + x_k)^n$ per $1 \le k \le 4$ e $1 \le n \le 6$. Indovina delle formule e dimostrale. Che cosa dicono sul tempo di `ring` su $(a + b + c)^n$ nella @fig:auto-timing?
:::

::: exercise exr:auto-fm-compute {level=3 compute=true}
Prendi il sistema della Sezione 7.6: $27 \le 11x + 13y \le 45$ e $-10 \le 7x - 9y \le 4$. Elimina $y$ con il metodo di Fourier e Motzkin, con il programma `examples/F4/fm` o a mano, e trova l'intervallo di $x$ per le soluzioni razionali. Poi verifica per ogni intero $x$ in questo intervallo l'esistenza di un intero $y$. Che cosa mostra questo, e perché `linarith` non riesce a trovarlo?
:::

::: exercise exr:auto-nlinarith-hints {level=3 lean=true}
Dimostra ciascuna disuguaglianza per numeri reali con `nlinarith` e con il minor numero possibile di suggerimenti. Scrivi l'identità dietro ogni suggerimento. (a) $ab \le ((a + b)/2)^2$. (b) $ab + bc + ca \le a^2 + b^2 + c^2$. (c) $a^3 + b^3 \ge a^2 b + a b^2$ per $a, b \ge 0$. Verifica che (b) fallisca senza suggerimenti.
:::

::: exercise exr:auto-aesop-rule {level=3 lean=true}
Definisci i numeri dispari come un predicato induttivo:

```lean
inductive F4.Od : ℕ → Prop
  | one : F4.Od 1
  | step (n : ℕ) : F4.Od n → F4.Od (n + 2)
```

Mostra che `aesop` non dimostra `F4.Od 5`, e leggi il suo messaggio. Fallo riuscire con la clausola `(add safe constructors F4.Od)`, e leggi lo script che `aesop?` stampa. Perché un costruttore di questo predicato è una regola sicura?
:::

::: exercise exr:auto-omega-shadows {level=4 source=pugh1991}
Leggi la descrizione dell'ombra scura e dell'ombra grigia nell'articolo di Pugh. Per un limite inferiore $l \le a y$ e un limite superiore $b y \le u$ con $a, b > 0$, l'ombra reale ha la disuguaglianza $b l \le a u$, e l'ombra scura ha $a u - b l \ge (a - 1)(b - 1)$. Calcola entrambe le ombre per il sistema dell'@exr:auto-fm-compute. Spiega perché questo sistema richiede l'ombra grigia, e perché l'`omega` di Lean al pin non ci riesce.
:::

::: exercise exr:auto-grind-congruence {level=4 source=nelson1980}
Leggi l'algoritmo di chiusura per congruenza di Nelson e Oppen. Eseguilo a mano sull'@exr:auto-congruence-by-hand: elenca i termini, parti con una classe per ogni termine, e scrivi le classi dopo ogni unione. Poi dimostra che l'algoritmo è corretto: ogni equazione tra due termini della stessa classe segue dalle ipotesi per riflessività, simmetria, transitività e congruenza.
:::
