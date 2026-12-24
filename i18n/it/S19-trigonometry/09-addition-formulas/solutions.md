---
title: Soluzioni
source: content/S19-trigonometry/09-addition-formulas/solutions.md
source_hash: "e7432df1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:afm-difference
1. $\cos 15^\circ = \cos 60^\circ \cos 45^\circ + \sin 60^\circ \sin 45^\circ = \frac12 \cdot \frac{\sqrt2}{2} + \frac{\sqrt3}{2} \cdot \frac{\sqrt2}{2} = \frac{\sqrt2 + \sqrt6}{4}$, lo stesso valore di prima.
2. $\cos(x - \pi) = \cos x \cos\pi + \sin x \sin\pi = -\cos x$, poiché $\cos\pi = -1$ e $\sin\pi = 0$.
3. Il membro di sinistra è $\cos 60^\circ = 0.5$. Il membro di destra è circa $(-0.1736)(0.7660) + (0.9848)(0.6428) \approx -0.1330 + 0.6330 = 0.5000$.
:::

::: answer chk:afm-sum
1. $\cos 75^\circ = \cos 45^\circ \cos 30^\circ - \sin 45^\circ \sin 30^\circ = \frac{\sqrt6 - \sqrt2}{4}$, e $\sin 15^\circ = \sin 45^\circ \cos 30^\circ - \cos 45^\circ \sin 30^\circ = \frac{\sqrt6 - \sqrt2}{4}$.
2. Il primo è $\sin 60^\circ = \frac{\sqrt3}{2}$, e il secondo è $\cos 60^\circ = \frac12$.
3. $\sin\left(x + \frac{\pi}{2}\right) = \sin x \cdot 0 + \cos x \cdot 1 = \cos x$, e $\cos(x + \pi) = \cos x \cdot (-1) - \sin x \cdot 0 = -\cos x$.
:::

::: answer chk:afm-tangent
1. $\tan 75^\circ = \frac{1 + \frac{1}{\sqrt3}}{1 - \frac{1}{\sqrt3}} = \frac{\sqrt3 + 1}{\sqrt3 - 1} = \frac{(\sqrt3 + 1)^2}{2} = 2 + \sqrt3$.
2. $\tan(a + b) = \frac{2 + 3}{1 - 6} = -1$. Per $a$ e $b$ acuti, $0^\circ < a + b < 180^\circ$, e l'unico angolo di questo intervallo con tangente $-1$ è $135^\circ$.
3. Le pendenze sono 2 e $-3$, quindi $\tan\varphi = \left| \frac{2 + 3}{1 - 6} \right| = 1$ e $\varphi = 45^\circ$.
:::

::: answer chk:afm-one-wave
1. $R = \sqrt2$, $\cos\varphi = \frac{1}{\sqrt2}$ e $\sin\varphi = -\frac{1}{\sqrt2}$, quindi $\varphi = -\frac{\pi}{4}$ e $\sin x - \cos x = \sqrt2 \sin\left(x - \frac{\pi}{4}\right)$.
2. $R = \sqrt{25 + 144} = 13$. Il valore massimo è 13 e quello minimo è $-13$.
3. $a = -\sqrt3$, $b = 1$ e $R = 2$. Allora $\cos\varphi = -\frac{\sqrt3}{2}$ e $\sin\varphi = \frac12$, quindi $\varphi = \frac{5\pi}{6}$ e $\cos x - \sqrt3 \sin x = 2\sin\left(x + \frac{5\pi}{6}\right)$.
:::

## Esercizi

::: solution exr:afm-exact
(a) $\sin 105^\circ = \sin 60^\circ \cos 45^\circ + \cos 60^\circ \sin 45^\circ = \frac{\sqrt6 + \sqrt2}{4}$.

(b) $\cos 105^\circ = \cos 60^\circ \cos 45^\circ - \sin 60^\circ \sin 45^\circ = \frac{\sqrt2 - \sqrt6}{4}$.

(c) $\tan 105^\circ = \frac{\sqrt6 + \sqrt2}{\sqrt2 - \sqrt6} = -\frac{(\sqrt6 + \sqrt2)^2}{6 - 2} = -\frac{8 + 4\sqrt3}{4} = -2 - \sqrt3$.

(d) $\sin 165^\circ = \sin 135^\circ \cos 30^\circ + \cos 135^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} - \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 - \sqrt2}{4}$.
:::

