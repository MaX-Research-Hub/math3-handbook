---
title: Consistenza
source: content/P2-statistics/04-maximum-likelihood/05-mle-consistency.md
source_hash: "d0bd552b"
translator: agent
reviewed_by: ""
---

Perché il massimo della verosimiglianza dovrebbe essere vicino al parametro vero? La log-verosimiglianza è una somma di $n$ termini indipendenti. Divisa per $n$, converge per la legge dei grandi numeri a una media che dipende da $\theta$. Questa sezione mostra che il limite è massimo nel valore vero $\theta_0$, e che il massimo di $\ell_n$ segue il massimo del limite. Lo strumento è una misura della distanza tra due leggi.

## La divergenza di Kullback-Leibler

::: definition def:mle-kl (Divergenza di Kullback-Leibler)
Siano $f$ e $g$ due densità, o due funzioni di massa, sullo stesso spazio. La **divergenza di Kullback-Leibler** di $g$ da $f$ è
$$ D(f \,\|\, g) = E_f \Big[ \ln \frac{f(X)}{g(X)} \Big] = \int f(x) \ln \frac{f(x)}{g(x)} \, dx , $$
dove $X$ ha legge $f$, l'integrale è esteso all'insieme dove $f > 0$, e $D(f \,\|\, g) = \infty$ quando $g = 0$ su un insieme che ha probabilità positiva secondo $f$.
:::

::: lean def:mle-kl
:::

La divergenza non è una distanza in senso geometrico. In generale $D(f \,\|\, g) \neq D(g \,\|\, f)$ e non soddisfa la disuguaglianza triangolare. Solomon Kullback e Richard Leibler la studiarono nel 1951 in un articolo intitolato «On information and sufficiency» [@kullback1951]. La sua prima proprietà è quella che ci serve.

::: theorem thm:mle-gibbs (Disuguaglianza di Gibbs)
Per due qualsiasi densità o funzioni di massa $f$ e $g$ vale $D(f \,\|\, g) \ge 0$, con uguaglianza se e solo se $g = f$ quasi ovunque sull'insieme dove $f > 0$.
:::

::: proof
Se $D(f \,\|\, g) = \infty$, non c'è niente da dimostrare. Altrimenti $g > 0$ con probabilità 1 secondo $f$, e $Y = \frac{g(X)}{f(X)}$ è una variabile aleatoria positiva con
$$ E_f Y = \int_{\{f > 0\}} f(x) \frac{g(x)}{f(x)} \, dx = \int_{\{f > 0\}} g(x) \, dx \le 1 . $$
Il logaritmo è concavo, quindi la disuguaglianza di Jensen (@thm:jensen) dà
$$ -D(f \,\|\, g) = E_f \ln Y \le \ln E_f Y \le \ln 1 = 0 . $$
Il logaritmo è strettamente concavo, quindi la prima disuguaglianza è un'uguaglianza solo quando $Y$ è costante, $Y = c$ con probabilità 1. La seconda è un'uguaglianza solo quando $E_f Y = 1$, il che impone $c = 1$. Quindi $D = 0$ implica $g = f$ dove $f > 0$, tranne che su un insieme di probabilità 0 secondo $f$. Il viceversa è chiaro.
:::

::: lean thm:mle-gibbs
:::

::: example ex:mle-kl-exponential
Sia $f$ la densità esponenziale di tasso 1 e $g$ quella di tasso $\lambda$. Allora $\ln \frac{f(x)}{g(x)} = -x - \ln\lambda + \lambda x$ e, essendo $E_f X = 1$,
$$ D(f \,\|\, g) = \lambda - 1 - \ln\lambda . $$
Questa vale 0 per $\lambda = 1$ ed è positiva altrove, poiché $\ln \lambda < \lambda - 1$ per $\lambda \neq 1$. Nell'altro ordine, $D(g \,\|\, f) = \frac1\lambda - 1 + \ln\lambda$, che è diverso: per $\lambda = 2$ i due valori sono $0.31$ e $0.19$.
:::

## Perché la verosimiglianza indica il valore vero

