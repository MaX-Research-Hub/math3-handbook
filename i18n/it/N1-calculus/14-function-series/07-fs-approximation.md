---
title: Approssimazione con polinomi
source: content/N1-calculus/14-function-series/07-fs-approximation.md
source_hash: "ffc35cbd"
translator: agent
reviewed_by: ""
---

I polinomi sono le funzioni che un computer può calcolare usando solo addizioni e moltiplicazioni. Ci chiediamo quindi: ogni funzione continua su $[a, b]$ si può approssimare uniformemente con polinomi, con la precisione che vogliamo? I polinomi di Taylor del Capitolo 9 hanno bisogno delle derivate, e $|x - \tfrac12|$ non ha derivata in $\tfrac12$. Eppure la @sec:fs-continuity ha trovato polinomi $p_n(t^2)$ che tendono a $|t|$ uniformemente. Nel 1912 Sergej Bernstein diede una formula che va bene per ogni funzione continua.

::: definition def:bernstein-polynomial (Polinomio di Bernstein)
Sia $f : [0, 1] \to \mathbb{R}$ e $n \ge 1$. Il **polinomio di Bernstein** di grado $n$ di $f$ è
$$ B_n f(x) = \sum_{k=0}^n f\!\left(\frac kn\right) b_{n,k}(x) , \qquad b_{n,k}(x) = \binom nk x^k (1 - x)^{n-k} . $$
:::

$B_n f$ usa soltanto gli $n + 1$ valori $f(0), f(\tfrac1n), \dots, f(1)$, ed è un polinomio di grado al massimo $n$. Per $x \in [0, 1]$ i pesi $b_{n,k}(x)$ sono non negativi. Se conosci un po' di probabilità: $b_{n,k}(x)$ è la probabilità di ottenere esattamente $k$ teste in $n$ lanci di una moneta che dà testa con probabilità $x$. Il numero di teste è allora vicino a $nx$, quindi $k/n$ è vicino a $x$, e $B_n f(x)$ è una media di valori $f(k/n)$ in punti vicini a $x$. Il lemma successivo rende preciso il significato di «vicino».

