---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/05-space/solutions.md
source_hash: "3c7f97f1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:three-axes
1. La scatola ha spigoli 2, 5 e 1 lungo l'asse $x$, l'asse $y$ e l'asse $z$. Il suo vertice $(0, 5, 0)$ sta sull'asse $y$.
2. $\sqrt{4 + 9 + 36} = 7$. La differenza è $(2, 4, 4)$, quindi la distanza è $\sqrt{4 + 16 + 16} = 6$.
3. Sì. Con i nomi abituali, i nuovi assi sono il vecchio asse $z$, l'asse $x$ e l'asse $y$, in quest'ordine. È l'ordine di prima, ruotato ciclicamente, quindi la regola della mano dà lo stesso risultato.
:::

::: answer chk:dot-product-in-space
1. $2 - 4 + 3 = 1$. Questo non è 0, quindi i vettori non sono perpendicolari.
2. $3 + k - 2 = 0$, quindi $k = -1$.
3. $\cos\theta = 1 / (\sqrt{2}\sqrt{2}) = \tfrac{1}{2}$, quindi $\theta = 60^\circ$.
:::

::: answer chk:lines-in-space
1. La direzione è $(3, 1, -1) - (1, 0, 2) = (2, 1, -3)$, quindi $\mathbf{r} = (1, 0, 2) + t(2, 1, -3)$. Sì: $t = 3$ dà $(7, 3, -7)$.
2. Parallele e distinte. Le direzioni sono parallele, poiché $(-2, -4, -6) = -2(1, 2, 3)$. Il punto $(1, 0, 0)$ non appartiene alla prima retta, poiché $x = 1$ richiede $t = 1$, e allora $y = 2$.
3. Per esempio, lo spigolo da $(1, 0, 1)$ a $(1, 1, 1)$ e lo spigolo da $(0, 0, 0)$ a $(0, 0, 1)$. Il primo ha $x = 1$ e il secondo ha $x = 0$, quindi non si incontrano. Le loro direzioni $\mathbf{e}_2$ e $\mathbf{e}_3$ non sono parallele.
:::

::: answer chk:planes
1. $2(x - 1) + 0(y - 2) - (z - 3) = 0$, cioè $2x - z = -1$.
2. In $(8, 0, 0)$, $(0, 4, 0)$ e $(0, 0, 2)$.
3. $|0 - 9| / \sqrt{4 + 1 + 4} = 9/3 = 3$.
4. No. Sulla retta, $x - 2y + z = (1 + t) - 2t + t = 1$ per ogni $t$, e $1 \ne 5$. La retta è parallela al piano, poiché $(1, -2, 1) \cdot (1, 1, 1) = 0$.
:::

## Esercizi

::: solution exr:space-plot-points
I vertici sono $(0, 0, 0)$, $(3, 0, 0)$, $(0, 1, 0)$, $(0, 0, 2)$, $(3, 1, 0)$, $(3, 0, 2)$, $(0, 1, 2)$ e $(3, 1, 2)$. Ciascuna coordinata è 0 oppure è la coordinata di $P$. I vertici su un asse sono $O$, $(3, 0, 0)$, $(0, 1, 0)$ e $(0, 0, 2)$.
:::

::: solution exr:space-lengths
(a) $\sqrt{4 + 9 + 36} = 7$ e $\sqrt{1 + 16 + 64} = 9$.

(b) $\overrightarrow{AB} = (2, -3, 6)$, quindi $AB = 7$.

(c) $\tfrac{1}{7}(2, 3, 6) = (\tfrac{2}{7}, \tfrac{3}{7}, \tfrac{6}{7})$.
:::

::: solution exr:space-dot
$\mathbf{u} \cdot \mathbf{v} = 2 + 2 - 4 = 0$, $\mathbf{u} \cdot \mathbf{w} = 2 - 4 + 2 = 0$ e $\mathbf{v} \cdot \mathbf{w} = 4 - 2 - 2 = 0$. Ciascun vettore ha modulo $\sqrt{1 + 4 + 4} = 3$.
:::

::: solution exr:space-line-eq
$\overrightarrow{AB} = (2, 3, 2)$, quindi $\mathbf{r} = (2, 0, -1) + t(2, 3, 2)$, cioè $x = 2 + 2t$, $y = 3t$ e $z = -1 + 2t$. Il valore $t = 3$ dà $(8, 9, 5)$, quindi questo punto appartiene alla retta. La retta incontra $z = 0$ quando $t = \tfrac{1}{2}$, nel punto $(3, \tfrac{3}{2}, 0)$.
:::

::: solution exr:space-plane-read
Un vettore normale è $(3, -1, 2)$. Per $(2, 2, 1)$: $6 - 2 + 2 = 6$. Il piano incontra gli assi in $(2, 0, 0)$, $(0, -6, 0)$ e $(0, 0, 3)$.
:::

