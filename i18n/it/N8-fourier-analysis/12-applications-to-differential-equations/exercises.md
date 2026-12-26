---
title: Esercizi
source: content/N8-fourier-analysis/12-applications-to-differential-equations/exercises.md
source_hash: "420fb8c4"
translator: agent
reviewed_by: ""
---

::: exercise exr:fpde-gaussian {level=1}
Risolvi $u_t = u_{xx}$ su $\mathbb{R}$ con $u(x, 0) = e^{-\pi x^2}$. Trova l'altezza e l'area di $u(\cdot, t)$.
:::

::: exercise exr:fpde-standing {level=1}
Usa la formula di d'Alembert per $f(x) = \sin x$ e $g = 0$. Scrivi la soluzione come prodotto e trova i punti che non si muovono mai.
:::

::: exercise exr:fpde-hyperbolic {level=1}
Trova il moltiplicatore di $\frac{\partial^2}{\partial x^2} - \frac{\partial^2}{\partial y^2}$ su $\mathbb{R}^2$. Dove si annulla?
:::

::: exercise exr:fpde-moments {level=2}
Dimostra che $\int x_j K_t(x) \, dx = 0$ e $\int |x|^2 K_t(x) \, dx = 2nt$ su $\mathbb{R}^n$. Quanto si è allontanato il calore dall'origine al tempo $t$?
:::

::: exercise exr:fpde-one-wave {level=2}
Sia $n = 1$, sia $f \in \mathcal{S}(\mathbb{R})$ reale e $g = f'$. Dimostra che la soluzione dell'equazione delle onde è un'onda che si propaga verso sinistra. Confronta le due parti della sua energia.
:::

::: exercise exr:fpde-plane-box {level=2}
Sia $f = \mathbf{1}_{[-1, 1]}$ e $u(x, y) = (P_y * f)(x)$.

1. Esprimi $u$ con l'arcotangente e trova $u(0, 1)$.
2. Trova il limite di $u(1, y)$ per $y \to 0$.
:::

::: exercise exr:fpde-double-pole {level=2}
Risolvi $-u'' + u = e^{-|x|}$ in $\mathcal{S}'(\mathbb{R})$. Qual è il più grande $k$ per cui $u$ è di classe $C^k$?
:::

::: exercise exr:fpde-multiplier-norm {level=2}
Sia $m$ limitata e misurabile. Dimostra che la norma di $T_m$ su $L^2(\mathbb{R}^n)$ è $\lVert m \rVert_\infty$. Quando $T_m$ è unitario?
:::

::: exercise exr:fpde-backward {level=2}
Sia $f_k(x) = e^{-k} \cos(2\pi k x)$ per $k = 1, 2, \dots$. Trova la soluzione limitata $u_k$ di $u_t = u_{xx}$ per $-1 \le t \le 0$ con $u_k(x, 0) = f_k(x)$. Dimostra che $f_k$ e tutte le sue derivate tendono a $0$ uniformemente, mentre $\sup_x |u_k(x, t)| \to \infty$ per ogni $t < 0$.
:::

::: exercise exr:fpde-large-time {level=3}
Sia $f \in L^1(\mathbb{R}^n)$ e $M = \int f$. Dimostra che $\lVert K_t * f - M K_t \rVert_1 \to 0$ per $t \to \infty$. In che senso il calore dimentica tutto tranne la sua quantità totale?
:::

::: exercise exr:fpde-plane-growth {level=3}
Sia $u$ continua per $y \ge 0$ e armonica per $y > 0$, con $u(x, 0) = 0$. Supponi che $|u(x, y)| \le C (1 + |x| + y)^a$ con $a < 1$. Dimostra che $u = 0$. Quindi il @thm:fpde-half-plane ha una classe di unicità più ampia.
:::

::: exercise exr:fpde-poisson-regularity {level=3}
Sia $u \in L^2(\mathbb{R}^n)$ e $\Delta u \in H^s(\mathbb{R}^n)$ per qualche $s \in \mathbb{R}$. Dimostra che $u \in H^{s + 2}(\mathbb{R}^n)$. Dimostra con un esempio che $u \in \mathcal{S}'(\mathbb{R}^n)$ non basta.
:::

