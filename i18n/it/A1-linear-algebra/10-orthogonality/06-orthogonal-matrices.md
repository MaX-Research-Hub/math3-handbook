---
title: Matrici ortogonali
source: content/A1-linear-algebra/10-orthogonality/06-orthogonal-matrices.md
source_hash: "756c0f43"
translator: agent
reviewed_by: ""
---

Gira un foglio di carta su un tavolo, o capovolgilo. Ogni punto conserva la propria distanza da ogni altro punto, e ogni angolo di una figura disegnata sul foglio resta invariato. In $\mathbb{R}^n$ le applicazioni lineari che conservano tutte le lunghezze sono rappresentate da matrici quadrate le cui colonne sono ortonormali. Sono le rotazioni, le riflessioni e i loro prodotti, e sono le matrici che puoi applicare a dei dati senza cambiare alcuna distanza. La loro inversa è la trasposta, quindi annullarne l'effetto non costa nulla.

## La definizione

::: definition def:orthogonal-matrix (Matrice ortogonale)
Una **matrice ortogonale** è una matrice quadrata $n \times n$ $Q$ tale che $Q^{\mathsf T}Q = I$.
:::

Per l'@eq:orth-qtq la condizione dice che le colonne di $Q$ sono ortonormali, quindi formano una base ortonormale di $\mathbb{R}^n$. Si dice «ortogonale», anche se le colonne sono qualcosa di più: sono ortonormali. Il nome è antico e lo teniamo.

::: example ex:orth-matrices (Matrici ortogonali)
1. La rotazione dell'angolo $\theta$, $\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$. Le sue colonne sono versori, e il loro prodotto scalare è $-\cos\theta\sin\theta + \sin\theta\cos\theta = 0$.
2. Ogni [[permutation-matrix|matrice di permutazione]]. Le sue colonne sono i vettori $\mathbf{e}_1, \dots, \mathbf{e}_n$ in un ordine diverso.
3. La matrice $\tfrac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix}$. Ogni colonna ha lunghezza $\sqrt{1 + 4 + 4}/3 = 1$, e i prodotti scalari tra le colonne sono $(2 + 2 - 4)/9$, $(2 - 4 + 2)/9$ e $(4 - 2 - 2)/9$, tutti uguali a 0.
4. La matrice $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ non è ortogonale. Le sue colonne sono ortogonali, ma la loro lunghezza è $\sqrt2$. Divisa per $\sqrt2$ diventa ortogonale.
5. Lo scorrimento $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ non è ortogonale, poiché $(1, 0) \cdot (1, 1) = 1$.
:::

## Le lunghezze e gli angoli si conservano

::: proposition prop:orthogonal-matrix (Le matrici ortogonali conservano le lunghezze)
Per una matrice quadrata $n \times n$ $Q$ le seguenti condizioni sono equivalenti:

1. $Q^{\mathsf T}Q = I$;
2. $QQ^{\mathsf T} = I$, cioè $Q$ è invertibile e $Q^{-1} = Q^{\mathsf T}$;
3. $\lVert Q\mathbf{x} \rVert = \lVert \mathbf{x} \rVert$ per ogni $\mathbf{x}$ in $\mathbb{R}^n$;
4. $(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x} \cdot \mathbf{y}$ per tutti gli $\mathbf{x}$, $\mathbf{y}$ in $\mathbb{R}^n$.
:::

::: proof
I punti 1 e 2 sono equivalenti per il @thm:one-sided-inverse: per le matrici quadrate, $Q^{\mathsf T}Q = I$ fa di $Q^{\mathsf T}$ l'inversa di $Q$, e allora vale anche $QQ^{\mathsf T} = I$; il viceversa si dimostra allo stesso modo, con $Q^{\mathsf T}$ al posto di $Q$.

Il punto 1 dà il punto 4 per l'@eq:transpose-dot: $(Q\mathbf{x}) \cdot (Q\mathbf{y}) = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{y} = \mathbf{x}^{\mathsf T}\mathbf{y}$. Il punto 4 con $\mathbf{y} = \mathbf{x}$ dà il punto 3.

