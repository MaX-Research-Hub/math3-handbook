---
title: La trasformazione inversa
source: content/P1-probability/13-simulation/02-sim-inverse.md
source_hash: "32d15057"
translator: agent
reviewed_by: ""
---

La trasformazione quantile del Capitolo 3 trasforma un numero uniforme in un campione di qualsiasi legge sulla retta (@thm:quantile-transform).

## Il metodo e il suo inverso

Ricorda la funzione quantile $F^{-1}(u) = \inf \{x : F(x) \ge u\}$ di una funzione di ripartizione $F$, per $0 < u < 1$ (@def:quantile-function), e la regola di equivalenza $F^{-1}(u) \le x \iff u \le F(x)$ (@prop:rv-quantile-switch).

::: theorem thm:inverse-transform (La trasformazione inversa)
Sia $F$ una funzione di ripartizione.

1. Se $U$ è uniforme su $(0, 1)$, allora $X = F^{-1}(U)$ ha funzione di ripartizione $F$.
2. Se $X$ ha funzione di ripartizione $F$ e $F$ è continua, allora $F(X)$ è uniforme su $(0, 1)$.
:::

::: proof
La parte 1 è il @thm:quantile-transform: per la regola di scambio, $\mathbb{P}(X \le x) = \mathbb{P}(U \le F(x)) = F(x)$. Lasciamo la parte 2 all'@exr:sim-integral-transform.
:::

::: lean thm:inverse-transform
:::

La parte 2 si chiama trasformazione integrale di probabilità. Richiede la continuità di $F$: per una moneta con $X \in \{0, 1\}$, $F(X)$ assume solo i valori $\frac12$ e 1. La @sec:sim-testing usa la parte 2 per trasformare ogni test su un campione continuo in un test su numeri uniformi.

::: algorithm alg:inverse-transform (Campionamento per trasformazione inversa)
Input: la funzione quantile $F^{-1}$ di una legge. Output: un campione della legge.

1. Estrai $U$ uniforme su $(0, 1)$. Se il generatore restituisce 0, estrai di nuovo.
2. Restituisci $F^{-1}(U)$.
:::

::: lean alg:inverse-transform
:::

La funzione Go `Inverse` di `examples/P1/sampling` è l'algoritmo.

Per la legge esponenziale di parametro $\lambda$, $F^{-1}(u) = -\ln(1 - u)/\lambda$. Il pacchetto calcola questa espressione come `-math.Log1p(-u) / lambda`, perché `Log1p(t)` calcola $\ln(1 + t)$ con precisione completa per $t$ piccolo.

La @fig:inverse-transform illustra il metodo. Dove $F$ è ripida, molti valori di $u$ danno valori di $x$ vicini tra loro, e la densità è alta. Dove $F$ è piatta, i valori si dispersano.

::: figure fig:inverse-transform {fig=p1-inverse-transform width=1}
La trasformazione inversa per $\operatorname{Exp}(1)$. (a) Otto numeri uniformi $u$ passano per il grafico di $F(x) = 1 - e^{-x}$ e scendono a $x = F^{-1}(u) = -\ln(1 - u)$. Intervalli uguali in $u$ danno intervalli ampi in $x$ dove $F$ è piatta. (b) L'istogramma di $10^4$ campioni $-\ln(1 - U)$, confrontato con la densità $e^{-x}$.
:::

## Leggi con una formula per la funzione quantile

La @sec:cl-sampling ha dato le funzioni quantile delle leggi uniforme, esponenziale, di Cauchy e $\operatorname{Beta}(\alpha, 1)$. Molte altre si ottengono nello stesso modo: risolvi $F(x) = u$ rispetto a $x$.

::: example ex:sim-inverse-laws (Campioni dalla legge di Pareto)
La legge di Pareto con indice $\alpha > 0$ ha $F(x) = 1 - x^{-\alpha}$ per $x \ge 1$. Risolvi $1 - x^{-\alpha} = u$: $x = (1 - u)^{-1/\alpha}$. Poiché anche $1 - U$ è uniforme (@prop:cl-uniform-facts), anche $U^{-1/\alpha}$ è un campione. Per $\alpha = 2$ e $u = 0.75$ il campione è $0.25^{-1/2} = 2$.
:::

## Dove la trasformazione inversa è lenta

Per la legge normale non esiste una formula per $\Phi^{-1}$. Un programma può risolvere $\Phi(x) = u$ per bisezione, come fa la funzione `Quantile` di `examples/P1/normalcdf` nella @sec:cl-sampling, al costo di circa 100 valutazioni di $\Phi$. Per le leggi gamma e beta con parametri generali, $F$ stessa non ha una formula. La @sec:sim-rejection e la @sec:sim-normal danno metodi più rapidi per queste leggi.

::: pitfall pit:sim-inverse-tail (La griglia nella coda)
Il metodo `Float64` restituisce multipli di $2^{-53}$. Quindi $1 - U$ assume i valori $2^{-53}, 2 \cdot 2^{-53}, \dots$, e $-\ln(1 - U)$ è al massimo $53 \ln 2 \approx 36.7$. I suoi valori oltre 30 si trovano su una griglia grossolana. Per $\operatorname{Exp}(1)$ questo non conta, perché la coda oltre $36.7$ ha probabilità $e^{-36.7} \approx 2^{-53}$. Conta invece quando una simulazione deve raggiungere eventi di probabilità vicina a $2^{-53}$, o quando una legge ha una coda pesante. Questioni di questo tipo richiedono altri metodi, come il campionamento per importanza dell'@exr:sim-importance.
:::

::: check chk:sim-inverse
1. La densità $f(x) = 3x^2$ su $[0, 1]$. Trova $F^{-1}$ e il campione per $u = 0.125$.
2. La legge del massimo di $n$ numeri uniformi indipendenti ha $F(x) = x^n$ su $[0, 1]$. Trova un generatore che usi un solo numero uniforme.
3. Un programma usa $X = \lfloor 6U \rfloor + 1$ per un dado. Dimostra che questa è la trasformazione inversa per la legge uniforme su $\{1, \dots, 6\}$.
:::
