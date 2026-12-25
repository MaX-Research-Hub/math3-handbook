---
title: Soluzioni
source: content/A1-linear-algebra/03-matrices/solutions.md
source_hash: "07a16e03"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:matrices-as-maps
1. $A = \begin{bmatrix} 2 & 3 & 4 \\ 3 & 4 & 5 \end{bmatrix}$, e $A(1, 0, -1) = (2 - 4, 3 - 5) = (-2, -2)$.
2. Le immagini di $\mathbf{e}_1$ e $\mathbf{e}_2$ sono le colonne: $\begin{bmatrix} 1 & 0 \\ 2 & -1 \end{bmatrix}$.
3. $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$, e $(3, 4)$ va in $(3, -4)$.
:::

::: answer chk:product
1. $AB = \begin{bmatrix} 4 & 1 \\ 2 & 2 \end{bmatrix}$ e $BA = \begin{bmatrix} 3 & 3 \\ 1 & 3 \end{bmatrix}$. Sono diverse.
2. $AB$ è definita ed è $2 \times 4$. $BA$ non è definita, perché $B$ ha 4 colonne e $A$ ha 2 righe.
3. L'elemento $(1, 1)$ di $R_\alpha R_\beta$ è $\cos\alpha\cos\beta - \sin\alpha\sin\beta = \cos(\alpha + \beta)$, e l'elemento $(2, 1)$ è $\sin\alpha\cos\beta + \cos\alpha\sin\beta = \sin(\alpha + \beta)$. La seconda colonna si trova allo stesso modo. Il prodotto ruota di $\beta$ e poi di $\alpha$.
:::

::: answer chk:inverses
1. $ad - bc = 8 - 7 = 1$, quindi l'inversa è $\begin{bmatrix} 2 & -7 \\ -1 & 4 \end{bmatrix}$. Il prodotto con $A$ è $\begin{bmatrix} 8 - 7 & -14 + 14 \\ 2 - 2 & -7 + 8 \end{bmatrix} = I$.
2. Quando $4 - t^2 = 0$, cioè $t = 2$ oppure $t = -2$.
3. $A^{-1} = A$, poiché $AA = I$. Lo scambio $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ è un esempio: due scambi riportano al punto di partenza.
:::

::: answer chk:elementary-matrices
1. $E_{31}(4) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 4 & 0 & 1 \end{bmatrix}$, e la sua inversa è $E_{31}(-4)$, con $-4$ nella stessa posizione.
2. $P_{12}A = \begin{bmatrix} 3 & 4 \\ 1 & 2 \end{bmatrix}$ scambia le righe. $AP_{12} = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix}$ scambia le colonne.
3. $\begin{bmatrix} 1 & 0 \\ 3 & 2 \end{bmatrix} = E_{21}(3)\,D_2(2) = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$. Anche altri prodotti sono corretti.
:::

::: answer chk:transpose
1. $\begin{bmatrix} 1 & 3 \\ 0 & -1 \\ 2 & 4 \end{bmatrix}$.
2. $(A + A^{\mathsf T})^{\mathsf T} = A^{\mathsf T} + (A^{\mathsf T})^{\mathsf T} = A^{\mathsf T} + A$.
3. $\mathbf{u}\mathbf{u}^{\mathsf T} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ e $\mathbf{u}^{\mathsf T}\mathbf{u} = 1 + 4 = 5$.
:::

::: answer chk:blocks
1. I blocchi sono $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ e $\begin{bmatrix} 5 \end{bmatrix}$. Inverti ogni blocco: l'inversa è $\begin{bmatrix} -2 & 1 & 0 \\ \tfrac32 & -\tfrac12 & 0 \\ 0 & 0 & \tfrac15 \end{bmatrix}$.
2. Le righe di $B$ devono essere tagliate nello stesso modo, $4 = 1 + 3$.
3. $\begin{bmatrix} I & B \\ 0 & I \end{bmatrix}^2 = \begin{bmatrix} I & B + B \\ 0 & I \end{bmatrix} = \begin{bmatrix} I & 2B \\ 0 & I \end{bmatrix}$.
:::

