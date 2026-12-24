---
title: "Le formule di Viète"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/01-vieta-formulas.md
source_hash: "be40bd1e"
translator: agent
reviewed_by: ""
---

L'equazione $x^2 - 10x + 21 = 0$ ha per radici 3 e 7, perché $x^2 - 10x + 21 = (x - 3)(x - 7)$. La somma delle radici è $10$, cioè il coefficiente di $x$ con il segno cambiato. Il loro prodotto è $21$, cioè il termine noto. In questa sezione dimostriamo che ogni equazione di secondo grado con radici reali ha questa proprietà.

## Due radici, contate correttamente

Per il @thm:qf-discriminant, un'equazione $ax^2 + bx + c = 0$ con $a \ne 0$ e $D = b^2 - 4ac$ ha due radici distinte quando $D > 0$, una radice quando $D = 0$ e nessuna radice quando $D < 0$. Per parlare di somma e prodotto vogliamo due numeri in ogni caso in cui ci sono radici. Stabiliamo quindi una convenzione. Quando $D = 0$, l'unica radice $-\frac{b}{2a}$ è una radice doppia (@def:qf-double-root) e la contiamo due volte: diciamo che le radici sono $r = s = -\frac{b}{2a}$.

Con questa convenzione, un'equazione con $D \ge 0$ ha sempre due radici $r$ e $s$, e la formula risolutiva le dà tutte e due:
$$ r = \frac{-b + \sqrt{D}}{2a}, \qquad s = \frac{-b - \sqrt{D}}{2a}. $$
Quando $D = 0$ le due formule danno lo stesso numero.

## Le formule

::: theorem thm:vieta-formulas (Formule di Viète)
Sia $a \ne 0$ e sia $ax^2 + bx + c = 0$ un'equazione con discriminante $D = b^2 - 4ac \ge 0$ e radici $r$ e $s$ (una radice doppia contata due volte). Allora
$$ r + s = -\frac{b}{a}, \qquad rs = \frac{c}{a}. $$
:::

Queste sono le **formule di Viète**, dal nome di François Viète, avvocato francese del XVI secolo. Per un'equazione $x^2 + px + q = 0$ con coefficiente direttore 1, dicono che la somma delle radici è $-p$ e il prodotto delle radici è $q$.

::: proof
Poniamo $d = \sqrt{D}$. Per la formula risolutiva, $r = \frac{-b + d}{2a}$ e $s = \frac{-b - d}{2a}$. Allora
$$ r + s = \frac{(-b + d) + (-b - d)}{2a} = \frac{-2b}{2a} = -\frac{b}{a}. $$
Per il prodotto usiamo la differenza di quadrati (@thm:sp-difference-squares):
$$ rs = \frac{(-b + d)(-b - d)}{4a^2} = \frac{b^2 - d^2}{4a^2} = \frac{b^2 - (b^2 - 4ac)}{4a^2} = \frac{4ac}{4a^2} = \frac{c}{a}. $$
Qui $d^2 = D$ perché $D \ge 0$.
:::

La dimostrazione usa la formula risolutiva. Una seconda dimostrazione usa solo il fatto che $r$ e $s$ sono radici. Funziona quando le radici sono distinte.

::: proof (Seconda dimostrazione, per due radici diverse)
Sia $r \ne s$. Sono tutte e due radici, quindi
$$ ar^2 + br + c = 0 \quad \text{e} \quad as^2 + bs + c = 0. $$
Sottrai la seconda equazione dalla prima: $a(r^2 - s^2) + b(r - s) = 0$, dunque $(r - s)\big(a(r + s) + b\big) = 0$. Il fattore $r - s$ non è 0, quindi $a(r + s) + b = 0$ per la legge di annullamento del prodotto (@thm:zp-zero-product). Da qui $r + s = -\frac{b}{a}$. Ora $b = -a(r + s)$ e la prima equazione diventa
$$ c = -ar^2 - br = -ar^2 + a(r + s)r = ars. $$
Dunque $rs = \frac{c}{a}$.
:::

::: example ex:vieta-check
L'equazione $2x^2 - 7x + 3 = 0$ ha $D = 49 - 24 = 25$ e radici $\frac{7 \pm 5}{4}$, cioè $3$ e $\frac12$. Le formule di Viète prevedono la somma $-\frac{-7}{2} = \frac72$ e il prodotto $\frac32$. Infatti $3 + \frac12 = \frac72$ e $3 \cdot \frac12 = \frac32$.
:::

