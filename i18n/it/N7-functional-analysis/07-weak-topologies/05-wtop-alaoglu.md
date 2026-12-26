---
title: Il teorema di Banach-Alaoglu
source: content/N7-functional-analysis/07-weak-topologies/05-wtop-alaoglu.md
source_hash: "059fe611"
translator: agent
reviewed_by: ""
---

G1 ha promesso nella Sezione 9.4 che questo volume dimostra il teorema seguente, il **teorema di Banach-Alaoglu**, con il teorema di Tychonoff. La dimostrazione vede la palla unitaria chiusa di $X^*$ come un sottoinsieme chiuso di un prodotto di intervalli compatti, un intervallo per ogni vettore di $X$.

::: theorem thm:wtop-alaoglu (Teorema di Banach-Alaoglu)
Sia $X$ uno spazio normato. La palla unitaria chiusa $\overline{B}_{X^*}$ del duale è compatta nella topologia debole\*
:::

::: proof
Per ogni $x \in X$ sia $I_x = [-\lVert x \rVert, \lVert x \rVert]$, e sia
$$ P = \prod_{x \in X} I_x , $$
con la topologia prodotto (@def:spq-product). Un punto $p$ di $P$ è una funzione su $X$ con $|p(x)| \le \lVert x \rVert$ per ogni $x$. Ogni $I_x$ è compatto, quindi $P$ è compatto per il @thm:tych-tychonoff.

Passo 1: la palla è contenuta in $P$. Ogni $f \in \overline{B}_{X^*}$ soddisfa $|f(x)| \le \lVert x \rVert$, quindi $f$ è un punto di $P$. Sia $\iota$ questa inclusione di $\overline{B}_{X^*}$ in $P$. La topologia debole\* è la topologia iniziale delle applicazioni $f \mapsto f(x)$, e la topologia prodotto è la topologia iniziale delle proiezioni $p \mapsto p(x)$. Queste applicazioni coincidono su $\overline{B}_{X^*}$, quindi $\iota$ è un omeomorfismo di $\overline{B}_{X^*}$, con la topologia debole\*, sulla sua immagine $\iota(\overline{B}_{X^*})$, con la topologia di sottospazio di $P$.

Passo 2: l'immagine è chiusa. Un punto $p \in P$ appartiene all'immagine esattamente quando $p$ è lineare, poiché allora $|p(x)| \le \lVert x \rVert$ dà $p \in \overline{B}_{X^*}$. Quindi l'immagine è l'intersezione degli insiemi
$$ \{ p \in P : p(x + y) = p(x) + p(y) \} , \qquad \{ p \in P : p(t x) = t \, p(x) \} , $$
per ogni $x, y \in X$ e $t \in \mathbb{R}$. Le proiezioni $p \mapsto p(x)$ sono continue, quindi ciascuno di questi insiemi è l'insieme in cui coincidono due applicazioni continue a valori in $\mathbb{R}$, ed è chiuso.

Passo 3: l'immagine è compatta. Un sottoinsieme chiuso di uno spazio compatto è compatto (@thm:tcpt-closed-subset), quindi $\iota(\overline{B}_{X^*})$ è compatto. La sua immagine omeomorfa $\overline{B}_{X^*}$ è compatta.
:::

::: lean thm:wtop-alaoglu
:::

Per scalari complessi la stessa dimostrazione funziona con i dischi $\{ |z| \le \lVert x \rVert \}$ di $\mathbb{C}$ al posto degli intervalli. La @fig:wtop-alaoglu mostra il passo 1 per $X = \mathbb{R}^2$ con tre vettori.

::: figure fig:wtop-alaoglu {fig=n7-wtop-alaoglu width=0.6}
La palla duale del piano euclideo, mandata da $f \mapsto (f(e_1), f(e_2), f(e_1 + e_2))$ nel prodotto $[-1, 1] \times [-1, 1] \times [-\sqrt2, \sqrt2]$ di tre intervalli. L'immagine è un disco ellittico piatto. Sta nel piano $p_3 = p_1 + p_2$, una delle condizioni lineari del passo 2.
:::

Il teorema ha una forma breve: ogni sottoinsieme limitato e chiuso nella topologia debole\* di $X^*$ è compatto nella topologia debole\*. Un insieme di questo tipo è contenuto in una palla $r \overline{B}_{X^*}$, che è compatta nella topologia debole\* come immagine di $\overline{B}_{X^*}$ tramite $f \mapsto r f$, un omeomorfismo per la topologia debole\*. Un sottoinsieme chiuso di essa è compatto. Quindi le misure di Radon di probabilità su uno spazio compatto di Hausdorff $K$ formano un sottoinsieme compatto nella topologia debole\* di $C(K)^*$. Sono le $\nu \in \overline{B}_{C(K)^*}$ con $\nu(1) = 1$ e $\nu(u) \ge 0$ per ogni $u \ge 0$, e queste condizioni definiscono un insieme chiuso nella topologia debole\*.

## Spazi separabili e successioni

La compattezza garantisce che ogni rete ha una sottorete convergente, per il @thm:fil-compact-nets. Non sempre garantisce una sottosuccessione convergente. Su $\ell^\infty$, sia $e_n^*(x) = x_n$, un funzionale di norma $1$. Per ogni sottosuccessione $(e_{n_k}^*)$, la successione $x$ con $x_{n_k} = (-1)^k$ e gli altri termini nulli dà $e_{n_k}^*(x) = (-1)^k$, che non converge. Quindi la successione $(e_n^*)$ nell'insieme compatto $\overline{B}_{(\ell^\infty)^*}$ non ha sottosuccessioni convergenti nella topologia debole\*. Con un insieme numerabile denso il problema scompare.

