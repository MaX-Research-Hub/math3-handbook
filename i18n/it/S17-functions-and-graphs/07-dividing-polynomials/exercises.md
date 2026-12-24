---
title: Esercizi
source: content/S17-functions-and-graphs/07-dividing-polynomials/exercises.md
source_hash: "ac6ce92a"
translator: agent
reviewed_by: ""
---

::: exercise exr:pdiv-long-basic {level=1}
Esegui la divisione tra polinomi. Indica il quoziente e il resto.

(a) $x^2 + 8x + 15$ per $x + 3$ (b) $x^3 - 3x^2 + 5x - 2$ per $x - 1$ (c) $2x^3 + x^2 - 5$ per $x - 2$ (d) $x^3 + 27$ per $x + 3$
:::

::: exercise exr:pdiv-synthetic-basic {level=1}
Esegui la divisione con la regola di Ruffini. Indica il quoziente e il resto.

(a) $x^3 - 4x^2 + x + 6$ per $x - 2$ (b) $2x^4 - x^2 + 3$ per $x + 1$ (c) $x^5 - 1$ per $x - 1$
:::

::: exercise exr:pdiv-check {level=1}
Dimostra con una moltiplicazione che $3x^3 - 2x^2 + x - 5 = (x - 1)\left(3x^2 + x + 2\right) - 3$. Qual è il quoziente e qual è il resto della divisione di $3x^3 - 2x^2 + x - 5$ per $x - 1$? Perché?
:::

::: exercise exr:pdiv-which-remainder {level=1}
Quali di questi polinomi possono essere il resto di una divisione per $x^2 - 4$? Spiega.

(a) $7$ (b) $3x - 1$ (c) $x^2$ (d) $0$ (e) $x^3 - x$
:::

::: exercise exr:pdiv-proper-form {level=1}
Scrivi come un polinomio più una frazione algebrica propria.

(a) $\dfrac{x^2 + 3x + 5}{x + 1}$ (b) $\dfrac{2x^2 - x}{x - 3}$ (c) $\dfrac{x^3 + 2}{x^2 + 1}$
:::

::: exercise exr:pdiv-degrees {level=1}
Un polinomio $p$ di grado 9 con coefficiente direttore 6 viene diviso per un polinomio $d$ di grado 4 con coefficiente direttore 3.

(a) Indica il grado e il coefficiente direttore del quoziente.

(b) Quali gradi può avere il resto?

(c) Qual è il quoziente e qual è il resto se invece $d$ ha grado 10?
:::

::: exercise exr:pdiv-quadratic-divisor {level=2}
Esegui la divisione tra polinomi. Verifica ogni risultato con una moltiplicazione.

(a) $x^4 + 2x^3 - x + 1$ per $x^2 + x - 1$ (b) $2x^3 + x^2 + 3$ per $x^2 + x + 1$
:::

::: exercise exr:pdiv-linear-divisor {level=2}
Esegui la divisione con la regola di Ruffini e la @prop:pdiv-linear-divisor.

(a) $4x^3 - 2x^2 + 6x - 1$ per $2x - 1$ (b) $2x^2 - 3x + 4$ per $2x + 1$
:::

::: exercise exr:pdiv-two-ways {level=2}
Dividi $x^3 + 3x^2 + 3x + 5$ per $x + 1$ in tre modi: con la divisione tra polinomi, con la regola di Ruffini e con lo sviluppo di $(x + 1)^3$. Quale metodo è il più rapido in questo caso?
:::

::: exercise exr:pdiv-find-k {level=2}
(a) Trova il numero $k$ tale che $x^3 + kx^2 - 4x + 12$ sia divisibile per $x - 2$. Usa la regola di Ruffini con la lettera $k$.

(b) Per questo $k$, scrivi il polinomio come prodotto di tre fattori di grado 1.
:::

::: exercise exr:pdiv-integer-values {level=2}
Trova tutti gli interi $n$ tali che $\dfrac{n^2 + 2n + 5}{n + 1}$ sia un numero intero.
:::

::: exercise exr:pdiv-gcd-compute {level=2}
Trova il massimo comun divisore con l'algoritmo di Euclide.

(a) $x^3 - 1$ e $x^2 - 1$ (b) $x^4 - 1$ e $x^3 + 2x^2 + 2x + 1$
:::

::: exercise exr:pdiv-common-root {level=2}
Trova il massimo comun divisore di $x^3 - 3x + 2$ e $x^3 - x^2 - x + 1$, e le loro radici comuni.
:::

::: exercise exr:pdiv-close-line {level=2}
(a) Per quali $x > 1$ la differenza tra $\dfrac{x^2 + 1}{x - 1}$ e $x + 1$ è minore di $0.01$?

(b) Per quali valori di $x > -1$ l'espressione $\dfrac{2x + 3}{x + 1}$ dista da 2 meno di $0.001$?
:::

::: exercise exr:pdiv-same-remainder {level=3}
Sia $d \ne 0$. Dimostra che $p$ e $s$ hanno lo stesso resto nella divisione per $d$ esattamente quando $p - s$ è divisibile per $d$.
:::

::: exercise exr:pdiv-high-power {level=3}
Trova il resto della divisione di $x^{100}$ per $x^2 - 1$, e il resto della divisione di $x^{101}$ per $x^2 - 1$. Suggerimento: $y^{50} - 1$ è divisibile per $y - 1$.
:::

::: exercise exr:pdiv-find-ab {level=3}
Trova i numeri $a$ e $b$ tali che $x^4 + ax^2 + b$ sia divisibile per $x^2 + x + 1$.
:::

::: exercise exr:pdiv-combination {level=3}
(a) Trova i polinomi $u$ e $v$ tali che $u(x)\left(x^2 + 1\right) + v(x)\,(x + 1) = 1$. Usa la divisione di $x^2 + 1$ per $x + 1$.

(b) Spiega con il punto (a) perché $x^2 + 1$ e $x + 1$ non hanno radici comuni.
:::

::: exercise exr:pdiv-proper-bound {level=3}
(a) Dimostra che $\left|\dfrac{x}{x^2 + 1}\right| \le \dfrac{1}{2}$ per ogni numero $x$. Suggerimento: $(|x| - 1)^2 \ge 0$.

(b) Dimostra che $\left|\dfrac{x}{x^2 + 1}\right| < 0.01$ per $|x| > 100$.
:::

::: exercise exr:pdiv-cube-trick {level=4 source=rusczyk2008}
Trova il resto della divisione di $x^{100} + x^{50} + x^{10} + 1$ per $x^2 + x + 1$. Suggerimento: prima dimostra che $x^3 - 1$ è divisibile per $x^2 + x + 1$, e poi dimostra che $x^{3k} - 1$ è divisibile per $x^2 + x + 1$ per ogni numero intero $k \ge 1$.
:::

## Parliamone

1. Un tuo amico dice: «La divisione tra polinomi è la divisione tra numeri senza riporti». Trova un esempio che gli dia ragione.
2. Perché il resto di una divisione per $x - a$ è sempre un numero? Spiega con i gradi, e poi con la regola di Ruffini.
3. Confronta il teorema della divisione per i numeri interi e per i polinomi. In ogni caso, che cosa rende il resto «piccolo»?
4. Progetto: Realizza un foglio di calcolo che esegua la divisione con la regola di Ruffini per $x - a$. Dividi $x^5 - 1$, $x^6 - 1$ e $x^{10} - 1$ per $x - 1$. Quale regolarità noti nei quozienti?
