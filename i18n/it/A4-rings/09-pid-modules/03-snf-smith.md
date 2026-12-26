---
title: La forma normale di Smith
source: content/A4-rings/09-pid-modules/03-snf-smith.md
source_hash: "9423adb0"
translator: agent
reviewed_by: ""
---

## La forma

Sia $R$ un dominio a ideali principali. Ricordiamo che $a \mid b$ significa $b = ca$ per un certo $c \in R$, che ogni elemento divide $0$, e che $0$ divide solo $0$.

::: definition def:snf-smith-form (Forma normale di Smith)
Una matrice $D$ su $R$, di dimensioni $n \times k$, è in **forma normale di Smith su un dominio a ideali principali** quando $d_{ij} = 0$ per $i \neq j$ e le suoi elementi diagonali $d_1 = d_{11}, \dots, d_m = d_{mm}$, con $m = \min(n, k)$, soddisfano
$$ d_1 \mid d_2 \mid \dots \mid d_m . $$
:::

::: lean def:snf-smith-form
:::

Poiché $0$ divide solo $0$, gli elementi nulli della diagonale vengono per ultimi. Quindi $D = \operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$ con $d_1, \dots, d_r$ non nulli, e chiamiamo $r$ il *rango* di $D$. Ciascun $d_i$ può essere sostituito con un elemento associato $u_i d_i$, con $u_i$ invertibile, moltiplicando la riga $i$ per $u_i$. Su $\mathbb{Z}$ rendiamo i $d_i$ positivi e otteniamo la forma della @def:fab-smith-form in A3. Su $F[x]$ li rendiamo monici e otteniamo la forma della @def:rcf-smith-form in A2.

## Il passo di Bézout

In un dominio euclideo, A2 e A3 sostituiscono un elemento con un resto più piccolo. In un dominio a ideali principali potrebbe non esserci divisione con resto, ma gli MCD esistono, e un MCD è una combinazione dei due elementi (@prop:ufd-pid-bezout). Un passo con una matrice $2 \times 2$ mette al suo posto l'MCD.

::: lemma lem:snf-bezout-step (Il passo di Bézout)
Siano $a, b \in R$, non entrambi $0$, e sia $g = sa + tb$ un MCD di $a$ e $b$, con $s, t \in R$. Allora
$$ U = \begin{pmatrix} s & t \\ -b/g & a/g \end{pmatrix} \quad \text{ha} \quad \det U = 1 \quad \text{e} \quad U \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} g \\ 0 \end{pmatrix} . $$
:::

::: proof
Poiché $g$ divide $a$ e $b$, gli elementi $a/g$ e $b/g$ appartengono a $R$. Allora $\det U = s \cdot a/g + t \cdot b/g = (sa + tb)/g = 1$. La prima componente di $U(a, b)$ è $sa + tb = g$, e la seconda è $-ba/g + ab/g = 0$.
:::

::: lean lem:snf-bezout-step
:::

Per usare $U$ sulle righe $i$ e $j$ di una matrice, prendiamo la matrice identità e mettiamo gli elementi di $U$ nelle posizioni $(i, i)$, $(i, j)$, $(j, i)$ e $(j, j)$. Il risultato ha determinante $1$, quindi è invertibile, e moltiplicando a sinistra per questa matrice sostituiamo le righe $i$ e $j$ con le combinazioni $s \cdot \text{riga } i + t \cdot \text{riga } j$ e $-b/g \cdot \text{riga } i + a/g \cdot \text{riga } j$. Sulle colonne moltiplichiamo a destra per la trasposta di $U$, che manda la riga $(a \ \ b)$ in $(g \ \ 0)$. La @fig:snf-bezout-step mostra un passo di Bézout su $\mathbb{Z}$.

::: figure fig:snf-bezout-step {fig=a4-snf-bezout-step width=0.9}
Un passo di Bézout su $\mathbb{Z}$. A sinistra: la matrice $U$ con determinante $1$ manda la colonna $(4, 6)$ in $(2, 0)$, poiché $2 = (-1) \cdot 4 + 1 \cdot 6$. A destra: sulla retta dei numeri sono segnati i multipli di $4$ e di $6$, e le loro combinazioni $4s + 6t$ sono i multipli di $2$, l'ideale $(4, 6) = (2)$.
:::

