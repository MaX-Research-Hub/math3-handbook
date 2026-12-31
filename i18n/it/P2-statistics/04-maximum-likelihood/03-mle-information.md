---
title: Punteggio e informazione
source: content/P2-statistics/04-maximum-likelihood/03-mle-information.md
source_hash: "893ba4af"
translator: agent
reviewed_by: ""
---

L'MLE è dove la pendenza della log-verosimiglianza è 0. Prima dell'osservazione, quella pendenza è una funzione aleatoria di $\theta$. Questa sezione ne studia la legge nel valore vero. La sua media è 0 e la sua varianza, l'informazione di Fisher, misura quanto un'osservazione ci dice su $\theta$.

In questa sezione e nelle tre successive, il parametro è un numero reale in un intervallo aperto $\Theta$. Supponi condizioni di regolarità: l'insieme $\{x : f(x; \theta) > 0\}$ non dipende da $\theta$, la funzione $\theta \mapsto f(x; \theta)$ è due volte derivabile con derivata continua per ogni $x$, e possiamo derivare $\int f(x; \theta) \, dx$ due volte sotto il segno di integrale (@lem:tech-differentiate-under). Per le funzioni di massa gli integrali sono somme. Il modello uniforme su $(0, \theta)$ non soddisfa la prima condizione.

## Il punteggio

::: definition def:mle-score (Punteggio)
Il **punteggio** di un campione è la derivata della log-verosimiglianza,
$$ S_n(\theta) = \ell_n'(\theta) = \sum_{i=1}^n \frac{\partial}{\partial\theta} \ln f(x_i; \theta) . $$
Scrivi $S(\theta; x) = \frac{\partial}{\partial\theta} \ln f(x; \theta)$ per il punteggio di un'osservazione.
:::

::: lean def:mle-score
:::

::: example ex:mle-poisson-score
Per i conteggi di Poisson, $\ln f(x; \lambda) = x \ln\lambda - \lambda - \ln x!$, quindi $S(\lambda; x) = \frac{x}{\lambda} - 1$ e $S_n(\lambda) = \frac{T}{\lambda} - n$ con $T = \sum_i x_i$. La @fig:mle-score mostra $S_{20}$ per cinque campioni simulati di dimensione 20 dalla legge con $\lambda = 3$. Ogni curva decresce e attraversa 0 nella propria media campionaria $\frac{T}{20}$: in 3.35, 2.6, 3.25, 2.8 e 3.3. Nel valore vero $\lambda = 3$ i cinque punteggi stanno attorno a 0.
:::

::: figure fig:mle-score {fig=p2-mle-score width=1}
Il punteggio $S(\lambda) = \frac{T}{\lambda} - 20$ di cinque campioni di Poisson simulati di dimensione 20 con media 3. Ogni curva attraversa 0 nella propria media campionaria, l'MLE. Nel valore vero $\lambda = 3$ i punteggi stanno attorno a 0.
:::

::: proposition prop:mle-score-mean-zero (Il punteggio ha media 0)
Sotto le condizioni di regolarità, $E_\theta S(\theta; X) = 0$ per ogni $\theta \in \Theta$.
:::

::: proof
Sull'insieme dove $f > 0$, $S(\theta; x) f(x; \theta) = \frac{\partial}{\partial\theta} f(x; \theta)$. Quindi
$$ E_\theta S(\theta; X) = \int \frac{\partial}{\partial\theta} f(x; \theta) \, dx = \frac{d}{d\theta} \int f(x; \theta) \, dx = \frac{d}{d\theta} 1 = 0 , $$
dove scambiamo derivata e integrale per le condizioni di regolarità.
:::

::: lean prop:mle-score-mean-zero
:::

Nell'esempio di Poisson, $E_\lambda S(\lambda; X) = \frac{E X}{\lambda} - 1 = 0$. La media è 0 solo nel valore vero. Sotto $P_3$ il punteggio in $\lambda = 2.5$ ha media $\frac{3}{2.5} - 1 = 0.2$ per osservazione.

## Informazione di Fisher

::: definition def:mle-fisher-information (Informazione di Fisher)
L'**informazione di Fisher** di un'osservazione è
$$ I(\theta) = E_\theta \big[ S(\theta; X)^2 \big] = \operatorname{Var}_\theta S(\theta; X) . $$
L'informazione di un campione $X_1, \dots, X_n$ è $I_n(\theta) = \operatorname{Var}_\theta S_n(\theta)$.
:::

::: lean def:mle-fisher-information
:::

Le due forme coincidono per la @prop:mle-score-mean-zero. Un'informazione grande significa che il punteggio cambia molto con i dati. Allora la pendenza di $\ell_n$ in $\theta$ è un segnale sensibile e i dati distinguono bene $\theta$ dai valori vicini. Il teorema successivo dà una seconda formula, spesso più facile da calcolare, che lega l'informazione alla curvatura di $\ell$.

::: theorem thm:mle-information-identity (Identità dell'informazione)
Sotto le condizioni di regolarità,
$$ I(\theta) = -E_\theta \Big[ \frac{\partial^2}{\partial\theta^2} \ln f(X; \theta) \Big] . $$
:::

::: proof
Scrivi $f'$ e $f''$ per le derivate di $f(x; \theta)$ in $\theta$. Dove $f > 0$,
$$ \frac{\partial^2}{\partial\theta^2} \ln f = \frac{\partial}{\partial\theta} \frac{f'}{f} = \frac{f''}{f} - \Big(\frac{f'}{f}\Big)^2 = \frac{f''}{f} - S^2 . $$
Prendi la media sotto $P_\theta$. Il primo termine ha media $\int f''(x; \theta) \, dx = \frac{d^2}{d\theta^2} \int f(x; \theta) \, dx = 0$, per il secondo scambio di derivata e integrale. Quindi $E_\theta \frac{\partial^2}{\partial\theta^2} \ln f = -E_\theta S^2 = -I(\theta)$.
:::