Le radici di $x^2 - 10x + 21 = 0$ mostrano le formule nel grafico (@fig:vieta-parabola). L'asse della parabola $y = x^2 - 10x + 21$ sta a metà tra le radici (@prop:par-factored-axis), in $x = \frac{r + s}{2} = 5$, cioè la metà della somma. Il vertice si trova all'altezza $21 - 25 = -4$.

::: figure fig:vieta-parabola {fig=s15-vieta-parabola width=0.8}
La parabola $y = x^2 - 10x + 21$ incontra l'asse $x$ nelle radici 3 e 7. Il suo asse è $x = 5$, la metà della somma delle radici, e ogni radice dista 2 dall'asse.
:::

::: pitfall pit:vieta-no-roots (Formule senza radici)
Le formule di Viète richiedono radici reali. L'equazione $x^2 + x + 1 = 0$ ha $D = 1 - 4 = -3 < 0$, quindi non ha radici. I numeri $-1$ e $1$ non sono «la somma e il prodotto delle sue radici». Calcola il discriminante prima di usare le formule.
:::

## La forma scomposta

Nel Capitolo 6 abbiamo costruito un'equazione a partire da radici assegnate (@prop:zp-given-roots). Ora facciamo il percorso inverso: scomponiamo un polinomio a partire dalle sue radici.

::: theorem thm:vieta-factor (Scomposizione con le radici)
Sia $a \ne 0$ e $D = b^2 - 4ac \ge 0$, e siano $r$ e $s$ le radici di $ax^2 + bx + c = 0$ (una radice doppia contata due volte). Allora per ogni numero $x$
$$ ax^2 + bx + c = a(x - r)(x - s). $$
:::

::: proof
Per il @thm:vieta-formulas si ha $b = -a(r + s)$ e $c = ars$. Quindi
$$ ax^2 + bx + c = ax^2 - a(r + s)x + ars = a\big(x^2 - (r + s)x + rs\big) = a(x - r)(x - s). $$
L'ultimo passaggio è lo sviluppo $(x - r)(x - s) = x^2 - rx - sx + rs$.
:::

Il teorema trasforma ogni polinomio di secondo grado con $D \ge 0$ in un prodotto di fattori di primo grado, anche quando le radici non sono numeri interi.

::: example ex:vieta-factor
(a) Scomponi $6x^2 - x - 15$. Qui $D = 1 + 360 = 361 = 19^2$ e le radici sono $\frac{1 \pm 19}{12}$, cioè $\frac53$ e $-\frac32$. Per il @thm:vieta-factor,
$$ 6x^2 - x - 15 = 6\left(x - \frac53\right)\left(x + \frac32\right) = 3\left(x - \frac53\right) \cdot 2\left(x + \frac32\right) = (3x - 5)(2x + 3). $$
(b) Scomponi $x^2 - 4x + 1$. Il discriminante ridotto è $D' = 4 - 1 = 3$ e le radici sono $2 \pm \sqrt3$. Quindi $x^2 - 4x + 1 = (x - 2 - \sqrt3)(x - 2 + \sqrt3)$.
:::

Quando $D < 0$ una scomposizione con numeri reali è impossibile. Supponi che $ax^2 + bx + c = a(x - r)(x - s)$ per numeri reali $r$ e $s$. Allora $x = r$ annulla il membro di destra, quindi $r$ è una radice. Ma con $D < 0$ non c'è nessuna radice. Perciò, per esempio, $x^2 + x + 1$ non è il prodotto di due fattori di primo grado a coefficienti reali.

::: example ex:vieta-other-root
Il numero $-2$ è una radice di $3x^2 + 5x - 2 = 0$, perché $12 - 10 - 2 = 0$. Trova l'altra radice senza usare la formula.

Il prodotto delle radici è $\frac{c}{a} = -\frac23$. Quindi l'altra radice è $s = -\frac23 \div (-2) = \frac13$. Verifica con la somma: $-2 + \frac13 = -\frac53 = -\frac{b}{a}$.
:::

::: check chk:vieta-formulas
1. Trova la somma e il prodotto delle radici, dopo aver controllato il discriminante: (a) $x^2 - 9x + 14 = 0$ (b) $4x^2 + 4x - 3 = 0$ (c) $x^2 - 2x + 5 = 0$.
2. Il numero 5 è una radice di $x^2 - 3x - 10 = 0$. Trova l'altra radice con le formule di Viète.
3. Scomponi $2x^2 - 3x - 2$ con le sue radici.
4. Dimostra che $x^2 - 6x + 7 = (x - 3 - \sqrt2)(x - 3 + \sqrt2)$.
:::
