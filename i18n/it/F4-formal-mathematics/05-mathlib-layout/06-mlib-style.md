---
title: Stile e linter
source: content/F4-formal-mathematics/05-mathlib-layout/06-mlib-style.md
source_hash: "810f6b06"
translator: agent
reviewed_by: ""
---

Una libreria di 2,4 milioni di righe scritte da centinaia di persone resta leggibile solo se ha un unico stile. Mathlib ha una guida allo stile, e la maggior parte delle sue regole è controllata da programmi chiamati *linter*, che vengono eseguiti a ogni pull request. Alcuni linter funzionano mentre scrivi, altri si eseguono su richiesta con il comando `#lint`.

## Regole di forma

Ogni file inizia con l'intestazione della Sezione 5.3, e ogni definizione ha una docstring, un commento `/-- ... -/` che dice che cos'è. Una riga ha al massimo 100 caratteri. Una dimostrazione per tattiche inizia con `by` alla fine della riga dell'enunciato, e le sue tattiche sono rientrate di due spazi. Una funzione si scrive `fun x ↦ x + 1`, con la freccia `↦`.

I linter di stile sono attivi in Mathlib e disattivi negli altri progetti, a meno che tu non li attivi. Con il linter delle righe lunghe attivo, un enunciato di più di 100 caratteri produce questo avviso:

```text
warning: This line exceeds the 100 character limit, please shorten it!

Note: This linter can be disabled with `set_option linter.style.longLine false`
```

Altri linter fanno parte di Lean e sono attivi ovunque. Il linter delle variabili non usate avvisa riguardo a un'ipotesi che la dimostrazione non usa, come `h` in `theorem F4.foo (n : ℕ) (h : 0 < n) : 0 ≤ n := Nat.zero_le n`. Togli un'ipotesi del genere: ogni utente del teorema dovrebbe comunque dimostrarla.

## Il comando #lint

Il comando `#lint` esegue i linter della libreria sulle dichiarazioni del file corrente. Questo file ha tre difetti.

```text
namespace F4

def triple (n : ℕ) : ℕ := 3 * n

theorem triple_pos (n : ℕ) (h : 0 < n) (k : ℕ) : 0 < triple n := by
  unfold triple
  omega

@[simp] theorem triple_zero_add (n : ℕ) : triple (0 + n) = 3 * n := by
  simp [triple]

end F4

#lint only docBlame unusedArguments simpNF
```

Il comando trova tutti e tre i difetti. Il suo resoconto è un errore, così un progetto non può compilare con difetti al suo interno.

```text
-- Found 3 errors in 3 declarations (plus 2 automatically generated ones) in the current file with 3 linters

/- The `docBlame` linter reports:
DEFINITIONS ARE MISSING DOCUMENTATION STRINGS:
This linter can be disabled with `@[nolint docBlame]`. -/
#check F4.triple /- definition missing documentation string -/

/- The `simpNF` linter reports:
SOME SIMP LEMMAS ARE NOT IN SIMP-NORMAL FORM.
Please change the lemma to make sure their left-hand sides are in simp normal form.
To learn about simp normal forms, see
https://leanprover-community.github.io/extras/simp.html#simp-normal-form
and https://lean-lang.org/doc/reference/latest/The-Simplifier/Simp-Normal-Forms/.
This linter can be disabled with `@[nolint simpNF]`. -/
#check F4.triple_zero_add /- Left-hand side simplifies from
  F4.triple (0 + n)
to
  F4.triple n
using
  simp only [*, @zero_add]
Try to change the left-hand side to the simplified term! -/

/- The `unusedArguments` linter reports:
UNUSED ARGUMENTS.
This linter can be disabled with `@[nolint unusedArguments]`. -/
#check F4.triple_pos /- 1 unused argument:
  argument 3: (k : ℕ) -/
```

Il primo e l'ultimo difetto sono chiari: `triple` non ha una docstring, e `triple_pos` ha un argomento `k` che non usa mai. Il secondo richiede una parola su `simp`. L'attributo `@[simp]` aggiunge un teorema alle regole della tattica `simp`, che riscrive da sinistra a destra. La *forma normale di simp* di un termine è ciò che `simp` ne fa. Una regola di simp il cui membro sinistro non è in forma normale di simp è inutile: `simp` prima riscrive `0 + n` in `n` tramite `zero_add`, e dopo quello il membro sinistro `triple (0 + n)` non compare mai. Il Capitolo 7 spiega `simp`. Ecco il file con i tre difetti corretti. Ora `#lint` riporta che tutte le verifiche sono superate.

```lean
namespace F4

/-- Three times a natural number. -/
def triple (n : ℕ) : ℕ := 3 * n

theorem triple_pos (n : ℕ) (h : 0 < n) : 0 < triple n := by
  unfold triple
  omega

@[simp] theorem triple_add (m n : ℕ) : triple (m + n) = triple m + triple n := by
  unfold triple
  ring

end F4

#lint only docBlame unusedArguments simpNF
```

## Deprecazione

I nomi in Mathlib cambiano, come mostra il caso di `add_le_add_left` nella Sezione 5.5. Un cambio di nome romperebbe ogni progetto che usa il vecchio nome, quindi il vecchio nome resta per alcuni mesi come alias *deprecato*. Al pin, il teorema che ci sono infiniti primi ha un nuovo nome, e il file `Mathlib/Data/Nat/PrimeFin.lean` mantiene quello vecchio con questa riga:

```text
@[deprecated (since := "2026-07-09")] alias infinite_setOf_prime := infinite_setOfPred_prime
```

Una dimostrazione che usa il vecchio nome funziona ancora, con un avviso che dà il nuovo nome:

```text
example : {p | Nat.Prime p}.Infinite := Nat.infinite_setOf_prime
```

```text
warning: `Nat.infinite_setOf_prime` has been deprecated: Use `Nat.infinite_setOfPred_prime` instead

Hint: Replace the deprecated name:
  Nat.infinite_setOfP̲r̲e̲d̲_prime
```

```lean
example : {p | Nat.Prime p}.Infinite := Nat.infinite_setOfPred_prime
```

La data indica quando il vecchio nome potrebbe essere rimosso. Un progetto che passa a una nuova versione di Mathlib dovrebbe prima eliminare ogni avviso di deprecazione, poi procedere. Al pin, Mathlib contiene 5820 nomi deprecati, contati con un programma come quello della Sezione 5.1, che cerca in ogni dichiarazione l'attributo `deprecated`.

## Un posto per ogni fatto

Mathlib enuncia ogni fatto una sola volta, nella sua forma più generale, nel file più basso in cui l'enunciato ha senso. Il fatto `a < b → a ≤ b` è `le_of_lt` per ogni preordine, nella cartella `Order`, non un teorema per `ℕ`, uno per `ℤ` e uno per `ℝ`. Un utente con `h : (2 : ℝ) < 3` scrive `h.le`, e le istanze di classe del Capitolo 4 trovano il preordine di `ℝ`. Due copie di uno stesso fatto dividerebbero i teoremi costruiti su di esse, e ogni utente dovrebbe conoscere entrambe.

Un revisore chiede di un nuovo teorema: è già nella libreria, forse in una forma più generale? Il suo file è abbastanza in basso per tutti i file che ne hanno bisogno? Importa più di quanto serve?

::: check chk:mlib-style
1. Perché `#lint` riporta un errore e non un avviso?
2. Una regola di simp ha il membro sinistro `x * 1`. Perché è inutile?
3. Perché Mathlib mantiene un nome deprecato per alcuni mesi, invece di rimuoverlo subito?
:::
