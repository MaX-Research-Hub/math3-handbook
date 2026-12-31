---
title: Riepilogo
source: content/G5-algebraic-topology/12-lefschetz/summary.md
source_hash: "79c3b896"
translator: agent
reviewed_by: ""
---

- Il numero di Lefschetz $L(f) = \sum_k (-1)^k \operatorname{tr} f_*$ è la somma alternata delle tracce di $f_*$ sull'omologia a coefficienti razionali. È un intero e un invariante di omotopia, $L(\mathrm{id}) = \chi$, e un'applicazione di $S^n$ ha $L(f) = 1 + (-1)^n \deg f$ (@def:lef-number, @prop:lef-homotopy-invariance, @eq:lef-sphere).
- Per la formula di traccia di Hopf, le tracce di un'applicazione di catene cellulare danno la stessa somma alternata delle tracce sull'omologia. Quindi $L(f)$ è calcolabile a partire dalle celle (@thm:lef-hopf-trace, @alg:lef-number).
- Un'approssimazione simpliciale $g$ di $f$ soddisfa $f(\operatorname{St} v) \subseteq \operatorname{St} g(v)$ per ogni vertice $v$. È omotopa a $f$ e le è vicina, ed esiste dopo abbastanza suddivisioni baricentriche del dominio (@def:lef-simplicial-approximation, @lem:lef-approximation-close, @thm:lef-simplicial-approximation).
- Se $X$ è un retratto di un complesso simpliciale finito e $L(f) \neq 0$, allora $f$ ha un punto fisso. Gli spazi contraibili di questo tipo e gli spazi $\mathbb{R}P^{2n}$ e $\mathbb{C}P^{2n}$ hanno la proprietà del punto fisso, e un'applicazione di $S^n$ con $\deg f \neq (-1)^{n+1}$ ha un punto fisso (@thm:lef-lefschetz, @prop:lef-brouwer, @prop:lef-even-projective, @prop:lef-sphere-degree).
- Un'applicazione lineare $f_A$ del toro $T^n$ ha $L(f_A) = \det(I - A)$, e ha esattamente $|\det(I - A)|$ punti fissi quando questo non è $0$. L'applicazione del gatto ha un punto fisso, e $f_{A^2}$ ne ha cinque (@thm:lef-torus, @prop:lef-cat-map, @alg:lef-torus).
- Un'applicazione omotopa all'identità di uno spazio con $\chi \neq 0$ ha un punto fisso, e ogni flusso su uno spazio di questo tipo ha un punto stazionario. Un'azione libera di un gruppo finito ha $L(g) = 0$ per $g \neq 1$, quindi solo i gruppi di ordine al più $2$ agiscono liberamente su $S^{2n}$ (@thm:lef-euler, @cor:lef-flow, @prop:lef-free-action).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L(f)$ | il numero di Lefschetz di un'applicazione $f \colon X \to X$ | @sec:lef-number |
| $\operatorname{St}$ | la stella aperta $\operatorname{St} v$ di un vertice $v$ | @sec:lef-simplicial-approximation |
| $N(f)$ | il numero di Nielsen di $f$ | @sec:lef-tori |