::: answer chk:lu
1. Il moltiplicatore è $l_{21} = 2$, quindi $L = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$ e $U = \begin{bmatrix} 2 & 3 \\ 0 & 1 \end{bmatrix}$.
2. $L\mathbf{c} = (1, 3)$ dà $\mathbf{c} = (1, 1)$. Poi $U\mathbf{x} = (1, 1)$ dà $x_2 = 1$ e $x_1 = (1 - 3)/2 = -1$.
3. $P = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}$. Le colonne di $P$ sono $\mathbf{e}_2$, $\mathbf{e}_3$, $\mathbf{e}_1$. L'elemento $(i, j)$ di $P^{\mathsf T}P$ è il prodotto scalare delle colonne $i$ e $j$, che vale 1 per $i = j$ e 0 per $i \neq j$.
:::

::: answer chk:walks
1. $A = \begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}$ e $A^2 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 1 \end{bmatrix}$. $(A^2)_{13} = 1$ conta l'unica passeggiata $1, 2, 3$ di lunghezza 2.
2. $1, 2, 1, 2$; $1, 3, 1, 2$; $1, 4, 1, 2$; $1, 2, 3, 2$; $1, 4, 3, 2$.
3. $A^{\mathsf T} = A$, quindi $(A^k)^{\mathsf T} = (A^{\mathsf T})^k = A^k$ per la @prop:transpose-product. A parole: una passeggiata da $i$ a $j$ letta al contrario è una passeggiata da $j$ a $i$.
:::

## Esercizi

::: solution exr:products-small
1. $AB = \begin{bmatrix} 7 & 1 \\ -2 & 0 \end{bmatrix}$, $BA = \begin{bmatrix} 3 & 5 \\ 2 & 4 \end{bmatrix}$ e $A^2 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} = I$. Quindi $AB \neq BA$ e $A$ è la propria inversa.
2. $AC$ è definita, perché $A$ ha 2 colonne e $C$ ha 2 righe. È una matrice $2 \times 3$: $AC = \begin{bmatrix} -1 & 2 & 2 \\ 1 & -1 & 0 \end{bmatrix}$. $CA$ non è definita, perché $C$ ha 3 colonne e $A$ ha 2 righe.
3. $A(2, -1) = 2(1, 0) - (2, -1) = (0, 1)$.
:::

::: solution exr:inverses-small
1. $ad - bc = 6 - 5 = 1$, quindi per l'@eq:inverse-two l'inversa è $\begin{bmatrix} 2 & -1 \\ -5 & 3 \end{bmatrix}$. Verifica: $\begin{bmatrix} 3 & 1 \\ 5 & 2 \end{bmatrix} \begin{bmatrix} 2 & -1 \\ -5 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}$.
2. $ad - bc = 4 - 4 = 0$, quindi non esiste l'inversa. La seconda colonna è il doppio della prima, quindi $A(2, -1) = \mathbf{0}$, e nessuna matrice può riportare $\mathbf{0}$ in $(2, -1)$.
3. Gauss-Jordan su $[\,A \;\, I\,]$: $R_1 \to R_1 - 2R_2$ e $R_3 \to \tfrac13 R_3$. L'inversa è $\begin{bmatrix} 1 & -2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & \tfrac13 \end{bmatrix}$.
4. $R_1 \to R_1 - R_2$ e $R_2 \to R_2 - R_3$ danno $I$ a sinistra. L'inversa è $\begin{bmatrix} 1 & -1 & 0 \\ 0 & 1 & -1 \\ 0 & 0 & 1 \end{bmatrix}$. La prima riga di $A$ moltiplicata per le colonne di questa matrice dà $1$, $-1 + 1 = 0$ e $-1 + 1 = 0$, e analogamente per le altre righe.
:::

