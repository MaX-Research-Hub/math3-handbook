---
title: Il teorema di Fejér
source: content/N8-fourier-analysis/02-convergence-summability/05-fejr-fejer.md
source_hash: "5b7fc7bc"
translator: agent
reviewed_by: ""
---

::: definition def:fejr-cesaro-mean (Media di Cesàro)
Sia $\sum_{n \ge 0} a_n$ una serie di numeri complessi con somme parziali $s_N = a_0 + \dots + a_N$. La sua **media di Cesàro** di ordine $N$ è
$$ \sigma_N = \frac{s_0 + s_1 + \dots + s_N}{N + 1} . $$
La serie è sommabile secondo Cesàro a $s$ se $\sigma_N \to s$. Per una funzione integrabile $f$ sulla circonferenza, le medie di Cesàro della sua serie di Fourier sono $\sigma_N f = \frac{1}{N + 1} \sum_{k=0}^{N} S_k f$, le medie di Fejér di $f$.
:::

::: lean def:fejr-cesaro-mean
:::

Se $s_N \to s$, allora $\sigma_N \to s$. Dato $\varepsilon > 0$, scegli $K$ tale che $|s_k - s| < \varepsilon$ per $k > K$. Allora
$$ |\sigma_N - s| \le \frac{1}{N + 1} \sum_{k=0}^{K} |s_k - s| + \varepsilon , $$
e il primo termine tende a $0$. Il viceversa non vale (@exr:fejr-grandi).

## Il nucleo di Fejér

::: definition def:fejr-fejer-kernel (Nucleo di Fejér)
Per $N \ge 0$ il **nucleo di Fejér** è
$$ F_N(t) = \frac{D_0(t) + D_1(t) + \dots + D_N(t)}{N + 1} . $$
:::

::: lean def:fejr-fejer-kernel
:::

::: proposition prop:fejr-fejer-formula (Il nucleo di Fejér) {lean="none: Mathlib has no Fejér kernel"}
Sia $N \ge 0$.

1. $\sigma_N f = F_N * f$ per ogni $f$ integrabile sulla circonferenza.
2. $F_N(t) = \sum_{n=-N}^{N} \big( 1 - \frac{|n|}{N + 1} \big) e^{int}$.
3. $F_N(t) = \dfrac{1}{N + 1} \, \dfrac{\sin^2 \big( (N + 1) t / 2 \big)}{\sin^2 (t / 2)}$ per $t \notin 2\pi\mathbb{Z}$, e $F_N(0) = N + 1$.
4. $F_N \ge 0$, $\frac{1}{2\pi} \int_{-\pi}^{\pi} F_N = 1$, e $F_N(t) \le \min \big( N + 1, \frac{\pi^2}{(N + 1) t^2} \big)$ per $0 < |t| \le \pi$.
:::

::: proof
La parte 1 segue da $S_k f = D_k * f$ e dalla linearità della convoluzione.

Parte 2. Il termine $e^{int}$ compare in $D_k$ esattamente quando $k \ge |n|$, cioè per $N + 1 - |n|$ indici $k = 0, \dots, N$. Dividi per $N + 1$.

Parte 3. La formula che trasforma il prodotto dei seni in differenza dà $2 \sin \frac{t}{2} \sin \big( (k + \frac12) t \big) = \cos kt - \cos (k + 1) t$. Sommando per $k = 0, \dots, N$ i termini del secondo membro si cancellano a catena e resta $1 - \cos (N + 1) t = 2 \sin^2 \frac{(N + 1) t}{2}$. Dividi per $2 \sin^2 \frac{t}{2}$:
$$ \sum_{k=0}^{N} D_k(t) = \sum_{k=0}^{N} \frac{\sin \big( (k + \frac12) t \big)}{\sin \frac{t}{2}} = \frac{\sin^2 \big( (N + 1) t / 2 \big)}{\sin^2 (t/2)} . $$
In $t = 0$ la parte 2 dà $\sum_n \big( 1 - \frac{|n|}{N + 1} \big) = (2N + 1) - \frac{N (N + 1)}{N + 1} = N + 1$.

Parte 4. La parte 3 mostra che $F_N \ge 0$, e la media è il coefficiente di $e^{i0t}$ nella parte 2, che è $1$. Per la parte 2 e la disuguaglianza triangolare, $F_N(t) \le F_N(0) = N + 1$. Per la parte 3, $\sin^2 \le 1$ al numeratore, e $|\sin \frac{t}{2}| \ge \frac{|t|}{\pi}$ per $|t| \le \pi$, e questo dà la seconda maggiorazione.
:::

