---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/03-dot-product/solutions.md
source_hash: "3cd6e578"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dot-work
1. $8 - 18 = -10$ e $2 - 15 = -13$.
2. Il primo è un numero: un prodotto di due numeri. Il secondo non ha senso: $\mathbf{v} \cdot \mathbf{w}$ è un numero, e a un numero non si può sommare il vettore $\mathbf{u}$.
3. $(6, 8) \cdot (3, 0) = 18$ J.
:::

::: answer chk:dot-rules
1. $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 4 + 6 + 25 = 35$ e $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = 4 - 25 = -21$.
2. $2\,\mathbf{u} \cdot \mathbf{w} - \mathbf{v} \cdot \mathbf{w}$.
3. Serve $w_1 + w_2 = 5$, per esempio $\mathbf{w} = (5, 0)$ oppure $(2, 3)$.
:::

::: answer chk:dot-angle
1. $\cos\theta = -1/\sqrt{2}$, quindi $\theta = 135^\circ$.
2. $3k - 12 = 0$, quindi $k = 4$.
3. $5 - 6 = -1 < 0$, quindi l'angolo è ottuso.
4. $(5, 2)$.
:::

::: answer chk:dot-projection
1. $\mathbf{u} \cdot \mathbf{v} = 6$ e $\mathbf{v} \cdot \mathbf{v} = 2$, quindi la proiezione è $3(1, 1) = (3, 3)$.
2. $(5, 0)$ e $(0, -3)$.
3. In verso opposto a $\mathbf{v}$: il numero davanti a $\mathbf{v}$ nell'@eq:dot-projection è negativo.
:::

## Esercizi

::: solution exr:dot-compute
(a) $8 - 3 = 5$. (b) $-5 + 5 = 0$. (c) $0 - 14 = -14$. (d) $9 + 16 = 25 = \lVert (3, 4) \rVert^2$.
:::

::: solution exr:dot-number-or-vector
(a) Un numero: $3 - 2 = 1$.

(b) Un vettore: $1 \cdot (2, 2) = (2, 2)$.

(c) Non ha senso: $\mathbf{v} \cdot \mathbf{w}$ è un numero, e $\mathbf{u}$ non può avere un prodotto scalare con un numero.

(d) Non ha senso: il numero $\mathbf{u} \cdot \mathbf{v}$ non si può sommare al vettore $\mathbf{w}$.

(e) Un numero: $(4, 1) \cdot (2, 2) = 10$.

(f) Un vettore: $\sqrt{5}\,(3, -1)$.

(g) Il prodotto scalare somma i due prodotti $3$ e $-2$ dando il numero $1$; non è un elenco dei prodotti.
:::

::: solution exr:dot-angles
(a) $\cos\theta = 1/\sqrt{2}$, quindi $\theta = 45^\circ$.

(b) Il prodotto scalare è $-1 + 3 = 2$ ed entrambi i moduli sono 2, quindi $\cos\theta = \tfrac{1}{2}$ e $\theta = 60^\circ$.

(c) $(-4, 2) = -2(2, -1)$, quindi i vettori hanno versi opposti e $\theta = 180^\circ$. Verifica: $\cos\theta = -10/(\sqrt{5}\sqrt{20}) = -1$.
:::

::: solution exr:dot-perpendicular-k
(a) $2k - 12 = 0$, quindi $k = 6$.

(b) $k^2 - 16 = 0$, quindi $k = 4$ oppure $k = -4$.
:::

::: solution exr:dot-projection-basic
Su $(1, 0)$: $(5, 0)$. Su $(0, 1)$: $(0, 1)$. Su $(1, 1)$: $\tfrac{6}{2}(1, 1) = (3, 3)$.
:::

::: solution exr:dot-expand-rules
(a) $9 - 4 = 5$.

(b) $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 9 - 2 + 4 = 11$, quindi $\lVert \mathbf{u} + \mathbf{v} \rVert = \sqrt{11}$.

(c) La regola (b), con la regola (a) per il primo fattore, apre entrambe le parentesi: $2\mathbf{u} \cdot \mathbf{u} + 2\mathbf{u} \cdot 3\mathbf{v} - \mathbf{v} \cdot \mathbf{u} - \mathbf{v} \cdot 3\mathbf{v}$. La regola (c) porta fuori i numeri, e la regola (a) dà $\mathbf{v} \cdot \mathbf{u} = \mathbf{u} \cdot \mathbf{v}$. Quindi il valore è $18 - 6 + 1 - 12 = 1$.
:::

