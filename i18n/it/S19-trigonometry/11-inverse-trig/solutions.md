---
title: Soluzioni
source: content/S19-trigonometry/11-inverse-trig/solutions.md
source_hash: "2f8d6a66"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:atr-arcsine
1. $\arcsin\frac{\sqrt3}{2} = \frac{\pi}{3}$, $\arcsin\left(-\frac12\right) = -\frac{\pi}{6}$ e $\arcsin(-1) = -\frac{\pi}{2}$.
2. $\sin(\arcsin 0.3) = 0.3$. Inoltre, $\sin\frac{2\pi}{3} = \frac{\sqrt3}{2}$, quindi $\arcsin\left(\sin\frac{2\pi}{3}\right) = \frac{\pi}{3}$.
3. $\arcsin 0.25 \approx 14.48^\circ \approx 0.2527$.
:::

::: answer chk:atr-arccos-arctan
1. $\arccos\left(-\frac12\right) = \frac{2\pi}{3}$, $\arccos\frac{\sqrt2}{2} = \frac{\pi}{4}$ e $\arctan(-1) = -\frac{\pi}{4}$.
2. L'arcocoseno non è mai negativo. Poiché $\cos\left(-\frac{\pi}{3}\right) = \frac12$, il valore è $\arccos\frac12 = \frac{\pi}{3}$.
3. L'angolo massimo $C$ è opposto al lato 7. Allora $\cos C = \frac{16 + 25 - 49}{2 \cdot 4 \cdot 5} = -0.2$, e $C = \arccos(-0.2) \approx 101.54^\circ$.
:::

::: answer chk:atr-rules
1. $\frac{\pi}{2}$, per il @thm:atr-complement.
2. Sia $a = \arccos\frac{5}{13}$. Allora $\sin a = \frac{12}{13}$ e $\tan a = \frac{12}{5}$. Inoltre, $\cos\left(\arctan\frac34\right) = \frac{1}{\sqrt{1 + 9/16}} = \frac45$.
3. Sia $a = \arctan x$. Allora $\cos 2a = 2\cos^2 a - 1 = \frac{2}{1 + x^2} - 1 = \frac{1 - x^2}{1 + x^2}$.
:::

::: answer chk:atr-sums
1. $\frac14 \cdot \frac35 = \frac{3}{20} < 1$, e $\frac{1/4 + 3/5}{1 - 3/20} = \frac{17/20}{17/20} = 1$. Quindi la somma è $\arctan 1 = \frac{\pi}{4}$.
2. $\frac{1/2 + 1/4}{1 - 1/8} = \frac{3/4}{7/8} = \frac67$, quindi la somma è $\arctan\frac67$.
3. No, poiché $(-2)(-3) = 6 > 1$. L'arcotangente è una funzione dispari, quindi la somma è $-(\arctan 2 + \arctan 3) = -\frac{3\pi}{4}$.
:::

## Esercizi

::: solution exr:atr-values
(a) $\frac{\pi}{4}$ (b) $\frac{3\pi}{4}$ (c) $\frac{\pi}{6}$ (d) $-\frac{\pi}{3}$ (e) $\pi$ (f) $0$
:::

::: solution exr:atr-calculator
(a) $\arcsin 0.3 \approx 0.3047 \approx 17.46^\circ$, $\arccos(-0.8) \approx 2.4981 \approx 143.13^\circ$ e $\arctan 4 \approx 1.3258 \approx 75.96^\circ$.

(b) $x \approx 17.46^\circ$ e $x \approx 180^\circ - 17.46^\circ = 162.54^\circ$. La calcolatrice dà solo il primo.
:::

::: solution exr:atr-domain
(a) No, poiché $1.2 > 1$. (b) No, poiché $\sqrt2 > 1$. (c) Sì, poiché $\frac{\pi}{4} \approx 0.785$ appartiene a $[-1, 1]$. (d) Sì, l'arcotangente è definita per ogni numero reale.
:::