::: solution exr:space-right-handed
(a) Destrorso. L'ordine $y$, $z$, $x$ è l'ordine $x$, $y$, $z$ ruotato ciclicamente, e la regola della mano ruota nello stesso modo. Puoi verificarlo con la tua mano: piega le dita dal vecchio asse $y$ al vecchio asse $z$, e il pollice indica il vecchio asse $x$.

(b) Sinistrorso. È il sistema della @fig:space-axes (b).

(c) Sinistrorso. La rotazione da $\mathbf{e}_1$ a $\mathbf{e}_2$ è la stessa, ma il pollice della mano destra punta verso l'alto, e il nuovo asse $z$ punta verso il basso.
:::

::: solution exr:space-face-diagonals
$\overrightarrow{VA} = (0, -1, -1)$ e $\overrightarrow{VB} = (-1, 0, -1)$. Il loro prodotto scalare è 1, e ciascuno ha modulo $\sqrt{2}$. Quindi $\cos\theta = \tfrac{1}{2}$ e $\theta = 60^\circ$. Senza vettori: $VA$, $VB$ e $AB$ sono tutte diagonali di facce, di modulo $\sqrt{2}$. Quindi il triangolo $AVB$ è equilatero, e ciascuno dei suoi angoli è $60^\circ$.
:::

::: solution exr:space-lines-classify
(a) Si incontrano. Da $1 + t = 2 + s$ e $2 = 3 - s$ si ottiene $s = 1$ e $t = 2$. Allora anche la terza equazione $t = 2s$ è verificata. Il punto è $(3, 2, 2)$.

(b) Parallele e distinte. $(-4, 2, -2) = -2(2, -1, 1)$, e $(0, 1, 0)$ non appartiene alla prima retta: $x = 0$ richiede $t = -\tfrac{1}{2}$, e allora $y = \tfrac{1}{2}$.

(c) Sghembe. Le direzioni $(1, 2, 0)$ e $(0, 1, 1)$ non sono parallele. Le equazioni $t = 1$, $2t = s$ e $1 = s$ danno $s = 2$ e $s = 1$, il che è impossibile. Quindi le rette non si incontrano.
:::

::: solution exr:space-distance-plane-compute
Per il @thm:space-distance-plane, la distanza è $|2 - 2 + 6 - 1| / 3 = 5/3$. Il punto più vicino è $F = P - \tfrac{5}{9}(2, -1, 2) = (-\tfrac{1}{9}, \tfrac{23}{9}, \tfrac{17}{9})$. Verifica: $-\tfrac{2}{9} - \tfrac{23}{9} + \tfrac{34}{9} = 1$.
:::

::: solution exr:space-line-plane-parallel
Su $\ell$, $x + y + z = (1 + t) + 2 + (3 - t) = 6$ per ogni $t$. Quindi ogni punto di $\ell$ appartiene al piano $x + y + z = 6$, e nessun punto di $\ell$ appartiene a $x + y + z = 0$. Per il terzo piano, $(1 + t) + 4 + 3(3 - t) = 14 - 2t = 8$ dà $t = 3$, e il punto è $(4, 2, 0)$.
:::

::: solution exr:space-direction-cosines
(a) $\lVert \mathbf{v} \rVert = 3$, quindi $\cos\alpha = \tfrac{1}{3}$, $\cos\beta = \tfrac{2}{3}$ e $\cos\gamma = \tfrac{2}{3}$. Gli angoli sono circa $70.5^\circ$, $48.2^\circ$ e $48.2^\circ$.

(b) Per $\mathbf{v} = (x, y, z)$, $\cos\alpha = \mathbf{v} \cdot \mathbf{e}_1 / \lVert \mathbf{v} \rVert = x / \lVert \mathbf{v} \rVert$, e in modo analogo per $y$ e $z$. Quindi la somma dei quadrati è $(x^2 + y^2 + z^2) / \lVert \mathbf{v} \rVert^2 = 1$.
:::

::: solution exr:space-sphere
$(x - 1)^2 + (y + 2)^2 + (z - 2)^2 = 9$. Per l'origine, $1 + 4 + 4 = 9$. Sull'asse $z$, $x = y = 0$, quindi $(z - 2)^2 = 4$ e $z = 0$ oppure $z = 4$. I punti sono $(0, 0, 0)$ e $(0, 0, 4)$.
:::

::: solution exr:space-shadow
(a) $\operatorname{proj}_{\mathbf{e}_3} \mathbf{v} = (\mathbf{v} \cdot \mathbf{e}_3)\mathbf{e}_3 = (0, 0, z)$, poiché $\mathbf{e}_3 \cdot \mathbf{e}_3 = 1$. Quindi $\mathbf{v} - \operatorname{proj}_{\mathbf{e}_3} \mathbf{v} = (x, y, 0) = \mathbf{s}$, e $\mathbf{s} \cdot \mathbf{e}_3 = 0$.

(b) Con $\mathbf{n} = (1, 1, 1)$: $\operatorname{proj}_{\mathbf{n}} \mathbf{v} = \tfrac{6}{3}(1, 1, 1) = (2, 2, 2)$, quindi l'ombra è $(-1, 0, 1)$. L'ombra sta nel piano, poiché $-1 + 0 + 1 = 0$.
:::

