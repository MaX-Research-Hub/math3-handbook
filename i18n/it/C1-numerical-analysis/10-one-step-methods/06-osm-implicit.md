---
title: Metodi impliciti a un passo
source: content/C1-numerical-analysis/10-one-step-methods/06-osm-implicit.md
source_hash: "476da60c"
translator: agent
reviewed_by: ""
---

Il metodo di Eulero prende la pendenza all'estremo sinistro del passo. Prenderla all'estremo destro dà un metodo in cui $y_{n + 1}$ compare in entrambi i membri. Ogni passo richiede quindi di risolvere un'equazione. Questo costa di più, ma per alcuni problemi consente passi molto più grandi di quelli che qualsiasi metodo esplicito può usare.

## Due metodi impliciti

::: definition def:osm-implicit-euler (Metodo di Eulero implicito e metodo dei trapezi)
Il **metodo di Eulero implicito** compie il passo
$$ y_{n + 1} = y_n + h f(t_{n + 1}, y_{n + 1}) , $$ {#eq:osm-implicit-euler}
e il **metodo dei trapezi** compie il passo
$$ y_{n + 1} = y_n + \tfrac{1}{2} h \big( f(t_n, y_n) + f(t_{n + 1}, y_{n + 1}) \big) . $$ {#eq:osm-trapezoid}
In entrambi, $y_{n + 1}$ è definito come la soluzione dell'equazione.
:::

::: lean def:osm-implicit-euler
:::

Il metodo di Eulero implicito è chiamato anche metodo di Eulero all'indietro. Il metodo dei trapezi applica la [[trapezoidal-rule|regola dei trapezi]] a $\int_{t_n}^{t_{n + 1}} f(t, y(t)) \, dt$; il metodo di Heun è il metodo esplicito che sostituisce $y_{n + 1}$ a destra con un passo di Eulero. Entrambi i metodi sono metodi di Runge-Kutta. Il metodo di Eulero implicito ha $s = 1$, $a_{11} = 1$, $b_1 = c_1 = 1$. Il metodo dei trapezi ha $c = (0, 1)$, $a_{21} = a_{22} = \frac{1}{2}$, $a_{11} = a_{12} = 0$ e $b = (\frac{1}{2}, \frac{1}{2})$.

::: proposition prop:osm-implicit-solvable (L'equazione implicita ha una soluzione)
Supponi che $f$ soddisfi la condizione di Lipschitz @eq:osm-lipschitz con costante $L$, e siano $\theta \in \{ \frac{1}{2}, 1 \}$ e $g \in \mathbb{R}^{n}$. Se $\theta h L < 1$, l'equazione
$$ z = y_n + h \theta f(t_{n + 1}, z) + g $$ {#eq:osm-stage-equation}
ha esattamente una soluzione $z \in \mathbb{R}^{n}$, e l'iterazione di punto fisso $z^{(k + 1)} = y_n + h \theta f(t_{n + 1}, z^{(k)}) + g$ vi converge da qualsiasi punto di partenza, con $\lvert z^{(k)} - z \rvert \le (\theta h L)^{k} \lvert z^{(0)} - z \rvert$.
:::

::: proof
L'applicazione $G(z) = y_n + h \theta f(t_{n + 1}, z) + g$ soddisfa $\lvert G(z) - G(w) \rvert \le \theta h L \lvert z - w \rvert$. È una [[contraction|contrazione]] di $\mathbb{R}^{n}$, che è completo, quindi la @prop:nle-contraction-rn dà il punto fisso unico e la velocità di convergenza.
:::

::: lean prop:osm-implicit-solvable
:::

Con $\theta = 1$ e $g = 0$ si ottiene il passo di Eulero implicito, e con $\theta = \frac{1}{2}$ e $g = \frac{1}{2} h f(t_n, y_n)$ si ottiene il passo del metodo dei trapezi.

::: theorem thm:osm-trapezoid-order (Ordini dei metodi impliciti) {lean="none: the proof needs Taylor's theorem with a remainder for the solution and the implicit equation of each step, and it is long"}
Supponi che $f$ soddisfi l'@eq:osm-lipschitz, e sia $hL \le \frac{1}{2}$. Se la soluzione ha una derivata seconda limitata, il metodo di Eulero implicito ha ordine 1. Se ha una derivata terza limitata, il metodo dei trapezi ha ordine 2.
:::

::: proof
Sia $w$ il risultato di un passo del metodo dei trapezi da $y(t_n)$, quindi $\tau_{n + 1} = y(t_{n + 1}) - w$. L'errore della regola dei trapezi per $\int_{t_n}^{t_{n + 1}} y'$, applicata a ciascuna componente, dà
$$ y(t_{n + 1}) = y(t_n) + \tfrac{1}{2} h \big( f(t_n, y(t_n)) + f(t_{n + 1}, y(t_{n + 1})) \big) + \delta , \qquad \lvert \delta \rvert \le \tfrac{1}{12} h^{3} \max \lvert y''' \rvert . $$
Sottrai l'equazione per $w$: $\tau_{n + 1} = \frac{1}{2} h \big( f(t_{n + 1}, y(t_{n + 1})) - f(t_{n + 1}, w) \big) + \delta$. Quindi $\lvert \tau_{n + 1} \rvert \le \frac{1}{2} h L \lvert \tau_{n + 1} \rvert + \lvert \delta \rvert$, e con $\frac{1}{2} h L \le \frac{1}{4}$ ottieni $\lvert \tau_{n + 1} \rvert \le \frac{4}{3} \lvert \delta \rvert = O(h^{3})$. Per il metodo di Eulero implicito lo stesso ragionamento con la regola dei rettangoli all'estremo destro, il cui errore è al più $\frac{1}{2} h^{2} \max \lvert y'' \rvert$, dà $\lvert \tau_{n + 1} \rvert \le 2 \cdot \frac{1}{2} h^{2} \max \lvert y'' \rvert$.
:::

Anche le funzioni incremento sono lipschitziane: per il metodo di Eulero implicito, $\Lambda = L / (1 - hL)$ (@exr:osm-implicit-newton). Quindi il @thm:osm-convergence si applica, e gli errori globali sono $O(h)$ e $O(h^{2})$. Sull'oscillatore, il metodo dei trapezi conserva esattamente l'energia, come mostra la @sec:osm-long-time.

## Iterazione di punto fisso o metodo di Newton

La @prop:osm-implicit-solvable suggerisce di risolvere l'equazione per iterazione di punto fisso. Ogni iterazione costa una valutazione di $f$ e riduce l'errore di un fattore $\theta h L$. Questo funziona quando $hL$ è piccolo. Ma in tal caso un metodo esplicito darebbe lo stesso risultato. I metodi impliciti sono convenienti quando $hL$ è grande, e allora l'iterazione di punto fisso diverge.

Il [[newton-method-systems|metodo di Newton]] (@def:nle-newton-system) non richiede $hL < 1$. Per $G(z) = z - y_n - h \theta f(t_{n + 1}, z) - g$ la matrice jacobiana è $I - h \theta J$, con $J = \partial f / \partial y$ in $(t_{n + 1}, z)$, e ogni iterazione risolve
$$ (I - h \theta J) \, d = -G(z^{(k)}) , \qquad z^{(k + 1)} = z^{(k)} + d . $$ {#eq:osm-newton}
Parti da $z^{(0)} = y_n$. Per il @thm:nle-newton-system l'iterazione converge quadraticamente quando è abbastanza vicina alla soluzione, e un passo abbastanza piccolo per l'accuratezza rende $y_n$ vicino. Se $f$ è affine in $y$, un'iterazione dà la soluzione esatta. Il programma si ferma quando la correzione è al livello dell'errore di arrotondamento:

```go file=examples/C1/ode/ode.go region=newton
fz := f(t+h, z)
r := make([]float64, n) // the residual r = z - y - h theta f(t + h, z) - g
for i := range r {
    r[i] = -(z[i] - y[i] - h*theta*fz[i] - g[i])
}
J := jac(t+h, z)
M := make([][]float64, n) // M = I - h theta J
for i := range M {
    M[i] = make([]float64, n)
    for j := range M[i] {
        M[i][j] = -h * theta * J[i][j]
    }
    M[i][i]++
}
d := solve(M, r)
for i := range z {
    z[i] += d[i]
}
```

```go file=examples/C1/ode/ode.go region=implicit-euler
zero := make([]float64, len(y))
z, _ := newton(f, jac, t, y, zero, h, 1) // z = y + h f(t + h, z)
return z
```

```go file=examples/C1/ode/ode.go region=trapezoid
g := f(t, y)
for i := range g {
    g[i] *= h / 2 // the known half of the step
}
z, _ := newton(f, jac, t, y, g, h, 0.5) // z = y + h/2 f(t, y) + h/2 f(t + h, z)
return z
```

Ogni iterazione richiede la jacobiana e una risoluzione lineare, $O(n^{3})$ operazioni in virgola mobile per una matrice piena secondo il Capitolo 7. I programmi quindi conservano $J$ e i suoi fattori LU per diverse iterazioni e diversi passi; il Capitolo 12 tratta questo argomento.

## Un primo problema rigido

Considera
$$ y' = -50 \, (y - \cos t) , \qquad y(0) = 0 . $$ {#eq:osm-stiff-example}
La soluzione viene attratta verso una curva vicina a $\cos t$ entro un tempo di circa $1/50$. Poi questa varia lentamente, quindi un passo di $0.1$ o più sarebbe abbastanza accurato per la maggior parte dell'intervallo. Qui $L = 50$. Per il metodo di Eulero esplicito, due soluzioni che differiscono di $d_n$ in $t_n$ differiscono di $(1 - 50h) \, d_n$ dopo un passo. Se $h > 0.04$, allora $\lvert 1 - 50h \rvert > 1$, e ogni piccolo errore cresce di questo fattore a ogni passo.

La @fig:osm-implicit(a) mostra questo. Con $h = 0.03$ il fattore è $-0.5$: la soluzione esplicita va oltre la curva, oscilla e poi segue $\cos t$. Con $h = 0.042$ il fattore è $-1.1$: i valori $0, 2.1, -0.21, 2.33, \dots$ oscillano attorno a $\cos t$ con ampiezza crescente, e $\lvert y_n \rvert$ supera 10 vicino a $t = 1.47$. Per il metodo di Eulero implicito il fattore è $1/(1 + 50h)$, minore di 1 per ogni $h > 0$. Il riquadro (b) mostra le soluzioni implicite con $h = 0.1$ e $h = 0.3$. Il primo passo dà $y_1 = 5 \cos(0.1)/6 = 0.829$ e $y_1 = 15 \cos(0.3)/16 = 0.896$, e poi entrambe le esecuzioni seguono $\cos t$.

::: figure fig:osm-implicit {fig=c1-osm-implicit width=0.95}
L'equazione $y' = -50 (y - \cos t)$, $y(0) = 0$, le cui soluzioni vengono attratte verso $\cos t$ (grigio). (a) Metodo di Eulero con $h = 0.03$ (in colore), che oscilla e si assesta, e con $h = 0.042$ (in nero), che oscilla con ampiezza crescente. (b) Metodo di Eulero implicito con $h = 0.1$ e $h = 0.3$: entrambi seguono la soluzione, con un errore che diminuisce al diminuire di $h$.
:::

L'iterazione di punto fisso non funziona su questo stesso problema. Con $h = 0.1$ si ha $hL = 5$. Con $h = 0.01$, $hL = 0.5$, converge, ma allora anche il metodo di Eulero esplicito con questo passo è stabile.

Un problema come questo, in cui la stabilità dei metodi espliciti richiede un passo molto più piccolo di quanto l'accuratezza imporrebbe, è detto rigido. La grande costante di Lipschitz deriva da un rapido decadimento, non da un rapido cambiamento della soluzione. Il Capitolo 12 rende precisa questa idea e mostra quali metodi restano stabili per qualsiasi passo.

::: check chk:osm-implicit
1. Esegui un passo di Eulero implicito con $h = 0.5$ per $y' = -y$, $y(0) = 1$, e un passo del metodo dei trapezi. Confronta con $e^{-0.5}$.
2. Per quali $h$ l'iterazione di punto fisso per il passo di Eulero implicito di $y' = -1000 y$ converge?
3. Perché il metodo di Newton per il passo di Eulero implicito di $y' = A y$ converge in un'iterazione?
:::
