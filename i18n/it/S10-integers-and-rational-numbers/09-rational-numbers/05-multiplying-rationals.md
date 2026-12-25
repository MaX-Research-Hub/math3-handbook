---
title: Moltiplicazione e divisione tra numeri razionali
source: content/S10-integers-and-rational-numbers/09-rational-numbers/05-multiplying-rationals.md
source_hash: "eb88a8f1"
translator: agent
reviewed_by: ""
---

In un'estate di siccità il livello del lago scende di $\tfrac{3}{4}$ di metro ogni settimana. Quindi la sua variazione è di $-\tfrac{3}{4}$ di metro ogni settimana. In 2 settimane il livello varia di $2 \times (-\tfrac{3}{4}) = -\tfrac{3}{2}$ metri. Qual era il livello 2 settimane fa, rispetto a oggi? Il tempo passato è negativo, quindi ci serve $(-2) \times (-\tfrac{3}{4})$. Due settimane fa l'acqua era di $\tfrac{3}{2}$ metri più alta. Quindi $(-2) \times (-\tfrac{3}{4}) = \tfrac{3}{2}$, come dicono le regole dei segni del Capitolo 5.

::: proposition prop:rq-multiply (Moltiplicazione tra numeri razionali)
Per numeri interi $a$ e $c$ e numeri naturali $b$ e $d$ diversi da 0,
$$\frac{a}{b} \times \frac{c}{d} = \frac{a \times c}{b \times d}.$$
Quindi valgono le regole dei segni: il prodotto di due numeri con lo stesso segno è positivo, e il prodotto di due numeri con segni diversi è negativo.
:::

::: proof
Per numeri naturali $a$ e $c$, questa è la regola delle frazioni dei libri precedenti. Nel Capitolo 5 le regole dei segni seguono dalle proprietà dell'aritmetica: le proprietà commutativa, associativa e distributiva, e $q + (-q) = 0$. Queste proprietà valgono per tutti i numeri razionali, quindi valgono anche le regole dei segni. Dunque $(-\tfrac{a}{b}) \times \tfrac{c}{d} = -(\tfrac{a}{b} \times \tfrac{c}{d})$ e $(-\tfrac{a}{b}) \times (-\tfrac{c}{d}) = \tfrac{a}{b} \times \tfrac{c}{d}$. Con $-\tfrac{a}{b} = \tfrac{-a}{b}$, questa è la formula con un numeratore negativo.
:::

::: example ex:rq-multiply (Prodotti)
1. $(-\tfrac{2}{3}) \times (-\tfrac{9}{4}) = \tfrac{18}{12} = \tfrac{3}{2}$. I segni sono uguali, quindi il prodotto è positivo.
2. $\tfrac{5}{6} \times (-\tfrac{3}{10}) = -\tfrac{15}{60} = -\tfrac{1}{4}$.
3. $(-1.2) \times 0.5 = -0.6$, perché $1.2 \times 0.5 = 0.6$.
4. $(-\tfrac{1}{2}) \times (-\tfrac{1}{2}) \times (-\tfrac{1}{2}) = -\tfrac{1}{8}$: tre fattori negativi danno un prodotto negativo.
:::

## Reciproci

Due numeri sono reciproci quando il loro prodotto è 1, come $\tfrac{2}{3}$ e $\tfrac{3}{2}$. Qual è il reciproco di $-2$? Ci serve un numero che, moltiplicato per $-2$, dia 1. Il prodotto deve essere positivo, quindi il numero deve essere negativo. È $-\tfrac{1}{2}$, perché $(-2) \times (-\tfrac{1}{2}) = 1$.

::: definition def:rq-reciprocal (Reciproco) {lean="none: the school word for the inverse of a rational number that is not 0; Mathlib has Rat.inv and mul_inv_cancel"}
Il reciproco di un numero razionale $p$ diverso da 0 è il numero $r$ tale che $p \times r = 1$.
:::

::: proposition prop:rq-reciprocal-sign (Il reciproco di un numero negativo)
Per numeri naturali $a$ e $b$ diversi da 0, il reciproco di $-\tfrac{a}{b}$ è $-\tfrac{b}{a}$. Un numero e il suo reciproco hanno sempre lo stesso segno.
:::

