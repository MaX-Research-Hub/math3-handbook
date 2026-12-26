---
title: Soluzioni
source: content/N8-fourier-analysis/05-fourier-transform/solutions.md
source_hash: "36293315"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ftr-examples
1. $\int_0^1 e^{-2\pi i x \xi} \, dx = \frac{1 - e^{-2\pi i \xi}}{2\pi i \xi} = e^{-\pi i \xi} \, \frac{\sin \pi \xi}{\pi \xi}$, con valore $1$ in $\xi = 0$, cioè la lunghezza di $[0, 1]$.
2. La @prop:res-gaussian-fourier dà $\int e^{-x^2} e^{i\eta x} \, dx = \sqrt\pi \, e^{-\eta^2/4}$. Con $\eta = -2\pi\xi$ la trasformata è $\sqrt\pi \, e^{-\pi^2 \xi^2}$. In $0$ vale $\sqrt\pi = \int e^{-x^2} \, dx$.
3. Per $n$ dispari il fattore è $1 + e^{-2} = 1.1353$. I punti si ottengono moltiplicando la curva per $0.8647$ quando $n$ è pari e per $1.1353$ quando $n$ è dispari, quindi stanno alternativamente sotto e sopra la curva.
:::

::: answer chk:ftr-l1
1. $\mathbf{1}_{[0,1]}(x) = \chi(x - \frac12)$, quindi la trasformata è $e^{-\pi i \xi} \frac{\sin \pi \xi}{\pi \xi}$.
2. $e^{-|x|} \cos 2\pi x = \frac12 (e^{2\pi i x} + e^{-2\pi i x}) e^{-|x|}$ ha trasformata $\frac{1}{1 + 4\pi^2 (\xi - 1)^2} + \frac{1}{1 + 4\pi^2 (\xi + 1)^2}$.
3. La matrice $A$ che scambia le coordinate è ortogonale e simmetrica, quindi la parte 3 della @prop:ftr-rules dà $\hat f(\xi_1, \xi_2) = \hat f(\xi_2, \xi_1)$.
:::

::: answer chk:ftr-convolution
1. La convoluzione è $\Lambda(x) = \max(1 - |x|, 0)$, la lunghezza dell'intersezione di due intervalli. La sua trasformata è $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$.
2. La parte 2, usata due volte, dà $\hat f\,''(0) = -4\pi^2 \int x^2 f$. Poiché $\frac{2}{1 + 4\pi^2 \xi^2} = 2 - 8\pi^2 \xi^2 + \cdots$, vale $\hat f\,''(0) = -16\pi^2$, e $\int x^2 e^{-|x|} \, dx = 4$.
3. Il rettangolo non è una funzione continua, quindi non è di classe $C^1$ e non ha derivata integrabile. La sua trasformata decade soltanto come $\frac{1}{\pi|\xi|}$.
:::

::: answer chk:ftr-gaussian
1. $e^{-\pi y^2/4}$ è $e^{-\pi \delta y^2}$ con $\delta = \frac14$, e ha trasformata $2 e^{-4\pi \xi^2}$. La traslazione di $1$ la moltiplica per $e^{-2\pi i \xi}$, quindi la trasformata è $2 e^{-2\pi i \xi} e^{-4\pi \xi^2}$.
2. $M_2 = \frac{1}{2\pi} M_0 = \frac{1}{2\pi}$ e $M_4 = \frac{3}{2\pi} M_2 = \frac{3}{4\pi^2}$. La formula dà $\frac{2!}{1! \cdot 4\pi}$ e $\frac{4!}{2! \cdot 16\pi^2}$, gli stessi valori.
3. $A = \operatorname{diag}(1, 4)$ con $\sqrt{\det A} = 2$, quindi la trasformata è $\frac12 e^{-\pi (\xi_1^2 + \xi_2^2/4)}$.
:::

