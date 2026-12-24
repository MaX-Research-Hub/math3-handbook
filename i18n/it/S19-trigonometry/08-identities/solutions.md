---
title: Soluzioni
source: content/S19-trigonometry/08-identities/solutions.md
source_hash: "83eef3a6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:idn-pythagorean
1. $\sin\frac{4\pi}{3} = -\frac{\sqrt3}{2}$ e $\cos\frac{4\pi}{3} = -\frac12$. I quadrati sono $\frac34$ e $\frac14$ e la loro somma è 1.
2. $\cos^2 t = \frac{1}{1 + \tan^2 t} = \frac{1}{1 + \frac14} = \frac45$.
3. No. $0.6^2 + 0.7^2 = 0.85 \ne 1$, quindi il punto $(0.7, 0.6)$ non sta sulla circonferenza goniometrica.
:::

::: answer chk:idn-one-value
1. Nel quarto quadrante $\sin t < 0$, quindi $\sin t = -\sqrt{1 - \frac{64}{289}} = -\frac{15}{17}$ e $\tan t = -\frac{15}{8}$.
2. $\cos^2 t = \frac{1}{1 + \frac{9}{16}} = \frac{16}{25}$. Nel secondo quadrante $\cos t = -\frac45$, e $\sin t = \tan t\cos t = \frac35$.
3. $\cos^2 t = 1 - 1 = 0$, quindi $\cos t = 0$ e $\tan t$ non è definita.
:::

::: answer chk:idn-proving
1. Non è un'identità. Per $x = 0$ il membro di sinistra è $\cos\pi = -1$ e quello di destra è 2.
2. $\cos^2 x - \sin^2 x = (1 - \sin^2 x) - \sin^2 x = 1 - 2\sin^2 x$.
3. Il membro di sinistra richiede che $\tan x$ sia definita e diversa da 0, cioè $\cos x \ne 0$ e $\sin x \ne 0$. Il dominio è formato da tutti gli $x$ che non sono multipli di $\frac{\pi}{2}$.
:::

::: answer chk:idn-simplify
1. $\dfrac{\sin^2 x}{1 - \cos x} = \dfrac{(1 - \cos x)(1 + \cos x)}{1 - \cos x} = 1 + \cos x$.
2. $\sin x \cdot \sin x - (-\cos x)\cos x = \sin^2 x + \cos^2 x = 1$.
3. $x = \cos t$ e $\frac{y}{5} = \sin t$, quindi $x^2 + \frac{y^2}{25} = 1$.
:::

## Esercizi

::: solution exr:idn-from-sine
(a) $\cos t = -\frac{12}{13}$ e $\tan t = -\frac{5}{12}$. (b) $\sin t = -0.8$ e $\tan t = -\frac43$. (c) $\cos t = -\frac12$ e $\tan t = \sqrt3$. (d) $\sin t = \frac{24}{25}$ e $\tan t = -\frac{24}{7}$.
:::

::: solution exr:idn-from-tan
(a) $\cos^2 t = \frac{16}{25}$. Nel terzo quadrante, $\cos t = -\frac45$ e $\sin t = -\frac35$. (b) $\cos^2 t = \frac15$. Nel secondo quadrante, $\cos t = -\frac{\sqrt5}{5}$ e $\sin t = -2\cos t = \frac{2\sqrt5}{5}$. (c) $\cos t = \frac12$ e $\sin t = \frac{\sqrt3}{2}$.
:::

::: solution exr:idn-possible
(a) Sì: $0.64 + 0.36 = 1$, quindi per la @prop:idn-converse esiste un tale $t$, nel secondo quadrante. (b) No: $0.25 + 0.25 \ne 1$. (c) Sì, $t = \frac{\pi}{2}$. (d) No: per l'@eq:idn-tangent, $1 + 25 = 26$ dovrebbe essere uguale a $\frac{1}{0.04} = 25$.
:::

::: solution exr:idn-counter
(a) Per $x = 0$: $1 \ne 2$. (b) Per $x = \frac{\pi}{4}$: $\sqrt2 \ne 1$. (c) Per $x = -\frac{\pi}{2}$: $1 \ne -1$. (d) Per $x = \frac{\pi}{4}$: $\tan\frac{5\pi}{4} = 1$, ma $-\tan\frac{\pi}{4} = -1$.
:::

::: solution exr:idn-simplify
(a) $\cos^2 x\,(1 + \tan^2 x) = 1$, per $\cos x \ne 0$. (b) $\frac{-\sin^2 x}{\sin x} = -\sin x$, per $\sin x \ne 0$. (c) $1 - \cos^2 x + \cos^2 x = 1$. (d) $-\sin x \cdot \sin x + \sin^2 x = 0$. (e) $\sin x$, per $\cos x \ne 0$.
:::

