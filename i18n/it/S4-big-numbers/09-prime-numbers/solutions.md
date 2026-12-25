---
title: Soluzioni
source: content/S4-big-numbers/09-prime-numbers/solutions.md
source_hash: "7402f5bc"
translator: agent
reviewed_by: ""
---

::: answer chk:prime-rectangles
1. $1 \times 10$ e $2 \times 5$. I divisori di 10 sono 1, 2, 5 e 10.
2. 5 e 11 sono primi. $4 = 2 \times 2$ e $9 = 3 \times 3$ sono composti.
3. Un numero primo ha esattamente due divisori. Il numero 1 ha un solo divisore, 1 stesso.
:::

::: answer chk:prime-test
1. $23 \div 2$, $23 \div 3$ e $23 \div 4$ lasciano tutti un resto, e $5 \times 5 = 25$ è più di 23. Quindi 23 è primo.
2. $51 \div 3 = 17$ senza resto, quindi $51 = 3 \times 17$ è composto.
3. 74 è pari e più grande di 2, quindi $74 = 2 \times 37$ è composto.
:::

::: answer chk:prime-sieve
1. 31, 37, 41, 43 e 47.
2. No. $77 = 7 \times 11$. Lo cancella il passaggio dei multipli di 7.
3. No. Quindi il crivello non lo cancella, e 97 è primo.
:::

::: answer chk:prime-break
1. $18 = 2 \times 9 = 2 \times 3 \times 3$.
2. $100 = 10 \times 10 = 2 \times 2 \times 5 \times 5$.
3. No, perché 6 e 8 non sono primi. $6 = 2 \times 3$ e $8 = 2 \times 2 \times 2$, quindi $48 = 2 \times 2 \times 2 \times 2 \times 3$.
:::

::: answer chk:prime-game
1. 14 e 41. Solo 41 è primo, perché $14 = 2 \times 7$.
2. Per esempio 2 e 2 (solo 22), e 2 e 5 (25 e 52). Anche 4 e 4, 5 e 5, 6 e 6, e 1 e 5 (15 e $51 = 3 \times 17$).
:::

::: solution exr:prime-rect-list
8: $1 \times 8$ e $2 \times 4$; i divisori sono 1, 2, 4 e 8. 14: $1 \times 14$ e $2 \times 7$; i divisori sono 1, 2, 7 e 14. 16: $1 \times 16$, $2 \times 8$ e $4 \times 4$; i divisori sono 1, 2, 4, 8 e 16.
:::

::: solution exr:prime-factors-list
2: 1 e 2. 17: 1 e 17. 29: 1 e 29. 21: 1, 3, 7 e 21. Quindi 2, 17 e 29 sono primi, e 21 non lo è, perché $21 = 3 \times 7$.
:::

::: solution exr:prime-or-not
11, 19 e 31 sono primi. 6, 25 e 27 sono composti: $6 = 2 \times 3$, $25 = 5 \times 5$, $27 = 3 \times 9$.
:::

::: solution exr:prime-sieve-read
Da 1 a 10: quattro primi, 2, 3, 5 e 7. Da 41 a 50: tre, 41, 43 e 47. Da 91 a 100: uno, 97.
:::

::: solution exr:prime-fill
(a) $18 = 2 \times 9$ e $9 = 3 \times 3$, quindi $18 = 2 \times 3 \times 3$. (b) $45 = 5 \times 9$ e $9 = 3 \times 3$, quindi $45 = 3 \times 3 \times 5$. (c) Ogni 10 è $2 \times 5$, quindi $100 = 2 \times 2 \times 5 \times 5$.
:::

::: solution exr:prime-test-numbers
37: 2, 3, 4, 5 e 6 lasciano tutti un resto, e $7 \times 7 = 49$ è più di 37, quindi 37 è primo. 39: $39 = 3 \times 13$, composto. 49: $49 = 7 \times 7$, composto. 53: 2, 3, 4, 5, 6 e 7 lasciano tutti un resto, e $8 \times 8 = 64$ è più di 53, quindi 53 è primo.
:::

