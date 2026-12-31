---
title: Le stime Monte Carlo e il loro errore
source: content/P1-probability/13-simulation/06-sim-monte-carlo.md
source_hash: "898d72dc"
translator: agent
reviewed_by: ""
---

Una simulazione di solito termina con un numero: una media, una probabilità, un integrale. Il Capitolo 10 ha stimato questi numeri con medie campionarie, con una barra d'errore data dalla disuguaglianza di Hoeffding per variabili limitate (@alg:monte-carlo). Il Capitolo 11 ha dato una barra d'errore più precisa dal teorema del limite centrale (@ex:clt-monte-carlo).

## Lo stimatore e il suo errore

::: definition def:monte-carlo-estimator (Stima Monte Carlo)
Siano $X_1, X_2, \dots$ variabili indipendenti con la legge di $X$, e sia $h$ una funzione con $\mathbb{E}[h(X)^2] < \infty$. La **stima Monte Carlo** di $\theta = \mathbb{E}[h(X)]$ da $n$ campioni è
$$ \hat\theta_n = \frac1n \sum_{k=1}^{n} h(X_k) . $$
Con la varianza campionaria $s_n^2 = \frac{1}{n - 1} \sum_{k=1}^{n} \big( h(X_k) - \hat\theta_n \big)^2$, il numero $s_n / \sqrt n$ è l'[errore standard]{.idx} della stima.
:::

::: lean def:monte-carlo-estimator
:::

Lo stimatore copre molti casi. Una probabilità $\mathbb{P}(X \in A)$ è la media di $h = \mathbf{1}_A$. Un integrale $\int_0^1 h(u) \, du$ è $\mathbb{E}[h(U)]$ per una variabile $U$ uniforme.

