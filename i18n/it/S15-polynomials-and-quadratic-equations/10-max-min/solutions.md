---
title: Soluzioni
source: content/S15-polynomials-and-quadratic-equations/10-max-min/solutions.md
source_hash: "beccd3fe"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mm-values
1. (a) $h = -5$; il valore minimo è $25 - 50 = -25$, per $x = -5$. (b) $h = 2$; il valore massimo è $-4 + 8 + 5 = 9$, per $x = 2$. (c) $h = \frac12$; il valore minimo è $\frac12 - 1 + 1 = \frac12$, per $x = \frac12$.
2. $a = -2 < 0$, quindi $f$ ha il valore massimo $7$, per $x = 0$, e nessun valore minimo.
3. Nessun $x$ soddisfa $x^2 + 1 = -1$. Il valore minimo deve essere un valore della funzione. È $1$, per $x = 0$.
4. $(x^2 - 3)^2 + 1 \ge 1$, con uguaglianza per $x = \pm\sqrt3$: il valore minimo è $1$. Per il secondo, $x^2 + 3 \ge 3$, quindi $(x^2 + 3)^2 + 1 \ge 10$, con uguaglianza per $x = 0$: il valore minimo è $10$.
:::

::: answer chk:mm-fences
1. Il quadrato di lato 7.5 cm, con area $56.25\ \text{cm}^2$.
2. $A = x(60 - 2x)$, con vertice in $x = 15$. L'area massima è $15 \cdot 30 = 450\ \text{m}^2$.
3. Poni $a = x$ e $b = \frac1x$ nella @prop:mm-mean: $\frac{x + \frac1x}{2} \ge \sqrt{1} = 1$. L'uguaglianza vale esattamente quando $x = \frac1x$, cioè quando $x = 1$.
4. $x^2 + (10 - x)^2 = 2x^2 - 20x + 100$, con vertice in $x = 5$. Il valore minimo è $50$.
:::

::: answer chk:mm-throws
1. $h = 15t - 5t^2$. Il punto più alto si ha per $t = 1.5$ s, con $h = \frac{225}{20} = 11.25$ m. La palla tocca terra quando $5t(3 - t) = 0$, cioè per $t = 3$ s.
2. $\frac{v^2}{20} = 45$ dà $v^2 = 900$, quindi $v = 30$ m/s.
3. Il punto più alto si ha per $t = 2$. L'istante $t = 1$ è 1 s prima del punto più alto, quindi la palla si trova di nuovo a 16.5 m di altezza 1 s dopo il punto più alto, per $t = 3$.
:::

::: answer chk:mm-best-price
1. $R = p(200 - 4p)$, con radici $0$ e $50$. Il prezzo ottimale è 25 monete, e l'incasso è $25 \cdot 100 = 2500$ monete.
2. Qui $c = 20$ e $\frac{N}{k} = 50$, quindi il prezzo ottimale è $\frac{20 + 50}{2} = 35$ monete. L'utile è $15 \cdot 60 = 900$ monete.
3. Con $n$ studenti in più l'incasso è $(20 + n)(30 - n)$, con radici $-20$ e $30$. Il vertice è in $n = 5$: 25 studenti, che pagano 25 monete ciascuno, danno 625 monete.
:::

::: answer chk:mm-interval
1. Qui $h = 1$, $f(1) = -4$. (a) $f(-2) = 5$ e $f(2) = -3$: il valore massimo è $5$, il minimo è $-4$. (b) Il vertice è a sinistra: il valore minimo è $f(2) = -3$, il massimo è $f(4) = 5$.
2. Il vertice $x = 3$ è a destra dell'intervallo, e $a < 0$, quindi la funzione cresce su di esso. Il valore massimo è $f(2) = 8$.
3. $d^2 = x^2 + (x + 2)^2 = 2x^2 + 4x + 4 = 2(x + 1)^2 + 2$. Il punto più vicino è $(-1, 1)$, alla distanza $\sqrt2$.
:::

## Esercizi

::: solution exr:mm-find
(a) Il valore minimo è $4$, per $x = -4$. (b) Il valore massimo è $8$, per $x = 3$. (c) Il valore minimo è $3 \cdot \frac{1}{36} - \frac16 = -\frac{1}{12}$, per $x = \frac16$. (d) Le radici sono $2$ e $-6$, quindi il vertice è in $x = -2$. Il valore massimo è $-(-4)(4) = 16$.
:::