La @fig:fejr-fejer confronta i due nuclei.

::: figure fig:fejr-fejer {fig=n8-fejr-fejer width=0.95}
Il nucleo di Dirichlet $D_N$ (linea sottile) e il nucleo di Fejér $F_N$ (linea spessa) per (a) $N = 5$ e (b) $N = 10$. I massimi sono $2N + 1$ e $N + 1$. Il nucleo di Fejér è non negativo e, lontano da $0$, è piccolo.
:::

## Il teorema

::: theorem thm:fejr-fejer (Teorema di Fejér) {lean="none: Mathlib has no Fejér kernel and no Cesàro means of Fourier series"}
Sia $f$ integrabile sulla circonferenza.

1. Se $f$ è continua, allora $\sigma_N f \to f$ uniformemente sulla circonferenza.
2. Se $f \in L^p(\mathbb{T})$ con $1 \le p < \infty$, allora $\lVert \sigma_N f - f \rVert_p \to 0$.
3. Se $f$ è limitata e ha limiti laterali in $\theta$, allora $\sigma_N f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$.
:::

::: proof
I nuclei di Fejér sono buoni nuclei. Le proprietà 1 e 2 della @def:fejr-good-kernel valgono con $A = 1$, per la parte 4 della @prop:fejr-fejer-formula. Per la proprietà 3, sia $\delta \in (0, \pi)$. Su $\delta \le |t| \le \pi$, la parte 3 dà $F_N(t) \le \frac{1}{(N + 1) \sin^2 (\delta/2)}$, quindi
$$ \int_{\delta \le |t| \le \pi} F_N(t) \, dt \le \frac{2\pi}{(N + 1) \sin^2 (\delta / 2)} \to 0 . $$
Ogni $F_N$ è pari. Le parti 2, 3 e 4 del @thm:fejr-good-kernel danno le parti 1, 2 e 3.
:::

Questo è il **teorema di Fejér** [@fejer1900]. A differenza dei criteri della Sezione 2.3, richiede solo la continuità. Ha tre conseguenze.