Serve una misura di grandezza che decresca quando l'MCD sostituisce un elemento. Per il @thm:ufd-pid-ufd, $R$ è un dominio a fattorizzazione unica. Per $a \neq 0$ sia $\ell(a)$ il numero dei fattori irriducibili di $a$, contati con la loro molteplicità, in modo che $\ell(a) = 0$ esattamente quando $a$ è un elemento invertibile. Se $b \mid a$, allora $\ell(b) \leq \ell(a)$, con uguaglianza solo quando $b$ e $a$ sono associati. Su $\mathbb{Z}$, $\ell(12) = 3$, poiché $12 = 2 \cdot 2 \cdot 3$.

## Esistenza

::: theorem thm:snf-smith (La forma normale di Smith su un dominio a ideali principali)
Ogni matrice $A$, di dimensioni $n \times k$, su un dominio a ideali principali $R$ è equivalente a una matrice in forma normale di Smith. Le matrici $P$ e $Q$ tali che $PAQ$ sia in forma normale di Smith possono essere scelte come prodotti di matrici elementari e di matrici di passi di Bézout.
:::

::: proof
Usiamo l'induzione su $n + k$. Se $A = 0$, è in forma normale di Smith. Altrimenti modifichiamo $A$ nei seguenti passi, ciascuno dei quali è un'operazione elementare o un passo di Bézout.

1. Scambiamo righe e colonne per portare un elemento non nullo nella posizione $(1, 1)$. Lo chiamiamo l'angolo $a$.
2. Se $a$ non divide un elemento $a_{i1}$ della prima colonna, eseguiamo un passo di Bézout sulle righe $1$ e $i$. Il nuovo angolo è un massimo comune divisore $g$ di $a$ e $a_{i1}$. Poiché $a \nmid a_{i1}$, $g$ non è associato ad $a$, quindi $\ell(g) < \ell(a)$. Facciamo lo stesso con le colonne per un elemento $a_{1j}$ della prima riga. Ripetiamo finché $a$ divide ogni elemento della prima riga e della prima colonna.
3. Sottraiamo multipli della riga $1$ dalle altre righe, e della colonna $1$ dalle altre colonne, per rendere pari a $0$ il resto della prima colonna e della prima riga.
4. Se $a$ non divide un elemento $a_{ij}$ con $i, j \geq 2$, aggiungiamo la riga $i$ alla riga $1$. Ora la prima riga contiene $a_{ij}$ nella posizione $(1, j)$, e $a \nmid a_{ij}$. Torniamo al passo 2.

