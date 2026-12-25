---
title: Il resto
source: content/N1-calculus/09-taylor/02-tay-remainder.md
source_hash: "1277d90c"
translator: agent
reviewed_by: ""
---

Per $n = 0$ il polinomio $T_0$ è la costante $f(a)$, e il teorema di Lagrange dà $R_0(x) = f(x) - f(a) = f'(\xi)(x - a)$ per un opportuno $\xi$ compreso tra $a$ e $x$. Il teorema di Taylor estende questo risultato a ogni $n$: il resto ha l'aspetto del termine successivo del polinomio, con la derivata valutata in un punto incognito $\xi$.

::: theorem thm:taylor-lagrange (Teorema di Taylor con il resto di Lagrange)
Sia $f$ derivabile $n + 1$ volte su un intervallo aperto $I$, e siano $a, x \in I$ con $x \ne a$. Allora esiste un $\xi$ strettamente compreso tra $a$ e $x$ tale che
$$ f(x) = T_n(x) + \frac{f^{(n+1)}(\xi)}{(n+1)!} (x - a)^{n+1} . $$ {#eq:tay-lagrange}
:::

::: lean thm:taylor-lagrange
:::

::: theorem thm:taylor-cauchy (Teorema di Taylor con il resto di Cauchy)
Nelle ipotesi del @thm:taylor-lagrange esiste un $\xi$ strettamente compreso tra $a$ e $x$ tale che
$$ R_n(x) = \frac{f^{(n+1)}(\xi)}{n!} (x - \xi)^n (x - a) . $$ {#eq:tay-cauchy}
:::

::: proof
Fissiamo $x$ e sia $J$ l'intervallo chiuso di estremi $a$ e $x$. Per $t \in J$ poniamo
$$ F(t) = f(x) - \sum_{k=0}^{n} \frac{f^{(k)}(t)}{k!} (x - t)^k . $$
Questa è la formula del resto in $x$ del polinomio di Taylor nel punto variabile $t$. Quindi $F(a) = R_n(x)$ e $F(x) = f(x) - f(x) = 0$. Ogni $f^{(k)}$ con $k \le n$ è derivabile su $I$. Per la regola del prodotto e la regola della catena, il termine con $k \ge 1$ ha derivata
$$ \frac{f^{(k+1)}(t)}{k!} (x - t)^k - \frac{f^{(k)}(t)}{(k-1)!} (x - t)^{k-1} , $$
mentre il termine con $k = 0$ ha derivata $f'(t)$. Nella somma su $k$, la seconda parte di ogni termine annulla la prima parte del termine che lo precede. Rimane solo la prima parte dell'ultimo termine, e
$$ F'(t) = -\frac{f^{(n+1)}(t)}{n!} (x - t)^n . $$ {#eq:tay-f-prime}
Ora sia $G$ continua su $J$ e derivabile nei punti interni, con $G' \ne 0$ in tali punti. Per il @thm:cauchy-mean-value applicato a $J$ esiste un punto interno $\xi$ di $J$ tale che $\big(F(x) - F(a)\big) G'(\xi) = \big(G(x) - G(a)\big) F'(\xi)$, cioè
$$ R_n(x)\, G'(\xi) = \big(G(x) - G(a)\big) \frac{f^{(n+1)}(\xi)}{n!} (x - \xi)^n . $$
Per il @thm:taylor-lagrange poniamo $G(t) = (x - t)^{n+1}$. Allora $G'(\xi) = -(n + 1)(x - \xi)^n \ne 0$ e $G(x) - G(a) = -(x - a)^{n+1}$. Dividendo per $G'(\xi)$ si ottiene l'@eq:tay-lagrange. Per il @thm:taylor-cauchy poniamo $G(t) = t$. Allora $G' = 1$ e $G(x) - G(a) = x - a$, e si ottiene l'@eq:tay-cauchy.
:::

Le due forme sono due modi di scrivere lo stesso numero $R_n(x)$, con punti $\xi$ diversi. La forma di Lagrange è quella più usata. La forma di Cauchy dà stime migliori in alcuni casi, come nell'@exr:tay-log-series. Per $n = 0$ entrambe coincidono con il teorema di Lagrange.

Il teorema non dice dove si trova $\xi$, quindi in pratica si usa una stima di $f^{(n+1)}$ tra $a$ e $x$.

::: corollary cor:tay-bound (La stima dell'errore)
Nelle ipotesi del @thm:taylor-lagrange, supponi che $|f^{(n+1)}(t)| \le M$ per ogni $t$ compreso tra $a$ e $x$. Allora
$$ |f(x) - T_n(x)| \le \frac{M}{(n+1)!} |x - a|^{n+1} . $$ {#eq:tay-bound}
:::

La stima ha due fattori che la rendono piccola: la potenza $|x - a|^{n+1}$ quando $x$ è vicino ad $a$, e il fattoriale $(n+1)!$ quando $n$ è grande. Il numero $M$ può crescere con $n$, e allora deve essere il fattoriale ad avere la meglio.

::: example ex:tay-exp-remainder (Il resto dell'esponenziale)
Per $\exp$ in 0, il @thm:taylor-lagrange dà
$$ \exp(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!} + \frac{\exp(\xi)}{(n+1)!} x^{n+1} $$
con $\xi$ compreso tra 0 e $x$. Poiché $\exp > 0$, il resto è positivo per $x > 0$. Quindi $\exp(x) > 1 + x + \dots + x^n/n!$ per ogni $x > 0$ e ogni $n$, e in particolare $\exp(x) > x^n/n!$. La @sec:tay-flat usa questo fatto. Per ogni $x$ fissato abbiamo $|\exp(\xi)| \le \exp(|x|)$ per la monotonia di $\exp$, e $|x|^{n+1}/(n+1)! \to 0$ come nell'@ex:ser-ratio. Quindi il resto tende a 0 per $n \to \infty$, e
$$ \exp(x) = \sum_{k=0}^{\infty} \frac{x^k}{k!} \quad \text{per ogni reale } x . $$
Per $x = 1$ si ottiene $e = \sum_{k \ge 0} 1/k!$, la serie del Capitolo 4. Il Capitolo 16 dimostra le proprietà di $\exp$ usate in questo ragionamento.
:::

Allo stesso modo, tutte le derivate di $\sin$ e $\cos$ sono limitate in modulo per 1, quindi i loro resti in 0 sono al massimo $|x|^{n+1}/(n+1)!$. Perciò i polinomi di Taylor dell'@ex:tay-exp-sin convergono a $\sin x$ e $\cos x$ per ogni $x$.

::: check chk:tay-remainder
1. Scrivi l'@eq:tay-lagrange per $f(x) = 1/(1 - x)$ in $a = 0$ con $n = 1$ e confrontalo con il resto esatto dell'@ex:tay-polynomials.
2. Stima l'errore di $T_3$ di $\sin$ in 0 su $[-1, 1]$. Usa il fatto che $T_3 = T_4$.
3. Che cosa afferma il @thm:taylor-lagrange per un polinomio $f$ di grado $n$?
:::
