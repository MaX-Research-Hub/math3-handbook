---
title: Soluzioni
source: content/S17-functions-and-graphs/04-absolute-value-functions/solutions.md
source_hash: "78ed000b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:abs-distance
1. $|2x + 5| = 2x + 5$ se $x \ge -\frac52$, e $|2x + 5| = -2x - 5$ se $x < -\frac52$.
2. $|-3.5 - 2| = 5.5$ e $|-7 - (-12)| = 5$.
3. $|t - (-2)| \le 4$, cioè $|t + 2| \le 4$.
4. $a = 3$ e $b = -1$ danno $|a + b| = 2 < 4$. $a = 2$ e $b = 5$ danno $|a + b| = 7 = |a| + |b|$.
:::

::: answer chk:abs-graphs
1. $3|x + 2| - 6 = 3|x - (-2)| - 6$: lo spigolo è $(-2, -6)$, la V si apre verso l'alto e le pendenze sono 3 e $-3$. Le radici risolvono $|x + 2| = 2$, quindi $x = 0$ oppure $x = -4$.
2. $|4 - 2x| = |-2(x - 2)| = 2|x - 2|$, quindi $y = 2|x - 2| + 1$.
3. $y = |x^2 - 1|$ riflette verso l'alto l'arco di $x^2 - 1$ tra $-1$ e 1; le radici sono $\pm 1$ e il massimo locale è $(0, 1)$. La funzione $x^2 - 2|x|$ è pari; per $x \ge 0$ è $x^2 - 2x = x(x - 2)$. Le radici sono 0 e $\pm 2$, e i punti di minimo sono $(\pm 1, -1)$.
4. $y = a|x - 2| + 5$ con $a \cdot 2 + 5 = 1$, quindi $a = -2$ e $y = -2|x - 2| + 5$.
:::

::: answer chk:abs-equations
1. $3x + 1 = 8$ oppure $3x + 1 = -8$, quindi $x = \frac73$ oppure $x = -3$. L'equazione $|3x + 1| = -8$ non ha soluzioni.
2. $-7 \le 2x - 3 \le 7$ dà $[-2, 5]$. $x + 4 < -1$ oppure $x + 4 > 1$ dà $(-\infty, -5) \cup (-3, \infty)$.
3. $2x - 1 = x + 5$ dà $x = 6$; $2x - 1 = -(x + 5)$ dà $x = -\frac43$. Entrambi funzionano.
4. Per $x \ge -1$: $x + 1 = 3x - 5$, quindi $x = 3$, che è nell'intervallo. Per $x < -1$: $-x - 1 = 3x - 5$, quindi $x = 1$, che non è nell'intervallo. La soluzione è $x = 3$. Verifica: $|4| = 4 = 9 - 5$.
:::

::: answer chk:abs-pieces
1. $f(-1) = 4$, $f(1) = 2$ e $f(2) = 5$. Il ramo sinistro dà 2 in $x = 1$, e il ramo destro si avvicina a $1 + 1 = 2$. Quindi i rami si uniscono in $(1, 2)$.
2. $10 + 0.2(m - 100) = 25$ dà $m - 100 = 75$, quindi $m = 175$ minuti.
3. Per $x < -1$: $(-x - 1) - 2(1 - x) = x - 3$. Per $-1 \le x \le 1$: $(x + 1) - 2(1 - x) = 3x - 1$. Per $x > 1$: $(x + 1) - 2(x - 1) = -x + 3$.
4. $\min(x, 4) = \frac{x + 4 - |x - 4|}{2}$.
:::

::: answer chk:abs-steps
1. 7, $-1$, $-6$, 8 e 0.
2. $\lfloor x \rfloor = -2$ esattamente quando $-2 \le x < -1$. $\lfloor 3x \rfloor = 4$ esattamente quando $4 \le 3x < 5$, cioè $\frac43 \le x < \frac53$.
3. $\left\lfloor \frac{250}{6} \right\rfloor = 41$, poiché $6 \cdot 41 = 246$ e $6 \cdot 42 = 252$.
4. $5.25 - 5 = 0.25$, $-5.25 - (-6) = 0.75$, e $\frac{17}{3} - 5 = \frac23$.
:::

## Esercizi

::: solution exr:abs-evaluate
(a) 7 (b) 5 (c) 10 (d) $\pi - 2$, poiché $2 - \pi < 0$ (e) $3 - 5 = -2$ (f) $|2| = 2$
:::

::: solution exr:abs-without-bars
$|x + 3| = x + 3$ se $x \ge -3$, e $-x - 3$ se $x < -3$. $|5 - 2x| = 5 - 2x$ se $x \le \frac52$, e $2x - 5$ se $x > \frac52$.
:::