::: solution exr:lu-three
1. Colonna 1: $l_{21} = 2$ e $l_{31} = 4$ danno le righe $(0, 1, 1)$ e $(0, 3, 5)$. Colonna 2: $l_{32} = 3$ dà $(0, 0, 2)$. Quindi
$$ L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 4 & 3 & 1 \end{bmatrix}, \qquad U = \begin{bmatrix} 2 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 2 \end{bmatrix} . $$
2. $L\mathbf{c} = (4, 10, 24)$: $c_1 = 4$, $c_2 = 10 - 8 = 2$, $c_3 = 24 - 16 - 6 = 2$. $U\mathbf{x} = (4, 2, 2)$: $x_3 = 1$, $x_2 = 2 - 1 = 1$, $x_1 = (4 - 1 - 1)/2 = 1$. Quindi $\mathbf{x} = (1, 1, 1)$ e $A(1, 1, 1) = (4, 10, 24)$ lo conferma.
3. Supponi $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ l & 1 \end{bmatrix} \begin{bmatrix} a & b \\ 0 & d \end{bmatrix} = \begin{bmatrix} a & b \\ la & lb + d \end{bmatrix}$. L'elemento $(1, 1)$ dà $a = 0$, e poi l'elemento $(2, 1)$ dà $1 = la = 0$, assurdo. Con $P = P_{12}$, $PA = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ è già triangolare superiore, quindi $L = I$ e $U = PA$.
:::

::: solution exr:transpose-practice
1. $AB = \begin{bmatrix} 5 & 2 & -1 \\ 11 & 4 & -3 \\ 17 & 6 & -5 \end{bmatrix}$, quindi $(AB)^{\mathsf T} = \begin{bmatrix} 5 & 11 & 17 \\ 2 & 4 & 6 \\ -1 & -3 & -5 \end{bmatrix}$. Con $B^{\mathsf T} = \begin{bmatrix} 1 & 2 \\ 0 & 1 \\ -1 & 0 \end{bmatrix}$ e $A^{\mathsf T} = \begin{bmatrix} 1 & 3 & 5 \\ 2 & 4 & 6 \end{bmatrix}$, il prodotto $B^{\mathsf T}A^{\mathsf T}$ dà la stessa matrice.
2. $A^{\mathsf T}A = \begin{bmatrix} 1 + 9 + 25 & 2 + 12 + 30 \\ 2 + 12 + 30 & 4 + 16 + 36 \end{bmatrix} = \begin{bmatrix} 35 & 44 \\ 44 & 56 \end{bmatrix}$. Ogni elemento è un prodotto scalare di due colonne di $A$, e il prodotto scalare non dipende dall'ordine.
3. $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 2 & 0 \end{bmatrix}$. Non è simmetrica (@pit:symmetric-product).
:::

::: solution exr:powers
1. $A^2 = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}$ e $A^3 = \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix}$. La congettura è $A^n = \begin{bmatrix} 1 & n \\ 0 & 1 \end{bmatrix}$. Vale per $n = 1$. Se vale per $n$, allora $A^{n+1} = A^nA = \begin{bmatrix} 1 & 1 + n \\ 0 & 1 \end{bmatrix}$. Ogni potenza è uno scorrimento, e gli scorrimenti si sommano.
2. $D^n = \begin{bmatrix} 2^n & 0 \\ 0 & (-1)^n \end{bmatrix}$. Per una matrice diagonale, ogni elemento diagonale va elevato alla potenza.
3. $R^2 = \begin{bmatrix} -1 & 0 \\ 0 & -1 \end{bmatrix} = -I$, la rotazione di $180^\circ$, che manda ogni punto $\mathbf{x}$ in $-\mathbf{x}$. $R^4 = (-I)^2 = I$: quattro rotazioni di un quarto di giro riportano ogni punto alla posizione iniziale.
4. $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$. Manda $\mathbf{e}_2$ in $\mathbf{e}_1$ e $\mathbf{e}_1$ in $\mathbf{0}$, quindi due passi mandano ogni vettore in $\mathbf{0}$.
:::

