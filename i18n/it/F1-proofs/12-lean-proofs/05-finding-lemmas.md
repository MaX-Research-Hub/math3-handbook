---
title: Trovare un lemma
source: content/F1-proofs/12-lean-proofs/05-finding-lemmas.md
source_hash: "211ae7a9"
translator: agent
reviewed_by: ""
---

Mathlib ha alcune centinaia di migliaia di teoremi. Una dimostrazione di dieci righe in Lean spesso ne usa cinque, e la parte difficile è trovarli. Questa sezione dà quattro modi: indovinare il nome, chiedere a Lean con `exact?` e `apply?`, leggere la documentazione, cercare per la forma dell'enunciato. La @fig:mathlib-search mostra il percorso da un enunciato a un lemma.

::: figure fig:mathlib-search {fig=f1-mathlib-search width=1.0}
Da un enunciato a un lemma di Mathlib. Parti dall'enunciato che ti serve. Indovina il suo nome dalle regole di denominazione e verifica l'ipotesi con `#check`. Se l'ipotesi non funziona, chiedi a `exact?` nella dimostrazione. Se anche questo non funziona, cerca nella documentazione per parole o per la forma dell'enunciato, e poi verifica il lemma che trovi.
:::

## I nomi dei lemmi

Mathlib dà a un lemma il nome dal suo enunciato. Il nome elenca i simboli principali della conclusione, da sinistra a destra, in parole, e poi la parola `of` e le ipotesi. Alcune parole per i simboli:

| Simbolo | Parola | Simbolo | Parola |
| --- | --- | --- | --- |
| $+$ | `add` | $\leq$ | `le` |
| $\cdot$ | `mul` | $<$ | `lt` |
| $-$ (binario) | `sub` | $\mid$ | `dvd` |
| $-$ (unario) | `neg` | $0$, $1$ | `zero`, `one` |
| $/$ | `div` | $x^n$ | `pow` |
| $\lvert x \rvert$ | `abs` | $\neq$ | `ne` |

Quindi `Nat.le_of_dvd` dice: per i numeri naturali, $\leq$ segue da $\mid$. Il suo enunciato è `0 < n → m ∣ n → m ≤ n`, che è il punto 4 della @prop:divides-rules per $\mathbb{N}$. Il lemma `add_comm` dice $a + b = b + a$, `mul_pos` dice che un prodotto di numeri positivi è positivo, e `Nat.Prime.two_le` dice che un primo è almeno 2. La prima parte di un nome, come `Nat.` o `Int.`, è lo spazio dei nomi: il tipo a cui il lemma si riferisce. Un nome con un punto dopo un tipo, come `Nat.Prime.two_le`, può essere usato con la notazione col punto: se `hp : p.Prime`, allora `hp.two_le` è una dimostrazione di `2 ≤ p`.

I nomi cambiano. Mathlib rinomina i lemmi quando trova un nome migliore, e mantiene il vecchio nome per alcuni mesi come alias deprecato, con un avviso. Se un nome in questo libro produce un avviso di questo tipo, l'avviso dà il nuovo nome.

## Verificare un'ipotesi

Il comando `#check` stampa l'enunciato di un nome. Se il nome non esiste, Lean lo dice.

```lean
#check Nat.Prime.two_le
#check @Nat.le_of_dvd
#check @Nat.exists_infinite_primes
```

Lean stampa:

```text
Nat.Prime.two_le {p : ℕ} : Nat.Prime p → 2 ≤ p
@Nat.le_of_dvd : ∀ {m n : ℕ}, 0 < n → m ∣ n → m ≤ n
Nat.exists_infinite_primes : ∀ (n : ℕ), ∃ p, n ≤ p ∧ Nat.Prime p
```

Il simbolo `@` mostra tutti gli argomenti, anche quelli tra parentesi graffe, che Lean trova da solo quando il lemma viene usato. L'ultima riga è la forma in Mathlib dell'infinitudine dei primi: per ogni $n$ esiste un primo $p$ con $n \leq p$.

## exact? e apply?

La tattica `exact?` cerca in Mathlib un lemma che chiuda l'obiettivo con le ipotesi nel contesto. Quando ne trova uno, stampa le parole `Try this:` e poi la riga da usare.

```lean
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := by exact?
example (a b : ℕ) (h : a ∣ b) (hb : 0 < b) : a ≤ b := by exact?
example (x y : ℝ) : |x + y| ≤ |x| + |y| := by exact?
```

Per questi tre obiettivi, Lean stampa:

```text
Try this:
  [apply] exact Nat.Prime.two_le hp
Try this:
  [apply] exact Nat.le_of_dvd hb h
Try this:
  [apply] exact abs_add_le x y
```

La marcatura `[apply]` è un pulsante nell'editor: un clic su di esso inserisce la riga nel file. Con i lemmi al posto di `exact?`, le righe diventano:

```lean
example (p : ℕ) (hp : p.Prime) : 2 ≤ p := by exact Nat.Prime.two_le hp
example (a b : ℕ) (h : a ∣ b) (hb : 0 < b) : a ≤ b := by exact Nat.le_of_dvd hb h
example (x y : ℝ) : |x + y| ≤ |x| + |y| := by exact abs_add_le x y
```

Copia la riga suggerita al posto di `exact?`. La ricerca legge tutta Mathlib, quindi può richiedere un minuto o più, e molto di più su un computer lento. Quando conosci il nome, `exact` con il nome è istantaneo. Trova un lemma solo quando l'obiettivo è esattamente un'istanza della sua conclusione. Se fallisce, modifica l'obiettivo: dimostra un enunciato più generale, o suddividilo con `constructor` o `have` in parti.

La tattica `apply?` cerca i lemmi la cui conclusione corrisponde all'obiettivo, e li elenca con gli obiettivi che ciascuno lascia. Usala quando nessun lemma chiude l'obiettivo direttamente.

## La documentazione

La documentazione di Mathlib è un sito web con una pagina per ogni file di Mathlib e una casella di ricerca per i nomi [@mathlib2026]. Ogni pagina elenca le definizioni e i teoremi del file con i loro enunciati. Per trovare un lemma sui numeri primi, apri il file sui numeri primi e leggi l'elenco dei nomi. Questo ti insegna anche che cosa Mathlib ha già, il che aiuta la volta successiva.

Due motori di ricerca trovano i lemmi per la forma dell'enunciato. Loogle prende uno schema, come `_ ∣ _ → _ ≤ _`, ed elenca i lemmi il cui enunciato lo contiene. LeanSearch prende un enunciato in linguaggio naturale, come «un divisore di un numero positivo è al massimo il numero». Entrambi restituiscono un nome, che poi puoi verificare con `#check`.

## Quando non c'è un lemma

A volte il fatto che ti serve non è in Mathlib, oppure c'è in una forma che non si adatta. Allora dimostralo tu, come un `have` nella dimostrazione o come un `theorem` separato prima di essa. Un teorema separato è meglio quando il fatto ha un senso proprio, poiché puoi poi riutilizzarlo. Questa è la stessa regola su carta: una dimostrazione lunga è più facile da leggere quando è suddivisa in lemmi.

::: check chk:lp-find
1. Indovina il nome del lemma $a \cdot b = b \cdot a$, e il nome del lemma «$a < b$ implica $a \leq b$».
2. Che cosa dice il lemma `Nat.succ_le_of_lt`?
3. `exact?` fallisce sul tuo obiettivo. Di' tre cose che puoi fare a quel punto.
:::
