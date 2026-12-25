---
title: Regole per le radici quadrate
source: content/S12-geometry-and-transformations/07-squares-and-roots/04-sqr-rules.md
source_hash: "a3ba8810"
translator: agent
reviewed_by: ""
---

Come si calcola $\sqrt{36 \cdot 49}$? Puoi calcolare $36 \cdot 49 = 1764$ e cercare la sua radice. Ma c'è un modo più breve: $\sqrt{36} \cdot \sqrt{49} = 6 \cdot 7 = 42$, e $42^2 = 1764$. È un caso particolare di una regola generale.

## La radice di un prodotto

::: theorem thm:sqr-product (La radice di un prodotto)
Siano $a \ge 0$ e $b \ge 0$. Allora $\sqrt{ab} = \sqrt{a} \cdot \sqrt{b}$.
:::

::: proof
Usiamo il @thm:sqr-one-root: mostriamo che $\sqrt{a} \cdot \sqrt{b}$ è 0 o positivo e che il suo quadrato è $ab$. Entrambe le radici sono 0 o positive, quindi il loro prodotto è 0 o positivo. Il suo quadrato è
$$
\left(\sqrt{a} \cdot \sqrt{b}\right)^2 = \sqrt{a} \cdot \sqrt{b} \cdot \sqrt{a} \cdot \sqrt{b} = \left(\sqrt{a}\right)^2 \cdot \left(\sqrt{b}\right)^2 = a \cdot b.
$$
C'è un solo numero che è 0 o positivo con quadrato $ab$, ed è $\sqrt{ab}$. Quindi $\sqrt{ab} = \sqrt{a} \cdot \sqrt{b}$.
:::

La @fig:sqr-product mostra la regola con le tessere. Un quadrato di lato 6 è formato da 3 righe di 3 tessere, e ogni tessera è un quadrato di lato 2. L'area è $4 \cdot 9 = 36$, e il lato è $2 \cdot 3 = 6$. Quindi $\sqrt{4 \cdot 9} = \sqrt{4} \cdot \sqrt{9}$.

::: figure fig:sqr-product {fig=s12-sqr-product width=0.5}
Nove tessere di area 4 formano un quadrato di area $4 \cdot 9 = 36$. Il suo lato è $2 \cdot 3 = 6$.
:::

La regola funziona nei due versi. Letta da sinistra a destra, spezza una radice grande in radici piccole. Letta da destra a sinistra, unisce due radici in una sola.

::: example ex:sqr-product (Usa la regola del prodotto)
1. $\sqrt{1600} = \sqrt{16 \cdot 100} = \sqrt{16} \cdot \sqrt{100} = 4 \cdot 10 = 40$.
2. $\sqrt{2} \cdot \sqrt{8} = \sqrt{16} = 4$, anche se né $\sqrt{2}$ né $\sqrt{8}$ è un numero intero.
3. $\sqrt{50} = \sqrt{25 \cdot 2} = 5\sqrt{2}$. Con $\sqrt{2} \approx 1.414$, si ottiene $\sqrt{50} \approx 7.07$.
4. $\sqrt{3^4 \cdot 7^2} = \sqrt{3^4} \cdot \sqrt{7^2} = 3^2 \cdot 7 = 63$, perché $\left(3^2\right)^2 = 3^4$.
:::

L'ultimo caso mostra un criterio per i quadrati perfetti. Scrivi un numero intero come prodotto di primi. Se ogni primo compare un numero pari di volte, il numero è un quadrato perfetto, e puoi dimezzare ogni esponente per trovare la sua radice. Per esempio, $576 = 2^6 \cdot 3^2$, quindi $\sqrt{576} = 2^3 \cdot 3 = 24$.

## La radice di un quoziente

::: proposition prop:sqr-quotient (La radice di un quoziente)
Siano $a \ge 0$ e $b > 0$. Allora $\sqrt{\dfrac{a}{b}} = \dfrac{\sqrt{a}}{\sqrt{b}}$.
:::

::: proof
Il numero $\frac{\sqrt{a}}{\sqrt{b}}$ è 0 o positivo, perché $\sqrt{a} \ge 0$ e $\sqrt{b} > 0$. Il suo quadrato è $\frac{\left(\sqrt{a}\right)^2}{\left(\sqrt{b}\right)^2} = \frac{a}{b}$. Per il @thm:sqr-one-root, è $\sqrt{\frac{a}{b}}$.
:::

