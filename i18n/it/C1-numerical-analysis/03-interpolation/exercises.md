---
title: Esercizi
source: content/C1-numerical-analysis/03-interpolation/exercises.md
source_hash: "84ea5f31"
translator: agent
reviewed_by: ""
---

::: exercise exr:itp-three-forms {level=1}
Prendi i nodi $0, 1, 2, 3$ e i valori $1, 0, 3, 4$.

1. Risolvi il sistema di Vandermonde per i coefficienti di $p$ nella base monomiale.
2. Scrivi $p$ nella forma di Lagrange (@eq:itp-lagrange-form) e nella forma di Newton (@eq:itp-newton).
3. Valuta tutte e tre le forme in $x = 1.5$ e verifica che coincidano.
:::

::: exercise exr:itp-weights-three {level=1}
1. Calcola i pesi baricentrici dei nodi $-1, 0, 2$.
2. Usa la seconda forma dell'@eq:itp-bary per trovare $p(1)$ per i valori $3, 1, 3$.
3. Trova $p$ nella base monomiale e verifica il tuo risultato.
:::

::: exercise exr:itp-table-power {level=1}
1. Costruisci la tabella delle differenze divise di $f(x) = 2^{x}$ nei punti $0, 1, 2, 3$.
2. Usa la forma di Newton per stimare $2^{1.5}$ e confronta con $\sqrt{8}$.
3. Dimostra che per questa $f$ e i nodi $0, 1, \dots, k$ la differenza divisa è $1/k!$.
:::

::: exercise exr:itp-lebesgue-small {level=1}
1. Dimostra che $\Lambda_1 = 1$ per due punti qualsiasi $a < b$ su $[a, b]$.
2. Calcola la funzione di Lebesgue per i punti $-1, 0, 1$ e dimostra che $\Lambda_2 = \frac{5}{4}$.
:::

::: exercise exr:itp-vandermonde-columns {level=2}
Dai una seconda dimostrazione della @prop:itp-vandermonde-det. Sottrai $x_0$ volte la colonna $j - 1$ dalla colonna $j$, per $j = n, n - 1, \dots, 1$ in questo ordine, ed espandi lungo la prima riga.
:::

::: exercise exr:itp-sin-five {level=2}
Interpola $\sin$ in cinque punti equispaziati di $[0, \frac{\pi}{2}]$.

1. Usa l'@eq:itp-error-bound e la @prop:itp-ell-equispaced per limitare l'errore su $[0, \frac{\pi}{2}]$.
2. L'errore massimo è $2.2 \cdot 10^{-4}$. Spiega perché il limite è maggiore di un fattore di circa 2.
:::

::: exercise exr:itp-powers {level=2}
Siano $x_0, \dots, x_n$ distinti.

1. Dimostra che $f[x_0, \dots, x_n] = 1$ per $f(x) = x^{n}$, e $f[x_0, \dots, x_n] = 0$ per $f(x) = x^{m}$ con $m < n$.
2. Dimostra che $f[x_0, \dots, x_n] = x_0 + x_1 + \dots + x_n$ per $f(x) = x^{n + 1}$. Usa il polinomio $x^{n + 1} - \ell(x)$.
:::

::: exercise exr:itp-cheb-first {level=2}
I punti di Chebyshev di prima specie sono $x_j = \cos \theta_j$, $\theta_j = (2j + 1)\pi/(2n + 2)$, $j = 0, \dots, n$, gli zeri di $T_{n + 1}$.

1. Dimostra che il loro polinomio nodale è $\ell = 2^{-n} T_{n + 1}$, quindi $\lvert \ell \rvert \le 2^{-n}$ su $[-1, 1]$.
2. Dimostra che i pesi baricentrici sono proporzionali a $(-1)^{j} \sin \theta_j$.
:::

::: exercise exr:itp-spline-three {level=2}
1. Trova la spline cubica naturale $s$ per i punti $(0, 0)$, $(1, 1)$, $(2, 0)$.
2. Calcola $\int_0^2 s''^2$ e confrontalo con lo stesso integrale per l'interpolante quadratico dei tre punti, come prevede il @thm:itp-holladay.
:::

::: exercise exr:itp-hermite-recip {level=2}
Sia $f(x) = 1/(1 + x)$.

