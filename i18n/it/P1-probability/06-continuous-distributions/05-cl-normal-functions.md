---
title: Leggi derivate dalla legge normale
source: content/P1-probability/06-continuous-distributions/05-cl-normal-functions.md
source_hash: "a56b9c88"
translator: agent
reviewed_by: ""
---

Un giocatore lancia dardi verso il centro di un bersaglio. Gli errori orizzontale e verticale sono indipendenti e normali standard, in una certa unità di misura. La distanza dal centro è $R = \sqrt{X^2 + Y^2}$. Qual è la sua legge? Questa sezione studia le leggi chi-quadrato, di Cauchy e log-normale.

## La legge chi-quadrato

Sia $Z \sim \mathcal{N}(0, 1)$. Il suo quadrato $Z^2$ è non negativo e la sua densità è
$$ f_{Z^2}(y) = \frac{1}{\sqrt{2\pi y}} \, e^{-y/2} , \qquad y > 0 , $$
per il metodo dell'@ex:rv-square (@exr:cl-normal-square chiede la dimostrazione). A meno di una costante, questa è $y^{1/2 - 1} e^{-y/2}$, una densità gamma con la forma $\frac12$ e il tasso $\frac12$. Poiché $\Gamma(\frac12) = \sqrt\pi$ (@ex:tech-gamma-half), anche le costanti coincidono. Le somme di questi quadrati danno la famiglia successiva.

::: definition def:cl-chi-squared (Distribuzione chi-quadrato)
Sia $k \ge 1$ un intero. La **distribuzione chi-quadrato** con $k$ gradi di libertà è $\operatorname{Gamma}(\frac{k}{2}, \frac12)$, la legge con densità
$$ f(x) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \, x^{k/2 - 1} e^{-x/2} , \qquad x > 0 , $$
e $f(x) = 0$ per $x \le 0$. Scrivi $\chi^2(k)$.
:::

::: lean def:cl-chi-squared
:::

Per il @thm:gamma-mean-variance, $\chi^2(k)$ ha media $\frac{k/2}{1/2} = k$ e varianza $\frac{k/2}{1/4} = 2k$. La legge $\chi^2(2)$ è $\operatorname{Gamma}(1, \frac12) = \operatorname{Exp}(\frac12)$. La @fig:cl-chi-squared mostra le densità per alcuni valori di $k$. Il Capitolo 7 dimostra che una somma di variabili gamma indipendenti con lo stesso tasso è gamma, con le forme sommate. Con l'@exr:cl-normal-square questo dà il fatto seguente, che usiamo qui solo negli esempi.

Se $Z_1, \ldots, Z_k$ sono indipendenti e normali standard, allora $Z_1^2 + \cdots + Z_k^2 \sim \chi^2(k)$.

Il riquadro (b) della @fig:cl-chi-squared verifica il fatto per $k = 3$ con una simulazione. Karl Pearson scoprì la legge chi-quadrato nel 1900, come legge della sua misura di adattamento tra valori osservati e attesi [@pearson1900]. Questa misura è la somma $\sum (\text{osservato} - \text{previsto})^2 / \text{previsto}$ della @sec:dl-rare-events.

::: figure fig:cl-chi-squared {fig=p1-chi-squared width=1}
(a) Le densità chi-quadrato per $k = 1$, 2, 3 e 6 gradi di libertà. La densità di $\chi^2(1)$ è illimitata in 0, $\chi^2(2)$ è esponenziale, e per $k \ge 3$ il picco è in $k - 2$. (b) Un istogramma di 20000 valori simulati di $Z_1^2 + Z_2^2 + Z_3^2$, con $Z_i$ normali standard indipendenti, normalizzato ad area 1. La curva è la densità di $\chi^2(3)$.
:::

::: example ex:cl-dart (Un esempio svolto: il dardo)
Gli errori $X$ e $Y$ di un dardo sono indipendenti e $\mathcal{N}(0, 1)$, in centimetri. Trova la probabilità che il dardo atterri a più di 2 cm dal centro, e la distanza mediana.