Ogni passo di Bézout abbassa $\ell$ dell'angolo, e $\ell$ è un intero non negativo. Quindi i passi di Bézout sono in numero finito, e tra due di essi c'è solo un numero finito di altri passi. Il processo quindi termina, con una matrice
$$ \begin{pmatrix} a & 0 \\ 0 & A' \end{pmatrix} $$
in cui $a \neq 0$ divide ogni elemento della matrice $A'$, di dimensioni $(n - 1) \times (k - 1)$. Per induzione esistono $P'$ e $Q'$ invertibili con $P'A'Q'$ in forma normale di Smith. Ciascun elemento di $P'A'Q'$ è una combinazione di elementi di $A'$ con coefficienti in $R$, quindi è un multiplo di $a$. Quindi $\operatorname{diag}(a, P'A'Q')$ è in forma normale di Smith, ed è equivalente ad $A$.
:::

Il passo di Bézout è l'unico strumento nuovo. In un dominio euclideo non è necessario: l'algoritmo di Euclide opera su due elementi con operazioni di tipo 3 e scambi, e termina con l'MCD in una posizione e $0$ nell'altra. In un dominio a ideali principali non euclideo non sappiamo come trovare $s$ e $t$ con le divisioni, e la dimostrazione usa solo il fatto che esistono. Il primo a dimostrare il teorema fu Smith, per le matrici di interi [@smith1861]; Frobenius lo dimostrò per matrici di interi e di polinomi [@frobenius1879].

## Gli MCD dei minori

Un *minore $k \times k$* di una matrice è il determinante della matrice che si ottiene conservando $k$ delle sue righe e $k$ delle sue colonne. Sia $\Delta_k(A)$ un MCD di tutti i minori $k \times k$ di $A$, e $\Delta_k(A) = 0$ quando sono tutti nulli. È definito a meno di un fattore invertibile. Scriviamo $a \sim b$ quando $a$ e $b$ sono associati.

::: proposition prop:snf-minors (La forma normale di Smith dai minori)
Sia $A$ una matrice $n \times k$ su $R$.

1. Se $P$ e $Q$ sono invertibili, allora $\Delta_j(PAQ) \sim \Delta_j(A)$ per ogni $j$.
2. Se $A$ è equivalente a $D = \operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$ in forma normale di Smith con $d_1, \dots, d_r \neq 0$, allora $d_1 d_2 \cdots d_j \sim \Delta_j(A)$ per $j \leq r$, e $\Delta_j(A) = 0$ per $j > r$.

Quindi il rango $r$ e gli elementi diagonali $d_1, \dots, d_r$, a meno di elementi invertibili, sono determinati da $A$.
:::

::: proof
Punto 1. Ciascuna riga di $PA$ è una combinazione delle righe di $A$ con coefficienti in $R$. Prendiamo un minore $j \times j$ di $PA$, e scriviamo ciascuna delle sue righe come combinazione di questo tipo. Il determinante è lineare in ciascuna riga, quindi il minore è una combinazione di determinanti le cui righe sono righe di $A$, ristrette alle $j$ colonne scelte. Ciascuno di questi è $0$ quando una riga si ripete, e altrimenti è un minore $j \times j$ di $A$ a meno di segno. Quindi $\Delta_j(A)$ divide ogni minore $j \times j$ di $PA$, e $\Delta_j(A) \mid \Delta_j(PA)$. Poiché $A = P^{-1}(PA)$, anche $\Delta_j(PA) \mid \Delta_j(A)$, e i due sono associati. Lo stesso ragionamento con le colonne dà $\Delta_j(AQ) \sim \Delta_j(A)$.

Punto 2. Per il punto 1, $\Delta_j(A) \sim \Delta_j(D)$. Un minore $j \times j$ di $D$ è $0$ a meno che le sue righe e le sue colonne non siano gli stessi indici $i_1 < \dots < i_j$, e allora è $d_{i_1} \cdots d_{i_j}$. Per $j > r$ un prodotto di questo tipo contiene un elemento nullo. Per $j \leq r$ abbiamo $d_l \mid d_{i_l}$ per ogni $l$, quindi ogni prodotto di questo tipo è un multiplo di $d_1 \cdots d_j$, che è a sua volta un minore. Quindi $\Delta_j(D) \sim d_1 \cdots d_j$. Allora $r$ è il più grande $j$ con $\Delta_j(A) \neq 0$, $d_1 \sim \Delta_1(A)$, e $d_j \sim \Delta_j(A)/\Delta_{j-1}(A)$ per $2 \leq j \leq r$, poiché $R$ è un dominio.
:::

Quindi la forma normale di Smith di una matrice è unica a meno di elementi invertibili, ed è unica quando rendiamo i $d_i$ positivi su $\mathbb{Z}$ o monici su $F[x]$. Chiamiamo $d_1, \dots, d_r$ i *fattori invarianti della matrice* $A$. La @fig:snf-minors mostra il calcolo per la matrice della @fig:snf-opening. I minori danno la forma senza operazioni sulle righe, ma una matrice ha molti minori, quindi questo è un controllo più che un metodo.

::: figure fig:snf-minors {fig=a4-snf-minors width=0.95}
La forma normale di Smith della matrice $A$ della @fig:snf-opening dai suoi minori. A sinistra: i nove elementi, con MCD $\Delta_1 = 1$. Al centro: i nove minori $2 \times 2$, con MCD $\Delta_2 = 2$. A destra: il determinante $-24$, quindi $\Delta_3 = 24$. In basso: i quozienti $d_1 = 1$, $d_2 = 2/1 = 2$ e $d_3 = 24/2 = 12$.
:::

## L'algoritmo su un dominio euclideo

Per $\mathbb{Z}$ e $F[x]$ calcoliamo con la divisione con resto, come in A2 e A3. La dimostrazione del @thm:snf-smith diventa l'algoritmo seguente, dove la grandezza di un elemento è il suo valore assoluto o il suo grado.

::: algorithm alg:snf-smith (Forma normale di Smith su un dominio euclideo)
Ingressi: una matrice $A$, di dimensioni $n \times k$, su un dominio euclideo. Output: $D$ in forma normale di Smith, e $P$ e $Q$ invertibili con $D = PAQ$.

1. $D \gets A$, $P \gets I_n$, $Q \gets I_k$
2. per $t = 1, 2, \dots, \min(n, k)$
3. | se tutti gli elementi $d_{ij}$ con $i, j \geq t$ sono $0$, fermati
4. | porta quello più piccolo tra i non nulli nella posizione $(t, t)$, con uno scambio di righe e uno scambio di colonne
5. | per ogni $i > t$: dividi $d_{it} = q d_{tt} + r$, e sottrai $q$ volte la riga $t$ dalla riga $i$; se $r \neq 0$, scambia le righe $t$ e $i$ e ripeti il passo 5
6. | per ogni $j > t$: fai lo stesso con le colonne $t$ e $j$ e l'elemento $d_{tj}$
7. | se $d_{tt}$ non divide un certo $d_{ij}$ con $i, j > t$, aggiungi la riga $i$ alla riga $t$ e torna al passo 5
8. | moltiplica la riga $t$ per un elemento invertibile in modo che $d_{tt}$ sia positivo o monico
9. restituisci $D$, $P$ e $Q$
:::

Ogni operazione sulle righe di $D$ viene fatta anche su $P$, e ogni operazione sulle colonne viene fatta su $Q$. Allora $D = PAQ$ vale a ogni stadio. Un resto nel passo 5 o 6 è più piccolo dell'angolo, e un passo 7 porta a un resto di questo tipo. Quindi la grandezza dell'angolo diminuisce ogni volta che si torna indietro, e l'algoritmo si ferma.

Il pacchetto Go `examples/A4/smith` esegue l'algoritmo su ogni dominio euclideo che realizza un'interfaccia. Fornisce l'anello $\mathbb{Z}$ con gli interi di `math/big`, che non possono andare in overflow, e l'anello $\mathbb{Q}[x]$ con coefficienti razionali. Il Capitolo 10 usa il secondo per le matrici $xI - A$.

```go file=examples/A4/smith/domain.go region=domain
// Domain is a Euclidean domain whose elements have the type T. DivMod(a, b)
// returns q and r with a = q b + r, where r is zero or Less(r, b): Less
// compares the Euclidean sizes, the absolute value over Z and the degree over
// Q[x]. Normal(a) returns a unit u such that u a is the chosen representative
// of the associates of a: positive over Z, monic over Q[x]. It returns One for
// a = 0. The functions do not change their arguments.
type Domain[T any] interface {
    Zero() T
    One() T
    IsZero(a T) bool
    Equal(a, b T) bool
    Add(a, b T) T
    Sub(a, b T) T
    Mul(a, b T) T
    DivMod(a, b T) (q, r T)
    Less(a, b T) bool
    Normal(a T) T
    String(a T) string
}
```

Ecco l'algoritmo. Le matrici sono memorizzate per righe, e la riga $t$ del libro è la riga $t - 1$ in Go.

```go file=examples/A4/smith/smith.go region=smith
// Smith returns the Smith normal form of a, with D = P a Q.
func Smith[T any](R Domain[T], a [][]T) Result[T] {
    n := len(a)
    k := 0
    if n > 0 {
        k = len(a[0])
    }
    d, p, q := clone(a), identity(R, n), identity(R, k)
    t := 0
    for ; t < n && t < k; t++ {
        // Move a nonzero entry of least size to the corner (t, t).
        bi, bj := -1, -1
        for i := t; i < n; i++ {
            for j := t; j < k; j++ {
                if !R.IsZero(d[i][j]) && (bi < 0 || R.Less(d[i][j], d[bi][bj])) {
                    bi, bj = i, j
                }
            }
        }
        if bi < 0 {
            break // the rest of the matrix is zero
        }
        d[t], d[bi] = d[bi], d[t]
        p[t], p[bi] = p[bi], p[t]
        colSwap(d, t, bj)
        colSwap(q, t, bj)
        for {
            // Clear column t and row t by division. A nonzero
            // remainder is smaller than the corner and replaces it.
            moved := false
            for i := t + 1; i < n && !moved; i++ {
                if R.IsZero(d[i][t]) {
                    continue
                }
                c, r := R.DivMod(d[i][t], d[t][t])
                rowSub(R, d, i, t, c)
                rowSub(R, p, i, t, c)
                if !R.IsZero(r) {
                    d[t], d[i] = d[i], d[t]
                    p[t], p[i] = p[i], p[t]
                    moved = true
                }
            }
            for j := t + 1; j < k && !moved; j++ {
                if R.IsZero(d[t][j]) {
                    continue
                }
                c, r := R.DivMod(d[t][j], d[t][t])
                colSub(R, d, j, t, c)
                colSub(R, q, j, t, c)
                if !R.IsZero(r) {
                    colSwap(d, t, j)
                    colSwap(q, t, j)
                    moved = true
                }
            }
            if moved {
                continue
            }
            // Row t and column t are clear. If the corner does not
            // divide some entry, add that row to row t and go on.
            bad := -1
            for i := t + 1; i < n && bad < 0; i++ {
                for j := t + 1; j < k; j++ {
                    if _, r := R.DivMod(d[i][j], d[t][t]); !R.IsZero(r) {
                        bad = i
                        break
                    }
                }
            }
            if bad < 0 {
                break
            }
            for j := range d[t] {
                d[t][j] = R.Add(d[t][j], d[bad][j])
            }
            for j := range p[t] {
                p[t][j] = R.Add(p[t][j], p[bad][j])
            }
        }
        u := R.Normal(d[t][t])
        for j := range d[t] {
            d[t][j] = R.Mul(u, d[t][j])
        }
        for j := range p[t] {
            p[t][j] = R.Mul(u, p[t][j])
        }
    }
    return Result[T]{D: d, P: p, Q: q, Rank: t}
}
```

I test controllano $PAQ = D$, che $\det P$ e $\det Q$ siano elementi invertibili, la catena $d_1 \mid d_2 \mid \dots$, e $d_1 \cdots d_j \sim \Delta_j(A)$ per la @prop:snf-minors, su centinaia di matrici casuali su $\mathbb{Z}$ e su $\mathbb{Q}[x]$. Confrontano anche l'ordine $d_1 \cdots d_n$ con quello trovato da `examples/A4/zmodule` del Capitolo 8. Su $\mathbb{Q}[x]$ controllano che il prodotto dei fattori invarianti di $xI - A$ sia $\det(xI - A)$.

::: example ex:snf-run (Un'esecuzione dell'algoritmo)
Sia $A = \begin{pmatrix} 4 & 6 & 2 \\ 6 & 4 & 8 \end{pmatrix}$ su $\mathbb{Z}$. La @fig:snf-steps mostra l'esecuzione. L'elemento di grandezza minima è $2$, quindi scambiamo le colonne $1$ e $3$. L'angolo divide $8$, $6$ e $4$, quindi la prima riga e la prima colonna si azzerano senza resto. Gli elementi $-20$ e $-10$ che restano sono multipli di $2$. Nel secondo ciclo l'angolo è $-10$, dopo uno scambio delle colonne $2$ e $3$, e un cambio di segno lo rende $10$. Quindi $D = \operatorname{diag}(2, 10)$, con
$$ P = \begin{pmatrix} 1 & 0 \\ 4 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 0 & 1 & -2 \\ 0 & 0 & 1 \\ 1 & -2 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 10 & 0 \end{pmatrix} . $$
I minori confermano: gli elementi hanno MCD $2$, e i minori $2 \times 2$ $-20$, $20$ e $40$ hanno MCD $20 = 2 \cdot 10$. Quindi $\mathbb{Z}^2 / A\mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$.
:::

::: figure fig:snf-steps {fig=a4-snf-steps width=1.0}
L'esecuzione dell'@alg:snf-smith su una matrice $2 \times 3$ a interi. Ogni passaggio si ottiene dal precedente con le operazioni scritte sopra di esso: $C_i$ è la colonna $i$ e $R_i$ è la riga $i$. Le caselle ombreggiate sono gli elementi fuori diagonale che non sono ancora $0$.
:::

::: check chk:snf-smith
1. Trova la matrice $U$ di un passo di Bézout per $(a, b) = (10, 4)$ su $\mathbb{Z}$, e controlla che $\det U = 1$ e $U(10, 4) = (2, 0)$.
2. Trova la forma normale di Smith di $\operatorname{diag}(2, 3)$ su $\mathbb{Z}$. Quale passo della dimostrazione del @thm:snf-smith fa il lavoro?
3. Usa la @prop:snf-minors per trovare la forma normale di Smith di $\begin{pmatrix} 6 & 4 & 0 \\ 0 & 10 & 15 \end{pmatrix}$.
4. Spiega perché la forma normale di Smith di $xI - A$ su $F[x]$ non ha uno zero sulla diagonale, per ogni matrice $A$ su $F$, di dimensioni $n \times n$.
:::
