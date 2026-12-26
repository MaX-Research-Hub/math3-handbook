---
title: Esercizi
source: content/N8-fourier-analysis/06-plancherel/exercises.md
source_hash: "e475604f"
translator: agent
reviewed_by: ""
---

::: exercise exr:plch-exp-norms {level=1}
Sia $a > 0$ e $f(x) = e^{-a|x|}$ su $\mathbb{R}$. Dimostra che $\lVert f \rVert_2^2 = \frac1a$ e che $\hat f(\xi) = \frac{2a}{a^2 + 4\pi^2 \xi^2}$. Deduci che $\int_{-\infty}^{\infty} \frac{d\xi}{(a^2 + 4\pi^2 \xi^2)^2} = \frac{1}{4a^3}$.
:::

::: exercise exr:plch-sinc-square {level=1}
Sia $a > 0$. Trova la trasformata di $\mathbf{1}_{[-a, a]}$ e deduci che $\int_{-\infty}^{\infty} \big( \frac{\sin 2\pi a \xi}{\pi \xi} \big)^2 \, d\xi = 2a$.
:::

::: exercise exr:plch-h3 {level=1}
Dimostra che $h_3(x) = 4\sqrt{2\pi} \, (4\pi x^3 - 3x) e^{-\pi x^2}$ e usa le regole di derivazione della @prop:ftr-derivative per controllare che $\mathcal{F} h_3 = i h_3$.
:::

::: exercise exr:plch-double {level=2}
Dimostra che $\mathcal{F}(\mathcal{F} f)(x) = f(-x)$ per quasi ogni $x$, per ogni $f \in L^2(\mathbb{R}^n)$. Non usare le funzioni di Hermite.
:::

::: exercise exr:plch-oscillator {level=2}
Dimostra che $-h_n'' + 4\pi^2 x^2 h_n = 2\pi (2n + 1) h_n$. Sia $C$ l'operatore della Sezione 6.4 e $D g = x g + \frac{1}{2\pi} g'$. Controlla che $D h_n = \frac{2n}{\sqrt{2\pi}} h_{n-1}$, dove il secondo membro è $0$ per $n = 0$, e calcola $C D + D C$ in due modi.
:::

::: exercise exr:plch-sinc-cube {level=2}
Sia $B = \pi \mathbf{1}_{[-1/(2\pi), 1/(2\pi)]}$. Dimostra che $\hat B(x) = \frac{\sin x}{x}$, calcola $B * B$ e usa il teorema di Plancherel per dimostrare che $\int_{-\infty}^{\infty} \big( \frac{\sin x}{x} \big)^3 \, dx = \frac{3\pi}{4}$.
:::

::: exercise exr:plch-hilbert-cos {level=2}
Sia $H_\varepsilon$ come nella @prop:plch-principal-value. Dimostra che $H_\varepsilon \cos(x) \to \sin x$ per ogni $x$ per $\varepsilon \to 0$, benché $\cos \notin L^2(\mathbb{R})$.
:::

::: exercise exr:plch-hilbert-interval {level=2}
Sia $a < b$. Dimostra che $H \mathbf{1}_{[a, b]}(x) = \frac{1}{\pi} \ln \big| \frac{x - a}{x - b} \big|$ per $x \ne a, b$, e che $\int_{-\infty}^{\infty} \frac{1}{\pi^2} \ln^2 \big| \frac{x - a}{x - b} \big| \, dx = b - a$.
:::

::: exercise exr:plch-chirp {level=2}
Dimostra l'@eq:plch-chirp e trova $c_p$. Dimostra che $c_4 = 1.0676$ e che $\lVert \hat f_t \rVert_{4/3} / \lVert f_t \rVert_4 \to \infty$ come $t^{1/4}$.
:::

::: exercise exr:plch-schwartz-second {level=3}
Dai una seconda dimostrazione del @thm:plch-schwartz. Per $f \in \mathcal{S}(\mathbb{R}^n)$, dimostra che l'autocorrelazione $A_f$ dell'@eq:plch-autocorrelation appartiene a $\mathcal{S}(\mathbb{R}^n)$ e che $\hat A_f = |\hat f|^2$, senza usare la @prop:plch-autocorrelation. Poi scrivi la formula di inversione per $A_f$ in $0$.
:::

::: exercise exr:plch-gauss-proof {level=3}
Sia $f \in L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$ e $g = A_f$. Dimostra che $\lVert \hat f \rVert_2 = \lVert f \rVert_2$ senza usare il @thm:plch-schwartz e la @prop:plch-autocorrelation.

1. Dimostra che $g$ è continua e integrabile, e che $\hat g = |\hat f|^2$.
2. Sia $G_\delta(x) = \delta^{-n/2} e^{-\pi |x|^2 / \delta}$ il nucleo di Gauss del Capitolo 5, con $\hat G_\delta(\xi) = e^{-\pi \delta |\xi|^2}$ (@eq:ftr-gauss-kernel). Dimostra che $\int |\hat f|^2 \hat G_\delta = \int g \, G_\delta$.
3. Fai tendere $\delta \to 0$ e concludi che $\lVert \hat f \rVert_2 = \lVert f \rVert_2$.
:::

