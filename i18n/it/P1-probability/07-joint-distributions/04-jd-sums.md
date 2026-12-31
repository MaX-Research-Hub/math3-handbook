---
title: Somme di variabili indipendenti
source: content/P1-probability/07-joint-distributions/04-jd-sums.md
source_hash: "a6443816"
translator: agent
reviewed_by: ""
---

Lancia due dadi e somma i numeri. La somma è 7 per i sei esiti $(1, 6), (2, 5), \ldots, (6, 1)$, che stanno su una diagonale della tabella $6 \times 6$ degli esiti. Quindi $\mathbb{P}(S = 7) = \frac{6}{36}$. In generale, per ottenere la probabilità di una somma $s$ si percorre la diagonale $x + y = s$ e si sommano le probabilità delle celle. Quando i dadi sono indipendenti, ogni cella è il prodotto di due probabilità. Questa operazione su due leggi, «moltiplica e somma lungo le diagonali», ha un nome.

## Convoluzione

::: definition def:jd-convolution (Convoluzione)
1. Siano $p$ e $q$ funzioni sui numeri interi $\mathbb{Z}$ con $\sum_j |p(j)| < \infty$ e $\sum_j |q(j)| < \infty$. La loro **convoluzione** è la funzione
$$ (p * q)(k) = \sum_{j \in \mathbb{Z}} p(j) \, q(k - j) , \qquad k \in \mathbb{Z} . $$
2. Siano $f$ e $g$ funzioni continue a tratti su $\mathbb{R}$ con $\int |f| < \infty$ e $\int |g| < \infty$. La loro convoluzione è la funzione
$$ (f * g)(s) = \int_{-\infty}^{\infty} f(x) \, g(s - x) \, dx , \qquad s \in \mathbb{R} , $$
in ogni $s$ dove l'integrale converge.
:::

::: lean def:jd-convolution
:::

La sostituzione $j \mapsto k - j$ mostra che $p * q = q * p$, e lo stesso vale per le densità con $x \mapsto s - x$.

::: proposition prop:jd-convolution-pmf (La funzione di massa di una somma)
Siano $X$ e $Y$ variabili aleatorie indipendenti con valori in $\mathbb{Z}$. Allora $X + Y$ ha funzione di massa $p_{X+Y} = p_X * p_Y$:
$$ \mathbb{P}(X + Y = k) = \sum_{j \in \mathbb{Z}} \mathbb{P}(X = j) \, \mathbb{P}(Y = k - j) . $$
:::

::: proof
L'evento $\{X + Y = k\}$ è l'unione disgiunta degli eventi $\{X = j, Y = k - j\}$, $j \in \mathbb{Z}$. Per l'additività numerabile e l'indipendenza, $\mathbb{P}(X + Y = k) = \sum_j \mathbb{P}(X = j) \, \mathbb{P}(Y = k - j)$.
:::

::: lean prop:jd-convolution-pmf
:::

Per due dadi equilibrati, $p * p (k)$ conta le celle sulla diagonale $x + y = k$, diviso 36: è $(k - 1)/36$ per $2 \le k \le 7$ e $(13 - k)/36$ per $7 \le k \le 12$.

## Somme di variabili di Poisson

Il Capitolo 5 ha lasciato il teorema seguente come esercizio (@exr:dl-poisson-sum), e ora lo dimostriamo.

::: theorem thm:jd-poisson-sum (Somme di variabili di Poisson indipendenti)
Siano $X \sim \operatorname{Poisson}(\lambda)$ e $Y \sim \operatorname{Poisson}(\mu)$ indipendenti. Allora $X + Y \sim \operatorname{Poisson}(\lambda + \mu)$. Più in generale, se $X_1, \ldots, X_n$ sono indipendenti e $X_i \sim \operatorname{Poisson}(\lambda_i)$, allora $X_1 + \cdots + X_n \sim \operatorname{Poisson}(\lambda_1 + \cdots + \lambda_n)$.
:::

