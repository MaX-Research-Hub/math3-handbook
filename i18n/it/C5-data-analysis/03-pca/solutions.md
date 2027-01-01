---
title: Soluzioni
source: content/C5-data-analysis/03-pca/solutions.md
source_hash: "6fe2de3a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:eym-opening
1. Le colonne centrate di questi tre pixel sono 0, quindi la colonna $l$ di $S$ è 0 per ciascuno di essi. Allora $S e_l = 0$ e i tre vettori unitari $e_l$ di questi pixel sono autovettori con autovalore 0.
2. I dati centrati vengono moltiplicati per 2, quindi $S$ viene moltiplicato per 4. Gli autovalori vengono moltiplicati per 4 e gli autovettori restano gli stessi. Perciò le direzioni principali e le quote di varianza non cambiano.
3. No. Per il @thm:best-subspace le prime due direzioni principali contengono la massima varianza fra tutti i piani e, nella forma @eq:eym-trace-max, il valore massimo di $\operatorname{tr}(W^{\mathsf T} S W)$ è $\lambda_1 + \lambda_2$.
:::

::: answer chk:eym-svd
1. $\lambda_j = \sigma_j^2 / (n - 1)$ dà $36 / 9 = 4$, $9 / 9 = 1$ e 0. La quota della prima componente è $4 / 5 = 0.8$.
2. La SVD deve restare coerente: $X_c = U \Sigma V^{\mathsf T}$ richiede $u_j = X_c v_j / \sigma_j$. Se $v_j$ cambia segno e $u_j$ no, il termine $\sigma_j u_j v_j^{\mathsf T}$ cambia segno e il prodotto non è più $X_c$.
3. Diagonalizza la matrice di Gram $G = X_c X_c^{\mathsf T}$, di ordine 50, al posto di $S$ di ordine 10000.
:::

::: answer chk:eym-choose
1. La somma degli autovalori è la traccia. Ogni elemento diagonale di una matrice di correlazione è la correlazione di una variabile con sé stessa, che vale 1. Quindi la traccia è $p$.
2. La media degli autovalori è $4.5729 / 4 = 1.1432$. Solo $\lambda_1 = 4.2282$ lo supera, quindi la regola di Kaiser mantiene una componente.
3. Il più grande autovalore di una matrice di covarianza campionaria è la massima varianza campionaria su tutte le direzioni unitarie. Quindi è almeno la varianza campionaria di ciascuna colonna. Ognuna di queste ha come media la varianza vera, quindi la media del più grande autovalore è almeno tanto grande, e in pratica più grande.
:::

::: answer chk:eym-milestone
1. I valori singolari sono 4, 2 e 1, e la matrice migliore è $\operatorname{diag}(4, 0, 0)$. Gli errori sono 2 nella norma 2, $\sqrt{2^2 + 1^2} = \sqrt 5$ nella norma di Frobenius e $2 + 1 = 3$ nella norma nucleare.
2. No. È una norma e uno scambio delle componenti non la cambia, ma un cambio di segno sì: $\Phi(1, -1) = 1$ e $\Phi(1, 1) = 3$.
3. Qui $\sigma_1 = \sigma_2 = 1$, quindi la condizione $\sigma_k > \sigma_{k+1}$ non è soddisfatta. Per ogni vettore unitario $u$ la matrice $u u^{\mathsf T}$ ha rango 1, e $I - u u^{\mathsf T}$ ha norma di Frobenius 1, l'errore minimo. Quindi esistono infinite approssimazioni migliori.
:::

::: answer chk:eym-stability
1. Un carico è determinato solo a meno del segno, quindi $v_j$ e $-v_j$ descrivono la stessa componente. L'angolo tra le rette non dipende da questi segni.
2. Poiché $0.1 \le g / 2$, la seconda forma dà $\sin \theta_{\max} \le 2 \cdot 0.1 / 1 = 0.2$.
3. Lo spazio generato dai primi due autovettori di $S$. È stabile per il @thm:eym-direction-stability con $k = 2$, poiché il divario $\lambda_2(\Sigma) - \lambda_3(\Sigma)$ è positivo. Le singole direzioni $v_1$ e $v_2$ non sono stabili.
:::

