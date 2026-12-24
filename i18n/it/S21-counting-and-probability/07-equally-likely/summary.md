---
title: Riepilogo
source: content/S21-counting-and-probability/07-equally-likely/summary.md
source_hash: "bf84d72c"
translator: agent
reviewed_by: ""
---

1. Lo spazio campionario $\Omega$ di un esperimento è l'insieme di tutti i suoi esiti. Un evento è un sottoinsieme di $\Omega$ e si verifica quando l'esito gli appartiene.
2. Le parole «o», «e» e «non» diventano, nell'ordine, l'unione $A \cup B$, l'intersezione $A \cap B$ e il complementare $A^{c}$. L'evento impossibile è $\varnothing$ e l'evento certo è $\Omega$.
3. Quando gli esiti sono equiprobabili, $P(A) = \frac{|A|}{|\Omega|}$, e $0 \le P(A) \le 1$.
4. Due eventi sono incompatibili quando $A \cap B = \varnothing$. Allora $P(A \cup B) = P(A) + P(B)$: è la regola della somma.
5. Per ogni evento vale $P(A^{c}) = 1 - P(A)$ e $P(A \cup B) = P(A) + P(B) - P(A \cap B)$. Se $A \subseteq B$, allora $P(A) \le P(B)$.
6. Per calcolare una probabilità contando, conta $\Omega$ e $A$ nello stesso modo, tutti e due con l'ordine o tutti e due senza ordine. Scegli lo spazio campionario più piccolo con esiti equiprobabili che risponda comunque alla domanda.
7. Per «almeno uno», conta il complementare. La stessa carta o la stessa persona non deve essere contata due volte.
8. In un gruppo di 23 persone, la probabilità che almeno due abbiano lo stesso compleanno è circa 0.507, perché 23 persone formano 253 coppie.
9. Gli esiti di uno spazio campionario naturale non sono necessariamente equiprobabili: le somme di due dadi non lo sono. In un modello con pesi $p(\omega) \ge 0$ la cui somma è 1, $P(A)$ è la somma dei pesi degli esiti in $A$ e valgono le stesse regole.

## Simboli

| Simbolo | Significato | Sezione |
|---|---|---|
| $\Omega$ | lo spazio campionario, l'insieme di tutti gli esiti | @sec:eql-space |
| $\lvert A \rvert$ | il numero di esiti nell'evento $A$ | @sec:eql-space |
| $P(A)$ | la probabilità dell'evento $A$ | @sec:eql-space |
| $A \cup B$ | l'evento «$A$ o $B$» | @sec:eql-space |
| $A \cap B$ | l'evento «$A$ e $B$» | @sec:eql-space |
| $A^{c}$ | il complementare, l'evento «non $A$» | @sec:eql-space |
| $\varnothing$ | l'insieme vuoto, l'insieme senza elementi | @sec:eql-space |
