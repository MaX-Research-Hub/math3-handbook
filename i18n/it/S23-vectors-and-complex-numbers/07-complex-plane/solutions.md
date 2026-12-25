---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/07-complex-plane/solutions.md
source_hash: "61609891"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:plane-points
1. Il punto $2 - 3i$ si trova 2 a destra e 3 in basso, e $-1 + i$ si trova 1 a sinistra e 1 in alto. Il numero $-4$ sta sull'asse reale e $3i$ sull'asse immaginario.
2. $z + w = 1 + 4i$, $w - z = -3 + 2i$ e $3z = 6 + 3i$.
3. Il quarto vertice è $(1 + 2i) + (3 + i) = 4 + 3i$.
:::

::: answer chk:plane-modulus
1. $10$, $7$, $5$ e $\sqrt{13}$.
2. $|3 - 4i|^3 = 125$, e $\frac{|1 + i|}{|1 - i|} = \frac{\sqrt{2}}{\sqrt{2}} = 1$.
3. $|(2 - i) - (-1 + 3i)| = |3 - 4i| = 5$.
4. Sì. $(2 - i)(-1 + 2i) = -2 + 4i + i - 2i^2 = 5i$ è puramente immaginario. Il prodotto scalare $2 \cdot (-1) + 1 \cdot 2 = 0$ lo conferma.
:::

::: answer chk:plane-circles
1. Centro $3 - i$ e raggio 4. La seconda equazione è $2|z - 2| = 6$, cioè $|z - 2| = 3$: centro 2 e raggio 3.
2. $|(1 + 2i) - (4 + 6i)| = |-3 - 4i| = 5$, quindi il punto appartiene alla circonferenza.
3. I punti equidistanti da $-i$ e da $i$: l'asse del segmento da $-i$ a $i$, che è l'asse reale.
:::

::: answer chk:plane-reflections
1. $\overline{z} = -2 - 5i$, $-z = 2 - 5i$, $iz = -2i + 5i^2 = -5 - 2i$, e l'immagine simmetrica rispetto all'asse immaginario è $-\overline{z} = 2 + 5i$.
2. I vertici vanno in $0$, $i$, $-1 + i$ e $-1$. L'immagine è il quadrato ruotato di $90^\circ$ attorno a 0.
3. $2 + i(5 - 2) = 2 + 3i$.
:::

## Esercizi

::: solution exr:plane-draw
$z = 1 + 3i$, $\overline{z} = 1 - 3i$, $-z = -1 - 3i$, $iz = -3 + i$, $2z = 2 + 6i$ e $z - 4 = -3 + 3i$.
:::

::: solution exr:plane-modulus-compute
(a) $\sqrt{144 + 25} = 13$. (b) $6$. (c) $\sqrt{3 + 1} = 2$. (d) $\sqrt{\frac{9}{25} + \frac{16}{25}} = 1$. (e) $|2 - i|\,|2 + i| = \sqrt{5}\sqrt{5} = 5$; infatti il prodotto è $5$.
:::

::: solution exr:plane-distance-compute
(a) $|3 + 4i| = 5$. (b) $|5 - 12i| = 13$. (c) $|2i| = 2$.
:::

::: solution exr:plane-sum-draw
$z + w = 5 + i$ e $z - w = -1 + 3i$. La freccia di $z - w$ va dal punto $w$ al punto $z$.
:::

::: solution exr:plane-circle-read
(a) Centro $4i$, raggio 3. (b) Centro $-2 - 5i$, raggio 1. (c) $3|z - 2| = 9$, quindi centro 2 e raggio 3. (d) $z - 1 + i = z - (1 - i)$, quindi centro $1 - i$ e raggio $\sqrt{2}$. Questa circonferenza passa per 0.
:::

::: solution exr:plane-reflect
Rispetto all'asse reale: $\overline{z} = 4 + 3i$. Rispetto all'asse immaginario: $-\overline{z} = -4 - 3i$. La rotazione: $iz = 4i - 3i^2 = 3 + 4i$.
:::

::: solution exr:plane-fourth-corner
Sia $A = 1$, $B = 3 + 2i$ e $C = -1 + 3i$. Il quarto vertice è opposto a uno dei tre punti, ed è la somma dei due vicini meno il punto opposto. Opposto a $C$: $A + B - C = 5 - i$. Opposto a $B$: $A + C - B = -3 + i$. Opposto ad $A$: $B + C - A = 1 + 5i$.
:::

::: solution exr:plane-modulus-rules
(a) $5^5 = 3125$. (b) $(\sqrt{2})^{10} = 32$. (c) $\frac{(\sqrt{5})^3}{(\sqrt{5})^2} = \sqrt{5}$. (d) $|1 + i\sqrt{3}| = 2$ e $|1 - i| = \sqrt{2}$, quindi $|z| = \frac{2^4}{(\sqrt{2})^6} = \frac{16}{8} = 2$.
:::

