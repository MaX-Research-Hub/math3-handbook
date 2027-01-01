---
title: AIC e BIC
source: content/C5-data-analysis/06-model-selection/04-msel-criteria.md
source_hash: "c9f97eba"
translator: agent
reviewed_by: ""
---

Il Cp richiede un lisciatore lineare e la perdita quadratica. Per un modello stimato con la massima verosimiglianza, la log-verosimiglianza prende il posto dell'errore di addestramento, e il numero di parametri prende il posto della traccia. Due penalità danno due criteri con scopi diversi.

## Due criteri

Abbia un modello con $p$ parametri liberi la stima di massima verosimiglianza $\hat\theta$ su $n$ osservazioni, e sia $\ell(\hat\theta)$ la log-verosimiglianza in tale punto.

::: definition def:msel-aic (AIC)
Il **criterio di informazione di Akaike** del modello è
$$ \operatorname{AIC} = -2\ell(\hat\theta) + 2p . $$
:::

::: lean def:msel-aic
:::

::: definition def:msel-bic (BIC)
Il **criterio di informazione bayesiano** del modello è
$$ \operatorname{BIC} = -2\ell(\hat\theta) + p \log n . $$
:::

::: lean def:msel-bic
:::

Tra più modelli, ogni criterio sceglie il modello con il valore minore. Per $n \ge 8$ si ha $\log n > 2$, quindi il BIC penalizza ogni parametro più severamente dell'AIC e sceglie modelli più piccoli.

