---
title: Quadratura di Clenshaw-Curtis
source: content/C1-numerical-analysis/06-quadrature/06-qdr-clenshaw-curtis.md
source_hash: "de7d38ad"
translator: agent
reviewed_by: ""
---

Le regole di Gauss hanno il grado più elevato, ma i loro nodi vanno calcolati e le regole con $n$ e $2n$ nodi non condividono alcun valore. Il Capitolo 4 ha mostrato che l'interpolazione nei punti di Chebyshev $x_j = \cos(j\pi/n)$ è vicina alla migliore approssimazione, e il Capitolo 5 ha calcolato i coefficienti di Chebyshev dell'interpolante con una sola FFT. Integrare tale interpolante fornisce una regola con nodi espliciti, pesi positivi e un algoritmo veloce. Sulla maggior parte delle funzioni integrande è accurata quanto Gauss.

## La regola

Ogni polinomio di Chebyshev ha un integrale semplice. Con $x = \cos \theta$,
$$ \int_{-1}^{1} T_k(x) \, dx = \int_0^{\pi} \cos k\theta \, \sin \theta \, d\theta = \begin{cases} \dfrac{2}{1 - k^{2}} , & k \text{ pari} , \\ 0 , & k \text{ dispari} , \end{cases} $$ {#eq:qdr-chebyshev-moments}
poiché $2 \cos k\theta \sin \theta = \sin(k + 1)\theta - \sin(k - 1)\theta$ e $\int_0^{\pi} \sin m\theta \, d\theta = (1 - (-1)^{m})/m$ per $m \ne 0$. Il caso $k = 1$ è diretto.

::: definition def:qdr-clenshaw-curtis (Regola di Clenshaw-Curtis)
Sia $n \ge 1$ e sia $p_n = \sum_{k = 0}^{n} c_k T_k$ l'interpolante di $f$ negli $n + 1$ punti di Chebyshev $x_j = \cos(j\pi/n)$ della @def:itp-chebyshev-points. La regola di Clenshaw-Curtis è
$$ Q^{\mathrm{CC}}_{n}(f) = \int_{-1}^{1} p_n(x) \, dx = \sum_{\substack{k = 0 \\ k \text{ pari}}}^{n} \frac{2 \, c_k}{1 - k^{2}} . $$
La **quadratura di Clenshaw-Curtis** è l'integrazione con queste regole, su altri intervalli dopo un cambio di variabile lineare.
:::

::: lean def:qdr-clenshaw-curtis
:::

I coefficienti $c_k$ si ottengono da una sola FFT di lunghezza $2n$, per la @prop:tgi-chebyshev-dct, quindi la regola costa $O(n \log n)$ operazioni oltre agli $n + 1$ valori di $f$. La funzione Go `ClenshawCurtis` chiama `ChebCoeffsFFT` del Capitolo 5 e somma i termini a indice pari. La regola è interpolatoria con $n + 1$ nodi, quindi il suo grado di esattezza è almeno $n$, ed è $n + 1$ per $n$ pari per simmetria.

## I pesi

I pesi si ottengono sostituendo l'@eq:bap-coeff-sum nella definizione.

::: proposition prop:qdr-clenshaw-curtis-weights (Pesi di Clenshaw-Curtis) {lean="none: the proof is long: sums of cosines from the Chebyshev series of the interpolant"}
Sia $n$ pari. La regola di Clenshaw-Curtis è $\sum_{j = 0}^{n} w_j f(x_j)$ con
$$ w_j = \frac{\gamma_j}{n} \Bigl( 1 - \sum_{k = 1}^{n/2} \frac{b_k}{4k^{2} - 1} \cos \frac{2kj\pi}{n} \Bigr) , $$ {#eq:qdr-cc-weights}
dove $\gamma_0 = \gamma_n = 1$ e $\gamma_j = 2$ negli altri casi, e $b_k = 2$ per $k < n/2$ e $b_{n/2} = 1$. Tutti i pesi sono positivi.
:::

::: proof
Per l'@eq:bap-coeff-sum, $c_k = \frac{2}{n} \sum''_{j} f(x_j) \cos(jk\pi/n)$, dove i due apici dimezzano i termini con $j = 0$ e $j = n$, e $c_0$ e $c_n$ vengono dimezzati di nuovo. Sostituisci questo nella definizione e raccogli il coefficiente di $f(x_j)$. Il termine $k = 0$ dà $\frac{2}{n} \cdot \frac{1}{2} \cdot 2 = \frac{2}{n}$. Un $k = 2m$ pari con $0 < 2m < n$ dà $\frac{2}{n} \cos(2mj\pi/n) \cdot \frac{2}{1 - 4m^{2}}$, e $k = n$ dà la metà di questo. Raccogliendo $\frac{2}{n}$ e il fattore $\frac{1}{2}$ per $j = 0$ e $j = n$, ottieni l'@eq:qdr-cc-weights. Per la positività, $\frac{1}{4k^{2} - 1} = \frac{1}{2} \bigl( \frac{1}{2k - 1} - \frac{1}{2k + 1} \bigr)$, quindi $\sum_{k \ge 1} \frac{2}{4k^{2} - 1} = 1$ per cancellazione a catena. Poiché $b_{n/2} = 1 < 2$, la somma $\sum_{k} b_k/(4k^{2} - 1)$ è minore di 1, quindi il fattore tra parentesi è positivo per ogni $j$.
:::

Per $n = 4$ i pesi sono $\frac{1}{15}, \frac{8}{15}, \frac{4}{5}, \frac{8}{15}, \frac{1}{15}$. Una trasformata dei coseni calcola tutti i pesi in $O(n \log n)$ operazioni.

```go file=examples/C1/quad/quad.go region=clenshaw-curtis
w := make([]float64, n+1)
for j := 0; j <= n; j++ {
    s := 1.0 // the term k = 0
    for k := 1; k <= n/2; k++ {
        b := 2.0
        if 2*k == n {
            b = 1 // the last term is halved
        }
        s -= b / float64(4*k*k-1) * math.Cos(float64(2*k*j)*math.Pi/float64(n))
    }
    w[j] = 2 * s / float64(n)
}
w[0] /= 2
w[n] /= 2
return w
```

Il test Go verifica che i pesi siano positivi e che la loro somma sia 2. I punti di Chebyshev per $n$ sono tra quelli per $2n$, quindi raddoppiare $n$ riutilizza tutti i valori vecchi, il che fornisce una stima dell'errore gratuita.

## Gauss contro Clenshaw-Curtis

Con $N$ valori di $f$, la regola di Gauss ha grado $2N - 1$ e la regola di Clenshaw-Curtis circa $N$. Ci si aspetta che Gauss richieda la metà dei valori. La @fig:qdr-gauss-vs-cc mostra il confronto per tre funzioni.

::: figure fig:qdr-gauss-vs-cc {fig=c1-qdr-gauss-vs-cc width=0.95}
Gli errori di Gauss-Legendre (punti neri) e di Clenshaw-Curtis (cerchi in colore) su $[-1, 1]$ in funzione del numero $N$ di valori di $f$, per $N = 3, 5, \dots, 65$. (a) $f = e^{x}$: Gauss raggiunge il livello di arrotondamento a $N = 7$ e Clenshaw-Curtis a $N = 13$. (b) $f = 1/(1 + 16x^{2})$: i due errori sono vicini fino a circa $10^{-10}$, e a $N = 65$ valgono $1.3 \cdot 10^{-14}$ e $9.5 \cdot 10^{-13}$. (c) $f = \lvert x \rvert^{3}$: entrambi gli errori decrescono come $N^{-4}$, e a $N = 65$ valgono $8.8 \cdot 10^{-8}$ e $9.7 \cdot 10^{-8}$.
:::

Il fattore 2 si vede solo per la funzione intera $e^{x}$. L'esempio Go stampa il confronto per la seconda funzione, con $n$ nodi di Gauss e $n + 1$ punti di Chebyshev:

```text
4   1.5e-01  2.6e-01
8   2.3e-02  3.1e-02
16  4.4e-04  5.8e-04
32  1.6e-07  2.3e-07
```

Trefethen ha spiegato perché [@trefethen2008]. Clenshaw-Curtis è esatta solo fino al grado $n + 1$, ma integra $T_k$ per $n < k < 2n$ quasi correttamente. Nei punti $x_j$, $T_k$ assume gli stessi valori di $T_{2n - k}$, il che è aliasing come nel Capitolo 5, quindi la regola restituisce $\int T_{2n - k} = 2/(1 - (2n - k)^{2})$ al posto di $2/(1 - k^{2})$. I due numeri differiscono molto solo quando $k$ è vicino a $2n$, e lì il coefficiente di $T_k$ in una funzione regolare è già piccolo quanto l'errore di Gauss. Quindi l'errore della regola su $f = \sum a_k T_k$ è approssimativamente $\sum_{k > n} \lvert a_k \rvert$ volte fattori piccoli. Per una funzione analitica in $E_\rho$ i coefficienti decrescono come $\rho^{-k}$, e l'errore di Clenshaw-Curtis è $O(\rho^{-n})$, contro $O(\rho^{-2n})$ per Gauss. Trefethen ha inoltre mostrato che l'errore di Clenshaw-Curtis decresce dapprima circa con la velocità di Gauss $\rho^{-2n}$, e passa a quella più lenta solo quando è già piccolo; nel riquadro (b) il cambiamento avviene vicino a $10^{-10}$. Per una funzione con $k$ derivate a variazione limitata, entrambi gli errori sono $O(n^{-k})$, con costanti simili [@trefethen2008].

Un caso contrario: le regole di Clenshaw-Curtis con nodi equispaziati al posto dei punti di Chebyshev sarebbero le regole di Newton-Cotes, con i loro pesi negativi. La positività della @prop:qdr-clenshaw-curtis-weights dipende dall'addensarsi dei punti vicino a $\pm 1$.

::: pitfall pit:qdr-count-values
Confronta le regole a parità di numero di valori di $f$, non a parità di $n$. La funzione Go `ClenshawCurtis(f, n)` usa $n + 1$ valori, e `Gauss(f, a, b, n)` usa $n$. Per funzioni integrande costose il numero di valori è il costo, e il fatto che i valori si riutilizzano quando $n$ raddoppia è un vantaggio di Clenshaw-Curtis.
:::

::: check chk:qdr-clenshaw-curtis
1. Dimostra con l'@eq:qdr-cc-weights che la regola di Clenshaw-Curtis per $n = 2$ è la regola di Simpson.
2. Verifica che i pesi per $n = 4$ sommano a 2.
3. Per quale delle tre funzioni della @fig:qdr-gauss-vs-cc preferiresti Gauss, e perché?
:::
