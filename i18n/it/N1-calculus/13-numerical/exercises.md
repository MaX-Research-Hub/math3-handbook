---
title: Esercizi
source: content/N1-calculus/13-numerical/exercises.md
source_hash: "b9b2164b"
translator: agent
reviewed_by: ""
---

::: exercise exr:num-float-facts {level=1}
1. Qual è la distanza tra i numeri in virgola mobile vicini nell'intervallo $[1024, 2048)$?
2. Quali tra $0.375$, $0.2$, $10^{20}$ e $2^{-1050}$ sono numeri in virgola mobile nel senso della @def:num-float?
:::

::: exercise exr:num-contraction-check {level=1}
Decidi se $g$ è una contrazione su $I$. In caso affermativo, trova una costante $L$ e il punto fisso.

1. $g(x) = x/2 + 1/x$ su $I = [1, 2]$.
2. $g(x) = x^2$ su $I = [0, \tfrac13]$.
3. $g(x) = 1 + 1/x$ su $I = [\tfrac32, 2]$.
4. $g(x) = x - x^3$ su $I = [-\tfrac12, \tfrac12]$.
:::

::: exercise exr:num-trapezoid-hand {level=1}
L'integrale $\int_0^1 dx/(1 + x^2)$ vale $\pi/4 = 0.785398\ldots$; il Capitolo 16 lo dimostra.

1. Calcola $T_2$, $T_4$ e $S_4$ come frazioni e come decimali.
2. Confronta gli errori con le stime del @thm:trapezoidal-error e del @thm:simpson-error. Usa $\lvert f'' \rvert \le 2$ e $\lvert f^{(4)} \rvert \le 24$ su $[0, 1]$.
:::

::: exercise exr:num-panels {level=1}
Quanti pannelli richiede il @thm:trapezoidal-error per calcolare $\ln 3 = \int_1^3 dx/x$ con un errore minore di $10^{-8}$? Quanti ne richiede il @thm:simpson-error?
:::

::: exercise exr:num-heron-newton {level=2}
I primi computer non avevano la divisione. Questo esercizio calcola $1/a$ per $a > 0$ usando solo addizioni e moltiplicazioni.

1. Dimostra che il metodo di Newton per $f(x) = 1/x - a$ è $x_{n+1} = x_n (2 - a x_n)$.
2. Dimostra che $1 - a x_{n+1} = (1 - a x_n)^2$. Deduci che l'iterazione converge a $1/a$ esattamente quando $0 < x_0 < 2/a$, e che la convergenza è quadratica.
:::

::: exercise exr:num-exactness {level=2}
1. Dimostra l'@eq:num-simpson-panel: se $q$ è un polinomio di grado al massimo 2, allora $\int_{c-h}^{c+h} q = \tfrac{h}{3} (q(c - h) + 4 q(c) + q(c + h))$. Riduci al caso $c = 0$ e verifica la formula per $1$, $t$ e $t^2$.
2. Dimostra che la formula vale per $t^3$ ma non per $t^4$.
:::

::: exercise exr:num-cube-root {level=2}
1. Dimostra che il metodo di Newton per $x^3 - 2$ è $x_{n+1} = \tfrac13 (2 x_n + 2/x_n^2)$.
2. Calcola $x_1$, $x_2$, $x_3$ partendo da $x_0 = 1$ come frazioni, e i rispettivi errori.
3. Usa la @prop:num-newton-convex per dimostrare che l'iterazione converge a $\sqrt[3]{2}$ per ogni $x_0 > 0$.
:::

::: exercise exr:num-richardson-difference {level=2}
La differenza centrale $D(h) = (f(x + h) - f(x - h))/(2h)$ approssima $f'(x)$.

1. Usa il @thm:taylor-lagrange per dimostrare che $D(h) = f'(x) + c h^2 + O(h^4)$ per una funzione con derivate limitate fino al quinto ordine, con $c = f'''(x)/6$.
2. Per $f(x) = 1/x$ in $x = 1$, calcola $D(0.1)$, $D(0.05)$ e il valore di Richardson (@eq:num-richardson) con $p = 2$. Confronta con $f'(1) = -1$.
:::

::: exercise exr:num-compute {level=2 compute=true}
Usa i programmi di questo capitolo oppure i tuoi.

1. L'esempio originale di Newton: risolvi $x^3 - 2x - 5 = 0$ con il metodo di Newton partendo da $x_0 = 2$. Quante iterazioni servono per ottenere tutte le 16 cifre? Quante ne servono alla bisezione su $[2, 3]$?
2. Calcola $\int_0^1 4/(1 + x^2)\,dx = \pi$ con $T_n$, $S_n$ e il metodo di Romberg. Per ciascuno, trova il più piccolo $n$, o il minor numero di righe, che dà 10 cifre esatte.
:::