Per il modello lineare normale con $q$ coefficienti e varianza incognita, $p = q + 1$, e nel punto di massimo
$$ -2\ell(\hat\theta) = n \log \frac{2\pi \operatorname{RSS}}{n} + n . $$ {#eq:msel-gauss-loglik}
Se $\sigma^2$ fosse nota, $-2\ell$ sarebbe $\operatorname{RSS}/\sigma^2$ più una costante, e l'AIC sarebbe $n/\sigma^2$ volte $C_p$ più una costante. Quindi AIC e Cp sono la stessa correzione in due contesti diversi.

## Cosa stima l'AIC

Siano i dati $Y_1, \dots, Y_n$ indipendenti con densità $g$, e sia il modello la famiglia $f_\theta$. Un buon modello rende piccola la divergenza di Kullback-Leibler $D(g \,\|\, f_{\hat\theta})$ della @def:mle-kl. A meno di un termine che non dipende dal modello, $2n D(g \,\|\, f_{\hat\theta})$ è uguale a
$$ T(\hat\theta) = -2 n \, E_{Z}\big[\log f_{\hat\theta}(Z)\big] , $$
dove $Z$ è una nuova estrazione da $g$, indipendente dai dati. Il valore $-2\ell(\hat\theta)$ stima $T(\hat\theta)$ con gli stessi dati che hanno scelto $\hat\theta$, quindi è troppo piccolo, come era l'errore di addestramento.

::: theorem thm:msel-aic (L'AIC stima la divergenza attesa) {lean="none: Mathlib has no asymptotic normality of maximum likelihood estimators and no convergence in law of the likelihood ratio, which the expansion of AIC needs"}
Sia $g = f_{\theta_0}$ per un punto interno $\theta_0$ di un insieme di parametri di dimensione $p$, e valgano le condizioni della forma a più parametri del @thm:mle-asymptotic-normal nella @sec:mle-asymptotic. Si supponga inoltre che $2\ell(\hat\theta) - 2\ell(\theta_0)$ e $T(\hat\theta) - T(\theta_0)$ abbiano medie finite, e che queste medie convergano alle medie delle loro leggi limite. Allora
$$ E\,T(\hat\theta) - E\big[-2\ell(\hat\theta)\big] \to 2p \qquad (n \to \infty) . $$
:::

Diamo un abbozzo della dimostrazione, e l'@exr:msel-aic chiede i dettagli. Sia $I$ l'informazione di Fisher di una singola osservazione (@def:mle-fisher-information). Uno sviluppo di Taylor di $\ell$ attorno a $\hat\theta$ dà $-2\ell(\theta_0) \approx -2\ell(\hat\theta) + n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$. Uno sviluppo di Taylor di $T$ attorno a $\theta_0$, dove $T$ è minima, dà $T(\hat\theta) \approx T(\theta_0) + n(\hat\theta - \theta_0)^{\mathsf T} I (\hat\theta - \theta_0)$. Per la forma a più parametri del @thm:mle-asymptotic-normal la forma quadratica tende in legge a $\chi^2_p$, con media $p$, quindi entrambe le differenze hanno questa legge limite. Inoltre $E[-2\ell(\theta_0)] = T(\theta_0)$. Per l'ipotesi sulle medie, ogni differenza contribuisce $p$, e le due insieme danno $2p$.

La convergenza in legge non controlla le medie, quindi l'ipotesi è necessaria. Per dati di Bernoulli, $\hat\theta = 0$ ha probabilità $(1 - \theta_0)^n > 0$, e allora $T(\hat\theta)$ e la sua media sono infinite.

## Cosa approssima il BIC

In un'ottica bayesiana, ogni modello $M$ ha una legge a priori $\pi$ sui suoi parametri, e la verosimiglianza marginale $m(y) = \int L(\theta)\pi(\theta)\,d\theta$ misura quanto bene il modello ha previsto i dati. L'approssimazione di Laplace dell'integrale attorno a $\hat\theta$ dà
$$ -2 \log m(y) = -2\ell(\hat\theta) + p \log n + O(1) . $$
Quindi il BIC è meno due volte il logaritmo della verosimiglianza marginale a meno di un termine limitato, e con pesi a priori uguali il modello con il BIC minore ha circa la probabilità a posteriori maggiore.

::: theorem thm:msel-bic-consistent (Il BIC trova il modello vero) {lean="none: Mathlib has no asymptotics of the likelihood ratio of nested models, the Wilks theorem on which the limits for BIC and AIC rest"}
Siano $M_1 \subset M_2 \subset \cdots \subset M_K$ modelli annidati con $p_1 < \cdots < p_K$ parametri, ciascuno nelle condizioni della forma a più parametri del @thm:mle-asymptotic-normal. Supponi che i dati siano estrazioni indipendenti da una legge in $M_{d}$ ma non in $M_{d-1}$. Allora la probabilità che il BIC scelga $M_d$ tende a 1 per $n \to \infty$. Se $d < K$, la probabilità che l'AIC scelga un modello più grande di $M_d$ tende a un limite positivo.
:::

Hastie, Tibshirani e Friedman enunciano la metà che riguarda il BIC [@hastie2009]. Per un modello più piccolo, $-2\ell$ cresce di un multiplo di $n$, ed entrambe le penalità sono troppo piccole per compensarlo. Per un modello più grande, $-2\ell$ diminuisce di un termine con legge limite $\chi^2$, che è limitato in probabilità, mentre la penalità aggiuntiva del BIC cresce come $\log n$. La penalità aggiuntiva dell'AIC resta fissa. Per un parametro in più, l'AIC preferisce il modello più grande quando $\chi^2_1 > 2$, il che ha probabilità 0.157.

L'AIC e il BIC rispondono a domande diverse. Il BIC cerca il modello vero nella lista. L'AIC cerca il modello che prevede meglio, e un modello leggermente troppo grande spesso prevede bene.

## Entrambi i criteri sulle automobili

Adattiamo i polinomi di grado $d = 1, \dots, 10$ a tutte le 392 automobili, con $p = d + 2$ parametri: i $d + 1$ coefficienti e la varianza.

::: algorithm alg:msel-criteria (AIC e BIC degli adattamenti polinomiali)
Input: i dati $(x_i, y_i)$, $i = 1, \dots, n$, e il grado massimo $D$.
1. per $d = 1, \dots, D$:
2. | adatta il polinomio di grado $d$ per minimi quadrati e calcola il suo RSS
3. | $m \leftarrow n \log(2\pi \operatorname{RSS}/n) + n$ e $p \leftarrow d + 2$
4. | $\operatorname{AIC}_d \leftarrow m + 2p$ e $\operatorname{BIC}_d \leftarrow m + p \log n$
5. restituisci i gradi con il minore $\operatorname{AIC}_d$ e il minore $\operatorname{BIC}_d$
:::

La funzione `Criteria` di `examples/C5/selection/selection.go` esegue le righe 3 e 4. La @fig:msel-criteria mostra il risultato.

::: figure fig:msel-criteria {fig=c5-msel-criteria width=0.85}
AIC e BIC degli adattamenti polinomiali di grado da 1 a 10 su tutte le 392 automobili. Entrambi calano bruscamente dal grado 1 al grado 2. Il BIC è minimo al grado 2 e poi cresce. L'AIC ha una valle piatta ed è minimo al grado 7.
:::

L'RSS scende da 9385.9 al grado 1 a 7442.0 al grado 2, poi lentamente a 7086.6 al grado 7. Il BIC è minimo al grado 2, 2290.2. L'AIC è minimo al grado 7, 2265.2, contro 2274.4 al grado 2. Quindi la riduzione dell'RSS del 4.8 per cento dal grado 2 al grado 7 vale cinque parametri in più per l'AIC ma non per il BIC. L'insieme di prova della @sec:msel-opening ha scelto anch'esso il grado 2, ma misurava gli adattamenti su 50 automobili, dove la varianza di un modello grande costa molto di più.

::: check chk:msel-criteria
1. Due modelli lineari normali annidati su $n = 100$ righe differiscono per un coefficiente. Di quanto deve diminuire $-2\ell$ affinché l'AIC preferisca il modello più grande? E il BIC?
2. Perché l'@eq:msel-gauss-loglik fa sì che i criteri dipendano dall'RSS solo attraverso $\log \operatorname{RSS}$?
3. Si può confrontare l'AIC di un modello sulle automobili con l'AIC di un modello per $\log \text{mpg}$?
:::
