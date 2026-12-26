---
title: La norma operatore
source: content/N7-functional-analysis/03-bounded-operators/02-bop-norm.md
source_hash: "ef37c423"
translator: agent
reviewed_by: ""
---

La norma di $T \in B(X, Y)$ è $\lVert T \rVert = \sup \{ \lVert T x \rVert : \lVert x \rVert \le 1 \}$ (@def:nsp-operator-norm). È il più piccolo $C$ tale che $\lVert T x \rVert \le C \lVert x \rVert$ per ogni $x$, e vale $\lVert T_1 T_2 \rVert \le \lVert T_1 \rVert \, \lVert T_2 \rVert$ (@thm:nsp-bounded-continuous). Per determinare una norma servono due stime. Una disuguaglianza dà $\lVert T x \rVert \le C \lVert x \rVert$ per ogni $x$, e un vettore di prova, o una successione di vettori, mostra che nessun $C$ più piccolo va bene.

## Matrici

Per una matrice $A$ da $\mathbb{R}^n$ a $\mathbb{R}^m$ con le norme euclidee, la norma è il più grande valore singolare $\sigma_1$, per A1 (@thm:norm-sigma). Quindi $\lVert A \rVert^2$ è il più grande autovalore di $A^{\mathsf{T}} A$. Geometricamente, $A$ trasforma la sfera unitaria in un ellissoide, e $\lVert A \rVert$ è il suo semiasse maggiore.

::: example ex:bop-matrix-norm (La norma di un taglio)
Sia $A$ la matrice con righe $(1, 1)$ e $(0, 1)$. Allora $A^{\mathsf{T}} A$ ha righe $(1, 1)$ e $(1, 2)$, con autovalori $(3 \pm \sqrt5)/2$. Le loro radici quadrate sono $(1 + \sqrt5)/2 \approx 1.618$ e $(\sqrt5 - 1)/2 \approx 0.618$. Quindi $\lVert A \rVert = (1 + \sqrt5)/2$, mentre gli elementi di $A$ e i suoi autovalori sono al più $1$. La @fig:bop-matrix-norm mostra la circonferenza unitaria e la sua immagine.
:::

::: figure fig:bop-matrix-norm {fig=n7-bop-matrix-norm width=0.6}
La circonferenza unitaria e la sua immagine secondo il taglio con righe $(1, 1)$ e $(0, 1)$. L'immagine è un'ellisse con semiassi $(1 + \sqrt5)/2 \approx 1.618$ e $(\sqrt5 - 1)/2 \approx 0.618$. Il semiasse maggiore, disegnato come una freccia, è la norma del taglio.
:::

## Completezza di $B(X, Y)$

N3 ha dimostrato che $B(X, Y)$ è uno spazio di Banach quando $Y$ lo è. Vale anche il viceversa, purché su $X$ ci sia una funzione lineare limitata non nulla.

::: theorem thm:bop-complete (Quando $B(X, Y)$ è completo)
Siano $X$ e $Y$ spazi normati.

1. Se $Y$ è uno spazio di Banach, allora $B(X, Y)$ è uno spazio di Banach.
2. Supponi che esista una funzione lineare limitata $\varphi$ su $X$, reale o complessa come gli scalari di $X$, con $\varphi \ne 0$. Se $B(X, Y)$ è uno spazio di Banach, allora $Y$ è uno spazio di Banach.
:::

::: proof
La parte 1 è la parte 3 del @thm:nsp-bounded-continuous. Per la parte 2, scegli $x_0 \in X$ con $\varphi(x_0) = 1$. Per $y \in Y$ poni $T_y x = \varphi(x) \, y$. Allora $T_y \in B(X, Y)$ e $\lVert T_y \rVert = \lVert \varphi \rVert \, \lVert y \rVert$. Sia $(y_n)$ una successione di Cauchy in $Y$. Allora $\lVert T_{y_n} - T_{y_m} \rVert = \lVert \varphi \rVert \, \lVert y_n - y_m \rVert$, quindi $(T_{y_n})$ è una successione di Cauchy in $B(X, Y)$. Converge a un operatore $T$. Allora $y_n = T_{y_n} x_0 \to T x_0$, poiché $\lVert T_{y_n} x_0 - T x_0 \rVert \le \lVert T_{y_n} - T \rVert \, \lVert x_0 \rVert$.
:::

