---
title: Il nucleo del calore sulla circonferenza
source: content/N8-fourier-analysis/04-series-at-work/06-fwrk-heat-kernel.md
source_hash: "ed7d1412"
translator: agent
reviewed_by: ""
---

La soluzione dell'@eq:fwrk-heat-series moltiplica i coefficienti di $f$ per $e^{-n^2 t}$. Per la parte 2 del @thm:fser-convolution, moltiplicare i coefficienti equivale a fare la convoluzione delle funzioni. Quindi $u(\cdot, t)$ deve essere la convoluzione di $f$ con la funzione i cui coefficienti sono $e^{-n^2 t}$.

## Il nucleo

::: definition def:fwrk-heat-kernel (Nucleo del calore sulla circonferenza)
Per $t > 0$ il **nucleo del calore sulla circonferenza** è
$$ H_t(\theta) = \sum_{n \in \mathbb{Z}} e^{-n^2 t} e^{in\theta} = 1 + 2 \sum_{n=1}^{\infty} e^{-n^2 t} \cos n\theta . $$ {#eq:fwrk-heat-kernel}
:::

::: lean def:fwrk-heat-kernel
:::

La serie converge uniformemente, con i termini maggiorati da $e^{-n^2 t}$, quindi $H_t$ è continua, reale e pari. Integrando termine a termine ottieni $\hat H_t(n) = e^{-n^2 t}$. Per $f \in L^1(\mathbb{T})$, la convergenza uniforme permette di integrare termine a termine in
$$ (H_t * f)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} H_t(\theta - \varphi) f(\varphi) \, d\varphi = \sum_{n} e^{-n^2 t} e^{in\theta} \, \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\varphi) e^{-in\varphi} \, d\varphi . $$
Quindi $H_t * f$ è la serie dell'@eq:fwrk-heat-series. In parole semplici, $H_t(\theta)$ è la temperatura che parte da un'unità di calore concentrata in $\theta = 0$. La @fig:fwrk-heat-kernel la rappresenta.

::: figure fig:fwrk-heat-kernel {fig=n8-fwrk-heat-kernel panels=1 width=0.8}
Il nucleo del calore sulla circonferenza $H_t$ su $[-\pi, \pi]$ per $t = 0.01$, $0.1$ e $1$. I massimi $H_t(0)$ valgono $17.72454$, $5.60499$ e $1.77264$, e i valori in $\theta = \pi$ sono $0.00000$, $0.00000$ e $0.30063$. Ogni curva ha media $1$ sulla circonferenza.
:::

Il massimo $H_1(0) = \sum_n e^{-n^2} = 1.7726372$ è vicino a $\sqrt\pi = 1.7724539$, e $H_{0.01}(0)$ e $H_{0.1}(0)$ coincidono con $\sqrt{\pi/t}$ in tutte le cifre scritte. Il Capitolo 7 dimostra, con la formula di somma di Poisson, che $\sum_n e^{-n^2 t} = \sqrt{\pi/t} \sum_k e^{-\pi^2 k^2/t}$. Per $t = 1$ i termini $k = \pm 1$ aggiungono, in proporzione, $2 e^{-\pi^2} = 0.00010$.

## Un buon nucleo

::: proposition prop:fwrk-heat-kernel-good (Il nucleo del calore sulla circonferenza è un buon nucleo) {lean="none: Mathlib has no heat kernel on the circle and no good kernels"}
La famiglia $(H_t)_{t > 0}$ è una famiglia di buoni nuclei per $t \to 0$, nel senso della @def:fejr-good-kernel con $t \to 0$ al posto di $n \to \infty$. Più precisamente, per ogni $t > 0$:

1. $\frac{1}{2\pi} \int_{-\pi}^{\pi} H_t = 1$;
2. $H_t \ge 0$, quindi $\frac{1}{2\pi} \int_{-\pi}^{\pi} |H_t| = 1$;
3. per $0 < \delta < \pi$, $\int_{\delta \le |\theta| \le \pi} H_t(\theta) \, d\theta \le \frac{2\pi (1 - e^{-t})}{1 - \cos\delta}$, che tende a $0$ per $t \to 0$.
:::

