---
title: Gruppi risolubili e nilpotenti
source: content/A3-groups/10-solvable-nilpotent/index.md
source_hash: "4f285e45"
translator: agent
reviewed_by: ""
---

Sfogliamo il gruppo $S_4$ come una cipolla. Il suo sottogruppo dei commutatori è $A_4$, il sottogruppo dei commutatori di $A_4$ è il gruppo di Klein $V$, e $V$ è abeliano. A ogni passo lo strato che si stacca è un gruppo abeliano: $\mathbb{Z}/2$, poi $\mathbb{Z}/3$, poi $V$. La @fig:solv-opening disegna gli strati con i 24 elementi di $S_4$ come punti.

::: figure fig:solv-opening {fig=a3-solv-opening width=0.85}
Il gruppo $S_4$ a strati. Al centro c'è l'identità, il disco interno è $V$, il disco mediano è $A_4$ e il disco esterno è $S_4$. I punti contano gli elementi di ogni anello: 1, 3, 8 e 12. Ogni anello è la differenza tra due termini della serie derivata, e i quozienti a destra sono abeliani.
:::

Un gruppo che si può sfogliare fino all'identità in questo modo è risolubile, e per $S_5$ ci si ferma presto. Questo capitolo studia i gruppi risolubili, i gruppi nilpotenti, che sono loro parenti stretti, e il motivo del nome: Galois dimostrò che un'equazione è risolubile per radicali esattamente quando il suo gruppo è risolubile. Calcoliamo gli strati dei gruppi di permutazioni con un programma, da $S_4$ al cubo di Rubik, e scopriamo che i gruppi nilpotenti finiti sono esattamente i prodotti diretti di gruppi di ordine potenza di un primo.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se un gruppo è risolubile, a partire da una serie a fattori abeliani o dalla sua serie derivata;
- calcolare la serie derivata di un gruppo di permutazioni a mano e con un programma;
- dimostrare che sottogruppi, quozienti ed estensioni di gruppi risolubili sono risolubili, e che i gruppi di ordine $pq$ e $p^2 q$ sono risolubili;
- spiegare perché $S_5$ non è risolubile e che cosa significa per l'equazione di quinto grado;
- trovare la serie centrale inferiore e la serie centrale superiore di un gruppo e la sua classe di nilpotenza;
- dimostrare che i $p$-gruppi finiti sono nilpotenti, e che un gruppo finito è nilpotente esattamente quando è il prodotto dei suoi sottogruppi di Sylow;
- enunciare il teorema di Burnside e il teorema di Feit-Thompson e usarli per dimostrare che un gruppo è risolubile.

## Prerequisiti

Dal Capitolo 3 servono i [[commutator|commutatori]] e il [[commutator-subgroup|sottogruppo dei commutatori]] (@def:hom-commutator-subgroup, @prop:hom-abelianization), i teoremi di isomorfismo (@thm:hom-first-isomorphism, @thm:hom-third-isomorphism) e il [[center-of-group|centro]]. Dai Capitoli 4 e 5 servono il centro di un $p$-gruppo (@prop:act-p-group-center), i [[normalizer|normalizzatori]] e i teoremi di Sylow (@thm:syl-third, @prop:syl-normalizer-self). Dal Capitolo 6 serve la semplicità di $A_n$ (@thm:alt-an-simple) e l'algoritmo di Schreier-Sims (@alg:alt-schreier-sims). Dal Capitolo 9 servono le serie subnormali e i fattori di composizione (@def:jh-composition-series, @thm:jh-jordan-holder).
