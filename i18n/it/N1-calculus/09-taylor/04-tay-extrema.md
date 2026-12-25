---
title: Estremi e ordine di contatto
source: content/N1-calculus/09-taylor/04-tay-extrema.md
source_hash: "c10b893e"
translator: agent
reviewed_by: ""
---

In un punto critico $c$ la retta tangente è orizzontale e il @thm:fermat-extremum non dice altro. Il termine successivo del polinomio di Taylor è $\tfrac12 f''(c)(x - c)^2$. Se $f''(c) > 0$, questo termine è una parabola con la concavità verso l'alto, e ci si aspetta un minimo locale.

::: theorem thm:second-derivative-test (Criterio della derivata seconda)
Sia $f$ derivabile su un intervallo aperto $I$ che contiene $c$, sia $f'(c) = 0$ ed esista $f''(c)$.

1. Se $f''(c) > 0$, allora $f$ ha un minimo locale stretto in $c$.
2. Se $f''(c) < 0$, allora $f$ ha un massimo locale stretto in $c$.
:::

::: proof
Supponiamo $f''(c) > 0$. Poiché $f'(c) = 0$,
$$ f''(c) = \lim_{x \to c} \frac{f'(x) - f'(c)}{x - c} = \lim_{x \to c} \frac{f'(x)}{x - c} > 0 . $$
Esiste quindi un $\delta > 0$ con $(c - \delta, c + \delta) \subseteq I$ tale che $f'(x)/(x - c) > 0$ per $0 < |x - c| < \delta$. Allora $f'(x) < 0$ per $c - \delta < x < c$ e $f'(x) > 0$ per $c < x < c + \delta$. Per la @prop:derivative-sign-monotone, $f$ è strettamente decrescente nell'intervallo $(c - \delta, c]$ e strettamente crescente nell'intervallo $[c, c + \delta)$. Quindi $f(x) > f(c)$ per $0 < |x - c| < \delta$. Per il punto 2, applichiamo il punto 1 a $-f$.
:::

::: lean thm:second-derivative-test
:::

La dimostrazione non usa la continuità di $f''$. Se $f''$ è continua, il teorema di Taylor fornisce una dimostrazione più breve: $f(x) - f(c) = \tfrac12 f''(\xi)(x - c)^2$ con $\xi$ compreso tra $c$ e $x$, e $f''(\xi) > 0$ per $x$ vicino a $c$.

::: example ex:tay-second-test (Una cubica)
Sia $f(x) = x^3 - 3x$. Allora $f'(x) = 3(x - 1)(x + 1)$, con i punti critici $\pm 1$, e $f''(x) = 6x$. Poiché $f''(-1) = -6 < 0$ e $f''(1) = 6 > 0$, c'è un massimo locale in $-1$ e un minimo locale in $1$. Il pannello (a) della @fig:tay-second-derivative-test mostra le parabole $T_2$ nei due punti. Vicino a ciascun punto, il grafico sta dalla stessa parte della tangente in cui sta la parabola.
:::

::: figure fig:tay-second-derivative-test {fig=n1-second-derivative-test width=0.9}
(a) Il grafico di $x^3 - 3x$, in nero, con i suoi polinomi di Taylor $T_2$ in $-1$ e in $1$, a colori. (b) Le funzioni $x^3$, $x^4$ e $-x^4$, che soddisfano tutte $f'(0) = f''(0) = 0$. La prima non ha un estremo in 0, la seconda ha un minimo e la terza un massimo.
:::

Quando $f''(c) = 0$, il criterio non dice nulla. Il pannello (b) della @fig:tay-second-derivative-test mostra i tre casi possibili. Si guarda allora la prima derivata di ordine superiore che non è nulla. L'@exr:tay-higher-test dimostra la regola generale: se $f'(c) = \dots = f^{(n-1)}(c) = 0$ e $f^{(n)}(c) \ne 0$, allora $c$ è un estremo locale per $n$ pari e non lo è per $n$ dispari.

La stessa idea misura quanto da vicino un grafico segue la sua retta tangente, o qualsiasi altra curva. Due funzioni $f$ e $g$ hanno **contatto di ordine** $n$ in $a$ quando $f^{(k)}(a) = g^{(k)}(a)$ per $k = 0, 1, \dots, n$ e $f^{(n+1)}(a) \ne g^{(n+1)}(a)$. L'**ordine di contatto** è questo numero $n$. Quindi $T_n$ di $f$ ha contatto di ordine almeno $n$ con $f$, e la retta tangente ha contatto di ordine almeno 1.

::: example ex:tay-order-contact (Contatto con la tangente)
Le funzioni $x^2$, $x^3$ e $x^4$ hanno contatto di ordine 1, 2 e 3 con la loro tangente $y = 0$ in 0. La @fig:tay-order-contact mostra che più alto è l'ordine, più piatto è il grafico vicino a 0. La curva $x^2$ resta da una parte della tangente, $x^3$ la attraversa e $x^4$ resta di nuovo da una parte.
:::

::: figure fig:tay-order-contact {fig=n1-taylor-order-contact width=0.8}
Le funzioni $x^2$, $x^3$ e $x^4$ vicino a 0, con la loro tangente comune $y = 0$. L'ordine di contatto è 1, 2 e 3. Un grafico attraversa la sua tangente quando l'ordine è pari e resta da una parte quando l'ordine è dispari.
:::

La regola sulla parità nella didascalia vale in generale. Sia $f$ derivabile $n + 1$ volte su un intervallo aperto che contiene $a$, con $f^{(n+1)}$ continua in $a$. Sia $t$ la retta tangente in $a$ e supponi che $f$ abbia contatto di ordine $n \ge 1$ con $t$. Allora $f''(a) = \dots = f^{(n)}(a) = 0$ e $f^{(n+1)}(a) \ne 0$. Per il @thm:taylor-lagrange di ordine $n$,
$$ f(x) - t(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} (x - a)^{n+1} , $$
e $f^{(n+1)}(\xi)$ ha il segno di $f^{(n+1)}(a)$ per $x$ vicino ad $a$. Se $n$ è dispari, allora $n + 1$ è pari e $f - t$ ha lo stesso segno da entrambe le parti di $a$. Se $n$ è pari, allora $f - t$ cambia segno in $a$ e il grafico attraversa la tangente. In particolare, in un punto di flesso con $f''(a) = 0$ e $f'''(a) \ne 0$ il contatto ha ordine 2 e il grafico attraversa la tangente, come per $x^3$.

::: check chk:tay-extrema
1. Trova gli estremi locali di $x^4 - 2x^2$ con il criterio della derivata seconda.
2. Quale ordine di contatto ha $\cos$ con la retta $y = 1$ in 0?
3. Trova una funzione con $f'(0) = f''(0) = 0$ e un massimo locale in 0.
:::
