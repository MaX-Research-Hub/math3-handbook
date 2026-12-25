---
title: Dimostrazioni come termini
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/03-tac-terms.md
source_hash: "0b92b9c2"
translator: agent
reviewed_by: ""
---

Una dimostrazione con tattiche costruisce un termine. Puoi anche scrivere tu il termine, senza `by`. Questa sezione presenta le forme di termine che usi più spesso nelle dimostrazioni.

::: definition def:tac-term-proof (Dimostrazione come termine) {lean="none: a form of Lean source, not a declaration"}
Una **dimostrazione come termine** di un enunciato $B$ è un termine di tipo $B$, scritto direttamente dopo `:=` e non prodotto da una lista di tattiche. Al suo interno, una parte può comunque essere data da una tattica, come `by tac`.
:::

## Coppie e funzioni

Il Capitolo 2 ha dato i termini per i connettivi: una funzione per $\to$ e $\forall$, una coppia per $\wedge$ e $\exists$, un costruttore con un'etichetta per $\vee$. Due notazioni li rendono brevi. Il *costruttore anonimo* `⟨a, b⟩` applica l'unico costruttore del tipo atteso, qualunque sia il suo nome: `And.intro`, `Exists.intro`, `Iff.intro` o il costruttore di una struttura. Lean legge il tipo atteso per scoprire quale sia. Uno schema in `fun` scompone una coppia in un colpo solo.

```lean
example (p q : Prop) : p ∧ q → q ∧ p := fun ⟨hp, hq⟩ => ⟨hq, hp⟩
example (p q : Prop) (h : p ∧ q) : q ∧ p := ⟨h.2, h.1⟩
```

Nella prima riga, l'argomento della funzione è una dimostrazione di `p ∧ q`, e lo schema `⟨hp, hq⟩` dà un nome alle sue due parti. Nella seconda riga, `h.1` e `h.2` sono le due proiezioni `And.left h` e `And.right h`. Entrambe le dimostrazioni hanno lo stesso contenuto della dimostrazione con tattiche che usa `intro`, `obtain` e `constructor`, in una sola riga.

Il costruttore anonimo si annida. Per $\exists x, P\,x \wedge Q\,x$ il termine `⟨w, hp, hq⟩` sta per `⟨w, ⟨hp, hq⟩⟩`: le parentesi angolari si raggruppano a destra, nello stesso modo in cui lo fa l'enunciato.

## Casi con match

Una dimostrazione per casi su $p \vee q$ è un `match` sulla dimostrazione. Ogni riga del `match` dà un costruttore di `Or` e il termine per quel caso.

```lean
example (p q : Prop) (h : p ∨ q) : q ∨ p :=
  match h with
  | .inl hp => .inr hp
  | .inr hq => .inl hq
```

I nomi `.inl` e `.inr` hanno un punto davanti: Lean li trova nel namespace del tipo atteso, qui `Or`. Lo stesso `match` funziona su qualsiasi tipo induttivo, con una riga per ogni costruttore. Su `ℕ` le righe sono `| 0 => ...` e `| n + 1 => ...`, come nelle definizioni per ricorsione della @sec:typ-recursion.

## Riscrittura con ▸

Da `h : a = b` e una dimostrazione di `P a`, il termine `h ▸ ha` è una dimostrazione di `P b`. Il triangolo riscrive il tipo di `ha` con l'equazione, nella direzione che fa coincidere i tipi.

```lean
example (a b : ℕ) (P : ℕ → Prop) (h : a = b) (ha : P a) : P b := h ▸ ha
```

Il triangolo è la versione di `rw` per i termini. La Sezione 3.5 mostra che cosa c'è sotto: un uso dell'eliminatore del tipo `Eq`.

## Passi con have e show

Un termine lungo è più leggibile se è diviso in passi con un nome. Il termine `have h : A := t; u` dimostra `A` con `t`, e poi dà `u`, in cui `h` è un nome per quella dimostrazione. Il termine `show B from u` dichiara il tipo `B` che `u` deve avere. Entrambi possono stare su righe proprie:

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q :=
  have hqp : q ∧ p := ⟨hq, hp⟩
  show p ∧ q from ⟨hqp.2, hqp.1⟩
```

È una dimostrazione su carta scritta come termine: prima un fatto, poi l'obiettivo, ciascuno con la sua ragione. Le tattiche `have` e `show` della @sec:tac-basic fanno la stessa cosa con le tattiche, e costruiscono lo stesso termine.

## Una tattica dentro un termine

Dove una parte di un termine è difficile da scrivere, metti `by` e una tattica al suo posto. Qui il testimone è un termine, e le due disuguaglianze sono lasciate a `linarith`.

```lean
example (x y : ℝ) (h : x < y) : ∃ z, x < z ∧ z < y :=
  ⟨(x + y) / 2, by linarith, by linarith⟩
```

Lean elabora il termine dall'esterno verso l'interno. Vede che il tipo atteso è un `∃`, quindi le parentesi angolari sono `Exists.intro` e `And.intro`. Poi conosce il tipo di ogni blocco `by`: `x < (x + y) / 2` e `(x + y) / 2 < y`. Ogni blocco `by` è una piccola dimostrazione con tattiche con un obiettivo, e il suo termine prende il posto del blocco.

::: example ex:tac-two-forms (Una dimostrazione in due forme)
L'enunciato $(p \to q) \to \neg q \to \neg p$ è il contronominale di F1. Come termine, è una funzione di tre argomenti, poiché $\neg p$ è $p \to$ `False`:

```lean
example (p q : Prop) : (p → q) → ¬q → ¬p :=
  fun hpq hnq hp => hnq (hpq hp)
```

In modalità tattica, la stessa dimostrazione è un `intro` per ogni argomento e un `exact`:

```lean
example (p q : Prop) : (p → q) → ¬q → ¬p := by
  intro hpq hnq hp
  exact hnq (hpq hp)
```

Le due dimostrazioni producono lo stesso termine di dimostrazione. La dimostrazione con tattiche mostra gli obiettivi lungo il percorso. La dimostrazione come termine è più breve, e mostra che il contronominale è una composizione di funzioni.
:::

## Quale forma usare

Una regola pratica: scrivi un termine quando la dimostrazione segue la forma dell'enunciato, e usa le tattiche quando non la segue. Il termine `⟨h.2, h.1⟩` è più chiaro di quattro tattiche. Ma una dimostrazione che richiede una ricerca di lemmi, un calcolo, o dieci passi di riscrittura è più chiara con le tattiche, dove l'infoview mostra che cosa resta dopo ogni passo. Mathlib usa entrambe le forme, spesso nella stessa dimostrazione. Termini brevi compaiono in `exact` e negli argomenti dei lemmi, e le tattiche strutturano la dimostrazione.

::: check chk:tac-terms
1. Scrivi un termine di tipo `p ∧ q → p ∨ q`.
2. Che cosa significa il costruttore anonimo `⟨x, hx⟩` quando il tipo atteso è `∃ n : ℕ, n > 3`? E quando è `{n : ℕ // n > 3}`?
3. In `⟨(x + y) / 2, by linarith, by linarith⟩`, come fa Lean a conoscere l'obiettivo del primo `by linarith`?
:::
