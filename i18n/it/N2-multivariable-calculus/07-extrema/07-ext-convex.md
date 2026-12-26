---
title: Funzioni convesse e discesa del gradiente
source: content/N2-multivariable-calculus/07-extrema/07-ext-convex.md
source_hash: "0a5a0694"
translator: agent
reviewed_by: ""
---

In generale un punto critico può essere un minimo, un massimo o una sella, e un minimo locale non è sempre globale. Una classe di funzioni non ha nessuno di questi problemi: le funzioni convesse, il cui grafico sta sotto ogni corda, come in N1 (@def:convex-function).

## Funzioni convesse su $\mathbb{R}^n$

Ricordiamo dal Capitolo 2 che un insieme $C \subseteq \mathbb{R}^n$ è convesso quando contiene il segmento tra due suoi punti qualsiasi (@sec:top-connected).

::: definition def:convex-function-rn (Funzione convessa su $\mathbb{R}^n$)
Sia $C \subseteq \mathbb{R}^n$ un insieme convesso. Una funzione $f \colon C \to \mathbb{R}$ è **convessa** quando
$$ f\big((1 - t)\mathbf{x} + t\mathbf{y}\big) \le (1 - t) f(\mathbf{x}) + t f(\mathbf{y}) $$ {#eq:ext-convex}
per ogni $\mathbf{x}, \mathbf{y} \in C$ e per ogni $t \in [0, 1]$. È **strettamente convessa** quando la disuguaglianza è stretta per $\mathbf{x} \ne \mathbf{y}$ e $0 < t < 1$.
:::

::: lean def:convex-function-rn
:::

Il punto $(1 - t)\mathbf{x} + t\mathbf{y}$ percorre il segmento da $\mathbf{x}$ a $\mathbf{y}$, e il secondo membro dell'@eq:ext-convex percorre la corda del grafico. Quindi $f$ è convessa esattamente quando, su ogni segmento in $C$, la funzione di una variabile $\varphi(t) = f\big(\mathbf{x} + t(\mathbf{y} - \mathbf{x})\big)$ è convessa nel senso di N1. La @fig:ext-convex-bowl mostra una corda e una restrizione.

::: figure fig:ext-convex-bowl {fig=n2-convex-bowl width=0.95}
La funzione convessa $f(x, y) = \tfrac12 x^2 + \tfrac14 xy + y^2$. (a) Il grafico, con la curva sopra il segmento da $P = (-0.9, -0.5)$ a $Q = (0.8, 0.7)$ e la corda tra gli estremi, che sta sopra la curva. (b) La restrizione $\varphi(t) = f\big(P + t(Q - P)\big)$ per $0 \le t \le 1$: una parabola convessa sotto la sua corda.
:::

Le funzioni lineari sono convesse, con uguaglianza nell'@eq:ext-convex. Una norma è convessa, poiché $\lVert (1 - t)\mathbf{x} + t\mathbf{y} \rVert \le (1 - t)\lVert \mathbf{x} \rVert + t \lVert \mathbf{y} \rVert$ per la disuguaglianza triangolare. Per le funzioni differenziabili ci sono due criteri, uno con il gradiente e uno con la matrice hessiana.

::: proposition prop:ext-convex-tangent (Il piano tangente sta sotto)
Sia $C \subseteq \mathbb{R}^n$ aperto e convesso e sia $f \colon C \to \mathbb{R}$ differenziabile. Allora $f$ è convessa se e solo se
$$ f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) \qquad \text{per ogni } \mathbf{x}, \mathbf{y} \in C . $$ {#eq:ext-tangent-below}
:::

::: proof
Sia $f$ convessa, e siano $\mathbf{x}, \mathbf{y} \in C$. Poiché $C$ è aperto e convesso, l'insieme dei $t$ tali che $\mathbf{x} + t(\mathbf{y} - \mathbf{x}) \in C$ è un intervallo aperto $I$ che contiene $[0, 1]$. Su $I$ la funzione $\varphi(t) = f\big(\mathbf{x} + t(\mathbf{y} - \mathbf{x})\big)$ è convessa, e per la regola della catena (@eq:chain-along-curve) è derivabile con $\varphi'(0) = \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x})$. Il punto 3 della @prop:convex-second-derivative dà $\varphi(1) \ge \varphi(0) + \varphi'(0)$, che è l'@eq:ext-tangent-below.

