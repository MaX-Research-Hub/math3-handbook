---
title: Soluzioni
source: content/S24-precalculus/06-parametric-curves/solutions.md
source_hash: "8de1d56d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pmc-motion
1. I punti sono $(-3, 4)$, $(-2, 1)$, $(-1, 0)$, $(0, 1)$ e $(1, 4)$. Poiché $t = x + 1$, la curva è la parabola $y = (x + 1)^2$ con vertice $(-1, 0)$, percorsa da sinistra a destra.
2. Per $t = 3$ il punto è $(9, 27 - 9) = (9, 18)$.
3. $t^2 = 4$ dà $t = \pm 2$. Solo $t = -2$ dà $y = -8 + 6 = -2$, quindi il punto passa per $(4, -2)$ una sola volta, per $t = -2$.
4. $x = 2\cos t$, $y = -2\sin t$ per $0 \le t < 2\pi$.
:::

::: answer chk:pmc-eliminate
1. $t = \frac{x - 1}{2}$, quindi $y = 2(x - 1) - 3 = 2x - 5$. La retta è percorsa per intero.
2. $t = x^2$ con $x \ge 0$, quindi $y = x^2 + 1$ per $x \ge 0$: la metà destra della parabola, con vertice $(0, 1)$.
3. $(x - 2)^2 + (y + 1)^2 = 9$: la circonferenza di centro $(2, -1)$ e raggio 3.
4. $x = 1 + 3t$, $y = 2 + 6t$ per $0 \le t \le 1$. Per $t = \frac{1}{3}$ il punto è $(2, 4)$.
:::

::: answer chk:pmc-cycloid
1. $\left(2\left(\frac{\pi}{2} - 1\right), 2\right) = (\pi - 2, 2) \approx (1.14, 2)$.
2. $y = r(1 - \cos t) = 0$ quando $\cos t = 1$, cioè $t = 2\pi k$ con $k$ intero. Il punto si trova allora in $(2\pi kr, 0)$.
3. Il catarifrangente raggiunge il punto più alto per $t = \pi$, quando la ruota ha percorso $\pi r = 0.3\pi \approx 0.94$ metri.
4. $r(1 - \cos t) = r$ quando $\cos t = 0$, cioè $t = \frac{\pi}{2} + k\pi$.
:::

::: answer chk:pmc-lissajous
1. $\sin\left(t + \frac{\pi}{2}\right) = \cos t$, quindi è la circonferenza goniometrica.
2. $\frac{a}{b} = \frac{4}{6} = \frac{2}{3}$, quindi $p = 2$ e $T = \frac{2\pi \cdot 2}{4} = \pi$.
3. Qui $p = 2$ e $q = 5$: il lato destro 2 volte e il lato superiore 5 volte.
4. $\frac{a}{b} = \frac{4}{3}$, quindi $b = 200 \cdot \frac{3}{4} = 150$ hertz.
:::

::: answer chk:pmc-speed
1. $\left(\frac{6 - 2}{2}, \frac{9 - 1}{2}\right) = (2, 4)$.
2. La velocità media è $\left(2, \frac{(t + h)^2 - t^2}{h}\right) = (2, 2t + h)$, che tende a $(2, 2t)$. Per $t = 1$ il modulo è $\sqrt{4 + 4} = 2\sqrt{2} \approx 2.83$.
3. $R = \frac{900\sin 60^\circ}{9.8} \approx 79.5$ metri.
4. Essere alla stessa altezza del centro significa $t = \frac{\pi}{2}$ oppure $\frac{3\pi}{2}$. Il modulo della velocità è $2r\left|\sin\frac{t}{2}\right| = \sqrt{2}\,r$, cioè $\sqrt{2}$ volte la velocità $r$ del centro: $5\sqrt{2} \approx 7.07$ metri al secondo.
:::

## Esercizi

