---
title: Un file Lean
source: content/F4-formal-mathematics/01-lean-and-the-editor/02-ide-file.md
source_hash: "2c002adc"
translator: agent
reviewed_by: ""
---

Un file Lean è un file di testo il cui nome termina con `.lean`. Lean lo legge dall'alto verso il basso, un comando alla volta. Ogni comando può usare ciò che i comandi precedenti hanno definito, e nulla di ciò che viene dopo. Questa sezione esamina un file breve, comando per comando.

## Import e commenti

Un file inizia con i suoi import. La riga `import Mathlib` rende disponibile tutto Mathlib, e i listati di questo libro iniziano con essa. Un import deve precedere ogni altro comando del file.

```lean
import Mathlib

-- A comment runs to the end of the line.
/- A block comment
   can take many lines. -/

/-- The sum of the first `n` odd numbers. -/
def oddSum (n : ℕ) : ℕ := ∑ i ∈ Finset.range n, (2 * i + 1)
```

Lean non legge un commento. Un commento che inizia con `/--` è diverso: è una docstring, e appartiene alla dichiarazione che segue. Quando passi il mouse sul nome `oddSum` ovunque nel file, l'editor mostra la docstring insieme al tipo. Mathlib dà una docstring a ogni definizione, e la documentazione della @sec:ide-help è composta a partire da esse.

Il comando `def` crea una definizione. Qui `oddSum` è una funzione da `ℕ` a `ℕ`. Il suo valore in `n` è la somma di $2i + 1$ sui numeri $i$ in `Finset.range n`, che è l'insieme $\{0, 1, \dots, n - 1\}$. Quindi `oddSum n` è $1 + 3 + \dots + (2n - 1)$, la somma dei primi $n$ numeri dispari.

## Porre domande a Lean

Quattro comandi iniziano con `#`. Non aggiungono nulla al file. Pongono una domanda a Lean, e la risposta appare nell'infoview quando il cursore è sulla riga.

- `#check e` stampa il tipo di `e`.
- `#eval e` calcola il valore di `e` e lo stampa.
- `#print n` stampa la definizione del nome `n`.
- `#print axioms n` stampa gli assiomi da cui `n` dipende (la @sec:ide-errors).

Sotto la definizione, scrivi le righe seguenti. Prima di leggere le risposte, prova a indovinare ognuna.

```lean
#check oddSum
#eval oddSum 10
#check (2 : ℝ)
#check 2 + 2 = 4
#eval (7 : ℤ) - 10
#eval (7 : ℕ) - 10
```

Lean risponde con una riga per ogni comando, come segue.

```text
oddSum (n : ℕ) : ℕ
100
2 : ℝ
2 + 2 = 4 : Prop
-3
0
```

La prima riga dice che `oddSum` prende un numero naturale `n` e restituisce un numero naturale. La seconda dice che $1 + 3 + \dots + 19 = 100$. Nella terza, la notazione `(2 : ℝ)` richiede il numero 2 come numero reale, e la risposta è il tipo `ℝ`. La quarta riga ha una sorpresa: `2 + 2 = 4` non è vero o falso qui, ha un tipo, `Prop`. Un enunciato è un oggetto di Lean di tipo `Prop`, il tipo delle proposizioni. Il Capitolo 2 rende questa idea precisa.

Le ultime due righe mostrano un fatto che hai incontrato nella @sec:what-lean-checks. In `ℤ`, $7 - 10 = -3$. In `ℕ` non esiste $-3$, e Lean definisce $7 - 10$ come $0$. I due numeri `7` sembrano uguali, ma hanno tipi diversi, e quindi la sottrazione è una funzione diversa. Tieni sempre presente il tipo dei numeri che sottrai o dividi.

## Enunciati e dimostrazioni

I comandi `example` e `theorem` enunciano entrambi un fatto e lo dimostrano. Un `theorem` ha un nome, e i comandi successivi possono usarlo tramite il nome. Un `example` non ha nome. Usa `example` per provare un'idea e `theorem` per un fatto che ti serve di nuovo.

```lean
example : oddSum 4 = 16 := by decide

theorem oddSum_eq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => simp [oddSum]
  | succ k ih =>
    rw [oddSum, Finset.sum_range_succ, ← oddSum, ih]
    ring
```

