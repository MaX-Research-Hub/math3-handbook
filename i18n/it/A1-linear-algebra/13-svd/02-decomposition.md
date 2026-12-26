---
title: La decomposizione
source: content/A1-linear-algebra/13-svd/02-decomposition.md
source_hash: "ddaa578b"
translator: agent
reviewed_by: ""
---

I vettori della @prop:ellipse esistono per ogni matrice, quadrata o no, invertibile o no. Cambia solo quanti sono: una matrice di rango $r$ ha $r$ valori singolari positivi, e le altre direzioni vanno in $\mathbf{0}$.

::: definition def:singular-vectors (Vettori singolari)
Sia $A$ una matrice reale $m \times n$ e sia $\sigma > 0$ uno dei suoi valori singolari. I versori $\mathbf{v}$ in $\mathbb{R}^n$ e $\mathbf{u}$ in $\mathbb{R}^m$ tali che
$$ A\mathbf{v} = \sigma\mathbf{u} \qquad\text{e}\qquad A^{\mathsf T}\mathbf{u} = \sigma\mathbf{v} $$
sono un **vettore singolare destro** $\mathbf{v}$ e un **vettore singolare sinistro** $\mathbf{u}$ di $A$ per $\sigma$.
:::

Le due equazioni insieme danno $A^{\mathsf T}A\mathbf{v} = \sigma A^{\mathsf T}\mathbf{u} = \sigma^2\mathbf{v}$ e $AA^{\mathsf T}\mathbf{u} = \sigma^2\mathbf{u}$. Quindi i vettori singolari destri sono autovettori di $A^{\mathsf T}A$, e i vettori singolari sinistri sono autovettori di $AA^{\mathsf T}$, entrambi relativi all'autovalore $\sigma^2$. Nell'esempio della @sec:circle-to-ellipse, $A^{\mathsf T}\mathbf{u}_1 = (3 + 12, 15)/\sqrt{10} = 15(1, 1)/\sqrt{10} = 3\sqrt5\,\mathbf{v}_1$, come richiede la definizione.