::: solution exr:space-reflect-plane
La retta per $P$ lungo la normale $(2, -1, -2)$ è $\mathbf{r} = (1, 1, 3) + t(2, -1, -2)$. Incontra il piano quando $2(1 + 2t) - (1 - t) - 2(3 - 2t) = -5 + 9t = 4$, quindi $t = 1$, nel punto medio $(3, 0, 1)$. L'immagine simmetrica ha $t = 2$: $P' = (5, -1, -1)$.
:::

::: hint exr:space-cube-diagonals-angle
Usa il cubo unitario. Due diagonali seguono le direzioni $(1, 1, 1)$ e $(-1, 1, 1)$.
:::

::: solution exr:space-cube-diagonals-angle
Le quattro diagonali seguono le direzioni $(1, 1, 1)$, $(-1, 1, 1)$, $(1, -1, 1)$ e $(1, 1, -1)$. Ciascuna ha modulo $\sqrt{3}$. Il prodotto scalare di due diverse è $1 + 1 - 1 = 1$ oppure $-1$, poiché differiscono nel segno di esattamente una o due componenti. Quindi l'angolo tra le rette ha $\cos\theta = \tfrac{1}{3}$, e $\theta \approx 70.5^\circ$. Quando il prodotto scalare è $-1$, l'angolo tra i vettori è $180^\circ - 70.5^\circ$, e l'angolo tra le rette è di nuovo $70.5^\circ$.
:::

::: hint exr:space-plane-normal
$\overrightarrow{AB} = (1, 1, 0)$ e $\overrightarrow{AC} = (0, 2, 2)$. Scrivi $\mathbf{n} = (a, b, c)$ e scegli $a = 1$.
:::

::: solution exr:space-plane-normal
Le equazioni sono $a + b = 0$ e $2b + 2c = 0$. Con $a = 1$ si ottiene $b = -1$ e $c = 1$, quindi $\mathbf{n} = (1, -1, 1)$. Allora $c = \mathbf{n} \cdot \mathbf{a} = 1 + 1 = 2$, e il piano è $x - y + z = 2$. Verifica: $A$ dà $1 - 0 + 1 = 2$, $B$ dà $2 - 1 + 1 = 2$, e $C$ dà $1 - 2 + 3 = 2$.
:::

::: hint exr:space-line-foot
Come nella @prop:line-foot, $F = \mathbf{a} + t_0\mathbf{d}$ con $t_0 = \overrightarrow{AP} \cdot \mathbf{d} / (\mathbf{d} \cdot \mathbf{d})$. Per la seconda parte, usa il @pit:space-many-perpendicular.
:::

::: solution exr:space-line-foot
$\overrightarrow{AP} = (4, 0, 1)$ e $\mathbf{d} = (1, 1, 2)$, quindi $t_0 = 6/6 = 1$ e $F = (2, 2, 2)$. Verifica: $\overrightarrow{FP} = (3, -1, -1)$ e $\overrightarrow{FP} \cdot \mathbf{d} = 3 - 1 - 2 = 0$. La distanza è $\lVert \overrightarrow{FP} \rVert = \sqrt{11}$. La formula del @thm:distance-point-line usa l'unica direzione normale di una retta nel piano. Nello spazio una retta ha molte direzioni perpendicolari, quindi non esiste un singolo vettore normale. Il piede $F$ usa solo la direzione $\mathbf{d}$ e il prodotto scalare, e questo funziona anche nello spazio.
:::

::: hint exr:space-two-planes-angle
Le normali sono $(1, 1, 0)$ e $(0, 1, 1)$. Una direzione della retta d'incontro sta in entrambi i piani.
:::

::: solution exr:space-two-planes-angle
$\cos\theta = 1 / (\sqrt{2}\sqrt{2}) = \tfrac{1}{2}$, quindi $\theta = 60^\circ$. La retta sta nel primo piano, quindi la sua direzione $\mathbf{d}$ è perpendicolare alla prima normale, per la @prop:space-plane-equation. In modo analogo, $\mathbf{d}$ è perpendicolare alla seconda normale. Risolviamo $d_1 + d_2 = 0$ e $d_2 + d_3 = 0$ con $d_1 = 1$: $\mathbf{d} = (1, -1, 1)$. Verifica: il punto $(3, 0, 5)$ appartiene a entrambi i piani, e così anche $(3, 0, 5) + t(1, -1, 1)$ per ogni $t$.
:::

::: hint exr:space-skew-distance
Scrivi $\overrightarrow{PQ} = (1 - s, t - s, -s)$ e poni a 0 i suoi prodotti scalari con $(1, 1, 1)$ e con $(0, 1, 0)$. Per la distanza minima, scrivi un qualsiasi $\overrightarrow{P'Q'}$ come $\overrightarrow{P'P} + \overrightarrow{PQ} + \overrightarrow{QQ'}$ e usa il teorema di Pitagora.
:::
