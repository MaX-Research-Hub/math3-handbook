---
title: Una prima occhiata a Lean
source: content/F1-proofs/01-statements/06-lean.md
source_hash: "3d24b017"
translator: agent
reviewed_by: ""
---

Una dimostrazione è scritta per un lettore, che controlla ogni passo. Un computer può controllare le dimostrazioni, se le scriviamo in un linguaggio che sa leggere. Lean è un linguaggio di questo tipo ed è anche un programma [@demoura2021]. I matematici lo usano con una vasta libreria di matematica verificata, Mathlib [@mathlib2026]. In questo libro mostriamo alcune dimostrazioni in Lean accanto alle dimostrazioni a parole. In questa sezione impari a leggere la struttura di una riga di Lean. Non devi installare nulla: l'editor web su live.lean-lang.org esegue Lean in un browser, e puoi digitare lì gli esempi.

## Enunciati e dimostrazioni

Ecco una prima riga di Lean.

```lean
theorem two_plus_two : 2 + 2 = 4 := rfl
```

Ha quattro parti, che la @fig:stmt-lean-anatomy indica su una riga più lunga. La parola `theorem` apre un enunciato. Poi viene un nome, `two_plus_two`, così che le righe successive possano usare il risultato. Dopo i due punti viene l'enunciato, `2 + 2 = 4`. Dopo `:=` viene la dimostrazione. Qui la dimostrazione è `rfl`, abbreviazione di «riflessività»: entrambi i membri dell'equazione si calcolano nello stesso numero, e Lean lo verifica calcolando. Quando Lean accetta la riga, non mostra messaggi. Se l'enunciato è falso, la dimostrazione non riesce:

```lean
example : 2 + 2 = 5 := rfl
```

Lean risponde a questa riga con un errore, che dice che `rfl` non dimostra `2 + 2 = 5`. La parola `example` enuncia un'affermazione senza darle un nome. Lean accetta una riga solo quando la dimostrazione prova esattamente l'enunciato, e non accetta nessuna dimostrazione di un enunciato falso.

::: figure fig:stmt-lean-anatomy {fig=f1-lean-anatomy width=1}
Le parti di una riga di Lean: la parola chiave, il nome del risultato, le ipotesi con i loro nomi, l'enunciato dopo i due punti e la dimostrazione dopo `:=`.
:::

## I connettivi in Lean

In Lean un enunciato ha tipo `Prop`, abbreviazione di *proposition*, proposizione. I connettivi di questo capitolo hanno i simboli della tabella qui sotto. Nell'editor web digiti un simbolo con una barra rovesciata e una parola: `\and` dà `∧`, `\or` dà `∨`, `\not` dà `¬`, `\to` dà `→` e `\iff` dà `↔`.

| In questo libro | In Lean | Si digita come |
| --- | --- | --- |
| $\neg p$ | `¬p` | `\not` |
| $p \wedge q$ | `p ∧ q` | `\and` |
| $p \vee q$ | `p ∨ q` | `\or` |
| $p \Rightarrow q$ | `p → q` | `\to` |
| $p \Leftrightarrow q$ | `p ↔ q` | `\iff` |

Lean scrive un'implicazione con una freccia sottile. Una dimostrazione di $p \wedge q$ è una coppia: una dimostrazione di $p$ e una dimostrazione di $q$. Se `h` è una dimostrazione di `p ∧ q`, allora `h.1` è una dimostrazione di `p` e `h.2` è una dimostrazione di `q`. Con le parentesi angolari costruiamo una coppia. Quindi questa riga dimostra che $p \wedge q$ implica $q \wedge p$:

```lean
theorem swap_parts (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

Leggila da sinistra a destra. Siano `p` e `q` degli enunciati. Supponiamo che `h` sia una dimostrazione di `p ∧ q`. Allora `q ∧ p` vale, e la dimostrazione è la coppia formata da `h.2`, una dimostrazione di `q`, e `h.1`, una dimostrazione di `p`. Le parti tra parentesi tonde prima dei due punti sono le ipotesi, ciascuna con un nome.

Una dimostrazione di $p \Rightarrow q$ funziona come una macchina: le dai una dimostrazione di $p$ e ti restituisce una dimostrazione di $q$. Per usare la macchina, scrivila davanti al suo ingresso. Quindi il modus ponens, della @prop:stmt-argument-forms, sta in una riga:

```lean
theorem mp_example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp
```

Il modus tollens richiede un passo in più. In Lean, una dimostrazione di `¬q` è una macchina che trasforma una dimostrazione di `q` in una contraddizione. Per dimostrare `¬p`, costruiamo una macchina che prende una dimostrazione `hp` di `p` e passa `hpq hp`, una dimostrazione di `q`, a `hnq`:

```lean
theorem mt_example (p q : Prop) (hpq : p → q) (hnq : ¬q) : ¬p :=
  fun hp => hnq (hpq hp)
```

La parola `fun` costruisce una macchina: `fun hp => ...` significa «dato `hp`, restituisci ...». Non preoccuparti se ora questa riga ti sembra strana. Il Capitolo 3 scrive le dimostrazioni in Lean passo per passo, tenendo presente l'obiettivo a ogni passo.

## Leggi dalla libreria

Mathlib ha le leggi della @sec:equivalence con dei nomi. La seconda legge di De Morgan è `not_or` e la prima è `not_and_or`. La legge del terzo escluso è `Classical.em`. Una dimostrazione può usare una legge per il suo nome:

```lean
example (p q : Prop) : ¬(p ∨ q) ↔ ¬p ∧ ¬q := not_or

example (p : Prop) : p ∨ ¬p := Classical.em p
```

La parola `Classical` segnala una scelta. Le nostre tavole di verità suppongono che ogni enunciato sia vero o falso, e così $p \vee \neg p$ è una tautologia. Alcuni logici non lo suppongono, e Lean tiene separate le dimostrazioni che lo usano dalle altre. Tutta la matematica di questo libro è classica, come la maggior parte della matematica in uso.

Lean controlla una dimostrazione, ma non ti dice perché un enunciato è vero. La dimostrazione a parole dà il motivo, ed è la parte di questo libro che devi leggere. Le righe di Lean mostrano che la dimostrazione a parole non lascia lacune, e mostrano la struttura del ragionamento in forma breve.

::: check chk:stmt-lean
1. Nella riga `theorem mp_example (p q : Prop) (hp : p) (hpq : p → q) : q := hpq hp`, quali sono il nome, le ipotesi, l'enunciato e la dimostrazione?
2. Scrivi con i simboli di questo libro l'enunciato che la riga `example (p q : Prop) (h : p ∧ q) : p := h.1` dimostra.
3. Lean accetta `example : 3 + 4 = 7 := rfl`? E `example : 3 + 4 = 8 := rfl`?
:::