::: answer chk:eym-mds
1. Le medie di riga e la media totale sono tutte uguali a $\frac12$, quindi l'@eq:eym-double-centre dà $b_{11} = b_{22} = \frac14$ e $b_{12} = -\frac14$. L'autovalore $\frac12$ ha autovettore $(1, -1) / \sqrt 2$ e la scaling classico fornisce i punti $\frac12$ e $-\frac12$, a distanza 1.
2. Poiché $J \mathbf{1} = 0$, ottieni $B \mathbf{1} = -\frac12 J D J \mathbf{1} = 0$.
3. Dalla dimostrazione del @thm:eym-torgerson, $B = (JY)(JY)^{\mathsf T}$ con $Y$ di dimensione $100 \times 5$. Quindi $\operatorname{rank} B \le 5$.
:::

::: answer chk:eym-beyond
1. Gli elementi di $h_j$ sono le correlazioni della variabile $j$ con i primi due punteggi. Con tutte le $p$ componenti, i punteggi danno esattamente $Z = U \Sigma V^{\mathsf T}$, e le correlazioni al quadrato della variabile $j$ con tutti i punteggi sommano alla sua varianza 1. Quindi le prime due sommano al più 1.
2. $\hat \sigma^2 = (1 + 1 + 1) / 3 = 1$. Per $R = I$ le colonne di $\hat W$ hanno lunghezze al quadrato $6 - 1 = 5$ e $3 - 1 = 2$. Per altri $R$ le colonne cambiano, e la somma delle lunghezze al quadrato resta 7.
3. Le componenti principali minimizzano la somma dei residui al quadrato. Un residuo di ampiezza 10 aggiunge 100 alla somma, e un residuo di ampiezza 1 ne aggiunge 1. Quindi un punto lontano pesa quanto molti punti vicini, e il piano migliore ruota verso di lui.
:::

## Esercizi

::: solution exr:eym-iris-share
La varianza totale è $4.2282 + 0.2427 + 0.0782 + 0.0238 = 4.5729$. Le quote sono 92.46, 5.31, 1.71 e 0.52 per cento. Una componente vale il 92.46 per cento e due valgono il 97.77 per cento, quindi due componenti raggiungono il 95 per cento.
:::

::: solution exr:eym-rank-one
La matrice è simmetrica con autovalori 4 e 2 e autovettori $(1, 1) / \sqrt 2$ e $(1, -1) / \sqrt 2$. Entrambi gli autovalori sono positivi, quindi $A = U \Sigma U^{\mathsf T}$ è una SVD con $\Sigma = \operatorname{diag}(4, 2)$ e $U = V$ la matrice di questi autovettori. Allora
$$ A_1 = 4 \cdot \frac12 \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 2 & 2 \\ 2 & 2 \end{pmatrix} , \qquad A - A_1 = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix} . $$
La matrice $A - A_1$ ha l'unico valore singolare non nullo $\sigma_2 = 2$. Quindi entrambi gli errori valgono 2.
:::

::: solution exr:eym-double-centre
Le distanze al quadrato danno
$$ D = \begin{pmatrix} 0 & 1 & 9 \\ 1 & 0 & 4 \\ 9 & 4 & 0 \end{pmatrix} , \qquad r = \bigl( \tfrac{10}{3}, \tfrac53, \tfrac{13}{3} \bigr) , \qquad m = \tfrac{28}{9} . $$
Allora l'@eq:eym-double-centre dà
$$ B = \frac19 \begin{pmatrix} 16 & 4 & -20 \\ 4 & 1 & -5 \\ -20 & -5 & 25 \end{pmatrix} = y y^{\mathsf T} , \qquad y = \bigl( -\tfrac43, -\tfrac13, \tfrac53 \bigr) . $$
Quindi $B$ ha rango 1. Il suo autovalore è $\lVert y \rVert^2 = \frac{42}{9} = \frac{14}{3}$ con autovettore $y / \lVert y \rVert$. Lo scaling classico dà $Y_1 = y$ a meno del segno: i punti $-\frac43$, $-\frac13$ e $\frac53$. Questi sono i punti dati traslati della loro media $\frac43$.
:::

