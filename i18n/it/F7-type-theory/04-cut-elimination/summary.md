---
title: Riepilogo
source: content/F7-type-theory/04-cut-elimination/summary.md
source_hash: "03b9bb0e"
translator: agent
reviewed_by: ""
---

- Un sequente $\Gamma \Rightarrow C$ ha un multinsieme di formule a sinistra e una formula a destra (@def:cutel-sequent). Il calcolo LJ ha una regola destra e una regola sinistra per ogni connettivo e nessuna regola strutturale (@def:cutel-lj, @alg:cutel-lj).
- L'indebolimento e la contrazione sono ammissibili e conservano l'altezza, e la maggior parte delle regole è invertibile (@lem:cutel-weaken, @prop:cutel-inversion, @thm:cutel-admissible). La regola del taglio usa un lemma (@def:cutel-cut).
- I termini di prova e le derivazioni in LJ + Cut si traducono l'uno nell'altro; un'eliminazione la cui parte principale non è una variabile diventa un taglio, e una derivazione priva di tagli dà un termine in forma normale (@thm:cutel-translation).
- Ogni taglio può essere eliminato (@thm:cutel-hauptsatz, @lem:cutel-cut, @fig:cutel-principal, @alg:cutel-eliminate), ma la dimensione può crescere esponenzialmente (@prop:cutel-growth, @fig:cutel-growth).
- Le derivazioni prive di tagli hanno la proprietà della sottoformula (@prop:cutel-subformula), che dà la coerenza, la proprietà della disgiunzione (@prop:cutel-disjunction), la decidibilità (@prop:cutel-decidable) e l'interpolazione di Craig (@thm:cutel-interpolation).
- La ricerca in LJ può entrare in un ciclo (@fig:cutel-loop). Nel calcolo G4ip le premesse sono più piccole delle conclusioni in un ordine sui multinsiemi, quindi la ricerca termina (@def:cutel-g4ip, @thm:cutel-g4ip-terminates, @alg:cutel-g4ip). Deriva gli stessi sequenti di LJ (@prop:cutel-g4ip-equivalent), e la `itauto` di Lean lo esegue.
- LK consente più formule a destra e deriva le tautologie classiche. Le sue regole sono tutte invertibili, quindi la sua ricerca decide la verità, e ne segue l'eliminazione del taglio per LK (@alg:cutel-lk, @thm:cutel-lk).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Gamma \Rightarrow C$ | il sequente con il lato sinistro $\Gamma$ e il lato destro $C$ | @sec:cutel-sequents |
| $h^*(\Gamma \Rightarrow C)$ | l'altezza minima di una derivazione di un sequente | @sec:cutel-consequences |
| $\top$ | la formula $\bot \to \bot$ | @sec:cutel-consequences |
| $w(A)$ | il peso di una formula | @sec:cutel-g4ip |
| $N \prec M$ | l'ordine sui pesi, che sono multinsiemi | @sec:cutel-g4ip |
| $\Gamma \Rightarrow \Delta$ | un sequente di LK, con un multinsieme a destra | @sec:cutel-lk |