::: lean thm:bop-complete
:::

In tutti gli spazi di questo libro possiamo scrivere una funzione $\varphi \ne 0$, come $x \mapsto x_1$ su $\ell^p$ oppure $f \mapsto \int_0^1 f$ su $L^2[0, 1]$. Il Capitolo 4 dimostra che ogni spazio normato $X \ne \{0\}$ ne ha una, per il teorema di Hahn-Banach. Quindi $B(X, Y)$ è completo esattamente quando $Y$ è completo.

## Shift e moltiplicazioni

Lo shift a destra conserva ogni norma, quindi $\lVert S \rVert = 1$ su ogni $\ell^p$. Lo shift a sinistra soddisfa $\lVert S^* x \rVert_p \le \lVert x \rVert_p$ e $S^* e_2 = e_1$, dove $e_k$ è la successione con $1$ nella posizione $k$ e $0$ altrove. Quindi anche $\lVert S^* \rVert = 1$. La norma di un operatore di moltiplicazione è quella della sua funzione.

::: proposition prop:bop-mult-norm (La norma di un operatore di moltiplicazione)
Per $g \in L^\infty[0, 1]$ vale $\lVert M_g \rVert = \lVert g \rVert_\infty$.
:::

::: proof
La Sezione 3.1 ha dato $\lVert M_g \rVert \le \lVert g \rVert_\infty$. Sia $0 < c < \lVert g \rVert_\infty$. Per la @def:lsp-ess-sup l'insieme $A = \{ x : |g(x)| > c \}$ ha misura $m(A) > 0$. Poni $f = \mathbb{1}_A$. Allora $\lVert M_g f \rVert^2 = \int_A g^2 \ge c^2 m(A) = c^2 \lVert f \rVert^2$. Quindi $\lVert M_g \rVert \ge c$ per ogni $c$ di questo tipo.
:::

::: lean prop:bop-mult-norm
:::

Per $M$ la norma è $1$, ma nessun $f \ne 0$ soddisfa $\lVert M f \rVert = \lVert f \rVert$. Infatti $x^2 f(x)^2 < f(x)^2$ dove $0 < x < 1$ e $f(x) \ne 0$, quindi $\lVert M f \rVert < \lVert f \rVert$. Le funzioni $f_n = \sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ hanno $\lVert f_n \rVert = 1$ e $\lVert M f_n \rVert \ge 1 - 1/n$. Concentrano la loro massa vicino a $x = 1$, dove $x$ è massimo.

## L'operatore di Volterra

La Sezione 3.1 ha dato $|V f(x)| \le \sqrt{x} \, \lVert f \rVert$. Elevando al quadrato e integrando si ottiene $\lVert V f \rVert^2 \le \frac12 \lVert f \rVert^2$, quindi $\lVert V \rVert \le 1/\sqrt2 \approx 0.707$. Per una stima dal basso, prova $f(x) = \cos(\pi x/2)$. Allora $V f(x) = (2/\pi) \sin(\pi x/2)$. Poiché $\int_0^1 \cos^2(\pi x/2) \, dx = \int_0^1 \sin^2(\pi x/2) \, dx = \frac12$, si ha $\lVert V f \rVert = (2/\pi) \lVert f \rVert$. Quindi $0.637 \approx 2/\pi \le \lVert V \rVert \le 0.707$. Il criterio di Schur, qui sotto, chiude la distanza tra i due numeri.

La stima di Cauchy-Schwarz vale per ogni nucleo a quadrato integrabile sul quadrato. È l'analogo, per $L^2$, della stima $\max_x \int_a^b |k(x, y)| \, dy$ su $C[a, b]$, che lì dà esattamente la norma (@exr:nsp-integral-operator-norm).

