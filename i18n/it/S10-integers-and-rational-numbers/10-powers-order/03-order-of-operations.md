---
title: L'ordine delle operazioni
source: content/S10-integers-and-rational-numbers/10-powers-order/03-order-of-operations.md
source_hash: "d10afa08"
translator: agent
reviewed_by: ""
---

Torniamo alla domanda iniziale: $2 + 3 \times 4$ è uguale a 20 o a 14? Pensa a un negozio. Compri 2 penne da 1 euro e 3 scatole da 4 euro. Il totale è $2 + 3 \times 4$, e ogni negoziante trova 14: le 3 scatole costano in tutto 12 euro, e le penne ne aggiungono 2. Un prodotto è un'unica quantità, quindi lo calcoliamo prima di aggiungere. In matematica ci siamo messi d'accordo su questa regola, e su poche altre.

::: definition def:pwr-order (L'ordine delle operazioni) {lean="none: a convention of school notation for reading expressions; in Lean the parser fixes the precedence of + and * and ^, and Mathlib gives each expression a tree"}
Per trovare il valore di un'espressione, procedi in questo ordine:

1. Prima calcola quello che sta dentro le parentesi.
2. Poi calcola le potenze.
3. Poi moltiplica e dividi, da sinistra a destra.
4. Infine, addiziona e sottrai, da sinistra a destra.
:::

La @fig:pwr-levels mostra i quattro passi. L'ordine è una convenzione, un accordo tra tutti quelli che scrivono di matematica. Grazie a questo accordo ogni espressione ha un solo valore, e chi legge ottiene lo stesso numero di chi scrive. Le parentesi vengono per prime, così chi scrive può sempre indicare un ordine diverso: $(2 + 3) \times 4 = 20$.

::: figure fig:pwr-levels {fig=s10-pwr-levels width=0.75}
L'ordine delle operazioni, dall'alto in basso. Nei passi 3 e 4, procedi da sinistra a destra.
:::

::: example ex:pwr-order (Usare l'ordine)
1. $2 + 3 \times 4 = 2 + 12 = 14$.
2. $20 - 4 \times 3 + 2 = 20 - 12 + 2 = 8 + 2 = 10$.
3. $2 \times 3^{2} = 2 \times 9 = 18$. La potenza viene per prima, quindi non è $6^{2} = 36$.
4. $12 \div 3 \times 2 = 4 \times 2 = 8$. Moltiplica e dividi da sinistra a destra.
5. $(-4) + 6 \div (-2) = (-4) + (-3) = -7$.
:::

::: example ex:pwr-order-non (Un controesempio)
Leo scrive $12 \div 3 \times 2 = 12 \div 6 = 2$. Ha moltiplicato per prima cosa, perché «la moltiplicazione viene prima della divisione». Ma moltiplicazione e divisione stanno nello stesso passo, e si eseguono da sinistra a destra. Quindi $12 \div 3 = 4$ viene per primo, e poi $4 \times 2 = 8$. Allo stesso modo, $10 - 4 + 3 = 9$, non $10 - 7 = 3$.
:::

## Un segno meno davanti a una potenza

Quanto vale $-3^{2}$? Un segno meno davanti a un numero ne indica l'opposto, e l'opposto di un numero è il numero moltiplicato per $-1$, come abbiamo visto nel Capitolo 5. Quindi il segno meno è una moltiplicazione nascosta, e la potenza viene prima.

::: proposition prop:pwr-minus-power (Un segno meno davanti a una potenza)
Per ogni numero $a$ e ogni numero naturale $n \ge 1$, $-a^{n} = (-1) \times a^{n}$, cioè l'opposto di $a^{n}$. In particolare, $-a^{2}$ non è mai positivo, mentre $(-a)^{2} = a^{2}$.
:::

::: proof
Per il Capitolo 5, $-b = (-1) \times b$ per ogni numero $b$. In $-a^{n}$ le operazioni sono una potenza e una moltiplicazione per $-1$. La potenza viene per prima, quindi $-a^{n} = (-1) \times a^{n}$. Il quadrato $a^{2}$ non è mai negativo, quindi il suo opposto $-a^{2}$ non è mai positivo. In $(-a)^{2}$ le parentesi vengono per prime, e $(-a) \times (-a) = a \times a = a^{2}$.
:::

Quindi $-3^{2} = -9$, ma $(-3)^{2} = 9$. Sono le parentesi a decidere se la base è $3$ o $-3$.

## Un metodo per un'espressione lunga

::: example ex:pwr-method-order (Procedere in ordine)
Calcola $5 + 2 \times (-3)^{2} - 8 \div 4$.

Passo 1. Parentesi: la parentesi contiene solo $-3$, quindi non c'è nulla da calcolare al suo interno.

Passo 2. Potenze: $(-3)^{2} = 9$. L'espressione ora è $5 + 2 \times 9 - 8 \div 4$.

Passo 3. Moltiplica e dividi, da sinistra a destra: $2 \times 9 = 18$ e $8 \div 4 = 2$. L'espressione ora è $5 + 18 - 2$.

Passo 4. Addiziona e sottrai, da sinistra a destra: $5 + 18 = 23$ e $23 - 2 = 21$. Quindi il valore è 21.
:::

::: pitfall pit:pwr-minus-square (Meno tre al quadrato)
$-3^{2} = -9$, perché il quadrato si calcola prima del segno meno. Per elevare $-3$ al quadrato, scrivi le parentesi: $(-3)^{2} = 9$. Non tutti leggono $-3^{2}$ allo stesso modo, e nemmeno tutte le calcolatrici, quindi scrivi le parentesi quando intendi $(-3)^{2}$.
:::

::: check chk:pwr-order-of-operations
1. Calcola $18 - 6 \times 2$ e $(18 - 6) \times 2$.
2. Calcola $3 \times 2^{3}$ e $(3 \times 2)^{3}$.
3. Calcola $-4^{2}$, $(-4)^{2}$ e $-(-4)^{2}$.
4. Calcola $24 \div 4 \div 2$ e $24 \div (4 \div 2)$.
:::