::: solution exr:eym-ky-fan-small
Con $n - 1 = 149$, i valori singolari sono $\sqrt{149 \cdot 4.2282} = 25.10$, $6.01$, $3.41$ e $1.88$. Per il @thm:eym-mirsky-approximation e i suoi corollari, gli errori minimi sono $\sigma_2 = 6.01$ nella norma 2 e $(\sigma_2^2 + \sigma_3^2 + \sigma_4^2)^{1/2} = 7.17$ nella norma di Frobenius. Sono $\sigma_2 + \sigma_3 + \sigma_4 = 11.31$ nella norma nucleare e $\sigma_2 + \sigma_3 = 9.43$ nella Ky Fan norma 2. La matrice $A_1 = \sigma_1 u_1 v_1^{\mathsf T} = X_c v_1 v_1^{\mathsf T}$, la ricostruzione dei fiori centrati a partire dalla prima componente, realizza tutti e quattro questi valori. Il test `TestIrisEigenvalues` verifica questi valori.
:::

::: solution exr:eym-gauge-monotone
Dimostriamo per induzione su $\nu$ che $x$ è una combinazione convessa dei vettori $D y$. Per $\nu = 1$, sia $t = x_1 / y_1$ se $y_1 > 0$ e $t = 1$ se $y_1 = 0$. Allora $x_1 = \frac{1 + t}{2} y_1 + \frac{1 - t}{2} (-y_1)$.

Per il passo, scrivi $x = (x', x_\nu)$ e $y = (y', y_\nu)$ con $x', y' \in \mathbb{R}^{\nu - 1}$. Per induzione $x' = \sum_{D'} c_{D'} D' y'$ con $c_{D'} \ge 0$ e $\sum c_{D'} = 1$. Per il caso $\nu = 1$, $x_\nu = a y_\nu + (1 - a)(-y_\nu)$ con $0 \le a \le 1$. Allora
$$ x = \sum_{D'} c_{D'} \Bigl( a \begin{pmatrix} D' y' \\ y_\nu \end{pmatrix} + (1 - a) \begin{pmatrix} D' y' \\ -y_\nu \end{pmatrix} \Bigr) , $$
una combinazione convessa dei vettori $D y$ con pesi $c_{D'} a$ e $c_{D'} (1 - a)$.

Una norma è convessa, e $\Phi(D y) = \Phi(y)$ per ogni $D$. Quindi $\Phi(x) \le \sum_D c_D \Phi(D y) = \Phi(y)$.
:::

::: solution exr:eym-ui-gauge
1. Qui $\nu = 2$ e $\operatorname{diag}(x)$ è la matrice $2 \times 3$ con righe $(x_1, 0, 0)$ e $(0, x_2, 0)$. Considera
$$ \tilde P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} , \qquad \tilde P' = \begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix} . $$
Il fattore $\tilde P$ scambia le righe e $\tilde P'^{\mathsf T}$ scambia le prime due colonne. Quindi $\tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$ ha righe $(x_2, 0, 0)$ e $(0, x_1, 0)$, che è $\operatorname{diag}(Px)$.
2. I valori singolari di $\operatorname{diag}(1, 0)$ e di $\operatorname{diag}(0, 1)$ sono $(1, 0)$, quindi $N$ è $\Phi(1, 0) = 1$ in entrambi i casi. I valori singolari della loro somma $I$ sono $(1, 1)$ e $N(I) = 3$. Poiché $3 > 1 + 1$, la disuguaglianza triangolare non vale.
:::

::: solution exr:eym-gram-trick
Dalla SVD ridotta, $G = U \Sigma V^{\mathsf T} V \Sigma U^{\mathsf T} = U \Sigma^2 U^{\mathsf T}$, poiché $V^{\mathsf T} V = I_r$. Quindi $G u_j = \sigma_j^2 u_j$ per $j \le r$, e $G$ è nullo sul complementare ortogonale delle colonne di $U$. Inoltre, $X_c^{\mathsf T} u_j = V \Sigma U^{\mathsf T} u_j = \sigma_j v_j$, da cui la prima formula dell'@eq:eym-gram-trick. Infine, $X_c v_j = U \Sigma V^{\mathsf T} v_j = \sigma_j u_j$.

Costruire $G$ costa circa $n^2 p = 2 \cdot 10^8$ operazioni, e il calcolo dei suoi autovalori costa dell'ordine di $n^3 = 10^6$. Costruire $S$ costa circa $n p^2 = 4 \cdot 10^{10}$, e il calcolo dei suoi autovalori costa dell'ordine di $p^3 = 8 \cdot 10^{12}$. Quindi la strada attraverso $G$ è più veloce di un fattore circa $4 \cdot 10^4$.
:::