Viceversa, supponiamo che valga l'@eq:ext-tangent-below e poniamo $\mathbf{z} = (1 - t)\mathbf{x} + t\mathbf{y}$ con $t \in [0, 1]$. Applichiamo l'@eq:ext-tangent-below in $\mathbf{z}$, una volta verso $\mathbf{x}$ e una volta verso $\mathbf{y}$:
$$ f(\mathbf{x}) \ge f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{x} - \mathbf{z}), \qquad f(\mathbf{y}) \ge f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{y} - \mathbf{z}) . $$
Moltiplichiamo la prima per $1 - t$ e la seconda per $t$, e sommiamo. Poiché $(1 - t)(\mathbf{x} - \mathbf{z}) + t(\mathbf{y} - \mathbf{z}) = \mathbf{0}$, si ottiene $(1 - t) f(\mathbf{x}) + t f(\mathbf{y}) \ge f(\mathbf{z})$.
:::

::: lean prop:ext-convex-tangent
:::

::: proposition prop:ext-convex-hessian (Convessità e matrice hessiana) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
Sia $C \subseteq \mathbb{R}^n$ aperto e convesso, e sia $f \colon C \to \mathbb{R}$ di classe $C^2$.

1. La funzione $f$ è convessa se e solo se $H_f(\mathbf{x})$ è semidefinita positiva per ogni $\mathbf{x} \in C$.
2. Se $H_f(\mathbf{x})$ è definita positiva per ogni $\mathbf{x} \in C$, allora $f$ è strettamente convessa.
:::

::: proof
Sia $H_f$ semidefinita positiva su $C$, e siano $\mathbf{x}, \mathbf{y} \in C$. Il segmento $[\mathbf{x}, \mathbf{y}]$ sta in $C$. La formula di Taylor con il resto di Lagrange (@eq:hder-taylor-lagrange) dà un punto $\mathbf{c}$ sul segmento tale che
$$ f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) + \tfrac12 (\mathbf{y} - \mathbf{x})^{\mathsf T} H_f(\mathbf{c}) (\mathbf{y} - \mathbf{x}) . $$
L'ultimo termine è $\ge 0$, quindi l'@eq:ext-tangent-below vale, e $f$ è convessa per la @prop:ext-convex-tangent.

Viceversa, sia $f$ convessa, sia $\mathbf{x} \in C$ e $\mathbf{h} \in \mathbb{R}^n$. Su un piccolo intervallo aperto attorno a 0 la funzione $\varphi(t) = f(\mathbf{x} + t\mathbf{h})$ è convessa e due volte derivabile. Per il punto 2 della @prop:convex-second-derivative, $\varphi''(0) \ge 0$, e $\varphi''(0) = \mathbf{h}^{\mathsf T} H_f(\mathbf{x}) \mathbf{h}$ per l'@eq:hder-second-along-segment. Questo dimostra il punto 1.

Per il punto 2, siano $\mathbf{x} \ne \mathbf{y}$, $0 < t < 1$ e $\mathbf{z} = (1 - t)\mathbf{x} + t\mathbf{y}$. Allora $\mathbf{x} \ne \mathbf{z}$, e la formula di Taylor qui sopra, da $\mathbf{z}$ a $\mathbf{x}$, ha un ultimo termine positivo. Quindi $f(\mathbf{x}) > f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{x} - \mathbf{z})$, e analogamente per $\mathbf{y}$. La somma pesata della dimostrazione della @prop:ext-convex-tangent dà ora $(1 - t) f(\mathbf{x}) + t f(\mathbf{y}) > f(\mathbf{z})$.
:::

Il viceversa delil punto 2 non vale: $x^4 + y^4$ è strettamente convessa, ma la sua matrice hessiana è nulla nell'origine.