Il quadrato della distanza è $R^2 = X^2 + Y^2 \sim \chi^2(2) = \operatorname{Exp}(\frac12)$. Quindi $\mathbb{P}(R > 2) = \mathbb{P}(R^2 > 4) = e^{-4/2} = e^{-2} \approx 0.135$. La mediana $m$ di $R$ soddisfa $\mathbb{P}(R^2 > m^2) = e^{-m^2/2} = \frac12$, quindi $m = \sqrt{2 \ln 2} \approx 1.18$ cm.
:::

Un controesempio: se $X \sim \mathcal{N}(1, 1)$, allora $X^2$ non è chi-quadrato. La sua media è $\mathbb{E}[X^2] = 1 + 1 = 2$, mentre $\chi^2(1)$ ha media 1. La legge chi-quadrato richiede variabili normali standard, con media 0 e varianza 1.

## La legge di Cauchy

Un faro si trova alla distanza $\gamma$ da una riva rettilinea, di fronte al punto $x_0$ della riva. La sua lampada ruota e in un momento casuale manda un lampo in una direzione che forma un angolo $\Theta$ con la perpendicolare, uniforme in $(-\frac\pi2, \frac\pi2)$. Il lampo colpisce la riva nel punto $x_0 + \gamma \tan \Theta$. Il Capitolo 4 ha incontrato la legge di $\tan\Theta$ come legge di Cauchy standard (@ex:exp-cauchy).

::: definition def:cauchy-law (Distribuzione di Cauchy)
Sia $x_0 \in \mathbb{R}$ e $\gamma > 0$. Una variabile aleatoria $X$ ha la **distribuzione di Cauchy** con centro $x_0$ e scala $\gamma$ se ha densità
$$ f(x) = \frac{\gamma}{\pi \big( \gamma^2 + (x - x_0)^2 \big)} , \qquad x \in \mathbb{R} . $$
Scrivi $X \sim \operatorname{Cauchy}(x_0, \gamma)$. La legge $\operatorname{Cauchy}(0, 1)$ è la legge di Cauchy standard.
:::

::: lean def:cauchy-law
:::

::: proposition prop:cl-cauchy-tangent (Il faro)
Sia $\Theta \sim \operatorname{Unif}(-\frac\pi2, \frac\pi2)$, $x_0 \in \mathbb{R}$ e $\gamma > 0$. Allora $x_0 + \gamma \tan\Theta \sim \operatorname{Cauchy}(x_0, \gamma)$. La funzione di ripartizione di $\operatorname{Cauchy}(x_0, \gamma)$ è
$$ F(x) = \frac12 + \frac1\pi \arctan\Big( \frac{x - x_0}{\gamma} \Big) . $$
:::

::: proof
Applica il @thm:density-transform con $I = (-\frac\pi2, \frac\pi2)$, la densità $\frac1\pi$ di $\Theta$ su $I$, e $g(\theta) = x_0 + \gamma \tan\theta$. Allora $g'(\theta) = \gamma / \cos^2\theta > 0$, $J = \mathbb{R}$, e l'inversa è $h(x) = \arctan\big( (x - x_0)/\gamma \big)$, con
$$ h'(x) = \frac{1}{\gamma} \cdot \frac{1}{1 + (x - x_0)^2 / \gamma^2} = \frac{\gamma}{\gamma^2 + (x - x_0)^2} . $$
Quindi la densità di $g(\Theta)$ è $\frac1\pi h'(x)$, che è la densità di Cauchy. Poiché $h$ è crescente, $\mathbb{P}(g(\Theta) \le x) = \mathbb{P}(\Theta \le h(x)) = \big( h(x) + \frac\pi2 \big) / \pi$, che è la formula per $F$.
:::

::: lean prop:cl-cauchy-tangent
:::

