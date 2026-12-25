---
title: Soluzioni
source: content/A1-linear-algebra/07-determinants/solutions.md
source_hash: "792fe4a2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:volume
1. $2 \cdot 3 - 5 \cdot 1 = 1$ per $(2, 5)$, $(1, 3)$, e $1 \cdot 5 - 3 \cdot 2 = -1$ nell'altro ordine.
2. Con $\mathbf{u} = (a, b)$, $D(\mathbf{u}, 3\mathbf{u}) = a \cdot 3b - b \cdot 3a = 0$. Il parallelogramma è piatto: è un segmento sulla retta di $\mathbf{u}$.
3. $(0, 2, 0) \times (1, 1, 3) = (6, 0, -2)$, e il prodotto misto è $(1, 0, 0) \cdot (6, 0, -2) = 6$. Il volume è 6.
:::

::: answer chk:three-rules
1. Le righe sono $3\mathbf{e}_2$ e $2\mathbf{e}_1$. Per la regola 1, il determinante è $6\, D(\mathbf{e}_2, \mathbf{e}_1)$, e $D(\mathbf{e}_2, \mathbf{e}_1) = -D(\mathbf{e}_1, \mathbf{e}_2) = -1$. Quindi è $-6$, in accordo con $ad - bc = 0 - 6$.
2. $\det(2A) = 2^3 \cdot 5 = 40$, $\det(-A) = (-1)^3 \cdot 5 = -5$, e lo scambio dà $-5$.
3. Sottrai la riga 1 e la riga 2 dalla riga 3. Questo non cambia il determinante, e rende nulla la riga 3. Quindi $\det A = 0$.
:::

::: answer chk:det-elimination
1. $R_2 \to R_2 - 2R_1$ e $R_3 \to R_3 - R_1$ danno $(0, 1, 1)$ e $(0, 2, 6)$, e $R_3 \to R_3 - 2R_2$ dà $(0, 0, 4)$. Il determinante è $1 \cdot 1 \cdot 4 = 4$.
2. $(-1)^2 \cdot 3 \cdot (-1) \cdot 2 = -6$.
3. Per la @prop:triangular-det il determinante è il prodotto degli elementi diagonali, e un fattore è 0. In termini di disegni, il parallelepipedo costruito sulle righe è piatto.
:::

::: answer chk:permutations
1. Le inversioni sono $2 > 1$, $4 > 1$ e $4 > 3$. Sono tre, quindi il segno è $-1$.
2. La permutazione $3, 1, 2$, con le due inversioni $3 > 1$ e $3 > 2$. Il termine è $+a_{13}a_{21}a_{32}$.
3. $1 \cdot 1 \cdot 1 + 0 \cdot 0 \cdot 0 + 2 \cdot 3 \cdot 2 - 1 \cdot 0 \cdot 2 - 0 \cdot 3 \cdot 1 - 2 \cdot 1 \cdot 0 = 13$.
:::

::: answer chk:cofactors
1. $M_{23} = \begin{vmatrix} 1 & 2 \\ 7 & 8 \end{vmatrix} = -6$, e $C_{23} = (-1)^5 (-6) = 6$.
2. Lungo la riga 1: $5 \cdot \begin{vmatrix} 2 & 3 \\ 0 & 1 \end{vmatrix} = 10$.
3. $C_{11} = d$ e $C_{12} = -c$, quindi $aC_{11} + bC_{12} = ad - bc$.
:::

::: answer chk:product-rule
1. $\det(AB) = -6$, $\det(A^{-1}B) = -\tfrac23$, $\det(A^{\mathsf T}B^2) = 3 \cdot 4 = 12$, e $\det(2A) = 2^4 \cdot 3 = 48$.
2. $\det(A^{\mathsf T}A) = \det A^{\mathsf T} \det A = (\det A)^2 \ge 0$.
3. No. Darebbe $(\det A)^2 = \det(-I) = (-1)^3 = -1$, cosa che nessun numero reale soddisfa.
:::

::: answer chk:cramer
1. $\det A = 1$, $\operatorname{adj} A = \begin{bmatrix} 1 & -3 \\ -1 & 4 \end{bmatrix}$, e $A^{-1} = \operatorname{adj} A$.
2. $\det A = -1 - 6 = -7$, $x = \begin{vmatrix} 4 & 2 \\ 5 & -1 \end{vmatrix} / (-7) = 2$ e $y = \begin{vmatrix} 1 & 4 \\ 3 & 5 \end{vmatrix} / (-7) = 1$.
3. $\det A \det(\operatorname{adj} A) = \det(2I) = 2^3$, quindi $\det(\operatorname{adj} A) = 4$.
:::

