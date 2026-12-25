---
title: Soluzioni
source: content/N1-calculus/16-elementary-functions/solutions.md
source_hash: "83f29308"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:elem-exp
1. $P_4(1) = 1 + 1 + \tfrac12 + \tfrac16 + \tfrac1{24} = 2.70833$, che è $0.00995$ sotto $e$. $P_4(-1) = 1 - 1 + \tfrac12 - \tfrac16 + \tfrac1{24} = 0.375$, che è $0.0071$ sopra $1/e$.
2. Per il @thm:exp-add, $\exp(x - y) \exp y = \exp x$, e $\exp y \ne 0$, quindi $\exp(x - y) = \exp x / \exp y$.
3. $6x \exp(3x^2)$, per la regola della catena e il @thm:exp-derivative.
:::

::: answer chk:elem-log
1. $\ln(e^3 \sqrt e) = \ln e^{7/2} = 3.5$ e $\exp(2 \ln 3) = (\exp \ln 3)^2 = 9$.
2. Per la regola della catena, $(\ln \ln x)' = \dfrac{1}{\ln x} \cdot \dfrac1x = \dfrac{1}{x \ln x}$.
3. Con $u = e^x$, $u^2 - 3u + 2 = (u - 1)(u - 2) = 0$, quindi $u = 1$ oppure $u = 2$, e $x = 0$ oppure $x = \ln 2$.
:::

::: answer chk:elem-powers
1. $\log_2 1024 = 10$, $\log_{10} 0.001 = -3$, e $\log_3 2 = \ln 2 / \ln 3 = 0.6309$.
2. $(x^x)' = \exp(x \ln x) (\ln x + 1) = x^x (\ln x + 1)$.
3. $5/\ln 2 = 7.2135$, quindi $k = 7$ e $r = 5 - 7 \ln 2 = 0.147970$.
:::

::: answer chk:elem-growth
1. Con $x = 2t$, $x^3 e^{-x/2} = 8 t^3 e^{-t} \to 0$ per la @prop:exp-dominates-polynomials.
2. Con $x = e^t$, $(\ln x)^2/\sqrt x = t^2 / e^{t/2}$, e questa tende a 0 come nel punto 1.
3. $(1 + 2/n)^{3n} = \big((1 + 2/n)^n\big)^3 \to (e^2)^3 = e^6 = 403.43$, per la @prop:elem-exp-limit e la continuità di $y \mapsto y^3$.
:::

::: answer chk:elem-sin-cos
1. $(\sin^2 x)' = 2 \sin x \cos x$ e $(\cos x^2)' = -2x \sin x^2$.
2. $\tfrac12 - \tfrac1{48} = 0.4791667 \le \sin \tfrac12 \le \tfrac12$. Il valore esatto è $0.4794255$.
3. Per l'@eq:elem-addition con $y = x$, $\cos 2x = \cos^2 x - \sin^2 x$, e $\sin^2 x = 1 - \cos^2 x$ dà $2 \cos^2 x - 1$.
:::

::: answer chk:elem-pi
1. $\sin(5\pi/2) = \sin(\pi/2 + 2\pi) = \sin(\pi/2) = \cos 0 = 1$. $\cos(7\pi/2) = \cos(3\pi/2) = -\sin \pi = 0$.
2. Per l'@eq:elem-sin-cos-bounds, $\sin x \ge x - x^3/6 = x(1 - x^2/6) \ge x/3 > 0$ per $0 < x \le 2$.
3. $10/(\pi/2) = 6.366$, quindi $k = 6$ e $r = 10 - 3\pi = 0.575222$. Allora $\sin 10 = \sin(r + 3\pi) = \sin(r + \pi) = -\sin r = -0.5440211$.
:::

::: answer chk:elem-tan
1. $\big(\arctan(1/x)\big)' = \dfrac{1}{1 + 1/x^2} \cdot \Bigl(-\dfrac1{x^2}\Bigr) = -\dfrac{1}{1 + x^2}$. Questa è la derivata di $\pi/2 - \arctan x$. Le due funzioni differiscono per una costante su $(0, \infty)$, e in $x = 1$ entrambe valgono $\pi/4$, quindi $\arctan(1/x) = \pi/2 - \arctan x$.
2. Serve $1/(2n + 1) < 10^{-4}$, quindi $n \ge 5000$.
3. $\tfrac12 - \tfrac1{24} + \tfrac1{160} = 0.4645833$. La serie è alternata e i suoi termini decrescono, quindi l'errore è minore del termine successivo $(1/2)^7/7 = 0.0011161$. Il valore esatto è $0.4636476$, con errore $0.00094$.
:::

