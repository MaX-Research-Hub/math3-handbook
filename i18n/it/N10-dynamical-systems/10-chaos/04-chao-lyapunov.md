---
title: Esponenti di Ljapunov
source: content/N10-dynamical-systems/10-chaos/04-chao-lyapunov.md
source_hash: "a05b7df3"
translator: agent
reviewed_by: ""
---

Nella @fig:chao-sensitive la distanza tra due orbite vicine di $L$ cresce come $2^n$. Un piccolo errore $h$ in $x$ diventa circa $(f^n)'(x) \, h$ dopo $n$ passi e, per la regola della catena (@eq:orb-cycle-derivative),
$$ \frac1n \log \bigl| (f^n)'(x) \bigr| = \frac1n \sum_{k=0}^{n-1} \log |f'(x_k)| , \qquad x_k = f^k(x) . $$ {#eq:chao-mean-log}
Questo è il tasso medio di dilatazione lungo l'orbita.

::: definition def:chao-lyapunov-exponent (Esponente di Ljapunov)
Sia $f$ un'applicazione di classe $C^1$ di un intervallo e sia $x$ un punto tale che $f'(x_k) \ne 0$ per ogni $k \ge 0$. L'**esponente di Ljapunov** di $x$ è
$$ \lambda(x) = \lim_{n \to \infty} \frac1n \log \bigl| (f^n)'(x) \bigr| $$
quando il limite esiste. L'esponente superiore $\bar\lambda(x)$ è il $\limsup$, che esiste sempre in $[-\infty, \infty)$.
:::

Un'orbita periodica di periodo $p$ ha $\lambda(x) = \frac1p \log |(f^p)'(x)|$, poiché la somma dell'@eq:chao-mean-log si ripete ogni $p$ termini. Quindi l'esponente di un ciclo è negativo quando il ciclo è attrattivo e positivo quando è repulsivo. Un esponente positivo in un punto tipico è il solito segno numerico del caos.

::: proposition prop:chao-tent-exponent (Esponenti delle applicazioni a tenda e logistica)
1. Se l'orbita di $x$ rispetto all'applicazione a tenda $T$ non incontra $\frac12$, allora $\lambda(x) = \log 2$.
2. Siano $x \in (0, 1)$ e $x_n = L^n(x)$ con $L(x) = 4x(1-x)$. Se nessun $x_n$ è $0$, allora
$$ \bigl| (L^n)'(x) \bigr| = 2^n \, \frac{\sqrt{x_n (1 - x_n)}}{\sqrt{x (1 - x)}} , $$ {#eq:chao-logistic-derivative}
e $\bar\lambda(x) = \log 2$. Se l'orbita di $x$ è periodica, allora $\lambda(x) = \log 2$.
:::

::: proof
1. $T'(y) = \pm 2$ per ogni $y \ne \frac12$, quindi ogni termine dell'@eq:chao-mean-log è $\log 2$.

2. Sia $h(y) = \sin^2(\pi y/2)$, così che $L \circ h = h \circ T$ per la @prop:orb-tent-logistic, e quindi $L^n \circ h = h \circ T^n$. Sia $x = h(y)$. La derivata dà $(L^n)'(x) \, h'(y) = h'(T^n y) \, (T^n)'(y)$, dove $|(T^n)'(y)| = 2^n$ per la parte 1. Qui $h'(y) = \pi \sin(\pi y/2) \cos(\pi y/2) = \pi \sqrt{x(1 - x)}$, e nello stesso modo $h'(T^n y) = \pi \sqrt{x_n(1 - x_n)}$. Questo dà l'@eq:chao-logistic-derivative. Se $x_n = \frac12$ oppure $x_n = 1$, allora un punto successivo dell'orbita è $0$. Quindi l'orbita evita questi punti e la formula vale per ogni $n$. Ora
$$ \frac1n \log \bigl| (L^n)'(x) \bigr| = \log 2 + \frac{1}{2n} \log \bigl( x_n (1 - x_n) \bigr) - \frac{1}{2n} \log \bigl( x (1 - x) \bigr) , $$
e $x_n(1 - x_n) \le \frac14$, quindi $\bar\lambda(x) \le \log 2$. L'orbita non può restare per sempre vicino a $0$ e a $1$. Se è vicina a $1$, al passo dopo è vicina a $0$, e vicino a $0$ cresce almeno del fattore $3$ a ogni passo, poiché $L(y) \ge 3y$ per $y \le \frac14$. Quindi $x_n(1 - x_n) \ge \eta > 0$ per infiniti valori di $n$, e $\bar\lambda(x) = \log 2$. Su un ciclo $x_n(1 - x_n)$ assume solo un numero finito di valori positivi, quindi il limite esiste.
:::

La @fig:chao-lyapunov-logistic mostra l'esponente della famiglia logistica sotto il suo diagramma di biforcazione. È negativo nella cascata e nelle finestre, dove l'attrattore è un ciclo. Tocca $0$ a ogni raddoppio del periodo, dove il moltiplicatore del ciclo passa per $-1$. Quasi tutti i parametri oltre $\mu_\infty$ dà un esponente positivo, e $\mu = 4$ dà $\log 2$.

::: figure fig:chao-lyapunov-logistic {fig=n10-chao-lyapunov-logistic panels=1 width=1.0}
Sopra: il diagramma di biforcazione di $f_\mu$ per $2.8 \le \mu \le 4$. Sotto: l'esponente di Ljapunov $\lambda(\mu)$, la media di $\log |f_\mu'(x_k)|$ su $4000$ passi dell'orbita di $0.3$ dopo $2000$ passi transitori, per $600$ parametri, tagliata a $-2$. Vale $0$ ai raddoppi $\mu_1 = 3$ e $\mu_2 = 3.449$, è negativo nelle finestre bianche ed è positivo in gran parte della zona caotica.
:::

In $\mathbb{R}^d$ la derivata di $F^n$ in $x$ è un prodotto di matrici, per la regola della catena:
$$ DF^n(x) = DF(x_{n-1}) \cdots DF(x_1) \, DF(x_0) . $$ {#eq:chao-product}
Un vettore $v$ cresce al tasso $\lambda(x, v) = \lim \frac1n \log |DF^n(x) v|$. Direzioni diverse possono avere tassi diversi. Il teorema di Oseledets [@oseledets1968] dice che per quasi ogni punto di una misura invariante i limiti esistono e hanno al più $d$ valori $\lambda_1 \ge \cdots \ge \lambda_d$, gli esponenti di Ljapunov. La somma $\lambda_1 + \cdots + \lambda_j$ è il tasso con cui crescono i volumi $j$-dimensionali. In particolare $\lambda_1 + \cdots + \lambda_d$ è la media di $\log |\det DF|$ lungo l'orbita.

Il prodotto dell'@eq:chao-product non si può calcolare direttamente: ogni colonna si allinea alla direzione più rapida e gli elementi diventano troppo grandi per la memoria. La fattorizzazione QR tiene separate le direzioni. Comincia con $Q_0 = I$ e a ogni passo fattorizza $DF(x_k) Q_k = Q_{k+1} R_{k+1}$, con $Q_{k+1}$ ortogonale e $R_{k+1}$ triangolare superiore a diagonale positiva. Allora $DF^n(x) = Q_n R_n \cdots R_1$. Il prodotto di matrici triangolari superiori ha come diagonale il prodotto delle diagonali. Le sue prime $j$ colonne generano l'immagine delle prime $j$ direzioni coordinate, e il volume $j$-dimensionale dell'immagine è il prodotto dei primi $j$ elementi diagonali. Quindi
$$ \lambda_j \approx \frac1n \sum_{k=1}^{n} \log (R_k)_{jj} . $$ {#eq:chao-qr}

::: algorithm alg:chao-lyapunov (Esponenti di Ljapunov con passi QR)
1. In ingresso: un'applicazione $F$ di $\mathbb{R}^d$ e la sua matrice jacobiana $DF$, un punto iniziale $x$, un numero $T$ di passi transitori e un numero $n$ di passi.
2. Ripeti $T$ volte: $x \leftarrow F(x)$.
3. Poni $Q \leftarrow I$; $S_1, \ldots, S_d \leftarrow 0$.
4. Ripeti $n$ volte: $M \leftarrow DF(x) \, Q$; ortogonalizza le colonne di $M$ con il metodo di Gram-Schmidt, tenendo la lunghezza $r_j$ della colonna $j$ dopo aver tolto le colonne precedenti; $Q \leftarrow$ il risultato; $S_j \leftarrow S_j + \log r_j$; $x \leftarrow F(x)$.
5. In uscita: $S_1/n, \ldots, S_d/n$.
:::

La funzione `Lyapunov` del pacchetto `chaos` segue l'algoritmo.

```go file=examples/N10/chaos/chaos.go region=lyapunov
d := len(x)
for k := 0; k < transient; k++ {
    x = f(x)
}
q := make([][]float64, d) // the columns of Q, start from the identity
for j := range q {
    q[j] = make([]float64, d)
    q[j][j] = 1
}
sum := make([]float64, d)
for k := 0; k < n; k++ {
    J := jac(x)
    for j := range q { // replace each column v by J v
        v := make([]float64, d)
        for i := range v {
            v[i] = dot(J[i], q[j])
        }
        q[j] = v
    }
    for j, r := range qr(q) {
        sum[j] += math.Log(r)
    }
    x = f(x)
}
for j := range sum {
    sum[j] /= float64(n)
}
return sum
```

I test provano la funzione su tre applicazioni. L'applicazione del gatto ha $DF = A$ in ogni punto e gli esponenti sono $\pm \log \frac{3 + \sqrt5}{2} = \pm 0.96242$. L'applicazione logistica con $\mu = 4$ dà $0.6931 = \log 2$. L'applicazione di Hénon $H(x, y) = (1 - a x^2 + y, \, b x)$ con $a = 1.4$ e $b = 0.3$, che si studia nella @sec:chao-attractors, ha $\det DH = -b$, quindi $\lambda_1 + \lambda_2 = \log 0.3$. Gli esponenti calcolati sono $0.4195$ e $-1.6235$.

Per un flusso, al posto di $DF$ c'è la derivata del flusso, che risolve l'equazione variazionale di N4 lungo la soluzione. `LyapunovFlow` integra insieme il sistema e la sua equazione variazionale con il metodo di Runge-Kutta ed esegue un passo QR ogni $\tau$ passi. Per il sistema di Lorenz con $h = 0.005$ e un tempo di $4000$ i valori sono
$$ \lambda_1 = 0.908 , \qquad \lambda_2 = -0.0001 , \qquad \lambda_3 = -14.5745 . $$
Con integrazioni più brevi o un passo più grande varia $\lambda_1$ tra $0.90$ e $0.91$, quindi solo la sua prima cifra decimale è affidabile. L'esponente centrale corrisponde alla direzione del flusso, lungo la quale due punti della stessa soluzione né si avvicinano né si allontanano, quindi vale $0$. La somma è $-13.6667$, la divergenza $-(\sigma + 1 + \beta) = -\frac{41}{3}$ del campo vettoriale, come richiede la formula di Liouville. Con il primo esponente, un errore di $10^{-8}$ dovrebbe arrivare a $1$ dopo circa $\log(10^8)/0.908 = 20$ unità di tempo. Nella @fig:chao-opening ci vogliono $32$: l'esponente è una media su un tempo lungo, e la dilatazione su un tratto breve di una soluzione può essere molto diversa.

::: check chk:chao-lyapunov
1. Trova l'esponente del punto fisso $p_\mu = 1 - 1/\mu$ di $f_\mu$ e i parametri per cui vale $0$.
2. Quali sono gli esponenti di Ljapunov di un'applicazione lineare $x \mapsto Mx$ con $M = \operatorname{diag}(3, \frac12)$?
3. Perché l'@alg:chao-lyapunov inizia con un periodo transitorio?
:::
