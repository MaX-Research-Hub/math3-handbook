---
title: Soluzioni
source: content/F4-formal-mathematics/06-lemma-search/solutions.md
source_hash: "30b83b29"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:srch-guess
1. La funzione applicata per ultima compare per prima nel nome, quindi $e^{\ln x} = x$ è `Real.exp_log`. La sua ipotesi $0 < x$ non compare nel nome.

```text
Real.exp_log {x : ℝ} (hx : 0 < x) : Real.exp (Real.log x) = x
```

2. Il lemma dà $\ln 3 \le 3 - 1$, e `linarith` calcola $3 - 1 = 2$.

```lean
example : Real.log 3 ≤ 2 := by
  have h := Real.log_le_sub_one_of_pos (x := 3) three_pos
  linarith
```

3. Cambia `le` in `lt` o viceversa, e aggiungi o togli un suffisso come `_of_pos`. Controlla anche il namespace: prova il nome con il prefisso `Real.` e senza.
:::

::: answer chk:srch-library-search
1. Il lemma `Nat.lt_two_pow_self` afferma $n < 2^n$ per ogni $n$, senza ipotesi. La sua conclusione si unifica con l'obiettivo e non resta nessun nuovo obiettivo, quindi la ricerca chiude l'obiettivo senza `h`.
2. `apply?` controlla solo che la conclusione del lemma si unifichi con l'obiettivo. Non controlla che i nuovi obiettivi siano veri, quindi un suggerimento può lasciare un obiettivo falso come `1 < 1`.
3. Le euristiche scelgono quali termini la ricerca prova. Il termine che viene tenuto passa dal kernel come tutti gli altri termini, quindi un termine sbagliato viene rifiutato. Una dimostrazione trovata da `exact?` è affidabile quanto una che hai scritto tu.
:::

::: answer chk:srch-pattern
1. La query `Real.sqrt (?x ^ 2) = |?x|` trova `Real.sqrt_sq_eq_abs`, l'unica corrispondenza tra 8 dichiarazioni con queste costanti (il 15 dicembre 2026).
2. Sì, può farlo. Ciascun `_` è un buco a sé stante, quindi il pattern corrisponde anche a $\ln a \le b - 1$ con $a \ne b$. I due buchi `?x` devono assumere lo stesso termine. Il 15 dicembre 2026 entrambe le query hanno trovato lo stesso unico lemma, perché Mathlib non ha un lemma nella forma più generale.
3. Il servizio usa una versione più recente di Mathlib rispetto al pin del tuo progetto, quindi il lemma potrebbe essere nuovo o rinominato. Oppure il tuo file non importa il modulo del lemma, che Loogle mostra con il suo nome.
:::

::: answer chk:srch-words
1. Il motore confronta il significato della query con enunciati informali che un modello linguistico ha scritto per ogni lemma. Il nome del lemma non prende parte a questo confronto.
2. Il file apre `namespace Real` prima del lemma, quindi il lemma prende il prefisso `Real.` nel nome completo. La documentazione mostra i nomi completi.
3. Le tattiche `exact?`, `apply?` e `rw?` nel tuo editor, e un `grep` sul sorgente di Mathlib nella cartella `.lake/packages/mathlib` del tuo progetto. Entrambi girano sulla tua macchina.
:::

::: answer chk:srch-missing
1. L'identità usa solo le potenze di un elemento $x$, e queste commutano in ogni anello. Quindi la matematica non ha bisogno della legge commutativa. La dimostrazione sì: `nlinarith` funziona solo negli anelli commutativi, e con `[Ring α]` fallisce al pin con `linarith failed to find a contradiction`. Una versione per `Ring` richiede una dimostrazione scritta a mano.
2. Per le convenzioni il nome è `sq_add_one_pos`. Al pin, `#check sq_add_one_pos` dà `Unknown identifier`, e il 15 dicembre 2026 la query Loogle `⊢ 0 < _ ^ 2 + 1` non ha trovato corrispondenze tra 447 dichiarazioni. La tattica `positivity` dimostra il fatto.
3. I file che definiscono `nlinarith` importano i file di basso livello sugli ordini e sugli anelli. Se un file di basso livello importasse `nlinarith`, il grafo degli import avrebbe un ciclo, e Lean rifiuta un ciclo.
:::

