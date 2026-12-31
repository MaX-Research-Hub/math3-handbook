---
title: Rao-Blackwell e Lehmann-Scheffé
source: content/P2-statistics/03-point-estimation/07-pest-rao-blackwell.md
source_hash: "facbcd51"
translator: agent
reviewed_by: ""
---

Un servizio di assistenza riceve chiamate in modo casuale, e il numero di chiamate in minuti diversi è indipendente con legge $\operatorname{Poisson}(\lambda)$. Tom vuole la probabilità che un minuto passi senza chiamate, $g(\lambda) = P_\lambda(X = 0) = e^{-\lambda}$. Ha a disposizione i conteggi $X_1, \dots, X_n$ di $n$ minuti. Uno stimatore grezzo non distorto guarda solo il primo minuto:
$$ \delta = 1\{X_1 = 0\} , \qquad E_\lambda \delta = P_\lambda(X_1 = 0) = e^{-\lambda} . $$
È non distorto, ma assume solo i valori 0 e 1 e ignora $n - 1$ minuti di dati. La sua varianza è $e^{-\lambda}(1 - e^{-\lambda})$, che non diminuisce al crescere di $n$.

## Condizionamento rispetto a una statistica sufficiente

Sia $T$ sufficiente per $\theta$ e sia $\delta$ uno stimatore di $g(\theta)$ con $E_\theta \delta^2 < \infty$. Poni
$$ \delta^*(T) = E_\theta(\delta \mid T) . $$
In generale un [[conditional-expectation|valore atteso condizionato]] rispetto a $P_\theta$ dipende da $\theta$. Qui non è così, perché la legge condizionata dei dati dato $T$ è la stessa per ogni $\theta$ (@def:pest-sufficient). Quindi $\delta^*$ è una funzione dei dati soltanto: è uno stimatore.

::: theorem thm:pest-rao-blackwell (Teorema di Rao-Blackwell)
Sia $T$ una statistica sufficiente, sia $\delta$ uno stimatore di $g(\theta)$ con $E_\theta \delta^2 < \infty$ per ogni $\theta$, e sia $\delta^* = E(\delta \mid T)$. Allora per ogni $\theta$:

1. $E_\theta \delta^* = E_\theta \delta$, quindi $\delta^*$ ha la stessa distorsione di $\delta$;
2. $\operatorname{MSE}_{\delta^*}(\theta) = \operatorname{MSE}_\delta(\theta) - E_\theta \operatorname{Var}_\theta(\delta \mid T) \le \operatorname{MSE}_\delta(\theta)$;
3. l'uguaglianza nella parte 2 vale solo se $\delta = \delta^*$ con probabilità 1 rispetto a $P_\theta$.
:::

::: proof
Fissa $\theta$. La regola della torre (@thm:tower-rule) dà $E_\theta \delta^* = E_\theta E_\theta(\delta \mid T) = E_\theta \delta$, che è la parte 1. Per la formula della varianza condizionata (@thm:total-variance),
$$ \operatorname{Var}_\theta \delta = E_\theta \operatorname{Var}_\theta(\delta \mid T) + \operatorname{Var}_\theta E_\theta(\delta \mid T) = E_\theta \operatorname{Var}_\theta(\delta \mid T) + \operatorname{Var}_\theta \delta^* . $$
Poiché $\delta$ e $\delta^*$ hanno la stessa distorsione, il @thm:pest-bias-variance trasforma questa identità tra varianze nell'identità tra errori quadratici medi della parte 2. Il termine $\operatorname{Var}_\theta(\delta \mid T) = E_\theta\big( (\delta - \delta^*)^2 \mid T \big)$ non è negativo (@def:conditional-variance), quindi la disuguaglianza vale. L'uguaglianza significa $E_\theta(\delta - \delta^*)^2 = 0$, quindi $\delta = \delta^*$ con probabilità 1.
:::

::: lean thm:pest-rao-blackwell
:::

Questo è il **teorema di Rao-Blackwell**, dal nome di C. R. Rao (1945) e David Blackwell (1947).

