---
title: simp
source: content/F4-formal-mathematics/07-automation/01-auto-simp.md
source_hash: "bcf1c50e"
translator: agent
reviewed_by: ""
---

La tattica `simp` è quella che userai più spesso. Riscrive l'obiettivo con molti lemmi in una volta, ancora e ancora, finché nessun lemma si applica più. Questa sezione spiega quali lemmi usa, che cosa calcola e come può sbagliare.

## Riscrivere finché non cambia più nulla

Il Capitolo 3 usava `rw [h]`: trova il membro sinistro dell'equazione `h` nell'obiettivo e lo sostituisce con quello destro, una volta. `simp` fa lo stesso con un insieme vasto di lemmi, e non si ferma a un solo passo. Ecco un obiettivo sui numeri naturali:

```lean
example (a b : ℕ) : (a + 0) * 1 + 0 * b = a := by simp?
```

Il punto di domanda chiede a `simp` di stampare i lemmi che ha usato:

```text
Try this:
  [apply] simp only [add_zero, mul_one, zero_mul]
```

La @fig:auto-simp-rewrite mostra i passi. `simp` visita l'espressione dall'interno verso l'esterno. Riscrive `a + 0` in `a` con `add_zero`, poi `a * 1` in `a` con `mul_one`, poi `0 * b` in `0` con `zero_mul`, e infine il nuovo `a + 0` in `a` di nuovo con `add_zero`. L'obiettivo ora è `a = a`, che `simp` riscrive in `True` e chiude.

::: figure fig:auto-simp-rewrite {fig=f4-auto-simp-rewrite width=0.6}
I passi di `simp` su `(a + 0) * 1 + 0 * b = a`. Ogni freccia è una riscrittura, etichettata con il lemma corrispondente. La parte riscritta è colorata. L'ultimo passo trasforma un'equazione con membri uguali in `True`, e poi l'obiettivo è chiuso.
:::

I lemmi provengono da un insieme che Mathlib costruisce man mano: un lemma marcato con l'attributo `@[simp]` entra a farne parte.

::: definition def:auto-simp-set (Insieme di simp) {lean="none: a table of the elaborator, not a mathematical object"}
L'**insieme di simp** è l'insieme dei lemmi che `simp` usa quando non le si dà una lista. Ogni lemma è un'equazione `l = r` o un'equivalenza `P ↔ Q`, e `simp` lo usa da sinistra a destra. Un lemma il cui enunciato è una proposizione `P` che non è un'equazione viene usato come `P = True`. Un lemma entra nell'insieme di simp quando viene dichiarato con l'attributo `@[simp]`.
:::

::: definition def:auto-normal-form (Forma normale) {lean="none: a property of an expression with respect to a set of rules"}
Sia $R$ un insieme di regole di riscrittura. Un'espressione è in **forma normale** per $R$ quando nessuna regola di $R$ si applica a nessuna sua parte. Una forma normale di un'espressione $e$ è un'espressione in forma normale a cui $e$ si riscrive in un numero finito di passi.
:::

Quindi `simp` calcola una forma normale dell'obiettivo rispetto all'insieme di simp, se può. Quando l'obiettivo diventa `True`, l'obiettivo è chiuso. Quando i due membri di un'equazione arrivano alla stessa forma normale, l'equazione diventa `True` a sua volta. Quando l'obiettivo cambia ma non diventa `True`, `simp` lascia a te il nuovo obiettivo. Quando non cambia nulla, `simp` fallisce con l'errore `simp made no progress`.

Ogni riscrittura porta con sé una dimostrazione: il lemma, applicato nel punto giusto. `simp` mette insieme queste dimostrazioni in un unico termine di dimostrazione dell'obiettivo, e il kernel controlla quel termine. Perciò una dimostrazione con `simp` è sicura quanto una con `rw`, per lo stesso motivo spiegato nella Sezione 6.2.

## Che cosa lascia `simp`

Spesso `simp` cambia un obiettivo senza chiuderlo. Qui l'insieme di simp trasforma $a + 1 \le b + 1$ in $a \le b$, ma non guarda le ipotesi:

```lean
example (a b : ℕ) (h : a ≤ b) : a + 1 ≤ b + 1 := by
  simp only [add_le_add_iff_right]
  exact h
```

Ci sono tre modi per far usare `h` a `simp`. Dagliela come regola, `simp [h]`, e `simp` riscrive `a ≤ b` in `True`. Scrivi `simpa using h`, che semplifica l'obiettivo e `h` nello stesso modo e poi chiude l'obiettivo con `h`. Oppure semplifica `h` stessa con `simp at h`. Quest'ultima forma è comune quando un'ipotesi ha il contenuto giusto ma in una forma sbagliata:

```lean
example (x : ℝ) (h : 2 * x + 0 = 6 * 1) : x = 3 := by
  simp only [add_zero, mul_one] at h
  linarith
```

Alcuni lemmi dell'insieme di simp hanno ipotesi. Allora `simp` usa il lemma solo quando riesce a dimostrarne le ipotesi, di nuovo per semplificazione. Per $x / x = 1$ sui numeri reali, `simp` ha bisogno di $x \ne 0$. Con `simp [hx]` l'obiettivo si chiude; con `simp` semplice, Lean mostra l'obiettivo che resta:

```text
x : ℝ
⊢ ¬x = 0
```

