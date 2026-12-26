---
title: Unicità e convergenza assoluta
source: content/N8-fourier-analysis/01-fourier-series/07-fser-partial-sums.md
source_hash: "3497552d"
translator: agent
reviewed_by: ""
---

## Unicità

::: theorem thm:fser-uniqueness (Unicità dei coefficienti) {lean="none: Mathlib has uniqueness of coefficients in L2 by the Hilbert basis but not in L1"}
Sia $f \in L^1(\mathbb{T})$ con $\hat f(n) = 0$ per ogni $n \in \mathbb{Z}$. Allora $f = 0$ quasi ovunque. Due funzioni di $L^1(\mathbb{T})$ con gli stessi coefficienti sono quindi uguali quasi ovunque.
:::

::: proof
*Passo 1: una funzione continua.* Sia $g$ continua su $\mathbb{T}$ con $\hat g(n) = 0$ per ogni $n$. Allora $g \in L^2(\mathbb{T})$ e $\langle e_n, g \rangle = \hat g(n) = 0$ per ogni $n$. Per il @thm:hilb-trig-complete il sistema $(e_n)$ è completo, quindi $\lVert g \rVert_2 = 0$. Una funzione continua con $\int |g|^2 = 0$ è identicamente nulla.

*Passo 2: approssimazione.* Sia $0 < \delta < \pi$ e sia $h_\delta$ il cappello della Sezione 1.6. Per il @thm:fser-convolution, $f * h_\delta$ è continua e i suoi coefficienti sono $\hat f(n) \hat h_\delta(n) = 0$. Per il passo 1, $f * h_\delta = 0$.

*Passo 3: il limite.* Poiché $h_\delta \ge 0$ ha media $1$ e si annulla per $\delta \le |\varphi| \le \pi$,
$$ (f * h_\delta)(\theta) - f(\theta) = \frac{1}{2\pi} \int_{-\delta}^{\delta} \big( f(\theta - \varphi) - f(\theta) \big) h_\delta(\varphi) \, d\varphi $$
per quasi ogni $\theta$. Prendi i valori assoluti, integriamo in $\theta$ e cambiamo l'ordine per il teorema di Tonelli:
$$ \lVert f * h_\delta - f \rVert_1 \le \frac{1}{2\pi} \int_{-\delta}^{\delta} \lVert f(\cdot - \varphi) - f \rVert_1 \, h_\delta(\varphi) \, d\varphi \le \sup_{|\varphi| \le \delta} \lVert f(\cdot - \varphi) - f \rVert_1 . $$
Per il @lem:fser-translation il secondo membro tende a $0$ per $\delta \to 0$. Poiché $f * h_\delta = 0$, il primo membro è $\lVert f \rVert_1$ per ogni $\delta$. Quindi $\lVert f \rVert_1 = 0$.
:::

## Convergenza assoluta

::: theorem thm:fser-absolute-convergence (Coefficienti sommabili)
Sia $f \in L^1(\mathbb{T})$ con $\sum_{n \in \mathbb{Z}} |\hat f(n)| < \infty$. Allora $S_N f$ converge uniformemente su $\mathbb{T}$ a una funzione continua $g$, e $f = g$ quasi ovunque. Se $f$ è continua, allora $S_N f \to f$ uniformemente.
:::

::: proof
I termini $\hat f(n) e^{i n \theta}$ hanno le maggiorazioni $|\hat f(n)|$, con somma finita. Per il criterio di Weierstrass (@thm:weierstrass-m-test), applicato alla parte reale e a quella immaginaria, $S_N f$ converge uniformemente a una funzione $g$. È continua per il @thm:nsp-uniform-limit. Per $m$ fisso, $S_N f(\theta) e^{-i m \theta} \to g(\theta) e^{-i m \theta}$ uniformemente, quindi per il @thm:uniform-limit-integral e per l'@eq:fser-orthogonality
$$ \hat g(m) = \lim_{N \to \infty} \frac{1}{2\pi} \int_{-\pi}^{\pi} S_N f(\theta) e^{-i m \theta} \, d\theta = \hat f(m) . $$
Per il @thm:fser-uniqueness, $f = g$ quasi ovunque. Se $f$ è continua, allora $f - g$ è continua e vale $0$ quasi ovunque, quindi $f = g$ ovunque.
:::

::: lean thm:fser-absolute-convergence
:::

::: corollary cor:fser-c2-convergence (Convergenza per una funzione regolare) {lean="none: a rate of uniform convergence of partial sums; Mathlib has no such bound"}
Sia $f \in C^1(\mathbb{T})$ con $f'$ di classe $C^1$ a tratti. Allora per $N \ge 1$
$$ \sup_{\theta} |f(\theta) - S_N f(\theta)| \le \frac{2 \lVert f'' \rVert_1}{N} . $$
:::

::: proof
Per la @prop:fser-decay con $k = 2$, $|\hat f(n)| \le \lVert f'' \rVert_1 / n^2$ per $n \ne 0$, quindi i coefficienti sono sommabili e $f = \sum \hat f(n) e_n$ uniformemente. Quindi $|f - S_N f| \le \sum_{|n| > N} |\hat f(n)| \le 2 \lVert f'' \rVert_1 \sum_{n > N} n^{-2}$. Poiché $n^{-2} < \int_{n-1}^{n} x^{-2} \, dx$, l'ultima somma è minore di $\int_N^\infty x^{-2} \, dx = 1/N$.
:::

## L'onda triangolare

