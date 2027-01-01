---
title: Quadratura di Gauss
source: content/C1-numerical-analysis/06-quadrature/05-qdr-gauss.md
source_hash: "09194210"
translator: agent
reviewed_by: ""
---

Una regola interpolatoria con $n$ nodi ha grado almeno $n - 1$, qualunque siano i nodi. Le regole di Newton-Cotes fissano i nodi e scelgono solo i pesi. Se anche i nodi sono liberi, ci sono $2n$ numeri da scegliere, e si può sperare che la regola sia esatta sui $2n$ monomi $1, x, \dots, x^{2n - 1}$. Per $n = 1$ su $[-1, 1]$ la regola del punto medio $2 f(0)$ è esatta per $1$ e $x$. Per $n = 2$ le equazioni $w_1 + w_2 = 2$, $w_1 x_1 + w_2 x_2 = 0$, $w_1 x_1^{2} + w_2 x_2^{2} = \frac{2}{3}$, $w_1 x_1^{3} + w_2 x_2^{3} = 0$ hanno la soluzione $w_1 = w_2 = 1$, $x_{1,2} = \mp 1/\sqrt{3}$. Gauss nel 1814 vide che i nodi sono sempre gli zeri di un polinomio ortogonale.

## La regola

Sia $\omega \ge 0$ una funzione peso su $[a, b]$ con $\int_a^b \omega > 0$, e sia $I(f) = \int_a^b \omega f$; i $w_j$ sono i pesi della regola. Il prodotto interno $\langle f, g \rangle = \int_a^b \omega f g$ ha i polinomi ortogonali monici $p_0, p_1, \dots$ della @def:bap-orthogonal-polynomials. Per la @prop:bap-zeros-real gli zeri di $p_n$ sono reali, semplici e appartengono a $(a, b)$.

::: definition def:qdr-gauss (Regola di Gauss)
La regola di Gauss con $n$ nodi per il peso $\omega$ è la regola interpolatoria (@prop:qdr-interpolatory) i cui nodi $x_1, \dots, x_n$ sono gli zeri di $p_n$. La **quadratura di Gauss** è l'integrazione con le regole di Gauss. Per $\omega = 1$ su $[-1, 1]$, dove $p_n$ è un multiplo del polinomio di Legendre $P_n$, si chiama quadratura di Gauss-Legendre.
:::

::: lean def:qdr-gauss
:::

::: theorem thm:qdr-gauss-exact (Esattezza delle regole di Gauss)
La regola di Gauss con $n$ nodi è esatta per ogni polinomio di grado al più $2n - 1$.
:::

::: proof
Sia $\deg q \le 2n - 1$. Dividi per $p_n$: $q = s \, p_n + r$ con $\deg s \le n - 1$ e $\deg r \le n - 1$. Allora $\int \omega s p_n = \langle s, p_n \rangle = 0$, poiché $p_n$ è ortogonale a tutti i polinomi di grado inferiore, e quindi $I(q) = I(r)$. Nei nodi $p_n(x_j) = 0$, quindi $Q_n(q) = Q_n(r)$. La regola è interpolatoria con $n$ nodi, quindi è esatta per $r$, e $Q_n(q) = Q_n(r) = I(r) = I(q)$.
:::

::: lean thm:qdr-gauss-exact
:::

Nessuna regola con $n$ nodi è esatta per tutti i polinomi di grado $2n$: applicala a $\prod_j (x - x_j)^{2}$, come fa l'@exr:qdr-no-degree-2n. Quindi le regole di Gauss hanno il grado più alto possibile.

::: proposition prop:qdr-gauss-weights-positive (Pesi positivi)
I pesi di una regola di Gauss sono positivi, e $\sum_j w_j = \int_a^b \omega$.
:::

::: proof
Il polinomio $\ell_j^{2}$ ha grado $2n - 2$, quindi la regola è esatta per esso: $\int \omega \ell_j^{2} = \sum_i w_i \ell_j(x_i)^{2} = w_j$. Il primo membro è positivo, poiché $\ell_j^{2} \ge 0$ e non è nullo su alcun intervallo. La somma è la regola applicata a $f = 1$.
:::

::: lean prop:qdr-gauss-weights-positive
:::