::: answer chk:elem-hyperbolic
1. $\tanh' = (\cosh^2 - \sinh^2)/\cosh^2 = 1/\cosh^2 = 1 - \tanh^2$. Poiché $\tanh x = (1 - e^{-2x})/(1 + e^{-2x})$, la funzione tende a 1 per $x \to \infty$ e a $-1$ per $x \to -\infty$, dato che è dispari.
2. $\cosh(\ln 2) = (2 + \tfrac12)/2 = \tfrac54$ e $\sinh(\ln 2) = (2 - \tfrac12)/2 = \tfrac34$.
3. $\dfrac{d}{dy} \ln\big(y + \sqrt{y^2 + 1}\big) = \dfrac{1 + y/\sqrt{y^2 + 1}}{y + \sqrt{y^2 + 1}} = \dfrac{1}{\sqrt{y^2 + 1}}$. Per il @thm:inverse-derivative vale $1/\cosh(\operatorname{arsinh} y) = 1/\sqrt{1 + y^2}$, poiché $\cosh = \sqrt{1 + \sinh^2}$.
:::

::: answer chk:elem-irrational
1. Serve $1/(n!\,n) < 10^{-10}$. Per $n = 12$ la stima è $1.7 \times 10^{-10}$, per $n = 13$ è $1.2 \times 10^{-11}$. Quindi $n = 13$: i 14 termini $1/k!$ con $k = 0, \dots, 13$.
2. $\cos(\pi/12) = \sqrt{(1 + \sqrt3/2)/2} = 0.9659258$ e $\sin(\pi/12) = (1/2)/(2 \cdot 0.9659258) = 0.2588190$. Allora $12 \sin(\pi/12) = 3.1058285$.
3. $f(x) = x(\pi - x)$, $f'' = -2$, e $F(x) = x(\pi - x) + 2$. Quindi $F(0) + F(\pi) = 4$. Due integrazioni per parti danno $\int_0^\pi x(\pi - x) \sin x \, dx = 4$, lo stesso numero.
:::

## Esercizi

::: solution exr:elem-derivatives
1. $\cos x \, e^{\sin x}$, per ogni $x$.
2. $-\sin x / \cos x = -\tan x$, dove $\cos x > 0$, cioè sugli intervalli $(-\pi/2 + 2k\pi, \pi/2 + 2k\pi)$.
3. $(2^x)' = 2^x \ln 2$ per ogni $x$, e $(x^{\sqrt2})' = \sqrt2\, x^{\sqrt2 - 1}$ per $x > 0$.
4. $e^x / (1 + e^{2x})$, per ogni $x$.
5. $\ln x + 1 - 1 = \ln x$, per $x > 0$.
:::

::: solution exr:elem-series-values
1. $1 + 0.1 + 0.005 + 0.0001667 = 1.1051667$. La coda è al massimo $\frac{0.1^4}{4!}(1 + 0.1 + 0.1^2 + \cdots) = 4.63 \times 10^{-6}$. Il valore esatto è $1.1051709$, con errore $4.25 \times 10^{-6}$.
2. $1 - 0.125 + 0.0026042 = 0.8776042$. Il termine successivo è $0.5^6/6! = 2.17 \times 10^{-5}$, quindi l'errore è minore di questo. Il valore esatto è $0.8775826$.
3. $0.2 + 0.008/6 = 0.2013333$. Il valore esatto è $0.2013360$; l'errore è circa pari al termine successivo $0.2^5/120 = 2.7 \times 10^{-6}$.
:::

::: solution exr:elem-log-rules
1. $\ln 8 / \ln 2 = 3 \ln 2 / \ln 2 = 3$, e $e^{3 \ln 2 - \ln 4} = 8/4 = 2$.
2. $(3/2)^x = 7$, quindi $x = \ln 7 / \ln 1.5 = 4.7992$.
3. $\ln\big(x(x - 1)\big) = \ln 6$ e $\ln$ è iniettiva, quindi $x^2 - x - 6 = (x - 3)(x + 2) = 0$. Solo $x = 3$ soddisfa $x > 1$.
4. $\log_{10} 2^{100} = 30.103 > 30$, quindi $2^{100}$ è maggiore.
:::

