---
title: Riepilogo
source: content/A3-groups/09-composition-series/summary.md
source_hash: "e1a26dfd"
translator: agent
reviewed_by: ""
---

- Una serie subnormale di $G$ è una catena $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\}$ con ogni $G_{i+1}$ normale in $G_i$ (@def:jh-subnormal-series). I suoi fattori sono i quozienti $G_i/G_{i+1}$ (@def:jh-factors) e, per un gruppo finito, $|G|$ è il prodotto dei loro ordini.
- Una serie di composizione è una serie subnormale i cui fattori sono tutti semplici, detti fattori di composizione (@def:jh-composition-series). Un sottogruppo normale $N$ di $G$ ha quoziente semplice $G/N$ esattamente quando è un sottogruppo normale massimale (@lem:jh-maximal-simple). Ogni gruppo finito ammette una serie di composizione (@prop:jh-existence), che l'@alg:jh-maximal-normal fornisce.
- Due serie sono equivalenti quando hanno gli stessi fattori a meno di ordine e isomorfismo (@def:jh-equivalent-series). Il teorema di Jordan-Hölder afferma che due serie di composizione qualsiasi di un gruppo finito sono equivalenti (@thm:jh-jordan-holder). Per $\mathbb{Z}/n$ dà la scomposizione unica in primi (@cor:jh-fta).
- Il lemma di Zassenhaus mette a confronto quattro sottogruppi (@lem:jh-zassenhaus). Con esso, due serie subnormali qualsiasi di un gruppo hanno raffinamenti equivalenti (@thm:jh-schreier). Quindi il teorema di Jordan-Hölder vale in ogni gruppo che ammette una serie di composizione (@cor:jh-any-group), mentre $\mathbb{Z}$ non ne ammette nessuna (@prop:jh-z-no-series).
- I fattori di composizione di $G$ sono quelli di un sottogruppo normale $N$ insieme a quelli di $G/N$ (@prop:jh-normal-factors), e quelli di $G \times H$ sono quelli di $G$ e di $H$ (@cor:jh-product-factors). Un gruppo di ordine $p^n$ ha $n$ fattori $\mathbb{Z}/p$ (@prop:jh-p-group-series). Per $n \geq 5$ il gruppo $S_n$ ha come fattori $\mathbb{Z}/2$ e $A_n$.
- Gruppi diversi possono avere gli stessi fattori di composizione. I gruppi semplici finiti sono i mattoni di tutti i gruppi finiti, e la classificazione li elenca.
