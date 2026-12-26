---
title: Completezza
source: content/N7-functional-analysis/01-banach-spaces/02-bsp-complete.md
source_hash: "ec676683"
translator: agent
reviewed_by: ""
---

Uno [[banach-space|spazio di Banach]] è uno spazio normato in cui ogni successione di Cauchy converge (@def:nsp-banach-space). N3 ha dimostrato che $C(K)$, $\ell^1$, $\ell^2$ e $\ell^\infty$ sono spazi di Banach (@thm:nsp-ck-banach). Ha dato anche un criterio spesso più comodo delle successioni di Cauchy: uno spazio normato è completo esattamente quando ogni serie assolutamente convergente converge, e allora $\lVert \sum x_k \rVert \le \sum \lVert x_k \rVert$ (@thm:nsp-absolute-series).

::: example ex:bsp-geometric-series (Una serie in $C[0, 1]$)
Sia $u_k(x) = (x/2)^k$ per $k \ge 0$. Allora $\lVert u_k \rVert_\infty = 2^{-k}$ e $\sum 2^{-k} = 2$, quindi la serie converge assolutamente in $C[0, 1]$. La sua somma è $f(x) = 2/(2 - x)$. La stima sulla coda del @thm:nsp-absolute-series dà $\lVert f - s_n \rVert_\infty \le \sum_{k > n} 2^{-k} = 2^{-n}$ per la somma parziale $s_n = \sum_{k \le n} u_k$. In $x = 1$ si ha $f(1) - s_n(1) = 2^{-n}$, quindi la stima è esatta. La @fig:bsp-absolute-series mostra $s_0$ fino a $s_3$.
:::

::: figure fig:bsp-absolute-series {fig=n7-bsp-absolute-series width=0.7}
Le somme parziali $s_n(x) = \sum_{k = 0}^n (x/2)^k$ per $n = 0, 1, 2, 3$ e il loro limite $f(x) = 2/(2 - x)$ su $[0, 1]$. La differenza $f - s_n$ è massima in $x = 1$, dove vale $2^{-n}$.
:::

## Gli spazi $\ell^p$

::: theorem thm:bsp-ellp-complete (Gli spazi $\ell^p$ sono completi)
Per $1 \le p \le \infty$, $\ell^p$ è uno spazio di Banach. I sottospazi $c_0$ e $c$ sono chiusi in $\ell^\infty$, quindi sono anch'essi spazi di Banach.
:::

::: proof
Sia $1 \le p < \infty$; N3 ha dimostrato il caso $p = \infty$. Sia $x^{(n)} \in \ell^p$ con $\sum_n \lVert x^{(n)} \rVert_p < \infty$. Usiamo il @thm:nsp-absolute-series.

1. Per ogni posizione $k$, $|x^{(n)}_k| \le \lVert x^{(n)} \rVert_p$. Quindi la serie $\sum_n x^{(n)}_k$ converge in $\mathbb{R}$. Sia $y_k$ la sua somma e sia $s^N = \sum_{n \le N} x^{(n)}$.
2. Fissa $K$ e $N < L$. La disuguaglianza di Minkowski in $\mathbb{R}^K$ dà
$$ \Big( \sum_{k \le K} \Big| \sum_{N < n \le L} x^{(n)}_k \Big|^p \Big)^{1/p} \le \sum_{N < n \le L} \lVert x^{(n)} \rVert_p \le t_N , \qquad t_N = \sum_{n > N} \lVert x^{(n)} \rVert_p . $$
3. Fai tendere $L \to \infty$ e poi $K \to \infty$. Si ottiene $\lVert y - s^N \rVert_p \le t_N$. Per $N = 0$ questo mostra che $y \in \ell^p$. Poiché $t_N \to 0$, la serie converge a $y$ in $\ell^p$.

N3 ha dimostrato che $c_0$ è chiuso in $\ell^\infty$ (@exr:nsp-c0-closed). Per $c$, sia $x^{(n)} \in c$ una successione che converge a $x$ in $\ell^\infty$. La stima $|x_j - x_k| \le 2 \lVert x - x^{(n)} \rVert_\infty + |x^{(n)}_j - x^{(n)}_k|$ mostra che $x$ è una successione di Cauchy di numeri. Un sottospazio chiuso di uno spazio di Banach è completo (@thm:cmpl-closed-subspace).
:::

::: lean thm:bsp-ellp-complete
:::

