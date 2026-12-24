---
title: Soluzioni
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/solutions.md
source_hash: "0fe276c5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cs-square-equal
1. $x + 3 = \pm 4$, quindi $x = 1$ oppure $x = -7$. E $x = 5 \pm \sqrt{2}$.
2. $(x - 1)^2 = \frac{9}{4}$, quindi $x - 1 = \pm\frac{3}{2}$, e $x = \frac{5}{2}$ oppure $x = -\frac{1}{2}$.
3. (a) Una soluzione, $x = 7$. (b) Nessuna, perché $(x + 1)^2 = -3 < 0$. (c) Due, perché $(x + 1)^2 = 3 > 0$: $x = -1 \pm \sqrt{3}$.
4. La seconda soluzione. Da $x + 6 = \pm 5$ si ottiene $x = -1$ e $x = -11$.
:::

::: answer chk:cs-completing
1. (a) $(x + 6)^2 - 36$ (b) $(x - 2)^2 + 3$ (c) $\left(x + \frac{3}{2}\right)^2 - \frac{13}{4}$.
2. Aggiungi $(-7)^2 = 49$: $x^2 - 14x + 49 = (x - 7)^2$.
3. $x^2 + 8x + 16 = 36$, quindi $(x + 4)^2 = 36$, $x + 4 = \pm 6$, e $x = 2$ oppure $x = -10$.
4. Per $x = 1$ il membro di sinistra è $1 - 6 = -5$, mentre quello di destra è $25 - 36 = -11$. La parentesi deve contenere la metà di 6: $x^2 - 6x = (x - 3)^2 - 9$.
:::

::: answer chk:cs-leading
1. (a) $2(x + 2)^2 - 7$ (b) $-(x - 3)^2 + 9$ (c) $3\left(x - \frac{1}{2}\right)^2 + \frac{1}{4}$.
2. $h = -\frac{-20}{10} = 2$ e $k = 23 - \frac{400}{20} = 3$. Quindi $5x^2 - 20x + 23 = 5(x - 2)^2 + 3$.
3. Per $x = 0$ il polinomio vale 5, mentre $2(0 - 1)^2 + 4 = 6$. La forma corretta è $2(x - 1)^2 + 3$: il $-1$ dentro la parentesi diventa $-2$ fuori, e $5 - 2 = 3$.
4. $4\left(x + \frac{3}{2}\right)^2 = 4x^2 + 12x + 9$, quindi $c = 9$.
:::

::: answer chk:cs-solving
1. (a) $(x + 1)^2 = 9$, quindi $x = 2$ oppure $x = -4$. (b) $(x - 4)^2 = 3$, quindi $x = 4 \pm \sqrt{3}$. (c) $x^2 + 2x = \frac{1}{3}$, quindi $(x + 1)^2 = \frac{4}{3}$ e $x = -1 \pm \frac{2}{\sqrt{3}} = -1 \pm \frac{2\sqrt{3}}{3}$.
2. $x^2 + 4x + 9 = (x + 2)^2 + 5$, e $(x + 2)^2 + 5 \ge 5 > 0$. Quindi il membro di sinistra non è mai 0.
3. Siano i numeri $n$ e $n + 2$. Allora $n^2 + 2n = 143$, quindi $(n + 1)^2 = 144$ e $n + 1 = \pm 12$. I numeri sono 11 e 13, oppure $-13$ e $-11$.
4. Solo i passaggi non reversibili potrebbero introdurre una soluzione, come una moltiplicazione per 0 o l'elevazione al quadrato di entrambi i membri. Il metodo si limita ad aggiungere un numero a entrambi i membri o a dividere per $a \ne 0$, ed entrambi i passaggi sono invertibili.
:::

