---
title: Molti fattori
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/04-many-factors.md
source_hash: "31d55f5e"
translator: agent
reviewed_by: ""
---

Qual è il segno di $(-1) \times (-1) \times (-1)$? Moltiplica da sinistra. I primi due fattori danno 1, e $1 \times (-1) = -1$. Con un quarto fattore $-1$, il prodotto è di nuovo 1. Ogni fattore $-1$ cambia il segno. Per i prodotti di molti fattori, contare i fattori negativi basta per trovare il segno.

## Contare i fattori negativi

La @fig:imu-running mostra il prodotto $(-2) \times 3 \times (-1) \times (-4)$, calcolato da sinistra a destra. Dopo ogni fattore negativo il segno del prodotto cambia. Dopo ogni fattore positivo resta lo stesso.

::: figure fig:imu-running {fig=s10-imu-running width=1}
Il prodotto $(-2) \times 3 \times (-1) \times (-4)$ da sinistra a destra. I prodotti parziali sono $-2$, $-6$, 6 e $-24$. Le caselle colorate contengono numeri negativi. I tre fattori negativi rendono il prodotto negativo.
:::

::: proposition prop:imu-count (Il segno di un prodotto)
In un prodotto di più numeri:

1. se uno dei fattori è 0, il prodotto è 0;
2. se nessun fattore è 0, il prodotto è positivo quando il numero di fattori negativi è pari, e negativo quando è dispari.
:::

::: proof
Per la proprietà associativa, possiamo moltiplicare da sinistra a destra, un fattore alla volta. Per il punto 1, a un certo passo incontriamo il fattore 0. Il prodotto in quel passo è un numero per 0, che dà 0 per la @prop:imu-zero e la proprietà commutativa. Da lì in poi ogni passo moltiplica 0 per un numero e dà 0. Per il punto 2, partiamo dal primo fattore. Per il @thm:imu-sign-rules, moltiplicare per un fattore positivo mantiene il segno, e moltiplicare per un fattore negativo lo cambia. Il segno è positivo prima di qualsiasi fattore, e cambia una volta per ogni fattore negativo. Dopo un numero pari di cambi è positivo, e dopo un numero dispari è negativo.
:::

::: example ex:imu-many (Prodotti di molti fattori)
1. $(-1) \times (-1) \times (-1) = -1$: tre fattori negativi, un numero dispari.
2. $(-2) \times (-2) \times (-2) \times (-2) = 16$: quattro fattori negativi, un numero pari.
3. $(-5) \times 4 \times (-3) \times 0 \times (-7) = 0$: un fattore è 0.
4. $(-0.5) \times (-4) \times (-3) = -6$.
5. $(-1) \times 2 \times (-3) \times 4 \times (-5) = -120$.
:::

::: example ex:imu-many-non (Un controesempio)
Leo dice: «$(-2) \times (-3) \times 5$ contiene numeri negativi, quindi il prodotto è negativo». Ma ci sono due fattori negativi, un numero pari. I loro segni si annullano, come in $(-2) \times (-3) = 6$. Quindi il prodotto è $6 \times 5 = 30$, un numero positivo.
:::

## Un metodo per molti fattori

Le proprietà associativa e commutativa ti permettono di moltiplicare i fattori in qualsiasi ordine. Scegli un ordine che renda facili i calcoli.

::: example ex:imu-method-many (Un prodotto di quattro fattori)
Calcola $(-25) \times (-7) \times 4 \times (-2)$.

Passo 1. Cerca un fattore 0. Non c'è.

Passo 2. Conta i fattori negativi: $-25$, $-7$ e $-2$. Sono 3, un numero dispari, quindi il prodotto è negativo.

Passo 3. Moltiplica i valori assoluti, in un ordine comodo: $25 \times 4 = 100$ e $7 \times 2 = 14$, quindi il valore è $100 \times 14 = 1{,}400$.

Passo 4. Metti insieme il segno e il valore. Il prodotto è $-1{,}400$.
:::

::: pitfall pit:imu-count-factors (Conta i fattori, non i segni meno)
Conta solo i fattori negativi di un prodotto. Un segno meno di una sottrazione non è un fattore. In $(-2) \times 3 - 4$, c'è un fattore negativo e una sottrazione: il valore è $-6 - 4 = -10$. Inoltre, un fattore come $-(-3)$ è il numero positivo 3.
:::

::: check chk:imu-many-factors
1. Trova il segno, e poi il valore: $(-2) \times (-3) \times (-4)$ e $(-1) \times (-1) \times (-1) \times (-1) \times (-1) \times (-1)$.
2. Calcola $(-4) \times 5 \times (-25)$ in un ordine comodo.
3. Calcola $(-8) \times 13 \times 0 \times (-6)$.
4. Un prodotto di 7 numeri, nessuno dei quali 0, è positivo. Quanti fattori possono essere negativi?
:::
