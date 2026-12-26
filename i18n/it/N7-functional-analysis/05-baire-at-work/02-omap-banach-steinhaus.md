---
title: Il teorema di Banach-Steinhaus
source: content/N7-functional-analysis/05-baire-at-work/02-omap-banach-steinhaus.md
source_hash: "a0694fb3"
translator: agent
reviewed_by: ""
---

Molti metodi di analisi approssimano un operatore $T$ con operatori più semplici $T_n$: somme parziali di una serie, formule di quadratura per un integrale, matrici finite per un operatore integrale. Il metodo funziona se $T_n x \to T x$ per ogni $x$. Questa sezione mostra che sono le norme dei $T_n$ a decidere.

::: definition def:omap-strong-convergence (Convergenza forte)
Siano $X$ e $Y$ spazi normati e siano $T_n, T \in B(X, Y)$. La successione $(T_n)$ converge fortemente a $T$ se $T_n x \to T x$ per ogni $x \in X$. Converge in norma a $T$ se $\lVert T_n - T \rVert \to 0$.
:::

::: lean def:omap-strong-convergence
:::

La convergenza in norma implica la convergenza forte, poiché $\lVert T_n x - T x \rVert \le \lVert T_n - T \rVert \lVert x \rVert$. Il viceversa è falso. Sia $L$ l'operatore di shift a sinistra $(x_1, x_2, \ldots) \mapsto (x_2, x_3, \ldots)$ su $\ell^2$. Allora $\lVert L^n x \rVert^2 = \sum_{k > n} x_k^2 \to 0$ per ogni $x$, quindi $L^n \to 0$ fortemente. Ma $L^n e_{n+1} = e_1$, quindi $\lVert L^n \rVert = 1$ per ogni $n$.

::: theorem thm:omap-banach-steinhaus (Teorema di Banach-Steinhaus)
Siano $X$ e $Y$ spazi di Banach e siano $T_n \in B(X, Y)$. Le due condizioni seguenti sono equivalenti.

1. La successione $T_n x$ converge per ogni $x \in X$.
2. $\sup_n \lVert T_n \rVert < \infty$ e $T_n x$ converge per ogni $x$ in un sottoinsieme denso $D$ di $X$.

Se valgono, allora $T x = \lim_n T_n x$ definisce un operatore $T \in B(X, Y)$ con $\lVert T \rVert \le \liminf_n \lVert T_n \rVert$, e $T_n \to T$ fortemente.
:::

::: proof
Se vale la condizione 1, la successione $(T_n x)$ è limitata per ogni $x$, e il @thm:baire-uniform-boundedness limita le norme. La condizione 2 segue con $D = X$.

Supponi che valga la condizione 2 con $C = \sup_n \lVert T_n \rVert$. Sia $x \in X$ e $\varepsilon > 0$, e scegli $d \in D$ con $\lVert x - d \rVert < \varepsilon$. Allora
$$ \lVert T_n x - T_m x \rVert \le \lVert T_n (x - d) \rVert + \lVert T_n d - T_m d \rVert + \lVert T_m (d - x) \rVert \le 2 C \varepsilon + \lVert T_n d - T_m d \rVert . $$
L'ultimo termine è minore di $\varepsilon$ per $m$ e $n$ grandi. Quindi $(T_n x)$ è una successione di Cauchy e converge poiché $Y$ è completo. Il limite $T$ è lineare, e $\lVert T x \rVert = \lim_n \lVert T_n x \rVert \le \liminf_n \lVert T_n \rVert \, \lVert x \rVert$.
:::

::: lean thm:omap-banach-steinhaus
:::

La disuguaglianza per $\lVert T \rVert$ può essere stretta: le potenze $L^n$ dell'operatore di shift a sinistra hanno norma $1$ e limite $0$. La dimostrazione di 2 da 1 usa la completezza di $X$, e la dimostrazione di 1 da 2 usa la completezza di $Y$. Nella condizione 2 al posto di $D$ va bene anche un insieme che genera un sottospazio denso, poiché l'insieme degli $x$ per cui $T_n x$ converge è un sottospazio. Questa è la forma del teorema che Banach e Steinhaus dimostrarono nel 1927, ed è il **teorema di Banach-Steinhaus**.

## Somme parziali di Fourier