::: exercise exr:plch-generating {level=3}
Dimostra la @prop:plch-hermite-transform con la funzione generatrice $\sum_{n \ge 0} H_n(y) \frac{t^n}{n!} = e^{2yt - t^2}$. Ricava questa identità dall'@eq:plch-rodrigues e dalla formula di Taylor. Deduci una forma chiusa per $\sum_n h_n(x) \frac{t^n}{n!}$, prendi la trasformata e confronta i coefficienti di $t^n$.
:::

::: exercise exr:plch-conjugate {level=3}
Per $f \in L^2(\mathbb{T})$, sia $\tilde f \in L^2(\mathbb{T})$ con coefficienti $-i \operatorname{sgn}(n) \hat f(n)$.

1. Dimostra che $\lVert \tilde f \rVert_2^2 = \lVert f \rVert_2^2 - |\hat f(0)|^2$ e che $\tilde{\tilde f} = -f + \hat f(0)$.
2. Dimostra che $\tilde f$ è reale quando $f$ è reale, e che $f + i \tilde f$ non ha frequenze negative.
3. Trova $\tilde f$ per $f(\theta) = \frac{1 - r^2}{1 - 2r \cos \theta + r^2}$, $0 \le r < 1$.
:::

::: exercise exr:plch-projections {level=3}
Per $k = 0, 1, 2, 3$ sia $P_k = \frac14 \sum_{j=0}^{3} i^{jk} \mathcal{F}^j$ su $L^2(\mathbb{R}^n)$. Usa solo il fatto che $\mathcal{F}$ è unitario con $\mathcal{F}^4 = I$. Dimostra che le $P_k$ sono proiezioni ortogonali con $P_j P_k = 0$ per $j \ne k$ e $P_0 + P_1 + P_2 + P_3 = I$, e che $\mathcal{F} P_k = (-i)^k P_k$. Deduci che l'immagine di $P_k$ è l'autospazio di $(-i)^k$.
:::

::: exercise exr:plch-plancherel-1910 {level=4 source=plancherel1910}
Plancherel definì la trasformata di $f \in L^2(\mathbb{R})$ con la derivata di un integrale. Dimostra che per quasi ogni $\xi$,
$$ \mathcal{F} f(\xi) = \frac{d}{d\xi} \int_{-\infty}^{\infty} f(x) \, \frac{e^{-2\pi i x \xi} - 1}{-2\pi i x} \, dx . $$
:::

::: exercise exr:plch-wiener {level=4 source=wiener1933}
Wiener costruì la trasformata su $L^2(\mathbb{R})$ a partire dalle funzioni di Hermite. Sia $e_n = h_n / \lVert h_n \rVert_2$ e definisci $W f = \sum_n (-i)^n \langle e_n, f \rangle e_n$.

1. Usa il @thm:plch-hermite-basis e il @thm:hilb-parseval per dimostrare che $W$ è unitario e $W^4 = I$.
2. Sia $a$ reale e $g(x) = e^{-\pi (x - a)^2}$. Sviluppa $g$ con la funzione generatrice dell'@exr:plch-generating e dimostra che $W g = \hat g$.
3. Sia $f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$. Dimostra che $\int \hat f \, h_n = \int (W f) \, h_n$ per ogni $n$. Deduci che $W f = \hat f$, e quindi la parte 2 del @thm:plch-plancherel per $n = 1$.
:::

::: exercise exr:plch-hermite-compute {level=2 compute=true}
Usa `Hermite` di `examples/N8/plancherel` per calcolare $e_0, \dots, e_{19}$ su $[-10, 10]$ con passo $0.001$.

1. Calcola la matrice dei prodotti scalari $\langle e_j, e_k \rangle$ con la formula dei trapezi, e la sua massima distanza dall'identità.
2. Calcola $\mathcal{F} e_5$ con `Transform` per $\xi \in [-3, 3]$ e confronta con $-i e_5$.
3. Spiega perché le somme della parte 1 sono accurate ben oltre l'ordine $h^2$ della formula dei trapezi.
:::

::: exercise exr:plch-lean {level=2 lean=true}
In Mathlib, `MeasureTheory.Lp.norm_fourier_eq` dice che la trasformata di Fourier su $L^2$ conserva la norma. Enuncia in Lean che $\lVert \mathcal{F} f \rVert = \lVert f \rVert$ per ogni `f : Lp (α := ℝ) ℂ 2` e dimostralo applicando il lemma. Quale parte del @thm:plch-plancherel è questa?
:::

## Approfondimenti

- L'integrale $\int f(x) e^{-2\pi i x \xi} \, dx$ può divergere per ogni $\xi$ quando $f \in L^2$, eppure $\mathcal{F} f$ è definita. Spiega a un compagno in che senso $\mathcal{F} f$ è la trasformata di $f$.
- La trasformata ha i quattro autovalori $1, -i, -1, i$. Spiega che cosa fa $\mathcal{F}^2$ a una funzione e perché ne segue che $\mathcal{F}^4 = I$.
- La trasformata di Hilbert conserva la norma $L^2$ ma manda un rettangolo, che è limitato, in una funzione non limitata. Spiega quali norme tiene sotto controllo.
- Progetto: calcola le trasformate dei troncamenti di $e^{-\pi (1 - i t) x^2}$ per alcuni valori di $t$ e disegna $|\hat f_t|$ accanto a $|f_t|$.
