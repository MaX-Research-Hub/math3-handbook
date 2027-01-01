---
title: Analisi discriminante
source: content/C5-data-analysis/05-classification/03-clf-lda.md
source_hash: "7e0bc1ed"
translator: agent
reviewed_by: ""
---

Il primo modo per stimare il classificatore di Bayes è modellare ogni densità di classe $f_k$ e sostituire le stime nell'@eq:clf-posterior. Il modello più semplice considera ogni classe una distribuzione normale multivariata.

## Classi gaussiane

Abbia la classe $k$ la densità normale $f_k$ con media $\mu_k$ e covarianza definita positiva $\Sigma_k$ (@prop:sdist-mvn-density). La costante $-\frac p2 \log 2\pi$ è la stessa per ogni classe, quindi il classificatore di Bayes sceglie una classe $k$ con il punteggio massimo
$$ \delta_k(x) = \log \pi_k - \tfrac12 \log \det \Sigma_k - \tfrac12 (x - \mu_k)^T \Sigma_k^{-1} (x - \mu_k) . $$ {#eq:clf-qda-score}

::: theorem thm:clf-lda-linear (Una covarianza comune dà confini lineari)
Supponi che tutte le classi abbiano la stessa covarianza $\Sigma$. Allora il classificatore di Bayes sceglie una classe $k$ con il punteggio massimo
$$ \delta_k(x) = x^T \Sigma^{-1} \mu_k - \tfrac12 \mu_k^T \Sigma^{-1} \mu_k + \log \pi_k , $$
una funzione affine di $x$. Se $\mu_k \ne \mu_l$, l'insieme dei punti dove le classi $k$ e $l$ sono in parità è un iperpiano. Per due classi il logaritmo del rapporto di probabilità è
$$ \log \frac{p_1(x)}{p_0(x)} = w^T x + c , \qquad w = \Sigma^{-1} (\mu_1 - \mu_0) , \quad c = \log \frac{\pi_1}{\pi_0} - \tfrac12 (\mu_1 + \mu_0)^T w . $$ {#eq:clf-lda-odds}
:::

::: proof
Nell'@eq:clf-qda-score con $\Sigma_k = \Sigma$, il termine $-\frac12 \log \det \Sigma$ e il termine $-\frac12 x^T \Sigma^{-1} x$ della forma quadratica sviluppata sono gli stessi per ogni classe. Omettendoli si ottiene il $\delta_k$ enunciato. La differenza $\delta_k - \delta_l$ è affine con gradiente $\Sigma^{-1} (\mu_k - \mu_l)$, che non è nullo quando $\mu_k \ne \mu_l$, quindi il suo insieme degli zeri è un iperpiano. Per due classi, $\log (p_1 / p_0) = \log (\pi_1 f_1) - \log (\pi_0 f_0) = \delta_1 - \delta_0$, e sviluppando si ottengono $w$ e $c$.
:::

::: lean thm:clf-lda-linear
:::

Con probabilità a priori uguali, il $\delta_k$ massimo appartiene alla media $\mu_k$ più vicina a $x$ nella [[mahalanobis-distance|distanza di Mahalanobis]] di $\Sigma$. Quando le covarianze sono diverse, il termine $-\frac12 x^T \Sigma_k^{-1} x$ non si annulla più e i confini sono superfici quadratiche.

## Le regole di sostituzione

Abbia l'insieme di addestramento $n_k$ punti della classe $k$, con $n = \sum_k n_k$. Stima $\pi_k$ con $\hat\pi_k = n_k / n$, $\mu_k$ con la media di classe $\hat\mu_k$ e $\Sigma_k$ con la covarianza campionaria di classe $\hat\Sigma_k$ con divisore $n_k - 1$. La covarianza aggregata è
$$ \hat\Sigma = \frac{1}{n - K} \sum_{k=1}^K (n_k - 1) \, \hat\Sigma_k . $$

::: definition def:clf-lda (Analisi discriminante lineare e quadratica)
L'**analisi discriminante lineare** (**LDA**) è il classificatore che sceglie il punteggio massimo nell'@eq:clf-qda-score con $\pi_k$, $\mu_k$ e ogni $\Sigma_k$ sostituiti rispettivamente da $\hat\pi_k$, $\hat\mu_k$ e la covarianza aggregata $\hat\Sigma$. L'**analisi discriminante quadratica** (**QDA**) fa lo stesso con $\Sigma_k$ sostituito da $\hat\Sigma_k$.
:::

::: lean def:clf-lda
:::

Le regole usano la formula di Bayes come se le stime fossero esatte. L'LDA stima $Kp$ medie e $p(p+1)/2$ elementi di covarianza; la QDA stima $K p (p+1) / 2$ elementi di covarianza. Per le 10 misure medie dei tumori, ciò corrisponde a 55 elementi per l'LDA e 110 per la QDA.

::: algorithm alg:clf-lda (Analisi discriminante)
Input: punti di addestramento $x_i \in \mathbb{R}^p$ con classi $y_i \in \{1, \dots, K\}$, ogni classe con $n_k > p$ punti non tutti su un unico iperpiano; una scelta tra covarianze aggregate o separate; un nuovo punto $x$.
1. Per ogni classe $k$, calcola $\hat\pi_k$, $\hat\mu_k$ e $\hat\Sigma_k$.
2. Se le covarianze sono aggregate, sostituisci ogni $\hat\Sigma_k$ con $\hat\Sigma$.
3. Fattorizza $\hat\Sigma_k = L_k L_k^T$ con la fattorizzazione di Cholesky (@thm:cholesky), in modo che $\log \det \hat\Sigma_k = 2 \sum_j \log (L_k)_{jj}$.
4. Per il nuovo punto, risolvi $L_k z_k = x - \hat\mu_k$ e poni $\hat\delta_k(x) = \log \hat\pi_k - \sum_j \log (L_k)_{jj} - \frac12 |z_k|^2$.
5. Restituisci una classe con il $\hat\delta_k(x)$ massimo. La legge a posteriori stimata è $\hat p_k(x) = e^{\hat\delta_k(x)} / \sum_l e^{\hat\delta_l(x)}$.
:::

L'adattamento costa $O(n p^2 + K p^3)$ operazioni e ogni nuovo punto costa $O(K p^2)$. La condizione su $n_k$ garantisce che ogni $\hat\Sigma_k$ sia definita positiva. La funzione `FitGaussian` del pacchetto `classify` esegue i passi da 1 a 3, e `Predict` esegue i passi 4 e 5.

Nella @fig:clf-lda-qda le covarianze sono diverse, quindi il confine di Bayes è una conica e la QDA ne segue la curvatura. Su 2000 nuovi punti dalla stessa legge (seme 20260602), l'LDA commette 420 errori e la QDA 360.

::: figure fig:clf-lda-qda {fig=c5-clf-lda-qda width=0.95}
Due classi simulate (seme 20260502), 100 punti ciascuna: la classe 0 (punti pieni) è normale con media $(0, 0)$ e covarianza $I$, la classe 1 (punti vuoti) è normale con media $(2, 1)$ e una covarianza dilatata lungo una diagonale. La retta è il confine dell'LDA e la curva è il confine della QDA. L'LDA classifica erroneamente 38 dei 200 punti di addestramento e la QDA 31.
:::

Sui tumori prendiamo le 10 misure medie e la partizione della @sec:clf-opening. L'LDA commette 9 errori sui 169 tumori di prova e la QDA 10. Sull'insieme di addestramento la QDA commette meno errori, 24 contro 29, poiché ha più parametri per adattarsi. Con tutte le 30 misure, l'LDA commette 7 errori di prova e la QDA 8.

## Discriminante di Fisher

Fisher pose una domanda diversa, senza modello gaussiano: lungo quale direzione le classi si separano meglio? Misura la dispersione all'interno delle classi e quella tra loro con le matrici entro le classi e tra le classi
$$ S_W = \sum_{k=1}^K \sum_{i : y_i = k} (x_i - \hat\mu_k)(x_i - \hat\mu_k)^T , \qquad B = \sum_{k=1}^K n_k (\hat\mu_k - \bar x)(\hat\mu_k - \bar x)^T , $$
con $\bar x$ la media di tutti gli $n$ punti. Osserva che $S_W = (n - K) \hat\Sigma$. La proiezione $w^T x$ ha somma dei quadrati entro le classi $w^T S_W w$ e somma dei quadrati tra le classi $w^T B w$.

::: definition def:clf-fisher (Discriminante lineare di Fisher)
Sia $S_W$ definita positiva. Per $w \ne 0$, poni $J(w) = w^T B w / w^T S_W w$. Il **discriminante lineare di Fisher** è una direzione $w_1$ che massimizza $J$. Per $j > 1$, la direzione $w_j$ massimizza $J$ tra i vettori $w \ne 0$ con $w^T S_W w_i = 0$ per ogni $i < j$. I valori $w_j^T x$ sono le coordinate discriminanti di $x$.
:::

::: lean def:clf-fisher
:::

::: theorem thm:clf-fisher (Le direzioni di Fisher risolvono un problema generalizzato di autovalori)
Sia $S_W = L L^T$ la fattorizzazione di Cholesky e sia $C = L^{-1} B L^{-T}$ con autovalori $\lambda_1 \ge \dots \ge \lambda_p \ge 0$ e autovettori ortonormali $v_1, \dots, v_p$. Allora $w_j = L^{-T} v_j$ soddisfa
$$ B w_j = \lambda_j S_W w_j , \qquad J(w_j) = \lambda_j , $$
e $w_j$ è la $j$-esima direzione della @def:clf-fisher. Al più $K - 1$ tra i $\lambda_j$ sono positivi.
:::

::: proof
L'applicazione $w \mapsto v = L^T w$ è una biiezione dei vettori non nulli. Dà $w^T S_W w = v^T v$ e $w^T B w = v^T C v$, quindi $J(w)$ è il [[rayleigh-quotient|rapporto di Rayleigh]] di $C$ in $v$. La matrice $C$ è simmetrica e semidefinita positiva, quindi ha gli autovettori dell'enunciato (@thm:spectral-real). Il vincolo $w^T S_W w_i = 0$ diventa $v^T v_i = 0$. Scrivi $v = \sum_i c_i v_i$. Sotto i vincoli per $i < j$ si ha $c_i = 0$ per $i < j$, e
$$ J(w) = \frac{\sum_{i \ge j} \lambda_i c_i^2}{\sum_{i \ge j} c_i^2} \le \lambda_j , $$
con uguaglianza per $v = v_j$. Poiché $B = L C L^T$, si ottiene $B w_j = L C v_j = \lambda_j L v_j = \lambda_j S_W w_j$. Infine, $B = \sum_k n_k d_k d_k^T$ con $d_k = \hat\mu_k - \bar x$ e $\sum_k n_k d_k = 0$, quindi i $d_k$ generano al più $K - 1$ dimensioni. Perciò $C$ ha rango al più $K - 1$ e quindi al più $K - 1$ autovalori positivi.
:::

::: lean thm:clf-fisher
:::

L'equazione $B w = \lambda S_W w$ è un problema generalizzato di autovalori e la fattorizzazione di Cholesky lo trasforma in un problema ordinario simmetrico. Per due classi la direzione di Fisher è la normale al confine dell'LDA.

::: proposition prop:clf-fisher-lda (Fisher e l'LDA concordano per due classi)
Sia $K = 2$ e $d = \hat\mu_1 - \hat\mu_0 \ne 0$. Allora $B = (n_0 n_1 / n) \, d d^T$ e $w_1$ è un multiplo di $S_W^{-1} d$, che è un multiplo della normale dell'LDA $\hat\Sigma^{-1} (\hat\mu_1 - \hat\mu_0)$.
:::

::: proof
Poiché $\bar x = (n_0 \hat\mu_0 + n_1 \hat\mu_1) / n$, si ha $\hat\mu_0 - \bar x = -(n_1 / n) d$ e $\hat\mu_1 - \bar x = (n_0 / n) d$. Quindi $B = (n_0 n_1^2 + n_1 n_0^2) n^{-2} \, d d^T = (n_0 n_1 / n) \, d d^T$. Questa non è nulla, quindi $C = L^{-1} B L^{-T}$ è semidefinita positiva e non nulla, e $\lambda_1 > 0$. Allora $B w_1 = (n_0 n_1 / n)(d^T w_1) \, d$, e $B w_1 = \lambda_1 S_W w_1$ con $\lambda_1 > 0$ dà $S_W w_1 \propto d$. Infine, $S_W = (n - 2) \hat\Sigma$.
:::

::: lean prop:clf-fisher-lda
:::

Fisher fornisce una direzione e nessuna soglia; l'LDA aggiunge la soglia $c$ dell'@eq:clf-lda-odds a partire dalle probabilità a priori. Sui tumori il programma trova la direzione di Fisher e la normale dell'LDA parallele fino a 15 cifre.

I pinguini mostrano come le direzioni servono per disegnare i dati. Prendi i 342 pinguini con lunghezza del becco, profondità del becco, lunghezza della pinna e massa corporea, standardizzati, in tre specie. Gli autovalori non nulli sono $\lambda_1 = 15.02$ e $\lambda_2 = 2.32$, e gli altri due sono nulli entro l'arrotondamento, come afferma il @thm:clf-fisher per $K = 3$. La @fig:clf-fisher rappresenta i pinguini nelle due direzioni.

::: figure fig:clf-fisher {fig=c5-clf-fisher width=0.95}
I 342 pinguini nelle loro due coordinate discriminanti: Adelie (punti pieni), Chinstrap (punti vuoti) e Gentoo (croci). La prima coordinata ($\lambda_1 = 15.02$) colloca i Gentoo ben a sinistra. La seconda ($\lambda_2 = 2.32$) colloca i Chinstrap sopra gli Adelie. L'LDA classifica erroneamente 4 dei 342 pinguini, che sono cerchiati.
:::

Standardizziamo ogni direzione in modo che la varianza aggregata entro le specie lungo essa sia 1. La prima direzione è allora $w_1 = (-0.48, 2.05, -1.21, -1.04)$ sulle misure standardizzate, un becco alto contro una pinna lunga e un corpo pesante: i Gentoo hanno becchi poco profondi e pinne lunghe. La seconda è $w_2 = (2.28, 0.04, -0.19, -1.37)$, un becco lungo su un corpo leggero, che contraddistingue i Chinstrap. L'LDA adattato a tutti i 342 pinguini ne classifica erroneamente 4: un Adelie chiamato Chinstrap e tre Chinstrap chiamati Adelie.

::: check chk:clf-lda
1. Con tre classi nel piano e una covarianza comune, come appare l'insieme dei confini?
2. Quanti numeri stima la QDA per due classi sulle 10 misure dei tumori, contando medie, covarianze e una probabilità a priori?
3. Perché $J(c w) = J(w)$ per ogni $c \ne 0$ e che cosa implica ciò sulla lunghezza di $w_1$?
:::
