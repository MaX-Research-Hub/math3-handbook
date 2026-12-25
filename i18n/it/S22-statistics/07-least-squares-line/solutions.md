---
title: Soluzioni
source: content/S22-statistics/07-least-squares-line/solutions.md
source_hash: "5a59b935"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lsl-residuals
I valori previsti sono 1, 2, 3, 4, quindi i residui sono $0, 1, -1, 2$ e la somma dei quadrati dei residui è $0 + 1 + 1 + 4 = 6$. La migliore retta orizzontale è $y = \bar{y} = 3$. I suoi residui sono $-2, 0, -1, 3$, con somma dei quadrati $4 + 0 + 1 + 9 = 14$.
:::

::: answer chk:lsl-line
La pendenza è $b = 0.5 \cdot \frac{10}{8} = 0.625$ kg per cm, e $a = 65 - 0.625 \cdot 170 = -41.25$. La retta è $\hat{y} = -41.25 + 0.625x$. Per 180 cm prevede $-41.25 + 112.5 = 71.25$ kg.
:::

::: answer chk:lsl-regression
(a) Il punteggio z è 2, quindi il punteggio z previsto è $0.5 \cdot 2 = 1$, cioè 70 punti. (b) Il punteggio z è $-1.5$, il punteggio z previsto è $-0.75$, cioè 52.5 punti. (c) Per la @prop:crr-swap e la retta per prevedere il primo test, anche il primo punteggio previsto è 70, non 80.
:::

::: answer chk:lsl-fit
(a) $r^2 = 0.64$, quindi il 64%. (b) $\sigma_e = 15\sqrt{1 - 0.64} = 15 \cdot 0.6 = 9$. (c) Gli errori della retta crescono con $x$. Le previsioni per $x$ grandi sono meno sicure di quanto suggerisca il singolo numero $\sigma_e$.
:::

::: answer chk:lsl-predict
(a) $-67.2 + 7.25 \cdot 26 = 121.3$, circa 121 bibite. (b) No: 15 gradi è fuori dall'intervallo da 22 a 35 dei dati, quindi è un'estrapolazione. (c) La retta per prevedere la temperatura dal numero di bibite, non la retta dei bibite risolta rispetto a $x$.
:::

## Esercizi

::: solution exr:lsl-from-summary
$b = -0.6 \cdot \frac{6}{4} = -0.9$ e $a = 50 - (-0.9) \cdot 20 = 68$. La retta è $\hat{y} = 68 - 0.9x$, e per $x = 25$ prevede $68 - 22.5 = 45.5$.
:::

::: solution exr:lsl-residuals-small
I valori previsti sono 2.5, 4, 5.5, 7. I residui sono $0.5, 1, -1.5, 1$, e la somma dei quadrati dei residui è $0.25 + 1 + 2.25 + 1 = 4.5$.
:::

::: solution exr:lsl-z
(a) $0.7 \cdot (-1.5) = -1.05$. (b) $0.7 \cdot 2 = 1.4$. (c) 0: un punto con $x$ uguale alla media viene previsto con $y$ uguale alla media.
:::

::: solution exr:lsl-share
(a) $r^2 = 0.09$ e $\sqrt{0.91} = 0.95$. (b) $r^2 = 0.81$ e $\sqrt{0.19} = 0.44$. (c) $r^2 = 0.49$ e $\sqrt{0.51} = 0.71$. Il segno di $r$ non gioca alcun ruolo.
:::

::: solution exr:lsl-extrapolate
(b) e (d) sono estrapolazioni: cadono fuori dall'intervallo da 0 a 12 mesi. (a) e (c) cadono dentro.
:::

::: solution exr:lsl-pattern
(a) Una retta è una buona forma. (b) La relazione è curva, quindi una curva si adatta meglio di una retta. (c) La dispersione attorno alla retta cresce con $x$, quindi le previsioni per $x$ grandi sono meno sicure.
:::

::: solution exr:lsl-four-points
Le medie sono $\bar{x} = 2.5$ e $\bar{y} = 5$. Gli scarti sono $-1.5, -0.5, 0.5, 1.5$ e $-2, 0, -1, 3$. I prodotti danno $3 + 0 - 0.5 + 4.5 = 7$, e i quadrati degli scarti di $x$ danno 5. Quindi $b = \frac{7}{5} = 1.4$ e $a = 5 - 1.4 \cdot 2.5 = 1.5$. La retta è $y = 1.5 + 1.4x$. I suoi residui sono $0.1, 0.7, -1.7, 0.9$, con somma dei quadrati $0.01 + 0.49 + 2.89 + 0.81 = 4.2 < 4.5$.
:::

::: solution exr:lsl-five
Dalla soluzione dell'@exr:crr-five, $\sum (x_i - \bar{x})(y_i - \bar{y}) = -34$ e $\sum (x_i - \bar{x})^2 = 40$. Quindi $b = -0.85$ e $a = 6 + 0.85 \cdot 6 = 11.1$. La retta è $y = 11.1 - 0.85x$. I residui sono $-0.4, -0.7, 2, -0.3, -0.6$. La loro somma è 0, e la somma dei quadrati dei residui è $0.16 + 0.49 + 4 + 0.09 + 0.36 = 5.1$. Inoltre $r^2 = 0.922^2 = 0.85$, e $n\sigma_y^2 (1 - r^2) = 34 \cdot 0.15 = 5.1$. La somma $\sum (x_i - \bar{x}) e_i = 1.6 + 1.4 + 0 - 0.6 - 2.4 = 0$.
:::

