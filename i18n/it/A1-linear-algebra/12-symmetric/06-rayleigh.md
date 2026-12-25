---
title: Il quoziente di Rayleigh e il metodo di Jacobi
source: content/A1-linear-algebra/12-symmetric/06-rayleigh.md
source_hash: "ea06b9a1"
translator: agent
reviewed_by: ""
---

L'energia $\mathbf{x}^{\mathsf T}A\mathbf{x}$ cresce con la lunghezza di $\mathbf{x}$: raddoppiare $\mathbf{x}$ la moltiplica per 4. Dividendo per il quadrato della lunghezza, quello che resta dipende solo dalla direzione di $\mathbf{x}$.

::: definition def:rayleigh-quotient (Quoziente di Rayleigh)
Il **quoziente di Rayleigh** di una matrice simmetrica $A$ in un vettore $\mathbf{x} \neq \mathbf{0}$ è
$$ R(\mathbf{x}) = \frac{\mathbf{x}^{\mathsf T}A\mathbf{x}}{\mathbf{x}^{\mathsf T}\mathbf{x}} . $$
:::

In un autovettore, $A\mathbf{q} = \lambda\mathbf{q}$ dà $R(\mathbf{q}) = \lambda\,\mathbf{q}^{\mathsf T}\mathbf{q}/\mathbf{q}^{\mathsf T}\mathbf{q} = \lambda$. Tra gli autovettori, $R$ assume valori compresi tra gli autovalori.

::: theorem thm:rayleigh (Rayleigh)
Sia $A$ simmetrica con autovalori $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$ e autovettori ortonormali $\mathbf{q}_1, \dots, \mathbf{q}_n$. Per ogni $\mathbf{x} \neq \mathbf{0}$,
$$ \lambda_n \le R(\mathbf{x}) \le \lambda_1 . $$
Il massimo $\lambda_1$ è raggiunto in $\mathbf{x} = \mathbf{q}_1$, e il minimo $\lambda_n$ in $\mathbf{x} = \mathbf{q}_n$.
:::

::: proof
Con $\mathbf{y} = Q^{\mathsf T}\mathbf{x}$, il @cor:principal-axes dà $\mathbf{x}^{\mathsf T}A\mathbf{x} = \sum_k \lambda_ky_k^2$, e $\mathbf{x}^{\mathsf T}\mathbf{x} = \mathbf{y}^{\mathsf T}\mathbf{y} = \sum_k y_k^2$ perché $Q$ conserva le lunghezze. Quindi
$$ R(\mathbf{x}) = \frac{\lambda_1y_1^2 + \dots + \lambda_ny_n^2}{y_1^2 + \dots + y_n^2} , $$
una media pesata degli autovalori con pesi $y_k^2 \ge 0$, non tutti nulli. Una media è compresa tra il più piccolo e il più grande dei valori di cui si fa la media. In $\mathbf{x} = \mathbf{q}_1$ il vettore $\mathbf{y}$ è $\mathbf{e}_1$, e $R = \lambda_1$; in $\mathbf{q}_n$, $R = \lambda_n$.
:::

::: lean thm:rayleigh
:::

Il teorema trasforma l'autovalore maggiore nella soluzione di un problema di massimo: $\lambda_1$ è la massima energia di un versore. Sulla sfera unitaria, $R$ è l'energia stessa. La @fig:rayleigh-sphere colora la sfera secondo $R$ per $A = \operatorname{diag}(3, 2, 1)$. I punti più scuri sono $\pm\mathbf{e}_1$ e i più chiari sono $\pm\mathbf{e}_3$. In $\mathbf{e}_2$ il quoziente non è né un massimo né un minimo: cresce verso $\mathbf{e}_1$ e decresce verso $\mathbf{e}_3$. L'autovalore intermedio è un valore di sella, e l'@exr:sym-courant-fischer mostra come ottenerlo con un massimo e un minimo insieme.

::: figure fig:rayleigh-sphere {fig=a1-rayleigh-sphere width=0.5}
Il quoziente di Rayleigh $3x^2 + 2y^2 + z^2$ di $A = \operatorname{diag}(3, 2, 1)$ sulla sfera unitaria, più scuro per valori maggiori. È massimo nell'autovettore $\mathbf{e}_1$, minimo in $\mathbf{e}_3$, e ha una sella in $\mathbf{e}_2$.
:::