::: solution exr:geometric-maps
1. $\mathbf{e}_1 \mapsto -\mathbf{e}_1$ e $\mathbf{e}_2 \mapsto \mathbf{e}_2$, quindi la matrice è $\begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$.
2. $\mathbf{e}_1 \mapsto \tfrac{1}{\sqrt2}(1, 1)$ e $\mathbf{e}_2 \mapsto \tfrac{1}{\sqrt2}(-1, 1)$, quindi la matrice è $\tfrac{1}{\sqrt2} \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$. Questa è $R_\theta$ con $\theta = 45^\circ$.
3. Il punto della retta più vicino a $\mathbf{e}_1$ è $(\tfrac12, \tfrac12)$, e lo stesso vale per $\mathbf{e}_2$. Quindi $P = \begin{bmatrix} \tfrac12 & \tfrac12 \\ \tfrac12 & \tfrac12 \end{bmatrix}$.
4. La riflessione rispetto a $y = x$ è $P_{12} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, e agisce per prima, quindi sta a destra: $R_{90}P_{12} = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}$. Questa è la riflessione rispetto all'asse $y$ della parte 1. Su un punto: $(x, y) \mapsto (y, x) \mapsto (-x, y)$.
5. Ogni elemento di $P^2$ è $\tfrac14 + \tfrac14 = \tfrac12$, quindi $P^2 = P$. La prima proiezione porta ogni punto sulla retta, e un punto che sta sulla retta è già il punto più vicino a sé stesso, quindi la seconda proiezione non lo muove.
:::

::: solution exr:commuting
1. Scrivi $A = I + N$ con $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$. Allora $AB = BA$ esattamente quando $NB = BN$. Per $B = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, si ha $NB = \begin{bmatrix} c & d \\ 0 & 0 \end{bmatrix}$ e $BN = \begin{bmatrix} 0 & a \\ 0 & c \end{bmatrix}$. Quindi $c = 0$ e $d = a$: la risposta è tutte le matrici $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$.
2. $DB = \begin{bmatrix} a & b \\ 2c & 2d \end{bmatrix}$ e $BD = \begin{bmatrix} a & 2b \\ c & 2d \end{bmatrix}$. Quindi $b = 2b$ e $2c = c$, da cui $b = c = 0$: la risposta è tutte le matrici diagonali.
3. Una matrice $B$ che commuta con ogni matrice commuta con $A$ e con $D$. Per il punto 2 è diagonale, quindi $b = 0$, e per il punto 1, $d = a$. Quindi $B = aI$. Viceversa, $(cI)M = cM = M(cI)$ per ogni $M$.
:::

::: solution exr:block-triangular-inverse
1. Per la @prop:block-product,
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} \begin{bmatrix} A^{-1} & -A^{-1}BD^{-1} \\ 0 & D^{-1} \end{bmatrix} = \begin{bmatrix} AA^{-1} & -AA^{-1}BD^{-1} + BD^{-1} \\ 0 & DD^{-1} \end{bmatrix} = \begin{bmatrix} I & 0 \\ 0 & I \end{bmatrix} . $$
Nell'altro ordine, il blocco fuori dalla diagonale è $A^{-1}B - A^{-1}BD^{-1}D = 0$ e i blocchi diagonali sono $I$.
2. Dividi $M$ in blocchi $2 \times 2$: $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, $B = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$ e $D = I$. Allora $A^{-1} = \begin{bmatrix} 1 & -1 \\ 0 & 1 \end{bmatrix}$ e $-A^{-1}B = -\begin{bmatrix} -1 & -1 \\ 2 & 1 \end{bmatrix}$, quindi
$$ M^{-1} = \begin{bmatrix} 1 & -1 & 1 & 1 \\ 0 & 1 & -2 & -1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} . $$
3. $\begin{bmatrix} A & 0 \\ C & D \end{bmatrix}^{-1} = \begin{bmatrix} A^{-1} & 0 \\ -D^{-1}CA^{-1} & D^{-1} \end{bmatrix}$. Per trovarla, cerca un'inversa della forma $\begin{bmatrix} A^{-1} & 0 \\ X & D^{-1} \end{bmatrix}$. Il prodotto ha blocco fuori dalla diagonale $CA^{-1} + DX$, che è $0$ per $X = -D^{-1}CA^{-1}$. Nell'altro ordine, il blocco fuori dalla diagonale è $XA + D^{-1}C = 0$. Puoi anche prendere la trasposta del punto 1.
:::