::: answer chk:ftr-schwartz
1. Sì: è un polinomio moltiplicato per una gaussiana. No: la derivata $k$-esima di $\sin(e^{x^2})$ contiene $(2x)^k e^{k x^2} \sin^{(k)}(e^{x^2})$, e per $k = 4 > \pi$ il prodotto con $e^{-\pi x^2}$ non è limitato.
2. Il massimo di $x e^{-\pi x^2}$ è in $x = (2\pi)^{-1/2}$, con valore $(2\pi)^{-1/2} e^{-1/2} = 0.24197$.
3. Prendi $\alpha = (1, 0)$ e $\beta = (0, 1)$. La costante è $\frac{-2\pi i}{2\pi i} = -1$, e $g = \partial_1 (x_2 f) = x_2 \, \partial_1 f$. Quindi $\xi_1 \, \partial_2 \hat f = -\widehat{x_2 \, \partial_1 f}$.
:::

::: answer chk:ftr-inversion
1. Entrambi i membri valgono $\int e^{-2\pi y^2} \, dy = \frac{1}{\sqrt2}$.
2. $\check g(x) = \int e^{-\pi \xi^2} e^{2\pi i (x + 1) \xi} \, d\xi = e^{-\pi (x + 1)^2}$.
3. $f(x) = \frac{1}{\pi (1 + x^2)}$, per la riga di Cauchy dell'@ex:ftr-four. Ogni altra $f$ di questo tipo le è uguale quasi ovunque, per il @cor:ftr-injective.
:::

::: answer chk:ftr-table
1. $\frac{1}{a^2 + x^2} = \frac{\pi}{a^2} \, C(\frac{x}{a})$ con $C(x) = \frac{1}{\pi(1 + x^2)}$. La parte 3 della @prop:ftr-rules dà trasformata $\frac{\pi}{a} e^{-2\pi a |\xi|}$.
2. È la parte reale di $\int \hat \Lambda(\xi) e^{2\pi i \xi / 2} \, d\xi = \Lambda(\frac12) = \frac12$.
3. Il primo termine della serie è $\frac{(z/2)^{3/2}}{\Gamma(5/2)}$ con $\Gamma(\frac52) = \frac{3\sqrt\pi}{4}$. Quindi la trasformata in $0$ è $\frac{\pi^{3/2}}{\Gamma(5/2)} = \frac{4\pi}{3}$.
:::

::: answer chk:ftr-link-p3
1. $\varphi(t) = \hat\chi(-\frac{t}{2\pi}) = \frac{\sin(t/2)}{t/2}$.
2. Una legge può non avere una densità, per esempio una massa puntiforme o la legge di Cantor. Il @cor:ftr-injective riguarda funzioni in $L^1$, quindi copre solo le leggi con densità.
3. $\hat f(\xi) = \int_0^\infty e^{-(1 + 2\pi i \xi) x} \, dx = \frac{1}{1 + 2\pi i \xi}$, e $\varphi(t) = \frac{1}{1 - it}$. Allora $|\varphi(t)| = (1 + t^2)^{-1/2}$, che non è integrabile. E non può esserlo, poiché la densità ha un salto in $0$ e la @prop:chf-density la renderebbe continua.
:::

## Soluzioni

::: solution exr:ftr-exp-scaled
Direttamente, $\int e^{-a|x|} e^{-2\pi i x \xi} \, dx = 2 \operatorname{Re} \int_0^\infty e^{-(a + 2\pi i \xi) x} \, dx = 2 \operatorname{Re} \frac{1}{a + 2\pi i \xi} = \frac{2a}{a^2 + 4\pi^2 \xi^2}$. Per la parte 3 della @prop:ftr-rules con $\delta = a$, la trasformata è $\frac1a \cdot \frac{2}{1 + 4\pi^2 \xi^2 / a^2}$, la stessa funzione. In $\xi = 0$ vale $\frac2a = \int e^{-a|x|} \, dx$.
:::

