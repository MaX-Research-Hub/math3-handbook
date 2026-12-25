---
title: Minimi quadrati con QR
source: content/A1-linear-algebra/11-least-squares/04-least-squares-qr.md
source_hash: "879bc48c"
translator: agent
reviewed_by: ""
---

Prendiamo la matrice e il termine noto
$$ A = \begin{bmatrix} 1 & 1 \\ \varepsilon & 0 \\ 0 & \varepsilon \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 2 \\ \varepsilon \\ \varepsilon \end{bmatrix}, \qquad \varepsilon = 10^{-8} . $$
Le colonne sono indipendenti e $A\mathbf{x} = \mathbf{b}$ ha soluzione esatta $\mathbf{x} = (1, 1)$. Le equazioni normali hanno matrice
$$ A^{\mathsf T}A = \begin{bmatrix} 1 + \varepsilon^2 & 1 \\ 1 & 1 + \varepsilon^2 \end{bmatrix} , $$
e $\varepsilon^2 = 10^{-16}$. In doppia precisione, $1 + 10^{-16}$ viene arrotondato a $1$, perché i numeri più vicini a $1$ distano $1 \pm 2^{-53}$ o più, e $2^{-53} \approx 1.1 \cdot 10^{-16}$. Quindi il computer memorizza $A^{\mathsf T}A$ come la matrice singolare con tutti e quattro gli elementi uguali a $1$, e le equazioni normali falliscono, benché per $A$ in sé il problema non sia affatto disperato. Questa matrice è di Peter Läuchli. In questa sezione risolviamo problemi di minimi quadrati senza usare $A^{\mathsf T}A$.

## Il sistema triangolare