::: theorem thm:svd (Decomposizione ai valori singolari)
Sia $A$ una matrice reale $m \times n$ di rango $r$. Esistono matrici ortogonali $U$ di ordine $m$ e $V$ di ordine $n$ e numeri $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_r > 0$ tali che
$$ A = U\Sigma V^{\mathsf T} , \qquad \Sigma = \begin{bmatrix} \operatorname{diag}(\sigma_1, \dots, \sigma_r) & 0 \\ 0 & 0 \end{bmatrix} \quad (m \times n) . $$ {#eq:svd}
I numeri $\sigma_i$ sono i valori singolari positivi di $A$, le colonne $\mathbf{v}_1, \dots, \mathbf{v}_r$ di $V$ e $\mathbf{u}_1, \dots, \mathbf{u}_r$ di $U$ sono i vettori singolari destri e sinistri corrispondenti, e $A\mathbf{v}_i = \mathbf{0}$ per $i > r$.
:::

::: proof
La matrice $A^{\mathsf T}A$ di ordine $n$ è simmetrica. Per il @thm:spectral-real ha una base ortonormale di autovettori $\mathbf{v}_1, \dots, \mathbf{v}_n$, che ordiniamo in modo che gli autovalori decrescano: $\lambda_1 \ge \dots \ge \lambda_n$. Ogni $\lambda_i = \lVert A\mathbf{v}_i \rVert^2 \ge 0$ per l'@eq:svd-length-squared. Sia $s$ il numero di autovalori positivi e poniamo $\sigma_i = \sqrt{\lambda_i}$ e $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$ per $i \le s$. Per l'@eq:svd-images-orthogonal i vettori $\mathbf{u}_1, \dots, \mathbf{u}_s$ sono ortonormali, e $A\mathbf{v}_i = \mathbf{0}$ per $i > s$.

Per il @cor:orth-basis-exists la lista $\mathbf{u}_1, \dots, \mathbf{u}_s$ si estende a una base ortonormale $\mathbf{u}_1, \dots, \mathbf{u}_m$ di $\mathbb{R}^m$. Siano $U$ e $V$ le matrici che hanno queste basi come colonne. Allora $AV$ ha colonne $\sigma_1\mathbf{u}_1, \dots, \sigma_s\mathbf{u}_s, \mathbf{0}, \dots, \mathbf{0}$, e lo stesso vale per $U\Sigma$, colonna per colonna. Quindi $AV = U\Sigma$, e $A = U\Sigma V^{\mathsf T}$ perché $VV^{\mathsf T} = I$.

Resta da mostrare che $s = r$. I vettori $A\mathbf{v}_1, \dots, A\mathbf{v}_n$ generano lo spazio delle colonne $C(A)$, perché i $\mathbf{v}_i$ formano una base di $\mathbb{R}^n$. Tra questi, $\sigma_1\mathbf{u}_1, \dots, \sigma_s\mathbf{u}_s$ sono linearmente indipendenti e gli altri sono nulli. Quindi $s = \dim C(A) = r$. Infine, $A^{\mathsf T}\mathbf{u}_i = A^{\mathsf T}A\mathbf{v}_i/\sigma_i = \sigma_i\mathbf{v}_i$, quindi i $\mathbf{u}_i$ e i $\mathbf{v}_i$ sono vettori singolari.
:::

::: lean thm:svd
:::

::: definition def:svd (Decomposizione ai valori singolari)
Una scomposizione di $A$ come nell'@eq:svd è una **decomposizione ai valori singolari** di $A$, e le colonne di $U$ e di $V$ sono i suoi vettori singolari sinistri e destri. Tenendo solo le prime $r$ colonne di $U$ e di $V$ si ottiene la **decomposizione ai valori singolari ridotta**
$$ A = U_r\Sigma_rV_r^{\mathsf T} = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \sigma_2\mathbf{u}_2\mathbf{v}_2^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T} , $$ {#eq:svd-reduced}
con $U_r$ di dimensione $m \times r$, $\Sigma_r = \operatorname{diag}(\sigma_1, \dots, \sigma_r)$ e $V_r$ di dimensione $n \times r$.
:::

La decomposizione è spesso chiamata SVD. La forma ridotta elimina le colonne di $U$ e $V$ che moltiplicano gli zeri di $\Sigma$. Queste colonne non cambiano il prodotto, ma completano le basi, e la @sec:reading-the-svd le farà lavorare. La @fig:svd-factors mostra le dimensioni dei fattori. I programmi usano anche la forma sottile, con $p = \min(m, n)$ colonne in $U$ e $V$ e $\Sigma$ di ordine $p$, che sta tra la forma completa e quella ridotta.

::: figure fig:svd-factors {fig=a1-svd-factors width=0.8}
Le dimensioni di $A = U\Sigma V^{\mathsf T}$ per una matrice alta di rango 3 ($6 \times 4$), una matrice quadrata invertibile ($4 \times 4$) e una matrice larga di rango 3 ($3 \times 5$). Le colonne scure di $U$ e le righe scure di $V^{\mathsf T}$ formano la decomposizione ridotta. Quelle chiare moltiplicano le righe e le colonne nulle di $\Sigma$, i cui unici elementi non nulli sono i valori singolari scuri $\sigma_1, \dots, \sigma_r$.
:::

::: example ex:svd-square
Per $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ i vettori della @sec:circle-to-ellipse danno
$$ A = U\Sigma V^{\mathsf T} = \frac{1}{\sqrt{10}}\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 3\sqrt5 & 0 \\ 0 & \sqrt5 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix} . $$
Moltiplichiamo per verificare: il prodotto dei due scalari è $1/\sqrt{20}$, e $\begin{bmatrix} 1 & -3 \\ 3 & 1 \end{bmatrix}\begin{bmatrix} 3\sqrt5 & 3\sqrt5 \\ -\sqrt5 & \sqrt5 \end{bmatrix} = \sqrt5\begin{bmatrix} 6 & 0 \\ 8 & 10 \end{bmatrix}$, e $\sqrt5/\sqrt{20} = \tfrac12$. Sia $U$ che $V$ sono rotazioni, come mostra la @fig:svd-opening. Il determinante è $\det A = 15 = \sigma_1\sigma_2$, poiché $\det U = \det V = 1$.
:::

