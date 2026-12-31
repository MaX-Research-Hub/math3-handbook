---
title: Esercizi
source: content/P2-statistics/10-least-squares-regression/exercises.md
source_hash: "7132293a"
translator: agent
reviewed_by: ""
---

::: exercise exr:ols-five-points {level=1}
Sara misura la lunghezza $y$ di un germoglio, in cm, nei giorni $x = 0, 1, 2, 3, 4$, e ottiene $y = 2, 3, 5, 6, 9$.

1. Trova la retta dei minimi quadrati.
2. Trova i valori previsti e i residui. Verifica che i residui abbiano somma 0 e che $\sum_i x_i e_i = 0$.
3. Trova $\operatorname{RSS}$ e $s^2$.
:::

::: exercise exr:ols-design {level=1}
Scrivi la matrice del disegno per ogni modello, con due osservazioni per ogni tipo, e trova il suo rango.

1. Tre gruppi $A$, $B$, $C$, con un'intercetta e indicatori per $B$ e $C$.
2. Gli stessi gruppi, con un'intercetta e indicatori per tutti e tre i gruppi.
3. Una retta per l'origine, $Y_i = \beta x_i + \varepsilon_i$, con $x = 1, 2, 3, 4, 5, 6$.

Quale modello non ha una stima dei minimi quadrati unica?
:::

::: exercise exr:ols-r-squared {level=1}
Usa i dati dell'@exr:ols-five-points.

1. Trova $\operatorname{TSS}$ e $R^2$, e verifica che $R^2 = r^2$.
2. Trova $\bar R^2$.
3. Sara aggiunge la colonna $x^2$ e $\operatorname{RSS}$ scende a $0.457$. Trova il nuovo $R^2$ e $\bar R^2$. La nuova colonna è utile secondo la seconda misura?
:::

::: exercise exr:ols-hat-projection {level=2}
Sia $X$ una matrice $n \times p$ di rango $p$, e $H = X(X^{\mathsf T}X)^{-1}X^{\mathsf T}$.

1. Dimostra che $H^{\mathsf T} = H$, $H^2 = H$, $HX = X$ e $\operatorname{tr} H = p$.
2. Dimostra che $I - H$ ha le stesse prime due proprietà, e che $\operatorname{tr}(I - H) = n - p$.
3. Dimostra che $X^{\mathsf T}\mathbf{e} = \mathbf{0}$. Che cosa significa questo quando $X$ ha una colonna dell'intercetta?
:::

::: exercise exr:ols-covariance {level=2}
Supponi il modello della @def:ols-linear-model.

1. Dimostra che $\operatorname{Cov}(\hat{\boldsymbol{\beta}}, \mathbf{e}) = 0$.
2. Per una retta, dimostra che $\operatorname{Cov}(\hat\beta_0, \hat\beta_1) = -\frac{\bar x \sigma^2}{S_{xx}}$.
3. Quando $\hat\beta_0$ e $\hat\beta_1$ sono non correlati? Spiega perché con la @fig:ols-sampling.
:::

::: exercise exr:ols-rss-mean {level=2}
1. Dimostra che $E\big(\mathbf{Y}^{\mathsf T}A\mathbf{Y}\big) = \operatorname{tr}(A\Sigma) + \boldsymbol{\mu}^{\mathsf T}A\boldsymbol{\mu}$ per una matrice fissata $A$, quando $\mathbf{Y}$ ha media $\boldsymbol{\mu}$ e covarianza $\Sigma$.
2. Deduci che $E \operatorname{RSS} = (n - p)\sigma^2$, senza ipotesi di normalità.
3. $s$ è uno stimatore non distorto di $\sigma$? Usa la disuguaglianza di Jensen.
:::

::: exercise exr:ols-slope-interval {level=2}
Usa i dati dell'@exr:ols-five-points con il modello lineare normale.

1. Trova l'errore standard di $\hat\beta_1$.
2. Trova un intervallo di confidenza al 95% per $\beta_1$, con $t_{3, 0.025} = 3.182$.
3. Una crescita di 2 cm al giorno è compatibile con i dati? Calcola la statistica $t$ per $\beta_1 = 2$.
:::

::: exercise exr:ols-line-hat-values {level=2}
1. Per una retta con intercetta, dimostra che $h_{ii} = \frac1n + \frac{(x_i - \bar x)^2}{S_{xx}}$.
2. Trova i valori di leva del disegno $x = 0, 1, 2, 3, 4$, e verifica che sommino a 2.
3. Dimostra che $h_{ii} \ge \frac1n$ per ogni disegno con una colonna dell'intercetta.
:::