La densità di Cauchy assomiglia a una densità normale: è simmetrica, con un solo picco (@fig:cl-cauchy-normal). Le sue code sono molto più pesanti. Per la legge di Cauchy standard, $\mathbb{P}(\lvert X \rvert > x) = 1 - \frac2\pi \arctan x$, che si comporta come $\frac{2}{\pi x}$ per $x$ grande. Per $x = 3$ questo dà 0.205, contro 0.0027 per la legge normale standard. Queste code sono il motivo per cui la legge di Cauchy non ha media (@ex:exp-cauchy). La mediana $x_0$ e i quartili $x_0 \pm \gamma$ esistono, e descrivono la legge al posto di una media e di una deviazione standard.

::: figure fig:cl-cauchy-normal {fig=p1-cauchy-normal width=1}
La legge di Cauchy standard e la legge normale standard. (a) Le densità: il picco di Cauchy è più basso, $\frac1\pi \approx 0.32$ contro $0.40$, e le sue code sono più alte. (b) Le code $\mathbb{P}(\lvert X \rvert > x)$ su scala logaritmica. La coda normale decade più in fretta di ogni potenza di $x$, mentre la coda di Cauchy decade solo come $\frac{2}{\pi x}$.
:::

La legge di Cauchy nasce anche da variabili normali. Se $Z_1$ e $Z_2$ sono indipendenti e normali standard, allora $Z_1 / Z_2$ è di Cauchy standard, e il Capitolo 7 lo dimostra. Il Capitolo 7 mostra anche che la media di $n$ variabili di Cauchy standard indipendenti è ancora di Cauchy standard.

## La legge log-normale e le leggi t e F

Molte quantità positive sono prodotti di molti fattori: redditi, dimensioni di granelli dopo molte rotture, prezzi di azioni dopo molti giorni. I loro logaritmi sono somme, quindi spesso sono vicini alla normale. Se $X \sim \mathcal{N}(\mu, \sigma^2)$, allora $Y = e^X$ ha la legge log-normale. Per il @thm:density-transform con $g = \exp$ e $h = \ln$, la sua densità è
$$ f_Y(y) = \frac{1}{y \sigma \sqrt{2\pi}} \exp\Big( -\frac{(\ln y - \mu)^2}{2\sigma^2} \Big) , \qquad y > 0 . $$
La sua mediana è $e^\mu$, e la sua media è $e^{\mu + \sigma^2/2}$, che è maggiore (@exr:cl-lognormal). La lunga coda a destra trascina la media sopra la mediana, come per i redditi.

La legge t di Student e la legge F si costruiscono anche loro a partire da variabili normali e chi-quadrato, e un corso di statistica le usa nei test. William Gosset trovò la legge t nel 1908 e la pubblicò sotto il nome di Student [@student1908].

::: pitfall pit:cl-chi-squared-conditions (Quando una somma di quadrati non è chi-quadrato)
La legge $\chi^2(k)$ è la legge di una somma di quadrati di $k$ variabili normali standard indipendenti. Se le variabili hanno medie o varianze diverse, o se sono dipendenti tra loro, la somma di quadrati ha un'altra legge. Per esempio, $(2Z)^2 = 4Z^2$ ha media 4, non 1. Anche la dipendenza conta: $Z^2 + Z^2 = 2Z^2$ ha varianza 8, mentre $\chi^2(2)$ ha varianza 4.
:::

::: check chk:cl-normal-functions
1. Sia $V \sim \chi^2(4)$. Trova $\mathbb{E}[V]$, $\operatorname{Var}(V)$ e $\mathbb{P}(V > 4)$. Usa $\Gamma(2) = 1$.
2. Trova i quartili di $\operatorname{Cauchy}(1, 2)$, e la probabilità $\mathbb{P}(X > 3)$ per questa legge.
3. Sia $Y$ log-normale con $\mu = 0$ e $\sigma = 1$. Trova $\mathbb{P}(Y \le 1)$ e $\mathbb{P}(Y > e^2)$.
:::