::: example ex:svd-tall
Prendiamo la matrice alta $B = \begin{bmatrix} 1 & 1 \\ 0 & 1 \\ 1 & 0 \end{bmatrix}$ di rango 2. Allora $B^{\mathsf T}B = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ ha autovalori 3 e 1, con $\mathbf{v}_1 = (1, 1)/\sqrt2$ e $\mathbf{v}_2 = (-1, 1)/\sqrt2$. Quindi $\sigma_1 = \sqrt3$ e $\sigma_2 = 1$, e
$$ \mathbf{u}_1 = \frac{B\mathbf{v}_1}{\sqrt3} = \frac{1}{\sqrt6}\begin{bmatrix} 2 \\ 1 \\ 1 \end{bmatrix} , \qquad \mathbf{u}_2 = \frac{B\mathbf{v}_2}{1} = \frac{1}{\sqrt2}\begin{bmatrix} 0 \\ 1 \\ -1 \end{bmatrix} . $$
La decomposizione ridotta è $B = \sqrt3\,\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \mathbf{u}_2\mathbf{v}_2^{\mathsf T}$. Per quella completa, $\mathbf{u}_3$ è un versore ortogonale a $\mathbf{u}_1$ e $\mathbf{u}_2$, per esempio $\mathbf{u}_3 = (1, -1, -1)/\sqrt3$. Questo vettore genera lo spazio nullo sinistro: $B^{\mathsf T}\mathbf{u}_3 = \mathbf{0}$.
:::

La decomposizione non è unica. I due vettori di una coppia $\mathbf{u}_i$, $\mathbf{v}_i$ possono cambiare segno insieme. Quando un valore singolare si ripete, qualsiasi base ortonormale del suo autospazio di $A^{\mathsf T}A$ va bene, come per la matrice identità, dove $U = V$ può essere qualsiasi matrice ortogonale. I valori singolari invece sono unici, perché derivano dagli autovalori di $A^{\mathsf T}A$.

::: pitfall pit:svd-independent-u
Non calcolare $U$ dagli autovettori di $AA^{\mathsf T}$ e $V$ da quelli di $A^{\mathsf T}A$ separatamente. Gli autovettori sono determinati solo a meno di segno, e una coppia sbagliata di segni dà $U\Sigma V^{\mathsf T} \neq A$. Per $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$, la scelta $\mathbf{u}_1 = -(1, 3)/\sqrt{10}$ con $\mathbf{v}_1 = (1, 1)/\sqrt2$ è una coppia di autovettori di entrambe le matrici, ma dà $-A$ nel primo termine. Prendi prima $\mathbf{v}_i$, e poi $\mathbf{u}_i = A\mathbf{v}_i/\sigma_i$.
:::

## Calcolo della decomposizione

La dimostrazione suggerisce un metodo: formare $A^{\mathsf T}A$, trovare i suoi autovalori e autovettori, e prendere le radici quadrate. In aritmetica esatta è corretto. Con i numeri in virgola mobile può perdere tutte le cifre dei valori singolari piccoli. Il motivo è che formare $A^{\mathsf T}A$ eleva al quadrato i valori singolari. Un valore singolare $10^{-9}$ diventa l'autovalore $10^{-18}$, che scompare quando viene sommato a 1, poiché un `float64` conserva circa 16 cifre.

::: example ex:svd-lauchli
La matrice di Läuchli,
$$ A = \begin{bmatrix} 1 & 1 \\ \varepsilon & 0 \\ 0 & \varepsilon \end{bmatrix} , \qquad A^{\mathsf T}A = \begin{bmatrix} 1 + \varepsilon^2 & 1 \\ 1 & 1 + \varepsilon^2 \end{bmatrix} , $$
ha valori singolari $\sqrt{2 + \varepsilon^2}$ e $\varepsilon$, poiché $A^{\mathsf T}A$ ha autovalori $2 + \varepsilon^2$ e $\varepsilon^2$. Con $\varepsilon = 10^{-9}$, l'elemento calcolato $1 + \varepsilon^2$ è esattamente 1. La matrice $A^{\mathsf T}A$ calcolata è la matrice singolare $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, e il metodo restituisce $\sigma_2 = 0$, senza nessuna cifra corretta. Eppure $A$ non è affatto singolare in questo senso: le sue due colonne sono indipendenti, con un angolo di circa $10^{-9}$ radianti.
:::

Un buon metodo lavora direttamente su $A$ e la modifica solo con matrici ortogonali, che conservano le lunghezze e quindi non ingrandiscono gli errori di arrotondamento. Il metodo del pacchetto Go è il metodo di Jacobi unilaterale di Hestenes [@hestenes1958]. Applica rotazioni piane alle colonne di $A$ finché le colonne non sono ortogonali tra loro. Se $AV = W$ ha colonne ortogonali $\mathbf{w}_1, \dots, \mathbf{w}_n$ e $V$ è ortogonale, allora $\sigma_i = \lVert \mathbf{w}_i \rVert$, le colonne $\mathbf{u}_i = \mathbf{w}_i/\sigma_i$ sono ortonormali, e $A = W V^{\mathsf T} = U\Sigma V^{\mathsf T}$.

