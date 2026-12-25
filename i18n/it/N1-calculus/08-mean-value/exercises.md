---
title: Esercizi
source: content/N1-calculus/08-mean-value/exercises.md
source_hash: "fa44e07d"
translator: agent
reviewed_by: ""
---

::: exercise exr:mvt-extrema-practice {level=1}
Trova il valore massimo e il valore minimo di ciascuna funzione sull'intervallo dato, e i punti in cui sono assunti.

1. $x^3 - 6x^2 + 9x$ su $[0, 4]$.
2. $x + 4/x$ su $[1, 4]$.
3. $x\sqrt{1 - x^2}$ su $[-1, 1]$.
:::

::: exercise exr:mvt-rolle-practice {level=1}
Per ciascuna funzione, verifica le ipotesi del teorema di Lagrange sull'intervallo e trova tutti i punti $c$ di cui parla il teorema.

1. $x^2 - 4x + 3$ su $[1, 3]$.
2. $x^3 - x$ su $[0, 2]$.
3. $1/x$ su $[1, 3]$.
4. $|x|$ su $[-1, 2]$.
:::

::: exercise exr:mvt-bounds {level=1}
1. Dimostra che $|\sqrt x - \sqrt y| \le \tfrac12 |x - y|$ per ogni $x, y \ge 1$.
2. Dimostra che $3 + \tfrac1{48} < \sqrt[3]{28} < 3 + \tfrac1{27}$.
3. Sapendo che $\sin' = \cos$ e $|\cos t| \le 1$ dal Capitolo 16, dimostra che $|\sin x - \sin y| \le |x - y|$ per tutti $x$ e $y$ reali.
:::

::: exercise exr:mvt-monotone-practice {level=1}
Trova gli intervalli su cui ciascuna funzione cresce e quelli su cui decresce, e i suoi estremi locali.

1. $x^3 - 3x^2 - 9x + 1$.
2. $x^4 - 8x^2$.
3. $x/(x^2 + 4)$.
4. Dimostra che $x^5 + x^3 + x$ è strettamente crescente su $\mathbb{R}$.
:::

::: exercise exr:mvt-lhopital-practice {level=1}
Calcola i limiti.

1. $\displaystyle\lim_{x \to 1} \frac{x^3 - 3x + 2}{x^2 - 2x + 1}$.
2. $\displaystyle\lim_{x \to 0} \frac{\sqrt{1 + x} - \sqrt{1 - x}}{x}$.
3. $\displaystyle\lim_{x \to 8} \frac{\sqrt[3]{x} - 2}{x - 8}$.
4. $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 5x}$, usando le derivate del Capitolo 16.
:::

::: exercise exr:mvt-poly-roots {level=2}
1. Dimostra per induzione su $n$ che un polinomio non nullo di grado $n \ge 0$ ha al massimo $n$ radici reali. Usa il teorema di Rolle, non la divisione tra polinomi.
2. Dimostra che per ogni $c$ reale l'equazione $x^4 + 4x + c = 0$ ha al massimo due radici reali.
:::

::: exercise exr:mvt-exp-unique {level=2}
Sia $f$ derivabile su $\mathbb{R}$ con $f' = f$ e $f(0) = 0$.

1. Sia $M$ il valore massimo di $|f|$ su $[0, \tfrac12]$. Usa il teorema di Lagrange per dimostrare che $|f(x)| \le M/2$ per $x \in [0, \tfrac12]$, e concludi che $f = 0$ su $[0, \tfrac12]$.
2. Dimostra che $f = 0$ su $\mathbb{R}$.
3. Deduci che due funzioni con $f' = f$ su $\mathbb{R}$ e lo stesso valore in 0 sono uguali. Il Capitolo 16 usa questo fatto per la funzione esponenziale.
:::

::: exercise exr:mvt-inequalities {level=2}
1. Dimostra che $1 + \tfrac x2 - \tfrac{x^2}8 \le \sqrt{1 + x} \le 1 + \tfrac x2$ per ogni $x \ge 0$.
2. Dimostra che $\dfrac{b - a}{2\sqrt b} < \sqrt b - \sqrt a < \dfrac{b - a}{2\sqrt a}$ per $0 < a < b$.
3. Dimostra che $(1 + x)^r \ge 1 + rx$ per $x > -1$ e per ogni razionale $r \ge 1$.
:::

::: exercise exr:mvt-cauchy-practice {level=2}
Siano $f(x) = x^3$ e $g(x) = x^2$ su $[1, 2]$.

1. Trova il punto $c$ del teorema di Cauchy.
2. Trova i punti $c_1$ e $c_2$ che il teorema di Lagrange fornisce per $f$ e per $g$ separatamente. Dimostra che dividendo le due equazioni si ottiene $\big(f(2) - f(1)\big)/\big(g(2) - g(1)\big) = f'(c_1)/g'(c_2)$ con $c_1 \ne c_2$, un risultato più debole del teorema di Cauchy.
:::

::: exercise exr:mvt-convex-practice {level=2}
1. Trova gli intervalli su cui $x^4 - 6x^2$ è convessa e quelli su cui è concava, e i suoi punti di flesso. Fai lo stesso per $1/(1 + x^2)$.
2. Siano $f$ e $g$ convesse su $I$. Dimostra che $f + g$ e $\max(f, g)$ sono convesse su $I$.
3. Sia $f$ convessa su $I$ con un minimo locale in $c$. Dimostra che $f$ ha il suo minimo su $I$ in $c$.
:::

