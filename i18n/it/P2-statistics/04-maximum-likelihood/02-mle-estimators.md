---
title: Stimatori di massima verosimiglianza
source: content/P2-statistics/04-maximum-likelihood/02-mle-estimators.md
source_hash: "5caebe9b"
translator: agent
reviewed_by: ""
---

La verosimiglianza ordina i valori del parametro in base a quanto bene spiegano i dati. Il valore migliore in questo ordinamento è la stima naturale. R. A. Fisher introdusse questo metodo nel 1922 [@fisher1922; @aldrich1997], ed è ormai il metodo di stima abituale in gran parte della statistica.

## Definizione

::: definition def:mle-mle (Stimatore di massima verosimiglianza)
Sia $L_n$ la verosimiglianza di un modello con spazio dei parametri $\Theta$. Una **stima di massima verosimiglianza** è un valore $\hat\theta \in \Theta$ tale che
$$ L_n(\hat\theta) = \sup_{\theta \in \Theta} L_n(\theta) . $$
Quando un valore così esiste per ogni campione possibile e viene scelto secondo una regola fissa $\hat\theta = t(x)$, lo [[estimator|stimatore]] $\hat\theta_n = t(X)$ è uno **stimatore di massima verosimiglianza** di $\theta$, o MLE.
:::

::: lean def:mle-mle
:::

La definizione richiede un massimo globale. Non afferma che il massimo esista né che sia unico. Tutte e due le cose possono non essere vere, e il @pit:mle-may-not-exist mostra come. Quando $\Theta$ è un insieme aperto, $\ell_n$ è derivabile e $\hat\theta$ è un massimo interno, il gradiente di $\ell_n$ si annulla in $\hat\theta$. Ciò porta alle equazioni di verosimiglianza $\nabla \ell_n(\theta) = 0$. Una soluzione di queste equazioni è un [[critical-point|punto critico]]. È lo stimatore di massima verosimiglianza solo se è un massimo globale, cosa che verifichiamo separatamente.

::: example ex:mle-bernoulli
Siano $x_1, \dots, x_n$ osservazioni di Bernoulli con $s = \sum x_i$ successi e $0 < s < n$. Allora $\ell_n(p) = s \ln p + (n - s)\ln(1 - p)$ su $(0, 1)$, e
$$ \ell_n'(p) = \frac{s}{p} - \frac{n - s}{1 - p} , \qquad \ell_n''(p) = -\frac{s}{p^2} - \frac{n - s}{(1-p)^2} < 0 . $$
La derivata si annulla in $\hat p = \frac sn$. La derivata seconda è negativa ovunque, quindi $\ell_n$ è strettamente concava e $\hat p$ è il suo unico massimo. Quando $s = 0$, $L_n(p) = (1-p)^n$ è massima in $p = 0$, e quando $s = n$ è massima in $p = 1$. In tutti i casi $\hat p = \bar x$. Per i semi, $\hat p = \frac{7}{20} = 0.35$.
:::

Gli stessi passaggi danno l'MLE nei modelli di Poisson ed esponenziale. Per conteggi di Poisson, $\ell_n(\lambda) = \sum x_i \ln \lambda - n\lambda + c$, con $c$ indipendente da $\lambda$, e $\hat\lambda = \bar x$. Per i tempi di chiamata dell'@ex:mle-exponential-likelihood, $\ell_5(\lambda) = 5 \ln \lambda - 6.5 \lambda$ ha derivata $\frac{5}{\lambda} - 6.5$, quindi $\hat\lambda = \frac{5}{6.5} \approx 0.77$ chiamate al minuto. In generale l'MLE di un tasso esponenziale è $\frac{1}{\bar t}$.

## Due parametri

::: example ex:mle-normal
Sara pesa dieci sacchi di riso di un negozio, in chilogrammi: 12.1, 9.8, 11.4, 10.6, 13.0, 8.9, 11.9, 10.2, 12.6 e 10.5. Modellali come un campione da $\mathcal N(\mu, \sigma^2)$ (@def:normal-law) con tutti e due i parametri ignoti. Con $W = \sum_i (x_i - \bar x)^2$ e l'identità $\sum_i (x_i - \mu)^2 = W + n(\bar x - \mu)^2$,
$$ \ell_n(\mu, \sigma) = -n \ln \sigma - \frac{W + n(\bar x - \mu)^2}{2\sigma^2} - \frac n2 \ln(2\pi) . $$
Per ogni $\sigma$ fisso, il termine $n(\bar x - \mu)^2$ è minimo in $\mu = \bar x$, quindi $\hat\mu = \bar x$. Poi $-n\ln\sigma - \frac{W}{2\sigma^2}$ ha derivata $-\frac n\sigma + \frac{W}{\sigma^3}$, che è positiva per $\sigma^2 < \frac Wn$ e negativa dopo. Quindi
$$ \hat\mu = \bar x , \qquad \hat\sigma^2 = \frac Wn = \frac1n \sum_{i=1}^n (x_i - \bar x)^2 . $$
Per i dati di Sara, $\bar x = 11.1$, $W = 15.54$, $\hat\sigma^2 = 1.554$ e $\hat\sigma \approx 1.247$.
:::

