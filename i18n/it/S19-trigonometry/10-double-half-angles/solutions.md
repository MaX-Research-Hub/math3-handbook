---
title: Soluzioni
source: content/S19-trigonometry/10-double-half-angles/solutions.md
source_hash: "f22f98fb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dha-double
1. $\sin a = \frac{12}{13}$, quindi $\sin 2a = 2 \cdot \frac{12}{13} \cdot \frac{5}{13} = \frac{120}{169}$ e $\cos 2a = 2 \cdot \frac{25}{169} - 1 = -\frac{119}{169}$.
2. $2\sin 75^\circ \cos 75^\circ = \sin 150^\circ = \frac12$, e $\cos^2 15^\circ - \sin^2 15^\circ = \cos 30^\circ = \frac{\sqrt3}{2}$.
3. Il prodotto è $\cos^2 x - \sin^2 x$, che è $\cos 2x$ per l'@eq:dha-double.
:::

::: answer chk:dha-half
1. $\sin^2 3x = \frac{1 - \cos 6x}{2}$ e $\cos^2\frac{x}{2} = \frac{1 + \cos x}{2}$.
2. Entrambi gli angoli sono acuti, quindi $\sin 22.5^\circ = \sqrt{\frac{1 - \frac{\sqrt2}{2}}{2}} = \frac{\sqrt{2 - \sqrt2}}{2}$ e $\cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2}$.
3. Qui $\frac{3\pi}{4} < \frac{x}{2} < \pi$, quindi il seno è positivo e il coseno è negativo: $\sin\frac{x}{2} = \sqrt{\frac{1 - \frac19}{2}} = \frac23$ e $\cos\frac{x}{2} = -\sqrt{\frac{1 + \frac19}{2}} = -\frac{\sqrt5}{3}$.
:::

::: answer chk:dha-triple
1. $\sin 3a = 3 \cdot \frac13 - 4 \cdot \frac{1}{27} = \frac{23}{27}$.
2. $\cos 135^\circ = 4\left(\frac{\sqrt2}{2}\right)^3 - 3 \cdot \frac{\sqrt2}{2} = \sqrt2 - \frac{3\sqrt2}{2} = -\frac{\sqrt2}{2}$, che è corretto.
3. $\sin 54^\circ = \cos 36^\circ$, quindi la differenza è $\frac{\sqrt5 + 1}{4} - \frac{\sqrt5 - 1}{4} = \frac24 = \frac12$.
:::

::: answer chk:dha-tangent-half
1. $\sin x = \frac{2/3}{10/9} = \frac35$, $\cos x = \frac{8/9}{10/9} = \frac45$ e $\tan x = \frac34$.
2. $36 - 1 = 35$, $2 \cdot 6 \cdot 1 = 12$ e $36 + 1 = 37$. Verifica: $1225 + 144 = 1369 = 37^2$.
3. $t = \frac{12/13}{1 + 5/13} = \frac{12}{18} = \frac23$.
:::

## Esercizi

::: solution exr:dha-from-sine
$\cos a = -\frac{12}{13}$, poiché $a$ si trova nel secondo quadrante. Quindi $\sin 2a = 2 \cdot \frac{5}{13} \cdot \left(-\frac{12}{13}\right) = -\frac{120}{169}$, $\cos 2a = 1 - \frac{50}{169} = \frac{119}{169}$ e $\tan 2a = -\frac{120}{119}$.
:::

::: solution exr:dha-one-term
(a) $\sin 30^\circ = \frac12$. (b) $\cos 45^\circ = \frac{\sqrt2}{2}$. (c) $\cos\frac{\pi}{6} = \frac{\sqrt3}{2}$. (d) $\tan 45^\circ = 1$.
:::

::: solution exr:dha-half-values
(a) $\cos 22.5^\circ = \sqrt{\frac{1 + \frac{\sqrt2}{2}}{2}} = \frac{\sqrt{2 + \sqrt2}}{2}$.

