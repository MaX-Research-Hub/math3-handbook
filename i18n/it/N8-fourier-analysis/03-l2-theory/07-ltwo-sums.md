---
title: Polinomi di Bernoulli e i valori pari di zeta
source: content/N8-fourier-analysis/03-l2-theory/07-ltwo-sums.md
source_hash: "6efd68d4"
translator: agent
reviewed_by: ""
---

L'identità di Parseval ha dato $\zeta(2)$ nella Sezione 3.1 e $\zeta(4)$ nel @cor:ltwo-zeta-four. Ogni passo richiedeva una nuova funzione. Una famiglia di polinomi dà tutti i valori $\zeta(2k)$ in una volta sola, con una serie di Fourier puntuale.

I polinomi di Bernoulli sono definiti da $B_0(x) = 1$ e, per $k \ge 1$,
$$ B_k'(x) = k B_{k-1}(x) , \qquad \int_0^1 B_k(x) \, dx = 0 . $$ {#eq:ltwo-bernoulli-polynomials}
La derivata determina $B_k$ a meno di una costante, e l'integrale fissa la costante. I primi quattro sono
$$ B_1(x) = x - \tfrac12 , \quad B_2(x) = x^2 - x + \tfrac16 , \quad B_3(x) = x^3 - \tfrac32 x^2 + \tfrac12 x , \quad B_4(x) = x^4 - 2x^3 + x^2 - \tfrac{1}{30} . $$
Per $k \ge 2$, $B_k(1) - B_k(0) = k \int_0^1 B_{k-1} = 0$. La funzione $z e^{xz} / (e^z - 1)$ ha sviluppo $\sum_k B_k(x) z^k / k!$. La sua derivata rispetto a $x$ è $z$ volte se stessa, e il suo integrale su $[0, 1]$ è $1$, quindi i suoi coefficienti soddisfano l'@eq:ltwo-bernoulli-polynomials. Per $x = 0$ ottieni la serie della @prop:laur-bernoulli. Quindi $B_k(0)$ è il numero di Bernoulli $B_k$.