::: solution exr:dot-triangle-angles
In $A$: $(4, 0) \cdot (1, 3) = 4$, quindi $\cos A = 4/(4\sqrt{10})$ e $A \approx 71.6^\circ$. In $B$: $(-4, 0) \cdot (-3, 3) = 12$, quindi $\cos B = 12/(4 \cdot 3\sqrt{2}) = 1/\sqrt{2}$ e $B = 45^\circ$. In $C$: $(-1, -3) \cdot (3, -3) = 6$, quindi $\cos C = 6/(\sqrt{10} \cdot 3\sqrt{2}) = 1/\sqrt{5}$ e $C \approx 63.4^\circ$. La somma è $71.6^\circ + 45^\circ + 63.4^\circ = 180^\circ$.
:::

::: solution exr:dot-rhombus
Le diagonali sono $\mathbf{u} + \mathbf{v}$ e $\mathbf{u} - \mathbf{v}$. Per l'@eq:dot-square-difference, $(\mathbf{u} + \mathbf{v}) \cdot (\mathbf{u} - \mathbf{v}) = \lVert \mathbf{u} \rVert^2 - \lVert \mathbf{v} \rVert^2 = 0$. Nessuna delle due diagonali è $\mathbf{0}$, poiché $\mathbf{u}$ e $\mathbf{v}$ non sono paralleli. Quindi sono perpendicolari per il @cor:dot-perpendicular.
:::

::: solution exr:dot-sled-work
$60 \cdot 40 \cos 25^\circ \approx 2175$ J. In componenti, $\mathbf{F} \approx (54.38, 25.36)$ e $\mathbf{d} = (40, 0)$, quindi $\mathbf{F} \cdot \mathbf{d} \approx 54.38 \cdot 40 \approx 2175$ J.
:::

::: solution exr:dot-unit-perpendicular
Le rotazioni di $(3, 4)$ di $90^\circ$ sono $(-4, 3)$ e $(4, -3)$, entrambe di modulo 5. I versori sono $(-0.8, 0.6)$ e $(0.8, -0.6)$. Ogni vettore $(x, y)$ perpendicolare a $(3, 4)$ soddisfa $3x + 4y = 0$, quindi è un multiplo di $(-4, 3)$, e questi due sono gli unici versori.
:::

::: solution exr:dot-split
$\mathbf{u} \cdot \mathbf{v} = 1 + 14 = 15$ e $\mathbf{v} \cdot \mathbf{v} = 5$, quindi $\mathbf{p} = 3(1, 2) = (3, 6)$ e $\mathbf{q} = (1, 7) - (3, 6) = (-2, 1)$. Verifica: $\mathbf{p} = 3\mathbf{v}$ è parallelo a $\mathbf{v}$, e $\mathbf{q} \cdot \mathbf{v} = -2 + 2 = 0$.
:::

::: solution exr:dot-same-product
(a) Per esempio $\mathbf{v} = (4, 0)$ e $\mathbf{w} = (1, 3)$.

(b) La condizione è $x + y = 4$. Le frecce da $O$ terminano sulla retta $x + y = 4$, che è perpendicolare a $\mathbf{u}$ e passa per $(2, 2)$.
:::

::: hint exr:dot-median-length
Sia $\mathbf{u} = \overrightarrow{AB}$ e $\mathbf{v} = \overrightarrow{AC}$. Allora $\overrightarrow{AM} = \tfrac{1}{2}(\mathbf{u} + \mathbf{v})$ e $\overrightarrow{BC} = \mathbf{v} - \mathbf{u}$.
:::

::: solution exr:dot-median-length
Con il suggerimento, $4AM^2 = \lVert \mathbf{u} + \mathbf{v} \rVert^2$ e $a^2 = \lVert \mathbf{u} - \mathbf{v} \rVert^2$. Per l'@ex:dot-diagonals, $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = 2\lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{v} \rVert^2 - \lVert \mathbf{u} - \mathbf{v} \rVert^2 = 2c^2 + 2b^2 - a^2$. Dividi per 4. Con $a = 6$, $b = 5$, $c = 7$: $AM^2 = (50 + 98 - 36)/4 = 28$, quindi $AM = 2\sqrt{7} \approx 5.29$.
:::

::: hint exr:dot-sum-of-squares
$\mathbf{u} \cdot \mathbf{v} = a + b$, $\lVert \mathbf{u} \rVert = \sqrt{a^2 + b^2}$ e $\lVert \mathbf{v} \rVert = \sqrt{2}$. Eleva al quadrato entrambi i membri della disuguaglianza.
:::

