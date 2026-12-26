---
title: Regolarità e decadimento
source: content/N8-fourier-analysis/01-fourier-series/04-fser-decay.md
source_hash: "dcd9130e"
translator: agent
reviewed_by: ""
---

Ogni derivata di $f$ guadagna una potenza di $n$ nel decadimento di $\hat f(n)$.

## Derivate

Chiamiamo una funzione continua $f$ su $\mathbb{T}$ di classe $C^1$ a tratti quando esistono punti $-\pi = t_0 < t_1 < \dots < t_m = \pi$ tali che su ogni $[t_{j-1}, t_j]$ la funzione $f$ coincide con una funzione di classe $C^1$. Allora $f'$ esiste tranne nei punti $t_j$, ed è limitata e integrabile.

::: proposition prop:fser-derivative (Coefficienti di una derivata)
Sia $f$ continua su $\mathbb{T}$ e di classe $C^1$ a tratti. Allora $\widehat{f'}(n) = i n \hat f(n)$ per ogni $n \in \mathbb{Z}$.
:::

::: proof
Su ogni tratto, integra per parti (@thm:integration-by-parts):
$$ \int_{t_{j-1}}^{t_j} f'(\theta) e^{-i n \theta} \, d\theta = \Big[ f(\theta) e^{-i n \theta} \Big]_{t_{j-1}}^{t_j} + i n \int_{t_{j-1}}^{t_j} f(\theta) e^{-i n \theta} \, d\theta . $$
Somma su $j$. Poiché $f$ è continua, i termini di bordo si cancellano a catena e resta $f(\pi) e^{-i n \pi} - f(-\pi) e^{i n \pi}$. Questa differenza è $0$, poiché $e^{-i n \pi} = e^{i n \pi}$ e $f(\pi) = f(-\pi)$. Dividi per $2\pi$.
:::

::: lean prop:fser-derivative
:::

::: pitfall
La regola richiede la continuità su $\mathbb{T}$, non solo su $(-\pi, \pi)$. Il dente di sega ha $f' = 1$ su $(-\pi, \pi)$, quindi $\widehat{f'}(n) = 0$ per $n \ne 0$. Ma $i n \hat f(n) = i n (-1)^n i / n = (-1)^{n+1}$. La regola non vale perché il dente di sega ha un salto in $\pi$, quindi i termini di bordo nella dimostrazione non si cancellano.
:::

