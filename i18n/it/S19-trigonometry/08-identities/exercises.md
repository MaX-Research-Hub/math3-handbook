---
title: Esercizi
source: content/S19-trigonometry/08-identities/exercises.md
source_hash: "233f8b0f"
translator: agent
reviewed_by: ""
---

::: exercise exr:idn-from-sine {level=1}
Trova gli altri due valori di $\sin t$, $\cos t$ e $\tan t$.

(a) $\sin t = \frac{5}{13}$ e $\frac{\pi}{2} < t < \pi$ (b) $\cos t = 0.6$ e $\frac{3\pi}{2} < t < 2\pi$ (c) $\sin t = -\frac{\sqrt3}{2}$ e $\pi < t < \frac{3\pi}{2}$ (d) $\cos t = -\frac{7}{25}$ e $\frac{\pi}{2} < t < \pi$
:::

::: exercise exr:idn-from-tan {level=1}
Trova $\sin t$ e $\cos t$.

(a) $\tan t = \frac34$ e $\pi < t < \frac{3\pi}{2}$ (b) $\tan t = -2$ e $\frac{\pi}{2} < t < \pi$ (c) $\tan t = \sqrt3$ e $0 < t < \frac{\pi}{2}$
:::

::: exercise exr:idn-possible {level=1}
Esiste un numero $t$ con questi valori? Spiega perché.

(a) $\sin t = 0.8$ e $\cos t = -0.6$ (b) $\sin t = \cos t = 0.5$ (c) $\sin t = 1$ e $\cos t = 0$ (d) $\tan t = 5$ e $\cos t = 0.2$
:::

::: exercise exr:idn-counter {level=1}
Mostra con un controesempio che l'equazione non è un'identità.

(a) $\cos 2x = 2\cos x$ (b) $\sin x + \cos x = 1$ (c) $\sqrt{\sin^2 x} = \sin x$ (d) $\tan(x + \pi) = -\tan x$
:::

::: exercise exr:idn-simplify {level=1}
Semplifica.

(a) $\cos^2 x + \cos^2 x\tan^2 x$ (b) $\dfrac{\cos^2 x - 1}{\sin x}$ (c) $(1 - \cos x)(1 + \cos x) + \cos^2 x$ (d) $\sin(-x)\sin(\pi - x) + \cos\left(\frac{\pi}{2} - x\right)^2$ (e) $\tan x\cos x$
:::

::: exercise exr:idn-prove {level=2}
Dimostra che l'equazione vale per ogni $x$.

(a) $\cos^4 x - \sin^4 x = 1 - 2\sin^2 x$ (b) $(1 - \sin x)(1 + \sin x) = \cos^2 x$ (c) $\sin^2 x - \sin^2 x\cos^2 x = \sin^4 x$ (d) $(\sin x - \cos x)^2 + (\sin x + \cos x)^2 = 2$
:::

::: exercise exr:idn-prove-fractions {level=2}
Trova il dominio e dimostra l'identità.

(a) $\dfrac{\cos x}{1 - \sin x} = \dfrac{1 + \sin x}{\cos x}$ (b) $\dfrac{\tan x}{1 + \tan^2 x} = \sin x\cos x$ (c) $\dfrac{1}{1 - \sin x} + \dfrac{1}{1 + \sin x} = \dfrac{2}{\cos^2 x}$
:::

::: exercise exr:idn-wrong {level=2}
Trova l'errore. «Poiché $\cos^2 x = 1 - \sin^2 x$, si ha $\cos x = \sqrt{1 - \sin^2 x}$. Quindi $\cos\pi = \sqrt{1 - 0} = 1$.»
:::

::: exercise exr:idn-sum-given {level=2}
Sia $\sin t + \cos t = \frac15$ e $0 < t < \pi$.

(a) Trova $\sin t\cos t$. (b) Trova $\sin t$ e $\cos t$. (c) Trova $\tan t$.
:::

::: exercise exr:idn-param {level=2}
Elimina il parametro $t$ e descrivi il percorso.

(a) $x = 2\cos t$, $y = 2\sin t$ (b) $x = 1 + \cos t$, $y = \sin t - 2$ (c) $x = \sin t$, $y = \cos^2 t$
:::