::: solution exr:plane-regions-draw
(a) L'interno della circonferenza di centro $-2i$ e raggio 2; il bordo è tratteggiato. (b) L'anello tra le circonferenze di centro 1 e raggi 2 e 3; la circonferenza interna è tratteggiata e quella esterna è continua. (c) La metà destra del disco $|z| \le 2$, con i bordi continui, incluso il segmento da $-2i$ a $2i$. (d) La striscia orizzontale tra le rette $y = -1$ e $y = 1$, con bordi tratteggiati.
:::

::: solution exr:plane-bisector
Per $z = x + yi$: $(x + 1)^2 + y^2 = x^2 + (y - 3)^2$, quindi $2x + 1 = -6y + 9$, e $x + 3y = 4$. Questo è l'asse del segmento da $-1$ a $3i$. Verifica: il punto medio $-\frac{1}{2} + \frac{3}{2}i$ soddisfa $-\frac{1}{2} + \frac{9}{2} = 4$.
:::

::: solution exr:plane-lattice
Serve $a^2 + b^2 = 25$ con interi. I quadrati fino a 25 sono $0, 1, 4, 9, 16, 25$, e le coppie con somma 25 sono $0 + 25$ e $9 + 16$. Quindi $z$ è uno tra $\pm 5$, $\pm 5i$, $\pm 3 \pm 4i$ e $\pm 4 \pm 3i$: 12 numeri.
:::

::: solution exr:plane-sqrt-modulus
Per $15 + 8i$: $x^2 - y^2 = 15$ e $x^2 + y^2 = |15 + 8i| = 17$, quindi $x^2 = 16$ e $y^2 = 1$. Poiché $2xy = 8 > 0$, le radici sono $\pm(4 + i)$. Verifica: $(4 + i)^2 = 16 + 8i - 1 = 15 + 8i$.

Per $-3 - 4i$: $x^2 - y^2 = -3$ e $x^2 + y^2 = 5$, quindi $x^2 = 1$ e $y^2 = 4$. Poiché $2xy = -4 < 0$, le radici sono $\pm(1 - 2i)$. Verifica: $(1 - 2i)^2 = 1 - 4i - 4 = -3 - 4i$.
:::

::: solution exr:plane-perpendicular
(a) $\overline{z}w = (3 - 2i)(-2 + 3i) = -6 + 9i + 4i - 6i^2 = 13i$, puramente immaginario: perpendicolari. (b) $\overline{z}w = (1 + 2i)(-3 + 6i) = -3 + 6i - 6i + 12i^2 = -15$, reale: paralleli. Infatti $w = -3z$. (c) $\overline{z}w = (2 - i)(1 + 3i) = 2 + 6i - i - 3i^2 = 5 + 5i$: né perpendicolari né paralleli.
:::

::: solution exr:plane-apollonius
Per $z = x + yi$: $(x - 4)^2 + y^2 = 9(x^2 + y^2)$, quindi $8x^2 + 8x + 8y^2 = 16$ e $x^2 + x + y^2 = 2$. Completa il quadrato: $\left(x + \frac{1}{2}\right)^2 + y^2 = \frac{9}{4}$. L'insieme è la circonferenza di centro $-\frac{1}{2}$ e raggio $\frac{3}{2}$. Verifica: $z = 1$ dà $|1 - 4| = 3 = 3|1|$, e $z = -2$ dà $|-6| = 6 = 3|-2|$.
:::

::: hint exr:plane-diagonals
Scrivi $|z + w|^2$ e $|z - w|^2$ come nella dimostrazione del @thm:plane-triangle.
:::

::: solution exr:plane-diagonals
(a) Come nella dimostrazione del @thm:plane-triangle,
$$ |z + w|^2 = |z|^2 + |w|^2 + 2\operatorname{Re}(\overline{z}w), \qquad |z - w|^2 = |z|^2 + |w|^2 - 2\operatorname{Re}(\overline{z}w). $$
Somma le due uguaglianze.

(b) Il parallelogramma con vertici $0$, $z$, $w$ e $z + w$ ha due lati di lunghezza $|z|$, due lati di lunghezza $|w|$, e le diagonali $|z + w|$ e $|z - w|$. Quindi la somma dei quadrati delle due diagonali è la somma dei quadrati dei quattro lati.
:::

::: hint exr:plane-reverse-triangle
Scrivi $z = (z - w) + w$ e usa il @thm:plane-triangle. Poi scambia $z$ e $w$.
:::

::: solution exr:plane-reverse-triangle
Per il @thm:plane-triangle, $|z| = |(z - w) + w| \le |z - w| + |w|$, quindi $|z| - |w| \le |z - w|$. Scambia $z$ e $w$: $|w| - |z| \le |w - z| = |z - w|$. Il numero $\big||z| - |w|\big|$ è uno tra $|z| - |w|$ e $|w| - |z|$, quindi è al massimo $|z - w|$.

Nel triangolo con vertici $0$, $z$ e $w$, i lati hanno lunghezza $|z|$, $|w|$ e $|z - w|$. La disuguaglianza dice che un lato è lungo almeno quanto la differenza degli altri due.
:::

