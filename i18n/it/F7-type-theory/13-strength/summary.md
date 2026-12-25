---
title: Riepilogo
source: content/F7-type-theory/13-strength/summary.md
source_hash: "9cce6631"
translator: agent
reviewed_by: ""
---

- Una dimostrazione di coerenza richiede una teoria più forte (@prop:tstr-second-incompleteness). La coerenza relativa e la forza di coerenza ordinano le teorie (@fig:tstr-opening).
- La coerenza segue dalla normalizzazione e dalla forma dei termini chiusi in forma normale (@thm:tstr-normalization-consistency), oppure da un modello (@fig:tstr-two-ways).
- Senza assiomi, ogni termine chiuso di tipo `Nat` è uguale esattamente a un numerale (@def:tstr-canonicity, @thm:tstr-canonicity). Gli assiomi di Lean rompono questa proprietà (@prop:tstr-choice-breaks-canonicity, @fig:tstr-canonicity), e l'@alg:tstr-canonical trova dove.
- Un modello insiemistico legge Π come un prodotto di insiemi (@def:tstr-set-model, @fig:tstr-set-model). È corretto (@thm:tstr-set-model), e ci valgono gli assiomi di Lean (@prop:tstr-axioms-sound). Su un insieme finito si può calcolare (@alg:tstr-finite-model, @fig:tstr-finite, @prop:tstr-finite-model).
- Ai modelli insiemistici di Lean servono gli inaccessibili (@fig:tstr-universes). Lean sta sopra ZFC e sotto ZFC con abbastanza inaccessibili (@thm:tstr-werner, @fig:tstr-werner, @thm:tstr-carneiro, @prop:tstr-lean-zfc).
- La teoria dei tipi di Martin-Löf con un universo e tipi W interpreta CZF (@thm:tstr-aczel, @fig:tstr-aczel).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathrm{Con}_T$ | l'enunciato aritmetico che afferma che la teoria $T$ è coerente | @sec:tstr-ways |
| $\underline{k}$ | il numerale di $k$ nel calcolo delle costruzioni induttive, $\mathrm{Nat.succ}$ applicato $k$ volte a $\mathrm{Nat.zero}$ | @sec:tstr-canonicity |
| $[\![A]\!]\gamma$ | l'insieme che il modello insiemistico assegna al tipo $A$ nell'ambiente $\gamma$ | @sec:tstr-set-model |
| $\mathsf{ZFC}_n$ | ZFC con l'assioma che esistono $n$ cardinali inaccessibili | @sec:tstr-strength |
| $\mathrm{CIC}_n$ | il calcolo delle costruzioni induttive con gli $n$ universi $\mathrm{Type}_1$ fino a $\mathrm{Type}_n$, nella numerazione di Werner | @sec:tstr-strength |
