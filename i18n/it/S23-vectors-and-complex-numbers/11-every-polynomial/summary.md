---
title: Riepilogo
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/summary.md
source_hash: "a2b95994"
translator: agent
reviewed_by: ""
---

1. Un polinomio di grado $n$ ha la forma $a_n z^n + \dots + a_1 z + a_0$ con $a_n \ne 0$. I suoi coefficienti e le sue radici possono essere numeri complessi.
2. Teorema del fattore: $p(c) = 0$ esattamente quando $p(z) = (z - c)\,q(z)$, con $q$ di grado $n - 1$. La radice $c$ dà il fattore $z - c$.
3. Un polinomio di grado $n \ge 1$ ha al massimo $n$ radici distinte.
4. Teorema fondamentale dell'algebra: ogni polinomio di grado $n \ge 1$ a coefficienti complessi ha una radice complessa.
5. Quindi $p(z) = a_n(z - z_1) \cdots (z - z_n)$, e $p$ ha esattamente $n$ radici, contate con molteplicità. Il modulo $|p(z)|$ è $|a_n|$ volte il prodotto delle distanze da $z$ alle radici.
6. Se i coefficienti sono reali, il coniugato di una radice è una radice. Un polinomio reale è un prodotto di fattori reali di grado $1$ e $2$, e un polinomio reale di grado dispari ha una radice reale.
7. L'immagine della circonferenza $|z| = r$ tramite $p$ gira $0$ volte attorno a $0$ per $r$ piccolo e $n$ volte per $r$ grande. Il numero di avvolgimento può cambiare solo dove l'immagine passa per $0$, cioè in una radice.
8. La dimostrazione con i numeri di avvolgimento richiede una scelta continua dell'argomento e una distanza minima positiva: le dimostrano i volumi successivi.
9. Formule di Viète: la somma delle radici è $-\frac{a_{n - 1}}{a_n}$, il prodotto è $(-1)^n\frac{a_0}{a_n}$, e la somma dei prodotti di $k$ radici è $(-1)^k\frac{a_{n - k}}{a_n}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{c}$ | il coniugato di una radice $c$; se i coefficienti sono reali, è anche lui una radice | @sec:fundamental-theorem |
