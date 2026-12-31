---
title: Famiglie esponenziali
source: content/P2-statistics/03-point-estimation/06-pest-exponential-families.md
source_hash: "c73d371d"
translator: agent
reviewed_by: ""
---

Nell'@ex:pest-factorization-cases i modelli di Bernoulli, normale ed esponenziale avevano statistiche sufficienti di dimensione fissa: una o due somme, indipendentemente dalla dimensione del campione. In ogni caso il logaritmo della densità è una somma di prodotti di una funzione di $\theta$ e una funzione di $x$. Modelli di questa forma si chiamano famiglie esponenziali e comprendono la maggior parte delle leggi classiche di P1.

## La definizione

::: definition def:pest-exponential-family (Famiglia esponenziale)
Un modello $\{P_\theta : \theta \in \Theta\}$ con funzioni di massa o densità $f(x; \theta)$ è una **famiglia esponenziale** a $k$ parametri quando
$$ f(x; \theta) = h(x) \exp\Big( \sum_{j=1}^k \eta_j(\theta) \, T_j(x) - B(\theta) \Big) $$
per ogni $x$ e $\theta$, per opportune funzioni $h \ge 0$, $T_1, \dots, T_k$ di $x$ e $\eta_1, \dots, \eta_k$, $B$ di $\theta$. Quando si usa $\eta = (\eta_1, \dots, \eta_k)$ direttamente come parametro, la famiglia assume la sua forma naturale
$$ f(x; \eta) = h(x) \exp\big( \eta \cdot T(x) - A(\eta) \big) , \qquad A(\eta) = \ln \int h(x) \, e^{\eta \cdot T(x)} \, dx , $$
con una somma al posto dell'integrale nel caso di funzioni di massa. Allora $\eta$ è il **parametro naturale** e $A$ è il **log-normalizzatore**. Lo spazio dei parametri naturali è l'insieme degli $\eta$ con $A(\eta) < \infty$.
:::

::: lean def:pest-exponential-family
:::

La funzione $A$ non è una scelta libera. È il logaritmo della costante che rende $f$ una funzione di massa o di densità, quindi è determinata da $h$ e $T$. L'insieme dove $h(x) > 0$ è lo stesso per tutti i parametri. Questa è una restrizione forte, alla quale torniamo nel @pit:pest-expfam-support.

::: example ex:pest-expfam-cases
1. Bernoulli. $p^x (1 - p)^{1 - x} = \exp\big( x \ln \frac{p}{1 - p} + \ln(1 - p) \big)$ per $x \in \{0, 1\}$ e $0 < p < 1$. Quindi $T(x) = x$, $h = 1$ e il parametro naturale è il log-odds $\eta = \ln \frac{p}{1-p}$. Allora $1 - p = \frac{1}{1 + e^\eta}$ e $A(\eta) = \ln(1 + e^\eta)$.
2. Poisson. $e^{-\lambda} \frac{\lambda^x}{x!} = \frac{1}{x!} \exp(x \ln \lambda - \lambda)$. Quindi $T(x) = x$, $h(x) = \frac{1}{x!}$, $\eta = \ln \lambda$ e $A(\eta) = e^\eta$.
3. Esponenziale. $\lambda e^{-\lambda x} = \exp(-\lambda x + \ln \lambda)$ per $x > 0$. Quindi $T(x) = x$, $\eta = -\lambda$ e $A(\eta) = -\ln(-\eta)$ per $\eta < 0$.
4. Normale.
$$ \frac{1}{\sqrt{2\pi}\sigma} e^{-(x - \mu)^2 / (2\sigma^2)} = \frac{1}{\sqrt{2\pi}} \exp\Big( \frac{\mu}{\sigma^2} x - \frac{1}{2\sigma^2} x^2 - \frac{\mu^2}{2\sigma^2} - \ln \sigma \Big) . $$
Quindi $k = 2$, $T(x) = (x, x^2)$ e $\eta = \big( \frac{\mu}{\sigma^2}, -\frac{1}{2\sigma^2} \big)$.
5. Gamma. $\frac{\beta^\alpha}{\Gamma(\alpha)} x^{\alpha - 1} e^{-\beta x} = \frac1x \exp\big( \alpha \ln x - \beta x + \alpha \ln\beta - \ln \Gamma(\alpha) \big)$ per $x > 0$, con $T(x) = (\ln x, x)$ e $\eta = (\alpha, -\beta)$.
:::

La legge beta è una famiglia a due parametri con $T(x) = (\ln x, \ln(1 - x))$ (@exr:pest-beta-family).

## Statistiche sufficienti e momenti

Un campione da una famiglia esponenziale è a sua volta una famiglia esponenziale, e il teorema di fattorizzazione dà direttamente la sua statistica sufficiente.

::: proposition prop:pest-expfam-sufficient (Statistica sufficiente di una famiglia esponenziale)
Siano $X_1, \dots, X_n$ un campione da una famiglia esponenziale a $k$ parametri come nella @def:pest-exponential-family. Allora il campione ha funzione congiunta
$$ \prod_{i=1}^n f(x_i; \theta) = \Big( \prod_{i=1}^n h(x_i) \Big) \exp\Big( \sum_{j=1}^k \eta_j(\theta) \sum_{i=1}^n T_j(x_i) - n B(\theta) \Big) , $$
e il vettore delle somme $\big( \sum_i T_1(X_i), \dots, \sum_i T_k(X_i) \big)$ è sufficiente per $\theta$.
:::