::: solution exr:dot-sum-of-squares
Per i'@rem:dot-bound, $|a + b| \le \sqrt{a^2 + b^2}\,\sqrt{2}$. Entrambi i membri non sono negativi, quindi possiamo elevarli al quadrato: $(a + b)^2 \le 2(a^2 + b^2)$. L'uguaglianza vale quando $\cos\theta = \pm 1$ oppure $\mathbf{u} = \mathbf{0}$, cioè quando $(a, b)$ è un multiplo di $(1, 1)$: esattamente quando $a = b$. Direttamente: $2(a^2 + b^2) - (a + b)^2 = (a - b)^2 \ge 0$.
:::

::: hint exr:dot-bisector
Calcola $\mathbf{w} \cdot \mathbf{u}$ e $\mathbf{w} \cdot \mathbf{v}$, poi i due coseni con l'@eq:dot-angle. Dopo aver diviso per i moduli di $\mathbf{u}$ e $\mathbf{v}$, entrambi i coseni hanno lo stesso numeratore.
:::

::: solution exr:dot-bisector
Poni $a = \lVert \mathbf{u} \rVert$ e $b = \lVert \mathbf{v} \rVert$. Allora $\mathbf{w} \cdot \mathbf{u} = b a^2 + a\,\mathbf{u} \cdot \mathbf{v} = a(ab + \mathbf{u} \cdot \mathbf{v})$, e nello stesso modo $\mathbf{w} \cdot \mathbf{v} = b(ab + \mathbf{u} \cdot \mathbf{v})$. Il vettore $\mathbf{w}$ non è $\mathbf{0}$, perché $\mathbf{u}$ e $\mathbf{v}$ non sono paralleli. Quindi il coseno dell'angolo tra $\mathbf{w}$ e $\mathbf{u}$ è $\frac{a(ab + \mathbf{u} \cdot \mathbf{v})}{\lVert \mathbf{w} \rVert\, a} = \frac{ab + \mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{w} \rVert}$. Il coseno dell'angolo tra $\mathbf{w}$ e $\mathbf{v}$ è lo stesso numero. Coseni uguali danno angoli uguali tra $0^\circ$ e $180^\circ$.
:::

::: hint exr:dot-square-midpoints
Poni $A = (0, 0)$, $B = (2, 0)$, $C = (2, 2)$ e $D = (0, 2)$. Ogni altro quadrato si ottiene da questo ingrandendolo o rimpicciolendolo, e così gli angoli non cambiano.
:::

::: solution exr:dot-square-midpoints
Con il suggerimento, $M = (2, 1)$ e $N = (1, 2)$. Allora $\overrightarrow{AM} = (2, 1)$ e $\overrightarrow{BN} = (-1, 2)$, e $\overrightarrow{AM} \cdot \overrightarrow{BN} = -2 + 2 = 0$. Per il @cor:dot-perpendicular, i segmenti sono perpendicolari. In un quadrato di lato $s$ i vettori sono questi moltiplicati per $\tfrac{s}{2}$, e il prodotto scalare è ancora 0.
:::

::: hint exr:dot-triangle-inequality
Dimostra che $\lVert \mathbf{u} + \mathbf{v} \rVert^2 \le (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2$, poi estrai le radici quadrate.
:::

::: solution exr:dot-triangle-inequality
Per l'@eq:dot-square-sum e i'@rem:dot-bound,
$$ \lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\,\mathbf{u} \cdot \mathbf{v} + \lVert \mathbf{v} \rVert^2 \le \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2. $$
Entrambi i membri sono moduli, quindi non sono negativi, e possiamo estrarre le radici quadrate. Il @pit:sum-of-lengths diceva che i moduli non si sommano. Questa disuguaglianza dice che il modulo di una somma non è mai maggiore della somma dei moduli.
:::

::: hint exr:dot-altitudes
Sia $H$ il punto in cui si incontrano le altezze da $A$ e da $B$, quindi $(\mathbf{h} - \mathbf{a}) \cdot (\mathbf{b} - \mathbf{c}) = 0$ e $(\mathbf{h} - \mathbf{b}) \cdot (\mathbf{c} - \mathbf{a}) = 0$. Sviluppa e verifica che la somma $(\mathbf{h} - \mathbf{a}) \cdot (\mathbf{b} - \mathbf{c}) + (\mathbf{h} - \mathbf{b}) \cdot (\mathbf{c} - \mathbf{a}) + (\mathbf{h} - \mathbf{c}) \cdot (\mathbf{a} - \mathbf{b})$ è 0 per tutti i vettori. Spiega perché le due altezze si incontrano.
:::
