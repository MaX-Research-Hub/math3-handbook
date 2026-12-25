---
title: Divisibili per 2, 5 e 10
source: content/S4-big-numbers/08-factors-and-multiples/04-fmul-divisible.md
source_hash: "447f15a0"
translator: agent
reviewed_by: ""
---

Per un numero grande, come 3475, dividere richiede tempo. Per 2, 5 e 10 c'è un modo più veloce: guarda l'ultima cifra.

## Tre modi per dire la stessa cosa

Il numero 24 è **divisibile** per 6, perché $24 \div 6 = 4$ senza resto. Quindi queste tre frasi dicono la stessa cosa:

- 24 è divisibile per 6;
- 6 è un divisore di 24;
- 24 è un multiplo di 6.

Invece 24 non è divisibile per 5, perché $24 \div 5 = 4$ resto 4.

## Guarda l'ultima cifra

La @fig:s4-fmul-hundred mostra due tabelle del cento. Nella prima sono colorati i multipli di 2. Nella seconda sono colorati i multipli di 5.

::: figure fig:s4-fmul-hundred {fig=s4-fmul-hundred width=1}
(a) I multipli di 2 formano le colonne che terminano con 0, 2, 4, 6 e 8. (b) I multipli di 5 formano le colonne che terminano con 0 e 5.
:::

I numeri colorati formano colonne intere, e tutti i numeri in una colonna hanno la stessa ultima cifra. Quindi l'ultima cifra ti dice se un numero è multiplo di 2 o di 5. L'ultima colonna è colorata in tutte e due le tabelle: i multipli di 10 terminano con 0.

::: proposition prop:fmul-last-digit (Il criterio dell'ultima cifra)
Un numero naturale è divisibile per 2 quando la sua ultima cifra è 0, 2, 4, 6 oppure 8. È divisibile per 5 quando la sua ultima cifra è 0 oppure 5. È divisibile per 10 quando la sua ultima cifra è 0.
:::

::: proof (Perché funziona)
Guarda la @fig:s4-fmul-tens. Una decina è fatta di 5 coppie, quindi ogni decina si divide in coppie senza avanzi. Una decina è anche fatta di 2 gruppi di cinque. Un numero come 47 è fatto di 4 decine e 7 unità. Le 4 decine si dividono in coppie e in gruppi di cinque, senza avanzi. Lo stesso vale per le centinaia e per le migliaia, perché anche loro sono fatte di decine. Quindi solo le unità possono lasciare qualcosa. Per 47, le 7 unità formano 3 coppie e ne avanza 1. Quindi 47 non è divisibile per 2.
:::

::: figure fig:s4-fmul-tens {fig=s4-fmul-tens width=0.75}
(a) Una decina è fatta di 5 coppie. (b) Una decina è fatta di 2 gruppi di cinque. (c) 47 è fatto di 4 decine e 7 unità: le decine formano coppie, e le 7 unità formano 3 coppie e ne avanza 1.
:::

::: example ex:fmul-big-numbers (Numeri grandi)
3475 è divisibile per 2, per 5 o per 10? E 1230?

*Risposta.* L'ultima cifra di 3475 è 5. Quindi 3475 è divisibile per 5. Non è divisibile per 2 e non è divisibile per 10. L'ultima cifra di 1230 è 0. Quindi 1230 è divisibile per 2, per 5 e per 10.
:::

## Un criterio per 3 e per 9

Per 3 e per 9 l'ultima cifra non ti dice nulla. Somma invece le cifre. Se la somma delle cifre è divisibile per 3, il numero è divisibile per 3. Se la somma è divisibile per 9, il numero è divisibile per 9. Per 147, la somma è $1 + 4 + 7 = 12$, e 12 è divisibile per 3. Quindi 147 è divisibile per 3: $147 = 3 \times 49$. Il motivo è che $10 = 9 + 1$ e $100 = 99 + 1$. Ogni decina e ogni centinaio è un multiplo di 9 più 1.

::: example ex:fmul-digit-sum (Somma le cifre)
225 è divisibile per 3? È divisibile per 9? 418 è divisibile per 3?

*Risposta.* Per 225, la somma delle cifre è $2 + 2 + 5 = 9$. La somma 9 è divisibile per 3 e per 9. Quindi 225 è divisibile per 3 e per 9: $225 = 9 \times 25$. Per 418, la somma è $4 + 1 + 8 = 13$, e 13 non è divisibile per 3. Quindi 418 non è divisibile per 3: $418 \div 3 = 139$ resto 1.
:::

::: pitfall pit:fmul-three (L'ultima cifra non funziona per 3)
Kim dice che 13 è divisibile per 3, perché finisce con 3. Ma $13 \div 3 = 4$ resto 1. E 12 finisce con 2, ma è divisibile per 3. Il criterio dell'ultima cifra funziona per 2, 5 e 10, perché 10 è multiplo di 2 e di 5. Non funziona per 3.
:::

::: check chk:fmul-divisible
1. Quali tra 135, 240 e 418 sono divisibili per 2? Per 5? Per 10?
2. Scrivi un numero di quattro cifre che sia divisibile per 5 ma non per 10.
3. 252 è divisibile per 9? Usa la somma delle cifre.
:::
