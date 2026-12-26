---
title: Buoni nuclei
source: content/N8-fourier-analysis/02-convergence-summability/04-fejr-good-kernels.md
source_hash: "4564e238"
translator: agent
reviewed_by: ""
---

Tre proprietà fanno convergere le convoluzioni con $f$ a $f$.

::: definition def:fejr-good-kernel (Identità approssimata)
Una successione $(K_n)_{n \ge 0}$ di funzioni integrabili sulla circonferenza è un'**identità approssimata**, o una successione di **buoni nuclei**, se

1. $\frac{1}{2\pi} \int_{-\pi}^{\pi} K_n(t) \, dt = 1$ per ogni $n$;
2. esiste un numero $A$ tale che $\frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, dt \le A$ per ogni $n$;
3. per ogni $\delta \in (0, \pi)$, $\int_{\delta \le |t| \le \pi} |K_n(t)| \, dt \to 0$ per $n \to \infty$.

Le stesse definizioni valgono per una famiglia $(K_r)_{0 \le r < 1}$, con $r \to 1$ al posto di $n \to \infty$.
:::

::: lean def:fejr-good-kernel
:::

Se ogni $K_n \ge 0$, la proprietà 2 segue dalla proprietà 1 con $A = 1$.

Una famiglia di questo tipo, i nuclei di Poisson $P_r$, compare nella @prop:harm-kernel-properties, dove abbiamo promesso che lo schema sarebbe tornato con le serie di Fourier. La @prop:ldiff-approximate-identity lo dimostra su $\mathbb{R}^n$ per le dilatazioni. Il teorema seguente è la versione sulla circonferenza.

Per una funzione $f$ sulla circonferenza e per $t$ reale, poni $\tau_t f(\theta) = f(\theta - t)$ e $\lVert g \rVert_p = \big( \frac{1}{2\pi} \int_{-\pi}^{\pi} |g|^p \big)^{1/p}$.

::: theorem thm:fejr-good-kernel (Convoluzione con buoni nuclei) {lean="none: Mathlib has no good kernels on the circle and no convolution on the circle"}
Sia $(K_n)$ una successione di buoni nuclei, con la maggiorazione $A$ della proprietà 2.

1. Se $f$ è limitata e integrabile, e continua in $\theta$, allora $K_n * f(\theta) \to f(\theta)$.
2. Se $f$ è continua sulla circonferenza, allora $K_n * f \to f$ uniformemente.
3. Se $1 \le p < \infty$ e $f \in L^p(\mathbb{T})$, allora $\lVert K_n * f - f \rVert_p \to 0$.
4. Se ogni $K_n$ è pari, e $f$ è limitata e integrabile con limiti laterali in $\theta$, allora $K_n * f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$.
:::

::: proof
Per la proprietà 1, $f(\theta) = \frac{1}{2\pi} \int K_n(t) f(\theta) \, dt$, quindi
$$ K_n * f(\theta) - f(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} K_n(t) \big( f(\theta - t) - f(\theta) \big) \, dt . $$ {#eq:fejr-good-difference}

Parte 1. Sia $\varepsilon > 0$ e scegli $\delta \in (0, \pi)$ tale che $|f(\theta - t) - f(\theta)| < \varepsilon$ per $|t| < \delta$. Spezza l'integrale nell'@eq:fejr-good-difference in $|t| = \delta$. La parte interna è al più $\varepsilon A$ per la proprietà 2, e la parte esterna è al più $\frac{2 \lVert f \rVert_\infty}{2\pi} \int_{\delta \le |t| \le \pi} |K_n|$, che tende a $0$ per la proprietà 3. Quindi $\limsup_n |K_n * f(\theta) - f(\theta)| \le \varepsilon A$ per ogni $\varepsilon > 0$.

Parte 2. Una funzione $f$ continua sulla circonferenza è uniformemente continua, quindi un solo $\delta$ vale per ogni $\theta$ nella parte 1, e il limite non dipende da $\theta$.

Parte 3. Poni $\omega(t) = \lVert \tau_t f - f \rVert_p^p$. Se $F$ è la funzione periodica $f$ moltiplicata per l'indicatrice di $[-2\pi, 2\pi]$, si ha $\omega(t) \le \frac{1}{2\pi} \int_{\mathbb{R}} |F(x - t) - F(x)|^p \, dx$ per $|t| \le \pi$, quindi $\omega(t) \to 0$ per $t \to 0$ per la @prop:lsp-translation. Inoltre $\omega(t) \le 2^p \lVert f \rVert_p^p$.

Per $p > 1$, sia $q$ l'esponente coniugato e scrivi $|K_n| = |K_n|^{1/p} |K_n|^{1/q}$. La disuguaglianza di Hölder nell'@eq:fejr-good-difference dà, per ogni $\theta$,
$$ |K_n * f(\theta) - f(\theta)|^p \le A^{p-1} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, |f(\theta - t) - f(\theta)|^p \, dt , $$
e questo vale anche per $p = 1$. Prendi la media rispetto a $\theta$ e scambia gli integrali con il teorema di Tonelli:
$$ \lVert K_n * f - f \rVert_p^p \le A^{p-1} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} |K_n(t)| \, \omega(t) \, dt . $$
Spezza in $|t| = \delta$ come nella parte 1, con $\omega < \varepsilon$ per $|t| < \delta$ e $\omega$ limitata; nel limite la maggiorazione è al più $A^p \varepsilon$.