::: hint exr:plane-apollonius-general
Eleva al quadrato entrambi i membri, raccogli i termini e dividi per $1 - k^2 \ne 0$. Sia $m = \frac{k^2}{k^2 - 1}$ e completa il quadrato.
:::

::: solution exr:plane-apollonius-general
(a) Per $z = x + yi$: $x^2 + y^2 = k^2\left((x - 1)^2 + y^2\right)$, quindi $(1 - k^2)(x^2 + y^2) + 2k^2 x - k^2 = 0$. Dividi per $1 - k^2$ e usa $m = \frac{k^2}{k^2 - 1}$:
$$ x^2 + y^2 - 2mx + m = 0, \qquad \text{quindi} \qquad (x - m)^2 + y^2 = m^2 - m. $$
Qui $m^2 - m = m(m - 1) = \frac{k^2}{(k^2 - 1)^2} > 0$. Quindi l'insieme è la circonferenza di centro $\frac{k^2}{k^2 - 1}$ e raggio $\frac{k}{|k^2 - 1|}$. Per $k = 2$: centro $\frac{4}{3}$ e raggio $\frac{2}{3}$. Incontra l'asse reale in $2$ e $\frac{2}{3}$, e infatti $|2| = 2|2 - 1|$ e $\frac{2}{3} = 2 \cdot \frac{1}{3}$.

(b) Per $k = 1$ i punti sono equidistanti da 0 e 1. Formano l'asse del segmento, la retta $\operatorname{Re} z = \frac{1}{2}$.
:::

::: hint exr:plane-unit-circle
Per la (a) usa $|z|^2 = z\overline{z}$. Per la (b), un numero $w$ con $\overline{w} = -w$ ha parte reale $\frac{w + \overline{w}}{2} = 0$. Per la (c), le frecce da $1$ a $z$ e da $-1$ a $z$ sono i vettori $z - 1$ e $z + 1$.
:::

::: solution exr:plane-unit-circle
(a) Se $|z| = 1$, allora $z\overline{z} = 1$ e $z \ne 0$, quindi $\overline{z} = \frac{1}{z}$. Se $\overline{z} = \frac{1}{z}$, allora $|z|^2 = z\overline{z} = 1$, quindi $|z| = 1$.

(b) Sia $w = \frac{z + 1}{z - 1}$. Per (a),
$$ \overline{w} = \frac{\overline{z} + 1}{\overline{z} - 1} = \frac{\frac{1}{z} + 1}{\frac{1}{z} - 1} = \frac{1 + z}{1 - z} = -w. $$
Quindi $\operatorname{Re} w = \frac{w + \overline{w}}{2} = 0$. Inoltre $w \ne 0$ perché $z \ne -1$. Quindi $w$ è puramente immaginario.

(c) Sia $u = z - 1$ e $v = z + 1$. Allora $\overline{u}v = |u|^2 \frac{v}{u} = |u|^2 w$ è puramente immaginario. Per i'@rem:plane-dot le frecce da $1$ a $z$ e da $-1$ a $z$ sono perpendicolari. Quindi il triangolo con vertici $-1$, $1$ e $z$ ha un angolo retto in $z$. È l'angolo inscritto in una semicirconferenza (@thm:dot-thales): il segmento da $-1$ a $1$ è un diametro della circonferenza $|z| = 1$.
:::

::: hint exr:plane-square-turn
Per la (a), ruota la freccia dal primo vertice al secondo di $90^\circ$ in ciascun verso, come nell'@ex:plane-square. Per la (b), confronta ogni lato del quadrilatero con il lato successivo.
:::

::: solution exr:plane-square-turn
(a) Sia $A = 2 + i$ e $B = 5 + 3i$, quindi $B - A = 3 + 2i$. Ruotata in senso antiorario: $i(3 + 2i) = -2 + 3i$, che dà i vertici $B + (-2 + 3i) = 3 + 6i$ e $A + (-2 + 3i) = 4i$. Ruotata in senso orario: $-i(3 + 2i) = 2 - 3i$, che dà $7$ e $4 - 2i$.

(b) La freccia del primo lato, da $z$ a $iz$, è $iz - z$. La freccia del secondo lato è $-z - iz = i(iz - z)$, la prima freccia ruotata di $90^\circ$. Allo stesso modo $-iz + z = i(-z - iz)$ e $z + iz = i(z - iz)$, quindi ogni lato è il lato precedente ruotato di $90^\circ$. Quindi tutti e quattro i lati hanno la stessa lunghezza e ogni angolo è retto, e il quadrilatero è un quadrato.

(c) Per $z = a + bi$, $i\overline{z} = i(a - bi) = b + ai$. Il punto $(a, b)$ va in $(b, a)$, e scambiare le coordinate è la riflessione rispetto alla retta $y = x$.
:::

::: hint exr:plane-equilateral
Dimostra che $|z_1 - z_2|^2 = 2 - 2\operatorname{Re}(\overline{z_1}z_2)$. Poi usa $|z_1 + z_2| = |-z_3| = 1$ per trovare $\operatorname{Re}(\overline{z_1}z_2)$. Ogni lato risulta lungo $\sqrt{3}$.
:::