::: solution exr:ftr-gaussian-scaled
La parte 2 del @thm:ftr-gaussian con $\delta = a$ dà $a^{-1/2} e^{-\pi \xi^2 / a}$. Con $a = \frac{1}{2\pi}$, la funzione $e^{-x^2/2}$ ha trasformata $\sqrt{2\pi} \, e^{-2\pi^2 \xi^2}$. La trasformata coincide con la funzione esattamente quando $a^{-1/2} = 1$ e $\frac1a = a$, cioè quando $a = 1$.
:::

::: solution exr:ftr-interval
$\int_a^b e^{-2\pi i x \xi} \, dx = \frac{e^{-2\pi i a \xi} - e^{-2\pi i b \xi}}{2\pi i \xi} = e^{-\pi i (a + b) \xi} \, \frac{\sin \pi (b - a) \xi}{\pi \xi}$. Con $c = \frac{a + b}{2}$ e $\ell = b - a$ si ha $\mathbf{1}_{[a,b]}(x) = \chi(\frac{x - c}{\ell})$ a meno dei due estremi. Le parti 3 e 1 della @prop:ftr-rules danno $\ell \, \hat\chi(\ell \xi) \, e^{-2\pi i c \xi}$, la stessa funzione. Poiché $|\sin t| \le |t|$, il modulo è al più $\ell$, ed è al più $\frac{1}{\pi |\xi|}$, che tende a $0$.
:::

::: solution exr:ftr-modulated
$\cos 2\pi a x = \frac12 (e^{2\pi i a x} + e^{-2\pi i a x})$, quindi la trasformata è $\frac12 \big( e^{-\pi (\xi - a)^2} + e^{-\pi (\xi + a)^2} \big)$. Per $a = 2$ ha due campane di altezza vicina a $\frac12$ centrate in $\pm 2$, con poca massa intorno a $0$. L'oscillazione di frequenza $a$ sposta la massa della trasformata in $\pm a$.
:::

::: solution exr:ftr-triangle
1. $\Lambda$ è pari, quindi $\hat \Lambda(\xi) = 2 \int_0^1 (1 - x) \cos kx \, dx$ con $k = 2\pi\xi$. L'integrazione per parti dà $\int_0^1 (1 - x) \cos kx \, dx = \frac{1 - \cos k}{k^2}$. Quindi $\hat\Lambda(\xi) = \frac{2 (1 - \cos 2\pi\xi)}{4\pi^2 \xi^2} = \frac{\sin^2 \pi \xi}{\pi^2 \xi^2}$, come nella Sezione 5.7.
2. Per il @thm:ftr-convolution, $\Lambda * \Lambda$ ha trasformata $\hat\Lambda^2$, che è integrabile. $\Lambda * \Lambda$ è continua, quindi la parte 2 del @thm:ftr-inversion in $0$ dà $\int \hat\Lambda^2 = (\Lambda * \Lambda)(0) = \int \Lambda(y) \Lambda(-y) \, dy = 2 \int_0^1 (1 - x)^2 \, dx = \frac23$.
:::

::: solution exr:ftr-derivative-gaussian
1. La parte 2 della @prop:ftr-derivative dà $\hat g\,' = \widehat{-2\pi i x g}$. Poiché $\hat g\,'(\xi) = -2\pi \xi e^{-\pi\xi^2}$, si ha $\widehat{xg}(\xi) = \frac{-2\pi\xi}{-2\pi i} e^{-\pi\xi^2} = -i\xi e^{-\pi\xi^2}$.
2. Applicando due volte la parte 2, $\hat g\,'' = \widehat{(-2\pi i x)^2 g} = -4\pi^2 \widehat{x^2 g}$. Poiché $\hat g\,''(\xi) = (4\pi^2 \xi^2 - 2\pi) e^{-\pi\xi^2}$, si ha $\widehat{x^2 g}(\xi) = (\frac{1}{2\pi} - \xi^2) e^{-\pi\xi^2}$.
3. $\hat h(\xi) = (\frac{1}{2\pi} - \xi^2 - \frac{1}{4\pi}) e^{-\pi\xi^2} = -(\xi^2 - \frac{1}{4\pi}) e^{-\pi\xi^2} = -h(\xi)$. La parte 1 dice che $\widehat{xg}$ è $-i$ volte la funzione $\xi \mapsto \xi g(\xi)$. Questi sono gli autovalori $-1$ e $-i$ del Capitolo 6.
:::