Parte 4. Poiché $K_n$ è pari, $\frac{1}{2\pi} \int_0^\pi K_n = \frac12$, e ripiegando l'integrale come nell'@eq:fejr-symmetric ottieni
$$ K_n * f(\theta) - c = \frac{1}{2\pi} \int_0^\pi K_n(t) \varphi(t) \, dt , \qquad c = \tfrac12 \big( f(\theta+) + f(\theta-) \big) , $$
con $\varphi(t) = f(\theta + t) + f(\theta - t) - 2c$. Ora $\varphi(t) \to 0$ per $t \to 0+$ e $|\varphi| \le 4 \lVert f \rVert_\infty$, e si applica il ragionamento della parte 1.
:::

Sulla circonferenza $\cos^2 \frac{t}{2}$ prende il posto di $1 - t^2$ nei nuclei di Landau (@eq:sw-landau, @fig:fejr-good-kernel).

::: example ex:fejr-landau-kernel (I nuclei di Landau sulla circonferenza)
Sia $V_n(t) = \kappa_n \cos^{2n} \frac{t}{2}$, con $\kappa_n > 0$ scelto in modo che $V_n$ abbia media $1$. Nell'integrale della media poni $s = \sin \frac{t}{2}$. Allora $dt = 2 \, ds / \sqrt{1 - s^2} \ge 2 \, ds$, quindi con $c_n$ dell'@eq:sw-landau,
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \cos^{2n} \frac{t}{2} \, dt \ge \frac{1}{2\pi} \int_{-1}^{1} (1 - s^2)^n \, 2 \, ds = \frac{1}{\pi c_n} > \frac{1}{\pi \sqrt n} $$
per la parte 2 del @lem:sw-landau-kernel. Quindi $\kappa_n < \pi \sqrt n$. I $V_n$ sono non negativi con media $1$, e per $\delta \le |t| \le \pi$,
$$ V_n(t) \le \pi \sqrt n \, \cos^{2n} \frac{\delta}{2} \to 0 , $$
poiché $\cos \frac{\delta}{2} < 1$. Quindi i $V_n$ sono buoni nuclei. Poiché $\cos^2 \frac{t}{2} = \frac{1}{4} (2 + e^{it} + e^{-it})$, $V_n$ e $V_n * f$ sono polinomi trigonometrici di grado $n$, e la parte 2 del @thm:fejr-good-kernel dimostra di nuovo il @cor:sw-trigonometric.
:::

::: figure fig:fejr-good-kernel {fig=n8-fejr-good-kernel width=0.95}
(a) I nuclei di Landau $V_5$, $V_{20}$ e $V_{80}$ sulla circonferenza, con i picchi $\kappa_5 = 4.06$, $\kappa_{20} = 7.98$ e $\kappa_{80} = 15.88$; la striscia $|t| < 0.5$ è in ombra. (b) La massa $\frac{1}{2\pi} \int_{\delta \le |t| \le \pi} V_n$ all'esterno della striscia, per $\delta = 0.5$ e $\delta = 0.25$ e $n \le 60$. Tende a $0$ per ogni $\delta$, più lentamente per il $\delta$ più piccolo.
:::

::: check chk:fejr-good-kernels
1. Dimostra che $K_n = (n + 1) \mathbf{1}_{[0, 2\pi/(n+1)]}$ è una successione di buoni nuclei. $K_n * f$ è un polinomio trigonometrico?
2. Perché la proprietà 2 segue dalla proprietà 1 quando $K_n \ge 0$?
3. Quale proprietà dei buoni nuclei non vale per $K_n(t) = 1 + 2 \cos nt$?
:::
