---
title: Il classificatore di Bayes
source: content/C5-data-analysis/05-classification/02-clf-bayes.md
source_hash: "d9f414da"
translator: agent
reviewed_by: ""
---

Supponi di sapere come si generano i dati. Quale regola commetterebbe allora il minor numero di errori? La risposta è un obiettivo per ogni metodo del capitolo.

## La regola migliore

Sia $(X, Y)$ una coppia aleatoria, con $X$ in $\mathbb{R}^p$ e $Y$ in $\{1, \dots, K\}$. Sia $\pi_k = P(Y = k)$ la probabilità a priori della classe $k$, e abbia $X$, dato $Y = k$, densità $f_k$. Allora $X$ ha densità $f = \sum_l \pi_l f_l$, e per la regola di Bayes (@thm:bayes) la classe $k$ ha probabilità
$$ p_k(x) = P(Y = k \mid X = x) = \frac{\pi_k f_k(x)}{\sum_{l=1}^K \pi_l f_l(x)} $$ {#eq:clf-posterior}
in un punto $x$ con $f(x) > 0$. Per due classi scriviamo $p(x) = p_1(x)$.

::: definition def:clf-bayes (Classificatore di Bayes)
Il tasso di errore di un classificatore $g$ è $R(g) = P(g(X) \ne Y)$, la perdita attesa quando una classe sbagliata costa 1 e una classe corretta costa 0. Il **classificatore di Bayes** $g^*$ assegna a $x$ una classe $k$ con il valore massimo di $p_k(x)$, oppure con il valore massimo di $\pi_k f_k(x)$, il che è lo stesso; in caso di parità si sceglie il più piccolo tra tali $k$. Il suo tasso di errore $R^* = R(g^*)$ è l'**errore di Bayes**.
:::

::: lean def:clf-bayes
:::

::: theorem thm:clf-bayes-optimal (Il classificatore di Bayes è ottimo)
Ogni classificatore $g$ i cui insiemi $\{x : g(x) = k\}$ sono insiemi di Borel soddisfa $R(g) \ge R^*$, e
$$ R^* = 1 - E\Big[ \max_k p_k(X) \Big] . $$
:::

::: proof
La probabilità che $g$ indovini è
$$ P(g(X) = Y) = \sum_{k=1}^K \int_{\{g = k\}} \pi_k f_k(x) \, dx = \int \pi_{g(x)} f_{g(x)}(x) \, dx = E\big[ p_{g(X)}(X) \big] , $$
poiché $\pi_k f_k(x) = p_k(x) f(x)$. In ogni $x$ si ha $p_{g(x)}(x) \le \max_k p_k(x) = p_{g^*(x)}(x)$. Prendendo la media si ottiene $1 - R(g) \le E[\max_k p_k(X)] = 1 - R^*$.
:::

::: lean thm:clf-bayes-optimal
:::

Per due classi, $g^*(x) = 1$ quando $p(x) > 1/2$, e $R^* = E[\min(p(X), 1 - p(X))]$. L'errore di Bayes è l'errore che rimane quando la legge è nota: due tumori con le stesse misurazioni possono comunque appartenere a classi diverse.

## Due classi gaussiane

Sia $\pi_0 = 0.7$ e $\pi_1 = 0.3$, e sia $X$ normale con varianza 1 e media 0 nella classe 0 e media 2 nella classe 1. Allora $\pi_1 f_1(x) > \pi_0 f_0(x)$ equivale a $\log 0.3 - (x - 2)^2 / 2 > \log 0.7 - x^2 / 2$, cioè
$$ x > 1 + \tfrac12 \log \tfrac73 = 1.4236 . $$
Il confine si trova a destra del punto medio 1, perché la classe 0 è più frequente. Con la funzione di ripartizione della normale standard $\Phi$, l'errore di Bayes è
$$ R^* = 0.7 \, \big( 1 - \Phi(1.4236) \big) + 0.3 \, \Phi(1.4236 - 2) = 0.0541 + 0.0847 = 0.1387 . $$

La @fig:clf-bayes mostra anche 200 coppie simulate: per ciascuna, un numero uniforme inferiore a 0.3 determina la classe 1, e poi $X$ viene estratto dalla sua classe. Il classificatore di Bayes ne classifica erroneamente 22 su 200, un tasso di 0.11, vicino a $R^*$ per un campione di queste dimensioni.

::: figure fig:clf-bayes {fig=c5-clf-bayes width=0.95}
Due classi gaussiane sulla retta: $0.7 f_0$ con $f_0$ densità normale di media 0 e $0.3 f_1$ con $f_1$ densità normale di media 2, entrambe di varianza 1. Il classificatore di Bayes assegna la classe 1 a destra della linea tratteggiata $x = 1.4236$. L'area in ombra sotto la curva più piccola è l'errore di Bayes 0.1387. I trattini attorno all'asse rappresentano 200 coppie simulate (seme 20260501), 158 di classe 0 sotto l'asse e 42 di classe 1 sopra; il classificatore di Bayes ne classifica erroneamente 22.
:::

Non conosciamo mai $\pi_k$ e $f_k$. I metodi di questo capitolo stimano il classificatore di Bayes in tre modi: stimando ciascuna $f_k$ (@sec:clf-lda), stimando direttamente $p_k(x)$ (@sec:clf-logistic), o votando tra i punti di addestramento vicini (@sec:clf-knn).

## Costi non uniformi

Perdere un cancro costa più di un falso allarme. Sia $c_1 > 0$ il costo di un tumore maligno classificato come benigno, $c_0 > 0$ il costo di un tumore benigno classificato come maligno, e costo 0 una classificazione corretta.

::: proposition prop:clf-cost-threshold (La soglia per costi non uniformi)
Il classificatore con il costo atteso minimo chiama $x$ maligno quando
$$ p(x) > \frac{c_0}{c_0 + c_1} . $$
:::

::: proof
Come nella dimostrazione del @thm:clf-bayes-optimal, il costo atteso di $g$ è
$$ \int \Big( c_1 \, p(x) \, \mathbf{1}\{g(x) = 0\} + c_0 \, (1 - p(x)) \, \mathbf{1}\{g(x) = 1\} \Big) f(x) \, dx . $$
In ogni $x$ la funzione integranda è minima quando $g(x) = 1$ se $c_0 (1 - p(x)) < c_1 p(x)$, che è la condizione enunciata, e $g(x) = 0$ altrimenti.
:::

::: lean prop:clf-cost-threshold
:::

Per $c_0 = c_1$ si ritrova il classificatore di Bayes. Se un cancro perso costa 10 volte un falso allarme, la soglia è $1/11 \approx 0.091$. Nell'esempio gaussiano il confine si sposta a sinistra in $x = 1 + \frac12 \log \frac{7}{30} = 0.2724$. La probabilità di una classe 1 persa scende da 0.0847 a 0.0126, mentre quella di un falso allarme sale da 0.0541 a 0.2749.

::: check chk:clf-bayes
1. Nell'esempio gaussiano, calcola $p(x)$ in $x = 1.4236$ e in $x = 0$.
2. Con $K$ classi, perché $R^* \le 1 - 1/K$?
3. Se un falso allarme costa 3 volte un cancro perso, qual è la soglia su $p(x)$?
:::
