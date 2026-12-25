---
title: Dimostrazioni con tattiche e dimostrazioni come termini
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/index.md
source_hash: "7385fd1b"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha mostrato che una dimostrazione è un termine: una dimostrazione di un enunciato è un termine il cui tipo è l'enunciato. Nel Capitolo 1 e in F1 hai scritto dimostrazioni in un altro modo, come lista di tattiche dopo `by`. Questo capitolo unisce le due forme. Una dimostrazione con tattiche è un programma che costruisce un termine, passo dopo passo, e alla fine Lean controlla il termine. La @fig:tac-opening mostra la stessa dimostrazione in entrambe le forme.

::: figure fig:tac-opening {fig=f4-tac-opening width=1.0}
La stessa dimostrazione in due forme. A sinistra, uno script di tattiche per $(p \to q) \to (q \to r) \to p \to r$ dopo le introduzioni di `hpq` e `hqr`. A destra, il termine dopo ogni riga: `?m` è un buco che una tattica successiva riempie. L'ultimo termine, `fun hp => hqr (hpq hp)`, non ha buchi, ed è il termine che Lean controlla.
:::

Il capitolo inizia con lo stato delle tattiche, gli obiettivi che mostra l'infoview. Poi passa alle tattiche fondamentali e, per ciascuna, dà il termine che costruisce. La Sezione 3.3 scrive dimostrazioni come termini direttamente, e la Sezione 3.4 passa da una forma all'altra con `show_term` ed `exact?`. Le uguaglianze hanno una sezione a parte, dato che `rw` è la tattica che usi più spesso e il cui termine è il meno chiaro. La Sezione 3.6 dà a una dimostrazione lunga una struttura leggibile. L'ultima sezione chiede di che cosa si fida Lean quando accetta una dimostrazione: il kernel, tre assiomi, e nient'altro.

Segui il capitolo con Lean aperto. In ogni listato, posiziona il cursore dopo ogni tattica e confronta l'infoview con il testo.

## Obiettivi

Dopo questo capitolo potrai:

- Leggere uno stato delle tattiche: le ipotesi, l'obiettivo e i nomi dei casi;
- Usare le tattiche fondamentali di Lean e di Mathlib, e dire quale termine ciascuna costruisce;
- Scrivere una dimostrazione breve come termine, con `fun`, costruttori anonimi, `match` e `▸`;
- Trasformare una dimostrazione con tattiche in un termine con `show_term`, e trovare un lemma con `exact?`;
- Dimostrare uguaglianze con `rw`, `calc`, `congr`, `funext` ed `ext`, e dire che cosa `rw` fa al termine;
- Dare struttura a una dimostrazione lunga con `have`, `suffices`, `case` e il punto di focus;
- Dire cosa controlla il kernel, perché le tattiche non richiedono fiducia, e quali assiomi usa un teorema.

## Prerequisiti

Ti servono i Capitoli 1 e 2 di questo libro: l'infoview, e la lettura delle proposizioni come tipi (la @def:typ-propositions-as-types). Da F1 ti servono la logica dei Capitoli 1-3 e l'induzione del Capitolo 7. La @sec:paper-to-lean ha usato le prime tattiche (la @def:tactic), e la @sec:what-lean-checks ha usato `#print axioms`; qui ne vedi le ragioni.