(b) $75^\circ$ è la metà di $150^\circ$ e $\cos 150^\circ = -\frac{\sqrt3}{2}$, quindi $\sin 75^\circ = \sqrt{\frac{1 + \frac{\sqrt3}{2}}{2}} = \frac{\sqrt{2 + \sqrt3}}{2}$.

(c) $112.5^\circ$ è la metà di $225^\circ$, e $\cos 225^\circ = -\frac{\sqrt2}{2}$. L'angolo $112.5^\circ$ si trova nel secondo quadrante, quindi il suo coseno è negativo: $\cos 112.5^\circ = -\sqrt{\frac{1 - \frac{\sqrt2}{2}}{2}} = -\frac{\sqrt{2 - \sqrt2}}{2}$.

(d) Per la @prop:dha-tan-half con $x = 135^\circ$, $\tan 67.5^\circ = \frac{1 + \frac{\sqrt2}{2}}{\frac{\sqrt2}{2}} = \sqrt2 + 1$.
:::

::: solution exr:dha-squares
(a) $\frac{1 - \cos 6x}{2}$. (b) $2(1 + \cos 2x) - 1 = 1 + 2\cos 2x$. (c) $\sin^2 x \cos^2 x = \frac14 \sin^2 2x = \frac{1 - \cos 4x}{8}$.
:::

::: solution exr:dha-t-values
(a) $1 + t^2 = \frac{10}{9}$, quindi $\sin x = \frac{2/3}{10/9} = \frac35$, $\cos x = \frac{8/9}{10/9} = \frac45$ e $\tan x = \frac34$.

(b) $1 + t^2 = 10$, quindi $\sin x = -\frac{6}{10} = -\frac35$, $\cos x = \frac{1 - 9}{10} = -\frac45$ e $\tan x = \frac{-6}{1 - 9} = \frac34$.
:::

::: solution exr:dha-triple-check
$\cos a = \sqrt{1 - \frac19} = \frac{2\sqrt2}{3}$. Quindi $\sin 3a = 1 - \frac{4}{27} = \frac{23}{27}$ e
$$ \cos 3a = 4 \cdot \frac{16\sqrt2}{27} - 3 \cdot \frac{2\sqrt2}{3} = \frac{64\sqrt2 - 54\sqrt2}{27} = \frac{10\sqrt2}{27} . $$
Verifica: $\frac{529}{729} + \frac{200}{729} = 1$.
:::

::: solution exr:dha-identities
(a) $\frac{1 - \cos 2x}{\sin 2x} = \frac{2\sin^2 x}{2\sin x \cos x} = \frac{\sin x}{\cos x} = \tan x$.

(b) $\cos^4 x - \sin^4 x = \left(\cos^2 x - \sin^2 x\right)\left(\cos^2 x + \sin^2 x\right) = \cos 2x \cdot 1$.

(c) $\sin 4x = 2\sin 2x \cos 2x = 2 \cdot 2\sin x \cos x \cdot \cos 2x$.

(d) $1 + \sin 2x = (\cos x + \sin x)^2$ per l'@ex:dha-square-sum, e $\cos 2x = (\cos x + \sin x)(\cos x - \sin x)$. Poiché $\cos 2x \ne 0$, il fattore $\cos x + \sin x$ non è 0, e possiamo semplificarlo.
:::

::: solution exr:dha-fourth-power
(a) $\cos^4 x = \left(\frac{1 + \cos 2x}{2}\right)^2 = \frac{1 + 2\cos 2x + \cos^2 2x}{4}$, e $\cos^2 2x = \frac{1 + \cos 4x}{2}$. Quindi $\cos^4 x = \frac{2 + 4\cos 2x + 1 + \cos 4x}{8} = \frac{3 + 4\cos 2x + \cos 4x}{8}$.

