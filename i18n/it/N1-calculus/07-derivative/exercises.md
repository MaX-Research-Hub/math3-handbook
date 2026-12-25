---
title: Esercizi
source: content/N1-calculus/07-derivative/exercises.md
source_hash: "7b2a7c11"
translator: agent
reviewed_by: ""
---

::: exercise exr:der-definition-practice {level=1}
Calcola $f'(a)$ dalla @def:derivative, senza usare le regole della @sec:der-rules.

1. $f(x) = x^2 + 3x$ in ogni $a$.
2. $f(x) = 1/(x + 1)$ in ogni $a \ne -1$.
3. $f(x) = 1/\sqrt x$ in ogni $a > 0$.
4. $f(x) = x^4$ in ogni $a$.
:::

::: exercise exr:der-tangent-lines {level=1}
1. Trova la retta tangente al grafico di $x^3 - x$ nel punto $(1, 0)$ e trova l'altro punto in cui la retta incontra il grafico.
2. Trova i punti del grafico di $x^2$ le cui rette tangenti passano per il punto $(0, -1)$ e scrivi l'equazione di tali rette tangenti.
:::

::: exercise exr:der-rules-practice {level=1}
Deriva ciascuna funzione nell'insieme in cui è definita e indica quali regole hai usato.

1. $(x^2 + 1)(x^3 - x)$.
2. $\dfrac{1 - x}{1 + x}$.
3. $x^2 \sqrt{1 - x}$ su $(-\infty, 1)$.
4. $\Big(\dfrac{x + 1}{x - 1}\Big)^3$.
:::

::: exercise exr:der-one-sided {level=1}
1. Sia $f(x) = |x^2 - 1|$. In quali punti $f$ è derivabile? Calcola le derivate laterali in $1$ e in $-1$.
2. Sia $g(x) = x^2$ per $x \le 1$ e $g(x) = ax + b$ per $x > 1$. Trova i numeri $a$ e $b$ per cui $g$ è derivabile in 1.
:::

::: exercise exr:der-higher-practice {level=1}
1. Calcola $f''$ per $f(x) = \sqrt{1 + x^2}$.
2. Calcola $f^{(n)}$ per $f(x) = 1/(2x + 1)$ su $(-\tfrac12, \infty)$.
3. Trova il polinomio $p(x) = ax^2 + bx + c$ tale che $p(1) = 2$, $p'(1) = 3$ e $p''(1) = 4$.
:::

::: exercise exr:der-integer-powers {level=2}
Sia $m \ge 1$ un intero. Dimostra che $(x^{-m})' = -m x^{-m - 1}$ per $x \ne 0$ in due modi.

1. Con la regola del quoziente e la @prop:power-rule.
2. Dalla @def:derivative, usando l'identità $u^m - v^m = (u - v)(u^{m - 1} + u^{m - 2} v + \dots + v^{m - 1})$.

Concludi che $(x^n)' = n x^{n - 1}$ per ogni intero $n$, in ogni $x \ne 0$.
:::

::: exercise exr:der-x2-sin {level=2}
Sia $k(x) = x^2 \sin(1/x)$ per $x \ne 0$ e $k(0) = 0$. Il Capitolo 16 definisce $\sin$ e $\cos$ e dimostra che $\sin' = \cos$; usa questo fatto e $|\sin t| \le 1$.

1. Calcola $k'(x)$ per $x \ne 0$. La @sec:der-continuity ha mostrato che $k'(0) = 0$.
2. Dimostra che $k'$ non ha limite in 0. Usa i punti $1/(2\pi n)$ e $1/(2\pi n + \pi)$.
3. Concludi che $k$ è derivabile su $\mathbb{R}$ ma non è di classe $C^1$.
4. Dimostra che $x^3 \sin(1/x)$, con valore 0 in 0, è di classe $C^1$ su $\mathbb{R}$.
:::

::: exercise exr:der-quotient-compute {level=2 compute=true}
Scrivi un programma che calcoli, in `float64`, il rapporto incrementale $q(h) = \big(f(1 + h) - f(1)\big)/h$ per $f(x) = x^3$ e $h = 10^{-1}, 10^{-2}, \dots, 10^{-16}$, e stampi l'errore $|q(h) - 3|$.

1. Per quali $h$ l'errore è minimo? Spiega perché l'errore prima diminuisce e poi cresce. L'errore relativo di arrotondamento di un'operazione in `float64` è al massimo circa $1.1 \cdot 10^{-16}$.
2. Dimostra che l'errore del rapporto esatto è $3h + h^2$, e che l'arrotondamento di $f(1 + h) - f(1)$ aggiunge un errore dell'ordine di $10^{-16}/h$. Quale $h$ rende minima la somma di $3h$ e $10^{-16}/h$?
3. Ripeti con il rapporto simmetrico $\big(f(1 + h) - f(1 - h)\big)/(2h)$. Dimostra che il suo errore esatto è $h^2$ e trova ora il valore migliore di $h$.
:::

