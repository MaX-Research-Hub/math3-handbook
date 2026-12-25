---
title: Divisibilità
source: content/F1-proofs/08-integers/02-divisibility.md
source_hash: "379b60a0"
translator: agent
reviewed_by: ""
---

Un panettiere mette 12 panini in sacchetti, lo stesso numero in ogni sacchetto, senza che resti nessun panino. Può usare sacchetti da 1, 2, 3, 4, 6 o 12 panini, ma non da 5, poiché due sacchetti da 5 lasciano fuori 2 panini e tre sacchetti ne richiedono 15. I numeri che funzionano sono i numeri $d$ tali che $12 = d \cdot k$ per un numero intero $k$ di sacchetti. Questa sezione rende precisa questa idea per tutti gli interi, inclusi quelli negativi, e dimostra le regole che useremo nel resto del capitolo.

## Divisori e multipli

::: definition def:divides (Divisibilità)
Siano $a$ e $b$ interi. Diciamo che $a$ **divide** $b$, e scriviamo $a \mid b$, se esiste un intero $k$ tale che $b = ak$. Allora $a$ è un **divisore** di $b$, e $b$ è un **multiplo** di $a$. Se $a$ non divide $b$, scriviamo $a \nmid b$.
:::

Per dimostrare che $a \mid b$, trova l'intero $k$. Per dimostrare che $a \nmid b$, dimostra che nessun intero $k$ funziona. Alcuni esempi:

- $3 \mid 12$, poiché $12 = 3 \cdot 4$. Inoltre $-3 \mid 12$, poiché $12 = (-3)(-4)$, e $3 \mid -12$.
- $5 \nmid 12$. Se $12 = 5k$, allora $k$ è compreso tra 2 e 3, poiché $5 \cdot 2 < 12 < 5 \cdot 3$, e nessun intero è compreso tra 2 e 3 (@ex:int-between).
- $a \mid 0$ per ogni intero $a$, poiché $0 = a \cdot 0$. Quindi ogni intero, 0 incluso, divide 0.
- $0 \mid b$ solo per $b = 0$, poiché $0 \cdot k = 0$ per ogni $k$.
- $1 \mid b$ e $-1 \mid b$ per ogni $b$, poiché $b = 1 \cdot b = (-1)(-b)$.
- $a \mid b$ se e solo se $-a \mid b$, se e solo se $a \mid -b$. Quindi i segni non contano per la divisibilità, e spesso possiamo supporre $a, b \geq 0$.

Gli interi pari del Capitolo 3 (@def:even) sono i multipli di 2. I divisori di 12 sono $\pm 1, \pm 2, \pm 3, \pm 4, \pm 6$ e $\pm 12$, dodici in tutto, e quelli positivi sono le taglie dei sacchetti del panettiere.

::: pitfall pit:div-bar-not-slash
Il simbolo $a \mid b$ è un enunciato, che è vero o falso. La frazione $a / b$ è un numero. Quindi $3 \mid 12$ è vero, $12 \mid 3$ è falso, e $12 / 3 = 4$. Non scrivere «$3 \mid 12 = 4$», che mescola le due cose, e nota l'ordine: in $a \mid b$ il divisore viene prima, mentre in $b / a$ viene dopo. Nota anche che «$a \mid b$» ha senso per $a = 0$, mentre «$b / 0$» non lo ha.
:::

## Le regole della divisibilità

Dimostriamo le regole a partire dalla definizione. Ogni dimostrazione segue uno schema: si scrive ogni ipotesi $a \mid b$ come un'equazione $b = ak$ con un nome per $k$, si calcola e si trova l'intero richiesto dalla tesi.

::: proposition prop:divides-rules (Regole della divisibilità)
Per tutti gli interi $a$, $b$, $c$, $x$ e $y$:

1. $a \mid a$;
2. se $a \mid b$ e $b \mid c$, allora $a \mid c$;
3. se $a \mid b$ e $a \mid c$, allora $a \mid bx + cy$;
4. se $a \mid b$ e $b \neq 0$, allora $\lvert a \rvert \leq \lvert b \rvert$;
5. se $a \mid b$ e $b \mid a$, allora $a = b$ oppure $a = -b$.
:::

