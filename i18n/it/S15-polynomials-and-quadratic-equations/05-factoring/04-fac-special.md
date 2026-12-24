---
title: Riconoscere i prodotti notevoli
source: content/S15-polynomials-and-quadratic-equations/05-factoring/04-fac-special.md
source_hash: "b840c9af"
translator: agent
reviewed_by: ""
---

Le tessere di $x^2 + 6x + 9$ formano un quadrato: una tessera $x^2$, tre strisce lungo ciascuno di due lati e nove quadratini nell'angolo (@fig:fac-perfect). Il suo lato è $x + 3$, quindi $x^2 + 6x + 9 = (x + 3)^2$. Le tessere di $x^2 + 6x + 8$ formano quasi lo stesso quadrato, ma manca un quadratino. Formano invece un rettangolo $(x + 2)(x + 4)$.

::: figure fig:fac-perfect {fig=s15-fac-perfect width=0.9}
(a) Le tessere di $x^2 + 6x + 9$ formano un quadrato di lato $x + 3$. (b) Le tessere di $x^2 + 6x + 8$ non formano un quadrato: in un angolo manca un quadratino (tratteggiato). Formano il rettangolo $(x + 2)(x + 4)$.
:::

Ogni prodotto notevole del Capitolo 4, letto da destra a sinistra, è una regola di scomposizione. In questa sezione impariamo a riconoscere quando una regola si applica.

## Trinomi quadrati perfetti

::: definition def:fac-perfect-square (Trinomio quadrato perfetto)
Un **trinomio quadrato perfetto** è un trinomio della forma $A^2 + 2AB + B^2$ oppure $A^2 - 2AB + B^2$, dove $A$ e $B$ sono monomi. Si scompone come $(A + B)^2$ oppure $(A - B)^2$.
:::

Per verificare un trinomio, poni tre domande. Il primo termine è un quadrato $A^2$? L'ultimo termine è un quadrato $B^2$? Il termine centrale è $2AB$ oppure $-2AB$? Se tutte e tre le risposte sono sì, il trinomio è un quadrato perfetto.

::: example ex:fac-perfect
(a) $9x^2 - 12x + 4$. Qui $9x^2 = (3x)^2$ e $4 = 2^2$, e $2 \cdot 3x \cdot 2 = 12x$. Il termine centrale è $-12x$, quindi $9x^2 - 12x + 4 = (3x - 2)^2$.

(b) $4a^2 + 20ab + 25b^2 = (2a)^2 + 2 \cdot 2a \cdot 5b + (5b)^2 = (2a + 5b)^2$.

(c) $x^4 - 2x^2 + 1 = \left(x^2\right)^2 - 2 \cdot x^2 \cdot 1 + 1^2 = \left(x^2 - 1\right)^2 = (x - 1)^2(x + 1)^2$.
:::

::: example ex:fac-not-perfect
$4x^2 + 10x + 25$ non è un trinomio quadrato perfetto. Il primo e l'ultimo termine sono i quadrati di $2x$ e $5$, ma $2 \cdot 2x \cdot 5 = 20x$, mentre il termine centrale è $10x$. La scissione del termine centrale della Sezione 3 dice anche di più: $ac = 100$, le coppie di numeri positivi con prodotto 100 hanno somme 101, 52, 29, 25 e 20, e nessuna è 10. Quindi $4x^2 + 10x + 25$ non si scompone con numeri interi.
:::

::: pitfall pit:fac-square-sign
L'ultimo termine di un trinomio quadrato perfetto è sempre positivo, perché è un quadrato. Quindi $x^2 - 6x - 9$ non è $(x - 3)^2$: lo sviluppo di $(x - 3)^2$ è $x^2 - 6x + 9$.
:::

## Differenze di due quadrati

Un polinomio con due termini, cioè un quadrato meno un quadrato, si scompone con $A^2 - B^2 = (A + B)(A - B)$. Cerca due quadrati con un segno meno in mezzo.

::: example ex:fac-difference
(a) $25x^2 - 49 = (5x)^2 - 7^2 = (5x + 7)(5x - 7)$.

(b) $x^4 - 16 = \left(x^2\right)^2 - 4^2 = \left(x^2 + 4\right)\left(x^2 - 4\right) = \left(x^2 + 4\right)(x + 2)(x - 2)$. Il fattore $x^2 - 4$ è a sua volta una differenza di due quadrati.

(c) $(x + 1)^2 - 9 = (x + 1 + 3)(x + 1 - 3) = (x + 4)(x - 2)$. Qui $A$ è la parentesi $x + 1$.

(d) $(2a - b)^2 - (a + b)^2 = \left((2a - b) + (a + b)\right)\left((2a - b) - (a + b)\right) = 3a(a - 2b)$.

(e) $3x^2 - 12 = 3\left(x^2 - 4\right) = 3(x + 2)(x - 2)$. Per prima cosa si raccoglie il fattore comune 3.
:::

Una somma di due quadrati, come $x^2 + 4$, non si scompone con numeri interi. Se $x^2 + 4 = (x + p)(x + q)$, per la @prop:fac-monic si ha $p + q = 0$ e $pq = 4$. Quindi $q = -p$ e $-p^2 = 4$, e nessun numero ha un quadrato negativo.

## Somme e differenze di due cubi

Per due termini che sono cubi, le identità del Capitolo 4 danno
$$ A^3 + B^3 = (A + B)\left(A^2 - AB + B^2\right), \qquad A^3 - B^3 = (A - B)\left(A^2 + AB + B^2\right). $$
Un aiuto per ricordarle: il segno nella parentesi breve è il segno tra i cubi, e il segno centrale nella parentesi lunga è quello opposto.

::: example ex:fac-cubes
(a) $8x^3 - 27 = (2x)^3 - 3^3 = (2x - 3)\left(4x^2 + 6x + 9\right)$.

(b) $x^3 + 125 = (x + 5)\left(x^2 - 5x + 25\right)$.

(c) $a^6 - b^6$. Come differenza di due quadrati, $a^6 - b^6 = \left(a^3 + b^3\right)\left(a^3 - b^3\right)$. Poi ogni parentesi è una somma o una differenza di due cubi:
$$ a^6 - b^6 = (a + b)\left(a^2 - ab + b^2\right)(a - b)\left(a^2 + ab + b^2\right). $$
:::

## Fattori di numeri interi

Le stesse regole scompongono i numeri grandi vicini a quadrati o cubi.

::: example ex:fac-numbers
(a) $899 = 900 - 1 = 30^2 - 1^2 = 31 \cdot 29$.

(b) $1001 = 10^3 + 1^3 = 11 \cdot (100 - 10 + 1) = 11 \cdot 91 = 7 \cdot 11 \cdot 13$.

(c) $2021 = 2025 - 4 = 45^2 - 2^2 = 47 \cdot 43$.

(d) $9991 = 10000 - 9 = 103 \cdot 97$.
:::

Questi numeri sembrano primi a prima vista, ma ognuno è una differenza di due quadrati o una somma di due cubi. Questa idea è alla base di un metodo di Fermat per trovare i fattori di numeri grandi (@exr:fac-fermat).

::: check chk:fac-special
1. Quali sono trinomi quadrati perfetti? Scomponi quelli che lo sono: $x^2 - 14x + 49$, $9a^2 + 6a + 4$, $16x^2 + 40xy + 25y^2$.
2. Scomponi $81 - x^2$ e $(x - 2)^2 - 25$.
3. Scomponi $x^3 - 8$ e $27a^3 + 1$.
4. Scrivi 391 come differenza di due quadrati e scomponlo.
:::