::: answer chk:cs-least-value
1. $x^2 - 10x + 30 = (x - 5)^2 + 5$. Il valore minimo è 5, per $x = 5$.
2. $-2x^2 + 8x + 1 = -2(x - 2)^2 + 9$. Il valore massimo è 9, per $x = 2$.
3. $x^2 - 6x + 10 = (x - 3)^2 + 1 \ge 1 > 0$.
4. Per la simmetria, $h$ è la media di 1 e 9, quindi $h = 5$. Poi $x^2 + bx + c = (x - 5)^2 + k$, quindi $b = -10$.
:::

## Esercizi

::: solution exr:cs-solve-square
(a) $x - 4 = \pm 5$, quindi $x = 9$ oppure $x = -1$. (b) $x = -1 \pm \sqrt{3}$. (c) $2x + 1 = \pm 3$, quindi $x = 1$ oppure $x = -2$. (d) Nessuna soluzione, perché un quadrato non è negativo. (e) $(x + 2)^2 = 4$, quindi $x = 0$ oppure $x = -4$. (f) Solo $x = \frac{1}{2}$.
:::

::: solution exr:cs-complete
(a) $(x + 2)^2 - 4$ (b) $(x - 6)^2 - 35$ (c) $\left(x + \frac{7}{2}\right)^2 - \frac{49}{4}$ (d) $\left(x - \frac{1}{2}\right)^2 - \frac{9}{4}$ (e) $\left(x + \frac{1}{3}\right)^2 - \frac{1}{9}$
:::

::: solution exr:cs-make-square
(a) 49: $(x + 7)^2$. (b) $\frac{81}{4}$: $\left(x - \frac{9}{2}\right)^2$. (c) $\frac{1}{4}$: $\left(y + \frac{1}{2}\right)^2$. (d) 9: $(2x + 3)^2$. (e) $b^2$: $(x + b)^2$.
:::

::: solution exr:cs-general
(a) $2(x - 2)^2 - 5$ (b) $-(x + 3)^2 + 10$ (c) $3(x + 1)^2 - 3$ (d) $5\left(x - \frac{1}{2}\right)^2 + \frac{3}{4}$
:::

::: solution exr:cs-solve
(a) $(x + 2)^2 = 9$, quindi $x = 1$ oppure $x = -5$. (b) $(x - 3)^2 = 2$, quindi $x = 3 \pm \sqrt{2}$. (c) $\left(x + \frac{3}{2}\right)^2 = \frac{13}{4}$, quindi $x = \frac{-3 \pm \sqrt{13}}{2}$. (d) $x^2 + 2x = \frac{3}{2}$, quindi $(x + 1)^2 = \frac{5}{2}$ e $x = -1 \pm \frac{\sqrt{10}}{2}$. (e) $(x + 1)^2 = -3$, quindi non esiste soluzione.
:::

::: solution exr:cs-least
(a) $(x + 3)^2 + 5$: il valore minimo è 5, per $x = -3$. (b) $\left(x - \frac{5}{2}\right)^2 - \frac{9}{4}$: il valore minimo è $-\frac{9}{4}$, per $x = \frac{5}{2}$. (c) $3(x - 2)^2 - 11$: il valore minimo è $-11$, per $x = 2$. (d) $-(x - 1)^2 + 4$: il valore massimo è 4, per $x = 1$.
:::

::: solution exr:cs-error
(a) Il numero 16 è stato aggiunto solo al membro di sinistra. Correzione: $(x + 4)^2 = 25$, quindi $x = 1$ oppure $x = -9$.

(b) Il 9 è stato sottratto al membro di destra; andrebbe aggiunto. Correzione: $(x - 3)^2 = 11$, quindi $x = 3 \pm \sqrt{11}$.

(c) Si perde la radice $x - 3 = -4$. Correzione: $x = 7$ oppure $x = -1$.

(d) Solo il membro di sinistra è stato diviso per 2. Correzione: $x^2 + 4x = 5$, quindi $(x + 2)^2 = 9$ e $x = 1$ oppure $x = -5$.
:::

::: solution exr:cs-khwarizmi
(a) $x^2 - 10x = -21$, quindi $x^2 - 10x + 25 = 4$ e $(x - 5)^2 = 4$. Quindi $x = 7$ oppure $x = 3$.

