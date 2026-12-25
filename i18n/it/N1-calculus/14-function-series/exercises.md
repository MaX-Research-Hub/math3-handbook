---
title: Esercizi
source: content/N1-calculus/14-function-series/exercises.md
source_hash: "741eea9a"
translator: agent
reviewed_by: ""
---

::: exercise exr:fs-decide {level=1}
Trova il limite puntuale sull'insieme dato e stabilisci se la convergenza è uniforme.

1. $f_n(x) = x^2/n$ su $[0, 2]$.
2. $f_n(x) = \dfrac{1}{1 + nx}$ su $[0, 1]$, e su $[1, 2]$.
3. $f_n(x) = x^n - x^{n+1}$ su $[0, 1]$.
4. $f_n(x) = x/n$ su $\mathbb{R}$.
:::

::: exercise exr:fs-norms {level=1}
Calcola la norma uniforme.

1. $\lVert x - x^3 \rVert_{[0, 1]}$.
2. $\lVert 1/(1 + x^2) \rVert_{\mathbb{R}}$.
3. $\lVert x^2 - x \rVert_{[-1, 1]}$.
:::

::: exercise exr:fs-two-limits {level=1}
1. Sia $a_{m,n} = \dfrac{m}{m + n}$. Calcola $\lim_{m \to \infty} \lim_{n \to \infty} a_{m,n}$ e $\lim_{n \to \infty} \lim_{m \to \infty} a_{m,n}$.
2. Sia $f_n(x) = \dfrac{nx}{1 + nx}$ su $(0, \infty)$. Calcola $\lim_{n \to \infty} \lim_{x \to 0^+} f_n(x)$ e $\lim_{x \to 0^+} \lim_{n \to \infty} f_n(x)$. Che cosa dice il risultato sulla convergenza uniforme su $(0, 1]$?
:::

::: exercise exr:fs-tent-heights {level=1}
Per $c_n > 0$ sia $G_n$ la tenda su $[0, 1/n]$ con vertice $c_n$ in $1/(2n)$, e $G_n = 0$ su $[1/n, 1]$.

1. Dimostra che $G_n \to 0$ puntualmente su $[0, 1]$ per ogni scelta di $(c_n)$, e calcola $\int_0^1 G_n$ e $\lVert G_n \rVert_{[0, 1]}$.
2. Per quali $c_n$ si ha $\int_0^1 G_n \to 0$? Per quali $c_n$ la convergenza è uniforme? Usa $c_n = \sqrt n$ per mostrare che gli integrali possono tendere a 0 senza convergenza uniforme.
:::

::: exercise exr:fs-m-test-apply {level=1}
Usa il criterio M per dimostrare la convergenza uniforme sull'insieme dato e dai una stima dell'errore della somma parziale $s_n$.

1. $\sum_{k \ge 1} x^k/k^3$ su $[-1, 1]$. Dimostra che $\dfrac{1}{k^3} < \dfrac12\left( \dfrac{1}{(k-1)k} - \dfrac{1}{k(k+1)} \right)$ per $k \ge 2$, e deduci la stima $1/(2n^2)$.
2. $\sum_{k \ge 1} (x/2)^k$ su $[-1, 1]$.
3. $\sum_{k \ge 1} \dfrac{x^k}{k\,3^k}$ su $[-2, 2]$.
:::

::: exercise exr:fs-sum-product {level=2}
Siano $f_n \to f$ e $g_n \to g$ uniformemente su $D$.

1. Dimostra che $f_n + g_n \to f + g$ uniformemente su $D$.
2. Sia $f_n(x) = g_n(x) = x + 1/n$ su $\mathbb{R}$. Dimostra che $f_n g_n$ non converge uniformemente a $x^2$.
3. Dimostra che $f_n g_n \to fg$ uniformemente quando $f$ e $g$ sono limitate su $D$.
:::

::: exercise exr:fs-dini-apply {level=2}
Sia $f_n(x) = \dfrac{nx}{1 + nx}$.

1. Dimostra che $f_n(x) \le f_{n+1}(x)$ per $x \ge 0$, e usa la @prop:fs-dini per dimostrare che $f_n \to 1$ uniformemente su $[1, 2]$.
2. Calcola direttamente $\lVert f_n - 1 \rVert_{[1, 2]}$.
3. Su $[0, 1]$ la successione è ancora crescente. Quale ipotesi della @prop:fs-dini non è soddisfatta lì?
:::