Siano $X_1, X_2, \dots$ indipendenti e con la stessa legge, di densità $f(\cdot\,; \theta_0)$, e poni
$$ M(\theta) = E_{\theta_0} \ln f(X; \theta) . $$
Se $E_{\theta_0} |\ln f(X; \theta)| < \infty$, la legge forte (@thm:strong-law) dà $\frac1n \ell_n(\theta) \to M(\theta)$ con probabilità 1, per ogni $\theta$ fisso. La differenza $M(\theta_0) - M(\theta)$ è esattamente $D(f_{\theta_0} \,\|\, f_\theta)$, dove $f_\theta = f(\cdot\,; \theta)$. Per il @thm:mle-gibbs essa è positiva quando $f_\theta \neq f_{\theta_0}$, il che vale per ogni $\theta \neq \theta_0$ quando il modello è [[identifiable-model|identificabile]] (@def:pest-identifiable). Quindi il limite $M$ ha il suo massimo unico nel valore vero.

La @fig:mle-kl mostra ciò per il modello esponenziale. Per un campione, $\frac1n \ell_n(\lambda) = \ln\lambda - \lambda \bar x$, con il suo picco in $\frac{1}{\bar x}$. I due campioni simulati hanno $\bar x = 0.8355$ e $\bar x = 1.0377$, quindi i picchi sono in $1.197$ e $0.964$. Al crescere di $n$, la curva casuale si avvicina a $M$ e il suo picco si avvicina al picco di $M$. Massimizzare la verosimiglianza significa, nel limite, minimizzare la divergenza dalla legge vera.

::: figure fig:mle-kl {fig=p2-mle-kl width=1}
Campioni esponenziali con tasso vero 1. La curva continua è il limite $M(\lambda) = \ln\lambda - \lambda$, massimo in 1; la sua distanza dal valore massimo è la divergenza $\lambda - 1 - \ln\lambda$. Le altre curve sono $\frac1n \ell_n(\lambda)$ per campioni simulati di dimensione 10 e 100, con picchi in $1.20$ e $0.96$.
:::

## Due teoremi di consistenza

Per uno spazio dei parametri finito la dimostrazione è breve.

::: proposition prop:mle-consistency-finite (Consistenza per uno spazio dei parametri finito)
Sia $\Theta = \{\theta_0, \theta_1, \dots, \theta_k\}$ finito, sia il modello identificabile e sia $E_{\theta_0} |\ln f(X; \theta_j)| < \infty$ per ogni $j$. Allora, con probabilità 1 rispetto a $P_{\theta_0}$, l'MLE è unico e coincide con $\theta_0$ per ogni $n$ abbastanza grande.
:::

::: proof
Per ogni $j \ge 1$, la legge forte dà $\frac1n \big(\ell_n(\theta_j) - \ell_n(\theta_0)\big) \to M(\theta_j) - M(\theta_0) = -D(f_{\theta_0} \,\|\, f_{\theta_j})$ con probabilità 1. Il limite è negativo per il @thm:mle-gibbs e per l'identificabilità. Quindi per ogni $j$ esiste un $N_j$ aleatorio, finito con probabilità 1, tale che $\ell_n(\theta_j) < \ell_n(\theta_0)$ per ogni $n \ge N_j$. Per $n \ge \max_j N_j$, il valore $\theta_0$ è il massimo unico.
:::

::: lean prop:mle-consistency-finite
:::

Per un intervallo di parametri, la convergenza in ogni $\theta$ fisso da sola non basta: le curve casuali potrebbero avere un picco alto lontano da $\theta_0$. La concavità lo esclude, e vale in molti modelli, come quelli di Bernoulli, di Poisson ed esponenziale, e in ogni famiglia esponenziale nel suo parametro naturale (@prop:mle-expfam).

