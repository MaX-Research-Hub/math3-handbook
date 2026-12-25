---
title: Le equazioni normali
source: content/A1-linear-algebra/11-least-squares/02-normal-equations.md
source_hash: "4862cc6c"
translator: agent
reviewed_by: ""
---

Nell'@ex:lsq-opening abbiamo trovato il residuo come vettore normale del piano $C(A)$. Per i quattro punti dell'@eq:lsq-four-points lo spazio delle colonne è un piano in $\mathbb{R}^4$, e anche il suo complemento ortogonale è un piano, quindi non esiste un singolo vettore normale da usare. Serve un metodo che funzioni per qualsiasi $A$. Il residuo deve essere ortogonale a ogni colonna di $A$, e queste condizioni danno $n$ equazioni lineari per $\hat{\mathbf{x}}$.

## Le equazioni

Le colonne di $A$ sono le righe di $A^{\mathsf T}$. Quindi per un vettore $\mathbf{r}$ di $\mathbb{R}^m$, la componente $j$ di $A^{\mathsf T}\mathbf{r}$ è il prodotto scalare $\mathbf{a}_j \cdot \mathbf{r}$ della colonna $j$ con $\mathbf{r}$. Quindi $\mathbf{r}$ è ortogonale a ogni colonna, e quindi a tutto $C(A)$, esattamente quando $A^{\mathsf T}\mathbf{r} = \mathbf{0}$. Questa è la relazione $C(A)^{\perp} = N(A^{\mathsf T})$ della @prop:fundamental-orthogonality.