::: solution exr:afm-one-term
(a) $\sin(3x + x) = \sin 4x$. (b) $\cos(5x - 2x) = \cos 3x$. (c) $\sin(70^\circ - 25^\circ) = \sin 45^\circ = \frac{\sqrt2}{2}$. (d) $\cos\left(x + \frac{\pi}{3}\right)$.
:::

::: solution exr:afm-reduce
(a) $\sin\pi \cos x - \cos\pi \sin x = 0 + \sin x$. (b) $\cos\pi \cos x + \sin\pi \sin x = -\cos x$. (c) $\sin\frac{3\pi}{2} \cos x + \cos\frac{3\pi}{2} \sin x = -\cos x$, poiché l'angolo $\frac{3\pi}{2}$ corrisponde al punto $(0, -1)$. (d) Con le formule per $\sin(x + \pi)$ e $\cos(x + \pi)$, $\tan(\pi + x) = \frac{-\sin x}{-\cos x} = \tan x$.
:::

::: solution exr:afm-quadrants
Nel secondo quadrante il coseno è negativo, quindi $\cos a = -\frac35$. Nel terzo quadrante il seno è negativo, quindi $\sin b = -\frac{12}{13}$. Allora
$$ \sin(a + b) = \frac45 \cdot \left(-\frac{5}{13}\right) + \left(-\frac35\right)\left(-\frac{12}{13}\right) = \frac{16}{65} , \qquad \cos(a - b) = \left(-\frac35\right)\left(-\frac{5}{13}\right) + \frac45 \cdot \left(-\frac{12}{13}\right) = -\frac{33}{65} . $$
:::

::: solution exr:afm-half-third
$\tan(a + b) = \frac{\frac12 + \frac13}{1 - \frac16} = 1$. Poiché $0^\circ < a + b < 180^\circ$, e $45^\circ$ è l'unico angolo in questo intervallo con tangente 1, $a + b = 45^\circ$.
:::

::: solution exr:afm-harmonic-basic
(a) $R = 2$, $\cos\varphi = \frac12$ e $\sin\varphi = \frac{\sqrt3}{2}$, quindi $\sin x + \sqrt3 \cos x = 2\sin\left(x + \frac{\pi}{3}\right)$.

(b) $R = 2\sqrt2$, $\cos\varphi = \frac{1}{\sqrt2}$ e $\sin\varphi = -\frac{1}{\sqrt2}$, quindi $2\sin x - 2\cos x = 2\sqrt2 \sin\left(x - \frac{\pi}{4}\right)$.

(c) $R = 10$, $\cos\varphi = 0.6$ e $\sin\varphi = 0.8$. L'angolo nel primo quadrante con $\cos\varphi = 0.6$ è $\varphi \approx 0.93$, quindi $6\sin x + 8\cos x \approx 10\sin(x + 0.93)$.
:::

::: solution exr:afm-prove
(a) Somma le formule per $\sin(a + b)$ e $\sin(a - b)$. I termini $\pm\cos a \sin b$ si annullano.

(b) Il prodotto è $(\cos a \cos b)^2 - (\sin a \sin b)^2 = \cos^2 a\left(1 - \sin^2 b\right) - \left(1 - \cos^2 a\right)\sin^2 b = \cos^2 a - \sin^2 b$.

(c) Il prodotto è $(\sin a \cos b)^2 - (\cos a \sin b)^2 = \sin^2 a\left(1 - \sin^2 b\right) - \left(1 - \sin^2 a\right)\sin^2 b = \sin^2 a - \sin^2 b$.
:::

::: solution exr:afm-products
(a) $\cos(a - b) + \cos(a + b) = 2\cos a \cos b$ e $\cos(a - b) - \cos(a + b) = 2\sin a \sin b$. Dividi per 2.

(b) $\cos 75^\circ \cos 15^\circ = \frac12(\cos 60^\circ + \cos 90^\circ) = \frac14$, e $\sin 75^\circ \sin 15^\circ = \frac12(\cos 60^\circ - \cos 90^\circ) = \frac14$.
:::

::: solution exr:afm-line-angles
(a) Le pendenze sono 2 e $-\frac13$. Allora $\tan\varphi = \left| \frac{2 + \frac13}{1 - \frac23} \right| = 7$, quindi $\varphi \approx 81.9^\circ$.

(b) La pendenza $m$ va bene quando $\left| \frac{m - 2}{1 + 2m} \right| = 1$. Da $m - 2 = 1 + 2m$ si ottiene $m = -3$, e da $m - 2 = -(1 + 2m)$ si ottiene $m = \frac13$. Le rette sono $y = -3x$ e $y = \frac13 x$.
:::

