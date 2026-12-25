---
title: Esercizi
source: content/F4-formal-mathematics/05-mathlib-layout/exercises.md
source_hash: "aa62da3b"
translator: agent
reviewed_by: ""
---

::: exercise exr:mlib-guess-ten {level=1 lean=true}
Indovina i nomi di questi dieci fatti dalle convenzioni della Sezione 5.5, poi verifica ogni ipotesi con `#check`: $a + b = b + a$; $a \cdot (b \cdot c) = (a \cdot b) \cdot c$; $a + 0 = a$; $a \cdot 0 = 0$; $a - a = 0$; $a < b \to b < c \to a < c$; $a \le b \to b \le a \to a = b$; $0 \le |a|$; $0 < a \to 0 < b \to 0 < a + b$; $\neg (a < a)$.
:::

::: exercise exr:mlib-find-files {level=1 lean=true}
Con la funzione `F4.moduleOf` della Sezione 5.2, trova i moduli che dichiarano `Finset.card`, `Real.sqrt`, `Matrix.det`, `Nat.gcd` e `ZMod`. Per ciascuno, di' se la cartella principale è quella che ti aspettavi.
:::

::: exercise exr:mlib-read-header {level=1}
Ecco l'intestazione di un file nello stile di Mathlib.

```text
module

public import Mathlib.Algebra.Order.Ring.Lemmas
public import Mathlib.Data.Nat.Prime.Defs
import Mathlib.Tactic.NormNum

/-!
# Primes are at least two
-/
```

(a) Quali file importa questo file? (b) Un file `B` importa questo file e nient'altro. Quali dei tre file può usare `B`? (c) Qual è la profondità di questo file se i tre file importati hanno profondità 40, 30 e 55?
:::

::: exercise exr:mlib-dot-read {level=1 lean=true}
Siano `h : a ≤ b` e `h' : b ≤ c` per numeri reali, e sia `hp : p.Prime` per un numero naturale `p`. Di' cosa rappresenta ciascun termine, poi verificalo con `#check`: `h.trans h'`, `h.antisymm`, `hp.two_le`, `hp.pos`, `p.succ`.
:::

::: exercise exr:mlib-names-to-statements {level=2 lean=true}
Scrivi gli enunciati di questi cinque teoremi a partire dai loro nomi, poi confronta con `#check`: `mul_self_nonneg`, `Nat.lt_succ_iff`, `neg_add_cancel`, `abs_sub_comm`, `Nat.le_of_lt_succ`.
:::

::: exercise exr:mlib-import-chain {level=2 lean=true}
Il file `Mathlib.LinearAlgebra.Dimension.Finrank` importa `Mathlib.Order.Basic` attraverso altri file. Trova una catena di import dal primo al secondo leggendo le intestazioni. Quanto è lunga la tua catena, e qual è la lunghezza minima che le profondità dei due file consentono?
:::

::: exercise exr:mlib-namespace-file {level=2 lean=true}
Scrivi un file con un namespace `F4.Seq` che definisca `/-- La somma dei primi n numeri dispari. -/ def oddSum : ℕ → ℕ` per ricorsione, e dimostri `oddSum n = n ^ 2` come teorema `oddSum_eq_sq`. Usa il teorema fuori dal namespace due volte: una volta con il nome completo, e una volta dopo `open F4.Seq in`.
:::

::: exercise exr:mlib-section-variables {level=2 lean=true}
Enuncia tre fatti su un ordine lineare in una sezione con `variable {α : Type*} [LinearOrder α] (a b c : α)`: `min a b ≤ a`, `min a b = min b a`, e `max a b ≤ c ↔ a ≤ c ∧ b ≤ c`. Dimostra ciascuno con un teorema di Mathlib. Poi usa `#check` su ogni teorema dopo la fine della sezione, e di' quali variabili ciascuno ha preso.
:::

::: exercise exr:mlib-lint-repair {level=2 lean=true}
Questo file ha quattro difetti che `#lint` o i linter di Lean trovano. Trovali e ripara il file in modo che `#lint` passi.

```text
namespace F4

def sq (n : ℕ) : ℕ := n * n

theorem sq_pos (n : ℕ) (h : 0 < n) (m : ℕ) : 0 < sq n := by
  unfold sq
  exact Nat.mul_pos h h

@[simp] theorem sq_add_zero (n : ℕ) : sq (n + 0) = n * n := rfl

theorem sq_le (n : ℕ) (h : 1 ≤ n) : n ≤ sq n := Nat.le_mul_self n

end F4
```
:::

::: exercise exr:mlib-folder-count {level=3 compute=true}
Esegui `examples/F4/mathlibstats` su un checkout di Mathlib, e conta i file e le righe di `NumberTheory`. Poi conta le righe che iniziano con `theorem` o `lemma` in ogni cartella principale, e indica le cinque cartelle con il maggior numero di teoremi per mille righe. Perché questo non è il numero dei teoremi?
:::

::: exercise exr:mlib-rename {level=3 lean=true}
Questi teoremi sono corretti, ma i loro nomi violano le convenzioni della Sezione 5.5. Dai a ciascuno un nome che Mathlib userebbe, e verifica con `#check` se Mathlib lo ha già.

```text
theorem positive_product (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a * b := mul_pos ha hb
theorem SquareNonneg (a : ℝ) : 0 ≤ a * a := mul_self_nonneg a
theorem le_from_lt (a b : ℕ) (h : a < b) : a ≤ b := le_of_lt h
theorem two_times (n : ℕ) : n + n = 2 * n := (two_mul n).symm
theorem prime_ge_2 (p : ℕ) (hp : p.Prime) : 2 ≤ p := hp.two_le
```
:::

::: exercise exr:mlib-reverse-closure {level=3 compute=true}
Aggiungi a `examples/F4/mathlibstats` una funzione che conti, per un file $b$, i file che importano $b$ direttamente o attraverso altri file. Provala su `tiny` (Sezione 5.3), poi su `Mathlib.Order.Basic` e `Mathlib.LinearAlgebra.FiniteDimensional.Lemmas` al pin; il testo dà 7933 e 1673. Perché una modifica a un file con un conteggio elevato costa più di una modifica a un file con una profondità elevata?
:::

::: exercise exr:mlib-depth-proof {level=3}
Sia $G$ un grafo orientato finito privo di cicli. (a) Dimostra che $G$ ha un vertice senza archi in uscita. (b) Dimostra che i vertici di $G$ possono essere elencati in modo che ogni arco vada da un vertice successivo a uno precedente. (c) Spiega come l'@alg:mlib-count può dare un elenco di questo tipo, e perché questo è un ordine in cui i file possono essere compilati.
:::

::: exercise exr:mlib-one-library {level=4 source=mathlib2020}
Leggi l'articolo del 2020 su Mathlib , sulla sua comunità e sul suo progetto. Scrivi una pagina con due ragioni per una libreria unica invece di una parte centrale con progetti separati, e due costi di questa scelta. Usa i conteggi di questo capitolo a sostegno.
:::

::: exercise exr:mlib-port {level=4 source=baanen2025}
Leggi il resoconto del passaggio da Lean 3 a Lean 4 nell'articolo del 2025 sulla manutenzione di Mathlib. Di' perché il passaggio avvenne nell'ordine del grafo degli import, e cosa dice la @fig:mlib-import-depth sul tempo richiesto. Dai una modifica alle convenzioni di denominazione che è arrivata con Lean 4.
:::