::: theorem thm:normal-equations (Le equazioni normali)
Sia $A$ una matrice $m \times n$ e $\mathbf{b}$ un vettore di $\mathbb{R}^m$. Un vettore $\hat{\mathbf{x}}$ di $\mathbb{R}^n$ è una soluzione ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$ esattamente quando
$$ A^{\mathsf T}A\,\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b} . $$ {#eq:lsq-normal-equations}
:::

::: proof
Per la @prop:lsq-projection, $\hat{\mathbf{x}}$ è una soluzione ai minimi quadrati esattamente quando $A\hat{\mathbf{x}}$ è la proiezione ortogonale $\mathbf{p}$ di $\mathbf{b}$ su $C(A)$. Il vettore $A\hat{\mathbf{x}}$ appartiene sempre a $C(A)$. Quindi per la @def:orthogonal-projection e per l'unicità della proiezione, $A\hat{\mathbf{x}} = \mathbf{p}$ esattamente quando $\mathbf{b} - A\hat{\mathbf{x}}$ appartiene a $C(A)^{\perp}$. Per l'osservazione qui sopra, ciò vale esattamente quando $A^{\mathsf T}(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0}$, che è l'@eq:lsq-normal-equations.
:::

::: lean thm:normal-equations
:::

::: definition def:normal-equations (Equazioni normali)
Per una matrice $A$ di dimensioni $m \times n$ e un vettore $\mathbf{b}$ di $\mathbb{R}^m$, il sistema $n \times n$ $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{b}$ è il sistema delle **equazioni normali** di $A\mathbf{x} = \mathbf{b}$.
:::

Il nome dice che il residuo è normale, cioè ortogonale, allo spazio delle colonne. Le stesse equazioni sono apparse nell'@eq:orth-normal-equations come equazioni per i coefficienti di una proiezione. Per ottenerle da $A\mathbf{x} = \mathbf{b}$, si moltiplicano entrambi i membri a sinistra per $A^{\mathsf T}$. Il nuovo sistema è quadrato, e il @thm:least-squares-unique qui sotto mostra che ha sempre una soluzione, anche quando $A\mathbf{x} = \mathbf{b}$ non ne ha nessuna.

::: example ex:lsq-normal-opening (Di nuovo l'esempio iniziale)
Per $A$ con colonne $(1, 1, 0)$ e $(0, 1, 1)$ e $\mathbf{b} = (1, 0, 0)$,
$$ A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} . $$
Il sistema $2x_1 + x_2 = 1$, $x_1 + 2x_2 = 0$ dà $x_1 = -2x_2$, poi $-3x_2 = 1$, quindi $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$, come nell'@ex:lsq-opening. Il residuo $\mathbf{r} = (\tfrac13, -\tfrac13, \tfrac13)$ soddisfa $A^{\mathsf T}\mathbf{r} = (\tfrac13 - \tfrac13, -\tfrac13 + \tfrac13) = \mathbf{0}$.
:::

::: example ex:lsq-normal-line (Quattro punti)
Per i quattro punti dell'@eq:lsq-four-points,
$$ A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 1 + 2 + 2 + 4 \\ 0 + 2 + 4 + 12 \end{bmatrix} = \begin{bmatrix} 9 \\ 18 \end{bmatrix} . $$
Gli elementi di $A^{\mathsf T}A$ sono il numero dei punti, $4$, e poi $\sum t_i = 6$ e $\sum t_i^2 = 14$. Sottraiamo $\tfrac32$ volte la prima equazione $4c + 6d = 9$ dalla seconda $6c + 14d = 18$: otteniamo $5d = 4.5$. Quindi $d = 0.9$ e $c = (9 - 5.4)/4 = 0.9$, e la retta migliore è $y = 0.9 + 0.9t$. La @sec:fitting la disegna.
:::

Le equazioni normali si trovano anche con le derivate. La somma dei quadrati $E(\mathbf{x}) = \lVert \mathbf{b} - A\mathbf{x} \rVert^2$ è un polinomio di grado 2 in $x_1, \dots, x_n$, e nel punto di minimo ogni derivata parziale è 0. La derivata rispetto a $x_j$ è $-2\,\mathbf{a}_j \cdot (\mathbf{b} - A\mathbf{x})$, quindi le condizioni sono di nuovo $A^{\mathsf T}(\mathbf{b} - A\mathbf{x}) = \mathbf{0}$. Il calcolo mostra che queste condizioni sono necessarie. La geometria del @thm:best-approximation mostra di più: ogni soluzione dà il valore minimo, non solo un punto stazionario.

## Quando la soluzione è unica

Le equazioni normali possono avere molte soluzioni, come nell'@ex:lsq-not-unique. Se ne hanno una sola o molte dipende solo dalle colonne di $A$.

::: theorem thm:ata-invertible (Il rango di $A^{\mathsf T}A$)
Sia $A$ una matrice $m \times n$. Allora $N(A^{\mathsf T}A) = N(A)$ e $\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$. La matrice $n \times n$ $A^{\mathsf T}A$ è invertibile esattamente quando le colonne di $A$ sono linearmente indipendenti.
:::

::: proof
Se $A\mathbf{x} = \mathbf{0}$, allora $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$. Se $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$, allora
$$ 0 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x})^{\mathsf T}(A\mathbf{x}) = \lVert A\mathbf{x} \rVert^2 , $$
quindi $A\mathbf{x} = \mathbf{0}$. Quindi $N(A^{\mathsf T}A) = N(A)$, come nella @prop:orth-gram-invertible. Entrambe le matrici hanno $n$ colonne, quindi per il @thm:rank-nullity i loro ranghi sono $n$ meno la stessa nullità. La matrice quadrata $A^{\mathsf T}A$ è invertibile esattamente quando il suo spazio nullo è $\{\mathbf{0}\}$, cioè quando $N(A) = \{\mathbf{0}\}$, e per la @prop:independence-test questo dice che le colonne di $A$ sono indipendenti.
:::

::: theorem thm:least-squares-unique (L'insieme delle soluzioni ai minimi quadrati)
Sia $A$ una matrice $m \times n$ e $\mathbf{b}$ un vettore di $\mathbb{R}^m$. Le equazioni normali hanno sempre una soluzione. Se $\hat{\mathbf{x}}$ è una soluzione, l'insieme di tutte le soluzioni ai minimi quadrati è $\hat{\mathbf{x}} + N(A)$. Se le colonne di $A$ sono indipendenti, la soluzione ai minimi quadrati è unica:
$$ \hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}, \qquad A\hat{\mathbf{x}} = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b} = \mathbf{p} . $$
:::

