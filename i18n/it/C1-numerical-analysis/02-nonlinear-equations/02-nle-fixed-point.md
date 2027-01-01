---
title: Iterazione di punto fisso
source: content/C1-numerical-analysis/02-nonlinear-equations/02-nle-fixed-point.md
source_hash: "dc3410ad"
translator: agent
reviewed_by: ""
---

L'equazione $x = \cos x$ ha uno zero $p = 0.7390851332151607$. L'iterazione $x_{n + 1} = \cos x_n$ a partire da $x_0 = 1$ richiede 87 passi per raggiungere $p$ in doppia precisione. L'iterazione di $N(x) = x - (x - \cos x)/(1 + \sin x)$ dista da $p$ meno di $3 \cdot 10^{-5}$ dopo tre passi. Questa sezione spiega la differenza con le derivate della funzione in $p$, e accelera l'iterazione lenta.

## L'ordine di un'iterazione di punto fisso

Sia $g$ una funzione da un intervallo in se stesso. Per il @thm:contraction-fixed-point una [[contraction|contrazione]] ha un unico [[fixed-point|punto fisso]] $p = g(p)$, e $x_{n + 1} = g(x_n)$ converge a $p$. Per il @cor:num-local-fixed-point la convergenza è lineare con $e_{n + 1}/e_n \to g'(p)$ quando $0 < \lvert g'(p) \rvert < 1$. Per $g = \cos$ il tasso è $-\sin p = -0.6736$, quindi gli errori cambiano segno a ogni passo, come mostra la ragnatela a sinistra della @fig:nle-cobweb-orders. La definizione seguente introduce le velocità comprese tra la convergenza lineare e quella quadratica.

::: figure fig:nle-cobweb-orders {fig=c1-nle-cobweb-orders width=0.9}
Ragnatele per $x = \cos x$. Nel primo riquadro: $g = \cos$ con $x_0 = 1$, con $g'(p) = -0.6736$; la ragnatela gira a spirale verso l'interno. Nel secondo: la funzione di Newton $N$ con $x_0 = 0$, che è piatta in $p$, per cui il terzo punto è entro $2.8 \cdot 10^{-5}$ da $p$.
:::

