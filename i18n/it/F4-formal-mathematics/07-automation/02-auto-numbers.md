---
title: Numeri
source: content/F4-formal-mathematics/07-automation/02-auto-numbers.md
source_hash: "9546be96"
translator: agent
reviewed_by: ""
---

Una dimostrazione su carta dice «dato che $2^{10} = 1024$» oppure «dato che 97 è primo» e prosegue. In Lean, un numerale come `1024` è un termine come gli altri e un'equazione tra numerali richiede una dimostrazione. Questa sezione presenta le tattiche che calcolano queste dimostrazioni, e `omega`, che decide l'aritmetica lineare sugli interi.

## norm_num

La tattica `norm_num` valuta espressioni costruite con numerali e operazioni aritmetiche, in qualsiasi tipo in cui abbiano senso:

```lean
example : (2 : ℝ) ^ 10 = 1024 := by norm_num
example : (3 : ℚ) / 4 + 1 / 4 = 1 := by norm_num
example : (17 : ℤ) ∣ 289 := by norm_num
example : Nat.Prime 97 := by norm_num
example : ¬ Nat.Prime 91 := by norm_num
```

Dimostra ogni passaggio del calcolo con un lemma, e calcola con i numerali come la macchina li memorizza, non come successori di zero. Il kernel ha operazioni interne veloci su questi numerali, così anche la verifica della dimostrazione è veloce. Mathlib aggiunge estensioni per altre funzioni. Per `Nat.Prime`, l'estensione calcola il più piccolo fattore del numero maggiore di 1, con una dimostrazione. Il numero è primo quando questo fattore coincide con il numero stesso. Per $91 = 7 \cdot 13$ il fattore è 7. Con questa estensione, `norm_num` ha dimostrato che 1 000 003 è primo sul server di questo libro, entro un limite di 1000 heartbeats, la misura del lavoro della Sezione 7.6.

`norm_num` esegue anche `simp` con il insieme di simp, così chiude molti obiettivi che mescolano numerali e variabili, come `x + 0 * 3 = x`. Usa `norm_num [h]` per darle altri lemmi, come con `simp`.

## decide

La Sezione 4.7 ha introdotto la classe `Decidable`. Un'istanza di `Decidable p` è un algoritmo che restituisce una dimostrazione di `p` oppure una dimostrazione di `¬ p`. La tattica `decide` esegue questo algoritmo nel kernel. Quando la risposta è «vero», la dimostrazione di `p` è il risultato:

```lean
example : 2 ^ 10 = 1024 := by decide
example : ∀ n < 10, n * n < 100 := by decide
example : Nat.Prime 97 := by decide
```

Il secondo obiettivo quantifica su un intervallo limitato, e l'istanza controlla i dieci casi uno alla volta. Il kernel calcola sviluppando le definizioni, che è lento, e `decide` si ferma a un limite. Per `Nat.Prime 1009` ha fallito con `maximum recursion depth has been reached`. La variante `decide +kernel` salta la prima valutazione da parte dell'elaboratore e chiede direttamente al kernel; ha dimostrato `Nat.Prime 1009` senza il limite. Per numeri grandi, `norm_num` è lo strumento migliore.

`decide` richiede un obiettivo senza variabili libere e un'istanza decidibile. Un obiettivo su `ℝ` con una variabile libera non soddisfa nessuna delle due richieste:

```text
example (x : ℝ) : x ^ 2 = 4 → x = 2 := by decide
error: Expected type must not contain free variables
  x ^ 2 = 4 → x = 2
```

Le due tattiche mostrano due idee di automazione. `norm_num` costruisce una dimostrazione passo per passo a partire da lemmi. `decide` esegue un algoritmo la cui correttezza è un teorema, e il kernel si fida del risultato perché possiede il teorema. La definizione seguente copre la seconda idea.

::: definition def:auto-decision-procedure (Procedura di decisione) {lean="none: a notion about algorithms and classes of statements, not one declaration"}
Una **procedura di decisione** per una classe di enunciati è un algoritmo che prende un enunciato della classe, si ferma dopo un numero finito di passi, e risponde «vero» esattamente quando l'enunciato è vero. In Lean, una procedura di decisione è una tattica che restituisce anche una dimostrazione quando risponde «vero».
:::

## omega

La tattica `omega` decide l'aritmetica lineare su `ℕ` e `ℤ`. I suoi obiettivi e le sue ipotesi sono equazioni, disuguaglianze e divisibilità per costanti, tra espressioni lineari in variabili intere. Un'espressione lineare è una somma di costanti moltiplicate per variabili. `omega` conosce anche `/` e `%` per una costante, e la sottrazione in `ℕ`, che si ferma a zero:

