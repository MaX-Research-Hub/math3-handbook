---
title: Metodi di Runge-Kutta impliciti
source: content/C1-numerical-analysis/12-stiffness/06-stf-implicit-rk.md
source_hash: "bdad2e8f"
translator: agent
reviewed_by: ""
---

La seconda barriera vale per i metodi lineari a più passi. I metodi di Runge-Kutta con una matrice $A$ piena la aggirano: possono essere A-stabili con qualsiasi ordine. Il modo più semplice di costruirli è la collocazione, che trasforma una scelta di nodi in un metodo.

## Collocazione

::: definition def:stf-collocation (Metodo di collocazione)
Siano $c_1, \dots, c_s$ numeri distinti in $[0, 1]$. Il **metodo di collocazione** con questi nodi prende il polinomio $u$ di grado al più $s$ con
$$ u(t_0) = y_0 , \qquad u'(t_0 + c_i h) = f\big( t_0 + c_i h, \, u(t_0 + c_i h) \big) \quad (i = 1, \dots, s) , $$ {#eq:stf-collocation}
e pone $y_1 = u(t_0 + h)$.
:::

::: lean def:stf-collocation
:::

Il polinomio soddisfa l'equazione differenziale negli $s$ nodi del passo. Un metodo di collocazione è un metodo di Runge-Kutta. Siano $\ell_1, \dots, \ell_s$ la base di Lagrange dei nodi, di grado $s - 1$. Poiché $u'$ ha grado al più $s - 1$, coincide con il proprio interpolante: $u'(t_0 + \tau h) = \sum_j k_j \ell_j(\tau)$ con $k_j = u'(t_0 + c_j h)$. Integra da 0 a $c_i$ e da 0 a 1:
$$ u(t_0 + c_i h) = y_0 + h \sum_{j = 1}^{s} a_{ij} k_j , \qquad y_1 = y_0 + h \sum_{j = 1}^{s} b_j k_j , \qquad a_{ij} = \int_0^{c_i} \ell_j(\tau) \, d\tau , \quad b_j = \int_0^{1} \ell_j(\tau) \, d\tau . $$ {#eq:stf-collocation-tableau}
Allora le condizioni @eq:stf-collocation sono le equazioni di stadio dell'@eq:osm-runge-kutta con questo tableau. I $b_j$ sono i pesi della regola di quadratura interpolatoria con i nodi $c_j$ su $[0, 1]$. Con $s = 1$ e $c_1 = 1$ si ottiene Eulero implicito. Con $c_1 = \frac{1}{2}$ si ottiene la regola del punto medio implicita $y_1 = y_0 + h f(t_0 + \frac{1}{2} h, \frac{1}{2} (y_0 + y_1))$. Con $s = 2$ e i nodi 0 e 1 si ottiene il metodo dei trapezi.

Sull'equazione di prova la funzione di stabilità di un metodo di collocazione ha una forma chiusa. Sia
$$ M(\tau) = \prod_{i = 1}^{s} (\tau - c_i) , \qquad D(z) = \sum_{j = 0}^{s} M^{(j)}(0) \, z^{s - j} , \qquad N(z) = \sum_{j = 0}^{s} M^{(j)}(1) \, z^{s - j} . $$ {#eq:stf-mnd}

::: theorem thm:stf-collocation-order (Funzione di stabilità e ordine di un metodo di collocazione) {lean="none: the proof needs the stability function of a collocation method as a quotient of two polynomials, and it is long"}
Il metodo di collocazione con i nodi $c_1, \dots, c_s$ ha funzione di stabilità $R = N/D$, e
$$ R(z) - e^{z} = -\frac{z^{s + 1}}{D(z)} \int_0^{1} e^{z (1 - \tau)} M(\tau) \, d\tau . $$ {#eq:stf-collocation-error}
Se $\int_0^{1} M(\tau) \tau^{m} \, d\tau = 0$ per $m = 0, \dots, r - 1$, allora $R(z) = e^{z} + O(z^{s + r + 1})$, quindi il metodo ha ordine $s + r$ sull'equazione di prova.
:::

::: proof
Sia $y_0 = 1$ e $v(\tau) = u(t_0 + \tau h)$, un polinomio di grado al più $s$ in $\tau$. Su $y' = \lambda y$ le condizioni @eq:stf-collocation diventano $v'(c_i) = z v(c_i)$. Quindi $v' - z v$ ha grado al più $s$ e si annulla negli $s$ nodi, quindi $v' - z v = \kappa M$ per una costante $\kappa$. Per $z \ne 0$ la soluzione polinomiale di questa equazione è
$$ v = -\kappa \sum_{j = 0}^{s} \frac{M^{(j)}}{z^{j + 1}} , $$
come si verifica applicando $\frac{d}{d\tau} - z$: nella somma i termini si cancellano a catena e resta $\kappa M$, poiché $M^{(s + 1)} = 0$. Allora $v(0) = -\kappa D(z)/z^{s + 1} = 1$ dà $\kappa = -z^{s + 1}/D(z)$, e $R(z) = v(1) = -\kappa N(z)/z^{s + 1} = N(z)/D(z)$. Per l'errore, $d(\tau) = v(\tau) - e^{z \tau}$ risolve $d' - z d = \kappa M$ con $d(0) = 0$, quindi $d(1) = \kappa \int_0^{1} e^{z (1 - \tau)} M(\tau) \, d\tau$, che è l'@eq:stf-collocation-error. Sviluppa $e^{z (1 - \tau)} = \sum_m z^{m} (1 - \tau)^{m}/m!$. I termini con $m < r$ si annullano per ipotesi, quindi l'integrale è $O(z^{r})$. Poiché $D(0) = M^{(s)}(0) = s! \ne 0$, il fattore davanti è $O(z^{s + 1})$.
:::

L'ordine sull'equazione di prova è l'ordine del metodo su ogni problema regolare: un metodo di collocazione i cui nodi danno una regola di quadratura di ordine $s + r$ ha ordine $s + r$ [@hairer1993, Sezione II.7]. La dimostrazione per problemi non lineari richiede più strumenti, e rimandiamo alla fonte. I migliori nodi rendono $M$ ortogonale a tutti i polinomi di grado minore di $s$.

## Metodi di Gauss

Il **metodo di Gauss** con $s$ stadi è il metodo di collocazione i cui nodi sono gli zeri del polinomio di Legendre di grado $s$, trasportati in $[0, 1]$. Allora $M$ è ortogonale ai polinomi di grado minore di $s$, e per il @thm:stf-collocation-order il metodo ha ordine $2 s$, il massimo possibile per $s$ stadi. I $b_j$ sono i pesi della [[gaussian-quadrature|quadratura di Gauss]] (@def:qdr-gauss) su $[0, 1]$, che sono positivi per la @prop:qdr-gauss-weights-positive. Il metodo di Gauss con un stadio è la regola del punto medio implicita. Con due stadi, $c_{1, 2} = \frac{1}{2} \mp \frac{\sqrt{3}}{6}$, il tableau e la funzione di stabilità sono
$$ \begin{array}{c|cc} \frac{1}{2} - \frac{\sqrt{3}}{6} & \frac{1}{4} & \frac{1}{4} - \frac{\sqrt{3}}{6} \\ \frac{1}{2} + \frac{\sqrt{3}}{6} & \frac{1}{4} + \frac{\sqrt{3}}{6} & \frac{1}{4} \\ \hline & \frac{1}{2} & \frac{1}{2} \end{array} \qquad\qquad R(z) = \frac{1 + \frac{1}{2} z + \frac{1}{12} z^{2}}{1 - \frac{1}{2} z + \frac{1}{12} z^{2}} . $$ {#eq:stf-gauss2}
J. C. Butcher studiò questi metodi nel 1964 [@butcher1964a].

::: theorem thm:stf-gauss-a-stable (I metodi di Gauss sono A-stabili) {lean="none: the proof needs the stability function of the Gauss methods and the zeros of the Legendre polynomials, and it is long"}
Per ogni $s \ge 1$ il metodo di Gauss con $s$ stadi è A-stabile. La sua funzione di stabilità è $R(z) = D(-z)/D(z)$, e $\lvert R(i y) \rvert = 1$ per ogni $y$ reale.
:::

::: proof
Sia $\operatorname{Re} z \le 0$ con $D(z) \ne 0$, e sia $v$ il polinomio di collocazione della dimostrazione del @thm:stf-collocation-order. Allora
$$ \lvert v(1) \rvert^{2} - \lvert v(0) \rvert^{2} = \int_0^{1} 2 \operatorname{Re} \big( \overline{v(\tau)} \, v'(\tau) \big) \, d\tau . $$
La funzione integranda è un polinomio reale in $\tau$ di grado al più $2 s - 1$. La quadratura di Gauss con $s$ nodi è esatta per questi polinomi (@thm:qdr-gauss-exact), quindi l'integrale vale
$$ \sum_{j = 1}^{s} b_j \, 2 \operatorname{Re} \big( \overline{v(c_j)} \, v'(c_j) \big) = 2 \operatorname{Re} z \sum_{j = 1}^{s} b_j \lvert v(c_j) \rvert^{2} \le 0 , $$
poiché $v'(c_j) = z v(c_j)$ e $b_j > 0$. Quindi $\lvert R(z) \rvert = \lvert v(1) \rvert \le 1$. Questo vale su $\mathbb{C}^{-}$ tranne negli zeri di $D$, che sono in numero finito. Un polo di $R$ in $\mathbb{C}^{-}$ renderebbe $\lvert R \rvert$ illimitato in punti vicini di $\mathbb{C}^{-}$, quindi $R$ non ha poli lì, e $\lvert R \rvert \le 1$ su tutto $\mathbb{C}^{-}$ per continuità.

I nodi di Gauss sono simmetrici, $c_{s + 1 - i} = 1 - c_i$, quindi $M(1 - \tau) = (-1)^{s} M(\tau)$. Derivando $j$ volte e ponendo $\tau = 0$ ottieni $M^{(j)}(1) = (-1)^{s - j} M^{(j)}(0)$. Allora $N(z) = \sum_j M^{(j)}(0) (-z)^{s - j} = D(-z)$. Poiché $D$ ha coefficienti reali, $D(-i y)$ è il complesso coniugato di $D(i y)$, e $\lvert R(i y) \rvert = 1$.
:::

La dimostrazione è un ragionamento sull'energia: sull'equazione di prova con $\operatorname{Re} \lambda \le 0$ il valore esatto $\lvert y \rvert^{2}$ non cresce, e la quadratura di Gauss conserva questa proprietà. Il prezzo è $R(\infty) = 1$ per $s$ pari e $-1$ per $s$ dispari, quindi i metodi di Gauss non sono L-stabili, e la @fig:stf-l-stability mostra che smorzano male le componenti rapide.

## Metodi di Radau IIA

Il **metodo di Radau IIA** con $s$ stadi è il metodo di collocazione i cui nodi sono gli zeri di
$$ M(\tau) = \frac{s!}{(2 s - 1)!} \, \frac{d^{s - 1}}{d\tau^{s - 1}} \Big( \tau^{s - 1} (\tau - 1)^{s} \Big) . $$ {#eq:stf-radau-nodes}
Integrando per parti $s - 1$ volte si mostra che $M$ è ortogonale ai polinomi di grado al più $s - 2$. I termini di bordo si annullano, poiché $\tau^{s - 1} (\tau - 1)^{s}$ ha uno zero di ordine $s - 1$ in 0 e di ordine $s$ in 1. Per il teorema di Rolle gli zeri sono reali, appartengono a $(0, 1]$, e l'ultimo è $c_s = 1$. Quindi il metodo ha ordine $2 s - 1$ per il @thm:stf-collocation-order. Con un stadio è Eulero implicito. Con due stadi, $c = (\frac{1}{3}, 1)$, e
$$ \begin{array}{c|cc} \frac{1}{3} & \frac{5}{12} & -\frac{1}{12} \\ 1 & \frac{3}{4} & \frac{1}{4} \\ \hline & \frac{3}{4} & \frac{1}{4} \end{array} \qquad\qquad R(z) = \frac{1 + \frac{1}{3} z}{1 - \frac{2}{3} z + \frac{1}{6} z^{2}} . $$ {#eq:stf-radau2}
Il metodo con tre stadi ha ordine 5. È il metodo dei programmi Go e del codice Radau5 di Hairer e Wanner [@hairer1996, Sezione IV.8].

::: proposition prop:stf-radau-l-stable (Metodi di Radau IIA) {lean="none: the proof needs the nodes of the Radau IIA methods for every s, from the zeros of a Jacobi polynomial, and it is long"}
Per ogni $s$ il metodo di Radau IIA ha $a_{sj} = b_j$ per ogni $j$, quindi $y_1$ coincide con il valore all'ultimo stadio, e $R(\infty) = 0$. I metodi con $s = 1$ e $s = 2$ sono A-stabili e quindi L-stabili.
:::

::: proof
Poiché $c_s = 1$, l'@eq:stf-collocation-tableau dà $a_{sj} = \int_0^{1} \ell_j = b_j$, e $y_1 = u(t_0 + c_s h)$. Il coefficiente di $z^{s}$ in $N$ è $M(1) = 0$, quindi $N$ ha grado al più $s - 1$, mentre il coefficiente di $z^{s}$ in $D$ è $M(0) = \prod_i (-c_i) \ne 0$, poiché tutti i nodi sono positivi. Quindi $R(z) \to 0$ per $z \to \infty$. Per $s = 1$, $R(z) = 1/(1 - z)$ e si applica la @prop:stf-trapezoid-a-stable. Per $s = 2$ i poli dell'@eq:stf-radau2 sono $2 \pm i \sqrt{2}$, nel semipiano destro, e
$$ \lvert D(i y) \rvert^{2} - \lvert N(i y) \rvert^{2} = \Big( 1 + \frac{y^{2}}{9} + \frac{y^{4}}{36} \Big) - \Big( 1 + \frac{y^{2}}{9} \Big) = \frac{y^{4}}{36} \ge 0 , $$
con $D$ e $N$ denominatore e numeratore dell'@eq:stf-radau2. Quindi $\lvert R(i y) \rvert \le 1$, e la @prop:stf-maximum-principle dà l'A-stabilità.
:::

I metodi di Radau IIA sono A-stabili per ogni $s$, con un ragionamento più lungo basato sullo stesso criterio [@hairer1996, Sezione IV.5]. La @fig:stf-implicit-regions mostra le regioni di quattro metodi impliciti. Per il metodo dei trapezi e il metodo di Gauss la regione è esattamente il semipiano sinistro chiuso. Per Eulero implicito e Radau IIA è più grande: l'insieme di instabilità è una parte limitata del semipiano destro, dove la soluzione esatta cresce.

::: figure fig:stf-implicit-regions {fig=c1-stf-implicit-regions width=0.95}
Le regioni di quattro metodi impliciti (in colore) nella finestra $[-3, 7] \times [-5, 5]$. Eulero implicito ha insieme di instabilità $\lvert z - 1 \rvert < 1$. Il metodo dei trapezi e il metodo di Gauss con due stadi hanno entrambi la regione $\operatorname{Re} z \le 0$. L'insieme di instabilità di Radau IIA con due stadi arriva a 6 sull'asse reale e a $3.9$ in alto, attorno ai poli $2 \pm i \sqrt{2}$.
:::

## Il costo di un passo

Per un sistema di $n$ equazioni, gli $s$ stadi sono $s n$ incognite, accoppiate da equazioni non lineari. Scrivi $Z_i = Y_i - y_0$ per i valori di stadio $Y_i = y_0 + h \sum_j a_{ij} k_j$. Allora
$$ Z_i = h \sum_{j = 1}^{s} a_{ij} f(t_0 + c_j h, y_0 + Z_j) \qquad (i = 1, \dots, s) . $$ {#eq:stf-stage-system}
L'iterazione di punto fisso fallisce sui problemi rigidi per la ragione vista nella @sec:osm-implicit: converge solo quando $h$ moltiplicato per la costante di Lipschitz è piccolo, e quello è il limite di passo che vogliamo evitare. Il metodo di Newton per l'@eq:stf-stage-system richiede la matrice jacobiana dell'intero sistema, una matrice di dimensione $s n$ costruita dagli $s$ matrici jacobiane $\partial f/\partial y$ agli stadi. Il metodo di Newton semplificato le sostituisce tutte con una singola matrice $J \approx \partial f/\partial y (t_0, y_0)$. La matrice dell'iterazione è allora $I - h A \otimes J$, con blocchi $\delta_{ij} I - h a_{ij} J$. Non cambia durante il passo, quindi una sola fattorizzazione LU di costo circa $\frac{2}{3} (s n)^{3}$ serve per tutte le iterazioni, e $J$ può anche essere mantenuta per più passi. Il programma costruisce questa matrice e itera finché le correzioni sono al livello dell'errore di arrotondamento.

```go file=examples/C1/stiff/stiff.go region=radau-iia
J := jac(t, y)
M := make([][]float64, s*n) // I - h (A kron J)
for i := 0; i < s; i++ {
    for p := 0; p < n; p++ {
        M[i*n+p] = make([]float64, s*n)
        for j := 0; j < s; j++ {
            for q := 0; q < n; q++ {
                M[i*n+p][j*n+q] = -h * m.A[i][j] * J[p][q]
            }
        }
        M[i*n+p][i*n+p]++
    }
}
Z := make([]float64, s*n) // the stage increments Z_i = Y_i - y, from 0
evals := 0
for it := 0; it < 10; it++ {
    F := make([][]float64, s)
    for j := 0; j < s; j++ {
        Y := make([]float64, n)
        for p := range Y {
            Y[p] = y[p] + Z[j*n+p]
        }
        F[j] = f(t+m.C[j]*h, Y)
    }
    evals += s
    G := make([]float64, s*n) // minus the residual of Z = h (A kron I) F
    for i := 0; i < s; i++ {
        for p := 0; p < n; p++ {
            g := Z[i*n+p]
            for j := 0; j < s; j++ {
                g -= h * m.A[i][j] * F[j][p]
            }
            G[i*n+p] = -g
        }
    }
    d := solve(M, G)
    small := true
    for i := range Z {
        Z[i] += d[i]
        if math.Abs(d[i]) > 1e-12*(1+ode.Norm(y)) {
            small = false
        }
    }
    if small {
        z := make([]float64, n)
        for p := range z {
            z[p] = y[p] + Z[(s-1)*n+p] // the method is stiffly accurate: y_1 = Y_s
        }
        return z, evals, true
    }
}
```

I codici di produzione vanno oltre. La matrice $A$ di Radau IIA con tre stadi ha un autovalore reale e una coppia di autovalori complessi. Un cambio di base scompone $I - h A \otimes J$ in un sistema reale e uno complesso di dimensione $n$, il che costa circa cinque volte meno del sistema completo di dimensione $3 n$ [@hairer1996, Sezione IV.8]. La nostra funzione `Radau` controlla il passo con il raddoppio del passo: confronta un passo con due mezzi passi, e la loro differenza divisa per $2^{5} - 1$ stima l'errore. Questo è semplice e sicuro, ma costa tre passi per ogni passo accettato. Sul problema di Robertson con tolleranza relativa $10^{-6}$ effettua i 23 passi della @fig:stf-robertson.

::: check chk:stf-implicit-rk
1. Trova il tableau del metodo di collocazione con $s = 1$ e il nodo $c_1 = \theta$.
2. Verifica con l'@eq:stf-mnd che $c = (\frac{1}{3}, 1)$ dà la $R$ dell'@eq:stf-radau2.
3. Quante incognite ha un passo di Radau IIA con tre stadi per il problema di Robertson, e qual è la dimensione della matrice di Newton?
:::
