---
title: Riepilogo
source: content/S21-counting-and-probability/05-binomial-expansion/summary.md
source_hash: "16fb4bdc"
translator: agent
reviewed_by: ""
---

1. All'inizio del capitolo, le potenze $11^2 = 121$, $11^3 = 1331$ e $11^4 = 14641$ mostravano le righe del triangolo di Tartaglia. Il motivo è che $11^n = (1 + 10)^n$, e in $11^5 = 161\,051$ la regolarità è solo nascosta dai riporti.
2. Per sviluppare $(a + b)^n$, prendi una lettera da ogni parentesi in tutti i modi possibili. Ogni modo è una stringa di $n$ lettere a e b, e una stringa con $k$ lettere b dà $a^{n-k} b^k$.
3. Il teorema binomiale: $(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$. I coefficienti sono la riga $n$ del triangolo di Tartaglia. Una dimostrazione conta le stringhe, un'altra usa l'induzione e la regola di Tartaglia.
4. Casi particolari: $(1 + x)^n = \sum_{k} \binom{n}{k} x^k$, e in $(a - b)^n$ i termini con $k$ dispari sono negativi.
5. Il termine generale $\binom{n}{k} a^{n-k} b^k$ dà un termine senza gli altri. Il primo termine ha $k = 0$, quindi il termine numero $k + 1$ ha indice $k$.
6. Metti ogni parte del binomio tra parentesi con il suo numero e il suo segno, come in $(2x)^3 = 8x^3$ e $(-3)^3 = -27$. Verifica uno sviluppo con $x = 1$.
7. Quando $b$ è piccolo, i primi termini danno una buona stima, come in $1.02^{10} \approx 1 + 0.2 + 0.018 + 0.00096$.
8. $\binom{n}{k+1} = \binom{n}{k} \frac{n - k}{k + 1}$. I numeri di una riga crescono fino al centro e poi decrescono di nuovo.
9. $\sum_k \binom{n}{k} = 2^n$, la somma a segni alterni è 0 per $n \ge 1$, e $\sum_k k \binom{n}{k} = n 2^{n-1}$. Ogni somma ha una dimostrazione con il teorema e una dimostrazione per conteggio.
10. Per $x \ge 0$ e $n \ge 2$, $(1 + x)^n \ge 1 + nx + \frac{n(n - 1)}{2} x^2$. Quindi $2^n > \frac{n^2}{2}$.

## Simboli

Questo capitolo non introduce nuovi simboli.
