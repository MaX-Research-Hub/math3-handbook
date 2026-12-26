---
title: Spazi di funzioni e successioni
source: content/N7-functional-analysis/01-banach-spaces/01-bsp-examples.md
source_hash: "e476ef5d"
translator: agent
reviewed_by: ""
---

Uno [[normed-space|spazio normato]] è uno spazio vettoriale $X$ dotato di una norma $\lVert \cdot \rVert$ (@def:nsp-normed-space). La norma definisce la distanza $\lVert x - y \rVert$ e con essa i limiti, la continuità e le successioni di Cauchy. Questa sezione elenca gli spazi normati del libro.

## Funzioni su un intervallo

Il primo esempio è $C[0, 1]$, le funzioni continue su $[0, 1]$ con la norma del sup $\lVert f \rVert_\infty = \max_{0 \le x \le 1} |f(x)|$. Convergere in questa norma vuol dire convergere uniformemente. Il Capitolo 12 di G1 ha promesso che $C(K)$ con questa norma è l'esempio di base di questo libro, per ogni spazio compatto $K$.

Le stesse funzioni hanno anche le norme $\lVert f \rVert_1 = \int_0^1 |f|$ e $\lVert f \rVert_2 = \big( \int_0^1 |f|^2 \big)^{1/2}$ dell'introduzione. Misurano una differenza con la sua area, non con la sua altezza. Un picco alto e sottile ha una norma del sup grande e una norma $\lVert \cdot \rVert_1$ piccola, quindi queste norme danno limiti diversi. N6 completa le funzioni continue in $\lVert \cdot \rVert_p$ nello spazio $L^p[0, 1]$ e, per ogni misura $\mu$, dà lo spazio di Banach $L^p(\mu)$ con $1 \le p \le \infty$.

## Successioni

Per $1 \le p < \infty$, $\ell^p$ è lo spazio delle successioni reali $x = (x_1, x_2, \ldots)$ con
$$ \lVert x \rVert_p = \Big( \sum_{k = 1}^\infty |x_k|^p \Big)^{1/p} < \infty , $$
e $\ell^\infty$ è lo spazio delle successioni limitate con $\lVert x \rVert_\infty = \sup_k |x_k|$. Lo spazio $\ell^p$ è $L^p$ rispetto alla misura di conteggio su $\mathbb{N}$, e la disuguaglianza di Minkowski è la sua disuguaglianza triangolare. Tre sottospazi di $\ell^\infty$ hanno un nome proprio:

- $c$, le successioni convergenti;
- $c_0$, le successioni con $x_k \to 0$, lo **spazio delle successioni infinitesime**;
- $c_{00}$, le successioni con solo un numero finito di termini diversi da $0$.

Su tutti e tre usiamo la norma $\lVert \cdot \rVert_\infty$. Il vettore unitario $e_n$ ha $1$ nella posizione $n$ e $0$ altrove, e $c_{00}$ è lo spazio generato dagli $e_n$.

::: example ex:bsp-inclusions (Gli spazi di successioni in fila)
Per $1 \le p < r \le \infty$, la parte 2 della @prop:lsp-inclusions dà $\lVert x \rVert_r \le \lVert x \rVert_p$, quindi $\ell^p \subseteq \ell^r$. Una successione di $\ell^p$ con $p < \infty$ tende a $0$. Quindi
$$ c_{00} \subseteq \ell^1 \subseteq \ell^p \subseteq \ell^r \subseteq c_0 \subseteq c \subseteq \ell^\infty \qquad (1 < p < r < \infty) . $$
Ogni inclusione è stretta. La successione $x_k = k^{-1/2}$ appartiene a $\ell^3$, poiché $\sum k^{-3/2}$ converge, ma non appartiene a $\ell^2$, poiché $\sum k^{-1}$ diverge. Allo stesso modo $x_k = k^{-1/p}$ appartiene a $\ell^r$ ma non a $\ell^p$. La successione $(1, 1, \ldots)$ appartiene a $c$ ma non a $c_0$, e $((-1)^k)$ appartiene a $\ell^\infty$ ma non a $c$.
:::