::: solution exr:ftr-slow-decay
1. Intorno a $0$, $x^{a-1}$ è integrabile poiché $a > 0$, e $e^{-x}$ rende integrabile la coda. Per $s > 0$ reale, la sostituzione $y = sx$ dà $\int_0^\infty x^{a-1} e^{-sx} \, dx = \Gamma(a) s^{-a}$. Entrambi i membri sono olomorfi in $\operatorname{Re} s > 0$: a sinistra per derivazione sotto il segno di integrale, dominata su $\operatorname{Re} s \ge \sigma > 0$ da $x^{a-1}(1 + x) e^{-\sigma x}$. Per il teorema d'identità lì coincidono. Poni $s = 1 + 2\pi i \xi$.
2. $|\hat f_a(\xi)| = \Gamma(a) (1 + 4\pi^2 \xi^2)^{-a/2}$, che si comporta come $\Gamma(a) (2\pi |\xi|)^{-a}$. Per $a \le 1$ questa funzione non è integrabile. Fissato $p > 0$, la funzione $f_a$ con $a = \min(p, 1)/2$ ha trasformata che non è $O(|\xi|^{-p})$.
:::

::: solution exr:ftr-radial-plane
1. Per la @prop:ftr-radial puoi prendere $\xi = (\rho, 0)$ con $\rho = |\xi|$. In coordinate polari $x = (r \cos\theta, r\sin\theta)$, $\hat f(\xi) = \int_0^\infty g(r) \big( \int_0^{2\pi} e^{-2\pi i \rho r \cos\theta} \, d\theta \big) r \, dr = 2\pi \int_0^\infty g(r) J_0(2\pi\rho r) \, r \, dr$, per il @thm:cvar-polar e il @thm:fub-fubini.
2. La gaussiana dà $\int_0^\infty e^{-\pi r^2} J_0(2\pi\rho r) \, r \, dr = \frac{1}{2\pi} e^{-\pi\rho^2}$. Per $e^{-|x|}$, l'@eq:ftr-exp-rn con $n = 2$ è $\frac{2\pi}{(1 + 4\pi^2\rho^2)^{3/2}}$, quindi $\int_0^\infty e^{-r} J_0(2\pi\rho r) \, r \, dr = (1 + 4\pi^2\rho^2)^{-3/2}$.
:::

::: solution exr:ftr-multiplication-check
Il primo membro dell'@eq:ftr-multiplication è $\int_{-1/2}^{1/2} \frac{2}{1 + 4\pi^2 y^2} \, dy$. Con $u = 2\pi y$ diventa $\frac{2}{\pi} \int_0^\pi \frac{du}{1 + u^2} = \frac2\pi \arctan \pi$. Il secondo membro è $\int e^{-|x|} \hat\chi(x) \, dx$, cioè l'integrale dell'enunciato.
:::

::: solution exr:ftr-heat
1. Applica la trasformata in $x$ per $t$ fisso. Per l'@eq:ftr-decay, $\widehat{\partial_x^2 u} = -4\pi^2 \xi^2 \hat u$, quindi $\partial_t \hat u(t, \xi) = -4\pi^2 \xi^2 \hat u(t, \xi)$ per ogni $\xi$. Poiché $\hat u(t, \xi) \to \hat f(\xi)$ per $t \to 0$, la soluzione è $\hat u(t, \xi) = e^{-4\pi^2 t\xi^2} \hat f(\xi)$.
2. $K_t = G_\delta$ con $\delta = 4\pi t$, quindi $\hat K_t(\xi) = e^{-4\pi^2 t \xi^2}$ per l'@eq:ftr-gauss-kernel. Per il @thm:ftr-convolution, $K_t * f$ ha come trasformata $\hat u(t, \cdot)$, e il @cor:ftr-injective dà $u(t, \cdot) = K_t * f$. La soluzione al tempo $t$ è la media gaussiana dell'@eq:ftr-gauss-means con $\delta = 4\pi t$.
:::

