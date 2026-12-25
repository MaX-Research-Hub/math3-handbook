---
title: Per un numero negativo
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/01-times-a-negative.md
source_hash: "2f0e6401"
translator: agent
reviewed_by: ""
---

Mai deve 4 a ciascuno di 3 amici. Quanto deve in tutto? Deve $4 + 4 + 4 = 12$. Come numero con segno, ogni debito è $-4$, e il suo saldo è $(-4) + (-4) + (-4) = -12$. Tre debiti di 4 fanno un debito di 12. Nei libri precedenti, $3 \times 4$ significava $4 + 4 + 4$. Quindi ha senso scrivere $3 \times (-4) = -12$.

## Addizione ripetuta

Per i numeri naturali, la moltiplicazione è un'addizione ripetuta: $3 \times 4$ è la somma di 3 numeri ciascuno uguale a 4. Lo stesso significato vale quando il numero da aggiungere è negativo.

::: definition def:imu-repeated (Un numero naturale per un numero) {lean="none: the school meaning of n x b as repeated addition; Mathlib has nsmul_eq_mul"}
Per un numero naturale $n$ e un numero qualsiasi $b$, il prodotto $n \times b$ è la somma di $n$ numeri, ciascuno uguale a $b$. Per $n = 0$, il prodotto è 0.
:::

Quindi $3 \times (-4) = (-4) + (-4) + (-4)$. Sulla retta dei numeri sono tre spostamenti di 4 unità verso sinistra, a partire da 0. Arrivano a $-12$, come nella @fig:imu-jumps.

::: figure fig:imu-jumps {fig=s10-imu-jumps width=1}
$3 \times (-4)$ come tre spostamenti di $-4$ a partire da 0. Gli spostamenti arrivano a $-12$.
:::

Con i gettoni, $-4$ è un gruppo di 4 gettoni negativi. Tre gruppi così formano 12 gettoni negativi, come nella @fig:imu-counters. Non ci sono gettoni positivi, quindi non ci sono [[zero-pair|coppie che si annullano]], e il valore è $-12$.

::: figure fig:imu-counters {fig=s10-imu-counters width=0.85}
$3 \times (-4)$ con i gettoni. Tre gruppi di 4 gettoni negativi formano 12 gettoni negativi, quindi $3 \times (-4) = -12$.
:::

::: proposition prop:imu-whole-times-negative (Un numero naturale per un numero negativo)
Per un numero naturale $n$ e un numero positivo $b$,
$$n \times (-b) = -(n \times b).$$
:::

::: proof
Per la definizione, $n \times (-b)$ è la somma di $n$ numeri, ciascuno uguale a $-b$. Questi numeri sono tutti negativi. Per il Capitolo 3, per sommare numeri con lo stesso segno si sommano i loro valori assoluti e si mantiene il segno. I valori assoluti sono $n$ numeri ciascuno uguale a $b$, e la loro somma è $n \times b$. Il segno è negativo, quindi la somma è $-(n \times b)$. Per $n = 0$, entrambi i membri sono 0.
:::

::: example ex:imu-repeated (Numeri naturali per numeri negativi)
1. $3 \times (-4) = (-4) + (-4) + (-4) = -12$.
2. $5 \times (-2) = -10$.
3. $4 \times (-2.5) = -10$.
4. $2 \times (-\tfrac{3}{4}) = -\tfrac{6}{4} = -\tfrac{3}{2}$.
5. $1 \times (-7) = -7$ e $0 \times (-7) = 0$.
:::

::: example ex:imu-repeated-non (Un controesempio)
Leo scrive $3 \times (-4) = -1$. Ha usato la regola per sommare due numeri con segni diversi, e ha trovato $3 + (-4)$. Ma $3 \times (-4)$ non è una somma di 3 e $-4$. È la somma di tre numeri, ciascuno uguale a $-4$. Quindi $3 \times (-4) = -12$.
:::

## Variazioni costanti

Molte variazioni avvengono a ritmo costante. Un sub scende di 6 m ogni minuto. La variazione al minuto è $-6$ m. Dopo 5 minuti la variazione è $5 \times (-6)$.

::: example ex:imu-diver (Un sub che scende)
Un sub si trova a $-2$ m. Scende di 6 m ogni minuto per 5 minuti. Dove si trova alla fine?

Passo 1. Scrivi la variazione al minuto come numero con segno. Verso il basso è negativa, quindi è $-6$ m.

Passo 2. La variazione in 5 minuti è la somma di 5 variazioni di $-6$: $5 \times (-6) = -30$ m.

Passo 3. Aggiungi la variazione al valore iniziale: $-2 + (-30) = -32$.

Passo 4. Si trova a $-32$ m, 32 m sotto la superficie.
:::

::: pitfall pit:imu-not-adding (Un prodotto non è una somma)
Le regole di addizione del Capitolo 3 non danno i prodotti. In $3 + (-4)$, i due numeri si annullano in parte, e la somma è $-1$. In $3 \times (-4)$, si sommano tre numeri uguali a $-4$, e niente si annulla, quindi il prodotto è $-12$. Chiediti prima: è una somma o un prodotto?
:::

::: check chk:imu-times-a-negative
1. Scrivi $4 \times (-3)$ come una somma e calcola il risultato. Rappresentalo su una retta dei numeri.
2. Calcola $6 \times (-5)$, $2 \times (-1.5)$ e $3 \times (-\tfrac{2}{5})$.
3. La temperatura scende di 2 gradi ogni ora per 7 ore. Calcola la variazione della temperatura.
4. Calcola $5 + (-3)$ e $5 \times (-3)$.
:::
