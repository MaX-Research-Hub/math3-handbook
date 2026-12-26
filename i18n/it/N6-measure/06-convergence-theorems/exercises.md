---
title: Esercizi
source: content/N6-measure/06-convergence-theorems/exercises.md
source_hash: "8f1e8585"
translator: agent
reviewed_by: ""
---

::: exercise exr:mct-hypotheses {level=1}
Per ciascuna successione, trova il limite $f$, calcola $\lim_n \int f_n$ e indica quali tra i teoremi della convergenza monotona e dominata si applicano.

1. $f_n = \mathbf{1}_{[0, n]}$ su $[0, \infty)$.
2. $f_n(x) = x^n$ su $[0, 1]$.
3. $f_n(x) = e^{-nx}$ su $[0, \infty)$.
:::

::: exercise exr:mct-nxn {level=1}
Sia $f_n(x) = n x^n$ su $[0, 1]$. Calcola $\int_0^1 f_n \, dx$ e il limite di $f_n$ quasi ovunque. Dove va la massa? Dimostra che $\sup_n f_n$ non è integrabile.
:::

::: exercise exr:mct-decreasing {level=2}
Siano $f_1 \ge f_2 \ge \cdots \ge 0$ misurabili con $f_n \to f$ e $\int f_1 < \infty$. Dimostra che $\int f_n \to \int f$. Applica il @thm:mct-monotone a $f_1 - f_n$. Poi mostra che la condizione $\int f_1 < \infty$ è necessaria, con $f_n = \mathbf{1}_{[n, \infty)}$.
:::

::: exercise exr:mct-dct-example {level=2}
Calcola $\lim_n \int_0^\infty \big(1 + \frac{x}{n}\big)^{-n} \sin \frac{x}{n} \, dx$. Usa il fatto che $(1 + \frac{x}{n})^n$ cresce con $n$ per $x \ge 0$.
:::

::: exercise exr:mct-gaussian-derivative {level=2}
Sia $F(t) = \int_0^\infty e^{-t x^2} \, dx = \frac12 \sqrt{\pi / t}$ per $t > 0$. Deriva sotto il segno di integrale, con un inviluppo su ogni intervallo $(\delta, \infty)$, e calcola $\int_0^\infty x^2 e^{-x^2} \, dx$. Poi calcola $\int_0^\infty x^4 e^{-x^2} \, dx$.
:::

::: exercise exr:mct-fatou-strict {level=2}
Sia $f_n = 1 + \mathbf{1}_{[0, 1/2]}$ per $n$ pari e $f_n = 1 + \mathbf{1}_{(1/2, 1]}$ per $n$ dispari, su $[0, 1]$. Calcola $\liminf_n f_n$ e mostra che la disuguaglianza di Fatou è stretta. Esiste una successione $f_n \ge 0$ con $\int \liminf_n f_n = 1$ e $\liminf_n \int f_n = \infty$?
:::

::: exercise exr:mct-density-chain {level=2}
Siano $g, h \ge 0$ misurabili, sia $\nu = g \cdot \mu$ e sia $\rho = h \cdot \nu$. Usa l'@eq:mct-density per dimostrare che $\rho = (hg) \cdot \mu$. Con $\mu = m$, $g = 2 \cdot \mathbf{1}_{[0, 1]}$ e $h(x) = x$, calcola $\rho([0, \frac12])$.
:::

::: exercise exr:mct-series-limit {level=2}
Siano $a_{n, k}$ numeri tali che $a_{n, k} \to a_k$ per $n \to \infty$ per ogni $k$, e $|a_{n, k}| \le b_k$ con $\sum_k b_k < \infty$. Usa il @thm:mct-dominated con la misura di conteggio su $\mathbb{N}$ per dimostrare che $\sum_k a_{n, k} \to \sum_k a_k$. Poi dimostra che $\sum_{k=0}^{n} \binom{n}{k} n^{-k} \to e$.
:::

::: exercise exr:mct-second-dream {level=2 compute=true}
Dimostra che $\int_0^1 x^x \, dx = \sum_{n=1}^{\infty} (-1)^{n + 1} n^{-n}$ con il @cor:mct-series-signed. Poi calcola la somma con otto cifre decimali usando le somme parziali e la stima dell'errore per una serie alternata.
:::

::: exercise exr:mct-lean {level=2 lean=true}
In Lean con Mathlib, dimostra il primo lemma di Borel-Cantelli (@prop:mct-borel-cantelli). Per insiemi `s : ℕ → Set α` con `∑' i, μ (s i) ≠ ∞`, mostra `μ (Filter.limsup s Filter.atTop) = 0`. Usa `MeasureTheory.measure_limsup_atTop_eq_zero`.
:::

::: exercise exr:mct-sinc-limit {level=3}
Sia $F$ come nella @prop:mct-sinc-laplace e sia $I = \lim_{R \to \infty} \int_0^R \frac{\sin x}{x} \, dx$.

1. Sia $h > 0$ decrescente con derivata continua su $[R, S]$. Integra per parti per dimostrare che $\big| \int_R^S h(x) \sin x \, dx \big| \le 2 h(R)$.
2. Deduci che $I$ esiste e che $\big| F(t) - \int_0^R e^{-tx} \frac{\sin x}{x} \, dx \big| \le \frac2R$ per ogni $t > 0$ e $R > 0$.
3. Dimostra che $\int_0^R e^{-tx} \frac{\sin x}{x} \, dx \to \int_0^R \frac{\sin x}{x} \, dx$ per $t \to 0$ e concludi che $I = \frac{\pi}{2}$.
:::

::: exercise exr:mct-vitali-converse {level=3}
Sia $\mu(X) < \infty$, siano $f_n$ e $f$ integrabili e sia $\int |f_n - f| \to 0$. Dimostra che $(f_n)$ è uniformemente integrabile. Usa la continuità assoluta dell'integrale (@thm:lint-absolute-continuity) e la disuguaglianza di Markov (@prop:lint-markov).
:::

::: exercise exr:mct-ui-equivalent {level=3}
Sia $\mu(X) < \infty$. Dimostra che una famiglia $\mathcal{F}$ di funzioni integrabili è uniformemente integrabile esattamente quando valgono entrambe le condizioni:

1. $\sup_{f \in \mathcal{F}} \int |f| < \infty$;
2. per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che $\int_A |f| < \varepsilon$ per ogni $f \in \mathcal{F}$ e ogni $A$ con $\mu(A) < \delta$.
:::

::: exercise exr:mct-densities-converge {level=3}
Siano $f_n \ge 0$ e $f \ge 0$ integrabili, con $f_n \to f$ quasi ovunque e $\int f_n \to \int f$. Dimostra che $\int |f_n - f| \to 0$. Applica il @thm:mct-dominated a $(f - f_n)^+ \le f$ e usa $|f_n - f| = 2 (f - f_n)^+ + (f_n - f)$. Perché questo non contraddice i picchi della @sec:mct-escape?
:::

::: exercise exr:mct-levi {level=2}
Beppo Levi enunciò il teorema della convergenza monotona nel 1906 per serie di funzioni integrabili non negative [@levi1906]. Dimostra la sua versione: se $g_k \ge 0$ sono integrabili e $\sum_k \int g_k < \infty$, allora $\sum_k g_k$ è finita quasi ovunque ed è integrabile. Poi mostra che la condizione sugli integrali non si può eliminare: trova $g_k \ge 0$ su $[0, 1]$ con $\int g_k \to 0$ ma $\sum_k g_k = \infty$ su un insieme di misura positiva.
:::