Sia $C_{2\pi}$ lo spazio di Banach delle funzioni continue $f$ su $[-\pi, \pi]$ con $f(-\pi) = f(\pi)$, munito della norma del sup, e sia $S_n f$ la $n$-esima somma parziale della serie di Fourier di $f$. N3 ha mostrato che $f \mapsto S_n f(0)$ ha norma $L_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} |D_n|$ (@prop:baire-lebesgue-constants). Una traslazione di $f$ porta il punto $0$ in qualsiasi altro punto, quindi $\lVert S_n \rVert = L_n$ come operatore su $C_{2\pi}$. Le somme parziali convergono sui polinomi trigonometrici, che sono densi per il @cor:sw-trigonometric. Ma $L_n \ge \frac{4}{\pi^2} \log(n + 1)$ per l'@eq:baire-lebesgue-constants. Quindi per il @thm:omap-banach-steinhaus, $S_n f$ per qualche $f \in C_{2\pi}$ non converge uniformemente. L'algoritmo seguente calcola $L_n$.

::: algorithm alg:omap-lebesgue (Costanti di Lebesgue)
1. dato $n \ge 1$ e un numero pari $m$ di passi
2. gli zeri $t_j = 2 \pi j / (2n + 1)$ di $D_n(t) = \sin((n + \frac12) t) / \sin \frac{t}{2}$ dividono $[0, \pi]$ in intervalli su cui $D_n$ ha un solo segno
3. integra $|D_n|$ su ogni intervallo con la regola di Simpson con $m$ passi
4. restituisci la somma degli integrali divisa per $\pi$
:::

```go file=examples/N7/baire/baire.go region=lebesgue
total := 0.0
for j := 0; j <= n; j++ {
    a := 2 * math.Pi * float64(j) / float64(2*n+1)
    b := math.Min(2*math.Pi*float64(j+1)/float64(2*n+1), math.Pi)
    h := (b - a) / float64(m)
    s := math.Abs(dirichlet(n, a)) + math.Abs(dirichlet(n, b))
    for i := 1; i < m; i++ {
        c := 2.0
        if i%2 == 1 {
            c = 4
        }
        s += c * math.Abs(dirichlet(n, a+float64(i)*h))
    }
    total += s * h / 3
}
return total / math.Pi
```

Dà $L_{10} = 2.2234$, $L_{100} = 3.1388$ e $L_{1000} = 4.0702$. Le costanti crescono come $\frac{4}{\pi^2} \log n$. Crescono lentamente, ma non sono limitate.

Le medie delle somme parziali si comportano meglio. Per l'@eq:baire-dirichlet-kernel e una traslazione $S_k f(x) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(x - t) D_k(t) \, dt$. Le medie di Fejér $\sigma_n f = (S_0 f + \dots + S_n f)/(n + 1)$ hanno la stessa forma con il nucleo $K_n = (D_0 + \dots + D_n)/(n + 1)$. L'identità $2 \sin \frac{t}{2} \sin (k + \frac12) t = \cos k t - \cos (k + 1) t$ permette di cancellare i termini a catena, e
$$ K_n(t) = \frac{1}{n + 1} \, \frac{\sin^2 \big( (n + 1) t / 2 \big)}{\sin^2 (t/2)} \ge 0 . $$
Poiché $K_n \ge 0$ e $\frac{1}{2\pi} \int_{-\pi}^{\pi} K_n = 1$, si ottiene $\lVert \sigma_n \rVert = 1$. Sui polinomi trigonometrici le medie convergono, poiché $\sigma_n \cos k x = \big( 1 - \frac{k}{n + 1} \big) \cos k x$ per $k \le n$, e lo stesso vale per $\sin k x$. Quindi per il @thm:omap-banach-steinhaus, $\sigma_n f \to f$ uniformemente per ogni $f \in C_{2\pi}$. Questo è il teorema di Fejér. Le somme parziali non vanno bene perché le loro norme crescono, le medie invece sì perché le loro norme restano uguali a $1$. La @fig:omap-kernels confronta i due nuclei.

::: figure fig:omap-kernels {fig=n7-omap-kernels width=0.95}
Il nucleo di Dirichlet $D_8$ (a sinistra) e il nucleo di Fejér $K_8$ (a destra) sulla stessa scala. Le onde negative di $D_n$ fanno crescere con $n$ la media di $|D_n|$. Il nucleo $K_n$ è positivo, quindi la media di $|K_n|$ è $1$.
:::