::: answer chk:srch-worked
1. L'unificazione non fa algebra. In `Real.log ?y < ?y - 1` il membro sinistro dà `?y := 1 + x`, e poi il membro destro è il termine `1 + x - 1`, che non è il termine `x`. Nel secondo obiettivo il membro destro è `1 + x - 1` così com'è, quindi i termini coincidono.
2. Usa l'ipotesi `h3 : Real.log (1 + x) < 1 + x - 1`. Tratta `Real.log (1 + x)` come un'unica incognita, e $1 + x - 1 = x$ è aritmetica lineare.
3. Afferma $\ln(1 + x) \le x$, con `≤` e non `<`. L'obiettivo richiede la disuguaglianza stretta. Inoltre il pin non ce l'ha.
:::

## Soluzioni

::: solution exr:srch-exact-ten
Ciascun `exact?` ha stampato una riga sul server, e queste righe la sostituiscono.

```lean
example (a b : ℝ) : |a * b| = |a| * |b| := abs_mul a b
example (a : ℝ) : a ≤ |a| := le_abs_self a
example (x : ℝ) : 0 < Real.exp x := Real.exp_pos x
example (a b : ℝ) (h : a < b) : Real.exp a < Real.exp b := Real.exp_lt_exp.mpr h
example (x : ℝ) : 0 ≤ Real.sqrt x := Real.sqrt_nonneg x
example : Real.log 1 = 0 := Real.log_one
example (n : ℕ) : n < n + 1 := lt_add_one n
example (m n : ℕ) : Nat.gcd m n ∣ m := Nat.gcd_dvd_left m n
example (s t : Finset ℕ) (h : s ⊆ t) : s.card ≤ t.card := Finset.card_le_card h
example (a b : ℝ) : min a b ≤ a := Std.min_le_left
```

La risposta alla (j) sta nel namespace `Std` della libreria base, non in Mathlib. La ricerca prova tutti i nomi importati.
:::

::: solution exr:srch-loogle-five
Il 15 dicembre 2026 il servizio ha dato queste risposte.

| Fatto | Query | Superano il primo passo | Nome |
| --- | --- | --- | --- |
| (a) | `Real.exp (_ + _) = _` | 40 | `Real.exp_add` |
| (b) | `Real.log ?a < Real.log ?b ↔ _` | 25 | `Real.log_lt_log_iff` |
| (c) | `Nat.Prime ?p → ?p ∣ _ * _ → _` | 35 | `Nat.Prime.dvd_or_dvd` |
| (d) | `|?a - ?b| = |?b - ?a|` | 118 | `abs_sub_comm` |
| (e) | `?a ∣ ?b → 0 < ?b → ?a ≤ ?b` | 60 | `Nat.le_of_dvd`, `Int.le_of_dvd` |

In (b) il lemma ha le ipotesi $0 < x$ e $0 < y$, e il pattern non le menziona. In (e) il pattern trova il lemma anche quando le ipotesi arrivano in un altro ordine, perché Loogle fa corrispondere un'ipotesi ovunque nell'enunciato.
:::

::: solution exr:srch-guess-family
```lean
#check Real.add_one_lt_exp
#check Real.exp_pos
#check Real.exp_le_exp
#check Real.exp_lt_exp
```

```text
Real.add_one_lt_exp {x : ℝ} (hx : x ≠ 0) : x + 1 < Real.exp x
Real.exp_pos (x : ℝ) : 0 < Real.exp x
Real.exp_le_exp {x y : ℝ} : Real.exp x ≤ Real.exp y ↔ x ≤ y
Real.exp_lt_exp {x y : ℝ} : Real.exp x < Real.exp y ↔ x < y
```

In (a) la forma stretta aggiunge `lt` e tiene l'ipotesi fuori dal nome. In (c) e (d) il nome dell'`↔` si legge dal membro sinistro.
:::

::: solution exr:srch-rw-choose
Sul server, `rw?` ha stampato questo:

```text
Try this:
  [apply] rw [NonUnitalNormedCommRing.mul_comm]
  -- no goals
```

Il lemma è la legge commutativa per gli anelli normati. Si applica perché $\mathbb{R}$ è un anello di questo tipo, ma le norme non c'entrano nulla con l'obiettivo. La legge generale `mul_comm` fa la stessa riscrittura:

```lean
example (a b c : ℝ) : (a + b) * c = c * (a + b) := by rw [mul_comm]
```

La riscrittura trasforma il membro sinistro in `c * (a + b)`, e poi `rw` chiude l'obiettivo con `rfl`.
:::

