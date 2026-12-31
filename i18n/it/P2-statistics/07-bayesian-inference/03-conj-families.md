---
title: "Famiglie coniugate"
source: content/P2-statistics/07-bayesian-inference/03-conj-families.md
source_hash: "f41f0333"
translator: agent
reviewed_by: ""
---

La legge a priori beta ha funzionato per i dati binomiali perché la verosimiglianza $p^k(1-p)^{n-k}$ ha la stessa forma della densità beta. In questa sezione diamo un nome a questa proprietà e la ritroviamo in altri modelli.

::: definition def:conj-conjugate (Famiglia coniugata)
Sia $\mathcal{P}$ una famiglia di leggi a priori su $\Theta$ per il modello $f(x \mid \theta)$. La famiglia è **coniugata** per il modello se, per ogni legge a priori in $\mathcal{P}$ e per tutti i dati $x$ con $m(x) > 0$, la legge a posteriori appartiene di nuovo a $\mathcal{P}$. Un elemento di una famiglia così è una **legge a priori coniugata**.
:::

::: lean def:conj-conjugate
:::

La famiglia di tutte le leggi su $\Theta$ è coniugata per ogni modello, quindi la definizione è utile solo per famiglie piccole con pochi parametri. In tal caso l'aggiornamento è un'applicazione dai vecchi parametri e dai dati ai nuovi parametri. Il @thm:conj-beta-binomial dice che le leggi beta sono coniugate per i dati binomiali, con l'applicazione $(a, b) \mapsto (a + k, b + n - k)$.

## Leggi a priori gamma per i tassi

::: proposition prop:conj-gamma-poisson (Leggi a priori gamma per dati di Poisson ed esponenziali)
Sia $\lambda \sim \operatorname{Gamma}(a, b)$ con forma $a$ e tasso $b$, e siano $x_1, \dots, x_n$ indipendenti dato $\lambda$, con somma $s = \sum_i x_i$.

1. Se $X_i \sim \operatorname{Poisson}(\lambda)$, la legge a posteriori è $\operatorname{Gamma}(a + s, b + n)$.
2. Se $X_i \sim \operatorname{Exp}(\lambda)$, la legge a posteriori è $\operatorname{Gamma}(a + n, b + s)$.
:::

::: proof
1. $\pi(\lambda \mid x) \propto \lambda^{a-1}e^{-b\lambda} \prod_i e^{-\lambda} \lambda^{x_i} \propto \lambda^{a+s-1}e^{-(b+n)\lambda}$, la densità gamma con forma $a + s$ e tasso $b + n$ a meno di una costante.
2. $\pi(\lambda \mid x) \propto \lambda^{a-1}e^{-b\lambda} \prod_i \lambda e^{-\lambda x_i} = \lambda^{a+n-1}e^{-(b+s)\lambda}$.
:::

::: lean prop:conj-gamma-poisson
:::

Per dati di Poisson la forma conta gli eventi e il tasso conta le unità di esposizione. La media della legge a posteriori è $\frac{a+s}{b+n} = w_n \bar x + (1 - w_n)\frac ab$ con $w_n = \frac{n}{b+n}$, ancora una media pesata della media della legge a priori e della stima di massima verosimiglianza.

::: example ex:conj-horse-kicks (I calci di cavallo)
Bortkiewicz contò i morti per calci di cavallo in 200 anni-corpo dell'esercito prussiano: 109 anni-corpo non ebbero nessun morto, 65 ebbero un morto, 22 ne ebbero due, 3 ne ebbero tre e 1 ne ebbe quattro [@bortkiewicz1898]. Quindi ci sono $s = 122$ morti in $n = 200$ anni-corpo. Prendi la legge a priori $\operatorname{Gamma}(2, 2)$, con media 1 morto per anno-corpo e il peso di 2 anni-corpo. La legge a posteriori è $\operatorname{Gamma}(124, 202)$, con media $0.614$ e deviazione standard $\frac{\sqrt{124}}{202} = 0.055$. La stima di massima verosimiglianza è $0.61$, e la legge a priori l'ha spostata di meno di 0.01 (@fig:conj-gamma-poisson).
:::

