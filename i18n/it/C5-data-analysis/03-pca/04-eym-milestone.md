---
title: Il teorema di Eckart-Young-Mirsky
source: content/C5-data-analysis/03-pca/04-eym-milestone.md
source_hash: "e5483a1b"
translator: agent
reviewed_by: ""
---

La @prop:eym-reconstruction-error afferma che le prime $k$ componenti ricostruiscono i dati con errore $\lVert X_c - A_k \rVert_F$. A1 ha dimostrato che nessuna matrice di rango $k$ fa meglio nella norma di Frobenius e nella norma 2 (@thm:eckart-young). Questa sezione dimostra lo stesso risultato per ogni norma unitariamente invariante, come la norma nucleare. L'approssimazione con componenti principali non dipende dalla scelta tra queste norme.

Sia $A$ una matrice reale $m \times n$, $\nu = \min(m, n)$, con valori singolari $\sigma_1 \ge \dots \ge \sigma_\nu \ge 0$. Scrivi $\sigma(A) = (\sigma_1(A), \dots, \sigma_\nu(A))$ quando la matrice è rilevante, e $\sigma_i(A) = 0$ per $i > \nu$. Sia $A_k$ la sua SVD troncata di rango $k$ (@eq:svdc-ak). Per le matrici reali, unitaria significa ortogonale. Quindi una norma è [[unitarily-invariant-norm|unitariamente invariante]] quando $\lVert Q A Z \rVert = \lVert A \rVert$ per ogni $Q$ e $Z$ ortogonali (@def:cond-unitarily-invariant). Le norme di Schatten e di Ky Fan della @def:cond-schatten ne sono esempi.

## Funzioni di gauge simmetriche

::: definition def:eym-symmetric-gauge (Funzione di gauge simmetrica)
Una funzione $\Phi : \mathbb{R}^\nu \to \mathbb{R}$ è una **funzione di gauge simmetrica** se è una norma e $\Phi(Px) = \Phi(x)$ e $\Phi(Dx) = \Phi(x)$ per ogni $x$, ogni matrice di permutazione $P$ e ogni matrice diagonale $D$ con elementi diagonali $\pm 1$.
:::

::: lean def:eym-symmetric-gauge
:::

Le $p$-norme dei vettori sono funzioni di gauge simmetriche, per $1 \le p \le \infty$. Lo è anche la somma dei $j$ valori $\lvert x_i \rvert$ più grandi. La norma $\lvert x_1 \rvert + 2 \lvert x_2 \rvert$ su $\mathbb{R}^2$ non lo è, poiché uno scambio degli elementi la modifica. La @fig:eym-gauge disegna tre palle unitarie.

::: figure fig:eym-gauge {fig=c5-eym-gauge width=0.55}
Le palle unitarie $\{ x : \Phi(x) \le 1 \}$ nel piano per tre funzioni di gauge simmetriche: la norma 1 (rombo), la norma 2 (cerchio) e la norma del massimo (quadrato). Appartengono alle norme nucleare, di Frobenius e spettrale di matrici $2 \times 2$. Ogni palla è simmetrica rispetto agli assi e alle diagonali. Il punto $y = (0.8, 0.6)$ appartiene alla circonferenza unitaria, e il suo rettangolo in ombra $\lvert x_i \rvert \le \lvert y_i \rvert$ è contenuta nel cerchio. Le tre gauge di $y$ valgono $1.4$, $1$ e $0.8$.
:::

Ogni norma di matrice della nostra lista è una funzione di gauge simmetrica dei valori singolari. La norma di Frobenius è la norma 2 di $\sigma(A)$, la norma 2 è la norma del massimo di $\sigma(A)$, e la norma nucleare è la norma 1. J. von Neumann ha dimostrato che questo vale per ogni norma unitariamente invariante [@vonneumann1937]. Per $x \in \mathbb{R}^\nu$ sia $\operatorname{diag}(x)$ la matrice $m \times n$ con $x_1, \dots, x_\nu$ sulla diagonale e zeri altrove.

