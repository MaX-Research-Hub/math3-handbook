---
title: Le convenzioni di denominazione
source: content/F4-formal-mathematics/05-mathlib-layout/05-mlib-naming.md
source_hash: "6077d163"
translator: agent
reviewed_by: ""
---

In Mathlib, il nome di un teorema è determinato dal suo enunciato secondo regole fisse, così spesso puoi indovinare un nome che non hai mai visto e leggere un enunciato da un nome.

::: definition def:mlib-naming-convention (Convenzione di denominazione) {lean="none: a rule for writers and reviewers, not a declaration"}
Le **convenzioni di denominazione** di Mathlib sono le regole che assegnano a una dichiarazione il nome in base alla sua natura e al suo enunciato. Un teorema riceve un nome in `snake_case` formato dalle parole corrispondenti ai simboli della sua conclusione, lette da sinistra a destra, seguite da `_of_` e dalle parole corrispondenti alle sue ipotesi.
:::

## Le maiuscole di un nome

La maiuscola di un nome indica di che tipo è la dichiarazione.

- I teoremi e tutte le dimostrazioni di proposizioni hanno nomi in `snake_case`: `mul_comm`, `le_of_lt`.
- I tipi, le proposizioni, le strutture e le classi hanno nomi in `UpperCamelCase`: `Finset`, `LinearMap`, `Module`.
- Una funzione segue le maiuscole di ciò che restituisce. `Nat.Prime` restituisce una proposizione, quindi è in `UpperCamelCase`. `Nat.succ` e `Finset.card` restituiscono numeri, quindi sono in `lowerCamelCase`.
- Un nome in `UpperCamelCase` che fa parte del nome di un teorema viene scritto in `lowerCamelCase`: `Nat.prime_def_lt` è un teorema su `Nat.Prime`.

## Simboli come parole

La tabella riporta le parole corrispondenti ai simboli più comuni.

| Simbolo | Parola | Simbolo | Parola | Simbolo | Parola |
| --- | --- | --- | --- | --- | --- |
| `+` | `add` | `≤` | `le` | `0` | `zero` |
| `*` | `mul` | `<` | `lt` | `1` | `one` |
| `-` (binario) | `sub` | `=` | `eq` | `⊆` | `subset` |
| `-` (unario) | `neg` | `≠` | `ne` | `∣` | `dvd` |
| `/` | `div` | `¬` | `not` | `∈` | `mem` |
| `⁻¹` | `inv` | `↔` | `iff` | `∑` | `sum` |
| `^` | `pow` | `∧`, `∨` | `and`, `or` | `∘` | `comp` |

Alcuni fatti su $0$ hanno parole loro: `pos` per `0 < a`, `nonneg` per `0 ≤ a`, `neg` per `a < 0`, `nonpos` per `a ≤ 0` e `ne_zero` per `a ≠ 0`. Mathlib esprime i fatti con `≤` e `<`, non con `≥` e `>`, quindi un nome con `ge` o `gt` è raro: `ne_of_gt` è uno di questi e la sua ipotesi è `b < a`. Le parole per le leggi sono brevi: `comm`, `assoc`, `refl`, `symm`, `trans`, `antisymm`, `cancel`, `inj`.

Le parole seguono l'ordine dei simboli, quindi `mul_add` riguarda `a * (b + c)` e `add_mul` riguarda `(a + b) * c`. Per un'equazione, il nome spesso descrive solo il membro sinistro: `zero_add` è `0 + a = a` e `two_mul` è `2 * n = n + n`.

## Conclusioni e ipotesi

Il nome inizia con la conclusione. Le ipotesi vengono dopo `_of_`, nell'ordine in cui compaiono. La @fig:mlib-name-parts seziona due nomi nelle loro parti.

::: figure fig:mlib-name-parts {fig=f4-mlib-name-parts width=0.65}
Due nomi di Mathlib sezionati in parole. `Nat.succ_le_iff` è nel namespace `Nat` e le sue parole sono i simboli del suo membro sinistro, poi `iff`. `le_of_lt` nomina la sua conclusione `le`, poi `of`, poi la sua ipotesi `lt`.
:::

Un teorema il cui enunciato è `↔` nomina il suo membro sinistro e poi `iff`, oppure entrambi i membri quando il membro sinistro non basta per distinguere il teorema. Molti nomi omettono le ipotesi che sono chiare dal contesto. Questa tabella riporta nomi dalla versione corrente con i relativi enunciati, come li stampa `#check`.

