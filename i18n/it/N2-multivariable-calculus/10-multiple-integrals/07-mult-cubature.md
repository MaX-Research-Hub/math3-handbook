---
title: Calcolo di integrali multipli
source: content/N2-multivariable-calculus/10-multiple-integrals/07-mult-cubature.md
source_hash: "2304a81b"
translator: agent
reviewed_by: ""
---

Il teorema di Fubini trasforma un integrale doppio in due integrali in una variabile, ma l'integrale interno spesso non ha una formula e la regione può essere scomoda. Allora calcoliamo. Una regola che approssima un integrale multiplo con una somma pesata di valori di $f$ è una **regola di cubatura**, come una regola in una variabile è una regola di quadratura. Questa sezione ne presenta due tipi: le regole prodotto, che usano una griglia, e il metodo di Monte Carlo, che usa punti casuali.

## Regole prodotto

Prendiamo una regola su $[0, 1]$ con nodi $t_1, \dots, t_m$ e pesi $w_1, \dots, w_m$, tale che $\int_0^1 g \approx \sum_j w_j g(t_j)$. La regola del punto medio composta con $k$ pannelli ha $t_j = (j - \frac12)/k$ e $w_j = 1/k$. La regola di Simpson composta (@def:simpson-rule) con un numero pari $k$ di pannelli ha $t_j = j/k$ per $j = 0, \dots, k$ e i pesi $1, 4, 2, 4, \dots, 2, 4, 1$ moltiplicati per $1/(3k)$. Applichiamo la regola in ogni variabile, una dopo l'altra, come consente il teorema di Fubini. Sul quadrato unitario,
$$ \iint_{[0,1]^2} f \, dA = \int_0^1 \Big( \int_0^1 f(x, y) \, dy \Big) dx \approx \sum_{i=1}^m w_i \sum_{j=1}^m w_j f(t_i, t_j) . $$
Per una scatola con vertici opposti $\mathbf{a}$ e $\mathbf{b}$, prima mandiamo $[0, 1]^n$ sulla scatola.

::: algorithm alg:cubature (Regola prodotto su una scatola)
1. data $f$ sulla scatola $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$, e una regola su $[0, 1]$ con nodi $t_1, \dots, t_m$ e pesi $w_1, \dots, w_m$
2. Poni $s = 0$
3. per ogni elenco di indici $(j_1, \dots, j_n)$ con $1 \le j_i \le m$
4. | poni $x_i = a_i + t_{j_i} (b_i - a_i)$ per $i = 1, \dots, n$
5. | aggiungi $w_{j_1} \cdots w_{j_n} f(\mathbf{x})$ a $s$
6. restituisci $v(Q) \, s$
:::

La regola prodotto del punto medio è una somma di Riemann con i centri delle sottoscatole come punti, quindi converge all'integrale di ogni funzione continua per l'@eq:mult-riemann-sum-error. Per funzioni lisce è molto migliore di una somma di Riemann con punti arbitrari.