::: solution exr:ftr-lean
L'integrale in Mathlib è l'integrale di Bochner, che vale $0$ per una funzione non integrabile. Se $f$ non è integrabile, allora non lo è nemmeno $x \mapsto e^{-2\pi i x \xi} f(x)$, per ogni $\xi$, poiché le due hanno lo stesso modulo. Quindi `𝓕 f = 0`, e il limite vale subito. Il terzo esempio lo dimostra con `Real.fourierIntegral_convergent_iff`, che dice che la funzione integranda è integrabile esattamente quando lo è `f`. Il secondo esempio è la disuguaglianza $|\hat f(\xi)| \le \lVert f \rVert_1$.

```lean
import Mathlib

open Filter MeasureTheory
open scoped Topology FourierTransform RealInnerProductSpace

example (f : ℝ → ℂ) : Tendsto (𝓕 f) (cocompact ℝ) (𝓝 0) :=
  Real.zero_at_infty_fourier f

example (f : ℝ → ℂ) (ξ : ℝ) : ‖𝓕 f ξ‖ ≤ ∫ x, ‖f x‖ :=
  Real.norm_fourier_le_integral_norm f ξ

example (f : ℝ → ℂ) (hf : ¬ Integrable f) : 𝓕 f = 0 := by
  ext ξ
  rw [Real.fourier_eq, Pi.zero_apply]
  exact integral_undef fun h => hf ((Real.fourierIntegral_convergent_iff ξ).1 h)
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:ftr-trapezoid
Il test `TestTrapezoidError` del pacchetto controlla che l'errore sia $\frac{h^2}{6} = 1.6667 \cdot 10^{-5}$ a meno di $2 \cdot 10^{-8}$ in tutti e dieci i punti, e che la somma su $[-40, 40]$ coincida con la forma chiusa a meno di $10^{-12}$. Sia $w = q e^{-i\theta}$ con $\theta = 2\pi h \xi$. La somma su $h\mathbb{Z}$ è $h \big( 1 + \frac{w}{1 - w} + \frac{\overline w}{1 - \overline w} \big) = h \, \frac{1 - |w|^2}{|1 - w|^2} = \frac{h(1 - q^2)}{1 - 2q\cos\theta + q^2}$. In $\xi = 0$ vale $h \frac{1 + q}{1 - q} = h \coth \frac h2$, che il test dà come $2.0000167$. Da $\coth y = \frac1y + \frac y3 + O(y^3)$ segue $h \coth \frac h2 = 2 + \frac{h^2}{6} + O(h^4)$. Per gli altri valori di $\xi$, sviluppa la forma chiusa in $h$ a $\xi$ fisso: l'errore è $\frac{h^2}{6} + O(h^4)$. Il Capitolo 7 spiega questo errore come $\sum_{k \ne 0} \hat f(\xi + \frac kh) \approx \sum_{k \ne 0} \frac{h^2}{2\pi^2 k^2} = \frac{h^2}{6}$.
:::

::: hint exr:ftr-rl-translation (Suggerimento)
La sostituzione $x \mapsto x - h$ dà $\hat f(\xi) = e^{2\pi i h \cdot \xi} \int f(x - h) e^{-2\pi i x \cdot \xi} \, dx$. Fai la media delle due formule per $\hat f(\xi)$. Per $|\xi| \to \infty$ vale $|h| = \frac{1}{2|\xi|} \to 0$.
:::

::: hint exr:ftr-schwartz-bounds
Per la parte 1, $\int |f| \le \int \frac{dx}{1 + x^2} \cdot \sup (1 + x^2)|f|$. Per la parte 2, l'@eq:ftr-schwartz-rule con $\alpha = \beta = 1$ ha un fattore di modulo $1$ e $g = (xf)' = f + x f'$; applica la parte 1 a $g$. Per la parte 3, $\hat f = f$, e $\lVert f \rVert_{1,1} = 2\pi \sup x^2 e^{-\pi x^2} = \frac2e$. Il secondo membro è $\pi \big( 1 + \frac2e + \frac{1}{\pi e} + \frac{8}{\pi e^2} \big)$.
:::

::: hint exr:ftr-abel-inversion
$P_t(x) = \frac1t C(\frac xt)$ con la densità di Cauchy $C$, quindi la parte 3 della @prop:ftr-rules e la riga di Cauchy danno $\hat P_t$. Per la parte 2, applica il @thm:ftr-multiplication con $g(\xi) = e^{2\pi i x \xi} e^{-2\pi t|\xi|}$, la cui trasformata è $P_t(y - x)$ per la parte 2 dell'@ex:ftr-four e la parte 3 della @prop:ftr-rules. Le code $\int_{|x| > \eta} P_t = 1 - \frac2\pi \arctan \frac\eta t$ tendono a $0$.
:::

::: hint exr:ftr-gaussian-ode
Per la parte 2 della @prop:ftr-derivative, $\hat g\,'$ è la trasformata di $-2\pi i x g = i g'$, e per la parte 1 questa è $i \cdot 2\pi i \xi \hat g = -2\pi \xi \hat g$. Allora $(e^{\pi\xi^2} \hat g)' = 0$, e $\hat g(0) = \int e^{-\pi x^2} \, dx = 1$. Per la parte 3, $e^{-\pi|x|^2}$ è un prodotto di funzioni di una variabile, e il teorema di Fubini scinde la sua trasformata in un prodotto.
:::

::: hint exr:ftr-fourier-integral
Per $F$ pari, $\hat F(\xi) = 2 \int_0^\infty F(\alpha) \cos 2\pi \xi \alpha \, d\alpha$ e $F(x) = 2 \int_0^\infty \hat F(\xi) \cos 2\pi x \xi \, d\xi$; poni $q = 2\pi\xi$. La parte dispari dà una formula con i seni, e sommando le due ottieni $\pi F(x) = \int_0^\infty dq \int F(\alpha) \cos q(x - \alpha) \, d\alpha$. Fourier tratta l'integrale in $q$ come una somma sui punti $q = k \, dq$, una serie in coseni di periodo $\frac{2\pi}{dq}$, ricava $Q$ dai coefficienti di quella serie e fa tendere $dq$ a $0$. In questo modo scambia un limite con una somma infinita. Per il rettangolo, la @prop:ftr-dirichlet-integral dà il limite in ogni punto, con valore $\frac12$ nei salti.
:::

::: hint exr:ftr-schwartz-book
Per la parte 1, se ogni funzione $x^\alpha \partial^\beta f$ è limitata, allora $|x|^2 = \sum_j x_j^2$ dà $|x^\alpha \partial^\beta f(x)| \le |x|^{-2} \sum_j \lVert f \rVert_{\alpha + 2e_j, \beta}$, e questo mostra il decadimento; confronta le seminorme con pesi $(1 + |x|^2)^N$. Per la parte 2, $\lVert g \rVert_p^p \le \lVert g \rVert_\infty^{p-1} \lVert g \rVert_1$, e $\lVert g \rVert_1 \le C \sup (1 + |x|^2)^n |g(x)|$ è al più una somma finita di seminorme di $g = f_k - f$. Per la parte 3, $T(\hat\varphi)$ deve essere ben definita, e questo richiede $\hat\varphi \in \mathcal{S}$, e il @thm:ftr-multiplication mostra che coincide con $\hat f$ quando $T$ è l'integrazione contro una funzione $f \in L^1$.
:::