(b) Allo stesso modo, $\sin^4 x = \frac{3 - 4\cos 2x + \cos 4x}{8}$.

(c) La differenza tra (a) e (b) è $\frac{8\cos 2x}{8} = \cos 2x$, come nel punto (b) dell'@exr:dha-identities.
:::

::: solution exr:dha-range
(a) $2\sin^2 x = 1 - \cos 2x$ e $2\sin x \cos x = \sin 2x$.

(b) Qui i coefficienti sono $1$ e $-1$, quindi $R = \sqrt2$, $\cos\varphi = \frac{1}{\sqrt2}$ e $\sin\varphi = -\frac{1}{\sqrt2}$. Quindi $\varphi = -\frac{\pi}{4}$ e $\sin 2x - \cos 2x = \sqrt2 \sin\left(2x - \frac{\pi}{4}\right)$.

(c) $f(x) = 1 + \sqrt2\sin\left(2x - \frac{\pi}{4}\right)$ varia da $1 - \sqrt2$ a $1 + \sqrt2$. Il valore massimo si ha quando $2x - \frac{\pi}{4} = \frac{\pi}{2}$, per esempio in $x = \frac{3\pi}{8}$.
:::

::: solution exr:dha-rectangle
(a) I vertici superiori sono $(\pm\cos a, \sin a)$. La base è $2\cos a$ e l'altezza è $\sin a$, quindi l'area è $2\sin a \cos a = \sin 2a$. L'area è massima, e vale 1, quando $2a = \frac{\pi}{2}$, cioè $a = \frac{\pi}{4}$. Allora la base $\sqrt2$ è il doppio dell'altezza $\frac{\sqrt2}{2}$.

(b) Il perimetro è $2 \cdot 2\cos a + 2\sin a$. Per il @thm:afm-harmonic, $2\sin a + 4\cos a = \sqrt{20}\sin(a + \varphi)$, quindi il valore massimo è $\sqrt{20} = 2\sqrt5 \approx 4.47$. Si raggiunge per il valore di $a$ con $\sin a = \frac{1}{\sqrt5}$ e $\cos a = \frac{2}{\sqrt5}$, che rientra nell'intervallo ammesso.
:::

::: solution exr:dha-polygon-area
(a) I raggi verso i vertici dividono il poligono in $n$ triangoli isosceli con due lati uguali a 1 e angolo $\frac{2\pi}{n}$ compreso tra loro. Come nell'introduzione, ciascuno ha area $\frac12\sin\frac{2\pi}{n}$.

(b) $n = 4$: $2\sin\frac{\pi}{2} = 2$. $n = 6$: $3\sin\frac{\pi}{3} = \frac{3\sqrt3}{2} \approx 2.60$. $n = 8$: $4\sin\frac{\pi}{4} = 2\sqrt2 \approx 2.83$. $n = 12$: $6\sin\frac{\pi}{6} = 3$. Le aree crescono verso l'area $\pi$ del cerchio.
:::

::: solution exr:dha-double-tan
(a) $\tan 2a = \frac{2/5}{1 - 1/25} = \frac{2/5}{24/25} = \frac{5}{12}$ e $\tan 4a = \frac{10/12}{1 - 25/144} = \frac{5/6}{119/144} = \frac{120}{119}$.

(b) Per l'@eq:afm-tan-difference, $\tan\left(4a - \frac{\pi}{4}\right) = \frac{\frac{120}{119} - 1}{1 + \frac{120}{119}} = \frac{1/119}{239/119} = \frac{1}{239}$.
:::

::: solution exr:dha-chord
(a) Il quadrato della distanza è $(1 - \cos x)^2 + \sin^2 x = 1 - 2\cos x + \cos^2 x + \sin^2 x = 2 - 2\cos x$. Per l'@eq:dha-power, $2 - 2\cos x = 4\sin^2\frac{x}{2}$, e la sua radice quadrata è $2\left|\sin\frac{x}{2}\right|$.

