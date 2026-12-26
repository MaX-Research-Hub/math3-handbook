---
title: Riepilogo
source: content/A3-groups/12-small-groups/summary.md
source_hash: "c6e04841"
translator: agent
reviewed_by: ""
---

- Il profilo degli ordini di un gruppo finito elenca, per ogni $d$, il numero dei suoi elementi di ordine $d$ (@def:cls-order-profile). È un invariante per isomorfismo e l'@alg:cls-order-profile lo calcola a partire da una tabella. Con Lagrange, Cauchy e Sylow, il profilo è lo strumento principale del capitolo.
- Un gruppo di ordine primo $p$ è ciclico (@prop:cls-prime). Un gruppo di ordine $p^2$ è $\mathbb{Z}/p^2$ oppure $\mathbb{Z}/p \times \mathbb{Z}/p$ (@prop:cls-p-squared).
- Un gruppo di ordine $2p$, con $p$ primo dispari, è $\mathbb{Z}/2p$ oppure $D_p$ (@prop:cls-2p). Per primi $p < q$, un gruppo di ordine $pq$ è ciclico quando $p \nmid q - 1$, e c'è un altro gruppo $\mathbb{Z}/q \rtimes \mathbb{Z}/p$ quando $p \mid q - 1$ (@thm:cls-pq).
- Esistono cinque gruppi di ordine 8: $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$, $(\mathbb{Z}/2)^3$, $D_4$ e il gruppo dei quaternioni $Q_8$ (@thm:cls-order-eight).
- Esistono cinque gruppi di ordine 12: $\mathbb{Z}/12$, $\mathbb{Z}/2 \times \mathbb{Z}/6$, $A_4$, $D_6$ e il gruppo diciclico $\mathrm{Dic}_3 = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$ (@def:cls-dicyclic, @thm:cls-order-twelve). Il numero $n_3$ di 3-sottogruppi di Sylow li distingue: $n_3 = 4$ solo per $A_4$, l'unico sottogruppo di ordine 12 in $S_4$ (@lem:cls-s4-twelve).
- Esistono 28 gruppi di ordine al più 15 (@thm:cls-table). Due gruppi dello stesso ordine $n \leq 15$ sono isomorfi esattamente quando hanno lo stesso profilo (@prop:cls-profiles-differ), e la @fig:cls-decision individua un gruppo di ordine 8 o 12 con al più due domande. L'@alg:cls-isomorphic verifica se due gruppi piccoli sono isomorfi mediante una ricerca sulle immagini dei generatori.
- Esistono cinque gruppi di ordine $p^3$ per ogni primo $p$ (@prop:cls-p-cubed) e quattordici di ordine 16. All'ordine 16 il profilo non basta più a decidere: $\mathbb{Z}/4 \rtimes \mathbb{Z}/4$ e $\mathbb{Z}/4 \times \mathbb{Z}/4$ condividono lo stesso profilo (@ex:cls-sixteen). Il numero di gruppi cresce rapidamente alle potenze di 2, e i gruppi di ordine fino a 2000 sono stati elencati al calcolatore.