::: proposition prop:bop-kernel-bound (La stima con la norma del nucleo)
Sia $k \in L^2([0, 1]^2)$. Allora $k$ è il nucleo di un operatore integrale $T_k$ su $L^2[0, 1]$, e
$$ \lVert T_k \rVert \le \lVert k \rVert_{L^2} = \Big( \int_0^1 \!\! \int_0^1 k(x, y)^2 \, dy \, dx \Big)^{1/2} . $$
:::

::: proof
Sia $f \in L^2[0, 1]$. Per la disuguaglianza di Cauchy-Schwarz sul quadrato, $\iint |k(x, y) f(y)| \, dy \, dx \le \lVert k \rVert_{L^2} \lVert f \rVert$. Quindi $k(x, y) f(y)$ è integrabile sul quadrato e, per il teorema di Fubini, $T_k f(x)$ è definito per quasi ogni $x$ ed è misurabile in $x$. Per il teorema di Tonelli, $\int_0^1 k(x, y)^2 \, dy$ è finito per quasi ogni $x$. Per questi $x$, la disuguaglianza di Cauchy-Schwarz dà $|T_k f(x)|^2 \le \int_0^1 k(x, y)^2 \, dy \, \lVert f \rVert^2$. Integra rispetto a $x$.
:::

::: lean prop:bop-kernel-bound
:::

Per $V$ la stima è di nuovo $1/\sqrt2$. Per $K$ è migliore: $\lVert k \rVert_{L^2}^2 = \frac1{90}$, quindi $\lVert K \rVert \le 1/\sqrt{90} \approx 0.1054$. Questo è vicino al valore esatto $1/\pi^2 \approx 0.1013$.

## Il criterio di Schur

Una stima più fine usa due funzioni positive, i pesi, una per variabile.

::: proposition prop:bop-schur (Il criterio di Schur)
Siano $(A, \mu)$ e $(B, \nu)$ spazi di misura σ-finiti e sia $k \ge 0$ misurabile su $A \times B$. Supponi che esistano funzioni misurabili $p$ su $A$ e $q$ su $B$, positive quasi ovunque, e numeri $\alpha, \beta > 0$ tali che
$$ \int_B k(x, y) \, q(y) \, d\nu(y) \le \alpha \, p(x) , \qquad \int_A k(x, y) \, p(x) \, d\mu(x) \le \beta \, q(y) $$
per quasi ogni $x \in A$ e quasi ogni $y \in B$. Allora $(T f)(x) = \int_B k(x, y) f(y) \, d\nu(y)$ definisce un operatore limitato $T \colon L^2(\nu) \to L^2(\mu)$ con $\lVert T \rVert \le \sqrt{\alpha \beta}$.
:::

::: proof
Sia $f \in L^2(\nu)$. Scrivi $k |f| = (k q)^{1/2} \cdot (k/q)^{1/2} |f|$ e applica la disuguaglianza di Cauchy-Schwarz in $y$:
$$ \Big( \int_B k(x, y) |f(y)| \, d\nu(y) \Big)^2 \le \alpha \, p(x) \int_B k(x, y) \frac{f(y)^2}{q(y)} \, d\nu(y) . $$
Integra rispetto a $x$. Per il teorema di Tonelli possiamo prima integrare a destra rispetto a $x$:
$$ \int_A \Big( \int_B k |f| \, d\nu \Big)^2 d\mu \le \alpha \int_B \frac{f(y)^2}{q(y)} \Big( \int_A k(x, y) \, p(x) \, d\mu(x) \Big) d\nu(y) \le \alpha \beta \lVert f \rVert^2 . $$
Quindi l'integrale che definisce $T f(x)$ converge assolutamente per quasi ogni $x$, e $\lVert T f \rVert^2 \le \alpha \beta \lVert f \rVert^2$.
:::

::: lean prop:bop-schur
:::

I pesi dovrebbero essere vicini alle funzioni che $T$ dilata di più. Per $V$, il calcolo qui sopra suggerisce $p(x) = \sin(\pi x/2)$ e $q(y) = \cos(\pi y/2)$. Entrambe sono positive su $(0, 1)$.

