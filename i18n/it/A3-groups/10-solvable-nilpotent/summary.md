---
title: Riepilogo
source: content/A3-groups/10-solvable-nilpotent/summary.md
source_hash: "b263e9cd"
translator: agent
reviewed_by: ""
---

- Un gruppo è risolubile quando ammette una serie subnormale con fattori abeliani (@def:solv-solvable). La serie derivata $G^{(i+1)} = (G^{(i)})'$ (@def:solv-derived-series) è costituita da sottogruppi normali (@lem:solv-derived-normal), e $G$ è risolubile esattamente quando raggiunge $\{e\}$ (@prop:solv-derived-criterion). Un gruppo finito è risolubile esattamente quando i suoi fattori di composizione hanno ordine primo (@prop:solv-composition).
- $S_n$ è risolubile esattamente quando $n \leq 4$. Per $n \geq 5$ la serie derivata si ferma ad $A_n$ (@thm:solv-sn). L'@alg:solv-derived-series calcola la serie derivata di un gruppo di permutazioni a partire dai generatori, e il gruppo del cubo non è risolubile.
- I sottogruppi e i quozienti di gruppi risolubili sono risolubili, e un'estensione di un gruppo risolubile per un gruppo risolubile è risolubile (@thm:solv-closure). I gruppi di ordine $pq$ e $p^2 q$ sono risolubili (@cor:solv-pq).
- Un polinomio è risolubile per radicali esattamente quando il suo gruppo di Galois è risolubile. Il polinomio di quinto grado $x^5 - 4x + 2$ ha gruppo di Galois $S_5$ e non ammette una formula per radicali (@sec:solv-galois).
- Un gruppo è nilpotente quando ammette una serie centrale (@def:solv-central-series, @def:solv-nilpotent). La serie centrale inferiore scende e quella superiore sale (@def:solv-lower-central, @def:solv-upper-central), ed entrambe arrivano in fondo nello stesso numero di passi, la classe (@prop:solv-lower-upper, @def:solv-class). I gruppi nilpotenti sono risolubili (@prop:solv-nilpotent-solvable), e $S_3$ mostra che il viceversa non vale.
- $Q_8$, $D_4$ e i gruppi di Heisenberg hanno classe 2, e $D_{2^k}$ ha classe $k$. $D_n$ è nilpotente esattamente quando $n$ è una potenza di 2 (@ex:solv-dihedral). Ogni $p$-gruppo finito è nilpotente (@prop:solv-p-group-nilpotent).
- In un gruppo nilpotente ogni sottogruppo proprio è più piccolo del suo normalizzatore (@prop:solv-normalizers-grow). Un gruppo finito è nilpotente esattamente quando è il prodotto diretto dei suoi sottogruppi di Sylow (@thm:solv-finite-nilpotent).
- Il teorema di Burnside afferma che i gruppi di ordine $p^a q^b$ sono risolubili (@thm:solv-burnside), e il teorema di Feit-Thompson afferma che i gruppi di ordine dispari sono risolubili (@thm:solv-feit-thompson). Un gruppo semplice risolubile ha ordine primo (@lem:solv-simple).
