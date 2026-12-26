---
title: Famiglie commutanti
source: content/A2-advanced-linear-algebra/09-spectral/05-spec-commuting.md
source_hash: "81f7bdbe"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha mostrato che due operatori diagonalizzabili hanno una base comune di autovettori esattamente quando commutano (@thm:inv-simultaneous-diagonal). Per gli operatori normali la base comune può essere ortonormale. Questo dà un modo per diagonalizzare una matrice normale usando solo strumenti per matrici hermitiane.

## Una base ortonormale per una famiglia

::: theorem thm:spec-commuting (Operatori normali commutanti) {lean="none: Mathlib has a common basis of eigenvectors for commuting symmetric operators, but not for commuting normal operators on a complex space"}
Sia $\mathcal{F}$ un insieme di operatori normali su uno spazio con prodotto scalare complesso $V$ a dimensione finita, con $ST = TS$ per ogni $S$ e $T$ in $\mathcal{F}$. Allora $V$ ammette una base ortonormale di vettori che sono autovettori di ogni operatore in $\mathcal{F}$. Viceversa, gli operatori con una base comune ortonormale di autovettori sono normali e commutano.
:::

::: proof
Il viceversa vale per il @thm:spec-complex e perché le matrici diagonali commutano. Per l'enunciato principale procediamo per induzione su $\dim V$. Se ogni operatore di $\mathcal{F}$ è un multiplo di $I$, qualsiasi base ortonormale va bene. Altrimenti prendiamo $S$ in $\mathcal{F}$ che non sia un multiplo di $I$. I suoi autospazi $E_1, \dots, E_m$ sono ortogonali, la loro somma è $V$, e ciascuno ha dimensione minore di $\dim V$.

Sia $T$ in $\mathcal{F}$. Poiché $ST = TS$, ogni $E_k$ è invariante per $T$ (@prop:inv-commuting-eigenspaces). Le aggiunte soddisfano $T^*S^* = S^*T^*$, e per l'@eq:spec-decomposition gli autospazi di $S^*$ sono gli stessi $E_k$. Quindi ogni $E_k$ è invariante anche per $T^*$. Quindi la restrizione di $T$ a $E_k$ ha aggiunta $T^*|_{E_k}$, ed è normale. Le restrizioni a $E_k$ degli operatori di $\mathcal{F}$ commutano. Per l'ipotesi induttiva, $E_k$ ha una base ortonormale di autovettori comuni. Uniamo queste basi per $k = 1, \dots, m$.
:::

La @fig:spec-commuting illustra il teorema per due matrici simmetriche di ordine 2.

::: figure fig:spec-commuting {fig=a2-spec-commuting width=0.95}
La circonferenza goniometrica (in grigio) e le sue immagini tramite matrici simmetriche. A sinistra: $S = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ (colorata) e $T = \frac14\begin{pmatrix} 5 & -3 \\ -3 & 5 \end{pmatrix}$ commutano, ed entrambe le ellissi hanno gli assi sulle due diagonali. A destra: $R = \operatorname{diag}(2.5, 0.8)$ non commuta con $S$, e i suoi assi sono gli assi coordinati.
:::

Una somma e un prodotto di due operatori normali commutanti sono normali: nella base comune entrambi sono diagonali. Questo risolve il problema del @pit:spec-normal-sum.

## Diagonalizzazione tramite le parti hermitiane

Sia $T = A + iB$ la decomposizione cartesiana di un operatore normale. Per la @sec:spec-normal, $A$ e $B$ commutano. Il @thm:spec-commuting dà una base ortonormale $u_1, \dots, u_n$ con $Au_k = a_ku_k$ e $Bu_k = b_ku_k$, e allora $Tu_k = (a_k + ib_k)u_k$. Quindi basta diagonalizzare insieme le due matrici hermitiane $A$ e $B$.

