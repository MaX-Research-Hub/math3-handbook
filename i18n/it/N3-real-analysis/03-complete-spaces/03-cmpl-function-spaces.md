---
title: Gli spazi di funzioni sono completi
source: content/N3-real-analysis/03-complete-spaces/03-cmpl-function-spaces.md
source_hash: "9197e9ef"
translator: agent
reviewed_by: ""
---

La dimostrazione per $\mathbb{R}^m$ trovava il limite coordinata per coordinata e poi usava il massimo di un numero finito di indici $N_k$. Per una funzione su un insieme infinito, o per una successione con infiniti termini, ci sono infinite coordinate, e un massimo di infiniti indici potrebbe non esistere. Il ragionamento che segue evita questo problema: si fissa prima $N$ con la proprietà di Cauchy e poi si fa tendere l'altro indice a infinito in una disuguaglianza.

::: theorem thm:cmpl-bounded-functions (Lo spazio delle funzioni limitate è completo)
Per ogni insieme $X$, lo spazio $B(X)$ delle funzioni limitate $X \to \mathbb{R}$ con la distanza uniforme $d_\infty$ è completo.
:::

::: proof
Sia $(f_n)$ una successione di Cauchy in $B(X)$. Per ogni $x \in X$ si ha $|f_n(x) - f_m(x)| \le d_\infty(f_n, f_m)$, quindi $(f_n(x))$ è una successione di Cauchy di numeri reali. Per il criterio di Cauchy ha un limite, che chiamiamo $f(x)$. Questo definisce una funzione $f \colon X \to \mathbb{R}$, e mostriamo che $f$ appartiene a $B(X)$ e che $f_n \to f$.

Sia $\varepsilon > 0$ e scegliamo $N$ tale che $d_\infty(f_n, f_m) < \varepsilon$ per $m, n \ge N$. Fissiamo $n \ge N$ e $x \in X$. Per ogni $m \ge N$,
$$ |f_n(x) - f_m(x)| < \varepsilon . $$
Facciamo tendere $m \to \infty$. Il primo membro tende a $|f_n(x) - f(x)|$, quindi $|f_n(x) - f(x)| \le \varepsilon$. Ciò vale per ogni $x$ con lo stesso $N$. Ponendo $n = N$ si ottiene $|f(x)| \le |f_N(x)| + \varepsilon$, quindi $f$ è limitata e appartiene a $B(X)$. Prendendo l'estremo superiore rispetto a $x$ si ottiene $d_\infty(f_n, f) \le \varepsilon$ per ogni $n \ge N$. Dunque $f_n \to f$ in $B(X)$.
:::

::: lean thm:cmpl-bounded-functions
:::

Il limite $f$ nella dimostrazione è il limite puntuale delle $f_n$, e la convergenza è uniforme, come nel criterio di Cauchy per la convergenza uniforme di N1 (@prop:uniform-cauchy). La @fig:cmpl-uniform-limit mostra la fascia di semilarghezza $\varepsilon$ attorno a $f_N$ che contiene tutti i termini successivi e il limite.

::: figure fig:cmpl-uniform-limit {fig=n3-cmpl-uniform-limit width=0.8}
Le somme parziali $f_n(x) = \sum_{k=1}^n \sin(kx)/k^2$ su $[0, 2\pi]$ formano una successione di Cauchy rispetto alla distanza uniforme. La fascia di semilarghezza $\varepsilon = \tfrac13$ attorno a $f_3$ è colorata. Le somme successive $f_6$ e $f_{40}$ vi restano dentro, così come il limite, poiché $\sum_{k > 3} 1/k^2 < \tfrac13$.
:::

Due spazi del Capitolo 1 sono casi particolari. Lo spazio $\ell^\infty$ delle successioni limitate è $B(\mathbb{N})$, quindi è completo. Lo spazio $C[a, b]$ delle funzioni continue con la distanza uniforme è un sottoinsieme di $B([a, b])$, poiché una funzione continua su $[a, b]$ è limitata.

::: corollary cor:cmpl-continuous-functions (Lo spazio $C[a, b]$ è completo)
Lo spazio $C[a, b]$ con la distanza uniforme $d_\infty$ è completo.
:::

::: proof
Un limite in $B([a, b])$ di funzioni continue è un limite uniforme, quindi è continuo per il @thm:uniform-limit-continuous. Dunque $C[a, b]$ è un insieme chiuso di $B([a, b])$ per il @thm:mtop-closed-sequential, ed è completo per il @thm:cmpl-closed-subspace.
:::

::: lean cor:cmpl-continuous-functions
:::

La stessa idea, fissare $N$ e far tendere l'altro indice a infinito, funziona per la somma dei quadrati in $\ell^2$, una somma parziale alla volta.

::: proposition prop:cmpl-l2-complete (Lo spazio $\ell^2$ è completo)
Lo spazio $\ell^2$ delle successioni quadraticamente sommabili con la metrica $d_2$ è completo.
:::

::: proof
Sia $(x^{(n)})$ una successione di Cauchy in $\ell^2$ e scriviamo $x^{(n)}_k$ per il $k$-esimo termine di $x^{(n)}$. Poiché $|x^{(n)}_k - x^{(m)}_k| \le d_2(x^{(n)}, x^{(m)})$, ogni successione $(x^{(n)}_k)_n$ è una successione di Cauchy di numeri reali, con un limite $y_k$. Sia $y = (y_k)$.