::: proof
Per la @prop:jd-convolution-pmf, per $k \ge 0$ contribuiscono solo i termini $0 \le j \le k$, e
$$ \mathbb{P}(X + Y = k) = \sum_{j=0}^{k} e^{-\lambda} \frac{\lambda^j}{j!} \, e^{-\mu} \frac{\mu^{k-j}}{(k - j)!} = \frac{e^{-(\lambda + \mu)}}{k!} \sum_{j=0}^{k} \binom{k}{j} \lambda^j \mu^{k-j} = e^{-(\lambda + \mu)} \frac{(\lambda + \mu)^k}{k!} , $$
per la formula del binomio. Per $n$ variabili si usa l'induzione su $n$. La somma $S = X_1 + \cdots + X_{n-1}$ è una funzione di $(X_1, \ldots, X_{n-1})$, quindi è indipendente da $X_n$ per la @prop:jd-functions-independent. Per induzione $S \sim \operatorname{Poisson}(\lambda_1 + \cdots + \lambda_{n-1})$, e il caso di due variabili completa la dimostrazione.
:::

::: lean thm:jd-poisson-sum
:::

Allo stesso modo, variabili $\operatorname{Bin}(m, p)$ e $\operatorname{Bin}(n, p)$ indipendenti danno come somma una variabile $\operatorname{Bin}(m + n, p)$ (@exr:jd-binomial-sum).

## La densità di una somma

Per variabili con densità, la somma lungo una diagonale diventa un integrale lungo la retta $x + y = s$.

::: theorem thm:convolution-density (Convoluzione di densità)
Siano $X$ e $Y$ indipendenti, con densità $f_X$ e $f_Y$. Allora $X + Y$ ha densità $f_X * f_Y$:
$$ f_{X+Y}(s) = \int_{-\infty}^{\infty} f_X(x) \, f_Y(s - x) \, dx . $$
:::

::: proof
Per il @thm:independence-product-density, $(X, Y)$ ha densità congiunta $f_X(x) f_Y(y)$. L'evento $\{X + Y \le t\}$ è l'evento che $(X, Y)$ stia nel semipiano sotto la retta $x + y = t$. Calcolane la probabilità come integrale iterato, con l'integrale in $y$ all'interno:
$$ \mathbb{P}(X + Y \le t) = \int_{-\infty}^{\infty} f_X(x) \Big( \int_{-\infty}^{t - x} f_Y(y) \, dy \Big) dx = \int_{-\infty}^{\infty} f_X(x) \Big( \int_{-\infty}^{t} f_Y(s - x) \, ds \Big) dx , $$
dove nell'integrale interno abbiamo posto $y = s - x$, a $x$ fisso. La funzione integranda $f_X(x) f_Y(s - x)$ è almeno 0, quindi possiamo scambiare l'ordine dei due integrali:
$$ \mathbb{P}(X + Y \le t) = \int_{-\infty}^{t} \Big( \int_{-\infty}^{\infty} f_X(x) f_Y(s - x) \, dx \Big) ds = \int_{-\infty}^{t} (f_X * f_Y)(s) \, ds . $$
Questo vale per ogni $t$, quindi $f_X * f_Y$ è una densità di $X + Y$ (@def:density).
:::

::: lean thm:convolution-density
:::

::: example ex:jd-uniform-sum (Un esempio svolto: la somma di due numeri uniformi)
Siano $U_1$ e $U_2$ indipendenti e uniformi su $[0, 1]$, con densità $f = \mathbf{1}_{[0, 1]}$. La funzione integranda $f(x) f(s - x)$ vale 1 quando $0 \le x \le 1$ e $0 \le s - x \le 1$, cioè quando $x \in [0, 1] \cap [s - 1, s]$, e 0 altrimenti. Quindi $(f * f)(s)$ è la lunghezza di questo intervallo:
$$ f_{U_1 + U_2}(s) = \begin{cases} s , & 0 \le s \le 1 , \\ 2 - s , & 1 \le s \le 2 , \\ 0 & \text{altrimenti.} \end{cases} $$
La densità è un triangolo con il vertice in 1, la media. Per tre variabili, fai ancora una volta la convoluzione del triangolo con $f$: $f_{U_1 + U_2 + U_3}(s) = \int_{s-1}^{s} f_{U_1 + U_2}(x) \, dx$, che dà
$$ f_{U_1 + U_2 + U_3}(s) = \begin{cases} s^2 / 2 , & 0 \le s \le 1 , \\ (-2s^2 + 6s - 3)/2 , & 1 \le s \le 2 , \\ (3 - s)^2 / 2 , & 2 \le s \le 3 . \end{cases} $$
Abbiamo usato il fatto che $U_1 + U_2$ è indipendente da $U_3$. I tre pezzi si uniscono senza spigoli, e il grafico ha già un aspetto a campana, come mostra la @fig:jd-convolution-uniforms.
:::

