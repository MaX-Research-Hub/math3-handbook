---
title: Componenti principali con la SVD
source: content/C5-data-analysis/03-pca/02-eym-svd.md
source_hash: "80c05a90"
translator: agent
reviewed_by: ""
---

Sia $X \in \mathbb{R}^{n \times p}$ con media $\bar x$ e dati centrati $X_c = X - \mathbf{1} \bar x^{\mathsf T}$ di rango $r$. Scrivi la SVD sottile come $X_c = U \Sigma V^{\mathsf T}$, con $U \in \mathbb{R}^{n \times r}$ e $V \in \mathbb{R}^{p \times r}$ a colonne ortonormali e $\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_r)$, $\sigma_1 \ge \dots \ge \sigma_r > 0$. Allora
$$ S = \frac{1}{n - 1} X_c^{\mathsf T} X_c = V \, \frac{\Sigma^2}{n - 1} \, V^{\mathsf T} , \qquad \lambda_j = \frac{\sigma_j^2}{n - 1} , $$ {#eq:eym-s-from-svd}
e gli autovalori $\lambda_{r+1}, \dots, \lambda_p$ sono nulli. Questo è il @thm:pca-svd. Indichiamo con $U_k$ e $V_k$ le prime $k$ colonne di $U$ e $V$, e con $\Sigma_k = \operatorname{diag}(\sigma_1, \dots, \sigma_k)$.

## Punteggi, carichi e ricostruzione

::: definition def:eym-scores (Carichi e punteggi)
Sia $X_c = U \Sigma V^{\mathsf T}$ la SVD sottile dei dati centrati. La colonna $v_j$ di $V$ è il vettore di **carichi** della componente $j$, e il suo elemento $v_{lj}$ è il carico della variabile $l$ sulla componente $j$. Il punteggio della riga $i$ sulla componente $j$ è $z_{ij} = (x_i - \bar x)^{\mathsf T} v_j$. I punteggi sulle prime $k$ componenti formano la matrice $n \times k$
$$ X_c V_k = U_k \Sigma_k . $$ {#eq:eym-scores}
La ricostruzione della riga $i$ a partire da $k$ componenti è $\hat x_i = \bar x + V_k V_k^{\mathsf T} (x_i - \bar x)$.
:::

::: lean def:eym-scores
:::

I vettori dei carichi sono le direzioni principali di A1. Il termine «carico» sottolinea che $v_{lj}$ indica quanto la variabile $l$ pesa nella componente $j$. Alcuni testi moltiplicano i carichi per $\sqrt{\lambda_j}$, e la @sec:eym-beyond usa questa scala nel biplot. Ciascun $v_j$ è determinato a meno del segno quando i $\sigma_j$ sono distinti. Un programma fissa il segno, per esempio rendendo positivo l'elemento di modulo massimo, e allora cambia segno anche a $u_j$.

La @fig:eym-mean-loadings disegna i carichi delle cifre come immagini. Il primo carico è scuro a sinistra in basso al centro, e chiaro in alto e in basso nelle colonne centrali e in alto a destra. Un'immagine con un primo punteggio alto ha l'inchiostro dove un quattro o un sei hanno il tratto. I quattro hanno come primo punteggio medio 22.3 e i sei 16.2, contro 5.4 per gli uni. Il secondo carico è una barra verticale scura nelle due colonne centrali, chiaro in basso a destra. Un secondo punteggio alto appartiene ai sette (media 15.8) e agli uni (12.7), i cui tratti scendono lungo il centro. I carichi successivi mostrano schemi più fini e trattano meno varianza.

::: figure fig:eym-mean-loadings {fig=c5-eym-mean-loadings width=0.95}
La cifra media $\bar x$ (a sinistra) e i primi sei carichi $v_1, \dots, v_6$ delle cifre, ciascuno disegnato come immagine di 8 per 8 pixel. La media va dal bianco (0) al nero (16), e un carico dal bianco ($-0.4$) attraverso il grigio (0) al nero ($0.4$). Le varianze delle sei componenti sono 179.01, 163.72, 141.79, 101.10, 69.51 e 59.11.
:::

::: proposition prop:eym-reconstruction-error (Errore della ricostruzione)
Sia $1 \le k < r$ e sia $A_k$ la SVD troncata di rango $k$ di $A = X_c$ (@eq:svdc-ak). Allora $X_c V_k V_k^{\mathsf T} = A_k$, e
$$ \sum_{i=1}^{n} \lVert x_i - \hat x_i \rVert^2 = \lVert X_c - A_k \rVert_F^2 = \sum_{j > k} \sigma_j^2 = (n - 1) \sum_{j > k} \lambda_j . $$ {#eq:eym-reconstruction-error}
:::

::: proof
Poiché $V^{\mathsf T} V_k$ è la matrice $r \times k$ con l'identità in alto e zeri sotto, $X_c V_k = U \Sigma V^{\mathsf T} V_k = U_k \Sigma_k$. Quindi $X_c V_k V_k^{\mathsf T} = U_k \Sigma_k V_k^{\mathsf T} = A_k$. La riga $i$ di $X_c - X_c V_k V_k^{\mathsf T}$ è $\bigl( (x_i - \bar x) - V_k V_k^{\mathsf T} (x_i - \bar x) \bigr)^{\mathsf T} = (x_i - \hat x_i)^{\mathsf T}$. Quindi la somma a sinistra è $\lVert X_c - A_k \rVert_F^2$. Ora $X_c - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$ è una SVD con valori singolari $\sigma_{k+1}, \dots, \sigma_r$, e il @thm:norm-sigma dà $\sum_{j > k} \sigma_j^2$. L'ultima forma è l'@eq:eym-s-from-svd.
:::

::: lean prop:eym-reconstruction-error
:::

Questo è di nuovo il @thm:best-subspace, con la ricostruzione al posto della proiezione. L'errore relativo dell'intero insieme di dati è $\lVert X_c - A_k \rVert_F / \lVert X_c \rVert_F$. Il suo quadrato è la quota di varianza che le prime $k$ componenti non trattengono.

La @fig:eym-reconstruction ricostruisce uno zero. Il suo primo punteggio è $-1.26$, piccolo rispetto al secondo, $-21.27$. Così una componente restituisce quasi la cifra media, e due componenti disegnano già l'anello. Con 20 componenti l'errore è un quarto della distanza dalla media.

::: figure fig:eym-reconstruction {fig=c5-eym-reconstruction width=0.95}
La prima immagine delle cifre, uno zero (a sinistra), e le sue ricostruzioni $\hat x$ con $k = 1, 2, 5, 10$ e 20 componenti. Gli errori relativi $\lVert x - \hat x \rVert / \lVert x - \bar x \rVert$ sono 1.00, 0.74, 0.48, 0.38 e 0.26. I primi due punteggi dell'immagine sono $-1.26$ e $-21.27$.
:::

## Perché il programma usa la SVD

Gli autovalori di $S$ e la SVD di $X_c$ danno le stesse componenti in aritmetica esatta. In virgola mobile differiscono. Una SVD stabile all'indietro trova ciascun $\sigma_j$ con un errore assoluto di circa $u \sigma_1$, dove $u$ è l'arrotondamento unitario (@thm:svdc-perturbation). Quindi $\lambda_j$ risulta con errore relativo $u \sigma_1 / \sigma_j$. Per formare $S$ arrotondiamo i suoi elementi, con errori di circa $u \lVert S \rVert_2 = u \lambda_1$. Allora anche un programma perfetto per gli autovalori trova $\lambda_j$ solo con errore relativo $u \lambda_1 / \lambda_j = u (\sigma_1 / \sigma_j)^2$.

Formare $S$ eleva al quadrato il rapporto. Con $\sigma_1 / \sigma_j = 10^6$ e $u \approx 10^{-16}$, la SVD dà $\lambda_j$ con circa 10 cifre esatte e la via che passa per $S$ con circa 4. La SVD sottile costa $O(np \min(n, p))$ operazioni, lo stesso ordine di formare $S$ quando $n \ge p$. Quindi il programma non forma mai $S$.

::: algorithm alg:eym-pca (Componenti principali con la SVD sottile)
1. $\bar x \leftarrow$ le medie delle colonne di $X$
2. $X_c \leftarrow X - \mathbf{1} \bar x^{\mathsf T}$
3. calcola la SVD sottile $X_c = U \Sigma V^{\mathsf T}$ con bidiagonalizzazione e l'algoritmo di Golub-Reinsch (@alg:svdc-bidiagonalize, @alg:svdc-golub-reinsch)
4. per $j = 1, \dots, r$:
5. | se l'elemento di modulo massimo di $v_j$ è negativo: $v_j \leftarrow -v_j$ e $u_j \leftarrow -u_j$
6. $\lambda_j \leftarrow \sigma_j^2 / (n - 1)$ per ogni $j$
7. restituisci $\bar x$, $V$, i $\lambda_j$ e i punteggi $U_k \Sigma_k$
:::

La funzione `PCA` del pacchetto `pca` esegue le righe da 1 a 6. Chiama `svd.SVD` del pacchetto `examples/C3/svd`, il programma del Capitolo 5 di C3.

```go file=examples/C5/pca/pca.go region=eym-pca
Xc, m := Centre(X)
U, sigma, V, _, err := svd.SVD(Xc)
if err != nil {
    return nil, err
}
for j := range sigma {
    big := 0
    for i := 1; i < V.Rows; i++ {
        if math.Abs(V.At(i, j)) > math.Abs(V.At(big, j)) {
            big = i
        }
    }
    if V.At(big, j) < 0 {
        for i := 0; i < V.Rows; i++ {
            V.Set(i, j, -V.At(i, j))
        }
        for i := 0; i < U.Rows; i++ {
            U.Set(i, j, -U.At(i, j))
        }
    }
}
lam := make([]float64, len(sigma))
for j, s := range sigma {
    lam[j] = s * s / float64(X.Rows-1)
}
```

Il test `TestIrisEigenvalues` lo esegue sui 150 fiori di iris di `bezdekIris.data` [@fisher1936; @anderson1935; @bezdek1999]. Trova gli autovalori 4.2282, 0.2427, 0.0782 e 0.0238. La prima componente trattiene il 92.46 per cento della varianza, e l'@exr:eym-iris-share ti chiede di verificarlo.

## Più variabili che righe

Uno studio sull'espressione genica può avere $n = 100$ campioni e $p = 20000$ geni. Allora $S$ ha ordine 20000, mentre i dati hanno rango al più 99. Le righe forniscono una matrice piccola con la stessa informazione, la matrice di Gram delle righe centrate del Capitolo 1 di questo volume.

::: proposition prop:eym-gram-trick (La matrice di Gram delle righe centrate)
Sia $G = X_c X_c^{\mathsf T} \in \mathbb{R}^{n \times n}$. Allora $G = U \Sigma^2 U^{\mathsf T}$, quindi gli autovalori non nulli di $G$ sono $\sigma_1^2, \dots, \sigma_r^2$, con autovettori $u_1, \dots, u_r$. Per $j \le r$ i carichi e i punteggi sono
$$ v_j = \frac{1}{\sigma_j} X_c^{\mathsf T} u_j , \qquad X_c v_j = \sigma_j u_j . $$ {#eq:eym-gram-trick}
Formare $G$ e i suoi autovalori costa $O(n^2 p + n^3)$ operazioni, contro $O(n p^2 + p^3)$ per $S$.
:::

::: lean prop:eym-gram-trick
:::

La dimostrazione moltiplica la SVD sottile (@exr:eym-gram-trick). Per i geni il problema agli autovalori ha ordine 100 invece di 20000. La proposizione conta più di quanto suggerisca il suo costo. I punteggi dipendono dai dati solo attraverso i prodotti scalari delle righe centrate. La @sec:eym-mds usa questo fatto per collocare punti quando se ne conoscono solo le distanze.

## La forma variazionale

A1 trovò le direzioni principali una alla volta. Due risultati di A2 e C3 le danno tutte e $k$ insieme. Il quoziente di Rayleigh $R_S(v) = v^{\mathsf T} S v / v^{\mathsf T} v$ è la varianza lungo la retta generata da $v \ne 0$. Il teorema di Courant e Fischer (@thm:man-courant-fischer) dice
$$ \lambda_k = \max_{\dim \mathcal{V} = k} \; \min_{v \in \mathcal{V}, \, v \ne 0} R_S(v) . $$ {#eq:eym-courant-fischer}
Quindi $\lambda_k$ è la massima varianza garantita su ogni retta di un opportuno sottospazio di dimensione $k$. Il sottospazio che la raggiunge è l'immagine di $V_k$.

La somma delle varianze ammette a sua volta una forma massima. Ky Fan ha dimostrato [@fan1951] che per una matrice simmetrica $S$ e per $1 \le k \le p$,
$$ \max \bigl\{ \operatorname{tr}(W^{\mathsf T} S W) : W \in \mathbb{R}^{p \times k}, \; W^{\mathsf T} W = I_k \bigr\} = \lambda_1 + \dots + \lambda_k , $$ {#eq:eym-trace-max}
con massimo in $W = V_k$. La traccia $\operatorname{tr}(W^{\mathsf T} S W) = \lVert X_c W \rVert_F^2 / (n - 1)$ è la varianza delle proiezioni sullo spazio generato da $W$. Per il teorema di Pitagora, $\lVert X_c \rVert_F^2$ è dato da questa parte proiettata più le distanze al quadrato dallo spazio generato. Quindi l'@eq:eym-trace-max è il @thm:best-subspace sotto un'altra forma.

::: check chk:eym-svd
1. Una matrice di dati centrata con $n = 10$ righe ha valori singolari 6, 3 e 0. Trova gli autovalori di $S$ e la quota della prima componente.
2. Un programma cambia il segno di $v_j$. Perché deve cambiare anche il segno di $u_j$?
3. I dati hanno $n = 50$ righe e $p = 10000$ colonne. Quale matrice di quale ordine diagonalizza la via della @prop:eym-gram-trick?
:::
