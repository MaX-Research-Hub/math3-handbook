---
title: Serie di funzioni e il criterio M
source: content/N1-calculus/14-function-series/05-fs-m-test.md
source_hash: "aa05995e"
translator: agent
reviewed_by: ""
---

La serie $\sum_{k \ge 1} x^k/k^2$ converge in ogni $x \in [-1, 1]$ per il @thm:comparison-test, poiché $|x^k/k^2| \le 1/k^2$ e $\sum 1/k^2$ converge (@prop:p-series). La sua somma è una funzione su $[-1, 1]$. È continua? Ogni somma parziale è un polinomio, quindi la questione è se le somme parziali convergano uniformemente.

::: definition def:fs-series-of-functions (Serie di funzioni)
Siano $u_k : D \to \mathbb{R}$ per $k \ge 1$. La **serie di funzioni** $\sum_{k \ge 1} u_k$ è la successione delle sue somme parziali $s_n = u_1 + \cdots + u_n$. Essa converge puntualmente, o uniformemente, su $D$ quando lo fa $(s_n)$, e la sua somma è il limite $f = \lim s_n$, scritto $f(x) = \sum_{k=1}^\infty u_k(x)$.
:::

Questo riprende la @def:series-converges in ogni punto, e aggiunge la convergenza uniforme. Il criterio di Cauchy della @prop:uniform-cauchy diventa un criterio in cui basta una serie di numeri.

