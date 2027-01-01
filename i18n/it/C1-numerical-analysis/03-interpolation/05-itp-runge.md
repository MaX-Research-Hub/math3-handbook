---
title: Il fenomeno di Runge e i punti di Chebyshev
source: content/C1-numerical-analysis/03-interpolation/05-itp-runge.md
source_hash: "63f611fe"
translator: agent
reviewed_by: ""
---

L'esempio Go interpola la funzione di Runge $f(x) = 1/(1 + 25 x^2)$ su $[-1, 1]$ con grado $n = 10, 20, 40$. Stampa $n$, l'errore massimo sui nodi equispaziati, l'errore massimo sui punti di Chebyshev e due numeri $\Lambda_n$ definiti in questa sezione, uno per ogni insieme di nodi:

```text
10  1.916e+00  1.322e-01  2.990e+01  2.4210
20  5.982e+01  1.774e-02  1.099e+04  2.8678
40  1.046e+05  3.399e-04  4.692e+09  3.3105
```

Sui nodi equispaziati l'errore cresce senza limite, benché $f$ sia analitica su tutta la retta reale. Questa divergenza vicino agli estremi dell'intervallo è il **fenomeno di Runge** [@runge1901]. La formula dell'errore @eq:itp-error mostra una parte della causa: le derivate di $f$ crescono come $(n + 1)! \, 5^{n + 1}$ e $\lvert \ell \rvert$ è grande vicino agli estremi. L'altra parte è che l'interpolazione su nodi equispaziati amplifica ogni errore nei dati, compresi l'errore della migliore approssimazione e gli errori di arrotondamento.

## La costante di Lebesgue

::: definition def:itp-lebesgue-constant (Funzione e costante di Lebesgue)
Siano $x_0, \dots, x_n$ punti distinti di $[a, b]$ con la base di Lagrange $\ell_0, \dots, \ell_n$. La **funzione di Lebesgue** dei punti è $\lambda_n(x) = \sum_{j = 0}^{n} \lvert \ell_j(x) \rvert$, e la **costante di Lebesgue** è $\Lambda_n = \max_{x \in [a, b]} \lambda_n(x)$.
:::

::: lean def:itp-lebesgue-constant
:::

Sia $I_n f$ l'interpolante di $f$ nei punti. Se ogni valore $f_j$ viene modificato al più di $\varepsilon$, allora $I_n f$ cambia di $\sum_j \delta_j \ell_j$, una funzione di norma al più $\Lambda_n \varepsilon$, e una scelta opportuna dei segni raggiunge questo valore. Quindi $\Lambda_n$ è la norma dell'applicazione lineare $I_n$ su $C[a, b]$ con la norma uniforme: è il numero di condizionamento dell'interpolazione. Poiché $\sum_j \ell_j = 1$, vale sempre $\Lambda_n \ge 1$. Per i due punti $a, b$ le funzioni $\ell_0, \ell_1$ sono positive su $[a, b]$, quindi $\Lambda_1 = 1$.