```lean
example (n : ℕ) (h : n % 2 = 1) : (n + 1) % 2 = 0 := by omega
example (a b : ℕ) (h : a ≤ b) : b - a + a = b := by omega
example (a b : ℕ) (h : a - b = 3) : a = b + 3 := by omega
example (x y : ℤ) (h1 : 2 * x + 3 * y = 7) (h2 : x - y = 1) : x = 2 := by omega
example (x : ℤ) (h : 3 * x = 5) : False := by omega
```

L'ultimo obiettivo è falso su `ℚ`, dove $x = 5/3$, ma vero su `ℤ`, e `omega` conosce la differenza. Per una sottrazione `b - a` in `ℕ`, `omega` distingue i casi $a \le b$ e $b < a$, dove `b - a` vale $b - a$ oppure $0$.

Quando `omega` fallisce, stampa valori delle variabili che soddisfano le ipotesi che ha potuto leggere, ma non l'obiettivo. Ogni prodotto di due variabili, o altro termine non lineare, è un atomo per `omega`: una nuova variabile di cui non sa nulla. Qui legge `a * b` come un atomo di questo tipo:

```text
example (a b : ℕ) (h : a * b = 6) : a ≤ 6 := by omega
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  c ≥ 7
where
 c := ↑a
```

Su `ℝ`, `omega` non legge nulla e dice `No usable constraints found`. Per i numeri reali, usa `linarith` della Sezione 7.4.

L'aritmetica lineare sugli interi ha una procedura di decisione. Questo è un vecchio teorema di logica.

::: proposition prop:auto-presburger (Presburger) {lean="none: a theorem about a first-order theory; its proof by quantifier elimination belongs to F8"}
Esiste una procedura di decisione per gli enunciati del primo ordine sugli interi costruiti con variabili, le costanti $0$ e $1$, l'addizione, l'ordine $<$ e i connettivi logici e i quantificatori. Il prodotto di due variabili non è ammesso.
:::

Presburger lo dimostrò nel 1929 con l'eliminazione dei quantificatori, uno alla volta [@presburger1929]. Con la moltiplicazione, non esiste nessuna procedura di decisione, per il teorema di incompletezza che F2 enuncia e F5 dimostra. `omega` gestisce gli enunciati senza quantificatori interni, che sono i più comuni nelle dimostrazioni. La Sezione 7.6 mostra che l'`omega` di Lean non decide ancora nemmeno tutti questi enunciati.

## Conversioni

Il numero `n : ℕ` e il numero `(n : ℤ)` sono termini diversi. Il secondo è la conversione (*cast*) di `n` a `ℤ`, scritto `↑n` nella visualizzazione dell'obiettivo. Una dimostrazione spesso passa da `ℕ`, `ℤ`, `ℚ` a `ℝ`, e le conversioni intralciano le altre tattiche. La tattica `push_cast` spinge le conversioni verso l'interno con lemmi come `Nat.cast_add`, così che restino solo sulle variabili:

```lean
example (n : ℕ) : ((n + 1 : ℕ) : ℤ) = (n : ℤ) + 1 := by push_cast; ring
```

La tattica `norm_cast` le spinge verso l'esterno, e `exact_mod_cast h` chiude un obiettivo con un'ipotesi `h` che ne differisce solo per le conversioni:

```lean
example (a b : ℕ) (h : (a : ℤ) + 2 = b) : a + 2 = b := by exact_mod_cast h
example (a b : ℕ) (h : a + 2 = b) : (a : ℝ) + 2 = b := by exact_mod_cast h
```

La conversione da `ℕ` a `ℤ` conserva l'addizione e la moltiplicazione. La sottrazione è diversa: `((5 - 7 : ℕ) : ℤ)` vale $0$, non $-2$. Quindi `push_cast` spinge una conversione dentro `a - b` solo quando può dimostrare $b \le a$. Dalle l'ipotesi, oppure usa `omega`, che conosce la regola per la sottrazione tra numeri naturali:

```lean
example (a b : ℕ) (h : b ≤ a) : ((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ) := by push_cast [h]; ring
example (a b : ℕ) (h : b ≤ a) : ((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ) := by omega
```

Senza `[h]`, `push_cast` lascia la conversione su `a - b`, e `ring` fallisce sull'obiettivo `↑(a - b) = ↑a - ↑b`.

::: check chk:auto-numbers
1. Perché `decide` dimostra `Nat.Prime 97` ma si ferma su `Nat.Prime 1009`, mentre `norm_num` dimostra entrambi?
2. `omega` dimostra `∀ x : ℤ, 2 * x ≠ 1`? Dimostra `(x : ℤ) * x ≥ 0`? Perché?
3. `((a - b : ℕ) : ℤ) = (a : ℤ) - (b : ℤ)` è vero per tutti `a b : ℕ`?
:::