::: solution exr:lsl-check-data
Qui $\sigma_x = \sqrt{5}$ e $\sigma_y = \frac{\sqrt{5}}{2}$, quindi $b = -0.8 \cdot \frac{1}{2} = -0.4$ e $a = 2.5 + 0.4 \cdot 4 = 4.1$. La retta è $y = 4.1 - 0.4x$.
:::

::: solution exr:lsl-fahrenheit
Da $t = 1.8x + 32$ si ricava $x = \frac{t - 32}{1.8}$. Quindi $y = a + \frac{b}{1.8}(t - 32) = \left(a - \frac{32b}{1.8}\right) + \frac{b}{1.8} t$. La pendenza è $\frac{7.2455}{1.8} = 4.03$ bibite per grado Fahrenheit, e l'intercetta è $-67.16 - 128.81 = -195.97$.
:::

::: solution exr:lsl-study-back
La pendenza è $r \frac{\sigma_x}{\sigma_y} = 0.9 \cdot \frac{\sqrt{2}}{5\sqrt{2}} = 0.18$. La retta è $\hat{x} = 3 + 0.18(y - 60)$. Per 70 punti prevede $3 + 1.8 = 4.8$ ore. Risolvendo $70 = 46.5 + 4.5x$ si ottiene $x = 5.22$, più lontano dalla media 3.
:::

::: solution exr:lsl-slope-sums
Per il @thm:lsl-line e la @prop:crr-formula, $b = r \frac{\sigma_y}{\sigma_x} = \frac{\frac{1}{n}\sum x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y} \cdot \frac{\sigma_y}{\sigma_x}$, che è la formula. Per i quattro punti, $\sum x_i y_i = 3 + 10 + 12 + 32 = 57$, quindi $b = \frac{14.25 - 12.5}{1.25} = 1.4$.
:::

::: solution exr:lsl-add-trend
Per l'@exr:lsl-slope-sums, la nuova pendenza è $\frac{\frac{1}{n} \sum x_i (y_i + k x_i) - \bar{x}(\bar{y} + k\bar{x})}{\sigma_x^2}$. Il numeratore è $\left(\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}\right) + k\left(\frac{1}{n}\sum x_i^2 - \bar{x}^2\right)$. La seconda parentesi è $\sigma_x^2$, per la @prop:crr-formula con $y = x$ e la @prop:crr-swap, oppure direttamente. Quindi la nuova pendenza è $b + k$.
:::

::: solution exr:lsl-product
$b_1 = r \frac{\sigma_y}{\sigma_x}$ e $b_2 = r \frac{\sigma_x}{\sigma_y}$, quindi $b_1 b_2 = r^2$.
:::

::: solution exr:lsl-tests-80
Con la retta: $23.3 + 0.614 \cdot 80 = 72.4$. Con i punteggi z: $z_x = \frac{80 - 59.7}{9.76} = 2.08$, quindi il punteggio z previsto è $0.605 \cdot 2.08 = 1.26$, e il punteggio è $59.95 + 1.26 \cdot 9.91 = 72.4$.
:::

::: hint exr:lsl-median
Distingui gli intervalli $c \le 1$, $1 \le c \le 2$, $2 \le c \le 10$ e $c \ge 10$. Su ciascuno, $T$ è una funzione lineare di $c$: per esempio $T(c) = 11 - c$ per $1 \le c \le 2$ e $T(c) = c + 7$ per $2 \le c \le 10$. Quindi $T$ decresce fino a 2 e cresce dopo. $T(2) = 9$, mentre la media $\frac{13}{3}$ dà $T = \frac{34}{3} = 11.3$.
:::

::: hint exr:lsl-origin
La somma è $\sum (y_i - b x_i)^2 = b^2 \sum x_i^2 - 2b \sum x_i y_i + \sum y_i^2$, un polinomio di secondo grado in $b$ con coefficiente direttore positivo. Completa il quadrato, oppure usa il @thm:mm-quadratic-extreme. Per i cinque alunni, $b = \frac{945}{55} = 17.2$.
:::

::: hint exr:lsl-orthogonal
Scrivi $\hat{y}_i = \bar{y} + b(x_i - \bar{x})$. Allora $\sum \hat{y}_i e_i = \bar{y} \sum e_i + b \sum (x_i - \bar{x}) e_i$. Entrambe le somme sono 0 per il @thm:lsl-residuals.
:::

::: hint exr:lsl-mean-point
Per la dimostrazione del @thm:lsl-line, $Q(b) - Q(b^*) = n\sigma_x^2 (b - b^*)^2$. Nella @fig:lsl-slope, $n\sigma_x^2 = 10$ e $b^* = 4.5$, quindi la retta di pendenza 2 ha somma dei quadrati dei residui $47.5 + 10 \cdot 6.25 = 110$.
:::

::: hint exr:lsl-galton
La pendenza è $r$ volte la deviazione standard dei figli divisa per la deviazione standard della media dei genitori: $\frac{2}{3} = r \cdot \frac{\sigma}{\sigma / \sqrt{2}} = r\sqrt{2}$. Quindi $r = \frac{2}{3\sqrt{2}} = 0.47$. Per la dispersione, usa la @prop:lsl-split: le previsioni hanno varianza $r^2 \sigma^2$, e i residui aggiungono la varianza $(1 - r^2)\sigma^2$.
:::