## simp only e simp?

L'insieme di simp di Mathlib contiene migliaia di lemmi, e cresce ogni settimana. Una dimostrazione con `simp` che funziona oggi può rompersi dopo un aggiornamento di Mathlib, quando un nuovo lemma riscrive l'obiettivo in un'altra forma. Una dimostrazione con `simp only [add_zero, mul_one, zero_mul]` usa solo i lemmi elencati, quindi non dipende dall'insieme di simp. È anche più veloce.

Il modo di lavorare solito è questo. Scrivi `simp` e vedi che chiude l'obiettivo. Poi scrivi `simp?` e sostituisci la chiamata con la riga che stampa. Usa `simp` semplice solo alla fine di un ramo della dimostrazione, dove chiude l'obiettivo. La Sezione 7.6 tornerà su questo punto.

## I tuoi lemmi di simp

Un lemma è un buon lemma di simp quando il suo membro destro è più semplice del sinistro, così che ogni riscrittura avvicini l'obiettivo a una forma normale. Ecco una definizione a cui si dà un lemma che la sviluppa:

```lean
def F4.double (n : ℕ) : ℕ := n + n

@[simp] theorem F4.double_eq (n : ℕ) : F4.double n = 2 * n := by
  unfold F4.double
  omega

example (n : ℕ) : F4.double n + F4.double 0 = 2 * n := by
  simp only [F4.double_eq, mul_zero, add_zero]
```

Con `simp?` nell'ultima riga, Lean ha stampato esattamente la riga `simp only [F4.double_eq, mul_zero, add_zero]`. Mathlib segue una convenzione che chiama forma normale di simp. Per ogni nozione sceglie una forma come quella normale, e i lemmi di simp riscrivono le altre forme in essa. Per esempio, `¬ (a = b)` è la forma normale, e `a ≠ b` viene riscritto in essa. Ecco perché l'obiettivo qui sopra è stato stampato come `¬x = 0`.

## Cicli

Un insieme di regole può riscrivere all'infinito. Ecco due lemmi che si riscrivono a vicenda:

```lean
def F4.f (n : ℕ) : ℕ := n
def F4.g (n : ℕ) : ℕ := n
theorem F4.f_eq (n : ℕ) : F4.f n = F4.g n := rfl
theorem F4.g_eq (n : ℕ) : F4.g n = F4.f n := rfl
```

Entrambi i lemmi sono veri, ma insieme non hanno forma normale: `F4.f n` diventa `F4.g n`, che diventa di nuovo `F4.f n` (la @fig:auto-simp-loop). La chiamata `simp [F4.f_eq, F4.g_eq]` sull'obiettivo `F4.f n = n` produce due avvisi e un errore:

```text
warning: Possibly looping simp theorem: `F4.f_eq`

Note: Possibly caused by: `F4.g_eq`

Hint: You can disable a simp theorem from the default simp set by passing `- theoremName` to `simp`.
error: Tactic `simp` failed with a nested error:
maximum recursion depth has been reached
use `set_option maxRecDepth <num>` to increase limit
use `set_option diagnostics true` to get diagnostic information
```

(L'avviso per `F4.g_eq` è lo stesso con i nomi scambiati.) Il rimedio è tenere una sola direzione. Scegli la forma che vuoi come normale e da' solo il lemma che riscrive in quel verso. Non marcare mai entrambe le direzioni con `@[simp]`. Se un lemma dell'insieme di simp provoca il ciclo, toglilo da una chiamata con `simp [-F4.g_eq]`.

::: figure fig:auto-simp-loop {fig=f4-auto-simp-loop width=0.7}
Due lemmi che si riscrivono a vicenda. Ciascun lemma da solo ha una forma normale, ma insieme formano un ciclo, e `simp` si ferma al suo limite di ricorsione.
:::

La commutatività sembra produrre un ciclo con un solo lemma: `add_comm` riscrive `a + b` in `b + a`, e poi di nuovo indietro. `simp` gestisce questi lemmi, che si limitano a permutare le variabili, in modo speciale. Li usa solo quando il risultato è più piccolo del termine di partenza, secondo un ordine fisso sui termini. Così `a + b` viene riscritto in `b + a` oppure no, ma mai di nuovo indietro. Con `add_comm` e `add_left_comm`, entrambi i membri di un'equazione di somme ricevono lo stesso ordine:

```lean
example (a b c : ℕ) : a + b + c = c + b + a := by
  simp only [add_comm, add_left_comm]
example (a b c : ℕ) : a + b + c = c + b + a := by ac_rfl
```

Senza i due lemmi, `simp` fallirebbe qui con `simp made no progress`, perché l'insieme di simp non li contiene. La tattica `ac_rfl` dimostra le equazioni che richiedono solo associatività e commutatività, e `ring` della Sezione 7.3 fa di più.

::: check chk:auto-simp
1. Che cosa fa `simp` con l'obiettivo quando arriva a una forma normale che non è `True`?
2. Perché `@[simp] theorem foo (n : ℕ) : 2 * n = F4.double n` è un cattivo lemma di simp, dato che qui sopra `F4.double_eq` è nell'insieme di simp?
3. Scrivi `simp` a metà di una dimostrazione, e la dimostrazione si rompe dopo un aggiornamento di Mathlib. Che cosa avresti dovuto scrivere?
:::