Quindi $\sum_j \lvert w_j \rvert = \int \omega$, e la regola non amplifica mai gli errori nei valori di $f$, a differenza delle regole di Newton-Cotes della @sec:qdr-interpolatory. Per la quadratura di Gauss-Legendre con $n = 3$ i nodi sono $0, \pm \sqrt{3/5}$ con i pesi $\frac{8}{9}, \frac{5}{9}, \frac{5}{9}$. Per $\int_{-1}^{1} e^{x}$ le regole con $n = 2$ e $3$ hanno gli errori $7.7 \cdot 10^{-3}$ e $6.5 \cdot 10^{-5}$, rispetto a $1.2 \cdot 10^{-2}$ della regola di Simpson con tre valori.

Un secondo esempio: per $\omega(x) = (1 - x^{2})^{-1/2}$ su $[-1, 1]$ i polinomi ortogonali sono i polinomi di Chebyshev $T_n$ della @def:bap-chebyshev-t. I nodi sono $\cos((2j - 1)\pi/(2n))$, e tutti i pesi valgono $\pi/n$. Questa regola di Gauss-Chebyshev è la regola del punto medio per $\int_0^\pi F(\theta) \, d\theta$ dopo la sostituzione $x = \cos \theta$.

## Errore e convergenza

::: theorem thm:qdr-gauss-error (Errore delle regole di Gauss) {lean="none: the proof needs Hermite interpolation and its error, which Mathlib does not have"}
Sia $f \in C^{2n}[a, b]$ e sia $\ell(x) = \prod_{j = 1}^{n} (x - x_j)$. Esiste un $\xi \in [a, b]$ tale che
$$ I(f) - Q_n(f) = \frac{f^{(2n)}(\xi)}{(2n)!} \int_a^b \omega(x) \, \ell(x)^{2} \, dx . $$ {#eq:qdr-gauss-error}
:::

::: proof
Sia $H$ l'interpolante di Hermite di grado al più $2n - 1$ con $H(x_j) = f(x_j)$ e $H'(x_j) = f'(x_j)$, del @thm:itp-hermite. La regola usa solo i valori nei nodi, quindi $Q_n(f) = Q_n(H)$, e per il @thm:qdr-gauss-exact $Q_n(H) = I(H)$. Quindi $I(f) - Q_n(f) = \int \omega (f - H)$. Per l'@eq:itp-hermite-error, con $n$ nodi al posto di $n + 1$, $f(x) - H(x) = g(x) \ell(x)^{2}$ con $g(x) = f^{(2n)}(\xi_x)/(2n)!$. Quindi $g$ è compreso tra $m = \min f^{(2n)}/(2n)!$ e $M = \max f^{(2n)}/(2n)!$. Poiché $\omega \ell^{2} \ge 0$, l'errore è compreso tra $m \int \omega \ell^{2}$ e $M \int \omega \ell^{2}$. Per il teorema dei valori intermedi applicato alla funzione continua $f^{(2n)}$, vale $f^{(2n)}(\xi)/(2n)! \cdot \int \omega \ell^{2}$ per un opportuno $\xi$.
:::

Per la quadratura di Gauss-Legendre, $\int_{-1}^{1} \ell^{2} = \frac{2^{2n + 1} (n!)^{4}}{(2n + 1) ((2n)!)^{2}}$ [@davis1984], che vale $\frac{2}{3}$ per $n = 1$ e $\frac{8}{45}$ per $n = 2$. Quindi la regola a due punti ha l'errore $f^{(4)}(\xi)/135$, minore del $f^{(4)}(\xi)/90$ della regola di Simpson, con un valore in meno.

La formula dell'errore richiede $2n$ derivate. La positività dei pesi dà la convergenza senza richiederne nessuna.

::: theorem thm:qdr-gauss-convergence (Convergenza delle regole di Gauss) {lean="none: the proof needs the best uniform approximation by polynomials, which Mathlib does not have"}
Sia $[a, b]$ un intervallo limitato e $f$ continua su di esso. Allora
$$ \lvert I(f) - Q_n(f) \rvert \le 2 \Bigl( \int_a^b \omega \Bigr) E_{2n - 1}(f) , $$ {#eq:qdr-gauss-convergence}
dove $E_{2n - 1}(f)$ è l'errore della migliore approssimazione uniforme con polinomi di grado al più $2n - 1$. Quindi $Q_n(f) \to I(f)$ per $n \to \infty$.
:::

::: proof
Sia $q$ la migliore approssimazione di grado al più $2n - 1$. Per il @thm:qdr-gauss-exact, $I(f) - Q_n(f) = I(f - q) - Q_n(f - q)$. Qui $\lvert I(f - q) \rvert \le \int \omega \cdot E_{2n - 1}(f)$, e $\lvert Q_n(f - q) \rvert \le \sum_j w_j E_{2n - 1}(f) = \int \omega \cdot E_{2n - 1}(f)$, per la @prop:qdr-gauss-weights-positive. Per il teorema di approssimazione di Weierstrass $E_{2n - 1}(f) \to 0$.
:::

Con il Capitolo 4 si ottengono anche le velocità di convergenza. Se $f$ è analitica all'interno dell'ellisse di Bernstein $E_\rho$ con $\lvert f \rvert \le M$, per il @thm:bap-analytic-decay $E_{2n - 1}(f)$ è al più $2M \rho^{1 - 2n}/(\rho - 1)$, quindi l'errore della quadratura di Gauss-Legendre è al più $8 M \rho^{1 - 2n}/(\rho - 1)$. L'esponente $2n$ è il vantaggio del grado $2n - 1$. Per $1/(1 + 16x^{2})$, con poli in $\pm i/4$ e $\rho = 1.28$, l'errore diminuisce di circa $\rho^{2} = 1.64$ per ogni nodo aggiunto.

## Calcolo dei nodi e dei pesi

La @fig:qdr-gauss-nodes mostra i nodi di Gauss-Legendre da $n = 2$ a $10$. Si addensano vicino agli estremi come i punti di Chebyshev.

::: figure fig:qdr-gauss-nodes {fig=c1-qdr-gauss-nodes width=0.95}
I nodi delle regole di Gauss-Legendre su $[-1, 1]$ da $n = 2$ (in alto) a $n = 10$ (in basso), con $n = 5$ in colore. I nodi di regole consecutive si intrecciano, e si addensano verso $\pm 1$, dove la distanza è dell'ordine di $n^{-2}$.
:::

Per poche centinaia di nodi, il metodo di Newton su $P_n$ è semplice e veloce. La funzione Go parte dall'approssimazione $\cos(\pi(i + \frac{3}{4})/(n + \frac{1}{2}))$ dello zero $i$-esimo, valuta $P_n$ con la ricorrenza dell'@eq:bap-legendre, e ottiene $P_n'$ da $P_n'(z) = n(z P_n(z) - P_{n - 1}(z))/(z^{2} - 1)$. I pesi sono $w_i = 2/((1 - x_i^{2}) P_n'(x_i)^{2})$ [@davis1984].

```go file=examples/C1/quad/quad.go region=gauss-legendre
x, w = make([]float64, n), make([]float64, n)
for i := 0; i < (n+1)/2; i++ {
    z := math.Cos(math.Pi * (float64(i) + 0.75) / (float64(n) + 0.5))
    var dp float64
    for it := 0; it < 100; it++ {
        p0, p1 := 1.0, z // P_0 and P_1 at z
        for k := 1; k < n; k++ {
            p0, p1 = p1, (float64(2*k+1)*z*p1-float64(k)*p0)/float64(k+1)
        }
        dp = float64(n) * (z*p1 - p0) / (z*z - 1) // P_n'(z) from P_n and P_(n-1)
        dz := p1 / dp
        z -= dz
        if math.Abs(dz) < 1e-16 {
            break
        }
    }
    p0, p1 := 1.0, z // evaluate once more at the final z for the weight
    for k := 1; k < n; k++ {
        p0, p1 = p1, (float64(2*k+1)*z*p1-float64(k)*p0)/float64(k+1)
    }
    dp = float64(n) * (z*p1 - p0) / (z*z - 1)
    x[i], x[n-1-i] = z, -z
    w[i] = 2 / ((1 - z*z) * dp * dp)
    w[n-1-i] = w[i]
}
return x, w
```

Il test Go confronta i nodi per $n = 5$ con tabelle fino a $10^{-15}$. Per pesi generali la ricorrenza a tre termini dà un metodo più pulito.

::: proposition prop:qdr-golub-welsch (Golub-Welsch) {lean="none: Mathlib has no orthogonal polynomials for a general weight and no Gauss rules"}
I polinomi ortogonali monici soddisfino l'@eq:bap-three-term con i numeri $\alpha_k$ e $\beta_k > 0$, e sia $J_n$ la matrice tridiagonale simmetrica con diagonale $\alpha_0, \dots, \alpha_{n - 1}$ e, accanto alla diagonale, $\sqrt{\beta_1}, \dots, \sqrt{\beta_{n - 1}}$. Allora i nodi della regola di Gauss con $n$ nodi sono gli autovalori di $J_n$. Se $v^{(j)}$ è un autovettore di norma 1 relativo a $x_j$, il peso è $w_j = \bigl( \int \omega \bigr) (v^{(j)}_1)^{2}$.
:::

::: proof
Dimostriamo l'enunciato sui nodi; l'@exr:qdr-golub-welsch-weights dimostra i pesi. Siano $\pi_k = p_k/\lVert p_k \rVert$ i polinomi ortonormali. Dall'@eq:bap-three-term e $\lVert p_k \rVert^{2} = \beta_k \lVert p_{k - 1} \rVert^{2}$,
$$ x \pi_k(x) = \sqrt{\beta_{k + 1}} \, \pi_{k + 1}(x) + \alpha_k \pi_k(x) + \sqrt{\beta_k} \, \pi_{k - 1}(x) , $$
con $\pi_{-1} = 0$. Per $k = 0, \dots, n - 1$ queste equazioni dicono $x \pi(x) = J_n \pi(x) + \sqrt{\beta_n} \, \pi_n(x) e_n$, dove $\pi(x) = (\pi_0(x), \dots, \pi_{n - 1}(x))^{T}$. In uno zero $x_j$ di $\pi_n$ l'ultimo termine si annulla, e $J_n \pi(x_j) = x_j \pi(x_j)$. Il vettore $\pi(x_j)$ non è nullo, poiché la sua prima componente è la costante $\pi_0 \ne 0$. Quindi ciascuno degli $n$ nodi distinti è un autovalore della matrice $J_n$, che è $n \times n$, e questi sono tutti i suoi autovalori.
:::

Per Legendre, $\alpha_k = 0$ e $\beta_k = k^{2}/(4k^{2} - 1)$, quindi per $n = 2$ la matrice ha gli elementi $0$ e $1/\sqrt{3}$, e i suoi autovalori sono $\pm 1/\sqrt{3}$. Il problema agli autovalori tridiagonale simmetrico costa $O(n^{2})$ operazioni con i metodi del Capitolo 9, e funziona per qualsiasi peso la cui ricorrenza sia nota.

Un caso contrario per il teorema di convergenza: $f(x) = x^{-1/2} \cos x$ su $[0, 1]$ non è continua in 0, e la quadratura di Gauss-Legendre converge solo come $1/n$ (@fig:qdr-singular). La sostituzione $x = t^{2}$ dà $\int_0^1 2 \cos t^{2} \, dt$, e allora 8 nodi danno 14 cifre.

::: figure fig:qdr-singular {fig=c1-qdr-singular width=0.95}
L'errore della quadratura di Gauss-Legendre con $n$ nodi per $\int_0^1 x^{-1/2} \cos x \, dx = 1.8090484758$ (in nero), che diminuisce come $1/n$, da $0.35$ a $n = 2$ fino a $6.8 \cdot 10^{-3}$ a $n = 128$. Dopo la sostituzione $x = t^{2}$ lo stesso integrale è $\int_0^1 2 \cos t^{2} \, dt$ (in colore), e l'errore è $4.4 \cdot 10^{-14}$ a $n = 8$.
:::

::: pitfall pit:qdr-gauss-not-nested
I nodi delle regole di Gauss con $n$ e $2n$ nodi non hanno punti comuni, se non eventualmente 0. Un programma che stima il proprio errore confrontando $Q_n$ e $Q_{2n}$ butta via gli $n$ valori della prima regola. Le famiglie nidificate, come le regole di Gauss-Kronrod della @sec:qdr-adaptive o le regole di Clenshaw-Curtis della @sec:qdr-clenshaw-curtis, li riutilizzano.
:::

::: check chk:qdr-gauss
1. Trasforma la regola di Gauss-Legendre da $[-1, 1]$ a $[a, b]$: quali sono i nodi e i pesi?
2. Perché i nodi di una regola di Gauss devono stare dentro $(a, b)$, e perché questo conta per $f(x) = x^{-1/2} \cos x$?
3. Trova gli autovalori della matrice di Jacobi per Legendre con $n = 3$, usando $\beta_1 = \frac{1}{3}$ e $\beta_2 = \frac{4}{15}$.
:::
