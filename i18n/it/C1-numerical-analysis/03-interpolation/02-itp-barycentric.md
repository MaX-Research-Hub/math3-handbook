---
title: La formula baricentrica
source: content/C1-numerical-analysis/03-interpolation/02-itp-barycentric.md
source_hash: "c6fc8d0d"
translator: agent
reviewed_by: ""
---

La forma di Lagrange (@eq:itp-lagrange-form) richiede $n$ prodotti di $n$ fattori per ogni punto $x$, quindi $O(n^2)$ operazioni, e i suoi termini sono grandi e di segni diversi. Una piccola modifica della stessa formula richiede $O(n)$ operazioni per ogni punto, ci permette di aggiungere un nodo a basso costo ed è stabile in virgola mobile. Tutto si basa su un solo polinomio.

## Il polinomio nodale e i pesi

::: definition def:itp-node-polynomial (Polinomio nodale e pesi baricentrici)
Il **polinomio nodale** dei nodi $x_0, \dots, x_n$ è
$$ \ell(x) = (x - x_0)(x - x_1) \cdots (x - x_n) . $$
I pesi baricentrici sono i numeri
$$ w_j = \frac{1}{\prod_{k \ne j} (x_j - x_k)} = \frac{1}{\ell'(x_j)} \qquad (j = 0, \dots, n) . $$ {#eq:itp-weights}
:::

::: lean def:itp-node-polynomial
:::

Il polinomio nodale ha grado $n + 1$ e si annulla esattamente nei nodi. Le due forme di $w_j$ coincidono perché $\ell'(x_j)$ è il prodotto dei fattori di $\ell$ diversi da $x - x_j$, valutato in $x_j$. Poiché $\ell(x)/(x - x_j) = \prod_{k \ne j} (x - x_k)$, la base di Lagrange è
$$ \ell_j(x) = \ell(x) \frac{w_j}{x - x_j} \qquad (x \ne x_j) . $$ {#eq:itp-lj-from-ell}

::: example ex:itp-weights (Pesi di tre nodi)
Per i nodi $0, 1, 3$: $w_0 = 1/((0 - 1)(0 - 3)) = 1/3$, $w_1 = 1/((1 - 0)(1 - 3)) = -1/2$ e $w_2 = 1/((3 - 0)(3 - 1)) = 1/6$.
:::

## Due forme baricentriche

::: proposition prop:itp-barycentric (Formula baricentrica)
Sia $p \in \mathcal{P}_n$ il polinomio che interpola $f_0, \dots, f_n$ nei nodi $x_0, \dots, x_n$. Per ogni $x$ che non sia un nodo,
$$ p(x) = \ell(x) \sum_{j = 0}^{n} \frac{w_j}{x - x_j} f_j \qquad \text{e} \qquad p(x) = \frac{\displaystyle \sum_{j = 0}^{n} \frac{w_j}{x - x_j} f_j}{\displaystyle \sum_{j = 0}^{n} \frac{w_j}{x - x_j}} . $$ {#eq:itp-bary}
:::

::: proof
La prima forma è l'@eq:itp-lagrange-form con l'@eq:itp-lj-from-ell. Applicala alla costante $1$, che è l'interpolante di se stessa: $1 = \ell(x) \sum_j w_j/(x - x_j)$. Dividi la prima forma per questa e $\ell(x)$ si cancella.
:::

::: lean prop:itp-barycentric
:::

La prima forma è la formula di Lagrange modificata, e la seconda è la **formula baricentrica**, così chiamata perché $p(x)$ è una media pesata dei $f_j$ con pesi la cui somma è 1. Nella seconda forma i pesi entrano come quoziente, quindi un fattore comune di tutti i $w_j$ si cancella. Il calcolo dei pesi costa $O(n^2)$ operazioni una volta per tutte, e poi ogni valore di $p$ costa circa $5n$ operazioni. Un nuovo nodo $x_{n + 1}$ costa $O(n)$: dividi ogni $w_j$ per $x_j - x_{n + 1}$ e calcola $w_{n + 1}$.

```go file=examples/C1/interp/interp.go region=weights
w := make([]float64, len(x))
for j := range x {
    p := 1.0
    for k := range x {
        if k != j {
            p *= x[j] - x[k]
        }
    }
    w[j] = 1 / p
}
return w
```

```go file=examples/C1/interp/interp.go region=barycentric
num, den := 0.0, 0.0
for j := range x {
    d := t - x[j]
    if d == 0 {
        return f[j] // t is a node
    }
    num += w[j] / d * f[j]
    den += w[j] / d
}
return num / den
```

Il test `d == 0` restituisce il dato in un nodo. Vicino a un nodo la formula non richiede precauzioni: il termine grande $w_j f_j/(x - x_j)$ al numeratore e $w_j/(x - x_j)$ al denominatore portano lo stesso errore di arrotondamento, che si cancella nel quoziente.

::: example ex:itp-bary-eval (La formula baricentrica a mano)
Prendi i nodi $0, 1, 3$ dell'@ex:itp-weights, i valori $1, 3, 1$ e $x = 2$. I quozienti $w_j/(x - x_j)$ sono $\frac{1}{6}$, $-\frac{1}{2}$ e $-\frac{1}{6}$, con somma $-\frac{1}{2}$. Il numeratore è $\frac{1}{6} - \frac{3}{2} - \frac{1}{6} = -\frac{3}{2}$, quindi $p(2) = 3$. Infatti $p(x) = 1 + 3x - x^2$.
:::

Un caso contrario: con pesi non proporzionali a quelli dell'@eq:itp-weights, la seconda forma dell'@eq:itp-bary assume comunque i valori $f_j$ nei nodi, ma è una funzione razionale e non un polinomio. Per i nodi $0, 1, 3$, i pesi $1, -1, 1$ e i dati $f = 1$ si trova $1$; per i dati $f_j = x_j$ dà $2x^2/(x^2 - 2x + 3)$, non $x$. Berrut e Trefethen [@berrut2004] descrivono questi interpolanti razionali.

## Nodi equispaziati

::: proposition prop:itp-weights-equispaced (Pesi per nodi equispaziati)
Per i nodi $x_j = a + jh$, $j = 0, \dots, n$,
$$ w_j = \frac{(-1)^{n - j}}{h^{n} \, n!} \binom{n}{j} . $$
:::

::: proof
$\prod_{k \ne j} (x_j - x_k) = h^{n} \prod_{k < j} (j - k) \prod_{k > j} (j - k) = h^{n} \, j! \, (-1)^{n - j} (n - j)!$.
:::

::: lean prop:itp-weights-equispaced
:::

Il fattore comune $1/(h^n n!)$ si cancella nella seconda forma, quindi bastano i pesi $(-1)^j \binom{n}{j}$. I loro valori assoluti variano da $1$ a circa $2^n/\sqrt{n}$. La @sec:itp-runge mostra che questo squilibrio è il motivo per cui i nodi equispaziati danno risultati scadenti.

## Stabilità

N. Higham ha dimostrato che entrambe le forme sono stabili in virgola mobile [@higham2004]. La prima forma è stabile all'indietro: il valore calcolato è l'interpolante esatto dei dati $f_j (1 + \delta_j)$ con $\lvert \delta_j \rvert$ al massimo un piccolo multiplo di $n u$. La seconda forma è stabile in avanti: il suo errore è al massimo dell'ordine $n u \Lambda_n \max_j \lvert f_j \rvert$, dove $\Lambda_n$ è la costante di Lebesgue della @sec:itp-runge. Per i punti di Chebyshev $\Lambda_n$ è piccola, quindi la seconda forma è accurata per ogni grado usato in pratica.

::: pitfall pit:itp-weight-overflow
Per $n$ grande i pesi dell'@eq:itp-weights possono andare in overflow o in underflow: con 1000 nodi in $[0, 1]$ ogni prodotto ha 999 fattori minori di 1. Riscala l'intervallo in modo che sia lungo circa 4, oppure usa le forme chiuse della @prop:itp-weights-equispaced e della @sec:itp-runge, dove contano solo i rapporti tra i pesi.
:::

::: check chk:itp-barycentric
1. Trova $\ell$ e i pesi dei nodi $-1, 1$, e scrivi la seconda forma dell'@eq:itp-bary. È la retta per i due punti?
2. Quante operazioni costa un valore della seconda forma, e quante costa aggiungere un nodo?
3. Perché la seconda forma può usare i pesi $(-1)^j \binom{n}{j}$ al posto di quelli della @prop:itp-weights-equispaced?
:::
