---
title: Lo stato delle tattiche
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/01-tac-state.md
source_hash: "6492552f"
translator: agent
reviewed_by: ""
---

Una dimostrazione con tattiche inizia con `by`, e dopo `by` segue un elenco di tattiche. Tra due tattiche, Lean tiene traccia di ciò che resta da dimostrare. L'infoview mostra questa traccia, ed è su di essa che agisce una tattica.

## Obiettivi e ipotesi

Ecco una breve dimostrazione di $p \wedge q$ a partire da $p$ e $q$. Il comando `trace_state` stampa lo stato nel punto in cui si trova, così puoi leggere lo stato sia nei messaggi sia nell'infoview.

```lean
theorem F4.and_intro' (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  trace_state
  constructor
  trace_state
  · exact hp
  · exact hq
```

Il primo `trace_state` stampa un obiettivo, il secondo ne stampa due:

```text
p q : Prop
hp : p
hq : q
⊢ p ∧ q
case left
p q : Prop
hp : p
hq : q
⊢ p

case right
p q : Prop
hp : p
hq : q
⊢ q
```

Ogni obiettivo ha due parti. Sopra il simbolo `⊢` si trovano le ipotesi: i nomi che la dimostrazione può usare, ciascuno con il proprio tipo. Le variabili `p q : Prop` sono anch'esse ipotesi in questo senso, poiché un'ipotesi è un nome con un tipo, e una dimostrazione è un termine come qualsiasi altro. Sotto il simbolo si trova la meta, il tipo di cui si cerca un termine. Un obiettivo può avere un nome, come `case left`, scelto dalla tattica che lo ha creato.

::: definition def:tac-tactic-state (Stato delle tattiche) {lean="none: an object of the elaborator, not a declaration"}
Uno **stato delle tattiche** è un elenco di obiettivi. Ogni obiettivo ha un contesto, che è un elenco di ipotesi $x_1 : A_1, \dots, x_n : A_n$, e una meta, che è un tipo $B$. Il tipo $A_i$ può usare $x_1, \dots, x_{i-1}$, e $B$ può usarle tutte. *Chiudere* un obiettivo significa dare un termine di tipo $B$ nel suo contesto. Il primo obiettivo dell'elenco è l'*obiettivo principale*.
:::

Una tattica agisce sull'obiettivo principale. Può chiuderlo, può trasformarlo in un altro obiettivo, oppure può trasformarlo in più obiettivi. La tattica `constructor` qui sopra ha sostituito l'obiettivo `p ∧ q` con i due obiettivi `p` e `q`, e ogni `exact` ha chiuso un obiettivo. Quando l'elenco è vuoto, l'infoview mostra «No goals» e la dimostrazione è conclusa. La @fig:tac-state-machine mostra gli stati di questa dimostrazione.

::: figure fig:tac-state-machine {fig=f4-tac-state-machine width=1.0}
Gli stati della dimostrazione di `F4.and_intro'`. Ogni casella è uno stato e ogni freccia è una tattica. `constructor` trasforma un obiettivo in due, con le stesse ipotesi in ciascuno, e ogni `exact` chiude l'obiettivo principale. La dimostrazione termina quando l'elenco degli obiettivi è vuoto.
:::

## Gli obiettivi sono buchi in un termine

Una tattica fa di più che cambiare gli obiettivi: scrive una parte di un termine. All'inizio della dimostrazione il termine è un'unica incognita, scritta `?m`, di tipo `p ∧ q`. La tattica `constructor` mette al suo posto il costruttore `And.intro`, con due nuove incognite: `And.intro ?left ?right`. I due nuovi obiettivi sono i tipi di queste incognite. Poi `exact hp` mette `hp` al posto di `?left`, e `exact hq` mette `hq` al posto di `?right`.

Lean chiama queste incognite *metavariabili*, e le scrive con un punto interrogativo. Un obiettivo dello stato delle tattiche è una metavariabile con il suo tipo e il suo contesto. Quindi lo stato delle tattiche è l'elenco dei buchi che restano in un termine non ancora completo. Quando non resta nessun buco, il termine è completo e Lean lo conserva come dimostrazione. Il comando `#print` lo mostra:

```lean
#print F4.and_intro'
```

```text
theorem F4.and_intro' : ∀ (p q : Prop), p → q → p ∧ q :=
fun p q hp hq => ⟨hp, hq⟩
```

Il termine `⟨hp, hq⟩` è `And.intro hp hq` nella notazione con parentesi angolari del Capitolo 2. Gli argomenti `p q hp hq` sono diventati le variabili di un `fun`, poiché l'enunciato `∀ (p q : Prop), p → q → p ∧ q` è un tipo funzione.

::: definition def:tac-proof-term (Termine di dimostrazione) {lean="none: a term of Lean in a role, not a declaration"}
Il **termine di dimostrazione** di un teorema è il termine, senza metavariabili, che Lean conserva come sua dimostrazione. Il suo tipo è l'enunciato del teorema. Comunque sia stata scritta la dimostrazione, il termine di dimostrazione è ciò che Lean verifica.
:::

::: definition def:tac-tactic-proof (Dimostrazione con tattiche) {lean="none: a form of Lean source, not a declaration"}
Una **dimostrazione con tattiche** di un enunciato $B$ è un elenco di tattiche dopo `by`. Lean la esegue sullo stato con l'unico obiettivo $B$. Ogni tattica modifica lo stato e riempie alcuni buchi del termine di dimostrazione. La dimostrazione è completa quando lo stato non ha obiettivi, e a quel punto il termine riempito è il termine di dimostrazione.
:::

Una dimostrazione con tattiche è un programma, e il termine di dimostrazione è il suo risultato. Non è necessario vedere il termine per scrivere la dimostrazione, ma alcune domande su una dimostrazione sono domande sul suo termine: quanto è lungo, quali lemmi usa, quali assiomi richiede.

## Obiettivi multipli e il punto di focus

Quando una tattica genera più obiettivi, la tattica successiva agisce sul primo di essi. Nella dimostrazione di `F4.and_intro'` le due righe `exact hp` e `exact hq` funzionerebbero anche senza punti: la prima chiude `case left`, e poi `case right` diventa l'obiettivo principale. I punti rendono visibile la struttura. Una riga `· tac` *mette a fuoco* l'obiettivo principale: le tattiche dopo il punto, con un'indentazione maggiore, vedono solo quell'obiettivo e devono chiuderlo. Se non lo fanno, Lean produce un errore al punto.

Una dimostrazione che lascia un obiettivo aperto produce un errore su `by`. Qui `constructor` genera due obiettivi, ma ne viene chiuso solo uno:

```text
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  exact hp
```

```text
error: unsolved goals
case right
p q : Prop
hp : p
hq : q
⊢ q
```

L'errore elenca gli obiettivi rimasti, con i loro nomi. Con il punto di focus, ogni parte di una dimostrazione indica dove termina. La Sezione 3.6 torna sulla disposizione delle dimostrazioni lunghe.

::: check chk:tac-state
1. Nella dimostrazione di `F4.and_intro'`, quali metavariabili ci sono dopo `constructor`, e quali sono i loro tipi?
2. Uno stato ha gli obiettivi `case left ⊢ p` e `case right ⊢ q`, e la riga successiva è `exact hq`. Che cosa succede?
3. Perché `p q : Prop` compare tra le ipotesi dell'obiettivo?
:::