::: solution exr:idn-prove
(a) $\cos^4 x - \sin^4 x = (\cos^2 x - \sin^2 x)(\cos^2 x + \sin^2 x) = \cos^2 x - \sin^2 x = 1 - 2\sin^2 x$.

(b) $(1 - \sin x)(1 + \sin x) = 1 - \sin^2 x = \cos^2 x$.

(c) $\sin^2 x - \sin^2 x\cos^2 x = \sin^2 x\,(1 - \cos^2 x) = \sin^2 x \cdot \sin^2 x = \sin^4 x$.

(d) I due quadrati sono $1 - 2\sin x\cos x$ e $1 + 2\sin x\cos x$, per l'@ex:idn-square e la sua versione con il segno meno. La loro somma è 2.
:::

::: solution exr:idn-prove-fractions
(a) Il dominio è $\cos x \ne 0$: allora $\sin^2 x < 1$, quindi $\sin x \ne 1$ e entrambi i denominatori sono diversi da 0. Per tali $x$,
$$ \frac{\cos x}{1 - \sin x} = \frac{\cos^2 x}{(1 - \sin x)\cos x} = \frac{(1 - \sin x)(1 + \sin x)}{(1 - \sin x)\cos x} = \frac{1 + \sin x}{\cos x} . $$
(b) Il dominio è $\cos x \ne 0$. Per l'@eq:idn-tangent, il membro di sinistra è $\tan x\cos^2 x = \frac{\sin x}{\cos x}\cos^2 x = \sin x\cos x$.

(c) Il dominio è $\sin x \ne \pm 1$, cioè $\cos x \ne 0$. Con denominatore comune il membro di sinistra è $\frac{(1 + \sin x) + (1 - \sin x)}{1 - \sin^2 x} = \frac{2}{\cos^2 x}$.
:::

::: solution exr:idn-wrong
Da $\cos^2 x = 1 - \sin^2 x$ segue solo $|\cos x| = \sqrt{1 - \sin^2 x}$, perché $\sqrt{c^2} = |c|$. Il segno di $\cos x$ si ricava dal quadrante. Per $x = \pi$ il punto è $(-1, 0)$ e $\cos\pi = -1$.
:::

::: solution exr:idn-sum-given
(a) Eleva al quadrato: $1 + 2\sin t\cos t = \frac{1}{25}$, quindi $\sin t\cos t = -\frac{12}{25}$.

(b) I numeri $\sin t$ e $\cos t$ hanno somma $\frac15$ e prodotto $-\frac{12}{25}$. Quindi sono le radici di $z^2 - \frac{z}{5} - \frac{12}{25} = 0$, cioè di $(5z - 4)(5z + 3) = 0$. Le radici sono $\frac45$ e $-\frac35$. Per $0 < t < \pi$ il seno è positivo, quindi $\sin t = \frac45$ e $\cos t = -\frac35$.

(c) $\tan t = -\frac43$.
:::

::: solution exr:idn-param
(a) $x^2 + y^2 = 4$: la circonferenza di centro $O$ e raggio 2. (b) $(x - 1)^2 + (y + 2)^2 = 1$: la circonferenza di centro $(1, -2)$ e raggio 1. (c) $y = 1 - \sin^2 t = 1 - x^2$, con $-1 \le x \le 1$: il tratto di parabola da $(-1, 0)$ a $(0, 1)$ a $(1, 0)$. Per la @prop:idn-converse, ogni punto di queste curve viene raggiunto.
:::

::: solution exr:idn-equations
(a) $2 - 2\sin^2 x = 1 + \sin x$ dà $(2\sin x - 1)(\sin x + 1) = 0$. Quindi $\sin x = \frac12$, con $x = \frac{\pi}{6}$ oppure $\frac{5\pi}{6}$, oppure $\sin x = -1$, con $x = \frac{3\pi}{2}$.

(b) Se $\cos x = 0$, allora $\sin^2 x = 1 \ne 0$, quindi $\cos x \ne 0$ per una soluzione. Dividi per $\cos^2 x$: $\tan^2 x = 3$ e $\tan x = \pm\sqrt3$. Le soluzioni sono $\frac{\pi}{3}$, $\frac{2\pi}{3}$, $\frac{4\pi}{3}$ e $\frac{5\pi}{3}$.