::: solution exr:elem-limits
1. 1. Questa è la derivata di $\exp$ in 0; l'@eq:elem-exp-near-zero la dà direttamente.
2. 1. Questa è la derivata di $\ln(1 + x)$ in 0.
3. 0. Con $x = e^{-t}$, $x \ln x = -t e^{-t} \to 0$ al variare di $t \to \infty$, per la @prop:exp-dominates-polynomials.
4. 1. $n^{1/n} = \exp(\ln n / n)$, e $\ln n/n \to 0$ per la @prop:elem-log-slow; $\exp$ è continua in 0.
5. 0. Con $t = x \ln 1.01$, il rapporto è $(t/\ln 1.01)^{100} e^{-t}$, un multiplo costante di $t^{100} e^{-t}$.
:::

::: solution exr:elem-special-values
1. $\cos(\pi/6) = \sqrt{1 - 1/4} = \sqrt3/2$, poiché è positiva. Allora $\sin(\pi/3) = 2 \sin(\pi/6) \cos(\pi/6) = \sqrt3/2$ e $\cos(\pi/3) = 1 - 2 \sin^2(\pi/6) = 1/2$.
2. $\sin(3\pi/4) = \cos(\pi/4) = 1/\sqrt2$ per l'@eq:elem-quarter-turn. $\cos(-2\pi/3) = \cos(\pi/6 + \pi/2) = -\sin(\pi/6) = -1/2$. $\tan(5\pi/6) = \tan(-\pi/6) = -1/\sqrt3$, per il periodo $\pi$.
3. $\tan(\pi/3) = \sqrt3$ e $\pi/3 \in (-\pi/2, \pi/2)$, quindi $\arctan \sqrt3 = \pi/3$. Allo stesso modo $\arctan(-1) = -\pi/4$.
:::

::: solution exr:elem-exp-inequalities
1. Sia $g(x) = e^x - 1 - x$. Allora $g(0) = 0$, e $g'(x) = e^x - 1$ è positiva per $x > 0$ e negativa per $x < 0$. Quindi $g$ è strettamente crescente su $[0, \infty)$ e strettamente decrescente su $(-\infty, 0]$, e $g(x) > g(0) = 0$ per $x \ne 0$.
2. Sia $y = \ln(1 + x)$, quindi $y \ne 0$. Il punto 1 dà $1 + x = e^y > 1 + y$, quindi $\ln(1 + x) < x$. Il punto 1 con $-y$ dà $1/(1 + x) = e^{-y} > 1 - y$, quindi $y > 1 - 1/(1 + x) = x/(1 + x)$.
3. Poni $x = 1/n$ nel punto 2. Allora $n \ln(1 + 1/n) < 1$, e $(n + 1) \ln(1 + 1/n) > (n + 1) \cdot \frac{1}{n + 1} = 1$. Applica la funzione crescente $\exp$.
:::

::: solution exr:elem-double-angle
1. $\cos 3x = \cos 2x \cos x - \sin 2x \sin x = (2\cos^2 x - 1)\cos x - 2(1 - \cos^2 x)\cos x = 4\cos^3 x - 3\cos x$. Da $\cos 2x = 1 - 2\sin^2 x$ si ricava $\sin^2 x = (1 - \cos 2x)/2$.
2. $\tan 2x = \dfrac{2 \sin x \cos x}{\cos^2 x - \sin^2 x}$; dividi numeratore e denominatore per $\cos^2 x$.
3. $\int_0^\pi \frac{1 - \cos 2x}{2}\,dx = \Big[\frac x2 - \frac{\sin 2x}{4}\Big]_0^\pi = \frac\pi2$.
:::

::: solution exr:elem-arcsin
1. $\sin' = \cos > 0$ su $(-\pi/2, \pi/2)$, per la @prop:elem-periodic, quindi per la @prop:derivative-sign-monotone il seno è strettamente crescente su $[-\pi/2, \pi/2]$. I suoi valori agli estremi sono $-1$ e $1$, e il @thm:intermediate-value dà l'immagine $[-1, 1]$.
2. Per il @thm:inverse-derivative, $\arcsin' y = 1/\cos(\arcsin y)$. Qui $\arcsin y \in (-\pi/2, \pi/2)$, quindi $\cos(\arcsin y) > 0$, e $\cos^2 = 1 - \sin^2$ dà $\cos(\arcsin y) = \sqrt{1 - y^2}$.
3. In $y = \pm 1$, $\cos(\arcsin y) = \cos(\pm \pi/2) = 0$. Lì il grafico di $\sin$ ha una tangente orizzontale, quindi il grafico di $\arcsin$ ne ha una verticale, e i rapporti incrementali di $\arcsin$ tendono a $\infty$.
:::