Il punto 3 dà il punto 4 con un trucco detto [polarizzazione]{.idx}. Per la @prop:orth-pythagoras, $\mathbf{x} \cdot \mathbf{y} = \tfrac12(\lVert \mathbf{x} + \mathbf{y} \rVert^2 - \lVert \mathbf{x} \rVert^2 - \lVert \mathbf{y} \rVert^2)$, quindi il prodotto scalare è noto quando lo sono le lunghezze. Con il punto 3 e $Q\mathbf{x} + Q\mathbf{y} = Q(\mathbf{x} + \mathbf{y})$,
$$ (Q\mathbf{x}) \cdot (Q\mathbf{y}) = \tfrac12\left(\lVert Q(\mathbf{x} + \mathbf{y}) \rVert^2 - \lVert Q\mathbf{x} \rVert^2 - \lVert Q\mathbf{y} \rVert^2\right) = \tfrac12\left(\lVert \mathbf{x} + \mathbf{y} \rVert^2 - \lVert \mathbf{x} \rVert^2 - \lVert \mathbf{y} \rVert^2\right) = \mathbf{x} \cdot \mathbf{y} . $$
Il punto 4 dà il punto 1: l'elemento $(i, j)$ di $Q^{\mathsf T}Q$ è $(Q\mathbf{e}_i) \cdot (Q\mathbf{e}_j) = \mathbf{e}_i \cdot \mathbf{e}_j$, che vale 1 per $i = j$ e 0 altrimenti.
:::

Per il punto 4, una matrice ortogonale conserva anche gli angoli, poiché il coseno di un angolo è il quoziente di un prodotto scalare per delle lunghezze. Per il punto 2, le righe di una matrice ortogonale sono anch'esse ortonormali. Dagli elementi non è facile vederlo: nell'esempio $3 \times 3$ qui sopra le righe coincidono con le colonne, ma per una rotazione di $30^\circ$ le righe e le colonne sono diverse, ed entrambe sono ortonormali.

::: proposition prop:orth-matrix-group (Prodotti, inverse e determinanti)
Siano $Q$, $Q_1$ e $Q_2$ matrici ortogonali $n \times n$. Allora $Q_1Q_2$ e $Q^{-1} = Q^{\mathsf T}$ sono ortogonali, e $\det Q = 1$ oppure $\det Q = -1$.
:::

::: proof
$(Q_1Q_2)^{\mathsf T}(Q_1Q_2) = Q_2^{\mathsf T}Q_1^{\mathsf T}Q_1Q_2 = Q_2^{\mathsf T}Q_2 = I$, per la @prop:transpose-product. Per l'inversa, $(Q^{\mathsf T})^{\mathsf T}Q^{\mathsf T} = QQ^{\mathsf T} = I$ per il punto 2 della @prop:orthogonal-matrix. Per il determinante, il @thm:det-product e la @prop:det-transpose danno $1 = \det I = \det(Q^{\mathsf T}Q) = \det Q^{\mathsf T} \det Q = (\det Q)^2$.
:::

::: lean prop:orth-matrix-group
:::

Nel Capitolo 7 abbiamo interpretato $|\det A|$ come il fattore per cui $A$ moltiplica i volumi. Una matrice ortogonale conserva le lunghezze e gli angoli, quindi manda il cubo unitario in un cubo uguale, e il fattore è 1. Il segno dice se $Q$ conserva l'orientamento ($\det Q = 1$) o la inverte ($\det Q = -1$).

## Il piano

Nel piano ce ne sono di due tipi, e la @fig:orthogonal-maps ne mostra uno per tipo.

