---
title: Integrali impropri
source: content/N1-calculus/12-techniques/04-tech-improper.md
source_hash: "191eeca2"
translator: agent
reviewed_by: ""
---

L'integrale di Riemann del Capitolo 10 richiede una funzione limitata su un intervallo chiuso e limitato. Per l'area sotto $1/x^2$ da 1 a infinito, o sotto la funzione non limitata $1/\sqrt x$ da 0 a 1, integriamo su un intervallo più piccolo in cui l'integrale esiste, e poi facciamo crescere l'intervallo.

## Due tipi di integrale improprio

Riguarda la @fig:tech-improper-tail. Per ogni $b > 1$,
$$ \int_1^b \frac{dx}{x^2} = \Big[ -\frac1x \Big]_1^b = 1 - \frac1b , \qquad \int_1^b \frac{dx}{x} = \ln b . $$
Al crescere di $b$ verso $\infty$, il primo tende a 1 mentre il secondo cresce senza limite. Per la funzione non limitata $1/\sqrt x$ su $(0, 1]$, l'integrale su $[c, 1]$ esiste per ogni $c \in (0, 1)$, poiché lì la funzione è continua. La @fig:tech-improper-singular mostra la regione.

::: figure fig:tech-improper-singular {fig=n1-improper-singular width=0.8}
Il grafico di $1/\sqrt x$ su $(0, 1]$, che non è limitata vicino a 0. La regione su $[c, 1]$ con $c = 0.04$ è colorata e la sua area è $2 - 2\sqrt c = 1.6$. Per $c \to 0^+$ l'area tende a 2, e la striscia sottile vicino all'asse aggiunge sempre meno.
:::

La primitiva $2 \sqrt x$ dà $\int_c^1 dx/\sqrt x = 2 - 2 \sqrt c$, che tende a 2 per $c \to 0^+$. Questi limiti costituiscono la definizione.