::: proof
1. $a = a \cdot 1$.
2. Siano $b = ak$ e $c = bl$ con $k$ e $l$ interi. Allora $c = (ak)l = a(kl)$ e $kl$ è un intero.
3. Siano $b = ak$ e $c = al$. Allora $bx + cy = akx + aly = a(kx + ly)$ e $kx + ly$ è un intero.
4. Sia $b = ak$. Poiché $b \neq 0$, sia $a \neq 0$ sia $k \neq 0$, quindi $\lvert a \rvert > 0$ e $\lvert k \rvert \geq 1$. Moltiplichiamo $1 \leq \lvert k \rvert$ per $\lvert a \rvert$ (@prop:int-order-rules, punto 3): $\lvert a \rvert \leq \lvert a \rvert \lvert k \rvert = \lvert b \rvert$.
5. Se $b = 0$, allora $a = bl = 0$ per un certo $l$, quindi $a = b$. Se $b \neq 0$, allora anche $a \neq 0$, poiché $0$ divide solo $0$. Per il punto 4, $\lvert a \rvert \leq \lvert b \rvert$ e $\lvert b \rvert \leq \lvert a \rvert$. Quindi $\lvert a \rvert = \lvert b \rvert$ e $a = \pm b$.
:::

::: lean prop:divides-rules
:::

Il punto 3 è la regola che usiamo più spesso. Un'espressione $bx + cy$ con $x$ e $y$ interi è una combinazione intera di $b$ e $c$, e la regola dice: un divisore comune di $b$ e $c$ divide ogni loro combinazione intera. Due casi particolari sono $a \mid b + c$ e $a \mid b - c$. Il punto 4 dice che un intero non nullo ha solo un numero finito di divisori, tutti compresi tra $-\lvert b \rvert$ e $\lvert b \rvert$. Sugli interi positivi, i punti 1, 2 e 5 dicono che la divisibilità è riflessiva, transitiva e antisimmetrica: è l'ordine parziale dell'@ex:rel-divides-order.

::: example ex:div-consecutive (Interi consecutivi)
Sia $n$ un intero, e sia $d$ un intero positivo tale che $d \mid n$ e $d \mid n + 1$. Per il punto 3 con $x = -1$ e $y = 1$, $d$ divide $(n + 1) - n = 1$. Per il punto 4, $d \leq 1$, quindi $d = 1$. Due interi consecutivi hanno 1 come unico divisore comune positivo.
:::

::: example ex:div-combination (Una combinazione intera)
Supponiamo che $7 \mid 2n + 3$. Allora 7 divide $5n + 4$? Cerca una combinazione che elimini $n$: $5(2n + 3) - 2(5n + 4) = 15 - 8 = 7$. Quindi $2(5n + 4) = 5(2n + 3) - 7$, e per il punto 3 il numero 7 divide il membro di destra. Quindi $7 \mid 2(5n + 4)$. Per concludere che $7 \mid 5n + 4$, dovremmo eliminare il fattore 2. Quel passo richiede un fatto su 7 e 2 che dimostriamo nella @sec:bezout (@lem:div-coprime-divides). Per ora, verifica un caso: $n = 2$ dà $2n + 3 = 7$ e $5n + 4 = 14$.
:::

::: example ex:div-not-rule (Una regola che non vale)
È vero che se $a \mid bc$, allora $a \mid b$ oppure $a \mid c$? No: $6 \mid 4 \cdot 9 = 36$, ma $6 \nmid 4$ e $6 \nmid 9$. Il Capitolo 9 dimostra che la regola è vera quando $a$ è un numero primo. Un singolo controesempio basta per mostrare che una regola è falsa.
:::

::: check chk:div-divides
1. È vero che $-4 \mid 20$? È vero che $20 \mid -4$? È vero che $0 \mid 0$? Dai un motivo per ogni risposta.
2. Elenca i divisori positivi di 18 e di 30, e i divisori positivi che hanno in comune.
3. Dimostra che se $a \mid b$, allora $a^2 \mid b^2$.
4. Trova interi $a$, $b$ e $c$ tali che $a \mid b + c$, ma $a \nmid b$ e $a \nmid c$.
:::
