---
title: Le leggi gamma e beta
source: content/P1-probability/06-continuous-distributions/04-cl-gamma-beta.md
source_hash: "4f86ec32"
translator: agent
reviewed_by: ""
---

Al servizio di assistenza le chiamate arrivano con un tasso di 3 al minuto. L'attesa per la prima chiamata è $\operatorname{Exp}(3)$. Quanto dura l'attesa per la terza chiamata? Nel Capitolo 5 l'attesa per l'$r$-esimo successo aveva la legge binomiale negativa. Il suo limite nel modello a intervalli è la legge gamma. La legge beta descrive una proporzione tra 0 e 1.

## L'attesa dell'evento r-esimo

Prendi il modello a intervalli della @sec:dl-rare-events con il tasso $\lambda$, e sia $T_r^{(n)}$ il tempo dell'$r$-esimo evento. L'$r$-esimo evento arriva dopo il tempo $t$ esattamente quando arrivano al più $r - 1$ eventi entro $t$. Quindi, con il conteggio $N_n(t)$ della @prop:dl-slots-limit,
$$ \mathbb{P}\big( T_r^{(n)} > t \big) = \mathbb{P}\big( N_n(t) \le r - 1 \big) \to \sum_{k=0}^{r-1} e^{-\lambda t} \frac{(\lambda t)^k}{k!} \qquad (n \to \infty) , $$
perché ognuna delle $r$ probabilità $\mathbb{P}(N_n(t) = k)$ tende alla probabilità di Poisson. Chiama il limite $Q(t)$, per $t \ge 0$. La sua derivata è una somma telescopica:
$$ Q'(t) = \sum_{k=0}^{r-1} \Big( -\lambda e^{-\lambda t} \frac{(\lambda t)^k}{k!} + \lambda e^{-\lambda t} \frac{(\lambda t)^{k-1}}{(k-1)!} \Big) = -\lambda e^{-\lambda t} \frac{(\lambda t)^{r-1}}{(r-1)!} , $$
dove il secondo termine è assente per $k = 0$. Quindi $1 - Q$ è una funzione di ripartizione con densità $\lambda^r t^{r-1} e^{-\lambda t} / (r - 1)!$ su $(0, \infty)$. Per $r = 1$ questa è la densità esponenziale. Il fattoriale $(r - 1)! = \Gamma(r)$ suggerisce di sostituire $r$ con un esponente reale.

## La legge gamma

::: definition def:gamma-law (Distribuzione gamma)
Sia $\alpha > 0$ e $\lambda > 0$. Una variabile aleatoria $X$ ha la **distribuzione gamma** con forma $\alpha$ e tasso $\lambda$ se ha densità
$$ f(x) = \begin{cases} \dfrac{\lambda^\alpha}{\Gamma(\alpha)} \, x^{\alpha - 1} e^{-\lambda x} , & x > 0 , \\[1ex] 0 , & x \le 0 . \end{cases} $$
Scrivi $X \sim \operatorname{Gamma}(\alpha, \lambda)$.
:::

::: lean def:gamma-law
:::

La sostituzione $t = \lambda x$ trasforma $\int_0^\infty \lambda^\alpha x^{\alpha - 1} e^{-\lambda x} \, dx$ in $\int_0^\infty t^{\alpha - 1} e^{-t} \, dt = \Gamma(\alpha)$, quindi $f$ è una densità. La legge $\operatorname{Gamma}(1, \lambda)$ è $\operatorname{Exp}(\lambda)$. Per un intero $\alpha = r$, la legge è la legge limite dell'attesa per l'$r$-esimo evento, che abbiamo trovato sopra. Il Capitolo 7 dimostra che una somma di $r$ variabili indipendenti $\operatorname{Exp}(\lambda)$ ha legge $\operatorname{Gamma}(r, \lambda)$, l'analogo continuo della @prop:dl-negative-binomial-sum.

Il parametro $\alpha$ decide la forma della densità (@fig:cl-gamma). Per $\alpha < 1$ la densità non è limitata vicino a 0. Per $\alpha = 1$ decresce dal valore $\lambda$ in 0. Per $\alpha > 1$ parte da 0, cresce fino al suo valore massimo in $(\alpha - 1)/\lambda$, e poi decresce di nuovo. Il tasso cambia solo la scala: se $X \sim \operatorname{Gamma}(\alpha, \lambda)$ e $c > 0$, allora $cX \sim \operatorname{Gamma}(\alpha, \lambda / c)$, per il @thm:density-transform con $g(x) = cx$ su $(0, \infty)$.