## Formule di quadratura

Una formula di quadratura sostituisce $\int_0^1 f$ con una somma $Q f = \sum_{j=0}^{m} w_j f(x_j)$, con nodi $x_0 < \dots < x_m$ in $[0, 1]$ e pesi reali $w_j$. Una successione di formule $Q_n$, con $m_n + 1$ nodi $x_{n, j}$ e pesi $w_{n, j}$, converge se $Q_n f \to \int_0^1 f$ per ogni $f \in C[0, 1]$.

::: proposition prop:omap-quadrature (Teorema di Pólya)
Le formule $Q_n$ convergono esattamente quando

1. $\sup_n \sum_j |w_{n, j}| < \infty$, e
2. $Q_n p \to \int_0^1 p$ per ogni polinomio $p$.
:::

::: proof
La formula $Q_n$ è un funzionale su $C[0, 1]$ con $|Q_n f| \le \sum_j |w_{n, j}| \, \lVert f \rVert_\infty$. Sia $f$ la funzione lineare a tratti con $f(x_{n, j}) = \operatorname{sign} w_{n, j}$, costante su $[0, x_{n, 0}]$ e su $[x_{n, m_n}, 1]$. Allora $\lVert f \rVert_\infty \le 1$ e $Q_n f = \sum_j |w_{n, j}|$. Quindi $\lVert Q_n \rVert = \sum_j |w_{n, j}|$. I polinomi sono densi in $C[0, 1]$ per il @thm:sw-weierstrass, e il @thm:omap-banach-steinhaus con $Y = \mathbb{R}$ e $T f = \int_0^1 f$ dà il risultato.
:::

::: lean prop:omap-quadrature
:::

Se i pesi sono positivi e $Q_n 1 = 1$, allora $\sum_j |w_{n, j}| = Q_n 1 = 1$, e la condizione 1 vale. Le formule di Gauss hanno pesi positivi, e la formula con $n$ nodi è esatta per i polinomi di grado minore di $2n$, come mostra il Capitolo 6 di C1. L'@exr:omap-polya-1933 ricava la conseguenza sulla loro convergenza. La formula di Newton-Cotes chiusa con $n + 1$ nodi usa i nodi equidistanti $j/n$, ed è esatta per i polinomi di grado al più $n$. Quindi soddisfa la condizione 2. I suoi pesi si ottengono dall'algoritmo seguente.

::: algorithm alg:omap-weights (Pesi di Newton-Cotes)
1. dato $n \ge 1$
2. per ogni $j = 0, \dots, n$, sviluppa il polinomio di Lagrange $\ell_j(x) = \prod_{i \ne j} (n x - i)/(j - i)$ con frazioni esatte
3. restituisci $w_j = \int_0^1 \ell_j$, usando $\int_0^1 x^k = 1/(k + 1)$
:::

```go file=examples/N7/baire/baire.go region=weights
w := make([]*big.Rat, n+1)
for j := 0; j <= n; j++ {
    // the coefficients of the Lagrange polynomial, lowest degree first
    p := []*big.Rat{big.NewRat(1, 1)}
    for i := 0; i <= n; i++ {
        if i == j {
            continue
        }
        // multiply by (x - i/n) / (j/n - i/n) = (n x - i) / (j - i)
        q := make([]*big.Rat, len(p)+1)
        for k := range q {
            q[k] = new(big.Rat)
        }
        d := big.NewRat(1, int64(j-i))
        for k, c := range p {
            t := new(big.Rat).Mul(c, d)
            q[k+1].Add(q[k+1], new(big.Rat).Mul(t, big.NewRat(int64(n), 1)))
            q[k].Sub(q[k], new(big.Rat).Mul(t, big.NewRat(int64(i), 1)))
        }
        p = q
    }
    // integrate over [0, 1]: x^k gives 1/(k + 1)
    w[j] = new(big.Rat)
    for k, c := range p {
        w[j].Add(w[j], new(big.Rat).Mul(c, big.NewRat(1, int64(k+1))))
    }
}
return w
```