::: proposition prop:fser-decay (Regolarità implica decrescita) {lean="none: the coefficients of a piecewise C1 derivative; Mathlib has the derivative rule only for smooth periodic functions and no piecewise C1 functions"}
Sia $k \ge 1$ e sia $f \in C^{k-1}(\mathbb{T})$ con $f^{(k-1)}$ di classe $C^1$ a tratti. Allora $\widehat{f^{(k)}}(n) = (i n)^k \hat f(n)$ e per $n \ne 0$
$$ |\hat f(n)| \le \frac{\lVert f^{(k)} \rVert_1}{|n|^k} . $$ {#eq:fser-decay}
Inoltre $\sum_n |n|^{2k} |\hat f(n)|^2 \le \lVert f^{(k)} \rVert_2^2$, quindi $|n|^k \hat f(n) \to 0$ per $|n| \to \infty$.
:::

::: proof
Per $j < k - 1$ la funzione $f^{(j)}$ è di classe $C^1$ su $\mathbb{T}$, quindi la @prop:fser-derivative dà $\widehat{f^{(j+1)}}(n) = i n \widehat{f^{(j)}}(n)$. Per $j = k - 1$ vale lo stesso, poiché $f^{(k-1)}$ è continua su $\mathbb{T}$ e di classe $C^1$ a tratti. Così $\widehat{f^{(k)}}(n) = (i n)^k \hat f(n)$, e l'@eq:fser-coefficient-bound dà l'@eq:fser-decay. La funzione $f^{(k)}$ è limitata, quindi appartiene a $L^2(\mathbb{T})$. La disuguaglianza di Bessel (@prop:hilb-bessel) per il sistema ortonormale $(e_n)$ dà $\sum |n|^{2k} |\hat f(n)|^2 = \sum |\widehat{f^{(k)}}(n)|^2 \le \lVert f^{(k)} \rVert_2^2$. I termini di una serie convergente tendono a $0$.
:::

L'onda triangolare è continua e di classe $C^1$ a tratti, con derivata uguale all'onda quadra su $(-\pi, 0)$ e $(0, \pi)$. La regola dà $i n \cdot (-2)/(\pi n^2) = 2/(\pi i n)$ per $n$ dispari, il coefficiente dell'onda quadra nell'@ex:fser-three-waves.

## Salti

::: example ex:fser-jumps (I coefficienti di una funzione con salti)
Sia $-\pi < t_1 < \dots < t_m = \pi$ e sia $f$ su $\mathbb{T}$ tale che su ogni arco aperto $(t_{j-1}, t_j)$ coincida con una funzione di classe $C^1$ sull'arco chiuso, dove $t_0 = -\pi$. Sia $J_j = f(t_j^+) - f(t_j^-)$ il salto in $t_j$, dove in $t_m = \pi$ il valore $f(\pi^+)$ significa $f(-\pi^+)$. Integrando per parti su ogni arco, come nella dimostrazione della @prop:fser-derivative, ora restano termini di bordo. In $t_j$ si combinano in $J_j e^{-i n t_j} / (i n)$, e per $n \ne 0$
$$ 2\pi \hat f(n) = \frac{1}{i n} \Big( \sum_{j = 1}^{m} J_j e^{-i n t_j} + \int_{-\pi}^{\pi} f'(\theta) e^{-i n \theta} \, d\theta \Big) . $$ {#eq:fser-jumps}
Per l'onda quadra, $J = 2$ in $0$ e $J = -2$ in $\pi$, e $f' = 0$. Quindi $2\pi \hat f(n) = (2 - 2 (-1)^n)/(i n)$, come prima. Per il dente di sega, $J = -2\pi$ in $\pi$ e $f' = 1$, il cui integrale contro $e^{-i n \theta}$ è $0$. Quindi $2\pi \hat f(n) = -2\pi (-1)^n / (i n)$, e $\hat f(n) = (-1)^n i / n$.
:::

Per il lemma di Riemann-Lebesgue della sezione successiva, l'integrale nell'@eq:fser-jumps tende a $0$. Quindi un singolo salto $J \ne 0$ dà $|n \hat f(n)| \to |J| / 2\pi$, e i coefficienti sono esattamente dell'ordine $1/n$. La @fig:fser-coefficients confronta i tre andamenti: un salto, un punto angoloso e una funzione con derivate di ogni ordine.

::: figure fig:fser-coefficients {fig=n8-fser-coefficients width=0.6}
I moduli $|\hat f(n)|$ su scale logaritmiche. L'onda quadra ha $2/(\pi n)$ per $n$ dispari (punti pieni, pendenza $-1$). L'onda triangolare ha $2/(\pi n^2)$ per $n$ dispari (punti vuoti, pendenza $-2$). La funzione regolare $e^{\cos \theta}$ ha coefficienti $0.565$, $0.136$, $0.0222$, $0.00274$, $0.000271$ e $0.0000225$ per $n = 1, \dots, 6$, che decadono più in fretta di ogni potenza di $1/n$.
:::

Poiché $e^{\cos \theta}$ è di classe $C^k$ per ogni $k$, l'@eq:fser-decay limita i suoi coefficienti con una costante per $|n|^{-k}$, per ogni $k$.

## Variazione limitata

La maggiorazione @eq:fser-decay con $k = 1$ richiede una funzione continua. Le funzioni di [[bounded-variation|variazione limitata]] (@def:bv-bounded-variation) possono avere salti, ma hanno comunque coefficienti dell'ordine $1/n$.

::: proposition prop:fser-bounded-variation (Coefficienti di una funzione a variazione limitata) {lean="none: Mathlib has no bound on Fourier coefficients by the variation of a function"}
Sia $f$ a variazione limitata $V$ su $[-\pi, \pi]$. Allora per $n \ne 0$
$$ |\hat f(n)| \le \frac{V}{\pi |n|} . $$ {#eq:fser-bv}
:::

::: proof
Per il @thm:bv-jordan, $f$ è la differenza di due funzioni crescenti, quindi è limitata e integrabile. Sia $K \ge 1$, $\theta_k = -\pi + 2\pi k / K$ ed $E(\theta) = e^{-i n \theta} / (-i n)$, quindi $E' = e^{-i n \theta}$, $|E| = 1/|n|$ ed $E(\pi) = E(-\pi)$. Scrivi $f_k = f(\theta_k)$ ed $E_k = E(\theta_k)$. La somma di Riemann $R = \sum_{k = 1}^{K} f_k (E_k - E_{k-1})$ è, per somma per parti,
$$ R = (f_K - f_1) E_K - \sum_{k = 1}^{K - 1} (f_{k+1} - f_k) E_k , $$
usando $E_0 = E_K$. Quindi $|R| \le V/|n| + V/|n|$. Su $[\theta_{k-1}, \theta_k]$ la differenza $|f(\theta) - f_k|$ è al più la variazione $V_k$ di $f$ su quell'intervallo, quindi
$$ \Big| \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta - R \Big| \le \sum_{k = 1}^{K} \frac{2\pi}{K} V_k \le \frac{2\pi V}{K} . $$
Fai tendere $K \to \infty$: $2\pi |\hat f(n)| \le 2V/|n|$.
:::

La maggiorazione è ottimale. Su $[-\pi, \pi]$ prendi $f = -1$ su $[-\pi, 0)$, $f(0) = 0$ e $f = 1$ su $(0, \pi]$. La sua variazione è $V = 2$, e ha i coefficienti dell'onda quadra, quindi $|\hat f(n)| = 2/(\pi n) = V/(\pi n)$ per $n$ dispari. L'@exr:fser-bv-proof migliora la maggiorazione per una funzione sulla circonferenza, contando il salto in $\pi$.

::: check chk:fser-decay
1. Sia $f(\theta) = \theta (\pi^2 - \theta^2)$ su $[-\pi, \pi]$. Dimostra che $f$ è di classe $C^1$ su $\mathbb{T}$, e usa $f'' = -6\theta$ per trovare $\hat f(n)$ per $n \ne 0$.
2. I numeri $1/(1 + n^2)$ possono essere i coefficienti di una funzione di classe $C^2$ su $\mathbb{T}$?
3. Confronta la maggiorazione @eq:fser-bv per l'onda triangolare con i suoi coefficienti effettivi.
:::