::: proof
Per la @prop:lsq-projection esiste una soluzione ai minimi quadrati, e per il @thm:normal-equations soddisfa le equazioni normali. Ora sia $\hat{\mathbf{x}}$ una soluzione. Un vettore $\mathbf{x}$ è un'altra soluzione esattamente quando $A^{\mathsf T}A(\mathbf{x} - \hat{\mathbf{x}}) = \mathbf{0}$, cioè quando $\mathbf{x} - \hat{\mathbf{x}}$ appartiene a $N(A^{\mathsf T}A) = N(A)$ per il @thm:ata-invertible. Se le colonne sono indipendenti, $N(A) = \{\mathbf{0}\}$ e $A^{\mathsf T}A$ è invertibile, e questo dà la formula. L'ultima uguaglianza è l'@eq:orth-projection-matrix.
:::

La matrice $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ è la matrice di proiezione della @prop:orth-projection-matrix. Il teorema dice che l'approssimazione ai minimi quadrati $A\hat{\mathbf{x}}$ è $P\mathbf{b}$, e che il residuo è $(I - P)\mathbf{b}$.

::: example ex:lsq-normal-dependent (Colonne dipendenti)
Nell'@ex:lsq-not-unique le colonne sono $(1, 1)$ e $(1, 1)$ e $\mathbf{b} = (1, 3)$. Le equazioni normali sono
$$ \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}\mathbf{x} = \begin{bmatrix} 4 \\ 4 \end{bmatrix} , $$
e le loro soluzioni sono $(2, 0) + s(-1, 1)$ per ogni $s$. Lo spazio nullo $N(A)$ è la retta per $(-1, 1)$, come dice il teorema. Tra queste soluzioni, la più corta è $(1, 1)$, poiché è ortogonale a $(-1, 1)$. Il Capitolo 13 trova questa soluzione più corta per ogni $A$ con la decomposizione ai valori singolari.
:::

