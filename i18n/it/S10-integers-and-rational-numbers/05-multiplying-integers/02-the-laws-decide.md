---
title: Le proprietà decidono
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/02-the-laws-decide.md
source_hash: "930abf39"
translator: agent
reviewed_by: ""
---

Che cos'è $(-4) \times 3$? Come addizione ripetuta, sarebbe «$3$ aggiunto $-4$ volte». Ma non puoi aggiungere un numero $-4$ volte. L'addizione ripetuta richiede un numero naturale di termini. Quindi, per un primo fattore negativo, ci serve un altro modo per decidere quanto vale il prodotto. Ce lo danno le proprietà dell'aritmetica.

## Manteniamo le proprietà

Nei libri precedenti, la moltiplicazione ha queste proprietà per tutti i numeri naturali, le frazioni e i numeri decimali:

- la proprietà commutativa, $a \times b = b \times a$;
- la proprietà associativa, $(a \times b) \times c = a \times (b \times c)$;
- la proprietà distributiva, $a \times (b + c) = a \times b + a \times c$;
- la regola dell'1, $1 \times a = a$.

Grazie a queste proprietà funzionano i calcoli con le parentesi, la moltiplicazione in colonna e i trucchi del calcolo a mente. Vogliamo che valgano anche per i numeri negativi. Per questo facciamo un accordo.

::: remark rem:imu-keep-laws (L'accordo)
I prodotti tra numeri negativi sono scelti in modo che le proprietà commutativa, associativa e distributiva e la regola dell'1 valgano per tutti i numeri, positivi, negativi e 0.
:::

Il resto di questo capitolo mostra che questo accordo non lascia alternative. Per ogni prodotto c'è un solo valore che rispetta le proprietà.

## Un numero negativo per un numero positivo

Per la proprietà commutativa, $(-4) \times 3 = 3 \times (-4)$. Il membro di destra è un'addizione ripetuta, e vale $-12$. Quindi $(-4) \times 3 = -12$. Allo stesso modo, $(-6) \times 7 = 7 \times (-6) = -42$.

## Zero per qualsiasi numero

La regola $0 \times a = 0$ è vera per i numeri naturali. È ancora vera quando $a$ è negativo? La proprietà distributiva dice di sì.

::: proposition prop:imu-zero (Zero per qualsiasi numero)
Per ogni numero $a$,
$$0 \times a = 0.$$
:::

::: proof
Poiché $0 + 0 = 0$, la proprietà distributiva dà $0 \times a = (0 + 0) \times a = 0 \times a + 0 \times a$. Chiamiamo $p$ il numero $0 \times a$. Allora $p = p + p$. Aggiungiamo $-p$ a entrambi i membri. A sinistra otteniamo $p + (-p) = 0$. A destra otteniamo $p + p + (-p) = p$. Quindi $0 = p$, cioè $0 \times a = 0$.
:::

## Meno uno per un numero

Moltiplicare per $-1$ trasforma un numero nel suo [[opposite-number|opposto]]. Sulla retta dei numeri, porta ogni numero alla sua immagine simmetrica rispetto a 0, come nella @fig:imu-mirror.

::: figure fig:imu-mirror {fig=s10-imu-mirror width=1}
Moltiplicare per $-1$ dà l'opposto. La freccia sopra la retta porta 3 a $(-1) \times 3 = -3$. La freccia sotto la retta porta $-2$ a $(-1) \times (-2) = 2$.
:::

::: proposition prop:imu-minus-one (Meno uno per un numero)
Per ogni numero $a$,
$$(-1) \times a = -a.$$
:::

::: proof
Guardiamo la somma $a + (-1) \times a$. Per la regola dell'1, $a = 1 \times a$. Per la proprietà distributiva, $1 \times a + (-1) \times a = (1 + (-1)) \times a$. Questo è $0 \times a$, che vale 0 per la @prop:imu-zero. Quindi $(-1) \times a$ è un numero che sommato ad $a$ dà 0. Per il Capitolo 3 c'è un solo numero così, ed è $-a$. Quindi $(-1) \times a = -a$.
:::

Per un numero positivo $a$, questo va d'accordo con quello che sappiamo: $(-1) \times 5 = 5 \times (-1) = -5$. Per un numero negativo $a$ dice qualcosa di nuovo. Per esempio, $(-1) \times (-5) = -(-5) = 5$. La prossima sezione guarda questo caso più da vicino.

::: example ex:imu-laws (Prodotti dalle proprietà)
1. $(-4) \times 3 = 3 \times (-4) = -12$, per la proprietà commutativa.
2. $(-9) \times 6 = 6 \times (-9) = -54$.
3. $0 \times (-8) = 0$, per la @prop:imu-zero.
4. $(-1) \times 7 = -7$ e $(-1) \times 0.25 = -0.25$, per la @prop:imu-minus-one.
5. $(-2.5) \times 4 = 4 \times (-2.5) = -10$.
:::

::: example ex:imu-laws-non (Un controesempio)
Leo scrive $0 \times (-8) = -8$. Pensa che un prodotto con un fattore negativo debba essere negativo. Ma zero gruppi di una cosa qualsiasi non sono niente, e la dimostrazione della @prop:imu-zero vale per ogni numero. Quindi $0 \times (-8) = 0$. Il numero 0 non è né positivo né negativo, e un prodotto con il fattore 0 è 0.
:::

## Un metodo per un primo fattore negativo

::: example ex:imu-method (Un numero negativo per un numero positivo)
Calcola $(-15) \times 6$ e verifica la risposta con la proprietà distributiva.

Passo 1. Usa la proprietà commutativa: $(-15) \times 6 = 6 \times (-15)$.

Passo 2. Usa la @prop:imu-whole-times-negative: $6 \times (-15) = -(6 \times 15) = -90$.

Passo 3. Verifica. Per la proprietà distributiva, $(-15) \times 6 + 15 \times 6 = ((-15) + 15) \times 6 = 0 \times 6 = 0$. Quindi $(-15) \times 6$ è l'opposto di $15 \times 6 = 90$. Quindi è $-90$, come nel Passo 2.
:::

::: pitfall pit:imu-repeated (L'addizione ripetuta richiede un numero naturale)
Non leggere $(-4) \times 3$ come «3 sommato $-4$ volte». L'addizione ripetuta funziona solo quando il numero di termini è un numero naturale. Se il primo fattore è negativo, cambia l'ordine con la proprietà commutativa, oppure usa le regole della sezione successiva.
:::

::: check chk:imu-the-laws-decide
1. Calcola $(-7) \times 8$ e $(-11) \times 3$.
2. Calcola $0 \times (-15)$, $(-1) \times 13$ e $(-1) \times (-13)$.
3. Nella dimostrazione della @prop:imu-zero, quale proprietà abbiamo usato, e dove?
4. Usa la proprietà distributiva per calcolare $(-3) \times 4 + (-3) \times 6$ in due modi.
:::
