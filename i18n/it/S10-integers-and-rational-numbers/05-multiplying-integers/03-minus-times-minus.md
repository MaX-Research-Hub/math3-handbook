---
title: Meno per meno
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/03-minus-times-minus.md
source_hash: "34a4f6b7"
translator: agent
reviewed_by: ""
---

Ora la domanda principale: quanto vale $(-3) \times (-4)$? L'addizione ripetuta non può rispondere, e la proprietà commutativa non aiuta, perché entrambi i fattori sono negativi. Prima guardiamo uno schema. Nella tabella, il secondo fattore diminuisce di 1 a ogni riga, e il prodotto aumenta di 3.

| Prodotto | Valore |
| --- | --- |
| $(-3) \times 3$ | $-9$ |
| $(-3) \times 2$ | $-6$ |
| $(-3) \times 1$ | $-3$ |
| $(-3) \times 0$ | $0$ |
| $(-3) \times (-1)$ | $?$ |
| $(-3) \times (-2)$ | $?$ |

Se lo schema continua, i valori successivi sono 3 e 6. Il serbatoio della pagina iniziale dà una risposta dello stesso tipo: $(-3) \times (-4) = 12$. Ma uno schema non è una dimostrazione. Perché lo schema deve continuare? La dimostrazione viene dalla proprietà distributiva.

## La dimostrazione

::: theorem thm:imu-minus-one-squared (Meno uno per meno uno)
$$(-1) \times (-1) = 1.$$
:::

::: proof
Per la @prop:imu-zero e la proprietà commutativa, $(-1) \times 0 = 0$. Scriviamo 0 come $1 + (-1)$. Allora
$$0 = (-1) \times (1 + (-1)) = (-1) \times 1 + (-1) \times (-1),$$
per la proprietà distributiva. Per la regola dell'1, $(-1) \times 1 = -1$. Quindi $0 = -1 + (-1) \times (-1)$. Questo dice che $(-1) \times (-1)$ è il numero che sommato a $-1$ dà 0. C'è un solo numero così, l'opposto di $-1$, che è 1. Quindi $(-1) \times (-1) = 1$.
:::

La dimostrazione usa solo le proprietà e le regole del Capitolo 3. Quindi se le proprietà devono valere anche per i numeri negativi, non c'è alternativa: $(-1) \times (-1)$ deve essere 1. Da qui seguono tutti i prodotti tra numeri con segno.

::: theorem thm:imu-sign-rules (Le regole dei segni)
Per tutti i numeri $a$ e $b$,
$$(-a) \times b = -(a \times b), \qquad a \times (-b) = -(a \times b), \qquad (-a) \times (-b) = a \times b.$$
:::

::: proof
Per la @prop:imu-minus-one, $-a = (-1) \times a$ e $-b = (-1) \times b$. Per la prima regola, $(-a) \times b = ((-1) \times a) \times b = (-1) \times (a \times b)$ per la proprietà associativa, e questo è $-(a \times b)$ per la @prop:imu-minus-one. La seconda regola segue dalla prima per la proprietà commutativa. Per la terza regola, le proprietà commutativa e associativa ci permettono di raggruppare i due fattori $-1$:
$$(-a) \times (-b) = ((-1) \times a) \times ((-1) \times b) = ((-1) \times (-1)) \times (a \times b) = 1 \times (a \times b) = a \times b.$$
Gli ultimi passi usano il @thm:imu-minus-one-squared e la regola dell'1.
:::

A parole: per moltiplicare due numeri, moltiplica i loro [[absolute-value-as-distance|valori assoluti]]. Il prodotto è positivo quando i due segni sono uguali, e negativo quando sono diversi. La @fig:imu-grid mostra i prodotti dei numeri da $-3$ a 3. I prodotti negativi riempiono due angoli, quelli in cui i fattori hanno segni diversi.

::: figure fig:imu-grid {fig=s10-imu-grid width=0.65}
I prodotti $a \times b$ con $a$ e $b$ da $-3$ a 3. Le caselle colorate contengono i prodotti negativi. Sono nei due angoli in cui un fattore è negativo e l'altro è positivo.
:::

::: example ex:imu-sign-rules (Usare le regole)
1. $(-2) \times (-5) = 2 \times 5 = 10$.
2. $(-4) \times (-6) = 24$.
3. $(-4) \times 3 = -12$ e $4 \times (-3) = -12$.
4. $(-1.5) \times (-4) = 6$.
5. $(-\tfrac{2}{3}) \times \tfrac{3}{4} = -\tfrac{6}{12} = -\tfrac{1}{2}$.
:::

::: example ex:imu-sign-rules-non (Un controesempio)
Leo scrive $(-2) \times (-5) = -10$. Dice: «Segni uguali, tieni il segno.» Ma quella è la regola per l'addizione: $-2 + (-5) = -7$. Per la moltiplicazione, due fattori con lo stesso segno danno un prodotto positivo. Quindi $(-2) \times (-5) = 10$.
:::

## Un metodo per qualsiasi prodotto di due numeri

::: example ex:imu-method-two (Moltiplicare due numeri con segno)
Calcola $(-12) \times (-15)$ e $(-12) \times 15$.

Passo 1. Stabilisci il segno. In $(-12) \times (-15)$ i segni sono uguali, quindi il prodotto è positivo. In $(-12) \times 15$ i segni sono diversi, quindi il prodotto è negativo.

Passo 2. Moltiplica i valori assoluti: $12 \times 15 = 180$.

Passo 3. Metti insieme il segno e il valore: $(-12) \times (-15) = 180$ e $(-12) \times 15 = -180$.

Passo 4. Controlla con la proprietà distributiva: $(-12) \times (-15) + (-12) \times 15 = (-12) \times 0 = 0$. I due prodotti sono opposti, come deve essere.
:::

::: pitfall pit:imu-addition-rule (Le regole dell'addizione non sono regole della moltiplicazione)
Nell'addizione $-2 + (-5)$ si tiene il segno, e la somma è $-7$. Nella moltiplicazione, $(-2) \times (-5)$ è positivo ed è 10. Prima di usare una regola, di' ad alta voce a quale operazione serve.
:::

::: check chk:imu-minus-times-minus
1. Calcola $(-6) \times (-7)$, $(-6) \times 7$ e $6 \times (-7)$.
2. Calcola $(-0.5) \times (-12)$ e $(-\tfrac{1}{2}) \times (-\tfrac{2}{5})$.
3. Completa la tabella all'inizio di questa sezione e controllala con le regole.
4. Nella dimostrazione del @thm:imu-minus-one-squared, perché possiamo scrivere 0 come $1 + (-1)$?
:::
