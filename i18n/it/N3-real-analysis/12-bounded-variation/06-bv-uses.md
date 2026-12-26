---
title: Applicazioni dell'integrale
source: content/N3-real-analysis/12-bounded-variation/06-bv-uses.md
source_hash: "f073ae84"
translator: agent
reviewed_by: ""
---

Questa sezione usa l'integrale di Riemann-Stieltjes in tre modi. Esprime la media di una grandezza casuale come un unico integrale, qualunque sia la sua distribuzione. Trasforma le somme in integrali per parti. Infine dimostra un secondo teorema del valor medio, che dà una stima degli integrali oscillanti.

## Medie di grandezze casuali

In probabilità, una grandezza casuale $X$ ha funzione di distribuzione $F(x) = \Pr(X \le x)$. La funzione $F$ è crescente, è continua a destra e salta di $\Pr(X = x)$ in ogni $x$ con $\Pr(X = x) > 0$. Supponiamo che $X$ assuma valori in $[a, b]$ e scegliamo $a' < a$, in modo che $F(a') = 0$ e che un eventuale salto in $a$ sia interno all'intervallo. La media di una funzione $g(X)$ è
$$ \mathrm{E}\, g(X) = \int_{a'}^{b} g(x) \, dF(x) , $$ {#eq:bv-mean}
per $g$ continua. La somma $\sum g(t_i) \Delta F_i$ assegna a un valore vicino a $t_i$ il peso $\Pr(x_{i-1} < X \le x_i)$ che $X$ cada in quel pezzo: è proprio il significato di una media.

I due casi dei libri di probabilità sono i due casi della @sec:bv-stieltjes. Se $X$ assume i valori $y_1, \dots, y_k$ con probabilità $q_1, \dots, q_k$, allora $F$ è una funzione a gradini e la @prop:bv-step-integrator dà $\mathrm{E}\, g(X) = \sum_j g(y_j) q_j$. Se $F$ ha derivata continua $\rho$, la densità di $X$, allora la @prop:bv-smooth-integrator dà $\mathrm{E}\, g(X) = \int g(x) \rho(x) \, dx$. Un unico integrale comprende entrambi i casi e i casi misti.

::: example ex:bv-mixed-distribution (Una distribuzione mista)
Lanciamo una moneta equilibrata. Se esce testa poniamo $X = 0$ e se esce croce $X$ è un punto di $[0, 1]$ scelto a caso con densità uniforme. Allora $F(x) = 0$ per $x < 0$, $F(x) = \frac12 (1 + x)$ per $0 \le x < 1$ e $F(x) = 1$ per $x \ge 1$ (@fig:bv-distribution). Su $[-1, 1]$ l'integratore $F$ è la somma della funzione a gradini $\frac12 \mathbb{1}_{[0, 1]}$ e della funzione $\frac12 \max(0, x)$. Questa seconda funzione non è liscia in $0$, quindi dividiamo lì l'intervallo con la @prop:bv-rs-additive. Con la parte a gradini otteniamo
$$ \mathrm{E}\, X = \int_{-1}^{1} x \, dF = 0 \cdot \tfrac12 + \int_0^1 x \cdot \tfrac12 \, dx = \tfrac14 , \qquad \mathrm{E}\, X^2 = \int_0^1 x^2 \cdot \tfrac12 \, dx = \tfrac16 . $$
:::

::: figure fig:bv-distribution {fig=n3-bv-distribution width=0.7}
La funzione di distribuzione $F$ dell'@ex:bv-mixed-distribution. Salta di $\frac12$ in $0$, la probabilità di testa, poi cresce con pendenza $\frac12$ fino a $1$ in $x = 1$. Il punto pieno mostra che $F$ è continua a destra.
:::

Il programma `stieltjes` dell'@alg:bv-rs-sum calcola le somme per $\mathrm{E}\, X$ e $\mathrm{E}\, X^2$ con $30000$ pezzi uguali su $[-1, 2]$. Con punti scelti a sinistra, al centro e a destra di ogni pezzo, le somme distano meno di $10^{-4}$ da $\frac14$ e $\frac16$ (@exr:bv-compute).

## Somma per parti

La somma per parti di Abel è l'integrazione per parti con un integratore a gradini.

::: proposition prop:bv-abel-summation (Formula di somma per parti di Abel)
Siano $a_1, a_2, \dots$ numeri reali, sia $A(x) = \sum_{n \le x} a_n$ e sia $f$ con derivata continua su $[1, N]$. Allora
$$ \sum_{n = 1}^{N} a_n f(n) = A(N) f(N) - \int_1^N A(x) f'(x) \, dx . $$ {#eq:bv-abel}
:::

::: proof
La funzione $A$ è una funzione a gradini su $[1, N]$ con salto $a_n$ in ogni intero $n \ge 2$. Per la @prop:bv-step-integrator, $\int_1^N f \, dA = \sum_{n = 2}^{N} a_n f(n)$, poiché la convenzione $A(1^-) = A(1)$ elimina il salto in $1$. Per il @thm:bv-parts e $A(1) = a_1$,
$$ \sum_{n = 2}^{N} a_n f(n) = A(N) f(N) - a_1 f(1) - \int_1^N A \, df . $$
La funzione a gradini $A$ è integrabile secondo Riemann, quindi la @prop:bv-smooth-integrator dà $\int_1^N A \, df = \int_1^N A f' \, dx$. Aggiungiamo $a_1 f(1)$ a entrambi i membri.
:::

::: lean prop:bv-abel-summation
:::

::: example ex:bv-harmonic (Numeri armonici)
Prendiamo $a_n = 1$ e $f(x) = 1/x$. Allora $A(x) = \lfloor x \rfloor$ e, con $\{x\} = x - \lfloor x \rfloor$, l'@eq:bv-abel dà
$$ H_N = \sum_{n = 1}^{N} \frac1n = 1 + \int_1^N \frac{\lfloor x \rfloor}{x^2} \, dx = 1 + \ln N - \int_1^N \frac{\{x\}}{x^2} \, dx . $$
Poiché $0 \le \{x\}/x^2 \le 1/x^2$, l'ultimo integrale cresce verso un limite per $N \to \infty$ e la coda oltre $N$ è al più $\int_N^\infty x^{-2} \, dx = 1/N$. Quindi
$$ 0 \le H_N - \ln N - \gamma \le \frac1N , \qquad \gamma = 1 - \int_1^\infty \frac{\{x\}}{x^2} \, dx . $$
Questa è la costante di Eulero del @cor:euler-constant, ora con una formula e una stima dell'errore. I calcoli danno $H_{10} - \ln 10 = 0.6264$ e $\gamma = 0.5772$, e la differenza $0.0492$ è inferiore a $\frac1{10}$.
:::

## Il secondo teorema del valor medio

N1 ha dimostrato che $\int_a^b f g = f(\xi) \int_a^b g$ per $f$ continua e $g \ge 0$ (@prop:ri-weighted-mean-value). Il secondo teorema del valor medio elimina la condizione di segno su $g$ e chiede invece che $f$ sia monotona.

::: proposition prop:bv-second-mean-value (Secondo teorema del valor medio)
Sia $f$ monotona su $[a, b]$ e sia $g$ continua. Allora esiste $\xi \in [a, b]$ tale che
$$ \int_a^b f g \, dx = f(a) \int_a^\xi g \, dx + f(b) \int_\xi^b g \, dx . $$ {#eq:bv-second-mean-value}
:::

::: proof
Supponiamo prima che $f$ sia crescente e poniamo $G(x) = \int_a^x g$, che ha derivata continua $g$ (@cor:ftc-continuous). La funzione $f$ è integrabile per il @thm:monotone-integrable, quindi la @prop:bv-smooth-integrator e il @thm:bv-parts danno
$$ \int_a^b f g \, dx = \int_a^b f \, dG = f(b) G(b) - \int_a^b G \, df . $$
Per il punto 3 della @prop:bv-rs-bound esiste $\xi$ con $\int_a^b G \, df = G(\xi) (f(b) - f(a))$. Allora il secondo membro è $f(a) G(\xi) + f(b) (G(b) - G(\xi))$, cioè l'@eq:bv-second-mean-value. Per $f$ decrescente applichiamo il risultato a $-f$ e moltiplichiamo per $-1$.
:::

Per esempio, sia $1 \le a < b$. La funzione $1/x$ è decrescente e ogni integrale di $\sin$ su un intervallo appartiene a $[-2, 2]$. Quindi
$$ \Big| \int_a^b \frac{\sin x}{x} \, dx \Big| = \Big| \frac1a \int_a^\xi \sin x \, dx + \frac1b \int_\xi^b \sin x \, dx \Big| \le \frac{2}{a} + \frac{2}{b} \le \frac{4}{a} . $$
La maggiorante tende a $0$ per $a \to \infty$, quindi l'integrale improprio $\int_1^\infty \sin(x)/x \, dx$ converge per il criterio di Cauchy, benché $\int_1^\infty |\sin(x)|/x \, dx$ diverga.

::: check chk:bv-uses
1. Un dado mostra $1, \dots, 6$ con probabilità uguali. Scrivi la sua funzione di distribuzione $F$ e calcola $\int_0^6 x \, dF$.
2. Usa l'@eq:bv-abel con $a_n = (-1)^{n+1}$ per dimostrare che $\sum_{n = 1}^{N} (-1)^{n+1}/n$ differisce da $\int_1^N A(x)/x^2 \, dx$ al più di $1/N$, dove $A(x)$ vale $1$ o $0$.
3. Verifica l'@eq:bv-second-mean-value per $f(x) = x$ e $g = 1$ su $[0, 1]$ e trova $\xi$.
:::
