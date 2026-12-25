---
title: Soluzioni
source: content/F4-formal-mathematics/01-lean-and-the-editor/solutions.md
source_hash: "b534a09a"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:ide-install
1. `elan` è proprio lo strato più basso. `lake build` esegue Lake dalla toolchain e verifica il tuo progetto rispetto a Mathlib, quindi usa tutti e quattro gli strati. `lean --version` esegue la toolchain scelta da elan e ne stampa la versione.
2. Chiudi il file e apri la cartella del progetto (la cartella con `lakefile.toml`) con «Open Folder». Poi apri `Basic.lean` dall'elenco dei file della cartella.
3. Per esempio: scegliere la versione di Lean e di Mathlib, tenere un progetto con molti file che si importano l'uno con l'altro e costruirlo con `lake build`, e lavorare senza connessione a internet.
:::

::: answer chk:ide-file
1. `#eval (3 : ℕ) - 5 + 5` stampa `5`, poiché in `ℕ` la differenza $3 - 5$ è $0$. `#eval (3 : ℤ) - 5 + 5` stampa `3`.
2. `def` e `theorem` aggiungono un nome. `example` verifica un enunciato e la sua dimostrazione ma non aggiunge alcun nome. `#check`, `#eval` e `#print` pongono solo una domanda.
3. `\forall x \in s, x \le 3`, con uno spazio dopo ogni abbreviazione. L'editor lo trasforma in `∀ x ∈ s, x ≤ 3`.
:::

::: answer chk:ide-infoview
1. Le variabili sono `x` e `y`, di tipo `ℝ`. Le ipotesi sono `hx` e `hxy`. La meta è `0 < y`.
2. L'ipotesi `hm` diceva che esiste un numero `r` tale che `m = r + r`. Dopo `obtain`, il contesto contiene un numero di questo tipo, `a`, e l'equazione `ha`. Queste dicono tutto ciò che diceva `hm`, in una forma che `rw` può usare.
3. Due obiettivi. Lean legge `p ∧ q ∧ r` come `p ∧ (q ∧ r)`, quindi gli obiettivi sono `p` e `q ∧ r`. Un secondo `constructor` sul secondo obiettivo lo suddivide di nuovo.
:::

::: answer chk:ide-errors
1. (i) Un tipo non corrispondente: `Nat.le_refl 3` dimostra `3 ≤ 3`, mentre ci si aspetta `2 ≤ 3`. (ii) Un identificatore sconosciuto, `add_zeroo`; il nome è `add_zero`. (iii) Obiettivi non risolti: `left` lascia l'obiettivo `p`, e nulla lo dimostra. Aggiungi `exact hp` dopo `left`.
2. Riga 12, il primo errore. Un errore successivo può essere una conseguenza di questo e può sparire quando si sistema la riga 12.
3. La dimostrazione di `main` usa, direttamente o tramite altri teoremi, una dichiarazione che contiene `sorry`. Esegui `#print axioms` sui teoremi che `main` usa, e segui quelli che elencano `sorryAx`, fino alla dichiarazione che ha l'avviso. Lo trovi anche cercando la parola `sorry` nei file del progetto.
:::

::: answer chk:ide-project
1. Cambia il tag `rev` in `lakefile.toml`, e la toolchain in `lean-toolchain`. Dopo `lake update`, Lake scrive un nuovo `lake-manifest.json`.
2. `import MyProject.Sets.Basic`.
3. Il comando `lake exe cache get`, che scarica i file compilati di Mathlib.
:::