::: example ex:ext-convex-examples (Alcune funzioni convesse)
1. Una funzione quadratica $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x}$ con una matrice simmetrica $A$ ha $H_f = A$. È convessa quando $A$ è semidefinita positiva, e strettamente convessa quando $A$ è definita positiva. La funzione della @fig:ext-convex-bowl ha $A = \begin{bmatrix} 1 & 1/4 \\ 1/4 & 2 \end{bmatrix}$, con $D = 2 - \tfrac{1}{16} > 0$.
2. L'errore quadratico $E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2$ della @sec:ext-least-squares ha $H_E = 2A^{\mathsf T}A$, che è semidefinita positiva. Quindi $E$ è convessa.
3. La funzione $e^{x + y}$ ha $H = e^{x + y} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, che è semidefinita positiva. Quindi è convessa, ma non strettamente: è costante su ogni retta $x + y = s$.
:::

## Un punto critico di una funzione convessa

Per le funzioni convesse il criterio locale di Fermat trova il minimo globale.

::: theorem thm:convex-critical-global (Un punto critico di una funzione convessa è un minimo globale)
Sia $C \subseteq \mathbb{R}^n$ aperto e convesso, sia $f \colon C \to \mathbb{R}$ convessa e differenziabile, e sia $\mathbf{a} \in C$ un punto critico di $f$. Allora $f(\mathbf{a}) \le f(\mathbf{x})$ per ogni $\mathbf{x} \in C$. Se $f$ è strettamente convessa, allora $\mathbf{a}$ è l'unico punto in cui $f$ assume questo valore.
:::

::: proof
Per la @prop:ext-convex-tangent con $\nabla f(\mathbf{a}) = \mathbf{0}$, si ha $f(\mathbf{x}) \ge f(\mathbf{a}) + \mathbf{0} \cdot (\mathbf{x} - \mathbf{a}) = f(\mathbf{a})$ per ogni $\mathbf{x} \in C$. Sia $f$ strettamente convessa e supponiamo che $f(\mathbf{b}) = f(\mathbf{a})$ con $\mathbf{b} \ne \mathbf{a}$. Il punto medio $\mathbf{m} = \tfrac12 (\mathbf{a} + \mathbf{b})$ sta in $C$, e $f(\mathbf{m}) < \tfrac12 f(\mathbf{a}) + \tfrac12 f(\mathbf{b}) = f(\mathbf{a})$. Questo contraddice la prima parte.
:::

::: lean thm:convex-critical-global
:::

Quindi per una funzione convessa differenziabile ogni soluzione di $\nabla f = \mathbf{0}$ è un punto di minimo globale, e non servono derivate seconde. Il minimo dell'@ex:ext-three-variables e le soluzioni dei minimi quadrati della @prop:least-squares-minimum ne sono esempi. Per la funzione quadratica dell'@ex:ext-convex-examples con $A$ definita positiva, $\nabla f(\mathbf{x}) = A\mathbf{x} - \mathbf{b}$, e l'unico punto di minimo è $A^{-1}\mathbf{b}$.

## Discesa del gradiente

