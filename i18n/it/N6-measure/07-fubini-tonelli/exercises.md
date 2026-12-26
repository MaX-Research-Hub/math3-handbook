---
title: Esercizi
source: content/N6-measure/07-fubini-tonelli/exercises.md
source_hash: "f2e4fd84"
translator: agent
reviewed_by: ""
---

::: exercise exr:fub-disc {level=1}
Sia $E$ il disco unitario chiuso in $\mathbb{R}^2$. Trova le sezioni $E_x$ e $E^y$, e trova $m_2(E)$ con l'@eq:fub-cavalieri.
:::

::: exercise exr:fub-xy-triangle {level=1}
Calcola $\int x y \, dm_2$ sul quadrato unitario e sul triangolo $\{0 \le y \le x \le 1\}$, in entrambi gli ordini in ogni caso.
:::

::: exercise exr:fub-dirac-product {level=1}
Sia $a \in X$ e $b \in Y$. Dimostra che $\delta_a \otimes \delta_b = \delta_{(a, b)}$. Per $\nu$ σ-finita e una funzione misurabile $f \ge 0$, dimostra che $\int f \, d(\delta_a \otimes \nu) = \int f(a, y) \, d\nu(y)$.
:::

::: exercise exr:fub-rectangle-algebra {level=2}
Dimostra che le unioni finite e disgiunte di rettangoli misurabili formano un'algebra di sottoinsiemi di $X \times Y$.
:::

::: exercise exr:fub-bad-cube {level=2}
Sia $f(x, y) = \dfrac{x - y}{(x + y)^3}$ su $(0, 1]^2$. Dimostra che i due integrali iterati valgono $\frac12$ e $-\frac12$. Quale condizione del teorema di Fubini non è soddisfatta?
:::

::: exercise exr:fub-power-log {level=2}
Per $0 \le a < b$, dimostra che $\displaystyle\int_0^1 \frac{x^b - x^a}{\ln x} \, dx = \ln \frac{1 + b}{1 + a}$. Scrivi la funzione integranda come integrale di $x^y$ rispetto a $y \in [a, b]$.
:::

::: exercise exr:fub-sinc {level=2}
Sia $R > 0$. Applica il teorema di Fubini a $e^{-xy} \sin x$ su $(0, R) \times (0, \infty)$ per dimostrare che
$$ \int_0^R \frac{\sin x}{x} \, dx = \frac{\pi}{2} - \int_0^\infty e^{-Ry} \, \frac{y \sin R + \cos R}{1 + y^2} \, dy . $$
Deduci che $\int_0^R \frac{\sin x}{x} \, dx \to \frac{\pi}{2}$ per $R \to \infty$. Questa è una seconda dimostrazione dell'@exr:mct-sinc-limit.
:::

::: exercise exr:fub-layer-exp {level=2}
Verifica la formula a strati @eq:fub-layer-cake per $f(x) = e^{-x}$ su $[0, \infty)$.
:::

::: exercise exr:fub-layer-powers {level=2}
Sia $\mu$ σ-finita, $f$ misurabile e $0 < p < \infty$. Dimostra che $\int |f|^p \, d\mu = \int_0^\infty p t^{p - 1} \lambda_f(t) \, dt$.
:::

::: exercise exr:fub-uniform-pair {level=2}
Siano $X$ e $Y$ indipendenti e uniformi su $[0, 1]$. Calcola $\mathbb{E}[|X - Y|]$ con il @thm:fub-tonelli, e trova la densità di $X + Y$ con la @def:fub-convolution.
:::

::: exercise exr:fub-graph-null {level=2}
Sia $f : \mathbb{R} \to \mathbb{R}$ misurabile secondo Borel. Dimostra che il suo grafico $\{(x, f(x)) : x \in \mathbb{R}\}$ è un insieme di Borel di misura $m_2$ pari a $0$.
:::

::: exercise exr:fub-complete-proof {level=3}
Dimostra il @thm:fub-complete in due passi.

1. Sia $E$ un insieme di misura $\lambda$ nulla. Dimostra che $E_x$ è $\nu$-misurabile con $\nu(E_x) = 0$ per quasi ogni $x$.
2. Sia $f$ una funzione $\lambda$-misurabile. Usa una funzione $g$ che sia $\mathcal{A} \otimes \mathcal{B}$-misurabile con $f = g$ tranne su un insieme di misura $\lambda$ nulla, e completa la dimostrazione.
:::