::: solution exr:eym-two-norm-unique
$A - B = \operatorname{diag}(2 - b, 1)$ ha norma 2 $\max(\lvert 2 - b \rvert, 1)$. Questa è uguale a $\sigma_2 = 1$, l'errore minimo per il @thm:eym-mirsky-approximation, esattamente quando $1 \le b \le 3$. L'errore di Frobenius $\sqrt{(2 - b)^2 + 1}$ è minimo solo per $b = 2$, cioè per $B = A_1$. Il @thm:eym-frobenius-unique afferma l'unicità nella norma di Frobenius soltanto, e lì $\sigma_1 = 2 > \sigma_2 = 1$ dà l'unico $B = A_1$ migliore. Nella norma 2 l'approssimazione migliore non deve essere unica.
:::

::: solution exr:eym-standardize
Ogni colonna di $Z$ ha varianza 1, quindi ogni elemento diagonale di $R$ vale 1 e gli autovalori di $R$ sommano a $\operatorname{tr} R = p$. La loro media è 1 e la regola di Kaiser conserva le componenti superiori alla media. Per i pinguini, $2.754 + 0.773 + 0.365 + 0.108 = 4.000 = p$.

Sulla matrice di covarianza la soglia è la media $\operatorname{tr}(S) / p$. Con la massa in g gli autovalori sono circa $6.43 \cdot 10^5$, 51.54, 16.04 e 2.34, con media 160840.63. La regola di Kaiser tiene una sola componente. Rappresenta il 99.99 per cento della varianza e il suo carico è quasi l'asse della massa. Con la massa in kg gli autovalori sono 213.44, 16.12, 2.37 e 0.15, con media 58.02. Anche qui la regola di Kaiser tiene una sola componente, con il 91.97 per cento della varianza, ma ora è la lunghezza del flipper ad avere il carico maggiore.

Quindi il conteggio è lo stesso, ma la componente misura una variabile diversa. Un cambio di unità moltiplica una varianza per una costante e può decidere quale variabile domina. Ecco perché le variabili espresse in unità diverse vengono prima standardizzate. Il test `TestPenguinUnits` verifica questi conteggi, quote e carichi.
:::

::: solution exr:eym-schatten-direct
Per l'@eq:eym-weyl-shift, $\sigma_i(A - B) \ge \sigma_{i+k}(A) \ge 0$, con $\sigma_{i+k}(A) = 0$ per $i + k > \nu$. Poiché $t \mapsto t^p$ cresce su $[0, \infty)$,
$$ \lVert A - B \rVert_{S_p}^p = \sum_{i=1}^{\nu} \sigma_i(A - B)^p \ge \sum_{i=1}^{\nu - k} \sigma_{i+k}(A)^p = \sum_{j > k} \sigma_j^p . $$
Per la norma 2, $\lVert A - B \rVert_2 = \sigma_1(A - B) \ge \sigma_{k+1}(A)$, il caso $i = 1$. In entrambi i casi $A_k$ raggiunge la minorazione. Questi argomenti sostituiscono la @prop:eym-gauge-monotone, poiché il passo monotono viene fatto termine per termine. Sostituiscono anche la @prop:eym-ui-gauge, poiché C3 scrive già queste norme come funzioni dei valori singolari.
:::

::: solution exr:eym-frobenius-unique
1. Qui $\sigma_1 = \sigma_2 = 1$ e $\sigma_3 = 0$, quindi l'errore minimo di rango 1 è 1. Per un vettore unitario $w$ nello spazio generato da $e_1$ e $e_2$ si ha $A w = w$, quindi $B = w w^{\mathsf T}$ ha rango 1. Allora $A - B$ è il proiettore ortogonale sulla retta di questo piano perpendicolare a $w$, con norma di Frobenius 1. Quindi ogni $B$ di questo tipo è una migliore approssimazione, e sono tutte diverse tra loro.
2. Sia $P$ il proiettore ortogonale sullo spazio delle colonne di $B$, quindi $PB = B$. Come nell'@eq:eym-pythagoras, $\lVert A - B \rVert_F^2 = \lVert (I - P) A \rVert_F^2 + \lVert PA - B \rVert_F^2$. La matrice $PA$ ha le colonne nello spazio delle colonne di $B$, quindi il suo rango è al più $k$, e $\lVert A - PA \rVert_F \le \lVert A - B \rVert_F$. Se $B$ è una migliore approssimazione, vale l'uguaglianza, quindi $\lVert PA - B \rVert_F = 0$ e $B = PA$.
:::

