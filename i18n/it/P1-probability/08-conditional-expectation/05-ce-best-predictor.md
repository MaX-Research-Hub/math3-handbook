---
title: Il miglior predittore
source: content/P1-probability/08-conditional-expectation/05-ce-best-predictor.md
source_hash: "be0f0bc7"
translator: agent
reviewed_by: ""
---

Devi indovinare un numero $Y$ prima di vederlo, e paghi il quadrato del tuo errore. Se non sai altro, la migliore ipotesi è la costante $c = \mathbb{E}[Y]$: l'@exr:exp-best-constant ha mostrato che $\mathbb{E}[(Y - c)^2] = \operatorname{Var}(Y) + (\mathbb{E}[Y] - c)^2$, che è minima per $c = \mathbb{E}[Y]$. Ora supponi di vedere prima $X$ e di poter usare il suo valore per la tua ipotesi. La tua ipotesi è allora $h(X)$ per una funzione $h$ a tua scelta. Quale funzione rende minimo il costo medio $\mathbb{E}[(Y - h(X))^2]$?

In ogni gruppo $\{X = x\}$, il problema è quello di prima per la legge condizionata: la migliore costante è la media condizionata $g(x) = \mathbb{E}[Y \mid X = x]$. Quindi la funzione migliore dovrebbe essere $g$, e la migliore ipotesi è $\mathbb{E}[Y \mid X]$. Questa sezione lo dimostra e lo rappresenta come una proiezione.

## Il teorema

::: theorem thm:best-predictor (Il valore atteso condizionato è il miglior predittore)
Sia $\mathbb{E}[Y^2] < \infty$, sia $X$ discreta o sia $(X, Y)$ con densità congiunta, e sia $g(X) = \mathbb{E}[Y \mid X]$. Allora $\mathbb{E}[g(X)^2] < \infty$ e, per ogni funzione $h$ tale che $h(X)$ sia una variabile aleatoria con $\mathbb{E}[h(X)^2] < \infty$,
$$ \mathbb{E}\big[(Y - h(X))^2\big] = \mathbb{E}\big[(Y - g(X))^2\big] + \mathbb{E}\big[(g(X) - h(X))^2\big] . $$
Quindi $g(X)$ rende minimo l'errore quadratico medio, e una funzione $h$ lo fa solo se $h(X) = g(X)$ con probabilità 1. L'errore minimo è $\mathbb{E}[(Y - g(X))^2] = \mathbb{E}[\operatorname{Var}(Y \mid X)]$.
:::

::: proof
La dimostrazione del @thm:total-variance ha mostrato che $\mathbb{E}[g(X)^2] < \infty$. Sia $k(x) = g(x) - h(x)$. Allora $\mathbb{E}[k(X)^2] < \infty$, poiché $(a - b)^2 \le 2a^2 + 2b^2$, e nello stesso modo $\mathbb{E}[(Y - g(X))^2] < \infty$. Scrivi $Y - h(X) = (Y - g(X)) + k(X)$ e sviluppa il quadrato:
$$ \mathbb{E}\big[(Y - h(X))^2\big] = \mathbb{E}\big[(Y - g(X))^2\big] + 2 \, \mathbb{E}\big[(Y - g(X)) \, k(X)\big] + \mathbb{E}\big[k(X)^2\big] . $$
Resta da mostrare che il termine centrale è 0. Per la disuguaglianza di Cauchy-Schwarz (@thm:cauchy-schwarz-expectation), $\mathbb{E}[|Y - g(X)| \, |k(X)|]$ è finita. Quindi nel caso discreto la serie doppia qui sotto converge assolutamente, e possiamo sommarla prima rispetto a $y$:
$$ \mathbb{E}\big[(Y - g(X)) \, k(X)\big] = \sum_x k(x) \sum_y (y - g(x)) \, p_{X,Y}(x, y) = \sum_x k(x) \, p_X(x) \big(g(x) - g(x)\big) = 0 , $$
perché $\sum_y y \, p_{X,Y}(x, y) = g(x) \, p_X(x)$ e $\sum_y p_{X,Y}(x, y) = p_X(x)$. Il caso con densità è analogo, con gli integrali iterati. Il termine $\mathbb{E}[k(X)^2]$ è 0 solo se $k(X) = 0$ con probabilità 1. Infine, $\mathbb{E}[(Y - g(X))^2] = \mathbb{E}\big[\mathbb{E}[(Y - g(X))^2 \mid X]\big] = \mathbb{E}[\operatorname{Var}(Y \mid X)]$ per la regola della torre e la @def:conditional-variance.
:::