L'onda triangolare è continua e di classe $C^1$ a tratti, e i suoi coefficienti $\pi/2$ e $-2/(\pi n^2)$ per $n$ dispari sono sommabili. Per il @thm:fser-absolute-convergence la sua serie converge uniformemente alla funzione:
$$ |\theta| = \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ dispari}} \frac{\cos k \theta}{k^2} \qquad (|\theta| \le \pi) . $$ {#eq:fser-triangle-sum}

::: corollary cor:fser-odd-squares (Somme di quadrati inversi)
$$ \sum_{k \text{ dispari}} \frac{1}{k^2} = \frac{\pi^2}{8} , \qquad \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
Poni $\theta = 0$ nell'@eq:fser-triangle-sum: $0 = \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ dispari}} k^{-2}$. Per la seconda somma, i termini pari danno $\sum_m (2m)^{-2} = \frac14 \sum_n n^{-2}$. Quindi $\frac34 \sum_n n^{-2} = \pi^2/8$.
:::

::: lean cor:fser-odd-squares
:::

N7 ha ricavato la seconda somma dall'identità di Parseval per l'onda a dente di sega (@prop:hilb-basel). Qui viene dalla convergenza in un punto. L'errore della somma parziale è
$$ |\theta| - S_N(\theta) = -\frac{4}{\pi} \sum_{k \text{ dispari}, \, k > N} \frac{\cos k\theta}{k^2} , $$
e il suo modulo è massimo in $\theta = 0$ e $\theta = \pm \pi$, dove tutti i coseni valgono $\pm 1$. L'errore nella norma del sup è quindi $\frac{4}{\pi} \big( \frac{\pi^2}{8} - \sum_{k \text{ dispari}, \, k \le N} k^{-2} \big)$. La @fig:fser-triangle mostra le somme e i loro errori.

::: figure fig:fser-triangle {fig=n8-fser-triangle width=0.95}
A sinistra: l'onda triangolare $|\theta|$ (nera) e le sue somme parziali $S_1$ (linea tratteggiata), $S_5$ (linea punteggiata) e $S_{10}$ (linea continua). A destra: gli errori $|\theta| - S_N$ negli stessi stili. Ognuno è massimo in modulo in $0$ e in $\pm\pi$, dove vale $0.2976$, $0.1052$ e $0.0635$. Poiché i coefficienti pari sono $0$, $S_{10} = S_9$.
:::

::: algorithm alg:fser-partial-sum (Una somma parziale in un punto)
1. in ingresso i coefficienti $c_n$ per $|n| \le N$, l'ordine $N$, un punto $\theta$
2. $s \leftarrow c_0$
3. per $n = 1, \dots, N$:
4. | $s \leftarrow s + c_n e^{i n \theta} + c_{-n} e^{-i n \theta}$
5. restituisci $s$
:::

```go file=examples/N8/fseries/fseries.go region=partialsum
s := c(0)
for n := 1; n <= N; n++ {
    s += c(n)*cmplx.Rect(1, float64(n)*theta) + c(-n)*cmplx.Rect(1, -float64(n)*theta)
}
```

## La serie di coseni

N3 ha dimostrato che $\sum \cos(k x)/k^2$ converge uniformemente su $[0, 2\pi]$ e ha rimandato il calcolo della somma (@ex:nsp-cosine-series). Eccola.

::: proposition prop:fser-cosine-series (Una serie di coseni)
Per $0 \le x \le 2\pi$,
$$ \sum_{k = 1}^{\infty} \frac{\cos k x}{k^2} = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4} . $$ {#eq:fser-cosine-series}
:::

::: proof
Sia $g(x) = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4}$ su $[0, 2\pi]$. Allora $g(0) = g(2\pi) = \pi^2/6$, quindi $g$ si estende a una funzione continua su $\mathbb{T}$. È di classe $C^1$ a tratti, con $g'(x) = (x - \pi)/2$ su $(0, 2\pi)$. Questa è $-1$ volta l'onda a dente di sega $(\pi - x)/2$ di A2, i cui coefficienti sono $-i/(2n)$ per $n \ne 0$ e $0$ per $n = 0$ (@ex:cip-sawtooth). Quindi $\widehat{g'}(n) = i/(2n)$ e per la @prop:fser-derivative
$$ \hat g(n) = \frac{\widehat{g'}(n)}{i n} = \frac{1}{2 n^2} \qquad (n \ne 0) . $$
Inoltre $2\pi \hat g(0) = \int_0^{2\pi} g = \frac{\pi^3}{3} - \pi^3 + \frac{2\pi^3}{3} = 0$. I coefficienti sono sommabili e $g$ è continua, quindi per il @thm:fser-absolute-convergence, per ogni $x$,
$$ g(x) = \sum_{n \ne 0} \frac{e^{i n x}}{2 n^2} = \sum_{k = 1}^{\infty} \frac{\cos k x}{k^2} . $$
:::

::: lean prop:fser-cosine-series
:::

La @fig:fser-cosine-series mostra la forma chiusa insieme alla striscia di N3.

::: figure fig:fser-cosine-series {fig=n8-fser-cosine-series width=0.6}
La somma $\frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4}$ di $\sum \cos(k x)/k^2$ su $[0, 2\pi]$ (linea continua), nella striscia di semiampiezza $t_2 = \pi^2/6 - \frac54 \approx 0.395$ del criterio di Weierstrass. La somma parziale $s_2 = \cos x + \frac14 \cos 2x$ (linea tratteggiata) resta nella striscia e ne tocca il bordo inferiore in $0$ e $2\pi$, dove ogni coseno vale $1$.
:::

::: check chk:fser-partial-sums
1. Usa l'@eq:fser-cosine-series per calcolare $\sum_{k \ge 1} (-1)^{k+1} / k^2$.
2. Spiega in due modi perché i coefficienti dell'onda quadra non sono sommabili: dai loro valori e dal salto.
3. Quale tra $\theta^2$ su $[-\pi, \pi]$, $|\sin \theta|$ e l'onda a dente di sega ha coefficienti sommabili?
:::