::: solution exr:eym-torgerson
1. Abbiamo $B \mathbf{1} = 0$. Gli autovettori $q_1, \dots, q_r$ corrispondono a autovalori non nulli, quindi sono ortogonali a $\mathbf{1}$, che è un autovettore relativo all'autovalore 0. Quindi $\mathbf{1}^{\mathsf T} Q_r = 0$ e $\mathbf{1}^{\mathsf T} Y = \mathbf{1}^{\mathsf T} Q_r \Lambda_r^{1/2} = 0$.
2. Le distanze tra punti distinti sono positive. Tre qualsiasi dei quattro punti formano due coppie di vicini e una coppia di opposti, con lati 1, 1 e 2. Poiché $2 \le 1 + 1$, la disuguaglianza triangolare è soddisfatta, quindi questa è una metrica. Con i punti nell'ordine del ciclo,
$$ D = \begin{pmatrix} 0 & 1 & 4 & 1 \\ 1 & 0 & 1 & 4 \\ 4 & 1 & 0 & 1 \\ 1 & 4 & 1 & 0 \end{pmatrix} . $$
Tutte le medie di riga e la media totale sono $\frac32$, quindi $b_{ij} = -\frac12 (d_{ij} - \frac32)$. Quindi $B$ è la matrice circolante con prima riga $(\frac34, \frac14, -\frac54, \frac14)$. I suoi autovettori sono $(1, \omega, \omega^2, \omega^3)$ con $\omega = 1, \mathrm{i}, -1, -\mathrm{i}$. Gli autovalori sono $\frac34 + \frac14 \omega - \frac54 \omega^2 + \frac14 \omega^3$, cioè 0, 2, $-1$ e 2. L'autovalore $-1$ è negativo, quindi per il @thm:eym-torgerson nessun insieme di punti in $\mathbb{R}^k$ ha queste distanze.
:::

::: solution exr:eym-direction-stability
Sia $\varepsilon = \lVert S - \Sigma \rVert_2$. Per il @cor:man-weyl, $\lvert \lambda_k(S) - \lambda_k(\Sigma) \rvert \le \varepsilon$, quindi $\lambda_k(S) \ge \lambda_k(\Sigma) - \varepsilon$. Allora $\delta = \lambda_k(S) - \lambda_{k+1}(\Sigma) \ge g - \varepsilon \ge g / 2$ quando $\varepsilon \le g / 2$. La prima affermazione dà $\lVert \sin \Theta(\Gamma_k, V_k) \rVert_2 \le \varepsilon / \delta \le 2 \varepsilon / g$.

Per $\Sigma = \operatorname{diag}(1, 0)$ il divario è $g = 1$ e la prima direzione è $e_1$. Sia $S = \operatorname{diag}(\frac12, \frac12 + \varepsilon)$. Allora $S - \Sigma = \operatorname{diag}(-\frac12, \frac12 + \varepsilon)$ ha norma 2 pari a $\frac12 + \varepsilon$. Il più grande autovalore di $S$ è $\frac12 + \varepsilon$ con autovettore $e_2$, quindi $\sin \theta = 1$. Perciò per ogni $\varepsilon > 0$ la prima direzione ruota di un angolo retto e nessuna minorazione a 1 vale quando $\lVert S - \Sigma \rVert_2 > g / 2$.
:::

