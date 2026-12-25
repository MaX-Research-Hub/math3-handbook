---
title: Riepilogo
source: content/F5-computability/10-arithmetical-hierarchy/summary.md
source_hash: "449ecc9c"
translator: agent
reviewed_by: ""
---

- Una relazione $\Sigma_n$ ha $n$ blocchi alternati di quantificatori non limitati, il primo $\exists$, davanti a una relazione decidibile. La funzione coppia comprime un blocco, e le classi sono chiuse rispetto a $\wedge$, $\vee$ e quantificatori limitati (@def:ahier-sigma-n, @prop:ahier-contraction, @thm:ahier-closure).
- $\mathrm{Tot}$ è $\Pi_2$-completo, $\mathrm{Fin}$ è $\Sigma_2$-completo e $\mathrm{Cof}$ è $\Sigma_3$-completo (@thm:ahier-tot, @prop:ahier-fin, @prop:ahier-cof).
- Un'esecuzione con oracolo che si ferma dipende da una parte finita dell'oracolo. $\le_T$ è un preordine (@def:ahier-oracle, @prop:ahier-use, @prop:ahier-preorder).
- Il salto $A'$ è r.e. in $A$, non calcolabile in $A$, ed è $\le_1$-completo rispetto agli insiemi r.e. in $A$ (@thm:ahier-jump, @prop:ahier-jump-monotone).
- Teorema di Post: gli insiemi $\Sigma_{n + 1}$ sono gli insiemi r.e. in $\emptyset^{(n)}$, e gli insiemi $\Delta_{n + 1}$ sono quelli calcolabili in $\emptyset^{(n)}$. Quindi $\Sigma_n \ne \Pi_n$ per $n \ge 1$ (@thm:ahier-post, @thm:ahier-proper).
- Lemma del limite: $A$ è $\Delta_2$ esattamente quando una congettura calcolabile converge a $\chi_A$ (@thm:ahier-limit, @prop:ahier-expansionary).
- $\mathrm{Tr}_{\Sigma_n}$ è $\Sigma_n$-completo, e $\mathrm{Tr}$ non è aritmetico (@prop:ahier-truth).
- Collegamento: il salto si itera lungo i buoni ordinamenti calcolabili (@fig:ahier-ordinals).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Sigma_n$ | le relazioni con $n$ blocchi alternati di quantificatori, il primo esistenziale, davanti a una relazione decidibile | @sec:ahier-classes |
| $\Pi_n$ | le relazioni con $n$ blocchi alternati di quantificatori, il primo universale, davanti a una relazione decidibile | @sec:ahier-classes |
| $\Delta_n$ | le relazioni che sono sia $\Sigma_n$ sia $\Pi_n$ | @sec:ahier-classes |
| $\mathrm{Cof}$ | gli indici con dominio cofinito | @sec:ahier-index-sets |
| $\varphi^A_e$ | la funzione parziale calcolata dal programma con oracolo $e$ con oracolo $A$ | @sec:ahier-oracles |
| $W^A_e$ | il dominio di $\varphi^A_e$ | @sec:ahier-oracles |
| $A \le_T B$ | $A$ è Turing-riducibile a $B$ | @sec:ahier-oracles |
| $A \equiv_T B$ | $A \le_T B$ e $B \le_T A$, equivalenza di Turing | @sec:ahier-oracles |
| $A'$ | il salto di $A$, i numeri $e$ per cui $\varphi^A_e(e)$ è definito | @sec:ahier-jump |
| $\emptyset^{(n)}$ | l'$n$-esimo salto dell'insieme vuoto | @sec:ahier-jump |
| $\mathrm{Tr}_{\Sigma_n}$ | i codici degli enunciati $\Sigma_n$ veri | @sec:ahier-truth |
