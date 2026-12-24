---
title: Riepilogo
source: content/S21-counting-and-probability/08-given-information/summary.md
source_hash: "ad8f1361"
translator: agent
reviewed_by: ""
---

1. Quando veniamo a sapere che un evento $B$ si è verificato, $B$ diventa il nuovo spazio campionario. Per esiti equiprobabili, la probabilità di $A$ dato $B$ è $\frac{|A \cap B|}{|B|}$.
2. In generale, la probabilità condizionata di $A$ dato $B$ è $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$, con $P(B) > 0$. Per una tabella di frequenze, dividi la cella per il totale della condizione.
3. Fissata una condizione $B$, le probabilità condizionate rispettano tutte le regole della probabilità, come $P(A^{c} \mid B) = 1 - P(A \mid B)$.
4. $P(A \mid B)$ non è $P(A \cap B)$. Chiediti qual è il totale: il gruppo di $B$, oppure tutti.
5. La regola del prodotto è $P(A \cap B) = P(A) \cdot P(B \mid A)$. In un diagramma ad albero, i rami della seconda fase portano le probabilità condizionate, e la probabilità di un cammino è il prodotto dei suoi rami.
6. Per tre eventi, $P(A \cap B \cap C) = P(A) \cdot P(B \mid A) \cdot P(C \mid A \cap B)$. Senza reinserimento, i fattori cambiano a ogni estrazione.
7. Per una partizione $B_1, \dots, B_k$ di $\Omega$, la formula della probabilità totale dà $P(A) = \sum_i P(B_i) \cdot P(A \mid B_i)$: somma i cammini dell'albero che terminano in $A$. È una media ponderata, non una media semplice.
8. $P(A \mid B)$ e $P(B \mid A)$ sono in generale numeri diversi. Sono legati da $P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A)$, e il Capitolo 10 costruisce su questa identità il teorema di Bayes.

## Simboli

| Simbolo | Significato | Sezione |
|---|---|---|
| $P(A \mid B)$ | la probabilità condizionata di $A$ dato $B$ | @sec:cnd-definition |
