---
title: Esercizi
source: content/N7-functional-analysis/11-banach-algebras/exercises.md
source_hash: "909a7c3c"
translator: agent
reviewed_by: ""
---

::: exercise exr:gelf-inverse-l1 {level=1}
1. Dimostra che $e_0 - \frac12 e_1$ è invertibile in $\ell^1(\mathbb{N})$ e trova il suo inverso.
2. Dimostra che $e_1 - \frac12 e_0$ è invertibile in $\ell^1(\mathbb{Z})$ ma non in $\ell^1(\mathbb{N})$. Trova il suo inverso in $\ell^1(\mathbb{Z})$.
:::

::: exercise exr:gelf-c2 {level=1}
1. Considera $\mathbb{C}^2$ con il prodotto $(a_1, a_2)(b_1, b_2) = (a_1 b_1, a_2 b_2)$ e la norma $\max(|a_1|, |a_2|)$. Trova tutti i suoi caratteri e trova lo spettro di $(a_1, a_2)$.
2. Dimostra che l'algebra delle matrici complesse $2 \times 2$ non ha funzionali lineari moltiplicativi non nulli.
:::

::: exercise exr:gelf-c-star-ck {level=1}
1. Dimostra che $C(K)$ con $f^* = \overline{f}$ soddisfa l'@eq:gelf-c-star.
2. Su $\ell^1(\mathbb{Z})$ poni $(x^*)_n = \overline{x_{-n}}$. Dimostra che è un'involuzione con $\lVert x^* \rVert_1 = \lVert x \rVert_1$, e calcola $\lVert x^* x \rVert_1$ e $\lVert x \rVert_1^2$ per $x = e_0 + e_1 - e_2$.
:::

::: exercise exr:gelf-weighted {level=2}
Sia $\ell^1_\omega(\mathbb{Z})$ lo spazio delle successioni $x$ su $\mathbb{Z}$ con $\lVert x \rVert_\omega = \sum_n |x_n| \, 2^{|n|} < \infty$, con il prodotto @eq:gelf-convolution.

1. Dimostra che $\ell^1_\omega(\mathbb{Z})$ è un'algebra di Banach commutativa con unità.
2. Dimostra che i suoi caratteri sono le applicazioni $x \mapsto \sum_n x_n w^n$ con $\frac12 \le |w| \le 2$. Trova $\sigma(e_1)$.
3. $2 e_0 - e_1$ è invertibile in $\ell^1_\omega(\mathbb{Z})$? È invertibile in $\ell^1(\mathbb{Z})$?
:::

::: exercise exr:gelf-bidisc {level=2}
Sia $\ell^1(\mathbb{N}^2)$ lo spazio delle famiglie $(x_{j k})_{j, k \ge 0}$ con $\sum_{j, k} |x_{j k}| < \infty$, con il prodotto $(x * y)_{j k} = \sum_{p \le j, \, q \le k} x_{p q} \, y_{j - p, \, k - q}$.

1. Dimostra che è un'algebra di Banach commutativa con unità.
2. Dimostra che i suoi caratteri sono le applicazioni $x \mapsto \sum_{j, k} x_{j k} w_1^j w_2^k$ con $|w_1| \le 1$ e $|w_2| \le 1$, e che $\Delta(\ell^1(\mathbb{N}^2))$ è omeomorfo al bidisco chiuso.
3. Sia $e_{j k}$ la famiglia con $1$ in $(j, k)$ e $0$ altrove. $e_{0 0} - \frac12 e_{1 0} - \frac12 e_{0 1}$ è invertibile?
:::

::: exercise exr:gelf-cos-squared {level=2}
Sia $f(t) = (2 + \cos t)^{-2}$ e $r = 2 - \sqrt3$.

1. Dimostra che $f \in W$ in due modi: con il @thm:gelf-wiener, e con l'@eq:gelf-two-plus-cos con l'@eq:gelf-product.
2. Dimostra che i coefficienti di $f$ sono $c_n = (-r)^{|n|} \big( \frac{2}{3 \sqrt3} + \frac{|n|}{3} \big)$.
3. Trova $\lVert f \rVert_W$.
:::

::: exercise exr:gelf-not-dense {level=2}
Identifica $\Delta(\ell^1(\mathbb{N}))$ con $\overline{\mathbb{D}}$ per la @prop:gelf-disc. Sia $g(w) = |w|^2$.

1. Dimostra che $p(0) = \frac{1}{2 \pi} \int_0^{2 \pi} p(e^{i t}) \, dt$ per ogni trasformata $p = \hat{x}$ con $x \in \ell^1(\mathbb{N})$.
2. Dimostra che $\lVert \hat{x} - g \rVert_\infty \ge \frac12$ per ogni $x \in \ell^1(\mathbb{N})$. Deduci che l'immagine della trasformata di Gelfand non è densa in $C(\overline{\mathbb{D}})$.
:::