::: solution exr:mm-which
(a) $x^2 \ge 0$, quindi $5 - x^2 \le 5$: il valore massimo è $5$, per $x = 0$. (b) Il valore minimo è $-1$, per $x = -3$. (c) Le radici sono $0$ e $8$, quindi il vertice è in $x = 4$: il valore minimo è $4 \cdot (-4) = -16$. (d) $4x - x^2 - 7 = -(x - 2)^2 - 3$: il valore massimo è $-3$, per $x = 2$.
:::

::: solution exr:mm-two-numbers
(a) $x(18 - x)$ ha radici $0$ e $18$, quindi il vertice è in $x = 9$. Il prodotto massimo è $81$, per $9$ e $9$.

(b) Chiama i numeri $x$ e $x - 8$. Il loro prodotto $x(x - 8)$ ha vertice in $x = 4$. Il prodotto minimo è $-16$, per i numeri $4$ e $-4$.
:::

::: solution exr:mm-ball
Per la @prop:mm-throw il punto più alto si ha per $t = 1.5$ s, con $h = 1 + \frac{225}{20} = 12.25$ m. La palla tocca terra quando $5t^2 - 15t - 1 = 0$. La radice positiva è $t = \frac{15 + \sqrt{245}}{10} = \frac{3}{2} + \frac{7\sqrt5}{10} \approx 3.07$ s.
:::

::: solution exr:mm-revenue
(a) $R = p(60 - p)$ ha vertice in $p = 30$. L'incasso massimo è $900$ monete.

(b) Per la @prop:mm-best-price il prezzo ottimale è $\frac{20 + 60}{2} = 40$ monete. L'utile è $(40 - 20)(60 - 40) = 400$ monete.
:::

::: solution exr:mm-interval
Qui $h = 3$ e $f(3) = -4$. (a) Il vertice è interno. Il valore minimo è $-4$. Gli estremi danno $f(0) = 5$ e $f(4) = -3$, quindi il valore massimo è $5$. (b) Il vertice è a sinistra. Il valore minimo è $f(4) = -3$, e il massimo è $f(7) = 12$. (c) Il vertice è a destra. Il valore minimo è $f(2) = -3$, e il massimo è $f(-1) = 12$.
:::

::: solution exr:mm-error
Il numero $2$ è il punto in cui si ha il massimo, non il valore massimo. Il valore massimo è $f(2) = -4 + 8 + 1 = 5$, e si ha per $x = 2$.
:::

::: solution exr:mm-three-pens
Sia $x$ la larghezza, con quattro recinzioni di questa lunghezza, e $y$ la lunghezza, con due recinzioni. Allora $4x + 2y = 80$, quindi $y = 40 - 2x$, con $0 < x < 20$. L'area $x(40 - 2x)$ ha vertice in $x = 10$. Il rettangolo è largo 10 m e lungo 20 m, con area $200\ \text{m}^2$.
:::

::: solution exr:mm-weighted-squares
Chiama i numeri $x$ e $10 - x$. Allora $x^2 + 3(10 - x)^2 = 4x^2 - 60x + 300$, con vertice in $x = 7.5$. Il valore minimo è $56.25 + 3 \cdot 6.25 = 75$, per i numeri $7.5$ e $2.5$.
:::

::: solution exr:mm-perimeter
(a) Per la @prop:mm-mean, $a + b \ge 2\sqrt{50} = 10\sqrt2$, con uguaglianza per il quadrato di lato $\sqrt{50} = 5\sqrt2$ cm. Il perimetro minimo è $20\sqrt2 \approx 28.3$ cm.

(b) Per la @prop:mm-mean con $a = x$ e $b = \frac4x$: $x + \frac4x \ge 2\sqrt4 = 4$. L'uguaglianza vale quando $x = \frac4x$, cioè quando $x = 2$.
:::

::: solution exr:mm-group-trip
Con $n$ persone in più l'incasso è $(40 + n)(200 - 4n) = 4(40 + n)(50 - n)$. Le radici sono $-40$ e $50$, quindi il vertice è in $n = 5$. Dunque 45 persone, che pagano 180 monete ciascuna, danno l'incasso massimo, $8100$ monete.
:::