::: exercise exr:mvt-cancellation {level=2 compute=true}
Per l'@ex:mvt-lhopital, $q(x) = \big(\sqrt{1 + x} - 1 - x/2\big)/x^2$ tende a $-\tfrac18$ per $x \to 0$.

1. Calcola $q(10^{-k})$ per $k = 1, \dots, 10$ in aritmetica a doppia precisione, come in Python o Go. Per quali valori di $k$ il risultato smette di avvicinarsi a $-0.125$?
2. Spiega l'errore. Il valore calcolato di $\sqrt{1 + x}$ ha un errore relativo di circa $10^{-16}$.
3. Dimostra che $q(x) = -1/\big(2(1 + \sqrt{1 + x})^2\big)$ per $x > -1$, $x \ne 0$, e calcola $q(10^{-k})$ con questa formula.
:::

::: exercise exr:mvt-positive-at-point {level=3}
Sia $f(x) = x + 2x^2 \sin(1/x)$ per $x \ne 0$ e $f(0) = 0$. Usa le derivate di $\sin$ e $\cos$ del Capitolo 16.

1. Dimostra che $f'(0) = 1$.
2. Dimostra che ogni intervallo $(-\delta, \delta)$ contiene punti in cui $f' < 0$, e deduci che $f$ non è crescente su nessun intervallo aperto che contiene 0.
:::

::: exercise exr:mvt-darboux-monotone {level=3}
1. Sia $f$ derivabile su un intervallo $I$ con $f'(x) \ne 0$ per ogni $x \in I$. Dimostra che $f$ è strettamente monotona su $I$.
2. Sia $f$ derivabile su un intervallo $I$, e supponi che $f'$ assuma solo i valori 0 e 1. Dimostra che $f(x) = c$ oppure $f(x) = x + c$ su $I$ per una costante $c$.
:::

::: exercise exr:mvt-jensen-amgm {level=3}
Usa la funzione $\ln$ del Capitolo 16, con $\ln(xy) = \ln x + \ln y$, $\ln'' (x) = -1/x^2$, e $\ln$ strettamente crescente su $(0, \infty)$.

1. Dimostra che $\ln$ è concava, e deduci dalla @prop:jensen-finite che $\sqrt[n]{x_1 x_2 \cdots x_n} \le (x_1 + x_2 + \dots + x_n)/n$ per $x_1, \dots, x_n$ positivi.
2. Dimostra che l'uguaglianza vale solo quando tutti gli $x_i$ sono uguali. Usa il fatto che $\ln$ è strettamente concava.
:::

::: exercise exr:mvt-lhopital-infinity {level=3}
Siano $f$ e $g$ derivabili su $(a, b)$, con $g'(x) \ne 0$ per ogni $x \in (a, b)$. Sia $|g(x)| \to \infty$ per $x \to a^+$ e sia $f'(x)/g'(x) \to L$, un numero reale.

1. Dimostra che $f(x)/g(x) \to L$ per $x \to a^+$.
2. Con $\ln' (x) = 1/x$ del Capitolo 16, dimostra che $x^r \ln x \to 0$ per $x \to 0^+$, per ogni razionale $r > 0$.
:::

::: exercise exr:mvt-contraction {level=3}
Sia $f$ derivabile su $\mathbb{R}$, con $|f'(x)| \le q$ per ogni $x$, dove $q < 1$.

1. Dimostra che $f$ ha al massimo un punto fisso.
2. Sia $x_0 \in \mathbb{R}$ e $x_{n+1} = f(x_n)$. Dimostra che $|x_{n+1} - x_n| \le q^n |x_1 - x_0|$, che $(x_n)$ è una successione di Cauchy, e che il suo limite è un punto fisso di $f$.
3. Applica il risultato a $f(x) = 1/(2 + x^2)$ con $x_0 = 0$, e calcola $x_1, \dots, x_4$.
:::

::: exercise exr:mvt-convex-continuous {level=3}
Sia $f$ convessa su un intervallo aperto $I$, e sia $c \in I$.

1. Dimostra che la pendenza $s(c, x)$ decresce quando $x$ diminuisce verso $c$, e che è limitata inferiormente. Deduci che la derivata destra $f'_+(c)$ esiste. Fai lo stesso per $f'_-(c)$, e dimostra che $f'_-(c) \le f'_+(c)$.
2. Deduci che $f$ è continua su $I$.
3. Dai un esempio di funzione convessa su $[0, 1]$ che non è continua in 1.
:::

::: exercise exr:mvt-landau {level=4 source=landau1913}
1. Sia $f$ due volte derivabile su $\mathbb{R}$, con $f'' \ge 0$, e sia $f$ limitata. Dimostra che $f$ è costante.
2. Sia $f$ due volte derivabile su $(0, \infty)$, con $|f(x)| \le M_0$ e $|f''(x)| \le M_2$ per ogni $x > 0$. Sia $x > 0$ e $h > 0$. Applica il teorema di Cauchy a $\varphi(t) = f(x + t) - f(x) - t f'(x)$ e $\psi(t) = t^2$ su $[0, 2h]$ per dimostrare che $f(x + 2h) = f(x) + 2h f'(x) + 2h^2 f''(\xi)$ per un certo $\xi \in (x, x + 2h)$.
3. Deduci che $|f'(x)| \le M_0/h + h M_2$ per ogni $h > 0$, e che $|f'(x)|^2 \le 4 M_0 M_2$. Questa è la disuguaglianza di Landau del 1913.
:::