::: proof
Il prodotto delle esponenziali è l'esponenziale della somma, il che dà la formula. Ha la forma $g(t(x); \theta) \, h_n(x)$ del @thm:pest-factorization, con $t(x)$ il vettore delle somme, $h_n(x) = \prod_i h(x_i)$ e $g(t; \theta) = \exp\big( \sum_j \eta_j(\theta) t_j - n B(\theta) \big)$.
:::

::: lean prop:pest-expfam-sufficient
:::

Quindi per ogni $n$ i dati si riducono a $k$ numeri: $\sum_i X_i$ per i modelli di Bernoulli, Poisson ed esponenziale, $(\sum_i X_i, \sum_i X_i^2)$ per il modello normale e $(\sum_i \ln X_i, \sum_i X_i)$ per il modello gamma.

Il log-normalizzatore contiene i momenti di $T$. La @fig:pest-expfam lo mostra per il modello di Poisson.

::: proposition prop:pest-expfam-moments (Momenti dal log-normalizzatore)
Sia $f(x; \eta) = h(x) \exp(\eta \, T(x) - A(\eta))$ una famiglia a un parametro in forma naturale, e sia $\eta$ un punto interno dello spazio dei parametri naturali. Allora $T$ ha una funzione generatrice dei momenti in un intorno di 0, e
$$ E_\eta T = A'(\eta) , \qquad \operatorname{Var}_\eta T = A''(\eta) . $$
In particolare $A$ è convessa sull'interno dello spazio dei parametri naturali.
:::

::: proof
Scriviamo la dimostrazione per le densità; per le funzioni di massa si sostituiscono gli integrali con somme. Per $s$ così piccolo che $\eta + s$ appartiene allo spazio dei parametri naturali,
$$ E_\eta e^{sT} = \int h(x) \, e^{(\eta + s) T(x) - A(\eta)} \, dx = e^{A(\eta + s) - A(\eta)} \int h(x) \, e^{(\eta + s) T(x) - A(\eta + s)} \, dx = e^{A(\eta + s) - A(\eta)} , $$
perché l'ultimo integrale è la massa totale della legge con parametro $\eta + s$. Quindi la funzione generatrice dei momenti $M(s) = e^{A(\eta + s) - A(\eta)}$ di $T$ è finita in un intorno di $s = 0$ (@def:mgf). Allora $M$ ha derivate di ogni ordine in 0, e così pure $A(\eta + s) = A(\eta) + \ln M(s)$. Per il @thm:mgf-moments, $E_\eta T = M'(0) = A'(\eta)$ e $E_\eta T^2 = M''(0) = A''(\eta) + A'(\eta)^2$. Quindi $\operatorname{Var}_\eta T = A''(\eta) \ge 0$ e $A$ è convessa.
:::

::: lean prop:pest-expfam-moments
:::

::: figure fig:pest-expfam {fig=p2-pest-expfam width=0.75}
Il log-normalizzatore $A(\eta) = e^\eta$ del modello di Poisson in forma naturale. Per $\eta = \ln 2$, il parametro di $\operatorname{Poisson}(2)$, la retta tangente ha pendenza $A'(\ln 2) = 2$, la media della legge. La curvatura $A''(\ln 2) = 2$ è la varianza.
:::

Per il modello di Poisson, $A(\eta) = e^\eta$, quindi $A'(\eta) = A''(\eta) = e^\eta = \lambda$: la media e la varianza sono tutte e due $\lambda$, come nel @thm:poisson-mean-variance. Le derivate di un'unica funzione danno la media e la varianza, senza somme né integrali.

La proposizione mette inoltre in relazione la famiglia con il metodo dei momenti. In una famiglia a un parametro l'equazione dei momenti per $T$ è
$$ A'(\hat\eta) = \frac1n \sum_{i=1}^n T(X_i) . $$
Poiché $A'' > 0$ quando $T$ non è costante, $A'$ è crescente e questa equazione ha al massimo una soluzione. Il Capitolo 4 mostra che questa soluzione coincide con lo stimatore di massima verosimiglianza, quindi nelle famiglie esponenziali i due metodi coincidono.

::: pitfall pit:pest-expfam-support (Un supporto variabile non è una famiglia esponenziale)
La legge uniforme su $(0, \theta)$ ha densità $\frac1\theta 1\{0 < x < \theta\}$. L'indicatrice dipende insieme da $\theta$ e $x$ e non si può scrivere nella forma $h(x) \exp(\eta(\theta) T(x) - B(\theta))$. In questa forma l'insieme dove la densità è positiva è l'insieme dove $h > 0$, che non cambia al variare di $\theta$. Quindi il modello uniforme non è una famiglia esponenziale, benché abbia la statistica sufficiente unidimensionale $M_n$.
:::

::: check chk:pest-exponential-families
1. Scrivi la legge geometrica $(1 - p)^{k-1} p$, $k = 1, 2, \dots$, come famiglia esponenziale. Indica $T$, $\eta$ e $A(\eta)$.
2. Usa $A(\eta) = \ln(1 + e^\eta)$ per trovare la varianza di una variabile di Bernoulli come funzione di $p$.
3. Il modello $\{\mathcal{N}(\theta, \theta^2) : \theta > 0\}$ è una famiglia esponenziale? Indica $T$.
:::