Sia $\varepsilon > 0$ e scegliamo $N$ tale che $d_2(x^{(n)}, x^{(m)}) < \varepsilon$ per $m, n \ge N$. Fissiamo $n \ge N$ e un numero $K$. Per $m \ge N$,
$$ \sum_{k=1}^K \big( x^{(n)}_k - x^{(m)}_k \big)^2 \le d_2\big(x^{(n)}, x^{(m)}\big)^2 < \varepsilon^2 . $$
Facciamo tendere $m \to \infty$ in questa somma finita: $\sum_{k=1}^K (x^{(n)}_k - y_k)^2 \le \varepsilon^2$. La limitazione vale per ogni $K$, quindi la serie $\sum_k (x^{(n)}_k - y_k)^2$ converge con somma al più $\varepsilon^2$. Dunque la successione $x^{(n)} - y$ appartiene a $\ell^2$. Poiché $(a - b)^2 \le 2a^2 + 2b^2$ per $a$ e $b$ reali, la differenza di due successioni di $\ell^2$ appartiene a $\ell^2$. Quindi $y = x^{(n)} - (x^{(n)} - y)$ appartiene a $\ell^2$. Infine $d_2(x^{(n)}, y) \le \varepsilon$ per ogni $n \ge N$, quindi $x^{(n)} \to y$.
:::

::: lean prop:cmpl-l2-complete
:::

La stessa dimostrazione con somme di valori assoluti mostra che $\ell^1$ è completo (@exr:cmpl-l1-complete).

## Uno spazio di funzioni non completo

Lo spazio $C[0, 1]$ ha una seconda metrica del Capitolo 1, la distanza $L^1$, cioè $d_1(f, g) = \int_0^1 |f - g|$, della @prop:ms-l1-distance. Con essa lo spazio non è completo. Il motivo è che un salto può essere approssimato in area da funzioni continue.

::: proposition prop:cmpl-l1-incomplete (La distanza $L^1$ non è completa)
Lo spazio $C[0, 1]$ con la distanza $L^1$, cioè $d_1$, non è completo.
:::

::: proof
Per $n \ge 2$ sia $f_n$ la rampa che vale $0$ su $[0, \tfrac12]$, cresce linearmente da $0$ a $1$ su $[\tfrac12, \tfrac12 + \tfrac1n]$ e vale $1$ su $[\tfrac12 + \tfrac1n, 1]$, come nella @fig:cmpl-tent-l1. Per $m > n$ i grafici di $f_n$ e $f_m$ differiscono solo sopra $[\tfrac12, \tfrac12 + \tfrac1n]$, e la regione fra essi è un triangolo di altezza $1$ e base $\tfrac1n - \tfrac1m$. Quindi
$$ d_1(f_n, f_m) = \tfrac12 \big( \tfrac1n - \tfrac1m \big) < \tfrac{1}{2n} , $$
e $(f_n)$ è una successione di Cauchy.

Supponiamo che $f_n \to f$ per una funzione continua $f$. Usiamo due volte questo fatto: se $g \ge 0$ è continua su un intervallo $[c, e]$ e $\int_c^e g = 0$, allora $g = 0$ su quell'intervallo. Infatti, se $g(t) > 0$ in un punto, allora $g > g(t)/2$ su un piccolo intervallo attorno a $t$, e l'integrale è positivo. Ogni $f_n$ vale $0$ su $[0, \tfrac12]$, quindi $\int_0^{1/2} |f| \le d_1(f_n, f) \to 0$, e $f = 0$ su $[0, \tfrac12]$. Per ogni $\delta > 0$ e ogni $n > 1/\delta$, la funzione $f_n$ vale $1$ su $[\tfrac12 + \delta, 1]$. Quindi $\int_{1/2 + \delta}^1 |1 - f| \le d_1(f_n, f) \to 0$, e $f = 1$ su $[\tfrac12 + \delta, 1]$. Ciò vale per ogni $\delta > 0$, quindi $f = 1$ su $(\tfrac12, 1]$. Allora $f(\tfrac12) = 0$ mentre $f(x) = 1$ per $x > \tfrac12$, e $f$ non è continua in $\tfrac12$. Questa contraddizione mostra che $(f_n)$ non ha limite in $C[0, 1]$.
:::

::: figure fig:cmpl-tent-l1 {fig=n3-cmpl-tent-l1 width=0.5}
Le rampe $f_2$, $f_4$ e $f_{16}$ della @prop:cmpl-l1-incomplete. Valgono $0$ fino a $x = \tfrac12$ e poi crescono fino a $1$, sempre più rapidamente. L'area fra due di esse è un triangolo sottile, quindi formano una successione di Cauchy rispetto alla distanza $L^1$. In area si avvicinano al gradino tratteggiato, che non è continuo.
:::

Le stesse rampe non formano una successione di Cauchy rispetto alla distanza uniforme, poiché $d_\infty(f_n, f_{2n}) = \tfrac12$ per ogni $n$. Quindi le due metriche su $C[0, 1]$ hanno successioni di Cauchy diverse, come la metrica dell'arcotangente e la metrica usuale su $\mathbb{R}$. La funzione a gradino sta fuori da $C[0, 1]$, e molti altri limiti di successioni di Cauchy rispetto a $d_1$ stanno fuori anch'essi. Il Capitolo 13 costruisce uno spazio di funzioni integrabili in cui queste successioni hanno limiti, una prima forma dello spazio $L^1$.

::: check chk:cmpl-function-spaces
1. Sia $x^{(n)} = (1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$. $(x^{(n)})$ è una successione di Cauchy in $\ell^2$? Trova il suo limite.
2. Sia $f_n(x) = x^n$ su $[0, 1]$. Calcola $d_1(f_n, 0)$ e $d_\infty(f_n, 0)$. $(f_n)$ è una successione di Cauchy rispetto a $d_1$? Rispetto a $d_\infty$?
3. Sia $X$ un insieme con un solo punto. Che cos'è lo spazio $B(X)$?
:::