C'è un modo breve per farlo. Fissiamo un numero reale $c$ e poniamo $H = A + cB$, una matrice hermitiana. Ogni $u_k$ è un autovettore di $H$ con autovalore $a_k + cb_k$. Due autovalori distinti $a_k + ib_k \neq a_l + ib_l$ di $T$ danno lo stesso autovalore di $H$ solo quando $c = (a_k - a_l)/(b_l - b_k)$. Scegliamo $c$ lontano da questi valori. Allora ogni autospazio di $H$ è un autospazio di $T$, e qualsiasi base ortonormale di autovettori di $H$ diagonalizza $T$.

::: algorithm alg:spec-normal-diag (Diagonalizzazione unitaria di una matrice normale)
1. ingressi: una matrice normale $T$ di dimensione $n \times n$ e un numero reale $c$
2. $A \leftarrow (T + T^*)/2$ e $B \leftarrow (T - T^*)/(2i)$
3. $H \leftarrow A + cB$
4. trova una matrice unitaria $U$ con $U^*HU$ diagonale, con il metodo di Jacobi per matrici hermitiane
5. per $k = 1, \dots, n$:
6. | $\lambda_k \leftarrow \langle u_k, Tu_k \rangle$, dove $u_k$ è la colonna $k$ di $U$
7. restituisci $U$ e $\lambda_1, \dots, \lambda_n$
:::

Il passo 4 usa il metodo di Jacobi di A1 (@alg:jacobi-eigen), con una modifica per elementi complessi. Prima di ogni rotazione nel piano, un fattore $e^{-i\varphi}$ su una coordinata rende reale l'elemento $h_{pq} = re^{i\varphi}$. Il pacchetto Go `normal` prende il numero irrazionale $c = 0.618\dots$, che evita i valori problematici per le matrici dei suoi test.

```go file=examples/A2/normal/normal.go region=diagonalize
ts := cmat.ConjTranspose(t)
h := cmat.Zero(n, n) // h = A + cB
for j := 0; j < n; j++ {
    for k := 0; k < n; k++ {
        a := (t[j][k] + ts[j][k]) / 2  // the entry of A
        b := (t[j][k] - ts[j][k]) / 2i // the entry of B
        h[j][k] = a + Mix*b
    }
}
_, u, err := EigHermitian(h, tol)
if err != nil {
    return nil, nil, err
}
tu, _ := cmat.Mul(t, u)
lambda := make([]complex128, n)
for k := range lambda {
    col := make([]complex128, n)
    for i := range col {
        col[i] = u[i][k]
    }
    tcol := make([]complex128, n)
    for i := range tcol {
        tcol[i] = tu[i][k]
    }
    lambda[k] = cmat.Inner(col, tcol) // <u_k, T u_k>
}
```

I test diagonalizzano l'@ex:spec-complex-2, matrici normali casuali con autovalori ripetuti, e la matrice di Fourier $U$ di ordine 8 della @sec:cip-fourier. Quest'ultima ha solo gli autovalori $1$, $-1$, $i$ e $-i$, con le molteplicità 3, 2, 2 e 1.

## Matrici circolanti

Una [matrice circolante]{.idx} ha ogni riga uguale alla riga superiore spostata di una posizione a destra, e l'elemento che esce rientra a sinistra:
$$ C = \begin{pmatrix} c_0 & c_1 & c_2 & c_3 \\ c_3 & c_0 & c_1 & c_2 \\ c_2 & c_3 & c_0 & c_1 \\ c_1 & c_2 & c_3 & c_0 \end{pmatrix} = c_0I + c_1S + c_2S^2 + c_3S^3 , $$
dove $S$ è la circolante con $c_1 = 1$ e tutti gli altri $c_j = 0$. Lo shift $S$ è unitario, quindi è normale, e ogni circolante è un polinomio in $S$. Quindi tutte le circolanti di ordine $N$ sono normali e commutano tra loro. Per il @thm:spec-commuting condividono una base ortonormale di autovettori. Questa base è la base di Fourier della @sec:cip-fourier, come mostra l'@exr:spec-circulant. La trasformata discreta di Fourier diagonalizza tutte le circolanti in una volta sola, ed è per questo che la trasformata rapida di Fourier moltiplica polinomi velocemente.

::: check chk:spec-commuting
Le matrici $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ e $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ commutano? Se sì, trova una base ortonormale di autovettori comuni.
:::
