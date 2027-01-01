---
title: EM per misture gaussiane
source: content/C5-data-analysis/08-mixture-models/04-gmm-gaussian.md
source_hash: "6b7a51ed"
translator: agent
reviewed_by: ""
---

Per una mistura gaussiana il passo E è la formula di Bayes @eq:gmm-responsibility, e anche il passo M ha una forma chiusa.

## Il passo M

Il passo M massimizza l'@eq:gmm-q-mixture per responsabilità $\gamma_{ij}$ fissate, con $\gamma_{ij} \ge 0$ e $\sum_j \gamma_{ij} = 1$, e $N_j = \sum_i \gamma_{ij}$, per cui $N_1 + \dots + N_k = n$.

::: theorem thm:gmm-m-step (Il passo M di una mistura gaussiana)
Sia $N_j > 0$ per ogni $j$, e poni
$$ \hat\pi_j = \frac{N_j}{n} , \qquad \hat\mu_j = \frac{1}{N_j} \sum_{i=1}^{n} \gamma_{ij} x_i , \qquad \hat\Sigma_j = \frac{1}{N_j} \sum_{i=1}^{n} \gamma_{ij} (x_i - \hat\mu_j)(x_i - \hat\mu_j)^{\mathsf T} . $$ {#eq:gmm-m-step}
Se ogni $\hat\Sigma_j$ è definita positiva, allora $\hat\theta$ è l'unico punto di massimo dell'@eq:gmm-q-mixture.
:::

::: proof
La funzione @eq:gmm-q-mixture è una somma di $\sum_j N_j \log \pi_j$, che dipende solo dai pesi, e di un termine $Q_j(\mu_j, \Sigma_j) = \sum_i \gamma_{ij} \log f(x_i; \mu_j, \Sigma_j)$ per ciascuna componente. Tutte e tre le parti usano la disuguaglianza $\log u \le u - 1$ per $u > 0$, con uguaglianza solo per $u = 1$.

Pesi. Siano $\pi_1, \dots, \pi_k > 0$ con somma 1. Allora
$$ \sum_j N_j \log \pi_j - \sum_j N_j \log \hat\pi_j = \sum_j N_j \log \frac{\pi_j}{\hat\pi_j} \le \sum_j N_j \Big( \frac{\pi_j}{\hat\pi_j} - 1 \Big) = n \sum_j \pi_j - n = 0 , $$
poiché $N_j / \hat\pi_j = n$. L'uguaglianza richiede $\pi_j = \hat\pi_j$ per ogni $j$.

Medie. Fissa $j$ e una $\Sigma$ definita positiva, e poni $A = \Sigma^{-1}$. Poiché $\sum_i \gamma_{ij} (x_i - \hat\mu_j) = 0$, sviluppando $x_i - \mu = (x_i - \hat\mu_j) + (\hat\mu_j - \mu)$ si ottiene
$$ \sum_i \gamma_{ij} (x_i - \mu)^{\mathsf T} A (x_i - \mu) = \sum_i \gamma_{ij} (x_i - \hat\mu_j)^{\mathsf T} A (x_i - \hat\mu_j) + N_j (\hat\mu_j - \mu)^{\mathsf T} A (\hat\mu_j - \mu) . $$
L'ultimo termine è positivo a meno che $\mu = \hat\mu_j$. Quindi per ogni $\Sigma$, $Q_j(\mu, \Sigma)$ è massima in $\mu = \hat\mu_j$.

Covarianze. Per $\mu = \hat\mu_j$, poni $S = \hat\Sigma_j$. La forma quadratica è una [[trace|traccia]], $\sum_i \gamma_{ij} (x_i - \hat\mu_j)^{\mathsf T} \Sigma^{-1} (x_i - \hat\mu_j) = N_j \operatorname{tr}(\Sigma^{-1} S)$, quindi
$$ Q_j(\hat\mu_j, \Sigma) = -\frac{N_j}{2} \big( g(\Sigma) + p \log(2\pi) \big) , \qquad g(\Sigma) = \log\det\Sigma + \operatorname{tr}(\Sigma^{-1} S) . $$
Mostriamo che $g(\Sigma) > g(S)$ per $\Sigma \ne S$. Sia $B = S^{1/2} \Sigma^{-1} S^{1/2}$, una matrice simmetrica definita positiva con autovalori $\lambda_1, \dots, \lambda_p > 0$. Allora $\operatorname{tr} B = \operatorname{tr}(\Sigma^{-1} S)$ e $\det B = \det S / \det \Sigma$, quindi
$$ g(\Sigma) - g(S) = \operatorname{tr} B - \log\det B - p = \sum_{l=1}^{p} (\lambda_l - \log \lambda_l - 1) \ge 0 . $$
L'uguaglianza richiede $\lambda_l = 1$ per ogni $l$, cioè $B = I$, cioè $\Sigma = S$.
:::

::: lean thm:gmm-m-step
:::

Quando ogni $\gamma_{ij}$ vale 0 o 1, il passo M dà la media campionaria e la [[sample-covariance|covarianza campionaria]] di ciascun cluster, con divisore $N_j$.

Una componente su meno di $p + 1$ punti distinti ha una $\hat\Sigma_j$ singolare. La soglia minima risolve il problema: dopo il passo M si scrive $\hat\Sigma_j = U \Lambda U^{\mathsf T}$ e si sostituisce ogni autovalore inferiore a $\varepsilon$ con $\varepsilon$. L'@exr:gmm-m-step-calculus mostra inoltre che questa matrice massimizza $Q_j$ sulle covarianze con tutti gli autovalori almeno $\varepsilon$, quindi il @thm:gmm-em-ascent resta valido.

## L'algoritmo

Le densità possono essere così piccole che il computer le arrotonda a 0, quindi il passo E usa $a_{ij} = \log \pi_j + \log f(x_i; \mu_j, \Sigma_j)$ a partire dal [[cholesky-factorization|fattore di Cholesky]] di $\Sigma_j$, il [[log-sum-exp|log-sum-exp]] $\ell_i = \log \sum_j e^{a_{ij}}$ raccogliendo prima il più grande $a_{ij}$, e $\gamma_{ij} = e^{a_{ij} - \ell_i}$.

::: algorithm alg:gmm-em (EM per una mistura gaussiana)
1. in ingresso i punti $x_1, \dots, x_n$, una condizione iniziale $\theta_0$, la soglia minima $\varepsilon$, una tolleranza $\tau$ e un limite $T$ sul numero di passi
2. passo E: calcola $\gamma_{ij}$ e $\ell_0 = \ell(\theta_0)$ da $\theta_0$ con log-sum-exp
3. per $t = 1, \dots, T$:
4. | passo M: calcola $\hat\pi_j$, $\hat\mu_j$ e $\hat\Sigma_j$ con @eq:gmm-m-step, e sostituisci ogni autovalore di ogni $\hat\Sigma_j$ inferiore a $\varepsilon$ con $\varepsilon$
5. | passo E: calcola $\gamma_{ij}$ e $\ell_t = \ell(\hat\theta)$ dai nuovi parametri $\hat\theta$ con log-sum-exp
6. | se $\ell_t - \ell_{t-1} < \tau$: restituisci $\hat\theta$ e $\gamma$
7. restituisci $\hat\theta$ e $\gamma$
:::

Il ciclo del programma Go:

```go file=examples/C5/mixture/mixture.go region=gmm-em
m := m0
gamma, ll := EStep(X, m)
trace := []float64{ll}
for t := 1; t <= iters; t++ {
    m = MStep(X, gamma, floor) // the M step
    gamma, ll = EStep(X, m)    // the E step, which also gives the log-likelihood
    trace = append(trace, ll)
    if ll-trace[t-1] < tol {
        return m, trace, t
    }
}
```

Ogni passo costa $O(nkp^2 + kp^3)$ operazioni. Il pacchetto parte con le medie dall'inizializzazione k-means++ (@alg:kmc-plusplus), ogni covarianza uguale alla covarianza di tutti i dati, e pesi uguali.

## Old Faithful in due dimensioni

Le 221 eruzioni con durata misurata danno i punti $x_i \in \mathbb{R}^2$: l'attesa prima dell'eruzione e la sua durata, in minuti.

La @fig:gmm-steps segue un'esecuzione con $k = 2$ a partire dalle medie $(50, 5.45)$ e $(70, 3.70)$.

::: figure fig:gmm-steps {fig=c5-gmm-steps width=0.95}
EM con $k = 2$ sulle 221 eruzioni misurate dell'Old Faithful, attesa in funzione della durata in minuti. I quattro riquadri mostrano l'inizializzazione e l'adattamento dopo 3, 10 e 21 passi, con $\ell = -1262.39$, $-1108.49$, $-1054.88$ e $-1046.39$. Ogni ellisse è l'insieme dei punti alla distanza di Mahalanobis 2 dalla media di una componente, rispetto alla sua covarianza. I due colori mostrano i cluster rigidi dell'adattamento in ogni riquadro. Le ellissi iniziali escono dal riquadro.
:::

Le componenti adattate sono
$$ \pi_1 = 0.3706 , \quad \mu_1 = (83.98, 1.97) , \qquad \pi_2 = 0.6294 , \quad \mu_2 = (65.20, 4.38) . $$
La prima componente raccoglie le eruzioni brevi, dopo attese lunghe. La seconda raccoglie le eruzioni lunghe, dopo attese di qualsiasi durata.

Nella @fig:gmm-responsibilities nessun punto ha una responsabilità tra 0.1 e 0.9, e i cluster rigidi contengono 82 e 139 eruzioni. Per le attese sulla retta, 19 su 299 punti erano incerti: la durata separa i due tipi.

::: figure fig:gmm-responsibilities {fig=c5-gmm-responsibilities width=0.95}
Due adattamenti con $k = 2$ componenti alle 221 eruzioni misurate, con le ellissi di distanza di Mahalanobis 2. Ogni punto è colorato in base alla sua responsabilità rispetto alla prima componente, quella con il tempo di attesa medio più lungo. Nel primo riquadro: la migliore di 20 esecuzioni, con $\ell = -1046.39$. Nel secondo riquadro: un massimo locale con $\ell = -1094.62$, raggiunto da 7 delle 20 esecuzioni. Divide le eruzioni in base al tempo di attesa, con le medie $(82.01, 2.85)$ e $(55.63, 4.55)$.
:::

::: check chk:gmm-gaussian
1. Tre punti sulla retta hanno responsabilità 1, 0.5 e 0 per la componente 1 e valori 0, 2 e 4. Quanto valgono $N_1$ e $\hat\mu_1$?
2. Perché il passo E calcola $\log \sum_j e^{a_{ij}}$ raccogliendo prima il più grande $a_{ij}$?
3. Nella dimostrazione del @thm:gmm-m-step, quale matrice ha tutti gli autovalori uguali a 1 nel punto di massimo?
:::