::: solution exr:atr-cancel
(a) $0.4$ (b) $\frac{\pi}{7}$ (c) $\frac{\pi}{7}$, poiché $\sin\frac{6\pi}{7} = \sin\frac{\pi}{7}$ (d) $\frac{\pi}{3}$ (e) $-\frac{\pi}{4}$, poiché $\tan\frac{3\pi}{4} = -1$
:::

::: solution exr:atr-compose
(a) $\frac{12}{13}$ (b) $\cos\left(\arcsin\frac35\right) = \frac45$, quindi la tangente è $\frac34$. (c) $\frac{1}{\sqrt5}$ (d) $\frac{-3/4}{\sqrt{1 + 9/16}} = -\frac35$
:::

::: solution exr:atr-ramp
(a) $\arctan\frac{1}{12} \approx 4.76^\circ$. (b) $\arctan 0.08 \approx 4.57^\circ$. (c) Il coseno dell'angolo è $\frac{1.5}{4} = 0.375$, quindi l'angolo è $\arccos 0.375 \approx 67.98^\circ$.
:::

::: solution exr:atr-reciprocal-pair
Sia $x > 0$ e $a = \arctan x$, quindi $0 < a < \frac{\pi}{2}$. Allora $0 < \frac{\pi}{2} - a < \frac{\pi}{2}$ e
$$ \tan\left(\frac{\pi}{2} - a\right) = \frac{\cos a}{\sin a} = \frac{1}{\tan a} = \frac1x . $$
Quindi $\frac{\pi}{2} - a = \arctan\frac1x$. Per $x < 0$, applica questo a $-x > 0$ e usa il fatto che l'arcotangente è dispari: $\arctan x + \arctan\frac1x = -\left(\arctan(-x) + \arctan\frac{1}{-x}\right) = -\frac{\pi}{2}$.
:::

::: solution exr:atr-double
(a) Sia $a = \arcsin x$. Allora $\cos 2a = 1 - 2\sin^2 a = 1 - 2x^2$.

(b) Sia $a = \arctan x$. Per la @prop:atr-compositions, $\sin 2a = 2\sin a\cos a = 2 \cdot \frac{x}{\sqrt{1 + x^2}} \cdot \frac{1}{\sqrt{1 + x^2}} = \frac{2x}{1 + x^2}$.

(c) Per l'@eq:dha-tan-double, $\tan 2a = \frac{2/3}{1 - 1/9} = \frac34$.
:::

::: solution exr:atr-two-sums
Poiché $\frac12 \cdot \frac15 < 1$, $\arctan\frac12 + \arctan\frac15 = \arctan\frac{7/10}{9/10} = \arctan\frac79$. Inoltre $\frac79 \cdot \frac18 < 1$ e $\arctan\frac79 + \arctan\frac18 = \arctan\frac{65/72}{65/72} = \arctan 1 = \frac{\pi}{4}$.
:::

::: solution exr:atr-graph-sketch
(a) Il grafico dell'arcoseno dilatato di 2 lungo l'asse $x$. Dominio $[-2, 2]$, immagine $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$.

(b) Dominio $[-1, 1]$, immagine $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. Per il @thm:atr-complement, $\arccos x - \frac{\pi}{2} = -\arcsin x$, quindi il grafico è quello dell'arcoseno riflesso rispetto all'asse $x$.

(c) Il grafico dell'arcotangente dilatato di 2 lungo l'asse $y$. Dominio $\mathbb{R}$, immagine $(-\pi, \pi)$, con gli asintoti $y = \pm\pi$.
:::

::: solution exr:atr-solve
(a) $x = \sin\frac{\pi}{3} = \frac{\sqrt3}{2}$. (b) $2x - 1 = \cos\frac{\pi}{3} = \frac12$, quindi $x = \frac34$. (c) $x = \tan 1.5 \approx 14.10$; questo è lecito poiché $1.5 < \frac{\pi}{2}$. (d) Nessuna soluzione, poiché $2 > \frac{\pi}{2}$ e l'arcotangente assume solo valori minori di $\frac{\pi}{2}$. (e) Nessuna soluzione, per lo stesso motivo.
:::

