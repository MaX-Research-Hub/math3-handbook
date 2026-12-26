---
title: Medie di Abel e nucleo di Poisson
source: content/N8-fourier-analysis/02-convergence-summability/06-fejr-abel.md
source_hash: "49f83675"
translator: agent
reviewed_by: ""
---

Un secondo modo di sommare una serie smorza i suoi termini con le potenze di $r < 1$ e poi fa tendere $r$ a $1$. Per il teorema di Abel (@thm:abel) questo metodo conserva le somme delle serie convergenti.

::: definition def:fejr-abel-mean (Media di Abel)
Sia $\sum_{n \ge 0} a_n$ una serie di numeri complessi con $\sum_n a_n r^n$ convergente per $0 \le r < 1$. La sua **media di Abel** in $r$ è $A(r) = \sum_{n \ge 0} a_n r^n$, e la serie è sommabile secondo Abel a $s$ se $A(r) \to s$ per $r \to 1-$. Per una funzione integrabile $f$ sulla circonferenza, le medie di Abel della sua serie di Fourier sono
$$ A_r f(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} \hat f(n) e^{in\theta} . $$ {#eq:fejr-abel-mean}
:::

::: lean def:fejr-abel-mean
:::

Qui la serie di Fourier è letta come $\sum_{n \ge 0} a_n$ con $a_0 = \hat f(0)$ e $a_n = \hat f(n) e^{in\theta} + \hat f(-n) e^{-in\theta}$, le cui somme parziali sono le $S_N f(\theta)$. Poiché $|\hat f(n)| \le \lVert f \rVert_1$, l'@eq:fejr-abel-mean converge assolutamente per $r < 1$.

Per la serie di Grandi $1 - 1 + 1 - \dots$ la media di Abel è $\sum (-1)^n r^n = \frac{1}{1 + r}$, che tende a $\frac12$, la somma di Cesàro.

## Il nucleo di Poisson è un buon nucleo

::: proposition prop:fejr-poisson-good (Le medie di Abel sono integrali di Poisson) {lean="none: Mathlib has no Abel means of Fourier series and no Poisson kernel on the circle"}
Sia $f$ integrabile sulla circonferenza e $0 \le r < 1$.

1. $A_r f = P_r * f$, con il nucleo di Poisson $P_r(t) = \sum_{n} r^{|n|} e^{int} = \dfrac{1 - r^2}{1 - 2r \cos t + r^2}$ della @def:harm-poisson-kernel.
2. La famiglia $(P_r)_{0 \le r < 1}$ è una famiglia di buoni nuclei per $r \to 1$. Più precisamente, $P_r > 0$, $P_r$ ha media $1$, e per $0 < \delta \le |t| \le \pi$ e $0 < r < 1$,
$$ P_r(t) \le \frac{1 - r^2}{2r (1 - \cos \delta)} . $$ {#eq:fejr-poisson-bound}
:::

::: proof
Parte 1. La serie $\sum_n r^{|n|} e^{in(\theta - s)}$ converge uniformemente rispetto a $s$, per il criterio di Weierstrass, quindi
$$ A_r f(\theta) = \sum_n r^{|n|} \frac{1}{2\pi} \int_{-\pi}^{\pi} f(s) e^{in(\theta - s)} \, ds = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(s) P_r(\theta - s) \, ds . $$
La forma chiusa è l'@eq:harm-kernel.

Parte 2. La positività e la media sono le parti 1 e 2 della @prop:harm-kernel-properties. Il denominatore $(1 - r)^2 + 2r (1 - \cos t)$ è almeno $2r (1 - \cos \delta)$ per $\delta \le |t| \le \pi$. Quindi $\int_{\delta \le |t| \le \pi} P_r \le \frac{2\pi (1 - r^2)}{2r(1 - \cos \delta)} \to 0$ per $r \to 1$.
:::

::: corollary cor:fejr-dirichlet-problem (Medie di Abel e problema di Dirichlet) {lean="none: Mathlib has no Poisson integral for the disc and no Dirichlet problem"}
1. Se $f$ è continua sulla circonferenza, allora $A_r f \to f$ uniformemente per $r \to 1$. La funzione $u$ con $u(re^{i\theta}) = A_r f(\theta)$ per $r < 1$ e $u(e^{i\theta}) = f(\theta)$ è armonica nel disco unitario aperto e continua sul disco chiuso.
2. Se $f \in L^p(\mathbb{T})$ con $1 \le p < \infty$, allora $\lVert A_r f - f \rVert_p \to 0$.
3. Se $f$ è limitata con limiti laterali in $\theta$, allora $A_r f(\theta) \to \frac12 \big( f(\theta+) + f(\theta-) \big)$.
:::

::: proof
I limiti sono le parti 2, 3 e 4 del @thm:fejr-good-kernel, poiché $P_r$ è pari. Per l'armonicità, scrivi $z = re^{i\theta}$. Allora $u(z) = \sum_{n \ge 0} \hat f(n) z^n + \sum_{n \ge 1} \hat f(-n) \bar z^n$. Entrambe le serie di potenze hanno coefficienti limitati, quindi convergono nel disco aperto; la prima è olomorfa e la seconda è il coniugato di una funzione olomorfa. Quindi $u$ è armonica. Per la continuità in un punto del bordo $e^{i\varphi}$,
$$ |u(re^{i\theta}) - f(\varphi)| \le \sup_{\theta'} |A_r f(\theta') - f(\theta')| + |f(\theta) - f(\varphi)| , $$
ed entrambi i termini sono piccoli quando $r$ è vicino a $1$ e $\theta$ è vicino a $\varphi$.
:::

Quindi le medie di Abel di una funzione continua $f$ sono la soluzione $P[f]$ del problema di Dirichlet del @thm:harm-dirichlet-disc. N5, *Analisi complessa*, l'ha scritta come serie (@eq:harm-poisson-series) e ha promesso che il nucleo di Poisson avrebbe sommato le serie di Fourier; la parte 1 mantiene quella promessa. La @fig:fejr-poisson mostra i nuclei e le medie di Abel dell'onda quadra.

::: example ex:fejr-square-abel (Le medie di Abel dell'onda quadra)
Per l'@eq:fejr-square-sum, con $z = re^{i\theta}$,
$$ A_r w(\theta) = \frac{4}{\pi} \sum_{k \text{ dispari}} \frac{r^k \sin k\theta}{k} = \frac{4}{\pi} \operatorname{Im} \sum_{k \text{ dispari}} \frac{z^k}{k} = \frac{2}{\pi} \operatorname{Im} \log \frac{1 + z}{1 - z} , $$
usando $\sum_{k \text{ dispari}} z^k / k = \frac12 \log \frac{1 + z}{1 - z}$ per $|z| < 1$, con il logaritmo principale. Come in N5, $\frac{1 + z}{1 - z} = \frac{1 - r^2 + 2ir \sin \theta}{|1 - z|^2}$, che ha parte reale positiva. Quindi
$$ A_r w(\theta) = \frac{2}{\pi} \arctan \frac{2r \sin \theta}{1 - r^2} . $$ {#eq:fejr-square-abel}
Per $0 < \theta < \pi$ il valore sta strettamente tra $0$ e $1$, quindi le medie di Abel non superano mai il livello dell'onda, e tendono a $1$ per $r \to 1$. In $\theta = 0$ e $\theta = \pi$ valgono $0$.
:::

::: figure fig:fejr-poisson {fig=n8-fejr-poisson width=0.95}
(a) I nuclei di Poisson $P_r$ per $r = 0.8$ e $r = 0.95$, con i picchi $P_r(0) = \frac{1 + r}{1 - r} = 9$ e $39$. (b) Le medie di Abel $A_r w$ dell'onda quadra dall'@eq:fejr-square-abel, per gli stessi due valori di $r$. Restano tra $-1$ e $1$.
:::

## Cesàro e Abel

::: proposition prop:fejr-cesaro-abel (Le serie sommabili secondo Cesàro sono sommabili secondo Abel) {lean="none: Mathlib has no Cesàro or Abel summability of series"}
Se $\sum a_n$ è sommabile secondo Cesàro a $s$, allora è sommabile secondo Abel a $s$.
:::

::: proof
Le medie di Cesàro convergono, quindi $|\sigma_n| \le C$ per una certa costante $C$. Allora $s_n = (n + 1) \sigma_n - n \sigma_{n-1}$ dà $|s_n| \le (2n + 1) C$ e $|a_n| \le 4(n + 1) C$, quindi le serie seguenti convergono assolutamente per $0 \le r < 1$. Un prodotto di Cauchy con $\frac{1}{1 - r} = \sum r^n$ forma le somme parziali:
$$ \sum_n a_n r^n = (1 - r) \sum_n s_n r^n = (1 - r)^2 \sum_n (n + 1) \sigma_n r^n . $$
Poiché $(1 - r)^2 \sum_n (n + 1) r^n = 1$,
$$ \sum_n a_n r^n - s = (1 - r)^2 \sum_n (n + 1) (\sigma_n - s) r^n . $$
Sia $\varepsilon > 0$ e scegli $K$ con $|\sigma_n - s| < \varepsilon$ per $n > K$. I termini con $n > K$ contribuiscono al più $\varepsilon (1 - r)^2 \sum (n + 1) r^n = \varepsilon$. I termini con $n \le K$ formano un polinomio in $r$ moltiplicato per $(1 - r)^2$, che tende a $0$ per $r \to 1$.
:::

Il viceversa non vale (@exr:fejr-abel-not-cesaro). Le condizioni sotto le quali una serie sommabile converge si chiamano tauberiane, dal teorema di Tauber del 1897 [@tauber1897] (@exr:fejr-tauber). L'@alg:fejr-means calcola entrambe le medie.

::: algorithm alg:fejr-means (Medie di Cesàro e di Abel)
1. in ingresso i termini $a_0, \dots, a_{M-1}$ e un numero $r \in [0, 1)$
2. poni $s = 0$ e $t = 0$
3. per $n = 0, \dots, M - 1$: aggiungi $a_n$ a $s$, aggiungi $s$ a $t$, e poni $\sigma_n = t / (n + 1)$
4. poni $v = 0$; per $n = M - 1$ a scendere fino a $0$ poni $v = vr + a_n$
5. restituisci $\sigma_0, \dots, \sigma_{M-1}$ e la media di Abel troncata $v$
:::

```go file=examples/N8/kernels/kernels.go region=means
sigma := make([]float64, len(a))
s, sum := 0.0, 0.0 // s is s_N, sum is s_0 + ... + s_N
for n, an := range a {
    s += an
    sum += s
    sigma[n] = sum / float64(n+1)
}
return sigma
```

Per la serie di Grandi i test trovano $\sigma_2 = \frac23$ e $\sigma_{100000}$ entro $10^{-5}$ da $\frac12$. Per $\sum (-1)^n n$ la media di Abel in $r = 0.999$ è entro $10^{-6}$ da $-\frac14$, mentre $\sigma_{9999}$ e $\sigma_{10000}$ sono vicini a $-\frac12$ e $0$.

::: check chk:fejr-abel
1. Calcola la media di Abel di $f(\theta) = \cos 2\theta$ e confrontala con la funzione armonica $x^2 - y^2$ di N5.
2. Calcola $P_r(\pi)$ per $r = 0.8$ e confrontalo con l'@eq:fejr-poisson-bound con $\delta = \pi$.
3. La media di Abel della serie di Grandi è $\frac{1}{1 + r}$. Trova la media di Abel di $1 + 0 - 1 + 1 + 0 - 1 + \dots$ e il suo limite.
:::
