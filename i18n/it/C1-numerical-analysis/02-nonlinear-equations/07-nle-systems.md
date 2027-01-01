---
title: Sistemi di equazioni
source: content/C1-numerical-analysis/02-nonlinear-equations/07-nle-systems.md
source_hash: "1c6264ff"
translator: agent
reviewed_by: ""
---

La circonferenza $x^2 + y^2 = 4$ e la parabola $y = x^2 - 1$ si incontrano in due punti. Per trovare quello vicino a $(1, 1)$ dobbiamo risolvere due equazioni in due incognite, $\mathbf{f}(\mathbf{x}) = \mathbf{0}$ con
$$ \mathbf{f}(x, y) = \begin{pmatrix} x^2 + y^2 - 4 \\ x^2 - y - 1 \end{pmatrix} . $$
La bisezione non ha un analogo nel piano, ma l'iterazione di punto fisso e il metodo di Newton si generalizzano.

## Punti fissi in $\mathbb{R}^n$

::: proposition prop:nle-contraction-rn (Contrazioni in una norma)
Sia $\lVert \cdot \rVert$ una norma su $\mathbb{R}^n$, sia $D \subseteq \mathbb{R}^n$ un insieme chiuso e sia $\mathbf{g} : D \to D$ tale che $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ con $L < 1$. Allora $\mathbf{g}$ ha esattamente un punto fisso $\mathbf{p}$ in $D$ e, da ogni $\mathbf{x}_0 \in D$, i punti $\mathbf{x}_{n + 1} = \mathbf{g}(\mathbf{x}_n)$ soddisfano $\lVert \mathbf{x}_n - \mathbf{p} \rVert \le L^n \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert / (1 - L)$.
:::

::: proof
Per induzione si ha $\lVert \mathbf{x}_{k + 1} - \mathbf{x}_k \rVert \le L^k \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert$. Sommando la serie geometrica ottieni $\lVert \mathbf{x}_m - \mathbf{x}_n \rVert \le L^n \lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert / (1 - L)$ per $m > n$. Quindi la successione è di Cauchy e ammette un limite $\mathbf{p}$, che appartiene a $D$ poiché $D$ è chiuso. Poiché $\mathbf{g}$ è continua, $\mathbf{p} = \mathbf{g}(\mathbf{p})$. La stima si ottiene per $m \to \infty$. Due punti fissi $\mathbf{p}$ e $\mathbf{q}$ soddisfano $\lVert \mathbf{p} - \mathbf{q} \rVert \le L \lVert \mathbf{p} - \mathbf{q} \rVert$, quindi sono uguali.
:::

::: lean prop:nle-contraction-rn
:::

Questo è il @thm:cmap-banach per $\mathbb{R}^n$, e la scelta della norma conta. L'applicazione $\mathbf{g}(\mathbf{x}) = A \mathbf{x}$ con righe $(0.5, 1)$ e $(0, 0.5)$ ha $\lVert A \rVert_\infty = 1.5$. Nella norma $\max(\lvert x_1 \rvert, 4 \lvert x_2 \rvert)$ è una contrazione con $L = 0.75$, poiché $\lvert 0.5 x_1 + x_2 \rvert \le 0.5 \lVert \mathbf{x} \rVert + \lVert \mathbf{x} \rVert/4$.

## Il metodo di Newton per i sistemi

Vicino a $\mathbf{x}_n$ si ha $\mathbf{f}(\mathbf{x}_n + \mathbf{s}) \approx \mathbf{f}(\mathbf{x}_n) + J_{\mathbf{f}}(\mathbf{x}_n) \mathbf{s}$, con la [[jacobian-matrix|matrice jacobiana]] della @def:jacobian-matrix. Uguagliando a $\mathbf{0}$ il secondo membro si trova il passo.

