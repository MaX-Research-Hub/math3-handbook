---
title: Esercizi
source: content/C1-numerical-analysis/02-nonlinear-equations/exercises.md
source_hash: "645ba328"
translator: agent
reviewed_by: ""
---

::: exercise exr:nle-by-hand {level=1}
Sia $f(x) = x^3 - x - 1$, con radice $p = 1.3247180$. Esegui tre passi di ciascun metodo e indica gli errori.

1. Bisezione su $[1, 2]$.
2. Regula falsi su $[1, 2]$ e metodo delle secanti da $x_0 = 1$, $x_1 = 2$. Perché concordano all'inizio?
3. Metodo di Newton da $x_0 = 1.5$.
:::

::: exercise exr:nle-half-plus {level=1}
Determina l'ordine e la costante asintotica dell'errore dell'iterazione $x_{n + 1} = x_n/2 + 1/x_n$ nel suo punto fisso positivo. Quale metodo è?
:::

::: exercise exr:nle-reciprocal {level=1}
1. Ricava il passo $x_{n + 1} = x_n (2 - a x_n)$ del metodo di Newton per $1/x - a$, con $a > 0$.
2. Per quali $x_0$ converge? Usa $r_{n + 1} = r_n^2$ con $r_n = 1 - a x_n$.
3. Calcola $1/3$ da $x_0 = 0.3$ in tre passi.
:::

::: exercise exr:nle-stopping {level=1}
Sia $f(x) = (x - 1)^{10}$. Spiega cosa non funziona con ciascun criterio di arresto della @sec:nle-brackets: il test sul residuo con $\tau = 10^{-12}$, il test sul passo per il metodo di Newton e il test sull'intervallo di ricerca.
:::

::: exercise exr:nle-falsi-sqrt2 {level=2}
1. Esegui a mano la regula falsi per $x^2 - 2$ su $[1, 2]$ e mostra che i primi tre punti sono $4/3$, $7/5$ e $24/17$.
2. Mostra che il tasso dell'@eq:nle-falsi-rate è $3 - 2\sqrt{2} \approx 0.1716$ e confronta con i quozienti dei tuoi errori.
:::

::: exercise exr:nle-aitken-secant {level=2}
1. Mostra che $\hat{x}_n$ dell'@eq:nle-aitken è il passo della secante per $f(x) = g(x) - x$ da $x_n$ e $x_{n + 1}$, dove $x_{n + 1} = g(x_n)$ e $x_{n + 2} = g(x_{n + 1})$.
2. Calcola $\hat{x}_n$ per $x_n = 1/(n + 1)$ e mostra che $\hat{x}_n/x_n \to 1/2$. Perché la @prop:nle-aitken non si applica?
:::

::: exercise exr:nle-triple {level=2}
1. Mostra che il metodo di Newton per $f(x) = (x - 1)^3$ dà esattamente $x_{n + 1} - 1 = \frac{2}{3} (x_n - 1)$ e che il passo $x - 3 f/f'$ trova la radice in un solo passo.
2. Un programma vede i quozienti $e_{n + 1}/e_n$ tendere a $0.75$. Quale molteplicità ne deduce?
:::

::: exercise exr:nle-cos-forms {level=2}
Tre forme a punto fisso di $x = \cos x$ sono $g_1(x) = \cos x$, $g_2(x) = \arccos x$ e $g_3(x) = (x + \cos x)/2$. Calcola $\lvert g_i'(p) \rvert$ per ciascuna. Quali iterazioni convergono vicino a $p$ e quale è la più veloce?
:::

::: exercise exr:nle-system-circle {level=2}
Risolvi $x^2 + y^2 = 2$, $x = y$ con il metodo di Newton per sistemi da $(2, 0)$. Esegui tre passi e verifica che gli errori si comportino come previsto dal @thm:nle-newton-system.
:::

::: exercise exr:nle-cost-digits {level=2}
Un punto di partenza ha una cifra esatta e vogliamo 16. Conta i passi e il costo del metodo di Newton e della secante quando $f'$ costa $\theta = 0.25$ e quando costa $\theta = 1$ volta tanto quanto $f$. Confronta con l'@eq:nle-cost.
:::

::: exercise exr:nle-secant-full {level=3}
Nelle ipotesi del @thm:nle-secant-order con $f''(p) \ne 0$ e $e_n \ne 0$, mostra che
$$ \frac{\lvert e_{n + 1} \rvert}{\lvert e_n \rvert^\phi} \to \lvert C \rvert^{1/\phi} , \qquad C = \frac{f''(p)}{2 f'(p)} . $$
:::

::: exercise exr:nle-halley {level=3}
Il metodo di Halley è $x_{n + 1} = x_n - \dfrac{2 f(x_n) f'(x_n)}{2 f'(x_n)^2 - f(x_n) f''(x_n)}$. Mostra che ha ordine 3 in una radice semplice quando $f$ è di classe $C^3$.
:::

::: exercise exr:nle-convex-everywhere {level=3}
Sia $f$ due volte derivabile su $\mathbb{R}$ con $f' > 0$, $f'' \ge 0$ e radice $p$. Mostra che il metodo di Newton converge a $p$ da ogni $x_0 \in \mathbb{R}$. Fai un esempio in cui $x_1$ è molto più lontano da $p$ rispetto a $x_0$.
:::

::: exercise exr:nle-double-condition {level=3}
Sia $p(r) = p'(r) = 0 \ne p''(r)$.

1. Mostra che $p(x) - \varepsilon$ ha due radici $r \pm \sqrt{2 \varepsilon / p''(r)} + O(\varepsilon)$ per $\varepsilon$ piccolo con $\varepsilon / p''(r) > 0$.
2. Concludi che una radice doppia di un polinomio i cui coefficienti hanno errori relativi di ordine $u$ è determinata solo a meno di circa $\sqrt{u}$, e confronta con la @fig:nle-multiple-root.
:::

::: exercise exr:nle-brent-guarantee {level=4 source=brent1973}
Dimostra che il metodo di Brent converge per ogni $f$ continua con un cambio di segno su $[a, b]$. Dimostra inoltre che richiede al massimo circa $N^2$ valutazioni di $f$, dove $N$ è il numero per la bisezione con la stessa tolleranza.
:::

::: exercise exr:nle-illinois-order {level=4 source=dowell1971}
Mostra che il metodo dell'Illinois ha ordine $3^{1/3} \approx 1.442$ in una radice semplice dove $f'' \ne 0$.
:::

::: exercise exr:nle-basins-four {level=2 compute=true}
Modifica il programma Go della @fig:nle-newton-basins per $z^4 = 1$. Colora ogni punto di partenza secondo la sua radice e conta i passi per raggiungerla entro $10^{-8}$. Mostra che i punti di partenza sulle diagonali $y = \pm x$ non convergono mai e spiega perché.
:::

## Approfondimenti

- Spiega a un amico perché un metodo veloce ha bisogno di uno lento come garanzia, usando il metodo di Brent come esempio.
- Il metodo di Newton raddoppia le cifre esatte a ogni passo, ma solo vicino alla radice. Rifletti su come troveresti un buon punto di partenza per un nuovo problema.
- È meglio un criterio di arresto sul residuo o sul passo? Discuti con gli esempi della @sec:nle-brackets e della @sec:nle-newton.
- Piccolo progetto: scrivi un programma Go che trova tutte le radici di un polinomio a radici reali con il metodo di Newton e la deflazione, in un ordine stabile, e confronta con gli autovalori della matrice compagna.