::: answer chk:volume-scaling
1. L'area è $|-3| \cdot 2 = 6$. Il segno è negativo, quindi $A$ inverte l'orientamento.
2. L'ellisse è l'immagine del disco unitario tramite $\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$, quindi la sua area è $6\pi$.
3. La matrice con queste righe è $P_{23}$, con determinante $-1$. L'elenco non è destrorso.
:::

## Esercizi

::: solution exr:det-two-by-two
1. $6 - 5 = 1$.
2. $36 - 36 = 0$.
3. $\cos^2 t + \sin^2 t = 1$.
4. $akb - bka = 0$.

La prima e la terza sono invertibili. La terza matrice ruota il piano dell'angolo $t$. Una rotazione conserva le aree e l'ordine dei lati, quindi il determinante è $+1$.
:::

::: solution exr:det-three-by-three
Per l'@eq:det-three, $\det A = 1 + 0 + 0 - 8 - 6 - 0 = -13$. Per eliminazione, $R_2 \to R_2 - 3R_1$ dà $(0, -5, 4)$, e $R_3 \to R_3 + \tfrac25 R_2$ dà $(0, 0, \tfrac{13}{5})$. Il prodotto dei pivot è $1 \cdot (-5) \cdot \tfrac{13}{5} = -13$.

Per l'@eq:det-three, $\det B = 6 + 0 + 1 - 4 - 0 - 3 = 0$. Per eliminazione, $R_2 \to R_2 - \tfrac12 R_1$ e $R_3 \to R_3 - \tfrac12 R_1$ danno $(0, 3, \tfrac32)$ e $(0, 1, \tfrac12)$, e $R_3 \to R_3 - \tfrac13 R_2$ dà una riga nulla. Ripercorrendo i passi, $\mathbf{r}_3 - \tfrac12\mathbf{r}_1 - \tfrac13(\mathbf{r}_2 - \tfrac12\mathbf{r}_1) = \mathbf{0}$, cioè $\mathbf{r}_1 + \mathbf{r}_2 - 3\mathbf{r}_3 = \mathbf{0}$. Verifica: $(2 + 1 - 3, 0 + 3 - 3, 1 + 2 - 3) = (0, 0, 0)$.
:::

::: solution exr:triangle-area
1. $\tfrac12 |4 \cdot 3 - 1 \cdot 1| = \tfrac{11}{2}$.
2. I lati da $(1, 2)$ sono $(2, 3)$ e $(4, 6)$, e $2 \cdot 6 - 3 \cdot 4 = 0$. L'area è 0: i tre punti sono allineati.
3. Il parallelepipedo su $(1, 0, 0)$, $(0, 2, 0)$, $(1, 1, 3)$ ha volume 6 (@chk:volume), e il tetraedro ne è un sesto: volume 1.
:::

::: solution exr:row-operations-effect
1. Uno scambio: $-4$.
2. Regola 1: $3 \cdot 4 = 12$.
3. L'aggiunta di un multiplo di una riga: $4$.
4. Il fattore 2 dà $2\det(\mathbf{r}_3, \mathbf{r}_1, \mathbf{r}_2)$. Due scambi trasformano $\mathbf{r}_3, \mathbf{r}_1, \mathbf{r}_2$ in $\mathbf{r}_1, \mathbf{r}_2, \mathbf{r}_3$, quindi il segno non cambia, e la risposta è $8$.
:::

::: solution exr:det-from-pivots
1. Sottrai la riga 1 dalle righe 2, 3 e 4, poi la riga 2 dalle righe 3 e 4, poi la riga 3 dalla riga 4. Il risultato è triangolare superiore con i pivot $1, 1, 1, 1$, e non c'è stato alcuno scambio. Il determinante è 1.
2. Scambia le righe 1 e 2. Poi $R_3 \to R_3 - 2R_1$ dà $(0, -1, -1)$, e $R_3 \to R_3 + R_2$ dà $(0, 0, 1)$. I pivot sono $3, 1, 1$ con uno scambio, quindi il determinante è $-3$.
:::