::: lean thm:best-predictor
:::

## L'immagine di una proiezione

::: remark rem:ce-link-a1 (Collegamento con A1: il valore atteso condizionato come proiezione ortogonale)
L'algebra lineare dà un'immagine al @thm:best-predictor. Considera le variabili aleatorie $U$ con $\mathbb{E}[U^2] < \infty$ su uno spazio di probabilità, e considera due variabili come lo stesso vettore quando sono uguali con probabilità 1. Queste variabili formano uno spazio vettoriale reale $V$, e
$$ \langle U, W \rangle = \mathbb{E}[U W] $$
è un prodotto scalare su $V$ (@def:inner-product-space); la sua lunghezza è $\lVert U \rVert = \sqrt{\mathbb{E}[U^2]}$, e $\lVert U - W \rVert^2$ è l'errore quadratico medio. Le variabili $h(X)$ con $\mathbb{E}[h(X)^2] < \infty$ formano un sottospazio $W_X$ di $V$. La dimostrazione del @thm:best-predictor ha mostrato che $Y - g(X)$ è ortogonale a ogni vettore di $W_X$, mentre $g(X)$ appartiene a $W_X$. Per la @def:orthogonal-projection, $\mathbb{E}[Y \mid X]$ è la proiezione ortogonale di $Y$ su $W_X$. La formula del teorema è il teorema di Pitagora (@prop:orth-pythagoras), e la conclusione è il teorema della migliore approssimazione di A1 (@thm:best-approximation).
:::

La @fig:ce-projection la rappresenta. Lo spazio $V$ ha dimensione infinita, ma l'immagine richiede solo tre dimensioni: il vettore $Y$, il piano $W_X$ e la retta delle costanti dentro il piano. La proiezione di $Y$ sulla retta delle costanti è $\mathbb{E}[Y]$, perché $\langle Y - c, 1 \rangle = \mathbb{E}[Y] - c$ è 0 solo per $c = \mathbb{E}[Y]$. La regola della torre dice allora che proiettare $Y$ sul piano e poi sulla retta dà lo stesso punto che proiettare $Y$ sulla retta direttamente. E il @thm:total-variance è Pitagora nel triangolo rettangolo con vertici $Y$, $\mathbb{E}[Y \mid X]$ e $\mathbb{E}[Y]$:
$$ \lVert Y - \mathbb{E}[Y] \rVert^2 = \lVert Y - \mathbb{E}[Y \mid X] \rVert^2 + \lVert \mathbb{E}[Y \mid X] - \mathbb{E}[Y] \rVert^2 . $$

::: figure fig:ce-projection {fig=p1-projection width=0.8}
Il valore atteso condizionato come proiezione. Il piano contiene le funzioni di $X$, e la retta al suo interno contiene le costanti. Il piede della perpendicolare da $Y$ al piano è $\mathbb{E}[Y \mid X]$; ogni altra funzione $h(X)$ nel piano è più lontana da $Y$. Il piede della perpendicolare da $\mathbb{E}[Y \mid X]$ alla retta è $\mathbb{E}[Y]$, che è anche il piede da $Y$.
:::

Sottospazi più piccoli danno predittori peggiori ma più semplici. Le funzioni $a + bX$ formano un piano tra le costanti e $W_X$, e la proiezione di $Y$ su questo piano è il miglior predittore lineare. La sua pendenza è $b = \operatorname{Cov}(X, Y)/\operatorname{Var}(X)$ (@exr:ce-prediction), la pendenza della retta dei minimi quadrati di A1, Capitolo 11. Quando la funzione di regressione $g$ è lineare, i due predittori coincidono. La legge normale bivariata è il caso più importante.

## La legge normale bivariata