::: solution exr:counting-walks
1. La matrice di adiacenza è $A = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{bmatrix}$. Il suo quadrato è $A^2 = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 2 & 0 & 1 \\ 1 & 0 & 2 & 0 \\ 0 & 1 & 0 & 1 \end{bmatrix}$. Il suo cubo è $A^3 = \begin{bmatrix} 0 & 2 & 0 & 1 \\ 2 & 0 & 3 & 0 \\ 0 & 3 & 0 & 2 \\ 1 & 0 & 2 & 0 \end{bmatrix}$.
2. Le passeggiate sono $1, 2, 1, 2$ e $1, 2, 3, 2$, cioè due passeggiate, e $(A^3)_{12} = 2$.
3. $(A^2)_{ii} = \sum_k a_{ik}a_{ki} = \sum_k a_{ik}^2 = \sum_k a_{ik}$, perché $a_{ki} = a_{ik}$ e ogni elemento è 0 oppure 1. L'ultima somma conta i vicini di $i$. In parole: una passeggiata di lunghezza 2 da $i$ a $i$ stesso va in un vicino e ritorna.
4. Ogni arco unisce un vertice dispari a un vertice pari. Quindi ogni passo di una passeggiata cambia la parità del vertice, e una passeggiata di lunghezza $k$ da $i$ termina in un vertice $j$ con $j - i - k$ pari. Quando $k + i + j$ è dispari, $j - i - k$ è anch'esso dispari, quindi non esiste alcuna passeggiata e l'elemento è 0. Lo schema a scacchiera di $A^2$ e $A^3$ mostra questo fatto.
:::

::: solution exr:translation-trick
1. $T(a, b)(x, y, 1) = (x + a \cdot 1, y + b \cdot 1, 1) = (x + a, y + b, 1)$.
2. Il prodotto delle due matrici ha terza colonna $(a + c, b + d, 1)$ e prime due colonne $\mathbf{e}_1$, $\mathbf{e}_2$, quindi è $T(a + c, b + d)$. Traslando di $(a, b)$ e poi di $(c, d)$ si trasla della somma. Quindi $T(a, b)T(-a, -b) = T(0, 0) = I$, e l'inversa di $T(a, b)$ è $T(-a, -b)$.
3. Per la @prop:block-product, $\hat M \begin{bmatrix} \mathbf{x} \\ 1 \end{bmatrix} = \begin{bmatrix} M\mathbf{x} + \mathbf{0} \\ \mathbf{0}^{\mathsf T}\mathbf{x} + 1 \end{bmatrix} = \begin{bmatrix} M\mathbf{x} \\ 1 \end{bmatrix}$.
4. La prima traslazione agisce per prima, quindi sta a destra: la matrice è $T(1, 0)\,\hat R_{90}\,T(-1, 0)$. Allora
$$ \hat R_{90}\,T(-1, 0) = \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix}, \qquad T(1, 0)\,\hat R_{90}\,T(-1, 0) = \begin{bmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ 0 & 0 & 1 \end{bmatrix} . $$
Manda $(1, 0, 1)$ in $(0 + 0 + 1, 1 + 0 - 1, 1) = (1, 0, 1)$, quindi lascia fisso $(1, 0)$. Manda l'origine in $(1, -1)$, che è l'origine ruotata di $90^\circ$ attorno a $(1, 0)$.
:::

::: solution exr:symmetric-split
1. $S^{\mathsf T} = \tfrac12 (A^{\mathsf T} + A) = S$ e $K^{\mathsf T} = \tfrac12 (A^{\mathsf T} - A) = -K$. La somma è $S + K = \tfrac12 A + \tfrac12 A = A$.
2. Da $S + K = S' + K'$ si ricava $X = S - S' = K' - K$. Questa $X$ è simmetrica, come differenza di matrici simmetriche, e antisimmetrica, come differenza di matrici antisimmetriche. Quindi $X = X^{\mathsf T} = -X$, da cui $X = 0$. Perciò $S' = S$ e $K' = K$.
3. $\begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 3 \\ 3 & 3 \end{bmatrix} + \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$.
4. Il numero $\mathbf{x}^{\mathsf T}K\mathbf{x}$ è una matrice $1 \times 1$, quindi è uguale alla sua trasposta $\mathbf{x}^{\mathsf T}K^{\mathsf T}\mathbf{x} = -\mathbf{x}^{\mathsf T}K\mathbf{x}$. Dunque è 0. Allora $\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x} + \mathbf{x}^{\mathsf T}K\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x}$.
:::

