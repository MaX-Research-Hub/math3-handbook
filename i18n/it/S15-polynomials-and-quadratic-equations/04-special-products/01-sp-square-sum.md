---
title: Il quadrato di una somma
source: content/S15-polynomials-and-quadratic-equations/04-special-products/01-sp-square-sum.md
source_hash: "036fc3d8"
translator: agent
reviewed_by: ""
---

Nel Capitolo 3 abbiamo moltiplicato [[polynomial|polinomi]] con una griglia. Alcuni prodotti ricorrono così spesso che vogliamo conoscerne subito il risultato, senza griglia. Il primo è il quadrato di una somma, $(a + b)^2 = (a + b)(a + b)$.

::: definition def:sp-special-product (Prodotto notevole)
Un **prodotto notevole** è un'identità che dà lo sviluppo di un prodotto di forma fissata, per tutti i valori delle sue lettere. Lo impariamo a memoria e lo usiamo con qualsiasi numero o espressione al posto delle lettere.
:::

Un'identità è un'uguaglianza che vale per ogni valore delle sue lettere, come $2(a + b) = 2a + 2b$. L'uguaglianza $a + 1 = 5$ non è un'identità: vale solo per $a = 4$.

## Quadrati di una somma e di una differenza

::: theorem thm:sp-square-sum (Quadrato di una somma e di una differenza)
Per tutti i numeri $a$ e $b$,
$$ (a + b)^2 = a^2 + 2ab + b^2, \qquad (a - b)^2 = a^2 - 2ab + b^2. $$
:::

La prima formula è il **quadrato di una somma**: il quadrato del primo, più il doppio del prodotto, più il quadrato del secondo. La seconda formula è il quadrato di una differenza. Differisce solo per il segno del termine centrale.

::: proof
Sviluppiamo con la proprietà distributiva, come nel Capitolo 3.

| Passo | Motivo |
| --- | --- |
| $(a + b)^2 = (a + b)(a + b)$ | definizione di quadrato |
| $= a \cdot a + a \cdot b + b \cdot a + b \cdot b$ | ogni termine per ogni termine |
| $= a^2 + ab + ab + b^2$ | $b \cdot a = a \cdot b$ |
| $= a^2 + 2ab + b^2$ | riduci i termini simili |

Per la differenza, metti $-b$ al posto di $b$ nella prima formula. Poiché $(-b)^2 = b^2$ e $2a(-b) = -2ab$,
$$ (a - b)^2 = \left(a + (-b)\right)^2 = a^2 + 2a(-b) + (-b)^2 = a^2 - 2ab + b^2. $$
:::

La dimostrazione della seconda formula mostra un metodo che useremo molte volte. Una formula con le lettere vale per tutti i numeri, quindi possiamo mettere qualsiasi numero, o qualsiasi espressione, al posto di una lettera.

La @fig:sp-square-sum mostra la prima formula per $a$ e $b$ positivi. Un quadrato di lato $a + b$ si divide in un quadrato $a^2$, un quadrato $b^2$ e due rettangoli $ab$.

::: figure fig:sp-square-sum {fig=s15-sp-square-sum width=0.5}
Un quadrato di lato $a + b$. Si divide in un quadrato di area $a^2$, un quadrato di area $b^2$ e due rettangoli di area $ab$ (in ombra). Quindi $(a + b)^2 = a^2 + 2ab + b^2$.
:::

La @fig:sp-square-diff mostra la seconda formula per $a > b > 0$. Dal quadrato $a^2$ tagliamo due strisce di $a$ per $b$. Le strisce si sovrappongono in un quadratino $b^2$, quindi lo tagliamo due volte e dobbiamo rimetterlo una volta.

::: figure fig:sp-square-diff {fig=s15-sp-square-diff width=0.5}
Il quadrato di lato $a - b$ (in ombra) nell'angolo di un quadrato di lato $a$. Rimuovi una striscia di $a$ per $b$ a destra e una striscia di $a$ per $b$ in alto. Le due strisce si sovrappongono nel quadratino $b^2$ nell'angolo, quindi $(a - b)^2 = a^2 - 2ab + b^2$.
:::

## Usare le formule

Per usare una formula, prima stabilisci che cosa fa da $a$ e che cosa fa da $b$. Poi scrivi ogni parte della formula con le parentesi.

::: example ex:sp-square-sum
(a) $(x + 5)^2 = x^2 + 2 \cdot x \cdot 5 + 5^2 = x^2 + 10x + 25$.

(b) $(2x + 3)^2 = (2x)^2 + 2 \cdot 2x \cdot 3 + 3^2 = 4x^2 + 12x + 9$.

(c) $(3x - 2y)^2 = (3x)^2 - 2 \cdot 3x \cdot 2y + (2y)^2 = 9x^2 - 12xy + 4y^2$.

(d) $\left(x - \frac{1}{2}\right)^2 = x^2 - x + \frac{1}{4}$.

