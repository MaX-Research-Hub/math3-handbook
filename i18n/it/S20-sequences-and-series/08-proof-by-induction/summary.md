---
title: Riepilogo
source: content/S20-sequences-and-series/08-proof-by-induction/summary.md
source_hash: "d3809106"
translator: agent
reviewed_by: ""
---

1. Uno schema che vale in molti casi può fallire più avanti. Il numero $n^2 + n + 41$ è primo da $n = 0$ a $39$, ma $p(40) = 41^2$, e $2^{32} + 1$ è divisibile per 641. Le verifiche possono smentire un enunciato, ma non dimostrarlo mai per ogni $n$.
2. Il principio di induzione: se $P(1)$ è vero e $P(n)$ implica $P(n + 1)$ per ogni $n \ge 1$, allora $P(n)$ è vero per ogni $n \ge 1$. Segue dal fatto che ogni insieme non vuoto di numeri interi ha un elemento minimo.
3. Una dimostrazione per induzione ha un passo base, la dimostrazione di $P(1)$, e un passo induttivo, la dimostrazione che $P(n)$ implica $P(n + 1)$. Nel passo, la supposizione $P(n)$ è l'ipotesi induttiva.
4. Scrivi il passo in questo ordine: supponi $P(n)$, scrivi per esteso l'obiettivo $P(n + 1)$, parti da un membro dell'obiettivo, usa l'ipotesi e arriva all'altro membro. Non supporre mai l'obiettivo.
5. Per una somma, la somma fino a $n + 1$ è la somma fino a $n$ più il termine con $n + 1$ al posto di $n$. L'induzione dimostra la somma di Gauss, la somma dei numeri dispari, la somma geometrica e $\frac12 + \dots + \frac1{2^n} = 1 - \frac1{2^n}$.
6. L'induzione dimostra una formula, ma non la trova. Calcola i primi valori, indovina, poi dimostra. Il rompicapo della Torre di Hanoi ha $M_{n + 1} = 2M_n + 1$, e l'induzione dimostra che $M_n = 2^n - 1$.
7. Per la divisibilità, scrivi l'espressione per $n + 1$ come l'espressione per $n$ più un multiplo del divisore: $n^3 + 2n$ è divisibile per 3, e $5^n - 1$ per 4.
8. Una fila di domino può iniziare da qualsiasi numero intero $m$. Quindi $2^n > n^2$ per $n \ge 5$ e $1 \cdot 2 \cdots n > 2^n$ per $n \ge 4$.
9. Servono tutte e due le parti. «$n^2 + n$ è dispari» ha un passo ma nessun passo base. I primi di Eulero hanno un passo base ma nessun passo. I cavalli falliscono perché il passo non vale per $n = 1$.
10. Nell'induzione forte il passo può usare tutti gli enunciati $P(m), \dots, P(n)$. Così si dimostra che ogni $n \ge 2$ è primo o un prodotto di primi e, con due passi base, si dimostrano fatti sui numeri di Fibonacci. Le dimostrazioni del Capitolo 7 per il rompicapo delle torri di Hanoi e per la formula di Binet sono dimostrazioni per induzione, e l'induzione dimostra l'identità di Cassini $F_{n + 1}F_{n - 1} - F_n^2 = (-1)^n$.