::: proposition prop:eym-ui-gauge (Von Neumann)
Sia $\lVert \cdot \rVert$ una norma unitariamente invariante sulle matrici reali $m \times n$. Allora $\Phi(x) = \lVert \operatorname{diag}(x) \rVert$ è una funzione di gauge simmetrica, e
$$ \lVert A \rVert = \Phi(\sigma(A)) \qquad \text{per ogni } A . $$ {#eq:eym-ui-gauge}
Viceversa, per ogni funzione di gauge simmetrica $\Phi$ su $\mathbb{R}^\nu$, la funzione $A \mapsto \Phi(\sigma(A))$ è una norma unitariamente invariante.
:::

::: proof
L'applicazione $x \mapsto \operatorname{diag}(x)$ è lineare e iniettiva, quindi $\Phi$ è una norma. Sia $P$ una matrice di permutazione di ordine $\nu$. Sia $\tilde P$ la matrice di permutazione di ordine $m$ che agisce come $P$ sulle prime $\nu$ coordinate e fissa le altre, e $\tilde P'$ l'analoga di ordine $n$. Allora $\operatorname{diag}(Px) = \tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$, ed entrambi i fattori sono ortogonali, quindi $\Phi(Px) = \Phi(x)$.

Allo stesso modo, sia $D$ diagonale con elementi $\pm 1$, e $\tilde D = \operatorname{diag}(D, I_{m - \nu})$. Allora $\operatorname{diag}(Dx) = \tilde D \operatorname{diag}(x)$ con $\tilde D$ ortogonale, quindi $\Phi(Dx) = \Phi(x)$. Infine, sia $A = U \operatorname{diag}(\sigma(A)) V^{\mathsf T}$ una SVD completa, con $U$ e $V$ ortogonali. Allora $\lVert A \rVert = \lVert \operatorname{diag}(\sigma(A)) \rVert = \Phi(\sigma(A))$.

Viceversa, $\Phi(\sigma(A))$ non cambia al variare dei fattori ortogonali, poiché questi non modificano $\sigma(A)$. È positiva per $A \ne 0$, e $\sigma(cA) = \lvert c \rvert \sigma(A)$. La disuguaglianza triangolare è la parte difficile. Segue dalla disuguaglianza di von Neumann per la traccia @eq:cond-trace-inequality, e l'@exr:eym-mirsky-gauge chiede la dimostrazione.
:::

::: lean prop:eym-ui-gauge
:::

Il viceversa mostra che ogni funzione di gauge simmetrica determina una norma. Per le norme di Ky Fan, C3 ha dimostrato direttamente la disuguaglianza triangolare [@fan1951]. Ci servono altri due fatti. Il primo è che una funzione di gauge cresce con i valori assoluti dei suoi elementi.

::: proposition prop:eym-gauge-monotone (Gauge monotona)
Sia $\Phi$ una funzione di gauge simmetrica su $\mathbb{R}^\nu$. Se $\lvert x_i \rvert \le \lvert y_i \rvert$ per $i = 1, \dots, \nu$, allora $\Phi(x) \le \Phi(y)$.
:::

::: proof
Un cambio di segno non modifica $\Phi$, quindi possiamo assumere $0 \le x_i \le y_i$ per ogni $i$. Modifichiamo un elemento alla volta. Siano $x$ e $y$ diversi solo nell'elemento $i$, con $0 \le x_i \le y_i$; per $y_i = 0$ coincidono. Sia $t = x_i / y_i \in [0, 1]$, e sia $D_i$ la matrice che cambia il segno dell'elemento $i$. Allora
$$ x = \frac{1 + t}{2} \, y + \frac{1 - t}{2} \, D_i y , $$
poiché l'elemento $i$ del secondo membro è $\frac{1 + t}{2} y_i - \frac{1 - t}{2} y_i = t y_i$ e gli altri elementi sono quelli di $y$. La disuguaglianza triangolare dà $\Phi(x) \le \frac{1 + t}{2} \Phi(y) + \frac{1 - t}{2} \Phi(D_i y) = \Phi(y)$. In generale, si passa da $y$ a $x$ in $\nu$ passi di questo tipo, un elemento alla volta, e $\Phi$ non aumenta in nessun passo.
:::

::: lean prop:eym-gauge-monotone
:::

Il rettangolo della @fig:eym-gauge illustra la proposizione: tutti i punti con $\lvert x_i \rvert \le \lvert y_i \rvert$ appartengono alla palla della norma 2 che ha $y$ sul proprio bordo. La dimostrazione usa solo la proprietà di norma e il cambio di segno. Il secondo fatto è una forma della disuguaglianza di Weyl.

## Il passo fondamentale

Sia $\operatorname{rank} B \le k$, quindi $\sigma_{k+1}(B) = 0$. La disuguaglianza di Weyl @lem:weyl-singular con $X = A - B$, $Y = B$ e $j = k + 1$ dà $\sigma_{i+k}(A) \le \sigma_i(A - B) + \sigma_{k+1}(B)$. Quindi
$$ \sigma_i(A - B) \ge \sigma_{i+k}(A) , \qquad i = 1, \dots, \nu . $$ {#eq:eym-weyl-shift}
Una matrice di rango $k$ può eliminare al massimo $k$ valori singolari. L'$i$-esimo valore singolare di ciò che resta è almeno $\sigma_{i+k}(A)$.

::: theorem thm:eym-mirsky-approximation (Il teorema di Eckart-Young-Mirsky)
Sia $A$ una matrice reale $m \times n$ e $0 \le k < \nu$. Per ogni norma unitariamente invariante con funzione di gauge $\Phi$ e ogni matrice $m \times n$ $B$ con $\operatorname{rank} B \le k$,
$$ \lVert A - B \rVert \ge \lVert A - A_k \rVert = \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0) . $$ {#eq:eym-mirsky}
:::

::: proof
La matrice $A - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$ ha valori singolari $\sigma_{k+1}, \dots, \sigma_\nu$ e $k$ zeri. Quindi la @prop:eym-ui-gauge dà l'uguaglianza nell'@eq:eym-mirsky. Ora sia $\operatorname{rank} B \le k$. Per l'@eq:eym-weyl-shift, $\sigma_i(A - B) \ge \sigma_{i+k}(A) \ge 0$ per $i = 1, \dots, \nu$, dove $\sigma_{i+k}(A) = 0$ per $i + k > \nu$. Quindi gli elementi di $\sigma(A - B)$ sono almeno quelli di $(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$. Per la @prop:eym-gauge-monotone e la @prop:eym-ui-gauge,
$$ \lVert A - B \rVert = \Phi(\sigma(A - B)) \ge \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0) = \lVert A - A_k \rVert . $$
:::

::: lean thm:eym-mirsky-approximation
:::

Questo è il **teorema di Eckart-Young-Mirsky**. C. Eckart e G. Young dimostrarono il caso di Frobenius nel 1936 [@eckart1936], e L. Mirsky dimostrò il caso generale nel 1960 [@mirsky1960]. A parole: la migliore approssimazione di rango $k$ in ogni norma unitariamente invariante è la SVD troncata, e il suo errore è la norma della coda $(\sigma_{k+1}, \dots, \sigma_\nu)$ dei valori singolari. Per la norma del massimo di $\sigma$ questo vale $\sigma_{k+1}$, e per la norma 2 di $\sigma$ vale $(\sigma_{k+1}^2 + \dots + \sigma_\nu^2)^{1/2}$. Questi sono i due casi del @thm:eckart-young, che A1 dimostrò con altri metodi.

Il risultato di perturbazione di Mirsky, il @thm:svdc-mirsky, dà la stima in una riga. Poni $E = B - A$, così $A + E = B$. Allora $\lVert A - B \rVert \ge \lVert \Sigma(A) - \Sigma(B) \rVert$. La diagonale di $\Sigma(A) - \Sigma(B)$ ha gli elementi $\sigma_i(A) - \sigma_i(B)$ per $i \le k$ e $\sigma_i(A)$ per $i > k$. Quindi la @prop:eym-gauge-monotone e una permutazione danno $\lVert A - B \rVert \ge \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$. Entrambe le dimostrazioni si basano sulla stessa idea: i valori singolari si spostano di non più della norma della variazione.

## Due corollari

::: corollary cor:eym-ky-fan (Norme di Ky Fan) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no Ky Fan norms and no Eckart-Young theorem"}
Per $1 \le j \le \nu$ e $0 \le k < \nu$,
$$ \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_{(j)} = \sigma_{k+1} + \sigma_{k+2} + \dots + \sigma_{k+j} , $$
dove $\sigma_i = 0$ per $i > \nu$.
:::

::: proof
La $j$-esima norma di Ky Fan è $\Phi(\sigma(A))$ con $\Phi(x)$ la somma dei $j$ valori $\lvert x_i \rvert$ più grandi. Questa $\Phi$ è una funzione di gauge simmetrica, e il @thm:eym-mirsky-approximation si applica. I $j$ elementi più grandi di $(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$ sono $\sigma_{k+1}, \dots, \sigma_{k+j}$.
:::

::: corollary cor:eym-nuclear (Norme nucleare e di Schatten) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear or Schatten norms"}
Per $0 \le k < \nu$ e $1 \le p < \infty$,
$$ \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_* = \sum_{j > k} \sigma_j , \qquad \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_{S_p} = \Bigl( \sum_{j > k} \sigma_j^p \Bigr)^{1/p} . $$ {#eq:eym-nuclear}
:::

::: proof
La norma di Schatten di indice $p$ è la norma $p$ di $\sigma(A)$, una funzione di gauge simmetrica, e la norma nucleare $\lVert A \rVert_*$ è il caso $p = 1$. Applica il @thm:eym-mirsky-approximation.
:::

## Unicità nella norma di Frobenius

La matrice migliore può non essere unica. Per $A = \operatorname{diag}(2, 1)$ e $k = 1$, ogni $B = \operatorname{diag}(b, 0)$ con $1 \le b \le 3$ ha $\lVert A - B \rVert_2 = 1$, il valore minimo (@exr:eym-two-norm-unique). Se $\sigma_k = \sigma_{k+1}$, la SVD troncata stessa non è unica. Nella norma di Frobenius questa è l'unica eccezione.

::: theorem thm:eym-frobenius-unique (Unicità nella norma di Frobenius) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no truncation A_k and no Eckart-Young theorem"}
Sia $1 \le k < \nu$ e $\sigma_k > \sigma_{k+1}$. Se $\operatorname{rank} B \le k$ e $\lVert A - B \rVert_F = \lVert A - A_k \rVert_F$, allora $B = A_k$.
:::

::: proof
Lo spazio delle colonne di $B$ ha dimensione al massimo $k \le m$. Sia $P$ il proiettore ortogonale di rango $k$ su un sottospazio di $\mathbb{R}^m$ di dimensione $k$ che lo contiene, quindi $PB = B$. Scrivi $A - B = (I - P) A + (PA - B)$. Poiché $(I - P)(PA - B) = 0$, i due termini sono ortogonali per il prodotto scalare della traccia, e
$$ \lVert A - B \rVert_F^2 = \lVert (I - P) A \rVert_F^2 + \lVert PA - B \rVert_F^2 \ge \lVert A \rVert_F^2 - \lVert PA \rVert_F^2 . $$ {#eq:eym-pythagoras}
Siano $u_1, \dots, u_m$ i vettori singolari sinistri di una SVD completa, con $\sigma_j = 0$ per $j > \nu$. Allora $\lVert PA \rVert_F^2 = \operatorname{tr}(P A A^{\mathsf T}) = \sum_j \sigma_j^2 w_j$ con $w_j = \lVert P u_j \rVert^2 \in [0, 1]$ e $\sum_j w_j = \operatorname{tr} P = k$. Quindi $\sum_{j \le k} (w_j - 1) = - \sum_{j > k} w_j$, e
$$ \sum_j \sigma_j^2 w_j - \sum_{j \le k} \sigma_j^2 \le \sigma_k^2 \sum_{j \le k} (w_j - 1) + \sigma_{k+1}^2 \sum_{j > k} w_j = (\sigma_{k+1}^2 - \sigma_k^2) \sum_{j > k} w_j \le 0 . $$
Con l'@eq:eym-pythagoras questo dà $\lVert A - B \rVert_F^2 \ge \sum_{j > k} \sigma_j^2 = \lVert A - A_k \rVert_F^2$. L'uguaglianza vale per ipotesi, quindi vale in ogni passaggio. Poiché $\sigma_{k+1}^2 < \sigma_k^2$, ciò impone $w_j = 0$ per $j > k$, e quindi $w_j = 1$ per $j \le k$. Quindi $P u_j = u_j$ per $j \le k$, e $P = U_k U_k^{\mathsf T}$. L'uguaglianza nell'@eq:eym-pythagoras dà anche $B = PA = U_k U_k^{\mathsf T} A = A_k$.
:::

La dimostrazione fornisce il caso di Frobenius del @thm:eym-mirsky-approximation ancora una volta, per una via che non usa la disuguaglianza di Weyl. Per le componenti principali, afferma questo: se $\lambda_k > \lambda_{k+1}$, la ricostruzione dalle prime $k$ componenti è l'unica migliore ricostruzione da $k$ dimensioni.

## Un controllo sui numeri

La @fig:eym-tail verifica il @thm:eym-mirsky-approximation sulle cifre centrate $A = X_c$, una matrice $1797 \times 64$ con $\lVert A \rVert_F = 1469.37$ e $\sigma_1 = 567.01$. Per ogni $k$ il programma forma $A - A_k$, calcola le sue norme dalla matrice, e le confronta con le code dei valori singolari. Coincidono entro $10^{-9}$ rispetto a $\lVert A \rVert_F$.

::: figure fig:eym-tail {fig=c5-eym-tail width=0.9}
Gli errori della SVD troncata $A_k$ delle cifre centrate $A = X_c$ per $k = 0, \dots, 40$. I punti sono $\lVert A - A_k \rVert_F$ (in alto) e $\lVert A - A_k \rVert_2$ (in basso), calcolati dalla matrice $A - A_k$. Le curve sono le code $(\sum_{j > k} \sigma_j^2)^{1/2}$ e $\sigma_{k+1}$. L'errore di Frobenius è 1355.57, 991.19, 751.79 e 477.71 per $k = 1, 5, 10$ e 20, e l'errore in norma 2 è 542.25, 325.82, 226.32 e 138.58.
:::

Per $k = 13$, la soglia della @sec:eym-choose per l'80 per cento, i tre errori sono
$$ \lVert A - A_{13} \rVert_2 = \sigma_{14} = 195.70 , \qquad \lVert A - A_{13} \rVert_F = 652.35 , \qquad \lVert A - A_{13} \rVert_* = 3696.86 . $$
L'errore relativo di Frobenius è $652.35 / 1469.37 = 0.4440$, e $1 - 0.4440^2 = 0.8029$ è l'80.29 per cento della @sec:eym-choose. Il test `TestEckartYoungTails` confronta le tre norme con le code per $k = 1, 2, 5, 10, 13, 20$ e 29, con precisione $10^{-10}$ rispetto alla norma della coda. L'errore in norma 2 diminuisce più lentamente di quello in norma di Frobenius. Un rango di 13 elimina le direzioni principali, ma ogni direzione rimanente porta ancora fino a $\sigma_{14}$.

::: check chk:eym-milestone
1. Sia $A = \operatorname{diag}(4, 2, 1)$. Trova l'errore minimo di un'approssimazione di rango 1 nella norma 2, nella norma di Frobenius e nella norma nucleare.
2. È $\Phi(x) = \max(\lvert x_1 \rvert, \lvert x_2 \rvert) + \lvert x_1 + x_2 \rvert$ una funzione di gauge simmetrica su $\mathbb{R}^2$?
3. Perché il @thm:eym-frobenius-unique non vale per $A = I_2$ e $k = 1$?
:::