::: proof
Parte 1. È $\hat H_t(0) = 1$.

Parte 2. Per $N \ge 0$ il nucleo di Fejér $F_N$ è un polinomio trigonometrico con $F_N \ge 0$, per la @prop:fejr-fejer-formula. I suoi coefficienti sono sommabili, poiché solo un numero finito è non nullo. Per la parte 3 del @thm:fwrk-heat, la temperatura $H_t * F_N$ che parte da $F_N$ è almeno $\min F_N \ge 0$. Inoltre $H_t * F_N = F_N * H_t$ e $F_N * H_t \to H_t$ uniformemente per $N \to \infty$ per il @thm:fejr-fejer, poiché $H_t$ è continua. Quindi $H_t \ge 0$ e allora $|H_t| = H_t$ ha media $1$ per la parte 1.

Parte 3. Poiché $1 - \cos\theta = 1 - \frac12 (e^{i\theta} + e^{-i\theta})$, i coefficienti danno
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} H_t(\theta) (1 - \cos\theta) \, d\theta = \hat H_t(0) - \frac12 \big( \hat H_t(1) + \hat H_t(-1) \big) = 1 - e^{-t} . $$
Su $\delta \le |\theta| \le \pi$ si ha $1 - \cos\theta \ge 1 - \cos\delta$, e la funzione integranda è ovunque almeno $0$ per la parte 2. Quindi $(1 - \cos\delta) \frac{1}{2\pi} \int_{\delta \le |\theta| \le \pi} H_t \le 1 - e^{-t}$.
:::

Il nucleo è concentrato: per $\delta = \frac12$ e $t = 0.01$ la stima della parte 3 è $0.51$, rispetto al totale $2\pi$.

## Ogni temperatura iniziale continua

Con il nucleo, il @thm:fwrk-heat si estende a ogni $f$ continua. Poni $u(\cdot, t) = H_t * f$ per $t > 0$ e $u(\cdot, 0) = f$.

1. La parte 1 del @thm:fwrk-heat vale, come per l'onda quadra.
2. $u(\cdot, t) \to f$ uniformemente, per la parte 2 del @thm:fejr-good-kernel.
3. Se $f$ è reale, $\min f \le u \le \max f$, poiché $H_t \ge 0$ ha media $1$.
4. La dimostrazione della parte 4 del @thm:fwrk-heat usa solo la continuità di $f$, quindi $u$ è l'unica soluzione.

Per una funzione integrabile limitata $f$ la temperatura tende a $f(\theta)$ in ogni punto di continuità, per la parte 1 del @thm:fejr-good-kernel. In un salto tende alla media dei due limiti laterali, per la parte 4 dello stesso teorema, poiché $H_t$ è pari. Quindi le curve della @fig:fwrk-heat passano per $0$ nei salti di $w$.

## Il teorema di Weierstrass con il calore

L'@exr:sw-heat segue la dimostrazione originale che Weierstrass diede del suo teorema di approssimazione, che regolarizza una funzione con il nucleo $e^{-x^2/s}$ sulla retta. La stessa idea sulla circonferenza dimostra la forma trigonometrica. Sia $f$ continua su $\mathbb{T}$ e $\varepsilon > 0$. Scegli $t$ tale che $|H_t * f - f| < \varepsilon$ ovunque. I coefficienti $e^{-n^2 t} \hat f(n)$ di $H_t * f$ sono sommabili, quindi per il @thm:fser-absolute-convergence le loro somme parziali convergono uniformemente a $H_t * f$. Una somma parziale $P$ con $|P - H_t * f| < \varepsilon$ è un polinomio trigonometrico con $|P - f| < 2\varepsilon$.

::: check chk:fwrk-heat-kernel
1. Calcola $\hat H_t(n)$ e usa il risultato per dimostrare che $H_s * H_t = H_{s + t}$ per $s, t > 0$.
2. Perché la parte 3 della @prop:fwrk-heat-kernel-good richiede che $H_t \ge 0$?
3. Trova $H_t * f$ per $f(\theta) = \cos 2\theta$.
:::
