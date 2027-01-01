---
title: La lunghezza di un vettore proiettato
source: content/C5-data-analysis/10-random-projections/03-jll-norm.md
source_hash: "2385e8f8"
translator: agent
reviewed_by: ""
---

Fissa $x \ne 0$ in $\mathbb{R}^d$ e una proiezione casuale gaussiana $f$. Questa sezione trova la legge di $\lVert f(x) \rVert^2 / \lVert x \rVert^2$, che dipende solo da $k$, e ne stima le code.

## La legge chi-quadrato

Siano $g_1, \dots, g_k$ le righe di $G$. L'elemento $i$ di $Gx$ è $g_i^{\mathsf T} x = \sum_j x_j g_{ij}$, una funzione lineare di variabili normali standard indipendenti. Per il @thm:normal-affine è normale con media 0 e varianza $\sum_j x_j^2 = \lVert x \rVert^2$. Le righe sono indipendenti, quindi anche le $k$ componenti sono indipendenti. Quindi
$$ Q = \frac{\lVert Gx \rVert^2}{\lVert x \rVert^2} = \sum_{i=1}^k \Big( \frac{g_i^{\mathsf T} x}{\lVert x \rVert} \Big)^2 \sim \chi^2(k) , \qquad \frac{\lVert f(x) \rVert^2}{\lVert x \rVert^2} = \frac{Q}{k} . $$ {#eq:jll-chi}

Per la @prop:sdist-chi-squared-mgf, $Q$ ha media $k$ e varianza $2k$, quindi $Q/k$ ha deviazione standard $\sqrt{2/k}$. I 2000 rapporti di ogni istogramma all'inizio del capitolo usano la stessa matrice $G$, quindi non sono indipendenti, ma ciascuno ha la legge di $Q/k$.

## La coda della media chi-quadrato

::: theorem thm:jll-chi-squared (Code della media chi-quadrato) {lean="none: Mathlib has moment generating functions and Chernoff bounds, but not the chi-squared law or the moment generating function of the square of a normal variable"}
Sia $Q \sim \chi^2(k)$ e $0 < \varepsilon < 1$. Allora
$$ P\big( Q \ge (1 + \varepsilon) k \big) \le e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} , \qquad P\big( Q \le (1 - \varepsilon) k \big) \le e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} , $$
e quindi
$$ P\Big( \Big\lvert \frac{Q}{k} - 1 \Big\rvert \ge \varepsilon \Big) \le 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} . $$ {#eq:jll-chi-tail}
:::

::: proof
Per la @prop:sdist-chi-squared-mgf, $\operatorname{E} e^{tQ} = (1 - 2t)^{-k/2}$ per $t < \frac12$.

Per la coda superiore sia $0 < \lambda < \frac12$. La maggiorazione di Chernoff (@thm:chernoff-bound) dà
$$ P\big( Q \ge (1 + \varepsilon) k \big) \le e^{-\lambda (1 + \varepsilon) k} (1 - 2\lambda)^{-k/2} . $$
Prendi $\lambda = \varepsilon / (2(1 + \varepsilon))$, così che $1 - 2\lambda = 1/(1 + \varepsilon)$. La stima diventa
$$ \big( e^{-\varepsilon} (1 + \varepsilon) \big)^{k/2} = \exp\Big( -\frac{k}{2} \big( \varepsilon - \ln(1 + \varepsilon) \big) \Big) . $$ {#eq:jll-chi-upper}
Sia $h(\varepsilon) = \varepsilon - \varepsilon^2/2 + \varepsilon^3/3 - \ln(1 + \varepsilon)$. Allora $h(0) = 0$ e
$$ h'(\varepsilon) = 1 - \varepsilon + \varepsilon^2 - \frac{1}{1 + \varepsilon} = \frac{\varepsilon^3}{1 + \varepsilon} \ge 0 , $$
quindi $h \ge 0$ per $\varepsilon \ge 0$. Cioè $\varepsilon - \ln(1 + \varepsilon) \ge \varepsilon^2/2 - \varepsilon^3/3$, e questo dà la prima stima.

Per la coda inferiore sia $\lambda > 0$. L'evento $Q \le (1 - \varepsilon) k$ è l'evento $e^{-\lambda Q} \ge e^{-\lambda (1 - \varepsilon) k}$. La disuguaglianza di Markov (@thm:markov-inequality) e la funzione generatrice dei momenti in $t = -\lambda$ danno
$$ P\big( Q \le (1 - \varepsilon) k \big) \le e^{\lambda (1 - \varepsilon) k} (1 + 2\lambda)^{-k/2} . $$
Prendi $\lambda = \varepsilon / (2(1 - \varepsilon))$, così che $1 + 2\lambda = 1/(1 - \varepsilon)$. La stima diventa $\exp\big( \frac{k}{2} (\varepsilon + \ln(1 - \varepsilon)) \big)$. Sia $h_2(\varepsilon) = -\varepsilon - \varepsilon^2/2 - \ln(1 - \varepsilon)$. Allora $h_2(0) = 0$ e $h_2'(\varepsilon) = -1 - \varepsilon + 1/(1 - \varepsilon) = \varepsilon^2/(1 - \varepsilon) \ge 0$ su $[0, 1)$. Quindi $\varepsilon + \ln(1 - \varepsilon) \le -\varepsilon^2/2 \le -(\varepsilon^2/2 - \varepsilon^3/3)$, e questo dà la seconda stima. La disuguaglianza di Boole (@thm:union-bound) somma le due.
:::

Il termine cubico viene dalla coda superiore. L'esponente $\varepsilon - \ln(1 + \varepsilon)$ dell'@eq:jll-chi-upper è il migliore che questo metodo dà (@exr:jll-chi-best), mentre la forma $\varepsilon^2/2 - \varepsilon^3/3$ è più facile da invertire rispetto a $k$.

Con l'@eq:jll-chi, il teorema maggiora la probabilità di errore per un singolo vettore fisso:
$$ P\Big( \big\lvert \lVert f(x) \rVert^2 - \lVert x \rVert^2 \big\rvert \ge \varepsilon \lVert x \rVert^2 \Big) \le 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} . $$ {#eq:jll-one-vector}

## La stima e la coda esatta

Per $k$ pari la coda di $\chi^2(k)$ è una somma finita, $P(Q > x) = e^{-x/2} \sum_{j < k/2} (x/2)^j / j!$. La funzione `ChiTail` calcola la coda esatta a due lati in questo modo, e la @fig:jll-chi la confronta con la stima.

::: figure fig:jll-chi {fig=c5-jll-chi width=1}
La probabilità esatta $P(\lvert Q/k - 1 \rvert \ge \varepsilon)$ per $Q \sim \chi^2(k)$ e $k$ pari da 2 a 400 (linea continua), e la stima dell'@eq:jll-chi-tail (linea tratteggiata), per $\varepsilon = 0.25$ e $\varepsilon = 0.5$, su scala logaritmica. Ogni stima sta sopra la sua coda esatta.
:::

La tabella dà la coda $P(\lvert Q/k - 1 \rvert \ge 0.5)$, esatta e stimata.

| $k$ | coda esatta | stima @eq:jll-chi-tail |
| --- | --- | --- |
| 100 | $9.11 \cdot 10^{-4}$ | 0.0310 |
| 200 | $5.9 \cdot 10^{-6}$ | $4.8 \cdot 10^{-4}$ |

La stima è troppo grande di un fattore che cresce con $k$, ma decresce a un ritmo vicino a quello esatto.

## Matrici di segni

Sia $R$ una matrice $k \times d$ di segni casuali indipendenti. Per una riga $r$ di $R$, $(r^{\mathsf T} x)^2 = \sum_j x_j^2 + \sum_{j \ne l} r_j r_l x_j x_l$, e i termini misti hanno media 0, quindi $\operatorname{E} \lVert Rx \rVert^2 = k \lVert x \rVert^2$. D. Achlioptas dimostrò che la funzione generatrice dei momenti di $(r^{\mathsf T} x)^2$ è al più quella gaussiana, e questo dà la stessa coda superiore [@achlioptas2003]. La coda inferiore richiede un argomento separato (@exr:jll-achlioptas, parti 3 e 4).

::: proposition prop:jll-signs (Matrici di segni) {lean="none: Mathlib has sub-Gaussian sums, but not the bound on the moments of the squared norm of R x for sign entries by those of a chi-squared variable"}
Siano $x_1, \dots, x_n \in \mathbb{R}^d$, $0 < \varepsilon < 1$ e $\beta > 0$, e sia
$$ k \ge \frac{(4 + 2\beta) \ln n}{\varepsilon^2/2 - \varepsilon^3/3} . $$
Sia $R$ una matrice $k \times d$ a elementi indipendenti. O ogni elemento è un segno casuale, oppure ogni elemento è $\sqrt{3}$ volte una variabile che assume i valori $1$, $0$ e $-1$ con probabilità $\frac16$, $\frac23$ e $\frac16$. Allora con probabilità almeno $1 - n^{-\beta}$ l'applicazione $x \mapsto Rx/\sqrt{k}$ soddisfa l'@eq:jll-keep per ogni $i$ e ogni $j$.
:::

Gli elementi del secondo tipo sono nulli con probabilità $\frac23$, quindi $Rx$ costa un terzo delle addizioni.

::: algorithm alg:jll-signs (Proiezione con segni)
1. estrai una matrice $k \times d$ di segni indipendenti $R$, un bit casuale per ogni elemento
2. per $i = 1, \dots, n$: $z_i \leftarrow R x_i / \sqrt{k}$
3. restituisci $z_1, \dots, z_n$
:::

La funzione `Signs` prende 64 segni da ogni numero del generatore, uno per ogni bit.

```go file=examples/C5/sketch/sketch.go region=jll-signs
// Signs returns a k by d matrix of independent signs +1 and -1, row by row. Each call to the generator gives 64
// signs, from the highest bit down, and a set bit gives +1.
func Signs(r *cluster.Rng, k, d int) [][]float64 {
    S := make([][]float64, k)
    var w uint64
    left := 0
    for i := range S {
        S[i] = make([]float64, d)
        for j := range S[i] {
            if left == 0 {
                w, left = r.Next(), 64
            }
            left--
            if w>>uint(left)&1 == 1 {
                S[i][j] = 1
            } else {
                S[i][j] = -1
            }
        }
    }
    return S
}
```

Nella @fig:jll-distortion la matrice di segni va leggermente meglio di quella gaussiana. Una sola estrazione per tipo non mostra quale tipo sia migliore, e l'@exr:jll-bitmaps-draws ripete le estrazioni.

::: check chk:jll-norm
1. Quali sono la media e la varianza di $\lVert f(x) \rVert^2$ per una proiezione casuale gaussiana con $k$ righe?
2. Perché la stima dell'@eq:jll-chi-tail non dice niente per $k = 10$ e $\varepsilon = 0.5$?
3. Sia $R$ una matrice di segni con $k$ righe e $x = (1, 1, 0, \dots, 0)$. Quali valori può assumere $(r^{\mathsf T} x)^2$ per una riga $r$, e quanto vale $\operatorname{E} \lVert Rx \rVert^2 / k$?
:::