::: solution exr:eym-mirsky-gauge
La funzione $\Phi^D$ è la norma duale di $\Phi$ (@def:cond-dual-norm), quindi è una norma. Sia $Q$ una matrice di permutazione oppure una matrice diagonale con elementi $\pm 1$. Allora $Q$ è ortogonale e $\Phi(Q^{\mathsf T} x) = \Phi(x)$, quindi
$$ \Phi^D(Q y) = \max_{\Phi(x) \le 1} (Q^{\mathsf T} x)^{\mathsf T} y = \max_{\Phi(x') \le 1} x'^{\mathsf T} y = \Phi^D(y) . $$
Quindi $\Phi^D$ è una funzione di gauge simmetrica. La formula $\Phi(x) = \max \{ x^{\mathsf T} y : \Phi^D(y) \le 1 \}$ dice che la duale di $\Phi^D$ è $\Phi$, il che è la @prop:cond-dual-dual. Per la definizione di $\Phi^D$, si ha $x^{\mathsf T} y \le \Phi(x) \Phi^D(y)$ per ogni $x$ e $y$.

Sia $\Phi^D(\sigma(B)) \le 1$. Per l'@eq:cond-trace-inequality,
$$ \operatorname{tr}(B^{\mathsf T} A) \le \sum_i \sigma_i(A) \sigma_i(B) \le \Phi(\sigma(A)) \, \Phi^D(\sigma(B)) \le \Phi(\sigma(A)) . $$
Per l'uguaglianza, scegli $y$ con $\Phi^D(y) \le 1$ e $\sigma(A)^{\mathsf T} y = \Phi(\sigma(A))$, che esiste per la @prop:cond-dual-dual. Sia $A = U \operatorname{diag}(\sigma(A)) V^{\mathsf T}$ una SVD completa, e sia $B = U \operatorname{diag}(y) V^{\mathsf T}$. I valori singolari di $B$ sono i $\lvert y_i \rvert$ in ordine decrescente, quindi $\Phi^D(\sigma(B)) = \Phi^D(y) \le 1$ per la simmetria di $\Phi^D$. Inoltre $\operatorname{tr}(B^{\mathsf T} A) = \sum_i y_i \sigma_i(A) = \Phi(\sigma(A))$. Questo dimostra la formula.

Ora $\operatorname{tr}(B^{\mathsf T} (A + A')) = \operatorname{tr}(B^{\mathsf T} A) + \operatorname{tr}(B^{\mathsf T} A')$. Prendi il massimo rispetto a $B$ a sinistra e maggiora ciascun termine a destra con il proprio massimo. Questo dà $\Phi(\sigma(A + A')) \le \Phi(\sigma(A)) + \Phi(\sigma(A'))$.
:::

::: solution exr:eym-ppca
Sia $C = W W^{\mathsf T} + \sigma^2 I$. La derivata di $\log \det C$ è $\operatorname{tr}(C^{-1} \, dC)$ e quella di $\operatorname{tr}(C^{-1} S_n)$ è $-\operatorname{tr}(C^{-1} \, dC \, C^{-1} S_n)$. Con $dC = dW \, W^{\mathsf T} + W \, dW^{\mathsf T}$ si ottiene
$$ d \ell = -n \operatorname{tr} \bigl( W^{\mathsf T} (C^{-1} - C^{-1} S_n C^{-1}) \, dW \bigr) . $$
In un punto stazionario vale $C^{-1} W = C^{-1} S_n C^{-1} W$. Moltiplicando per $C$ si ha $W = S_n C^{-1} W$.

Sia $W = U L R^{\mathsf T}$ con $U$ di dimensione $p \times q$ a colonne ortonormali, $L = \operatorname{diag}(l_1, \dots, l_q)$ e $R$ ortogonale. Allora $C U = U (L^2 + \sigma^2 I)$, quindi $C^{-1} U = U (L^2 + \sigma^2 I)^{-1}$. L'equazione diventa $S_n U (L^2 + \sigma^2 I)^{-1} L R^{\mathsf T} = U L R^{\mathsf T}$. Moltiplica per $R$ e confronta la colonna $j$. Per $l_j > 0$ questo dà $S_n u_j = (l_j^2 + \sigma^2) u_j$. Quindi $u_j$ è un autovettore di $S_n$ con un autovalore $\lambda$ e $l_j^2 = \lambda - \sigma^2$.

Per trovare il massimo, siano $c_1 \ge \dots \ge c_p$ gli autovalori di $C$. Sono $\sigma^2 + l_i^2$ per $i \le q$, in un certo ordine, e $\sigma^2$ per $i > q$. Applica l'@eq:cond-trace-inequality a $S_n$ e alla matrice semidefinita positiva $c_p^{-1} I - C^{-1}$, con gli autovalori $c_p^{-1} - c_i^{-1}$ in ordine decrescente. Questo dà $\operatorname{tr}(C^{-1} S_n) \ge \sum_i \lambda_i / c_i$, con uguaglianza quando $C$ ha gli autovettori $v_i$ nello stesso ordine. Quindi
$$ -\frac{2 \ell}{n} - p \log 2 \pi \ge \sum_{i \le q} \Bigl( \log c_i + \frac{\lambda_i}{c_i} \Bigr) + \sum_{i > q} \Bigl( \log \sigma^2 + \frac{\lambda_i}{\sigma^2} \Bigr) . $$
La funzione $c \mapsto \log c + \lambda / c$ raggiunge il suo valore minimo in $c = \lambda$. Con $c_i \ge \sigma^2$, la scelta migliore è $c_i = \max(\lambda_i, \sigma^2)$ per $i \le q$.

Chiama il secondo membro con questa scelta $h(\sigma^2)$. Per $s = \sigma^2 \le \lambda_q$, $h(s) = \sum_{i \le q} (\log \lambda_i + 1) + (p - q) \log s + \sum_{i > q} \lambda_i / s$. La sua derivata è nulla solo in $s = \hat \sigma^2 = \frac{1}{p - q} \sum_{i > q} \lambda_i$, e $\hat \sigma^2 \le \lambda_{q+1} < \lambda_q$. Per $s > \lambda_q$, ogni termine di $h$ che dipende da $s$ è $\log s + \lambda_i / s$ con $\lambda_i < s$, e la sua derivata $(s - \lambda_i) / s^2$ è positiva. Quindi $h$ è minima in $\hat \sigma^2$, con $c_i = \lambda_i$ per $i \le q$.

Quindi il massimo si ottiene con i $q$ autovalori più grandi, con $l_i^2 = \lambda_i - \hat \sigma^2$, e le colonne di $U$ generano lo stesso spazio di $v_1, \dots, v_q$. Questo dà $\hat W = V_q (\Lambda_q - \hat \sigma^2 I)^{1/2} R$ per una matrice ortogonale $R$. La condizione $\lambda_q > \lambda_{q+1}$ rende questo sottospazio unico.
:::

::: solution exr:eym-digits-tails
1. I conteggi danno 13, 21 e 29 componenti, con 80.29 per cento della varianza per $k = 13$.
2. Per ogni $k$ le tre norme di $X_c - A_k$ coincidono con $\sigma_{k+1}$, $(\sum_{j > k} \sigma_j^2)^{1/2}$ e $\sum_{j > k} \sigma_j$ entro $10^{-9}$ rispetto a $\lVert X_c \rVert_F$. Il test `TestEckartYoungTails` lo verifica per sette valori di $k$.
3. Con $\sigma_1 = 567.01$, $\lVert X_c \rVert_F = 1469.37$ e $\lVert X_c \rVert_* = 8175.50$, gli errori relativi a $k = 13$ sono $195.70 / 567.01 = 0.3451$ nella norma 2, $652.35 / 1469.37 = 0.4440$ nella norma di Frobenius e $3696.86 / 8175.50 = 0.4522$ nella norma nucleare. L'errore nella norma 2 di Ky Fan è $\sigma_{14} + \sigma_{15} = 373.68$, per il @cor:eym-ky-fan.
:::

::: solution exr:eym-cities-chord
1. $B$ ha 10 autovalori positivi, 9 negativi e l'autovalore 0 per $\mathbf{1}$. Quindi le distanze ortodromiche non sono le distanze di punti di nessun $\mathbb{R}^k$.
2. La distanza per corda è la lunghezza del segmento rettilineo tra due punti della sfera in $\mathbb{R}^3$. Quindi per il @thm:eym-torgerson $B$ è semidefinita positiva di rango al più 3, e il calcolo trova tre autovalori positivi e 17 pari a 0 a meno dell'arrotondamento. I punti $Y_3$ restituiscono le distanze per corda con un errore di $10^{-9}$ km.
3. I due autovalori più grandi contengono il 75.07 per cento della somma di quelli positivi, e i tre più grandi il 95.42 per cento.
:::

::: solution exr:eym-lean-trace
```lean
import Mathlib.Analysis.Matrix.Spectrum

theorem eym_trace_eq_sum_eigenvalues {n : Type*} [Fintype n] [DecidableEq n]
    (S : Matrix n n ℝ) (hS : S.IsHermitian) :
    S.trace = ∑ i, hS.eigenvalues i := by
  simpa using hS.trace_eq_sum_eigenvalues
```
Il lemma `Matrix.IsHermitian.trace_eq_sum_eigenvalues` afferma che $\operatorname{tr} S = \sum_i \lambda_i$ con ogni reale $\lambda_i$ convertito negli scalari. Su $\mathbb{R}$ la conversione è l'identità e `simpa` la elimina.
:::