(b) $x^2 - 10x + 21 = (x - 3)(x - 7)$, con radici 3 e 7.

(c) Per $x < 0$ il membro di sinistra $x^2 + 21$ è positivo, mentre quello di destra $10x$ è negativo. Quindi non possono essere uguali.
:::

::: solution exr:cs-babylon
(a) La metà di 7 è $\frac{7}{2}$. Il suo quadrato $\frac{49}{4}$ è il termine da aggiungere, e sommando 60 si ha $\left(x + \frac{7}{2}\right)^2 = 60 + \frac{49}{4} = \frac{289}{4}$. La radice è $x + \frac{7}{2} = \frac{17}{2}$, e sottraendo $\frac{7}{2}$ si trova $x = 5$. La lunghezza è 12, e $5 \cdot 12 = 60$.

(b) Poniamo $w = \sqrt{\frac{b^2}{4} + c}$, così $w^2 = \frac{b^2}{4} + c$ e $x = w - \frac{b}{2}$. Allora $x^2 + bx = \left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4} = w^2 - \frac{b^2}{4} = c$. Inoltre $x > 0$, perché da $w^2 > \frac{b^2}{4}$ segue $w > \frac{b}{2}$ per la @prop:surd-increasing.
:::

::: solution exr:cs-frame
La foto con la cornice misura $(20 + 2x)$ cm per $(30 + 2x)$ cm, quindi $(20 + 2x)(30 + 2x) = 1200$. Sviluppiamo: $4x^2 + 100x + 600 = 1200$, quindi $x^2 + 25x = 150$. Completiamo il quadrato: $\left(x + \frac{25}{2}\right)^2 = 150 + \frac{625}{4} = \frac{1225}{4}$. Quindi $x + \frac{25}{2} = \pm\frac{35}{2}$, e $x = 5$ oppure $x = -30$. La cornice è larga 5 cm. Verifica: $30 \cdot 40 = 1200$.
:::

::: solution exr:cs-positive
(a) $(x - 1)^2 + 2 \ge 2$. (b) $4\left(x + \frac{1}{2}\right)^2 + 1 \ge 1$. (c) $-\left(x - \frac{1}{2}\right)^2 - \frac{3}{4} \le -\frac{3}{4}$.

(d) $x^2 + xy + y^2 = \left(x + \frac{y}{2}\right)^2 + \frac{3y^2}{4}$. Entrambi i termini sono almeno 0, quindi la loro somma è almeno 0. È uguale a 0 solo quando $y = 0$ e $x + \frac{y}{2} = 0$, cioè $x = y = 0$.
:::

::: solution exr:cs-which-k
(a) $(x + 3)^2 = 9 - k$. Due radici quando $k < 9$, una radice quando $k = 9$, nessuna radice quando $k > 9$.

(b) $\left(x + \frac{k}{2}\right)^2 = \frac{k^2}{4} - 4$. Due radici quando $k^2 > 16$, cioè $k > 4$ oppure $k < -4$. Una radice quando $k = 4$ oppure $k = -4$. Nessuna radice quando $-4 < k < 4$.
:::

::: solution exr:cs-two-letters
(a) $(x - 2)^2 + (y + 3)^2 = 0$. Entrambi i quadrati devono essere 0, quindi l'unica soluzione è $x = 2$, $y = -3$.

(b) $(x + 1)^2 - 1 + 2(y - 2)^2 - 8 + 1 = (x + 1)^2 + 2(y - 2)^2 - 8$. Il valore minimo è $-8$, per $x = -1$, $y = 2$.
:::

::: solution exr:cs-symmetry
(a) Per la simmetria, $h = \frac{1 + 7}{2} = 4$, e $h = -\frac{b}{2}$, quindi $b = -8$. Direttamente: $1 + b + c = 49 + 7b + c$ dà $6b = -48$.

(b) Le radici hanno lo stesso valore 0, quindi $h = \frac{-3 + 5}{2} = 1$. Allora $b = -2h = -2$, e $(x + 3)(x - 5) = x^2 - 2x - 15$ dà $c = -15$.

