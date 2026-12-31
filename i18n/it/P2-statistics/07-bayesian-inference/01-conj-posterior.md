---
title: "Il teorema di Bayes per un parametro"
source: content/P2-statistics/07-bayesian-inference/01-conj-posterior.md
source_hash: "d9a632be"
translator: agent
reviewed_by: ""
---

Nei capitoli precedenti il parametro $\theta$ è un numero fisso e sconosciuto, e solo i dati sono aleatori. L'inferenza bayesiana assegna una legge anche a $\theta$. Questa legge descrive ciò che sappiamo su $\theta$, e i dati la modificano.

::: definition def:conj-prior (Legge a priori)
Sia $\{f(x \mid \theta) : \theta \in \Theta\}$ un modello con funzioni di massa o di densità. Una **legge a priori** è una legge su $\Theta$ con funzione di massa o di densità $\pi(\theta)$. La coppia formata dalla legge a priori e dal modello definisce una legge congiunta di $(\theta, X)$ con densità $\pi(\theta) f(x \mid \theta)$.
:::

::: lean def:conj-prior
:::

Scrivi $f(x \mid \theta)$ al posto di $f(x; \theta)$, poiché il modello è ora la [[conditional-density|densità condizionata]] di $X$ dato $\theta$. Per un campione $x = (x_1, \dots, x_n)$, $f(x \mid \theta) = \prod_i f(x_i \mid \theta)$ è la verosimiglianza $L_n(\theta)$ della @def:mle-likelihood. La legge marginale di $X$ ha densità
$$ m(x) = \int_\Theta \pi(\theta) f(x \mid \theta) \, d\theta , $$ {#eq:conj-marginal}
con una somma al posto dell'integrale quando $\Theta$ è numerabile.

::: definition def:conj-posterior (Legge a posteriori)
La **legge a posteriori** è la legge condizionata di $\theta$ dato $X = x$. Quando $m(x) > 0$, la sua densità è
$$ \pi(\theta \mid x) = \frac{\pi(\theta) f(x \mid \theta)}{m(x)} . $$ {#eq:conj-posterior}
:::

::: lean def:conj-posterior
:::

Per un $\Theta$ finito, l'@eq:conj-posterior è il teorema di Bayes (@thm:bayes) con gli eventi $\{\theta = \theta_j\}$ come cause e $\{X = x\}$ come effetto. Per le densità è la definizione di densità condizionata della @def:conditional-density. Il denominatore $m(x)$ non dipende da $\theta$. Perciò di solito scriviamo
$$ \pi(\theta \mid x) \propto \pi(\theta) \, L(\theta) : $$ {#eq:conj-proportional}
la legge a posteriori è proporzionale alla legge a priori moltiplicata per la verosimiglianza. Per trovare la legge a posteriori, moltiplica e poi dividi per l'integrale. Qualsiasi fattore della verosimiglianza che non contiene $\theta$ si semplifica. Due verosimiglianze proporzionali danno quindi la stessa legge a posteriori.

::: example ex:conj-grid (Una legge a posteriori su una griglia)
Germogliano 14 dei 20 semi di Minh. Supponi che $p$ possa assumere solo gli 11 valori $0, 0.1, \dots, 1$, ognuno con probabilità a priori $\frac{1}{11}$. La verosimiglianza è $\binom{20}{14} p^{14}(1-p)^6$ e il coefficiente binomiale si semplifica. La legge a posteriori è $\frac{p^{14}(1-p)^6}{\sum_j p_j^{14}(1-p_j)^6}$:

| $p$ | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\pi(p \mid x)$ | 0.0005 | 0.0102 | 0.0776 | 0.2613 | 0.4026 | 0.2292 | 0.0186 |

Gli altri quattro valori hanno probabilità a posteriori inferiori a $10^{-4}$, e $p = 0$ e $p = 1$ hanno probabilità 0. La probabilità a posteriori di $p \ge 0.6$ è $0.912$. La @fig:conj-grid mostra le barre.
:::

::: figure fig:conj-grid {fig=p2-conj-grid width=0.8}
La legge a posteriori sulla griglia $p = 0, 0.1, \dots, 1$ dopo 14 semi germogliati su 20, a partire da una legge a priori uniforme sulla griglia (barre chiare, altezza $\frac{1}{11}$). La legge a posteriori (barre scure) ha la moda in 0.7. La curva è la densità a posteriori $\operatorname{Beta}(15, 7)$ per una legge a priori uniforme su tutto $[0, 1]$, riscalata con il passo della griglia 0.1.
:::

Una griglia funziona per uno o due parametri. Con una griglia sufficientemente fitta approssima qualsiasi legge a posteriori e non richiede formule. Il suo costo cresce in modo esponenziale con la dimensione, quindi per molti parametri i volumi successivi usano metodi Monte Carlo. In questo capitolo cerchiamo leggi a priori che rendano esplicito l'integrale $m(x)$.

Il primo problema di questo genere compare in un saggio di Thomas Bayes, che Richard Price inviò alla Royal Society dopo la morte di Bayes [@bayes1763]. Si lancia una palla a caso su un tavolo piano, e la sua posizione lungo un lato è uniforme. Poi si lancia una seconda palla $n$ volte e si conta quante volte si ferma a sinistra della prima. Bayes trovò la probabilità che la posizione della prima palla stia tra due limiti dati. L'impostazione fisica rendeva la sua legge a priori uniforme un fatto dell'esperimento, non un'ipotesi. Laplace trovò un risultato dello stesso tipo nel 1774, all'insaputa del lavoro di Bayes, e prese la legge a priori uniforme come principio [@laplace1774; @stigler1986, Capitolo 3].

::: pitfall pit:conj-zero-prior (Una legge a priori pari a 0 è definitivo)
Se $\pi(\theta_0) = 0$, allora $\pi(\theta_0 \mid x) = 0$ per ogni dato, per l'@eq:conj-proportional. Nessuna evidenza può spostare un valore che la legge a priori esclude. Nell'@ex:conj-grid il valore $p = 0.73$ ha probabilità 0. Assegna una legge a priori positiva a ogni valore che non sai essere impossibile.
:::

::: check chk:conj-posterior
1. Nell'@ex:conj-grid, perché possiamo eliminare il fattore $\binom{20}{14}$?
2. Un test per una malattia ha sensibilità 0.9 e tasso di falsi positivi 0.05, e la prevalenza è 0.01. Considera lo stato $\theta \in \{0, 1\}$ come parametro. Trova la probabilità a posteriori di malattia dopo un test positivo.
:::