::: solution exr:atr-sin-sin
(a) Per $\frac{\pi}{2} \le x \le \frac{3\pi}{2}$ si ha $-\frac{\pi}{2} \le \pi - x \le \frac{\pi}{2}$, e $\sin(\pi - x) = \sin x$. Quindi $\pi - x$ è l'arcoseno di $\sin x$.

(b) Il grafico sale lungo $y = x$ da $\left(-\frac{\pi}{2}, -\frac{\pi}{2}\right)$ a $\left(\frac{\pi}{2}, \frac{\pi}{2}\right)$, scende lungo $y = \pi - x$ fino a $\left(\frac{3\pi}{2}, -\frac{\pi}{2}\right)$ e risale lungo $y = x - 2\pi$. È un zigzag di segmenti rettilinei con periodo $2\pi$.

(c) Il grafico è il segmento di $y = x$ per $-1 \le x \le 1$. Non è definito fuori da $[-1, 1]$.
:::

::: solution exr:atr-arccos-arctan
Sia $0 < x \le 1$ e $a = \arccos x$, quindi $0 \le a < \frac{\pi}{2}$. Per la @prop:atr-compositions, $\tan a = \frac{\sqrt{1 - x^2}}{x}$, e $a$ appartiene a $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$, quindi $a$ è l'arcotangente di questo numero.

Per $-1 \le x < 0$ l'angolo $a$ appartiene a $\left(\frac{\pi}{2}, \pi\right]$. Allora $a - \pi$ appartiene a $\left(-\frac{\pi}{2}, 0\right]$ e ha la stessa tangente. Quindi $\arccos x = \pi + \arctan\frac{\sqrt{1 - x^2}}{x}$.
:::

::: solution exr:atr-inclination
Pendenza 1: $\frac{\pi}{4} = 45^\circ$. Pendenza $-1$: $\pi - \frac{\pi}{4} = \frac{3\pi}{4} = 135^\circ$. Pendenza $\sqrt3$: $\frac{\pi}{3} = 60^\circ$. Pendenza $-2$: $\pi + \arctan(-2) \approx 2.0344 \approx 116.57^\circ$.
:::

::: hint exr:atr-three-squares-again
In (a), somma prima $\arctan\frac12$ e $\arctan\frac13$. In (b), scrivi $\arctan 2 = \frac{\pi}{2} - \arctan\frac12$.
:::

::: solution exr:atr-three-squares-again
(a) Per l'@ex:atr-grid, $\arctan\frac12 + \arctan\frac13 = \frac{\pi}{4} = \arctan 1$. Quindi la somma dei tre termini è $\frac{\pi}{2}$.

(b) Per l'@eq:atr-reciprocal, $\arctan 1 = \frac{\pi}{2} - \arctan 1$, $\arctan 2 = \frac{\pi}{2} - \arctan\frac12$ e $\arctan 3 = \frac{\pi}{2} - \arctan\frac13$. Somma le tre regole e usa (a): la somma è $\frac{3\pi}{2} - \frac{\pi}{2} = \pi$.
:::

::: hint exr:atr-half-seventh
Prima trova $2\arctan\frac12 = \arctan\frac12 + \arctan\frac12$ come un'unica arcotangente.
:::

::: solution exr:atr-half-seventh
Poiché $\frac12 \cdot \frac12 < 1$, $2\arctan\frac12 = \arctan\frac{1}{1 - 1/4} = \arctan\frac43$. Inoltre, $\frac43 \cdot \left(-\frac17\right) < 1$, e l'arcotangente è dispari, quindi
$$ \arctan\frac43 - \arctan\frac17 = \arctan\frac{4/3 - 1/7}{1 + 4/21} = \arctan\frac{25/21}{25/21} = \arctan 1 = \frac{\pi}{4} . $$
:::

::: hint exr:atr-one-seventh
Per l'@exr:atr-double, $2\arctan\frac13 = \arctan\frac34$.
:::