Primo, i polinomi trigonometrici sono densi in $C(\mathbb{T})$, poiché per la parte 2 della @prop:fejr-fejer-formula
$$ \sigma_N f(\theta) = \sum_{n=-N}^{N} \Big( 1 - \frac{|n|}{N + 1} \Big) \hat f(n) e^{in\theta} $$ {#eq:fejr-fejer-mean}
è un polinomio trigonometrico di grado al più $N$, reale quando $f$ è reale. Questa è la dimostrazione costruttiva, promessa in N3, del @cor:sw-trigonometric, che là derivava dal teorema di Stone-Weierstrass.

Secondo, una funzione è determinata dai suoi coefficienti. Se $f \in L^1(\mathbb{T})$ e $\hat f(n) = 0$ per ogni $n$, allora $\sigma_N f = 0$ per ogni $N$, e la parte 2 con $p = 1$ dà $\lVert f \rVert_1 = 0$, quindi $f = 0$ quasi ovunque.

Terzo, se $f$ è limitata e continua in $\theta$ e la serie converge in $\theta$, allora la sua somma è $f(\theta)$, poiché le medie di Cesàro tendono a $f(\theta)$ per la parte 1 del @thm:fejr-good-kernel.

::: remark rem:fejr-two-proofs (Due dimostrazioni del teorema di Fejér)
N7, *Analisi funzionale*, ha dimostrato la parte 1 con il teorema di Banach-Steinhaus. Le applicazioni $\sigma_N$ su $C(\mathbb{T})$ hanno norma $1$, poiché $F_N \ge 0$ ha media $1$, e $\sigma_N P \to P$ per i polinomi trigonometrici $P$ per l'@eq:fejr-fejer-mean. Poiché questi sono densi, il @thm:omap-banach-steinhaus dà $\sigma_N f \to f$. Quella dimostrazione usa la densità, che viene da N3; la dimostrazione data qui la ottiene. La dimostrazione diretta dà anche la convergenza nei punti, in $L^p$, e una velocità di convergenza (@exr:fejr-rate).
:::

## Punti di Lebesgue

Per la parte 4 della @prop:fejr-fejer-formula, $F_N$ è al più $N + 1$ e decade come $t^{-2}$, come i nuclei studiati in N6. Prolunga $f$ da $[-\pi, \pi)$ a una funzione periodica su $\mathbb{R}$, localmente integrabile; un punto $\theta$ è un punto di Lebesgue di $f$ se lo è di questo prolungamento nel senso della @def:ldiff-lebesgue-point.

::: corollary cor:fejr-lebesgue-points (Convergenza nei punti di Lebesgue) {lean="none: Mathlib has Lebesgue points but no Fejér means of Fourier series"}
Sia $f \in L^1(\mathbb{T})$. In ogni punto di Lebesgue $\theta$ di $f$, $\sigma_N f(\theta) \to f(\theta)$. Quindi $\sigma_N f \to f$ quasi ovunque.
:::

::: proof
Sia $\Phi(r) = \int_{-r}^{r} |f(\theta - t) - f(\theta)| \, dt$ per $0 < r \le \pi$. Poiché $\theta$ è un punto di Lebesgue, $\Phi(r)/(2r) \to 0$ per $r \to 0$. Sia $\varepsilon > 0$ e scegli $\eta \in (0, \pi]$ tale che $\Phi(r) \le 2 \varepsilon r$ per $0 < r \le \eta$. Sia $N + 1 \ge 1/\eta$ e $a = \frac{1}{N + 1}$, in modo che $a \le \eta$, e sia $J \ge 0$ l'intero con $2^J a \le \eta < 2^{J+1} a$. Per la parte 1 della @prop:fejr-fejer-formula e $F_N \ge 0$ con media $1$,
$$ |\sigma_N f(\theta) - f(\theta)| \le \frac{1}{2\pi} \int_{-\pi}^{\pi} F_N(t) \, |f(\theta - t) - f(\theta)| \, dt . $$
Spezza l'integrale in tre parti.

Su $|t| \le a$ usa $F_N \le N + 1 = \frac1a$. Questa parte è al più $\frac{1}{2\pi a} \Phi(a) \le \frac{\varepsilon}{\pi}$.

Sulla corona $2^j a < |t| \le 2^{j+1} a$, per $0 \le j < J$, usa $F_N(t) \le \frac{\pi^2}{(N + 1) t^2} \le \frac{\pi^2}{4^j a}$. Questa parte è al più $\frac{1}{2\pi} \frac{\pi^2}{4^j a} \Phi(2^{j+1} a) \le \frac{\pi}{2 \cdot 4^j a} \, 2 \varepsilon \, 2^{j+1} a = \frac{2\pi \varepsilon}{2^j}$. La somma su $j$ è al più $4 \pi \varepsilon$.

Su $2^J a < |t| \le \pi$, si ha $|t| > \frac{\eta}{2}$, quindi $F_N(t) \le \frac{4 \pi^2}{(N + 1) \eta^2}$. Questa parte è al più $\frac{4 \pi^2}{(N + 1) \eta^2} \big( \lVert f \rVert_1 + |f(\theta)| \big)$, che tende a $0$ per $N \to \infty$.

Quindi $\limsup_N |\sigma_N f(\theta) - f(\theta)| \le (\frac{1}{\pi} + 4\pi) \varepsilon$ per ogni $\varepsilon > 0$. Il prolungamento periodico di $f$ è localmente integrabile, quindi per il @thm:ldiff-lebesgue-differentiation quasi ogni punto è un punto di Lebesgue.
:::

::: remark rem:fejr-maximal (La funzione massimale delle medie di Fejér)
La stessa scomposizione con $|f|$ limita $\sup_N |\sigma_N f|$ con un multiplo della funzione massimale di N6, quindi con il @thm:ldiff-maximal-inequality lo schema usato lì dimostra il corollario senza punti di Lebesgue.
:::

::: check chk:fejr-fejer
1. Calcola $F_1(t) = 1 + \cos t$ dalla parte 2 della @prop:fejr-fejer-formula, e verifica la parte 3 per $N = 1$.
2. Quali sono le medie di Fejér $\sigma_N f$ di $f(\theta) = \cos 3\theta$ per $N = 0, \dots, 4$, e con quale velocità tendono a $f$?
3. Se $f$ è continua e $\hat f(n) = \hat g(n)$ per ogni $n$ con $g$ continua, perché $f = g$ ovunque e non solo quasi ovunque?
:::