::: solution exr:elem-exp-unique
1. Sia $g(x) = f(x) e^{-x}$. Allora $g' = f' e^{-x} - f e^{-x} = 0$, quindi $g$ è costante per la @prop:zero-derivative-constant, e $g = g(0) = 1$. Quindi $f(x) = e^x$.
2. Sia $g(x) = f(x) e^{-cx}$. Allora $g' = (f' - cf) e^{-cx} = 0$, quindi $g = g(0) = f(0)$.
3. Sia $u = f - \sin$. Allora $u'' = -u$ e $u(0) = u'(0) = 0$. Per $E = u^2 + u'^2$, $E' = 2uu' + 2u'u'' = 0$, quindi $E = E(0) = 0$, e $u = 0$.
:::

::: solution exr:elem-ln2-series
1. $L(t) = \ln(1 + t) - \ln(1 - t)$, quindi $L'(t) = \frac{1}{1 + t} + \frac{1}{1 - t} = \frac{2}{1 - t^2}$. La serie $M(t) = 2\sum t^{2k+1}/(2k + 1)$ ha raggio 1, e per il @thm:power-series-differentiable $M'(t) = 2 \sum t^{2k} = 2/(1 - t^2)$. Quindi $(L - M)' = 0$ su $(-1, 1)$, e $L(0) = M(0) = 0$, quindi $L = M$ per la @prop:zero-derivative-constant.
2. $(1 + \tfrac13)/(1 - \tfrac13) = 2$. I termini con $k \ge n$ hanno $2k + 1 \ge 2n + 1$, quindi la coda è al massimo $\frac{2 (1/3)^{2n+1}}{2n + 1} \sum_{j \ge 0} 9^{-j} = \frac{9}{8} \cdot \frac{2 (1/3)^{2n+1}}{2n + 1}$.
3. Le somme parziali sono 0.6666667, 0.6913580, 0.6930041 per $n = 1, 2, 3$, poi 0.6931460474 per $n = 5$ (errore $1.1 \times 10^{-6}$) e 0.693147180550 per $n = 10$ (errore $1.0 \times 10^{-11}$). La stima del punto 2 è $1.13 \times 10^{-15}$ per $n = 14$ e $1.18 \times 10^{-16}$ per $n = 15$, quindi 15 termini danno un errore inferiore a $10^{-15}$. In `float64` la somma coincide allora con $\ln 2$ fino all'ultima cifra.
4. $t = (m - 1)/(m + 1)$. Per $m \in [1/\sqrt2, \sqrt2)$, $|t| \le (\sqrt2 - 1)/(\sqrt2 + 1) = 3 - 2\sqrt2 = 0.172$, quindi ogni nuovo termine è più piccolo di un fattore $t^2 < 0.03$.
:::

::: solution exr:elem-hyperbolic
1. Poni $y = x$ nel punto 3 della @prop:elem-hyperbolic.
2. $\tanh' = 1/\cosh^2 > 0$, come nel @chk:elem-hyperbolic, quindi $\tanh$ è strettamente crescente. $|\sinh x| < \cosh x$, quindi $|\tanh x| < 1$, e $\tanh x \to \pm 1$ per $x \to \pm\infty$; il @thm:intermediate-value dà come immagine $(-1, 1)$. Per risolvere $\tanh x = y$ poni $u = e^{2x}$: allora $y = (u - 1)/(u + 1)$, quindi $u = (1 + y)/(1 - y)$ e $x = \tfrac12 \ln \frac{1 + y}{1 - y}$.
3. $\operatorname{artanh} y = L(y)/2 = y + y^3/3 + y^5/5 + \cdots$ per $|y| < 1$.
:::

::: solution exr:elem-tan-addition
1. Dividi le due formule dell'@eq:elem-addition: $\tan(x + y) = \dfrac{\sin x \cos y + \cos x \sin y}{\cos x \cos y - \sin x \sin y}$, e dividi numeratore e denominatore per $\cos x \cos y$.
2. Sia $a = \arctan \tfrac12$ e $b = \arctan \tfrac13$. Entrambi appartengono a $(0, \pi/4)$, poiché $\arctan$ è crescente e $\arctan 1 = \pi/4$, quindi $a + b \in (0, \pi/2)$. Allora $\tan(a + b) = \frac{1/2 + 1/3}{1 - 1/6} = 1$, e $\tan$ è iniettiva su $(-\pi/2, \pi/2)$, quindi $a + b = \pi/4$.
3. Sia $a = \arctan \tfrac15$ e $b = \arctan \tfrac1{239}$. Allora $\tan 2a = \frac{2/5}{1 - 1/25} = \frac5{12}$ e $\tan 4a = \frac{10/12}{1 - 25/144} = \frac{120}{119}$. Poiché $\tan 2a < 1$, $2a < \pi/4$, quindi $4a \in (0, \pi/2)$, e $4a - b \in (-\pi/2, \pi/2)$. Infine $\tan(4a - b) = \frac{120/119 - 1/239}{1 + 120/(119 \cdot 239)} = \frac{120 \cdot 239 - 119}{119 \cdot 239 + 120} = \frac{28561}{28561} = 1$.
:::