::: solution exr:pmc-table
I punti sono $(-1, 3)$, $(0, 0)$, $(1, -1)$, $(2, 0)$ e $(3, 3)$, percorsi da sinistra a destra. Poiché $t = x - 1$, la curva è la parabola $y = (x - 1)^2 - 1$ con vertice $(1, -1)$.
:::

::: solution exr:pmc-eliminate
(a) $t = y - 4$, quindi $x = 3(y - 4) - 2$, cioè $x - 3y + 14 = 0$: la retta per intero. (b) $t = \frac{1}{x}$, quindi $y = \frac{1}{x^2}$, solo per $x > 0$. (c) $x^2 + y^2 = 16$: la circonferenza per intero, di raggio 4.
:::

::: solution exr:pmc-write
(a) $x = -1 + 4t$, $y = 2 - 2t$ per $0 \le t \le 1$. (b) $x = 2 + 5\cos t$, $y = -3 + 5\sin t$ per $0 \le t < 2\pi$. (c) $x = 4\cos t$, $y = -3\sin t$ per $0 \le t < 2\pi$.
:::

::: solution exr:pmc-cycloid-points
Per $t = \frac{\pi}{3}$: $\left(0.5\left(\frac{\pi}{3} - \frac{\sqrt{3}}{2}\right), 0.5 \cdot \frac{1}{2}\right) \approx (0.09, 0.25)$. Per $t = \pi$: $\left(\frac{\pi}{2}, 1\right) \approx (1.57, 1.00)$. Per $t = \frac{3\pi}{2}$: $\left(0.5\left(\frac{3\pi}{2} + 1\right), 0.5\right) \approx (2.86, 0.50)$.
:::

::: solution exr:pmc-lissajous-count
$\frac{a}{b} = \frac{2}{3}$, quindi $p = 2$, $q = 3$ e $T = \frac{2\pi \cdot 2}{2} = 2\pi$. In un periodo la curva tocca il lato sinistro e quello destro 2 volte ciascuno e quello superiore e quello inferiore 3 volte ciascuno.
:::

::: solution exr:pmc-range
Dobbiamo avere $\frac{225\sin 2\alpha}{9.8} = 20$, quindi $\sin 2\alpha = \frac{196}{225} \approx 0.871$. Allora $2\alpha \approx 60.6^\circ$ oppure $2\alpha \approx 180^\circ - 60.6^\circ = 119.4^\circ$, quindi $\alpha \approx 30.3^\circ$ oppure $\alpha \approx 59.7^\circ$.
:::

::: solution exr:pmc-same-path
Tutte e tre hanno come traiettoria la circonferenza goniometrica. (a) parte da $(1, 0)$ e si muove in senso antiorario con velocità 1. (b) parte da $(0, 1)$ e si muove in senso orario con velocità 1, perché all'inizio $x = \sin t$ cresce e $y = \cos t$ decresce. (c) parte da $(1, 0)$ e si muove in senso antiorario, con angolo $t^2$. Nell'intervallo di tempo da $t$ a $t + h$ l'angolo cresce di $2th + h^2$, quindi la velocità tende a $2t$: il punto parte da fermo e va sempre più veloce.
:::

::: solution exr:pmc-ranges
(a) $y = (2^t)^2 = x^2$, ma $x = 2^t > 0$: la metà destra della parabola, senza l'origine. (b) $y = 1 - 2\sin^2 t = 1 - 2x^2$, per $-1 \le x \le 1$: un arco di parabola, percorso avanti e indietro. (c) $y = x^2$ per $-1 \le x \le 1$, percorso avanti e indietro.
:::

::: solution exr:pmc-line-circle
$(1 + t)^2 + 4t^2 = 1$ dà $5t^2 + 2t = 0$, quindi $t = 0$ oppure $t = -\frac{2}{5}$. I punti sono $(1, 0)$ e $\left(\frac{3}{5}, -\frac{4}{5}\right)$.
:::

