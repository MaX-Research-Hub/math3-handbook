---
title: Integrali con un parametro
source: content/N6-measure/06-convergence-theorems/05-mct-parameter.md
source_hash: "a279ae28"
translator: agent
reviewed_by: ""
---

Molte funzioni sono definite tramite integrali, come la funzione gamma $\Gamma(s) = \int_0^\infty x^{s - 1} e^{-x} \, dx$ di N1, oppure
$$ F(t) = \int_0^\infty e^{-tx} \, \frac{\sin x}{x} \, dx \qquad (t > 0). $$ {#eq:mct-sinc-laplace}
La @fig:mct-parameter mostra le funzioni sotto questo integrale per alcuni valori di $t$, e la funzione $F$ definita da questi integrali. La funzione $F$ è continua? Possiamo derivare sotto il segno di integrale? Entrambe le domande riguardano limiti di integrali, e la convergenza dominata dà la risposta.

::: figure fig:mct-parameter {fig=n6-mct-parameter width=0.95}
A sinistra: le funzioni $x \mapsto e^{-tx} \frac{\sin x}{x}$ per $t = 0.2, 0.5, 1$ su $(0, 12]$. Un $t$ più grande smorza le oscillazioni più rapidamente. A destra: l'integrale $F(t)$ dell'@eq:mct-sinc-laplace per $0 < t \le 4$, che la @prop:mct-sinc-laplace mostra essere $\frac{\pi}{2} - \arctan t$.
:::

In questa sezione $T$ è uno spazio metrico, come un intervallo di $\mathbb{R}$, e $f : T \times X \to \mathbb{R}$ è una funzione tale che $f(t, \cdot)$ è misurabile per ogni $t \in T$.

## Continuità

::: theorem thm:mct-parameter-continuity (Continuità di un integrale con un parametro)
Sia $t_0 \in T$. Supponi che $t \mapsto f(t, x)$ sia continua in $t_0$ per quasi ogni $x$, e che esista una funzione integrabile $g$ con $|f(t, x)| \le g(x)$ per ogni $t \in T$ e quasi ogni $x$. Allora $F(t) = \int f(t, x) \, d\mu(x)$ è definita per ogni $t$ ed è continua in $t_0$.
:::

::: proof
Ogni $f(t, \cdot)$ è integrabile, poiché $|f(t, \cdot)| \le g$. Sia $t_n \to t_0$. Allora $f(t_n, x) \to f(t_0, x)$ per quasi ogni $x$, con inviluppo $g$, quindi $F(t_n) \to F(t_0)$ per il @thm:mct-dominated. In uno spazio metrico, una funzione che conserva i limiti delle successioni è continua in $t_0$.
:::

## Derivazione

::: theorem thm:mct-parameter-derivative (Derivazione sotto il segno di integrale)
Sia $T$ un intervallo aperto e sia $f(t, \cdot)$ integrabile per ogni $t \in T$. Supponi che la derivata parziale $\partial_t f(t, x)$ esista per ogni $t \in T$ e ogni $x$, e che esista una funzione integrabile $g$ con $|\partial_t f(t, x)| \le g(x)$ per ogni $t$ e ogni $x$. Allora $F(t) = \int f(t, x) \, d\mu(x)$ è derivabile su $T$, e
$$ F'(t) = \int \partial_t f(t, x) \, d\mu(x) . $$ {#eq:mct-derivative}
:::

::: proof
Fissa $t \in T$ e sia $h_n \to 0$ con $h_n \ne 0$ e $t + h_n \in T$. I rapporti incrementali
$$ q_n(x) = \frac{f(t + h_n, x) - f(t, x)}{h_n} $$
sono misurabili e tendono a $\partial_t f(t, x)$, che risulta quindi misurabile per il @thm:mfn-limits. Per il teorema di Lagrange (@thm:mean-value), $q_n(x) = \partial_t f(c, x)$ per un opportuno $c$ compreso tra $t$ e $t + h_n$, quindi $|q_n| \le g$. Per il @thm:mct-dominated,
$$ \frac{F(t + h_n) - F(t)}{h_n} = \int q_n \, d\mu \to \int \partial_t f(t, x) \, d\mu(x) . $$
Questo vale per ogni successione $h_n \to 0$, quindi $F'(t)$ esiste ed è data dall'@eq:mct-derivative.
:::

L'inviluppo serve soltanto vicino a ogni punto. Se per ogni $t_0 \in T$ esistono un intervallo aperto $J \ni t_0$ contenuto in $T$ e una funzione integrabile $g_J$ con $|\partial_t f| \le g_J$ su $J \times X$, applica il teorema a ogni $J$.

## L'integrale di $e^{-tx} \sin x / x$

::: proposition prop:mct-sinc-laplace
Per ogni $t > 0$, la funzione $F$ dell'@eq:mct-sinc-laplace è
$$ F(t) = \frac{\pi}{2} - \arctan t . $$
:::

::: proof
Sia $f(t, x) = e^{-tx} \frac{\sin x}{x}$ per $x > 0$. Poiché $|\sin x| \le x$, si ha $|f(t, x)| \le e^{-tx}$, quindi $F(t)$ è definita e $|F(t)| \le \int_0^\infty e^{-tx} \, dx = \frac1t$. La derivata parziale è $\partial_t f(t, x) = -e^{-tx} \sin x$. Sull'intervallo $J = (\delta, \infty)$ con $\delta > 0$ ha come inviluppo $e^{-\delta x}$, che è integrabile. Per il @thm:mct-parameter-derivative, per $t > 0$,
$$ F'(t) = -\int_0^\infty e^{-tx} \sin x \, dx = -\frac{1}{1 + t^2} , $$
dove l'ultimo integrale si ottiene con due integrazioni per parti. Quindi $F(t) = C - \arctan t$ per una costante $C$. Al crescere di $t$ verso $\infty$, $|F(t)| \le \frac1t \to 0$ e $\arctan t \to \frac{\pi}{2}$, quindi $C = \frac{\pi}{2}$.
:::

Quando $t \to 0$, $F(t) \to \frac{\pi}{2}$. La funzione $\frac{\sin x}{x}$ non è integrabile secondo Lebesgue su $(0, \infty)$ (@prop:lint-sinc), quindi nessun inviluppo funziona vicino a $t = 0$. Ma l'@exr:mct-sinc-limit mostra che $F(t)$ tende all'integrale improprio di Riemann $\int_0^\infty \frac{\sin x}{x} \, dx$, che dunque vale $\frac{\pi}{2}$.

## La funzione gamma

::: example ex:mct-gamma
La funzione gamma è derivabile su $(0, \infty)$, con
$$ \Gamma'(s) = \int_0^\infty x^{s - 1} \ln x \, e^{-x} \, dx . $$
Sia $0 < a < b$. Per $s \in (a, b)$ e $x > 0$ si ha $x^{s - 1} \le x^{a - 1} + x^{b - 1}$, poiché $x^{s - 1} \le x^{a - 1}$ per $x \le 1$ e $x^{s - 1} \le x^{b - 1}$ per $x \ge 1$. Quindi $\partial_s (x^{s - 1} e^{-x}) = x^{s - 1} \ln x \, e^{-x}$ ha come inviluppo
$$ g(x) = (x^{a - 1} + x^{b - 1}) \, |\ln x| \, e^{-x} . $$
Vicino a $0$, $|\ln x| \le C_\varepsilon x^{-\varepsilon}$ per ogni $\varepsilon > 0$, e con $\varepsilon = \frac{a}{2}$ la funzione $g$ è al più una costante per $x^{a/2 - 1}$, che è integrabile su $(0, 1]$. Vicino a $\infty$, $e^{-x}$ vince ogni potenza e ogni logaritmo. Quindi $g$ è integrabile e il @thm:mct-parameter-derivative si applica su $(a, b)$.
:::

::: check chk:mct-parameter
1. Sia $F(t) = \int_0^1 e^{tx} \, dx$. Calcola $F'(0)$ con l'@eq:mct-derivative e verifica il risultato con $F(t) = \frac{e^t - 1}{t}$.
2. Nella dimostrazione della @prop:mct-sinc-laplace, perché l'inviluppo $e^{-\delta x}$ non funziona su tutto $(0, \infty)$?
3. Sia $f(t, x) = \mathbf{1}_{[0, t]}(x)$ su $[0, 1]$. La funzione $F(t) = \int_0^1 f(t, x) \, dx$ è continua? Il @thm:mct-parameter-continuity si applica in $t_0 = \frac12$?
:::