::: solution exr:srch-f1-steps
La ricerca `exact?` trova quattro dei cinque lemmi. Sul secondo obiettivo fallisce, perché il fatto richiede un passo di aritmetica dopo `Nat.factorial_pos`.

```lean
open Nat

example (n : ℕ) : 0 < n ! := factorial_pos n
example (n : ℕ) : n ! + 1 ≠ 1 := by have := factorial_pos n; omega
example (m : ℕ) (h : m ≠ 1) : (Nat.minFac m).Prime := Nat.minFac_prime h
example (m : ℕ) : Nat.minFac m ∣ m := Nat.minFac_dvd m
example (p n : ℕ) (hp : 0 < p) (h : p ≤ n) : p ∣ n ! := dvd_factorial hp h
```

Per il terzo obiettivo `exact?` ha stampato `Nat.minFac_prime_iff.mpr h`. Il nome `Nat.minFac_prime` segue dalle convenzioni ed è più corto.
:::

::: solution exr:srch-missing-style
Al pin, `exact?` sull'obiettivo segnala che non riesce a chiuderlo. Il 15 dicembre 2026 la query Loogle `⊢ 0 < _ ^ 2 + _ + 1` non ha trovato alcuna corrispondenza tra 447 dichiarazioni. La somma dei quadrati è $2(x^2 + x + 1) = (x + 1)^2 + x^2 + 1$, e `nlinarith` lo trova a partire dai due suggerimenti.

```lean
example (x : ℝ) : 0 < x ^ 2 + x + 1 := by
  nlinarith [sq_nonneg (x + 1), sq_nonneg x]

namespace F4

/-- In a strictly ordered commutative ring, `x ^ 2 + x + 1` is positive. -/
theorem sq_add_self_add_one_pos {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (x : α) : 0 < x ^ 2 + x + 1 := by
  nlinarith [sq_nonneg (x + 1), sq_nonneg x]

end F4
```

Il nome legge la conclusione da sinistra a destra, come per `F4.sq_sub_self_add_one_pos` della Sezione 6.5.
:::

::: solution exr:srch-apply-read
I primi dieci suggerimenti sul server lasciano questi obiettivi, con `a < b`:

| | Suggerimento | Obiettivi rimasti | Vero? |
| --- | --- | --- | --- |
| 1 | `Nat.add_lt_add` | `a ^ 2 < b ^ 2`, `1 < 1` | no |
| 2 | `Nat.add_lt_add_right` | `a ^ 2 < b ^ 2` | sì |
| 3 | `Nat.add_lt_add_iff_right.mpr` | `a ^ 2 < b ^ 2` | sì |
| 4 | `Nat.add_lt_add_of_lt_of_le` | `a ^ 2 < b ^ 2`, `1 ≤ 1` | sì |
| 5 | `Nat.add_lt_add_of_le_of_lt` | `a ^ 2 ≤ b ^ 2`, `1 < 1` | no |
| 6 | `Nat.add_lt_of_lt_sub` | `a ^ 2 < b ^ 2 + 1 - 1` | sì |
| 7 | `Nat.add_lt_of_lt_sub'` | `1 < b ^ 2 + 1 - a ^ 2` | sì |
| 8 | `Nat.lt_sub_iff_add_lt.mp` | `a ^ 2 < b ^ 2 + 1 - 1` | sì |
| 9 | `Nat.add_lt_iff_lt_sub_right.mpr` | `a ^ 2 < b ^ 2 + 1 - 1` | sì |
| 10 | `Nat.lt_sub_iff_add_lt'.mp` | `1 < b ^ 2 + 1 - a ^ 2` | sì |

I suggerimenti 1 e 5 lasciano l'obiettivo falso `1 < 1`. Il suggerimento 2 lascia l'obiettivo vero più semplice.

```lean
example (a b : ℕ) (h : a < b) : a ^ 2 + 1 < b ^ 2 + 1 := by
  refine Nat.add_lt_add_right ?_ 1
  exact Nat.pow_lt_pow_left h two_ne_zero
```
:::

::: solution exr:srch-worked-exp
Con $1 + x > 0$ nel contesto e l'ipotesi $1 + x < e^x$, `exact?` ha stampato `exact (Real.log_lt_iff_lt_exp h1).mpr h`. Il lemma afferma $\ln a < b \leftrightarrow a < e^b$ per $a > 0$.

```lean
example {x : ℝ} (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < x := by
  have h1 : 0 < 1 + x := by linarith
  have h := Real.add_one_lt_exp h0
  exact (Real.log_lt_iff_lt_exp h1).mpr (by linarith)
```

