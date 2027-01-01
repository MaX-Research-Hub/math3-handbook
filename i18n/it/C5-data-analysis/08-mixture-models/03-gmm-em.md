---
title: L'algoritmo EM
source: content/C5-data-analysis/08-mixture-models/03-gmm-em.md
source_hash: "53f1c0a7"
translator: agent
reviewed_by: ""
---

L'algoritmo EM funziona per qualsiasi modello con una variabile latente, quindi lo enunciamo in forma generale. Indichiamo con $x$ tutti i dati osservati e con $z$ tutte le variabili latenti, con valori in un insieme finito $\mathcal{Z}$. Il modello fornisce una densità congiunta $f(x, z; \theta)$, e supponiamo che $f(x, z; \theta) > 0$ per ogni $z$ e ogni $\theta$. Per una mistura questa condizione vale quando tutti i pesi $\pi_j$ sono positivi, e così supponiamo. I dati hanno densità
$$ f(x; \theta) = \sum_{z \in \mathcal{Z}} f(x, z; \theta) , $$
e la log-verosimiglianza è $\ell(\theta) = \log f(x; \theta)$. La [[conditional-density|legge condizionale]] di $z$ noti i dati è $f(z \mid x; \theta) = f(x, z; \theta) / f(x; \theta)$.

## La log-verosimiglianza completa

::: definition def:gmm-complete-likelihood (Log-verosimiglianza completa)
La **verosimiglianza completa** è $f(x, z; \theta)$, la verosimiglianza che useremmo se $z$ fosse osservato, e il suo logaritmo $\ell_c(\theta; z) = \log f(x, z; \theta)$ è la log-verosimiglianza completa.
:::

::: lean def:gmm-complete-likelihood
:::