::: figure fig:cl-gamma {fig=p1-gamma-family width=1}
Densità gamma. (a) $\operatorname{Gamma}(\alpha, 1)$ per $\alpha = \frac12$, 1, 2 e 5. (b) $\operatorname{Gamma}(\alpha, \alpha)$ per $\alpha = 1$, 4 e 16. Tutte e tre hanno media 1, e la varianza $1/\alpha$ rende la campana più stretta al crescere di $\alpha$.
:::

::: theorem thm:gamma-mean-variance (Momenti della legge gamma)
Sia $X \sim \operatorname{Gamma}(\alpha, \lambda)$ e sia $s > -\alpha$ reale. Allora
$$ \mathbb{E}[X^s] = \frac{\Gamma(\alpha + s)}{\Gamma(\alpha) \, \lambda^s} . $$
In particolare $\mathbb{E}[X] = \dfrac{\alpha}{\lambda}$ e $\operatorname{Var}(X) = \dfrac{\alpha}{\lambda^2}$.
:::

::: proof
Per il @thm:lotus e la sostituzione $t = \lambda x$,
$$ \mathbb{E}[X^s] = \frac{\lambda^\alpha}{\Gamma(\alpha)} \int_0^\infty x^{\alpha + s - 1} e^{-\lambda x} \, dx = \frac{\lambda^\alpha}{\Gamma(\alpha)} \cdot \frac{1}{\lambda^{\alpha + s}} \int_0^\infty t^{\alpha + s - 1} e^{-t} \, dt = \frac{\Gamma(\alpha + s)}{\Gamma(\alpha) \, \lambda^s} , $$
dove l'integrale converge perché $\alpha + s > 0$. Per la media e la varianza serve $\Gamma(x + 1) = x \Gamma(x)$ per $x > 0$ reale. Integra $t^x e^{-t}$ per parti su $[c, b]$ con $0 < c < b$, come nella dimostrazione della @prop:gamma-factorial: i termini al bordo $c^x e^{-c}$ e $b^x e^{-b}$ tendono a 0, e $x \int_c^b t^{x-1} e^{-t} \, dt$ tende a $x \Gamma(x)$ (@exr:tech-gamma-recursion). Quindi $\mathbb{E}[X] = \Gamma(\alpha + 1) / (\Gamma(\alpha) \lambda) = \alpha / \lambda$ e $\mathbb{E}[X^2] = (\alpha + 1) \alpha / \lambda^2$. Per la @prop:variance-formula, $\operatorname{Var}(X) = (\alpha^2 + \alpha - \alpha^2) / \lambda^2 = \alpha / \lambda^2$.
:::

::: lean thm:gamma-mean-variance
:::

Per l'attesa della $r$-esima chiamata, la media e la varianza sono $r$ volte quelle di una singola attesa. Il Capitolo 7 spiega questo risultato con somme di attese indipendenti.

::: example ex:cl-third-call (Un esempio svolto: la terza chiamata)
Le chiamate arrivano con tasso $\lambda = 3$ al minuto. Trova la probabilità che la terza chiamata arrivi dopo più di un minuto, e la media e la deviazione standard del suo tempo.

Il tempo è $T_3 \sim \operatorname{Gamma}(3, 3)$. Dalla coda $Q$ di prima, con $\lambda t = 3$,
$$ \mathbb{P}(T_3 > 1) = e^{-3} \Big( 1 + 3 + \frac{9}{2} \Big) = 8.5 \, e^{-3} \approx 0.423 . $$
Quindi nel 42% dei minuti il servizio riceve al massimo due chiamate. Per il @thm:gamma-mean-variance la media è $\frac33 = 1$ minuto, e la deviazione standard è $\sqrt 3 / 3 \approx 0.58$ minuti.
:::

Un controesempio: un ufficio riceve email con un tasso di 3 al minuto, ma arrivano a raffiche. I conteggi in intervalli disgiunti non sono indipendenti, quindi l'attesa per la terza email non è gamma.

## La funzione beta e la legge beta

Una macchina riempie bottiglie, e una parte delle bottiglie resta poco piena. Questa frazione cambia da un giorno all'altro, e le leggi beta la descrivono. Le leggi beta nascono anche da numeri uniformi. Se $U_1, \ldots, U_n$ sono indipendenti e uniformi su $[0, 1]$, il loro massimo $M$ ha funzione di ripartizione $x^n$ su $[0, 1]$, e densità $n x^{n-1}$ (@exr:rv-max-uniforms). Questa densità ha la forma $x^{\alpha - 1} (1 - x)^{\beta - 1}$ a meno di una costante, con $\alpha = n$ e $\beta = 1$.