La @fig:bsp-unit-balls mostra le palle unitarie $\{\lVert x \rVert_p \le 1\}$ nel piano $\mathbb{R}^2$. Crescono con $p$, come dice la disuguaglianza $\lVert x \rVert_r \le \lVert x \rVert_p$. Tutte sono convesse, poiché una norma soddisfa la disuguaglianza triangolare. Le loro forme differiscono: le palle per $p = 1$ e $p = \infty$ hanno vertici e facce piatte, mentre quelle per $1 < p < \infty$ non hanno né gli uni né le altre. La @sec:bsp-convexity mostra che le facce piatte decidono le questioni sui punti più vicini.

::: figure fig:bsp-unit-balls {fig=n7-bsp-unit-balls width=0.55}
Le sfere unitarie $|x_1|^p + |x_2|^p = 1$ nel piano per $p = 1, 1.5, 2, 4$ e il quadrato $\max(|x_1|, |x_2|) = 1$ per $p = \infty$. I punti segnati sono i punti $(t, t)$ con $t = 2^{-1/p}$, che si allontanano al crescere di $p$.
:::

Per un $p$ grande, le potenze $|x_k|^p$ nella definizione di $\lVert x \rVert_p$ superano il massimo numero rappresentabile su un calcolatore (overflow), benché la norma stessa sia piccola. Il rimedio è dividere prima per il termine di modulo massimo.

::: algorithm alg:bsp-pnorm (La norma in $\ell^p$ di una successione finita)
1. dati $x_1, \dots, x_n$ e $1 \le p \le \infty$
2. sia $m = \max_k |x_k|$
3. se $m = 0$ oppure $p = \infty$, restituisci $m$
4. sia $s = \sum_k (|x_k|/m)^p$
5. restituisci $m \, s^{1/p}$
:::

Ogni $|x_k|/m$ appartiene a $[0, 1]$ e uno di essi vale $1$, quindi $1 \le s \le n$ e nessun passaggio genera overflow.

```go file=examples/N7/normspace/normspace.go region=pnorm
m := 0.0
for _, v := range x {
    m = math.Max(m, math.Abs(v))
}
if m == 0 || math.IsInf(p, 1) {
    return m
}
s := 0.0
for _, v := range x {
    s += math.Pow(math.Abs(v)/m, p)
}
return m * math.Pow(s, 1/p)
```

I test verificano che $\lVert (3, 4) \rVert_1 = 7$ e $\lVert (3, 4) \rVert_2 = 5$, e che $p = 1000$ dà un numero vicino a $4$ senza overflow.

## Quattro operatori e il programma

Quattro operatori accompagnano tutto il libro: l'operatore di Volterra $V$, lo shift a destra $S$, l'operatore di moltiplicazione $M$ e l'operatore $K$ della corda. Agiscono su $L^2[0, 1]$ e su $\ell^2$, due spazi di questa sezione. Il Capitolo 3 calcola le loro norme.

Ecco il piano del capitolo. La @sec:bsp-complete dimostra che gli spazi qui sopra sono completi. La @sec:bsp-finite-dim ricorda che cosa garantisce la dimensione finita. La @sec:bsp-quotient costruisce quozienti e complementi, la @sec:bsp-convexity studia la forma della palla unitaria, la @sec:bsp-bases studia le basi e la @sec:bsp-isomorphism confronta gli spazi con gli isomorfismi.

::: check chk:bsp-examples
1. Calcola $\lVert x \rVert_1$, $\lVert x \rVert_2$ e $\lVert x \rVert_\infty$ per $x = (2^{-k})_{k \ge 1}$.
2. Dai una successione che appartiene a $\ell^2$ ma non a $\ell^1$.
3. Calcola $\lVert f \rVert_\infty$ e $\lVert f \rVert_1$ per $f(x) = \max(0, 1 - nx)$ su $[0, 1]$. Che cosa succede per $n \to \infty$?
:::
