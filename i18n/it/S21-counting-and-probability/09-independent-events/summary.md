---
title: Riepilogo
source: content/S21-counting-and-probability/09-independent-events/summary.md
source_hash: "3d187ab7"
translator: agent
reviewed_by: ""
---

1. Due eventi $A$ e $B$ sono indipendenti quando $P(A \cap B) = P(A) \cdot P(B)$. Per $P(B) > 0$ questo significa $P(A \mid B) = P(A)$: la notizia di $B$ non cambia la probabilità di $A$.
2. Per verificare l'indipendenza, calcola $P(A)$, $P(B)$ e $P(A \cap B)$ e confronta. Un'impressione non è una verifica: «la somma è 7» e «il dado rosso mostra 6» sono indipendenti, ma «la somma è 8» e «il dado rosso mostra 6» non lo sono.
3. Se $A$ e $B$ sono indipendenti, lo sono anche $A$ e $B^{c}$, $A^{c}$ e $B$, e $A^{c}$ e $B^{c}$.
4. Eventi incompatibili con probabilità positive non sono mai indipendenti, perché $P(A \cap B) = 0 < P(A) \cdot P(B)$. Gli eventi incompatibili danno la regola della somma per «o», gli eventi indipendenti danno la regola del prodotto per «e».
5. Gli eventi con probabilità 0 o 1 sono indipendenti da ogni evento.
6. Tre o più eventi sono mutuamente indipendenti quando la regola del prodotto vale per ogni gruppo di due o più di essi. L'indipendenza a due a due non basta.
7. In $n$ prove indipendenti con probabilità di successo $p$, la probabilità di almeno un successo è $1 - (1 - p)^n$. Questo risolve il problema di de Méré: 4 lanci di un dado danno circa 0.518, e 24 lanci di due dadi danno circa 0.491.
8. Una moneta non ricorda il suo passato. Dopo una serie di teste, la probabilità di croce è ancora $\frac{1}{2}$.
9. I componenti in serie funzionano con probabilità $p_1 p_2 \cdots p_n$, quelli in parallelo con probabilità $1 - (1 - p_1) \cdots (1 - p_n)$. Le formule non valgono quando una causa può far guastare più componenti.
