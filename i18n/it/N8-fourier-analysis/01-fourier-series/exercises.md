---
title: Esercizi
source: content/N8-fourier-analysis/01-fourier-series/exercises.md
source_hash: "f8510ea9"
translator: agent
reviewed_by: ""
---

::: exercise exr:fser-de-moivre {level=1}
Scrivi $\cos \theta$ e $\sin \theta$ con $e^{\pm i \theta}$ e trova i coefficienti di $\cos^2 \theta$ e di $\sin^3 \theta$. Deduci che $\sin^3 \theta = \frac14 (3 \sin \theta - \sin 3\theta)$.
:::

::: exercise exr:fser-pulse {level=1}
Sia $0 < a < \pi$ e $f = \mathbf{1}_{[-a, a]}$ su $[-\pi, \pi]$.

1. Dimostra che $\hat f(0) = a/\pi$ e $\hat f(n) = \sin(n a)/(\pi n)$ per $n \ne 0$.
2. L'onda quadra è $2 \cdot \mathbf{1}_{[0, \pi]} - 1$ quasi ovunque, e $\mathbf{1}_{[0, \pi]}$ è una traslazione dell'impulso con $a = \pi/2$. Usa la @prop:fser-symmetries per ricavare i coefficienti dell'onda quadra.
:::

::: exercise exr:fser-exponential {level=1}
Sia $a \ne 0$ reale e $f(\theta) = e^{a \theta}$ su $(-\pi, \pi)$, prolungata con periodo $2\pi$.

1. Dimostra che $\hat f(n) = (-1)^n \sinh(a\pi) / \big( \pi (a - i n) \big)$.
2. Ricava la stessa formula dall'@eq:fser-jumps, usando $f' = a f$ e il salto di $f$ in $\pi$.
3. Spiega con la parte 2 perché $|\hat f(n)|$ è dell'ordine di $1/|n|$ e non più piccolo.
:::

::: exercise exr:fser-trig-poly {level=1}
Sia $P(\theta) = \sum_{|n| \le N} c_n e^{i n \theta}$.

1. Dimostra che $\hat P(n) = c_n$ per $|n| \le N$ e $\hat P(n) = 0$ per $|n| > N$, e che $S_M P = P$ per $M \ge N$.
2. Dimostra che $P$ è a valori reali se e solo se $c_{-n} = \overline{c_n}$ per ogni $n$.
:::

::: exercise exr:fser-lean {level=1 lean=true}
In Lean con Mathlib, la circonferenza di lunghezza $T$ è `AddCircle T`, la funzione $e_n$ è `fourier n` e `fourierCoeff f n` è il coefficiente della @def:fser-fourier-coefficient per la misura di massa $1$. Per $T = 2\pi$, dimostra che i coefficienti di `fourier n` sono `Pi.single n 1`, la successione che vale $1$ in $n$ e $0$ altrove. Poi dimostra che il suo coefficiente in $m \ne n$ è $0$. Questa è l'@eq:fser-orthogonality.
:::

::: exercise exr:fser-translate-modulate {level=2}
Sia $f \in L^1(\mathbb{T})$.

1. Trova i coefficienti di $f(\theta + a)$.
2. Dimostra che $f(\theta + \pi) = -f(\theta)$ per quasi ogni $\theta$ se e solo se $\hat f(n) = 0$ per ogni $n$ pari. Verificalo sull'onda quadra.
3. Trova i coefficienti di $f(\theta) \cos k\theta$ e di $f(\theta) \sin k\theta$ per $k \in \mathbb{Z}$.
:::

::: exercise exr:fser-real-even {level=2}
Sia $f \in L^1(\mathbb{T})$. Dimostra che $f$ è reale quasi ovunque se e solo se $\hat f(-n) = \overline{\hat f(n)}$ per ogni $n$. Dimostra che $f$ è pari, nel senso che $f(-\theta) = f(\theta)$ per quasi ogni $\theta$, se e solo se $\hat f(-n) = \hat f(n)$ per ogni $n$. Quale metà di ogni enunciato richiede il @thm:fser-uniqueness?
:::

