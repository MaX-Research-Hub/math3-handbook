---
title: Soluzioni
source: content/S24-precalculus/05-focus-directrix/solutions.md
source_hash: "9a897c66"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fdx-parabola
1. Per $x^2 = 20y$, $4f = 20$ e $f = 5$: il fuoco è $(0, 5)$ e la direttrice è $y = -5$. Per $y^2 = 6x$, $f = \frac{3}{2}$: il fuoco è $\left(\frac{3}{2}, 0\right)$ e la direttrice è $x = -\frac{3}{2}$.
2. Il vertice è $(0, 0)$ e il fuoco sta 2 unità più in basso, quindi $f = -2$ e la parabola è $x^2 = -8y$.
3. Completa il quadrato: $y = -(x - 1)^2 + 1$, quindi $h = k = 1$ e $a = -1$, con $\frac{1}{4a} = -\frac{1}{4}$. Il fuoco è $\left(1, \frac{3}{4}\right)$ e la direttrice è $y = \frac{5}{4}$.
4. Il fuoco è $(0, 1)$ e la distanza è $\sqrt{36 + 64} = 10$. La direttrice è $y = -1$, alla distanza $9 + 1 = 10$.
:::

::: answer chk:fdx-reflection
1. Da $f = \frac{w^2}{16h}$, si ha $f = \frac{1.44}{3.2} = 0.45$ m dal fondo.
2. Qui $F = (0, 1)$ e $D = (2, -1)$, con punto medio $M = (1, 0)$. La retta per $M$ e $(2, 1)$ ha pendenza 1, quindi è $y = x - 1$. Allora $x^2 = 4x - 4$ dà $(x - 2)^2 = 0$, quindi $x = 2$ è l'unico punto comune.
3. Qui $c = 4$, quindi ogni eco passa per l'altro fuoco $(4, 0)$.
4. Colpisce il vertice perpendicolarmente e torna indietro lungo l'asse, attraverso il fuoco.
:::

::: answer chk:fdx-eccentricity
1. $x^2 + y^2 = (x + 1)^2$ dà $y^2 = 2x + 1$, una parabola con vertice $\left(-\frac{1}{2}, 0\right)$.
2. $4x^2 + 4y^2 = (x + 4)^2$ dà $3x^2 - 8x + 4y^2 = 16$ e completando il quadrato, $3\left(x - \frac{4}{3}\right)^2 + 4y^2 = \frac{64}{3}$. Quindi il centro è $\left(\frac{4}{3}, 0\right)$, con $a = \frac{8}{3}$ e $c = \frac{4}{3}$. L'altro fuoco è $\left(\frac{8}{3}, 0\right)$.
3. Qui $e = 3 > 1$, quindi è un'iperbole.
4. Sono simili: per la dimostrazione della @prop:fdx-same-shape, la seconda è un ingrandimento della prima del fattore $\frac{5}{2}$.
:::

::: answer chk:fdx-ellipse-hyperbola
1. Qui $a = 10$, $b = 6$ e $c = 8$, quindi $e = 0.8$ e le direttrici sono $x = \pm 12.5$.
2. Qui $a = 3$, $b = 4$ e $c = 5$, quindi $e = \frac{5}{3}$ e le direttrici sono $x = \pm\frac{9}{5}$.
3. Qui $c = ae = 6$ e $b = \sqrt{100 - 36} = 8$. I fuochi sono $(\pm 6, 0)$ e le direttrici sono $x = \pm\frac{50}{3}$.
4. No, in entrambi i casi. Sull'ellisse $|x| \leq a < \frac{a}{e}$. Sull'iperbole $|x| \geq a > \frac{a}{e}$.
:::

::: answer chk:fdx-orbits
1. Minimo $57.9 \times 0.794 \approx 46.0$ milioni di km, massimo $57.9 \times 1.206 \approx 69.8$ milioni di km.
2. Qui $a = 13$ e $b = 5$, quindi $c = 12$. Si trovano sull'asse maggiore, a 12 m dal centro e a 1 m dalle pareti di fondo.
3. No. Una parabola non è una curva chiusa, quindi la cometa passa una volta accanto al Sole e se ne va per sempre.
:::

## Esercizi

::: solution exr:fdx-focus-read
(a) $x^2 = 12y$, quindi $f = 3$: il fuoco è $(0, 3)$, la direttrice è $y = -3$ e i punti alla stessa altezza del fuoco sono $(\pm 6, 3)$. (b) $4f = -8$, quindi $f = -2$: il fuoco è $(-2, 0)$ e la direttrice è $x = 2$; la parabola si apre verso sinistra, passando per $(-2, \pm 4)$. (c) $f = \frac{1}{2}$: il fuoco è $\left(0, \frac{1}{2}\right)$, la direttrice è $y = -\frac{1}{2}$ e i punti sono $\left(\pm 1, \frac{1}{2}\right)$.
:::