::: proof
Per la @prop:rq-multiply, $(-\tfrac{a}{b}) \times (-\tfrac{b}{a}) = \tfrac{a \times b}{b \times a} = 1$. Quindi $-\tfrac{b}{a}$ è un reciproco di $-\tfrac{a}{b}$. Se $p \times r = 1$, il prodotto è positivo, quindi $p$ e $r$ hanno lo stesso segno. Il numero 0 non ha reciproco, perché $0 \times r = 0$ per ogni $r$.
:::

La @fig:rq-reciprocal collega alcuni numeri ai loro reciproci sulla retta dei numeri. Gli archi non attraversano mai lo 0. I numeri 1 e $-1$ sono reciproci di sé stessi.

::: figure fig:rq-reciprocal {fig=s10-rq-reciprocal width=0.9}
Ogni arco collega un numero al suo reciproco: 2 e $\tfrac{1}{2}$, 3 e $\tfrac{1}{3}$, $-2$ e $-\tfrac{1}{2}$, $-3$ e $-\tfrac{1}{3}$. I punti vuoti 1 e $-1$ sono reciproci di sé stessi.
:::

::: example ex:rq-reciprocal-non (Un controesempio)
Leo dice che il reciproco di $-\tfrac{2}{3}$ è $\tfrac{3}{2}$. Controlla: $(-\tfrac{2}{3}) \times \tfrac{3}{2} = -1$, non 1. Capovolgere la frazione non cambia il segno. Il reciproco è $-\tfrac{3}{2}$.
:::

## Divisione

::: proposition prop:rq-divide (Dividere significa moltiplicare per il reciproco)
Per numeri razionali $p$ e $q$ con $q$ diverso da 0, $p \div q = p \times r$, dove $r$ è il reciproco di $q$.
:::

::: proof
Nel Capitolo 6, $p \div q$ è l'unico numero $c$ tale che $c \times q = p$. Proviamo con $c = p \times r$. Per la proprietà associativa, $(p \times r) \times q = p \times (r \times q) = p \times 1 = p$. Quindi $p \times r$ va bene, e il quoziente è unico.
:::

Quindi le regole dei segni per la divisione del Capitolo 6 valgono anche per tutti i numeri razionali. Per esempio, $(-\tfrac{3}{4}) \div (-\tfrac{1}{2}) = (-\tfrac{3}{4}) \times (-2) = \tfrac{3}{2}$.

## Un metodo per qualsiasi quoziente

::: example ex:rq-method-divide (Dividere due numeri razionali)
Calcola $(-\tfrac{5}{6}) \div \tfrac{10}{9}$.

Passo 1. Stabilisci il segno. I segni sono diversi, quindi il quoziente è negativo.

Passo 2. Trasforma la divisione in moltiplicazione per il reciproco di $\tfrac{10}{9}$, che è $\tfrac{9}{10}$.

Passo 3. Moltiplica i valori assoluti: $\tfrac{5}{6} \times \tfrac{9}{10} = \tfrac{45}{60} = \tfrac{3}{4}$.

Passo 4. Quindi $(-\tfrac{5}{6}) \div \tfrac{10}{9} = -\tfrac{3}{4}$. Verifica: $(-\tfrac{3}{4}) \times \tfrac{10}{9} = -\tfrac{30}{36} = -\tfrac{5}{6}$.
:::

::: pitfall pit:rq-reciprocal-opposite (Il reciproco non è l'opposto)
L'opposto di $-2$ è 2, perché $(-2) + 2 = 0$. Il reciproco di $-2$ è $-\tfrac{1}{2}$, perché $(-2) \times (-\tfrac{1}{2}) = 1$. L'opposto cambia il segno e mantiene il valore assoluto. Il reciproco mantiene il segno e capovolge la frazione.
:::

::: check chk:rq-multiplying-rationals
1. Calcola $(-\tfrac{4}{9}) \times \tfrac{3}{8}$ e $(-\tfrac{4}{9}) \times (-\tfrac{3}{8})$.
2. Calcola i reciproci di $-5$, $-\tfrac{3}{7}$ e $-0.25$.
3. Calcola $\tfrac{2}{3} \div (-\tfrac{4}{9})$.
4. Un sub scende in 4 tratti uguali di 1.5 metri ciascuno. Scrivi la variazione totale come prodotto e calcolala.
:::