::: theorem thm:weierstrass-m-test (Criterio M di Weierstrass)
Siano $u_k : D \to \mathbb{R}$, e siano $M_k$ numeri tali che
$$ |u_k(x)| \le M_k \quad\text{per ogni } x \in D \text{ e ogni } k , \qquad \sum_{k=1}^\infty M_k \text{ convergente} . $$
Allora $\sum u_k$ converge uniformemente su $D$, converge assolutamente in ogni $x \in D$, e la sua somma $f$ soddisfa
$$ |f(x) - s_n(x)| \le \sum_{k = n+1}^\infty M_k \quad\text{per ogni } x \in D . $$ {#eq:fs-m-tail}
:::

::: proof
Per $m > n$ e $x \in D$,
$$ |s_m(x) - s_n(x)| = \left| \sum_{k=n+1}^m u_k(x) \right| \le \sum_{k=n+1}^m M_k . $$
Sia $\varepsilon > 0$. Per la @prop:ser-cauchy esiste un $N$ tale che $\sum_{k=n+1}^m M_k < \varepsilon$ per ogni $m > n \ge N$. Quindi le somme parziali soddisfano l'@eq:fs-uniform-cauchy, e convergono uniformemente per la @prop:uniform-cauchy. La convergenza assoluta in ogni $x$ segue dal @thm:comparison-test applicato a $|u_k(x)| \le M_k$. Per l'@eq:fs-m-tail, facciamo tendere $m \to \infty$ nella disuguaglianza qui sopra e usiamo la @prop:limit-preserves-le.
:::

::: lean thm:weierstrass-m-test
:::

La lettera M sta per «maggiorante». Con i teoremi delle due sezioni precedenti, il criterio M ricava le proprietà della somma da quelle dei termini.

::: corollary cor:fs-termwise (Continuità, integrali e derivate di una serie)
Siano $u_k$ continue su $[a, b]$, con $|u_k| \le M_k$ su $[a, b]$ e $\sum M_k$ convergente. Allora:

1. La somma $f = \sum u_k$ è continua su $[a, b]$, e $\int_a^b f = \sum_{k=1}^\infty \int_a^b u_k$.
2. Se inoltre ogni $u_k$ ha una derivata continua su $[a, b]$, e $|u_k'| \le M_k'$ su $[a, b]$ con $\sum M_k'$ convergente, allora $f$ è derivabile e $f'(x) = \sum_{k=1}^\infty u_k'(x)$ per $x \in [a, b]$.
:::

::: proof
Ogni somma parziale $s_n$ è continua per il @thm:continuity-algebra, e $s_n \to f$ uniformemente per il @thm:weierstrass-m-test. Il punto 1 segue dal @thm:uniform-limit-continuous e dal @thm:uniform-limit-integral, poiché $\int_a^b s_n = \sum_{k=1}^n \int_a^b u_k$ per la linearità dell'integrale. Per il punto 2, la serie $\sum u_k'$ converge uniformemente per il criterio M, quindi $s_n' = \sum_{k \le n} u_k'$ converge uniformemente, e $(s_n(a))$ converge. Il @thm:uniform-limit-derivative completa la dimostrazione.
:::

::: example ex:fs-m-test (Uso del criterio M)
1. $\sum_{k \ge 1} x^k/k^2$ su $[-1, 1]$, con $M_k = 1/k^2$. La somma $f$ è continua su $[-1, 1]$. Poiché $\dfrac{1}{k^2} < \dfrac{1}{k(k-1)} = \dfrac{1}{k - 1} - \dfrac1k$ per $k \ge 2$, la coda nell'@eq:fs-m-tail è telescopica:
$$ \lVert f - s_n \rVert_{[-1, 1]} \le \sum_{k=n+1}^\infty \frac{1}{k^2} < \sum_{k=n+1}^\infty \left( \frac{1}{k - 1} - \frac1k \right) = \frac1n . $$
La @fig:fs-m-test mostra le somme parziali e gli errori.
2. La serie geometrica $\sum_{k \ge 0} x^k$ su $[-r, r]$ con $0 < r < 1$, con $M_k = r^k$. Lì converge uniformemente. Per il punto 2 del @cor:fs-termwise con $M_k' = k r^{k-1}$, che ha somma convergente per il criterio del rapporto (@thm:ratio-test), possiamo derivare termine a termine: $\sum_{k \ge 1} k x^{k-1} = 1/(1 - x)^2$ per $|x| \le r$, e quindi per ogni $|x| < 1$.
3. La stessa serie geometrica non converge uniformemente su $(-1, 1)$. Le sue somme parziali soddisfano $s_n(x) - \dfrac{1}{1 - x} = -\dfrac{x^n}{1 - x}$. Per $n$ fisso, per $x \to 1^-$ il numeratore tende a 1 e il denominatore a 0, quindi $s_n - 1/(1 - x)$ non è limitato su $(-1, 1)$ per nessun $n$. Per la @prop:fs-uniform-norm la convergenza non è uniforme.
:::

::: figure fig:fs-m-test {fig=n1-m-test width=1}
(a) Le somme parziali $s_1$, $s_2$ e $s_4$ di $\sum_{k \ge 1} x^k/k^2$ su $[-1, 1]$ e la somma $f$ (grigio pieno). Sono molto vicine tra loro vicino a 0 e si allontanano vicino a $x = 1$. (b) Gli errori uniformi $\lVert f - s_n \rVert$ per $n = 1, \dots, 10$ (punti pieni), ciascuno sotto la stima $1/n$ del criterio M (punti vuoti). L'errore maggiore è in $x = 1$, dove tutti i termini sono positivi.
:::

Il criterio M è una condizione sufficiente, non necessaria. La serie $\sum_{k \ge 1} (-1)^{k+1} x^k/k$ converge uniformemente su $[0, 1]$: per ogni $x$ è una serie a segni alterni con termini decrescenti, quindi per il @thm:alternating-series-test la sua coda dopo $n$ termini è al massimo $x^{n+1}/(n+1) \le 1/(n+1)$. Ma il miglior $M_k$ è $\sup_{[0, 1]} x^k/k = 1/k$, e $\sum 1/k$ diverge, quindi il criterio M non si applica.

::: pitfall pit:fs-m-test-bound
La stima $M_k$ deve valere per ogni $x \in D$ con lo stesso numero. Su $(-1, 1)$ si ha $|x^k| \le |x|^k$, e $\sum |x|^k$ converge per ogni $x$; ma $|x|^k$ non è un numero $M_k$, dipende da $x$. La miglior costante è $M_k = \sup_{(-1, 1)} |x^k| = 1$, e $\sum 1$ diverge. Il punto 3 dell'@ex:fs-m-test mostra che la conclusione non vale.
:::

::: check chk:fs-m-test
1. Dimostra che $\sum_{k \ge 1} \dfrac{1}{k^2 + x^2}$ converge uniformemente su $\mathbb{R}$, e che la sua somma è continua.
2. Dai una stima dell'errore della somma parziale $s_{10}$ di $\sum_{k \ge 1} x^k/k^2$ su $[-1, 1]$.
3. Il criterio M si applica a $\sum_{k \ge 1} x^k/k$ su $[-\tfrac12, \tfrac12]$? Su $[-1, 1]$?
:::