::: solution exr:fdx-from-data
(a) $f = 3$, quindi $x^2 = 12y$. (b) Il vertice è a metà strada tra $(2, 1)$ e la retta, in $(2, -1)$, e $f = 2$. Quindi $(x - 2)^2 = 8(y + 1)$. Direttamente: $(x - 2)^2 + (y - 1)^2 = (y + 3)^2$ dà $(x - 2)^2 = 8y + 8$.
:::

::: solution exr:fdx-vertex-form
$y = (x - 2)^2 + 3$, quindi il vertice è $(2, 3)$ e $a = 1$, con $\frac{1}{4a} = \frac{1}{4}$. Il fuoco è $\left(2, \frac{13}{4}\right)$ e la direttrice è $y = \frac{11}{4}$.
:::

::: solution exr:fdx-ecc-read
(a) $a = 13$, $b = 12$ e $c = 5$, quindi $e = \frac{5}{13}$, i fuochi sono $(\pm 5, 0)$ e le direttrici sono $x = \pm\frac{169}{5}$. (b) $a = 3$, $b = 4$ e $c = 5$, quindi $e = \frac{5}{3}$, i fuochi sono $(\pm 5, 0)$ e le direttrici sono $x = \pm\frac{9}{5}$.
:::

::: solution exr:fdx-name-e
Per il @thm:fdx-eccentricity, un'ellisse per $e = \frac{1}{3}$, una parabola per $e = 1$ e un'iperbole per $e = 3$. Per $e = 1$, $x^2 + y^2 = (x + 2)^2$ dà $y^2 = 4x + 4 = 4(x + 1)$, con vertice $(-1, 0)$ e $f = 1$.
:::

::: solution exr:fdx-tangent-slope
Qui $F = (0, 2)$ e $D = (4, -2)$, con punto medio $M = (2, 0)$. La retta per $M$ e $(4, 2)$ ha pendenza 1, quindi è $y = x - 2$. Allora $x^2 = 8x - 16$ dà $(x - 4)^2 = 0$: un solo punto comune.
:::

::: solution exr:fdx-headlamp
Il bordo è in $(10, 6)$ su $x^2 = 4fy$, quindi $100 = 24f$ e $f = \frac{25}{6} \approx 4.17$ cm dal fondo.
:::

::: solution exr:fdx-focal-chord
Il fuoco è $(f, 0)$ e la corda è la retta $x = f$. Allora $y^2 = 4f^2$ e $y = \pm 2f$, quindi la lunghezza è $4f$. Per $y^2 = 12x$, $f = 3$: disegna il vertice $(0, 0)$ e i punti $(3, \pm 6)$.
:::

::: solution exr:fdx-ellipse-from-data
Qui $c = 3$ e $\frac{a}{e} = \frac{a^2}{c} = 12$, quindi $a^2 = 36$ e $b^2 = 36 - 9 = 27$. L'ellisse è $\frac{x^2}{36} + \frac{y^2}{27} = 1$, con $e = \frac{3}{6} = \frac{1}{2}$.
:::

::: solution exr:fdx-hyperbola-from-data
Da $\frac{a}{e} = \frac{1}{2}$ e $e = 2$, si ha $a = 1$ e $c = ae = 2$, quindi $b^2 = 4 - 1 = 3$. L'iperbole è $x^2 - \frac{y^2}{3} = 1$.
:::

::: solution exr:fdx-e-two
$x^2 + y^2 = 4(x + 3)^2$ dà $3x^2 + 24x + 36 - y^2 = 0$. Completando il quadrato, $3(x + 4)^2 - y^2 = 12$, ovvero $\frac{(x + 4)^2}{4} - \frac{y^2}{12} = 1$. Il centro è $(-4, 0)$, con $a = 2$ e $c = \sqrt{4 + 12} = 4$, quindi i fuochi sono $(0, 0)$ e $(-8, 0)$, e $\frac{c}{a} = 2 = e$.
:::

::: solution exr:fdx-mars
Minimo $227.9 \times 0.9066 \approx 206.6$ milioni di km, massimo $227.9 \times 1.0934 \approx 249.2$ milioni di km. Il rapporto dei semiassi è $\frac{b}{a} = \sqrt{1 - 0.0934^2} \approx 0.996$, quindi l'orbita differisce da una circonferenza meno dello 0.5%.
:::

::: solution exr:fdx-gallery
Qui $a = 10$ e $b = 8$, quindi $c = 6$. Si trovano sull'asse maggiore, a 6 m dal centro e a 4 m dalle pareti di fondo. Ogni eco percorre $2a = 20$ m.
:::

::: hint exr:fdx-isosceles
Trova dove la retta per $M = \left(\frac{x_0}{2}, 0\right)$ e $P$ incontra l'asse $y$. Poi confronta $FT$ con $PD$.
:::