La dimostrazione ha tre passi, contro cinque della Sezione 6.6, perché $x \ne 0$ è già l'ipotesi di `Real.add_one_lt_exp`. Il `linarith` trasforma $x + 1 < e^x$ in $1 + x < e^x$.
:::

::: solution exr:srch-unify
(a) `?a := a`, `?b := b`, `?c := c`.

(b) `?a := x`.

(c) Nessuna. Il membro sinistro dell'obiettivo è una somma e il membro sinistro della conclusione è un prodotto. Con i due membri scambiati, l'obiettivo è `2 * x = x + x`, e `?a := x`.

(d) `?a := x`, `?b := y`.

(e) Nessuna. I membri sinistri danno `?y := 1 + x`, e poi `?y - 1` è il termine `1 + x - 1`, che non è il termine `x`.

La ricerca può chiudere (a), (b) e (d), e (c) con lo scambio, quando il contesto ha le ipotesi di cui ciascun lemma ha bisogno. Non può chiudere (e).
:::

::: solution exr:srch-words-translate
```lean
example {α β γ : Type*} (f : β → γ) (g : α → β) (hf : Function.Injective f)
    (hg : Function.Injective g) : Function.Injective (f ∘ g) :=
  Function.Injective.comp hf hg
example (p m n : ℕ) (hp : p.Prime) : p ∣ m * n ↔ p ∣ m ∨ p ∣ n :=
  Nat.Prime.dvd_mul hp
example (x : ℝ) : Real.sqrt (x ^ 2) = |x| := Real.sqrt_sq_eq_abs x
example (f g : ℝ → ℝ) (hf : Continuous f) (hg : Continuous g) :
    Continuous (fun x => f x + g x) :=
  Continuous.fun_add hf hg
```

Tutti e quattro i nomi vengono da `exact?`. In (d) la forma `fun x => f x + g x` dà il nome `Continuous.fun_add`. Il lemma `Continuous.add` afferma lo stesso fatto per `f + g`.
:::

::: solution exr:srch-a1-fact
La prima query, `Function.Injective ⇑?f ↔ Function.Surjective ⇑?f`, ha prodotto l'errore `cannot coerce to function ?f`: il pattern non dice che cos'è `?f`. La query per costanti, `LinearMap, Function.Injective, Function.Surjective, FiniteDimensional`, ha trovato 10 dichiarazioni il 15 dicembre 2026, e la seconda di esse è il fatto cercato. La ricerca `exact?` sull'enunciato ha trovato lo stesso lemma.

```lean
example {K V : Type*} [Field K] [AddCommGroup V] [Module K V] [FiniteDimensional K V]
    (f : V →ₗ[K] V) : Function.Injective f ↔ Function.Surjective f :=
  LinearMap.injective_iff_surjective
```

Il lemma chiede solo un anello a divisione `K`, quindi è più generale dell'enunciato di A1.
:::

::: solution exr:srch-time-imports
Il comando `#f4time` qui sotto misura il tempo di un comando all'interno del processo. Lo mettiamo in un file con tre ricerche, una volta per ciascun import.

```text
import Mathlib.Order.Basic
open Lean Elab Command in
elab "#f4time " c:command : command => do
  let t0 ← IO.monoMsNow
  elabCommand c
  let t1 ← IO.monoMsNow
  logInfo m!"{t1 - t0} ms"

#f4time example (a b c : ℕ) (h : a ≤ b) : a + c ≤ b + c := by exact?
#f4time example (a b : ℕ) (h : a < b) : a ≤ b := by exact?
#f4time example (a b : ℕ) : a + b = b + a := by exact?
```

Sul server, sotto carico, le tre ricerche hanno richiesto questi tempi:

| Import | Prima ricerca | Seconda | Terza |
| --- | --- | --- | --- |
| `Mathlib.Order.Basic` | 4,7 s | 0,08 s | 0,15 s |
| `Mathlib` | 120,9 s | 0,37 s | 2,6 s |

La prima ricerca costruisce l'albero del passo 1 a partire da tutte le dichiarazioni importate, e un riferimento globale al processo lo tiene in memoria. Le ricerche successive usano lo stesso albero, quindi pagano solo i passi 2 e 3. La terza ricerca del secondo file costa più della seconda. Una causa probabile è che molti lemmi di Mathlib hanno una conclusione della forma `_ + _ = _ + _`, e la ricerca li prova tutti, anche con i due membri scambiati.
:::

