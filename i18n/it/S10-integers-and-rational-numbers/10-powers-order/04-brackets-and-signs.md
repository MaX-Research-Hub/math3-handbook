---
title: Parentesi e segni
source: content/S10-integers-and-rational-numbers/10-powers-order/04-brackets-and-signs.md
source_hash: "a6de1472"
translator: agent
reviewed_by: ""
---

Trova il valore di $3^{2} + 2 \times (5 - 7)$. La parentesi viene prima: $5 - 7 = -2$. Poi la potenza: $3^{2} = 9$. Poi il prodotto: $2 \times (-2) = -4$. Infine la somma: $9 + (-4) = 5$. La @fig:pwr-tree mostra questi quattro passi come un albero. Ogni casella usa i valori delle caselle sotto, quindi si può calcolare solo dopo di loro.

::: figure fig:pwr-tree {fig=s10-pwr-tree width=0.8}
I passi di $3^{2} + 2 \times (5 - 7) = 5$. La parentesi e la potenza vengono prima, poi il prodotto, e infine la somma.
:::

Le parentesi possono stare dentro altre parentesi. In quel caso si lavora dall'interno verso l'esterno. Per esempio, $2 \times (10 - (3 + 4)) = 2 \times (10 - 7) = 6$. Alcuni libri scrivono le parentesi esterne come parentesi quadre, $2 \times [10 - (3 + 4)]$, per vedere meglio le coppie. I due tipi di parentesi hanno lo stesso significato.

## Un segno meno davanti a una parentesi

Spesso vogliamo togliere una parentesi invece di calcolare prima quello che c'è dentro. Con un segno più davanti alla parentesi è facile: $a + (b + c) = a + b + c$ per la proprietà associativa. Un segno meno davanti a una parentesi richiede più attenzione.

::: proposition prop:pwr-minus-bracket (Un segno meno davanti a una parentesi)
Per tutti i numeri $a$ e $b$,
$$-(a + b) = -a - b \quad \text{e} \quad -(a - b) = -a + b.$$
Quindi un segno meno davanti a una parentesi cambia il segno di ogni termine al suo interno.
:::

::: proof
Per il Capitolo 5, $-(a + b) = (-1) \times (a + b)$. Per la proprietà distributiva è uguale a $(-1) \times a + (-1) \times b = (-a) + (-b)$, cioè $-a - b$. Per la seconda regola, $a - b = a + (-b)$ per il Capitolo 4. Allora $-(a - b) = -a - (-b)$ per la prima regola, e $-(-b) = b$ per il Capitolo 2. Quindi $-(a - b) = -a + b$.
:::

::: example ex:pwr-brackets (Parentesi e segni)
1. $10 - (3 - 8) = 10 - (-5) = 15$. Togliendo la parentesi: $10 - 3 + 8 = 15$.
2. $7 - (2 + 6) = 7 - 2 - 6 = -1$.
3. $-(4 - 9) = -4 + 9 = 5$.
4. $4 \times [(-2) - (1 - 6)] = 4 \times [(-2) - (-5)] = 4 \times 3 = 12$.
:::

::: example ex:pwr-brackets-non (Un controesempio)
Leo scrive $10 - (3 - 8) = 10 - 3 - 8 = -1$. Ha tolto la parentesi, ma ha lasciato lo stesso segno davanti all'8. Il segno meno davanti alla parentesi cambia tutti i segni all'interno, quindi $-(3 - 8) = -3 + 8$. Il valore giusto è $10 - 3 + 8 = 15$, lo stesso di $10 - (-5)$.
:::

## La linea di frazione e la calcolatrice

Una linea di frazione è una divisione, ed è anche una parentesi. In $\tfrac{6 + 4}{7 - 2}$ calcoli prima il numeratore e il denominatore, e poi dividi: $\tfrac{10}{5} = 2$. Quindi $\tfrac{6 + 4}{7 - 2}$ significa $(6 + 4) \div (7 - 2)$. Senza le parentesi, $6 + 4 \div 7 - 2$ è un numero diverso.

Una calcolatrice che segue l'ordine delle operazioni non vede la linea di frazione. Devi digitare le parentesi che la linea nasconde. Allo stesso modo, per trovare $(-3)^{2}$ devi digitare le parentesi attorno a $-3$.

## Un metodo per qualsiasi espressione

::: example ex:pwr-method-brackets (Un'espressione con parentesi e potenze)
Trova il valore di
$$\frac{(-2)^{3} + 4 \times (1 - 3)}{-4}.$$

Passo 1. La linea di frazione è una parentesi, quindi calcola prima il numeratore. Dentro la parentesi: $1 - 3 = -2$.

Passo 2. La potenza: $(-2)^{3} = -8$. Il numeratore ora è $(-8) + 4 \times (-2)$.

Passo 3. Il prodotto: $4 \times (-2) = -8$. Il numeratore è $(-8) + (-8) = -16$.

Passo 4. Dividi per il denominatore: $(-16) \div (-4) = 4$. I segni sono uguali, quindi il quoziente è positivo. Il valore è 4.
:::

::: pitfall pit:pwr-calculator (Digita le parentesi nascoste)
Per trovare $\tfrac{12 + 18}{2 + 3}$ con una calcolatrice, i tasti $12 + 18 \div 2 + 3$ danno $12 + 9 + 3 = 24$, che è sbagliato. Digita $(12 + 18) \div (2 + 3)$ per ottenere il valore giusto, 6. Fai prima una stima: così ti accorgi se una risposta è sbagliata.
:::

::: check chk:pwr-brackets-and-signs
1. Trova $15 - (4 - 11)$ in due modi: calcolando prima la parentesi, e togliendo la parentesi.
2. Togli le parentesi: $-(a + 3)$ e $-(5 - b)$, per numeri $a$ e $b$.
3. Trova $\tfrac{3^{2} - 1}{(-2)^{2}}$.
4. Quali tasti danno $\tfrac{20}{4 + 6}$ su una calcolatrice?
:::
