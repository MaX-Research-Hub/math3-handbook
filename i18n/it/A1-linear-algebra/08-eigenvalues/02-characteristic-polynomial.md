---
title: Il polinomio caratteristico
source: content/A1-linear-algebra/08-eigenvalues/02-characteristic-polynomial.md
source_hash: "9047c896"
translator: agent
reviewed_by: ""
---

Nell'@ex:eig-test abbiamo verificato un numero $\lambda$ chiedendoci se $(A - \lambda I)\mathbf{v} = \mathbf{0}$ ammette una soluzione non nulla. Il Capitolo 7 trasforma questa verifica in una sola equazione. Una matrice quadrata ha uno spazio nullo che contiene vettori non nulli esattamente quando non è invertibile, e per il @thm:det-invertible esattamente quando il suo determinante è 0. Cerchiamo quindi i numeri $\lambda$ che annullano un determinante. Per $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$,
$$ \det(\lambda I - A) = \begin{vmatrix} \lambda - 4 & -1 \\ -2 & \lambda - 3 \end{vmatrix} = (\lambda - 4)(\lambda - 3) - 2 = \lambda^2 - 7\lambda + 10 . $$
Si tratta di un polinomio in $\lambda$, che si scompone in $(\lambda - 5)(\lambda - 2)$. Le sue radici 5 e 2 sono i due autovalori che avevamo trovato per prova, e ora sappiamo che non ce ne sono altri.

## Il polinomio