Quindi $\sqrt{\frac{9}{25}} = \frac{3}{5}$, e $\sqrt{0.49} = \sqrt{\frac{49}{100}} = \frac{7}{10} = 0.7$.

## La radice di una somma

Non esiste una regola simile per la somma. La @fig:sqr-sum-not confronta $\sqrt{9} + \sqrt{16}$ con $\sqrt{9 + 16}$. I quadrati di area 9 e 16 affiancati hanno lati $3 + 4 = 7$. Un quadrato di area $9 + 16 = 25$ ha lato 5. Quindi $\sqrt{9 + 16} = 5$, ma $\sqrt{9} + \sqrt{16} = 7$.

::: figure fig:sqr-sum-not {fig=s12-sqr-sum-not width=0.75}
(a) I quadrati di area 9 e 16 hanno lati 3 e 4, insieme 7. (b) Il quadrato di area 25 ha lato 5, che è minore di 7.
:::

::: pitfall pit:sqr-sum (La radice di una somma)
La radice di una somma non è la somma delle radici: $\sqrt{a + b}$ non è $\sqrt{a} + \sqrt{b}$. Basta un esempio per mostrare che una regola è falsa, e $\sqrt{9 + 16} = 5 \ne 7$ è un esempio. Ritroverai questo errore nel Capitolo 9, con i lati di un triangolo rettangolo (@pit:pyth-sum).
:::

## L'equazione x al quadrato uguale a c

Quali numeri $x$ soddisfano $x^2 = 4$? Lo fanno i numeri 2 e $-2$. La @fig:sqr-equation mostra il grafico di $y = x^2$ e una retta all'altezza $c$. Le soluzioni di $x^2 = c$ sono i punti dove la retta incontra la curva.

::: figure fig:sqr-equation {fig=s12-sqr-equation width=0.9}
(a) La retta $y = 4$ incontra la curva due volte, in $x = -2$ e $x = 2$. (b) La retta $y = 0$ la tocca una volta, in $x = 0$. (c) La retta $y = -1$ non la incontra.
:::

::: theorem thm:sqr-equation (L'equazione x al quadrato uguale a c)
1. Se $c > 0$, l'equazione $x^2 = c$ ha esattamente due soluzioni, $x = \sqrt{c}$ e $x = -\sqrt{c}$.
2. Se $c = 0$, ha esattamente una soluzione, $x = 0$.
3. Se $c < 0$, non ha soluzioni.
:::

::: proof
Sia $c \ge 0$. Se $x^2 = c$, allora per la @prop:sqr-root-abs, $|x| = \sqrt{x^2} = \sqrt{c}$. Quindi $x = \sqrt{c}$ oppure $x = -\sqrt{c}$. Entrambi i numeri sono soluzioni, perché $\left(\sqrt{c}\right)^2 = c$ e $\left(-\sqrt{c}\right)^2 = c$. Per $c > 0$ sono diversi, poiché $\sqrt{c} > 0$. Per $c = 0$ entrambi sono 0. Se $c < 0$, nessun numero ha quadrato $c$, per la @prop:sqr-square-nonneg.
:::

::: example ex:sqr-equation (Risolvi equazioni con un quadrato)
1. $x^2 = 81$ dà $x = 9$ oppure $x = -9$.
2. $2x^2 = 50$ dà $x^2 = 25$, quindi $x = 5$ oppure $x = -5$.
3. $x^2 + 7 = 3$ dà $x^2 = -4$. Non ci sono soluzioni.
4. Una tessera quadrata ha area $0.09\ \text{m}^2$. Il suo lato $s$ soddisfa $s^2 = 0.09$, quindi $s = 0.3$ oppure $s = -0.3$. Un lato non è negativo, quindi il lato è $0.3$ m, cioè 30 cm.
:::

::: check chk:sqr-rules
1. Calcola $\sqrt{25 \cdot 64}$ e $\sqrt{3} \cdot \sqrt{12}$.
2. Calcola $\sqrt{\frac{16}{81}}$ e $\sqrt{0.0025}$.
3. È vero che $\sqrt{36 + 64} = 6 + 8$? Calcola entrambi i membri.
4. Risolvi $x^2 = 121$, $x^2 = 0$ e $3x^2 = -12$.
:::