::: solution exr:prime-break-list
$12 = 2 \times 2 \times 3$. $30 = 2 \times 3 \times 5$. $45 = 3 \times 3 \times 5$. $64 = 2 \times 2 \times 2 \times 2 \times 2 \times 2$.
:::

::: solution exr:prime-riddle
I primi tra 20 e 30 sono 23 e 29. La somma delle cifre di 23 è 5, e quella di 29 è 11. Quindi il numero è 29.
:::

::: solution exr:prime-odd-composite
9, 15, 21, 25, 27, 33, 35, 39, 45 e 49. Sono dieci in tutto.
:::

::: solution exr:prime-chairs
No. 23 è primo, quindi il suo unico rettangolo è 1 riga di 23. Con 24 sedie può fare 2 righe di 12, 3 righe di 8, oppure 4 righe di 6. Può anche ruotare questi rettangoli: 6 righe di 4, 8 righe di 3 oppure 12 righe di 2.
:::

::: solution exr:prime-ends-in-1
Per esempio $21 = 3 \times 7$, $51 = 3 \times 17$, $81 = 9 \times 9$ e $91 = 7 \times 13$.
:::

::: solution exr:prime-gap-2
3 e 5, 5 e 7, 11 e 13, 17 e 19, 29 e 31, 41 e 43.
:::

::: solution exr:prime-two-choices
Solo il lancio di 1 e 3: sia 13 sia 31 sono primi. Per ogni altro lancio, al massimo uno dei due numeri è primo. Per esempio, con 1 e 4 puoi fare 14 e 41, e solo 41 è primo.
:::

::: hint exr:prime-211
211 è 1 in più del numero in (a). Qual è il resto quando dividi 211 per 2? Per 3?
:::

::: solution exr:prime-211
(a) $2 \times 3 \times 5 \times 7 = 210$. (b) 210 è un multiplo di 2, di 3, di 5 e di 7. Il primo multiplo di 2 dopo 210 è 212, e i primi multipli di 3, 5 e 7 sono 213, 215 e 217. Quindi 211, che è 1 in più di 210, non è multiplo di nessuno di questi: ogni divisione lascia resto 1. (c) Prova poi con 11 e 13: $211 = 11 \times 19 + 2$ e $211 = 13 \times 16 + 3$. Gli altri numeri fino a 14, come 4, 6, 9 e 10, sono multipli di 2, 3 o 5, e 211 non lo è. Poi $15 \times 15 = 225$ è più di 211, quindi possiamo fermarci. Quindi 211 è primo.
:::

::: hint exr:prime-sums
Per 11, uno dei due primi deve essere pari. Quale numero primo è pari?
:::

::: solution exr:prime-sums
$4 = 2 + 2$, $6 = 3 + 3$, $8 = 3 + 5$, $10 = 5 + 5$, $12 = 5 + 7$, $14 = 7 + 7$, $16 = 5 + 11$, $18 = 7 + 11$, $20 = 7 + 13$. Per alcuni numeri c'è più di un modo, come $10 = 3 + 7$. Per 11: due numeri dispari sommati danno un numero pari, quindi uno dei due primi deve essere pari. L'unico primo pari è 2, e $11 = 2 + 9$. Ma 9 non è primo. Quindi 11 non è una somma di due primi.
:::

::: hint exr:prime-most-rectangles
Conta le coppie di divisori. I numeri con molti divisori piccoli, come 2, 3 e 4, sono buoni candidati.
:::

::: solution exr:prime-most-rectangles
36 e 48, con 5 rettangoli ciascuno. Per 36: $1 \times 36$, $2 \times 18$, $3 \times 12$, $4 \times 9$ e $6 \times 6$. Per 48: $1 \times 48$, $2 \times 24$, $3 \times 16$, $4 \times 12$ e $6 \times 8$. Numeri come 24, 30, 40 e 42 formano solo 4 rettangoli.
:::
