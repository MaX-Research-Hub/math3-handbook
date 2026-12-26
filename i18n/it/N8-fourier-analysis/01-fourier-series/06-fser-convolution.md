---
title: La convoluzione sulla circonferenza
source: content/N8-fourier-analysis/01-fourier-series/06-fser-convolution.md
source_hash: "8097d7b0"
translator: agent
reviewed_by: ""
---

N6 ha definito la [[convolution-of-functions|convoluzione]] di due funzioni integrabili su $\mathbb{R}^n$ (@def:fub-convolution). Sulla circonferenza lo stesso integrale è esteso a un periodo, con la misura $d\varphi / 2\pi$.

::: definition def:fser-convolution (Convoluzione sulla circonferenza)
Siano $f, g \in L^1(\mathbb{T})$. La **convoluzione sulla circonferenza** di $f$ e $g$ è
$$ (f * g)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - \varphi) \, g(\varphi) \, d\varphi $$ {#eq:fser-convolution}
per ogni $\theta$ in cui l'integrale converge assolutamente.
:::

::: lean def:fser-convolution
:::

Per l'@eq:fser-shift, $f * g$ ha periodo $2\pi$, e l'integrale può essere esteso a qualunque intervallo di lunghezza $2\pi$.

::: theorem thm:fser-convolution (Convoluzione sulla circonferenza) {lean="none: Mathlib has no convolution on the circle and no transform of a convolution of coefficients"}
Siano $f, g, k \in L^1(\mathbb{T})$.

1. L'integrale @eq:fser-convolution converge assolutamente per quasi ogni $\theta$, e $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$.
2. $\widehat{f * g}(n) = \hat f(n) \, \hat g(n)$ per ogni $n \in \mathbb{Z}$.
3. $f * g = g * f$ e $(f * g) * k = f * (g * k)$ quasi ovunque.
4. Se $g \in L^\infty(\mathbb{T})$, allora l'@eq:fser-convolution converge per ogni $\theta$, $f * g$ è continua, e $\lVert f * g \rVert_\infty \le \lVert f \rVert_1 \lVert g \rVert_\infty$. Se $g \in L^p(\mathbb{T})$ con $1 \le p \le \infty$, allora $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$.
:::

::: proof
Dimostriamo le parti 1 e 2. L'@exr:fser-convolution-proof dimostra le parti 3 e 4.

1. La funzione $(\theta, \varphi) \mapsto f(\theta - \varphi) g(\varphi)$ su $[-\pi, \pi]^2$ è misurabile, come nella dimostrazione della @prop:fub-convolution-l1. Per il teorema di Tonelli (@thm:fub-tonelli) e l'@eq:fser-shift,
$$ \frac{1}{4\pi^2} \int_{-\pi}^{\pi} \int_{-\pi}^{\pi} |f(\theta - \varphi)| \, |g(\varphi)| \, d\theta \, d\varphi = \frac{1}{2\pi} \int_{-\pi}^{\pi} |g(\varphi)| \, \lVert f \rVert_1 \, d\varphi = \lVert f \rVert_1 \lVert g \rVert_1 . $$
Nell'altro ordine, il primo membro è $\frac{1}{2\pi} \int \big( \frac{1}{2\pi} \int |f(\theta - \varphi)| |g(\varphi)| \, d\varphi \big) d\theta$. Quindi l'integrale interno è finito per quasi ogni $\theta$, e $|f * g|$ è al più l'integrale interno. Questo dà la maggiorazione.
2. Scrivi $e^{-i n \theta} = e^{-i n (\theta - \varphi)} e^{-i n \varphi}$. Per la parte 1 la funzione $f(\theta - \varphi) g(\varphi) e^{-i n \theta}$ è integrabile sul quadrato, quindi per il teorema di Fubini (@thm:fub-fubini) possiamo integrare prima in $\theta$:
$$ \widehat{f * g}(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} g(\varphi) e^{-i n \varphi} \Big( \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - \varphi) e^{-i n (\theta - \varphi)} \, d\theta \Big) d\varphi = \hat g(n) \, \hat f(n) , $$
poiché l'integrale interno è $\hat f(n)$ per l'@eq:fser-shift.
:::

## Somme parziali e nuclei