::: solution exr:pmc-cusp
La velocità media è $\left(3t^2 + 3th + h^2,\ 2t + h\right)$, che tende a $(3t^2, 2t)$. Per $t = 0$ la velocità è $(0, 0)$: il punto si ferma per un istante. Eliminando $t$ si ottiene $y^3 = x^2$, cioè $y = |x|^{2/3}$. Vicino all'origine i due rami scendono ripidi verso una punta, una cuspide, come le cuspidi della cicloide.
:::

::: solution exr:pmc-ellipse-speed
Con la stessa dimostrazione della @prop:pmc-circle, la velocità è $(-3\sin t, 2\cos t)$. Il suo modulo è $\sqrt{9\sin^2 t + 4\cos^2 t} = \sqrt{4 + 5\sin^2 t}$. Il suo valore massimo, 3, si ha per $t = \frac{\pi}{2}$ e $\frac{3\pi}{2}$, agli estremi $(0, \pm 2)$ dell'asse minore. Il valore minimo, 2, si ha nei vertici $(\pm 3, 0)$.
:::

::: hint exr:pmc-backward
Segui la dimostrazione del @thm:pmc-wheel con $d$ al posto di $r$ nella parte relativa al movimento di rotazione. Il punto si muove all'indietro quando la prima coordinata della velocità è negativa.
:::

::: solution exr:pmc-backward
Come nel @thm:pmc-wheel, la velocità è $(r - d\cos t, d\sin t)$. Il punto si muove all'indietro quando $r - d\cos t < 0$, cioè $\cos t > \frac{r}{d} = 0.9$. In un giro, $-\pi < t \le \pi$, questo vale per $|t| < \arccos 0.9 \approx 0.451$. La frazione è $\frac{2 \cdot 0.451}{2\pi} \approx 0.14$: circa un settimo di ogni giro.
:::

::: hint exr:pmc-arch-symmetric
Usa $\sin(2\pi - t) = -\sin t$ e $\cos(2\pi - t) = \cos t$. L'immagine simmetrica di $(x, y)$ rispetto alla retta $x = \pi r$ è $(2\pi r - x, y)$.
:::

::: solution exr:pmc-arch-symmetric
Per $2\pi - t$ il punto è $\big(r(2\pi - t + \sin t), r(1 - \cos t)\big) = \big(2\pi r - r(t - \sin t), r(1 - \cos t)\big)$. Questo punto è $(2\pi r - x(t), y(t))$, l'immagine simmetrica di $P(t)$ rispetto alla retta $x = \pi r$.
:::

::: hint exr:pmc-eight
$\sin 2t = 2\sin t\cos t$. Per la velocità di $y = \sin 2t$, usa la @prop:pmc-circle con $\omega = 2$.
:::

::: solution exr:pmc-eight
$y^2 = 4\sin^2 t\cos^2 t = 4x^2(1 - x^2)$. Il punto è nell'origine quando $\sin t = 0$, cioè per $t = 0$ e $t = \pi$ in un periodo. La velocità è $(\cos t, 2\cos 2t)$: è $(1, 2)$ per $t = 0$ e $(-1, 2)$ per $t = \pi$. L'angolo $\theta$ tra loro soddisfa $\cos\theta = \frac{-1 + 4}{5} = \frac{3}{5}$, quindi $\theta \approx 53.1^\circ$.
:::

::: hint exr:pmc-never-closes
Nell'origine, $\sin t = 0$ e $\sin\sqrt{2}\,t = 0$. Che cosa dice questo su $t$ e $\sqrt{2}\,t$?
:::

::: solution exr:pmc-never-closes
Se $x = \sin t = 0$, allora $t = m\pi$ con $m$ intero. Se $y = \sin\sqrt{2}\,t = 0$, allora $\sqrt{2}\,t = n\pi$ con $n$ intero. Se $t \ne 0$, allora $m \ne 0$ e dividendo si ottiene $\sqrt{2} = \frac{n}{m}$, che è impossibile perché $\sqrt{2}$ è irrazionale. Quindi $t = 0$. La curva lascia l'origine e non ci torna mai più, quindi non si ripete.
:::

