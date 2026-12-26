---
title: Esercizi
source: content/N6-measure/01-riemann-not-enough/exercises.md
source_hash: "88f81ed6"
translator: agent
reviewed_by: ""
---

::: exercise exr:riem-step-sums {level=1}
Sia $\varphi$ la funzione su $[0, 5]$ che assume i valori $3$, $1$, $4$, $1$, $2$ sui pezzi $[0, 1)$, $[1, 2)$, $[2, 3)$, $[3, 4)$, $[4, 5]$.

1. Calcola $\int_0^5 \varphi$ come somma di Riemann e come somma di Lebesgue con i livelli $0, 1, 2, 3, 4, 5$.
2. Calcola la somma di Lebesgue inferiore e superiore per i livelli $0, 2.5, 5$, e verifica la @prop:riem-slicing-step.
:::

::: exercise exr:riem-square-slices {level=1}
Sia $f(x) = x^2$ su $[-1, 2]$. Trova l'insieme $\{f > t\}$ e la sua lunghezza per $t = -1$, $0$, $\frac14$, $1$ e $4$.
:::

::: exercise exr:riem-dirichlet-double-limit {level=1}
Sia $g_{m,n}(x) = (\cos(m! \, \pi x))^{2n}$.

1. Per $m$ fisso, trova $\lim_{n \to \infty} g_{m,n}(x)$.
2. Dimostra che $\lim_{m \to \infty} \lim_{n \to \infty} g_{m,n}(x) = D(x)$ per ogni $x \in [0, 1]$, dove $D$ è la funzione di Dirichlet.
:::

::: exercise exr:riem-monotone-limits {level=2}
Sia $S$ l'insieme di Cantor «grasso» (@prop:leb-fat-cantor), e sia $\psi_k(x) = \max(0, 1 - k \operatorname{dist}(x, S))$ su $[0, 1]$. Dimostra che $\psi_k$ è continua, che $\psi_k$ decresce a $\mathbf{1}_S$, e che $\mathbf{1}_S$ non è integrabile secondo Riemann.
:::

::: exercise exr:riem-countable-null {level=2}
Siano $x_1, x_2, \dots$ una qualsiasi successione di numeri reali e sia $\varepsilon > 0$. Dimostra che gli intervalli di lunghezza $\varepsilon 2^{-n-1}$ centrati in $x_n$ hanno lunghezza totale $\varepsilon / 2$, e concludi che un insieme numerabile ha misura nulla. Per $\varepsilon = \frac1{10}$, elenca i primi cinque intervalli secondo l'ordine $0, 1, \frac12, \frac13, \frac23$ dell'@alg:riem-rationals.
:::

::: exercise exr:riem-thomae-slices {level=2}
Sia $T$ la funzione di Thomae su $[0, 1]$: $T(p/q) = 1/q$ per una frazione ridotta ai minimi termini e $T(x) = 0$ per $x$ irrazionale. Dimostra che $\{T \ge t\}$ è finito per $t > 0$. Calcola la somma di Lebesgue inferiore e superiore per i livelli $k/m$, $k = 0, \dots, m + 1$, e mostra che tendono a $\int_0^1 T = 0$.
:::

::: exercise exr:riem-finite-unions {level=2}
Sia $\mathcal{E}$ la famiglia delle unioni finite di intervalli limitati. Per $E \in \mathcal{E}$ scritta come unione disgiunta di intervalli $I_1, \dots, I_n$, poni $|E| = \sum_j |I_j|$.

1. Dimostra che $|E|$ non dipende dalla scelta degli intervalli. (Suggerimento: $|E| = \int \mathbf{1}_E$.)
2. Dimostra che $|\cdot|$ è finitamente additiva e invariante per traslazioni su $\mathcal{E}$.
3. Dimostra che $\mathcal{E}$ non è chiusa per unioni numerabili.
:::

::: exercise exr:riem-compute {level=2 compute=true}
Usa il pacchetto `examples/N6/slices` dell'@alg:riem-lebesgue-sum, oppure il tuo programma. Per $f(x) = x^2$ su $[0, 1]$ e i livelli $k/m$, $k = 0, \dots, m + 1$:

