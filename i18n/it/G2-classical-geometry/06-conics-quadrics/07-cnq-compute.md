---
title: Coniche al calcolatore
source: content/G2-classical-geometry/06-conics-quadrics/07-cnq-compute.md
source_hash: "a5100dcc"
translator: agent
reviewed_by: ""
---

Il pacchetto examples/G2/conic lavora con coniche i cui coefficienti sono frazioni, nell'aritmetica esatta di `math/big` di Go. Una conica è memorizzata tramite i coefficienti di $x^2$, $xy$, $y^2$, $x$, $y$ e $1$, quindi il programma dimezza i coefficienti di $xy$, $x$ e $y$ per ottenere la matrice $\hat A$ della @def:cnq-conic-matrix. Le frazioni esatte sono importanti qui: il tipo cambia quando un determinante passa per $0$, e un errore di arrotondamento può far sembrare non degenere una conica degenere.

## Il tipo di una conica

Per il @thm:cnq-affine-classification il tipo di una conica è determinato da due segnature. Il programma trova una segnatura con l'eliminazione simmetrica: rende la matrice diagonale con operazioni sulle righe, ciascuna seguita dalla stessa operazione sulle colonne, così ogni nuova matrice è congruente alla precedente. Se qualche elemento diagonale $a_{pp}$ delle righe non ancora usate non è $0$, elimina la riga e la colonna $p$ sottraendo loro multipli dalle altre, e conta il segno di $a_{pp}$. Se tutti questi elementi diagonali sono $0$ ma qualche $a_{ij} \ne 0$, prima aggiunge la riga e la colonna $j$ alla riga e alla colonna $i$. Il nuovo elemento diagonale è $a_{ii} + 2 a_{ij} + a_{jj} = 2 a_{ij} \ne 0$. Quando tutti gli elementi rimasti sono $0$, il conteggio è finito.

::: algorithm alg:cnq-classify (Tipo affine di una conica)
1. forma $A$ e $\hat A$; se $A = 0$, fermati: $q$ non è una conica
2. calcola le segnature $(n_+, n_-)$ di $A$ e $(\hat n_+, \hat n_-)$ di $\hat A$
3. se $n_- > n_+$, oppure $n_- = n_+$ e $\hat n_- > \hat n_+$, scambia $n_+$ con $n_-$ e $\hat n_+$ con $\hat n_-$; questo sostituisce $q$ con $-q$
4. restituisci il tipo che ha questa coppia di segnature nella tabella del @thm:cnq-affine-classification
:::

La funzione `Classify` del pacchetto esegue questi passi, usando la tabella del teorema per passare dalle coppie di segnature ai tipi.

## La conica per cinque punti

Come nella dimostrazione del @thm:cnq-five-points, la conica per $P_1, \dots, P_5$ è una soluzione non nulla di cinque equazioni lineari in sei incognite. Il programma porta la matrice $5 \times 6$ con righe $(x_i^2, x_i y_i, y_i^2, x_i, y_i, 1)$ in forma a scala ridotta. Se ha cinque pivot, esattamente una colonna $f$ non ha pivot. Ponendo l'incognita della colonna $f$ a $1$ si fissano le altre.

::: algorithm alg:cnq-five-points (Conica per cinque punti)
1. forma la matrice $5 \times 6$ con righe $(x_i^2, \ x_i y_i, \ y_i^2, \ x_i, \ y_i, \ 1)$
2. portala in forma a scala ridotta; se ha meno di cinque pivot, fermati: i punti stanno su più di una conica
3. sia $f$ la colonna senza pivot; poni $c_f \gets 1$ e $c_k \gets -m_{r f}$ per la colonna pivot $k$ di ogni riga $r$
4. restituisci $c_1 x^2 + c_2 xy + c_3 y^2 + c_4 x + c_5 y + c_6$
:::

```go file=examples/G2/conic/conic.go region=fivepoints
// FivePoints returns the conic through five points. It fails when the
// conditions do not fix the conic up to a factor, that is when four of the
// points lie on a line.
func FivePoints(p [5]Point) (Conic, error) {
    m := make([][]*big.Rat, 5)
    for i, v := range p {
        m[i] = []*big.Rat{mul(v.X, v.X), mul(v.X, v.Y), mul(v.Y, v.Y), v.X, v.Y, R(1, 1)}
    }
    pivots := reduce(m)
    if len(pivots) < 5 {
        return Conic{}, errors.New("the five points lie on more than one conic")
    }
    free := 5
    for k, col := range pivots {
        if col != k {
            free = k
            break
        }
    }
    // The null vector has the entry 1 at the free column and -m[r][free]
    // at the pivot column of row r.
    c := make([]*big.Rat, 6)
    for k := range c {
        c[k] = R(0, 1)
    }
    c[free] = R(1, 1)
    for r, col := range pivots {
        c[col] = new(big.Rat).Neg(m[r][free])
    }
    return Conic{c[0], c[1], c[2], c[3], c[4], c[5]}, nil
}
```

Per il @thm:cnq-five-points e l'osservazione che lo segue, per cinque punti distinti il nucleo ha dimensione $1$ esattamente quando non ce ne sono quattro su una retta. La funzione `reduce` è l'eliminazione di Gauss-Jordan in aritmetica esatta. Sui punti dell'@ex:cnq-five-points restituisce la conica $11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y$ moltiplicata per $1/11$, e `Classify` la chiama ellisse.

## Una retta e una conica

Sulla retta $P + t v$ la conica è $q(P + t v) = \alpha t^2 + 2 \beta t + \gamma$, con $\alpha = \hat v^{\mathsf T} \hat A \hat v$, $\beta = \hat P^{\mathsf T} \hat A \hat v$ e $\gamma = q(P)$, dove $\hat v = (v_1, v_2, 0)$. Questa è l'@eq:cnq-restrict per un punto $P$ che può non stare sulla conica. Se $\alpha \ne 0$, la retta incontra la conica due volte, una volta o mai a seconda che $\beta^2 - \alpha \gamma$ sia positivo, nullo o negativo. Se $\alpha = 0$, la direzione $v$ è una direzione asintotica della conica, e la retta la incontra una volta se $\beta \ne 0$. Non la incontra mai se $\beta = 0 \ne \gamma$, e vi sta interamente se $\alpha = \beta = \gamma = 0$.

La funzione `Meets` restituisce questo numero, oppure $-1$ per una retta contenuta nella conica. Una retta parallela all'asse di una parabola, o a un asintoto di un'iperbole, ha $\alpha = 0$. Una retta con $\beta^2 = \alpha \gamma$ è una retta tangente, per la @def:cnq-tangent. L'@exr:cnq-compute-five esegue i programmi su punti casuali.

::: check chk:cnq-compute
1. Calcola a mano la segnatura con il procedimento del programma, per $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, la matrice $A$ di $xy - 1$.
2. Quale tipo restituisce l'@alg:cnq-classify per $q = -x^2 - y^2 + 1$?
3. Trova $\alpha$, $\beta$, $\gamma$ per la parabola $x^2 - y$ e la retta per $(0, 1)$ con direzione $(1, 0)$. Quanti punti hanno in comune?
:::