| Nome | Enunciato | Lettura |
| ------------------------ | ---------------------------------- | ------------------------------------ |
| `le_of_lt` | `a < b → a ≤ b` | `le`, da `lt` |
| `lt_of_le_of_lt` | `a ≤ b → b < c → a < c` | `lt`, da `le` e `lt` |
| `mul_pos` | `0 < a → 0 < b → 0 < a * b` | `a * b` è positivo |
| `sq_nonneg` | `0 ≤ a ^ 2` | un quadrato non è negativo |
| `ne_of_gt` | `b < a → a ≠ b` | `ne`, da `gt` |
| `Nat.succ_le_iff` | `m.succ ≤ n ↔ m < n` | il membro sinistro, poi `iff` |
| `not_lt` | `¬a < b ↔ b ≤ a` | il membro sinistro, poi nulla |
| `lt_iff_le_and_ne` | `a < b ↔ a ≤ b ∧ a ≠ b` | entrambi i membri |
| `Nat.pos_of_ne_zero` | `n ≠ 0 → 0 < n` | `pos`, da `ne_zero` |
| `Finset.card_le_card` | `s ⊆ t → s.card ≤ t.card` | solo la conclusione |
| `Nat.Prime.two_le` | `Nat.Prime p → 2 ≤ p` | nel namespace dell'ipotesi |
| `Odd.add_odd` | `Odd a → Odd b → Even (a + b)` | nel namespace della prima ipotesi |

Le ultime due righe mostrano nomi creati per la notazione con punto: il teorema si trova nel namespace del tipo della prima ipotesi, così che `hp.two_le` funziona per `hp : p.Prime`, come nella Sezione 5.4.

Con queste regole puoi scrivere una dimostrazione partendo da un'ipotesi sul nome, e Lean ti dice subito se l'ipotesi è sbagliata:

```lean
example (a b : ℝ) (ha : 0 < a) (hb : 0 < b) : 0 < a * b := mul_pos ha hb
example (a : ℝ) : 0 ≤ a ^ 2 := sq_nonneg a
example (m n : ℕ) (h : m < n) : m.succ ≤ n := Nat.succ_le_iff.mpr h
example (a b : ℤ) (h : a < b) : a ≤ b := le_of_lt h
example (a b c : ℝ) (hc : 0 < c) (h : a * c ≤ b) : a ≤ b / c := (le_div_iff₀ hc).mpr h
```

## Sinistra, destra, apici e pedici

Quando due teoremi differiscono solo per il lato in cui sta un termine, le parole `left` e `right` indicano quale lato. Le due leggi di cancellazione della sottrazione:

```lean
#check add_sub_cancel_left
#check add_sub_cancel_right
```

```text
add_sub_cancel_left.{u_3} {G : Type u_3} [AddCommGroup G] (a b : G) : a + b - a = b
add_sub_cancel_right.{u_1} {G : Type u_1} [AddGroup G] (a b : G) : a + b - b = a
```

A quale termine si riferisce la parola è una scelta che varia da una famiglia di teoremi all'altra e una scelta può cambiare. Alla fine del 2023, `add_le_add_left` enunciava `b ≤ c → a + b ≤ a + c`, con il termine fisso `a` a sinistra. Al pin enuncia l'altra forma:

```lean
#check add_le_add_left
```

```text
add_le_add_left.{u_1} {α : Type u_1} {b c : α} [Add α] [LE α] [i : AddRightMono α] (bc : b ≤ c) (a : α) :
  b + a ≤ c + a
```

Quindi controlla un nome con `left` o `right` prima di usarlo. L'apice `'` contrassegna una variante di un teorema che ha il nome senza apice, spesso con ipotesi diverse o una classe più debole. Il pedice `₀` contrassegna una versione per una struttura con zero, come un campo o un gruppo con zero: `le_div_iff₀` richiede `0 < c` ed è enunciato per un qualsiasi `GroupWithZero` con un ordine.

## Trovare un nome

Quando le regole danno un nome che non esiste, Lean risponde `Unknown identifier`. A quel punto la tattica `exact?` della Sezione 1.6 cerca nella libreria un teorema che chiuda l'obiettivo. Il Capitolo 6 presenta questa ricerca e le altre: per la forma di un enunciato e per un enunciato in parole.

::: check chk:mlib-naming
1. Indovina il nome del teorema `a * b = b * a` e quello del teorema `0 ≤ a → 0 ≤ b → 0 ≤ a + b`.
2. Leggi l'enunciato di `Nat.lt_succ_iff`.
3. Che cosa dice `div_self` e quale ipotesi deve avere?
:::