Le funzioni $e_m$ estraggono un singolo coefficiente:
$$ (e_m * f)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m (\theta - \varphi)} f(\varphi) \, d\varphi = \hat f(m) \, e^{i m \theta} . $$
Sommando per $|m| \le N$ si scrive la somma parziale @eq:fser-partial-sum come una convoluzione,
$$ S_N f = D_N * f , \qquad D_N(\theta) = \sum_{|n| \le N} e^{i n \theta} . $$ {#eq:fser-partial-sum-kernel}
Il polinomio trigonometrico $D_N$ è il nucleo di Dirichlet. Il Capitolo 2 ne trova una forma chiusa e la usa per studiare la convergenza di $S_N f$.

Allo stesso modo, N5 ha definito l'integrale di Poisson di $g$ sulla circonferenza come $P[g](r e^{i \theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) g(t) \, dt$ (@def:harm-poisson-integral). Questo è $(P_r * g)(\theta)$. Per la parte 2 e la @prop:fser-poisson-coefficients, i suoi coefficienti sono $r^{|n|} \hat g(n)$. Quindi $P_r * g$ è la serie di $g$ con i fattori $r^{|n|}$ inseriti, e per $r \to 1$ questi fattori tendono a $1$.

## Regolarizzazione

Sia $0 < \delta < \pi$, e sia il cappello $h_\delta$ dato da $\frac{2\pi}{\delta} (1 - |\theta|/\delta)$ per $|\theta| < \delta$ e $0$ altrove su $[-\pi, \pi]$. È continuo, $h_\delta \ge 0$, e la sua media è $\hat h_\delta(0) = 1$. Per $n \ne 0$,
$$ \hat h_\delta(n) = \frac{1}{\delta} \int_{-\delta}^{\delta} \Big( 1 - \frac{|\theta|}{\delta} \Big) \cos n\theta \, d\theta = \Big( \frac{\sin(n \delta / 2)}{n \delta / 2} \Big)^2 , $$ {#eq:fser-hat}
per integrazione per parti. Allora $f * h_\delta$ è una media dei valori di $f$ su $[\theta - \delta, \theta + \delta]$, con il peso maggiore in $\theta$. Poiché $h_\delta$ è limitata, la parte 4 mostra che è continua per ogni $f \in L^1(\mathbb{T})$. La @fig:fser-convolution lo mostra per una funzione a gradino.

::: figure fig:fser-convolution {fig=n8-fser-convolution width=0.95}
A sinistra: il cappello $h_\delta$ per $\delta = 0.5$, con il picco $2\pi/\delta \approx 12.57$ e la media $1$. A destra: il gradino $f = \mathbf{1}_{(-\pi/2, \pi/2)}$ e $f * h_\delta$. La convoluzione è $1$ su $[-\pi/2 + \delta, \pi/2 - \delta]$ e $0$ per $\pi/2 + \delta \le |\theta| \le \pi$. Su ogni rampa passa per $\frac12$ nel salto di $f$, e vale $\frac18$ in $\pi/2 + \delta/2$.
:::

I coefficienti di $f * h_\delta$ sono $\hat f(n) \hat h_\delta(n)$. Per l'@eq:fser-hat sono al più $4 |\hat f(n)| / (n \delta)^2$, quindi una funzione più regolare ha coefficienti che decadono più in fretta.

## Calcolo di una convoluzione

Campionando $f$ e $g$ in $\theta_j = 2\pi j / M$ e applicando la formula dei trapezi all'@eq:fser-convolution si ottiene la somma ciclica $\frac{1}{M} \sum_{k} f(\theta_{j - k}) g(\theta_k)$, con l'indice $j - k$ preso modulo $M$. La trasformata discreta manda questa somma in un prodotto, come fa la parte 2 per l'integrale.

::: algorithm alg:fser-convolution (Convoluzione con la trasformata discreta)
1. in ingresso funzioni $f$ e $g$ su $\mathbb{T}$, il numero $M$ di campioni
2. per $j = 0, \dots, M - 1$:
3. | $x_j \leftarrow f(\theta_j)$, $y_j \leftarrow g(\theta_j)$, dove $\theta_j = 2\pi j / M$
4. $a \leftarrow$ i coefficienti @eq:fser-trapezoid di $x$, $b \leftarrow$ quelli di $y$, per $n = 0, \dots, M - 1$
5. per $n = 0, \dots, M - 1$: $a_n \leftarrow a_n b_n$
6. per $j = 0, \dots, M - 1$: $w_j \leftarrow \sum_{n} a_n e^{2\pi i j n / M}$
7. restituisci $w_0, \dots, w_{M - 1}$, le approssimazioni di $(f * g)(\theta_j)$
:::

```go file=examples/N8/fseries/fseries.go region=convolution
x := make([]complex128, M)
y := make([]complex128, M)
for j := 0; j < M; j++ {
    theta := 2 * math.Pi * float64(j) / float64(M)
    x[j], y[j] = complex(f(theta), 0), complex(g(theta), 0)
}
a, b := dft(x, false), dft(y, false)
for n := range a {
    a[n] *= b[n] // the coefficient of f * g is the product
}
h := dft(a, true)
out := make([]float64, M)
for j := range out {
    out[j] = real(h[j])
}
```

I passi da 4 a 6 danno $w_j = \frac{1}{M} \sum_k x_{j-k} y_k$, per l'ortogonalità delle esponenziali discrete.

::: check chk:fser-convolution
1. Sia $f$ l'onda quadra. Trova $e_2 * f$ e $e_1 * f$.
2. Dimostra che $S_N(S_M f) = S_{\min(N, M)} f$ per $f \in L^1(\mathbb{T})$.
3. Sia $f$ l'onda quadra. Trova i coefficienti di $f * f$ e confrontali con quelli dell'onda triangolare.
:::
