---
title: Calcolo per eliminazione
source: content/A1-linear-algebra/07-determinants/03-by-elimination.md
source_hash: "fc64b9c9"
translator: agent
reviewed_by: ""
---

La dimostrazione del @thm:det-unique calcola un determinante con operazioni per righe. Non serve la forma a scala ridotta. Basta una forma a scala, perché il determinante di una matrice triangolare è il prodotto degli elementi diagonali.

::: proposition prop:triangular-det (Matrici triangolari)
Se $A$ è triangolare superiore o triangolare inferiore, allora $\det A = a_{11} a_{22} \cdots a_{nn}$.
:::

::: proof
Sia $A$ triangolare superiore. Supponiamo anzitutto che nessun elemento diagonale sia 0. Sottraiamo multipli della riga $n$ dalle righe superiori per annullare la colonna $n$ sopra la diagonale. Poi usiamo la riga $n - 1$ per annullare la colonna $n - 1$ sopra la diagonale, e così via fino alla riga 2. Queste operazioni non alterano il determinante (@prop:axiom-consequences) e non alterano la diagonale, poiché la riga $k$ ha zeri a sinistra di $a_{kk}$. Il risultato è la matrice diagonale con $a_{11}, \dots, a_{nn}$ sulla diagonale. Per la regola 1, raccogliamo il fattore $a_{kk}$ da ciascuna riga $k$, e ciò che resta è $\det I = 1$.

Ora sia $k$ l'ultima posizione con $a_{kk} = 0$. La riga $k$ ha zeri nelle colonne da $1$ a $k$. Le righe sottostanti hanno elementi diagonali non nulli, e come sopra annullano gli elementi della riga $k$ nelle colonne $k + 1, \dots, n$, una colonna alla volta da sinistra, senza cambiare il determinante. La riga $k$ diventa nulla, e $\det A = 0$, che è il prodotto degli elementi diagonali. Per una matrice triangolare inferiore, lo stesso ragionamento vale con le righe soprastanti al posto di quelle sottostanti.
:::