::: exercise exr:fpde-decay {level=3}
Sia $u$ la soluzione dell'equazione di Schrödinger libera con dato iniziale $f$.

1. Sia $f \in L^1 \cap L^2$ e $2 \le p \le \infty$. Dimostra che $\lVert u(t) \rVert_p \le (4\pi|t|)^{-n(\frac12 - \frac1p)} \lVert f \rVert_1^{1 - \frac2p} \lVert f \rVert_2^{\frac2p}$.
2. Sia $f \in L^2(\mathbb{R}^n)$ e $R > 0$. Dimostra che $\int_{|x| \le R} |u(x, t)|^2 \, dx \to 0$ per $|t| \to \infty$.
:::

::: exercise exr:fpde-kirchhoff {level=3}
Siano $f, g \in \mathcal{S}(\mathbb{R}^3)$ e $t > 0$. Dimostra che la media di $e^{2\pi i y \cdot \xi}$ sulla sfera $|y| = t$ è $\frac{\sin(2\pi t|\xi|)}{2\pi t|\xi|}$. Deduci l'@eq:fpde-kirchhoff dal @thm:fpde-wave.
:::

::: exercise exr:fpde-fourier-line {level=4 source=fourier1822}
Sia $f$ continua su $\mathbb{R}$ con $|f(x)| \le A e^{ax^2}$ per qualche $A, a > 0$. Dimostra che l'integrale di Fourier
$$ u(x, t) = \frac{1}{\sqrt\pi} \int_{-\infty}^\infty f \big( x + 2\sqrt t \, q \big) \, e^{-q^2} \, dq $$
converge per $0 < t < \frac{1}{4a}$, che lì risolve $u_t = u_{xx}$, e che $u(x, t) \to f(x_0)$ per $(x, t) \to (x_0, 0)$. Dimostra che il tempo $\frac{1}{4a}$ non si può migliorare.
:::

::: exercise exr:fpde-tychonoff {level=4 source=tychonoff1935b}
Sia $g(t) = e^{-1/t^2}$ per $t > 0$ e $g(t) = 0$ per $t \le 0$. Dimostra che
$$ u(x, t) = \sum_{k=0}^\infty \frac{g^{(k)}(t)}{(2k)!} \, x^{2k} $$
ha derivate di ogni ordine su $\mathbb{R}^2$, risolve $u_t = u_{xx}$ e si annulla per $t \le 0$, ma non per $t > 0$. Suggerimento: usa la stima di Cauchy sulla circonferenza di raggio $\theta t$ centrata in $t$, con un $\theta > 0$ piccolo e fissato, per maggiorare $|g^{(k)}(t)|$ con $\frac{k!}{(\theta t)^k} e^{-1/(2t^2)}$.
:::

::: exercise exr:fpde-heat-compute {level=2 compute=true}
Esegui l'@alg:fpde-heat per $f(x) = e^{-\pi x^2}$ e $t = 1$ con $L = 8$, $16$, $24$ e $N = 128$, $256$, $512$. Confronta con la soluzione dell'@exr:fpde-gaussian. Spiega la grandezza dell'errore massimo con le copie di $f$ alla distanza $L$.
:::

::: exercise exr:fpde-lean {level=2 lean=true}
Enuncia in Lean che il laplaciano di una funzione di Schwartz su $\mathbb{R}^n$ è $-(2\pi)^2$ volte l'operatore con moltiplicatore $|\xi|^2$, applicato alla funzione. Dimostralo con Mathlib.
:::

## Approfondimenti

- Spiega a un compagno perché una goccia d'inchiostro si diffonde e invece un suono arriva, usando solo i due fattori a frequenza alta.
- Parlane con i compagni: l'equazione del calore dà subito una temperatura diversa da zero anche molto lontano. È un difetto del modello?
- Spiega l'idea principale con parole tue: perché un'equazione a coefficienti costanti è una piccola equazione per ogni frequenza?
- Progetto: esegui il pacchetto d'onda con $k = 0$, $1$ e $2$. Misura il suo centro e la sua larghezza a diversi istanti e confrontali con l'@ex:fpde-packet.