::: definition def:improper-integral (Integrale improprio)
1. Sia $f$ una funzione su $[a, \infty)$ integrabile su $[a, b]$ per ogni $b > a$. L'**integrale improprio** di $f$ da $a$ a $\infty$ è
$$ \int_a^\infty f = \lim_{b \to \infty} \int_a^b f , $$ {#eq:tech-improper-infinite}
quando il limite esiste in $\mathbb{R}$.
2. Sia $f$ una funzione su $(a, b]$ integrabile su $[c, b]$ per ogni $c \in (a, b)$. L'integrale improprio di $f$ da $a$ a $b$ è
$$ \int_a^b f = \lim_{c \to a^+} \int_c^b f , $$ {#eq:tech-improper-singular}
quando il limite esiste in $\mathbb{R}$.

Gli integrali $\int_{-\infty}^b f$ e $\int_a^b f$ per una funzione su $[a, b)$ sono definiti nello stesso modo, con $a \to -\infty$ e con $c \to b^-$.
:::

I limiti sono limiti di funzioni di $b$ e di $c$, come nella @def:limit-at-infinity e nella @def:one-sided-limit. Se $f$ è integrabile su $[a, b]$ nel senso del Capitolo 10, allora l'@eq:tech-improper-singular dà lo stesso numero dell'integrale di Riemann. Infatti $\lvert \int_a^b f - \int_c^b f \rvert = \lvert \int_a^c f \rvert \le B (c - a)$ per un maggiorante $B$ di $\lvert f \rvert$.

::: definition def:improper-converges (Convergenza di un integrale improprio)
Un integrale improprio *converge* quando il limite della @def:improper-integral esiste in $\mathbb{R}$, e *diverge* in tutti gli altri casi. Se l'integrale di $\lvert f \rvert$ converge, allora l'integrale di $f$ converge *assolutamente*. Se l'integrale di $f$ è improprio a entrambi gli estremi di un intervallo $(a, b)$, dove $a$ può essere $-\infty$ e $b$ può essere $\infty$, scegli un punto $m \in (a, b)$. Allora $\int_a^b f$ converge quando $\int_a^m f$ e $\int_m^b f$ convergono entrambi, e il suo valore è la loro somma.
:::

Il valore nell'ultima parte non dipende da $m$, per l'additività dell'integrale (@thm:integral-properties). La stessa regola suddivide un intervallo in un punto interno vicino al quale $f$ non è limitata.

::: example ex:tech-power-integrals (Potenze di x)
Sia $p$ un numero reale, con le potenze reali del Capitolo 16 (@def:real-power).

1. Per $p \ne 1$ e $b > 1$, $\int_1^b x^{-p} \, dx = \frac{b^{1-p} - 1}{1 - p}$. Al crescere di $b$ verso $\infty$, $b^{1-p} \to 0$ per $p > 1$ e $b^{1-p} \to \infty$ per $p < 1$. Per $p = 1$ l'integrale è $\ln b \to \infty$. Quindi $\int_1^\infty x^{-p} \, dx$ converge esattamente quando $p > 1$ e in tal caso vale $\frac{1}{p - 1}$.
2. Per $p \ne 1$ e $0 < c < 1$, $\int_c^1 x^{-p} \, dx = \frac{1 - c^{1-p}}{1 - p}$. Quando $c$ tende a $0^+$, $c^{1-p} \to 0$ per $p < 1$ e $c^{1-p} \to \infty$ per $p > 1$. Per $p = 1$ l'integrale è $-\ln c \to \infty$. Quindi $\int_0^1 x^{-p} \, dx$ converge esattamente quando $p < 1$ e in tal caso vale $\frac{1}{1 - p}$.
3. Quindi $\int_0^\infty x^{-p} \, dx$ diverge per ogni $p$: a uno dei due estremi non converge mai.
:::

::: example ex:tech-exponential-tail (Una coda esponenziale)
Per $a > 0$, $\int_0^b e^{-ax} \, dx = \frac{1 - e^{-ab}}{a} \to \frac1a$ per $b \to \infty$, quindi $\int_0^\infty e^{-ax} \, dx = \frac1a$. Allo stesso modo $\int_0^\infty \frac{dx}{1 + x^2} = \lim_{b \to \infty} \arctan b = \frac\pi2$, per il Capitolo 16. Per la simmetria di $1/(1 + x^2)$, $\int_{-\infty}^{\infty} \frac{dx}{1 + x^2} = \pi$.
:::

::: pitfall pit:tech-symmetric-limit
Per $\int_{-\infty}^{\infty} f$ i due estremi tendono all'infinito separatamente. La funzione $f(x) = x$ ha $\int_{-b}^{b} x \, dx = 0$ per ogni $b$, ma $\int_0^\infty x \, dx$ diverge, quindi $\int_{-\infty}^{\infty} x \, dx$ diverge. Il limite di $\int_{-b}^{b} f$ è un concetto diverso, il valore principale, e può esistere quando l'integrale diverge.
:::

L'integrale del @pit:ftc-unbounded è ora un integrale improprio nel punto interno 0. La sua parte $\int_0^1 dx/x^2$ diverge per la parte 2 dell'@ex:tech-power-integrals con $p = 2$. Quindi $\int_{-1}^{1} dx/x^2$ diverge, e il valore errato $-2$ viene dall'aver usato una primitiva attraverso un punto in cui non esiste.

## Confronto

Per la maggior parte degli integrali impropri non c'è una primitiva in forma chiusa. Stabiliamo quindi la convergenza per confronto con un integrale noto.

::: proposition prop:improper-comparison (Criterio di confronto per integrali impropri)
Siano $f$ e $g$ funzioni su $[a, \infty)$ integrabili su $[a, b]$ per ogni $b > a$, con $0 \le f(x) \le g(x)$ per ogni $x \ge a$.

1. Se $\int_a^\infty g$ converge, allora $\int_a^\infty f$ converge e $\int_a^\infty f \le \int_a^\infty g$.
2. Se $\int_a^\infty f$ diverge, allora $\int_a^\infty g$ diverge.

Lo stesso vale per funzioni su $(a, b]$ e per l'integrale improprio dell'@eq:tech-improper-singular.
:::

::: proof
Sia $F(b) = \int_a^b f$ e $G(b) = \int_a^b g$ per $b > a$. Poiché $f \ge 0$, la funzione $F$ è crescente: per $b < b'$, $F(b') - F(b) = \int_b^{b'} f \ge 0$ per la proprietà del confronto del @thm:integral-properties. Lo stesso vale per $G$, quindi $G(b) \le \lim_{b' \to \infty} G(b') = \int_a^\infty g$ per ogni $b$. Per la proprietà del confronto, $F(b) \le G(b) \le \int_a^\infty g$. Quindi $F$ è crescente e maggiorata. Sia $L = \sup_{b > a} F(b)$. Per $\varepsilon > 0$ esiste un $b_0$ tale che $F(b_0) > L - \varepsilon$, e per $b > b_0$ si ha $L - \varepsilon < F(b_0) \le F(b) \le L$. Quindi $F(b) \to L$ per $b \to \infty$, che è la parte 1, con $L \le \int_a^\infty g$. La parte 2 è la contronominale della parte 1. Per funzioni su $(a, b]$, la funzione $c \mapsto \int_c^b f$ cresce al diminuire di $c$ verso $a$, e la stessa dimostrazione funziona.
:::

::: lean prop:improper-comparison
:::

La dimostrazione dice qualcosa di più: per $f \ge 0$, l'integrale $\int_a^\infty f$ converge esattamente quando gli integrali $\int_a^b f$ sono limitati. La convergenza assoluta implica la convergenza, come per le serie (@prop:absolute-implies-convergent).

::: proposition prop:tech-absolute-convergence (La convergenza assoluta implica la convergenza)
Sia $f$ integrabile su $[a, b]$ per ogni $b > a$. Se $\int_a^\infty \lvert f \rvert$ converge, allora $\int_a^\infty f$ converge e $\big\lvert \int_a^\infty f \big\rvert \le \int_a^\infty \lvert f \rvert$.
:::

::: proof
La funzione $\lvert f \rvert$ è integrabile su ogni $[a, b]$ per il @thm:integral-properties, e così anche $f + \lvert f \rvert$. Vale $0 \le f + \lvert f \rvert \le 2 \lvert f \rvert$. Per la @prop:improper-comparison, $\int_a^\infty (f + \lvert f \rvert)$ converge. Allora $\int_a^b f = \int_a^b (f + \lvert f \rvert) - \int_a^b \lvert f \rvert$ ha un limite per $b \to \infty$. La disuguaglianza segue da $-\lvert f \rvert \le f \le \lvert f \rvert$ e dalla proprietà del confronto, passando al limite.
:::

::: example ex:tech-comparisons (Confronti)
1. Per $x \ge 1$, $0 \le e^{-x^2} \le e^{-x}$, poiché $x^2 \ge x$ e $\exp$ è crescente. Per l'@ex:tech-exponential-tail, $\int_1^\infty e^{-x^2} \, dx$ converge, e il suo valore è al massimo $\int_1^\infty e^{-x} \, dx = 1/e$.
2. Per $x \ge 1$, $\lvert \sin x / x^2 \rvert \le 1/x^2$. Quindi $\int_1^\infty \frac{\sin x}{x^2} \, dx$ converge assolutamente, per la parte 1 dell'@ex:tech-power-integrals con $p = 2$.
3. Per $x \ge 2$, $\ln x < x$, poiché $e^x \ge 1 + x > x$ (@prop:elem-exp-positive). Quindi $\frac{1}{\ln x} > \frac1x$, e $\int_2^\infty \frac{dx}{\ln x}$ diverge per la parte 2 della proposizione.
4. Su $(0, 1]$, $0 < \frac{e^{-x}}{\sqrt x} \le \frac{1}{\sqrt x}$, quindi $\int_0^1 \frac{e^{-x}}{\sqrt x} \, dx$ converge, e vale al massimo 2.
:::

Un integrale può convergere senza convergere assolutamente. L'@exr:tech-sin-over-x mostra questo per $\int_1^\infty \frac{\sin x}{x} \, dx$. Le aree delle gobbe di $\sin x / x$ hanno segni alterni e decrescono, come i termini di una serie alternata (@thm:alternating-series-test).

::: check chk:tech-improper
1. Calcola $\int_0^\infty x e^{-x^2} \, dx$ e $\int_0^1 \frac{dx}{\sqrt{1 - x}}$.
2. L'integrale $\int_1^\infty \frac{dx}{x^3 + x}$ converge? L'integrale $\int_0^1 \frac{dx}{x^3 + x}$ converge?
3. La convergenza di $\int_1^\infty f$ implica che $f(x) \to 0$ per $x \to \infty$? Pensa all'@exr:tech-tail-not-zero prima di rispondere.
:::
