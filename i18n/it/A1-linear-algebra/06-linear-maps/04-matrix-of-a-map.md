---
title: La matrice di un'applicazione lineare
source: content/A1-linear-algebra/06-linear-maps/04-matrix-of-a-map.md
source_hash: "dbb5c8b6"
translator: agent
reviewed_by: ""
---

Ogni matrice definisce un'applicazione lineare. Questa sezione procede nel verso opposto: ogni applicazione lineare tra spazi di dimensione finita è rappresentata da una matrice, una volta scelta una base in ciascuno spazio. Con la matrice, una domanda sull'applicazione diventa un calcolo, e l'eliminazione può dare la risposta.

## Applicazioni da $\mathbb{R}^n$ a $\mathbb{R}^m$

L'@rem:every-linear-map ha trovato la matrice di un'applicazione lineare da $\mathbb{R}^n$ a $\mathbb{R}^m$. Riprendiamo il fatto come teorema, con l'unicità.

::: theorem thm:matrix-of-map (Ogni applicazione lineare di $\mathbb{R}^n$ è una matrice)
Sia $T \colon \mathbb{R}^n \to \mathbb{R}^m$ lineare e sia $A$ la matrice $m \times n$ con colonne $T\mathbf{e}_1, \dots, T\mathbf{e}_n$. Allora $T\mathbf{x} = A\mathbf{x}$ per ogni $\mathbf{x}$ in $\mathbb{R}^n$, e $A$ è l'unica matrice con questa proprietà.
:::

::: proof
Ogni $\mathbf{x}$ è $x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n$, quindi per l'@eq:linear-combination-map si ha $T\mathbf{x} = x_1\,T\mathbf{e}_1 + \dots + x_n\,T\mathbf{e}_n$. Questa è la combinazione delle colonne di $A$ con pesi $x_j$, cioè $A\mathbf{x}$. Se anche $T\mathbf{x} = B\mathbf{x}$ per ogni $\mathbf{x}$, allora la colonna $j$ di $B$ è $B\mathbf{e}_j = T\mathbf{e}_j$, che è la colonna $j$ di $A$. Quindi $B = A$.
:::

Chiamiamo $A$ la [matrice standard]{.idx} di $T$. Le sue colonne sono le immagini dei vettori della base canonica, come mostra la @fig:matrix-columns. Per trovarla, applica $T$ a $\mathbf{e}_1, \dots, \mathbf{e}_n$ e scrivi i risultati come colonne.

::: figure fig:matrix-columns {fig=a1-matrix-columns width=0.95}
La matrice dell'applicazione $T(x, y, z) = (x + 2y,\ -x + 3z)$ da $\mathbb{R}^3$ a $\mathbb{R}^2$. (a) La base canonica $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ del dominio. (b) Le loro immagini $T\mathbf{e}_1 = (1, -1)$, $T\mathbf{e}_2 = (2, 0)$ e $T\mathbf{e}_3 = (0, 3)$ nel piano. (c) Le immagini sono le colonne della matrice.
:::

