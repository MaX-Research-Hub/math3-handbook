---
title: Spazi di Banach
source: content/N3-real-analysis/07-normed-spaces/03-nsp-banach.md
source_hash: "3dc7a559"
translator: agent
reviewed_by: ""
---

I risultati di completezza del Capitolo 3 riguardavano gli spazi metrici. La maggior parte di quegli spazi ha una norma, e uno spazio normato completo ha un nome suo.

::: definition def:nsp-banach-space (Spazio di Banach)
Uno **spazio di Banach** è uno spazio normato completo rispetto alla metrica $d(x, y) = \lVert x - y \rVert$.
:::

::: lean def:nsp-banach-space
:::

Ogni sottospazio chiuso di uno spazio di Banach è uno spazio di Banach, per il @thm:cmpl-closed-subspace. Due norme equivalenti su uno stesso spazio danno le stesse successioni di Cauchy, quindi lo spazio è di Banach per entrambe o per nessuna. Il teorema seguente raccoglie gli spazi di Banach dei capitoli precedenti e ne aggiunge uno nuovo: lo spazio delle funzioni continue limitate su uno spazio metrico.

::: theorem thm:nsp-ck-banach (Spazi di funzioni e di successioni sono completi)
Questi spazi normati sono spazi di Banach:

1. lo spazio $B(X)$ delle funzioni limitate su un insieme $X$, con la norma del sup;
2. lo spazio $C_b(X)$ delle funzioni continue limitate su uno spazio metrico $X$, con la norma del sup;
3. lo spazio $C(K)$ delle funzioni continue su uno spazio metrico compatto $K$, con la norma del massimo;
4. gli spazi $\ell^\infty$, $\ell^2$ e $\ell^1$.
:::

::: proof
Il punto 1 è il @thm:cmpl-bounded-functions. Per il punto 2, le somme e i multipli di funzioni continue limitate sono limitati e continui, quindi $C_b(X)$ è un sottospazio di $B(X)$. Sia $f_n \in C_b(X)$ convergente a $f$ in $B(X)$: ciò significa che $f_n \to f$ uniformemente su $X$, quindi $f$ è continua per il @thm:nsp-uniform-limit. Dunque $C_b(X)$ è chiuso in $B(X)$ ed è completo per il @thm:cmpl-closed-subspace. Il punto 3 è il punto 2 con $X = K$, poiché ogni funzione continua su $K$ è limitata. Lo spazio $\ell^\infty$ è $B(X)$ con $X = \{ 1, 2, 3, \dots \}$, e $\ell^2$ è completo per la @prop:cmpl-l2-complete.

Per $\ell^1$, sia $(x^{(n)})$ una successione di Cauchy e sia $\varepsilon > 0$. Prendiamo $N$ tale che $\lVert x^{(n)} - x^{(m)} \rVert_1 < \varepsilon$ per $m, n \ge N$. Per ogni $k$ i termini soddisfano $|x^{(n)}_k - x^{(m)}_k| \le \lVert x^{(n)} - x^{(m)} \rVert_1$, quindi formano una successione di Cauchy di reali con un limite $x_k$. Fissiamo $n \ge N$ e un intero $K$. Per $m \ge N$,
$$ \sum_{k = 1}^{K} \big| x^{(n)}_k - x^{(m)}_k \big| < \varepsilon . $$
Per $m \to \infty$ in questa somma finita, e poi $K \to \infty$, si ottiene $\sum_k |x^{(n)}_k - x_k| \le \varepsilon$. Dunque $x^{(n)} - x$ appartiene a $\ell^1$, e vi appartiene anche $x = x^{(n)} - (x^{(n)} - x)$. Inoltre $\lVert x^{(n)} - x \rVert_1 \le \varepsilon$ per ogni $n \ge N$, e $x^{(n)} \to x$ in $\ell^1$.
:::

::: lean thm:nsp-ck-banach
:::

La stessa dimostrazione mostra che $\ell^p$ è uno spazio di Banach per $1 \le p < \infty$, con la norma dell'@exr:ms-lp-spaces. L'@exr:nsp-c0-closed mostra che $c_0$ è un sottospazio chiuso di $\ell^\infty$, quindi è anch'esso uno spazio di Banach.

Alcuni spazi normati non sono completi. Lo spazio $C[0, 1]$ con $\lVert \cdot \rVert_1$ non è completo, per la @prop:cmpl-l1-incomplete. Lo spazio $c_{00}$ non è chiuso in $\ell^\infty$, per il @chk:nsp-normed, quindi non è completo. I polinomi su $[0, 1]$ con la norma del sup formano un sottospazio di $C[0, 1]$, e i polinomi di Taylor $\sum_{k \le n} x^k/k!$ vi convergono uniformemente a $e^x$. La funzione $e^x$ non è un polinomio, poiché nessuna delle sue derivate è $0$. Quindi il sottospazio dei polinomi non è chiuso e non è completo. Il teorema di approssimazione di Weierstrass di N1 (@thm:weierstrass-approximation) dice di più: la chiusura di questo sottospazio è tutto $C[0, 1]$.

## Serie in uno spazio normato

In uno spazio normato possiamo sommare un numero finito di vettori e possiamo prendere limiti. Quindi le serie hanno senso. Sia $(x_k)$ una successione in uno spazio normato $V$, con le somme parziali $s_n = x_1 + \dots + x_n$. La serie $\sum x_k$ [converge]{.idx} quando $(s_n)$ converge in $V$, e la sua somma è il limite. Essa [converge assolutamente]{.idx} quando la serie di reali $\sum \lVert x_k \rVert$ converge. In $\mathbb{R}$ una serie assolutamente convergente converge. Per uno spazio normato questa proprietà equivale alla completezza.