::: answer chk:ide-help
1. La documentazione mostra la versione più recente di Mathlib. Il lemma potrebbe essere più recente della versione del tuo progetto, oppure potrebbe avere un nome nuovo che la tua versione non ha ancora. (Un terzo motivo: il nome del sito è in un namespace, e l'hai scritto senza il namespace.)
2. `#help tactic linarith`. Il riquadro del mouse sulla parola `linarith` mostra la stessa docstring.
3. Copia la definizione nell'esempio, oppure sostituiscila con una definizione di Mathlib che mostri lo stesso problema. L'esempio deve funzionare in un file vuoto con `import Mathlib` e nient'altro.
:::

## Soluzioni

::: hint exr:ide-first-run
Lean calcola con numeri naturali di qualsiasi dimensione.
:::

::: solution exr:ide-first-run
L'infoview mostra le quattro risposte seguenti, una per ogni riga.

```text
4
1267650600228229401496703205376
2 ^ 100 : ℕ
"Lean 4"
```

Il numero `2 ^ 100` ha tipo `ℕ`, e Lean memorizza un numero naturale con tante cifre quante ne servono. Quindi `#eval` calcola il valore esatto, non un valore arrotondato a un numero fisso di cifre come fa una calcolatrice. La riga `#check` dà il tipo e non calcola. L'ultima riga unisce tre stringhe.
:::

::: hint exr:ide-type-symbols
Le due lettere greche sono `\e` (oppure `\epsilon`) e `\de` (oppure `\delta`). L'inverso `⁻¹` è `\-1`.
:::

::: solution exr:ide-type-symbols
I dodici simboli sono `→` (`\to`), `ℝ` (`\R`), `↦` (`\mapsto`), `∀` (`\forall`), `ε` (`\e`), `∃` (`\exists`), `δ` (`\de`), `ℕ` (`\N`), `∩` (`\cap`), `⊆` (`\sub`), `∪` (`\cup`) e `⁻¹` (`\-1`). Lean stampa i tipi delle tre righe come segue.

```text
fun f a => ∀ ε > 0, ∃ δ > 0, ∀ (x : ℝ), |x - a| < δ → |f x - f a| < ε : (ℝ → ℝ) → ℝ → Prop
∀ (s t : Set ℕ), s ∩ t ⊆ s ∪ t : Prop
fun x => x⁻¹ : ℝ → ℝ
```

La prima riga, a parole: per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che ogni $x$ con $|x - a| < \delta$ soddisfa $|f(x) - f(a)| < \varepsilon$. Questo è l'enunciato che $f$ è continua in $a$. Il `#check` dà il tipo della funzione che prende $f$ e $a$ e restituisce questo enunciato: una funzione in `Prop`.
:::

::: solution exr:ide-predict
Lean stampa le righe seguenti.

```text
3
7 / 2
1
2
3
1 < 2 : Prop
```

La divisione in `ℕ` arrotonda per difetto, quindi $7 / 2 = 3$. In `ℚ` è esatta, e Lean stampa la frazione $7/2$ come `7 / 2`. Il simbolo `%` è il resto, e in `ℤ` il resto non è mai negativo: $-7 = 3 \cdot (-3) + 2$. In `ℕ`, $2 - 3 = 0$, quindi la quinta riga è $0 + 3 = 3$. L'ultima riga è un enunciato, quindi il suo tipo è `Prop`.
:::

::: solution exr:ide-goal-steps
Gli obiettivi cambiano come segue.

1. Prima della prima riga, il contesto è `a b c : ℕ`, `h1 : a ∣ b` e `h2 : b ∣ c`, e l'obiettivo è `a ∣ c`.
2. Il primo `obtain` mette `k : ℕ` e `hk : b = a * k` al posto di `h1`.
3. Il secondo `obtain` mette `l : ℕ` e `hl : c = b * l` al posto di `h2`.
4. Dopo `use k * l`, l'obiettivo è `c = a * (k * l)`, e l'obiettivo ha il nome `case h`.
5. Dopo `rw [hl, hk]`, l'obiettivo è `a * k * l = a * (k * l)`. Poi `ring` lo chiude, e non resta alcun obiettivo.
:::

::: hint exr:ide-fix-five
Nel punto 3, l'ipotesi è la parte che deve cambiare. Nel punto 5, la tattica è troppo debole per un quadrato.
:::

::: solution exr:ide-fix-five
1. Un disallineamento di tipo: `hab` dimostra `a < b`, mentre ci si aspetta `a ≤ b`. Usa `hab.le`.
2. Un identificatore sconosciuto: il lemma è `mul_add`.
3. Una tattica fallita: l'obiettivo `x = 5` non contiene `x + 0`, che `rw [h]` cerca. Semplifica prima `h`: `rw [add_zero] at h` lo trasforma in `x = 5`.
4. Obiettivi non risolti: `constructor` ha creato due obiettivi, e `exact hq` ha chiuso solo il primo. Dimostra il secondo con `exact hp`.
5. Una tattica fallita: `linarith` usa solo fatti lineari, e non può usare $x \geq 2$ per limitare $x^2$. L'affermazione è vera. La tattica `nlinarith` moltiplica le ipotesi tra loro, e con $(x - 2)(x - 2) \geq 0$ trova la dimostrazione.

```lean
example (a b : ℝ) (hab : a < b) : a ≤ b := hab.le

example (a b c : ℕ) : a * (b + c) = a * b + a * c := mul_add a b c

example (x : ℕ) (h : x + 0 = 5) : x = 5 := by
  rw [add_zero] at h
  exact h

example (p q : Prop) (hp : p) (hq : q) : q ∧ p := by
  constructor
  · exact hq
  · exact hp

example (x : ℝ) (hx : 2 ≤ x) : 4 ≤ x ^ 2 := by
  nlinarith
```
:::

::: solution exr:ide-sorry-hunt
Solo `t1` riceve un avviso, poiché solo `t1` contiene la parola `sorry`. Il teorema `t2` usa `t1`, e `t4` usa `t2`, quindi entrambi dipendono da `sorryAx`. Il teorema `t3` non lo fa, e la sua dimostrazione non usa alcun assioma.

```text
warning: declaration uses `sorry`
't2' depends on axioms: [sorryAx]
't3' does not depend on any axioms
't4' depends on axioms: [sorryAx]
```

Mathlib ha il lemma `Nat.le_mul_self`, che `exact?` trova. Con esso, non resta alcun `sorryAx`.

```lean
theorem t1' (n : ℕ) : n ≤ n * n := Nat.le_mul_self n
```
:::

::: solution exr:ide-bullets
Ogni `constructor` crea due obiettivi, e ogni obiettivo ha un punto. Il secondo punto contiene il secondo `constructor` e i suoi due obiettivi, a un livello più profondo.

```lean
example (p q r : Prop) (hp : p) (hq : q) (hr : r) : p ∧ (q ∧ r) := by
  constructor
  · exact hp
  · constructor
    · exact hq
    · exact hr
```
:::

::: solution exr:ide-mwe
La definizione `u` e il teorema `u_pos` non c'entrano nulla con l'errore. L'errore è che `linarith` non riesce a dimostrare $y \leq y^2$ per un numero naturale $y$, e `u n` è un numero di questo tipo. Quindi un file di tre righe mostra lo stesso errore senza alcuna definizione propria.

Il file ha la riga `import Mathlib`, e sotto `example (x : ℕ) : x ≤ x ^ 2 := by linarith`. Il messaggio è il seguente.

```text
linarith failed to find a contradiction
x : ℕ
a✝ : x ^ 2 < x
⊢ False
failed
```

La tattica `nlinarith` della @pit:ide-false-claim lo dimostra, così come il lemma `Nat.le_self_pow`, che dice che $a \leq a^n$ per $n \neq 0$.

```lean
example (x : ℕ) : x ≤ x ^ 2 := by
  nlinarith

example (x : ℕ) : x ≤ x ^ 2 := Nat.le_self_pow two_ne_zero x
```
:::

::: solution exr:ide-read-docs
Lean stampa i tre enunciati seguenti.

```text
@Finset.sum_range_succ : ∀ {M : Type u_1} [inst : AddCommMonoid M] (f : ℕ → M) (n : ℕ),
  ∑ x ∈ Finset.range (n + 1), f x = ∑ x ∈ Finset.range n, f x + f n
@Nat.lt_two_pow_self : ∀ {n : ℕ}, n < 2 ^ n
@Nat.lt_add_one_of_le : ∀ {n m : ℕ}, n ≤ m → n < m + 1
```

A parole: la somma di $f(x)$ su $x$ in $\{0, \dots, n\}$ è la somma su $\{0, \dots, n - 1\}$ più $f(n)$. Ogni numero naturale $n$ è minore di $2^n$. Se $a \leq b$, allora $a < b + 1$. Il primo lemma si trova nel modulo `Mathlib.Algebra.BigOperators.Group.Finset.Basic`, il file `Mathlib/Algebra/BigOperators/Group/Finset/Basic.lean`.
:::

::: solution exr:ide-project
Il file `MyProject/Odd.lean`:

```lean
def oddSum (n : ℕ) : ℕ := ∑ i ∈ Finset.range n, (2 * i + 1)

theorem oddSum_eq (n : ℕ) : oddSum n = n ^ 2 := by
  induction n with
  | zero => simp [oddSum]
  | succ k ih =>
    rw [oddSum, Finset.sum_range_succ, ← oddSum, ih]
    ring
```

Inizia con `import Mathlib`. Il file `MyProject/OddUse.lean` inizia con `import MyProject.Odd` e contiene il teorema seguente.

```lean
theorem oddSum_hundred : oddSum 100 = 10000 := by
  rw [oddSum_eq]
  norm_num
```

Il file `MyProject.lean` ha le righe `import MyProject.Odd` e `import MyProject.OddUse`. Se `Odd.lean` importasse anche `MyProject.OddUse`, i due file si importerebbero a vicenda, e Lake si ferma con un errore che segnala il ciclo di import. Un file può usare solo ciò che è stato verificato prima di esso, quindi le importazioni devono avere un ordine.
:::

::: hint exr:ide-twice-sum
Induzione su `n`. Nel passo, `Finset.sum_range_succ` separa l'ultimo termine, `mul_add` lo distribuisce, e poi `ih` e `ring` concludono.
:::

::: solution exr:ide-twice-sum
```lean
example (n : ℕ) : 2 * ∑ i ∈ Finset.range (n + 1), i = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, mul_add, ih]
    ring
```

L'enunciato ha il fattore 2 perché la divisione in `ℕ` arrotonda per difetto. La forma con $n(n + 1) / 2$ è vera anch'essa, poiché $n(n + 1)$ è pari, ma ogni passo della sua dimostrazione deve gestire l'arrotondamento. La forma con il fattore 2 richiede solo `ring`.
:::

::: solution exr:ide-source
Il lemma si trova nel file `Mathlib/Algebra/BigOperators/Group/Finset/Basic.lean`. L'editor mostra il teorema `prod_range_succ`, che dice che il prodotto su $\{0, \dots, n\}$ è il prodotto su $\{0, \dots, n - 1\}$ moltiplicato per $f(n)$. La riga sopra di esso è `@[to_additive]`. Questo attributo crea un secondo teorema a partire dal primo, con ogni prodotto trasformato in una somma e ogni `*` in `+`, e tale teorema è `Finset.sum_range_succ`. Quindi la versione additiva non ha una sorgente propria, e il clic porta alla versione moltiplicativa. Il Capitolo 5 dice di più su `to_additive`.

Il teorema che lo precede è `prod_range_succ_comm`, lo stesso enunciato con $f(n)$ davanti al prodotto. La docstring in cima al file ha titolo «Big operators» e dice che il file dimostra teoremi su prodotti e somme indicizzati da un `Finset`.
:::

::: solution exr:ide-release-notes
La risposta dipende dalle versioni che scegli. Per ogni voce delle note, chiediti se un file che funzionava prima potrebbe ora fallire. Quattro tipi di voce possono rompere un file: una dichiarazione rinominata o rimossa, una tattica il cui risultato è cambiato (come succede quando cambiano i lemmi che `simp` usa), un'opzione il cui valore predefinito è cambiato, e una modifica di sintassi. Una nuova funzionalità di per sé non rompe nulla.

Un utente se ne accorge con `lake build` sulla nuova versione. Una dichiarazione rinominata ha spesso prima un alias deprecato, il cui avviso indica il nuovo nome. Una tattica cambiata produce una tattica fallita o obiettivi non risolti alla riga che la usava.

I nomi vecchi e i comportamenti vecchi costano lavoro da mantenere, e impediscono al sistema di migliorare. Lean 4 non ha mantenuto la sintassi di Lean 3 [@demoura2021], e tutto Mathlib ha dovuto migrare. Quindi la comunità rende ogni cambiamento visibile, con una deprecazione e una nota, e ogni progetto sceglie quando migrare.
:::