::: exercise exr:idn-equations {level=2}
Trova tutti gli $x$ con $0 \le x < 2\pi$.

(a) $2\cos^2 x = 1 + \sin x$ (b) $\sin^2 x = 3\cos^2 x$ (c) $\cos^2 x + \cos x = \sin^2 x$
:::

::: exercise exr:idn-range {level=2}
Trova il valore massimo e il valore minimo.

(a) $\sin^2 x + 2\cos^2 x$ (b) $\sin^2 x - \cos x$ (c) $3 - 4\sin^2 x\cos^2 x$
:::

::: exercise exr:idn-sixth {level=3}
Dimostra che $\sin^6 x + \cos^6 x = 1 - 3\sin^2 x\cos^2 x$ per ogni $x$, e trova l'immagine di $\sin^6 x + \cos^6 x$. Usa la @prop:sp-sum-cubes.
:::

::: exercise exr:idn-independent {level=3}
Siano $a$, $b$ e $c$ numeri tali che $a\sin x + b\cos x = c$ per ogni $x$. Dimostra che $a = b = c = 0$. Vale un'affermazione analoga per $a\sin^2 x + b\cos^2 x = c$?
:::

::: exercise exr:idn-tan-bound {level=3}
Dimostra che $\left|\tan x + \dfrac{1}{\tan x}\right| \ge 2$ ovunque entrambi i termini siano definiti. Quando vale l'uguaglianza?
:::

::: exercise exr:idn-rational {level=3}
Sia $m$ un numero razionale e
$$ x = \frac{1 - m^2}{1 + m^2}, \qquad y = \frac{2m}{1 + m^2} . $$
(a) Dimostra che $x^2 + y^2 = 1$. (b) Concludi che esiste un numero $t$ tale che $\cos t = x$ e $\sin t = y$, ed entrambi sono razionali. (c) Trova i punti per $m = \frac12$, $m = \frac23$ e $m = \frac14$, e le terne pitagoriche che se ne ricavano.
:::

::: exercise exr:idn-tan-symmetry {level=3}
Dimostra che $\dfrac{1 - \tan^2 x}{1 + \tan^2 x} = \cos^2 x - \sin^2 x$ ovunque $\cos x \ne 0$.
:::

::: exercise exr:idn-all-rational {level=4}
Sia $(x, y)$ un punto della circonferenza goniometrica con coordinate razionali e $x \ne -1$. Sia $m = \frac{y}{1 + x}$. Dimostra che $x = \frac{1 - m^2}{1 + m^2}$ e $y = \frac{2m}{1 + m^2}$. Quindi le formule dell'@exr:idn-rational danno ogni punto razionale della circonferenza tranne $(-1, 0)$.
:::

::: exercise exr:idn-cauchy {level=4}
Siano $a$ e $b$ numeri.

(a) Dimostra l'identità $(a\sin x + b\cos x)^2 + (a\cos x - b\sin x)^2 = a^2 + b^2$.

(b) Concludi che $|a\sin x + b\cos x| \le \sqrt{a^2 + b^2}$ per ogni $x$.

(c) Usa la @prop:idn-converse per trovare un $x$ per cui vale l'uguaglianza, quando $a$ e $b$ non sono entrambi 0.
:::

## Parliamone

1. Spiega a un amico perché verificare un'equazione per cento numeri non dimostra che sia un'identità, mentre una verifica per un solo numero può smentirla.
2. In molte lingue l'identità fondamentale porta il nome di Pitagora. Che cosa c'entra con i triangoli rettangoli quando $t$ vale $2$ o $-5$?
3. Perché bisogna conoscere il quadrante per trovare $\cos t$ a partire da $\sin t$? Esiste un caso in cui il quadrante non serve?
4. Progetto. Disegna i percorsi $x = a\cos t$, $y = b\sin t$ per diversi numeri $a$ e $b$ con un software di grafici. Poi prova con $x = \cos t$, $y = \sin 2t$ e $x = \cos 3t$, $y = \sin 2t$. Quali di questi percorsi hanno un'equazione che puoi trovare con le identità di questo capitolo?
