---
title: Riepilogo
source: content/S21-counting-and-probability/10-bayes-rule/summary.md
source_hash: "16af92e4"
translator: agent
reviewed_by: ""
---

1. Un test medico ha una sensibilità $P(T \mid I)$ e una specificità $P(T^{c} \mid I^{c})$. La prevalenza $P(I)$ riguarda il gruppo di persone che sottoponiamo al test, non il test.
2. Una tabella di 10 000 persone risponde alla domanda «che cosa significa un risultato positivo?» con numeri interi. Compilala nell'ordine: prevalenza, poi sensibilità, poi specificità. Poi leggi la colonna dei risultati positivi.
3. Teorema di Bayes: $P(A \mid B) = \dfrac{P(B \mid A) \, P(A)}{P(B \mid A) \, P(A) + P(B \mid A^{c}) \, P(A^{c})}$. Il numeratore è un cammino dell'albero, e il denominatore è la somma di tutti i cammini verso $B$.
4. Per una malattia rara, la maggior parte dei risultati positivi può essere formata da falsi positivi, anche con un buon test. Confondere $P(T \mid I)$ con $P(I \mid T)$ è l'errore di dimenticare la prevalenza.
5. Per una partizione $A_1, \dots, A_k$, $P(A_j \mid B)$ è il cammino attraverso $A_j$ diviso per la somma di tutti i cammini verso $B$.
6. Nel gioco delle tre porte, se il conduttore sa dov'è l'automobile e mostra sempre una capra, chi cambia porta vince con probabilità $\frac{2}{3}$. La risposta dipende da come è stata prodotta l'informazione.
7. La probabilità a posteriori di un passo è la probabilità a priori del passo successivo, quando i risultati sono indipendenti per ogni persona malata e per ogni persona sana.
8. La quota di $A$ è $\frac{P(A)}{1 - P(A)}$. La quota dopo un risultato è il rapporto di verosimiglianza moltiplicato per la quota precedente.

## Simboli

Questo capitolo non introduce nuovi simboli.