::: hint exr:one-sided-inverse-proof
1. Moltiplica $B\mathbf{x} = \mathbf{0}$ a sinistra per $A$: $\mathbf{x} = AB\mathbf{x} = A\mathbf{0} = \mathbf{0}$.
2. Il sistema omogeneo con matrice $[\,B \;\, \mathbf{y}\,]$ ha $n + 1$ incognite e $n$ equazioni, quindi ammette una soluzione non nulla $(\mathbf{w}, t)$, con $B\mathbf{w} + t\mathbf{y} = \mathbf{0}$. Se $t = 0$, allora $B\mathbf{w} = \mathbf{0}$ con $\mathbf{w} \neq \mathbf{0}$, in contrasto con il punto 1. Quindi $t \neq 0$ e $\mathbf{z} = -\mathbf{w}/t$ funziona.
3. $BA\mathbf{y} = BAB\mathbf{z} = B(AB)\mathbf{z} = B\mathbf{z} = \mathbf{y}$. Prendi $\mathbf{y} = \mathbf{e}_j$ per vedere che la colonna $j$ di $BA$ è $\mathbf{e}_j$. L'enunciato in Lean si trova nella libreria `Exercises` di math3-lean.
:::

::: hint exr:nilpotent
1. Moltiplica e sviluppa. I termini si cancellano a due a due e resta $I - N^k = I$. Il prodotto nell'altro ordine dà la stessa somma, oppure usa il @thm:one-sided-inverse.
2. $N^2 = \begin{bmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ e $N^3 = 0$, quindi $(I - N)^{-1} = I + N + N^2 = \begin{bmatrix} 1 & 1 & 5 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix}$. Verifica con un prodotto.
3. Dimostra per induzione su $k$ che $(N^k)_{ij} = 0$ quando $j - i < k$. Il passo usa l'@eq:product-entry: in $(N^kN)_{ij} = \sum_l (N^k)_{il}\,n_{lj}$, un termine non nullo richiede $l - i \geq k$ e $j - l \geq 1$.
4. Se $N$ è invertibile, allora $N^k$ è invertibile per la @prop:inverse-product. Ma $N^k = 0$, e $0\mathbf{x} = \mathbf{0}$ per ogni $\mathbf{x}$.
:::

::: hint exr:second-difference-lu
1. Dimostra che prima del passo $k$ la riga $k$ è $(0, \dots, 0, p_k, -1, 0, \dots)$ con il pivot $p_k$ nella colonna $k$, e che le righe da $k + 1$ a $n$ sono ancora le righe di $K_n$. Il passo $k$ modifica solo la riga $k + 1$, con moltiplicatore $-1/p_k$, e il nuovo pivot è $p_{k+1} = 2 - 1/p_k$. Con $p_1 = 2$ e $p_k = \tfrac{k+1}{k}$, si ottiene $p_{k+1} = 2 - \tfrac{k}{k+1} = \tfrac{k+2}{k+1}$.
2. $U$ ha i pivot sulla diagonale e $-1$ sopra di essa. $L$ ha i moltiplicatori sotto la diagonale. Il prodotto $2 \cdot \tfrac32 \cdot \tfrac43 \cdots \tfrac{n+1}{n}$ si semplifica in $n + 1$. Il Capitolo 7 mostra che questo numero è il determinante di $K_n$.
3. La riga 2 di $K_3$ moltiplicata per le colonne di $\begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}$ dà $-3 + 4 - 1 = 0$, $-2 + 8 - 2 = 4$ e $-1 + 4 - 3 = 0$. Fai lo stesso per le righe 1 e 3.
:::

::: hint exr:triangular-products
1. In $(LM)_{ij} = \sum_k l_{ik}m_{kj}$, un termine non nullo richiede $k \leq i$ e $j \leq k$, quindi $j \leq i$. Per $i = j$ resta solo $k = i$, quindi gli elementi diagonali si moltiplicano.
2. Scrivi una matrice triangolare inferiore unitaria come $L = I - N$, dove $N$ è triangolare inferiore con diagonale nulla. La trasposta della parte 3 dell'@exr:nilpotent dà $N^n = 0$, quindi $L^{-1} = I + N + \dots + N^{n-1}$. Ogni termine è triangolare inferiore per la parte 1.
3. Scrivi $U = DV$, con $D$ la diagonale di $U$ e $V = D^{-1}U$ triangolare superiore unitaria. Allora $U^{-1} = V^{-1}D^{-1}$, e la trasposta della parte 2 dà $V^{-1}$.
4. Una matrice che è sia triangolare inferiore sia triangolare superiore è diagonale, e unitaria significa che la sua diagonale è 1. Nel @thm:lu, $L_1U_1 = L_2U_2$ dà $L_2^{-1}L_1 = U_2U_1^{-1}$. Il primo membro è triangolare inferiore unitario e il secondo è triangolare superiore, quindi entrambi sono $I$.
:::

