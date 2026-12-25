---
title: Esercizi
source: content/F4-formal-mathematics/01-lean-and-the-editor/exercises.md
source_hash: "97f2c337"
translator: agent
reviewed_by: ""
---

::: exercise exr:ide-first-run {level=1 lean=true}
Installa Lean, VS Code e un progetto con Mathlib, come nella @sec:ide-install, oppure apri l'editor web. Scrivi il file qui sotto, posiziona il cursore su ogni riga e annota ciò che mostra l'infoview.

```lean
#eval 2 + 2
#eval 2 ^ 100
#check 2 ^ 100
#eval "Lean" ++ " " ++ "4"
```

Perché la risposta a `2 ^ 100` è esatta, benché abbia 31 cifre?
:::

::: exercise exr:ide-type-symbols {level=1 lean=true}
Scrivi le tre righe qui sotto usando le abbreviazioni della @fig:ide-unicode. Ti servono dodici simboli che non sono sulla tastiera. Cerca le due lettere greche passandoci sopra il mouse, oppure indovinale dai loro nomi.

```lean
#check fun (f : ℝ → ℝ) (a : ℝ) ↦ ∀ ε > 0, ∃ δ > 0, ∀ x, |x - a| < δ → |f x - f a| < ε
#check ∀ s t : Set ℕ, s ∩ t ⊆ s ∪ t
#check fun (x : ℝ) ↦ x⁻¹
```

Poi scrivi a parole la prima riga, come enunciato sulla funzione $f$ e il punto $a$.
:::

::: exercise exr:ide-predict {level=1 lean=true}
Indovina cosa stampa ogni riga. Poi esegui le righe e confronta.

```lean
#eval (7 : ℕ) / 2
#eval (7 : ℚ) / 2
#eval (7 : ℤ) % 3
#eval (-7 : ℤ) % 3
#eval (2 : ℕ) - 3 + 3
#check (1 : ℚ) < 2
```

Per ogni riga in cui la tua previsione era sbagliata, indica quale regola di Lean non conoscevi.
:::

::: exercise exr:ide-goal-steps {level=1 lean=true}
Scrivi su carta l'obiettivo dopo ogni riga della dimostrazione qui sotto. Poi scrivi la dimostrazione e controlla ogni obiettivo nell'infoview.

```lean
example (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h1
  obtain ⟨l, hl⟩ := h2
  use k * l
  rw [hl, hk]
  ring
```

In Mathlib, `a ∣ b` significa che esiste un `c` tale che `b = a * c`.
:::

::: exercise exr:ide-fix-five {level=2 lean=true}
Ogni file qui sotto contiene un errore, e il messaggio di Lean è sotto la riga di trattini. Indica il tipo di errore e correggi il file avvalendoti del messaggio, prima di eseguirlo.

1. Un termine di dimostrazione.

   ```text
   example (a b : ℝ) (hab : a < b) : a ≤ b := hab
   ---
   Type mismatch
     hab
   has type
     a < b
   but is expected to have type
     a ≤ b
   ```

2. Un lemma.

   ```text
   example (a b c : ℕ) : a * (b + c) = a * b + a * c := mul_add_distrib a b c
   ---
   Unknown identifier `mul_add_distrib`
   ```

3. Una riscrittura.

   ```text
   example (x : ℕ) (h : x + 0 = 5) : x = 5 := by
     rw [h]
   ---
   Tactic `rewrite` failed: Did not find an occurrence of the pattern
     x + 0
   in the target expression
     x = 5
   ```

4. Due obiettivi.

   ```text
   example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
     constructor
     exact hq
   ---
   unsolved goals
   case right
   p q : Prop
   hp : p
   hq : q
   ⊢ p
   ```

5. Un quadrato.

   ```text
   example (x : ℝ) (hx : 2 ≤ x) : 4 ≤ x ^ 2 := by
     linarith
   ---
   linarith failed to find a contradiction
   x : ℝ
   hx : 2 ≤ x
   a✝ : x ^ 2 < 4
   ⊢ False
   failed
   ```
:::

::: exercise exr:ide-sorry-hunt {level=2 lean=true}
Il file qui sotto contiene un `sorry`. Prima di eseguirlo, indica quali teoremi ricevono un avviso e quali contengono `sorryAx` nella risposta di `#print axioms`. Poi eseguilo e sostituisci il `sorry` con una dimostrazione.