::: theorem thm:monte-carlo-error (L'errore di una stima Monte Carlo)
Sia $\hat\theta_n$ la stima Monte Carlo di $\theta = \mathbb{E}[h(X)]$, e sia $\sigma^2 = \operatorname{Var}(h(X))$. Allora:

1. $\mathbb{E}[\hat\theta_n] = \theta$ e $\operatorname{Var}(\hat\theta_n) = \sigma^2 / n$.
2. $\hat\theta_n \to \theta$ quasi certamente per $n \to \infty$.
3. Se $\sigma > 0$, allora per ogni $z > 0$,
$$ \mathbb{P}\Big( |\hat\theta_n - \theta| \le z \frac{\sigma}{\sqrt n} \Big) \to 2\Phi(z) - 1 \quad \text{per } n \to \infty . $$
:::

::: proof
Le variabili $Y_k = h(X_k)$ sono indipendenti con la legge di $h(X)$ (@prop:jd-functions-independent), con media $\theta$ e varianza $\sigma^2$. La parte 1 segue dalla linearità del valore atteso e dal @thm:variance-of-sum per variabili indipendenti: $\operatorname{Var}(\hat\theta_n) = \frac{1}{n^2} \cdot n \sigma^2$. La parte 2 è la legge forte dei grandi numeri (@thm:strong-law) per le $Y_k$. Per la parte 3, la somma standardizzata $Z_n = \sqrt n (\hat\theta_n - \theta) / \sigma$ converge in distribuzione a $\mathcal N(0, 1)$ per il @thm:clt. Poiché $\Phi$ è continua, $\mathbb{P}(-z \le Z_n \le z) \to \Phi(z) - \Phi(-z) = 2\Phi(z) - 1$.
:::

::: lean thm:monte-carlo-error
:::

In pratica $\sigma$ è sconosciuta, e il programma usa $s_n$ al suo posto. L'intervallo $\hat\theta_n \pm 1.96 \, s_n / \sqrt n$ ha allora livello asintotico $0.95$, come dicono la @def:confidence-interval e l'osservazione che la segue.

Dal teorema seguono tre fatti importanti nella pratica.

- L'errore decresce come $1/\sqrt n$. Una cifra decimale esatta in più richiede 100 volte tanti campioni.
- La costante è la deviazione standard $\sigma$ di un singolo campione. Per dimezzare l'errore, si possono prendere quattro volte i campioni, oppure trovare una variabile con la stessa media e metà della deviazione standard.
- La velocità non dipende dalla dimensione. Una somma di Riemann su una griglia con $n$ punti in $d$ dimensioni ha un errore dell'ordine di $n^{-1/d}$ per una funzione regolare, mentre con il metodo Monte Carlo l'errore resta dell'ordine di $n^{-1/2}$.

Le funzioni `MonteCarlo` e `estimate` di `examples/P1/sampling` calcolano la stima e il suo errore standard.

::: example ex:sim-mc-exp (La media di $e^U$)
Stima $\theta = \mathbb{E}[e^U] = \int_0^1 e^u \, du = e - 1 \approx 1.718282$. La varianza di un singolo campione è
$$ \sigma^2 = \mathbb{E}[e^{2U}] - (e - 1)^2 = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.242036 , $$
quindi $\sigma \approx 0.49197$. Il test del pacchetto dà:

| $n$ | stima | errore standard $s_n / \sqrt n$ | $\sigma / \sqrt n$ | errore |
|---:|---:|---:|---:|---:|
| $10^2$ | $1.69760$ | $0.05101$ | $0.04920$ | $-0.02068$ |
| $10^3$ | $1.74727$ | $0.01541$ | $0.01556$ | $0.02899$ |
| $10^4$ | $1.70776$ | $0.00487$ | $0.00492$ | $-0.01053$ |
| $10^5$ | $1.71917$ | $0.00156$ | $0.00156$ | $0.00088$ |
| $10^6$ | $1.71887$ | $0.00049$ | $0.00049$ | $0.00058$ |

L'errore standard segue da vicino $\sigma / \sqrt n$, anche per $n = 100$. Gli errori sono della dimensione dell'errore standard, a volte il doppio, come per $n = 10^3$ e $n = 10^4$: una variabile normale supera $2$ deviazioni standard con probabilità $0.046$.
:::

## Quanti campioni servono

Prima di una simulazione lunga, una simulazione breve dà una stima di $\sigma$. Per raggiungere la semilarghezza $\varepsilon$ di un intervallo al 95%, risolvi $1.96 \, \sigma / \sqrt n = \varepsilon$:
$$ n = \Big( \frac{1.96 \, \sigma}{\varepsilon} \Big)^2 . $$
Per una probabilità $p = 10^{-6}$, $\sigma \approx 10^{-3}$, e un errore relativo del 10% ($\varepsilon = 10^{-7}$) richiede $3.84 \cdot 10^8$ campioni. Gli eventi rari richiedono i metodi della prossima sezione o quelli dell'@exr:sim-importance.

## Variabili antitetiche

La costante $\sigma$ è il bersaglio dei metodi di riduzione della varianza. Il primo usa i numeri uniformi due volte. Se $U$ è uniforme, anche $1 - U$ lo è (@prop:cl-uniform-facts). Quindi $h(U)$ e $h(1 - U)$ hanno la stessa media $\theta$, e anche la loro media
$$ A = \frac{h(U) + h(1 - U)}{2} . $$
I due termini sono dipendenti. Quando $h$ è crescente, un valore grande di $h(U)$ si accompagna a un valore piccolo di $h(1 - U)$, e gli errori si cancellano in parte.

::: proposition prop:sim-antithetic (Coppie antitetiche)
Sia $U$ uniforme su $(0, 1)$, sia $h$ una funzione con $\mathbb{E}[h(U)^2] < \infty$, $\sigma^2 = \operatorname{Var}(h(U))$, e sia $\rho$ la correlazione tra $h(U)$ e $h(1 - U)$. Allora
$$ \operatorname{Var}(A) = \frac{\sigma^2}{2} (1 + \rho) . $$
Se $h$ è monotona, allora $\rho \le 0$, quindi $\operatorname{Var}(A) \le \frac{\sigma^2}{2}$.
:::

::: proof
Le variabili $h(U)$ e $h(1 - U)$ hanno la stessa legge, quindi la stessa varianza $\sigma^2$. Per il @thm:variance-of-sum,
$$ \operatorname{Var}(A) = \frac14 \big( \sigma^2 + \sigma^2 + 2 \rho \sigma^2 \big) = \frac{\sigma^2}{2} (1 + \rho) . $$
La dimostrazione che $\rho \le 0$ per una $h$ monotona è l'@exr:sim-antithetic-monotone.
:::

::: lean prop:sim-antithetic
:::

Una coppia costa due valutazioni di $h$. Il confronto corretto è con la media di due campioni indipendenti, di varianza $\frac{\sigma^2}{2}$. Quindi le coppie antitetiche riducono la varianza del fattore $1 + \rho$, e sono utili esattamente quando $\rho < 0$. Per una funzione $h$ che non è monotona il metodo può essere peggiore: per $h(u) = (u - \frac12)^2$, $h(1 - u) = h(u)$, e $\rho = 1$.

Per $h(u) = e^u$, il prodotto è $h(U) h(1 - U) = e$, una costante. Quindi
$$ \operatorname{Cov}\big(e^U, e^{1-U}\big) = e - (e - 1)^2 \approx -0.234211 , \qquad \rho \approx \frac{-0.234211}{0.242036} \approx -0.968 . $$
La varianza di una coppia è $\frac{0.242036}{2} \cdot 0.0323 \approx 0.00391$, contro $0.121018$ per due campioni indipendenti: un fattore di circa 31.

## Variabili di controllo

Il secondo metodo usa una variabile la cui media è nota. Sia $c(X)$ una variabile di questo tipo, con media nota $\mu_c = \mathbb{E}[c(X)]$. Per ogni numero $b$,
$$ h(X) - b \big( c(X) - \mu_c \big) $$
ha media $\theta$. Per la @prop:jd-covariance-rules la sua varianza è
$$ v(b) = \sigma^2 - 2b \operatorname{Cov}(h, c) + b^2 \operatorname{Var}(c) , $$
dove $h$ e $c$ stanno per $h(X)$ e $c(X)$. Questo polinomio di secondo grado in $b$ è minimo per
$$ b^* = \frac{\operatorname{Cov}(h, c)}{\operatorname{Var}(c)} , \qquad v(b^*) = \sigma^2 \big( 1 - \rho_{hc}^2 \big) , $$ {#eq:sim-control}
dove $\rho_{hc}$ è la correlazione tra $h(X)$ e $c(X)$ (@exr:sim-control-optimal). Una variabile di controllo fortemente correlata con $h$, con segno positivo o negativo, elimina gran parte della varianza. Il programma non conosce $b^*$, e lo stima con la covarianza campionaria e la varianza campionaria. La funzione `Control` del pacchetto lo fa.

Per $h(u) = e^u$ prendi $c(u) = u$, con $\mu_c = \frac12$ e $\operatorname{Var}(c) = \frac1{12}$. Allora $\operatorname{Cov}(e^U, U) = \mathbb{E}[U e^U] - \frac{e - 1}{2} = 1 - \frac{e-1}{2} \approx 0.140859$, quindi $b^* \approx 1.690$ e $\rho_{hc}^2 \approx 0.9837$. La varianza diminuisce del fattore $1 / (1 - 0.9837) \approx 61$.

::: pitfall pit:sim-dependent-error (Un errore standard da campioni dipendenti)
L'errore standard $s_n / \sqrt n$ presuppone campioni indipendenti. I due valori di una coppia antitetica sono dipendenti, quindi il programma deve calcolare l'errore standard dalle $n/2$ medie delle coppie, non dai $n$ valori, come fa la funzione `Antithetic`. Lo stesso vale per gli stati di una catena di Markov nella @sec:sim-metropolis, dove l'errore può essere molte volte più grande di $s_n / \sqrt n$.
:::

::: check chk:sim-monte-carlo
1. Una simulazione di $10^4$ campioni dà $\hat\theta = 3.2$ e $s = 2$. Trova un intervallo al 95%. Quanti campioni servono per una semilarghezza di $0.01$?
2. Stima $\int_0^1 \sqrt{u} \, du$ con coppie antitetiche. La varianza è minore rispetto ai campioni indipendenti? Perché?
3. Per $h(u) = e^u$ il controllo $c(u) = u$ elimina il 98% della varianza. Quale frazione elimina il controllo $c(u) = 1 - u$?
:::
