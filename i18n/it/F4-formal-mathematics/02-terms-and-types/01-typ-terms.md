---
title: Termini e i loro tipi
source: content/F4-formal-mathematics/02-terms-and-types/01-typ-terms.md
source_hash: "334af8e3"
translator: agent
reviewed_by: ""
---

Nella teoria degli insiemi un oggetto può essere elemento di molti insiemi: il numero 3 sta in $\mathbb{N}$, in $\mathbb{Z}$, in $\mathbb{R}$ e in $\{1, 2, 3\}$. Lean lavora in modo diverso. Ogni oggetto ha esattamente un tipo, fissato quando l'oggetto viene scritto, e Lean lo conosce senza bisogno di una dimostrazione. Questa sezione dice che cosa significa e come Lean trova il tipo.

## Termini e tipi

Un'espressione di Lean è un termine. Numeri, funzioni, enunciati, dimostrazioni e tipi sono tutti termini.

::: definition def:typ-typed-term (Termine tipato) {lean="none: typing is a judgement of the system, not a declaration"}
Un **termine tipato** è un termine $t$ insieme al suo tipo $T$, scritto $t : T$ e letto «$t$ ha tipo $T$». In Lean ogni termine ha esattamente un tipo. Lean lo calcola dal termine e dal contesto, e rifiuta un termine al quale non riesce ad assegnare un tipo.
:::

Il comando `#check` stampa un termine e il suo tipo.

```lean
#check 3
#check (3 : ℝ)
#check true
#check "three"
#check [1, 2, 3]
#check (1, true)
#check ℕ
#check 2 + 2 = 4
```

```text
3 : ℕ
3 : ℝ
Bool.true : Bool
"three" : String
[1, 2, 3] : List ℕ
(1, true) : ℕ × Bool
ℕ : Type
2 + 2 = 4 : Prop
```

Ogni riga è un giudizio $t : T$. Il tipo `List ℕ` è il tipo delle liste di numeri naturali, e `ℕ × Bool` è il tipo delle coppie la cui prima componente sta in `ℕ` e la seconda in `Bool`. Due righe richiedono un commento. Il tipo `ℕ` è a sua volta un termine, di tipo `Type`; la @sec:typ-universes dice che cos'è `Type`. L'enunciato `2 + 2 = 4` è un termine di tipo `Prop`, il tipo delle proposizioni; la @sec:typ-propositions dice quali sono i suoi termini.

Un tipo non è un insieme. Non puoi chiedere se `3` sta in `ℝ`: il giudizio `3 : ℕ` è un fatto su come il termine è stato scritto, non un enunciato che Lean dimostra. Quindi non esiste un termine `3 ∈ ℕ` da dimostrare. Un *insieme* in Mathlib è una cosa diversa, un predicato su un tipo: `{n : ℕ | n < 5}` ha tipo `Set ℕ`, e `3 ∈ {n : ℕ | n < 5}` è un enunciato con una dimostrazione. Il Capitolo 8 torna sugli insiemi.

## Numeri

Il termine `3` da solo ha tipo `ℕ`. Il termine `(3 : ℝ)` ha tipo `ℝ`. Sono termini diversi, e Lean li conserva in modi diversi. Quando Lean legge un numero, cerca il tipo che il posto richiede e, se non c'è nessuno, prende `ℕ`.

```lean
#check (2 : ℕ) + 3
#check (2 : ℝ) + 3
#check 2 + (3 : ℤ)
#eval (7 : ℕ) / 2
#eval (7 : ℚ) / 2
```

```text
2 + 3 : ℕ
2 + 3 : ℝ
2 + 3 : ℤ
3
7 / 2
```

La somma `2 + 3` ha un solo tipo, quindi entrambi i numeri prendono il tipo di quello che è già fissato. Nella seconda riga Lean fa del `3` un numero reale. Nella terza riga il `2` a sinistra diventa un intero, benché Lean lo incontri per primo: Lean raccoglie tutto ciò che sa sull'intero termine prima di fissare i tipi. La divisione mostra perché il tipo conta: in `ℕ`, $7 / 2$ è $3$, mentre in `ℚ` è la frazione $7/2$. Lean non calcola in `ℝ` con `#eval`, perché un numero reale non è un dato che un computer può conservare.

Dietro al numero c'è una funzione. Un numero `n` di un tipo `α` è il termine `OfNat.ofNat n`, che un tipo ottiene da un'*istanza* di `OfNat`. Il Capitolo 4 dice che cos'è un'istanza. Per ora basta sapere che `ℕ`, `ℤ`, `ℚ`, `ℝ` e `ℂ` hanno ciascuno i propri numeri.

## Coercione

Un numero naturale non è un numero reale in Lean, perché ogni termine ha un solo tipo. Quando un numero naturale compare dove è atteso un numero reale, Lean inserisce una funzione che lo manda in `ℝ`. Questa funzione è una *coercione*, e Lean la stampa come una freccia `↑`.

```lean
example (n : ℕ) (x : ℝ) : ℝ := n + x
#check fun (n : ℕ) (x : ℝ) => n + x
```

```text
fun n x => ↑n + x : ℕ → ℝ → ℝ
```

La freccia `↑n` è l'immagine di `n` in `ℝ`. Nella maggior parte dei casi non la vedi, ma cambia le dimostrazioni: un fatto su `n` in `ℕ` non è un fatto su `↑n` in `ℝ` finché un lemma non lo trasferisce. La tattica `push_cast` spinge le frecce giù fino alle variabili, e `norm_cast` usa fatti da entrambi i membri. Il Capitolo 7 mostra entrambi.

::: example ex:typ-sub (La stessa sottrazione in due tipi)
In `ℕ` non esiste $-1$, e Lean definisce $a - b$ uguale a $0$ quando $a < b$. Perciò l'uguaglianza $(n - 1) + 1 = n$ è falsa per $n = 0$ in `ℕ`, e vera per ogni intero.

```lean
example : ((0 : ℕ) - 1) + 1 = 1 := rfl
example (n : ℤ) : (n - 1) + 1 = n := by ring
```

La prima riga dice che in `ℕ` vale $(0 - 1) + 1 = 1$, non $0$. La tattica `ring` dimostra la seconda riga per tutti gli interi. Non la dimostra per `ℕ`, perché lì è falsa. Una dimostrazione sulla sottrazione in `ℕ` richiede l'ipotesi $1 \le n$ e una tattica come `omega` che conosce le regole di `ℕ`.

```lean
example (n : ℕ) (h : 1 ≤ n) : (n - 1) + 1 = n := by omega
```
:::

::: check chk:typ-terms
1. Che cosa risponde Lean a `#check (1 : ℚ) / 3` e a `#check [(1 : ℝ), 2]`?
2. Perché `3 ∈ ℕ` non è un enunciato in Lean, mentre `3 ∈ {n : ℕ | n < 5}` lo è?
3. In `example (a b : ℕ) (h : a < b) : (a : ℤ) - b < 0`, dove Lean inserisce una coercione?
:::