::: example ex:lsq-through-origin (Una retta per l'origine)
Cerchiamo la retta $y = d\,t$ migliore per i punti $(t_1, y_1), \dots, (t_m, y_m)$, con i $t_i$ non tutti uguali a $0$. Qui $A$ è la colonna singola $\mathbf{t} = (t_1, \dots, t_m)$, e l'equazione normale è il sistema $1 \times 1$ $(\mathbf{t} \cdot \mathbf{t})\,d = \mathbf{t} \cdot \mathbf{y}$. Quindi
$$ \hat d = \frac{\mathbf{t} \cdot \mathbf{y}}{\mathbf{t} \cdot \mathbf{t}} = \frac{t_1 y_1 + \dots + t_m y_m}{t_1^2 + \dots + t_m^2} , $$
il coefficiente della proiezione di $\mathbf{y}$ sulla retta per $\mathbf{t}$. Per i quattro punti dell'@eq:lsq-four-points, $\hat d = 18/14 = 9/7$.
:::

## Il volume di un parallelepipedo

La matrice $A^{\mathsf T}A$ contiene i prodotti scalari $\mathbf{a}_i \cdot \mathbf{a}_j$ delle colonne, quindi conosce le loro lunghezze e i loro angoli. Conosce anche il volume del parallelepipedo che generano. Nel Capitolo 7, $|\det A|$ misurava il volume generato da $n$ vettori di $\mathbb{R}^n$ (@thm:det-volume). Per $n$ vettori in $\mathbb{R}^m$ con $m > n$ non c'è una matrice quadrata, ma $A^{\mathsf T}A$ lo è.

Il volume $n$-dimensionale del parallelepipedo con spigoli $\mathbf{a}_1, \dots, \mathbf{a}_n$ è base per altezza, più volte di seguito. Il suo volume 1-dimensionale è la lunghezza $\lVert \mathbf{a}_1 \rVert$. Ogni nuovo spigolo $\mathbf{a}_k$ moltiplica il volume per la sua altezza, cioè la lunghezza della parte $\mathbf{v}_k$ di $\mathbf{a}_k$ ortogonale ad $\mathbf{a}_1, \dots, \mathbf{a}_{k-1}$. Nel processo di Gram-Schmidt queste lunghezze sono gli elementi diagonali $r_{kk} = \lVert \mathbf{v}_k \rVert$ di $R$ (@thm:gram-schmidt). Quindi il volume è $r_{11} r_{22} \cdots r_{nn}$.

::: proposition prop:lsq-gram-determinant (Volume da $A^{\mathsf T}A$)
Sia $A$ una matrice $m \times n$ con colonne indipendenti $\mathbf{a}_1, \dots, \mathbf{a}_n$. Allora $\det(A^{\mathsf T}A) > 0$, e $\sqrt{\det(A^{\mathsf T}A)}$ è il volume $n$-dimensionale $r_{11} \cdots r_{nn}$ del parallelepipedo con spigoli $\mathbf{a}_1, \dots, \mathbf{a}_n$. Quando $m = n$ è $|\det A|$.
:::

::: proof
Scriviamo $A = QR$ come nel @thm:qr. Le colonne di $Q$ sono ortonormali, quindi $Q^{\mathsf T}Q = I$ e
$$ A^{\mathsf T}A = R^{\mathsf T}Q^{\mathsf T}QR = R^{\mathsf T}R . $$
Per il @thm:det-product e la @prop:det-transpose, $\det(A^{\mathsf T}A) = (\det R)^2$. La matrice $R$ è triangolare superiore, quindi $\det R = r_{11} \cdots r_{nn} > 0$. Quando $m = n$, $\det(A^{\mathsf T}A) = \det(A^{\mathsf T})\det A = (\det A)^2$.
:::

Per due vettori il determinante è $\lVert \mathbf{a}_1 \rVert^2 \lVert \mathbf{a}_2 \rVert^2 - (\mathbf{a}_1 \cdot \mathbf{a}_2)^2 = \lVert \mathbf{a}_1 \rVert^2 \lVert \mathbf{a}_2 \rVert^2 \sin^2\theta$, il quadrato della base $\lVert \mathbf{a}_1 \rVert$ per l'altezza $\lVert \mathbf{a}_2 \rVert \sin\theta$.

::: example ex:lsq-area (L'area nel piano dell'inizio)
Per le colonne $(1, 1, 0)$ e $(0, 1, 1)$, $\det(A^{\mathsf T}A) = 2 \cdot 2 - 1 \cdot 1 = 3$. Quindi il parallelogramma che generano ha area $\sqrt3$. Il prodotto vettoriale del Capitolo 1 lo conferma: $(1, 1, 0) \times (0, 1, 1) = (1, -1, 1)$ ha lunghezza $\sqrt3$. Il prodotto vettoriale funziona solo in $\mathbb{R}^3$, ma $\sqrt{\det(A^{\mathsf T}A)}$ funziona in ogni $\mathbb{R}^m$.
:::

::: pitfall pit:lsq-no-inverse
Non scrivere $(A^{\mathsf T}A)^{-1} = A^{-1}(A^{\mathsf T})^{-1}$ quando $A$ non è quadrata. Una matrice non quadrata non ha inversa, e la regola $(BC)^{-1} = C^{-1}B^{-1}$ richiede fattori quadrati invertibili. Se la applichi comunque, ottieni $\hat{\mathbf{x}} = A^{-1}\mathbf{b}$, che non significa nulla. Quando $A$ è quadrata e invertibile la regola vale, e allora $\hat{\mathbf{x}} = A^{-1}\mathbf{b}$ è la soluzione ordinaria con residuo $\mathbf{0}$.
:::

::: pitfall pit:lsq-normal-accuracy
Le equazioni normali sono corrette in aritmetica esatta, ma un computer che forma $A^{\mathsf T}A$ può perdere metà delle sue cifre. La @sec:least-squares-qr mostra come avviene questo problema e come la fattorizzazione QR lo evita.
:::

::: check chk:normal-equations
1. Scrivi le equazioni normali per $x_1 = 1$, $x_2 = 1$, $x_1 + x_2 = 0$, e risolville.
2. Dimostra che $A^{\mathsf T}A$ è simmetrica per ogni matrice $A$.
3. Una matrice $A$ di dimensioni $5 \times 3$ ha rango 2. Qual è la dimensione dell'insieme delle soluzioni ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$?
4. Trova l'area del parallelogramma in $\mathbb{R}^4$ con spigoli $(1, 1, 1, 1)$ e $(1, 0, 0, 1)$.
:::
