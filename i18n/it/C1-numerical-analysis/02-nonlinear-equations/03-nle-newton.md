---
title: Il metodo di Newton
source: content/C1-numerical-analysis/02-nonlinear-equations/03-nle-newton.md
source_hash: "cf6d74c1"
translator: agent
reviewed_by: ""
---

Il [[newton-method|metodo di Newton]] $x_{n + 1} = x_n - f(x_n)/f'(x_n)$ della @def:newton-iteration su $x^3 - 2x - 5$ partendo da $x_0 = 3$ raggiunge $p$ in sei passi. L'esempio Go stampa $n$, $x_n$, $e_n$ e $e_{n + 1}/e_n^2$, e poi l'esecuzione di un secondo esempio:

```text
0 3  9.05e-01 0.3238
1 2.3599999999999999  2.65e-01 0.4633
2 2.1271967801588163  3.26e-02 0.5485
3 2.095136036933634  5.85e-04 0.5627
4 2.0945516738242675  1.92e-07 0.5645
 3.0e-04 6.8e-08 3.3e-15 -2.2e-16
```

I rapporti tendono a $f''(p)/(2 f'(p)) = 6p/(2(3p^2 - 2)) = 0.5630$. Allora $x_5$ ha errore $2.1 \cdot 10^{-14}$ e $x_6 = p$. Il passo in Go:

```go file=examples/C1/roots/newton.go region=newton
x := xs[n]
dx := f(x) / df(x)
xs = append(xs, x-dx)
if math.Abs(dx) <= tol || math.IsNaN(dx) {
    break
}
```

## Il teorema locale

Il @thm:newton-quadratic limita gli errori con $K e_n^2$. Il teorema successivo dà l'errore esatto e il suo limite.

::: theorem thm:nle-newton-local (Convergenza locale del metodo di Newton) {lean="none: the proof needs Taylor's theorem with a remainder at each step and an induction that keeps the points in the interval, and it is long"}
Sia $f$ di classe $C^2$ su $I = [p - r, p + r]$ con $f(p) = 0$, $\lvert f' \rvert \ge m > 0$ e $\lvert f'' \rvert \le M$ su $I$, e poni $K = M/(2m)$.

1. Se $x_n \in I$, allora $e_{n + 1} = \dfrac{f''(\xi_n)}{2 f'(x_n)} e_n^2$ per un opportuno $\xi_n$ compreso tra $x_n$ e $p$.
2. Se $x_0 \in I$ e $K \lvert e_0 \rvert < 1$, allora tutti gli $x_n$ appartengono a $I$, $\lvert e_{n + 1} \rvert \le K e_n^2$ e $x_n \to p$.
3. Se inoltre $e_n \ne 0$ per ogni $n$, allora $e_{n + 1}/e_n^2 \to f''(p)/(2 f'(p))$.
:::

::: proof
1. Il teorema di Taylor in $x_n$ dà $0 = f(p) = f(x_n) - f'(x_n) e_n + \tfrac12 f''(\xi_n) e_n^2$. Dividi per $f'(x_n)$ e usa $x_{n + 1} = x_n - f(x_n)/f'(x_n)$.
2. La parte 1 dà $\lvert e_{n + 1} \rvert \le K e_n^2 = (K \lvert e_n \rvert) \lvert e_n \rvert < \lvert e_n \rvert$, quindi $x_{n + 1} \in I$ e $K \lvert e_{n + 1} \rvert < K \lvert e_n \rvert$. Per induzione $K \lvert e_n \rvert \le (K \lvert e_0 \rvert)^{2^n} \to 0$.
3. $\xi_n \to p$ e $x_n \to p$, e $f''$ e $f'$ sono continue.
:::

Per $x^3 - 2x - 5$ e $r = 0.5$ si ha $m = f'(p - r) = 5.628$, $M = f''(p + r) = 15.57$ e $K = 1.383$. Allora $K r = 0.69 < 1$, quindi ogni $x_0$ in $[1.59, 2.59]$ funziona. Il punto iniziale $x_0 = 3$ è esterno, e di lui si occupa la prossima proposizione.

::: proposition prop:nle-newton-convex (Convergenza monotona) {lean="none: the proof needs Taylor's theorem with a remainder at each step and a monotone limit, and it is long"}
Sia $f$ due volte derivabile su $[a, b]$ con uno zero $p$. Sia $f'$ privo di zeri e $f''$ di segno costante ($\ge 0$ oppure $\le 0$) su $[a, b]$. Se $f' f'' \ge 0$, il metodo di Newton converge monotonicamente a $p$ da ogni $x_0 \in [p, b]$; se $f' f'' \le 0$, da ogni $x_0 \in [a, p]$.
:::

::: proof
Per $f' > 0$ e $f'' \ge 0$ questa è la @prop:num-newton-convex. Il metodo di Newton produce gli stessi punti per $-f$ che per $f$, e $-f$ cambia i segni di $f'$ e $f''$. Per $\tilde{f}(x) = f(-x)$ su $[-b, -a]$ i punti sono $-x_n$, e il segno di $f'$ cambia mentre quello di $f''$ no. Queste due trasformazioni riducono gli altri tre casi al primo.
:::

Per $x^3 - 2x - 5$ su $[2, 3]$ entrambe le derivate sono positive, quindi $x_0 = 3$ converge, dall'alto. Un caso contrario: $f(x) = x^3 - 2x + 2$ partendo da $x_0 = 0$ dà $x_1 = 1$ e $x_2 = 0$, un ciclo che non converge mai. Qui $f''$ cambia segno in 0.

## Divisione e radice quadrata

Il metodo di Newton per $f(x) = 1/x - a$ dà $x_{n + 1} = x_n (2 - a x_n)$, senza divisioni. Il residuo $r_n = 1 - a x_n$ soddisfa $r_{n + 1} = r_n^2$. Per $f(y) = 1/y^2 - a$ il passo è $y_{n + 1} = y_n (3 - a y_n^2)/2$, e $r_n = 1 - a y_n^2$ soddisfa $r_{n + 1} = (3 r_n^2 + r_n^3)/4$. Allora $\sqrt{a} = a \cdot (1/\sqrt{a})$. Per $a = 2$ partendo da $y_0 = 0.7$, quindi $r_0 = 0.02$, l'ultima riga dell'output mostra i residui da $r_1$ a $r_4$, che raggiungono il livello dell'arrotondamento in tre passi.

## Bacini di attrazione

L'insieme dei punti di partenza da cui il metodo di Newton converge a uno zero è il suo bacino di attrazione. Nel piano complesso i bacini possono avere una forma complessa, come mostra la @fig:nle-newton-basins per $z^3 = 1$.

::: figure fig:nle-newton-basins {fig=c1-nle-newton-basins width=0.6}
I bacini delle tre radici cubiche di 1 per il metodo di Newton $z \leftarrow z - (z^3 - 1)/(3 z^2)$, una tinta per radice. La figura ha la simmetria di una rotazione di $120^\circ$. Vicino a ogni linea in cui due bacini si incontrano compaiono tutte e tre le tinte a ogni scala.
:::

## Zeri multipli

In uno zero di molteplicità $m \ge 2$ si ha $f'(p) = 0$, e il @thm:nle-newton-local non si applica.

::: proposition prop:nle-multiple-root (Il metodo di Newton in uno zero multiplo)
Sia $f(x) = (x - p)^m h(x)$ con $m \ge 2$, $h$ continuamente derivabile e $h(p) \ne 0$. Allora la funzione di Newton $N$ soddisfa $(N(x) - p)/(x - p) \to (m - 1)/m$, quindi la convergenza è lineare. La funzione modificata $N_m(x) = x - m f(x)/f'(x)$ soddisfa
$$ \frac{N_m(x) - p}{(x - p)^2} \to \frac{h'(p)}{m h(p)} \qquad (x \to p) . $$
:::

::: proof
Poni $e = x - p$. Allora $f'(x) = e^{m - 1} (m h + e h')$, quindi $f/f' = e h/(m h + e h')$. Quindi
$$ N(x) - p = e \Bigl( 1 - \frac{h}{m h + e h'} \Bigr) , \qquad N_m(x) - p = \frac{e^2 h'}{m h + e h'} , $$
con $h$ e $h'$ valutate in $x$. Sia $x \to p$.
:::

::: lean prop:nle-multiple-root
:::

Prendi $f(x) = (x - 1)^3 (x + 2)$, espressa come $x^4 - x^3 - 3x^2 + 5x - 2$, partendo da $x_0 = 2$. Gli errori del metodo semplice diminuiscono di un fattore $2/3$, mentre quelli del metodo modificato soddisfano $e_{n + 1} \approx e_n^2/9$, poiché $h'(1)/(3 h(1)) = 1/9$. L'esempio Go stampa gli errori semplici per $n = 10$ e $30$, il quoziente $e_{20}/e_{19}$ e gli errori modificati:

```text
plain: 2.0e-02 5.9e-06 rate 0.6667
 7.7e-02 6.4e-04 4.5e-08 4.5e-08
```

Nessuna delle due esecuzioni raggiunge 1. Vicino allo zero $f(x) \approx 3 e^3$, mentre gli errori di arrotondamento del metodo di Horner sono dell'ordine di $u \sum \lvert a_i \rvert = 12u$ per il @thm:flp-horner-backward, quindi il valore calcolato di $f$ è solo rumore appena $\lvert e \rvert \lesssim (4u)^{1/3} = 7.6 \cdot 10^{-6}$. Uno zero di molteplicità $m$ viene trovato solo con precisione circa $u^{1/m}$; vedi la @fig:nle-multiple-root.

::: figure fig:nle-multiple-root {fig=c1-nle-multiple-root width=0.85}
Il metodo di Newton nello zero triplo di $(x - 1)^3 (x + 2)$ partendo da $x_0 = 2$. Gli errori del metodo semplice (punti) diminuiscono di un fattore $2/3$ per passo e si fermano a $4.4 \cdot 10^{-6}$, dove $f$ viene calcolato come 0. Gli errori del metodo modificato raggiungono $4.5 \cdot 10^{-8}$ in tre passi. La linea tratteggiata è $(4u)^{1/3}$.
:::

::: pitfall pit:nle-newton-unsafe
Non eseguire il metodo di Newton senza un intervallo di ricerca o un limite al numero di passi. Uno zero di $f'$ manda il punto successivo molto lontano, e un ciclo non finisce mai.
:::

::: check chk:nle-newton
1. Esegui due passi del metodo di Newton per $x^2 - 2$ partendo da $x_0 = 2$.
2. Dimostra che $1 - a x_{n + 1} = (1 - a x_n)^2$ per il passo della divisione.
3. Quale ordine ha il metodo di Newton in uno zero doppio, e come si ripristina l'ordine 2?
:::
