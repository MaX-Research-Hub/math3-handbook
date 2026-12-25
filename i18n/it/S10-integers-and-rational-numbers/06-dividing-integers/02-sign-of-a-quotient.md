---
title: Il segno di un quoziente
source: content/S10-integers-and-rational-numbers/06-dividing-integers/02-sign-of-a-quotient.md
source_hash: "a47ee9ee"
translator: agent
reviewed_by: ""
---

Quanto fa $(-18) \div (-6)$? Poniti la domanda di moltiplicazione: «quale numero, moltiplicato per $-6$, dà $-18$?». Sulla retta dei numeri, uno spostamento di $-6$ porta di 6 unità a sinistra. Quanti spostamenti così ti portano da 0 a $-18$? Tre, come nella @fig:idv-how-many. E infatti $3 \times (-6) = -18$. Quindi $(-18) \div (-6) = 3$, un numero positivo.

::: figure fig:idv-how-many {fig=s10-idv-how-many width=0.8}
Tre spostamenti di $-6$ portano da 0 a $-18$. Quindi $3 \times (-6) = -18$ e $(-18) \div (-6) = 3$.
:::

La tabella mostra i quattro quozienti di 12 e 3 con tutte le combinazioni di segni. Ogni quoziente è controllato con la moltiplicazione.

| Quoziente | Valore | Verifica |
| --- | --- | --- |
| $12 \div 3$ | $4$ | $4 \times 3 = 12$ |
| $(-12) \div 3$ | $-4$ | $(-4) \times 3 = -12$ |
| $12 \div (-3)$ | $-4$ | $(-4) \times (-3) = 12$ |
| $(-12) \div (-3)$ | $4$ | $4 \times (-3) = -12$ |

Il valore assoluto è sempre 4. Cambia solo il segno. Il teorema che segue mostra che questo vale per tutti i numeri.

::: theorem thm:idv-sign-rules (Le regole dei segni nella divisione)
Siano $a$ e $b$ due numeri, con $b$ diverso da 0. Allora
$$(-a) \div b = -(a \div b), \qquad a \div (-b) = -(a \div b), \qquad (-a) \div (-b) = a \div b.$$
:::

::: proof
Sia $c = a \div b$, quindi $c \times b = a$. Usiamo le regole dei segni del Capitolo 5.

Per la prima regola, $(-c) \times b = -(c \times b) = -a$. Quindi $-c$ per $b$ dà $-a$ e, per la @prop:idv-one-quotient, $(-a) \div b = -c$.

Per la seconda regola, $(-c) \times (-b) = c \times b = a$. Quindi $-c$ per $-b$ dà $a$ e $a \div (-b) = -c$.

Per la terza regola, $c \times (-b) = -(c \times b) = -a$. Quindi $c$ per $-b$ dà $-a$ e $(-a) \div (-b) = c$.
:::

A parole: per dividere due numeri, dividi i loro [[absolute-value-as-distance|valori assoluti]]. Il quoziente è positivo quando i due segni sono uguali, e negativo quando sono diversi. Sono le stesse regole che valgono per i prodotti. Non è un caso: un quoziente è un fattore mancante, quindi deve rispettare le regole dei prodotti.

::: example ex:idv-sign-rules (Usare le regole)
1. $(-18) \div (-6) = 18 \div 6 = 3$.
2. $(-56) \div 8 = -7$ e $56 \div (-8) = -7$.
3. $(-4.8) \div (-1.2) = 4$.
4. $9 \div (-0.5) = -18$.
5. $(-1) \div (-1) = 1$ e $a \div (-1) = -a$ per ogni numero $a$.
:::

::: example ex:idv-sign-rules-non (Un controesempio)
Leo scrive $(-18) \div (-6) = -3$. Dice: «Entrambi i numeri sono negativi, quindi la risposta è negativa». Verifica: $(-3) \times (-6) = 18$. Ma gli serve $-18$. Quindi $-3$ è sbagliato. Due numeri con lo stesso segno danno un quoziente positivo: $(-18) \div (-6) = 3$.
:::

La barra di frazione significa anche divisione. Quindi $\tfrac{-12}{3} = (-12) \div 3 = -4$ e $\tfrac{12}{-3} = 12 \div (-3) = -4$. Il Capitolo 9 usa questo fatto per scrivere le frazioni negative in tre modi.

## Un metodo per qualsiasi quoziente

::: example ex:idv-method-signs (Dividere due numeri con segno)
Calcola $(-84) \div (-12)$ e $(-84) \div 12$.

Passo 1. Stabilisci il segno. In $(-84) \div (-12)$ i segni sono uguali, quindi il quoziente è positivo. In $(-84) \div 12$ i segni sono diversi, quindi il quoziente è negativo.

Passo 2. Dividi i valori assoluti: $84 \div 12 = 7$.

Passo 3. Metti insieme il segno e il valore: $(-84) \div (-12) = 7$ e $(-84) \div 12 = -7$.

Passo 4. Verifica con la moltiplicazione: $7 \times (-12) = -84$ e $(-7) \times 12 = -84$.
:::

Quando prodotti e quozienti si combinano, vale lo stesso ragionamento. In $((-6) \times 4) \div (-3)$, prima $(-6) \times 4 = -24$, e poi $(-24) \div (-3) = 8$. Due dei numeri sono negativi, quindi il risultato è positivo.

::: pitfall pit:idv-smaller (Dividere non rimpicciolisce sempre un numero)
Per i numeri positivi, dividere per 3 dà un numero più piccolo: $12 \div 3 = 4$. Per un numero negativo non è così. $(-12) \div 3 = -4$, e $-4$ è più grande di $-12$, perché si trova a destra di $-12$ sulla retta dei numeri. Dividere per 3 avvicina un numero a 0.
:::

::: check chk:idv-sign-of-a-quotient
1. Calcola $(-42) \div (-7)$, $(-42) \div 7$ e $42 \div (-7)$.
2. Calcola $(-2.4) \div 0.6$ e $(-2.4) \div (-0.6)$.
3. Usa la dimostrazione del @thm:idv-sign-rules per spiegare perché $20 \div (-4) = -5$.
4. Calcola $((-8) \times (-3)) \div (-6)$.
:::
