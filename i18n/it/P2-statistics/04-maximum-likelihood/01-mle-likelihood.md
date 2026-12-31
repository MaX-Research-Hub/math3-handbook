---
title: La verosimiglianza
source: content/P2-statistics/04-maximum-likelihood/01-mle-likelihood.md
source_hash: "e2718afa"
translator: agent
reviewed_by: ""
---

Un [[statistical-model|modello statistico]] assegna una legge $P_\theta$ ai dati, una per ogni valore del parametro $\theta \in \Theta$ (@def:pest-model). Prima di vedere i dati, fissiamo $\theta$ e chiediamo quanto è probabile ogni esito. Dopo aver visto i dati, i ruoli si invertono: l'esito $x$ è fisso, e $\theta$ è l'incognita. La verosimiglianza è la stessa formula letta al contrario.

## Definizione

::: definition def:mle-likelihood (Verosimiglianza)
Sia $\{f(\cdot\,; \theta) : \theta \in \Theta\}$ un modello dato da funzioni di massa o da densità, e siano $x$ i dati osservati. La **verosimiglianza** di $\theta$ è la funzione
$$ L(\theta) = L(\theta; x) = f(x; \theta) , \qquad \theta \in \Theta . $$
Per un campione $x = (x_1, \dots, x_n)$ di [[iid-sample|osservazioni indipendenti]] con comune funzione di massa o di densità $f(\cdot\,; \theta)$, la verosimiglianza è il prodotto
$$ L_n(\theta) = \prod_{i=1}^n f(x_i; \theta) . $$
Dove $L_n(\theta) > 0$, la **log-verosimiglianza** è $\ell_n(\theta) = \ln L_n(\theta) = \sum_{i=1}^n \ln f(x_i; \theta)$, e poni $\ell_n(\theta) = -\infty$ dove $L_n(\theta) = 0$.
:::

::: lean def:mle-likelihood
:::

Il prodotto deriva dall'indipendenza: la funzione di massa o densità congiunta di un campione i.i.d. è il prodotto delle marginali (@def:desc-iid-sample). Il logaritmo trasforma il prodotto in una somma, più facile da derivare e da studiare con la legge dei grandi numeri. Il logaritmo è crescente, quindi $L_n$ e $\ell_n$ hanno i loro massimi negli stessi punti.

::: example ex:mle-seeds
Nel problema introduttivo, $X$ ha legge $\operatorname{Bin}(20, p)$ e $x = 7$. La verosimiglianza è $L(p) = \binom{20}{7} p^7 (1-p)^{13}$ su $[0, 1]$, e la log-verosimiglianza su $(0, 1)$ è
$$ \ell(p) = \ln \binom{20}{7} + 7 \ln p + 13 \ln(1 - p) . $$
Supponi che Minh avesse registrato ogni singolo seme invece del conteggio, come 20 osservazioni di Bernoulli $x_i \in \{0, 1\}$ con $\sum x_i = 7$. Allora $L_{20}(p) = \prod_i p^{x_i} (1-p)^{1-x_i} = p^7 (1-p)^{13}$. Le due verosimiglianze differiscono per il fattore $\binom{20}{7}$, che non dipende da $p$.
:::

L'esempio precedente mostra una regola generale. Un fattore che non dipende da $\theta$ non porta nessuna informazione su $\theta$. Due verosimiglianze che differiscono per un fattore così portano alle stesse conclusioni, quindi spesso si omette la costante e si scrive $L(p) \propto p^7 (1-p)^{13}$. Ciò che ha un significato è il rapporto $\frac{L(\theta_1)}{L(\theta_2)}$. Dice quante volte i dati osservati sono più probabili sotto $\theta_1$ che sotto $\theta_2$. Nell'esempio dei semi, $\frac{L(0.35)}{L(0.5)} = 0.7^7 \cdot 1.3^{13} \approx 2.5$.

## Dati continui

Per una densità, $f(x; \theta)$ non è una probabilità. Uno strumento di misura registra un valore solo con una certa precisione $\delta$, quindi l'evento osservato è che $X$ cada in un piccolo intorno di $x$. La sua probabilità è circa $f(x; \theta) \, \delta$ quando $f$ è continua in $x$. Il fattore $\delta$ non dipende da $\theta$, quindi i rapporti tra queste probabilità sono i rapporti tra le densità. Ecco perché la densità svolge il ruolo della funzione di massa nella definizione.