Lo spazio $\ell^p$ è $L^p$ rispetto alla misura di conteggio su $\mathbb{N}$, quindi il @thm:bsp-ellp-complete è anche un caso del teorema di Riesz-Fischer (@thm:lsp-riesz-fischer). Questo teorema fa di ogni $L^p(\mu)$ con $1 \le p \le \infty$ uno spazio di Banach, come ha promesso N3 nel Capitolo 13. Lo spazio $c_{00}$ non è chiuso in $\ell^\infty$: la sua chiusura è $c_0$ (@exr:nsp-c0-closed).

## Il completamento

Uno spazio normato non completo è denso in uno spazio di Banach, come $\mathbb{Q}$ in $\mathbb{R}$.

::: theorem thm:bsp-completion (Il completamento di uno spazio normato)
Sia $X$ uno spazio normato. Esistono uno spazio di Banach $\widehat{X}$ e un'applicazione lineare $\iota \colon X \to \widehat{X}$ con $\lVert \iota x \rVert = \lVert x \rVert$ per ogni $x$ e $\iota(X)$ denso in $\widehat{X}$. Se $(Y, j)$ è una seconda coppia con questa proprietà, esiste un'unica biiezione lineare $\varphi \colon \widehat{X} \to Y$ con $\lVert \varphi z \rVert = \lVert z \rVert$ e $\varphi \circ \iota = j$.
:::

::: lean thm:bsp-completion
:::

La dimostrazione parte dal completamento metrico del @thm:cmpl-completion-exists, i cui punti sono le classi di successioni di Cauchy di $X$. Le somme e i multipli si definiscono termine a termine, come $(x_n) + (y_n) = (x_n + y_n)$, e la norma della classe di $(x_n)$ è $\lim \lVert x_n \rVert$. Il lavoro consiste nel mostrare che queste operazioni non dipendono dal rappresentante scelto in una classe, e che l'applicazione di unicità del @thm:cmpl-completion-exists è lineare. L'@exr:bsp-completion-proof chiede i dettagli.

Se $X$ è un sottospazio denso di uno spazio di Banach $Y$, allora $Y$ con l'inclusione è un completamento di $X$. Per esempio, i polinomi $P$ con la norma del sup su $[0, 1]$ non sono completi (@exr:nsp-polynomials-incomplete). Per il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation), $P$ è denso nello spazio di Banach $C[0, 1]$, quindi il completamento di $P$ è $C[0, 1]$. Allo stesso modo, il completamento di $C[0, 1]$ con la norma $\lVert \cdot \rVert_1$ è $L^1[0, 1]$ (@prop:cmpl-l1-incomplete). Infatti, prolunga $f \in L^1[0, 1]$ a $\mathbb{R}$ con il valore $0$, prendi una funzione continua $g$ a supporto compatto vicina a $f$ in $L^1(\mathbb{R})$ (@thm:lsp-dense) e restringi $g$ a $[0, 1]$.

::: example ex:bsp-c00-completion (Il completamento di $c_{00}$ in $\ell^1$)
Diamo allo spazio $c_{00}$ delle successioni a supporto finito la norma $\lVert \cdot \rVert_1$. Sia $x^{(n)} = (1, \frac14, \frac19, \ldots, \frac1{n^2}, 0, 0, \ldots)$. Per $m > n$,
$$ \lVert x^{(m)} - x^{(n)} \rVert_1 = \sum_{k = n + 1}^{m} \frac1{k^2} < \sum_{k = n + 1}^{\infty} \frac1{k (k - 1)} = \frac1n , $$
quindi $(x^{(n)})$ è una successione di Cauchy. In $\ell^1$ converge a $x = (1/k^2)_k$, con $\lVert x - x^{(n)} \rVert_1 < 1/n$. Ogni termine di $x$ è non nullo, quindi $x \notin c_{00}$, e la successione non ha limite in $c_{00}$. Ogni $y \in \ell^1$ è il limite delle proprie troncature, poiché $\sum_{k > n} |y_k| \to 0$. Quindi $c_{00}$ è denso nello spazio di Banach $\ell^1$, e il suo completamento è $\ell^1$.
:::

::: check chk:bsp-complete
1. Sia $u_k(x) = x^k / k!$ su $[0, 1]$. Dimostra che $\sum u_k$ converge assolutamente in $C[0, 1]$ e trova una maggiorazione per $\lVert e^x - s_n \rVert_\infty$.
2. $c_{00}$ con la norma $\lVert \cdot \rVert_2$ è completo? Qual è il suo completamento?
3. Nella dimostrazione del @thm:bsp-ellp-complete, perché si fa tendere $L \to \infty$ prima di $K \to \infty$?
:::