(b) Due vertici consecutivi formano un angolo di $36^\circ$ al centro, quindi il lato è $2\sin 18^\circ = \frac{\sqrt5 - 1}{2} \approx 0.618$.
:::

::: solution exr:dha-triples
(a) $5, 3$: $16, 30, 34$. $6, 5$: $11, 60, 61$. $7, 4$: $33, 56, 65$.

(b) $t = \frac{15/17}{1 + 8/17} = \frac{15}{25} = \frac35$. La regola con $m = 5$ e $n = 3$ dà $16, 30, 34$, il doppio della terna 8, 15, 17.
:::

::: hint exr:dha-cos-product
Moltiplica il prodotto per $\sin 20^\circ$ e usa $2\sin x \cos x = \sin 2x$ tre volte.
:::

::: solution exr:dha-cos-product
Sia $p = \cos 20^\circ \cos 40^\circ \cos 80^\circ$. Allora
$$ 8p\sin 20^\circ = 4\sin 40^\circ \cos 40^\circ \cos 80^\circ = 2\sin 80^\circ \cos 80^\circ = \sin 160^\circ = \sin 20^\circ . $$
Poiché $\sin 20^\circ \ne 0$, si ha $8p = 1$ e $p = \frac18$.
:::

::: hint exr:dha-three-sines
Sviluppa $\sin\left(60^\circ - a\right)\sin\left(60^\circ + a\right)$ con le formule di addizione e sottrazione. È una differenza di due quadrati.
:::

::: solution exr:dha-three-sines
(a) Per l'@eq:afm-addition,
$$ \sin\left(60^\circ - a\right)\sin\left(60^\circ + a\right) = \sin^2 60^\circ \cos^2 a - \cos^2 60^\circ \sin^2 a = \frac34\left(1 - \sin^2 a\right) - \frac14 \sin^2 a = \frac34 - \sin^2 a . $$
Moltiplica per $\sin a$: il prodotto è $\frac34\sin a - \sin^3 a = \frac14\left(3\sin a - 4\sin^3 a\right) = \frac14\sin 3a$.

(b) Con $a = 20^\circ$: $\sin 20^\circ \sin 40^\circ \sin 80^\circ = \frac14 \sin 60^\circ = \frac{\sqrt3}{8}$.
:::

::: hint exr:dha-cubic
Per il punto (a), calcola $3 \cdot 140^\circ$ e $3 \cdot 260^\circ$. Per il punto (b), scrivi $140^\circ = 200^\circ - 60^\circ$ e $260^\circ = 200^\circ + 60^\circ$.
:::

::: solution exr:dha-cubic
(a) $3 \cdot 140^\circ = 420^\circ = 360^\circ + 60^\circ$ e $3 \cdot 260^\circ = 780^\circ = 720^\circ + 60^\circ$. Quindi per ciascuno dei tre angoli $a$ si ha $\cos 3a = \frac12$, e $c = \cos a$ soddisfa $4c^3 - 3c = \frac12$, come nell'@ex:dha-cubic.

(b) Per le formule di addizione e sottrazione,
$$ \cos 140^\circ + \cos 260^\circ = 2\cos 200^\circ \cos 60^\circ = \cos 200^\circ = -\cos 20^\circ , $$
poiché $\cos(x + 180^\circ) = -\cos x$.
:::

::: hint exr:dha-golden-again
Nel punto (b), la somma delle due equazioni è $c + d = 2c^2 - 2d^2 = 2(c - d)(c + d)$. Sia $c$ sia $d$ sono positivi.
:::

::: solution exr:dha-golden-again
(a) $\cos 72^\circ = 2\cos^2 36^\circ - 1$ per l'@eq:dha-double. Inoltre $\cos 144^\circ = 2\cos^2 72^\circ - 1$, e $\cos 144^\circ = \cos\left(180^\circ - 36^\circ\right) = -c$. Quindi $-c = 2d^2 - 1$ e $c = 1 - 2d^2$.

