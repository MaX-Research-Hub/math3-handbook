---
title: Somma per differenza
source: content/S15-polynomials-and-quadratic-equations/04-special-products/02-sp-difference-squares.md
source_hash: "cec9ed6a"
translator: agent
reviewed_by: ""
---

Moltiplica $x + 3$ per $x - 3$ con una griglia: $x^2 - 3x + 3x - 9 = x^2 - 9$. I due termini centrali si annullano e restano solo due quadrati. Questo succede ogni volta che moltiplichiamo una somma per la differenza degli stessi numeri.

::: theorem thm:sp-difference-squares (Differenza di due quadrati)
Per tutti i numeri $a$ e $b$,
$$ (a + b)(a - b) = a^2 - b^2. $$
:::

Il membro di destra è la **differenza di due quadrati**. Letto da sinistra a destra, il teorema dice: la somma di due numeri per la loro differenza è il quadrato del primo meno il quadrato del secondo.

::: proof
| Passo | Motivo |
| --- | --- |
| $(a + b)(a - b) = a \cdot a - a \cdot b + b \cdot a - b \cdot b$ | ogni termine per ogni termine |
| $= a^2 - ab + ab - b^2$ | $b \cdot a = a \cdot b$ |
| $= a^2 - b^2$ | $-ab + ab = 0$ |
:::

La @fig:sp-diff-squares mostra il teorema per $a > b > 0$. Da un quadrato di lato $a$ ritagliamo un quadrato piccolo di lato $b$. Ciò che resta ha forma a L e area $a^2 - b^2$. Dividiamo la L in due rettangoli e spostiamo uno di essi. Insieme formano un rettangolo di lati $a + b$ e $a - b$.

::: figure fig:sp-diff-squares {fig=s15-sp-diff-squares width=1}
(a) Un quadrato di lato $a$ con un quadrato di lato $b$ ritagliato in un angolo. Ciò che resta ha area $a^2 - b^2$ e si divide in due rettangoli. (b) Il rettangolo superiore, di lati $b$ e $a - b$, ruota e si sposta alla destra di quello inferiore. Insieme formano un rettangolo di lati $a + b$ e $a - b$.
:::

## Usare la formula

::: example ex:sp-difference-squares
(a) $(x + 7)(x - 7) = x^2 - 49$.

(b) $(2x - 5)(2x + 5) = (2x)^2 - 5^2 = 4x^2 - 25$. L'ordine dei fattori non conta.

(c) $\left(3a + b^2\right)\left(3a - b^2\right) = 9a^2 - b^4$.

(d) $\left(\sqrt{5} + \sqrt{3}\right)\left(\sqrt{5} - \sqrt{3}\right) = 5 - 3 = 2$. È il prodotto di due [[conjugate-surd|radicali coniugati]] del Capitolo 2.

(e) $(x + 1)(x - 1)\left(x^2 + 1\right) = \left(x^2 - 1\right)\left(x^2 + 1\right) = x^4 - 1$. Usiamo il teorema due volte.
:::

A volte dobbiamo prima trovare la somma e la differenza. In $(x + y + 2)(x + y - 2)$, la somma è $(x + y) + 2$ e la differenza è $(x + y) - 2$. Quindi il prodotto è $(x + y)^2 - 4 = x^2 + 2xy + y^2 - 4$.

::: pitfall pit:sp-difference-sign
Il quadrato che si sottrae è il quadrato del termine con i due segni: il termine che è $+b$ in un fattore e $-b$ nell'altro. In $(5 + x)(5 - x)$ quel termine è $x$, quindi il prodotto è $25 - x^2$, non $x^2 - 25$. In $(x - 3)(-x - 3) = (-3 + x)(-3 - x)$ il termine comune è $-3$ e il termine con i due segni è $x$, quindi il prodotto è $9 - x^2$.
:::

## Calcolo a mente

Il teorema moltiplica due numeri che distano allo stesso modo da un numero tondo. Il numero tondo è la loro media.

::: example ex:sp-mental
(a) $49 \cdot 51 = (50 - 1)(50 + 1) = 2500 - 1 = 2499$.

(b) $103 \cdot 97 = (100 + 3)(100 - 3) = 10000 - 9 = 9991$.

(c) $38 \cdot 42 = (40 - 2)(40 + 2) = 1600 - 4 = 1596$.

(d) $2.1 \cdot 1.9 = (2 + 0.1)(2 - 0.1) = 4 - 0.01 = 3.99$.
:::

La @fig:sp-mental mostra l'idea del punto (a) con numeri più piccoli su una griglia: $9 \cdot 7 = (8 + 1)(8 - 1) = 8^2 - 1 = 63$.

::: figure fig:sp-mental {fig=s15-sp-mental width=0.8}
(a) Un quadrato 8 per 8, con la riga superiore di 8 quadratini colorata. (b) Sposta 7 di questi quadratini sul lato destro come una nuova colonna. Il risultato è un rettangolo 9 per 7, con un quadratino che avanza. Quindi $9 \cdot 7 = 8^2 - 1$.
:::

## Leggere la formula al contrario

Da destra a sinistra, il teorema scrive una differenza di due quadrati come prodotto:
$$ a^2 - b^2 = (a + b)(a - b). $$
Spesso questo è il modo più veloce per calcolare una differenza di quadrati.

::: example ex:sp-difference-backward
(a) $101^2 - 99^2 = (101 + 99)(101 - 99) = 200 \cdot 2 = 400$.

(b) $x^2 - 16 = (x + 4)(x - 4)$, e $9y^2 - 1 = (3y + 1)(3y - 1)$.

(c) $x^4 - 81 = \left(x^2 + 9\right)\left(x^2 - 9\right) = \left(x^2 + 9\right)(x + 3)(x - 3)$.

(d) $x^2 - 5 = \left(x + \sqrt{5}\right)\left(x - \sqrt{5}\right)$. Ogni numero $b > 0$ è un quadrato, precisamente quello di $\sqrt{b}$.
:::

Una somma di due quadrati come $x^2 + 16$ non si può scrivere come prodotto di questo tipo con numeri reali. Nel Capitolo 6 vedremo perché: se $x^2 + 16 = (x - r)(x - s)$, allora $r$ sarebbe una radice di $x^2 + 16 = 0$, ma $x^2 + 16 \ge 16$ per ogni $x$.

::: example ex:sp-difference-proof
Dimostra che il prodotto di due numeri dispari che differiscono di 2, aumentato di 1, è un quadrato. Per esempio $3 \cdot 5 + 1 = 16$ e $7 \cdot 9 + 1 = 64$.

Dimostrazione. Scrivi i numeri dispari come $2n - 1$ e $2n + 1$, dove $n$ è un numero intero. Allora
$$ (2n - 1)(2n + 1) + 1 = 4n^2 - 1 + 1 = 4n^2 = (2n)^2. $$
È il quadrato del numero pari che sta tra i due.
:::

::: check chk:sp-difference-squares
1. Sviluppa $(x - 6)(x + 6)$, $(4a + 3b)(4a - 3b)$ e $(1 - x^2)(1 + x^2)$.
2. Calcola a mente $63 \cdot 57$ e $1.02 \cdot 0.98$.
3. Calcola $75^2 - 25^2$ senza calcolatrice.
4. Scrivi $49x^2 - 1$ e $x^2 - 7$ come prodotti.
:::