::: hint exr:elem-addition-series
Entrambe le serie convergono assolutamente, quindi si applica il @thm:cauchy-product. I termini di grado $2n + 1$ in $\sin x \cos y$ sono $(-1)^n x^{m} y^{2n+1-m}/(m!\,(2n + 1 - m)!)$ per $m$ dispari, e quelli in $\cos x \sin y$ sono gli stessi per $m$ pari. Insieme danno $\frac{(-1)^n}{(2n + 1)!} \sum_{m=0}^{2n+1} \binom{2n+1}{m} x^m y^{2n+1-m} = \frac{(-1)^n (x + y)^{2n+1}}{(2n + 1)!}$.
:::

::: hint exr:elem-log-integral-route
1. Per il @thm:ftc-first e la regola della catena, la derivata di $x \mapsto L(xy)$ è $y/(xy) = 1/x = L'(x)$, quindi $L(xy) - L(x)$ è costante; poni $x = 1$. 2. $L' = 1/x > 0$; $L(2) > 0$ e $L(1/x) = -L(x)$, quindi $L$ prende valori oltre ogni limite in entrambe le direzioni, e il @thm:intermediate-value completa la dimostrazione. 3. Il @thm:inverse-derivative dà $E' = 1/L'(E) = E$.
:::

::: hint exr:elem-functional-equation
1. $f(x) = f(x/2)^2 \ge 0$, e se $f(x_0) = 0$ allora $f(x) = f(x_0) f(x - x_0) = 0$ per ogni $x$. Allora $f(0) = f(0)^2$ dà $f(0) = 1$. 2. $f(n) = a^n$ per induzione, e $f(p/q)^q = f(p)$. 3. Due funzioni continue che coincidono sui razionali coincidono ovunque, poiché ogni numero reale è limite di razionali. 4. $h(t) = g(e^t)$ soddisfa $h(s + t) = h(s) + h(t)$; applica il punto 3 a $\exp \circ h$. La risposta è $g = c \ln$ per una costante $c$.
:::

::: hint exr:elem-e-bounds
1. $e - (1 + 1/n)^n < (1 + 1/n)^{n+1} - (1 + 1/n)^n = (1 + 1/n)^n / n < e/n$. 2. $n \ln(1 + 1/n) = 1 - \frac{1}{2n} + \varepsilon_n$ con $|\varepsilon_n| \le 1/n^2$, quindi $(1 + 1/n)^n = e \cdot e^{-h_n}$ con $n h_n \to \tfrac12$; usa $(1 - e^{-h})/h \to 1$. 3. Dieci termini $1/k!$, $k \le 9$, contro $n$ di circa $1.4 \times 10^6$.
:::

::: hint exr:elem-pi-three
1. Con $x = \pi/n$: $\frac{2 s_n t_n}{s_n + t_n} = \frac{2n \sin x \tan x}{\sin x + \tan x} = 2n \frac{\sin x}{1 + \cos x} = t_{2n}$, e $s_n t_{2n} = 2n^2 \sin x \tan(x/2) = 4 n^2 \sin^2(x/2) = s_{2n}^2$. 2. $s_{12} = 3.1058285$, $t_{12} = 3.2153903$, $s_{24} = 3.1326286$, $t_{24} = 3.1596599$. 3. $s_{2n} > s_n$, e $t_{2n} - s_n = s_n (t_n - s_n)/(s_n + t_n) < (t_n - s_n)/2$.
:::

::: hint exr:elem-float-cos-tan
1. Usa $\cos(r + k\pi/2)$: i quattro casi restituiscono $\cos r$, $-\sin r$, $-\cos r$, $\sin r$. 2. $1/(6.123 \times 10^{-17}) = 1.633 \times 10^{16}$; Go stampa `1.6331239353195392e+16`. 3. $\cos(\pi/2 - h) = \sin h \approx h$; Go stampa `6.123233995736757e-17`.
:::