::: figure fig:jd-convolution-uniforms {fig=p1-convolution-uniforms width=1}
(a) La convoluzione $(f * f)(s)$ per la densità uniforme $f$ su $[0, 1]$ è la lunghezza dell'intersezione di $[0, 1]$ con l'intervallo traslato $[s - 1, s]$, qui per $s = 1.4$. (b) Le densità di $U_1$, di $U_1 + U_2$ e di $U_1 + U_2 + U_3$: un gradino, un triangolo e tre pezzi di parabole.
:::

Per i tempi di attesa esponenziali la convoluzione dà la legge gamma del Capitolo 6 (@def:gamma-law). Se $X$ e $Y$ sono indipendenti con densità $\lambda e^{-\lambda t}$ per $t > 0$, allora $X + Y$ ha densità $\lambda^2 s e^{-\lambda s}$ per $s > 0$ (@exr:jd-exponential-sum).

::: example ex:jd-normal-sum (Somme di variabili normali indipendenti)
Siano $X \sim \mathcal{N}(0, \sigma_1^2)$ e $Y \sim \mathcal{N}(0, \sigma_2^2)$ indipendenti, con le densità normali della @def:normal-law. Poni $\sigma^2 = \sigma_1^2 + \sigma_2^2$. L'esponente di $f_X(x) f_Y(s - x)$ è $-\frac12 Q$ con
$$ Q = \frac{x^2}{\sigma_1^2} + \frac{(s - x)^2}{\sigma_2^2} = \frac{\sigma^2}{\sigma_1^2 \sigma_2^2} \Big( x - \frac{\sigma_1^2}{\sigma^2} s \Big)^2 + \frac{s^2}{\sigma^2} , $$
come si verifica sviluppando tutti e due i membri. L'integrale in $x$ di $e^{-\frac12 Q}$ è un integrale normale, $\sqrt{2\pi} \, \sigma_1 \sigma_2 / \sigma \cdot e^{-s^2 / (2\sigma^2)}$. Con le costanti $1 / (2\pi \sigma_1 \sigma_2)$ delle due densità,
$$ f_{X+Y}(s) = \frac{1}{\sqrt{2\pi} \, \sigma} e^{-s^2 / (2\sigma^2)} . $$
Quindi $X + Y \sim \mathcal{N}(0, \sigma_1^2 + \sigma_2^2)$. Con il @thm:normal-affine per le medie: una somma di variabili normali indipendenti è normale, e la sua media e la sua varianza sono le somme delle medie e delle varianze.
:::

::: pitfall pit:jd-convolution-needs-independence (La legge di una somma richiede la legge congiunta)
La convoluzione dà la legge di $X + Y$ solo se $X$ e $Y$ sono indipendenti. Se $Y = X$ uniforme su $[0, 1]$, la somma $2X$ è uniforme su $[0, 2]$, non il triangolo. Se $Y = 1 - X$, la somma è la costante 1. Le leggi di $X$ e $Y$ sono le stesse nei tre casi. Solo la legge congiunta decide.
:::

::: check chk:jd-sums
1. Siano $X$ e $Y$ indipendenti, tutte e due uniformi su $\{0, 1, 2\}$. Trova la funzione di massa di $X + Y$.
2. Le chiamate arrivano da tre processi di Poisson indipendenti con medie 0.5, 1 e 1.5 al minuto. Trova la probabilità di nessuna chiamata in un minuto.
3. Con il @thm:convolution-density, trova $\mathbb{P}(U_1 + U_2 \le 0.5)$ per due numeri uniformi indipendenti. Verifica con l'area di un triangolo.
:::
