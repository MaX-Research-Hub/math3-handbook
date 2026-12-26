---
title: Riflessioni di Householder
source: content/A1-linear-algebra/10-orthogonality/07-householder.md
source_hash: "282db2d6"
translator: agent
reviewed_by: ""
---

Gram-Schmidt costruisce $Q$ colonna per colonna a partire dalle colonne di $A$, e $R$ viene di conseguenza. C'è un secondo modo di ottenere $A = QR$, che procede al contrario. Moltiplichiamo $A$ a sinistra per matrici ortogonali, scelte in modo ad azzerare gli elementi sotto la diagonale una colonna alla volta, come fa l'eliminazione con le operazioni per righe. Il risultato è triangolare, ed è proprio $R$. Ogni fattore è una riflessione rispetto a uno specchio, e le riflessioni forniscono una $Q$ le cui colonne sono ortonormali fino all'ultima cifra della macchina, anche se le colonne di $A$ sono vicinissime alla dipendenza.

## Riflessioni

::: definition def:householder-reflection (Riflessione di Householder)
Sia $\mathbf{v}$ un vettore non nullo di $\mathbb{R}^m$. La **riflessione di Householder** con normale $\mathbf{v}$ è la matrice $m \times m$
$$ H = I - \frac{2\,\mathbf{v}\mathbf{v}^{\mathsf T}}{\mathbf{v}^{\mathsf T}\mathbf{v}} . $$ {#eq:orth-householder}
:::

La matrice $\mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$ è la proiezione sulla retta di $\mathbf{v}$ data dall'@eq:orth-line-matrix. Quindi $H\mathbf{x}$ è $\mathbf{x}$ meno il doppio della sua componente lungo $\mathbf{v}$: la componente nel piano $\mathbf{v}^{\perp}$ resta invariata, mentre quella lungo $\mathbf{v}$ si inverte. Questa è la riflessione rispetto allo specchio $\mathbf{v}^{\perp}$, come nell'@ex:orth-symmetric-reflection per un certo $\mathbf{v}$ in $\mathbb{R}^3$. Conta solo la direzione di $\mathbf{v}$: $c\mathbf{v}$ dà la stessa $H$ per ogni $c \neq 0$.

::: proposition prop:orth-householder (Proprietà di una riflessione)
Sia $H$ la riflessione di Householder con normale $\mathbf{v}$. Allora $H^{\mathsf T} = H$, $H^{\mathsf T}H = H^2 = I$, $H\mathbf{v} = -\mathbf{v}$ e $H\mathbf{w} = \mathbf{w}$ per ogni $\mathbf{w}$ ortogonale a $\mathbf{v}$. In particolare $H$ è ortogonale.
:::

::: proof
Poniamo $P = \mathbf{v}\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$, quindi $H = I - 2P$. Allora $P^{\mathsf T} = P$ e $P^2 = P$, come per ogni matrice di proiezione (@prop:orth-projection-matrix). Quindi $H^{\mathsf T} = H$, e $H^2 = I - 4P + 4P^2 = I$. Inoltre, $P\mathbf{v} = \mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{v})/(\mathbf{v}^{\mathsf T}\mathbf{v}) = \mathbf{v}$, quindi $H\mathbf{v} = \mathbf{v} - 2\mathbf{v} = -\mathbf{v}$. Se $\mathbf{v}^{\mathsf T}\mathbf{w} = 0$, allora $P\mathbf{w} = \mathbf{0}$ e $H\mathbf{w} = \mathbf{w}$.
:::

::: lean prop:orth-householder
:::

Una riflessione può mandare un vettore in qualunque altro vettore della stessa lunghezza. Lo specchio è il piano equidistante tra i due.

::: proposition prop:orth-householder-target (Una riflessione verso un vettore dato)
Siano $\mathbf{x} \neq \mathbf{y}$ vettori di $\mathbb{R}^m$ con $\lVert \mathbf{x} \rVert = \lVert \mathbf{y} \rVert$, e sia $H$ la riflessione di Householder con normale $\mathbf{v} = \mathbf{x} - \mathbf{y}$. Allora $H\mathbf{x} = \mathbf{y}$.
:::

::: proof
Poiché $\lVert \mathbf{x} \rVert^2 = \lVert \mathbf{y} \rVert^2$,
$$ \mathbf{v}^{\mathsf T}\mathbf{v} = \lVert \mathbf{x} \rVert^2 - 2\,\mathbf{x}^{\mathsf T}\mathbf{y} + \lVert \mathbf{y} \rVert^2 = 2(\lVert \mathbf{x} \rVert^2 - \mathbf{y}^{\mathsf T}\mathbf{x}) = 2\,\mathbf{v}^{\mathsf T}\mathbf{x} . $$
Quindi $H\mathbf{x} = \mathbf{x} - \mathbf{v}\,(2\mathbf{v}^{\mathsf T}\mathbf{x})/(\mathbf{v}^{\mathsf T}\mathbf{v}) = \mathbf{x} - \mathbf{v} = \mathbf{y}$.
:::