::: solution exr:mm-triangle
(a) Con i cateti $x$ e $12 - x$, l'area è $\frac{x(12 - x)}{2}$, massima per $x = 6$: $18\ \text{cm}^2$.

(b) Il quadrato dell'ipotenusa è $x^2 + (12 - x)^2 = 2(x - 6)^2 + 72$. Il suo valore minimo è $72$, quindi l'ipotenusa minima è $\sqrt{72} = 6\sqrt2 \approx 8.49$ cm.
:::

::: solution exr:mm-nearest
Un punto della retta è $(x, x + 4)$. Il quadrato della sua distanza da $(2, 0)$ è $(x - 2)^2 + (x + 4)^2 = 2x^2 + 4x + 20 = 2(x + 1)^2 + 18$. Il punto più vicino è $(-1, 3)$, alla distanza $\sqrt{18} = 3\sqrt2$.
:::

::: solution exr:mm-euclid
(a) $x(s - x) = -x^2 + sx$ ha $a = -1 < 0$ e radici $0$ e $s$. Il suo valore massimo è in $x = \frac{s}{2}$, dove il rettangolo è il quadrato costruito sulla metà del segmento.

(b) $\frac{s^2}{4} - x(s - x) = x^2 - sx + \frac{s^2}{4} = \left(x - \frac{s}{2}\right)^2$.
:::

::: hint exr:mm-parameter
Il vertice è in $x = k$, e il valore minimo è $f(k) = -k^2 + k + 6$. (a) $k^2 - k - 6 = 0$ dà $k = 3$ oppure $k = -2$. (b) La funzione $-k^2 + k + 6$ di $k$ ha il suo valore massimo per $k = \frac12$. Il valore minimo di $f$ è allora $\frac{25}{4}$.
:::

::: hint exr:mm-half-half
Da $y = \frac{L - mx}{n}$ l'area è $\frac{x(L - mx)}{n}$, con radici $0$ e $\frac{L}{m}$. Il vertice è in $x = \frac{L}{2m}$, quindi $mx = \frac{L}{2}$ e $ny = L - mx = \frac{L}{2}$.
:::

::: hint exr:mm-rectangle-triangle
Poni l'angolo retto nell'origine e i cateti sugli assi. L'ipotenusa è la retta $y = 8 - \frac43 x$. L'area $x\left(8 - \frac43 x\right)$ ha radici $0$ e $6$, quindi è massima per $x = 3$, $y = 4$, con area $12\ \text{cm}^2$. Questa è metà dell'area del triangolo.
:::

::: hint exr:mm-interval-parameter
Il vertice è in $x = a$. Per il @thm:mm-interval: per $a < 0$ il valore minimo è $f(0) = 0$; per $0 \le a \le 2$ è $f(a) = -a^2$; per $a > 2$ è $f(2) = 4 - 4a$.
:::

::: hint exr:mm-quartic
(a) $t = (x - 1)^2 - 1 \ge -1$. (b) $t^2 - 2t$ ha vertice in $t = 1$, un valore ammissibile. Il valore minimo è $-1$, dove $x^2 - 2x = 1$, cioè per $x = 1 \pm \sqrt2$. (c) $t^2 + 4t$ ha vertice in $t = -2$, non ammissibile. Per $t \ge -1$ cresce, quindi il valore minimo è $1 - 4 = -3$, per $t = -1$, cioè per $x = 1$.
:::

::: hint exr:mm-cauchy
(a) $q(t) = (a^2 + b^2)t^2 - 2(ac + bd)t + (c^2 + d^2)$, e $a^2 + b^2 > 0$. (b) Una somma di quadrati non è mai negativa. Per il @thm:mm-quadratic-extreme il valore minimo di $q$ è $-\frac{D}{4(a^2 + b^2)}$, ed è almeno 0, quindi $D \le 0$. (c) $D = 4(ac + bd)^2 - 4(a^2 + b^2)(c^2 + d^2) \le 0$. (d) L'uguaglianza vale quando $D = 0$, cioè quando $q$ ha una radice $t_0$. Allora $at_0 = c$ e $bt_0 = d$: la coppia $(c, d)$ è un multiplo di $(a, b)$.
:::
