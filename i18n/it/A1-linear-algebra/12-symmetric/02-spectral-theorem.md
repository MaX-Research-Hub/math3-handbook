---
title: Il teorema spettrale
source: content/A1-linear-algebra/12-symmetric/02-spectral-theorem.md
source_hash: "c1ee97ec"
translator: agent
reviewed_by: ""
---

Una matrice ortogonale (@def:orthogonal-matrix) è una matrice quadrata $Q$ le cui colonne sono ortonormali. Allora $Q^{\mathsf T}Q = I$, quindi $Q^{-1} = Q^{\mathsf T}$, e $Q$ conserva lunghezze e prodotti scalari: $(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{y} = \mathbf{x} \cdot \mathbf{y}$. Anche le sue righe sono ortonormali, poiché $Q^{\mathsf T}$ è l'inversa di $Q$ e quindi $QQ^{\mathsf T} = I$.

::: definition def:spectral-decomposition (Decomposizione spettrale)
Una **decomposizione spettrale** di una matrice quadrata $A$ è una scomposizione
$$ A = Q\Lambda Q^{\mathsf T} $$
con $Q$ ortogonale e $\Lambda$ diagonale. Gli elementi diagonali $\lambda_1, \dots, \lambda_n$ di $\Lambda$ sono gli autovalori di $A$, e le colonne $\mathbf{q}_1, \dots, \mathbf{q}_n$ di $Q$ sono autovettori ortonormali: $A\mathbf{q}_k = \lambda_k\mathbf{q}_k$.
:::

L'ultima frase segue da $AQ = Q\Lambda Q^{\mathsf T}Q = Q\Lambda$: la colonna $k$ di $AQ$ è $A\mathbf{q}_k$, e la colonna $k$ di $Q\Lambda$ è $\lambda_k\mathbf{q}_k$. Viceversa, $n$ autovettori ortonormali posti come colonne di $Q$ danno $AQ = Q\Lambda$, e quindi $A = Q\Lambda Q^{\mathsf T}$. Una decomposizione spettrale è una diagonalizzazione $A = S\Lambda S^{-1}$ del Capitolo 8 in cui la matrice degli autovettori è ortogonale, e quindi la sua inversa è la sua trasposta.

## Il teorema

::: theorem thm:spectral-real (Teorema spettrale)
Una matrice quadrata reale $A$ ammette una decomposizione spettrale $A = Q\Lambda Q^{\mathsf T}$ con $Q$ e $\Lambda$ reali se e solo se $A$ è simmetrica.
:::

::: proof
Se $A = Q\Lambda Q^{\mathsf T}$, allora $A^{\mathsf T} = (Q^{\mathsf T})^{\mathsf T}\Lambda^{\mathsf T}Q^{\mathsf T} = Q\Lambda Q^{\mathsf T} = A$, poiché una matrice diagonale è la propria trasposta.

Per il viceversa usiamo l'induzione sulla dimensione $n$. La matrice $1 \times 1$ $[a]$ è $[1][a][1]$. Sia $n \ge 2$ e supponiamo che ogni matrice simmetrica reale di dimensione $n - 1$ ammetta una decomposizione spettrale. Sia $A$ simmetrica reale di dimensione $n$.

Il polinomio caratteristico di $A$ ha una radice, eventualmente complessa, per il teorema fondamentale dell'algebra. Per il @thm:symmetric-real-eigenvalues questa radice $\lambda_1$ è reale e ha un autovettore reale. Dividendolo per la sua lunghezza si ottiene un autovettore unitario $\mathbf{q}_1$. Estendi $\mathbf{q}_1$ a una base ortonormale $\mathbf{q}_1, \mathbf{w}_2, \dots, \mathbf{w}_n$ di $\mathbb{R}^n$: aggiungi $n - 1$ vettori fino ad avere una base e applica il processo di Gram-Schmidt del @thm:gram-schmidt, che mantiene $\mathbf{q}_1$ come primo vettore. Sia $Q_1$ la matrice ortogonale con queste colonne e considera $B = Q_1^{\mathsf T}AQ_1$.

La prima colonna di $B$ è $Q_1^{\mathsf T}A\mathbf{q}_1 = \lambda_1 Q_1^{\mathsf T}\mathbf{q}_1 = \lambda_1\mathbf{e}_1$, perché le righe di $Q_1^{\mathsf T}$ sono le colonne ortonormali di $Q_1$. La matrice $B$ è simmetrica: $B^{\mathsf T} = Q_1^{\mathsf T}A^{\mathsf T}Q_1 = B$. Quindi anche la sua prima riga è $\lambda_1\mathbf{e}_1^{\mathsf T}$, e
$$ Q_1^{\mathsf T}AQ_1 = \begin{bmatrix} \lambda_1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & C \end{bmatrix} $$
con una matrice simmetrica reale $C$ di dimensione $n - 1$. Per l'ipotesi induttiva $C = Q_2\Lambda_2Q_2^{\mathsf T}$. Poniamo
$$ Q = Q_1\begin{bmatrix} 1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & Q_2 \end{bmatrix}, \qquad \Lambda = \begin{bmatrix} \lambda_1 & \mathbf{0}^{\mathsf T} \\ \mathbf{0} & \Lambda_2 \end{bmatrix} . $$
La matrice a blocchi ha colonne ortonormali, e un prodotto di matrici ortogonali è ortogonale, poiché $(Q_1P)^{\mathsf T}(Q_1P) = P^{\mathsf T}Q_1^{\mathsf T}Q_1P = I$. Moltiplicando i blocchi si ottiene $Q^{\mathsf T}AQ = \Lambda$, quindi $A = Q\Lambda Q^{\mathsf T}$.
:::

::: lean thm:spectral-real
:::

La dimostrazione trova un autovettore, lo separa e ripete sul sottospazio ortogonale ad esso. La simmetria è servita due volte: ha reso reale l'autovalore e ha annullato la prima riga di $B$ dopo il primo elemento, così il problema di dimensione $n - 1$ è di nuovo un problema simmetrico.

Ecco tre conseguenze. Ogni matrice simmetrica è diagonalizzabile, anche quando un autovalore si ripete. Un autovalore che è radice di molteplicità $m$ del polinomio caratteristico compare $m$ volte sulla diagonale di $\Lambda$ e ha quindi $m$ autovettori ortonormali tra le colonne di $Q$. Inoltre gli autospazi relativi ad autovalori diversi sono ortogonali tra loro, per il @thm:symmetric-real-eigenvalues. Per trovare $Q$ a mano, prendi una base ortonormale di ciascun autospazio, usando il processo di Gram-Schmidt quando l'autospazio ha dimensione almeno 2.

::: example ex:sym-three-spectral (Una decomposizione spettrale con un autovalore ripetuto)
Continuiamo l'@ex:sym-three-eigen. L'autovalore 4 dà $\mathbf{q}_1 = (1, 1, 1)/\sqrt3$. L'autospazio dell'autovalore 1 è il piano $x_1 + x_2 + x_3 = 0$. Parti da $\mathbf{w} = (1, -1, 0)$, che vi appartiene, e prendi $\mathbf{q}_2 = (1, -1, 0)/\sqrt2$. Un secondo vettore del piano ortogonale a $\mathbf{q}_2$ soddisfa $x_1 + x_2 + x_3 = 0$ e $x_1 - x_2 = 0$, per esempio $(1, 1, -2)$, quindi $\mathbf{q}_3 = (1, 1, -2)/\sqrt6$. Allora
$$ A = \begin{bmatrix} \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt6} \\ \tfrac{1}{\sqrt3} & -\tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt6} \\ \tfrac{1}{\sqrt3} & 0 & -\tfrac{2}{\sqrt6} \end{bmatrix} \begin{bmatrix} 4 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt3} & \tfrac{1}{\sqrt3} \\ \tfrac{1}{\sqrt2} & -\tfrac{1}{\sqrt2} & 0 \\ \tfrac{1}{\sqrt6} & \tfrac{1}{\sqrt6} & -\tfrac{2}{\sqrt6} \end{bmatrix} . $$
Un'altra coppia ortonormale nel piano va bene altrettanto, quindi qui $Q$ non è unica. Per una matrice con $n$ autovalori distinti, $Q$ è unica a meno dell'ordine delle sue colonne e dei loro segni.
:::