::: theorem thm:mle-consistency (Consistenza dell'MLE)
Sia $\Theta$ un intervallo aperto, sia il modello identificabile con $f(x; \theta) > 0$ per ogni $x$ e $\theta$, e sia $E_{\theta_0} |\ln f(X; \theta)| < \infty$ per ogni $\theta \in \Theta$. Supponi che $\theta \mapsto \ell_n(\theta)$ sia concava per ogni campione. Sia $\hat\theta_n$ un MLE quando esiste, e un punto qualsiasi di $\Theta$ altrimenti. Allora $\hat\theta_n \to \theta_0$ in probabilità rispetto a $P_{\theta_0}$, quindi l'MLE è uno [[consistent-estimator|stimatore consistente]].
:::

::: proof
Fissa $\varepsilon > 0$ con $\theta_0 \pm \varepsilon \in \Theta$. Per la legge debole (@thm:weak-law), $\frac1n \ell_n(\theta) \to M(\theta)$ in probabilità nei tre punti $\theta_0 - \varepsilon$, $\theta_0$ e $\theta_0 + \varepsilon$. Poiché $M(\theta_0) > M(\theta_0 \pm \varepsilon)$, l'evento
$$ A_n = \{ \ell_n(\theta_0) > \ell_n(\theta_0 - \varepsilon) \text{ e } \ell_n(\theta_0) > \ell_n(\theta_0 + \varepsilon) \} $$
soddisfa $P_{\theta_0}(A_n) \to 1$. Su $A_n$, prendi un $\theta > \theta_0 + \varepsilon$. Scrivi $\theta_0 + \varepsilon = t\theta_0 + (1 - t)\theta$ con $0 < t < 1$. La concavità dà $\ell_n(\theta_0 + \varepsilon) \ge t\,\ell_n(\theta_0) + (1-t)\,\ell_n(\theta)$. Se fosse $\ell_n(\theta) \ge \ell_n(\theta_0 + \varepsilon)$, si avrebbe $\ell_n(\theta_0 + \varepsilon) \ge \ell_n(\theta_0)$, il che è falso su $A_n$. Quindi $\ell_n(\theta) < \ell_n(\theta_0 + \varepsilon) < \ell_n(\theta_0)$. Lo stesso vale per $\theta < \theta_0 - \varepsilon$. Una funzione concava su un intervallo aperto è continua, quindi $\ell_n$ ha un massimo su $[\theta_0 - \varepsilon, \theta_0 + \varepsilon]$. Tale massimo cade all'interno dell'intervallo, quindi è un massimo locale e, per una funzione concava, è globale. Perciò su $A_n$ esiste un MLE e ogni MLE appartiene a $(\theta_0 - \varepsilon, \theta_0 + \varepsilon)$, e $P_{\theta_0}(|\hat\theta_n - \theta_0| < \varepsilon) \ge P_{\theta_0}(A_n) \to 1$.
:::

::: lean thm:mle-consistency
:::

Senza concavità, la consistenza richiede un controllo di $\ell_n$ su tutto lo spazio dei parametri insieme. Abraham Wald dimostrò la consistenza dell'MLE nel 1949 sotto condizioni generali di questo tipo [@wald1949]. Il libro di Van der Vaart contiene versioni generali con dimostrazioni complete [@vandervaart1998].

::: pitfall pit:mle-consistency-model (Consistente rispetto a cosa?)
Tutti questi risultati suppongono che i dati provengano dal modello. Se non è così, l'MLE converge comunque in molti casi, ma verso il parametro $\theta^*$ che minimizza $D(f_{\text{vero}} \,\|\, f_\theta)$, cioè l'elemento del modello più vicino alla legge vera secondo la divergenza. Adatta una legge esponenziale a dati da una legge gamma di media 2, e $\hat\lambda = \frac1{\bar X}$ converge a $\frac12$. La legge adattata ha la media giusta e la forma sbagliata, e le probabilità calcolate da essa possono essere molto errate nelle code.
:::

::: check chk:mle-consistency
1. Calcola $D(f \,\|\, g)$ con $f = \operatorname{Bernoulli}(\frac12)$ e $g = \operatorname{Bernoulli}(\frac14)$, e nell'altro ordine.
2. Nella @prop:mle-consistency-finite, perché è necessaria la condizione di identificabilità?
3. La log-verosimiglianza di un campione da $\mathcal N(\mu, 1)$ è concava in $\mu$?
:::