::: exercise exr:gelf-c1 {level=2}
Sia $A = C^1[0, 1]$, l'insieme delle funzioni con derivata continua, con la norma $\lVert f \rVert = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$.

1. Dimostra che $A$ è un'algebra di Banach commutativa con unità.
2. Dimostra che i caratteri di $A$ sono le valutazioni $\delta_s$ con $s \in [0, 1]$.
3. Sia $u(x) = x$. Trova $r(u)$ e $\lVert u \rVert$, e dimostra che la trasformata di Gelfand di $A$ non conserva la norma.
:::

::: exercise exr:gelf-exponential {level=2}
Sia $A$ un'algebra di Banach commutativa con unità, e poni $e^a = \sum_{n \ge 0} a^n / n!$ per $a \in A$.

1. Dimostra che la serie converge, che $e^{a + b} = e^a e^b$, e che $e^a$ è invertibile.
2. Dimostra che $\sigma(e^a) = \{ e^z : z \in \sigma(a) \}$.
3. Sia $h$ un elemento autoaggiunto di una C\*-algebra. Dimostra che $e^{i h}$ è unitario.
:::

::: exercise exr:gelf-polar {level=2}
1. Trova $|T|$ e $U$ della @prop:gelf-square-root per la matrice $T$ con righe $(0, 1)$ e $(0, 0)$.
2. Fai lo stesso per $M_g$ su $L^2[0, 1]$, con $g \in C[0, 1]$.
3. Sia $T \in B(H)$ invertibile. Dimostra che $T$ è normale esattamente quando $U |T| = |T| U$.
:::

::: exercise exr:gelf-real-mazur {level=3}
Sia $A$ un'algebra di Banach reale commutativa con unità, definita come nella @def:gelf-banach-algebra con scalari reali, in cui ogni $a \ne 0$ è invertibile. Questo esercizio mostra che $A$ è isomorfa a $\mathbb{R}$ o a $\mathbb{C}$.

1. Sia $B$ l'insieme delle coppie $(x, y) \in A \times A$, scritte $x + i y$, con $(x + i y)(u + i v) = (x u - y v) + i (x v + y u)$. Poni $\lVert x + i y \rVert_1 = \sup_\theta \big( \lVert x \cos \theta - y \sin \theta \rVert + \lVert x \sin \theta + y \cos \theta \rVert \big)$. Dimostra che $B$ è un'algebra complessa, e che $\lVert \cdot \rVert_1$ è una norma completa con $\lVert z w \rVert_1 \le \lVert z \rVert_1 \lVert w \rVert_1$. Trova una norma equivalente su $B$ che la renda un'algebra di Banach.
2. Sia $a \in A$, e sia $\alpha + i \beta \in \sigma_B(a)$ con $\alpha, \beta$ reali. Dimostra che $a^2 - 2 \alpha a + \alpha^2 + \beta^2 = 0$.
3. Deduci che $A = \mathbb{R} 1$, oppure che $A = \mathbb{R} 1 + \mathbb{R} j$ con $j^2 = -1$.
:::

::: exercise exr:gelf-isometric-transform {level=3}
Sia $A$ un'algebra di Banach commutativa con unità.

1. Dimostra che $\lVert \hat{a} \rVert_\infty = \lVert a \rVert$ per ogni $a \in A$ esattamente quando $\lVert a^2 \rVert = \lVert a \rVert^2$ per ogni $a \in A$.
2. Verifica che l'algebra dell'@exr:gelf-c1 non soddisfa la seconda condizione.
:::

::: exercise exr:gelf-wiener-two {level=3}
Sia $f(s, t) = \sum_{m, n \in \mathbb{Z}} c_{m n} e^{i (m s + n t)}$ con $\sum_{m, n} |c_{m n}| < \infty$, e supponi che $f$ non abbia zeri su $\mathbb{R}^2$. Dimostra che $1 / f$ ha la stessa forma. Descrivi l'algebra che usi e i suoi caratteri.
:::

::: exercise exr:gelf-c-star-norm {level=3}
Siano $A$ e $B$ C\*-algebre con unità, e sia $\pi \colon A \to B$ lineare e moltiplicativa, con $\pi(1) = 1$ e $\pi(a^*) = \pi(a)^*$. Non supporre che $\pi$ sia continua.

1. Dimostra che $\sigma(\pi(a)) \subseteq \sigma(a)$ per ogni $a \in A$.
2. Dimostra che $\lVert \pi(a) \rVert \le \lVert a \rVert$.
3. Deduci che un'algebra con un'involuzione ha al più una norma che la rende una C\*-algebra.
:::