::: theorem thm:nsp-absolute-series (Serie assolutamente convergenti)
Uno spazio normato $V$ è uno spazio di Banach esattamente quando ogni serie assolutamente convergente in $V$ converge in $V$. La somma di una serie assolutamente convergente in uno spazio di Banach soddisfa
$$ \Big\lVert \sum_{k = 1}^\infty x_k \Big\rVert \le \sum_{k = 1}^\infty \lVert x_k \rVert . $$
:::

::: proof
Sia $V$ completo e sia $\sum \lVert x_k \rVert$ convergente. Per $m > n$ la disuguaglianza triangolare dà
$$ \lVert s_m - s_n \rVert = \Big\lVert \sum_{k = n+1}^{m} x_k \Big\rVert \le \sum_{k = n+1}^{m} \lVert x_k \rVert \le \sum_{k = n+1}^{\infty} \lVert x_k \rVert . $$
Il secondo membro è una coda di una serie di reali convergente, quindi tende a $0$ al crescere di $n$. Dunque $(s_n)$ è una successione di Cauchy e converge poiché $V$ è completo. La disuguaglianza $\lVert s_n \rVert \le \sum_{k \le n} \lVert x_k \rVert$ vale per ogni $n$, e la norma è continua, quindi la limitazione per la somma segue per $n \to \infty$. Il viceversa è l'@exr:nsp-absolute-series.
:::

::: lean thm:nsp-absolute-series
:::

Il criterio di Weierstrass di N1 (@thm:weierstrass-m-test) è questo teorema nello spazio di Banach $B(X)$: ora $X$ può essere un insieme qualsiasi, e le funzioni possono essere applicazioni a valori in $\mathbb{R}^m$ o in un altro spazio di Banach.

::: proposition prop:nsp-m-test (Criterio di Weierstrass)
Sia $X$ un insieme, siano $u_k \in B(X)$ e siano $M_k$ numeri tali che $\lVert u_k \rVert_\infty \le M_k$ e $\sum M_k$ convergente. Allora $\sum u_k$ converge uniformemente su $X$ a una funzione limitata $f$, e
$$ \Big\lVert f - \sum_{k = 1}^{n} u_k \Big\rVert_\infty \le \sum_{k = n+1}^{\infty} M_k \quad \text{per ogni } n . $$
Se $X$ è uno spazio metrico e ogni $u_k$ è continua, allora $f$ è continua.
:::

::: proof
La serie $\sum u_k$ converge assolutamente in $B(X)$, poiché $\sum \lVert u_k \rVert_\infty \le \sum M_k$. Lo spazio $B(X)$ è completo, quindi la serie converge in $B(X)$ per il @thm:nsp-absolute-series, e la convergenza in $B(X)$ è convergenza uniforme. La differenza $f - s_n$ è la somma della serie $\sum_{k > n} u_k$, e la stima del @thm:nsp-absolute-series dà la stima della coda. Se ogni $u_k$ è continua, le somme parziali appartengono al sottospazio chiuso $C_b(X)$, e vi appartiene anche il loro limite $f$.
:::

::: lean prop:nsp-m-test
:::

::: example ex:nsp-cosine-series (Una serie di coseni)
Sia $u_k(x) = \cos(kx)/k^2$ su $[0, 2\pi]$. Allora $\lVert u_k \rVert_\infty = 1/k^2 = M_k$, e $\sum 1/k^2$ converge. Quindi la serie converge uniformemente e la sua somma $f$ è continua. La somma parziale $s_n$ sta nella banda di semilarghezza $t_n = \sum_{k > n} 1/k^2$ attorno a $f$. La teoria delle serie di Fourier di N8 dà la somma in forma chiusa:
$$ f(x) = \sum_{k = 1}^{\infty} \frac{\cos kx}{k^2} = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4} \qquad (0 \le x \le 2\pi) . $$
In $x = 0$ tutti i termini valgono $M_k$, quindi la distanza da $s_n$ a $f$ è uguale a $t_n$, e la stima del criterio di Weierstrass è esattamente la distanza. La @fig:nsp-m-test mostra la banda per $n = 2$, con $t_2 = \pi^2/6 - \tfrac54 \approx 0.395$.
:::

::: figure fig:nsp-m-test {fig=n3-nsp-m-test width=0.85}
La parabola $f$, somma di $\sum \cos(kx)/k^2$ su $[0, 2\pi]$, dentro la banda di semilarghezza $t_2 \approx 0.395$. La somma parziale $s_2$ resta nella banda e ne tocca il bordo inferiore in $0$ e $2\pi$. La somma parziale tratteggiata $s_8$, con $t_8 \approx 0.118$, è più vicina a $f$.
:::

Il criterio di Weierstrass richiede che la serie delle norme converga. Alcune serie di funzioni convergono uniformemente senza questa proprietà, come $\sum (-1)^k x^k/k$ su $[0, 1]$, i cui termini hanno norme $1/k$. Lì il criterio delle serie alterne (@thm:alternating-series-test) dà la stima della coda $x^{n+1}/(n+1) \le 1/(n+1)$ in ogni punto.

::: check chk:nsp-banach
1. L'insieme $\{ f \in C[0, 1] : f(0) = 0 \}$, con la norma del sup, è uno spazio di Banach? L'insieme $\{ f \in C[0, 1] : f(0) > 0 \}$ è un sottospazio?
2. Usa il criterio di Weierstrass per dimostrare che $\sum_{k \ge 1} x^k/k^2$ converge uniformemente su $[-1, 1]$. Stima la distanza da $f$ alla somma parziale $s_{10}$.
3. Sia $x_k \in \ell^1$ la successione con termine $2^{-k}$ nella posizione $k$ e $0$ altrove. La serie $\sum x_k$ converge in $\ell^1$? Qual è la sua somma?
:::