::: theorem thm:itp-lebesgue (Disuguaglianza di Lebesgue)
Sia $p^*$ la migliore approssimazione di $f \in C[a, b]$ in $\mathcal{P}_n$ nella norma uniforme. Allora
$$ \lVert f - I_n f \rVert_\infty \le (1 + \Lambda_n) \, \lVert f - p^* \rVert_\infty . $$ {#eq:itp-lebesgue}
:::

::: proof
L'applicazione $I_n$ riproduce $\mathcal{P}_n$, quindi $I_n p^* = p^*$. Allora $f - I_n f = (f - p^*) - I_n (f - p^*)$, e $\lVert I_n g \rVert_\infty \le \Lambda_n \lVert g \rVert_\infty$ per ogni $g$.
:::

::: lean thm:itp-lebesgue
:::

Per il teorema di Weierstrass (@thm:weierstrass-approximation), $\lVert f - p^* \rVert_\infty \to 0$. Quindi l'interpolazione è quasi buona quanto la migliore approssimazione quando $\Lambda_n$ è piccola. La @fig:itp-lebesgue confronta le funzioni di Lebesgue di due insiemi di 10 punti.

::: figure fig:itp-lebesgue {fig=c1-itp-lebesgue width=0.9}
Le funzioni di Lebesgue di 10 punti su $[-1, 1]$. In nero: punti equispaziati, con $\Lambda_9 = 17.85$ raggiunto vicino agli estremi. In colore: punti di Chebyshev, con $\Lambda_9 = 2.36$ e archi di altezza quasi uguale. Entrambe le funzioni valgono $1$ nei rispettivi nodi.
:::

Al crescere di $n$, le due costanti si comportano in modi diversi [@trefethen2019, Capitolo 15]. Per i punti equispaziati
$$ \Lambda_n \sim \frac{2^{n + 1}}{e \, n \log n} , $$
e per i punti di Chebyshev descritti qui sotto
$$ \Lambda_n = \frac{2}{\pi} \log n + 0.9625 + O(n^{-1}), \qquad \Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1 . $$
La @fig:itp-lebesgue-growth mostra entrambe. Nessun insieme di punti fa molto meglio dei punti di Chebyshev: per qualsiasi scelta di $n + 1$ punti, $\Lambda_n \ge \frac{2}{\pi} \log(n + 1) + 0.52$. Quindi $\Lambda_n \to \infty$ per ogni scelta di nodi, e per ogni famiglia fissa di nodi esiste una funzione continua $f$ i cui interpolanti non convergono. Questo non contraddice il teorema di Weierstrass: buoni polinomi esistono, ma l'interpolazione in nodi fissi non li trova necessariamente.

::: figure fig:itp-lebesgue-growth {fig=c1-itp-lebesgue-growth width=0.9}
La costante di Lebesgue $\Lambda_n$ in funzione di $n$, in scala logaritmica. Punti neri: punti equispaziati, circa $4 \cdot 10^{12}$ per $n = 50$. Punti in colore: punti di Chebyshev, sotto $3.5$. Le curve tratteggiate sono le due formule asintotiche.
:::

## I punti di Chebyshev

::: definition def:itp-chebyshev-points (Punti di Chebyshev)
I **punti di Chebyshev** di grado $n$ sono $x_j = \cos(j \pi/n)$, $j = 0, \dots, n$, su $[-1, 1]$. Su $[a, b]$ sono $\frac{a + b}{2} + \frac{b - a}{2} \cos(j \pi/n)$.
:::

::: lean def:itp-chebyshev-points
:::

Sono le proiezioni sull'asse di $n + 1$ punti equispaziati sulla semicirconferenza superiore, come mostra la @fig:itp-chebyshev-points. Sono anche i punti in cui il polinomio di Chebyshev $T_n(\cos \theta) = \cos n \theta$ assume i suoi valori estremi $\pm 1$. Vicino agli estremi la distanza tra punti vicini è circa $\pi^2/(2 n^2)$; al centro è circa $\pi/n$.

::: figure fig:itp-chebyshev-points {fig=c1-itp-chebyshev-points width=0.7}
I punti di Chebyshev per $n = 10$. Undici punti dividono la semicirconferenza superiore in archi di $\pi/10$; le loro proiezioni (in colore) si addensano verso $\pm 1$.
:::

::: proposition prop:itp-weights-chebyshev (Polinomio nodale e pesi dei punti di Chebyshev) {lean="none: the statement uses the barycentric weights of the Chebyshev points, which this library has not stated yet"}
Per i punti di Chebyshev di grado $n \ge 1$ e $x = \cos \theta$,
$$ \ell(x) = -2^{1 - n} \sin \theta \, \sin n \theta , $$
quindi $\lvert \ell(x) \rvert \le 2^{1 - n}$ su $[-1, 1]$. I pesi baricentrici sono proporzionali a $(-1)^{j} \delta_j$, con $\delta_0 = \delta_n = \frac{1}{2}$ e $\delta_j = 1$ altrimenti.
:::

::: proof
La funzione $U(\cos \theta) = \sin n \theta/\sin \theta$ è un polinomio in $\cos \theta$ di grado $n - 1$ con coefficiente direttivo $2^{n - 1}$, per induzione da $\sin (k + 1) \theta + \sin (k - 1) \theta = 2 \cos \theta \sin k \theta$. I suoi zeri sono $x_1, \dots, x_{n - 1}$. Quindi $\ell(x) = 2^{1 - n} (x^2 - 1) \, U(x)$, e $x^2 - 1 = -\sin^2 \theta$ dà la formula. Inoltre, $dx/d\theta = -\sin \theta$ dà
$$ \ell'(x) = 2^{1 - n} \, \frac{\cos \theta \, \sin n \theta + n \sin \theta \cos n \theta}{\sin \theta} . $$
Per $\theta_j = j \pi/n$ con $0 < j < n$ si ha $\sin n \theta_j = 0$ e $\cos n \theta_j = (-1)^{j}$, quindi $\ell'(x_j) = 2^{1 - n} n (-1)^{j}$. Quando $\theta \to 0$ la frazione tende a $2n$, e per $\theta \to \pi$ tende a $2n (-1)^{n}$. Poiché $w_j = 1/\ell'(x_j)$, tutti i pesi sono $2^{n - 1}/n$ volte $(-1)^{j} \delta_j$.
:::

Il fattore comune si semplifica nella seconda formula baricentrica @eq:itp-bary, per cui i pesi $(-1)^{j} \delta_j$ sono gratis e non vanno mai in overflow. Il limite $2^{1 - n}$ è l'altezza dell'arco di Chebyshev più alto nella @fig:itp-node-polynomial. Il programma genera i punti da 1 fino a $-1$; `ChebyshevWeights` restituisce $(-1)^{j} \delta_j$.

```go file=examples/C1/interp/interp.go region=chebyshev-points
x := make([]float64, n+1)
for j := 0; j <= n; j++ {
    x[j] = math.Cos(float64(j) * math.Pi / float64(n))
}
return x
```

I pesi danno anche una dimostrazione che $\Lambda_n$ cresce solo come $\log n$.

::: proposition prop:itp-chebyshev-log (Un limite logaritmico) {lean="none: the proof needs a bound of a sum of cotangents by a logarithm, and it is long"}
Per i punti di Chebyshev di grado $n \ge 1$, $\Lambda_n \le 2 \log n + 2 + 2\pi$.
:::

::: proof
Sia $x = \cos \theta$ con $0 \le \theta \le \pi$. Per l'@eq:itp-lj-from-ell e la proposizione precedente, $\lvert \ell_j(x) \rvert = \delta_j \lvert \sin \theta \sin n \theta \rvert / (n \lvert \cos \theta - \cos \theta_j \rvert)$. Scrivi $\cos \theta - \cos \theta_j = -2 \sin \frac{\theta + \theta_j}{2} \sin \frac{\theta - \theta_j}{2}$. Poiché $\sin$ è concava su $[0, \pi]$, $\sin \frac{\theta + \theta_j}{2} \ge \frac{1}{2} \sin \theta$. Con $\lvert \sin (t/2) \rvert \ge \lvert t \rvert/\pi$ per $\lvert t \rvert \le \pi$, questo dà
$$ \lvert \ell_j(x) \rvert \le \frac{\pi \lvert \sin n \theta \rvert}{n \lvert \theta - \theta_j \rvert} . $$
Inoltre $\lvert \sin n \theta \rvert = \lvert \sin n (\theta - \theta_j) \rvert \le n \lvert \theta - \theta_j \rvert$. Poni $s = n \theta/\pi$; allora $\lvert \ell_j(x) \rvert \le \min(\pi, 1/\lvert s - j \rvert)$. I due indici $j$ adiacenti a $s$ danno al più $2\pi$. Su ciascun lato gli altri indici hanno $\lvert s - j \rvert \ge 1, 2, \dots$, quindi danno al più $2 (1 + \frac{1}{2} + \dots + \frac{1}{n}) \le 2 (1 + \log n)$.
:::

Il programma calcola $\Lambda_n$ campionando $\lambda_n$ in ogni intervallo e rifinendo il campione massimo con la ricerca della sezione aurea.

```go file=examples/C1/interp/interp.go region=lebesgue
w := Weights(x)
f := func(t float64) float64 { return LebesgueFunction(x, w, t) }
for i := 0; i+1 < len(x); i++ {
    h := (x[i+1] - x[i]) / float64(m)
    best := 1
    for k := 1; k < m; k++ {
        if f(x[i]+float64(k)*h) > f(x[i]+float64(best)*h) {
            best = k
        }
    }
    a, b := x[i]+float64(best-1)*h, x[i]+float64(best+1)*h
    g := (math.Sqrt(5) - 1) / 2
    for b-a > 1e-13*(1+math.Abs(a)) { // golden section on [a, b]
        c, d := b-g*(b-a), a+g*(b-a)
        if f(c) > f(d) {
            b = d
        } else {
            a = c
        }
    }
    if v := f((a + b) / 2); v > lam {
        lam, at = v, (a+b)/2
    }
}
return lam, at
```

## Convergenza sui punti di Chebyshev

Sui punti di Chebyshev il fenomeno di Runge scompare. Se $f$ è analitica in un intorno di $[-1, 1]$, l'errore decresce come $\rho^{-n}$, dove $\rho > 1$ dipende dalla distanza dalla singolarità più vicina; lo dimostra il Capitolo 4. Per la funzione di Runge i poli in $\pm i/5$ danno $\rho = \frac{1}{5} + \sqrt{1 + 1/25} \approx 1.22$. Per una funzione meno regolare, l'@eq:itp-lebesgue e la velocità della migliore approssimazione danno comunque la convergenza: per $f(x) = \lvert x \rvert$ l'errore è circa $0.6/n$. La @fig:itp-convergence mostra i tre casi.

::: figure fig:itp-convergence {fig=c1-itp-convergence width=0.9}
L'errore massimo dell'interpolazione di grado $n$ su $[-1, 1]$, in scala logaritmica. Punti neri: funzione di Runge su punti equispaziati, sopra $10^{8}$ per $n = 60$. Punti in colore: funzione di Runge su punti di Chebyshev, che decresce con la pendenza della linea tratteggiata $\rho^{-n}$ fino al livello di arrotondamento vicino a $10^{-15}$. Punti vuoti: $\lvert x \rvert$ su punti di Chebyshev, circa $0.6/n$.
:::

Un caso contrario: aggiungere punti non aiuta sempre, nemmeno con i punti di Chebyshev. Poiché $\Lambda_n \to \infty$ per ogni famiglia di nodi, esiste una funzione continua $f$ i cui interpolanti sui punti di Chebyshev non convergono. Questa $f$ non può essere lipschitziana, per l'@eq:itp-lebesgue, la @prop:itp-chebyshev-log e il limite $\lVert f - p^* \rVert_\infty = O(1/n)$ per $f$ lipschitziana (teorema di Jackson). Per le funzioni che si incontrano in pratica, la formula baricentrica sui punti di Chebyshev è stabile per $n$ nell'ordine delle migliaia [@higham2004], ed è il metodo standard per interpolare su un intervallo.

::: pitfall pit:itp-equispaced-data
I dati su una griglia equispaziata sono comuni. Non usare un solo polinomio di grado alto: $\Lambda_n$ cresce come $2^{n}$, quindi anche gli errori di arrotondamento dei dati vengono amplificati di un fattore $10^{9}$ per $n = 40$. Usa una spline (@sec:itp-splines) oppure un polinomio di grado basso su ogni pezzo.
:::

::: check chk:itp-runge
1. Dimostra che $\Lambda_n \ge 1$ per ogni insieme di punti.
2. Scrivi i punti di Chebyshev di grado 2 e i loro pesi baricentrici, e scrivi l'interpolante di $f$ in essi.
3. Per l'@eq:itp-lebesgue, di quanto può essere peggiore della migliore approssimazione di grado 40 l'interpolazione su 41 punti di Chebyshev?
:::