::: exercise exr:fs-sqrt-bound {level=2}
Siano $p_n$ i polinomi dell'@eq:fs-sqrt-iteration.

1. Calcola $p_3$ e verifica che $p_3(1) = \tfrac{127}{128}$.
2. Dimostra che $0 \le \sqrt x - p_n(x) \le \sqrt x \left(1 - \tfrac{\sqrt x}{2}\right)^n$ per $x \in [0, 1]$.
3. Dimostra che $y(1 - y/2)^n \le 2/(n + 1)$ per $y \in [0, 1]$, e deduci $\lVert \sqrt x - p_n \rVert_{[0, 1]} \le 2/(n + 1)$. Questo dimostra la convergenza uniforme senza il teorema di Dini.
4. Deduci che $\lVert |t| - p_n(t^2) \rVert_{[-1, 1]} \le 2/(n + 1)$.
:::

::: exercise exr:fs-integral-limit {level=2}
Sia $f_n(x) = nx(1 - x^2)^n$ su $[0, 1]$.

1. Dimostra che $f_n \to 0$ puntualmente su $[0, 1]$.
2. Calcola $\int_0^1 f_n$ usando la primitiva $-\dfrac{n(1 - x^2)^{n+1}}{2(n+1)}$ e il @thm:ftc-second, e trova il suo limite.
3. Spiega perché ciò non contraddice il @thm:uniform-limit-integral. Usa la disuguaglianza di Bernoulli per mostrare che $f_n(1/n) \ge 1 - 1/n$, e confermalo così.
:::

::: exercise exr:fs-termwise {level=2}
Parti da $\sum_{k \ge 1} k x^{k-1} = 1/(1 - x)^2$ per $|x| < 1$, dall'@ex:fs-m-test.

1. Dimostra che $\sum_{k \ge 1} k^2 x^{k-1} = \dfrac{1 + x}{(1 - x)^3}$ per $|x| < 1$, usando il @cor:fs-termwise su $[-r, r]$.
2. Deduci $\sum_{k \ge 1} k/2^k = 2$ e $\sum_{k \ge 1} k^2/2^k = 6$.
:::

::: exercise exr:fs-takagi-values {level=2}
Sia $T$ la funzione di Takagi della @def:fs-takagi.

1. Dimostra che $T(1 - x) = T(x)$ per ogni $x$.
2. Dimostra che $T(x/2) = x/2 + T(x)/2$ per $x \in [0, 1]$.
3. Calcola $T(\tfrac16)$, $T(\tfrac38)$ e $T(\tfrac23)$.
:::

::: exercise exr:fs-one-sided-chords {level=2}
Sia $f(x) = x^2 \sin(1/x)$ per $x \ne 0$ e $f(0) = 0$, con il $\sin$ del Capitolo 16. Siano $u_n = 1/(2\pi n + \pi/2)$ e $v_n = 1/(2\pi n - \pi/2)$.

1. Dimostra che $f'(0) = 0$.
2. Dimostra che $f(u_n) = u_n^2$ e $f(v_n) = -v_n^2$.
3. Dimostra che $\dfrac{f(v_n) - f(u_n)}{v_n - u_n} \to -\dfrac{2}{\pi}$. Perché ciò non contraddice il @lem:fs-straddle?
:::

::: exercise exr:fs-bernstein-errors {level=2 compute=true}
Usa il pacchetto `examples/N1/bernstein`, oppure il tuo programma dell'@alg:bernstein.

1. Per $f(x) = |x - \tfrac12|$ calcola $\lVert f - B_n f \rVert_{[0, 1]}$ su una griglia per $n = 10, 40, 160, 640$. Confronta con $1/\sqrt{2\pi n}$ e verifica che quadruplicando il grado si dimezza l'errore.
2. Per $f(x) = x^2$ confronta l'errore calcolato con $1/(4n)$ dell'@ex:fs-bernstein-small.
3. Quale valore di $n$ richiede la stima dell'@eq:fs-bernstein-bound per ottenere $\lVert f - B_n f \rVert < 0.01$ con $f(x) = |x - \tfrac12|$? Usa $M = \tfrac12$, $\varepsilon = 0.01$ e $\delta = 0.005$. Confronta con il valore di $n$ che il calcolo mostra essere sufficiente.
:::