::: solution exr:atr-one-seventh
Per il @thm:atr-arctan-sum con $\frac13 \cdot \frac13 < 1$, $2\arctan\frac13 = \arctan\frac{2/3}{8/9} = \arctan\frac34$. Inoltre $\frac34 \cdot \frac17 < 1$ e
$$ \arctan\frac34 + \arctan\frac17 = \arctan\frac{3/4 + 1/7}{1 - 3/28} = \arctan\frac{25/28}{25/28} = \frac{\pi}{4} . $$
:::

::: hint exr:atr-arcsin-sum
Sia $a = \arcsin\frac35$ e $b = \arcsin\frac{5}{13}$. Trova $\sin(a + b)$ e $\cos(a + b)$.
:::

::: solution exr:atr-arcsin-sum
Entrambi gli angoli sono acuti, con $\cos a = \frac45$ e $\cos b = \frac{12}{13}$. Per le formule di addizione e sottrazione,
$$ \sin(a + b) = \frac35 \cdot \frac{12}{13} + \frac45 \cdot \frac{5}{13} = \frac{56}{65} , \qquad \cos(a + b) = \frac45 \cdot \frac{12}{13} - \frac35 \cdot \frac{5}{13} = \frac{33}{65} . $$
L'angolo $a + b$ appartiene a $(0, \pi)$ e il suo coseno è positivo, quindi appartiene a $\left(0, \frac{\pi}{2}\right)$. Quindi $a + b$ è l'arcoseno di $\frac{56}{65}$.
:::

::: hint exr:atr-arctan-sum-cases
Segui la dimostrazione del @thm:atr-arctan-sum. Trova il segno di $\cos(a + b)$.
:::

::: solution exr:atr-arctan-sum-cases
Sia $a = \arctan x$ e $b = \arctan y$. Entrambi appartengono a $\left(0, \frac{\pi}{2}\right)$, quindi $0 < a + b < \pi$. Come nella dimostrazione del teorema, $\cos(a + b) = \cos a \cos b\,(1 - xy)$.

(a) Se $xy = 1$, allora $\cos(a + b) = 0$, quindi $a + b = \frac{\pi}{2}$.

(b) Se $xy > 1$, allora $\cos(a + b) < 0$, quindi $\frac{\pi}{2} < a + b < \pi$. L'angolo $a + b - \pi$ appartiene a $\left(-\frac{\pi}{2}, 0\right)$ e ha la stessa tangente $\frac{x + y}{1 - xy}$. Quindi $a + b - \pi = \arctan\frac{x + y}{1 - xy}$.

(c) $\arctan 2 + \arctan 3 = \pi + \arctan(-1) = \frac{3\pi}{4}$.
:::

::: hint exr:atr-telescoping
In (a), usa il @thm:atr-arctan-sum con $x = \frac1n$ e $y = -\frac{1}{n + 1}$. In (b), scrivi ogni termine come una differenza.
:::

::: solution exr:atr-telescoping
(a) Qui $xy = -\frac{1}{n(n + 1)} < 1$, e
$$ \frac{\frac1n - \frac{1}{n + 1}}{1 + \frac{1}{n(n + 1)}} = \frac{\frac{1}{n(n + 1)}}{\frac{n(n + 1) + 1}{n(n + 1)}} = \frac{1}{n^2 + n + 1} . $$
(b) I termini sono i valori per $n = 1, 2, \ldots, N$. Per (a), la somma è
$$ \left(\arctan 1 - \arctan\frac12\right) + \left(\arctan\frac12 - \arctan\frac13\right) + \cdots + \left(\arctan\frac1N - \arctan\frac{1}{N + 1}\right) . $$
Tutti i termini intermedi si annullano, e la somma è $\frac{\pi}{4} - \arctan\frac{1}{N + 1}$.

(c) Quando $N$ diventa grande, $\frac{1}{N + 1}$ si avvicina a 0, e lo stesso vale per la sua arcotangente. La somma si avvicina a $\frac{\pi}{4}$.
:::