::: exercise exr:ols-compute {level=2 compute=true}
Usa il pacchetto `examples/P2/regress`.

1. Costruisci il disegno dell'@ex:ols-ill-conditioned con `Poly`, poni $\mathbf{y} = X\mathbf{1}$ e confronta le stime di `Fit` e `NormalEquations` con il vero $\mathbf{1}$.
2. Ripeti con le potenze di $t = \frac{x - \bar x}{s_x}$ al posto delle potenze di $x$, e con $\mathbf{y} = X_t\mathbf{1}$ per il nuovo disegno $X_t$.
3. Aggiungi rumore normale con $\sigma = 0.1$ e un seme fisso, e confronta `LOOCV` con `BruteLOOCV` per i gradi da 1 a 6. Quale grado ha la CV più piccola?
:::

::: exercise exr:ols-delete-one-sm {level=3}
Questo esercizio dimostra il @lem:ols-delete-one in un secondo modo. Sia $A = X^{\mathsf T}X$.

1. Dimostra la formula di Sherman-Morrison: se $A$ è invertibile e $1 - \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x} \ne 0$, allora $(A - \mathbf{x}\mathbf{x}^{\mathsf T})^{-1} = A^{-1} + \frac{A^{-1}\mathbf{x}\mathbf{x}^{\mathsf T}A^{-1}}{1 - \mathbf{x}^{\mathsf T}A^{-1}\mathbf{x}}$.
2. Usa $\hat{\boldsymbol{\beta}}_{(i)} = (A - \mathbf{x}_i\mathbf{x}_i^{\mathsf T})^{-1}(X^{\mathsf T}\mathbf{Y} - \mathbf{x}_iY_i)$ per ottenere la prima formula del lemma.
3. Deduci il @thm:ols-loocv-shortcut.
:::

::: exercise exr:ols-inference-rotation {level=3}
Questo esercizio dimostra il @thm:ols-normal-inference con una rotazione. Sia $X = Q_1R$, e completa $Q_1$ a una matrice ortogonale $Q = [Q_1 \ Q_2]$. Supponi errori normali, e poni $\mathbf{W} = Q^{\mathsf T}\mathbf{Y}$.

1. Dimostra che le componenti di $\mathbf{W}$ sono indipendenti e normali con varianza $\sigma^2$, e trova le loro medie.
2. Dimostra che $\hat{\boldsymbol{\beta}} = R^{-1}Q_1^{\mathsf T}\mathbf{Y}$ e $\operatorname{RSS} = \lVert Q_2^{\mathsf T}\mathbf{Y}\rVert^2$.
3. Deduci i punti da 1 a 3 del teorema.
:::

::: exercise exr:ols-indicator-t {level=3}
Prendi due gruppi di dimensioni $n_1$ e $n_2$, la colonna dell'intercetta e l'indicatore del gruppo 2.

1. Dimostra che $\hat\beta_0 = \bar y_1$ e $\hat\beta_1 = \bar y_2 - \bar y_1$.
2. Dimostra che $s^2$ è la varianza combinata $\frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}$.
3. Dimostra che $t_1$ è la statistica $t$ per due campioni $\frac{\bar y_2 - \bar y_1}{s\sqrt{1/n_1 + 1/n_2}}$. Verifica con l'@ex:ols-indicator.
:::

::: exercise exr:ols-ridge-svd {level=3}
Sia $X = UDV^{\mathsf T}$ una SVD sottile con $d_1 \ge \dots \ge d_p > 0$.

1. Dimostra che $\hat{\boldsymbol{\beta}}_\lambda$ è la stima dei minimi quadrati per il disegno $\begin{bmatrix} X \\ \sqrt\lambda I \end{bmatrix}$ e la risposta $(\mathbf{Y}, \mathbf{0})$.
2. I valori previsti della regressione ridge sono $S_\lambda\mathbf{Y}$ con $S_\lambda = X(X^{\mathsf T}X + \lambda I)^{-1}X^{\mathsf T}$. Dimostra che $\operatorname{tr} S_\lambda = \sum_j \frac{d_j^2}{d_j^2 + \lambda}$, e trova i suoi limiti per $\lambda \to 0$ e $\lambda \to \infty$.
:::