Per un campione $x_1, \dots, x_n$ da una mistura gaussiana, $z = (z_1, \dots, z_n)$ contiene le etichette, quindi $\mathcal{Z}$ ha $k^n$ elementi. Le coppie $(x_i, z_i)$ sono indipendenti, perciò
$$ \ell_c(\theta; z) = \sum_{i=1}^{n} \sum_{j=1}^{k} [z_i = j] \big( \log \pi_j + \log f(x_i; \mu_j, \Sigma_j) \big) , $$ {#eq:gmm-complete}
dove $[z_i = j]$ vale 1 quando $z_i = j$ e 0 altrimenti. Si scompone in un problema per i pesi e uno per ciascuna componente: è il primo problema facile della @sec:gmm-opening. La legge condizionale di $z$ dato $x$ è un prodotto sui punti, con fattori $P(z_i = j \mid x_i) = \gamma_{ij}$ della @def:gmm-responsibility.

## Valore atteso e massimizzazione

Non osserviamo $z$, quindi sostituiamo $\ell_c$ con il suo [[conditional-expectation|valore atteso condizionato]] ai dati, calcolato con un'ipotesi corrente $\theta'$.

::: definition def:gmm-em (L'algoritmo EM)
Per due parametri $\theta$ e $\theta'$, sia
$$ Q(\theta \mid \theta') = \sum_{z \in \mathcal{Z}} f(z \mid x; \theta') \, \log f(x, z; \theta) . $$ {#eq:gmm-q}
L'**algoritmo EM** parte da $\theta_0$ e ripete due passi per $t = 0, 1, 2, \dots$. Il passo E calcola la funzione $Q(\cdot \mid \theta_t)$. Il passo M pone $\theta_{t+1}$ in un punto di massimo di $Q(\theta \mid \theta_t)$ rispetto a $\theta$. Un algoritmo EM generalizzato richiede solo $Q(\theta_{t+1} \mid \theta_t) \ge Q(\theta_t \mid \theta_t)$.
:::

::: lean def:gmm-em
:::

Per una mistura gaussiana, $[z_i = j]$ ha valore atteso condizionato $\gamma_{ij}$, quindi dall'@eq:gmm-complete si ottiene
$$ Q(\theta \mid \theta') = \sum_{i=1}^{n} \sum_{j=1}^{k} \gamma_{ij}(\theta') \big( \log \pi_j + \log f(x_i; \mu_j, \Sigma_j) \big) . $$ {#eq:gmm-q-mixture}
Il passo E calcola le $nk$ responsabilità $\gamma_{ij}(\theta_t)$, e il passo M adatta ciascuna componente contando il punto $i$ con peso $\gamma_{ij}$.

## Ogni passo aumenta la verosimiglianza

::: theorem thm:gmm-em-ascent (L'algoritmo EM non diminuisce la verosimiglianza)
Sia $\theta_{t+1}$ tale che $Q(\theta_{t+1} \mid \theta_t) \ge Q(\theta_t \mid \theta_t)$. Allora
$$ \ell(\theta_{t+1}) - \ell(\theta_t) \ge Q(\theta_{t+1} \mid \theta_t) - Q(\theta_t \mid \theta_t) \ge 0 . $$
L'uguaglianza nella prima disuguaglianza richiede $f(\cdot \mid x; \theta_{t+1}) = f(\cdot \mid x; \theta_t)$.
:::

::: proof
Per ogni $\theta$ e $z$, $\log f(x, z; \theta) = \ell(\theta) + \log f(z \mid x; \theta)$. Moltiplica per $f(z \mid x; \theta_t)$ e somma su $z$. I pesi hanno somma 1, quindi
$$ Q(\theta \mid \theta_t) = \ell(\theta) + H(\theta \mid \theta_t) , \qquad H(\theta \mid \theta_t) = \sum_{z \in \mathcal{Z}} f(z \mid x; \theta_t) \log f(z \mid x; \theta) . $$
Sottrai questa identità valutata in $\theta = \theta_t$ da quella valutata in $\theta = \theta_{t+1}$:
$$ \ell(\theta_{t+1}) - \ell(\theta_t) = \big( Q(\theta_{t+1} \mid \theta_t) - Q(\theta_t \mid \theta_t) \big) + \big( H(\theta_t \mid \theta_t) - H(\theta_{t+1} \mid \theta_t) \big) . $$
L'ultima parentesi è $\sum_z f(z \mid x; \theta_t) \log \frac{f(z \mid x; \theta_t)}{f(z \mid x; \theta_{t+1})}$, la [[kullback-leibler-divergence|divergenza di Kullback-Leibler]] $D\big( f(\cdot \mid x; \theta_t) \,\|\, f(\cdot \mid x; \theta_{t+1}) \big)$ della @def:mle-kl. La disuguaglianza di Gibbs (@thm:mle-gibbs) dice che è almeno 0, con uguaglianza solo quando le due leggi condizionali sono uguali.
:::

::: lean thm:gmm-em-ascent
:::

Quindi $\ell(\theta_t)$ non diminuisce mai, e converge quando $\ell$ è limitata superiormente, come con la soglia minima del @thm:gmm-unbounded.

## Il limite inferiore dell'evidenza

Sia $q$ una qualsiasi funzione di massa su $\mathcal{Z}$ con $q(z) > 0$ per ogni $z$.

::: definition def:gmm-elbo (Limite inferiore dell'evidenza)
Il **limite inferiore dell'evidenza**, o **ELBO**, di $q$ e $\theta$ è
$$ F(q, \theta) = \sum_{z \in \mathcal{Z}} q(z) \log \frac{f(x, z; \theta)}{q(z)} . $$ {#eq:gmm-elbo}
:::

::: lean def:gmm-elbo
:::

In statistica bayesiana $f(x; \theta)$ è l'evidenza per il modello.

::: proposition prop:gmm-elbo (L'ELBO è una minorazione)
Per ogni $q$ e $\theta$, $F(q, \theta) \le \ell(\theta)$, con uguaglianza se e solo se $q = f(\cdot \mid x; \theta)$.
:::

::: proof
Per ogni $z$, $f(x, z; \theta) = f(x; \theta) f(z \mid x; \theta)$, quindi
$$ \log \frac{f(x, z; \theta)}{q(z)} = \ell(\theta) - \log \frac{q(z)}{f(z \mid x; \theta)} . $$
Moltiplica per $q(z)$ e somma su $z$. I valori $q(z)$ hanno somma 1, quindi $\ell(\theta) - F(q, \theta) = D\big( q \,\|\, f(\cdot \mid x; \theta) \big)$, la divergenza della @def:mle-kl. La disuguaglianza di Gibbs (@thm:mle-gibbs) dice che è almeno 0, con uguaglianza se e solo se $q = f(\cdot \mid x; \theta)$, poiché $q(z) > 0$ per ogni $z$.
:::

::: lean prop:gmm-elbo
:::

L'@exr:gmm-elbo-kl fornisce una seconda dimostrazione della disuguaglianza, con la disuguaglianza di Jensen.

::: proposition prop:gmm-coordinate-ascent (L'algoritmo EM è un'ascesa per coordinate sull'ELBO)
1. Per $\theta$ fisso, il valore massimo di $F(q, \theta)$ rispetto a $q$ è $\ell(\theta)$, raggiunto in $q = f(\cdot \mid x; \theta)$.
2. Per $q_t = f(\cdot \mid x; \theta_t)$, $F(q_t, \theta) = Q(\theta \mid \theta_t) + c_t$, dove $c_t$ non dipende da $\theta$.
3. Quindi il passo E massimizza $F$ rispetto a $q$ con $\theta = \theta_t$, il passo M massimizza $F$ rispetto a $\theta$ con $q = q_t$, e $\ell(\theta_{t+1}) \ge F(q_t, \theta_{t+1}) \ge F(q_t, \theta_t) = \ell(\theta_t)$.
:::

::: proof
La parte 1 è la @prop:gmm-elbo. Per la parte 2, scomponi il logaritmo nell'@eq:gmm-elbo:
$$ F(q_t, \theta) = \sum_z q_t(z) \log f(x, z; \theta) - \sum_z q_t(z) \log q_t(z) , $$
e la prima somma è $Q(\theta \mid \theta_t)$ per l'@eq:gmm-q. Nella parte 3, la prima disuguaglianza è la @prop:gmm-elbo, la seconda vale perché $\theta_{t+1}$ massimizza $Q(\cdot \mid \theta_t)$ e quindi $F(q_t, \cdot)$ per la parte 2, e l'uguaglianza è la parte 1.
:::

::: lean prop:gmm-coordinate-ascent
:::

Questa è un'[[coordinate-descent|ascesa per coordinate]] su $F$ (@fig:gmm-elbo), con i due blocchi $q$ e $\theta$, ed è il punto di vista di Neal e Hinton [@neal1998]. La parte 3 è una seconda dimostrazione del @thm:gmm-em-ascent.

::: figure fig:gmm-elbo {fig=c5-gmm-elbo width=0.85}
EM sui 299 tempi di attesa con $k = 2$, iniziato con i pesi $\frac12$, le medie 84 e 50 ed entrambe le varianze 192.30. La curva continua è $\ell$ in funzione della seconda media $\mu_2$ con gli altri parametri fissi. La curva tratteggiata è $F(q_0, \theta)$ lungo la stessa retta, dove $q_0$ sono le responsabilità all'avvio. Sta sotto $\ell$ e la tocca in $\mu_2 = 50$, dove $\ell = -1268.08$. Il suo massimo si trova in $\mu_2 = 58.81$, dove $\ell = -1232.45$.
:::

::: check chk:gmm-em
1. Per una mistura con $n = 299$ e $k = 2$, quanti elementi ha $\mathcal{Z}$ e quante responsabilità calcola il passo E?
2. Quale disuguaglianza di P2 dimostra il @thm:gmm-em-ascent?
3. Se $q$ è la legge condizionale di $z$ dato $x$ per $\theta_t$, quanto vale $F(q, \theta_t)$?
:::
