---
title: La convoluzione e i mollificatori
source: content/N6-measure/08-lp-spaces/06-lsp-convolution.md
source_hash: "20d1a586"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 ha definito la convoluzione $(f * g)(x) = \int f(x - y) \, g(y) \, dy$ di due funzioni integrabili su $\mathbb{R}^n$ (@def:fub-convolution). La stessa formula definisce $f * g$ per $f \in L^1$ e $g \in L^p$, in ogni $x$ dove l'integrale converge assolutamente. Per la @prop:lint-translation, il cambio di variabile $y \mapsto x - y$ dà $(f * g)(x) = \int f(y) \, g(x - y) \, dy$. Quindi $f * g$ è una media di traslazioni di $g$, con pesi $f(y)$.

## La disuguaglianza di Young

::: proposition prop:lsp-young-convolution (Disuguaglianza di Young per la convoluzione)
Sia $1 \le p \le \infty$, $f \in L^1(\mathbb{R}^n)$ e $g \in L^p(\mathbb{R}^n)$. Allora $(f * g)(x)$ converge assolutamente per quasi ogni $x$, e
$$ \lVert f * g \rVert_p \le \lVert f \rVert_1 \, \lVert g \rVert_p . $$ {#eq:lsp-young-convolution}
:::

::: proof
Per $p = \infty$, $\int |f(y)| \, |g(x - y)| \, dy \le \lVert f \rVert_1 \lVert g \rVert_\infty$ per ogni $x$. Sia $p < \infty$, con $q$ coniugato di $p$, e sia $F(x) = \int |f(y)| \, |g(x - y)| \, dy$. Per $p > 1$, scrivi $|f| \, |g(x - \cdot)| = |f|^{1/q} \cdot |f|^{1/p} |g(x - \cdot)|$. La disuguaglianza di Hölder dà
$$ F(x)^p \le \lVert f \rVert_1^{p/q} \int |f(y)| \, |g(x - y)|^p \, dy , $$
e per $p = 1$, dove $\frac{p}{q} = 0$, si ha un'uguaglianza. Integra rispetto a $x$ e scambia l'ordine con il teorema di Tonelli, con versioni misurabili di $f$ e $g$ come nella @prop:fub-convolution-l1:
$$ \int F^p \le \lVert f \rVert_1^{p/q} \int |f(y)| \Big( \int |g(x - y)|^p \, dx \Big) dy = \lVert f \rVert_1^{p/q + 1} \lVert g \rVert_p^p = \lVert f \rVert_1^p \, \lVert g \rVert_p^p . $$
Quindi $F < \infty$ quasi ovunque, e $|f * g| \le F$ dà l'@eq:lsp-young-convolution.
:::

## I mollificatori

La convoluzione con una gobba stretta di massa totale $1$ sostituisce ogni valore di $g$ con una media dei valori vicini. Così $g$ diventa più liscia e cambia poco.

::: definition def:lsp-mollifier (Mollificatore)
Un **mollificatore** su $\mathbb{R}^n$ è una funzione $\varphi \ge 0$ con derivate di ogni ordine, nulla per $|x| \ge 1$ e con $\int \varphi = 1$. Per $\varepsilon > 0$ si pone $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$.
:::

La funzione $\varphi_\varepsilon$ è $0$ per $|x| \ge \varepsilon$, e $\int \varphi_\varepsilon = 1$ per la @prop:lint-translation. L'esempio standard è $\varphi(x) = c \, e^{-1/(1 - |x|^2)}$ per $|x| < 1$ e $\varphi(x) = 0$ altrimenti. Come $e^{-1/t}$ in $t = 0$, questa funzione ha derivate di ogni ordine. Su $\mathbb{R}$ la costante è $c \approx 2.2523$.

Prendi $g = \mathbf{1}_{[0, 1]}$ su $\mathbb{R}$. Allora $(g * \varphi_\varepsilon)(x) = \int_{x - 1}^{x} \varphi_\varepsilon(y) \, dy$, che sale da $0$ a $1$ su $[-\varepsilon, \varepsilon]$ e scende di nuovo su $[1 - \varepsilon, 1 + \varepsilon]$. La @fig:lsp-mollifier la disegna per tre valori di $\varepsilon$.

::: figure fig:lsp-mollifier {fig=n6-lsp-mollifier width=0.95}
A sinistra: i mollificatori $\varphi_\varepsilon$ su $\mathbb{R}$ per $\varepsilon = \frac12, \frac14, \frac18$, ciascuno con area $1$. A destra: $\mathbf{1}_{[0, 1]}$ (tratteggiata) e i suoi regolarizzati $\mathbf{1}_{[0, 1]} * \varphi_\varepsilon$ per gli stessi $\varepsilon$. Ogni regolarizzato differisce da $\mathbf{1}_{[0, 1]}$ solo a distanza minore di $\varepsilon$ dai due salti.
:::

Per $\varepsilon \le \frac12$ l'errore in $L^1$ è $2 \varepsilon \int |y| \varphi(y) \, dy \approx 0.669 \, \varepsilon$ (@exr:lsp-mollify-error). L'@alg:lsp-mollify lo calcola su una griglia.

::: algorithm alg:lsp-mollify (Regolarizzazione di una funzione a gradini)
1. dati $\varepsilon$ e il passo della griglia $h = \frac1N$
2. elenca i punti $y_j = j h$ con $|y_j| < \varepsilon$, e i pesi $w_j = \varphi(y_j / \varepsilon)$, divisi per la loro somma
3. per ogni punto medio $x_i$ della griglia su $[-1, 2]$
4. | poni $u_i = \sum_j w_j \, g(x_i - y_j)$ con $g = \mathbf{1}_{[0, 1]}$
5. restituisci $E = h \sum_i |u_i - g(x_i)|$, l'errore in $L^1$
:::

I passi da 2 a 5 sono queste righe del pacchetto Go `lp`.

```go file=examples/N6/lp/lp.go region=mollify
var ys, ws []float64
total := 0.0
for j := -n; j <= n; j++ {
    y := float64(j) * h
    if w := Bump(y / eps); w > 0 {
        ys, ws = append(ys, y), append(ws, w)
        total += w
    }
}
errL1 := 0.0
for i := 0; i < 3*n; i++ {
    x := -1 + (float64(i)+0.5)*h
    u := 0.0
    for j, y := range ys {
        u += ws[j] / total * f(x-y)
    }
    errL1 += math.Abs(u-f(x)) * h
}
```

Con $N = 4096$ restituisce circa $0.334$, $0.167$, $0.084$ e $0.042$ per $\varepsilon = \frac12, \frac14, \frac18, \frac1{16}$. L'errore si dimezza quando si dimezza $\varepsilon$, e i test del pacchetto lo confrontano con $0.669 \, \varepsilon$.

::: proposition prop:lsp-mollify (Regolarizzazione)
Sia $\varphi$ un mollificatore, $1 \le p < \infty$ e $g \in L^p(\mathbb{R}^n)$. Allora $g * \varphi_\varepsilon$ è definita e continua su tutto $\mathbb{R}^n$, e $\lVert g * \varphi_\varepsilon - g \rVert_p \to 0$ per $\varepsilon \to 0$.
:::

::: proof
Sia $q$ il coniugato di $p$. Per la disuguaglianza di Hölder, $\int |g(x - y)| \varphi_\varepsilon(y) \, dy \le \lVert g \rVert_p \lVert \varphi_\varepsilon \rVert_q$, che è finita. Quindi $g * \varphi_\varepsilon(x)$ è definita per ogni $x$, e nello stesso modo
$$ |g * \varphi_\varepsilon(x + z) - g * \varphi_\varepsilon(x)| \le \int |g(x + z - y) - g(x - y)| \, \varphi_\varepsilon(y) \, dy \le \lVert \tau_z g - g \rVert_p \lVert \varphi_\varepsilon \rVert_q , $$
che tende a $0$ per $z \to 0$ per la @prop:lsp-translation.

Per la seconda affermazione, $g * \varphi_\varepsilon(x) - g(x) = \int \big( g(x - y) - g(x) \big) \varphi_\varepsilon(y) \, dy$, poiché $\int \varphi_\varepsilon = 1$. La misura $\varphi_\varepsilon(y) \, dy$ è una misura di probabilità, e $t \mapsto |t|^p$ è convessa. Quindi la disuguaglianza di Jensen dà, per quasi ogni $x$,
$$ |g * \varphi_\varepsilon(x) - g(x)|^p \le \int |g(x - y) - g(x)|^p \, \varphi_\varepsilon(y) \, dy . $$
Integra rispetto a $x$ e usa il teorema di Tonelli:
$$ \lVert g * \varphi_\varepsilon - g \rVert_p^p \le \int \lVert \tau_{-y} g - g \rVert_p^p \, \varphi_\varepsilon(y) \, dy \le \sup_{|y| \le \varepsilon} \lVert \tau_{-y} g - g \rVert_p^p , $$ {#eq:lsp-mollify-bound}
che tende a $0$ per $\varepsilon \to 0$ per la @prop:lsp-translation.
:::

In realtà $g * \varphi_\varepsilon$ ha derivate di ogni ordine: deriva $\int g(y) \varphi_\varepsilon(x - y) \, dy$ sotto il segno di integrale (@thm:mct-parameter-derivative). Vicino a un punto $x_0$, l'inviluppo è $|g|$ sulla palla $|y - x_0| \le \varepsilon + 1$ moltiplicato per una maggiorazione della derivata di $\varphi_\varepsilon$, e $|g|$ è integrabile su una palla per la @prop:lsp-inclusions. Se $g$ è $0$ fuori da un insieme limitato, lo è anche $g * \varphi_\varepsilon$. Con il @thm:lsp-dense questo mostra che le funzioni a supporto compatto e con derivate di ogni ordine sono dense in $L^p(\mathbb{R}^n)$ per $p < \infty$.

::: check chk:lsp-convolution
1. Sia $f = \mathbf{1}_{[0, 1]}$ e $g = \mathbf{1}_{[0, 2]}$. Verifica l'@eq:lsp-young-convolution per $p = \infty$ e per $p = 1$.
2. In quali punti la funzione $\mathbf{1}_{[0, 1]} * \varphi_\varepsilon$ vale $1$, per $\varepsilon < \frac12$?
3. Perché $g * \varphi_\varepsilon(x)$ è definita per ogni $x$, e non solo quasi ovunque?
:::
