---
title: Riepilogo
source: content/S18-exponentials-and-logarithms/01-doubling/summary.md
source_hash: "42420116"
translator: agent
reviewed_by: ""
---

1. Sulla scacchiera, la casella $n$ contiene $2^{n-1}$ chicchi, e le caselle da 1 a $n$ contengono $1 + 2 + \dots + 2^{n-1} = 2^n - 1$ chicchi. La dimostrazione raddoppia la somma e sottrae.
2. La stima $2^{10} = 1024 \approx 10^3$ permette di determinare rapidamente l'ordine di grandezza di una potenza di 2.
3. Una quantità cresce con fattore $b > 1$, oppure decade con fattore $b$ con $0 < b < 1$, quando ogni valore è $b$ volte il valore che lo precede. Partendo dal valore iniziale $a$, il valore dopo $n$ passi è $a \cdot b^n$.
4. Criterio del rapporto: i valori positivi hanno la forma $a \cdot b^n$ esattamente quando il rapporto tra ogni valore e quello che lo precede è lo stesso numero $b$. Le regole lineari hanno invece differenze uguali.
5. Una crescita del $p$ % per passo ha fattore $1 + \frac{p}{100}$, e una diminuzione del $p$ % ha fattore $1 - \frac{p}{100}$. I fattori di più passi si moltiplicano; le percentuali non si sommano.
6. Un decadimento non raggiunge mai 0, ma scende sotto ogni livello positivo. Per il dimezzamento, $\left(\frac12\right)^n \le \frac{1}{n + 1}$.
7. Disuguaglianza di Bernoulli: $(1 + r)^n \ge 1 + nr$ per $r \ge -1$ e ogni numero intero $n \ge 0$.
8. Una crescita con fattore $b > 1$ supera qualsiasi crescita a quantità fissa: $b^n > c + dn$ per ogni $n$ sufficientemente grande.
9. La regola $a \cdot b^t$ vale per ogni istante intero $t$. Un $t$ negativo rappresenta il passato, e $b^{-t} = \left(\frac1b\right)^t$, quindi un decadimento è una crescita letta al contrario.
10. Un passo lungo $k$ volte ha fattore $b^k$. Un passo più breve richiede una radice di $b$, che il Capitolo 2 definisce.
