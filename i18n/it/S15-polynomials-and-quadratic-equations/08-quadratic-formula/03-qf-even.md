---
title: Un coefficiente centrale pari
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/03-qf-even.md
source_hash: "5501bd5b"
translator: agent
reviewed_by: ""
---

Nell'equazione $x^2 - 6x + 4 = 0$ il coefficiente di $x$ è pari. La formula dà
$$ x = \frac{6 \pm \sqrt{36 - 16}}{2} = \frac{6 \pm \sqrt{20}}{2} = \frac{6 \pm 2\sqrt{5}}{2} = 3 \pm \sqrt{5}. $$
Il fattore 2 uscito dalla radice, in $2\sqrt{5}$, si semplifica con il 2 al denominatore. Quando $b$ è pari, questo succede sempre. Una formula più breve fa la semplificazione in anticipo.

## La formula ridotta

Poniamo $b = 2b'$, così che $b' = \frac{b}{2}$ sia la metà del coefficiente centrale. Allora
$$ D = b^2 - 4ac = 4b'^2 - 4ac = 4\left(b'^2 - ac\right). $$

::: definition def:qf-reduced (Discriminante ridotto)
Per l'equazione $ax^2 + 2b'x + c = 0$, il numero
$$ D' = b'^2 - ac $$
si chiama **discriminante ridotto**. È un quarto del discriminante: $D = 4D'$.
:::

::: proposition prop:qf-reduced (La formula ridotta)
Sia $a \ne 0$ e considera $ax^2 + 2b'x + c = 0$ con $D' = b'^2 - ac$.

1. Se $D' > 0$, l'equazione ha le due radici
$$ x = \frac{-b' \pm \sqrt{D'}}{a}. $$
2. Se $D' = 0$, ha la radice doppia $x = -\frac{b'}{a}$.
3. Se $D' < 0$, non ha radici.
:::

::: proof
Poiché $D = 4D'$, i numeri $D$ e $D'$ hanno lo stesso segno. Quindi il @thm:qf-discriminant dà i tre casi. Se $D' > 0$, allora $\sqrt{D} = \sqrt{4D'} = 2\sqrt{D'}$, e la formula risolutiva dà
$$ x = \frac{-2b' \pm 2\sqrt{D'}}{2a} = \frac{2\left(-b' \pm \sqrt{D'}\right)}{2a} = \frac{-b' \pm \sqrt{D'}}{a}. $$
Se $D' = 0$, la radice doppia è $-\frac{b}{2a} = -\frac{2b'}{2a} = -\frac{b'}{a}$.
:::

La formula ridotta non ha né 2 né 4 al denominatore. I numeri restano più piccoli e c'è meno da semplificare. Quindi usa $D'$ ogni volta che $b$ è pari.

::: example ex:qf-reduced
Risolvi $x^2 - 6x + 4 = 0$ con la formula ridotta.

Qui $a = 1$, $b' = -3$, $c = 4$. Quindi $D' = 9 - 4 = 5 > 0$, e
$$ x = \frac{3 \pm \sqrt{5}}{1} = 3 \pm \sqrt{5}. $$
Questo coincide con il calcolo più lungo qui sopra.
:::

::: example ex:qf-reduced-fraction
Risolvi $5x^2 + 8x - 4 = 0$.

Qui $a = 5$, $b' = 4$, $c = -4$. Quindi $D' = 16 + 20 = 36$ e $\sqrt{D'} = 6$:
$$ x = \frac{-4 \pm 6}{5}, \quad\text{quindi}\quad x = \frac{2}{5} \quad\text{oppure}\quad x = -2. $$
Verifica $x = -2$: $5 \cdot 4 - 16 - 4 = 0$. Verifica $x = \frac{2}{5}$: $5 \cdot \frac{4}{25} + \frac{16}{5} - 4 = \frac{4}{5} + \frac{16}{5} - \frac{20}{5} = 0$.
:::

::: example ex:qf-reduced-surd
Risolvi $3x^2 - 2\sqrt{3}\,x + 1 = 0$.

Il coefficiente centrale è $-2\sqrt{3}$, quindi $b' = -\sqrt{3}$. Allora $D' = 3 - 3 = 0$. C'è una radice doppia,
$$ x = \frac{\sqrt{3}}{3}. $$
Infatti $3x^2 - 2\sqrt{3}\,x + 1 = \left(\sqrt{3}\,x - 1\right)^2$.
:::

L'ultimo esempio mostra che «pari» significa «il doppio di qualcosa di semplice». Il coefficiente $-2\sqrt{3}$ non è un numero intero, ma è il doppio di $-\sqrt{3}$, e la formula ridotta fa risparmiare lavoro.

::: pitfall pit:qf-reduced-denominator
Nella formula ridotta il denominatore è $a$, non $2a$. Scrivere $\frac{-b' \pm \sqrt{D'}}{2a}$ mescola le due formule e dà la metà delle radici vere. Per $x^2 - 6x + 4 = 0$ darebbe $\frac{3 \pm \sqrt{5}}{2}$, e questi numeri non sono radici.
:::

::: pitfall pit:qf-reduced-sign
Il numero $b'$ è la metà di $b$, con il suo segno. In $x^2 - 10x + 21 = 0$, $b' = -5$, quindi $-b' = 5$ e $D' = 25 - 21 = 4$. Le radici sono $5 \pm 2$, cioè 7 e 3.
:::

## Equazioni moniche con coefficiente centrale pari

Quando $a = 1$ la formula è ancora più breve. Le radici di $x^2 + 2b'x + c = 0$ sono
$$ x = -b' \pm \sqrt{b'^2 - c}. $$
A parole: prendi meno la metà del coefficiente centrale, e aggiungi o sottrai la radice quadrata del suo quadrato meno il termine noto. È la forma con cui molti risolvono a mente le equazioni moniche. Per $x^2 + 4x - 1 = 0$: $x = -2 \pm \sqrt{4 + 1} = -2 \pm \sqrt{5}$.

::: check chk:qf-even
1. Risolvi con la formula ridotta: (a) $x^2 + 8x + 11 = 0$ (b) $3x^2 - 4x - 4 = 0$ (c) $4x^2 - 12x + 9 = 0$.
2. Per $ax^2 + 2b'x + c = 0$, quante radici ci sono quando $D' = -1$?
3. Uno studente risolve $x^2 - 8x + 13 = 0$ e scrive $x = \frac{4 \pm \sqrt{3}}{2}$. Trova l'errore e le radici corrette.
:::