::: example ex:pest-poisson-rao-blackwell
Nel modello di Poisson, $T = X_1 + \dots + X_n$ è sufficiente (@ex:pest-poisson-sufficient). Dato $T = t$, i conteggi si distribuiscono sugli $n$ minuti come $t$ palline lanciate a caso in $n$ scatole. Quindi $X_1$ dato $T = t$ ha legge $\operatorname{Bin}(t, \frac1n)$ (@def:binomial), e
$$ \delta^*(t) = P(X_1 = 0 \mid T = t) = \Big( 1 - \frac1n \Big)^t . $$
Lo stimatore migliorato è $(1 - \frac1n)^T$. Con $s = 1 - \frac1n$ e $T \sim \operatorname{Poisson}(n\lambda)$, la formula $E s^T = e^{n\lambda(s - 1)}$ dà $E_\lambda \delta^* = e^{-\lambda}$, come promette il teorema, e
$$ E_\lambda (\delta^*)^2 = E_\lambda \big( s^2 \big)^T = e^{n\lambda(s^2 - 1)} = e^{-2\lambda + \lambda/n} , \qquad \operatorname{Var}_\lambda \delta^* = e^{-2\lambda} \big( e^{\lambda/n} - 1 \big) . $$
Con $n = 10$ e $\lambda = 1$, lo stimatore grezzo ha varianza $e^{-1}(1 - e^{-1}) \approx 0.2325$, mentre quello migliorato ha $e^{-2}(e^{0.1} - 1) \approx 0.01423$, circa 16 volte più piccola. La @fig:pest-rao-blackwell mostra le due leggi campionarie. Per $n \to \infty$, $n \operatorname{Var}_\lambda \delta^* \to \lambda e^{-2\lambda}$, quindi l'errore decresce come $\frac{1}{\sqrt n}$.
:::

::: figure fig:pest-rao-blackwell {fig=p2-pest-rao-blackwell width=1}
Le leggi campionarie di due stimatori non distorti di $e^{-\lambda}$ per conteggi di Poisson con $n = 10$ e $\lambda = 1$. Lo stimatore grezzo $1\{X_1 = 0\}$ (in grigio) assume solo i valori 0 e 1. La sua versione di Rao-Blackwell $(1 - \frac{1}{10})^T$ (a colori) assume i valori $0.9^t$, vicini all'obiettivo $e^{-1} \approx 0.37$ (tratteggiata).
:::

## Statistiche complete e il miglior stimatore non distorto

Il teorema di Rao-Blackwell migliora uno stimatore, ma punti di partenza diversi possono portare a funzioni diverse di $T$. Per mostrare che il risultato è il migliore possibile serve una proprietà di $T$ che permetta una sola funzione di $T$ non distorta.

::: definition def:pest-complete (Statistica completa)
Una statistica $T$ è completa per il modello, o è una **statistica completa**, quando per ogni funzione $\phi$ tale che $E_\theta |\phi(T)| < \infty$ per ogni $\theta$,
$$ E_\theta \phi(T) = 0 \ \text{ per ogni } \theta \in \Theta \quad \text{implica} \quad P_\theta\big( \phi(T) = 0 \big) = 1 \ \text{ per ogni } \theta \in \Theta . $$
:::

::: lean def:pest-complete
:::

Quindi nessuna funzione di $T$ diversa da 0 è uno stimatore non distorto di 0. Equivalentemente, due funzioni di $T$ non distorte per lo stesso $g(\theta)$ coincidono con probabilità 1, perché la loro differenza è non distorta per 0.

::: example ex:pest-complete-cases
1. Poisson. $T = \sum_i X_i$ ha legge $\operatorname{Poisson}(n\lambda)$. Se $E_\lambda \phi(T) = e^{-n\lambda} \sum_t \phi(t) \frac{(n\lambda)^t}{t!} = 0$ per ogni $\lambda > 0$, allora la serie di potenze $\sum_t \phi(t) \frac{n^t}{t!} \lambda^t$ è nulla su $(0, \infty)$. Quindi tutti i suoi coefficienti sono nulli e $\phi(t) = 0$ per ogni $t$. La statistica $T$ è completa.
2. Uniforme su $(0, \theta)$. $M_n$ ha densità $n m^{n-1} \theta^{-n}$. Se $\int_0^\theta \phi(m) m^{n-1} \, dm = 0$ per ogni $\theta > 0$ e $\phi$ è continua, allora la derivata rispetto a $\theta$ dà $\phi(\theta) \theta^{n-1} = 0$, quindi $\phi = 0$. Senza continuità la stessa conclusione vale per quasi ogni $\theta$, e $M_n$ è completa.
3. Non completa. Per un campione di Bernoulli con $n = 2$, l'insieme completo dei dati $(X_1, X_2)$ è sufficiente, ma $\phi(X_1, X_2) = X_1 - X_2$ ha media 0 per ogni $p$ e non è identicamente nulla.
:::

