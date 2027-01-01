---
title: Quando il lasso trova la verità
source: content/C5-data-analysis/04-ridge-lasso/07-rgl-recovery.md
source_hash: "b6d399d0"
translator: agent
reviewed_by: ""
---

Supponi che i dati provengano da un modello lineare il cui vettore dei coefficienti ha pochi elementi non nulli. Quanto è vicino il lasso a tale vettore e quando trova gli elementi non nulli giusti? Questa sezione dimostra una maggiorazione dell'errore dell'adattamento, enuncia due risultati più netti e li verifica su dati simulati.

Sia $y = X\beta^* + \varepsilon$, dove $\beta^* \in \mathbb{R}^p$ è ignoto ed $\varepsilon$ è rumore. Sia $S$ il supporto di $\beta^*$, l'insieme dei suoi elementi non nulli, e $k$ la sua dimensione. Il numero $p$ può essere maggiore di $n$.

## Il tasso lento

::: theorem thm:rgl-slow-rate (Il tasso lento)
Sia $\hat\beta_\lambda$ il punto di minimo dell'@eq:rgl-lasso e supponi che $\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$. Allora
$$ \frac{1}{n} \lVert X(\hat\beta_\lambda - \beta^*) \rVert^2 \le 3 \lambda \lVert \beta^* \rVert_1 . $$ {#eq:rgl-slow-rate}
:::

::: proof
Sia $\Delta = \hat\beta_\lambda - \beta^*$. Allora $y - X\hat\beta_\lambda = \varepsilon - X\Delta$. Poiché $\hat\beta_\lambda$ minimizza $F$, si ha $F(\hat\beta_\lambda) \le F(\beta^*)$:
$$ \frac{1}{2n} \lVert \varepsilon - X\Delta \rVert^2 + \lambda \lVert \hat\beta_\lambda \rVert_1 \le \frac{1}{2n} \lVert \varepsilon \rVert^2 + \lambda \lVert \beta^* \rVert_1 . $$
Sviluppa il quadrato a sinistra e semplifica $\lVert \varepsilon \rVert^2 / (2n)$. Si ottiene la disuguaglianza fondamentale
$$ \frac{1}{2n} \lVert X\Delta \rVert^2 \le \frac{1}{n} \varepsilon^{\mathsf T} X \Delta + \lambda \big( \lVert \beta^* \rVert_1 - \lVert \hat\beta_\lambda \rVert_1 \big) . $$ {#eq:rgl-basic}
Per la disuguaglianza di Hölder e l'ipotesi su $\lambda$,
$$ \frac{1}{n} \lvert \varepsilon^{\mathsf T} X \Delta \rvert \le \frac{1}{n} \lVert X^{\mathsf T} \varepsilon \rVert_\infty \lVert \Delta \rVert_1 \le \frac{\lambda}{2} \big( \lVert \hat\beta_\lambda \rVert_1 + \lVert \beta^* \rVert_1 \big) . $$
Sostituisci nell'@eq:rgl-basic. Il secondo membro diventa $\frac{3\lambda}{2} \lVert \beta^* \rVert_1 - \frac{\lambda}{2} \lVert \hat\beta_\lambda \rVert_1 \le \frac{3\lambda}{2} \lVert \beta^* \rVert_1$. Moltiplica per 2.
:::

::: lean thm:rgl-slow-rate
:::

Il teorema non richiede alcuna condizione su $X$. Quanto deve essere grande $\lambda$? Sia $X$ fisso con $\lVert x_j \rVert^2 \le n$ per ogni $j$, e sia $\varepsilon \sim N(0, \sigma^2 I)$. Allora $x_j^{\mathsf T} \varepsilon / n$ è normale con media 0 e varianza al più $\sigma^2/n$. La maggiorazione di Chernoff (@thm:chernoff-bound) con la funzione generatrice dei momenti di una legge normale (@prop:mgf-normal) dà $P(\lvert x_j^{\mathsf T} \varepsilon / n \rvert \ge s) \le 2 e^{-ns^2/(2\sigma^2)}$. la disuguaglianza di Boole sulle $p$ colonne dà allora
$$ P\Big( \frac{1}{n} \lVert X^{\mathsf T} \varepsilon \rVert_\infty \ge s \Big) \le 2p \, e^{-ns^2/(2\sigma^2)} . $$
Con $s = \sigma \sqrt{2 \ln(2p/\delta)/n}$ il secondo membro è $\delta$. Quindi $\lambda = 2s$ soddisfa la condizione del @thm:rgl-slow-rate con probabilità almeno $1 - \delta$. L'errore dell'adattamento è allora al più $3\lambda \lVert \beta^* \rVert_1$, dell'ordine di $\sigma \lVert \beta^* \rVert_1 \sqrt{\ln p / n}$. Tende a 0 quando tende a 0 $\lVert \beta^* \rVert_1 \sqrt{\ln p / n}$, anche quando $p$ è molto maggiore di $n$.

## Il tasso veloce

Il tasso lento cresce con $\lVert \beta^* \rVert_1$ e decresce come $n^{-1/2}$. Una condizione su $X$ fornisce un tasso migliore.

::: definition def:rgl-restricted-eigenvalue (Condizione di autovalore ristretto)
Sia $S \subseteq \{1, \dots, p\}$ e $\kappa > 0$. La matrice $X$ soddisfa la **condizione di autovalore ristretto** su $S$ con la costante $\kappa$ quando
$$ \frac{1}{n} \lVert X\Delta \rVert^2 \ge \kappa \lVert \Delta \rVert^2 \quad \text{per ogni } \Delta \text{ con } \sum_{j \notin S} \lvert \Delta_j \rvert \le 3 \sum_{j \in S} \lvert \Delta_j \rvert . $$
:::

::: lean def:rgl-restricted-eigenvalue
:::

Se $X^{\mathsf T} X / n$ è definita positiva, il suo autovalore minimo è un $\kappa$ adatto. Quando $p > n$, $X$ ha un nucleo, e la condizione richiede soltanto che il nucleo eviti un cono attorno alle coordinate di $S$.

::: proposition prop:rgl-fast-rate (Il tasso veloce)
Supponi che $X$ soddisfi la condizione di autovalore ristretto sul supporto $S$ di $\beta^*$, di dimensione $k$, con la costante $\kappa$. Se $\lambda \ge 2 \lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$, allora
$$ \frac{1}{n} \lVert X(\hat\beta_\lambda - \beta^*) \rVert^2 \le \frac{9 k \lambda^2}{\kappa} , \qquad \lVert \hat\beta_\lambda - \beta^* \rVert \le \frac{3 \sqrt{k} \, \lambda}{\kappa} . $$
:::

::: lean prop:rgl-fast-rate
:::

P. Bickel, Y. Ritov e A. Tsybakov hanno dimostrato stime di questa forma [@bickel2009]. Con $\lambda$ dell'ordine di $\sigma \sqrt{\ln p / n}$, l'errore dell'adattamento è dell'ordine di $\sigma^2 k \ln p / n$. A meno del fattore $\ln p$, questo è l'errore dei minimi quadrati sulle $k$ colonne di $S$, come se si conoscesse $S$. L'esercizio @exr:rgl-fast-rate dimostra la proposizione dall'@eq:rgl-basic.

## Trovare il supporto

Un errore piccolo non significa che gli elementi non nulli siano quelli giusti. Per questo le colonne fuori da $S$ non devono essere ben spiegate dalle colonne in $S$.

::: definition def:rgl-irrepresentable (Condizione di irrappresentabilità)
Siano indipendenti le colonne di $X_S$ e sia $\gamma \in (0, 1]$. La matrice $X$ soddisfa la **condizione di irrappresentabilità** su $S$ con la costante $\gamma$ quando
$$ \max_{j \notin S} \big\lVert (X_S^{\mathsf T} X_S)^{-1} X_S^{\mathsf T} x_j \big\rVert_1 \le 1 - \gamma . $$
:::

::: lean def:rgl-irrepresentable
:::

Il vettore $(X_S^{\mathsf T} X_S)^{-1} X_S^{\mathsf T} x_j$ contiene i coefficienti dei minimi quadrati della colonna $j$ sulle colonne di $S$. La condizione richiede che ciascuno di essi abbia norma 1 inferiore a 1.

::: theorem thm:rgl-support (Recupero del supporto) {lean="none: Mathlib has sub-Gaussian tails, but not the lasso, its optimality conditions or the primal-dual witness argument of the proof"}
Sia $y = X\beta^* + \varepsilon$ con $\varepsilon \sim N(0, \sigma^2 I)$ e $\lVert x_j \rVert^2 \le n$ per ogni $j$. Sia il più piccolo autovalore di $X_S^{\mathsf T} X_S / n$ almeno $c > 0$ e soddisfi $X$ la condizione di irrappresentabilità su $S$ con la costante $\gamma$. Sia $\lambda \ge (8\sigma/\gamma) \sqrt{\ln p / n}$. Esistono costanti $c_1, c_2 > 0$ tali che, con probabilità almeno $1 - c_1 e^{-c_2 n \lambda^2}$, il lasso ha un punto di minimo unico, il cui supporto è contenuto in $S$, e
$$ \max_{j \in S} \lvert \hat\beta_{\lambda, j} - \beta^*_j \rvert \le \lambda \Big( \frac{4\sigma}{\sqrt{c}} + \big\lVert (X_S^{\mathsf T} X_S / n)^{-1} \big\rVert_\infty \Big) . $$
Se ogni $\lvert \beta^*_j \rvert$ con $j \in S$ è maggiore di questa stima, il supporto di $\hat\beta_\lambda$ è $S$, con i segni di $\beta^*$.
:::

P. Zhao e B. Yu hanno mostrato che la condizione di irrappresentabilità è quasi necessaria affinché il lasso trovi il supporto [@zhao2006]. M. Wainwright ha dato la forma qui sopra e ha mostrato che per una matrice $X$ a elementi normali standard indipendenti il lasso trova il supporto quando $n$ supera circa $2k \ln(p - k)$ e non lo trova al di sotto [@wainwright2009]. Qui $\lVert \cdot \rVert_\infty$ di una matrice è la sua massima somma di riga dei valori assoluti.

## Una simulazione

La @fig:rgl-recovery verifica questi risultati su dati simulati, non sui vini. Prendi $p = 200$, $\sigma = 0.5$ e $\beta^* = (1, -1, 1, -1, \dots)$ sulle prime $k$ coordinate e 0 altrove, per $k = 5$ e $k = 10$. Per ogni $n = 20, 40, \dots, 300$ si eseguono 100 prove. La prova $t$, per $t = 0, \dots, 99$, con $n$ righe usa il generatore SplitMix64 di `examples/C5/cluster` con il seme $1000n + t$. Genera $X$ riga per riga con elementi normali standard indipendenti, poi il rumore. Ogni numero normale proviene dal metodo polare dell'@ex:sim-polar-method, che tiene il primo numero di ogni coppia. Il lasso usa $\lambda = 2\sigma\sqrt{2 \ln p / n}$ e discesa per coordinate da 0 fino alla tolleranza $10^{-10}$. Una prova riesce quando i coefficienti non nulli sono esattamente i primi $k$.

::: figure fig:rgl-recovery {fig=c5-rgl-recovery width=0.85}
Dati simulati con $p = 200$ colonne: la quota di 100 prove in cui il lasso trova esattamente il supporto vero, in funzione del numero $n$ di righe, per $k = 5$ (linea piena) e $k = 10$ (linea tratteggiata) coefficienti veri. Le tacche sull'asse indicano $2k \ln(p - k)$, 53 e 105.
:::

Per $k = 5$ la quota è 0 a $n = 20$, 0.48 a $n = 60$ e 0.94 a $n = 100$, ed è 1 da $n = 160$ in poi. Per $k = 10$ è 0 fino a $n = 60$, 0.42 a $n = 100$ e 0.99 a $n = 200$. Ogni curva passa per la metà in prossimità della soglia di Wainwright. Con $n < 200$ i minimi quadrati non possono nemmeno essere definiti in modo univoco, eppure il lasso individua le cinque o dieci colonne vere tra duecento.

Il nostro $\lambda$ è minore di quanto richiede la teoria, quindi l'evento $\lambda \ge 2\lVert X^{\mathsf T} \varepsilon \rVert_\infty / n$ si è verificato nel 78 per cento delle prove. In ogni prova in cui si è verificato, l'errore dell'adattamento era al più 0.29 volte la stima $3\lambda k$ del @thm:rgl-slow-rate, poiché $\lVert \beta^* \rVert_1 = k$. Il tasso lento è una stima sicura, non una stima fine.

## L'elastic net e oltre

Il lasso ha due punti deboli. Quando due colonne sono quasi uguali, tende a tenerne una e a scartare l'altra, e quale dipende da piccole variazioni nei dati. Quando $p > n$, un certo punto di minimo ha al più $n$ coefficienti non nulli, quindi il lasso non può tenere più di $n$ colonne. H. Zou e T. Hastie hanno aggiunto una penalizzazione ridge [@zou2005].

::: definition def:rgl-elastic-net (Elastic net)
Sia $\lambda > 0$ e $\alpha \in [0, 1]$. L'**elastic net** minimizza
$$ \frac{1}{2n} \lVert y - Xb \rVert^2 + \lambda \Big( \alpha \lVert b \rVert_1 + \frac{1 - \alpha}{2} \lVert b \rVert^2 \Big) . $$ {#eq:rgl-elastic-net}
:::

::: lean def:rgl-elastic-net
:::

Con $\alpha = 1$ è il lasso, e con $\alpha = 0$ è la regressione ridge con peso $n\lambda$. Per $\alpha < 1$ la funzione obiettivo è strettamente convessa, quindi il punto di minimo è unico, e colonne uguali ricevono coefficienti uguali. La @fig:rgl-elastic mostra la sua palla: mantiene gli angoli della palla della norma 1, che danno zeri, e le sue facce rigonfiano verso l'esterno come quelle della palla rotonda. La discesa per coordinate richiede una modifica, nell'esercizio @exr:rgl-elastic-update.

::: figure fig:rgl-elastic {fig=c5-rgl-elastic width=0.55}
Tre palle per i punti $(\pm 1, 0)$ e $(0, \pm 1)$: la palla della norma 1 (linea piena), la palla dell'elastic net con $\alpha = \frac12$ (linea tratteggiata) e la palla rotonda (linea punteggiata). La palla dell'elastic net interseca la diagonale in $(0.581, 0.581)$.
:::

Le colonne possono entrare a gruppi, come le colonne indicatrici di una variabile categorica. Il lasso per gruppi penalizza allora la somma delle norme dei gruppi e tiene o scarta ogni gruppo nel suo insieme. Questo capitolo omette gli intervalli di confidenza per i coefficienti scelti dal lasso e le penalizzazioni non convesse che riducono la distorsione della soglia morbida. Omette inoltre il lasso per i modelli lineari generalizzati logistico e altri, che J. Friedman, T. Hastie e R. Tibshirani adattano con la stessa discesa per coordinate [@friedman2010].

::: check chk:rgl-recovery
1. Nel @thm:rgl-slow-rate, che cosa diventa la stima quando $\beta^* = 0$, e che cosa fa il lasso in tal caso?
2. Verifica che la condizione di irrappresentabilità valga con $\gamma = 1$ quando le colonne fuori da $S$ sono ortogonali a quelle in $S$.
3. Per $p = 200$ e $k = 10$, quante righe richiede la soglia di Wainwright?
:::