::: exercise exr:ols-add-column {level=3}
Sia $X_1$ una matrice del disegno, e $X_2 = [X_1 \ \mathbf{z}]$ una matrice del disegno con una colonna in più.

1. Dimostra che $\operatorname{RSS}_2 \le \operatorname{RSS}_1$, dalla definizione di minimi quadrati.
2. Dimostra che l'uguaglianza vale se e solo se il vettore dei residui di $X_1$ è ortogonale alla parte di $\mathbf{z}$ ortogonale a $C(X_1)$.
3. Deduci che $R^2$ non diminuisce mai quando si aggiunge una colonna. $\bar R^2$ può diminuire?
:::

::: exercise exr:ols-legendre {level=4 source=legendre1805}
Adrien-Marie Legendre pubblicò il metodo dei minimi quadrati nel 1805, in un'appendice a un libro sulle orbite delle comete [@legendre1805]. Osservò che la media aritmetica e il centro di gravità sono casi particolari. Nel 1809 Carl Friedrich Gauss diede una motivazione probabilistica al metodo, e disse di averlo usato dal 1795 [@gauss1809; @stigler1981].

1. Dimostra che la stima dei minimi quadrati di $\mu$ da $y_i = \mu + \varepsilon_i$ è $\bar y$.
2. Dimostra che il punto $\mathbf{c}$ che minimizza $\sum_i \lVert\mathbf{p}_i - \mathbf{c}\rVert^2$ per punti $\mathbf{p}_1, \dots, \mathbf{p}_n$ di $\mathbb{R}^3$ è il loro centro di gravità.
3. Dimostra che nel modello lineare normale, lo stimatore di massima verosimiglianza di $\boldsymbol{\beta}$ (@def:mle-mle) è lo stimatore dei minimi quadrati. Trova l'MLE di $\sigma^2$, e confrontalo con $s^2$.
:::

::: exercise exr:ols-galton {level=4 source=galton1886}
Galton scoprì che «la deviazione dall'altezza media della prole è, in media, i due terzi della deviazione dall'altezza media dei genitori» [@galton1886]. Il genitore medio (in inglese *mid-parent*) ha per altezza la media delle altezze dei due genitori. Supponi che il padre, la madre e il figlio abbiano la stessa deviazione standard $\sigma$, che i genitori siano indipendenti, e che il figlio abbia correlazione $\rho$ con ogni genitore.

1. Dimostra che la pendenza della regressione del figlio sul genitore medio è $2\rho$. Quale $\rho$ dà i due terzi di Galton?
2. Trova la pendenza della regressione del genitore medio sul figlio.
3. Trova la correlazione del figlio con il genitore medio. È maggiore di $\rho$?
:::

::: exercise exr:ols-cook {level=4 source=cook1977}
R. Dennis Cook costruì la sua misura sugli ellissoidi di confidenza per $\boldsymbol{\beta}$ [@cook1977]. Supponi il modello lineare normale.

1. Dimostra che $\{\mathbf{b} : (\mathbf{b} - \hat{\boldsymbol{\beta}})^{\mathsf T}X^{\mathsf T}X(\mathbf{b} - \hat{\boldsymbol{\beta}}) \le p s^2 F_{p, n-p, \alpha}\}$ è un insieme di confidenza di livello $1 - \alpha$, dove $P(F > F_{p, n-p, \alpha}) = \alpha$ per $F \sim F(p, n - p)$. Usa il @thm:ols-normal-inference.
2. Dimostra che $\hat{\boldsymbol{\beta}}_{(i)}$ sta sul bordo dell'ellissoide di livello $1 - \alpha$ esattamente quando $D_i = F_{p, n-p, \alpha}$.
3. Per la molla, $F_{2, 3, 0.5} = 0.881$. Quali punti spostano $\hat{\boldsymbol{\beta}}$ fuori dall'ellissoide al 50%?
:::

## Approfondimento

- I bambini che dormono di più ottengono voti migliori. Quali colonne aggiungeresti prima di credere che il sonno migliori i risultati?
- La regressione ridge accetta una distorsione in cambio di un errore quadratico medio minore. Quando accetteresti uno stimatore distorto, e quando no?
- Un collega sceglie il grado di un polinomio con la validazione incrociata e poi riporta gli intervalli di confidenza del modello scelto. Spiega il @pit:ols-select-then-test e proponi un piano migliore.
