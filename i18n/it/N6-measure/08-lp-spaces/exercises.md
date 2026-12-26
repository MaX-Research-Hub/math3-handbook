---
title: Esercizi
source: content/N6-measure/08-lp-spaces/exercises.md
source_hash: "e0776c94"
translator: agent
reviewed_by: ""
---

::: exercise exr:lsp-indicator {level=1}
Sia $\mu(A) > 0$ e $c$ un numero. Trova $\lVert c \mathbf{1}_A \rVert_p$ per $1 \le p \le \infty$. Per quali $p$ la funzione $\mathbf{1}_A$ appartiene a $L^p(\mu)$ quando $\mu(A) = \infty$?
:::

::: exercise exr:lsp-conjugate {level=1}
Trova i coniugati di $p = \frac32$, $2$ e $3$. Dimostra che $(p - 1)(q - 1) = 1$ e $q = \frac{p}{p - 1}$ per $p, q \in (1, \infty)$ coniugati.
:::

::: exercise exr:lsp-inverse-sqrt {level=1}
Sia $a > 0$. Per quali $p \in [1, \infty]$ la funzione $x^{-a}$ appartiene a $L^p(0, 1)$? A $L^p(1, \infty)$? Dimostra che non appartiene ad alcun $L^p(0, \infty)$.
:::

::: exercise exr:lsp-decay {level=2}
Dimostra che $(1 + |x|)^{-1}$ appartiene a $L^p(\mathbb{R})$ esattamente per $1 < p \le \infty$. Sia $1 \le p < r < \infty$. Con potenze di questa funzione e di $x^{-1} \mathbf{1}_{(0, 1)}$, mostra che né $L^p(\mathbb{R})$ né $L^r(\mathbb{R})$ contiene l'altro.
:::

::: exercise exr:lsp-ell-p {level=2}
Sia $1 \le p < r \le \infty$. Dimostra che $(k^{-1/p})_{k \ge 1}$ appartiene a $\ell^r$ ma non a $\ell^p$, così che l'inclusione della @prop:lsp-inclusions è stretta.
:::

::: exercise exr:lsp-typewriter {level=1}
Sia $f_n$ la macchina da scrivere della @fig:lsp-typewriter. Dimostra che $f_n \to 0$ in $L^p$ per $p < \infty$ e in misura, ma non in $L^\infty$. Trova una sottosuccessione che converga a $0$ quasi ovunque, come promette la @prop:lsp-riesz-subsequence.
:::

::: exercise exr:lsp-three-holder {level=2}
Siano $p, q, r \in (1, \infty)$ con $\frac1p + \frac1q + \frac1r = 1$. Dimostra che $\int |f g h| \, d\mu \le \lVert f \rVert_p \lVert g \rVert_q \lVert h \rVert_r$.
:::

::: exercise exr:lsp-limit-infinity {level=2}
Sia $f \in L^r(\mu)$ per qualche $r < \infty$. Dimostra che $\lVert f \rVert_p \to \lVert f \rVert_\infty$ per $p \to \infty$. Usa l'insieme $\{|f| > t\}$ per $t < \lVert f \rVert_\infty$ per una stima dal basso, e $|f|^p \le \lVert f \rVert_\infty^{p - r} |f|^r$ per una stima dall'alto.
:::

::: exercise exr:lsp-interpolation {level=2}
Siano $1 \le p_0 < p < p_1 < \infty$ e $\frac1p = \frac{\theta}{p_0} + \frac{1 - \theta}{p_1}$ con $0 < \theta < 1$. Dimostra che $\lVert f \rVert_p \le \lVert f \rVert_{p_0}^\theta \lVert f \rVert_{p_1}^{1 - \theta}$.
:::

::: exercise exr:lsp-escape {level=1}
Siano $f_k = \mathbf{1}_{[k, k + 1]}$ su $\mathbb{R}$. Dimostra che $f_k \to 0$ in ogni punto, ma non in misura e in nessun $L^p$. Quale condizione della parte 2 della @prop:lsp-modes non vale?
:::