::: exercise exr:der-even-odd {level=2}
1. Sia $f$ derivabile su $\mathbb{R}$ e pari: $f(-x) = f(x)$ per ogni $x$. Dimostra che $f'$ è dispari. Dimostra che la derivata di una funzione dispari è pari.
2. Sia $f$ derivabile su $\mathbb{R}$ con $f(x + p) = f(x)$ per ogni $x$. Dimostra che $f'(x + p) = f'(x)$ per ogni $x$.
3. Dai un esempio di funzione $f$ su $\mathbb{R}$ che non è dispari ma ha derivata pari.
:::

::: exercise exr:der-tangent-pair {level=2}
1. Trova le due rette per il punto $(1, -3)$ che sono tangenti al grafico di $x^2$.
2. Dimostra che ogni retta tangente al grafico di $1/x$ per $x > 0$ forma un triangolo con i due assi, e che tutti questi triangoli hanno area 2.
:::

::: exercise exr:der-inverse-practice {level=2}
Sia $f(x) = x^3 + 3x + 1$.

1. Dimostra che $f$ è strettamente crescente su $\mathbb{R}$ e sia $g$ la sua inversa. Calcola $g'(5)$ e $g'(1)$.
2. Sia $f$ due volte derivabile con $f' \ne 0$, e sia $g = f^{-1}$. Dimostra che $g''(b) = -f''(a)/f'(a)^3$ con $a = g(b)$. Calcola $g''(5)$.
:::

::: exercise exr:der-caratheodory {level=3}
1. Dimostra che $f$ è derivabile in $a$ se e solo se esiste una funzione $\varphi$, continua in $a$, tale che $f(x) - f(a) = \varphi(x)(x - a)$ per ogni $x$ vicino ad $a$. Dimostra che allora $\varphi(a) = f'(a)$.
2. Dimostra il @thm:chain-rule con questa forma. Per $f \circ g$, scrivi $f(u) - f(b) = \psi(u)(u - b)$ e $g(x) - g(a) = \varphi(x)(x - a)$.
3. Dimostra la regola del prodotto con questa forma.
:::

::: exercise exr:der-leibniz {level=3}
1. Siano $f$ e $g$ derivabili $n$ volte su un intervallo aperto. Dimostra la regola di Leibniz
$$ (fg)^{(n)} = \sum_{k=0}^{n} \binom nk f^{(k)} g^{(n - k)} $$
per induzione su $n$. Usa $\binom nk + \binom n{k-1} = \binom{n+1}k$.
2. Calcola la derivata $n$-esima di $x^2/(1 - x)$ su $(-\infty, 1)$ per $n \ge 3$.
:::

::: exercise exr:der-symmetric {level=3}
Sia $f$ derivabile in $a$.

1. Dimostra che $\big(f(a + h) - f(a - h)\big)/(2h) \to f'(a)$ per $h \to 0$. Mostra con $|x|$ che questo limite può esistere in un punto in cui $f$ non è derivabile.
2. Siano $x_n < a < y_n$ con $x_n \to a$ e $y_n \to a$. Dimostra che $\big(f(y_n) - f(x_n)\big)/(y_n - x_n) \to f'(a)$. Scrivi il rapporto come media ponderata di due rapporti incrementali in $a$.
3. Mostra che il punto 2 può essere falso quando $a < x_n < y_n$. Usa $f(x) = x^2 \sin(1/x)$ con $f(0) = 0$ e la funzione $\sin$ del Capitolo 16, in punti opportuni vicini a 0.
:::

::: exercise exr:der-only-at-zero {level=3}
1. Sia $|f(x)| \le x^2$ per ogni $x$ vicino a 0. Dimostra che $f$ è derivabile in 0 con $f'(0) = 0$.
2. Sia $f(x) = x^2$ per $x$ razionale e $f(x) = 0$ per $x$ irrazionale. Dimostra che $f$ è derivabile in 0 e in nessun altro punto.
3. Dai un esempio di funzione derivabile esattamente nei due punti $0$ e $1$.
:::

::: exercise exr:der-double-root {level=3}
Sia $p$ un polinomio e $a$ un numero.

1. Dimostra che $p(a) = p'(a) = 0$ se e solo se $p(x) = (x - a)^2 q(x)$ per un polinomio $q$.
2. Deduci che la retta $y = mx + c$ è la retta tangente al grafico di $p$ in $a$ se e solo se $(x - a)^2$ divide $p(x) - mx - c$.
3. Usa il punto 2 per trovare la retta tangente a $x^4 - 2x^3$ in $x = 1$ senza usare le derivate, e verificala con la @prop:power-rule. Trova la retta tangente al grafico di $x^4 - 2x^2$ in due punti.
:::

::: exercise exr:der-baire {level=4 source=baire1899}
Sia $f$ derivabile su un intervallo aperto $I$. La derivata $f'$ può non essere continua (@exr:der-x2-sin). Dimostra che i punti di $I$ in cui $f'$ è continua sono densi in $I$: ogni intervallo aperto contenuto in $I$ contiene almeno uno di questi punti. Usa il fatto che $f'$ è il limite delle funzioni continue $g_n(x) = n\big(f(x + 1/n) - f(x)\big)$, e la proprietà degli intervalli incapsulati del Capitolo 1.
:::
