---
title: Riepilogo
source: content/F7-type-theory/06-girard-normalization/summary.md
source_hash: "5f76c388"
translator: agent
reviewed_by: ""
---

- La condizione di Tait per $\forall X.A$ definirebbe l'insieme di un tipo a partire dagli insiemi delle sue istanze, che includono il tipo stesso (@eq:girsn-tait-forall, @fig:girsn-circle). Basta trattare i termini puri nello stile di Curry (@lem:girsn-erasure).
- Un candidato di riducibilità è un insieme di termini che soddisfa CR1, CR2 e CR3 (@def:girsn-neutral, @def:girsn-candidate). SN è il candidato più grande e $\mathrm{N}_0$ il più piccolo, e i candidati sono chiusi rispetto alla freccia e rispetto alle intersezioni non vuote (@prop:girsn-sn-candidate, @prop:girsn-arrow, @prop:girsn-forall, @fig:girsn-lattice). `Least` trova $\mathrm{N}_0$ all'interno di un insieme finito di termini.
- Un tipo si legge come un candidato, con $\forall X$ come intersezione su tutti i candidati (@def:girsn-interpretation, @thm:girsn-candidates), e la sostituzione nei tipi corrisponde alla lettura (@prop:girsn-substitution).
- Ogni termine tipato appartiene all'interpretazione del suo tipo (@thm:girsn-adequacy), quindi ogni termine del Sistema F è fortemente normalizzante (@thm:girsn-girard, @fig:girsn-opening). `Longest` calcola $\nu$, la lunghezza della riduzione più lunga.
- Nessun termine chiuso ha tipo $\forall X.X$, quindi la logica proposizionale del secondo ordine è coerente (@thm:girsn-consistency). La dimostrazione quantifica su tutti gli insiemi di termini, e l'aritmetica del secondo ordine non può dimostrare il teorema (@thm:girsn-unprovable, @fig:girsn-strength).
- Il Sistema F definisce le funzioni che l'aritmetica del secondo ordine dimostra essere totali (@thm:girsn-representable), tra queste la funzione di Ackermann-Péter, la cui normalizzazione richiede più di un numero primitivo ricorsivo di passi (@prop:girsn-ackermann).
- In Lean i candidati sono predicati `T → Prop`, e l'intersezione su tutti loro è di nuovo un tale predicato perché `Prop` è impredicativo (@sec:girsn-lean).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Lambda(M)$ | il numero di simboli $\Lambda$ in un termine | @sec:girsn-failure |
| $\mathcal{C}$ | l'insieme di tutti i candidati di riducibilità | @sec:girsn-candidates |
| $R \to S$ | la freccia tra due insiemi di termini | @sec:girsn-candidates |
| $\mathrm{N}_0$ | il candidato minimo | @sec:girsn-candidates |
| $\rho[X \mapsto R]$ | una valutazione modificata in $X$ | @sec:girsn-interpretation |
| $[\![A]\!]\rho$ | l'interpretazione di un tipo tramite candidati | @sec:girsn-interpretation |
| $\mathsf{PA}_2$ | aritmetica del secondo ordine | @sec:girsn-consistency |