::: lemma lem:fs-bernstein-moments (Tre somme)
Per $n \ge 1$ e per ogni $x$,
$$ \sum_{k=0}^n b_{n,k}(x) = 1 , \qquad \sum_{k=0}^n \frac kn\, b_{n,k}(x) = x , \qquad \sum_{k=0}^n \left( \frac kn - x \right)^2 b_{n,k}(x) = \frac{x(1 - x)}{n} . $$ {#eq:fs-moments}
:::

::: proof
La prima somma è $(x + (1 - x))^n = 1$ per il teorema del binomio. Per le altre usiamo $k\binom nk = n\binom{n-1}{k-1}$ e $k(k - 1)\binom nk = n(n - 1)\binom{n-2}{k-2}$. Con queste identità, e con il teorema del binomio per $n - 1$ e $n - 2$,
$$ \sum_{k=0}^n k\, b_{n,k}(x) = nx \sum_{j=0}^{n-1} b_{n-1,j}(x) = nx , \qquad \sum_{k=0}^n k(k-1)\, b_{n,k}(x) = n(n-1)x^2 . $$
Dividendo la prima per $n$ si ottiene la seconda somma. Per la terza, $\sum k^2 b_{n,k} = n(n-1)x^2 + nx$, quindi
$$ \sum_{k=0}^n (k - nx)^2 b_{n,k}(x) = n(n-1)x^2 + nx - 2nx \cdot nx + n^2x^2 = nx(1 - x) , $$
e dividiamo per $n^2$.
:::

::: lean lem:fs-bernstein-moments
:::

::: example ex:fs-bernstein-small (Polinomi di Bernstein di funzioni semplici)
1. Per l'@eq:fs-moments, $B_n 1 = 1$ e $B_n x = x$, quindi $B_n f = f$ per ogni $f$ lineare.
2. Per $f(x) = x^2$, sviluppa $(k/n)^2 = (k/n - x)^2 + 2x(k/n) - x^2$. Allora l'@eq:fs-moments dà $B_n f(x) = x^2 + x(1 - x)/n$. L'errore è $x(1 - x)/n$, massimo in $x = \tfrac12$, quindi $\lVert B_n f - f \rVert = 1/(4n)$.
3. Per $f(x) = |x - \tfrac12|$ e $n = 2$, $B_2 f(x) = \tfrac12(1 - x)^2 + 0 + \tfrac12 x^2$, e $B_2 f(\tfrac12) = \tfrac14$.
:::

Il secondo esempio è anche un controesempio di un altro tipo: $B_n$ non riproduce i polinomi di grado 2, e l'errore $1/(4n)$ diminuisce lentamente. I polinomi di Bernstein sono uno strumento per le dimostrazioni e per disegnare curve, non la migliore approssimazione a dato grado. La @fig:fs-bernstein li mostra per $|x - \tfrac12|$.

::: figure fig:fs-bernstein {fig=n1-bernstein width=1}
(a) $f(x) = |x - \tfrac12|$ (grigio) e $B_n f$ per $n = 5$ (punteggiato), $20$ (tratteggiato) e $80$ (continuo). Ogni $B_n f$ sta sopra $f$. (b) Gli errori $B_n f - f$. Ciascuno è massimo in $x = \tfrac12$, con i valori $0.1875$, $0.0881$ e $0.0445$. Quadruplicare il grado dimezza l'errore.
:::

::: theorem thm:weierstrass-approximation (Teorema di approssimazione di Weierstrass)
Sia $f$ continua su $[a, b]$. Per ogni $\varepsilon > 0$ esiste un polinomio $p$ con $\lVert f - p \rVert_{[a, b]} < \varepsilon$. Su $[0, 1]$, $B_n f \to f$ uniformemente.
:::

::: proof
Supponiamo dapprima $[a, b] = [0, 1]$. Per il @lem:int-bounded esiste un $M$ con $|f| \le M$ su $[0, 1]$. Sia $\varepsilon > 0$. Per il @thm:heine-cantor esiste un $\delta > 0$ tale che $|f(x) - f(y)| < \varepsilon/2$ ogni volta che $|x - y| < \delta$. Fissiamo $x \in [0, 1]$. Per la prima somma dell'@eq:fs-moments,
$$ f(x) - B_n f(x) = \sum_{k=0}^n \left( f(x) - f\!\left(\frac kn\right) \right) b_{n,k}(x) . $$
Dividiamo gli indici $k$ in due gruppi. Per $|k/n - x| < \delta$ il fattore $f(x) - f(k/n)$ ha valore assoluto minore di $\varepsilon/2$, e la somma di questi pesi è al massimo 1, quindi questo gruppo contribuisce al massimo $\varepsilon/2$. Per $|k/n - x| \ge \delta$ vale $1 \le (k/n - x)^2/\delta^2$, quindi
$$ \left| f(x) - f\!\left(\frac kn\right) \right| \le 2M \le \frac{2M}{\delta^2} \left( \frac kn - x \right)^2 , $$
e per la terza somma dell'@eq:fs-moments questo gruppo contribuisce al massimo $\dfrac{2M}{\delta^2} \cdot \dfrac{x(1 - x)}{n} \le \dfrac{M}{2n\delta^2}$. Quindi
$$ \lVert f - B_n f \rVert_{[0, 1]} \le \frac\varepsilon2 + \frac{M}{2n\delta^2} , $$ {#eq:fs-bernstein-bound}
e questa quantità è minore di $\varepsilon$ per ogni $n > M/(\varepsilon\delta^2)$. La stima non dipende da $x$, quindi $B_n f \to f$ uniformemente.

Per un intervallo $[a, b]$ qualsiasi, poniamo $g(t) = f(a + t(b - a))$ per $t \in [0, 1]$. Allora $g$ è continua, e la prima parte dà un polinomio $q$ con $\lVert g - q \rVert_{[0, 1]} < \varepsilon$. La funzione $p(x) = q\big((x - a)/(b - a)\big)$ è un polinomio, e per $x \in [a, b]$ il numero $t = (x - a)/(b - a)$ appartiene a $[0, 1]$, quindi $|f(x) - p(x)| = |g(t) - q(t)| < \varepsilon$.
:::

Per valutare $B_n f(x)$ non è necessario sviluppare i coefficienti binomiali. Paul de Casteljau, ingegnere della casa automobilistica Citroën, trovò nel 1959 uno schema di medie ripetute. È il metodo standard per disegnare le curve di Bézier al computer.

::: algorithm alg:bernstein (Algoritmo di de Casteljau per $B_n f(x)$)
1. dati i valori $c_k = f(k/n)$ per $k = 0, \dots, n$, e $x \in [0, 1]$
2. per $r = 1, 2, \dots, n$
3. | per $k = 0, 1, \dots, n - r$
4. | | poni $c_k = (1 - x)c_k + x c_{k+1}$
5. restituisci $c_0$
:::

::: proposition prop:fs-de-casteljau (L'algoritmo di de Casteljau è corretto)
Dopo il giro $r$ dell'@alg:bernstein si ha $c_k = \sum_{j=0}^r f\big(\tfrac{k+j}n\big) b_{r,j}(x)$ per $k = 0, \dots, n - r$. In particolare l'algoritmo restituisce $B_n f(x)$.
:::

::: proof
Per $r = 0$ la formula è $c_k = f(k/n)$, cioè il dato di ingresso. Poniamo $b_{r,j} = 0$ per $j < 0$ e $j > r$. Supponiamo valida la formula dopo il giro $r$. Il giro $r + 1$ dà
$$ (1 - x)c_k + x c_{k+1} = \sum_{j=0}^{r+1} f\!\left(\frac{k + j}n\right) \big( (1 - x) b_{r,j}(x) + x\, b_{r,j-1}(x) \big) . $$
Per la regola di Pascal $\binom{r+1}{j} = \binom rj + \binom r{j-1}$, la parentesi vale $\big(\binom rj + \binom r{j-1}\big) x^j (1 - x)^{r+1-j} = b_{r+1,j}(x)$. Dopo il giro $n$, la formula per $k = 0$ è la definizione di $B_n f(x)$.
:::

L'algoritmo richiede $n(n+1)/2$ passi, ciascuno con due moltiplicazioni. Per $x \in [0, 1]$ ogni passo sostituisce due numeri con una loro media ponderata, quindi tutti i valori intermedi stanno tra il minimo e il massimo degli $f(k/n)$, e non ci sono cancellazioni di numeri grandi. La versione Go segue l'@alg:bernstein riga per riga.

```go file=examples/N1/bernstein/bernstein.go region=casteljau
b := make([]float64, len(c))
copy(b, c)
n := len(b) - 1
for r := 1; r <= n; r++ {
    for k := 0; k <= n-r; k++ {
        b[k] = (1-x)*b[k] + x*b[k+1] // weighted mean of two neighbours
    }
}
return b[0] // after n rounds one value is left: B_n f(x)
```

I test confrontano il risultato con la somma della @def:bernstein-polynomial, controllano $B_n x^2 - x^2 = x(1 - x)/n$ in 201 punti e misurano l'errore per $|x - \tfrac12|$ su una griglia di 2001 punti. L'esecuzione sulla nostra macchina da test ha stampato:

```text
    n        error         at x 1/sqrt(2pi n)
    5    0.1875000       0.5000    0.1784124
   20    0.0880985       0.5000    0.0892062
   80    0.0444639       0.5000    0.0446031
  320    0.0222841       0.5000    0.0223016
```

L'errore si comporta come $1/\sqrt{2\pi n}$: per dimezzarlo, moltiplica il grado per 4. L'@exr:fs-bernstein-lipschitz dimostra la stima $1/(2\sqrt n)$ per questa $f$.

::: pitfall pit:fs-weierstrass-domain
Il teorema richiede un intervallo chiuso e limitato. Su $(0, 1]$ la funzione $1/x$ è continua, ma nessun polinomio dista da essa meno di 1: un polinomio $p$ è limitato su $[0, 1]$, diciamo da $K$, e allora $1/x > K + 1$ per $0 < x < 1/(K + 1)$ dà $|1/x - p(x)| > 1$. Inoltre il teorema non dà un'unica serie di potenze: i polinomi $B_n f$ per $n$ diversi hanno coefficienti diversi e non sono le somme parziali di un'unica serie. Il Capitolo 15 mostra che le somme delle serie di potenze formano una classe molto più piccola.
:::

::: check chk:fs-approximation
1. Calcola $B_2 f$ e $B_3 f$ in $x = \tfrac12$ per $f(x) = |x - \tfrac12|$.
2. Esegui a mano l'@alg:bernstein con $n = 2$, $(c_0, c_1, c_2) = (\tfrac12, 0, \tfrac12)$ e $x = \tfrac12$.
3. Usa l'@eq:fs-moments per trovare $B_n f$ con $f(x) = 3 - 2x$.
:::
