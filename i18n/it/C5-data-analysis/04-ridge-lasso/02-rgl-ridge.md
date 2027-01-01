---
title: Regressione ridge
source: content/C5-data-analysis/04-ridge-lasso/02-rgl-ridge.md
source_hash: "bae21a21"
translator: agent
reviewed_by: ""
---

La regressione ridge aggiunge una penalizzazione sulla lunghezza al quadrato dei coefficienti. Questa sezione la richiama da P2, ne misura la contrazione lungo le direzioni principali e conta il suo numero effettivo di parametri.

## Lo stimatore

Sia $\lambda > 0$. Lo stimatore ridge della @def:ols-ridge è l'unico punto di minimo di $\lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2$,
$$ \hat\beta_\lambda = (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} y . $$ {#eq:rgl-ridge}
La matrice $X^{\mathsf T} X + \lambda I$ è definita positiva, quindi l'inversa esiste per ogni $X$. Penalizziamo i coefficienti standardizzati ed escludiamo l'intercetta $\bar y$ dalla penalizzazione, come consiglia il @pit:ols-ridge-scale. In C3 lo stesso problema è la [[tikhonov-regularization|regolarizzazione di Tikhonov]] con la penalizzazione $\lambda^2 \lVert x \rVert^2$, quindi il peso $\lambda$ di questo capitolo è il $\lambda^2$ del @thm:svdc-filter.

I valori adattati sono $X \hat\beta_\lambda = H_\lambda y$ con la matrice cappello ridge
$$ H_\lambda = X (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} . $$ {#eq:rgl-hat}
Per $\lambda = 0$ è la [[hat-matrix|matrice cappello]] dei minimi quadrati, la proiezione ortogonale sullo spazio delle colonne di $X$.

## Contrazione lungo le direzioni principali

Sia $X = U D V^{\mathsf T}$ una decomposizione ai valori singolari ridotta, con i valori singolari $d_1 \ge \dots \ge d_p > 0$, le colonne $u_j$ di $U$ e $v_j$ di $V$. Le colonne di $X$ hanno media 0, quindi i $v_j$ sono le direzioni principali dei vini di addestramento e $X v_j = d_j u_j$ sono i loro punteggi principali (@def:eym-scores). Per la @prop:ols-ridge-svd,
$$ X \hat\beta_\lambda = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} \, u_j u_j^{\mathsf T} y . $$ {#eq:rgl-ridge-svd}
I minimi quadrati mantengono tutta la componente $u_j u_j^{\mathsf T} y$ di $y$ lungo ogni punteggio principale. La regressione ridge la moltiplica per il fattore di contrazione $d_j^2 / (d_j^2 + \lambda)$. Il fattore è vicino a 1 dove $d_j^2$ è grande rispetto a $\lambda$, e vicino a 0 dove è piccolo.

Sui vini, $d_1^2 = 3707$ e $d_{11}^2 = 71.9$, quindi il numero di condizionamento di $X$ è 7.18. La @fig:rgl-shrink disegna i fattori per tre pesi. Per $\lambda = 224$, il peso scelto dalla @sec:rgl-choose, il fattore scende da 0.943 per la prima direzione a 0.243 per l'ultima.

::: figure fig:rgl-shrink (Fattori di contrazione della regressione ridge) {fig=c5-rgl-shrink width=0.8}
I fattori di contrazione $d_j^2/(d_j^2 + \lambda)$ della regressione ridge sui vini di addestramento, lungo le direzioni principali $j = 1, \dots, 11$, per $\lambda = 100$, 224 e 1000.
:::

La varianza del punteggio principale $j$ è $d_j^2/n$, quindi le ultime direzioni sono quelle in cui i vini variano meno. Lì i dati dicono meno su $y$, e l'adattamento ai minimi quadrati ha più rumore. La regressione ridge si fida meno di queste direzioni.

## Gradi di libertà effettivi

I minimi quadrati con $p$ colonne indipendenti adattano $p$ parametri, e la traccia della loro matrice cappello è $p$. La regressione ridge adatta gli stessi $p$ coefficienti, ma la penalizzazione li trattiene. La traccia conta quanti ne adatta effettivamente.

::: definition def:rgl-effective-df (Gradi di libertà effettivi)
I **gradi di libertà effettivi** della regressione ridge con il peso $\lambda \ge 0$ sono $\operatorname{df}(\lambda) = \operatorname{tr} H_\lambda$.
:::

::: lean def:rgl-effective-df
:::

::: theorem thm:rgl-effective-df (Gradi di libertà della regressione ridge)
Sia $X$ di rango $p$. Allora
$$ \operatorname{df}(\lambda) = \sum_{j=1}^p \frac{d_j^2}{d_j^2 + \lambda} . $$ {#eq:rgl-df}
Quindi $\operatorname{df}(0) = p$, la funzione $\operatorname{df}$ è strettamente decrescente su $[0, \infty)$ e $\operatorname{df}(\lambda) \to 0$ per $\lambda \to \infty$.
:::

::: proof
Da $X = UDV^{\mathsf T}$ e $V^{\mathsf T} V = V V^{\mathsf T} = I$ si ottiene $X^{\mathsf T} X + \lambda I = V (D^2 + \lambda I) V^{\mathsf T}$. La sua inversa è $V (D^2 + \lambda I)^{-1} V^{\mathsf T}$, quindi
$$ H_\lambda = U D V^{\mathsf T} V (D^2 + \lambda I)^{-1} V^{\mathsf T} V D U^{\mathsf T} = U \operatorname{diag}\Big( \frac{d_j^2}{d_j^2 + \lambda} \Big) U^{\mathsf T} . $$
La traccia soddisfa $\operatorname{tr}(AB) = \operatorname{tr}(BA)$, e $U^{\mathsf T} U = I$. Quindi $\operatorname{tr} H_\lambda$ è la traccia della matrice diagonale, cioè l'@eq:rgl-df. Ogni termine vale 1 per $\lambda = 0$ perché $d_j > 0$. Ogni termine è strettamente decrescente in $\lambda$ e tende a 0, e lo fa anche la somma.
:::

::: lean thm:rgl-effective-df
:::

Quindi il peso $\lambda$ sposta il modello dai minimi quadrati con $p$ parametri alla previsione costante $\bar y$ senza parametri. La @fig:rgl-ridge-path disegna i coefficienti ridge in funzione di $\operatorname{df}(\lambda)$ invece che di $\lambda$. Questa scala non dipende dalle unità di $\lambda$. Sui vini $\operatorname{df}(100) = 9.24$, $\operatorname{df}(224) = 8.07$ e $\operatorname{df}(1000) = 4.99$.

::: figure fig:rgl-ridge-path (Coefficienti ridge in funzione dei gradi di libertà effettivi) {fig=c5-rgl-ridge-path width=0.85}
I coefficienti ridge dei vini di addestramento in funzione dei gradi di libertà effettivi. All'estremità destra ci sono i minimi quadrati, a quella sinistra $b = 0$. Cinque misure sono a colori: alcol, acidità volatile, solfati, densità e acidità fissa. La linea tratteggiata indica $\lambda = 224$.
:::

Non tutti i coefficienti si avvicinano a 0. Per $\lambda = 224$ l'alcol scende da 0.317 a 0.247, ma la densità passa da $-0.011$ a $-0.058$ e l'acidità fissa da 0.026 a 0.049. La regressione ridge contrae l'adattamento lungo le direzioni principali, e un coefficiente è una somma su tutte le direzioni. Le colonne correlate tendono ad avere coefficienti simili.

## Distorsione, varianza e una distribuzione a priori

La contrazione introduce una distorsione e in cambio dà una varianza minore. Per il @thm:ols-ridge-mse un certo $\lambda > 0$ dà un errore quadratico medio totale minore di quello dei minimi quadrati, per ogni vero $\beta$. Il peso ottimale dipende da $\beta$ e da $\sigma^2$, che non conosciamo.

Due altre interpretazioni dello stimatore sono utili. La prima sostituisce la penalizzazione con una palla, la seconda con una [[prior-distribution|distribuzione a priori]].

::: proposition prop:rgl-ridge-prior (Due interpretazioni della regressione ridge)
Sia $\lambda > 0$.

1. Sia $t = \lVert \hat\beta_\lambda \rVert$. Allora $\hat\beta_\lambda$ minimizza $\lVert y - Xb \rVert^2$ sulla palla $\lVert b \rVert \le t$.
2. Sia $y = X\beta + \varepsilon$ con $\varepsilon \sim N(0, \sigma^2 I)$ e si dia a $\beta$ la legge a priori $N(0, \tau^2 I)$. Allora la [[posterior-distribution|posteriore]] di $\beta$ è normale, e la sua media e la sua moda sono $\hat\beta_\lambda$ con $\lambda = \sigma^2 / \tau^2$.
:::

::: proof
1. Sia $\lVert b \rVert \le t$ e supponi che $\lVert y - Xb \rVert^2 < \lVert y - X\hat\beta_\lambda \rVert^2$. Allora
$$ \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2 < \lVert y - X\hat\beta_\lambda \rVert^2 + \lambda t^2 , $$
e il secondo membro è la funzione obiettivo penalizzata in $\hat\beta_\lambda$. Questo contraddice la minimalità di $\hat\beta_\lambda$.

2. La densità a posteriori è proporzionale alla verosimiglianza moltiplicata per la legge a priori. Il suo logaritmo è, a meno di una costante,
$$ -\frac{1}{2\sigma^2} \lVert y - Xb \rVert^2 - \frac{1}{2\tau^2} \lVert b \rVert^2 = -\frac{1}{2\sigma^2} \Big( \lVert y - Xb \rVert^2 + \lambda \lVert b \rVert^2 \Big) . $$
Sviluppa la parentesi: è $b^{\mathsf T} (X^{\mathsf T} X + \lambda I) b - 2 b^{\mathsf T} X^{\mathsf T} y + \lVert y \rVert^2$. Completa il quadrato con $M = X^{\mathsf T} X + \lambda I$. La parentesi è $(b - \hat\beta_\lambda)^{\mathsf T} M (b - \hat\beta_\lambda)$ più un termine senza $b$. Quindi la legge a posteriori è $N(\hat\beta_\lambda, \sigma^2 M^{-1})$. Una densità normale ha la media nel suo massimo.
:::

::: lean prop:rgl-ridge-prior
:::

Una varianza a priori grande $\tau^2$ significa una credenza debole che i coefficienti siano piccoli, e dà un $\lambda$ piccolo. L'@exr:rgl-prior-lasso trova la legge a priori che dà il lasso.

## Calcolo del percorso

Una decomposizione ai valori singolari fornisce lo stimatore per tutti i pesi in una volta sola, per la @prop:ols-ridge-svd.

::: algorithm alg:rgl-ridge (Percorso ridge con la SVD)
Input: la matrice standardizzata $X$, $n \times p$, di rango $p$, la risposta centrata $y$ e i pesi $\lambda_1, \dots, \lambda_m \ge 0$.
1. calcola la SVD ridotta $X = U D V^{\mathsf T}$ (@thm:svd)
2. $c \leftarrow U^{\mathsf T} y$
3. per $k = 1, \dots, m$:
4. | $\hat\beta_{\lambda_k} \leftarrow V w$ con $w_j = d_j c_j / (d_j^2 + \lambda_k)$
5. | $\operatorname{df}(\lambda_k) \leftarrow \sum_j d_j^2 / (d_j^2 + \lambda_k)$
6. restituisci i coefficienti e i gradi di libertà
:::

La SVD costa $O(np^2)$ operazioni, e ogni peso poi costa $O(p^2)$. Il tipo `Ridge` di `examples/C5/shrink/ridge.go` conserva $D$, $V$ e $c$, e i suoi metodi `Coef`, `Shrink` e `DF` restituiscono i coefficienti, i fattori e i gradi di libertà.

::: check chk:rgl-ridge
1. Quanto valgono $H_\lambda$ e $\operatorname{df}(\lambda)$ quando $X^{\mathsf T} X = n I$?
2. Sui vini, quale direzione principale contrae di più la regressione ridge con $\lambda = 224$, e di quale fattore?
3. Nell'interpretazione come posteriore, che cosa succede a $\lambda$ quando la varianza del rumore $\sigma^2$ raddoppia?
:::