::: example ex:conj-bus (In attesa dell'autobus)
Lan misura 10 intervalli tra le partenze degli autobus alla sua fermata. La somma degli intervalli è $s = 85$ minuti. Li modella come variabili $\operatorname{Exp}(\lambda)$ indipendenti, dove $\lambda$ è il tasso di partenze per minuto. La sua legge a priori è $\operatorname{Gamma}(2, 20)$, con media $0.1$, un autobus ogni 10 minuti, e il peso di 2 intervalli in 20 minuti. La parte 2 della @prop:conj-gamma-poisson dà la legge a posteriori $\operatorname{Gamma}(12, 105)$. La sua media è $\frac{12}{105} = 0.114$ partenze per minuto e la sua deviazione standard è $\frac{\sqrt{12}}{105} = 0.033$. Lo stimatore di massima verosimiglianza è $\frac{10}{85} = 0.118$. L'intervallo di credibilità al 95% a code uguali per $\lambda$ è $[0.059, 0.187]$, quindi l'intervallo medio $\frac1\lambda$ appartiene a $[5.3, 16.9]$ minuti con probabilità 0.95.
:::

Qui i ruoli dei due parametri si scambiano. Per dati esponenziali la forma conta le osservazioni e il tasso somma i tempi di attesa. In tutti e due i casi la legge a priori agisce come dati precedenti: $a$ eventi in $b$ unità di tempo.

::: figure fig:conj-gamma-poisson {fig=p2-conj-gamma-poisson width=0.8}
Il tasso $\lambda$ di morti per calci di cavallo per anno-corpo. La legge a priori $\operatorname{Gamma}(2, 2)$ (tratteggiata, ingrandita di 10 volte per renderla visibile) è distribuito su $[0, 3]$. La legge a posteriori $\operatorname{Gamma}(124, 202)$ (linea continua) è un picco stretto a 0.614, accanto alla stima di massima verosimiglianza 0.61 (linea verticale).
:::

## Dati normali con varianza nota

::: theorem thm:conj-normal-normal (Legge a priori normale, dati normali)
Sia $\mu \sim \operatorname{N}(\mu_0, \tau_0^2)$, e siano $X_1, \dots, X_n$ indipendenti $\operatorname{N}(\mu, \sigma^2)$ dato $\mu$, con $\sigma^2$ noto. Dati i dati, $\mu \sim \operatorname{N}(\mu_n, \tau_n^2)$, dove
$$ \frac{1}{\tau_n^2} = \frac{1}{\tau_0^2} + \frac{n}{\sigma^2} , \qquad \mu_n = \tau_n^2 \Big( \frac{\mu_0}{\tau_0^2} + \frac{n \bar x}{\sigma^2} \Big) . $$
:::

::: proof
Poiché $\sum_i (x_i - \mu)^2 = \sum_i (x_i - \bar x)^2 + n(\bar x - \mu)^2$, la verosimiglianza è proporzionale a $\exp\big(-\frac{n(\mu - \bar x)^2}{2\sigma^2}\big)$. Quindi
$$ \pi(\mu \mid x) \propto \exp\Big( -\frac{(\mu - \mu_0)^2}{2\tau_0^2} - \frac{n(\mu - \bar x)^2}{2\sigma^2} \Big) . $$
L'esponente è $-\frac12$ volte un polinomio di secondo grado in $\mu$ con coefficiente principale $\frac{1}{\tau_0^2} + \frac{n}{\sigma^2} = \frac{1}{\tau_n^2}$ e coefficiente lineare $-2\big(\frac{\mu_0}{\tau_0^2} + \frac{n\bar x}{\sigma^2}\big) = -\frac{2\mu_n}{\tau_n^2}$. Completando il quadrato ottieni $-\frac{(\mu - \mu_n)^2}{2\tau_n^2}$ più una costante. Questo è l'esponente della densità $\operatorname{N}(\mu_n, \tau_n^2)$.
:::

::: lean thm:conj-normal-normal
:::

L'inverso di una varianza è una precisione. Il teorema dice che le precisioni si sommano: la precisione della legge a posteriori è la precisione della legge a priori più la precisione $\frac{n}{\sigma^2}$ di $\bar x$. La media della legge a posteriori è la media di $\mu_0$ e $\bar x$ pesata con le loro precisioni.

::: example ex:conj-rice (Sacchi di riso)
Una macchina riempie sacchi di riso e il peso di un sacco è normale con deviazione standard nota $\sigma = 4$ g. La legge a priori di Ana per la media $\mu$ è $\operatorname{N}(1000, 3^2)$ g. Nove sacchi hanno peso medio $\bar x = 1004.2$ g. Le precisioni sono $\frac19 = 0.111$ e $\frac{9}{16} = 0.5625$, con somma $0.674$. Quindi $\tau_n^2 = 1.485$, $\tau_n = 1.22$ g e $\mu_n = 0.165 \cdot 1000 + 0.835 \cdot 1004.2 = 1003.51$ g (@fig:conj-normal-normal).
:::

::: figure fig:conj-normal-normal {fig=p2-conj-normal-normal width=0.8}
Sacchi di riso di Ana. La legge a priori $\operatorname{N}(1000, 9)$ (tratteggiata), la verosimiglianza di $\mu$ a partire da nove sacchi, come densità $\operatorname{N}(1004.2, \frac{16}{9})$ (linea punteggiata), e la legge a posteriori $\operatorname{N}(1003.51, 1.485)$ (linea continua). La legge a posteriori è più stretta di tutte e due, poiché le precisioni si sommano.
:::

## Più categorie

Per dati in $m$ categorie con probabilità $p = (p_1, \dots, p_m)$, i conteggi $(n_1, \dots, n_m)$ hanno una legge multinomiale e la verosimiglianza è $\prod_j p_j^{n_j}$. La legge di Dirichlet $\operatorname{Dir}(a_1, \dots, a_m)$ sul simplesso $\{p_j \ge 0, \sum_j p_j = 1\}$ ha densità proporzionale a $\prod_j p_j^{a_j - 1}$. Lo stesso calcolo del @thm:conj-beta-binomial dà la legge a posteriori $\operatorname{Dir}(a_1 + n_1, \dots, a_m + n_m)$. Per $m = 2$ si ritrova la coppia beta-binomiale.

## Famiglie esponenziali

Le coppie qui sopra sono tutte casi particolari di un unico teorema. Scrivi il modello come famiglia esponenziale in forma naturale (@def:pest-exponential-family), $f(x \mid \eta) = h(x) \exp(\eta \cdot T(x) - A(\eta))$.

::: theorem thm:conj-expfam-conjugate (Leggi a priori coniugate di una famiglia esponenziale)
Per $\nu \in \mathbb{R}^k$ e $n_0 > 0$ con $c(\nu, n_0) = \int \exp(\eta \cdot \nu - n_0 A(\eta)) \, d\eta < \infty$, sia
$$ \pi(\eta \mid \nu, n_0) = \frac{\exp(\eta \cdot \nu - n_0 A(\eta))}{c(\nu, n_0)} . $$
Dati $x_1, \dots, x_n$ indipendenti dal modello, la legge a posteriori è $\pi(\eta \mid \nu + \sum_i T(x_i), \, n_0 + n)$. Quindi questa famiglia è coniugata.
:::

::: lean thm:conj-expfam-conjugate
:::

La dimostrazione è nell'@exr:conj-expfam. La legge a priori agisce come $n_0$ osservazioni precedenti con totale $\nu$ della statistica sufficiente. I dati entrano nella legge a posteriori solo attraverso $\sum_i T(x_i)$, la statistica sufficiente della @prop:pest-expfam-sufficient. Per un modello di Bernoulli nel parametro $p$, la legge a priori del teorema diventa una legge beta (@exr:conj-expfam).

::: pitfall pit:conj-parameter-change (Una densità dipende dal parametro)
Una densità a priori cambia quando si cambia il parametro. Il teorema mette una densità su $\eta = \ln \frac{p}{1-p}$, e la densità corrispondente per $p$ ha un fattore aggiuntivo $\big|\frac{d\eta}{dp}\big| = \frac{1}{p(1-p)}$. Una legge a priori che è uniforme in un parametro non lo è in un altro (@exr:conj-flat-logit).
:::

::: check chk:conj-families
1. Quindici chiamate arrivano in 5 ore, come processo di Poisson con tasso $\lambda$ all'ora. Determina la legge a posteriori dalla legge a priori $\operatorname{Gamma}(3, 1)$ e la sua media.
2. Nel @thm:conj-normal-normal, qual è la legge a posteriori per $\tau_0 \to \infty$?
:::
