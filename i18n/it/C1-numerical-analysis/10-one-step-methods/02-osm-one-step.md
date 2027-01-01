---
title: Metodi a un passo
source: content/C1-numerical-analysis/10-one-step-methods/02-osm-one-step.md
source_hash: "8d3ebddb"
translator: agent
reviewed_by: ""
---

[[euler-method|Il metodo di Eulero]] (@def:euler-method) segue la pendenza nel punto corrente: $y_{n + 1} = y_n + h f(t_n, y_n)$. Il metodo di Heun (@alg:heun-method) esegue prima un passo di Eulero e poi avanza con la media di due pendenze. Entrambi calcolano $y_{n + 1}$ solo da $t_n$, $y_n$ e $h$. Questa è la forma comune di tutti i metodi di questo capitolo.

## La forma generale

::: definition def:osm-one-step (Metodo a un passo)
Sia $h > 0$ e $t_n = t_0 + nh$. Un **metodo a un passo** per l'@eq:osm-ivp calcola $y_1, y_2, \dots$ da $y_0$ mediante
$$ y_{n + 1} = y_n + h \, \Phi(t_n, y_n; h) , $$ {#eq:osm-one-step}
con una [funzione incremento]{.idx} $\Phi : [t_0, T] \times \mathbb{R}^{n} \times (0, h_0] \to \mathbb{R}^{n}$ costruita a partire da $f$. Il valore $y_n$ è l'approssimazione di $y(t_n)$.
:::

::: lean def:osm-one-step
:::

Per il metodo di Eulero $\Phi(t, y; h) = f(t, y)$. Per il metodo di Heun
$$ \Phi(t, y; h) = \tfrac{1}{2} \big( f(t, y) + f(t + h, y + h f(t, y)) \big) . $$
Il programma esegue passi con un metodo qualsiasi di questo tipo. Calcola $t_n$ come $t_0 + nh$ e non sommando $h$ a ogni passo, così che gli errori di arrotondamento in $t$ non si accumulino.

```go file=examples/C1/ode/ode.go region=solve
t := t0 + float64(k)*h // t_k = t_0 + k h, not a running sum
ys = append(ys, step(f, t, ys[k], h))
```

```go file=examples/C1/ode/ode.go region=euler
return axpy(y, h, f(t, y)) // y_{n+1} = y_n + h f(t_n, y_n)
```

## Errore locale e globale

L'errore di un metodo ha due componenti, come N1 ha visto per il metodo di Eulero. Ogni passo introduce un nuovo errore, perché il passo non segue esattamente la soluzione. E ogni passo trasporta gli errori precedenti, perché parte da $y_n$ e non da $y(t_n)$. La prima componente si misura sostituendo la soluzione nel metodo.

::: definition def:osm-local-error (Errore di troncamento locale)
Sia $y$ la soluzione dell'@eq:osm-ivp. L'**errore di troncamento locale** del metodo @eq:osm-one-step al passo $n + 1$ è
$$ \tau_{n + 1} = y(t_{n + 1}) - y(t_n) - h \, \Phi(t_n, y(t_n); h) . $$ {#eq:osm-local-error}
L'**errore globale** al passo $n$ è $e_n = y(t_n) - y_n$.
:::

::: lean def:osm-local-error
:::

Per il metodo di Eulero, il teorema di Taylor dà $\tau_{n + 1} = \frac{1}{2} h^{2} y''(\xi)$ nel caso scalare, come nella dimostrazione della @prop:euler-method-error. Per un sistema la stessa cosa vale per ogni componente, con il proprio punto $\xi$, quindi $\lvert \tau_{n + 1} \rvert \le \frac{1}{2} h^{2} \max \lvert y'' \rvert$ nella norma del massimo.

La @fig:osm-local-global mostra come le due componenti si combinano per il metodo di Eulero su $y' = y$ con quattro passi di $h = 0.25$. Per ogni punto $(t_n, y_n)$ passa una soluzione dell'equazione, $y_n e^{t - t_n}$. Il passo da $y_n$ si scosta da questa soluzione dell'errore locale $y_n (e^{h} - 1 - h)$. La soluzione che passa per il nuovo punto trasporta poi questo salto fino a $t = 1$, e il salto cresce di un fattore $e^{1 - t_{n + 1}}$ lungo il cammino. I quattro salti trasportati sono $0.072$, $0.070$, $0.068$ e $0.066$, e la loro somma è l'errore globale $e - 1.25^{4} = 0.277$.

::: figure fig:osm-local-global {fig=c1-osm-local-global width=0.8}
Metodo di Eulero per $y' = y$, $y(0) = 1$ con $h = 0.25$. Per ogni punto di Eulero passa la soluzione dell'equazione a partire da quel punto (grigio). In $t_{n + 1}$ il punto di Eulero si trova sotto di essa dell'errore locale, e la curva grigia trasporta questo salto fino a $t = 1$. L'errore globale $e - y_4 = 0.277$ è la somma dei quattro salti trasportati.
:::

::: definition def:osm-consistent (Metodo consistente)
Il metodo @eq:osm-one-step è un **metodo consistente** per l'@eq:osm-ivp se $\Phi(t, y; 0) = f(t, y)$ per ogni $t$ e $y$, dove $\Phi(t, y; 0)$ è il limite di $\Phi(t, y; h)$ per $h \to 0$.
:::

::: lean def:osm-consistent
:::

::: definition def:osm-order (Ordine di un metodo)
Il metodo @eq:osm-one-step ha ordine $p \ge 1$ se per ogni $f$ con un numero sufficiente di derivate continue esistono $C$ e $h_0 > 0$ tali che
$$ \lvert \tau_{n + 1} \rvert \le C h^{p + 1} \quad \text{per ogni } 0 < h \le h_0 \text{ e per ogni } n \text{ con } t_{n + 1} \le T . $$ {#eq:osm-order}
:::

::: lean def:osm-order
:::

Il più grande $p$ così definito è l'**ordine del metodo**. L'errore locale ha la potenza $p + 1$, una in più dell'ordine. Il motivo è che circa $(T - t_0)/h$ errori locali si sommano nell'errore globale, e l'errore globale sarà di ordine $h^{p}$. Il metodo di Eulero ha ordine 1, e il metodo di Heun ha ordine 2.

::: proposition prop:osm-consistent-order-one (Consistenza e ordine uno) {lean="none: the proof needs Taylor's theorem with a remainder for the solution and limits that are uniform in n, and it is long"}
Supponi che la soluzione $y$ dell'@eq:osm-ivp abbia una derivata seconda limitata su $[t_0, T]$, e che $\lvert \Phi(t, z; h) - \Phi(t, z; 0) \rvert \le M h$ per ogni $t$, $z$ e $h$. Se il metodo è consistente, ha ordine almeno 1. Viceversa, se $\tau_{n + 1} / h \to 0$ per $h \to 0$ per ogni soluzione di ogni dato iniziale, uniformemente in $n$, allora il metodo è consistente.
:::

::: proof
Per il teorema di Taylor, per ogni componente, $y(t + h) = y(t) + h f(t, y(t)) + r$ con $\lvert r \rvert \le \frac{1}{2} K h^{2}$, dove $K$ limita $\lvert y'' \rvert$. Quindi
$$ \tau_{n + 1} = h \big( f(t_n, y(t_n)) - \Phi(t_n, y(t_n); 0) \big) + h \big( \Phi(t_n, y(t_n); 0) - \Phi(t_n, y(t_n); h) \big) + r . $$
Se il metodo è consistente, il primo termine è nullo, e $\lvert \tau_{n + 1} \rvert \le (M + \frac{1}{2} K) h^{2}$. Viceversa, gli ultimi due termini divisi per $h$ tendono a 0. Se $\tau_{n + 1} / h \to 0$, anche il primo termine diviso per $h$ tende a 0. Prendi un $(t, z)$ e la soluzione con $y(t) = z$, che parte da $t$. Allora il primo termine in $n = 0$ è $h (f(t, z) - \Phi(t, z; 0))$, quindi $f(t, z) = \Phi(t, z; 0)$.
:::

## Convergenza

L'errore globale soddisfa una ricorrenza. Sottrai l'@eq:osm-one-step dall'@eq:osm-local-error:
$$ e_{n + 1} = e_n + h \big( \Phi(t_n, y(t_n); h) - \Phi(t_n, y_n; h) \big) + \tau_{n + 1} . $$ {#eq:osm-error-recursion}
Se $\Phi$ è lipschitziana in $y$ con costante $\Lambda$, allora $\lvert e_{n + 1} \rvert \le (1 + h \Lambda) \lvert e_n \rvert + \lvert \tau_{n + 1} \rvert$. Il lemma seguente risolve questa disuguaglianza.

::: lemma lem:osm-discrete-gronwall (Lemma di Grönwall discreto)
Siano $a_0, a_1, \dots$ numeri $\ge 0$, e siano $h, \Lambda > 0$ e $\delta \ge 0$ con $a_{n + 1} \le (1 + h \Lambda) a_n + \delta$ per ogni $n$. Allora
$$ a_n \le e^{n h \Lambda} a_0 + \frac{\delta}{h \Lambda} \big( e^{n h \Lambda} - 1 \big) . $$ {#eq:osm-gronwall}
:::

::: proof
Per induzione su $n$, $a_n \le (1 + h \Lambda)^{n} a_0 + \delta \sum_{j = 0}^{n - 1} (1 + h \Lambda)^{j}$. La somma geometrica è $((1 + h \Lambda)^{n} - 1) / (h \Lambda)$, e $1 + h \Lambda \le e^{h \Lambda}$.
:::

::: lean lem:osm-discrete-gronwall
:::

Questo è il **lemma di Grönwall discreto**, l'equivalente della disuguaglianza di Grönwall (@thm:gronwall) per successioni. Il fattore $e^{n h \Lambda} = e^{\Lambda (t_n - t_0)}$ è lo stesso dell'@eq:osm-growth.

::: theorem thm:osm-convergence (Convergenza dei metodi a un passo)
Supponi che il metodo @eq:osm-one-step abbia ordine $p$, con $\lvert \tau_{n + 1} \rvert \le C h^{p + 1}$ per $0 < h \le h_0$. Sia $\Phi$ lipschitziana in $y$: $\lvert \Phi(t, y; h) - \Phi(t, z; h) \rvert \le \Lambda \lvert y - z \rvert$ per ogni $t \in [t_0, T]$, $y, z \in \mathbb{R}^{n}$ e $0 < h \le h_0$. Allora per $t_n \le T$
$$ \lvert y(t_n) - y_n \rvert \le e^{\Lambda (t_n - t_0)} \lvert y(t_0) - y_0 \rvert + \frac{C h^{p}}{\Lambda} \big( e^{\Lambda (t_n - t_0)} - 1 \big) . $$ {#eq:osm-convergence}
:::

::: proof
Prendi le norme nell'@eq:osm-error-recursion e usa la condizione di Lipschitz: $\lvert e_{n + 1} \rvert \le (1 + h \Lambda) \lvert e_n \rvert + C h^{p + 1}$. Il @lem:osm-discrete-gronwall con $\delta = C h^{p + 1}$ dà l'@eq:osm-convergence, poiché $\delta / (h \Lambda) = C h^{p} / \Lambda$ e $n h = t_n - t_0$.
:::

::: lean thm:osm-convergence
:::

Un metodo è un **metodo convergente** se $\max_{t_n \le T} \lvert y(t_n) - y_n \rvert \to 0$ per $h \to 0$ e $y_0 \to y(t_0)$, per ogni $f$ con abbastanza derivate continue. Per il @thm:osm-convergence un metodo consistente con una funzione incremento lipschitziana converge, e l'errore globale di un metodo di ordine $p$ è $O(h^{p})$. Per il metodo di Eulero $\Phi = f$, quindi $\Lambda = L$, e con $C = \frac{1}{2} K$ il teorema dà la stima @eq:ode-euler-bound di N1. Per il metodo di Heun $\Phi$ è lipschitziana con $\Lambda = L (1 + \frac{1}{2} h L)$ (@exr:osm-heun-tableau).

La stima è spesso troppo grande, e di molto. La @fig:osm-gronwall la confronta con l'errore effettivo del metodo di Eulero per $y' = y \cos t$, $y(0) = 1$, la cui soluzione è $e^{\sin t}$. Qui $L = 1$ e $\lvert y'' \rvert \le e$. L'errore resta sotto $0.05$ ed è $0.01$ in $t = 10$, mentre la stima cresce come $e^{t}$ fino a $300$. La stima suppone che ogni differenza cresca come $e^{L t}$. Qui le differenze tra soluzioni crescono e decrescono a turno, perché $\cos t$ cambia segno.

::: figure fig:osm-gronwall {fig=c1-osm-gronwall width=0.8}
Metodo di Eulero con $h = 0.01$ per $y' = y \cos t$, $y(0) = 1$. L'errore effettivo $\lvert y(t_n) - y_n \rvert$ (in colore) e la stima $(K h / 2L)(e^{L t_n} - 1)$ del @thm:osm-convergence con $K = e$ e $L = 1$ (in nero), in scala logaritmica. L'errore resta sotto $0.05$, e la stima raggiunge $300$ in $t = 10$.
:::

Per un problema le cui soluzioni si avvicinano, come $y' = -50 y$, il fattore $e^{L t}$ è una sopravvalutazione enorme, e il Capitolo 12 dà stime migliori.

## Errori di arrotondamento

Nell'aritmetica in virgola mobile ogni passo aggiunge un errore di arrotondamento pari a poche volte $u \lvert y_n \rvert$, dove $u$ è l'[[unit-roundoff|unità di arrotondamento]]. Questi errori si trasportano come gli errori di troncamento locale. Quindi la stima @eq:osm-convergence vale con $C h^{p + 1}$ sostituito da $C h^{p + 1} + c u$, e l'errore in $T$ è di ordine
$$ \frac{e^{\Lambda (T - t_0)} - 1}{\Lambda} \Big( C h^{p} + \frac{c u}{h} \Big) . $$ {#eq:osm-rounding}
Il primo termine decresce con $h$, e il secondo termine cresce. La loro somma è minima vicino a $h = (c u / (p C))^{1/(p + 1)}$. Per un metodo di ordine elevato e doppia precisione questo passo è piccolo, circa $10^{-3}$ per il metodo di Runge-Kutta classico su un problema liscio, e con quel passo l'errore è già vicino a $10^{-14}$. Quindi in doppia precisione gli arrotondamenti contano poco, a meno che il passo non sia molto piccolo per un altro motivo.

La @fig:osm-rounding lo conferma. In doppia precisione l'errore del metodo di Runge-Kutta classico per $y' = y \cos t$ decresce con pendenza 4 fino a $10^{-14}$ per $h = 10^{-3}$, e poi resta sotto $5 \cdot 10^{-14}$ fino a $h = 10^{-6}$. Gli errori di arrotondamento di un milione di passi si cancellano in parte, e la loro somma è molto minore di $10^{6} u = 10^{-10}$. In precisione singola, con $u = 6 \cdot 10^{-8}$, l'errore smette di decrescere vicino a $10^{-7}$ per $h \approx 10^{-2}$, e cresce fino a circa $10^{-3}$ per $h = 10^{-6}$. Lì ogni passo aggiunge un incremento di ordine $10^{-6}$ a un valore di ordine 1, e l'incremento conserva solo circa una cifra significativa.

::: figure fig:osm-rounding {fig=c1-osm-rounding width=0.8}
L'errore in $t = 1$ del metodo di Runge-Kutta classico per $y' = y \cos t$, $y(0) = 1$, in funzione del passo $h$ da $10^{-1}$ a $10^{-6}$, in doppia precisione (in colore) e in precisione singola (in nero). L'errore in doppia precisione decresce con pendenza 4 fino a circa $10^{-14}$ e resta lì. L'errore in precisione singola è minimo, circa $5 \cdot 10^{-8}$, vicino a $h = 10^{-2}$, e cresce per passi più piccoli.
:::

::: pitfall pit:osm-tiny-steps
Un passo più piccolo non dà sempre un errore più piccolo. Sotto il passo in cui i due termini dell'@eq:osm-rounding si uguagliano, altri passi aggiungono solo errori di arrotondamento e costo. In precisione singola, o con un metodo di ordine basso e un intervallo temporale lungo, questo passo non è piccolo. Un metodo di ordine più elevato raggiunge la stessa accuratezza con meno passi e quindi con meno arrotondamento.
:::

::: check chk:osm-one-step
1. Dimostra che il metodo del punto medio $y_{n + 1} = y_n + h f(t_n + \frac{1}{2} h, y_n + \frac{1}{2} h f(t_n, y_n))$ è consistente.
2. Un metodo di ordine 3 ha errore $10^{-4}$ in $T$ con $h = 0.1$. Stima l'errore con $h = 0.05$.
3. I numeri $a_n \ge 0$ soddisfano $a_{n + 1} \le 1.01 a_n + 10^{-6}$ e $a_0 = 0$. Limita $a_{100}$.
:::