Per azzerare una colonna sotto il suo primo elemento, si prende $\mathbf{y} = \alpha\mathbf{e}_1$ con $\alpha = \pm\lVert \mathbf{x} \rVert$. Entrambi i segni funzionano.

::: example ex:orth-reflect-34 (Due specchi per un vettore)
Sia $\mathbf{x} = (3, 4)$, quindi $\lVert \mathbf{x} \rVert = 5$. Per $\mathbf{y} = (5, 0)$ la normale è $\mathbf{v} = (-2, 4)$, $\mathbf{v}^{\mathsf T}\mathbf{v} = 20$, e
$$ H = I - \frac{2}{20}\begin{bmatrix} 4 & -8 \\ -8 & 16 \end{bmatrix} = \begin{bmatrix} 0.6 & 0.8 \\ 0.8 & -0.6 \end{bmatrix}, \qquad H\mathbf{x} = \begin{bmatrix} 1.8 + 3.2 \\ 2.4 - 2.4 \end{bmatrix} = \begin{bmatrix} 5 \\ 0 \end{bmatrix} . $$
Per $\mathbf{y} = (-5, 0)$ la normale è $\mathbf{v} = (8, 4)$, $\mathbf{v}^{\mathsf T}\mathbf{v} = 80$, e
$$ H = I - \frac{2}{80}\begin{bmatrix} 64 & 32 \\ 32 & 16 \end{bmatrix} = \begin{bmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{bmatrix}, \qquad H\mathbf{x} = \begin{bmatrix} -5 \\ 0 \end{bmatrix} . $$
La @fig:householder-mirror mostra i due specchi.
:::

::: figure fig:householder-mirror {fig=a1-householder-mirror width=0.95}
Due riflessioni che mandano $\mathbf{x} = (3, 4)$ sul primo asse. (a) Lo specchio ortogonale a $\mathbf{v} = (-2, 4)$ manda $\mathbf{x}$ in $(5, 0)$. (b) Lo specchio ortogonale a $\mathbf{v} = (8, 4)$ manda $\mathbf{x}$ in $(-5, 0)$. L'arco di raggio 5 mostra che la lunghezza resta invariata.
:::

In aritmetica esatta le due scelte sono equivalenti. In virgola mobile una di esse è molto migliore. Il primo elemento di $\mathbf{v} = \mathbf{x} - \alpha\mathbf{e}_1$ è $x_1 - \alpha$. Se $\alpha$ ha lo stesso segno di $x_1$ e $\mathbf{x}$ è quasi allineato a $\mathbf{e}_1$, allora $x_1$ e $\alpha$ sono quasi uguali e la loro differenza perde la maggior parte delle cifre per cancellazione. Se $\alpha$ ha segno opposto a $x_1$, la differenza somma due numeri dello stesso segno e non si perde nulla. Quindi si prende $\alpha = -\operatorname{sign}(x_1)\lVert \mathbf{x} \rVert$. La funzione Go `Reflector` fa questa scelta.

```go file=examples/A1/qr/householder.go region=reflector
alpha = Norm(x)
if x[0] > 0 {
    alpha = -alpha // alpha has the sign opposite to x_1
}
v = append([]float64(nil), x...)
v[0] -= alpha // v = x - alpha e_1, the normal of the mirror
return v, alpha
```

Per $\mathbf{x} = (3, 4)$ restituisce $\mathbf{v} = (8, 4)$ e $\alpha = -5$, il secondo specchio della @fig:householder-mirror.

::: pitfall pit:orth-householder-sign
Prendi $\mathbf{x} = (1, 10^{-9})$ e il segno che lo manda in $+\lVert \mathbf{x} \rVert\mathbf{e}_1$. In doppia precisione $\lVert \mathbf{x} \rVert = \sqrt{1 + 10^{-18}}$ viene arrotondato a 1, quindi il primo elemento calcolato di $\mathbf{v}$ è $1 - 1 = 0$, mentre quello esatto è circa $-5 \cdot 10^{-19}$. Il vettore calcolato $\mathbf{v} = (0, 10^{-9})$ è diretto lungo $\mathbf{e}_2$, e la sua riflessione manda $\mathbf{x}$ in $(1, -10^{-9})$, non in $(1, 0)$: l'elemento che dovrebbe essere 0 è $10^{-9}$, dieci milioni di volte l'arrotondamento della macchina. Con l'altro segno, $\mathbf{v} = (2, 10^{-9})$, e il risultato è corretto fino all'ultima cifra.
:::

## QR con le riflessioni

Sia $A$ una matrice $m \times n$ con $m \ge n$. La prima riflessione $H_1$ manda la prima colonna di $A$ in $\alpha_1\mathbf{e}_1$, quindi $H_1A$ ha zeri sotto il primo elemento. La seconda riflessione agisce solo sugli elementi $2, \dots, m$: la sua normale ha uno 0 in posizione 1, così lascia invariata la riga 1 e conserva gli zeri della colonna 1. Annulla la colonna 2 sotto la diagonale. Dopo $n$ passi (o $n - 1$, se $m = n$) la matrice $R = H_n \cdots H_2H_1A$ è triangolare superiore. Ciascuna $H_k$ è ortogonale e coincide con la propria inversa, quindi
$$ A = H_1H_2 \cdots H_n R = QR, \qquad Q = H_1H_2 \cdots H_n . $$ {#eq:orth-householder-qr}
Qui $Q$ è una matrice ortogonale $m \times m$ per la @prop:orth-matrix-group, e $R$ è una matrice $m \times n$ con zeri sotto la diagonale. Le prime $n$ colonne di $Q$ e le prime $n$ righe di $R$ forniscono una fattorizzazione come nella @def:qr-factorization.

::: algorithm alg:householder-qr (QR di Householder)
1. $R \leftarrow A$, $Q \leftarrow I_m$
2. per $k = 1, \dots, \min(n, m - 1)$:
3. | $\mathbf{x} \leftarrow$ gli elementi $k, \dots, m$ della colonna $k$ di $R$
4. | $\alpha \leftarrow -\operatorname{sign}(x_1)\lVert \mathbf{x} \rVert$, $\mathbf{v} \leftarrow \mathbf{x} - \alpha\mathbf{e}_1$
5. | per ogni colonna $j = k, \dots, n$ di $R$: sostituisci i suoi elementi $k, \dots, m$, diciamo $\mathbf{r}$, con $\mathbf{r} - 2\mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{r})/\mathbf{v}^{\mathsf T}\mathbf{v}$
6. | per ogni riga di $Q$: sostituisci i suoi elementi $k, \dots, m$, diciamo $\mathbf{s}^{\mathsf T}$, con $\mathbf{s}^{\mathsf T} - 2(\mathbf{s}^{\mathsf T}\mathbf{v})\mathbf{v}^{\mathsf T}/\mathbf{v}^{\mathsf T}\mathbf{v}$
7. restituisci $Q$ e $R$
:::

Il passo 5 applica $H_k$ a $R$ e il passo 6 moltiplica $Q$ per $H_k$ a destra, tutti e due senza formare mai $H_k$. La funzione Go `Householder` segue questi passi; Go conta a partire da 0, quindi il ciclo scorre finché `k < n` e `k < m-1`.

```go file=examples/A1/qr/householder.go region=factor
for k := 0; k < n && k < m-1; k++ {
    v, _ := Reflector(Column(r, k)[k:]) // the part of column k on and below the diagonal
    vv := Dot(v, v)
    if vv == 0 {
        continue // that part is already zero
    }
    for j := k; j < n; j++ { // r <- H r, one column at a time
        s := 0.0
        for i := k; i < m; i++ {
            s += v[i-k] * r[i][j]
        }
        for i := k; i < m; i++ {
            r[i][j] -= 2 * s / vv * v[i-k]
        }
    }
    for i := 0; i < m; i++ { // q <- q H, one row at a time
        s := 0.0
        for l := k; l < m; l++ {
            s += q[i][l] * v[l-k]
        }
        for l := k; l < m; l++ {
            q[i][l] -= 2 * s / vv * v[l-k]
        }
    }
}
```

::: example ex:orth-householder-qr (QR di Householder di una matrice $2 \times 2$)
Sia $A = \begin{bmatrix} 3 & 1 \\ 4 & 3 \end{bmatrix}$. La colonna 1 è $(3, 4)$, quindi $\alpha = -5$ e $\mathbf{v} = (8, 4)$, e $H_1$ è la seconda matrice dell'@ex:orth-reflect-34. Allora $H_1(3, 4) = (-5, 0)$ e $H_1(1, 3) = (-0.6 - 2.4, -0.8 + 1.8) = (-3, 1)$:
$$ R = H_1A = \begin{bmatrix} -5 & -3 \\ 0 & 1 \end{bmatrix}, \qquad Q = H_1 = \begin{bmatrix} -0.6 & -0.8 \\ -0.8 & 0.6 \end{bmatrix} . $$
Questi sono i valori che il test di `Householder` verifica. La diagonale di $R$ ha l'elemento $-5 < 0$. Cambia il segno della riga 1 di $R$ e della colonna 1 di $Q$; il prodotto non cambia, perché inserisce $D^2 = I$ con $D = \operatorname{diag}(-1, 1)$. Il risultato è $R = \begin{bmatrix} 5 & 3 \\ 0 & 1 \end{bmatrix}$ e $Q = \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}$. Per il @thm:qr questo deve coincidere con il risultato di Gram-Schmidt, e infatti è così: $\mathbf{q}_1 = (3, 4)/5$, $r_{12} = (1, 3) \cdot \mathbf{q}_1 = 3$, $\mathbf{v}_2 = (1, 3) - 3\mathbf{q}_1 = (-0.8, 0.6)$, $r_{22} = 1$.
:::

## Costo e accuratezza

Il passo 5 allo stadio $k$ opera su un blocco di $m - k + 1$ righe e $n - k + 1$ colonne con circa 4 operazioni per elemento. La somma su $k$ dà circa $2mn^2 - \tfrac23 n^3$ operazioni per $R$, oppure $\tfrac43 n^3$ per una matrice quadrata [@trefethenbau1997, Lezione 10]. Gram-Schmidt richiede circa $2mn^2$. Quindi per una matrice quadrata Householder è più conveniente, mentre per una matrice alta i due costi sono simili. Il passo 6 è lavoro aggiuntivo, e i programmi a cui serve solo $Q^{\mathsf T}\mathbf{b}$ lo omettono: conservano i vettori $\mathbf{v}$ e applicano le riflessioni a $\mathbf{b}$ una alla volta.

La differenza di accuratezza è rilevante. La @fig:loss-of-orthogonality la misura sulle matrici di Hilbert della @sec:cost, le cui colonne sono quasi linearmente dipendenti. Per ogni metodo si calcola $\lVert Q^{\mathsf T}Q - I \rVert$, la radice quadrata della somma dei quadrati degli elementi, che vale 0 per colonne esattamente ortonormali. Il test Go `TestLossOfOrthogonality` fa lo stesso per l'ordine 10 e trova circa $3.5$ per Gram-Schmidt classico, $2.6 \cdot 10^{-4}$ per Gram-Schmidt modificato e $2.5 \cdot 10^{-15}$ per Householder.

::: figure fig:loss-of-orthogonality {fig=a1-loss-of-orthogonality width=0.75}
La perdita di ortogonalità $\lVert Q^{\mathsf T}Q - I \rVert$ della $Q$ calcolata per la matrice di Hilbert di ordine $n$, su una scala di potenze di 10. Gram-Schmidt classico perde tutta l'ortogonalità per $n = 7$, Gram-Schmidt modificato ne conserva qualche cifra, e Householder le conserva tutte per ogni $n$.
:::

Ogni passo di Householder moltiplica per una matrice che è ortogonale a meno dell'arrotondamento, e prodotti di matrici ortogonali restano ortogonali, quindi la $Q$ calcolata è ortogonale fino alle ultime cifre, qualunque sia $A$ [@higham2002, Capitolo 19]. Le colonne prodotte da Gram-Schmidt sono differenze di vettori quasi uguali quando le colonne di $A$ sono vicine alla dipendenza, e il loro arrotondamento non è trascurabile rispetto a quanto resta. Gram-Schmidt modificato perde ortogonalità in proporzione a quanto le colonne sono vicine alla dipendenza; Gram-Schmidt classico può perderla in proporzione al quadrato di tale quantità. Il Capitolo 11 misura la «vicinanza alla dipendenza» con un numero, il numero di condizione, e mostra la stessa distinzione tra le equazioni normali e il QR.

Un terzo modo di ottenere $R$ usa rotazioni al posto delle riflessioni. Una rotazione nel piano di due coordinate, una rotazione di Givens, azzera un elemento alla volta. Costa di più per una matrice piena, ma è il metodo da preferire quando $A$ ha pochi elementi non nulli sotto la diagonale.

::: pitfall pit:orth-householder-form-h
Non formare mai $H$ come matrice $m \times m$. Il prodotto $H\mathbf{r} = \mathbf{r} - 2\mathbf{v}(\mathbf{v}^{\mathsf T}\mathbf{r})/(\mathbf{v}^{\mathsf T}\mathbf{v})$ richiede circa $4m$ operazioni, mentre formare $H$ e moltiplicare per $H$ richiede $m^2$ numeri in memoria e $2m^2$ operazioni per ogni colonna.
:::

::: check chk:householder
1. Trova la riflessione di Householder che manda $(0, 1)$ in $(1, 0)$ e descrivi il suo specchio.
2. Quale $\mathbf{v}$ restituisce `Reflector` per $\mathbf{x} = (-3, 4)$, e dove la riflessione manda $\mathbf{x}$?
3. Perché la seconda riflessione del processo QR conserva gli zeri che la prima ha creato nella colonna 1?
:::
