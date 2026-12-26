---
title: Il teorema della funzione inversa
source: content/N7-functional-analysis/05-baire-at-work/07-omap-inverse-function.md
source_hash: "c397cf6c"
translator: agent
reviewed_by: ""
---

Il teorema della funzione inversa di N3 chiede che la derivata $D f(a)$ sia invertibile, cioè una biiezione con inversa limitata. Le note di N3 promettevano che basta una biiezione. Negli esempi è spesso facile risolvere l'equazione lineare $D f(a) h = k$, ma difficile stimare la soluzione.

::: corollary cor:omap-inverse-function (Teorema della funzione inversa con derivata biiettiva)
Siano $X$ e $Y$ spazi di Banach, sia $U \subseteq X$ aperto, sia $f \colon U \to Y$ di classe $C^1$, e sia $a \in U$. Se $D f(a)$ è una biiezione di $X$ su $Y$, allora $f$ ha un'inversa locale di classe $C^1$ in $a$ (@def:bder-local-inverse).
:::

::: proof
$D f(a)$ è una biiezione limitata tra spazi di Banach, quindi la sua inversa è limitata per il @thm:omap-bounded-inverse. Dunque $D f(a)$ è invertibile e si può applicare il @thm:bder-inverse-function.
:::

::: lean cor:omap-inverse-function
:::

Allo stesso modo, il metodo di Newton (@thm:bder-newton) converge in un intorno di uno zero $p$ di $f$ in cui $D f(p)$ è una biiezione e $D f$ è di Lipschitz.

## Un'equazione di Volterra non lineare

Sia $X = C[0, 1]$ con la norma del sup, e sia $(V f)(x) = \int_0^x f$, l'operatore di Volterra della @def:bop-volterra sulle funzioni continue. Allora $\lVert V f \rVert_\infty \le \lVert f \rVert_\infty$. Risolviamo
$$ u + V(u^2) = g , \qquad \text{cioè} \qquad u(x) + \int_0^x u(t)^2 \, dt = g(x) , $$ {#eq:omap-volterra-equation}
per un dato $g \in C[0, 1]$. Sia $F(u) = u + V(u^2)$. Allora $F(a + h) - F(a) = h + 2 V(a h) + V(h^2)$, e $\lVert V(h^2) \rVert_\infty \le \lVert h \rVert_\infty^2$. Quindi $F$ è differenziabile con
$$ D F(a) h = h + 2 V(a h) , $$
e $\lVert D F(a) - D F(b) \rVert \le 2 \lVert a - b \rVert_\infty$. Dunque $F$ è di classe $C^1$ e $D F$ è di Lipschitz.

Per mostrare che $D F(a)$ è una biiezione, sia $k \in C[0, 1]$ e cerchiamo $h$ tale che $h + 2 V(a h) = k$. Sia $w = V(a h)$. Allora $h = k - 2 w$, e $w$ risolve l'equazione differenziale lineare $w' = a h = a (k - 2 w)$ con $w(0) = 0$. Posto $A = V a$, la sua unica soluzione è
$$ w(x) = \int_0^x e^{-2 (A(x) - A(t))} \, a(t) \, k(t) \, dt . $$
Viceversa, questa $w$ è di classe $C^1$ con $w(0) = 0$ e $w' = a (k - 2 w)$, quindi $h = k - 2 w$ è continua con $V(a h) = w$ e $h + 2 V(a h) = k$. Se $k = 0$, la stessa equazione dà $w = 0$ e $h = 0$. Dunque $D F(a)$ è una biiezione per ogni $a \in C[0, 1]$. Non abbiamo dovuto stimare la sua inversa. Per il @cor:omap-inverse-function, per ogni $a$ e ogni $g$ vicino a $F(a)$, l'@eq:omap-volterra-equation ha una e una sola soluzione $u$ vicina ad $a$, e $u$ dipende da $g$ in modo di classe $C^1$.

## Il teorema è locale

Il corollario dà un'inversa locale di $F$ in ogni punto, eppure $F$ non è suriettiva. Sia $g(x) = -3 x$, e sia $u \in C[0, 1]$ una soluzione dell'@eq:omap-volterra-equation. Allora $u = g - V(u^2)$ è di classe $C^1$, con $u(0) = 0$ e $u' = -3 - u^2$. La funzione $v = \arctan(u / \sqrt3)$ soddisfa $v(0) = 0$ e
$$ v' = \frac{\sqrt3 \, u'}{3 + u^2} = -\sqrt3 , $$
quindi $v(x) = -\sqrt3 \, x$ e $u(x) = -\sqrt3 \tan(\sqrt3 \, x)$. Ma $|v| < \frac{\pi}{2}$, e $\sqrt3 > \frac{\pi}{2}$, quindi $v(1)$ non può essere $-\sqrt3$. Dunque non esiste una soluzione continua, e $g$ non è nell'immagine di $F$. La soluzione dell'equazione differenziale tende a $-\infty$ in $x = \pi / (2 \sqrt3) \approx 0.907$. Ogni punto di $C[0, 1]$ ha un intorno che $F$ manda in modo biunivoco su un insieme aperto, ma questi insiemi aperti non ricoprono $C[0, 1]$. Per $g(x) = -c x$ con $c > 0$, lo stesso ragionamento mostra che una soluzione esiste esattamente quando $\sqrt{c} < \frac{\pi}{2}$, cioè quando $c < \pi^2 / 4 \approx 2.47$. La @fig:omap-blowup mostra le soluzioni per $c = 1, 2, 3$.