::: example ex:bop-volterra-norm (La norma di $V$)
Con il nucleo $\mathbb{1}_{y < x}$ di $V$,
$$ \int_0^x \cos \frac{\pi y}{2} \, dy = \frac2\pi \sin \frac{\pi x}{2} , \qquad \int_y^1 \sin \frac{\pi x}{2} \, dx = \frac2\pi \cos \frac{\pi y}{2} . $$
Quindi il criterio di Schur si applica con $\alpha = \beta = 2/\pi$, e $\lVert V \rVert \le 2/\pi$. Con la funzione di prova $\cos(\pi x/2)$ qui sopra, $\lVert V \rVert = 2/\pi$.
:::

Allo stesso modo il peso $\sin(\pi x)$ dà $\lVert K \rVert = 1/\pi^2$ (@exr:bop-k-norm). Il Capitolo 10 spiega perché questi pesi vanno bene. La funzione $\sin(\pi x)$ è un'autofunzione di $K$, e $\cos(\pi x/2)$ è un'autofunzione dell'operatore $V^* V$ del Capitolo 8, dove $(V^* g)(x)$ è l'integrale di $g$ da $x$ a $1$.

## La disuguaglianza di Hilbert

Il criterio di Schur funziona anche per le somme, con la misura di conteggio su $\mathbb{N} = \{1, 2, \ldots\}$. La disuguaglianza seguente porta il nome di Hilbert. Schur trovò la costante ottimale $\pi$ nel 1911 [@schur1911], e la dimostrazione che segue usa il suo test.

::: theorem thm:bop-hilbert-inequality (La disuguaglianza di Hilbert)
La matrice di Hilbert $H$ con elementi $h_{ij} = 1/(i + j - 1)$ per $i, j \ge 1$ definisce un operatore limitato su $\ell^2$ con $\lVert H \rVert \le \pi$. Quindi per ogni $a, b \in \ell^2$ vale
$$ \Big| \sum_{i, j \ge 1} \frac{a_i b_j}{i + j - 1} \Big| \le \pi \, \lVert a \rVert_2 \lVert b \rVert_2 . $$
:::

::: proof
Usiamo il criterio di Schur con $p_i = q_i = (i - \frac12)^{-1/2}$. La matrice è simmetrica, quindi basta una sola delle due stime. Fissa $i$ e poni $c = i - \frac12$. Allora $i + j - 1 = c + (j - \frac12)$ e
$$ \sum_{j \ge 1} h_{ij} \, q_j = \sum_{j \ge 1} u\big(j - \tfrac12\big) , \qquad u(y) = \frac{y^{-1/2}}{y + c} . $$
Le funzioni $y^{-1/2}$ e $1/(y + c)$ sono positive, decrescenti e convesse su $(0, \infty)$. Quindi il loro prodotto $u$ è convesso, poiché $(v w)'' = v'' w + 2 v' w' + v w'' \ge 0$. Per una funzione convessa $u$, la tangente nel punto medio di $[j - 1, j]$ sta sotto il grafico. Integrando la tangente sull'intervallo si ottiene $u(j - \frac12) \le \int_{j-1}^j u$. Somma rispetto a $j$ e poni $y = c t^2$:
$$ \sum_{j \ge 1} u\big(j - \tfrac12\big) \le \int_0^\infty \frac{y^{-1/2}}{y + c} \, dy = \frac{2}{\sqrt{c}} \int_0^\infty \frac{dt}{1 + t^2} = \frac{\pi}{\sqrt{c}} = \pi \, p_i . $$
Quindi $\alpha = \beta = \pi$, e $\lVert H \rVert \le \pi$. La stima per la somma doppia segue da $|\langle H a, b \rangle| \le \lVert H a \rVert_2 \lVert b \rVert_2$.
:::

::: lean thm:bop-hilbert-inequality
:::

La costante $\pi$ è quella ottimale (@exr:bop-schur-1911). Le norme dei blocchi $n \times n$ in alto a sinistra di $H$ crescono verso $\pi$ lentamente, e con $n = 1000$ la norma è ancora inferiore a $2.45$ (@exr:bop-compute).