::: exercise exr:fs-integrable-limit {level=3}
Siano $f_n$ Riemann integrabili su $[a, b]$ (@def:riemann-integral), e sia $f_n \to f$ uniformemente su $[a, b]$. Dimostra che $f$ è Riemann integrabile e che $\int_a^b f_n \to \int_a^b f$. Usa il criterio del @thm:riemann-criterion, con le somme superiori e inferiori.
:::

::: exercise exr:fs-derivative-mvt {level=3}
Dimostra il @thm:uniform-limit-derivative senza la continuità di $f_n'$: sia ogni $f_n$ derivabile su $[a, b]$, sia $f_n' \to g$ uniformemente, e sia $(f_n(c))$ convergente per qualche $c \in [a, b]$.

1. Applica il @thm:mean-value a $f_n - f_m$ per dimostrare che $(f_n)$ converge uniformemente a una funzione $f$.
2. Fissa $x$ e mostra che i rapporti incrementali $\dfrac{f_n(y) - f_n(x)}{y - x}$ convergono uniformemente in $y \ne x$ per $n \to \infty$. Deduci $f'(x) = g(x)$.
:::

::: exercise exr:fs-takagi-modulus {level=3}
Sia $T$ la funzione di Takagi, e sia $|x - y| \le 2^{-m}$ con $m \ge 1$. Dimostra che
$$ |T(x) - T(y)| \le m|x - y| + 2^{-m} \le (m + 1)\,2^{-m} . $$
Deduci un $\delta$ per ogni $\varepsilon$ nella @def:uniformly-continuous. Mostra che nessuna stima del tipo $|T(x) - T(y)| \le K|x - y|$ vale per tutti $x, y$.
:::

::: exercise exr:fs-bernstein-lipschitz {level=3}
Sia $|f(x) - f(y)| \le K|x - y|$ per $x, y \in [0, 1]$. Dimostra che $\lVert f - B_n f \rVert_{[0, 1]} \le \dfrac{K}{2\sqrt n}$. Confronta questo risultato con gli errori di $|x - \tfrac12|$ nella @sec:fs-approximation.
:::

::: exercise exr:fs-polynomials-on-r {level=3}
Siano $p_n$ polinomi che convergono uniformemente su $\mathbb{R}$ a una funzione $f$. Dimostra che $f$ è un polinomio. Deduci che il teorema di approssimazione di Weierstrass non vale su $\mathbb{R}$ per $f(x) = |x|$.
:::

::: exercise exr:fs-weierstrass-nowhere {level=4 source=duboisreymond1875}
Sia $0 < a < 1$, sia $b$ un intero dispari, e sia $ab > 1 + \tfrac{3\pi}{2}$. Dimostra che $W(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$ è continua su $\mathbb{R}$ e non ha derivata in nessun punto. Questo è l'esempio originale di Weierstrass del 1872. Hardy dimostrò lo stesso risultato per $ab \ge 1$ [@hardy1916].
:::

## Parliamone

- Le definizioni di convergenza puntuale e uniforme usano le stesse parole in ordine diverso. Scrivi entrambe con i quantificatori e discuti con un compagno quale scelta dipende da quale variabile. Confronta con la continuità e la continuità uniforme del Capitolo 6.
- Nel 1821 Cauchy affermò che una serie convergente di funzioni continue ha somma continua. Individua il passo della sua argomentazione che richiede la convergenza uniforme e discuti come un lettore attento del 1821 avrebbe potuto individuare la lacuna.
- Spiega a un amico, con la @fig:fs-uniform-band, perché una successione di funzioni continue che resta in ogni fascia attorno al proprio limite non può convergere a una funzione con un salto.
- Un piccolo progetto: scrivi un programma che disegni le somme parziali della funzione di Takagi e calcoli le pendenze $D_n$ del @thm:fs-takagi-nowhere in un punto $x$ a tua scelta. Prova con $x = \tfrac13$, $x = \tfrac15$ e un $x$ casuale, stampa $D_1, \dots, D_{20}$ e descrivi ciò che osservi.