::: solution exr:afm-range
(a) $R = \sqrt{4 + 1} = \sqrt5$. Il valore massimo è $\sqrt5$ e quello minimo è $-\sqrt5$.

(b) $\cos\left(x + \frac{\pi}{3}\right) = \frac12 \cos x - \frac{\sqrt3}{2} \sin x$, quindi l'espressione è $\left(1 - \frac{\sqrt3}{2}\right)\sin x + \frac12 \cos x$. Allora $R^2 = 1 - \sqrt3 + \frac34 + \frac14 = 2 - \sqrt3$. I valori variano da $-\sqrt{2 - \sqrt3}$ a $\sqrt{2 - \sqrt3} \approx 0.518$.
:::

::: solution exr:afm-triangle
(a) $C = 180^\circ - (A + B)$, quindi per l'@exr:afm-reduce (a), $\sin C = \sin(A + B) = \sin A \cos B + \cos A \sin B$.

(b) $C = 75^\circ$. Per la (a), $\sin C = \frac{\sqrt2}{2} \cdot \frac12 + \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} = \frac{\sqrt2 + \sqrt6}{4}$. Allo stesso modo $\cos C = -\cos(A + B) = -\frac{\sqrt2}{4} + \frac{\sqrt6}{4} = \frac{\sqrt6 - \sqrt2}{4}$.
:::

::: solution exr:afm-cos-picture
$OQ = 1$ forma l'angolo $a + b$ con l'asse $x$, quindi la distanza orizzontale di $Q$ da $O$ è $\cos(a + b)$. D'altra parte, $R$ si trova alla distanza $OP\cos a = \cos a \cos b$ da $O$. Il segmento $PQ = \sin b$ sale verso sinistra, formando un angolo $a$ con la verticale, quindi $Q$ è a sinistra di $P$ di $\sin b \sin a$. Quindi $\cos(a + b) = \cos a \cos b - \sin a \sin b$.
:::

::: solution exr:afm-equal-waves
$\sin\left(t + \frac{2\pi}{3}\right) = -\frac12 \sin t + \frac{\sqrt3}{2}\cos t$. La somma è $\frac12 \sin t + \frac{\sqrt3}{2}\cos t = \sin t \cos\frac{\pi}{3} + \cos t \sin\frac{\pi}{3} = \sin\left(t + \frac{\pi}{3}\right)$. La sua ampiezza è 1, ma l'ampiezza di $2\sin t$ è 2. La somma di due onde uguali dipende dallo sfasamento tra loro.
:::

::: solution exr:afm-two-forms
Primo modo: il membro di sinistra è $\left(\frac{\sqrt3}{2}\sin x + \frac12 \cos x\right) + \left(\frac12 \cos x + \frac{\sqrt3}{2}\sin x\right) = \sqrt3 \sin x + \cos x$, e per il @thm:afm-harmonic questo è $2\sin\left(x + \frac{\pi}{6}\right)$.

Secondo modo: il coseno è pari, quindi $\cos\left(x - \frac{\pi}{3}\right) = \cos\left(\frac{\pi}{3} - x\right) = \cos\left(\frac{\pi}{2} - \left(x + \frac{\pi}{6}\right)\right) = \sin\left(x + \frac{\pi}{6}\right)$. Quindi i due termini a sinistra sono uguali.
:::

::: solution exr:afm-solve-sum
Il membro di sinistra è $\sin\left(x + \frac{\pi}{5}\right)$. Per $0 \le x \le \frac{\pi}{2}$, l'angolo $x + \frac{\pi}{5}$ varia tra $\frac{\pi}{5}$ e $\frac{7\pi}{10}$, e lì il seno vale 1 solo in $\frac{\pi}{2}$. Quindi $x = \frac{\pi}{2} - \frac{\pi}{5} = \frac{3\pi}{10}$.
:::

::: hint exr:afm-tan-triangle
Scrivi $c = \pi - (a + b)$, quindi $\tan c = -\tan(a + b)$.
:::

::: solution exr:afm-tan-triangle
Poiché $c \ne \frac{\pi}{2}$, $\cos(a + b) = -\cos c \ne 0$, quindi $\tan(a + b)$ esiste, e $\tan c = \tan(\pi - (a + b)) = -\tan(a + b)$. Per il @thm:afm-tangent,
$$ \tan c = -\frac{\tan a + \tan b}{1 - \tan a \tan b} , $$
e il denominatore non è 0. Moltiplica per il denominatore: $\tan c - \tan a \tan b \tan c = -\tan a - \tan b$. Questa è la regola. Per il triangolo equilatero, entrambi i membri valgono $3\sqrt3$.
:::