1. Calcola la somma di Lebesgue inferiore e superiore per $m = 10$, $100$, $1000$, e le somme di Riemann a sinistra e al punto medio con $m$ pezzi.
2. Dimostra che la somma di Lebesgue inferiore esatta è $\frac1m \sum_{j=1}^{m-1} \left(1 - \sqrt{j/m}\right)$, e confronta il suo errore con quello della somma di Riemann a sinistra.
:::

::: exercise exr:riem-lean {level=2 lean=true}
In Lean con Mathlib, `volume` è la misura di Lebesgue su `ℝ`. Dimostra:

1. un insieme numerabile ha misura nulla;
2. `volume ((fun x => x + a) ⁻¹' s) = volume s` per ogni insieme `s` e reale `a`;
3. l'integrale su `Icc 0 1` dell'indicatrice dei razionali è `0`.
:::

::: exercise exr:riem-vitali-weaker {level=3}
Dimostra il @thm:riem-vitali con L1 sostituita dalla richiesta più debole $0 < m([0, 1)) < \infty$. Poi mostra che L2 e L3, con $m([0,1)) = 1$, impongono già $m(I) = |I|$ per gli intervalli a estremi razionali.
:::

::: exercise exr:riem-not-complete-direct {level=3}
Siano $S_k$ gli stadi dell'insieme di Cantor «grasso» $S$ e $\varphi_k = \mathbf{1}_{S_k}$.

1. Dimostra che $(\varphi_k)$ è una successione di Cauchy rispetto a $d_1$.
2. Sia $g$ integrabile secondo Riemann con $d_1(\varphi_k, g) \to 0$. Dimostra che $g(x) = 0$ in ogni punto $x$ dove $g$ è continua. (Per $x \in S$ usa un intervallo rimosso da $S$ vicino a $x$.)
3. Concludi con il @thm:leb-criterion e la @prop:leb-ae-zero-integral che una $g$ di questo tipo non esiste.
:::

::: exercise exr:riem-vitali-inner {level=3}
Sia $\mathcal{A}$ una famiglia di sottoinsiemi di $\mathbb{R}$ che contiene gli intervalli ed è chiusa per traslazioni, differenze e unioni numerabili disgiunte, e sia $m$ su $\mathcal{A}$ una funzione che soddisfa da L1 a L3. Sia $V$ un insieme di Vitali. Dimostra che $m(A) = 0$ per ogni $A \in \mathcal{A}$ con $A \subseteq V$, e che $V \notin \mathcal{A}$.
:::

::: exercise exr:riem-lebesgue-sums-converge {level=3}
Sia $f$ continua su $[a, b]$, e siano livelli $y_0 < \dots < y_m$ con $y_0 \le f < y_m$ tali che ogni $E_k$ sia un'unione finita di intervalli. Dimostra che la somma di Lebesgue inferiore e superiore stanno una sotto e una sopra $\int_a^b f$, e differiscono al più di $\max_k (y_k - y_{k-1}) (b - a)$. Trova una $f$ continua su $[0, 1]$ per cui $\{f = 0\}$ non è un'unione finita di intervalli.
:::

::: exercise exr:riem-vitali-note {level=4 source=vitali1905}
La nota di Vitali del 1905 dimostra il teorema per i punti di un segmento, con le traslazioni prese attorno al segmento come attorno a una circonferenza. Ricostruisci il suo ragionamento nella notazione della @fig:riem-vitali-circle, e indica quale regola della @sec:riem-length usa al posto di L1.
:::

::: exercise exr:riem-lebesgue-problem {level=4 source=lebesgue1902}
Lebesgue pose il problema della misura come segue: assegnare a ogni insieme limitato $E \subseteq \mathbb{R}$ un numero $m(E) \ge 0$ tale che insiemi congruenti abbiano misure uguali, che un'unione numerabile disgiunta abbia la somma delle misure, e che $m([0, 1]) = 1$. Dimostra che queste condizioni implicano L1 per gli intervalli limitati, prima per $[0, 1/n)$, poi per gli intervalli a estremi razionali, poi per tutti gli intervalli. Poi indica in che punto Lebesgue restringe gli insiemi per evitare il @thm:riem-vitali.
:::