La @fig:mle-normal-surface mostra la log-verosimiglianza con le curve di livello. L'MLE della varianza è lo stimatore distorto $\hat\sigma_n^2$ del Capitolo 3, non la varianza campionaria $S^2 = \frac{W}{n-1}$. L'MLE può essere distorto. L'[[hessian-matrix|hessiana]] nel massimo è la matrice diagonale con elementi $-\frac{n}{\hat\sigma^2}$ e $-\frac{2n}{\hat\sigma^2}$ nelle coordinate $(\mu, \sigma)$ (@exr:mle-normal-hessian), quindi il criterio della derivata seconda conferma un massimo locale stretto (@thm:second-derivative-test-rn).

::: figure fig:mle-normal-surface {fig=p2-mle-normal-surface width=1}
Curve di livello della log-verosimiglianza normale $\ell(\mu, \sigma)$ per i dieci pesi di Sara, a $0.5$, $2$ e $4.5$ sotto il massimo. Il massimo è in $(\bar x, \hat\sigma) = (11.1, 1.247)$. Le curve di livello sono più larghe sopra che sotto, poiché un $\sigma$ grande spiega i dati meglio di uno piccolo.
:::

## Un massimo sul bordo

::: example ex:mle-uniform
Tom estrae cinque numeri dalla legge uniforme su $(0, \theta)$ (@def:uniform-law): 2.1, 4.7, 0.8, 3.9 e 3.2. La densità è $\frac1\theta$ su $(0, \theta)$, quindi
$$ L_5(\theta) = \prod_{i=1}^5 \frac{1}{\theta} \, 1\{x_i < \theta\} = \theta^{-5} \, 1\{\theta > \max_i x_i\} . $$
La verosimiglianza è 0 per $\theta \le 4.7$, perché allora il valore 4.7 è impossibile, e decresce per $\theta > 4.7$. Il suo estremo superiore è il limite in $\theta = 4.7$. Se prendiamo la densità sull'intervallo chiuso $[0, \theta]$, l'estremo superiore è raggiunto, e $\hat\theta = \max_i x_i = 4.7$.
:::

La @fig:mle-uniform mostra perché il calcolo differenziale fallisce qui. La derivata di $L_5$ non è mai 0, e il massimo si trova nel punto in cui $L_5$ salta. L'MLE $\max_i X_i$ è distorto verso il basso, poiché non può mai superare $\theta$. Il Capitolo 3 lo ha corretto in $\frac{n+1}{n} \max_i X_i$ (@prop:pest-uniform-max).

::: figure fig:mle-uniform {fig=p2-mle-uniform width=1}
La verosimiglianza di $\theta$ per cinque estrazioni dalla legge uniforme su $(0, \theta)$, moltiplicata per $10^3$. È 0 a sinistra del valore massimo 4.7, salta lì e poi decresce. Il massimo è nel salto, dove la derivata non è 0.
:::

## Funzioni del parametro

Spesso si vuole una funzione del parametro, come la probabilità $e^{-\lambda}$ di nessun evento in un modello di Poisson, o la deviazione standard $\sigma$ invece della varianza. L'MLE risolve questi casi senza altro lavoro. Per una funzione $g$ non iniettiva, definiamo la verosimiglianza indotta di un valore $\gamma$ come $L^*(\gamma) = \sup\{ L_n(\theta) : g(\theta) = \gamma \}$, e chiamiamo MLE di $\gamma = g(\theta)$ un punto di massimo di $L^*$.

::: proposition prop:mle-invariance (Invarianza)
Se $\hat\theta$ è un MLE di $\theta$, allora $g(\hat\theta)$ è un MLE di $g(\theta)$, per ogni funzione $g$ su $\Theta$.
:::