::: proposition prop:wtop-sequential (Spazi separabili)
Sia $X$ uno spazio normato separabile, e sia $(x_k)$ una successione densa in $\overline{B}_X$.

1. La funzione $d(f, g) = \sum_k 2^{-k} |f(x_k) - g(x_k)|$ è una metrica su $\overline{B}_{X^*}$, e la sua topologia è quella debole\*.
2. Ogni successione limitata in $X^*$ ha una sottosuccessione convergente nella topologia debole\*.
:::

::: lean prop:wtop-sequential
:::

L'@exr:wtop-sequential chiede la dimostrazione. La parte 2 si dimostra anche direttamente, con un ragionamento diagonale. Sia $(f_n)$ limitata. I numeri $f_n(x_1)$ sono limitati, quindi una sottosuccessione converge in $x_1$. Una sottosuccessione di questa converge anche in $x_2$, e così via. La successione diagonale converge in ogni $x_k$, e la limitatezza delle norme garantisce la convergenza in ogni $x \in X$.

Lo spazio $\ell^\infty$ non è separabile (@prop:bsp-ellinfty-nonseparable), quindi l'esempio precedente non contraddice la proposizione.

## Misure invarianti

Sia $K$ uno spazio metrico compatto, e sia $\tau \colon K \to K$ continua. Una misura di Radon di probabilità $\mu$ su $K$ è invariante rispetto a $\tau$ se $\int u \circ \tau \, d\mu = \int u \, d\mu$ per ogni $u \in C(K)$. Per una rotazione della circonferenza, la misura di Lebesgue è invariante. Per ogni applicazione continua, la proposizione seguente trova una misura invariante come limite debole\*.

::: proposition prop:wtop-invariant-measure (Misure invarianti)
Sia $K$ uno spazio metrico compatto, e sia $\tau \colon K \to K$ continua. Esiste una misura di Radon di probabilità su $K$ invariante rispetto a $\tau$.
:::

::: proof
Sia $x_0 \in K$, e sia $\mu_n = \frac1n \sum_{j=0}^{n-1} \delta_{\tau^j x_0}$, la misura empirica dell'orbita. Ogni $\mu_n$ è un funzionale positivo con $\mu_n(1) = 1$, quindi appartiene a $\overline{B}_{C(K)^*}$. Lo spazio $C(K)$ è separabile per il @cor:sw-separable. Per la @prop:wtop-sequential, una sottosuccessione $\mu_{n_k}$ tende debolmente\* a una $\mu \in C(K)^*$. Se $u \ge 0$, allora $\mu(u) = \lim_k \mu_{n_k}(u) \ge 0$, e $\mu(1) = 1$. Quindi $\mu$ è un funzionale positivo, ed è una misura di Radon di probabilità per il @thm:rmk-dual. Per $u \in C(K)$ la somma si cancella a catena:
$$ \Big| \int u \circ \tau \, d\mu_n - \int u \, d\mu_n \Big| = \frac1n \big| u(\tau^n x_0) - u(x_0) \big| \le \frac{2 \lVert u \rVert_\infty}{n} . $$
Lungo la sottosuccessione il primo membro tende a $\big| \int u \circ \tau \, d\mu - \int u \, d\mu \big|$, e il secondo tende a $0$.
:::

::: lean prop:wtop-invariant-measure
:::

Per la rotazione $\tau x = x + \theta$ modulo $1$ su $[0, 1)$, con gli estremi incollati a formare una circonferenza, le misure empiriche si possono calcolare. L'algoritmo seguente le accoppia con le funzioni $\cos(2 \pi k x)$.

::: algorithm alg:wtop-empirical (Misure empiriche di una rotazione)
1. in ingresso $\theta$, un punto iniziale $x_0$, il numero $n$ di punti e la frequenza massima $m$
2. per $j = 0, \dots, n - 1$, sia $x_{j+1}$ la parte frazionaria di $x_j + \theta$
3. per $k = 1, \dots, m$, restituisci $c_k = \frac1n \sum_{j=0}^{n-1} \cos(2 \pi k x_j)$, l'integrale di $\cos(2 \pi k x)$ rispetto a $\mu_n$
:::

```go file=examples/N7/weak/weak.go region=empirical
c := make([]float64, m)
x := x0
for j := 0; j < n; j++ {
    for k := 1; k <= m; k++ {
        c[k-1] += math.Cos(2 * math.Pi * float64(k) * x)
    }
    x += theta
    x -= math.Floor(x)
}
for k := range c {
    c[k] /= float64(n)
}
```

Per $x_0 = 0$ la somma è la parte reale di una somma geometrica di ragione $e^{2 \pi i k \theta}$. Quindi
$$ |c_k| \le \frac{1}{n \, |\sin(\pi k \theta)|} $$ {#eq:wtop-geometric}
se $k \theta$ non è un intero. Per $\theta$ irrazionale ogni $c_k$ tende a $0 = \int_0^1 \cos(2 \pi k x) \, dx$. L'@exr:wtop-empirical-compute usa questo fatto per identificare il limite debole\*.

::: check chk:wtop-alaoglu
1. Sia $X = \mathbb{R}$. Descrivi $\overline{B}_{X^*}$ e l'insieme $P$ della dimostrazione del @thm:wtop-alaoglu per i vettori $x = 1$ e $x = 2$ soltanto.
2. La palla unitaria chiusa di $\ell^1 = c_0^*$ è compatta nella topologia debole\*? È compatta in norma?
3. Sia $\tau x = x^2$ su $K = [0, 1]$. Trova due misure di probabilità invarianti distinte.
:::