Per le famiglie esponenziali esiste un risultato generale. Se lo spazio dei parametri naturali di una famiglia a $k$ parametri contiene un insieme aperto di $\mathbb{R}^k$, allora il vettore delle somme della @prop:pest-expfam-sufficient è completo [@lehmann1998, Sezione 1.6]. Questo copre i modelli di Bernoulli, di Poisson, esponenziale, normale e gamma dell'@ex:pest-expfam-cases.

Uno stimatore non distorto $\delta^*$ di $g(\theta)$ è uno **stimatore non distorto a varianza minima** quando $\operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$ per ogni stimatore non distorto $\delta$ di $g(\theta)$ e ogni $\theta \in \Theta$. Molti testi dicono «a varianza uniformemente minima», o UMVU, perché la disuguaglianza vale in ogni $\theta$.

::: theorem thm:pest-lehmann-scheffe (Teorema di Lehmann-Scheffé)
Sia $T$ una statistica sufficiente completa e sia $\psi(T)$ uno stimatore non distorto di $g(\theta)$ con $E_\theta \psi(T)^2 < \infty$ per ogni $\theta$. Allora $\psi(T)$ è uno stimatore non distorto a varianza minima di $g(\theta)$. È l'unico: ogni stimatore non distorto con la stessa varianza in ogni $\theta$ coincide con $\psi(T)$ con probabilità 1.
:::

::: proof
Sia $\delta$ uno stimatore non distorto di $g(\theta)$ a varianza finita e sia $\delta^* = E(\delta \mid T)$, una funzione di $T$. Per il @thm:pest-rao-blackwell, $\delta^*$ è non distorto e $\operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$. Sia $\delta^*$ sia $\psi(T)$ sono funzioni non distorte di $T$, quindi $E_\theta\big( \delta^* - \psi(T) \big) = 0$ per ogni $\theta$. La completezza dà $\delta^* = \psi(T)$ con probabilità 1. Quindi $\operatorname{Var}_\theta \psi(T) = \operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$ per ogni $\theta$. Se l'uguaglianza vale per ogni $\theta$, allora la parte 3 del @thm:pest-rao-blackwell dà $\delta = \delta^* = \psi(T)$ con probabilità 1.
:::

::: lean thm:pest-lehmann-scheffe
:::

Il teorema [@lehmann1950] dà una ricetta: trova una statistica sufficiente completa $T$, poi risolvi $E_\theta \psi(T) = g(\theta)$, oppure condiziona uno stimatore non distorto rispetto a $T$.

::: example ex:pest-umvu-cases
1. Poisson. $(1 - \frac1n)^T$ è lo stimatore non distorto a varianza minima di $e^{-\lambda}$, e $\bar X_n = \frac Tn$ lo è per $\lambda$.
2. Uniforme. $\frac{n+1}{n} M_n$ è una funzione non distorta della statistica sufficiente completa $M_n$, quindi è lo stimatore non distorto a varianza minima di $\theta$. In particolare batte $2\bar X_n$, come aveva trovato la @prop:pest-uniform-max per calcolo diretto.
3. Normale. $(\sum_i X_i, \sum_i X_i^2)$ è completa e sufficiente, e $\bar X_n$ e $S_n^2$ sono funzioni non distorte di essa. Quindi $\bar X_n$ è lo stimatore non distorto a varianza minima di $\mu$, e $S_n^2$ lo è per $\sigma^2$.
:::

::: check chk:pest-rao-blackwell
1. Per un campione di Bernoulli, parti da $\delta = X_1$ e condiziona rispetto a $T = \sum_i X_i$. Quanto vale $E(X_1 \mid T)$?
2. Per un campione di Bernoulli con $n \ge 2$, dimostra che $\frac{T(T - 1)}{n(n - 1)}$ è non distorto per $p^2$. Perché è lo stimatore non distorto a varianza minima?
3. Con $n = 10$ minuti di Poisson e $T = 4$ chiamate, calcola $(1 - \frac1n)^T$ ed $e^{-\bar X_n}$.
:::
