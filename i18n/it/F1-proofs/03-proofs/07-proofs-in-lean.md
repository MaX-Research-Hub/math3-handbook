---
title: Dimostrazioni in Lean
source: content/F1-proofs/03-proofs/07-proofs-in-lean.md
source_hash: "13925a23"
translator: agent
reviewed_by: ""
---

Questa sezione scrive in Lean alcune dimostrazioni del capitolo. Leggi i listati lentamente e confronta ogni riga con la dimostrazione su carta. Non devi eseguirli adesso. In Lean, una dimostrazione in modalità tattica è un elenco di comandi, le tattiche, dopo la parola `by`. Ogni tattica modifica ciò che resta da dimostrare.

## L'obiettivo e il contesto

In ogni punto di una dimostrazione Lean mostra due cose: il contesto, che è l'elenco degli oggetti e delle ipotesi a disposizione, e l'obiettivo, che è ciò che devi ancora dimostrare. L'obiettivo viene dopo il simbolo `⊢`. La @fig:pf-lean-goal li mostra per la somma di due interi pari.

::: figure fig:pf-lean-goal {fig=f1-lean-goal-view width=0.9}
Il contesto e l'obiettivo in Lean. (a) Dopo `intro`: due interi, due ipotesi e l'obiettivo `Even (m + n)`. (b) Dopo `rcases` su entrambe le ipotesi: gli interi $r$ e $s$, e l'obiettivo con $m$ e $n$ sostituiti.
:::

Mathlib, la libreria di matematica per Lean, contiene le parole `Even` e `Odd`. Scrive `Even n` come «esiste un $r$ tale che $n = r + r$», che è $n = 2r$ in un'altra forma. Scrive `Odd n` come «esiste un $k$ tale che $n = 2k + 1$», come fa la @def:odd.

## intro, rcases ed exact

Ecco la @prop:sum-of-odds-even in Lean.

```lean
example : ∀ m n : ℤ, Odd m → Odd n → Even (m + n) := by
  intro m n hm hn
  rcases hm with ⟨k, hk⟩
  rcases hn with ⟨l, hl⟩
  exact ⟨k + l + 1, by omega⟩
```

Riga per riga:

1. `intro m n hm hn` significa «siano $m$ e $n$ interi, e supponi che siano dispari». Sposta il «per ogni» e le ipotesi dall'obiettivo al contesto.
2. `rcases hm with ⟨k, hk⟩` scompone l'ipotesi «$m$ è dispari». Fornisce un testimone `k` e il fatto `hk : m = 2 * k + 1`. È il «per la @def:odd esiste un intero $k$ con $m = 2k + 1$».
3. La riga successiva fa lo stesso per $n$, con la lettera `l`. Anche Lean ha bisogno di due lettere (@pit:pf-same-letter).
4. `exact ⟨k + l + 1, by omega⟩` fornisce il testimone $k + l + 1$ per «$m + n$ è pari», e una dimostrazione dell'equazione $m + n = (k + l + 1) + (k + l + 1)$. La tattica `omega` dimostra equazioni e disuguaglianze di questo tipo sugli interi, a partire dalle ipotesi `hk` e `hl`.

La parola `exact` dice: ecco una dimostrazione completa dell'obiettivo. Se la dimostrazione non corrisponde all'obiettivo, Lean segnala un errore e la dimostrazione non viene accettata.

## apply

La tattica `apply` usa un teorema la cui tesi corrisponde all'obiettivo. Gli obiettivi che restano sono le ipotesi del teorema. In Mathlib, `Odd.mul` afferma che il prodotto di due numeri dispari è dispari, come fa la @prop:pf-odd-product.

```lean
example (n : ℤ) (h : Odd n) : Odd (n * n) := by
  apply Odd.mul
  · exact h
  · exact h
```

Dopo `apply Odd.mul` ci sono due obiettivi, `Odd n` e `Odd n`, uno per ogni fattore. Ogni punto `·` inizia la dimostrazione di un obiettivo.

## Casi

La tattica `rcases` suddivide anche un «oppure» in casi. Mathlib dimostra la @prop:even-or-odd come `Int.even_or_odd`. Ecco la @prop:pf-consecutive-product, con i due casi della @fig:pf-cases-tree.

```lean
example (n : ℤ) : Even (n * (n + 1)) := by
  rcases Int.even_or_odd n with ⟨k, hk⟩ | ⟨k, hk⟩
  · exact ⟨k * (2 * k + 1), by rw [hk]; ring⟩
  · exact ⟨(2 * k + 1) * (k + 1), by rw [hk]; ring⟩
```

La barra `|` separa i due casi. Nel primo caso `hk : n = k + k`, e nel secondo caso `hk : n = 2 * k + 1`. La tattica `rw [hk]` sostituisce $n$ con il membro di destra di `hk`, e `ring` dimostra l'equazione mediante le regole dell'algebra.

## Contronominale e assurdo

La tattica `by_contra h` inizia una dimostrazione per assurdo. Aggiunge la negazione dell'obiettivo al contesto come `h`, e il nuovo obiettivo è `False`. Ecco la direzione difficile della @prop:square-even-iff.

```lean
example (n : ℤ) (h : Even (n ^ 2)) : Even n := by
  by_contra hn
  rw [Int.not_even_iff_odd] at hn
  have h2 : Odd (n ^ 2) := hn.pow
  rw [← Int.not_even_iff_odd] at h2
  exact h2 h
```

La seconda riga trasforma «$n$ non è pari» in «$n$ è dispari», come fa la @prop:even-or-odd su carta. La terza riga afferma che il quadrato di un numero dispari è dispari. La quarta riga trasforma questo in «$n^2$ non è pari», e l'ultima riga lo mette insieme a `h`, che afferma che $n^2$ è pari. Un enunciato e la sua negazione insieme dimostrano `False`.

Il teorema della @sec:proof-by-contradiction è in Mathlib come `irrational_sqrt_two`. Il suo enunciato è `Irrational √2`, dove `Irrational x` significa che $x$ non è uguale a nessun numero razionale. La sua dimostrazione in Mathlib usa fatti più generali sui numeri primi.

## Un controesempio

Un controesempio in Lean è una dimostrazione di una negazione. L'obiettivo `¬ ∀ n, ...` significa «se questo vale per tutti gli $n$, allora `False`». Quindi supponiamo l'enunciato e lo applichiamo al controesempio.

```lean
example : ¬ ∀ n : ℕ, Nat.Prime (n ^ 2 + n + 41) := by
  intro h
  have h40 := h 40
  norm_num at h40
```

Qui `h 40` afferma che $40^2 + 40 + 41$ è primo. La tattica `norm_num` calcola questo numero, trova il fattore 41 e così trasforma `h40` in `False`. Questo è l'@ex:pf-euler-fails in tre righe.

::: check chk:pf-lean
1. Nel primo listato, quali sono il contesto e l'obiettivo dopo la riga `rcases hn with ⟨l, hl⟩`?
2. Nel primo listato, modifica l'enunciato in `Even (m - n)`. Quale riga deve cambiare e come?
3. Nel listato con `apply`, perché ci sono due obiettivi dopo `apply Odd.mul`?
:::