::: exercise exr:gelf-gelfand1941 {level=4 source=gelfand1941}
Nel suo articolo Gelfand definì il radicale di un anello normato commutativo. Sia $A$ un'algebra di Banach commutativa con unità. Il suo radicale è l'intersezione dei suoi ideali massimali.

1. Dimostra che il radicale è il nucleo della trasformata di Gelfand, e che è l'insieme degli $a$ con $\lVert a^n \rVert^{1/n} \to 0$.
2. Su $L^1[0, 1]$ poni $(f * g)(x) = \int_0^x f(x - y) \, g(y) \, dy$. Dimostra che $f * g = g * f$, e che $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$.
3. Sia $f$ limitata, e sia $f^{* n}$ il prodotto di $n$ fattori $f$. Dimostra che $\lVert f^{* n} \rVert_1 \le \lVert f \rVert_\infty^n / n!$.
4. Sia $A_1 = L^1[0, 1] \times \mathbb{C}$, con $(f, \lambda)(g, \mu) = (f * g + \lambda g + \mu f, \lambda \mu)$ e $\lVert (f, \lambda) \rVert = \lVert f \rVert_1 + |\lambda|$. Dimostra che $A_1$ è un'algebra di Banach commutativa con unità, che $(f, \lambda) \mapsto \lambda$ è il suo unico carattere, e che il suo radicale è $L^1[0, 1] \times \{0\}$.
:::

::: exercise exr:gelf-gelfandnaimark1943 {level=4 source=gelfandnaimark1943}
Gelfand e Naimark dimostrarono, con ipotesi aggiuntive come quella usata qui, che una C\*-algebra è una sottoalgebra chiusa di un $B(H)$ chiusa rispetto all'aggiunta. Sia $A$ una C\*-algebra con unità, e supponi che $\sigma(a^* a) \subseteq [0, \infty)$ per ogni $a \in A$. Questo vale in ogni C\*-algebra, ma la dimostrazione è più lunga. Uno stato di $A$ è un'applicazione lineare $\omega \colon A \to \mathbb{C}$ con $\omega(1) = 1 = \lVert \omega \rVert$.

1. Sia $\omega$ uno stato. Dimostra che $\omega(h)$ è reale per $h = h^*$, e che $\omega(a^* a) \ge 0$. Per la seconda parte, poni $p = a^* a$ con $\lVert p \rVert \le 1$, e trova $\lVert 1 - p \rVert$.
2. Dimostra che $\langle a, b \rangle = \omega(a^* b)$ è una forma semidefinita positiva su $A$, e che $N = \{ a : \omega(a^* a) = 0 \}$ è un sottospazio con $b a \in N$ per $a \in N$ e $b \in A$.
3. Dimostra che $\omega(b^* a^* a b) \le \lVert a \rVert^2 \omega(b^* b)$. Usa la radice quadrata $c$ di $\lVert a \rVert^2 - a^* a$ nella C\*-algebra commutativa generata da $1$ e $a^* a$.
4. Sia $H_\omega$ il completamento di $A / N$ con questo prodotto scalare. Dimostra che $\pi_\omega(a) [b] = [a b]$ si estende a un operatore in $B(H_\omega)$ con $\lVert \pi_\omega(a) \rVert \le \lVert a \rVert$, che $\pi_\omega(a^*) = \pi_\omega(a)^*$, e che $\langle [1], \pi_\omega(a) [1] \rangle = \omega(a)$.
5. Per $a \in A$, trova uno stato con $\omega(a^* a) = \lVert a \rVert^2$. Deduci che la somma diretta delle $\pi_\omega$ su tutti gli stati conserva la norma.
:::

::: exercise exr:gelf-fft-aliasing {level=2 compute=true}
Usa l'@alg:gelf-inverse per $f = a + \cos t$ con $a > 1$.

1. Trova i coefficienti di $1/f$, come nella Sezione 11.1.
2. Per $a = 2$, fai una tabella dell'errore in $d_0$ per $N = 4$, $8$, $16$ e $32$, e confrontalo con la formula dell'errore della Sezione 11.4.
3. Per $a = 1.01$, trova la più piccola potenza di due $N$ per cui l'errore in $d_0$ è minore di $10^{-12}$, e spiega perché è molto più grande che per $a = 2$.
:::

::: exercise exr:gelf-lean {level=2 lean=true}
In Lean con Mathlib, sia `A` un'algebra di Banach complessa e `a : A`. Dimostra la formula di Gelfand della @prop:gelf-radius nella forma in cui `(‖a ^ n‖₊ : ℝ≥0∞) ^ (1 / n : ℝ)` tende a `spectralRadius ℂ a`. Usa `spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius`. Poi dimostra che `spectralRadius ℂ a` è al più `‖a ^ (n + 1)‖₊ ^ (1 / (n + 1))` quando `‖1‖ = 1`.
:::