::: hint exr:trace-ab
1. $\operatorname{tr}(AB) = \sum_{i=1}^m \sum_{j=1}^n a_{ij}b_{ji}$ e $\operatorname{tr}(BA) = \sum_{j=1}^n \sum_{i=1}^m b_{ji}a_{ij}$. Le due somme doppie hanno gli stessi termini.
2. Dalla parte 1, $\operatorname{tr}(AB - BA) = 0$, mentre $\operatorname{tr} I = n$.
3. Prova con $A = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, $B = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ e $C = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$. Allora $ABC = A$ ha traccia 1, mentre $ACB = 0$ perché $AC = 0$. Una permutazione ciclica, da $ABC$ a $BCA$, non cambia mai la traccia, per la parte 1 applicata ai due fattori $A$ e $BC$.
:::

::: hint exr:strassen
1. Sviluppa ogni $M_k$ e raggruppa i termini. Per esempio, $M_1 + M_4 - M_5 + M_7$ ha dodici termini, e tutti si annullano a coppie tranne $a_{11}b_{11} + a_{12}b_{21}$. Ogni prodotto nei $M_k$ mantiene un $a$ a sinistra e un $b$ a destra, quindi la dimostrazione funziona anche per i blocchi.
2. Con $k$ livelli, ogni prodotto di dimensione $n$ diventa 7 prodotti di dimensione $n/2$, quindi restano $7^k$ prodotti di dimensione 1. Usa $7^k = 2^{k\log_2 7} = n^{\log_2 7}$.
3. Le 18 addizioni riguardano blocchi di dimensione $n/2$, quindi $T(n) = 7T(n/2) + 18(n/2)^2$. Somma la serie geometrica: $T(2^k) \leq 7^k + 18 \cdot 4^{k-1} \sum_{i=0}^{k-1} (7/4)^i \leq 7 \cdot 7^k$.
4. Confronta con l'@alg:matrix-product e con il prodotto a blocchi della @sec:blocks. I valori tipici di $s$ sono nell'ordine delle centinaia. L'errore del metodo veloce cresce più rapidamente con $n$ rispetto all'errore dell'@alg:matrix-product; [@golubvanloan2013, Sezione 1.3] tratta i prodotti veloci.
:::

::: hint exr:band-lu-count
1. Usa l'induzione sul passo $k$. La riga $k$ ha elementi non nulli solo nelle colonne da $k$ a $k + w$, e solo le righe da $k + 1$ a $k + w$ hanno un elemento non nullo nella colonna $k$. Quindi il passo modifica solo il blocco $w \times w$ di $U$ nelle righe e colonne da $k + 1$ a $k + w$, che è contenuto nella banda.
2. Ogni passo produce $w$ moltiplicatori, e ogni moltiplicatore modifica $w$ elementi con una moltiplicazione e una sottrazione. Ciò corrisponde a circa $2w^2$ operazioni per passo e $2nw^2$ in totale. Per $w = 1$: la fattorizzazione richiede 3 operazioni per riga, la risoluzione con $L$ ne richiede 2 e quella con $U$ ne richiede 3.
3. Prendi $\begin{bmatrix} 1 & 1 & 0 \\ 2 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix}$. Lo pivoting parziale scambia le righe 1 e 2, e la nuova riga 1, $(2, 1, 1)$, ha un elemento non nullo due posizioni a destra della diagonale. La riga pivot del passo $k$ proviene da una delle righe da $k$ a $k + w$ di $A$, quindi i suoi elementi non nulli raggiungono al massimo la colonna $k + 2w$. Le modifiche di una riga operate dai passi precedenti mantengono questo limite. [@golubvanloan2013, Sezione 4.3] riporta l'argomento completo.
:::