::: definition def:nle-newton-system (Metodo di Newton per i sistemi)
Sia $\mathbf{f} : D \to \mathbb{R}^n$ differenziabile su un aperto $D \subseteq \mathbb{R}^n$. Il **metodo di Newton per i sistemi** risolve il sistema lineare
$$ J_{\mathbf{f}}(\mathbf{x}_n) \, \mathbf{s}_n = -\mathbf{f}(\mathbf{x}_n) $$ {#eq:nle-newton-system}
e prende $\mathbf{x}_{n + 1} = \mathbf{x}_n + \mathbf{s}_n$, purché $J_{\mathbf{f}}(\mathbf{x}_n)$ sia invertibile.
:::

::: lean def:nle-newton-system
:::

Un passo richiede un valore di $\mathbf{f}$, una jacobiana con $n^2$ elementi e la soluzione di un sistema lineare con eliminazione di Gauss, circa $\tfrac23 n^3$ operazioni (Capitolo 7). In Go, con la norma del massimo del passo come test:

```go file=examples/C1/roots/system.go region=newton-system
x := xs[n]
fx := F(x)
for i := range fx {
    fx[i] = -fx[i]
}
s := Solve(J(x), fx) // J(x) s = -F(x)
xn := make([]float64, len(x))
size := 0.0
for i := range x {
    xn[i] = x[i] + s[i]
    size = math.Max(size, math.Abs(s[i]))
}
xs = append(xs, xn)
if size <= tol {
    break
}
```

Un caso contrario: risolvere la prima equazione rispetto a $x$ con $y$ fissa, poi la seconda rispetto a $y$ con $x$ fissa, non è il metodo di Newton. Quel metodo ignora il legame tra le incognite e in generale converge solo linearmente.

::: theorem thm:nle-newton-system (Convergenza locale del metodo di Newton per i sistemi) {lean="none: the proof needs the mean value inequality for the Jacobian matrix and the Banach lemma on inverses at each step, and it is long"}
Sia $\mathbf{f}$ continuamente differenziabile su un aperto convesso $D$ con $\mathbf{f}(\mathbf{p}) = \mathbf{0}$. Usa la norma euclidea e la norma di matrice associata. Per $J = J_{\mathbf{f}}$ valga $\lVert J(\mathbf{p})^{-1} \rVert \le \beta$ e $\lVert J(\mathbf{x}) - J(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert$ su $D$. Sia $B \subseteq D$ la palla di centro $\mathbf{p}$ e raggio $r < 1/(2 \beta \gamma)$. Allora da ogni $\mathbf{x}_0 \in B$ il metodo di Newton resta in $B$, converge a $\mathbf{p}$ e $\mathbf{e}_n = \mathbf{x}_n - \mathbf{p}$ soddisfa
$$ \lVert \mathbf{e}_{n + 1} \rVert \le 2 \beta \gamma \lVert \mathbf{e}_n \rVert^2 . $$ {#eq:nle-newton-system-bound}
:::

::: proof
Per $\mathbf{x} \in B$ poni $E = J(\mathbf{p})^{-1} (J(\mathbf{p}) - J(\mathbf{x}))$. Allora $\lVert E \rVert \le \beta \gamma r < \tfrac12$ e $J(\mathbf{x}) = J(\mathbf{p})(I - E)$. Per la @prop:man-neumann $J(\mathbf{x})$ è invertibile con $\lVert J(\mathbf{x})^{-1} \rVert \le \beta/(1 - \tfrac12) = 2\beta$.

Sia $\mathbf{x}_n \in B$. Dall'@eq:nle-newton-system e da $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ segue
$$ \mathbf{e}_{n + 1} = J(\mathbf{x}_n)^{-1} \bigl( \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{x}_n) \bigr) , \qquad \boldsymbol{\varphi}(\mathbf{y}) = \mathbf{f}(\mathbf{y}) - J(\mathbf{x}_n) \mathbf{y} . $$
Sul segmento da $\mathbf{x}_n$ a $\mathbf{p}$ la derivata $J(\mathbf{y}) - J(\mathbf{x}_n)$ di $\boldsymbol{\varphi}$ ha norma al più $\gamma \lVert \mathbf{e}_n \rVert$. La [[mean-value-inequality|disuguaglianza del valor medio]] (@thm:mean-value-inequality) dà $\lVert \boldsymbol{\varphi}(\mathbf{p}) - \boldsymbol{\varphi}(\mathbf{x}_n) \rVert \le \gamma \lVert \mathbf{e}_n \rVert^2$, e quindi l'@eq:nle-newton-system-bound. Inoltre $\lVert \mathbf{e}_{n + 1} \rVert \le 2 \beta \gamma r \lVert \mathbf{e}_n \rVert$ con $2 \beta \gamma r < 1$, quindi $\mathbf{x}_{n + 1} \in B$ e $\mathbf{e}_n \to \mathbf{0}$.
:::

Per la circonferenza e la parabola $J_{\mathbf{f}}(x, y)$ ha le righe $(2x, 2y)$ e $(2x, -1)$. Da $(1, 1)$ il primo passo risolve $2 s_1 + 2 s_2 = 2$, $2 s_1 - s_2 = 1$, quindi $\mathbf{x}_1 = (5/3, 4/3)$. Il punto di intersezione ha $y = (\sqrt{13} - 1)/2$ e $x = \sqrt{y + 1}$. L'esempio in Go stampa $n$, $\mathbf{x}_n$ e l'errore in norma del massimo:

```text
0 1 1 5.2e-01
1 1.6666666666666667 1.3333333333333333 1.5e-01
2 1.5242424242424242 1.3030303030303032 6.8e-03
3 1.5175048765213659 1.3027756557168322 1.5e-05
4 1.5174899136257489 1.3027756377319948 7.4e-11
5 1.5174899135519797 1.3027756377319946 0.0e+00
6 1.5174899135519797 1.3027756377319946 0.0e+00
```

I rapporti $\lVert \mathbf{e}_{n + 1} \rVert / \lVert \mathbf{e}_n \rVert^2$ si stabilizzano intorno a $0.33$. La @fig:nle-system mostra i punti.

::: figure fig:nle-system {fig=c1-nle-system width=0.9}
Metodo di Newton per la circonferenza $x^2 + y^2 = 4$ e la parabola $y = x^2 - 1$. Nel primo riquadro: le due curve si incontrano in circa $(\pm 1.517, 1.303)$. Nel secondo: la zona ingrandita, con i passi da $(1, 1)$ a $(5/3, 4/3)$, poi a $(1.524, 1.303)$ e infine fino al punto di intersezione.
:::

## Ipotesi sul punto iniziale e passi più economici

Il @thm:nle-newton-system presuppone fatti sulla radice incognita. L. Kantorovich ha dimostrato un teorema con ipotesi solo sul punto iniziale [@kantorovich1948; @ortega2000]. Sia $\lVert J(\mathbf{x}_0)^{-1} \rVert \le \beta$, sia il primo passo abbia lunghezza $\eta$ e sia $J$ lipschitziana con costante $\gamma$. Se $h = \beta \gamma \eta \le \tfrac12$ e la palla centrata in $\mathbf{x}_0$ di raggio $(1 - \sqrt{1 - 2h})/(\beta \gamma)$ è contenuta in $D$, allora esiste una radice e il metodo di Newton partendo da $\mathbf{x}_0$ converge a essa.

Quando la jacobiana è costosa, il metodo della corda mantiene $J(\mathbf{x}_0)$ per tutti i passi, così una sola fattorizzazione LU serve per tutti, e converge linearmente. Le differenze finite possono sostituire le derivate. Il metodo di C. Broyden corregge la matrice con un addendo di rango uno a ogni passo e converge superlinearmente [@broyden1965; @kelley2003].

::: pitfall pit:nle-inverse
Non calcolare $J_{\mathbf{f}}(\mathbf{x}_n)^{-1}$. Risolvi l'@eq:nle-newton-system, che costa meno ed è più accurato. Se la convergenza è lineare quando dovrebbe essere quadratica, controlla prima la jacobiana con le differenze finite.
:::

::: check chk:nle-systems
1. Scrivi $J_{\mathbf{f}}$ per $\mathbf{f}(x, y) = (x y - 1, x - y)$ ed esegui un passo da $(2, 1)$.
2. Perché il @thm:nle-newton-system richiede $r < 1/(2 \beta \gamma)$ e non solo che $J_{\mathbf{f}}(\mathbf{p})$ sia invertibile?
3. Che cosa guadagna e che cosa perde il metodo della corda?
:::