::: definition def:characteristic-polynomial (Polinomio caratteristico)
Sia $A$ una matrice $n \times n$. Il **polinomio caratteristico** di $A$ è
$$ p_A(\lambda) = \det(\lambda I - A) . $$ {#eq:eig-charpoly}
L'equazione $p_A(\lambda) = 0$ è l'[equazione]{.idx} caratteristica di $A$.
:::

Molti libri usano invece $\det(A - \lambda I)$. I due polinomi differiscono per il fattore $(-1)^n$, poiché $A - \lambda I = -(\lambda I - A)$ e $\det(-M) = (-1)^n \det M$ per una matrice $M$ di ordine $n$. Quindi hanno le stesse radici. Noi usiamo $\det(\lambda I - A)$ perché il suo primo coefficiente è 1, come mostra la prossima proposizione, e perché la usa anche Mathlib.

::: theorem thm:eigenvalue-root (Gli autovalori sono radici)
Sia $A$ una matrice $n \times n$ e sia $\lambda$ un numero. Allora $\lambda$ è un autovalore di $A$ esattamente quando $p_A(\lambda) = 0$.
:::

::: proof
Per la @def:eigenvalue, $\lambda$ è un autovalore esattamente quando esiste un $\mathbf{v} \neq \mathbf{0}$ con $A\mathbf{v} = \lambda\mathbf{v}$, cioè con $(\lambda I - A)\mathbf{v} = \mathbf{0}$. Per il @thm:invertible-elementary un $\mathbf{v}$ esiste esattamente quando $\lambda I - A$ non è invertibile. Per il @thm:det-invertible ciò avviene esattamente quando $\det(\lambda I - A) = 0$.
:::

::: lean thm:eigenvalue-root
:::

La ricerca degli autovalori è quindi la ricerca delle radici di un polinomio. Un suo coefficiente è un numero che hai incontrato nell'@exr:trace-ab e nel Capitolo 6.

::: definition def:trace (Traccia)
La **traccia** di una matrice $A$ di dimensioni $n \times n$ è la somma degli elementi della sua diagonale,
$$ \operatorname{tr} A = a_{11} + a_{22} + \dots + a_{nn} . $$
:::

La traccia di $\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ è 7 e il suo determinante è 10. Questi sono i numeri in $\lambda^2 - 7\lambda + 10$. La proposizione successiva afferma che non è un caso e dice quali sono gli altri coefficienti per ogni $n$. Un [minore principale]{.idx} di $A$ di ordine $k$ è il determinante della matrice $k \times k$ $A_T$ che conserva le righe e le colonne con gli indici di un insieme $T$ di $k$ indici. Per una matrice $3 \times 3$, i minori principali di ordine 2 sono i minori $M_{11}$, $M_{22}$ e $M_{33}$ del Capitolo 7, e i minori principali di ordine 1 sono gli elementi diagonali.

::: proposition prop:eig-charpoly-coefficients (I coefficienti)
Sia $A$ una matrice $n \times n$. Allora
$$ p_A(\lambda) = \lambda^n - s_1 \lambda^{n-1} + s_2 \lambda^{n-2} - \dots + (-1)^n s_n , $$
dove $s_k$ è la somma di tutti i minori principali di $A$ di ordine $k$. In particolare $p_A$ ha grado $n$ e coefficiente direttore 1, il coefficiente di $\lambda^{n-1}$ è $-\operatorname{tr} A$ e il termine noto è $p_A(0) = (-1)^n \det A$.
:::

::: proof
Questa dimostrazione richiede un po' di lavoro. Alla prima lettura puoi verificare i casi $n = 2$ e $n = 3$ a mano e tornarci più avanti.

La colonna $j$ di $\lambda I - A$ è $\lambda\mathbf{e}_j - \mathbf{a}_j$, dove $\mathbf{a}_j$ è la colonna $j$ di $A$. Il determinante è lineare in ogni colonna, per le regole del Capitolo 7 e per la @prop:det-transpose. Spezziamo ciascuna delle $n$ colonne nelle sue due parti. Quindi $\det(\lambda I - A)$ si scrive come somma di $2^n$ determinanti, uno per ogni insieme $S$ di colonne in cui prendiamo la parte $\lambda\mathbf{e}_j$:
$$ \det(\lambda I - A) = \sum_{S} \lambda^{|S|} \det M_S , $$
dove $M_S$ ha la colonna $\mathbf{e}_j$ per $j$ in $S$ e la colonna $-\mathbf{a}_j$ per $j$ non in $S$. Sviluppiamo $\det M_S$ per cofattori (@prop:cofactor-expansion) lungo una colonna $\mathbf{e}_j$ con $j$ in $S$. Quella colonna ha un solo elemento non nullo, un 1 in riga $j$, con segno $(-1)^{j+j} = 1$. Quindi $\det M_S$ è il determinante di $M_S$ privata della riga $j$ e della colonna $j$. Nella matrice più piccola, le altre colonne $\mathbf{e}_i$ con $i$ in $S$ conservano ancora il loro 1 sulla diagonale. Ripetiamo per ogni elemento di $S$. Ciò che resta è la matrice $-A$ con solo le righe e le colonne nell'insieme $T$ di indici non in $S$, quindi $\det M_S = \det(-A_T) = (-1)^{|T|} \det A_T$. Quando $T$ è vuoto, $S$ contiene tutte le $n$ colonne, $M_S = I$ e $\det M_S = 1$. Raggruppiamo i termini per $k = |T|$, così che $|S| = n - k$:
$$ \det(\lambda I - A) = \sum_{k=0}^{n} (-1)^k \Big( \sum_{|T| = k} \det A_T \Big) \lambda^{n-k} , $$
che è la formula. Per $k = 1$, i minori principali di ordine 1 sono gli elementi diagonali, e la loro somma è $\operatorname{tr} A$. Per $k = n$, l'unico insieme è $T = \{1, \dots, n\}$, con $\det A_T = \det A$.
:::

Un polinomio di grado $n$ ha al massimo $n$ radici. Con il @thm:eigenvalue-root questo dà il primo conteggio.

::: corollary cor:eig-at-most-n (Al più $n$ autovalori)
Una matrice $n \times n$ ha al massimo $n$ autovalori distinti.
:::

Per matrici piccole la proposizione dà il polinomio con pochi minori e senza sviluppare $\det(\lambda I - A)$:
$$ \begin{aligned} n = 2: &\quad p_A(\lambda) = \lambda^2 - (\operatorname{tr} A)\lambda + \det A , \\ n = 3: &\quad p_A(\lambda) = \lambda^3 - (\operatorname{tr} A)\lambda^2 + (M_{11} + M_{22} + M_{33})\lambda - \det A . \end{aligned} $$ {#eq:eig-charpoly-small}

::: algorithm alg:charpoly-small (Polinomio caratteristico di una matrice piccola)
1. calcola $t = \operatorname{tr} A$ e $d = \det A$
2. se $n = 2$, restituisci i coefficienti $1, -t, d$
3. se $n = 3$, calcola $m = M_{11} + M_{22} + M_{33}$ e restituisci $1, -t, m, -d$
:::

In Go, per una matrice $3 \times 3$:

```go file=examples/A1/eigen/charpoly.go region=three
t := a[0][0] + a[1][1] + a[2][2]         // the trace
m := a[1][1]*a[2][2] - a[1][2]*a[2][1] + // M11
    a[0][0]*a[2][2] - a[0][2]*a[2][0] + // M22
    a[0][0]*a[1][1] - a[0][1]*a[1][0] // M33
d := a[0][0]*(a[1][1]*a[2][2]-a[1][2]*a[2][1]) -
    a[0][1]*(a[1][0]*a[2][2]-a[1][2]*a[2][0]) +
    a[0][2]*(a[1][0]*a[2][1]-a[1][1]*a[2][0]) // det A along row 1
return [4]float64{1, -t, m, -d}
```

::: example ex:eig-three-by-three (Una matrice $3 \times 3$)
Sia $B = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$. La sua traccia è 7. I minori sono $M_{11} = 3 \cdot 2 - 1 \cdot 1 = 5$, $M_{22} = 2 \cdot 2 - 0 \cdot 0 = 4$ e $M_{33} = 2 \cdot 3 - 1 \cdot 1 = 5$, con somma 14. Lungo la prima riga, $\det B = 2 \cdot 5 - 1 \cdot 2 + 0 = 8$. Quindi
$$ p_B(\lambda) = \lambda^3 - 7\lambda^2 + 14\lambda - 8 . $$
Una radice intera divide il termine noto 8. Proviamo con $\lambda = 1$: $1 - 7 + 14 - 8 = 0$. Dividiamo per $\lambda - 1$ e otteniamo $\lambda^2 - 6\lambda + 8 = (\lambda - 2)(\lambda - 4)$. Gli autovalori sono 1, 2 e 4. La @fig:charpoly-graph mostra il grafico di $p_B$ e le sue tre intersezioni con l'asse. Come controllo, $1 + 2 + 4 = 7 = \operatorname{tr} B$ e $1 \cdot 2 \cdot 4 = 8 = \det B$.
:::

::: figure fig:charpoly-graph {fig=a1-charpoly-graph width=0.7}
Il grafico di $p_B(\lambda) = \lambda^3 - 7\lambda^2 + 14\lambda - 8$ per la matrice $B$ dell'@ex:eig-three-by-three. Taglia l'asse negli autovalori 1, 2 e 4, e incontra l'asse verticale in $p_B(0) = -\det B = -8$.
:::

I controlli alla fine dell'esempio sono un fatto generale, che il @thm:trace-det-eigenvalues dimostra per ogni $n$: la somma degli autovalori è la traccia e il loro prodotto è il determinante. Per $n = 2$ puoi vederlo subito. Se $p_A(\lambda) = (\lambda - \lambda_1)(\lambda - \lambda_2) = \lambda^2 - (\lambda_1 + \lambda_2)\lambda + \lambda_1\lambda_2$, allora il confronto con l'@eq:eig-charpoly-small dà $\lambda_1 + \lambda_2 = \operatorname{tr} A$ e $\lambda_1\lambda_2 = \det A$.

## Matrici triangolari

::: proposition prop:eig-triangular (Autovalori di una matrice triangolare)
Gli autovalori di una matrice triangolare superiore o inferiore sono i suoi elementi diagonali.
:::

::: proof
Se $A$ è triangolare, lo è anche $\lambda I - A$, con elementi diagonali $\lambda - a_{ii}$. Per la @prop:triangular-det, $p_A(\lambda) = (\lambda - a_{11})(\lambda - a_{22}) \cdots (\lambda - a_{nn})$, le cui radici sono $a_{11}, \dots, a_{nn}$. Applichiamo il @thm:eigenvalue-root.
:::

Ecco perché è importante il @pit:eig-row-operations. L'eliminazione rende $A$ triangolare, e la diagonale del risultato è facile da leggere, ma è la diagonale di un'altra matrice, con altri autovalori.

## La traccia e il determinante di una matrice $2 \times 2$

Per $n = 2$ la formula risolutiva delle equazioni di secondo grado trova gli autovalori a partire da $t = \operatorname{tr} A$ e $d = \det A$, senza guardare gli altri elementi:
$$ \lambda = \frac{t \pm \sqrt{t^2 - 4d}}{2} . $$ {#eq:eig-quadratic}
Il segno di $t^2 - 4d$ divide le matrici $2 \times 2$ in tre tipi. Se $t^2 > 4d$, ci sono due autovalori reali distinti. Se $t^2 = 4d$, c'è un solo autovalore reale $t/2$, una radice doppia. Se $t^2 < 4d$, non c'è alcun autovalore reale, e la @sec:complex-eigenvalues ne trova due complessi. La @fig:trace-det-plane rappresenta ogni matrice come punto $(t, d)$ di un piano, dove la parabola $d = t^2/4$ separa i tipi.

::: figure fig:trace-det-plane {fig=a1-trace-det-plane width=0.75}
Il piano traccia-determinante. Una matrice $2 \times 2$ è il punto $(\operatorname{tr} A, \det A)$. Sotto la parabola $d = t^2/4$ gli autovalori sono reali e distinti, sulla parabola sono uguali, e sopra sono complessi. I punti sono la matrice $A$ di questo capitolo in $(7, 10)$, la proiezione $P$ in $(1, 0)$, la riflessione $R$ in $(0, -1)$, lo scorrimento $S$ in $(2, 1)$ sulla parabola e la rotazione $Q$ in $(0, 1)$.
:::

## Matrici con lo stesso polinomio

Il Capitolo 6 chiama [[similar-matrices|simili]] (@def:similar) le matrici $A$ e $P^{-1}AP$, con $P$ invertibile, e mostra che sono le matrici di un'unica applicazione lineare in due basi. Dovrebbero quindi avere gli stessi autovalori, poiché un autovettore è una proprietà dell'applicazione e non della base. Il polinomio caratteristico lo conferma e generalizza la @prop:similar-trace.

::: proposition prop:similar-charpoly (Un solo polinomio per $A$ e $P^{-1}AP$)
Sia $A$ una matrice $n \times n$ e sia $P$ una matrice $n \times n$ invertibile. Allora $P^{-1}AP$ e $A$ hanno lo stesso polinomio caratteristico. Hanno quindi lo stesso insieme di autovalori, la stessa traccia e lo stesso determinante.
:::

::: proof
Poiché $P^{-1}(\lambda I)P = \lambda I$, si ha $\lambda I - P^{-1}AP = P^{-1}(\lambda I - A)P$. Per la regola del prodotto (@thm:det-product),
$$ \det(\lambda I - P^{-1}AP) = \det P^{-1} \det(\lambda I - A) \det P = \det(\lambda I - A) , $$
perché $\det P^{-1} \det P = \det I = 1$. Gli autovalori sono le radici (@thm:eigenvalue-root), e la traccia e il determinante sono coefficienti (@prop:eig-charpoly-coefficients).
:::

Il viceversa non vale, come nel @pit:similar-invariants. L'identità $I$ e lo scorrimento $S$ hanno entrambi il polinomio $(\lambda - 1)^2$, ma $P^{-1}IP = I$ per ogni $P$, quindi nessun cambio di base trasforma $I$ in $S$.

::: remark rem:eig-no-formula (Come i programmi trovano gli autovalori)
Per $n \le 4$ esistono formule per le radici di un polinomio, e per $n \ge 5$ in generale non esistono. Il guaio comincia prima. Una piccola variazione di un coefficiente di un polinomio può spostare le sue radici di molto, quindi un programma che calcola $p_A$ e poi le sue radici perde precisione. I programmi trovano gli autovalori con iterazioni che lavorano direttamente sulla matrice, come il metodo delle potenze della @sec:power-method e l'algoritmo QR che il Capitolo 10 prepara [@trefethenbau1997, Lezione 25]. Il polinomio caratteristico è uno strumento per le dimostrazioni e per le matrici piccole, lavorate a mano.
:::

::: pitfall pit:eig-lambda-diagonal
In $\lambda I - A$ il numero $\lambda$ va solo sulla diagonale. Scrivere $\det A - \lambda$ o sottrarre $\lambda$ da ogni elemento dà un polinomio sbagliato. Per $\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$, la matrice corretta è $\begin{bmatrix} \lambda - 4 & -1 \\ -2 & \lambda - 3 \end{bmatrix}$.
:::

::: pitfall pit:eig-sum-product
Gli autovalori di $A + B$ non sono le somme degli autovalori di $A$ e $B$, e quelli di $AB$ non sono i prodotti. Sia $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ che $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ hanno come unico autovalore 0, ma la loro somma ha autovalori 1 e $-1$. Il loro prodotto $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ ha autovalori 1 e 0, mentre ogni prodotto di un autovalore della prima per un autovalore della seconda è 0.
:::

::: check chk:eig-charpoly
1. Trova il polinomio caratteristico e gli autovalori di $\begin{bmatrix} 1 & 2 \\ 3 & 2 \end{bmatrix}$.
2. Una matrice $3 \times 3$ ha autovalori 1, 1 e 3. Trova la sua traccia e il suo determinante.
3. Senza fare calcoli, trova gli autovalori di $\begin{bmatrix} 2 & 7 & 1 \\ 0 & -1 & 4 \\ 0 & 0 & 5 \end{bmatrix}$.
:::
