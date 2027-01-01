---
title: Distorsione e varianza
source: content/C5-data-analysis/06-model-selection/02-msel-bias-variance.md
source_hash: "8a57257a"
translator: agent
reviewed_by: ""
---

In un punto fisso, l'errore di prova si suddivide in tre parti: il rumore che nessun adattamento può eliminare, il quadrato della distorsione dell'adattamento e la sua varianza. Questa sezione dimostra la scomposizione e calcola le parti su dati simulati in cui conosciamo la verità.

## La decomposizione in un punto

Sia $Y = f(x) + \varepsilon$, dove $f$ è la vera funzione di regressione e il rumore $\varepsilon$ ha media 0 e varianza $\sigma^2$. Il valore adattato $\hat f(x_0)$ in un punto fisso $x_0$ è aleatorio, come lo sono i dati di addestramento.

::: theorem thm:msel-bias-variance (Decomposizione distorsione-varianza)
Sia $Y^0 = f(x_0) + \varepsilon^0$ una nuova risposta in $x_0$, dove $\varepsilon^0$ ha media 0 e varianza $\sigma^2$ ed è indipendente dai dati di addestramento, e sia $E \hat f(x_0)^2 < \infty$. Allora
$$ E\big(Y^0 - \hat f(x_0)\big)^2 = \sigma^2 + \big(f(x_0) - E \hat f(x_0)\big)^2 + \operatorname{Var} \hat f(x_0) . $$ {#eq:msel-bias-variance}
:::

::: proof
Poni $c = \hat f(x_0)$ e $m = f(x_0)$. Per ogni numero reale $y$,
$$ (y - c)^2 = (y - m)^2 + 2(y - m)(m - c) + (m - c)^2 . $$
Con $y = Y^0$ si ha $y - m = \varepsilon^0$. La media di $(y - m)^2$ è $\sigma^2$. Il fattore $m - c$ dipende solo dai dati di addestramento, quindi è indipendente da $\varepsilon^0$, e la media del termine centrale è $2\,E\varepsilon^0\,E(m - c) = 0$. La media dell'ultimo termine è l'errore quadratico medio di $c$ come stimatore di $m$. Per il @thm:pest-bias-variance vale $\operatorname{Var} c + (m - E c)^2$.
:::

::: lean thm:msel-bias-variance
:::

I tre termini si comportano in modo diverso. Il rumore $\sigma^2$ non dipende dall'adattamento. Il quadrato della distorsione $\big(f(x_0) - E\hat f(x_0)\big)^2$ misura quanto la media dell'adattamento si discosta dalla verità e di solito diminuisce al crescere del modello. La varianza misura quanto l'adattamento varia da un insieme di addestramento all'altro e di solito aumenta al crescere del modello. La **decomposizione distorsione-varianza** @eq:msel-bias-variance, mediata sui punti $x_0$, dice che l'errore di prova atteso è minimo dove la somma degli ultimi due termini è minima.

## Lisciatori lineari

Molti adattamenti sono lineari nelle risposte. Sia il disegno $x_1, \dots, x_n$ fisso e sia $y_i = f(x_i) + \varepsilon_i$ con rumore indipendente. Un adattamento è un lisciatore lineare se $\hat f(x_0) = s(x_0)^{\mathsf T} y$ per un vettore $s(x_0)$ che dipende dal disegno e da $x_0$ ma non da $y$. Allora, con $\mathbf f = (f(x_1), \dots, f(x_n))$,
$$ E \hat f(x_0) = s(x_0)^{\mathsf T} \mathbf f , \qquad \operatorname{Var} \hat f(x_0) = \sigma^2 \lVert s(x_0) \rVert^2 . $$ {#eq:msel-smoother-bv}
I minimi quadrati su una base sono un lisciatore lineare. Se $X$ ha righe $b(x_i)^{\mathsf T}$ e rango $p$, allora $s(x_0)^{\mathsf T} = b(x_0)^{\mathsf T} (X^{\mathsf T} X)^{-1} X^{\mathsf T}$. La regressione ridge sostituisce $X^{\mathsf T} X$ con $X^{\mathsf T} X + \lambda I$. Quindi l'@eq:msel-smoother-bv dà entrambi i termini in forma chiusa, senza simulazione.

## Dati simulati con verità nota

Sia $f(x) = e^x \cos 4x$ e $\sigma = 0.5$. I 50 punti del disegno sono $x_i = 2u_i - 1$, dove $u_1, \dots, u_{50}$ sono numeri uniformi da SplitMix64 con seme 2. Mediamo il quadrato della distorsione e la varianza sui 201 punti equispaziati di $[-1, 1]$. La @fig:msel-bias-variance mostra il risultato per i polinomi di grado da 0 a 12.

::: figure fig:msel-bias-variance {fig=c5-msel-bias-variance width=1}
Dati simulati con $f(x) = e^x \cos 4x$ e $\sigma = 0.5$, 50 punti dal seme 2. Nel primo riquadro: una risposta simulata (seme 3), la verità (linea tratteggiata) e l'adattamento di grado 5. Nel secondo riquadro: il quadrato della distorsione, la varianza e la loro somma per i gradi da 0 a 12, mediati su 201 punti di $[-1, 1]$, su scala logaritmica. La somma è minima al grado 5.
:::

Al grado 0 il quadrato della distorsione è 1.02 e la varianza è 0.005. Al grado 5 il quadrato della distorsione è 0.0019 e la varianza 0.038, e la loro somma 0.040 è minima. Al grado 12 la varianza è 0.399. Sui 50 punti del disegno la varianza media di grado $d$ è esattamente $\sigma^2 (d + 1)/50$, come mostra la seconda domanda della verifica qui sotto. Per $d \ge 1$ la griglia dà un valore maggiore, perché raggiunge gli estremi di $[-1, 1]$, dove i punti sono radi e i polinomi oscillano.

La regressione con penalizzazione (ridge) sulle potenze $1, x, \dots, x^{12}$, con la costante non penalizzata, cerca lo stesso compromesso con un peso continuo. Per $\lambda = 0$ si ottiene l'adattamento di grado 12. Al variare di $\lambda = 10^{k/4}$ per $k = -40, \dots, 12$ la somma è minima per $\lambda = 0.01$, con quadrato della distorsione 0.0053 e varianza 0.051, per una somma di 0.057. Per $\lambda = 1$ il quadrato della distorsione è 0.17 e la varianza 0.022.

## Primi vicini

La regressione dei k primi vicini con $k \le n$ predice in $x_0$ la media delle risposte nei $k$ punti del disegno più vicini a $x_0$. Chiama $N_k(x_0)$ il loro insieme e risolvi le parità secondo l'ordine delle righe. La dimensione $k$ svolge il ruolo del grado, con l'ordine invertito: un $k$ piccolo dà un adattamento più flessibile.

::: proposition prop:msel-knn-bias-variance (Distorsione e varianza dei primi vicini)
Per un disegno fisso e rumore indipendente con varianza $\sigma^2$, l'adattamento dei k primi vicini in $x_0$ ha
$$ E\hat f(x_0) - f(x_0) = \frac{1}{k} \sum_{j \in N_k(x_0)} f(x_j) - f(x_0) , \qquad \operatorname{Var} \hat f(x_0) = \frac{\sigma^2}{k} . $$
:::

::: proof
L'insieme $N_k(x_0)$ dipende solo dal disegno, quindi l'adattamento è un lisciatore lineare con $s_j(x_0) = 1/k$ per $j \in N_k(x_0)$ e $s_j(x_0) = 0$ altrimenti. Allora l'@eq:msel-smoother-bv dà la media, e la varianza è $\sigma^2 \cdot k \cdot (1/k)^2 = \sigma^2/k$.
:::

::: lean prop:msel-knn-bias-variance
:::

La varianza decresce come $1/k$ qualunque sia la verità. La distorsione è piccola finché i $k$ vicini restano vicini a $x_0$ e cresce quando raggiungono parti della curva dove $f$ differisce. La @fig:msel-knn mostra i due termini sui dati simulati.

::: figure fig:msel-knn {fig=c5-msel-knn width=0.85}
Il quadrato della distorsione, la varianza $0.25/k$ e la loro somma per la regressione dei k primi vicini sui dati simulati della @fig:msel-bias-variance, mediati su 201 punti di $[-1, 1]$, in funzione di $k$ da 1 a 50. La somma è minima a $k = 9$, 0.049.
:::

A $k = 1$ la somma è 0.26, quasi tutta varianza. È minima a $k = 9$, 0.049, un po' più dello 0.040 del grado 5. A $k = 50$ ogni previsione è la media di tutte le risposte, l'adattamento di grado 0, con quadrato della distorsione 1.02.

::: check chk:msel-bias-variance
1. Un adattamento ignora i dati e predice sempre 0. Quali sono la sua distorsione e la sua varianza in $x_0$?
2. I minimi quadrati con le $p$ colonne di un disegno fisso hanno $\sum_i \lVert s(x_i) \rVert^2 = p$. Qual è la varianza media sui punti del disegno?
3. Perché l'adattamento dei k primi vicini con $k = n$ coincide con il polinomio di grado 0?
:::