::: exercise exr:num-simpson-sharp {level=2}
Prendi $f(x) = x^4$ su $[-1, 1]$ e $n = 2$. Calcola $S_2(f)$ e il suo errore, e dimostra che l'errore è uguale alla stima del @thm:simpson-error. Quindi la costante $\tfrac1{180}$ non si può rendere più piccola.
:::

::: exercise exr:num-double-root {level=3}
Sia $f(x) = (x - p)^2 q(x)$, dove $q$ è due volte derivabile con $q(p) \ne 0$.

1. Dimostra che il metodo di Newton converge solo linearmente vicino a $p$, con $e_{n+1}/e_n \to \tfrac12$.
2. Dimostra che l'iterazione modificata $x_{n+1} = x_n - 2 f(x_n)/f'(x_n)$ converge quadraticamente vicino a $p$.
3. Perché la bisezione non può trovare $p$? Con errori di arrotondamento $\eta$ nei valori di $f$, quanto vicino a $p$ può arrivare un metodo qualsiasi? Confronta con $\eta/\mu$ della @prop:num-bisection-rounding.
:::

::: exercise exr:num-midpoint {level=3}
La regola del punto medio è $M_n(f) = h \sum_{k=1}^n f(a + (k - \tfrac12) h)$.

1. Dimostra che $\lvert M_n(f) - \int_a^b f \rvert \le (b - a) h^2 M_2/24$.
2. Dimostra che $M_n(f) \le \int_a^b f$ quando $f'' \ge 0$, così che la regola del punto medio e la regola dei trapezi racchiudono l'integrale di una funzione convessa.
3. Dimostra che $(T_n + 2 M_n)/3 = S_{2n}$.
:::

::: exercise exr:num-secant {level=3}
Il metodo della secante sostituisce la tangente con la retta per gli ultimi due punti:
$$ x_{n+1} = x_n - f(x_n) \frac{x_n - x_{n-1}}{f(x_n) - f(x_{n-1})} . $$

1. Esegui quattro iterazioni per $x^3 - x - 1$ partendo da $x_0 = 1$ e $x_1 = 2$.
2. Dimostra che vicino a una radice semplice $e_{n+1} \approx C e_n e_{n-1}$ con $C = f''(p)/(2 f'(p))$.
3. Ponendo $d_n = -\log_{10} \lvert e_n \rvert$, deduci $d_{n+1} \approx d_n + d_{n-1}$ e dimostra che l'ordine è il rapporto aureo $(1 + \sqrt 5)/2 \approx 1.618$.
:::

::: exercise exr:num-kantorovich {level=4 source=ortega2000}
Il teorema di Kantorovich chiede informazioni solo nel punto iniziale. Sia $f$ derivabile su un intervallo $J$, con $\lvert f'(x) - f'(y) \rvert \le \gamma \lvert x - y \rvert$ per $x, y \in J$. Sia $x_0 \in J$ con $f'(x_0) \ne 0$ e poni $\beta = 1/\lvert f'(x_0) \rvert$, $\eta = \lvert f(x_0)/f'(x_0) \rvert$ e $\kappa = \beta \gamma \eta$. Supponi $\kappa \le \tfrac12$ e che $J$ contenga $[x_0 - t^*, x_0 + t^*]$ con $t^* = (1 - \sqrt{1 - 2\kappa})/(\beta \gamma)$.

1. Sia $t_0 = 0$ e sia $t_n$ la successione di Newton per il polinomio quadratico $\phi(t) = \tfrac12 \beta\gamma t^2 - t + \eta$ partendo da $t_0$. Dimostra che $t_n$ cresce verso la radice minore $t^*$ di $\phi$.
2. Dimostra per induzione che $\lvert x_{n+1} - x_n \rvert \le t_{n+1} - t_n$. Usa la stima $\lvert f(x_{n+1}) \rvert \le \tfrac{\gamma}{2} \lvert x_{n+1} - x_n \rvert^2$ e una stima dal basso per $\lvert f'(x_{n+1}) \rvert$.
3. Deduci che $x_n$ converge a una radice $p$ di $f$ con $\lvert p - x_0 \rvert \le t^*$.
:::

## Parliamone

- Un amico dice: «Il metodo di Newton raddoppia le cifre esatte a ogni passo, quindi è sempre migliore della bisezione.» Discuti quando è vero. Trova tre equazioni in cui la bisezione è la scelta migliore.
- La stima a posteriori del @thm:contraction-fixed-point e la condizione di arresto della @prop:num-newton-stop usano entrambe l'ultimo passo. Discuti perché un passo piccolo non dimostra un errore piccolo per una successione generale, e quale fatto aggiuntivo lo rende valido in ciascun caso.
- Un piccolo progetto: scrivi un programma di Romberg che si ferma quando due voci diagonali vicine coincidono. Provalo su $x^4$, $\sqrt x$ e $\lvert x - \tfrac13 \rvert$, e spiega quando la condizione di arresto sbaglia.