Il teorema dà stime degli autovalori anche senza conoscere alcun autovettore. Qualunque vettore dà una stima dal basso per $\lambda_1$ e una stima dall'alto per $\lambda_n$. Per la matrice $K$ dell'@ex:sym-second-difference, $\mathbf{x} = (1, 1, 1)$ dà $R = (2 + 2 + 2 - 2 - 2)/3 = \tfrac23$, quindi $\lambda_3 \le 0.667$, mentre il valore esatto è $2 - \sqrt2 \approx 0.586$. Gli elementi diagonali sono i valori $R(\mathbf{e}_i) = a_{ii}$, quindi ogni elemento diagonale è compreso tra $\lambda_n$ e $\lambda_1$.

Il quoziente è una buona stima anche a partire da un vettore approssimato. Sia $\mathbf{x} = \mathbf{q}_1 + \varepsilon\mathbf{w}$ con un versore $\mathbf{w}$ ortogonale a $\mathbf{q}_1$. Allora $\mathbf{x}^{\mathsf T}A\mathbf{x} = \lambda_1 + \varepsilon^2\mathbf{w}^{\mathsf T}A\mathbf{w}$, perché i termini misti sono $2\varepsilon\,\mathbf{w}^{\mathsf T}A\mathbf{q}_1 = 2\varepsilon\lambda_1\,\mathbf{w} \cdot \mathbf{q}_1 = 0$, e $\mathbf{x}^{\mathsf T}\mathbf{x} = 1 + \varepsilon^2$. Quindi
$$ R(\mathbf{x}) - \lambda_1 = \frac{\varepsilon^2\,(R(\mathbf{w}) - \lambda_1)}{1 + \varepsilon^2} . $$
Un errore $\varepsilon$ nel vettore produce un errore dell'ordine di $\varepsilon^2$ nell'autovalore: un vettore corretto a 3 cifre dà un autovalore corretto a circa 6 cifre.

## Il metodo di Jacobi

