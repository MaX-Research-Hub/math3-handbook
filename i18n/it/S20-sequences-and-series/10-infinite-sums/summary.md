---
title: Riepilogo
source: content/S20-sequences-and-series/10-infinite-sums/summary.md
source_hash: "e42acbd4"
translator: agent
reviewed_by: ""
---

1. Una serie infinita $a_1 + a_2 + a_3 + \dots = \sum_{k=1}^{\infty} a_k$ ha un termine per ogni numero intero $k$. La sua $n$-esima somma parziale è $S_n = a_1 + \dots + a_n$, e $S_n = S_{n-1} + a_n$.
2. Un numero $S$ è la somma della serie se per ogni tolleranza $\varepsilon > 0$ esiste un $N$ tale che $|S_n - S| < \varepsilon$ per ogni $n \ge N$. Le somme parziali si stabilizzano allora vicino a $S$. Una serie ha al più una somma.
3. La serie di Zenone ha somma 1: $\frac12 + \frac14 + \frac18 + \dots = 1$, poiché $|S_n - 1| = \frac1{2^n}$. Allo stesso modo $\sum \frac1{k(k + 1)} = 1$, $0.333\dots = \frac13$ e $0.999\dots = 1$. Il tempo di Achille è $1 + 0.1 + 0.01 + \dots = \frac{10}{9}$ s.
4. Le somme delle serie seguono le regole delle somme finite: $\sum (a_k + b_k) = A + B$ e $\sum c\,a_k = cA$.
5. Una serie senza somma è divergente. Se le somme parziali superano ogni numero, o scendono sotto ogni numero, la serie è divergente. Ogni serie aritmetica tranne $0 + 0 + \dots$ è divergente.
6. La serie armonica $1 + \frac12 + \frac13 + \dots$ è divergente. Il raggruppamento di Oresme dà $H_{2^m} \ge 1 + \frac m2$. Le somme parziali crescono lentamente, come $\ln n + 0.5772$.
7. La serie $1 - 1 + 1 - \dots$ è divergente, poiché le sue somme parziali saltano tra 1 e 0. Le parentesi possono modificare una serie divergente, e un calcolo che suppone l'esistenza di una somma può dare una risposta falsa.
8. Se una serie ha una somma, i suoi termini si stabilizzano vicino a 0. Il viceversa è falso: i termini della serie armonica si stabilizzano vicino a 0, e la serie non ha somma.
9. Se tutti i termini sono maggiori o uguali a 0 e le somme parziali non superano un numero $M$, la serie ha una somma, minore o uguale a $M$. Questo si fonda sulla completezza dei numeri reali.
10. Confronto: se $0 \le a_k \le b_k$ e $\sum b_k$ ha una somma, allora anche $\sum a_k$ ne ha una. Se $\sum a_k$ è divergente, allora anche $\sum b_k$ lo è. Quindi $\sum \frac1{k^2}$ ha una somma minore di 2, che è $\frac{\pi^2}{6}$, e $\sum \frac1{\sqrt k}$ è divergente. La serie $1 + 1 + \frac1{2!} + \frac1{3!} + \dots$ ha somma $e$.
