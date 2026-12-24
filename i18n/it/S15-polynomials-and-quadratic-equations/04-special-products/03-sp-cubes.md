---
title: Cubi
source: content/S15-polynomials-and-quadratic-equations/04-special-products/03-sp-cubes.md
source_hash: "66abcc4c"
translator: agent
reviewed_by: ""
---

Un cubo di spigolo $a + b$ ha volume $(a + b)^3$. C'è una formula anche per il cubo, come per il quadrato? Moltiplichiamo il quadrato del binomio per un altro fattore $a + b$.

## Il cubo di un binomio

::: proposition prop:sp-cube-sum (Cubo di una somma e di una differenza)
Per tutti i numeri $a$ e $b$,
$$ (a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3, \qquad (a - b)^3 = a^3 - 3a^2b + 3ab^2 - b^3. $$
:::

La prima formula è il **cubo di un binomio**. Nella seconda, i segni si alternano da termine a termine.

::: proof
Per il @thm:sp-square-sum, $(a + b)^2 = a^2 + 2ab + b^2$. Quindi
$$ (a + b)^3 = (a + b)^2(a + b) = \left(a^2 + 2ab + b^2\right)(a + b). $$
I sei prodotti sono $a^3$, $a^2b$, $2a^2b$, $2ab^2$, $ab^2$ e $b^3$. Riduciamo i termini simili: $a^2b + 2a^2b = 3a^2b$ e $2ab^2 + ab^2 = 3ab^2$. Si ottiene così la prima formula.

Per la seconda, metti $-b$ al posto di $b$. Poiché $(-b)^2 = b^2$ e $(-b)^3 = -b^3$,
$$ (a - b)^3 = a^3 + 3a^2(-b) + 3a(-b)^2 + (-b)^3 = a^3 - 3a^2b + 3ab^2 - b^3. $$
:::

La @fig:sp-cube mostra la prima formula per $a$ e $b$ positivi. Taglia il cubo di spigolo $a + b$ con tre piani, uno parallelo a ciascuna coppia di facce, alla distanza $a$ da un vertice. Il cubo si divide in 8 blocchi: un cubo $a^3$, un cubo $b^3$, tre blocchi $a$ per $a$ per $b$ e tre blocchi $a$ per $b$ per $b$.

::: figure fig:sp-cube {fig=s15-sp-cube width=0.9}
(a) Un cubo di spigolo $a + b$, tagliato da tre piani in 8 blocchi. (b) Gli 8 blocchi separati: il cubo $a^3$ (evidenziato), tre blocchi $a^2b$, tre blocchi $ab^2$ e il cubo piccolo $b^3$. Quindi $(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3$.
:::

::: example ex:sp-cube-sum
(a) $(x + 2)^3 = x^3 + 3 \cdot x^2 \cdot 2 + 3 \cdot x \cdot 2^2 + 2^3 = x^3 + 6x^2 + 12x + 8$.

(b) $(2x - 1)^3 = (2x)^3 - 3(2x)^2 \cdot 1 + 3 \cdot 2x \cdot 1^2 - 1^3 = 8x^3 - 12x^2 + 6x - 1$.

(c) $11^3 = (10 + 1)^3 = 1000 + 300 + 30 + 1 = 1331$.

(d) $\left(1 + \sqrt{2}\right)^3 = 1 + 3\sqrt{2} + 3 \cdot 2 + 2\sqrt{2} = 7 + 5\sqrt{2}$.
:::

::: pitfall pit:sp-cube
Come per i quadrati, $(a + b)^3$ non è $a^3 + b^3$. Con la prova $a = b = 1$ si ottengono $8$ e $2$. Nella @fig:sp-cube mancano i sei blocchi intermedi.
:::

## I coefficienti e il triangolo di Tartaglia

I coefficienti di $(a + b)^2$ sono $1, 2, 1$, e quelli di $(a + b)^3$ sono $1, 3, 3, 1$. Se moltiplichiamo $(a + b)^3$ ancora una volta per $a + b$, ogni coefficiente di $(a + b)^4$ è la somma di due coefficienti vicini della riga precedente:
$$ (a + b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4. $$
Infatti, il termine $a^2b^2$ di $(a + b)^4$ deriva da $3a^2b \cdot b$ e da $3ab^2 \cdot a$, quindi il suo coefficiente è $3 + 3 = 6$. La @fig:sp-pascal mostra le righe. In Italia questa tabella si chiama triangolo di Tartaglia, in altri paesi *triangolo di Pascal*, dal nome di Blaise Pascal, che ne scrisse nel 1654. Era noto molto prima in Cina, in India e in Persia [@stillwell2010].

::: figure fig:sp-pascal {fig=s15-sp-pascal width=0.6}
I coefficienti di $(a + b)^n$ per $n = 0, 1, \ldots, 5$. Ogni numero interno è la somma dei due numeri sopra di lui. La riga di $(a + b)^3$ è evidenziata.
:::

## Somma e differenza di cubi

La differenza di due quadrati si scompone come $a^2 - b^2 = (a + b)(a - b)$. Per i cubi vale una regola analoga.

::: proposition prop:sp-sum-cubes (Somma e differenza di due cubi)
Per tutti i numeri $a$ e $b$,
$$ a^3 + b^3 = (a + b)\left(a^2 - ab + b^2\right), \qquad a^3 - b^3 = (a - b)\left(a^2 + ab + b^2\right). $$
:::

Il membro di sinistra della prima formula è la **somma di due cubi**. Il secondo fattore $a^2 - ab + b^2$ sembra un quadrato, ma il suo termine centrale è $-ab$, non $-2ab$.

::: proof
Sviluppiamo i membri di destra con una griglia.
$$ (a + b)\left(a^2 - ab + b^2\right) = a^3 - a^2b + ab^2 + a^2b - ab^2 + b^3 = a^3 + b^3. $$
I termini $a^2b$ e $ab^2$ compaiono una volta con $+$ e una volta con $-$, quindi si annullano. Per la seconda formula, metti $-b$ al posto di $b$: $a^3 + (-b)^3 = a^3 - b^3$, e $\left(a + (-b)\right)\left(a^2 - a(-b) + (-b)^2\right) = (a - b)\left(a^2 + ab + b^2\right)$.
:::

La @fig:sp-cube-diff mostra la differenza di due cubi per $a > b > 0$. Da un cubo di spigolo $a$ togliamo un cubo piccolo di spigolo $b$ in un vertice. Ciò che resta si divide in tre blocchi. Tutti e tre hanno un lato di lunghezza $a - b$ in una direzione, e gli altri lati danno $a^2 + ab + b^2$.

::: figure fig:sp-cube-diff {fig=s15-sp-cube-diff width=0.5}
Un cubo di spigolo $a$ con un cubo di spigolo $b$ rimosso dal vertice superiore anteriore. Il resto è formato da tre blocchi: $a \cdot a \cdot (a - b)$ in basso, $a \cdot b \cdot (a - b)$ dietro e $b \cdot b \cdot (a - b)$ di lato. La loro somma è $(a - b)(a^2 + ab + b^2)$.
:::

::: example ex:sp-sum-cubes
(a) $x^3 + 8 = x^3 + 2^3 = (x + 2)\left(x^2 - 2x + 4\right)$.

(b) $27y^3 - 1 = (3y)^3 - 1^3 = (3y - 1)\left(9y^2 + 3y + 1\right)$.

(c) $1001 = 10^3 + 1 = (10 + 1)(100 - 10 + 1) = 11 \cdot 91$. Poiché $91 = 7 \cdot 13$, si ottiene $1001 = 7 \cdot 11 \cdot 13$.

(d) $999 = 10^3 - 1 = 9 \cdot 111$, e $x^3 - 1 = (x - 1)\left(x^2 + x + 1\right)$ con $x = 10$ dice lo stesso.
:::

::: pitfall pit:sp-sum-cubes-factor
Non scrivere $a^3 + b^3 = (a + b)^3$, e non scrivere $a^2 - ab + b^2 = (a - b)^2$. Il fattore $a^2 - ab + b^2$ non si scompone in fattori reali di grado 1 (vedremo perché nel Capitolo 8). Verifica i segni con un numero: per $a = 2$, $b = 1$, $a^3 + b^3 = 9$ e $(a + b)\left(a^2 - ab + b^2\right) = 3 \cdot 3 = 9$.
:::

::: check chk:sp-cubes
1. Sviluppa $(x + 3)^3$ e $(1 - 2x)^3$.
2. Calcola $21^3$ con il cubo di un binomio.
3. Scrivi $x^3 - 64$ e $8 + y^3$ come prodotti.
4. Usa il triangolo di Tartaglia per sviluppare $(x + 1)^5$.
:::