Sia $(X, Y)$ con la legge normale bivariata standard con correlazione $\rho$, $|\rho| < 1$ (@def:bivariate-normal), con densità
$$ f_{X,Y}(x, y) = \frac{1}{2\pi \sqrt{1 - \rho^2}} \exp\Big( - \frac{x^2 - 2\rho x y + y^2}{2(1 - \rho^2)} \Big) . $$
Completa il quadrato in $y$: $x^2 - 2\rho x y + y^2 = (y - \rho x)^2 + (1 - \rho^2) x^2$. Quindi la densità si fattorizza come
$$ f_{X,Y}(x, y) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2} \cdot \frac{1}{\sqrt{2\pi (1 - \rho^2)}} \exp\Big( - \frac{(y - \rho x)^2}{2(1 - \rho^2)} \Big) . $$
Il secondo fattore è una densità normale in $y$ con media $\rho x$ e varianza $1 - \rho^2$ (@def:normal-law), quindi il suo integrale rispetto a $y$ è 1. Quindi il primo fattore è $f_X(x)$ e il secondo è $f_{Y \mid X}(y \mid x)$. Dato $X = x$, la variabile $Y$ è normale con media $\rho x$ e varianza $1 - \rho^2$, e
$$ \mathbb{E}[Y \mid X] = \rho X , \qquad \operatorname{Var}(Y \mid X) = 1 - \rho^2 . $$
Per una coppia normale bivariata generale con medie $\mu_X, \mu_Y$ e deviazioni standard $\sigma_X, \sigma_Y$, applica questo alle variabili standardizzate:
$$ \mathbb{E}[Y \mid X = x] = \mu_Y + \rho \, \frac{\sigma_Y}{\sigma_X} (x - \mu_X) , \qquad \operatorname{Var}(Y \mid X = x) = \sigma_Y^2 (1 - \rho^2) . $$
La funzione di regressione è una retta, e la varianza condizionata non dipende da $x$. La @fig:ce-bvn-regression mostra tutti e due i fatti.

::: figure fig:ce-bvn-regression {fig=p1-bivariate-normal-regression width=1}
La retta delle medie condizionate di una coppia normale bivariata con $\rho = 0.6$. 800 punti, la retta $y = 0.6x$ delle medie condizionate (colore) e la diagonale $y = x$ (tratteggiata). Per $x = 1.5$, la densità condizionata di $Y$ è disegnata di fianco: normale con media $0.9$ e deviazione standard $0.8$.
:::

La pendenza $\rho$ è minore di 1 in valore assoluto. Un padre più alto della media di 2 deviazioni standard ha, in media, un figlio più alto della media solo di $2\rho$ deviazioni standard. Galton chiamò questo effetto regressione verso la media [@galton1886]. Non richiede una causa biologica: vale per qualsiasi coppia con $|\rho| < 1$ e dispersioni uguali, anche nella direzione opposta. I figli più alti hanno padri che, in media, sono meno alti di loro.

## Un esempio svolto: una misura rumorosa

Un sensore misura un valore vero $S$ con un errore indipendente $E$, e mostra $X = S + E$. Sia $S$ di media 20 e deviazione standard 2, sia $E$ di media 0 e deviazione standard 1, e siano tutti e due normali, così $(X, S)$ è una coppia normale bivariata. Allora $\mu_X = 20$, $\sigma_X^2 = 4 + 1 = 5$, e $\operatorname{Cov}(X, S) = \operatorname{Var}(S) = 4$, quindi $\rho \, \sigma_S / \sigma_X = \operatorname{Cov}(X, S)/\sigma_X^2 = \frac45$. La migliore stima del valore vero è
$$ \mathbb{E}[S \mid X = x] = 20 + \frac45 (x - 20) , $$
con errore quadratico medio $\sigma_S^2 (1 - \rho^2) = 4 \big(1 - \frac{16}{20}\big) = \frac45$. Se il sensore mostra 25, la migliore stima è 24, non 25. La stima si fida della lettura con peso $\frac{4}{4 + 1}$, il rapporto tra la varianza dei valori veri e la varianza delle letture, e per il resto torna verso la media 20. Il suo errore $\frac45$ è minore dell'errore 1 della lettura grezza.

::: pitfall pit:ce-two-lines (Due rette di regressione)
La retta di $\mathbb{E}[Y \mid X = x]$ rispetto a $x$ non è la retta di $\mathbb{E}[X \mid Y = y]$ rispetto a $y$, disegnata nello stesso piano. Per la legge normale bivariata standard la prima è $y = \rho x$, e la seconda è $x = \rho y$, cioè $y = x/\rho$. Coincidono solo quando $|\rho| = 1$. Per prevedere $X$ da $Y$, non invertire la formula che prevede $Y$ da $X$.
:::

::: check chk:ce-best-predictor
1. Nei quattro lanci della Sezione 1, trova il miglior predittore di $Y$ da $X$ e il suo errore quadratico medio.
2. Sia $(X, Y)$ normale bivariata standard con $\rho = 0.5$. Trova la migliore previsione di $Y$ quando $X = 2$ e il suo errore quadratico medio, e la migliore previsione di $X$ quando $Y = 2$.
3. Perché il miglior predittore lineare può essere peggiore del miglior predittore? Usa il disco dell'@ex:ce-disc-regression come esempio.
:::