::: hint exr:afm-three-squares
Supponi che i quadrati abbiano lato 1. Trova $\tan a$, $\tan b$ e $\tan c$, e usa l'@exr:afm-half-third.
:::

::: solution exr:afm-three-squares
I vertici in alto a destra sono $(1, 1)$, $(2, 1)$ e $(3, 1)$, quindi $\tan a = 1$, $\tan b = \frac12$ e $\tan c = \frac13$. Quindi $a = 45^\circ$, e per l'@exr:afm-half-third, $b + c = 45^\circ$. Quindi $a + b + c = 90^\circ$.
:::

::: hint exr:afm-turn-formula
La rotazione mantiene la distanza $r$ e aggiunge $\varphi$ all'angolo $\theta$.
:::

::: solution exr:afm-turn-formula
(a) La rotazione porta $(r\cos\theta, r\sin\theta)$ in $(r\cos(\theta + \varphi), r\sin(\theta + \varphi))$. Per il @thm:afm-addition, $r\cos(\theta + \varphi) = r\cos\theta \cos\varphi - r\sin\theta \sin\varphi = x\cos\varphi - y\sin\varphi$ e $r\sin(\theta + \varphi) = r\sin\theta \cos\varphi + r\cos\theta \sin\varphi = y\cos\varphi + x\sin\varphi$.

(b) $\left(2 \cdot \frac12 - 1 \cdot \frac{\sqrt3}{2}, \; 2 \cdot \frac{\sqrt3}{2} + 1 \cdot \frac12\right) = \left(1 - \frac{\sqrt3}{2}, \; \sqrt3 + \frac12\right) \approx (0.134, 2.232)$. Verifica: la sua distanza dall'origine è $\sqrt5$, come per $(2, 1)$.

(c) Per $\varphi = 90^\circ$, $\cos\varphi = 0$ e $\sin\varphi = 1$, quindi $(x, y)$ va in $(-y, x)$.
:::

::: hint exr:afm-three-phase
Sviluppa il secondo e il terzo termine con le formule di addizione e sottrazione, e raccogli i termini con $\sin x$ e con $\cos x$.
:::

::: solution exr:afm-three-phase
Il membro di sinistra è
$$ \sin x\left(1 + \cos\tfrac{2\pi}{3} + \cos\tfrac{4\pi}{3}\right) + \cos x\left(\sin\tfrac{2\pi}{3} + \sin\tfrac{4\pi}{3}\right) . $$
Qui $\cos\frac{2\pi}{3} = \cos\frac{4\pi}{3} = -\frac12$, $\sin\frac{2\pi}{3} = \frac{\sqrt3}{2}$ e $\sin\frac{4\pi}{3} = -\frac{\sqrt3}{2}$. Entrambe le parentesi valgono 0.
:::

::: hint exr:afm-regiomontanus
L'osservatore vede il bordo superiore sotto l'angolo $\beta$ con $\tan\beta = \frac{3}{d}$, e il bordo inferiore sotto l'angolo $\alpha$ con $\tan\alpha = \frac{2}{d}$. Allora $\varphi = \beta - \alpha$.
:::

::: solution exr:afm-regiomontanus
(a) Con il suggerimento e l'@eq:afm-tan-difference,
$$ \tan\varphi = \frac{\frac3d - \frac2d}{1 + \frac{6}{d^2}} = \frac{\frac1d}{\frac{d^2 + 6}{d^2}} = \frac{d}{d^2 + 6} . $$
(b) $\left(d - \sqrt6\right)^2 \ge 0$ dà $d^2 + 6 \ge 2\sqrt6\, d$, con uguaglianza solo per $d = \sqrt6$. Dividi per $2\sqrt6\left(d^2 + 6\right) > 0$.

(c) L'angolo $\varphi$ varia tra $0^\circ$ e $90^\circ$, e lì la tangente è crescente (Capitolo 7). Quindi il valore massimo di $\tan\varphi$ corrisponde al valore massimo di $\varphi$. La distanza ottimale è $d = \sqrt6 \approx 2.45$ m, dove $\tan\varphi = \frac{1}{2\sqrt6} \approx 0.204$ e $\varphi \approx 11.5^\circ$.
:::