Per $n \le 12$ i pesi sono negativi esattamente per $n = 8$ e $n \ge 10$. Con $9$ nodi il peso centrale è $-\frac{454}{2835}$, come mostra la @fig:omap-quadrature. Le somme $\sum_j |w_j|$ valgono $1.4512$ per $n = 8$, $3.0648$ per $n = 10$, $7.5317$ per $n = 12$, $58.46$ per $n = 16$, $544.18$ per $n = 20$ e $5626.4$ per $n = 24$. Pólya dimostrò che per qualche funzione continua $f$ le formule di Newton-Cotes non convergono, benché siano esatte per polinomi di grado sempre più alto [@polya1933]. Per la @prop:omap-quadrature questo significa che le somme $\sum_j |w_{n, j}|$ non sono limitate, come suggeriscono i numeri qui sopra.

::: figure fig:omap-quadrature {fig=n7-omap-quadrature width=0.95}
I pesi delle formule di Newton-Cotes chiuse (linee continue) con $9$ e $11$ nodi su $[0, 1]$, e quelli delle formule di Gauss (linee tratteggiate) con lo stesso numero di nodi. I pesi di Newton-Cotes cambiano segno e i loro valori assoluti crescono. I pesi di Gauss sono positivi.
:::

## Insiemi debolmente limitati e applicazioni bilineari

Il principio si applica anche a famiglie che non sono successioni di operatori. Un insieme $A$ in uno spazio normato $X$ è debolmente limitato se $\sup_{x \in A} |f(x)| < \infty$ per ogni $f \in X^*$.

::: proposition prop:omap-weakly-bounded (Gli insiemi debolmente limitati sono limitati)
Sia $X$ uno spazio normato. Ogni insieme debolmente limitato $A \subseteq X$ è limitato.
:::

::: lean prop:omap-weakly-bounded
:::

L'@exr:omap-weakly-bounded chiede di dimostrare la proposizione con l'immersione canonica di $X$ in $X^{**}$. In particolare, una successione $(x_n)$ tale che $f(x_n)$ converga per ogni $f \in X^*$ è limitata. Per esempio, i vettori unitari $e_n$ di $\ell^2$ soddisfano $f(e_n) \to 0$ per ogni $f \in (\ell^2)^*$, poiché per il @thm:hilb-riesz-frechet $f(e_n) = \langle y, e_n \rangle = y_n$ per un $y \in \ell^2$. Sono limitati, come dice la proposizione, ma nessuna sottosuccessione converge in norma, poiché $\lVert e_n - e_m \rVert = \sqrt2$ per $n \ne m$.

::: proposition prop:omap-bilinear (Applicazioni bilineari separatamente continue)
Sia $X$ uno spazio di Banach, siano $Y$ e $Z$ spazi normati e sia $b \colon X \times Y \to Z$ bilineare. Supponi che $x \mapsto b(x, y)$ sia limitato per ogni $y$, e $y \mapsto b(x, y)$ sia limitato per ogni $x$. Allora esiste una costante $C$ tale che $\lVert b(x, y) \rVert \le C \lVert x \rVert \lVert y \rVert$, e $b$ è continua.
:::

::: proof
Per $\lVert y \rVert \le 1$ poni $T_y x = b(x, y)$. Per un $x$ fissato, $\lVert T_y x \rVert \le \lVert b(x, \cdot) \rVert$ per tutti questi $y$. Per il @thm:baire-uniform-boundedness, $C = \sup_{\lVert y \rVert \le 1} \lVert T_y \rVert$ è finita. Quindi $\lVert b(x, y) \rVert \le C \lVert x \rVert$ per $\lVert y \rVert \le 1$, e per omogeneità si ha la stima. Poi $b(x, y) - b(x_0, y_0) = b(x - x_0, y) + b(x_0, y - y_0)$ tende a $0$ per $(x, y) \to (x_0, y_0)$.
:::

::: lean prop:omap-bilinear
:::

::: check chk:omap-banach-steinhaus
1. Su $\ell^2$ poni $T_n x = x_n e_1$. $T_n$ converge fortemente? In norma?
2. Una successione di formule ha $Q_n 1 = 1$, $\sum_j |w_{n, j}| \le 3$, e $Q_n$ è esatta per i polinomi di grado al più $n$. Converge per ogni funzione continua $f$?
3. L'insieme $\{ n e_n : n \ge 1 \}$ di $\ell^2$ è debolmente limitato?
:::