::: proposition prop:ltwo-bernoulli (Serie di Fourier dei polinomi di Bernoulli)
Sia $k \ge 1$ e sia $g_k$ la funzione $2\pi$-periodica con $g_k(\theta) = B_k(\theta / 2\pi)$ per $0 \le \theta < 2\pi$. Allora $\hat g_k(0) = 0$ e
$$ \hat g_k(n) = -\frac{k!}{(2\pi i n)^k} \qquad (n \ne 0) . $$
Per $k \ge 2$ e $0 \le x \le 1$, la serie
$$ B_k(x) = -\frac{k!}{(2\pi i)^k} \sum_{n \ne 0} \frac{e^{2\pi i n x}}{n^k} $$ {#eq:ltwo-bernoulli-series}
converge assolutamente e uniformemente.
:::

::: proof
Con la sostituzione $\theta = 2\pi x$ ottieni $\hat g_k(n) = \int_0^1 B_k(x) e^{-2\pi i n x} \, dx$, e $\hat g_k(0) = 0$ per l'@eq:ltwo-bernoulli-polynomials. Sia $n \ne 0$ e integra per parti:
$$ \hat g_k(n) = \Big[ \frac{B_k(x) e^{-2\pi i n x}}{-2\pi i n} \Big]_0^1 + \frac{k}{2\pi i n} \, \hat g_{k-1}(n) . $$
Per $k = 1$ la parentesi quadra vale $\frac{-1}{2\pi i n}$ e $\hat g_0(n) = 0$, quindi $\hat g_1(n) = -\frac{1}{2\pi i n}$. Per $k \ge 2$ la parentesi quadra si annulla poiché $B_k(1) = B_k(0)$, e $\hat g_k(n) = \frac{k}{2\pi i n} \hat g_{k-1}(n)$. Per induzione ottieni la formula. Per $k \ge 2$, $g_k$ è continua e $\sum_n |\hat g_k(n)| < \infty$, quindi il @thm:fser-absolute-convergence dà l'@eq:ltwo-bernoulli-series.
:::

::: lean prop:ltwo-bernoulli
:::

Poni $x = 0$ nell'@eq:ltwo-bernoulli-series. Per $k \ge 3$ dispari i termini $n$ e $-n$ si cancellano, quindi $B_k = 0$, come nella parte 3 della @prop:laur-bernoulli. Per $k = 2m$, $(2\pi i n)^{2m} = (-1)^m (2\pi n)^{2m}$ e i termini $\pm n$ sono uguali. Quindi
$$ B_{2m} = (-1)^{m+1} \frac{2 \, (2m)!}{(2\pi)^{2m}} \, \zeta(2m) , \qquad \zeta(2m) = (-1)^{m+1} \frac{2^{2m-1} \pi^{2m}}{(2m)!} \, B_{2m} . $$
Questa è l'@eq:gz-zeta-even, che N5, *Analisi complessa*, ottiene dalle frazioni parziali di $\pi \cot \pi z$. Lì la @prop:gz-zeta-bernoulli dà anche i valori $\zeta(-n) = (-1)^n B_{n+1} / (n+1)$. Qui i valori pari vengono dalla serie di Fourier di un polinomio. La @fig:ltwo-bernoulli mostra le funzioni $g_k$. Per $k \ge 2$ sono continue e hanno coefficienti piccoli, mentre $g_1$ è un dente di sega con un salto.

::: figure fig:ltwo-bernoulli {fig=n8-ltwo-bernoulli width=0.8}
Le funzioni di Bernoulli $g_k$, $2\pi$-periodiche e uguali a $B_k(\theta / 2\pi)$ su $[0, 2\pi)$, per $k = 1, 2, 3, 4$, su $[-2\pi, 2\pi]$. La funzione $g_1$ salta di $1$ nei multipli di $2\pi$. Le altre sono continue, e $g_2(0) = \frac16$ e $g_4(0) = -\frac{1}{30}$ sono $\frac{\zeta(2)}{\pi^2}$ e $-\frac{3 \zeta(4)}{\pi^4}$.
:::

La formula si calcola in modo esatto con i numeri razionali, e solo alla fine si moltiplica per una potenza di $\pi$.

::: algorithm alg:ltwo-zeta (Valori pari di zeta dai numeri di Bernoulli)
1. in ingresso $k \ge 1$
2. calcola $B_0, \dots, B_{2k}$ come frazioni esatte da $B_0 = 1$ e $\sum_{j=0}^{m} \binom{m+1}{j} B_j = 0$ per $m \ge 1$
3. restituisci $(-1)^{k+1} 2^{2k-1} \pi^{2k} B_{2k} / (2k)!$
:::

```go file=examples/N8/parseval/parseval.go region=bernoulli
B := make([]*big.Rat, n+1)
B[0] = big.NewRat(1, 1)
for m := 1; m <= n; m++ {
    // binom(m+1, m) B_m = -sum_{j<m} binom(m+1, j) B_j, and binom(m+1, m) = m+1
    s := new(big.Rat)
    for j := 0; j < m; j++ {
        b := new(big.Rat).SetInt(new(big.Int).Binomial(int64(m+1), int64(j)))
        s.Add(s, b.Mul(b, B[j]))
    }
    B[m] = s.Quo(s.Neg(s), big.NewRat(int64(m+1), 1))
}
```

Restituisce $B_6 = \frac{1}{42}$ e $B_8 = -\frac{1}{30}$, poi $\zeta(2) = 1.6449341$, $\zeta(4) = 1.0823232$, $\zeta(6) = \frac{\pi^6}{945} = 1.0173431$ e $\zeta(8) = \frac{\pi^8}{9450}$. Le somme dirette convergono lentamente. La coda $\frac{\pi^2}{6} - \sum_{n \le N} \frac{1}{n^2}$ sta tra $\frac{1}{N+1}$ e $\frac{1}{N}$ per il criterio dell'integrale (@eq:tech-tail-bounds). Per $N = 10$ vale $0.0952$, come nella @fig:res-basel. N5 ha trovato $\zeta(2)$ con i residui (@prop:res-basel), e anche $\sum_n \frac{1}{1 + n^2} = \pi \coth \pi \approx 3.1533$ (@eq:res-sum-b con $b = 1$). Il Capitolo 7 ritrova questa somma con la formula di somma di Poisson.

::: check chk:ltwo-sums
1. Calcola $\zeta(6)$ da $B_6 = \frac{1}{42}$.
2. Perché la dimostrazione dell'@eq:ltwo-bernoulli-series richiede $k \ge 2$? Che cosa dà la serie di Fourier di $g_1$ in $x = 0$?
3. Poni $x = \frac12$ e $k = 2$ nell'@eq:ltwo-bernoulli-series per trovare $\sum_{n \ge 1} \frac{(-1)^n}{n^2}$.
:::
