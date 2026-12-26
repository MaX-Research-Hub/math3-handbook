---
title: Successioni limitate senza sottosuccessione convergenti
source: content/N7-functional-analysis/07-weak-topologies/01-wtop-examples.md
source_hash: "a022c97d"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^m$ ogni successione limitata ha una sottosuccessione convergente (@prop:cpt-rm-sequential). Gran parte dell'analisi si fonda su questo fatto: una funzione continua su un insieme chiuso e limitato raggiunge un minimo, e una soluzione approssimata di un'equazione dà una soluzione esatta come limite. In uno spazio normato di dimensione infinita la palla unitaria chiusa non è compatta (@cor:nsp-compact-ball), e questa sezione mostra che cosa resta.

## Successioni ortonormali

::: proposition prop:wtop-orthonormal (Successioni ortonormali)
Sia $(e_n)$ una successione ortonormale in uno spazio di Hilbert $H$.

1. $\lVert e_n - e_m \rVert = \sqrt2$ per $n \ne m$, quindi nessuna sottosuccessione di $(e_n)$ converge in norma.
2. $\langle e_n, y \rangle \to 0$ per ogni $y \in H$. Dunque $f(e_n) \to 0$ per ogni $f \in H^*$.
:::

::: proof
Per $n \ne m$, per il teorema di Pitagora, $\lVert e_n - e_m \rVert^2 = \lVert e_n \rVert^2 + \lVert e_m \rVert^2 = 2$. Una sottosuccessione convergente sarebbe di Cauchy, ma i suoi termini distano $\sqrt2$ l'uno dall'altro. Per la disuguaglianza di Bessel (@prop:hilb-bessel), $\sum_n |\langle e_n, y \rangle|^2 \le \lVert y \rVert^2$. I termini di una serie convergente tendono a $0$, quindi $\langle e_n, y \rangle \to 0$. Ogni $f \in H^*$ è della forma $f(x) = \langle y, x \rangle$ per un $y \in H$ (@thm:hilb-riesz-frechet).
:::

::: lean prop:wtop-orthonormal
:::

I numeri $\langle e_n, y \rangle$ sono i coefficienti di $y$ rispetto al sistema ortonormale. La parte 2 dice che i coefficienti di un vettore di $H$ tendono a $0$ e che la velocità dipende da $y$. Per $y_k = 1/k$ in $\ell^2$ si ha $\langle e_n, y \rangle = 1/n$, come nella @fig:wtop-opening. Per $y_k = 1/(\sqrt{k} \log(k + 1))$ il decadimento è più lento e nessuna velocità va bene per ogni $y$.

Un computer vede solo un numero finito di coordinate. L'algoritmo seguente calcola gli accoppiamenti in $\ell^2$ usando le prime $N$ coordinate di ogni vettore.

::: algorithm alg:wtop-pairings (Accoppiamenti con un vettore fisso)
1. in ingresso il numero $m$ di vettori, il numero $N$ di coordinate, le coordinate $x_n(k)$ dei vettori $x_1, \dots, x_m$ e $y_1, \dots, y_N$
2. per $n = 1, \dots, m$ restituisci $p_n = \sum_{k=1}^{N} x_n(k) \, y_k$
:::

```go file=examples/N7/weak/weak.go region=pairings
p := make([]float64, m)
for n := 1; n <= m; n++ {
    s := 0.0
    for k := 1; k <= len(y); k++ {
        s += x(n, k) * y[k-1]
    }
    p[n-1] = s
}
```

Per $x_n = e_n$ e $n \le N$ l'algoritmo restituisce esattamente $p_n = y_n$. Per le medie $\frac1n (e_1 + \dots + e_n)$ della Sezione 7.3 restituisce $\frac1n (y_1 + \dots + y_n)$, che tende anch'esso a $0$.