::: exercise exr:fub-lebesgue-completion {level=3}
Dimostra che la misura di Lebesgue $m_2$ sugli insiemi di Lebesgue di $\mathbb{R}^2$ è il completamento di $m \otimes m$ su $\mathcal{L} \otimes \mathcal{L}$.
:::

::: exercise exr:fub-parts {level=3}
Siano $F$ e $G$ crescenti e continue a destra, con le misure $\mu_F$ e $\mu_G$ (@def:omeas-stieltjes), e sia $a < b$. Indica con $F(y-)$ il limite a sinistra. Dimostra che
$$ \int_{(a, b]} G \, d\mu_F + \int_{(a, b]} F(y-) \, d\mu_G(y) = F(b) G(b) - F(a) G(a) . $$
Misura il quadrato $(a, b]^2$ rispetto a $\mu_F \otimes \mu_G$ in due parti, separate dalla diagonale. Verifica la formula per $F = G = \mathbf{1}_{[0, \infty)}$, $a = -1$ e $b = 1$.
:::

::: exercise exr:fub-normal {level=3}
Fissa una base $b \ge 2$. Dimostra che le cifre in base $b$ di $x \in [0, 1)$ sono indipendenti e uniformi su $\{0, \dots, b - 1\}$ rispetto a $m$. Poi dimostra che per quasi ogni $x$, ogni blocco $w$ di $j$ cifre compare tra le prime $n$ posizioni con frequenza tendente a $b^{-j}$. Dividi le posizioni in $j$ classi secondo il resto modulo $j$, in modo che i blocchi all'interno di una classe non si sovrappongano.
:::

::: exercise exr:fub-fubini-1907 {level=4 source=fubini1907}
La nota di Fubini [@fubini1907] dimostra che un integrale doppio di Lebesgue è uguale agli integrali iterati. Sia $f$ integrabile secondo Lebesgue su $Q = [0, 1]^2$.

1. Usa il @thm:fub-complete per dimostrare che $\int_Q f \, dm_2 = \int_0^1 \big( \int_0^1 f(x, y) \, dy \big) dx$, dove l'integrale interno esiste per quasi ogni $x$.
2. Sia $V \subseteq [0, 1]$ un insieme di Vitali, e $f = \mathbf{1}_{\{1/2\} \times V}$. Dimostra che $f$ è integrabile secondo Lebesgue su $Q$, ma $f_{1/2}$ non è misurabile secondo Lebesgue. Quindi «quasi ogni $x$» non può essere sostituito con «ogni $x$».
:::

::: exercise exr:fub-tonelli-1909 {level=4 source=tonelli1909}
L'articolo di Tonelli [@tonelli1909] ha dimostrato che per una funzione $f \ge 0$ non è necessaria alcuna condizione di integrabilità. Usa questo risultato per dimostrare: se $\mu$ e $\nu$ sono σ-finite, $f$ è misurabile su $X \times Y$ e $\int_X \big(\int_Y |f(x, y)| \, d\nu\big) d\mu < \infty$, allora $f$ è integrabile e vale l'@eq:fub-fubini. Applicalo a $f(x, y) = \frac{e^{-y} \sin(xy)}{1 + x^2}$ su $(0, \infty)^2$ e calcola $\int f$.
:::

::: exercise exr:fub-compute {level=2 compute=true}
Con il pacchetto dell'@alg:fub-digits, genera $10\,000$ campioni di $U_0, \dots, U_3$ con $b = 30$ cifre ciascuno, e poni $X_i = -\ln(1 - U_i)$.

1. Trova la media di ciascun $X_i$ e la media di $X_0 X_1$. Quali valori ti aspetti?
2. Disegna le medie parziali di $X_0$, come nella @fig:fub-strong-law.
:::

::: exercise exr:fub-lean {level=2 lean=true}
In Lean con Mathlib, siano `μ` e `ν` misure s-finite e `f : α → β → ℝ≥0∞` con `Measurable (Function.uncurry f)`. Dimostra `∫⁻ x, ∫⁻ y, f x y ∂ν ∂μ = ∫⁻ y, ∫⁻ x, f x y ∂μ ∂ν` con `MeasureTheory.lintegral_lintegral_swap`.
:::
