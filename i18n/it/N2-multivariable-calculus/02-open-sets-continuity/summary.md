---
title: Riepilogo
source: content/N2-multivariable-calculus/02-open-sets-continuity/summary.md
source_hash: "da20fc1b"
translator: agent
reviewed_by: ""
---

- La palla aperta $B(\mathbf{a}, r)$ è l'insieme dei punti a distanza minore di $r$ da $\mathbf{a}$. Un insieme è aperto se contiene una palla intorno a ciascuno dei suoi punti. Un insieme chiuso è un insieme il cui complementare è aperto (@def:open-set, @def:closed-set).
- Le unioni di insiemi aperti e le intersezioni finite di insiemi aperti sono insiemi aperti. Le intersezioni e le unioni finite di insiemi chiusi sono insiemi chiusi (@prop:top-unions-intersections).
- L'interno $\operatorname{int} A$ è il più grande insieme aperto contenuto in $A$, la chiusura $\overline{A}$ è il più piccolo insieme chiuso che contiene $A$, e il bordo è $\partial A = \overline{A} \setminus \operatorname{int} A$ (@prop:top-interior-closure).
- Una successione in $\mathbb{R}^n$ converge se e solo se converge ciascuna coordinata (@prop:coordinatewise-convergence). Un insieme è chiuso se e solo se contiene i limiti delle successioni convergenti in esso (@prop:top-closed-sequences), e ogni successione di Cauchy converge (@prop:top-cauchy-complete).
- Ogni successione limitata in $\mathbb{R}^n$ ammette una sottosuccessione convergente (@thm:bolzano-weierstrass-rn). Un insieme è compatto se ogni successione in esso ammette una sottosuccessione convergente nell'insieme, e gli insiemi compatti sono gli insiemi chiusi e limitati (@thm:heine-borel).
- Definiamo limiti e continuità tramite le norme come in N1. Somme, prodotti, quozienti e composizioni di funzioni continue sono continue (@prop:top-continuity-rules). Un limite deve valere lungo tutti i cammini verso il punto, non solo lungo le rette (@ex:top-limit-along-lines).
- Le controimmagini di insiemi aperti tramite funzioni continue sono aperte, e lo stesso vale per gli insiemi chiusi (@prop:top-preimages). Così insiemi come $\{g < c\}$ sono aperti, e gli insiemi di livello $\{g = c\}$ di una funzione continua $g$ sono insiemi chiusi.
- Una funzione continua su un insieme compatto non vuoto ammette un valore massimo e un valore minimo (@thm:extreme-value-rn), ed è uniformemente continua (@thm:uniform-continuity-rn).
- Un insieme è connesso per cammini se due suoi punti qualsiasi sono uniti da un cammino nell'insieme. Ogni insieme convesso ha questa proprietà, e una funzione continua su un insieme connesso per cammini assume ogni valore compreso tra due dei suoi valori (@prop:path-connected-ivt).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $B(\mathbf{a}, r)$ | la palla aperta di raggio $r$ intorno a un punto $\mathbf{a}$ di $\mathbb{R}^n$ | @sec:top-open-sets |
| $\overline{B}(\mathbf{a}, r)$ | la palla chiusa di raggio $r$ intorno a un punto $\mathbf{a}$ di $\mathbb{R}^n$ | @sec:top-open-sets |
| $\operatorname{int} A$ | l'interno di un insieme $A$ di $\mathbb{R}^n$ | @sec:top-open-sets |
| $\overline{A}$ | la chiusura di un insieme $A$ di $\mathbb{R}^n$ | @sec:top-open-sets |
| $\partial A$ | il bordo di un insieme $A$ di $\mathbb{R}^n$ | @sec:top-open-sets |