::: example ex:wtop-sin (Oscillazioni rapide)
In $L^2[0, 2\pi]$ le funzioni $\sin(n x)/\sqrt{\pi}$ formano una successione ortonormale. Per la @prop:wtop-orthonormal, $\int_0^{2\pi} g(x) \sin(n x) \, dx \to 0$ per ogni $g \in L^2[0, 2\pi]$. Per $g(x) = x$, integrando per parti si ottiene
$$ \int_0^{2\pi} x \sin(n x) \, dx = \Big[ -\frac{x \cos(n x)}{n} \Big]_0^{2\pi} + \frac1n \int_0^{2\pi} \cos(n x) \, dx = -\frac{2\pi}{n} . $$
La @fig:wtop-sin mostra tre di queste funzioni e questi integrali. Ogni $\sin(n x)$ ha norma $\sqrt{\pi}$. Per $n$ grande le sue parti positiva e negativa contro una $g$ fissata quasi si cancellano, poiché $g$ varia poco su un periodo.
:::

::: figure fig:wtop-sin {fig=n7-wtop-sin width=0.95}
A sinistra: $\sin(n x)$ su $[0, 2\pi]$ per $n = 1$, $4$ e $16$. A destra: gli integrali $\int_0^{2\pi} x \sin(n x) \, dx$ per $n = 1, \dots, 20$, che tendono a $0$ come $1/n$.
:::

## Somme di vettori unitari in $c_0$

In $c_0$, sia $s_n = e_1 + \dots + e_n = (1, \dots, 1, 0, 0, \ldots)$. Ogni $f \in c_0^*$ ha la forma $f(x) = \sum_k a_k x_k$ per un $a \in \ell^1$ (@sec:bop-dual). Quindi
$$ f(s_n) = a_1 + \dots + a_n \to \sum_{k = 1}^\infty a_k , $$ {#eq:wtop-sums-c0}
e i numeri $f(s_n)$ convergono per ogni $f$. Però nessun $s \in c_0$ soddisfa $f(s) = \sum_k a_k$ per ogni $a \in \ell^1$. Con $a = e_k$ questo darebbe $s_k = 1$ per ogni $k$, e $(1, 1, \ldots) \notin c_0$. Il limite esiste come funzionale su $c_0^* = \ell^1$, cioè la successione $\mathbf{1} = (1, 1, \ldots)$ di $\ell^\infty$, che appartiene al biduale e non a $c_0$. La Sezione 7.6 riprende questo esempio.

## Il piano

Questi esempi suggeriscono una convergenza più debole: $x_n$ tende a $x$ se $f(x_n) \to f(x)$ per ogni $f \in X^*$. La Sezione 7.2 definisce la topologia debole di $X$, la topologia di questa convergenza. I suoi insiemi aperti sono pochi, quindi per una successione è più facile convergere, e per un insieme è più facile essere compatto. La Sezione 7.3 mostra che gli insiemi chiusi e convessi restano chiusi. La Sezione 7.4 definisce la topologia debole\* di $X^*$, che è ancora meno fine, e la Sezione 7.5 dimostra il teorema di Banach-Alaoglu: la palla unitaria chiusa di $X^*$ è compatta per questa topologia. La Sezione 7.6 stabilisce quando la palla unitaria chiusa di $X$ stessa è debolmente compatta, e la Sezione 7.7 studia i punti estremi degli insiemi convessi compatti.

::: check chk:wtop-examples
1. Sia $(e_n)$ la successione dei vettori unitari di $\ell^2$. Calcola $\langle e_n, y \rangle$ per $y = (1, -\frac12, \frac14, -\frac18, \ldots)$.
2. Nell'@ex:wtop-sin, calcola $\int_0^{2\pi} \sin(n x) \, dx$ e $\int_0^{2\pi} \sin(n x)^2 \, dx$ per $n \ge 1$. Il termine $\sin(n x)$ tende a $0$ nella norma di $L^2[0, 2\pi]$?
3. Sia $a_k = (-1)^{k+1}/k$. Calcola il limite di $f(s_n)$ nell'@eq:wtop-sums-c0.
:::