::: solution exr:singular-parameter
Lo sviluppo lungo la riga 1 dà $1 \cdot (1 - t^2) - t \cdot (t - 0) = 1 - 2t^2$. La matrice è singolare esattamente quando $t = \tfrac{1}{\sqrt 2}$ oppure $t = -\tfrac{1}{\sqrt 2}$.
:::

::: solution exr:block-triangular
Il prodotto $\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix} \begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$ è $\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$ per la @prop:block-product. Come funzione delle righe di $D$, il determinante di $\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix}$ soddisfa le tre regole per la dimensione $q$. È lineare in ogni riga di $D$, due righe uguali di $D$ danno due righe uguali della matrice grande, e $D = I$ dà $I$. Per il @thm:det-unique è $\det D$. In $\begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$, sottrai multipli delle ultime $q$ righe dalle prime $p$ righe per annullare $B$. Questo non cambia il determinante, e lascia $\begin{bmatrix} A & 0 \\ 0 & I \end{bmatrix}$, il cui determinante è $\det A$ con lo stesso ragionamento sulle righe di $A$. La regola del prodotto dà $\det D \det A$.
:::

::: solution exr:tridiagonal
1. La riga 1 di $K_n$ è $(2, -1, 0, \dots, 0)$, quindi $\det K_n = 2M_{11} + M_{12}$. Qui $M_{11} = \det K_{n-1}$. La matrice di $M_{12}$ ha prima colonna $(-1, 0, \dots, 0)$, e senza la sua prima riga e colonna è $K_{n-2}$. Lo sviluppo lungo quella colonna dà $M_{12} = -\det K_{n-2}$. Quindi $\det K_n = 2\det K_{n-1} - \det K_{n-2}$. Se $\det K_{n-1} = n$ e $\det K_{n-2} = n - 1$, allora $\det K_n = 2n - (n - 1) = n + 1$, e per induzione $\det K_n = n + 1$ per ogni $n$.
2. Allo stesso modo, $\det F_n = 1 \cdot \det F_{n-1} - 1 \cdot M_{12}$, e $M_{12} = -\det F_{n-2}$. Quindi $\det F_n = \det F_{n-1} + \det F_{n-2}$, con $\det F_1 = 1$ e $\det F_2 = 1 + 1 = 2$. I valori sono $1, 2, 3, 5, 8, 13, 21$: i numeri di Fibonacci.
:::

::: solution exr:cramer-two
1. $\det A = 3 + 8 = 11$, $x = \begin{vmatrix} 1 & -2 \\ 6 & 1 \end{vmatrix} / 11 = \tfrac{13}{11}$ e $y = \begin{vmatrix} 3 & 1 \\ 4 & 6 \end{vmatrix} / 11 = \tfrac{14}{11}$. Verifica: $3 \cdot 13 - 2 \cdot 14 = 11$ e $4 \cdot 13 + 14 = 66$.
2. $x = \dfrac{ed - bf}{ad - bc}$ e $y = \dfrac{af - ce}{ad - bc}$.
3. $\det A = 7$, e i tre determinanti $\det B_1, \det B_2, \det B_3$ sono $7$, $14$ e $21$. Quindi $(x, y, z) = (1, 2, 3)$. Verifica: $1 + 2 + 3 = 6$, $1 - 2 + 6 = 5$ e $2 + 2 - 3 = 1$.
:::

::: solution exr:scalar-multiple
La matrice $cA$ ha righe $c\mathbf{r}_1, \dots, c\mathbf{r}_n$. La regola 1 estrae il fattore $c$ da ciascuna delle $n$ righe, quindi $\det(cA) = c^n \det A$. Per $c = -1$ e $n$ dispari, $(-1)^n = -1$. Per $n = 2$, $A = I$ dà $\det(-I) = 1 = \det I$.
:::

::: solution exr:inverse-adjugate
1. $\det A = 2 \cdot 3 - 1 \cdot 2 = 4$ e $\operatorname{adj} A = \begin{bmatrix} 3 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 3 \end{bmatrix}$, quindi $A^{-1} = \tfrac14 \operatorname{adj} A$. La riga 1 di $A$ moltiplicata per le tre colonne dà $\tfrac14(6 - 2) = 1$, $\tfrac14(-4 + 4) = 0$ e $\tfrac14(2 - 2) = 0$, e le altre righe si verificano allo stesso modo.
2. Per la @prop:adjugate e la regola del prodotto, $\det A \det(\operatorname{adj} A) = \det((\det A) I) = (\det A)^n$. Dividi per $\det A \neq 0$.
:::