::: hint exr:pmc-ladder
Il punto alla distanza $k$ dalla cima è la cima più $k$ volte il versore che va dalla cima al piede, come nella @prop:pmc-standard.
:::

::: solution exr:pmc-ladder
Il vettore dalla cima al piede è $(\cos t, -\sin t)$, di modulo 1. Quindi il punto alla distanza $k$ dalla cima è $(0, \sin t) + k(\cos t, -\sin t) = \big(k\cos t, (1 - k)\sin t\big)$. Per la @prop:pmc-standard, il punto si muove sull'ellisse $\frac{x^2}{k^2} + \frac{y^2}{(1 - k)^2} = 1$ con semassi $k$ e $1 - k$. Per il punto medio, $k = \frac{1}{2}$, e si ottiene la circonferenza di raggio $\frac{1}{2}$ centrata nell'origine.
:::

::: hint exr:pmc-tangent-top
Due vettori $(a, b)$ e $(c, d)$ sono paralleli quando $ad - bc = 0$. Confronta la velocità con il vettore da $P(t)$ al punto più alto.
:::

::: solution exr:pmc-tangent-top
Il vettore da $P(t)$ al punto più alto $(rt, 2r)$ è $\big(r\sin t, r(1 + \cos t)\big)$, e la velocità è $\big(r(1 - \cos t), r\sin t\big)$. Allora
$$ r\sin t \cdot r\sin t - r(1 + \cos t) \cdot r(1 - \cos t) = r^2\left(\sin^2 t - 1 + \cos^2 t\right) = 0, $$
quindi i due vettori sono paralleli, e la retta nella direzione della velocità passa per il punto più alto. Questo segue anche dal @thm:pmc-wheel: il punto più alto e $T$ sono gli estremi di un diametro, quindi l'angolo in $P$ nel triangolo con questi vertici è retto, per il teorema di Talete.
:::

::: hint exr:pmc-cardioid
La ruota mobile ha centro in $C = (2\cos t, 2\sin t)$. Gli archi che hanno toccato le due ruote hanno la stessa lunghezza. Il raggio $CP$ parte nella direzione $(-1, 0)$.
:::

::: solution exr:pmc-cardioid
Il punto di contatto è ora $Q = (\cos t, \sin t)$. L'arco da $Q$ a $P$ sulla ruota mobile ha lunghezza $t$, uguale all'arco da $(1, 0)$ a $Q$ sulla ruota fissa, perché la ruota non slitta. Il raggio $CQ$ ha direzione $(-\cos t, -\sin t)$, all'angolo $t + \pi$, e il raggio $CP$ è più avanti di un angolo $t$, all'angolo $2t + \pi$. All'inizio il raggio $CP$ era all'angolo $\pi$, quindi la ruota mobile ha girato di $2t$. Quindi $P = C + (\cos(2t + \pi), \sin(2t + \pi)) = (2\cos t - \cos 2t, 2\sin t - \sin 2t)$.

Con $\cos 2t = 2\cos^2 t - 1$ e $\sin 2t = 2\sin t\cos t$,
$$ x - 1 = 2\cos t - 2\cos^2 t = 2(1 - \cos t)\cos t, \qquad y = 2\sin t - 2\sin t\cos t = 2(1 - \cos t)\sin t. $$
Quindi $P - (1, 0) = 2(1 - \cos t)(\cos t, \sin t)$. Poiché $2(1 - \cos t) \ge 0$, la distanza da $(1, 0)$ a $P$ è $2(1 - \cos t)$, e per $t \ne 2\pi k$ la semiretta da $(1, 0)$ a $P$ ha direzione $(\cos t, \sin t)$, all'angolo $t$ con l'asse $x$. La curva è una cardioide, e nel Capitolo 7 la incontriamo di nuovo.
:::