Nel 1846 Jacobi calcolò gli autovalori di matrici simmetriche che venivano dalle orbite dei pianeti, con una sequenza di rotazioni [@jacobi1846]. Ogni rotazione agisce nel piano di due coordinate $p < q$ e annulla l'elemento $a_{pq}$. La matrice di rotazione $J$ è l'identità tranne in quattro elementi,
$$ j_{pp} = j_{qq} = c , \qquad j_{pq} = s , \qquad j_{qp} = -s , \qquad c^2 + s^2 = 1 , $$
e il metodo sostituisce $A$ con $J^{\mathsf T}AJ$, che ha gli stessi autovalori ed è di nuovo simmetrica. Il nuovo elemento in posizione $(p, q)$ è $cs(a_{pp} - a_{qq}) + (c^2 - s^2)a_{pq}$. Dividendo per $c^2a_{pq}$ e ponendo $t = s/c$ e $\tau = (a_{qq} - a_{pp})/(2a_{pq})$, l'elemento è nullo quando
$$ t^2 + 2\tau t - 1 = 0 , \qquad t = \frac{\operatorname{sign}\tau}{|\tau| + \sqrt{\tau^2 + 1}} , $$ {#eq:jacobi-angle}
la radice minore in valore assoluto, che tiene l'angolo di rotazione entro $45^\circ$. Allora $c = 1/\sqrt{t^2 + 1}$ e $s = tc$.

Sia $\operatorname{off}(A)$ la radice quadrata della somma dei quadrati degli elementi fuori dalla diagonale. Una rotazione modifica solo le righe e le colonne $p$ e $q$. Il blocco $2 \times 2$ $\begin{bmatrix} a_{pp} & a_{pq} \\ a_{pq} & a_{qq} \end{bmatrix}$ diventa diagonale con gli stessi autovalori, quindi per l'@eq:sym-sum-squares la sua diagonale guadagna $2a_{pq}^2$ nella somma dei quadrati. L'intera matrice conserva la somma dei quadrati, sempre per l'@eq:sym-sum-squares, poiché i suoi autovalori non cambiano. Quindi ogni rotazione riduce $\operatorname{off}(A)^2$ esattamente di $2a_{pq}^2$. Rotazioni successive possono rendere non nulli alcuni elementi già annullati, ma $\operatorname{off}(A)$ diminuisce a ogni passo e tende a 0. La diagonale tende agli autovalori, e il prodotto delle rotazioni tende alla matrice $Q$ degli autovettori.

::: algorithm alg:jacobi-eigen (Metodo di Jacobi ciclico)
1. poni $V = I$
2. finché $\operatorname{off}(A)$ è maggiore della tolleranza
3. | per ogni coppia $p < q$, riga per riga
4. | | se $a_{pq} \neq 0$, calcola $c$ e $s$ con l'@eq:jacobi-angle
5. | | sostituisci $A$ con $J^{\mathsf T}AJ$ e $V$ con $VJ$
6. restituisci la diagonale di $A$ e $V$
:::

Un giro completo su tutte le coppie è una [passata]{.idx}. La rotazione in Go modifica due colonne e poi due righe di $A$ e due colonne di $V$, senza formare esplicitamente $J$. Richiede circa $12n$ moltiplicazioni.

```go file=examples/A1/jacobi/jacobi.go region=rotation
if a[p][q] == 0 {
    return
}
theta := (a[q][q] - a[p][p]) / (2 * a[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1)) // tan of the angle
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
s := t * c
for k := range a { // columns p and q of a J
    akp, akq := a[k][p], a[k][q]
    a[k][p], a[k][q] = c*akp-s*akq, s*akp+c*akq
}
for k := range a { // rows p and q of J^T (a J)
    apk, aqk := a[p][k], a[q][k]
    a[p][k], a[q][k] = c*apk-s*aqk, s*apk+c*aqk
}
a[p][q], a[q][p] = 0, 0 // zero in exact arithmetic
for k := range v {      // the eigenvectors collect the rotations
    vkp, vkq := v[k][p], v[k][q]
    v[k][p], v[k][q] = c*vkp-s*vkq, s*vkp+c*vkq
}
```

Le passate si ripetono finché la parte fuori dalla diagonale è trascurabile rispetto alla grandezza della matrice:

```go file=examples/A1/jacobi/jacobi.go region=sweep
n := len(a0)
a := clone(a0)
v = make(Matrix, n)
for i := range v {
    v[i] = make([]float64, n)
    v[i][i] = 1
}
size := 0.0
for i := range a {
    for j := range a[i] {
        size += a[i][j] * a[i][j]
    }
}
size = math.Sqrt(size)
for sweeps = 0; sweeps < 30 && Off(a) > tol*size; sweeps++ {
    for p := 0; p < n-1; p++ { // one sweep: every pair p < q once
        for q := p + 1; q < n; q++ {
            rotate(a, v, p, q)
        }
    }
}
vals = make([]float64, n)
for i := range vals {
    vals[i] = a[i][i]
}
return vals, v, sweeps
```

La @fig:jacobi-sweeps segue $\operatorname{off}(A)$ per due matrici casuali. Le prime passate fanno pochi progressi. Poi il valore cala rapidamente: una volta che gli elementi fuori dalla diagonale sono piccoli, ogni passata porta la loro grandezza circa al suo quadrato, quindi il numero di cifre corrette raddoppia da una passata alla successiva. I test del pacchetto verificano $A = V\Lambda V^{\mathsf T}$ e $V^{\mathsf T}V = I$ per una matrice simmetrica casuale di ordine 50, a cui servono 8 passate per portare $\operatorname{off}(A)$ sotto $10^{-15}$ volte la grandezza di $A$.

::: figure fig:jacobi-sweeps {fig=a1-jacobi-sweeps width=0.8}
$\log_{10}$ di $\operatorname{off}(A)/\operatorname{off}(A_0)$ dopo ogni passata del metodo di Jacobi ciclico, per matrici simmetriche casuali di ordine 10 (tratteggiata) e 50 (continua). Dopo l'ultimo punto il valore calcolato è esattamente 0, indicato dalle frecce tratteggiate: gli elementi rimasti fuori dalla diagonale sono annullati dall'arrotondamento.
:::

Una passata comprende circa $n^2/2$ rotazioni e richiede circa $6n^3$ moltiplicazioni, e per una matrice servono da 6 a 10 passate. Programmi per matrici di grandi dimensioni usano un metodo più rapido: riducono prima $A$ a una matrice tridiagonale con passi ortogonali e poi applicano l'algoritmo QR [@trefethenbau1997, Lectures 26-29]. Il metodo di Jacobi resta in uso perché è breve da programmare e funziona bene in parallelo: rotazioni su coppie di coordinate disgiunte possono essere eseguite simultaneamente.

::: check chk:sym-rayleigh
1. Calcola $R(\mathbf{x})$ per $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ in $\mathbf{x} = (1, 0)$, $(1, 1)$ e $(1, -1)$. Quali valori sono autovalori?
2. Usa $\mathbf{x} = (1, 1, 1)$ per trovare una stima dal basso dell'autovalore maggiore della matrice dell'@ex:sym-three-eigen. Si può migliorare?
3. Una rotazione di Jacobi viene applicata a $\begin{bmatrix} 3 & 2 \\ 2 & 0 \end{bmatrix}$. Qual è il risultato, senza calcolare $c$ e $s$?
:::