(b) La somma dà $c + d = 2c^2 - 2d^2 = 2(c - d)(c + d)$. Il numero $c + d$ è positivo, quindi possiamo dividere per $c + d$: $1 = 2(c - d)$ e $c - d = \frac12$.

(c) Sostituisci $d = c - \frac12$ in $d = 2c^2 - 1$: $2c^2 - c - \frac12 = 0$, quindi $4c^2 - 2c - 1 = 0$. La radice positiva è $c = \frac{1 + \sqrt5}{4}$, e allora $d = \frac{\sqrt5 - 1}{4}$.
:::

::: hint exr:dha-nested-roots
Per il punto (a), usa $2\cos^2\frac{x}{2} = 1 + \cos x$, e il segno di $\cos\frac{x}{2}$ per $0 \le \frac{x}{2} \le \frac{\pi}{2}$.
:::

::: solution exr:dha-nested-roots
(a) $4\cos^2\frac{x}{2} = 2 + 2\cos x$, e $\cos\frac{x}{2} \ge 0$ poiché $0 \le \frac{x}{2} \le \frac{\pi}{2}$.

(b) Con $x = \frac{\pi}{4}$: $2\cos\frac{\pi}{8} = \sqrt{2 + 2\cos\frac{\pi}{4}} = \sqrt{2 + \sqrt2}$. Con $x = \frac{\pi}{8}$: $2\cos\frac{\pi}{16} = \sqrt{2 + 2\cos\frac{\pi}{8}} = \sqrt{2 + \sqrt{2 + \sqrt2}}$.

(c) Per $k = 3$, il semiperimetro è $8\sin\frac{\pi}{8} \approx 3.0615$. Per $k = 4$ è $16\sin\frac{\pi}{16} \approx 3.1214$. Entrambi sono minori di $\pi \approx 3.1416$, e il secondo è più vicino.
:::

::: hint exr:dha-viete
Per il punto (a), usa l'induzione su $n$ e $\sin y = 2\sin\frac{y}{2}\cos\frac{y}{2}$ con $y = \frac{x}{2^n}$. Per il punto (b), i coseni sono $\cos\frac{\pi}{4}$, $\cos\frac{\pi}{8}$, e così via.
:::

::: solution exr:dha-viete
(a) Per $n = 1$ la formula è $\sin x = 2\sin\frac{x}{2}\cos\frac{x}{2}$. Se vale per $n$, scrivi $\sin\frac{x}{2^n} = 2\sin\frac{x}{2^{n + 1}}\cos\frac{x}{2^{n + 1}}$. Questo dà la formula per $n + 1$.

(b) Con $x = \frac{\pi}{2}$ il membro di sinistra è 1, e i coseni sono $\cos\frac{\pi}{4}, \ldots, \cos\frac{\pi}{2^{n + 1}}$. Per il punto (b) dell'@exr:dha-nested-roots, questi sono i fattori del prodotto. Quindi il prodotto dei primi $n$ fattori è $\frac{1}{2^n \sin\frac{\pi}{2^{n + 1}}}$. Per il punto (c) dell'@exr:dha-nested-roots con $k = n + 1$, il numero $2^{n + 1}\sin\frac{\pi}{2^{n + 1}}$ è il semiperimetro di un poligono inscritto nella circonferenza goniometrica con $2^{n + 1}$ lati. Questo numero si avvicina sempre di più a $\pi$. Quindi $2^n\sin\frac{\pi}{2^{n + 1}}$ si avvicina a $\frac{\pi}{2}$, e il prodotto si avvicina a $\frac{2}{\pi}$.

(c) I fattori sono circa $0.70711$, $0.92388$, $0.98079$ e $0.99518$, e il loro prodotto è circa $0.6376$. Confronta con $\frac{2}{\pi} \approx 0.6366$.
:::