::: example ex:standard-matrix (Matrici standard)
1. La proiezione $(x, y, z) \mapsto (x, y, 0)$ di $\mathbb{R}^3$ sul piano $z = 0$ manda $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{e}_3$ in $\mathbf{e}_1$, $\mathbf{e}_2$, $\mathbf{0}$, quindi la sua matrice ha colonne $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 0)$.
2. L'applicazione $\mathbf{x} \mapsto \mathbf{a} \cdot \mathbf{x}$ da $\mathbb{R}^n$ a $\mathbb{R}$ manda $\mathbf{e}_j$ in $a_j$. La sua matrice è la matrice $1 \times n$ $\begin{bmatrix} a_1 & \cdots & a_n \end{bmatrix}$, la riga $\mathbf{a}^{\mathsf T}$.
3. L'applicazione $\mathbf{x} \mapsto \mathbf{a} \times \mathbf{x}$ da $\mathbb{R}^3$ a sé stessa è lineare per le regole del prodotto vettoriale. Manda $\mathbf{e}_1$ in $(0, a_3, -a_2)$, $\mathbf{e}_2$ in $(-a_3, 0, a_1)$ e $\mathbf{e}_3$ in $(a_2, -a_1, 0)$. Quindi la sua matrice è
$$ \begin{bmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{bmatrix} . $$
:::

## Applicazioni tra due spazi qualsiasi

Un'applicazione lineare da $\mathcal{P}_3$ a $\mathcal{P}_2$ non agisce su colonne di numeri. Ma le coordinate della @def:coordinates trasformano ogni vettore in una colonna di numeri e con esse ogni applicazione lineare in una matrice. Sia $\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$ una base di $V$ e $\mathcal{C} = (\mathbf{w}_1, \dots, \mathbf{w}_m)$ una base di $W$.

::: definition def:matrix-of-map (Matrice di un'applicazione lineare)
Sia $T \colon V \to W$ lineare. La **matrice dell'applicazione lineare** $T$ nelle basi $\mathcal{B}$ e $\mathcal{C}$ è la matrice $m \times n$ $[T]_{\mathcal{C}\mathcal{B}}$ la cui colonna $j$ è il vettore delle coordinate $[T\mathbf{v}_j]_{\mathcal{C}}$ dell'immagine di $\mathbf{v}_j$.
:::

Quindi l'elemento $(i, j)$ di $[T]_{\mathcal{C}\mathcal{B}}$ è il coefficiente $a_{ij}$ in $T\mathbf{v}_j = a_{1j}\mathbf{w}_1 + \dots + a_{mj}\mathbf{w}_m$. La base del codominio si scrive prima e la base del dominio dopo, così che le due lettere $\mathcal{B}$ risultino vicine nella formula seguente. Per un operatore su $V$ usiamo due volte la stessa base e scriviamo $[T]_{\mathcal{B}}$ per $[T]_{\mathcal{B}\mathcal{B}}$. Per un'applicazione da $\mathbb{R}^n$ a $\mathbb{R}^m$ nelle basi canoniche, le coordinate di un vettore sono i suoi elementi e $[T]_{\mathcal{C}\mathcal{B}}$ è la matrice standard del @thm:matrix-of-map.

::: proposition prop:matrix-coordinates (La matrice agisce sulle coordinate)
Per ogni $\mathbf{v}$ in $V$,
$$ [T\mathbf{v}]_{\mathcal{C}} = [T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}]_{\mathcal{B}} . $$ {#eq:matrix-coordinates}
:::

::: proof
Sia $[\mathbf{v}]_{\mathcal{B}} = (c_1, \dots, c_n)$, quindi $\mathbf{v} = \sum c_j\mathbf{v}_j$. Per l'@eq:linear-combination-map, $T\mathbf{v} = \sum c_j\,T\mathbf{v}_j$. Le coordinate rispettano le somme e i multipli per la @prop:coordinates-linear, quindi $[T\mathbf{v}]_{\mathcal{C}} = \sum c_j\,[T\mathbf{v}_j]_{\mathcal{C}}$. Questa è la combinazione delle colonne di $[T]_{\mathcal{C}\mathcal{B}}$ con pesi $c_j$, cioè $[T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}]_{\mathcal{B}}$.
:::

Per applicare $T$, possiamo ora prendere le coordinate, moltiplicare per la matrice e leggere il risultato nella base $\mathcal{C}$. La matrice conserva tutta l'applicazione in $mn$ numeri.

::: example ex:derivative-matrix (La matrice della derivata)
Prendiamo $D \colon \mathcal{P}_3 \to \mathcal{P}_3$ nella base $\mathcal{B} = (1, x, x^2, x^3)$. Le immagini della base sono $D1 = 0$, $Dx = 1$, $Dx^2 = 2x$ e $Dx^3 = 3x^2$, con coordinate $(0, 0, 0, 0)$, $(1, 0, 0, 0)$, $(0, 2, 0, 0)$ e $(0, 0, 3, 0)$. Quindi
$$ [D]_{\mathcal{B}} = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 3 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
Per $p = 2 - x + 3x^2 + x^3$ il prodotto $[D]_{\mathcal{B}}(2, -1, 3, 1) = (-1, 6, 3, 0)$ dà $p' = -1 + 6x + 3x^2$, come mostra la @fig:derivative-matrix.
:::

::: figure fig:derivative-matrix {fig=a1-derivative-matrix width=0.95}
La derivata come matrice. (a) Il polinomio $p = 2 - x + 3x^2 + x^3$ e la sua derivata $p' = -1 + 6x + 3x^2$. (b) Lo stesso passo in coordinate: la matrice $[D]_{\mathcal{B}}$ sposta ogni coefficiente di una posizione verso l'alto e lo moltiplica per il suo esponente.
:::

La matrice di $D$ ha rango 3 e una colonna nulla, che mostra il nucleo, le costanti. La matrice dipende dalle basi. Nell'@exr:shift-polynomial trovi la matrice di $D$ in un'altra base, e nella @sec:change-of-basis vediamo come cambia la matrice.

## La composizione è il prodotto

Il Capitolo 3 ha definito il prodotto tra matrici in modo che $AB$ sia la matrice della composizione delle applicazioni. Lo stesso vale per le applicazioni lineari in basi qualsiasi.

::: theorem thm:composition-matrix (Matrice di una composizione)
Siano $T \colon V \to W$ e $S \colon W \to U$ lineari e siano $\mathcal{B}$, $\mathcal{C}$, $\mathcal{D}$ basi di $V$, $W$, $U$. Allora
$$ [S \circ T]_{\mathcal{D}\mathcal{B}} = [S]_{\mathcal{D}\mathcal{C}}\,[T]_{\mathcal{C}\mathcal{B}} . $$ {#eq:composition-matrix}
:::

::: proof
La colonna $j$ del membro di sinistra è $[S(T\mathbf{v}_j)]_{\mathcal{D}}$. Per l'@eq:matrix-coordinates applicata prima a $S$ e poi a $T$, essa vale $[S]_{\mathcal{D}\mathcal{C}}\,[T\mathbf{v}_j]_{\mathcal{C}} = [S]_{\mathcal{D}\mathcal{C}}\,[T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}_j]_{\mathcal{B}}$. Poiché $[\mathbf{v}_j]_{\mathcal{B}} = \mathbf{e}_j$, questa è la colonna $j$ del prodotto a destra.
:::

Le basi interne coincidono: $\mathcal{C}$ è la base del codominio di $T$ e la base del dominio di $S$. Nell'@eq:composition-matrix le due lettere $\mathcal{C}$ si incontrano in mezzo, come le dimensioni interne $n$ si incontrano in un prodotto $m \times n$ per $n \times p$.

::: example ex:derivative-integral (Derivata e integrale)
Prendiamo $J \colon \mathcal{P}_2 \to \mathcal{P}_3$ e $D \colon \mathcal{P}_3 \to \mathcal{P}_2$ nelle basi monomiali. Poiché $J1 = x$, $Jx = x^2/2$ e $Jx^2 = x^3/3$,
$$ [J] = \begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & \tfrac12 & 0 \\ 0 & 0 & \tfrac13 \end{bmatrix}, \qquad [D] = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 3 \end{bmatrix} . $$
Il prodotto $[D][J]$ è l'identità $3 \times 3$, quindi $DJ = I$ su $\mathcal{P}_2$. Il prodotto $[J][D]$ è la matrice $4 \times 4$ con diagonale $0, 1, 1, 1$, quindi $JD$ non è l'identità: manda $p$ in $p - p(0)$. Le due matrici sono inverse una dell'altra da un solo lato, cosa che il @thm:one-sided-inverse consente solo per matrici non quadrate.
:::

## Calcolare la matrice

Per applicazioni da $\mathbb{R}^n$ a $\mathbb{R}^m$ con basi diverse, le coordinate si ottengono da un sistema lineare. Scriviamo la base $\mathcal{C}$ come colonne di una matrice $C$ di dimensioni $m \times m$. Per l'@eq:coordinates-inverse, il vettore delle coordinate $\mathbf{y} = [T\mathbf{v}_j]_{\mathcal{C}}$ risolve $C\mathbf{y} = T\mathbf{v}_j$. Tutti gli $n$ sistemi hanno la stessa matrice $C$, quindi una sola eliminazione li risolve insieme.

::: algorithm alg:matrix-of-map (Matrice di un'applicazione lineare)
1. calcola le immagini $T\mathbf{v}_1, \dots, T\mathbf{v}_n$ della base $\mathcal{B}$
2. scrivi la matrice $m \times (m + n)$ $[\,C \mid T\mathbf{v}_1 \cdots T\mathbf{v}_n\,]$
3. riducila con l'eliminazione di Gauss-Jordan a $[\,I \mid M\,]$
4. se manca un pivot, fermati: le colonne di $C$ non sono una base
5. restituisci $M = [T]_{\mathcal{C}\mathcal{B}}$
:::

Il passo 3 funziona perché le operazioni per righe non cambiano le soluzioni di un sistema. Sia $\mathbf{m}_j$ la colonna $j$ di $M$. Le righe di $[\,I \mid M\,]$ dicono che $\mathbf{m}_j$ risolve $I\mathbf{y} = \mathbf{m}_j$, quindi risolve anche $C\mathbf{y} = T\mathbf{v}_j$. Questo è il metodo della @sec:inverses per $C^{-1}$, con le immagini al posto di $I$, e restituisce $M = C^{-1}\,[\,T\mathbf{v}_1 \cdots T\mathbf{v}_n\,]$. Con le basi canoniche non c'è nulla da risolvere. In Go, la matrice standard è un ciclo sui versori:

```go file=examples/A1/mat/ofmap.go region=standard
// MatrixOf returns the m by n matrix of a linear map t of R^n to R^m.
// Its column j is the image t(e_j) of the standard basis vector e_j.
func MatrixOf(t func(Vec) Vec, n, m int) (Matrix, error) {
    a := Zero(m, n)
    for j := 0; j < n; j++ {
        e := make(Vec, n)
        e[j] = 1
        col := t(e)
        if len(col) != m {
            return nil, ErrSize
        }
        for i := 0; i < m; i++ {
            a[i][j] = col[i]
        }
    }
    return a, nil
}
```

Per basi diverse, la funzione `MatrixIn` prende la base $\mathcal{C}$ come colonne di `c` e le immagini come colonne di `images`. Esegue la riduzione del passo 3 con lo pivoting parziale della @sec:lu:

```go file=examples/A1/mat/ofmap.go region=bases
// MatrixIn returns the matrix of a linear map in two bases. The columns of
// c are the basis C of the target R^m, and the columns of images are the
// images T b_1, ..., T b_n of the basis B. Column j of the result holds the
// coordinates of T b_j in C: it solves C y = T b_j. The function reduces
// [C | images] to [I | M] and returns M.
func MatrixIn(c, images Matrix) (Matrix, error) {
    m, n := len(c), cols(images)
    if cols(c) != m || len(images) != m {
        return nil, ErrShape
    }
    w := Zero(m, m+n) // the augmented matrix [C | images]
    for i := 0; i < m; i++ {
        copy(w[i], c[i])
        copy(w[i][m:], images[i])
    }
    for k := 0; k < m; k++ {
        p := k // the row with the largest entry in column k
        for i := k + 1; i < m; i++ {
            if math.Abs(w[i][k]) > math.Abs(w[p][k]) {
                p = i
            }
        }
        if math.Abs(w[p][k]) < 1e-12 {
            return nil, ErrBasis // no pivot: the columns of c are dependent
        }
        w[k], w[p] = w[p], w[k]
        pivot := w[k][k]
        for j := k; j < m+n; j++ {
            w[k][j] /= pivot
        }
        for i := 0; i < m; i++ {
            if i != k && w[i][k] != 0 {
                f := w[i][k]
                for j := k; j < m+n; j++ {
                    w[i][j] -= f * w[k][j]
                }
            }
        }
    }
    out := Zero(m, n)
    for i := 0; i < m; i++ {
        copy(out[i], w[i][m:])
    }
    return out, nil
}
```

::: example ex:matrix-in-bases (Una matrice in basi diverse)
Prendiamo l'applicazione $T(x, y, z) = (x + 2y,\ -x + 3z)$ della @fig:matrix-columns, la base canonica di $\mathbb{R}^3$ e la base $\mathcal{C} = ((1, 1), (1, -1))$ di $\mathbb{R}^2$. Le immagini sono $(1, -1)$, $(2, 0)$ e $(0, 3)$, e una riduzione dà
$$ \left[\begin{array}{cc|ccc} 1 & 1 & 1 & 2 & 0 \\ 1 & -1 & -1 & 0 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{cc|ccc} 1 & 0 & 0 & 1 & \tfrac32 \\ 0 & 1 & 1 & 1 & -\tfrac32 \end{array}\right] . $$
Quindi $[T]_{\mathcal{C}\mathcal{E}} = \begin{bmatrix} 0 & 1 & \tfrac32 \\ 1 & 1 & -\tfrac32 \end{bmatrix}$. Come verifica, $T\mathbf{e}_3 = (0, 3) = \tfrac32(1, 1) - \tfrac32(1, -1)$.
:::

Il passo 3 costa circa $m^2(m + n)$ operazioni, come per l'inversa. La tolleranza $10^{-12}$ nel codice Go tratta un pivot minuscolo come zero, che è la scelta usuale per i numeri in virgola mobile.

::: pitfall pit:columns-are-coordinates
Le colonne di $[T]_{\mathcal{C}\mathcal{B}}$ sono le coordinate delle immagini $T\mathbf{v}_j$ in $\mathcal{C}$, non le immagini stesse. Solo per la base canonica di $\mathbb{R}^m$ le due cose coincidono. Nell'@ex:matrix-in-bases l'immagine $T\mathbf{e}_1 = (1, -1)$ compare come colonna $(0, 1)$.
:::

::: pitfall pit:basis-order
Una base è una lista e il suo ordine conta. Se scambiamo due vettori di $\mathcal{B}$, due colonne della matrice cambiano posto. Se scambiamo due vettori di $\mathcal{C}$, due righe cambiano posto.
:::

La libreria Lean di questo libro definisce la matrice standard `matrixOf T` dalle sue colonne $T\mathbf{e}_j$ e dimostra il @thm:matrix-of-map. Dimostra anche che `matrixOf` coincide con `LinearMap.toMatrix'` di Mathlib. La matrice in due basi è `matrixIn`, e coincide con `LinearMap.toMatrix` di Mathlib. Con questi ponti, la @prop:matrix-coordinates e il @thm:composition-matrix seguono dai teoremi di Mathlib su `toMatrix`.

::: lean thm:matrix-of-map
:::

::: check chk:matrix-of-a-map
1. Trova la matrice standard della riflessione $(x, y) \mapsto (y, x)$ e dell'applicazione $(x, y, z) \mapsto (z, x)$.
2. Trova la matrice di $T(a + bx + cx^2) = (a + b,\ b + 2c)$ dell'@ex:map-from-basis nella base $1, x, x^2$ e nella base canonica di $\mathbb{R}^2$.
3. Trova la matrice di $D \colon \mathcal{P}_2 \to \mathcal{P}_2$ nella base $1, x, x^2$ e usala per calcolare $D(4 - 2x + 5x^2)$.
:::