::: figure fig:omap-blowup {fig=n7-omap-blowup width=0.6}
Le soluzioni $u(x) = -\sqrt{c} \tan(\sqrt{c} \, x)$ di $u' = -c - u^2$ con $u(0) = 0$. Per $c = 1$ e $c = 2$ sono continue su $[0, 1]$ e risolvono $u + V(u^2) = -c x$. Per $c = 3$ la soluzione tende a $-\infty$ prima della linea tratteggiata in $x = \pi / (2 \sqrt3)$.
:::

Il corollario non dice quanto sono grandi gli intorni. Vicino ad $a = 0$ un ragionamento diretto dà una stima. Lì $F(0) = 0$ e $D F(0) = I$, e l'equazione è $u = \Phi(u)$ con $\Phi(u) = g - V(u^2)$. Sia $\lVert g \rVert_\infty < \frac14$, sia $R = 2 \lVert g \rVert_\infty$, e sia $\bar B$ la palla chiusa di centro $0$ e raggio $R$. Per $u, w \in \bar B$,
$$ \lVert \Phi(u) \rVert_\infty \le \lVert g \rVert_\infty + R^2 \le R , \qquad \lVert \Phi(u) - \Phi(w) \rVert_\infty \le \lVert u + w \rVert_\infty \lVert u - w \rVert_\infty \le 2 R \lVert u - w \rVert_\infty , $$
e $2 R < 1$. La palla $\bar B$ è completa, quindi per il @thm:cmap-banach l'equazione ha una e una sola soluzione in $\bar B$. La funzione $g(x) = -3 x$ qui sopra ha norma $3$, ben fuori da questa palla.

## Il metodo di Newton

Un passo di Newton da $u_k$ risolve $D F(u_k)(u_{k+1} - u_k) = g - F(u_k)$. Aggiungi $u_k + 2 V(u_k^2)$ a entrambi i membri e porta il termine $V(u_k^2)$ a sinistra: ottieni l'equazione di Volterra lineare
$$ u_{k+1} + V(2 u_k u_{k+1} - u_k^2) = g . $$
Su una griglia, la formula dei trapezi la trasforma in una passata da sinistra a destra. L'equazione in $x_i$ contiene solo i valori in $x_0, \dots, x_i$. Quindi ogni passo sulla griglia risolve un'equazione lineare in un'incognita, con coefficiente $1 + \tau \, a(x_i)$, che non è $0$ quando $\tau \lVert a \rVert_\infty < 1$.

::: algorithm alg:omap-newton (Metodo di Newton per l'equazione di Volterra)
1. dato $g$, il numero $m$ di passi sulla griglia e il numero di passi di Newton
2. sia $\tau = 1/m$, $x_i = i \tau$ e $u_0 = 0$
3. per ogni passo di Newton, sia $a = u_k$, e calcola $v = u_{k+1}$ nei punti della griglia:
4. | sia $v(x_0) = g(0)$
5. | per $i = 1, \dots, m$, sostituisci $\int_0^{x_i} (2 a v - a^2)$ con la somma della formula dei trapezi, e risolvi l'equazione lineare per $v(x_i)$
6. restituisci le iterate $u_0, u_1, \ldots$
:::

```go file=examples/N7/baire/baire.go region=newton
tau := 1 / float64(m)
a := make([]float64, m+1) // u_0 = 0
iterates := [][]float64{a}
for k := 0; k < steps; k++ {
    u := make([]float64, m+1)
    u[0] = g(0)
    sum := 0.0 // the trapezoid sum of 2 a u - a^2 up to the last point
    for i := 1; i <= m; i++ {
        f0 := 2*a[i-1]*u[i-1] - a[i-1]*a[i-1]
        sum += tau / 2 * f0
        // u_i + sum + (tau/2)(2 a_i u_i - a_i^2) = g(x_i)
        u[i] = (g(float64(i)*tau) - sum + tau/2*a[i]*a[i]) / (1 + tau*a[i])
        sum += tau / 2 * (2*a[i]*u[i] - a[i]*a[i])
    }
    iterates = append(iterates, u)
    a = u
}
return iterates
```

Per $g(x) = x/2$ l'equazione dice $u(0) = 0$ e $u' = \frac12 - u^2$. La sua soluzione è $u(x) = \tanh(x/\sqrt2)/\sqrt2$. Il primo passo dà $u_1 = g$. Con $m = 16000$ gli errori $\lVert u_k - u \rVert_\infty$ per $k = 0, 1, 2, 3$ sono $0.4305$, $0.0695$, $6.66 \cdot 10^{-4}$ e $3.07 \cdot 10^{-8}$. Il numero di cifre esatte circa raddoppia a ogni passo, come prevede il @thm:bder-newton, finché non prevale l'errore della griglia. La @fig:omap-newton mostra le iterate e gli errori.

::: figure fig:omap-newton {fig=n7-omap-newton width=0.95}
Metodo di Newton per $u + V(u^2) = x/2$. A sinistra: la prima iterata $u_1 = x/2$ e la soluzione $u(x) = \tanh(x/\sqrt2)/\sqrt2$. A destra: gli errori $\lVert u_k - u \rVert_\infty$ su scala logaritmica, decrescono quadraticamente.
:::

::: check chk:omap-inverse-function
1. Trova $D G(a)$ per $G(u) = u + V(u^3)$ su $C[0, 1]$.
2. Per la costante $a = c$, risolvi $h + 2 c V h = k$ per $h$ usando la formula per $w$.
3. Dove si usa, nella dimostrazione del @cor:omap-inverse-function, che $Y$ è completo?
:::