La forma è la stessa ogni volta: il nome (se presente), le variabili tra parentesi, i due punti, l'enunciato, poi `:=` e la dimostrazione. Una dimostrazione che inizia con `by` è una lista di tattiche, come in F1. La prima dimostrazione è una sola tattica, `decide`, che calcola entrambi i membri. La seconda dimostrazione è l'induzione di F1, Capitolo 7, riga per riga. Nel passo, `Finset.sum_range_succ` separa l'ultimo termine della somma, `← oddSum` richiude il resto in `oddSum k`, e `ih` lo sostituisce con `k ^ 2`. Poi `ring` dimostra che $k^2 + (2k + 1) = (k + 1)^2$.

Lean controlla ogni dimostrazione quando la legge. Se la dimostrazione è errata, il nome `oddSum_eq` viene comunque creato, ma con un errore (la @sec:ide-errors). Ora chiedi a Lean dei risultati.

```lean
#check oddSum_eq
#check @Nat.add_comm
#print oddSum
```

Le risposte appaiono qui sotto. Le prime due righe sono enunciati, e l'ultima è la definizione così come Lean la conserva, con `fun n =>` per «la funzione che manda `n` in».

```text
oddSum_eq (n : ℕ) : oddSum n = n ^ 2
Nat.add_comm : ∀ (n m : ℕ), n + m = m + n
def oddSum : ℕ → ℕ :=
fun n => ∑ i ∈ Finset.range n, (2 * i + 1)
```

Il simbolo `@` davanti a un nome chiede a `#check` di mostrare l'enunciato completo, con ogni variabile dopo `∀`. Il nome `Nat.add_comm` è composto da due parti: `Nat` è un namespace, e `add_comm` è il nome al suo interno. Il Capitolo 5 spiega come sono formati i nomi di Mathlib.

## Scrivere i simboli

I file Lean usano molti simboli che non sono sulla tastiera: `ℕ`, `→`, `∀`, `≤`. In VS Code e nell'editor web scrivi un backslash e una breve parola, e l'editor mette il simbolo al loro posto quando scrivi uno spazio. Quindi `\N` produce `ℕ`, e `\to` produce `→`. La @fig:ide-unicode elenca i ventiquattro simboli che questo libro usa più spesso.

::: figure fig:ide-unicode {fig=f4-ide-unicode width=1.0}
Ventiquattro simboli di Lean e le abbreviazioni per scriverli, in quattro gruppi. Scrivi il backslash, le lettere e poi uno spazio. Alcuni simboli hanno più di un'abbreviazione; la tabella ne dà una facile da ricordare.
:::

Non è necessario imparare la tabella. Passa il mouse su un simbolo in un file, e l'editor mostra come scriverlo. Alcuni simboli hanno anche una forma in caratteri ASCII: `->` per `→`, `<=` per `≤`, e `=>` per `↦` dopo `fun`. Mathlib stesso usa i simboli, e così fa questo libro.

::: example ex:ide-ascii (Lo stesso enunciato in due forme)
Le due righe seguenti enunciano lo stesso fatto, una volta con simboli e una volta con caratteri ASCII per la freccia e l'ordine. Lean legge le due righe nello stesso modo.

```lean
example (f : ℕ → ℕ) (h : ∀ n, f n ≤ f (n + 1)) : f 0 ≤ f 1 := h 0
example (f : ℕ -> ℕ) (h : ∀ n, f n <= f (n + 1)) : f 0 <= f 1 := h 0
```

La dimostrazione `h 0` non è una dimostrazione con tattiche. Applica l'ipotesi `h`, che vale per ogni `n`, al numero `0`. Il Capitolo 2 spiega perché questa è una dimostrazione.
:::

::: check chk:ide-file
1. Che cosa stampa `#eval (3 : ℕ) - 5 + 5`, e che cosa stampa `#eval (3 : ℤ) - 5 + 5`?
2. Quali comandi di questa sezione aggiungono un nome al file, e quali pongono solo una domanda?
3. Come si scrive `∀ x ∈ s, x ≤ 3`?
:::