::: proof
Sia $\hat\gamma = g(\hat\theta)$. Per ogni valore $\gamma$, ogni $\theta$ con $g(\theta) = \gamma$ soddisfa $L_n(\theta) \le L_n(\hat\theta)$, quindi $L^*(\gamma) \le L_n(\hat\theta)$. Inoltre $\hat\theta$ è uno dei $\theta$ con $g(\theta) = \hat\gamma$, quindi $L^*(\hat\gamma) \ge L_n(\hat\theta)$. Così $L^*(\hat\gamma) = L_n(\hat\theta) \ge L^*(\gamma)$ per ogni $\gamma$.
:::

::: lean prop:mle-invariance
:::

Quindi l'MLE di $\sigma$ nell'@ex:mle-normal è $\sqrt{\hat\sigma^2} \approx 1.247$, e l'MLE della probabilità di nessuna chiamata in un minuto, nell'@ex:mle-exponential-likelihood, è $e^{-\hat\lambda} = e^{-0.77} \approx 0.46$. Gli stimatori non distorti non hanno una regola di questo tipo, come il Capitolo 3 ha mostrato per $S$ e $\sigma$ (@pit:pest-bias-not-invariant).

## Famiglie esponenziali

In una [[exponential-family|famiglia esponenziale]] l'equazione di verosimiglianza ha una forma semplice.

::: proposition prop:mle-expfam (MLE in una famiglia esponenziale)
Sia $f(x; \eta) = h(x) \exp(\eta \, T(x) - A(\eta))$ una famiglia a un parametro in forma naturale (@def:pest-exponential-family), con spazio dei parametri naturali un intervallo aperto $N$. Per un campione $x_1, \dots, x_n$, la log-verosimiglianza $\ell_n$ è concava su $N$. Un punto $\hat\eta \in N$ è un MLE se e solo se
$$ A'(\hat\eta) = \frac1n \sum_{i=1}^n T(x_i) , $$
cioè se la media di $T$ sotto $\hat\eta$ è uguale alla media campionaria di $T$.
:::

::: proof
A meno di una costante, $\ell_n(\eta) = \eta \sum_i T(x_i) - n A(\eta)$. Per la @prop:pest-expfam-moments, $A''(\eta) = \operatorname{Var}_\eta T \ge 0$, quindi $\ell_n'' = -nA'' \le 0$ e $\ell_n$ è concava. Una funzione concava derivabile su un intervallo aperto ha un massimo in $\hat\eta$ esattamente quando la sua derivata in quel punto è 0, e $\ell_n'(\eta) = \sum_i T(x_i) - nA'(\eta)$. Per la @prop:pest-expfam-moments, $A'(\eta) = E_\eta T$.
:::

::: lean prop:mle-expfam
:::

L'equazione $E_{\hat\eta} T = \bar T$ è l'equazione del [[method-of-moments|metodo dei momenti]] per la statistica $T$. Quindi in una famiglia esponenziale, lo stimatore di massima verosimiglianza e lo stimatore dei momenti basato su $T$ coincidono. Per la legge di Poisson, $T(x) = x$ e l'equazione è $\lambda = \bar x$. L'equazione potrebbe non avere soluzione, come mostra il riquadro «Attenzione» che segue.

::: pitfall pit:mle-may-not-exist (Il massimo potrebbe non esistere)
Scrivi il modello di Bernoulli con il parametro naturale $\eta = \ln \frac{p}{1-p}$ in $\mathbb R$. Se tutte le $n$ prove falliscono, $L_n = (1 + e^\eta)^{-n}$ cresce per $\eta \to -\infty$ e non ha massimo in $\mathbb R$. L'equazione $A'(\eta) = 0$ non ha soluzione, poiché $A'(\eta) = \frac{e^\eta}{1 + e^\eta} > 0$. Con campioni piccoli ed eventi rari questo accade spesso. Un caso peggiore è una miscela di due leggi normali con varianze ignote: centra una componente in $x_1$ e lascia che la sua deviazione standard tenda a 0. La verosimiglianza tende a $\infty$, quindi non esiste nessun MLE. Verifica che un massimo esista prima di fidarti di un programma che ne dà uno.
:::

::: check chk:mle-estimators
1. Trova l'MLE di $\lambda$ per i conteggi di Kenji 2, 0, 3, 1, e l'MLE della probabilità $e^{-\lambda}$ di un minuto senza auto.
2. Per un campione normale con media nota 0, trova l'MLE di $\sigma^2$.
3. Si dice che i cinque numeri di Tom siano uniformi su $(\theta, 2\theta)$. Scrivi la verosimiglianza e trova l'MLE.
:::