::: pitfall pit:sym-repeated
Per un autovalore ripetuto, gli autovettori trovati con l'eliminazione in generale non sono ortogonali: nell'@ex:sym-three-eigen si sono trovati $(1, -1, 0)$ e $(1, 0, -1)$, con prodotto scalare 1. Ortogonalizza all'interno di ciascun autospazio prima di inserire i vettori in $Q$. I vettori di autospazi diversi non richiedono lavoro: sono già ortogonali.
:::

## Una somma di proiezioni

Calcoliamo $Q\Lambda Q^{\mathsf T}$ come prodotto di colonne per righe. La colonna $k$ di $Q\Lambda$ è $\lambda_k\mathbf{q}_k$, e la riga $k$ di $Q^{\mathsf T}$ è $\mathbf{q}_k^{\mathsf T}$.

::: proposition prop:spectral-sum (La somma spettrale)
Se $A = Q\Lambda Q^{\mathsf T}$ e $\mathbf{q}_1, \dots, \mathbf{q}_n$ sono le colonne di $Q$, allora
$$ A = \lambda_1\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + \lambda_2\mathbf{q}_2\mathbf{q}_2^{\mathsf T} + \dots + \lambda_n\mathbf{q}_n\mathbf{q}_n^{\mathsf T} , \qquad A\mathbf{x} = \sum_{k=1}^n \lambda_k\, (\mathbf{q}_k \cdot \mathbf{x})\, \mathbf{q}_k . $$ {#eq:spectral-sum}
Ogni $P_k = \mathbf{q}_k\mathbf{q}_k^{\mathsf T}$ è simmetrica, ha rango 1, soddisfa $P_k^2 = P_k$ e $P_jP_k = 0$ per $j \neq k$, e $P_1 + \dots + P_n = I$.
:::

::: proof
Il prodotto di una matrice $n \times n$ con colonne $\mathbf{c}_k$ e una matrice $n \times n$ con righe $\mathbf{r}_k^{\mathsf T}$ è $\sum_k \mathbf{c}_k\mathbf{r}_k^{\mathsf T}$, per la forma «colonne per righe» del prodotto del Capitolo 3. Con $\mathbf{c}_k = \lambda_k\mathbf{q}_k$ e $\mathbf{r}_k = \mathbf{q}_k$ questa è la prima formula. Applicandola a $\mathbf{x}$, con $\mathbf{q}_k^{\mathsf T}\mathbf{x} = \mathbf{q}_k \cdot \mathbf{x}$, si ha la seconda. Inoltre, $P_jP_k = \mathbf{q}_j(\mathbf{q}_j^{\mathsf T}\mathbf{q}_k)\mathbf{q}_k^{\mathsf T}$, e $\mathbf{q}_j^{\mathsf T}\mathbf{q}_k$ vale 1 per $j = k$ e 0 altrimenti. La somma delle $P_k$ è $QIQ^{\mathsf T} = I$.
:::

La matrice $P_k$ manda $\mathbf{x}$ in $(\mathbf{q}_k \cdot \mathbf{x})\mathbf{q}_k$, la proiezione ortogonale del Capitolo 1 di $\mathbf{x}$ sulla retta generata da $\mathbf{q}_k$. Quindi l'@eq:spectral-sum dice come agisce $A$: scomponi $\mathbf{x}$ nelle sue componenti lungo le rette degli autovettori, moltiplica ogni componente per il suo autovalore e somma. La @fig:spectral-rank-one mostra questo per la matrice $S$ della @fig:symmetric-opening.

::: figure fig:spectral-rank-one {fig=a1-spectral-rank-one width=0.95}
$S\mathbf{x}$ mediante la somma spettrale, con $S = 4\mathbf{q}_1\mathbf{q}_1^{\mathsf T} + 2\mathbf{q}_2\mathbf{q}_2^{\mathsf T}$ e $\mathbf{x} = (1, 0)$. (a) Le componenti $\mathbf{p}_1 = (\tfrac12, \tfrac12)$ e $\mathbf{p}_2 = (\tfrac12, -\tfrac12)$ di $\mathbf{x}$ sulle due rette degli autovettori. (b) Si dilatano in $4\mathbf{p}_1 = (2, 2)$ e $2\mathbf{p}_2 = (1, -1)$. (c) La loro somma è $S\mathbf{x} = (3, 1)$.
:::

La somma spettrale rende facile calcolare le funzioni di $A$. Poiché $P_jP_k = 0$ e $P_k^2 = P_k$,
$$ A^2 = \sum_k \lambda_k^2 P_k , \qquad A^m = Q\Lambda^mQ^{\mathsf T} = \sum_k \lambda_k^m P_k , $$
e se nessun autovalore è 0, $A^{-1} = \sum_k \lambda_k^{-1}P_k$. Quando tutti gli autovalori sono almeno 0, la matrice $\sum_k \sqrt{\lambda_k}\, P_k$ è simmetrica e il suo quadrato è $A$. L'@exr:sym-square-root mostra che è l'unica radice quadrata con autovalori almeno 0.

Il teorema dà anche un fatto che useremo nella @sec:rayleigh. La somma dei quadrati di tutti gli elementi di una matrice simmetrica è la somma degli elementi diagonali di $A^{\mathsf T}A = A^2 = Q\Lambda^2Q^{\mathsf T}$. L'elemento diagonale $i$ di $Q\Lambda^2Q^{\mathsf T}$ è $\sum_k q_{ik}^2\lambda_k^2$, e la somma su $i$ è $\sum_k \lambda_k^2$, perché ogni colonna di $Q$ ha lunghezza 1. Quindi
$$ \sum_{i,j} a_{ij}^2 = \lambda_1^2 + \lambda_2^2 + \dots + \lambda_n^2 . $$ {#eq:sym-sum-squares}

::: check chk:sym-spectral
1. Trova una decomposizione spettrale di $\begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$.
2. Scrivi $\begin{bmatrix} 2 & 0 \\ 0 & 5 \end{bmatrix}$ come somma spettrale. Quali sono le proiezioni $P_1$ e $P_2$?
3. Una matrice simmetrica ha autovalori 2 e $-1$ con autovettori unitari $\mathbf{q}_1 = (3, 4)/5$ e $\mathbf{q}_2 = (-4, 3)/5$. Trova la matrice.
:::