Quando il sistema $\nabla f = \mathbf{0}$ è troppo difficile o troppo grande da risolvere, si cammina in discesa. Per il @thm:gradient-steepest, $-\nabla f(\mathbf{x})$ indica la direzione in cui $f$ decresce più rapidamente. Si fa quindi un passo di lunghezza proporzionale a $\lVert \nabla f(\mathbf{x}) \rVert$ in questa direzione, e si ripete:
$$ \mathbf{x}_{k+1} = \mathbf{x}_k - t_k \nabla f(\mathbf{x}_k) , \qquad k = 0, 1, 2, \dots $$ {#eq:ext-descent-step}
Questo è il metodo della **discesa del gradiente**. Il numero $t_k > 0$ è il passo. Se $t_k$ è troppo piccolo, la camminata è lenta. Se è troppo grande, la camminata può oltrepassare la valle e risalire il lato opposto. Una regola prudente inizia con un passo di prova $t_0$ e lo dimezza finché $f$ non diminuisce di una quantità ragionevole. È la regola di Armijo, detta in inglese *backtracking*: il passo si riduce a ogni tentativo.

::: algorithm alg:gradient-descent (Discesa del gradiente con il passo ridotto a ogni tentativo)
1. dati $f$, il suo gradiente, un punto iniziale $\mathbf{x}_0$, un passo di prova $t_0 > 0$, una costante $c \in (0, 1)$ e una tolleranza $\varepsilon > 0$
2. Poni $\mathbf{x} = \mathbf{x}_0$
3. ripeti
4. | poni $\mathbf{g} = \nabla f(\mathbf{x})$; se $\lVert \mathbf{g} \rVert \le \varepsilon$, restituisci $\mathbf{x}$
5. | poni $t = t_0$
6. | finché $f(\mathbf{x} - t\mathbf{g}) > f(\mathbf{x}) - c \, t \lVert \mathbf{g} \rVert^2$, poni $t = t/2$
7. | poni $\mathbf{x} = \mathbf{x} - t\mathbf{g}$
:::

Con un passo fisso $t$, si saltano i passi 5 e 6. Il ciclo al passo 6 termina. La funzione $\psi(t) = f(\mathbf{x} - t\mathbf{g})$ ha $\psi'(0) = -\lVert \mathbf{g} \rVert^2$ per la regola della catena, quindi $\psi(t) = f(\mathbf{x}) - t \lVert \mathbf{g} \rVert^2 + o(t)$. Poiché $c < 1$, questa quantità è minore di $f(\mathbf{x}) - ct\lVert \mathbf{g} \rVert^2$ per ogni $t > 0$ sufficientemente piccolo. Ogni passo diminuisce quindi $f$ di almeno $ct\lVert \mathbf{g} \rVert^2$. Una costante $c$ piccola, come $10^{-4}$, accetta quasi tutti i passi che diminuiscono $f$.

Le due funzioni Go seguono l'algoritmo. La funzione `Fixed` compie $n$ passi con un $t$ fisso:

```go file=examples/N2/graddescent/graddescent.go region=fixed
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < n; k++ {
    x = step(x, grad(x), t) // x <- x - t grad f(x)
    path = append(path, x)
}
return path
```

La funzione `Backtracking` sceglie ogni passo secondo la regola del passo 6:

```go file=examples/N2/graddescent/graddescent.go region=backtracking
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < maxIter; k++ {
    g := grad(x)
    gg := dot(g, g)
    if math.Sqrt(gg) <= tol {
        break // the gradient is small: stop
    }
    fx, t := f(x), t0
    y := step(x, g, t)
    for f(y) > fx-c*t*gg {
        t /= 2 // not enough decrease: halve the step
        y = step(x, g, t)
    }
    x = y
    path = append(path, x)
}
return path
```

## Discesa del gradiente su una funzione quadratica

Su una funzione quadratica possiamo seguire ogni passo esattamente. Sia $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$ con $A$ definita positiva, con autovalori $0 < \lambda_{\min} \le \dots \le \lambda_{\max}$ e una base ortonormale di autovettori. Il punto di minimo è $\mathbf{0}$. Poiché $\nabla f(\mathbf{x}) = A\mathbf{x}$, un passo fisso $t$ dà
$$ \mathbf{x}_{k+1} = (I - tA)\mathbf{x}_k . $$
Nella base degli autovettori, la coordinata lungo un autovettore con autovalore $\lambda$ viene moltiplicata per $1 - t\lambda$ a ogni passo. Quindi $\mathbf{x}_k \to \mathbf{0}$ da qualsiasi punto iniziale esattamente quando $|1 - t\lambda| < 1$ per ogni autovalore, cioè
$$ 0 < t < \frac{2}{\lambda_{\max}} . $$ {#eq:ext-descent-stable}
La coordinata più lenta si riduce del fattore $\max\big(|1 - t\lambda_{\min}|, |1 - t\lambda_{\max}|\big)$. Questo fattore è minimo quando $1 - t\lambda_{\min} = t\lambda_{\max} - 1$, cioè per $t = 2/(\lambda_{\min} + \lambda_{\max})$, e allora vale
$$ \frac{\lambda_{\max} - \lambda_{\min}}{\lambda_{\max} + \lambda_{\min}} = \frac{\kappa - 1}{\kappa + 1}, \qquad \kappa = \frac{\lambda_{\max}}{\lambda_{\min}} . $$ {#eq:ext-descent-rate}
Quando il rapporto $\kappa$ è grande, gli insiemi di livello sono ellissi lunghe e strette, e il fattore è vicino a 1. Allora la discesa del gradiente è lenta.

::: example ex:ext-descent-valley (Una valle stretta)
Sia $f(x, y) = \tfrac12 (x^2 + 10y^2)$, quindi $A = \operatorname{diag}(1, 10)$ e $\kappa = 10$. Il miglior passo fisso è $t = 2/11$, e il fattore è $9/11$. Da $(4, 1)$ il primo passo dà
$$ \mathbf{x}_1 = \big( (1 - \tfrac{2}{11}) \cdot 4, \ (1 - \tfrac{20}{11}) \cdot 1 \big) = \big( \tfrac{36}{11}, -\tfrac{9}{11} \big) . $$
Entrambe le coordinate vengono moltiplicate per $\pm \tfrac{9}{11}$ a ogni passo, quindi $\lVert \mathbf{x}_k \rVert = (9/11)^k \lVert \mathbf{x}_0 \rVert$. Il segno di $y$ cambia a ogni passo, e il percorso attraversa la valle a zigzag, come nella @fig:ext-gradient-descent-path. Per raggiungere $\lVert \mathbf{x}_k \rVert \le 10^{-6} \lVert \mathbf{x}_0 \rVert$ servono $k \ge 6 \ln 10 / \ln(11/9) \approx 68.9$ passi, quindi 69 passi. Il test in Go verifica questo conteggio. Con $t = 0.21$, sopra il limite $2/10$ dell'@eq:ext-descent-stable, il fattore per $y$ è $1 - 2.1 = -1.1$, e $|y_{50}| = 1.1^{50} \approx 117$: la camminata diverge.
:::

::: figure fig:ext-gradient-descent-path {fig=n2-gradient-descent-path width=0.95}
Discesa del gradiente in due valli. (a) La valle $\tfrac12(x^2 + 10y^2)$ con il passo fisso $t = 2/11$ da $(4, 1)$: ogni passo attraversa la valle, e la distanza dal minimo si riduce del fattore $9/11$. (b) La funzione di Rosenbrock $100(y - x^2)^2 + (1 - x)^2$ con il passo ridotto a ogni tentativo da $(-1.2, 1)$: il percorso scende nella valle curva lungo la parabola tratteggiata $y = x^2$ e poi striscia lungo di essa verso il minimo $(1, 1)$.
:::

::: example ex:ext-rosenbrock (Funzione di Rosenbrock)
La funzione di Rosenbrock $f(x, y) = 100(y - x^2)^2 + (1 - x)^2$ è un banco di prova classico. È almeno 0, ed è 0 solo in $(1, 1)$, quindi il suo minimo è lì. Il minimo si trova sul fondo di una valle stretta e curva lungo la parabola $y = x^2$. La matrice hessiana in $(1, 1)$ è
$$ H = \begin{bmatrix} 802 & -400 \\ -400 & 200 \end{bmatrix}, \qquad \det H = 400, \qquad \operatorname{tr} H = 1002 , $$
con autovalori circa $1001.6$ e $0.40$, quindi $\kappa \approx 2500$. Il fattore dell'@eq:ext-descent-rate è allora circa $0.9992$. Nel test in Go, il metodo con il passo ridotto a ogni tentativo, con $t_0 = 0.01$ e $c = 10^{-4}$, da $(-1.2, 1)$ richiede circa 6400 passi per portare $\lVert \nabla f \rVert$ sotto $10^{-4}$. Termina vicino a $(1, 1)$, e $f$ diminuisce a ogni passo, come nella @fig:ext-gradient-descent-path. Il Capitolo 8 presenta il metodo di Newton, che usa la matrice hessiana e risolve problemi di questo tipo in pochi passi.
:::

::: check chk:ext-convex
1. La funzione $f(x, y) = x^2 + xy + y^2 - 3y$ è convessa? Usa la risposta per dire che tipo di punto è il suo punto critico $(-1, 2)$ del @chk:ext-critical.
2. Per $f(x, y) = \tfrac12(x^2 + 4y^2)$, per quali passi fissi $t$ la discesa del gradiente converge da qualsiasi punto iniziale?
:::
