---
title: Riepilogo
source: content/F7-type-theory/10-universes/summary.md
source_hash: "8b66ecd2"
translator: agent
reviewed_by: ""
---

- Un tipo di tutti i tipi rende incoerente una teoria dei tipi, perciò Lean costruisce una torre di universi, con `Prop : Type`, `Type : Type 1` e così via (@sec:univ-why, @fig:univ-opening).
- Gli universi cumulativi pongono ogni tipo di un universo in quello successivo (@def:univ-cumulative, @fig:univ-cumulative). Lean solleva i tipi con `ULift` e `PLift` al posto di questa regola (@prop:univ-ulift).
- Un tipo Π vive nell'$\mathrm{imax}$ dei livelli delle sue parti, quindi un tipo Π in `Prop` è una proposizione (@def:univ-level, @def:univ-imax, @fig:univ-imax, @prop:univ-imax-prop).
- La relazione $l \le m$ tra livelli si decide con una suddivisione in $2^n$ casi (@alg:univ-levels, @thm:univ-level-decidable, @fig:univ-constraints). Una dichiarazione con variabili di livello ha un'istanza a ogni livello (@prop:univ-polymorphism).
- `Prop` è impredicativo (@prop:univ-prop-impredicative, @fig:univ-prop), e questo riporta le codifiche del Sistema F. Il prezzo è che `Or` e la maggior parte delle altre proposizioni non hanno l'eliminazione grande (@thm:univ-no-large-or).
- Con `Type : Type`, il termine di Hurkens dimostra $\bot$ (@thm:univ-hurkens, @fig:univ-hurkens). Ogni sistema con $s : s$ e $(s, s)$ è incoerente, e il termine non ha forma normale (@thm:univ-girard, @alg:univ-hurkens, @fig:univ-loop).
- Due dimostrazioni qualsiasi di una proposizione sono uguali per definizione in Lean (@prop:univ-irrelevance). Solo una proposizione senza costruttori, oppure con un costruttore i cui argomenti sono dimostrazioni o indici, si elimina in ogni sort (@def:univ-subsingleton-elim, @thm:univ-subsingleton, @alg:univ-subsingleton, @fig:univ-elimination). Perciò `∃` nasconde il suo testimone (@prop:univ-exists-truncated).
- Nel modello insiemistico, `Prop` è l'insieme dei due valori di verità e `Type u` è uno stadio $V_\kappa$ con $\kappa$ cardinale inaccessibile (@fig:univ-sizes).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $*$, $\square$, $\triangle$ | i sort del sistema $\lambda U^-$ di Hurkens | @sec:univ-girard-paradox |
| $\mathrm{El}$ | la decodifica di un universo à la Tarski | @sec:univ-hierarchy |
| $\mathrm{imax}\,l\,m$ | il livello che è 0 se $m$ è 0, e il massimo tra $l$ e $m$ altrimenti | @sec:univ-levels |
| $[\![l]\!]_\rho$ | il valore di un'espressione di livello in una valutazione $\rho$ | @sec:univ-levels |
| $l \le m$, $l \equiv m$ | disuguaglianza ed equivalenza tra livelli per ogni valutazione | @sec:univ-levels |
| $\bot$, $\neg A$ | $\Pi q{:}*.\,q$ e $A \to \bot$ | @sec:univ-girard-paradox |
| $\mathcal{P}X$ | i predicati $X \to *$ su $X$ | @sec:univ-girard-paradox |