::: lean thm:mle-information-identity
:::

::: example ex:mle-information-examples
Per una prova di Bernoulli, $\ln f(x; p) = x \ln p + (1 - x) \ln(1 - p)$, la cui derivata seconda è $-\frac{x}{p^2} - \frac{1-x}{(1-p)^2}$. La sua media è $-\frac1p - \frac{1}{1-p}$, quindi $I(p) = \frac{1}{p(1-p)}$. Per la legge di Poisson, la derivata seconda è $-\frac{x}{\lambda^2}$, quindi $I(\lambda) = \frac{1}{\lambda}$. Per $\mathcal N(\mu, \sigma^2)$ con $\sigma$ noto, la derivata seconda in $\mu$ è la costante $-\frac{1}{\sigma^2}$, quindi $I(\mu) = \frac{1}{\sigma^2}$. In ogni caso l'informazione è l'inverso della varianza di un'osservazione, una coincidenza di questi tre modelli che la sezione successiva spiega.
:::

::: proposition prop:mle-information-additive (L'informazione si somma)
Per un campione i.i.d., $I_n(\theta) = n \, I(\theta)$.
:::

::: proof
$S_n(\theta) = \sum_i S(\theta; X_i)$ è una somma di termini indipendenti, quindi la sua varianza è la somma delle varianze, per il @thm:variance-of-sum.
:::

::: lean prop:mle-information-additive
:::

## Informazione e curvatura

L'identità dell'informazione dice che $I_n(\theta)$ è la curvatura media $-E_\theta \ell_n''(\theta)$. Per i dati osservati, la curvatura $-\ell_n''(\hat\theta)$ nel massimo misura quanto è acuto il picco. La @fig:mle-information confronta due campioni di Bernoulli di 40 prove. Con 4 successi, $\hat p = 0.1$ e la curvatura è $\frac{40}{0.1 \cdot 0.9} \approx 444$. Con 20 successi, $\hat p = 0.5$ e la curvatura è $\frac{40}{0.25} = 160$. Il primo picco è più acuto. Vicino agli estremi di $[0, 1]$ una prova dà più informazione, poiché lì $p(1-p)$, la varianza di una prova, è piccola.

::: figure fig:mle-information {fig=p2-mle-information width=1}
Due log-verosimiglianze di Bernoulli con $n = 40$, ognuna traslata in modo che il massimo sia 0. Con 4 successi il picco in $\hat p = 0.1$ ha curvatura 444; con 20 successi il picco in $0.5$ ha curvatura 160. Le curve tratteggiate sono le parabole con queste curvature.
:::

Un cambiamento di parametro cambia l'informazione. Se $\theta = h(\psi)$ con $h$ derivabile, la regola della catena dà il punteggio $S(h(\psi); x) \, h'(\psi)$ nel parametro $\psi$, quindi
$$ I^{(\psi)}(\psi) = I(h(\psi)) \, h'(\psi)^2 . $$
Per il modello di Bernoulli nel parametro naturale $\eta = \ln\frac{p}{1-p}$, $p = \frac{e^\eta}{1 + e^\eta}$ ha $\frac{dp}{d\eta} = p(1-p)$, e $I^{(\eta)} = \frac{p^2(1-p)^2}{p(1-p)} = p(1-p)$.

## Più parametri

Per un parametro $\theta = (\theta_1, \dots, \theta_k)$ in un insieme aperto di $\mathbb R^k$, il punteggio è il gradiente $\nabla_\theta \ln f(x; \theta)$, un vettore di media 0. L'informazione di Fisher è la matrice $k \times k$
$$ I(\theta)_{jl} = E_\theta \Big[ \frac{\partial \ln f}{\partial\theta_j} \, \frac{\partial \ln f}{\partial\theta_l} \Big] = -E_\theta \Big[ \frac{\partial^2 \ln f}{\partial\theta_j \, \partial\theta_l} \Big] , $$
la matrice di covarianza del punteggio. Le dimostrazioni sono quelle della @prop:mle-score-mean-zero e del @thm:mle-information-identity, applicate a ogni derivata parziale. Per $\mathcal N(\mu, \sigma^2)$ nelle coordinate $(\mu, \sigma^2)$, le derivate seconde di $\ln f = -\frac12 \ln \sigma^2 - \frac{(x - \mu)^2}{2\sigma^2} + c$ danno
$$ I(\mu, \sigma^2) = \begin{pmatrix} 1/\sigma^2 & 0 \\ 0 & 1/(2\sigma^4) \end{pmatrix} . $$
Lo zero fuori dalla diagonale dice che, al primo ordine, i dati informano separatamente su $\mu$ e su $\sigma^2$.

::: check chk:mle-information
1. Trova il punteggio e l'informazione di un'osservazione della legge esponenziale di parametro $\lambda$.
2. Per la legge di Poisson, calcola $I(\lambda)$ direttamente da $E S^2$ e confronta con l'@ex:mle-information-examples.
3. Qual è l'informazione su $p$ in 40 prove di Bernoulli quando $p = 0.1$?
:::
