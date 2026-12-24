---
title: Riepilogo
source: content/S20-sequences-and-series/05-geometric-sums/summary.md
source_hash: "366eba47"
translator: agent
reviewed_by: ""
---

1. Una serie geometrica è la somma $a + ar + \dots + ar^{n-1}$ dei primi $n$ termini di una progressione geometrica. Per $r \ne 1$ la somma è $a \cdot \frac{r^n - 1}{r - 1}$, mentre per $r = 1$ è $na$.
2. Conta i termini prima di usare la formula. L'esponente dell'ultimo termine è $n - 1$, non $n$.
3. Le somme di una progressione geometrica seguono una regola $S_n = c\left(r^n - 1\right)$, e ogni regola di questo tipo con $c \ne 0$ viene da una progressione geometrica.
4. La stessa algebra dà i fattori $x^n - y^n = (x - y)\left(x^{n-1} + x^{n-2}y + \dots + y^{n-1}\right)$. Quindi $2^n - 1$ non è primo quando $n$ non è primo.
5. Una rendita è una successione di versamenti uguali a intervalli di tempo uguali. Con $n$ pagamenti $P$ al tasso $i$ per periodo, vale $P \cdot \frac{(1 + i)^n - 1}{i}$ subito dopo l'ultimo pagamento.
6. Usa il tasso riferito a un singolo periodo. Un tasso del 12% annuo con pagamento mensile è dell'1% al mese, non del 12% e non del 12% diviso per il numero di anni.
7. Il valore attuale di $A$ pagato dopo $k$ periodi è $A(1 + i)^{-k}$. I valori attuali di $n$ pagamenti $P$ danno in totale $P \cdot \frac{1 - (1 + i)^{-n}}{i}$.
8. Un prestito $L$ viene restituito con $n$ pagamenti uguali $P = \frac{Li}{1 - (1 + i)^{-n}}$. Nel piano di ammortamento, le quote che restituiscono il debito formano una progressione geometrica di ragione $1 + i$, quindi in un prestito lungo i primi pagamenti sono in gran parte interessi.
9. Se $P > iL$, il numero di pagamenti che estingue un debito si ricava da un logaritmo. Se $P \le iL$, il debito non si riduce mai.
10. Per confrontare offerte di pagamenti in momenti diversi, porta tutti i pagamenti allo stesso istante moltiplicando per il fattore $(1 + i)$, e poi confronta.