(c) Le radici sono 2 e 8, quindi $h = 5$. Il valore minimo è $(5 - 2)(5 - 8) = -9$.
:::

::: hint exr:cs-monic-formula
(a) Sottrai $q$ e aggiungi $\frac{p^2}{4}$ a entrambi i membri. (b) Usa la @prop:cs-shifted-square con $h = \frac{p}{2}$ e $k = \frac{p^2}{4} - q$. (c) $x = 3 \pm \sqrt{9 - 4} = 3 \pm \sqrt{5}$, e $x = -\frac{1}{2} \pm \sqrt{\frac{1}{4} + 3} = \frac{-1 \pm \sqrt{13}}{2}$.
:::

::: hint exr:cs-quartic
(a) $\left(x^2 + 1\right)^2 = x^4 + 2x^2 + 1$. (b) Una differenza di due quadrati: $\left(x^2 + 1 - x\right)\left(x^2 + 1 + x\right) = \left(x^2 - x + 1\right)\left(x^2 + x + 1\right)$. (c) $\left(x^2 + 3\right)^2 - 9x^2 = \left(x^2 - 3x + 3\right)\left(x^2 + 3x + 3\right)$. (d) Per $x = 10$: $10101 = 91 \cdot 111$.
:::

::: hint exr:cs-integer
$n^2 + 6n + 20 = (n + 3)^2 + 11$. Se questo numero è uguale a $m^2$ con $m \ge 0$, allora $\left(m - (n + 3)\right)\left(m + (n + 3)\right) = 11$. Poiché 11 è primo, i due fattori sono 1 e 11, oppure $-1$ e $-11$, in qualche ordine. Allora $n + 3 = \pm 5$. Quindi $n = 2$ oppure $n = -8$, e in entrambi i casi il valore è 36.
:::

::: hint exr:cs-cubic
(b) $(y - 2)^3 + 6(y - 2)^2 + 9(y - 2) + 1 = y^3 - 3y - 1$. (c) Il termine in $y^2$ di $(y + s)^3 + b(y + s)^2 + \dots$ è $(3s + b)y^2$, quindi $s = -\frac{b}{3}$. Il completamento del quadrato usa la traslazione $-\frac{b}{2}$ per eliminare il termine in $x$ da $x^2 + bx + c$.
:::

::: hint exr:cs-least-two
(a) $x^2 + (10 - x)^2 = 2(x - 5)^2 + 50$, quindi il valore minimo è 50, per $x = y = 5$. (b) Sviluppa entrambi i membri. (c) Poni $S = x + y$ nel punto (b): $x^2 + y^2 \ge \frac{S^2}{2}$. L'uguaglianza vale esattamente quando $x = \frac{S}{2}$, cioè quando $x = y$.
:::

::: hint exr:cs-continued
(a) $\left(x + \frac{1}{2}\right)^2 = \frac{5}{4}$, quindi $r = \frac{\sqrt{5} - 1}{2} \approx 0.618$. Da $r^2 + r = 1$ si ricava $r(1 + r) = 1$. (b) $\frac{1}{2}, \frac{2}{3}, \frac{3}{5}, \frac{5}{8}, \frac{8}{13}$, cioè 0.5, 0.667, 0.6, 0.625, 0.615: i valori si alternano ai due lati di $r$. I numeratori e i denominatori sono i numeri di Fibonacci. (c) $\frac{1}{1 + x_n} - \frac{1}{1 + r} = \frac{(1 + r) - (1 + x_n)}{(1 + x_n)(1 + r)}$. Tutti gli $x_n$ sono positivi, quindi $(1 + x_n)(1 + r) > 1 + r$, e $\frac{1}{1 + r} = r < 0.62$. (d) $\frac{1}{r} = \frac{2}{\sqrt{5} - 1} = \frac{2(\sqrt{5} + 1)}{4} = \frac{1 + \sqrt{5}}{2}$.
:::