(e) $\left(x^2 + 1\right)^2 = x^4 + 2x^2 + 1$.

(f) $\left(1 + \sqrt{2}\right)^2 = 1 + 2\sqrt{2} + 2 = 3 + 2\sqrt{2}$.
:::

::: example ex:sp-square-numbers
Le formule servono per elevare al quadrato numeri vicini a un numero tondo.

(a) $102^2 = (100 + 2)^2 = 10000 + 400 + 4 = 10404$.

(b) $99^2 = (100 - 1)^2 = 10000 - 200 + 1 = 9801$.

(c) $4.1^2 = (4 + 0.1)^2 = 16 + 0.8 + 0.01 = 16.81$.

(d) Per un numero che finisce per 5, scrivilo come $10n + 5$. Allora $(10n + 5)^2 = 100n^2 + 100n + 25 = 100n(n + 1) + 25$. Quindi $35^2$ è $3 \cdot 4 = 12$ centinaia e 25, cioè 1225, e $85^2 = 7225$.
:::

::: pitfall pit:sp-square-sum
L'errore più comune in questo libro è $(a + b)^2 = a^2 + b^2$. Dimentica il termine centrale $2ab$. Una prova con i numeri mostra subito l'errore: $(1 + 1)^2 = 4$, ma $1^2 + 1^2 = 2$. Nella @fig:sp-square-sum mancano i due rettangoli in ombra. Lo stesso errore compare nelle forme $(x + 3)^2 = x^2 + 9$ e $(x - 3)^2 = x^2 - 9$. Le forme corrette sono $x^2 + 6x + 9$ e $x^2 - 6x + 9$.
:::

Il quadrato di una differenza non dipende dall'ordine: $(b - a)^2 = (a - b)^2$, poiché $b - a = -(a - b)$, e un numero e il suo opposto hanno lo stesso quadrato. Inoltre $(-a - b)^2 = (a + b)^2$. Quindi $(5 - x)^2 = (x - 5)^2 = x^2 - 10x + 25$.

## Leggere la formula al contrario

Un polinomio della forma $a^2 + 2ab + b^2$ è un quadrato. Quindi possiamo scriverlo come $(a + b)^2$. Un polinomio di questo tipo si chiama trinomio quadrato perfetto.

::: example ex:sp-perfect-square
(a) $x^2 + 6x + 9 = x^2 + 2 \cdot x \cdot 3 + 3^2 = (x + 3)^2$.

(b) $4x^2 - 20x + 25 = (2x)^2 - 2 \cdot 2x \cdot 5 + 5^2 = (2x - 5)^2$.

(c) $x^2 + 6x + 10$ non è un trinomio quadrato perfetto, ma è un quadrato più 1: $x^2 + 6x + 10 = (x + 3)^2 + 1$. Quindi il suo valore non è mai minore di 1.
:::

La parte (c) è un primo sguardo al completamento del quadrato, il metodo del Capitolo 7. Per verificare se $x^2 + px + q$ è un trinomio quadrato perfetto, confronta $q$ con $\left(\frac{p}{2}\right)^2$. Per $x^2 + 6x + 9$, la metà di 6 è 3, e $3^2 = 9$.

## Quadrati consecutivi

La formula spiega una regolarità dei quadrati. Le differenze tra quadrati consecutivi sono i numeri dispari:
$$ 1 - 0 = 1, \quad 4 - 1 = 3, \quad 9 - 4 = 5, \quad 16 - 9 = 7, \quad \ldots $$
Infatti $(n + 1)^2 - n^2 = n^2 + 2n + 1 - n^2 = 2n + 1$. La @fig:sp-odd-numbers mostra la stessa cosa con un disegno: per passare da un quadrato di lato $n$ a un quadrato di lato $n + 1$, aggiungiamo una fila a forma di L di $n + n + 1 = 2n + 1$ quadratini. Quindi la somma dei primi $n$ numeri dispari è un quadrato: $1 + 3 + 5 + \cdots + (2n - 1) = n^2$.

::: figure fig:sp-odd-numbers {fig=s15-sp-odd-numbers width=0.45}
Un quadrato di 5 per 5 punti, diviso in strati a forma di L di 1, 3, 5, 7 e 9 punti. Ogni strato trasforma un quadrato di lato $n$ in un quadrato di lato $n + 1$, e ha $2n + 1$ punti. Quindi $1 + 3 + 5 + 7 + 9 = 25 = 5^2$.
:::

::: check chk:sp-square-sum
1. Sviluppa $(x + 4)^2$, $(3x - 1)^2$ e $\left(2a + \frac{1}{2}b\right)^2$.
2. Calcola a mente $201^2$ e $98^2$.
3. $x^2 - 8x + 16$ è un trinomio quadrato perfetto? E $x^2 - 8x - 16$?
4. Uno studente scrive $(x - 7)^2 = x^2 - 49$. Trova l'errore con $x = 0$.
:::