::: solution exr:abs-sentences
(a) $|x - 7| = 4$ (b) $|x + 3| < 1$ (c) $|x - 0.5| \ge 2$
:::

::: solution exr:abs-corners
(a) Spigolo $(-4, 0)$, verso l'alto, immagine $[0, \infty)$. (b) Spigolo $(1, 3)$, verso il basso, immagine $(-\infty, 3]$. (c) Spigolo $(0, -5)$, verso l'alto, immagine $[-5, \infty)$. (d) $|3x - 6| = 3|x - 2|$: spigolo $(2, 0)$, verso l'alto con pendenze $\pm 3$, immagine $[0, \infty)$.
:::

::: solution exr:abs-basic-solve
(a) $x = 3$ oppure $x = 7$. (b) $-3 \le x + 2 \le 3$, quindi $-5 \le x \le 1$. (c) $2x < -6$ oppure $2x > 6$, quindi $x < -3$ oppure $x > 3$. (d) $x = 1$. (e) Nessuna soluzione, poiché $|x| \ge 0$.
:::

::: solution exr:abs-floor-values
$\lfloor 2.5 \rfloor = 2$, $\lfloor -2.5 \rfloor = -3$, $\lfloor -0.01 \rfloor = -1$, $\lfloor \sqrt{10} \rfloor = 3$ poiché $9 \le 10 < 16$, $\lceil -1.5 \rceil = -1$ e $\lceil 4 \rceil = 4$.
:::

::: solution exr:abs-solve-cases
(a) Per $x \ge 3$: $x - 3 = 2x$ dà $x = -3$, che non è nell'intervallo. Per $x < 3$: $3 - x = 2x$ dà $x = 1$, che è nell'intervallo. Verifica: $|1 - 3| = 2 = 2 \cdot 1$. La soluzione è $x = 1$.

(b) Per $x \ge -\frac12$: $2x + 1 = x + 5$ dà $x = 4$, che è nell'intervallo. Per $x < -\frac12$: $-2x - 1 = x + 5$ dà $x = -2$, che è nell'intervallo. Verifica: $|9| = 9 = 4 + 5$ e $|-3| = 3 = -2 + 5$. Le soluzioni sono 4 e $-2$.
:::

::: solution exr:abs-closer
Con le distanze: $x$ è più vicino a 2 che a $-4$. Il punto medio tra 2 e $-4$ è $-1$, quindi le soluzioni sono $x > -1$.

Con i quadrati: entrambi i membri sono positivi o nulli, quindi la disuguaglianza vale esattamente quando $(x - 2)^2 < (x + 4)^2$. Questo equivale a $x^2 - 4x + 4 < x^2 + 8x + 16$, cioè $-12 < 12x$, ovvero $x > -1$.
:::

::: solution exr:abs-sum-graph
(a) Per $x < 0$: $f(x) = -2x + 4$. Per $0 \le x \le 4$: $f(x) = 4$. Per $x > 4$: $f(x) = 2x - 4$. Il grafico decresce con pendenza $-2$, è piatto all'altezza 4 su $[0, 4]$, e cresce con pendenza 2.

(b) $f(x) = 6$: $-2x + 4 = 6$ dà $x = -1$, e $2x - 4 = 6$ dà $x = 5$. $f(x) = 4$ vale per ogni $x$ in $[0, 4]$. $f(x) = 3$ non ha soluzioni, poiché il valore minimo di $f$ è 4.
:::

::: solution exr:abs-three-pieces
(a) $f(-3) = 0$, $f(-1) = 2$, $f(0) = 1$, $f(1) = 2$ e $f(3) = -2$.

(b) Il ramo sinistro è una semiretta che si avvicina a $(-1, 2)$. Il ramo centrale è un arco di parabola da $(-1, 2)$ fino a $(0, 1)$ e poi fino a $(1, 2)$. Il ramo destro è una semiretta da $(1, 2)$ verso il basso. In $x = -1$ il ramo sinistro si avvicina a $-1 + 3 = 2 = f(-1)$, e in $x = 1$ il ramo destro si avvicina a $4 - 2 = 2 = f(1)$. Quindi i rami si uniscono.

(c) Il ramo sinistro dà tutti i valori minori di 2, il ramo centrale i valori in $[1, 2]$, e il ramo destro tutti i valori minori di 2. L'immagine è $(-\infty, 2]$.
:::

::: solution exr:abs-find-v
Lo spigolo dà $h = -1$ e $k = 3$. Poi $a|1 + 1| + 3 = -1$ dà $2a = -4$, quindi $a = -2$ e $y = -2|x + 1| + 3$. Le radici risolvono $|x + 1| = \frac32$, quindi $x = \frac12$ oppure $x = -\frac52$.
:::