::: definition def:nle-superlinear (Convergenza superlineare)
Sia $x_n \to p$ con $e_n = x_n - p \ne 0$. La successione ha **convergenza superlineare** se $e_{n + 1}/e_n \to 0$. Se $q \ge 1$ e
$$ \lim_{n \to \infty} \frac{\lvert e_{n + 1} \rvert}{\lvert e_n \rvert^q} = \lambda \quad \text{con} \quad 0 < \lambda < \infty , $$ {#eq:nle-aec}
allora $\lambda$ è la **costante asintotica dell'errore** di ordine $q$; per $q = 1$ chiediamo $\lambda < 1$.
:::

::: lean def:nle-superlinear
:::

Un ordine $q > 1$ in questo senso dà convergenza superlineare. La costante $\lambda$ stabilisce quante cifre si guadagnano per $n$ grande, mentre la costante $C$ della @def:order-of-convergence vale per ogni $n \ge N$. Un caso contrario: $e_n = 1/n!$ converge superlinearmente, ma $\lvert e_{n + 1} \rvert / \lvert e_n \rvert^q \to \infty$ per ogni $q > 1$, quindi nessun ordine superiore a 1 ha una costante finita.

::: theorem thm:nle-fixed-point-order (L'ordine di un'iterazione di punto fisso) {lean="none: the proof needs Taylor's theorem with a remainder at each step and a limit of the error ratios, and it is long"}
Sia $q \ge 2$, sia $g$ $q$ volte continuamente derivabile vicino a un punto fisso $p$ e sia
$$ g'(p) = \dots = g^{(q - 1)}(p) = 0 \ne g^{(q)}(p) . $$
Allora per $x_0$ abbastanza vicino a $p$ l'iterazione converge a $p$ e, se $e_n \ne 0$ per ogni $n$,
$$ \frac{e_{n + 1}}{e_n^q} \to \frac{g^{(q)}(p)}{q!} . $$ {#eq:nle-fp-order}
:::

::: proof
Poiché $g'(p) = 0$, il @cor:num-local-fixed-point fornisce un intorno di $p$ dal quale l'iterazione converge. Il teorema di Taylor con il resto di Lagrange dà un $\xi_n$ compreso tra $x_n$ e $p$ tale che
$$ e_{n + 1} = g(x_n) - g(p) = \frac{g^{(q)}(\xi_n)}{q!} e_n^q , $$
dato che i termini di ordine da 1 a $q - 1$ si annullano. Poiché $\xi_n \to p$ e $g^{(q)}$ è continua, il rapporto tende all'@eq:nle-fp-order.
:::

Per la funzione di Newton $N(x) = x - f(x)/f'(x)$, la regola di derivazione del quoziente dà $N'(x) = f(x) f''(x)/f'(x)^2$, quindi $N'(p) = 0$ in uno zero semplice: l'ordine è almeno 2. La funzione Go `FixedPoint` esegue $x = \cos x$ e la prima riga del suo output, qui sotto, riporta i passi, l'ultimo errore e il tasso $e_{n + 1}/e_n$.

## Il processo di Aitken

Se $e_{n + 1} = C e_n$ esattamente, allora $x_n = p + c C^n$ e tre termini determinano $p$. Con $\Delta x_n = x_{n + 1} - x_n$ e $\Delta^2 x_n = x_{n + 2} - 2 x_{n + 1} + x_n$, il **processo Δ² di Aitken** sostituisce a $x_n$
$$ \hat{x}_n = x_n - \frac{(\Delta x_n)^2}{\Delta^2 x_n} . $$ {#eq:nle-aitken}
Per $x_n = p + c C^n$ ottieni $\Delta x_n = c C^n (C - 1)$ e $\Delta^2 x_n = c C^n (C - 1)^2$, quindi $\hat{x}_n = p$.

::: proposition prop:nle-aitken (Il processo di Aitken accelera)
Sia $e_{n + 1} = (C + \delta_n) e_n$ con $\lvert C \rvert < 1$, $\delta_n \to 0$ e $e_n \ne 0$. Allora $\hat{x}_n$ è definito per $n$ abbastanza grande e $(\hat{x}_n - p)/e_n \to 0$.
:::

::: proof
Vale $\Delta x_n = (C - 1 + \delta_n) e_n$ e
$$ \Delta^2 x_n = e_n \bigl( (C + \delta_{n + 1})(C + \delta_n) - 2 (C + \delta_n) + 1 \bigr) = e_n \bigl( (C - 1)^2 + \varepsilon_n \bigr) $$
con $\varepsilon_n \to 0$. Poiché $C \ne 1$, si ha $\Delta^2 x_n \ne 0$ per $n$ abbastanza grande, e
$$ \frac{\hat{x}_n - p}{e_n} = 1 - \frac{(C - 1 + \delta_n)^2}{(C - 1)^2 + \varepsilon_n} \to 1 - 1 = 0 . $$
:::

::: lean prop:nle-aitken
:::

In Go, con `d1` e `d2` per $\Delta x_n$ e $\Delta^2 x_n$:

```go file=examples/C1/roots/fixed.go region=aitken
d1 := x[n+1] - x[n]
d2 := x[n+2] - 2*x[n+1] + x[n]
if d2 == 0 {
    return y
}
y = append(y, x[n]-d1*d1/d2)
```

## Il metodo di Steffensen

Il processo di Aitken guarda una successione già conclusa. Il **metodo di Steffensen** riavvia l'iterazione da ciascun valore di Aitken: da $x_n$ calcola $y = g(x_n)$ e $z = g(y)$ e prende
$$ x_{n + 1} = S(x_n) , \qquad S(x) = x - \frac{(g(x) - x)^2}{g(g(x)) - 2 g(x) + x} . $$ {#eq:nle-steffensen}

```go file=examples/C1/roots/fixed.go region=steffensen
x := xs[n]
y := g(x)
z := g(y)
d := z - 2*y + x
if d == 0 {
    return xs
}
xn := x - (y-x)*(y-x)/d
```

::: theorem thm:nle-steffensen (Il metodo di Steffensen ha ordine 2) {lean="none: the proof needs Taylor's theorem with a remainder for g at two points and a limit as x tends to p, and it is long"}
Sia $g$ di classe $C^2$ vicino a un punto fisso $p$ con $\lambda = g'(p) \ne 1$. Allora per $x$ vicino a $p$, $x \ne p$, il denominatore dell'@eq:nle-steffensen non è 0 e
$$ \frac{S(x) - p}{(x - p)^2} \to \frac{\lambda \, g''(p)}{2 (\lambda - 1)} \qquad (x \to p) . $$
:::

::: proof
Poni $h = x - p$, $a = g(x) - p$ e $b = g(g(x)) - p$. Un calcolo breve dà
$$ S(x) - p = \frac{h b - a^2}{b - 2a + h} . $$
Con $c = g''(p)/2$, il teorema di Taylor dà $a = \lambda h + c h^2 + o(h^2)$ e $b = \lambda a + c a^2 + o(a^2) = \lambda^2 h + c (\lambda + \lambda^2) h^2 + o(h^2)$. Quindi $h b - a^2 = c \lambda (\lambda - 1) h^3 + o(h^3)$ e $b - 2a + h = (\lambda - 1)^2 h + o(h)$, che non è 0 per $h \ne 0$ abbastanza piccolo. Basta dividere.
:::

Il teorema richiede solo che $g'(p) \ne 1$, quindi il metodo di Steffensen converge anche vicino a un punto fisso repulsivo, con $\lvert g'(p) \rvert > 1$. Ogni passo costa due valori di $g$ e nessuna derivata. Per $g = \cos$ la costante è $-0.1487$ e gli errori dopo 2, 4 e 6 valutazioni sono $-1.1 \cdot 10^{-2}$, $-1.8 \cdot 10^{-5}$ e $-4.9 \cdot 10^{-11}$. L'esempio Go stampa gli errori di $x_n$ e $\hat{x}_n$, poi quelli del metodo di Steffensen:

```text
87 steps, error -3.3e-16, rate -0.6736, -sin p = -0.6736
n =  0: x_n  2.61e-01  Aitken -1.11e-02
n =  5: x_n -3.77e-02  Aitken -2.09e-04
n = 10: x_n  5.15e-03  Aitken -3.96e-06
n = 20: x_n  9.93e-05  Aitken -1.47e-09
 2.6e-01 -1.1e-02 -1.8e-05 -4.9e-11 0.0e+00
```

La @fig:nle-aitken riporta le tre successioni in funzione del numero di valori di $g$.

::: figure fig:nle-aitken {fig=c1-nle-aitken width=0.85}
Gli errori per $x = \cos x$ in funzione del numero di valutazioni di $\cos$: iterazione di punto fisso (linea continua), valori di Aitken (linea tratteggiata) e metodo di Steffensen (linea punteggiata). Per $n = 20$ l'errore di Aitken è $1.5 \cdot 10^{-5}$ volte l'errore di $x_{20}$. Il metodo di Steffensen raggiunge $p$ dopo 8 valori.
:::

::: pitfall pit:nle-aitken-noise
Non applicare l'@eq:nle-aitken ai termini di una successione già arrivata a convergenza. Allora $\Delta^2 x_n$ è una differenza di errori di arrotondamento e $\hat{x}_n$ può essere lontano da $p$; il codice Go restituisce il risultato quando $\Delta^2 x_n = 0$.
:::

::: check chk:nle-fixed-point
1. L'equazione $x^2 = 2$ si scrive nella forma di punto fisso $x = 2/x$. Calcola $g'(\sqrt{2})$ e descrivi l'iterazione da $x_0 = 1$.
2. Applica l'@eq:nle-aitken a $1, 1/2, 1/4$.
3. Perché il metodo di Steffensen non richiede derivate, pur avendo lo stesso ordine del metodo di Newton?
:::