::: theorem thm:least-squares-qr (Minimi quadrati con QR)
Sia $A$ una matrice $m \times n$ a colonne indipendenti, e sia $A = QR$ con $Q$ di dimensione $m \times n$ a colonne ortonormali e $R$ triangolare superiore invertibile. La soluzione ai minimi quadrati di $A\mathbf{x} = \mathbf{b}$ è la soluzione del sistema triangolare
$$ R\,\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b} . $$ {#eq:lsq-qr}
:::

::: proof
Poiché $Q^{\mathsf T}Q = I$, le equazioni normali (@eq:lsq-normal-equations) diventano $R^{\mathsf T}Q^{\mathsf T}QR\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$, cioè $R^{\mathsf T}R\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$. La matrice $R^{\mathsf T}$ è invertibile, quindi questa uguaglianza vale esattamente quando $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$.
:::

::: lean thm:least-squares-qr
:::

Il metodo di Householder della @sec:householder dà qualcosa di più: una matrice ortogonale $m \times m$ $Q$ e una matrice $m \times n$ il cui blocco superiore $n \times n$ $R_1$ è triangolare superiore e le cui altre righe sono nulle. Questo fornisce una seconda dimostrazione e mostra la grandezza del residuo. Una matrice ortogonale conserva le lunghezze (@prop:orthogonal-matrix), quindi per ogni $\mathbf{x}$
$$ \lVert \mathbf{b} - A\mathbf{x} \rVert^2 = \lVert Q^{\mathsf T}\mathbf{b} - Q^{\mathsf T}A\mathbf{x} \rVert^2 = \left\lVert \begin{bmatrix} \mathbf{c}_1 \\ \mathbf{c}_2 \end{bmatrix} - \begin{bmatrix} R_1\mathbf{x} \\ \mathbf{0} \end{bmatrix} \right\rVert^2 = \lVert \mathbf{c}_1 - R_1\mathbf{x} \rVert^2 + \lVert \mathbf{c}_2 \rVert^2 , $$ {#eq:lsq-qr-split}
dove $\mathbf{c}_1$ contiene i primi $n$ elementi di $Q^{\mathsf T}\mathbf{b}$ e $\mathbf{c}_2$ gli altri $m - n$. Il secondo termine non dipende da $\mathbf{x}$. Il primo è nullo per la soluzione di $R_1\mathbf{x} = \mathbf{c}_1$ e positivo per ogni altro $\mathbf{x}$. Quindi la soluzione ai minimi quadrati risolve $R_1\hat{\mathbf{x}} = \mathbf{c}_1$, e l'errore quadratico minimo è $\lVert \mathbf{c}_2 \rVert^2$, senza bisogno di calcolare il residuo.

::: example ex:lsq-qr-line (La molla con QR)
Per i quattro punti dell'@eq:lsq-four-points, Gram-Schmidt sulle colonne $\mathbf{1} = (1, 1, 1, 1)$ e $\mathbf{t} = (0, 1, 2, 3)$ dà quanto segue.

1. $r_{11} = \lVert \mathbf{1} \rVert = 2$ e $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$.
2. $r_{12} = \mathbf{q}_1 \cdot \mathbf{t} = 3$ e $\mathbf{v}_2 = \mathbf{t} - 3\mathbf{q}_1 = (-1.5, -0.5, 0.5, 1.5)$.
3. $r_{22} = \lVert \mathbf{v}_2 \rVert = \sqrt5$ e $\mathbf{q}_2 = \mathbf{v}_2/\sqrt5$.
4. $Q^{\mathsf T}\mathbf{b} = (\mathbf{q}_1 \cdot \mathbf{b}, \mathbf{q}_2 \cdot \mathbf{b}) = (4.5, 4.5/\sqrt5)$ per $\mathbf{b} = (1, 2, 2, 4)$.
5. Il sistema $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ è $2c + 3d = 4.5$ e $\sqrt5\,d = 4.5/\sqrt5$. Con la sostituzione all'indietro si ottiene $d = 0.9$ e $c = (4.5 - 2.7)/2 = 0.9$.

Questa è la retta dell'@ex:lsq-regression. Il vettore $\mathbf{q}_2$ è $\mathbf{t} - \bar t\,\mathbf{1}$ diviso per la sua lunghezza, quindi l'@eq:lsq-regression-line è la QR in altre parole.
:::

## Due algoritmi

::: algorithm alg:lsq-normal (Minimi quadrati con le equazioni normali)
1. $G \leftarrow A^{\mathsf T}A$ e $\mathbf{c} \leftarrow A^{\mathsf T}\mathbf{b}$
2. risolvi $G\hat{\mathbf{x}} = \mathbf{c}$ con l'eliminazione (o con la fattorizzazione di Cholesky del Capitolo 12)
3. restituisci $\hat{\mathbf{x}}$
:::

::: algorithm alg:lsq-qr (Minimi quadrati con QR)
1. scomponi $A = QR$ con riflessioni di Householder (@alg:householder-qr)
2. per $i = 1, \dots, n$:
3. | $c_i \leftarrow \mathbf{q}_i \cdot \mathbf{b}$
4. risolvi $R\hat{\mathbf{x}} = \mathbf{c}$ con la sostituzione all'indietro
5. restituisci $\hat{\mathbf{x}}$
:::

Le funzioni Go `Normal` e `QR` del pacchetto `lsq` seguono i due algoritmi. Usano le matrici e la funzione `Householder` del pacchetto `qr` del Capitolo 10. La funzione `Solve` esegue l'eliminazione con scambi di righe e restituisce `ErrSingular` quando una colonna non ha un pivot non nullo.

```go file=examples/A1/lsq/lsq.go region=normal
at := qr.Transpose(a)
g := qr.Mul(at, a) // the n by n matrix A^T A
c := make([]float64, len(at))
for i := range at {
    c[i] = qr.Dot(at[i], b) // entry i of A^T b
}
return Solve(g, c)
```

```go file=examples/A1/lsq/lsq.go region=qr
c := make([]float64, n)
for i := 0; i < n; i++ {
    c[i] = qr.Dot(qr.Column(q, i), b) // entry i of Q^T b
}
return BackSubstitute(r, c) // R x = c, with the top n rows of R
```

In aritmetica esatta i due algoritmi danno lo stesso $\hat{\mathbf{x}}$. I loro costi sono simili. Formare $A^{\mathsf T}A$ richiede circa $mn^2$ operazioni, poiché la matrice è simmetrica, e risolvere il sistema $n \times n$ aggiunge circa $\tfrac13 n^3$. La QR di Householder richiede circa $2mn^2 - \tfrac23 n^3$. Per una matrice alta, le equazioni normali richiedono circa la metà del lavoro.

La loro precisione invece è molto diversa. I test li eseguono entrambi sulla matrice di Läuchli. La funzione `Normal` restituisce `ErrSingular`, per il motivo visto all'inizio di questa sezione. La funzione `QR` restituisce $(1, 1)$ con un errore inferiore a $10^{-7}$. La sua prima riflessione trasforma la prima colonna $(1, 10^{-8}, 0)$ in $(-1, 0, 0)$ a meno di arrotondamento, e i piccoli elementi $\varepsilon$ restano in $R$ e in $Q^{\mathsf T}\mathbf{b}$, dove determinano la risposta. Un secondo test adatta un polinomio di grado 10 a 21 punti su $[0, 1]$, con dati provenienti da un polinomio noto. La QR trova i coefficienti con un errore relativo di circa $10^{-11}$, mentre le equazioni normali danno un errore di circa $10^{-3}$.

Il motivo è l'elevamento al quadrato in $A^{\mathsf T}A$. Gli elementi di $A$ contengono informazioni di grandezza $\varepsilon$, e in $A^{\mathsf T}A$ queste informazioni hanno grandezza $\varepsilon^2$. I numeri in virgola mobile conservano un numero fisso di cifre, contate dagli elementi più grandi, quindi un computer perde queste informazioni due volte prima. La @sec:conditioning misura questo problema con il numero di condizionamento. La fattorizzazione QR lavora direttamente su $A$, con matrici ortogonali che non fanno crescere gli errori.

::: pitfall pit:lsq-qqt
Per una matrice $Q$ di dimensioni $m \times n$ a colonne ortonormali con $m > n$, si ha $Q^{\mathsf T}Q = I_n$, ma $QQ^{\mathsf T} \neq I_m$. Quindi non puoi moltiplicare a sinistra $R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$ per $Q$ e concludere $A\hat{\mathbf{x}} = \mathbf{b}$. Quello che ottieni è $A\hat{\mathbf{x}} = QQ^{\mathsf T}\mathbf{b}$, e $QQ^{\mathsf T}$ è la matrice di proiezione su $C(A)$. Questa è la risposta corretta: l'approssimazione è la proiezione di $\mathbf{b}$, non $\mathbf{b}$ stesso.
:::

::: pitfall pit:lsq-form-q
Il software non ha bisogno di $Q$ come matrice. Può applicare le riflessioni a $\mathbf{b}$ mentre fattorizza $A$, come se $\mathbf{b}$ fosse una colonna in più, e alla fine ottiene $Q^{\mathsf T}\mathbf{b}$. Il nostro codice Go forma $Q$ perché è breve. Per un problema di grandi dimensioni, formare $Q$ costa tempo e memoria senza alcun vantaggio.
:::

::: check chk:least-squares-qr
1. Se $A = QR$ con $Q = \tfrac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \\ 1 & 1 \\ 1 & -1 \end{bmatrix}$ e $R = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$, trova la soluzione ai minimi quadrati per $\mathbf{b} = (1, 0, 1, 2)$.
2. Nell'@eq:lsq-qr-split, quanto vale $\lVert \mathbf{c}_2 \rVert$ quando $\mathbf{b}$ appartiene a $C(A)$?
3. Perché un computer memorizza $1 + 10^{-16}$ come $1$, ma $1 + 10^{-8}$ come un numero diverso da $1$?
:::