::: proposition prop:orth-two-by-two (Matrici ortogonali di dimensione 2)
Ogni matrice ortogonale $2 \times 2$ è una di queste due:
$$ \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \ (\det = 1), \qquad \begin{bmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{bmatrix} \ (\det = -1) $$
per un opportuno angolo $\theta$. La prima è la rotazione di angolo $\theta$. La seconda è la riflessione rispetto alla retta passante per l'origine con angolo $\theta/2$.
:::

::: proof
La prima colonna è un versore, quindi è $(\cos\theta, \sin\theta)$ per un certo $\theta$. La seconda colonna è un versore ortogonale alla prima. I vettori ortogonali a $(\cos\theta, \sin\theta)$ formano una retta per il @thm:complement, la retta passante per $(-\sin\theta, \cos\theta)$, e i due versori su di essa sono $\pm(-\sin\theta, \cos\theta)$. Questi danno le due matrici, con determinanti $\cos^2\theta + \sin^2\theta = 1$ e $-\cos^2\theta - \sin^2\theta = -1$.

Per la seconda matrice $F$, siano $\mathbf{u} = (\cos\frac\theta2, \sin\frac\theta2)$ e $\mathbf{u}' = (-\sin\frac\theta2, \cos\frac\theta2)$. Le formule per il coseno e il seno di $\theta - \frac\theta2$ danno $F\mathbf{u} = \mathbf{u}$ e $F\mathbf{u}' = -\mathbf{u}'$. Quindi $F$ lascia ferma la retta di $\mathbf{u}$ e capovolge la retta ortogonale: è la riflessione rispetto alla retta di $\mathbf{u}$.
:::

::: figure fig:orthogonal-maps {fig=a1-orthogonal-maps width=0.95}
I due tipi di matrici ortogonali di dimensione 2. (a) La rotazione di $60^\circ$ ha determinante 1, e la bandierina ruotata guarda dalla stessa parte. (b) La riflessione rispetto alla retta tratteggiata a $30^\circ$, con $\theta = 60^\circ$ nella @prop:orth-two-by-two, ha determinante $-1$, e la bandierina guarda dall'altra parte.
:::

In $\mathbb{R}^3$ una matrice ortogonale con determinante 1 è una rotazione attorno a un asse. L'asse è una retta di vettori tali che $Q\mathbf{v} = \mathbf{v}$, gli autovettori con autovalore 1 nel linguaggio del Capitolo 8. Ogni matrice ortogonale di dimensione $n$ è un prodotto di al massimo $n$ riflessioni; l'@exr:orth-cartan-dieudonne chiede di dimostrarlo con le riflessioni della sezione successiva.

::: example ex:orth-symmetric-reflection (Una matrice ortogonale simmetrica)
Sia $Q = \tfrac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix}$, la matrice dell'@ex:orth-matrices. È simmetrica, quindi $Q^{\mathsf T}Q = Q^2 = I$: applicarla due volte dà l'identità, come fa una riflessione. Infatti, con $\mathbf{u} = (1, -1, -1)/\sqrt3$,
$$ \mathbf{u}\mathbf{u}^{\mathsf T} = \frac13\begin{bmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ -1 & 1 & 1 \end{bmatrix}, \qquad I - 2\mathbf{u}\mathbf{u}^{\mathsf T} = \frac13\begin{bmatrix} 1 & 2 & 2 \\ 2 & 1 & -2 \\ 2 & -2 & 1 \end{bmatrix} = Q . $$
La matrice $\mathbf{u}\mathbf{u}^{\mathsf T}$ è la proiezione sulla retta di $\mathbf{u}$ per l'@eq:orth-line-matrix. Quindi $Q\mathbf{x} = \mathbf{x} - 2(\mathbf{u} \cdot \mathbf{x})\mathbf{u}$ sottrae due volte la parte di $\mathbf{x}$ lungo $\mathbf{u}$: è la riflessione rispetto al piano $\mathbf{u}^{\perp}$, cioè il piano $x - y - z = 0$. Per $\mathbf{x} = (1, 1, 1)$, si ha $Q\mathbf{x} = \tfrac13(5, 1, 1)$. Controlla la lunghezza: $\lVert \mathbf{x} \rVert^2 = 3$ e $\lVert Q\mathbf{x} \rVert^2 = (25 + 1 + 1)/9 = 3$. Controlla il determinante: con i cofattori lungo la prima riga, $27\det Q = 1(1 - 4) - 2(2 + 4) + 2(-4 - 2) = -27$, quindi $\det Q = -1$, come per ogni riflessione.
:::

::: pitfall pit:orth-columns-orthonormal
«Colonne ortogonali» non basta. La matrice $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ ha colonne ortogonali ma $Q^{\mathsf T}Q = 2I$, e raddoppia l'area e moltiplica le lunghezze per $\sqrt2$. Dividi prima ogni colonna per la sua lunghezza.
:::

::: pitfall pit:orth-det-not-enough
Un determinante $\pm1$ non rende una matrice ortogonale. Lo scorrimento $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ha determinante 1 e conserva le aree, ma trasforma $(0, 1)$ in $(1, 1)$, che ha lunghezza $\sqrt2$.
:::

::: pitfall pit:orth-tall-q
Se $Q$ è una matrice $m \times n$ con colonne ortonormali e $m > n$, allora $Q^{\mathsf T}Q = I_n$ ma $QQ^{\mathsf T} \neq I_m$. Il prodotto $QQ^{\mathsf T}$ è la matrice di proiezione su $C(Q)$, e ha rango $n < m$. Una $Q$ di questo tipo conserva comunque le lunghezze, $\lVert Q\mathbf{x} \rVert = \lVert \mathbf{x} \rVert$, ma non è una matrice ortogonale, poiché non è quadrata.
:::

::: check chk:orthogonal-matrices
1. Per quali numeri $a$ e $b$ la matrice $\begin{bmatrix} a & b \\ \tfrac35 & \tfrac45 \end{bmatrix}$ è ortogonale?
2. Sia $Q$ ortogonale. Quanto valgono $\det Q^{\mathsf T}$, $\det Q^{-1}$ e $\det Q^3$?
3. La matrice ortogonale $Q$ manda $\mathbf{x}$ in $(3, 4, 12)$. Quanto vale $\lVert \mathbf{x} \rVert$?
:::