Quindi $\det \begin{bmatrix} 2 & 7 & -1 \\ 0 & 3 & 5 \\ 0 & 0 & 4 \end{bmatrix} = 2 \cdot 3 \cdot 4 = 24$, e gli elementi sopra la diagonale non entrano in gioco. In particolare il determinante di una matrice diagonale è il prodotto degli elementi diagonali, e le matrici elementari del Capitolo 3 soddisfano
$$ \det P_{ij} = -1, \qquad \det D_i(c) = c, \qquad \det E_{ij}(c) = 1 . $$ {#eq:det-elementary}
La prima è la parte 2 della @prop:axiom-consequences applicata a $I$; le altre due sono triangolari.

## Il prodotto dei pivot

L'eliminazione trasforma una matrice quadrata in una matrice triangolare superiore $U$ mediante scambi di righe e addizioni di multipli di righe. Ogni scambio cambia il segno, e le addizioni non cambiano nulla. Quindi il determinante di $A$ è il determinante di $U$ a meno di un segno.

::: theorem thm:det-elimination (Determinanti per eliminazione)
Alcune operazioni per righe trasformino la matrice $A$ di tipo $n \times n$ in una matrice triangolare superiore $U$. Supponiamo che le operazioni comprendano $s$ scambi di righe e moltiplicazioni di righe per i numeri non nulli $c_1, \dots, c_k$, e che le altre operazioni siano addizioni di multipli di righe. Allora
$$ \det A = \frac{(-1)^s}{c_1 c_2 \cdots c_k}\, u_{11} u_{22} \cdots u_{nn} . $$
In particolare, se l'eliminazione usa solo scambi e addizioni, allora $\det A$ è $(-1)^s$ volte il prodotto degli elementi diagonali di $U$.
:::

::: proof
Per la @prop:axiom-consequences e la regola 1, ogni scambio moltiplica il determinante per $-1$, ogni operazione $R_i \to c_jR_i$ lo moltiplica per $c_j$, e ogni addizione lo moltiplica per 1. Quindi $\det U = (-1)^s c_1 \cdots c_k \det A$. Dividiamo per $(-1)^s c_1 \cdots c_k \neq 0$ e usiamo la @prop:triangular-det per $\det U$.
:::

::: lean thm:det-elimination
:::

Se $A$ è invertibile, gli elementi diagonali di $U$ sono gli $n$ [[pivot|pivot]], e il teorema dice che il determinante è il prodotto dei pivot, con il segno $(-1)^s$. Se $A$ non è invertibile, almeno un elemento diagonale di $U$ è 0 e $\det A = 0$.

::: example ex:det-elimination (Eliminazione senza scambi)
Sia $A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & -6 & 0 \\ -2 & 7 & 2 \end{bmatrix}$. I passi $R_2 \to R_2 - 2R_1$ e $R_3 \to R_3 + R_1$ danno le righe $(0, -8, -2)$ e $(0, 8, 3)$. Poi $R_3 \to R_3 + R_2$ dà $(0, 0, 1)$. I pivot sono $2$, $-8$ e $1$, e
$$ \det A = 2 \cdot (-8) \cdot 1 = -16 . $$
:::

::: example ex:det-exchange (Eliminazione con uno scambio)
Sia $A = \begin{bmatrix} 0 & 2 & 1 \\ 1 & 1 & 1 \\ 2 & 0 & 3 \end{bmatrix}$. L'elemento $(1, 1)$ è 0, quindi scambia le righe 1 e 2. Poi $R_3 \to R_3 - 2R_1$ dà $(0, -2, 1)$ e $R_3 \to R_3 + R_2$ dà $(0, 0, 2)$. La diagonale è $1, 2, 2$ e uno scambio dà il segno $-1$: $\det A = -4$.
:::

La matrice delle seconde differenze $K_n$ della @sec:lu ha i pivot $2, \tfrac32, \tfrac43, \dots, \tfrac{n+1}{n}$ e non richiede scambi. Nel prodotto quasi tutto si semplifica:
$$ \det K_n = \frac{2}{1} \cdot \frac{3}{2} \cdot \frac{4}{3} \cdots \frac{n+1}{n} = n + 1 . $$ {#eq:det-second-difference}
È il numero trovato nell'@exr:second-difference-lu del Capitolo 3.

## L'eliminazione come cambiamento di forma

Ogni addizione di un multiplo di una riga è uno scorrimento del parallelepipedo costruito sulle righe. Conserva il volume e sposta un lato lungo una retta parallela a un altro lato. Un'eliminazione completa, prima verso il basso e poi verso l'alto, trasforma il parallelepipedo in una scatola con i lati sugli assi, lunghi quanto i pivot. La @fig:elimination-volume mostra i due passi per una matrice $2 \times 2$.

::: figure fig:elimination-volume {fig=a1-elimination-volume width=1.0}
L'eliminazione come due scorrimenti, per le righe $(2, 1)$ e $(1, 3)$ di una matrice con determinante 5. (a) Il parallelogramma sulle righe. (b) Dopo $R_2 \to R_2 - \tfrac12 R_1$ il secondo lato è $(0, \tfrac52)$ e il vertice si è spostato lungo una retta parallela al primo lato. (c) Dopo $R_1 \to R_1 - \tfrac25 R_2$ il primo lato è $(2, 0)$. Il rettangolo ha lati $2$ e $\tfrac52$, i pivot, e area $5$ a ogni passo.
:::

## Il metodo e il suo costo

::: algorithm alg:det-elimination (Determinante per eliminazione)
1. Poni $U = A$ e $d = 1$
2. per $k = 1, 2, \dots, n$
3. | scegli la riga $p \ge k$ con il valore massimo di $|u_{pk}|$
4. | se $u_{pk} = 0$, restituisci $0$
5. | se $p \neq k$, scambia le righe $p$ e $k$ di $U$ e poni $d = -d$
6. | poni $d = d \cdot u_{kk}$
7. | per $i = k + 1, \dots, n$, poni $R_i \to R_i - (u_{ik}/u_{kk}) R_k$ in $U$
8. restituisci $d$
:::

Il passo 3 è il pivoting parziale della @sec:lu: sceglie l'elemento più grande come pivot per mantenere piccoli gli errori di arrotondamento. In Go, con gli stessi passi:

```go file=examples/A1/det/det.go region=pivots
n := len(a)
u := clone(a)
d := 1.0
for k := 0; k < n; k++ {
    p := k // the row with the largest entry in column k
    for i := k + 1; i < n; i++ {
        if math.Abs(u[i][k]) > math.Abs(u[p][k]) {
            p = i
        }
    }
    if u[p][k] == 0 {
        return 0 // no pivot in column k: the matrix is singular
    }
    if p != k {
        u[k], u[p] = u[p], u[k] // a row exchange changes the sign
        d = -d
    }
    d *= u[k][k] // the pivot is a factor of det A
    for i := k + 1; i < n; i++ {
        f := u[i][k] / u[k][k]
        for j := k + 1; j < n; j++ {
            u[i][j] -= f * u[k][j] // adding a multiple of a row changes nothing
        }
    }
}
return d
```

Il lavoro è quello dell'eliminazione in avanti della @prop:elimination-count senza il secondo membro: circa $\tfrac23 n^3$ operazioni. Per $n = 1000$ sono meno di $10^9$ operazioni, una frazione di secondo su un portatile. Ogni programma che calcola determinanti di matrici grandi lo fa in questo modo, oppure a partire da una fattorizzazione $LU$ già calcolata. Se $PA = LU$, allora $\det A$ è $\det P = \pm 1$ volte il prodotto degli elementi diagonali di $U$.

::: pitfall pit:scaled-rows
Se dividi una riga per il suo pivot durante l'eliminazione, per rendere il pivot 1, moltiplichi il determinante per un numero. Tieni traccia del fattore, come nel @thm:det-elimination, oppure non dividere affatto le righe.
:::

::: pitfall pit:small-det
Un determinante piccolo non significa che una matrice sia vicina a una matrice singolare. La matrice $0.1\, I$ di ordine 100 ha $\det = 10^{-100}$, ma è un multiplo innocuo di $I$, e la sua inversa è $10\, I$. Il determinante cambia se si moltiplica la matrice per un numero, come mostra il @pit:det-scalar. Il Capitolo 13 misura la vicinanza a una matrice singolare con il numero di condizione.
:::

::: check chk:det-elimination
1. Calcola $\det \begin{bmatrix} 1 & 2 & 3 \\ 2 & 5 & 7 \\ 1 & 4 & 9 \end{bmatrix}$ per eliminazione.
2. L'eliminazione su $A$ richiede due scambi di righe e dà i pivot $3$, $-1$, $2$. Trova $\det A$.
3. Perché il determinante di una matrice triangolare superiore con uno zero sulla diagonale è uguale a 0?
:::