::: solution exr:srch-generalize
La ricerca su $\mathbb{R}$ ha stampato `two_mul_le_add_sq a b`. La dimostrazione richiede solo $(a - b)^2 \ge 0$ e le leggi dell'anello, quindi funziona in un anello commutativo ordinato strettamente.

```lean
theorem F4.two_mul_le_add_sq {α : Type*} [CommRing α] [LinearOrder α]
    [IsStrictOrderedRing α] (a b : α) : 2 * a * b ≤ a ^ 2 + b ^ 2 := by
  nlinarith [sq_nonneg (a - b)]

#check two_mul_le_add_sq
```

```text
two_mul_le_add_sq.{u} {R : Type u} [CommSemiring R] [LinearOrder R] [ExistsAddOfLE R] [MulPosStrictMono R]
  [AddLeftReflectLE R] [AddLeftMono R] (a b : R) : 2 * a * b ≤ a ^ 2 + b ^ 2
```

Mathlib ha il lemma con lo stesso nome, senza il prefisso `F4`. Le sue classi sono più deboli delle nostre: un semianello commutativo, quindi senza opposti, e qualche classe d'ordine. Vale quindi anche in $\mathbb{N}$, dove la nostra dimostrazione fallisce, perché lì $a - b$ non è la differenza. La dimostrazione di Mathlib non può usare $(a - b)^2$. Una versione generale costa più lavoro, ed è per questo che la libreria la enuncia una volta sola, per tutti questi tipi.
:::

::: solution exr:srch-discrimination-tree
La ricerca apre il tipo di ogni dichiarazione importata con `forallTelescope`, così che le ipotesi diventino variabili locali, e tiene solo la conclusione. La funzione `InitEntry.fromExpr` trasforma la conclusione in una lista di etichette: la costante di testa con il suo numero di argomenti, poi le etichette degli argomenti in ordine. Ciascuna variabile o incognita diventa l'etichetta `*`, che corrisponde a ogni termine. L'albero è pigro: viene costruito in blocchi di 6500 dichiarazioni quando la prima ricerca ne ha bisogno, e un riferimento globale al processo lo conserva per le ricerche successive.

Un lemma la cui conclusione è solo `?p` ha la singola etichetta `*`, e un'equazione con tre incognite ha le etichette `Eq * * *`. Un lemma simile sarebbe candidato per ogni obiettivo. Il sorgente esclude queste due forme dall'albero. Le tiene in una lista a parte e le prova solo quando il primo passaggio non trova nulla.

Un lemma la cui conclusione è un'`↔` entra nell'albero tre volte. Entra una volta così com'è, per obiettivi che sono un'`↔`, e una volta con ciascuno tra `Iff.mp` e `Iff.mpr`, per obiettivi che sono uno dei due membri. La risposta mostra allora `.mp` o `.mpr`, come in `Real.exp_lt_exp.mpr h` dell'@exr:srch-exact-ten. La ricerca esclude anche i nomi deprecati e i nomi della metaprogrammazione.
:::

::: solution exr:srch-history
L'articolo dice che varianti di `tidy` e `simp` in Lean 3 potevano elencare lo script e i lemmi che usavano. La traccia è più veloce e meno fragile della ricerca, quindi la chiamata potrebbe sostituirsi da sola nel file [@mathlib2020].

In Lean 4 questa è la regola per tutte le tattiche di ricerca. La tattica `exact?` stampa una riga `exact`, e `apply?` stampa una riga `refine` con gli obiettivi che restano. La tattica `simp?` stampa una chiamata `simp only` con la lista dei lemmi che ha usato:

```lean
example (a b : ℝ) : (a + b) * 0 + a = a := by simp?
```

```text
Try this:
  [apply] simp only [mul_zero, zero_add]
```

Il vantaggio è lo stesso di Lean 3: la riga stampata costa poco da controllare e non dipende dalla ricerca. Una modifica successiva della libreria non può far scegliere alla ricerca un altro lemma nel tuo file. Il limite è che la riga è legata ai nomi della libreria. Quando un lemma viene rinominato o deprecato, la riga si rompe, mentre la chiamata `simp` potrebbe ancora funzionare. Inoltre una lista `simp only` può essere lunga e difficile da leggere. Mathlib tiene `simp` senza lista come ultimo passo di una dimostrazione, e chiede `simp only` altrove, così che una modifica all'insieme dei lemmi di simp rompa meno dimostrazioni.
:::