::: exercise exr:fser-abs-sine {level=2}
1. Dimostra che $|\sin \theta|$ ha $\hat f(0) = 2/\pi$, $\hat f(n) = -2/\big( \pi (n^2 - 1) \big)$ per $n$ pari $\ne 0$, e $\hat f(n) = 0$ per $n$ dispari.
2. Dimostra che $|\sin \theta| = \frac{2}{\pi} - \frac{4}{\pi} \sum_{m \ge 1} \frac{\cos 2m\theta}{4m^2 - 1}$ per ogni $\theta$, con convergenza uniforme.
3. Deduci che $\sum_{m \ge 1} 1/(4m^2 - 1) = \frac12$ e verificalo con una somma a cancellazione.
:::

::: exercise exr:fser-sawtooth-leibniz {level=2}
Il Capitolo 2 dimostra che la serie del dente di sega converge a $\theta$ per ogni $\theta \in (-\pi, \pi)$. Prendilo per buono.

1. Perché il @thm:fser-absolute-convergence non lo dà?
2. Poni $\theta = \pi/2$ e deduci la serie di Leibniz $1 - \frac13 + \frac15 - \frac17 + \dots = \frac{\pi}{4}$.
:::

::: exercise exr:fser-sine-cubes {level=2}
1. Integra l'@eq:fser-cosine-series da $0$ a $x$ e giustifica l'integrazione termine a termine, per dimostrare che per $0 \le x \le 2\pi$
$$ \sum_{k = 1}^{\infty} \frac{\sin k x}{k^3} = \frac{\pi^2 x}{6} - \frac{\pi x^2}{4} + \frac{x^3}{12} . $$
2. Verifica la formula in $x = \pi$.
3. Poni $x = \pi/2$ e dimostra che $1 - \frac{1}{3^3} + \frac{1}{5^3} - \frac{1}{7^3} + \dots = \frac{\pi^3}{32} \approx 0.9689$.
:::

::: exercise exr:fser-poisson-convolution {level=2}
Sia $0 \le r, s < 1$. Dimostra che $P_r * P_s = P_{rs}$ in ogni punto. Deduci che $P_s * (P_r * g) = P_{rs} * g$ per $g \in L^1(\mathbb{T})$.
:::

::: exercise exr:fser-dft-square {level=2 compute=true}
Applica l'@alg:fser-coefficients all'onda quadra, con $M$ pari e il valore $0$ nei salti.

1. Dimostra che $c_n = 0$ per $n$ pari e $c_n = -\frac{2i}{M} \cot \frac{\pi n}{M}$ per $n$ dispari, mentre $\hat f(n) = -\frac{2i}{\pi n}$. Somma una serie geometrica.
2. Con $\cot x = \frac1x - \frac{x}{3} + O(x^3)$, dimostra che l'errore è circa $2\pi n / (3 M^2)$.
3. Esegui il test del pacchetto Go per $M = 1024$ e $|n| \le 50$. Trova l'errore massimo e il valore di $n$ in cui si verifica, e confronta con la parte 2.
:::

::: exercise exr:fser-riemann-lebesgue-translation {level=3}
Questo esercizio dà una seconda dimostrazione del @thm:fser-riemann-lebesgue. Sia $f \in L^1(\mathbb{T})$ e $n \ne 0$.

1. Usa la @prop:fser-symmetries per dimostrare che $2 \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} \big( f(\theta) - f(\theta - \pi/n) \big) e^{-i n \theta} \, d\theta$.
2. Deduci che $|\hat f(n)| \le \frac12 \lVert f - f(\cdot - \pi/n) \rVert_1$ e completa la dimostrazione con il @lem:fser-translation.
3. Per $f$ con $|f(\theta) - f(\varphi)| \le C |\theta - \varphi|^\alpha$, dove $0 < \alpha \le 1$, deduci che $|\hat f(n)| \le \frac{C}{2} (\pi / |n|)^\alpha$.
:::

::: exercise exr:fser-convolution-proof {level=3}
Dimostra le parti 3 e 4 del @thm:fser-convolution.

1. Sostituisci $\varphi \mapsto \theta - \varphi$ per dimostrare che $f * g = g * f$.
2. Usa il teorema di Fubini e la parte 1 del teorema per dimostrare che $(f * g) * k = f * (g * k)$ quasi ovunque.
3. Sia $g \in L^\infty(\mathbb{T})$. Dimostra che l'integrale dell'@eq:fser-convolution converge in ogni $\theta$, che $|(f * g)(\theta) - (f * g)(\theta')| \le \lVert f(\cdot + (\theta - \theta')) - f \rVert_1 \lVert g \rVert_\infty$ e che $\lVert f * g \rVert_\infty \le \lVert f \rVert_1 \lVert g \rVert_\infty$. Deduci con il @lem:fser-translation che $f * g$ è continua.
4. Per $g \in L^p(\mathbb{T})$, dimostra che $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$. Segui la dimostrazione della @prop:lsp-young-convolution, con la disuguaglianza di Hölder per la misura $|f(\varphi)| \, d\varphi / 2\pi$.
:::