::: solution exr:fdx-isosceles
La tangente passa per $M = \left(\frac{x_0}{2}, 0\right)$ con pendenza $\frac{2y_0}{x_0}$, quindi è $y = \frac{2y_0}{x_0}\left(x - \frac{x_0}{2}\right)$, e per $x = 0$ dà $y = -y_0$. Quindi $T = (0, -y_0)$ e $FT = f + y_0$. Inoltre $FP = PD = y_0 + f$, quindi il triangolo $FPT$ è isoscele e i suoi angoli in $P$ e $T$ sono uguali. La verticale per $P$ è parallela all'asse $TF$, quindi l'angolo tra la tangente al di sopra di $P$ e questa verticale è uguale all'angolo $FTP$, come angoli corrispondenti. Quello è l'angolo $FPT$, tra $PF$ e la tangente al di sotto di $P$. Quindi il raggio che scende verso $P$ e il raggio $PF$ formano angoli uguali con la tangente.
:::

::: hint exr:fdx-semi-latus
Per il secondo metodo, l'estremo $(c, \ell)$ della corda sta proprio sopra $F_2$, quindi la sua distanza dalla direttrice è $\frac{a}{e} - c$.
:::

::: solution exr:fdx-semi-latus
Dall'equazione: per $x = c$, $y^2 = b^2\left(1 - \frac{c^2}{a^2}\right) = \frac{b^4}{a^2}$, quindi $\ell = \frac{b^2}{a}$. Dalla direttrice: il punto $(c, \ell)$ dista $\ell$ da $F_2$ e dista $\frac{a}{e} - c$ dalla direttrice. Quindi $\ell = e\left(\frac{a}{e} - c\right) = a - ec = a - \frac{c^2}{a} = \frac{a^2 - c^2}{a} = \frac{b^2}{a}$.
:::

::: hint exr:fdx-comet
Per la @prop:fdx-perihelion, $a(1 - e) = 0.5$ e $a(1 + e) = 31.5$. Somma le due equazioni.
:::

::: solution exr:fdx-comet
Sommando, $2a = 32$, quindi $a = 16$, e $ae = 31.5 - 16 = 15.5$, quindi $e = 0.96875$. Allora $b = \sqrt{256 - 15.5^2} = \sqrt{15.75} \approx 3.97$ ua. Il periodo è $16^{3/2} = 64$ anni.
:::

::: hint exr:fdx-hyperbola-reflect
Ripeti la dimostrazione della @prop:fdx-ellipse-reflection. Rifletti $F_2$ rispetto a $m$ e usa $PF_1 - PF_2 = 2a$ sul ramo destro.
:::

::: solution exr:fdx-hyperbola-reflect
Sia $F_2'$ l'immagine simmetrica di $F_2$ rispetto a $m$. Poiché $m$ divide a metà l'angolo $F_1PF_2$, la riflessione trasforma la semiretta $PF_2$ nella semiretta $PF_1$, quindi $F_2'$ sta sulla semiretta $PF_1$ con $PF_2' = PF_2$. Sul ramo destro $PF_1 - PF_2 = 2a > 0$, quindi $F_2'$ è compreso tra $P$ e $F_1$, e $F_1F_2' = PF_1 - PF_2 = 2a$. Sia $Q \neq P$ un punto su $m$. Allora $QF_2 = QF_2'$. La retta $F_1F_2'$ è la retta $PF_1$, che incontra $m$ solo in $P$, quindi $Q$, $F_1$ e $F_2'$ formano un triangolo. Per la disuguaglianza triangolare, $|QF_1 - QF_2'| < F_1F_2'$, cioè $|QF_1 - QF_2| < 2a$, e $Q$ non appartiene all'iperbole.
:::

::: hint exr:fdx-two-tangents
La tangente in $(2ft, ft^2)$ ha pendenza $t$, quindi è $y = tx - ft^2$. Gli estremi $t_1$ e $t_2$ di una corda per $F = (0, f)$ soddisfano $t_1t_2 = -1$.
:::

::: solution exr:fdx-two-tangents
Per il @lem:fdx-bisector-tangent la tangente in $(2ft, ft^2)$ ha pendenza $\frac{2ft}{2f} = t$, quindi è $y = tx - ft^2$. La pendenza da $F$ a questo punto è $\frac{ft^2 - f}{2ft} = \frac{1}{2}\left(t - \frac{1}{t}\right)$. I due estremi stanno su un'unica retta per $F$, quindi $t_1 - \frac{1}{t_1} = t_2 - \frac{1}{t_2}$, cioè $(t_1 - t_2)\left(1 + \frac{1}{t_1t_2}\right) = 0$. Poiché $t_1 \neq t_2$, $t_1t_2 = -1$, quindi le tangenti sono perpendicolari. Si incontrano dove $t_1x - ft_1^2 = t_2x - ft_2^2$, cioè in $x = f(t_1 + t_2)$ e $y = ft_1t_2 = -f$, che sta sulla direttrice.
:::