::: example ex:mle-exponential-likelihood
Lan misura i tempi tra cinque chiamate a un servizio di assistenza, in minuti: 1.2, 0.4, 2.3, 0.9 e 1.7. Nel modello esponenziale con tasso $\lambda > 0$ (@def:exponential-law), la densità è $\lambda e^{-\lambda t}$ per $t \ge 0$. La somma dei tempi è $6.5$, quindi
$$ L_5(\lambda) = \prod_{i=1}^5 \lambda e^{-\lambda t_i} = \lambda^5 e^{-6.5 \lambda} , \qquad \ell_5(\lambda) = 5 \ln \lambda - 6.5 \lambda . $$
La verosimiglianza dipende dai dati solo attraverso il numero 5 e la somma 6.5.
:::

Il fatto che la verosimiglianza dipenda dai dati solo attraverso pochi numeri non è casuale. Per il teorema di fattorizzazione (@thm:pest-factorization), una statistica $T$ è [[sufficient-statistic|sufficiente]] esattamente quando $f(x; \theta) = g(T(x); \theta) \, h(x)$. Quindi la verosimiglianza, a meno del fattore costante $h(x)$, è una funzione della statistica sufficiente. Qualsiasi metodo che usa solo la verosimiglianza usa solo la statistica sufficiente.

## Più dati, verosimiglianza più stretta

La @fig:mle-likelihood-n mostra verosimiglianze binomiali con la stessa frazione $0.3$ di successi e tre dimensioni del campione. Ogni curva è divisa per il suo massimo, quindi ognuna vale 1 in $p = 0.3$. Con 3 successi su 10 prove, il valore $p = 0.5$ ha verosimiglianza relativa $\big(\frac{0.5}{0.3}\big)^3 \big(\frac{0.5}{0.7}\big)^7 \approx 0.44$, ed è un valore plausibile. Con 12 successi su 40 il rapporto è elevato alla quarta, $0.44^4 \approx 0.037$. Con 48 successi su 160 è circa $2 \cdot 10^{-6}$. La log-verosimiglianza è una somma di $n$ termini, quindi la sua curvatura nel massimo cresce come $n$, e la larghezza della curva si riduce come $\frac{1}{\sqrt n}$. La @sec:mle-information misura questa curvatura, e la @sec:mle-asymptotic la trasforma in un errore standard.

::: figure fig:mle-likelihood-n {fig=p2-mle-likelihood-n width=1}
Verosimiglianze binomiali con il 30% di successi in $n = 10$, 40 e 160 prove, ognuna divisa per il proprio massimo. La curva si restringe di circa la metà ogni volta che $n$ quadruplica.
:::

::: pitfall pit:mle-not-probability (La verosimiglianza non è una densità di $\theta$)
La verosimiglianza è una funzione di $\theta$, ma non è una legge di probabilità su $\Theta$. Il suo integrale può essere diverso da 1. Per 7 successi su 20 prove, $\int_0^1 \binom{20}{7} p^7 (1-p)^{13} \, dp = \frac{1}{21}$, per l'integrale beta. Un cambio di parametro rende chiara la differenza. Se scriviamo il modello in termini di $q = p^2$, la verosimiglianza in ogni punto $q$ è la verosimiglianza in $p = \sqrt q$. Una densità di $p$ guadagnerebbe il fattore $\frac{dp}{dq} = \frac{1}{2\sqrt q}$, e la verosimiglianza no. Affermazioni come «$\theta$ sta in questo intervallo con probabilità 0.95» richiedono o il campionamento ripetuto del Capitolo 5 o una legge a priori, come nel Capitolo 7.
:::

::: check chk:mle-likelihood
1. Kenji conta 2, 0, 3 e 1 automobili in quattro minuti, in un modello di Poisson con media $\lambda$. Scrivi $L_4(\lambda)$ e ometti i fattori che non dipendono da $\lambda$.
2. Per la legge uniforme su $(0, \theta)$ e i dati 2 e 5, calcola $L_2(3)$ e $L_2(6)$.
3. Nell'esempio dei semi, quale valore è più verosimile, $p = 0.2$ o $p = 0.5$? Calcola il rapporto tra le verosimiglianze.
:::