::: solution exr:sign-of-permutation
1. $3, 1, 4, 2$ ha le inversioni $3 > 1$, $3 > 2$, $4 > 2$, quindi il suo segno è $-1$. $2, 3, 4, 5, 1$ ha le quattro inversioni con l'1 finale, quindi il suo segno è $+1$.
2. Ciascuna delle $\binom n2 = n(n-1)/2$ coppie è un'inversione. Questo numero è pari esattamente quando $n$ dà resto 0 o 1 nella divisione per 4.
3. La dimostrazione del @thm:det-formula ha mostrato che $D(\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}) = \operatorname{sgn} \sigma$. La riga $i$ di $P_\sigma P_\tau$ è $\mathbf{e}_{\sigma(i)}^{\mathsf T} P_\tau$, che è la riga $\sigma(i)$ di $P_\tau$, cioè $\mathbf{e}_{\tau(\sigma(i))}^{\mathsf T}$. Quindi $P_\sigma P_\tau = P_\rho$, e la regola del prodotto dà $\operatorname{sgn} \rho = \operatorname{sgn} \sigma \operatorname{sgn} \tau$.
:::

::: hint exr:vandermonde
Per $k = n - 1, n - 2, \dots, 1$, sottrai $x_1$ volte la colonna $k$ dalla colonna $k + 1$. La riga $i$ diventa $(1, x_i - x_1, x_i(x_i - x_1), \dots, x_i^{n-2}(x_i - x_1))$, e la riga 1 diventa $(1, 0, \dots, 0)$. Sviluppa lungo la riga 1, estrai il fattore $x_i - x_1$ da ogni riga, e usa l'induzione su $n$. Per il polinomio, i coefficienti $c_0, \dots, c_{n-1}$ di $p$ risolvono un sistema la cui matrice è la matrice di Vandermonde.
:::

::: hint exr:skew-symmetric-odd
Usa $\det A = \det A^{\mathsf T} = \det(-A) = (-1)^n \det A$. Per la dimensione 2, prova $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$.
:::

::: hint exr:det-not-linear
1. Sviluppa $(a_{11} + b_{11})(a_{22} + b_{22}) - (a_{12} + b_{12})(a_{21} + b_{21})$.
2. Prova $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ e $\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$.
3. Una regola così darebbe $\det(A + B) = \det A + \det B$ per le tue due matrici nella parte 2.
:::

::: hint exr:integer-inverse
Se $\det A = \pm 1$, usa l'@eq:inverse-adjugate: i cofattori sono determinanti di matrici con elementi interi, quindi per l'@eq:det-formula sono interi. Se $A^{-1}$ ha elementi interi, allora $\det A$ e $\det A^{-1}$ sono interi con prodotto 1.
:::

::: hint exr:dodgson-condensation
1. Il primo passo dà $\begin{bmatrix} -3 & -3 \\ -3 & 2 \end{bmatrix}$. Il secondo dà $(-6 - 9)/5 = -3$, dove 5 è l'elemento centrale di $A$.
2. Con elementi interi ogni divisione è esatta, quindi l'aritmetica intera dà il risultato esatto. Confronta con l'eliminazione dopo aver arrotondato.
3. Prova $\begin{bmatrix} 1 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$, il cui elemento centrale è 0, e scambia le sue ultime due righe; lo scambio cambia il segno del risultato.
:::

::: hint exr:lindstrom-gessel-viennot
1. Un cammino da $P$ a $Q$ è una sequenza di $a$ passi $(1, 0)$ e $b$ passi $(0, 1)$.
2. $e(P_1, Q_1) = e(P_2, Q_2) = \binom42 = 6$ e $e(P_1, Q_2) = e(P_2, Q_1) = \binom41 = 4$, quindi il determinante è $36 - 16 = 20$.
3. Un cammino da $P_1$ a $Q_2$ e un cammino da $P_2$ a $Q_1$ si incontrano sempre. Scambiare le parti dopo il primo punto comune non sposta quel punto, quindi farlo due volte riporta al punto di partenza.
:::