```lean
theorem t1 (n : ℕ) : n ≤ n * n := by
  sorry

theorem t2 (n : ℕ) : n ≤ n * n + 1 := le_trans (t1 n) (Nat.le_succ _)

theorem t3 (n : ℕ) : 0 ≤ n := Nat.zero_le n

theorem t4 : 5 ≤ 5 * 5 + 1 := t2 5

#print axioms t2
#print axioms t3
#print axioms t4
```
:::

::: exercise exr:ide-bullets {level=2 lean=true}
La dimostrazione qui sotto è corretta, ma è difficile capire quale riga dimostra quale parte. Riscrivila con un punto `·` per ogni obiettivo, in modo che la forma della dimostrazione mostri le tre parti. Verifica che Lean la accetti ancora.

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : p ∧ (q ∧ r) := by
  constructor
  exact hp
  constructor
  exact hq
  exact hr
```
:::

::: exercise exr:ide-mwe {level=2 lean=true}
Il file qui sotto fallisce all'ultima riga. Costruisci un esempio minimo funzionante dell'errore: un file di al massimo quattro righe che mostra lo stesso tipo di errore, senza definizioni tue. Poi trova una tattica della @sec:ide-errors che dimostri l'enunciato.

```text
import Mathlib

def u (n : ℕ) : ℕ := 3 * n + 1

theorem u_pos (n : ℕ) : 0 < u n := by
  unfold u
  omega

theorem u_le_sq (n : ℕ) : u n ≤ u n ^ 2 := by
  linarith
```
:::

::: exercise exr:ide-read-docs {level=2 lean=true}
Esegui le tre righe qui sotto e scrivi a parole l'enunciato di ogni lemma. Poi trova il primo lemma nella documentazione di Mathlib e indica il file in cui si trova.

```lean
#check @Finset.sum_range_succ
#check @Nat.lt_two_pow_self
#check @Nat.lt_add_one_of_le
```
:::

::: exercise exr:ide-project {level=3 lean=true}
Crea un progetto Lake tuo con Mathlib, alla versione di questo libro: modifica `lakefile.toml` e `lean-toolchain` se indicano un'altra versione, poi esegui `lake update` e `lake exe cache get`. Aggiungi due file.

1. `MyProject/Odd.lean` contiene la definizione `oddSum` e il teorema `oddSum_eq` della @sec:ide-file.
2. `MyProject/OddUse.lean` importa `MyProject.Odd` e dimostra `oddSum 100 = 10000` con `oddSum_eq`, non per calcolo.

Importa entrambi i file in `MyProject.lean` ed esegui `lake build`. Che cosa succede se `Odd.lean` importa anche `MyProject.OddUse`?
:::

::: exercise exr:ide-twice-sum {level=3 lean=true}
Dimostra in Lean che il doppio della somma $0 + 1 + \dots + n$ è $n(n + 1)$. Usa come modello la dimostrazione di `oddSum_eq` e leggi l'obiettivo dopo ogni riga.

```lean
example (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  sorry
```

Perché l'enunciato è scritto con il fattore 2, e non come divisione per 2?
:::

::: exercise exr:ide-source {level=3 lean=true}
Apri il sorgente del lemma `Finset.sum_range_succ` dal tuo progetto facendo clic sul suo nome (tenendo premuto Ctrl o Cmd). In quale file di Mathlib si trova? La riga che l'editor mostra riguarda i prodotti, non le somme. Leggi la riga sopra e indovina perché. Quale teorema viene subito prima? Leggi la docstring in cima al file e di' in una frase di cosa tratta il file.
:::

::: exercise exr:ide-release-notes {level=4 source=demoura2021}
Lean ha note di versione per ogni rilascio, nel manuale di riferimento del linguaggio su `lean-lang.org`. Scegli due versioni di Lean a distanza di qualche mese. Leggi le note di ogni versione compresa tra le due ed elenca le modifiche che possono rompere un file che funzionava prima: un nome rinominato, una tattica che ora si comporta diversamente, un'opzione che ha cambiato il valore predefinito. Per ogni modifica, indica come un utente scopre che un file è interessato e come si corregge il file. Perché un assistente di dimostrazione non può conservare per sempre ogni vecchio nome e ogni vecchio comportamento?
:::