::: proposition prop:mult-midpoint-error (L'errore della regola del punto medio) {lean="none: the statement uses partitions of a box, which this library has not defined yet"}
Sia $f$ di classe $C^2$ su un insieme aperto che contiene la scatola $Q$, e supponiamo che la sua matrice hessiana (@def:hessian) soddisfi $|\mathbf{v} \cdot H_f(\mathbf{x}) \mathbf{v}| \le M \lVert \mathbf{v} \rVert^2$ per ogni $\mathbf{x}$ in $Q$ e ogni $\mathbf{v}$. Sia $P$ una partizione di $Q$ in sottoscatole di diametro al più $d$, con centri $\mathbf{c}_R$. Allora
$$ \Big| \int_Q f - \sum_R f(\mathbf{c}_R) \, v(R) \Big| \le \frac{M d^2}{8} \, v(Q) . $$
:::

::: proof
Fissiamo una sottoscatola $R$ con centro $\mathbf{c}$, e un punto $\mathbf{x}$ di $R$. Sia $\varphi(t) = f(\mathbf{c} + t(\mathbf{x} - \mathbf{c}))$. Per la regola della catena (@thm:chain-rule-rn), applicata due volte, $\varphi'(0) = \nabla f(\mathbf{c}) \cdot (\mathbf{x} - \mathbf{c})$ e $\varphi''(t) = (\mathbf{x} - \mathbf{c}) \cdot H_f(\mathbf{c} + t(\mathbf{x} - \mathbf{c})) (\mathbf{x} - \mathbf{c})$. Il teorema di Taylor in una variabile (@thm:taylor-lagrange) dà
$$ f(\mathbf{x}) = f(\mathbf{c}) + \nabla f(\mathbf{c}) \cdot (\mathbf{x} - \mathbf{c}) + r(\mathbf{x}) , \qquad |r(\mathbf{x})| \le \tfrac12 M \lVert \mathbf{x} - \mathbf{c} \rVert^2 \le \tfrac18 M d^2 , $$
poiché $\lVert \mathbf{x} - \mathbf{c} \rVert \le d/2$. La scatola $R$ è simmetrica rispetto a $\mathbf{c}$, quindi $\int_R (x_i - c_i) \, d\mathbf{x} = 0$ per ogni $i$, e il termine lineare ha integrale 0. Dunque $|\int_R f - f(\mathbf{c}) v(R)| \le \frac18 M d^2 v(R)$. Sommiamo su tutte le $R$ e usiamo il punto 5 del @thm:mult-integral-properties.
:::

Dividiamo ogni lato del cubo unitario $[0, 1]^n$ in $k$ pezzi. Allora $d = \sqrt{n}/k$, e la regola usa $N = k^n$ punti, quindi il suo errore è al più $\frac{nM}{8} N^{-2/n}$. Nel piano questo è $N^{-1}$, ma in dimensione 10 è $N^{-1/5}$: per dimezzare l'errore servono 32 volte più punti. Una regola prodotto di Simpson ha un errore dell'ordine di $k^{-4} = N^{-4/n}$ per funzioni di classe $C^4$, e incontra lo stesso ostacolo in dimensione elevata. Questa è la maledizione della dimensionalità.

La funzione `Product` di `examples/N2/cubature` segue l'@alg:cubature. Scorre gli elenchi di indici come le cifre di un contatore.

```go file=examples/N2/cubature/cubature.go region=product
n, m := len(a), len(t)
vol := 1.0
for i := range n {
    vol *= b[i] - a[i]
}
j := make([]int, n) // the index of the node in each coordinate
x := make([]float64, n)
s := 0.0
for {
    wt := 1.0
    for i := range n {
        x[i] = a[i] + t[j[i]]*(b[i]-a[i])
        wt *= w[j[i]]
    }
    s += wt * f(x)
    i := 0 // step to the next index, like a counter with n digits
    for i < n && j[i] == m-1 {
        j[i] = 0
        i++
    }
    if i == n {
        return vol * s
    }
    j[i]++
}
```

Per $\iint_{[0,1]^2} e^{x+y} \, dA = (e - 1)^2$ il test stampa $k$, poi il numero di punti e l'errore della regola del punto medio, poi il numero di punti e l'errore della regola di Simpson:

```text
k=2      4  -6.1e-02     9  2.0e-03
k=4     16  -1.5e-02    25  1.3e-04
k=8     64  -3.8e-03    81  8.0e-06
k=16   256  -9.6e-04   289  5.0e-07
k=32  1024  -2.4e-04  1089  3.1e-08
```

Ogni riga divide l'errore del punto medio per 4 e l'errore di Simpson per 16, come prevedono gli ordini $k^{-2}$ e $k^{-4}$.

## Il metodo di Monte Carlo

Il volume P1 stima un integrale in una variabile con la media della funzione in punti casuali (@alg:monte-carlo). La stessa idea funziona su una scatola in qualsiasi dimensione. Sia $\mathbf{X}$ un punto scelto uniformemente a caso in $Q$, in modo che la probabilità che cada in una sottoscatola $R$ sia $v(R)/v(Q)$. Allora il valore atteso di $f(\mathbf{X})$ è il valore medio $\frac{1}{v(Q)} \int_Q f$ di $f$ su $Q$. Estraiamo $N$ punti indipendenti di questo tipo. Per la legge debole dei grandi numeri (@thm:weak-law), $v(Q)$ volte la media degli $N$ valori tende a $\int_Q f$. La sua deviazione standard è $v(Q) \, \sigma / \sqrt{N}$, dove $\sigma^2$ è la varianza (@def:variance) di $f(\mathbf{X})$. Stimiamo $\sigma$ dagli stessi valori.

::: algorithm alg:monte-carlo-integral (Integrazione di Monte Carlo su una scatola)
1. data $f$ su una scatola $Q$ e un numero $N \ge 2$ di punti
2. Poni $\bar y = 0$ e $q = 0$
3. per $k = 1, \dots, N$
4. | estrai $\mathbf{x}$ uniformemente in $Q$: ogni coordinata $x_i = a_i + u_i (b_i - a_i)$ con $u_i$ uniforme in $[0, 1]$
5. | poni $y = f(\mathbf{x})$, $\delta = y - \bar y$, $\bar y = \bar y + \delta / k$ e $q = q + \delta (y - \bar y)$
6. Poni $s = \sqrt{q / (N - 1)}$
7. restituisci la stima $v(Q) \, \bar y$ e l'errore standard $v(Q) \, s / \sqrt{N}$
:::

Il passo 5 aggiorna la media e la somma $q$ delle deviazioni quadrate un valore alla volta, senza grandi somme. L'errore è dell'ordine di $N^{-1/2}$ in ogni dimensione. Questo è lento nel piano, dove la regola del punto medio dà $N^{-1}$, ma supera ogni regola prodotto in dimensione elevata. La funzione Go segue l'algoritmo.

```go file=examples/N2/cubature/cubature.go region=montecarlo
n := len(a)
vol := 1.0
for i := range n {
    vol *= b[i] - a[i]
}
x := make([]float64, n)
mean, m2 := 0.0, 0.0 // the mean of the values so far, and N-1 times their variance
for k := 1; k <= N; k++ {
    for i := range n {
        x[i] = a[i] + r.Float64()*(b[i]-a[i])
    }
    y := f(x)
    d := y - mean
    mean += d / float64(k)
    m2 += d * (y - mean)
}
s := math.Sqrt(m2 / float64(N-1)) // the sample standard deviation
return vol * mean, vol * s / math.Sqrt(float64(N))
```

Il test calcola l'area $\pi$ del disco unitario come integrale della funzione che vale 1 sul disco e 0 altrove, su $[-1, 1]^2$. Per $N = k^2$ punti stampa $N$, il valore del punto medio e il suo errore, poi la stima di Monte Carlo, il suo errore standard e il suo errore:

```text
N=100      3.20000  +0.05841  2.92000  0.17848  -0.22159
N=900      3.18222  +0.04063  3.13333  0.05496  -0.00826
N=10000    3.14400  +0.00241  3.11520  0.01660  -0.02639
N=90000    3.14169  +0.00010  3.15160  0.00545  +0.01001
N=1000000  3.14182  +0.00023  3.13829  0.00164  -0.00330
```

Gli errori di Monte Carlo restano entro circa due errori standard, e l'errore standard si divide per $\sqrt{10}$ quando $N$ si moltiplica per 10, come prevede $N^{-1/2}$. La regola del punto medio qui fa meglio, ma i suoi errori diminuiscono in modo irregolare. La funzione è discontinua sulla circonferenza, quindi la @prop:mult-midpoint-error non si applica, e l'errore deriva dai quadratini che la circonferenza taglia.

::: check chk:mult-cubature
1. Applica la regola prodotto del punto medio con $k = 1$ e con $k = 2$ a $\iint_{[0,1]^2} (x^2 + y^2) \, dA$, e confronta con il valore esatto $\frac23$.
2. In dimensione 20, quanti punti usa la regola prodotto del punto medio con $k = 2$? Quanti punti servono al metodo di Monte Carlo per un errore standard di $0.01$ quando $\sigma = 1$ e $v(Q) = 1$?
:::