Una rotazione agisce su due colonne $\mathbf{w}_p$ e $\mathbf{w}_q$. È la rotazione del metodo di Jacobi della @sec:rayleigh, applicata alla parte $2 \times 2$ della matrice $W^{\mathsf T}W$ relativa a $p$ e $q$:
$$ \begin{bmatrix} \alpha & \gamma \\ \gamma & \beta \end{bmatrix} = \begin{bmatrix} \mathbf{w}_p \cdot \mathbf{w}_p & \mathbf{w}_p \cdot \mathbf{w}_q \\ \mathbf{w}_p \cdot \mathbf{w}_q & \mathbf{w}_q \cdot \mathbf{w}_q \end{bmatrix} . $$
Le nuove colonne sono $c\,\mathbf{w}_p - s\,\mathbf{w}_q$ e $s\,\mathbf{w}_p + c\,\mathbf{w}_q$, e il loro prodotto scalare è $cs(\alpha - \beta) + (c^2 - s^2)\gamma$. Come nell'@eq:jacobi-angle, è nullo per $t = s/c$ con $\zeta = (\beta - \alpha)/(2\gamma)$ e
$$ t = \frac{\operatorname{sign}\zeta}{|\zeta| + \sqrt{\zeta^2 + 1}} , \qquad c = \frac{1}{\sqrt{t^2 + 1}} , \qquad s = tc . $$ {#eq:svd-jacobi-angle}
La stessa rotazione agisce sulle colonne $p$ e $q$ di $V$, che parte dall'identità.

::: algorithm alg:svd-jacobi (Metodo di Jacobi unilaterale)
1. poni $W = A$ e $V = I$
2. ripeti le passate finché nessuna coppia di colonne di $W$ richiede una rotazione
3. | per ogni coppia $p < q$
4. | | se $\mathbf{w}_p$ e $\mathbf{w}_q$ non sono ortogonali, trova $c$, $s$ con l'@eq:svd-jacobi-angle
5. | | ruota le colonne $p$, $q$ di $W$ e di $V$
6. poni $\sigma_j = \lVert \mathbf{w}_j \rVert$ e $\mathbf{u}_j = \mathbf{w}_j/\sigma_j$ per $\sigma_j > 0$
7. ordina i $\sigma_j$ in ordine decrescente, con le colonne di $U$ e $V$
:::

In Go la rotazione calcola i tre prodotti scalari e trasforma le due colonne. Una coppia è considerata ortogonale quando $|\gamma| \le \text{tol}\sqrt{\alpha\beta}$, oppure quando $\gamma$ è al livello degli errori di arrotondamento dell'intera matrice: le colonne già nulle entro l'arrotondamento non richiedono ulteriore lavoro.

```go file=examples/A1/svd/svd.go region=rotate
alpha, beta, gamma := 0.0, 0.0, 0.0 // the entries pp, qq, pq of U^T U
for i := range u {
    alpha += u[i][p] * u[i][p]
    beta += u[i][q] * u[i][q]
    gamma += u[i][p] * u[i][q]
}
if math.Abs(gamma) <= tol*math.Sqrt(alpha*beta) || math.Abs(gamma) <= floor {
    return false
}
zeta := (beta - alpha) / (2 * gamma)
t := 1 / (math.Abs(zeta) + math.Sqrt(zeta*zeta+1))
if zeta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
for i := range u {
    uip, uiq := u[i][p], u[i][q]
    u[i][p], u[i][q] = c*uip-s*uiq, s*uip+c*uiq
}
for i := range v {
    vip, viq := v[i][p], v[i][q]
    v[i][p], v[i][q] = c*vip-s*viq, s*vip+c*viq
}
return true
```

La funzione `SVD` lavora su una matrice con almeno tante righe quante colonne; per una matrice larga scompone $A^{\mathsf T} = V\Sigma^{\mathsf T}U^{\mathsf T}$ e scambia i ruoli di $U$ e $V$. Fa passate finché in una passata intera non c'è più alcuna rotazione, e poi legge i valori singolari come lunghezze delle colonne.

```go file=examples/A1/svd/svd.go region=sweep
m, n := len(a), len(a[0])
u, v = clone(a), zeros(n, n)
for i := range v {
    v[i][i] = 1
}
tol := float64(m) * 1e-16
floor := 0.0 // (tol times the Frobenius norm of a), squared
for i := range a {
    for j := range a[i] {
        floor += a[i][j] * a[i][j]
    }
}
floor *= tol * tol
for sweeps = 1; sweeps <= 40; sweeps++ {
    rotated := false
    for p := 0; p < n-1; p++ { // one sweep: every pair p < q once
        for q := p + 1; q < n; q++ {
            if rotate(u, v, p, q, tol, floor) {
                rotated = true
            }
        }
    }
    if !rotated {
        break
    }
}
sigma = make([]float64, n)
for j := range sigma { // the lengths of the columns are the singular values
    for i := 0; i < m; i++ {
        sigma[j] += u[i][j] * u[i][j]
    }
    sigma[j] = math.Sqrt(sigma[j])
    for i := 0; i < m && sigma[j] > 0; i++ {
        u[i][j] /= sigma[j]
    }
}
sortColumns(u, sigma, v)
return u, sigma, v, sweeps
```

Sulla matrice di Läuchli, la prima rotazione ha $\alpha = \beta = 1$ e $\gamma = 1$, quindi $\zeta = 0$, $t = 1$ e $c = s = 1/\sqrt2$. La nuova prima colonna è $(\mathbf{w}_1 - \mathbf{w}_2)/\sqrt2 = (0, \varepsilon, -\varepsilon)/\sqrt2$, di lunghezza esattamente $\varepsilon$. La sottrazione $1 - 1$ è esatta, e nessuna cifra di $\varepsilon$ viene persa. Il test del pacchetto misura entrambi i modi:

```go file=examples/A1/svd/svd_test.go region=lauchli
const eps = 1e-9
a := Matrix{{1, 1}, {eps, 0}, {0, eps}}
// The way through A^T A: its entries are 1 + eps², 1, 1, 1 + eps².
ata := mul(Transpose(a), a)
if ata[0][0] != 1 { // 1 + 1e-18 rounds to 1
    t.Fatalf("A^T A = %v", ata)
}
// The eigenvalues of [[p, 1], [1, p]] are p + 1 and p - 1.
lambda2 := ata[0][0] - ata[0][1]
if lambda2 != 0 {
    t.Fatalf("lambda2 = %g", lambda2)
}
// The way through one-sided Jacobi, on A itself.
_, sigma, _, _ := SVD(a)
if math.Abs(sigma[1]-eps) > 1e-15*eps {
    t.Fatalf("sigma2 = %g, want %g", sigma[1], eps)
}
```

Il test passa: la strada per $A^{\mathsf T}A$ dà $\sigma_2 = 0$, mentre il metodo di Jacobi unilaterale dà $\sigma_2 = 10^{-9}$ con un errore di una parte su $10^{15}$. Gli altri test verificano $A = U\Sigma V^{\mathsf T}$, $U^{\mathsf T}U = I$ e $V^{\mathsf T}V = I$ su matrici casuali di diverse dimensioni. Una passata esegue $n(n - 1)/2$ rotazioni di circa $7m + 4n$ moltiplicazioni ciascuna. Poche passate bastano per una matrice casuale, perché la convergenza diventa quadratica, come per il metodo di Jacobi simmetrico. Per l'immagine $128 \times 128$ della @sec:image-compression servono 13 passate.

Librerie come LAPACK usano un metodo diverso, dovuto a Golub e Kahan [@golub1965]. Prima riduce $A$ a una matrice bidagonale con riflessioni di Householder, come nella @sec:householder, e poi trova i valori singolari della matrice bidagonale con una variante dell'algoritmo QR. È più veloce per matrici grandi, e anch'esso non forma mai $A^{\mathsf T}A$ [@golubvanloan2013, Capitolo 8]. Il metodo di Jacobi unilaterale è più lento ma più breve, e trova i valori singolari piccoli con alta precisione relativa.

::: check chk:svd-decomposition
1. Trova la SVD di $A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, nella forma completa e in quella ridotta.
2. Verifica che $\mathbf{u}_2 = (-3, 1)/\sqrt{10}$ e $\mathbf{v}_2 = (-1, 1)/\sqrt2$ soddisfano entrambe le equazioni della @def:singular-vectors per $A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}$ e $\sigma_2 = \sqrt5$.
3. Una matrice ha un valore singolare $10^{-10}$ e un valore singolare 1. Quali autovalori ha $A^{\mathsf T}A$, e che cosa succede a quello piccolo in `float64`?
:::
