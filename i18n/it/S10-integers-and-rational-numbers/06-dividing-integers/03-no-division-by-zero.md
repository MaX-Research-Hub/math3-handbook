---
title: Non si divide per zero
source: content/S10-integers-and-rational-numbers/06-dividing-integers/03-no-division-by-zero.md
source_hash: "b1ccfbda"
translator: agent
reviewed_by: ""
---

Digita $5 \div 0$ su una calcolatrice. La calcolatrice mostra un errore, o la lettera E. La maggior parte delle persone impara a scuola che «non si può dividere per 0». Ma perché no? La definizione di quoziente dà la risposta. Per trovare $5 \div 0$, chiediti «quale numero per 0 dà 5?». Per il Capitolo 5, ogni numero per 0 è 0. Quindi nessun numero per 0 dà 5, come mostra la @fig:idv-zero.

::: figure fig:idv-zero {fig=s10-idv-zero width=0.8}
Moltiplicare per 0 manda ogni numero a 0. Nessuna freccia arriva a 5, quindi nessun numero $c$ soddisfa $c \times 0 = 5$.
:::

::: proposition prop:idv-no-zero (Nessun quoziente per zero)
Sia $a$ un numero diverso da 0. Allora nessun numero $c$ ha $c \times 0 = a$. Quindi $a \div 0$ non ha valore.
:::

::: proof
Per ogni numero $c$, $c \times 0 = 0$, per il Capitolo 5. Poiché $a$ non è 0, $c \times 0$ non è mai uguale ad $a$. Quindi nessun numero soddisfa la definizione di $a \div 0$.
:::

E $0 \div 0$? Chiediti «quale numero per 0 dà 0?». Ora il problema è opposto. Ogni numero va bene: $3 \times 0 = 0$, $(-7) \times 0 = 0$ e $1 \times 0 = 0$. Un quoziente deve essere un solo numero, ma qui nessun numero va meglio degli altri. Quindi anche $0 \div 0$ non ha valore.

::: proposition prop:idv-zero-over-zero (Ogni numero per 0 dà 0)
Per ogni numero $c$, $c \times 0 = 0$. Quindi la domanda «quale numero per 0 dà 0?» non ha una sola risposta, e $0 \div 0$ non ha valore.
:::

::: proof
La prima frase è la regola $c \times 0 = 0$ del Capitolo 5. Quindi i numeri 1 e 2 vanno bene tutti e due, e sono diversi tra loro. Un quoziente è l'unico numero che soddisfa la definizione, quindi qui non esiste un quoziente.
:::

Quindi non dividiamo mai per 0. Per questo la definizione di $a \div b$ dice «con $b$ diverso da 0». Invece dividere 0 per un altro numero va bene: $0 \div (-6) = 0$, perché $0 \times (-6) = 0$.

::: example ex:idv-zero (Quozienti con 0)
1. $0 \div 8 = 0$ e $0 \div (-8) = 0$.
2. $(-8) \div 0$ non ha valore.
3. $0 \div 0$ non ha valore.
4. $(-8) \div (4 + (-4))$ non ha valore, perché $4 + (-4) = 0$.
:::

::: example ex:idv-zero-non (Un controesempio)
Mia scrive $5 \div 0 = 0$. Controlla: $0 \times 0 = 0$, non 5. Quindi 0 non è il quoziente. Ben scrive $5 \div 0 = 5$. Controlla: $5 \times 0 = 0$, non 5. Nessun numero supera il controllo, quindi $5 \div 0$ non ha valore.
:::

## Dividere per numeri vicini a 0

Perché non scegliere un numero enorme come valore di $1 \div 0$? Guarda che cosa succede quando il divisore si avvicina a 0. La tabella mostra 1 diviso per numeri piccoli positivi e piccoli negativi.

| Divisore | $0.1$ | $0.01$ | $0.001$ | $-0.001$ | $-0.01$ | $-0.1$ |
| --- | --- | --- | --- | --- | --- | --- |
| $1 \div$ divisore | $10$ | $100$ | $1{,}000$ | $-1{,}000$ | $-100$ | $-10$ |

Quando il divisore sta a destra di 0, i quozienti crescono senza limite. Quando sta a sinistra, sono negativi e la loro grandezza cresce senza limite. Nessun numero può essere il valore di $1 \div 0$. Nemmeno l'idea «un numero enorme» funziona, perché il segno cambia da una parte all'altra.

::: example ex:idv-method-zero (Il quoziente ha un valore?)
Decidi se $(-6) \div (2 - 2)$ e $(2 - 2) \div (-6)$ hanno un valore.

Passo 1. Calcola prima i numeri nelle parentesi: $2 - 2 = 0$.

Passo 2. Guarda il divisore di ogni quoziente. In $(-6) \div (2 - 2)$ il divisore è 0. In $(2 - 2) \div (-6)$ il divisore è $-6$.

Passo 3. Un divisore uguale a 0 non dà un valore. Quindi $(-6) \div (2 - 2)$ non ha valore.

Passo 4. L'altro quoziente è $0 \div (-6) = 0$. Verifica: $0 \times (-6) = 0$.
:::

::: pitfall pit:idv-hidden-zero (Un divisore può essere 0 travestito)
Il divisore $5 + (-5)$, oppure $3 - 3$, oppure $(-2) \times 0$, è 0. Prima di dividere per un'espressione, calcolane il valore. Se è 0, il quoziente non ha valore.
:::

::: check chk:idv-no-division-by-zero
1. Quali di questi hanno un valore: $0 \div (-3)$, $(-3) \div 0$, $0 \div 0$?
2. Spiega con una moltiplicazione perché $(-4) \div 0$ non ha valore.
3. Calcola $1 \div (-0.001)$ e $1 \div 0.001$.
4. $10 \div (7 + (-7))$ ha un valore? Spiega.
:::
