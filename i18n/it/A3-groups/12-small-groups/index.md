---
title: I gruppi di ordine al più 15
source: content/A3-groups/12-small-groups/index.md
source_hash: "e226060d"
translator: agent
reviewed_by: ""
---

Quanti gruppi di ordine 8 esistono? Ne conosci già cinque: l'orologio $\mathbb{Z}/8$, i prodotti $\mathbb{Z}/4 \times \mathbb{Z}/2$ e $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$, le simmetrie $D_4$ di un quadrato e il gruppo dei quaternioni $Q_8$. In questo capitolo dimostriamo che non ce ne sono altri. Facciamo lo stesso per ogni ordine fino a 15. Il risultato è l'elenco della @fig:cls-all-groups: 28 gruppi, una casella per ciascuno.

::: figure fig:cls-all-groups {fig=a3-cls-opening width=0.95}
I gruppi di ordine $n \leq 15$, a meno di isomorfismo, una casella per ogni gruppo. Le caselle blu sono gruppi abeliani, quelle arancioni sono gruppi non abeliani. Un ordine primo dà un solo gruppo; gli ordini 8 e 12 ne danno cinque ciascuno.
:::

Gli strumenti sono quelli dei capitoli precedenti: il teorema di Lagrange, il teorema di Cauchy, i teoremi di Sylow, i prodotti semidiretti, il teorema di struttura per i gruppi abeliani finiti e le presentazioni. Per ogni ordine servono due passi. Prima mostriamo che ogni gruppo di quell'ordine è uno di un elenco breve. Poi mostriamo che i gruppi dell'elenco non sono isomorfi tra loro. Per il secondo passo un invariante basta fino all'ordine 15: il numero di elementi di ciascun ordine. Concludiamo dando un'occhiata a ordini più grandi, dove il numero di gruppi cresce rapidamente e questo invariante non basta più.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il profilo degli ordini di un gruppo piccolo e usarlo per dimostrare che due gruppi non sono isomorfi;
- elencare i gruppi di ordine $p$, $p^2$ e $pq$ con $p$ e $q$ primi, e dimostrare che l'elenco è completo;
- dimostrare che esistono esattamente cinque gruppi di ordine 8 e cinque di ordine 12, e descriverli ciascuno come gruppo di simmetrie, come gruppo di permutazioni e mediante una presentazione;
- riconoscere un dato gruppo di ordine al più 15, come $U(15)$ o le rotazioni di una scatola, dal suo profilo degli ordini;
- verificare tramite programma se due gruppi piccoli sono isomorfi;
- esporre ciò che si sa sui gruppi di ordine $p^3$, di ordine 16 e di ordine maggiore.

## Prerequisiti

Questo capitolo usa gran parte del libro. Dal Capitolo 1 ti servono [[group-isomorphism|gli isomorfismi]] e il fatto che conservano le proprietà (@prop:grp-isomorphism-invariants), e i [[dihedral-group|gruppi diedrali]] (@def:grp-dihedral). Dal Capitolo 2 ti servono il teorema di Lagrange (@thm:cos-lagrange), i gruppi di ordine primo (@cor:cos-prime-order) e il gruppo dei quaternioni (@def:cos-quaternion). Dai Capitoli 4 e 5 ti servono il teorema di Cauchy (@thm:act-cauchy), i gruppi di ordine $p^2$ (@cor:act-order-p-squared) e i teoremi di Sylow (@thm:syl-third). Dai Capitoli 7 e 8 ti servono i [[semidirect-product|prodotti semidiretti]] (@thm:sdp-internal-semidirect, @prop:sdp-order-pq) e il conteggio dei gruppi abeliani (@prop:fab-count-p-power). Dal Capitolo 11 ti servono le presentazioni e il teorema di von Dyck (@thm:pres-dyck).