(c) $\cos^2 x + \cos x = 1 - \cos^2 x$ dà $(2\cos x - 1)(\cos x + 1) = 0$. Le soluzioni sono $\frac{\pi}{3}$, $\pi$ e $\frac{5\pi}{3}$.
:::

::: solution exr:idn-range
(a) $\sin^2 x + 2\cos^2 x = 1 + \cos^2 x$, con valore minimo 1 per $x = \frac{\pi}{2}$ e valore massimo 2 per $x = 0$.

(b) Con $c = \cos x$: $1 - c^2 - c = \frac54 - \left(c + \frac12\right)^2$, per $-1 \le c \le 1$. Il valore massimo è $\frac54$, per $c = -\frac12$. Quello minimo è per $c = 1$, dove vale $-1$.

(c) Per la dimostrazione della @prop:idn-fourth, $0 \le \sin^2 x\cos^2 x \le \frac14$. Quindi il valore massimo è 3, per $x = 0$, e quello minimo è 2, per $x = \frac{\pi}{4}$.
:::

::: hint exr:idn-sixth
Sia $a = \sin^2 x$ e $b = \cos^2 x$, quindi $a + b = 1$. Allora $a^3 + b^3 = (a + b)(a^2 - ab + b^2) = (a + b)^2 - 3ab = 1 - 3ab$. Poiché $0 \le ab \le \frac14$, l'immagine è $\left[\frac14, 1\right]$, con $\frac14$ per $x = \frac{\pi}{4}$.
:::

::: hint exr:idn-independent
Metti $x = 0$, $x = \pi$ e $x = \frac{\pi}{2}$: $b = c$, $-b = c$ e $a = c$. Quindi $b = c = 0$ e $a = 0$. Per i quadrati l'affermazione è falsa: $\sin^2 x + \cos^2 x = 1$. Ponendo $x = 0$ e $x = \frac{\pi}{2}$ si vede che $a = b = c$ in ogni equazione di questo tipo.
:::

::: hint exr:idn-tan-bound
Per l'@ex:idn-tan-sum, il membro di sinistra è $\frac{1}{|\sin x\cos x|}$. Per la dimostrazione della @prop:idn-fourth, $\sin^2 x\cos^2 x \le \frac14$, quindi $|\sin x\cos x| \le \frac12$. L'uguaglianza vale quando $\sin^2 x = \frac12$, cioè per $x = \frac{\pi}{4} + \frac{k\pi}{2}$.
:::

::: hint exr:idn-rational
(a) $(1 - m^2)^2 + 4m^2 = 1 + 2m^2 + m^4 = (1 + m^2)^2$. (b) Usa la @prop:idn-converse. Le somme, i prodotti e i quozienti di numeri razionali sono razionali. (c) $m = \frac12$ dà $\left(\frac35, \frac45\right)$ e la terna 3, 4, 5. $m = \frac23$ dà $\left(\frac{5}{13}, \frac{12}{13}\right)$ e 5, 12, 13. $m = \frac14$ dà $\left(\frac{15}{17}, \frac{8}{17}\right)$ e 8, 15, 17.
:::

::: hint exr:idn-tan-symmetry
Moltiplica il numeratore e il denominatore per $\cos^2 x$. Il denominatore diventa $\cos^2 x + \sin^2 x = 1$.
:::

::: hint exr:idn-all-rational
$m$ è razionale. Usa $x^2 + y^2 = 1$: $1 + m^2 = \frac{(1 + x)^2 + y^2}{(1 + x)^2} = \frac{2 + 2x}{(1 + x)^2} = \frac{2}{1 + x}$. Quindi $1 - m^2 = 2 - (1 + m^2) = \frac{2x}{1 + x}$. Dividi: $\frac{1 - m^2}{1 + m^2} = x$ e $\frac{2m}{1 + m^2} = \frac{2y}{1 + x} \cdot \frac{1 + x}{2} = y$.
:::

::: hint exr:idn-cauchy
(a) Sviluppa entrambi i quadrati. I termini $\pm 2ab\sin x\cos x$ si annullano e resta $(a^2 + b^2)(\sin^2 x + \cos^2 x)$. (b) Il secondo quadrato non è negativo, quindi il primo è al più $a^2 + b^2$. (c) Sia $R = \sqrt{a^2 + b^2}$. Poiché $\left(\frac{b}{R}\right)^2 + \left(\frac{a}{R}\right)^2 = 1$, esiste un $x$ con $\cos x = \frac{b}{R}$ e $\sin x = \frac{a}{R}$. Allora $a\sin x + b\cos x = \frac{a^2 + b^2}{R} = R$.
:::