::: exercise exr:fser-bv-proof {level=3}
Sia $f$ a variazione limitata $W$ su $[-\pi, \pi]$ e $f(-\pi) = f(\pi)$, così che la sua prolungamento periodico sia una funzione sulla circonferenza senza salti aggiuntivi.

1. Ripeti la dimostrazione della @prop:fser-bounded-variation con la somma per parti ciclica $\sum_{k = 1}^{K} f_k (E_k - E_{k-1}) = \sum_{k = 1}^{K} (f_k - f_{k+1}) E_k$, dove $f_{K+1} = f_1$. Deduci $|\hat f(n)| \le W / (2\pi |n|)$.
2. Dimostra che l'uguaglianza vale per l'onda quadra con $f(0) = f(\pm\pi) = 0$ in ogni $n$ dispari.
3. Sia $g$ a variazione limitata $V$ su $[-\pi, \pi]$, senza condizioni agli estremi. Cambia $g(\pi)$ in $g(-\pi)$ e deduci l'@eq:fser-bv dalla parte 1.
:::

::: exercise exr:fser-odd-fourth {level=3}
1. Sia $g$ la funzione della @prop:fser-cosine-series. Calcola $\lVert g \rVert_2^2$ e usa l'identità di Parseval per dimostrare che $\sum_{n \ge 1} 1/n^4 = \pi^4/90$. Confronta con l'@exr:hilb-basel-four.
2. Deduci che $\sum_{k \text{ dispari}} 1/k^4 = \pi^4/96$.
3. Verifica la parte 2 con l'identità di Parseval per l'onda triangolare.
:::

::: exercise exr:fser-heat-ring {level=4 source=fourier1822}
Sia $f \in L^1(\mathbb{T})$ e per $t > 0$ poni $u(\theta, t) = \sum_{n \in \mathbb{Z}} \hat f(n) e^{-n^2 t} e^{i n \theta}$.

1. Dimostra che per ogni $t_0 > 0$ la serie e le serie delle sue derivate di ogni ordine in $\theta$ e in $t$ convergono uniformemente su $\mathbb{T} \times [t_0, \infty)$. Deduci che $u$ risolve l'@eq:fser-heat.
2. Dimostra che $|u(\theta, t) - \hat f(0)| \le 2 \lVert f \rVert_1 e^{-t} / (1 - e^{-t})$, quindi la temperatura tende alla sua media.
3. La prima serie di Fourier fu $\cos y - \frac13 \cos 3y + \frac15 \cos 5y - \dots = \frac{\pi}{4}$ per $|y| < \frac{\pi}{2}$. Dimostra che il primo membro è $\frac{\pi}{4}$ volte la serie dell'onda quadra traslata di $\frac{\pi}{2}$ e trova la funzione che essa rappresenta su $[-\pi, \pi]$.
:::

::: exercise exr:fser-riemann-lemma {level=4 source=riemann1867}
La versione di Riemann del lemma usa le partizioni invece dell'approssimazione in $L^1$. Sia $f$ integrabile secondo Riemann su $[-\pi, \pi]$ e $n \ge 1$.

1. Dividi $[-\pi, \pi]$ in $n$ intervalli $I_j$ di lunghezza $2\pi/n$ e siano $m_j$ e $M_j$ l'estremo inferiore e l'estremo superiore di $f$ su $I_j$. Dimostra che $\int_{I_j} \cos n \theta \, d\theta = 0$ e deduci
$$ \Big| \int_{-\pi}^{\pi} f(\theta) \cos n\theta \, d\theta \Big| \le \sum_{j = 1}^{n} (M_j - m_j) \frac{2\pi}{n} . $$
2. Deduci che $\int f(\theta) \cos n\theta \, d\theta \to 0$, e lo stesso per $\sin n\theta$.
3. Perché questo ragionamento non funziona per $f(\theta) = |\theta|^{-1/2}$, e in che modo la dimostrazione del @thm:fser-riemann-lebesgue copre quel caso?
:::