::: solution exr:abs-fold-ex
$x^2 - 2x - 3 = (x - 3)(x + 1)$ è negativa tra $-1$ e 3, con valore minimo $-4$ in $x = 1$. Il grafico di $|x^2 - 2x - 3|$ ha radici in $-1$ e 3, uno spigolo in ciascuna, e il massimo locale $(1, 4)$.

La funzione $x^2 - 2|x| - 3$ è pari. Per $x \ge 0$ è $(x - 3)(x + 1)$, con radice 3 e punto di minimo $(1, -4)$. Quindi le radici sono $\pm 3$, i punti di minimo sono $(\pm 1, -4)$ e il grafico interseca l'asse $y$ in $-3$ con uno spigolo in quel punto.
:::

::: solution exr:abs-floor-eq
(a) $3 \le \frac x2 < 4$, quindi $6 \le x < 8$. (b) $4 \le x + \frac12 < 5$, quindi $3.5 \le x < 4.5$. (c) $\lfloor x \rfloor = 2$ oppure $\lfloor x \rfloor = -2$, quindi $2 \le x < 3$ oppure $-2 \le x < -1$.
:::

::: solution exr:abs-parking
(a) $P(0.5) = 3$, $P(2) = 6$, $P(2.1) = 9$, $P(4.5) = \min(15, 15) = 15$ e $P(10) = \min(30, 15) = 15$.

(b) $P(t) = \min(3\lceil t \rceil, 15)$. Il costo è 15 esattamente quando $3\lceil t \rceil \ge 15$, cioè $\lceil t \rceil \ge 5$, il che significa $t > 4$.

(c) Il grafico ha gradini alle altezze 3, 6, 9 e 12 su $(0, 1]$, $(1, 2]$, $(2, 3]$ e $(3, 4]$, e all'altezza 15 su $(4, 6]$. Ogni gradino ha un punto vuoto all'estremo sinistro e un punto pieno all'estremo destro.
:::

::: hint exr:abs-reverse
Scrivi $a = (a - b) + b$ e usa il @thm:abs-triangle per ottenere $|a| - |b| \le |a - b|$. Scambia $a$ e $b$, e usa la @prop:abs-basic con $\le$. Per l'immagine, prendi $a = x$ e $b = x - 2$.
:::

::: hint exr:abs-ceiling
(a) Poni $n = -\lfloor -x \rfloor$. Da $\lfloor -x \rfloor \le -x < \lfloor -x \rfloor + 1$ si ottiene $n - 1 < x \le n$. Quindi $n$ è un intero maggiore o uguale a $x$, e nessun intero più piccolo lo è. (b) Qui $\lfloor x \rfloor < x < \lfloor x \rfloor + 1$.
:::

::: hint exr:abs-min-sum
A tratti: $9 - 3x$ per $x < 1$, $7 - x$ su $[1, 2]$, $x + 3$ su $[2, 6]$, e $3x - 9$ per $x > 6$. Con la disuguaglianza triangolare: $|x - 1| + |x - 6| \ge |(x - 1) - (x - 6)| = 5$, e $|x - 2| \ge 0$. Il valore minimo è 5, raggiunto solo in $x = 2$.
:::

::: hint exr:abs-hermite
Poni $n = \lfloor x \rfloor$ e $x = n + r$ con $0 \le r < 1$. Tratta i casi $r < \frac12$ e $r \ge \frac12$. Nel primo caso entrambi i membri sono $2n$, nel secondo entrambi sono $2n + 1$.
:::

::: hint exr:abs-write-abs
Elimina le barre sulle parti in cui i punti di rottura dividono la retta: $0$ e 2 in (a), e $-1$, 0 e 1 in (b). In (b) puoi anche usare il fatto ched entrambi i membri sono pari e verificare solo per $x \ge 0$.
:::

::: hint exr:abs-gauss
(a) $\left\lfloor \frac{100}{2^k} \right\rfloor$ conta i numeri fino a 100 che sono multipli di $2^k$ (@ex:abs-floor-count). Un numero con esattamente $j$ fattori 2 viene contato per $k = 1, \dots, j$, quindi $j$ volte. La somma è $50 + 25 + 12 + 6 + 3 + 1 = 97$. (b) Uno zero finale richiede un fattore 2 e un fattore 5. I fattori 5 sono $20 + 4 = 24$, meno di 97, quindi ci sono 24 zeri. (c) Poni $m = \lfloor x \rfloor$ e $q = \left\lfloor \frac mn \right\rfloor$. Allora $qn \le m \le (q + 1)n - 1$, poiché $m$ è un intero. Quindi $qn \le x < m + 1 \le (q + 1)n$.
:::
