---
title: Riepilogo
source: content/S17-functions-and-graphs/08-remainder-factor/summary.md
source_hash: "6bc744f0"
translator: agent
reviewed_by: ""
---

1. Teorema del resto: il resto della divisione di un polinomio $p$ per $x - a$ è il valore $p(a)$, quindi $p(x) = (x - a)\,q(x) + p(a)$.
2. Il resto di $p$ nella divisione per $ax - b$, con $a \ne 0$, è $p\left(\frac{b}{a}\right)$, il valore nel punto in cui il divisore si annulla.
3. Per un divisore $(x - a)(x - b)$ con $a \ne b$, il resto è $cx + d$, e i valori $p(a)$ e $p(b)$ danno due equazioni in $c$ e $d$.
4. Teorema di Ruffini: $x - a$ è un fattore di $p$ esattamente quando $p(a) = 0$.
5. Se $a_1, \ldots, a_k$ sono radici diverse di $p$, allora $(x - a_1) \cdots (x - a_k)$ è un fattore di $p$.
6. Un polinomio senza radici non ha fattori di grado 1, ma può avere fattori di grado superiore, per esempio $x^4 + 4 = \left(x^2 + 2x + 2\right)\left(x^2 - 2x + 2\right)$.
7. Il polinomio nullo ha tutti i coefficienti nulli e ogni numero come radice. Un polinomio di grado $n \ge 0$ ha al più $n$ radici diverse.
8. Una retta orizzontale incontra il grafico di un polinomio di grado $n \ge 1$ al massimo $n$ volte.
9. Un polinomio nullo o di grado al massimo $n$ con più di $n$ radici è il polinomio nullo.
10. Due polinomi di grado al massimo $n$ che coincidono in $n + 1$ numeri diversi hanno gli stessi coefficienti. Quindi un'identità tra polinomi significa uguaglianza dei coefficienti.
11. Il metodo dei coefficienti indeterminati determina numeri incogniti in un'identità: si confrontano i coefficienti di ogni potenza oppure si confrontano i valori in numeri scelti da noi.
12. Per $n + 1$ punti con prime coordinate diverse passa esattamente un polinomio nullo o di grado al massimo $n$: il polinomio interpolante. La forma di Lagrange lo costruisce a partire dalle parti $L_i$ che valgono 1 in un nodo e 0 negli altri.
13. Un elenco di valori non determina il valore successivo: il polinomio che passa per $(n, 2^n)$ con $n = 0, \ldots, 4$ dà 31 in 5, non 32.