Per $\alpha > 0$ e $\beta > 0$ la funzione beta è
$$ \mathrm{B}(\alpha, \beta) = \int_0^1 x^{\alpha - 1} (1 - x)^{\beta - 1} \, dx . $$ {#eq:cl-beta-function}
L'integrale è improprio in 0 quando $\alpha < 1$ e in 1 quando $\beta < 1$. Converte per confronto (@prop:improper-comparison): su $(0, \frac12]$ la funzione integranda è al più $2^{\lvert \beta - 1 \rvert} x^{\alpha - 1}$, e su $[\frac12, 1)$ è al più $2^{\lvert \alpha - 1 \rvert} (1 - x)^{\beta - 1}$.

::: proposition prop:cl-beta-function (La funzione beta)
Siano $\alpha, \beta > 0$. Allora:

1. $\mathrm{B}(\alpha, \beta) = \mathrm{B}(\beta, \alpha)$;
2. $\mathrm{B}(\alpha + 1, \beta) = \dfrac{\alpha}{\alpha + \beta} \, \mathrm{B}(\alpha, \beta)$;
3. per interi $m, n \ge 1$, $\mathrm{B}(m, n) = \dfrac{(m - 1)! \, (n - 1)!}{(m + n - 1)!}$.
:::

::: proof
1. Sostituisci $x = 1 - u$ nell'@eq:cl-beta-function, su $[c, d]$ con $0 < c < d < 1$, e fai tendere $c \to 0$ e $d \to 1$.
2. Poiché $x^{\alpha} = x^{\alpha - 1} - x^{\alpha - 1}(1 - x)$, si ha $\mathrm{B}(\alpha + 1, \beta) = \mathrm{B}(\alpha, \beta) - \mathrm{B}(\alpha, \beta + 1)$. Ora integra $\mathrm{B}(\alpha + 1, \beta)$ per parti su $[c, d]$, con i fattori $x^\alpha$ e $(1 - x)^{\beta - 1} = \big( -(1 - x)^\beta / \beta \big)'$:
$$ \int_c^d x^\alpha (1 - x)^{\beta - 1} \, dx = \Big[ -\frac{x^\alpha (1 - x)^\beta}{\beta} \Big]_c^d + \frac{\alpha}{\beta} \int_c^d x^{\alpha - 1} (1 - x)^\beta \, dx . $$
Per $c \to 0$ e $d \to 1$ la parentesi quadra tende a 0, poiché $\alpha, \beta > 0$. Quindi $\mathrm{B}(\alpha + 1, \beta) = \frac\alpha\beta \mathrm{B}(\alpha, \beta + 1) = \frac\alpha\beta \big( \mathrm{B}(\alpha, \beta) - \mathrm{B}(\alpha + 1, \beta) \big)$. Risolvi rispetto a $\mathrm{B}(\alpha + 1, \beta)$: è uguale a $\frac{\alpha}{\alpha + \beta} \mathrm{B}(\alpha, \beta)$.
3. Per $m = 1$, $\mathrm{B}(1, n) = \int_0^1 (1 - x)^{n - 1} \, dx = \frac1n = \frac{(n - 1)!}{n!}$. Se la formula vale per $m$, allora la parte 2 dà $\mathrm{B}(m + 1, n) = \frac{m}{m + n} \cdot \frac{(m - 1)! (n - 1)!}{(m + n - 1)!} = \frac{m! \, (n - 1)!}{(m + n)!}$, che è la formula per $m + 1$.
:::

::: lean prop:cl-beta-function
:::

La parte 3 suggerisce l'identità generale
$$ \mathrm{B}(\alpha, \beta) = \frac{\Gamma(\alpha) \, \Gamma(\beta)}{\Gamma(\alpha + \beta)} , $$ {#eq:cl-beta-gamma}
che vale per tutti $\alpha, \beta > 0$. La sua dimostrazione scrive $\Gamma(\alpha)\Gamma(\beta)$ come un integrale su un quadrante e cambia le variabili. Il Capitolo 7 la dà, con le densità congiunte che servono.

::: definition def:beta-law (Distribuzione beta)
Siano $\alpha > 0$ e $\beta > 0$. Una variabile aleatoria $X$ ha la **distribuzione beta** con parametri $\alpha$ e $\beta$ se ha densità
$$ f(x) = \begin{cases} \dfrac{x^{\alpha - 1} (1 - x)^{\beta - 1}}{\mathrm{B}(\alpha, \beta)} , & 0 < x < 1 , \\[1ex] 0 , & \text{altrimenti.} \end{cases} $$
Scrivi $X \sim \operatorname{Beta}(\alpha, \beta)$.
:::

::: lean def:beta-law
:::

La legge $\operatorname{Beta}(1, 1)$ è $\operatorname{Unif}(0, 1)$. Il massimo di $n$ numeri uniformi indipendenti è $\operatorname{Beta}(n, 1)$, poiché $\mathrm{B}(n, 1) = \frac1n$. Se $X \sim \operatorname{Beta}(\alpha, \beta)$, allora $1 - X \sim \operatorname{Beta}(\beta, \alpha)$, per il @thm:density-transform e la parte 1 della @prop:cl-beta-function. La @fig:cl-beta mostra le forme. Per $\alpha = \beta$ la densità è simmetrica rispetto a $\frac12$. È a U quando tutti e due i parametri sono minori di 1, e ha un solo massimo quando tutti e due sono maggiori di 1.

::: figure fig:cl-beta {fig=p1-beta-family width=1}
Densità beta. (a) Le leggi simmetriche $\operatorname{Beta}(a, a)$ per $a = \frac12$, 1, 2 e 8: una forma a U, la densità uniforme piatta, un massimo e un massimo stretto attorno a $\frac12$. (b) $\operatorname{Beta}(2, 5)$ e la sua immagine speculare $\operatorname{Beta}(5, 2)$, con le loro medie $\frac27$ e $\frac57$ indicate.
:::

::: proposition prop:cl-beta-moments (Media e varianza della legge beta)
Se $X \sim \operatorname{Beta}(\alpha, \beta)$, allora
$$ \mathbb{E}[X] = \frac{\alpha}{\alpha + \beta} , \qquad \operatorname{Var}(X) = \frac{\alpha \beta}{(\alpha + \beta)^2 (\alpha + \beta + 1)} . $$
:::

::: proof
Per il @thm:lotus, $\mathbb{E}[X] = \mathrm{B}(\alpha + 1, \beta) / \mathrm{B}(\alpha, \beta) = \frac{\alpha}{\alpha + \beta}$, per la parte 2 della @prop:cl-beta-function. Applica la parte 2 due volte: $\mathbb{E}[X^2] = \mathrm{B}(\alpha + 2, \beta) / \mathrm{B}(\alpha, \beta) = \frac{(\alpha + 1) \alpha}{(\alpha + \beta + 1)(\alpha + \beta)}$. Quindi
$$ \operatorname{Var}(X) = \frac{\alpha (\alpha + 1)}{(\alpha + \beta)(\alpha + \beta + 1)} - \frac{\alpha^2}{(\alpha + \beta)^2} = \frac{\alpha \big( (\alpha + 1)(\alpha + \beta) - \alpha (\alpha + \beta + 1) \big)}{(\alpha + \beta)^2 (\alpha + \beta + 1)} , $$
e la parentesi nel numeratore è $\beta$.
:::

::: lean prop:cl-beta-moments
:::

La media di $\operatorname{Beta}(\alpha, \beta)$ è la frazione di $\alpha$ in $\alpha + \beta$. Quando tutti e due i parametri crescono con un rapporto fisso, la varianza tende a 0 e la legge si concentra vicino alla sua media.

::: pitfall pit:cl-gamma-parameters (Due gamma e due convenzioni)
La funzione gamma $\Gamma(x)$ è un numero per ogni $x > 0$. La legge gamma $\operatorname{Gamma}(\alpha, \lambda)$ è una distribuzione, e $\Gamma(\alpha)$ è solo la sua costante di normalizzazione. Inoltre, il secondo parametro della legge gamma è un tasso in questo libro e in Mathlib (`ProbabilityTheory.gammaMeasure a r`), ma molti libri e programmi usano la scala $\theta = 1/\lambda$. Controlla la convenzione prima di usare una formula o un programma.
:::

::: check chk:cl-gamma-beta
1. Sia $X \sim \operatorname{Gamma}(4, 2)$. Trova $\mathbb{E}[X]$, $\operatorname{Var}(X)$ e $\mathbb{E}[1/X]$.
2. Calcola $\mathrm{B}(2, 3)$ e la densità di $\operatorname{Beta}(2, 3)$. Trova la sua media e il suo valore massimo.
3. Dieci numeri indipendenti sono uniformi su $[0, 1]$. Trova la legge del loro massimo e la probabilità che il massimo sia minore di 0.8.
:::