1. Trova l'interpolante di Hermite cubico $p$ di $f$ in $0$ e $1$ con una tabella confluente.
2. Calcola $f(\frac{1}{2}) - p(\frac{1}{2})$ e confrontalo con l'@eq:itp-hermite-error.
3. Trova il $\xi$ del @thm:itp-hermite per $x = \frac{1}{2}$.
:::

::: exercise exr:itp-abs-rate {level=2 compute=true}
Usa il pacchetto Go `interp` per interpolare $f(x) = \lvert x \rvert$ sui punti di Chebyshev di grado $n$ con $n$ pari fino a $1000$, con `ChebyshevWeights` e `Barycentric`. Misura l'errore massimo su una griglia più fitta nei pressi di $0$.

1. Adatta $\lVert f - p_n \rVert_\infty \approx C n^{-\alpha}$ e trova $C$ e $\alpha$.
2. Dove in $[-1, 1]$ è massimo l'errore? Spiega perché in relazione alla regolarità di $f$.
:::

::: exercise exr:itp-holladay-clamped {level=3}
Sia $s$ la spline cubica vincolata con $s(x_i) = y_i$, $s'(a) = \alpha$ e $s'(b) = \beta$. Dimostra che $\int_a^b s''^2 \le \int_a^b g''^2$ per ogni $g \in C^2[a, b]$ con $g(x_i) = y_i$, $g'(a) = \alpha$, $g'(b) = \beta$, con uguaglianza solo per $g = s$.
:::

::: exercise exr:itp-lebesgue-lower {level=3}
Siano $x_j = jh$, $j = 0, \dots, n$, con $n \ge 1$. Dimostra che $\Lambda_n \ge 2^{n}/(8 n^2)$. Valuta la funzione di Lebesgue in $x = h/2$ e usa $\binom{2n}{n} \ge 4^{n}/(2n + 1)$.
:::

::: exercise exr:itp-derivative-node {level=3}
Sia $f \in C^{n + 1}[a, b]$, sia $p_n$ l'interpolante di $f$ nei nodi distinti $x_0, \dots, x_n$ di $[a, b]$, e sia $0 \le k \le n$. Dimostra che esiste un $\xi \in [a, b]$ tale che
$$ f'(x_k) - p_n'(x_k) = \frac{f^{(n + 1)}(\xi)}{(n + 1)!} \, \ell'(x_k) . $$
:::

::: exercise exr:itp-clamped-system {level=3}
1. Dimostra che il sistema della spline vincolata, con le righe agli estremi della @sec:itp-splines, è strettamente diagonalmente dominante, quindi la spline vincolata esiste ed è unica.
2. Dimostra che la spline vincolata di un cubico $f$ con $\alpha = f'(a)$ e $\beta = f'(b)$ è $f$.
:::

::: exercise exr:itp-runge-region {level=4 source=runge1901}
Segui l'articolo di Runge. Per nodi equispaziati su $[-1, 1]$ e $n \to \infty$, descrivi la curva nel piano complesso che delimita la regione di convergenza, e dimostra che per $1/(1 + 25 x^2)$ gli interpolanti convergono esattamente per $\lvert x \rvert < 0.7267$.
:::

::: exercise exr:itp-bary-stability {level=4 source=higham2004}
Dimostra il risultato di Higham secondo cui la prima forma baricentrica è stabile all'indietro, con una perturbazione relativa di ciascun $f_j$ di ordine $O(nu)$, e deriva il limite in avanti per la seconda forma in termini di $\Lambda_n$.
:::

## Approfondimenti

- La matrice di Vandermonde e la formula baricentrica descrivono lo stesso polinomio. Perché una perde tutte le cifre con 20 nodi equispaziati mentre l'altra no?
- L'interpolazione sui punti di Chebyshev converge per ogni funzione appena più regolare di una continua. Perché allora si continua ad adattare spline a dati misurati?
- La funzione di Runge è analitica su tutta la retta reale. Quale proprietà, non visibile sulla retta reale, determina la convergenza sui punti equispaziati?
- Piccolo progetto: scrivi un programma Go che legge una tabella di valori misurati su una griglia equispaziata, adatta una spline naturale e una not-a-knot, e traccia la differenza tra loro vicino agli estremi.