## Calcolare una norma

La norma di una matrice è la radice quadrata del più grande autovalore di $A^{\mathsf{T}} A$, e il metodo delle potenze la calcola. Ogni passo applica $A$ e poi $A^{\mathsf{T}}$, quindi non si forma mai $A^{\mathsf{T}} A$.

::: algorithm alg:bop-power (La norma di una matrice con il metodo delle potenze)
1. data una matrice $m$ per $n$ $A$ e una tolleranza $\tau$
2. poni $v = (1, \dots, 1)/\sqrt{n}$ e $s = 0$
3. ripeti: poni $w = A v$, $s' = \lVert w \rVert$ e $u = A^{\mathsf{T}} w$
4. poni $v = u/\lVert u \rVert$; se $|s' - s| \le \tau s'$, restituisci $s'$; altrimenti poni $s = s'$
:::

Se $v$ ha una componente lungo il primo vettore singolare, le stime $s'$ crescono verso $\sigma_1$. L'errore diminuisce di un fattore circa $(\sigma_2/\sigma_1)^4$ a ogni passo, dove $\sigma_2$ è il secondo valore singolare.

```go file=examples/N7/opnorm/opnorm.go region=power
v := make([]float64, n)
for j := range v {
    v[j] = 1 / math.Sqrt(float64(n))
}
sigma := 0.0
for it := 0; it < maxIter; it++ {
    w := MatVec(a, v)
    next := norm2(w)
    u := MatTVec(a, w)
    nu := norm2(u)
    if nu == 0 {
        return next
    }
    for j := range v {
        v[j] = u[j] / nu
    }
    if math.Abs(next-sigma) <= tol*next {
        return next
    }
    sigma = next
}
return sigma
```

Per calcolare la norma di un operatore integrale, sostituiscilo con una matrice. Dividi $[0, 1]$ in $n$ celle di ampiezza $h = 1/n$, con punti medi $x_i = (i - \frac12) h$.

::: algorithm alg:bop-discretize (La matrice di un operatore integrale)
1. dato un nucleo $k$ su $[0, 1]^2$ e $n \ge 1$
2. poni $h = 1/n$ e $x_i = (i - \frac12) h$ per $i = 1, \dots, n$
3. restituisci la matrice $n$ per $n$ $A$ con $a_{ij} = h \, k(x_i, x_j)$
:::

```go file=examples/N7/opnorm/opnorm.go region=discretize
h := 1 / float64(n)
a := make([][]float64, n)
for i := range a {
    a[i] = make([]float64, n)
    x := (float64(i) + 0.5) * h
    for j := range a[i] {
        y := (float64(j) + 0.5) * h
        a[i][j] = h * k(x, y)
    }
}
return a
```

Per $V$ dai al nucleo il valore $\frac12$ sulla diagonale. Allora $A$ ha $h$ sotto la diagonale e $\frac{h}{2}$ sulla diagonale stessa. È la matrice esatta di $P V P$, dove $P$ sostituisce $f$ con la sua media su ogni cella, nella base ortonormale $\sqrt{n} \, \mathbb{1}_{\text{cell}}$. Quindi $\lVert A \rVert \le \lVert V \rVert$. Le norme calcolate sono $0.6353102$ per $n = 10$, $0.6366067$ per $n = 100$ e $0.6366196$ per $n = 1000$, contro $2/\pi = 0.6366198$. Coincidono con $\frac{1}{2n} \cot \frac{\pi}{4n}$ fino a dodici cifre.

::: check chk:bop-norm
1. Trova la norma della matrice diagonale con elementi $3$ e $-4$, e della riga $(1, 2, 2)$ come applicazione da $\mathbb{R}^3$ a $\mathbb{R}$.
2. Dimostra che $\lVert M_g \rVert = 2$ per $g(x) = 2 - x$, e che la norma non è raggiunta.
3. Nella dimostrazione del @thm:bop-complete, perché vale $\lVert T_y \rVert = \lVert \varphi \rVert \, \lVert y \rVert$?
:::
