---
title: "Due parabole"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/05-sys-two-parabolas.md
source_hash: "8888adeb"
translator: agent
reviewed_by: ""
---

Due parabole $y = f(x)$ e $y = g(x)$ si incontrano dove $f(x) = g(x)$. Sottraiamo le due equazioni e otteniamo un'equazione in $x$. Il suo grado può essere 2, 1 oppure 0, e tutti e tre i casi si verificano.

## Sottrai le equazioni

::: example ex:sys-parabolas-two
Trova i punti comuni di $y = x^2 - 2x$ e $y = -x^2 + 4x - 4$.

Nei punti comuni vale $x^2 - 2x = -x^2 + 4x - 4$, cioè $2x^2 - 6x + 4 = 0$, ovvero $x^2 - 3x + 2 = 0$. Quindi $(x - 1)(x - 2) = 0$, e dunque $x = 1$ oppure $x = 2$. La prima equazione dà $y = -1$ e $y = 0$. I punti comuni sono $(1, -1)$ e $(2, 0)$ (@fig:sys-two-parabolas).

Verifica nella seconda equazione: $-1 + 4 - 4 = -1$ e $-4 + 8 - 4 = 0$.
:::

::: example ex:sys-parabolas-one
Trova i punti comuni di $y = x^2 + 2x$ e $y = x^2 - 4x + 6$.

L'equazione $x^2 + 2x = x^2 - 4x + 6$ diventa $6x = 6$, perché i termini $x^2$ si eliminano. Quindi $x = 1$ e $y = 1 + 2 = 3$. Le parabole hanno esattamente un punto comune, $(1, 3)$.
:::

Nell'@ex:sys-parabolas-one le parabole hanno lo stesso coefficiente direttore 1. Per la @prop:par-vertex-form, sono tutte e due la parabola $y = x^2$ traslata, quindi hanno la stessa forma. In $(1, 3)$ si attraversano, non si toccano soltanto: la tangente alla prima ha pendenza $2 + 2 = 4$, la tangente alla seconda ha pendenza $2 - 4 = -2$.

::: figure fig:sys-two-parabolas {fig=s15-sys-two-parabolas width=1}
(a) Le parabole $y = x^2 - 2x$ e $y = -x^2 + 4x - 4$ hanno concavità opposte e si incontrano in $(1, -1)$ e $(2, 0)$. (b) Le parabole $y = x^2 + 2x$ e $y = x^2 - 4x + 6$ hanno la stessa forma e si incontrano una volta sola, in $(1, 3)$.
:::

::: example ex:sys-parabolas-symmetric
Trova i punti comuni di $y = x^2$ e $y = 4 - x^2$.

Qui $x^2 = 4 - x^2$, quindi $x^2 = 2$ e $x = \sqrt2$ oppure $x = -\sqrt2$. In entrambi i casi $y = 2$. I punti comuni sono $\left(\sqrt2, 2\right)$ e $\left(-\sqrt2, 2\right)$. L'asse delle due parabole è l'asse $y$, quindi i punti comuni sono simmetrici rispetto all'asse $y$.
:::

## Al massimo due punti comuni

::: proposition prop:sys-two-parabolas (Due parabole)
Siano $y = a_1 x^2 + b_1 x + c_1$ e $y = a_2 x^2 + b_2 x + c_2$ due parabole con $(a_1, b_1, c_1) \ne (a_2, b_2, c_2)$. Allora hanno al massimo due punti comuni.
:::

::: proof
Le ascisse dei punti comuni sono i numeri $x$ che soddisfano
$$ (a_1 - a_2)x^2 + (b_1 - b_2)x + (c_1 - c_2) = 0, $$
e ogni numero $x$ di questo tipo dà esattamente un punto. Poniamo $A = a_1 - a_2$, $B = b_1 - b_2$ e $C = c_1 - c_2$. Non tutti e tre i numeri sono 0. Se $A \ne 0$, l'equazione è di secondo grado e ha al massimo due radici (@prop:zp-at-most-two). Se $A = 0$ e $B \ne 0$, l'equazione $Bx + C = 0$ ha esattamente una radice. Se $A = B = 0$, allora $C \ne 0$ e l'equazione $C = 0$ non ha radici. In ogni caso ci sono al massimo due radici.
:::

La dimostrazione dice di più. Se le parabole hanno lo stesso coefficiente direttore e coefficienti di $x$ diversi, allora si incontrano in un punto solo. Se differiscono solo per il termine noto, una si ottiene dall'altra spostandola verso l'alto o verso il basso, e allora non si incontrano.

Nel Capitolo 9, tre punti con ascisse diverse determinano una sola funzione $ax^2 + bx + c$ (@prop:par-three-points). La proposizione ritrova una parte di quel risultato: due parabole con tre punti in comune sono la stessa parabola.

## Dove si toccano due grafici?

Due parabole possono anche toccarsi, come una parabola e una sua tangente. Allora l'equazione dei punti comuni ha una radice doppia.

::: example ex:sys-parabolas-touch
Per quali numeri $n$ le parabole $y = x^2$ e $y = -x^2 + 4x + n$ hanno esattamente un punto comune?

L'equazione è $x^2 = -x^2 + 4x + n$, cioè $2x^2 - 4x - n = 0$. Il suo discriminante ridotto è $D' = 4 + 2n$. C'è esattamente un punto comune quando $D' = 0$, cioè $n = -2$. Allora la radice doppia è $x = 1$ e il punto comune è $(1, 1)$.

In questo punto le due parabole hanno la stessa tangente. La tangente a $y = x^2$ in $(1, 1)$ è $y = 2x - 1$. La tangente a $y = -x^2 + 4x - 2$ ha pendenza $-2 + 4 = 2$ e passa per $(1, 1)$, quindi è anch'essa $y = 2x - 1$. La prima parabola sta sopra questa retta e la seconda sta sotto.
:::

## Un problema con due curve

::: example ex:sys-bridge
Nel disegno di un ponte, un cavo segue la curva $y = 0.02x^2 + 2$ e un arco segue la curva $y = -0.03x^2 + 12$. Qui $x$ e $y$ sono in metri, e $x = 0$ è il punto medio del ponte. Al centro l'arco è alto 12 m e il cavo è alto 2 m. Dove l'arco incontra il cavo?

L'equazione $0.02x^2 + 2 = -0.03x^2 + 12$ dà $0.05x^2 = 10$, quindi $x^2 = 200$ e $x = \pm 10\sqrt2 \approx \pm 14.1$. L'altezza in quei punti è $0.02 \cdot 200 + 2 = 6$. Quindi l'arco incontra il cavo nei due punti $\left(\pm 10\sqrt2, 6\right)$, a circa 14.1 m dal punto medio, da una parte e dall'altra.
:::

::: check chk:sys-two-parabolas
1. Trova i punti comuni di $y = x^2 - 3$ e $y = 2x^2 - 7$.
2. Trova i punti comuni di $y = x^2 + 4x$ e $y = x^2 + 2x + 6$.
3. Dimostra che le parabole $y = x^2 + 1$ e $y = x^2 - 1$ non hanno punti comuni.
4. Per quali numeri $n$ le parabole $y = x^2$ e $y = -x^2 + n$ hanno due punti comuni?
:::