::: exercise exr:lsp-nearest-step {level=2}
Sia $V_n \subseteq L^2(0, 1)$ lo spazio delle funzioni costanti su ogni intervallo $(\frac{j - 1}{n}, \frac{j}{n})$. Dimostra che la proiezione di $f$ su $V_n$ (@thm:lsp-projection) ha come valore la media di $f$ su ogni intervallo. Trova la distanza di $f(x) = x$ da $V_n$.
:::

::: exercise exr:lsp-mollify-error {level=2}
Sia $\varphi$ un mollificatore pari su $\mathbb{R}$ e $0 < \varepsilon \le \frac12$. Dimostra che $\lVert \mathbf{1}_{[0, 1]} * \varphi_\varepsilon - \mathbf{1}_{[0, 1]} \rVert_1 = 2 \varepsilon \int |y| \varphi(y) \, dy$.
:::

::: exercise exr:lsp-compute {level=2 compute=true}
Per $p = \frac32, 2, 3, 6$, estrai a caso $10\,000$ coppie di vettori $a, b \in \mathbb{R}^{10}$ con componenti normali. Trova i valori massimi dei rapporti $H = \frac{\lVert a b \rVert_1}{\lVert a \rVert_p \lVert b \rVert_q}$ e $M = \frac{\lVert a + b \rVert_p}{\lVert a \rVert_p + \lVert b \rVert_p}$. Poi trova due vettori con $H = 1$ e due con $M = 1$.
:::

::: exercise exr:lsp-lean {level=2 lean=true}
In Lean con Mathlib, la norma $L^p$ di $f$ è `eLpNorm f p μ`, con valori in $[0, \infty]$. Dimostra la disuguaglianza di Minkowski (@thm:lsp-minkowski) nella forma `eLpNorm (f + g) p μ ≤ eLpNorm f p μ + eLpNorm g p μ` per `1 ≤ p`, con `MeasureTheory.eLpNorm_add_le`.
:::

::: exercise exr:lsp-dominated-measure {level=3}
Siano $1 \le p < \infty$, $f_k \to f$ in misura e $|f_k| \le g$ con $g \in L^p(\mu)$. Dimostra che $f_k \to f$ in $L^p$. Usa la @prop:lsp-riesz-subsequence su una sottosuccessione.
:::

::: exercise exr:lsp-clarkson {level=3}
Sia $2 \le p < \infty$.

1. Per $a$ e $b$ reali, dimostra che $|a + b|^p + |a - b|^p \le 2^{p - 1} (|a|^p + |b|^p)$. Confronta con la norma $\ell^2$ di $(a + b, a - b)$.
2. Deduci che $\big\lVert \frac{f + g}{2} \big\rVert_p^p + \big\lVert \frac{f - g}{2} \big\rVert_p^p \le \frac12 \big( \lVert f \rVert_p^p + \lVert g \rVert_p^p \big)$.
3. Siano $\lVert f \rVert_p = \lVert g \rVert_p = 1$ e $\lVert f - g \rVert_p \ge \delta$. Dimostra che $\lVert \frac{f + g}{2} \rVert_p^p \le 1 - (\delta / 2)^p$.
:::

::: exercise exr:lsp-riesz-dual {level=4}
Sia $1 < p \le 2$, sia $q$ il coniugato di $p$ e sia $\Lambda$ lineare su $L^p[0, 1]$ con $|\Lambda f| \le C \lVert f \rVert_p$. Dimostra che esiste $g \in L^q[0, 1]$ con $\lVert g \rVert_q \le C$ e $\Lambda f = \int f g$ per ogni $f \in L^p$ [@riesz1910].

1. Usa $L^2 \subseteq L^p$ e la @prop:lsp-l2-functional per trovare $g \in L^2$.
2. Valuta $\Lambda$ su $f = |g|^{q - 1} \operatorname{sign}(g) \mathbf{1}_{\{|g| \le N\}}$.
3. Estendi la formula dalle funzioni limitate a tutto $L^p$.
:::

::: exercise exr:lsp-kr-converse {level=4}
Sia $1 \le p < \infty$ e sia $\mathcal{F} \subseteq L^p(\mathbb{R}^n)$ totalmente limitato. Dimostra che $\mathcal{F}$ ha le tre proprietà del @thm:lsp-kolmogorov-riesz. Usa una $\delta$-rete finita, e la @prop:lsp-translation e la convergenza dominata per ciascuno dei suoi punti [@hancheolsen2010].
:::
