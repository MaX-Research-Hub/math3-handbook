---
title: Metodi di Krylov
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/04-nla-krylov.md
source_hash: "32a13931"
translator: agent
reviewed_by: ""
---

Le matrici della scienza e dell'ingegneria sono spesso grandi e sparse: $n$ vale $10^6$ e ogni riga ha pochi elementi non nulli. Allora $Av$ costa poche volte $n$ operazioni, mentre una fattorizzazione densa costerebbe $n^3$ e riempirebbe la matrice. I metodi di Krylov usano $A$ solo attraverso prodotti $Av$ e cercano la soluzione nel sottospazio generato dai vettori che questi prodotti producono.

::: definition def:nla-krylov-subspace (Sottospazio di Krylov)
Sia $A$ una matrice $n \times n$ e $b \neq 0$. Il **sottospazio di Krylov** di ordine $k$ è
$$ \mathcal{K}_k(A, b) = \operatorname{span} \{ b, Ab, A^2 b, \dots, A^{k - 1} b \} . $$
:::

::: lean def:nla-krylov-subspace
:::

I vettori $A^j b$ ruotano verso l'autovettore dominante, come nel metodo delle potenze, quindi costituiscono una cattiva base. Il metodo di Arnoldi [@arnoldi1951] costruisce invece una base ortonormale, tramite Gram-Schmidt: $q_1 = b / \lVert b \rVert_2$ e per $j = 1, 2, \dots$ pone $w = A q_j$, $h_{ij} = q_i^{\mathsf T} w$ per $i \le j$, $w \leftarrow w - \sum_{i \le j} h_{ij} q_i$, $h_{j + 1, j} = \lVert w \rVert_2$ e $q_{j + 1} = w / h_{j + 1, j}$.

::: proposition prop:nla-arnoldi (La relazione di Arnoldi)
Se il metodo di Arnoldi esegue $k$ passi con $h_{j + 1, j} \neq 0$ per $j < k$, allora $q_1, \dots, q_k$ è una base ortonormale di $\mathcal{K}_k(A, b)$. Con $Q_k = [q_1 \cdots q_k]$ e la matrice di Hessenberg superiore $H_k = (h_{ij})$ di ordine $k$,
$$ A Q_k = Q_k H_k + h_{k + 1, k} \, q_{k + 1} e_k^{\mathsf T} , \qquad H_k = Q_k^{\mathsf T} A Q_k . $$ {#eq:nla-arnoldi}
Se $h_{k + 1, k} = 0$, allora $\mathcal{K}_k(A, b)$ è invariante rispetto ad $A$ e ogni autovalore di $H_k$ è un autovalore di $A$.
:::

::: proof
I vettori sono ortonormali per la costruzione di Gram-Schmidt. Se $q_j \in \mathcal{K}_j$, allora $A q_j \in \mathcal{K}_{j + 1}$, quindi per induzione $q_{j + 1} \in \mathcal{K}_{j + 1}$ e $k$ vettori ortonormali in $\mathcal{K}_k$ lo generano. La colonna $j$ dell'@eq:nla-arnoldi è la formula $h_{j + 1, j} q_{j + 1} = A q_j - \sum_{i \le j} h_{ij} q_i$ del metodo. Moltiplichiamo l'@eq:nla-arnoldi a sinistra per $Q_k^{\mathsf T}$ e usiamo $Q_k^{\mathsf T} q_{k + 1} = 0$ per ottenere $H_k = Q_k^{\mathsf T} A Q_k$. Se $h_{k + 1, k} = 0$, allora $A Q_k = Q_k H_k$, quindi $\mathcal{K}_k$ è invariante e da $H_k y = \theta y$ segue $A (Q_k y) = \theta Q_k y$.
:::

::: lean prop:nla-arnoldi
:::

Gli autovalori di $H_k$ sono i valori di Ritz. Approssimano gli autovalori di $A$, dapprima quelli agli estremi dello spettro.

## Il metodo di Lanczos

Se $A$ è simmetrica, allora $H_k = Q_k^{\mathsf T} A Q_k$ è simmetrica e di Hessenberg, quindi è tridiagonale. Scriviamo $\alpha_j = h_{jj}$ e $\beta_j = h_{j + 1, j}$. Allora la somma nel metodo di Arnoldi ha solo due termini e
$$ \beta_j q_{j + 1} = A q_j - \alpha_j q_j - \beta_{j - 1} q_{j - 1} . $$ {#eq:nla-lanczos}
Questa ricorrenza a tre termini è il metodo di C. Lanczos [@lanczos1950] (@exr:nla-lanczos-from-arnoldi). Ogni passo richiede un prodotto $Aq_j$ e due vettori precedenti. In virgola mobile i $q_j$ perdono l'ortogonalità man mano che i valori di Ritz convergono, e compaiono copie dei valori convergenti. Il codice seguente riortogonalizza ogni nuovo vettore rispetto a tutti quelli precedenti quando `reorth` è attivo, il che costa di più ma mantiene la base ortonormale.

```go file=examples/A2/lanczos/lanczos.go region=lanczos
for j := 0; j < k; j++ {
    w := make([]float64, n)
    for i := range a {
        w[i] = dot(a[i], q)
    }
    size := math.Sqrt(dot(w, w))
    al := dot(w, q)
    for i := range w {
        w[i] -= al*q[i] + b*prev[i]
    }
    if reorth {
        for _, u := range basis {
            d := dot(w, u)
            for i := range w {
                w[i] -= d * u[i]
            }
        }
    }
    alpha = append(alpha, al)
    b = math.Sqrt(dot(w, w))
    if j == k-1 || b <= 1e-12*size { // beta is 0 up to rounding
        break
    }
    beta = append(beta, b)
    prev = q
    q = make([]float64, n)
    for i := range q {
        q[i] = w[i] / b
    }
    basis = append(basis, q)
}
```

La matrice tridiagonale $T_k$ è un blocco iniziale di $T_{k + 1}$, quindi per il @cor:man-interlacing i loro autovalori si interlacciano. Il valore di Ritz massimo cresce con $k$ verso $\lambda_{\max}$ e il minimo decresce verso $\lambda_{\min}$ (@exr:nla-ritz-bounds). La @fig:nla-ritz-values mostra che i valori estremi si stabilizzano per primi.

::: figure fig:nla-ritz-values {fig=a2-nla-ritz-values width=0.95}
I valori di Ritz di $k$ passi di Lanczos, per $k = 1, \dots, 20$, per una matrice diagonale di ordine 102 con 100 autovalori distribuiti uniformemente su $[0, 2]$ e altri due in $2.5$ e $3$ (tacche a destra). I valori in $3$ e $2.5$ coincidono con gli autovalori a dieci cifre per $k = 20$, mentre quelli interni a $[0, 2]$ si muovono ancora.
:::

## Gradiente coniugato

Sia $A$ simmetrica definita positiva e $x = A^{-1} b$. La norma A $\lVert v \rVert_A = (v^{\mathsf T} A v)^{1/2}$ è una norma, poiché $A$ è definita positiva. Il **metodo del gradiente coniugato** di M. Hestenes ed E. Stiefel [@hestenes1952] parte da $x_0 = 0$, $r_0 = p_0 = b$ e per $k = 0, 1, \dots$ fintanto che $r_k \neq 0$ calcola
$$ \alpha_k = \frac{r_k^{\mathsf T} r_k}{p_k^{\mathsf T} A p_k} , \quad x_{k + 1} = x_k + \alpha_k p_k , \quad r_{k + 1} = r_k - \alpha_k A p_k , \quad \beta_k = \frac{r_{k + 1}^{\mathsf T} r_{k + 1}}{r_k^{\mathsf T} r_k} , \quad p_{k + 1} = r_{k + 1} + \beta_k p_k . $$ {#eq:nla-cg}
In Go il ciclo richiede un prodotto con $A$ e due prodotti scalari per passo:

```go file=examples/A2/cg/cg.go region=cg
for k := 1; k <= maxSteps && math.Sqrt(rr) > stop; k++ {
    for i := range a {
        ap[i] = dot(a[i], p)
    }
    alpha := rr / dot(p, ap) // the step that minimizes the A-norm of the error along p
    for i := range x {
        x[i] += alpha * p[i]
        r[i] -= alpha * ap[i]
    }
    rrNew := dot(r, r)
    beta := rrNew / rr // makes the next direction A-orthogonal to p
    for i := range p {
        p[i] = r[i] + beta*p[i]
    }
    rr = rrNew
    res = append(res, math.Sqrt(rr))
    if visit != nil {
        visit(k, x)
    }
}
```

::: theorem thm:nla-cg-optimal (Il gradiente coniugato minimizza l'errore) {lean="none: the proof needs the orthogonality of the residuals of conjugate gradients by an induction on the steps, and it is long"}
Se $r_0, \dots, r_{k - 1} \neq 0$, allora $x_k$ è l'unico vettore di $\mathcal{K}_k(A, b)$ che minimizza $\lVert x - y \rVert_A$ al variare di $y \in \mathcal{K}_k(A, b)$. I residui $r_0, \dots, r_k$ sono ortogonali, quindi $r_k = 0$ per un certo $k \le n$ e allora $x_k = x$.
:::

::: proof
Dimostriamo per induzione su $k$: (a) $\mathcal{K}_k = \operatorname{span}\{p_0, \dots, p_{k - 1}\} = \operatorname{span}\{r_0, \dots, r_{k - 1}\}$ e $x_k \in \mathcal{K}_k$; (b) $r_k^{\mathsf T} r_j = 0$ per $j < k$; (c) $p_k^{\mathsf T} A p_j = 0$ per $j < k$. La parte (a) segue dall'@eq:nla-cg, poiché $r_k = r_{k - 1} - \alpha_{k - 1} A p_{k - 1}$ e $p_k = r_k + \beta_{k - 1} p_{k - 1}$. Inoltre $p_k^{\mathsf T} r_k = r_k^{\mathsf T} r_k > 0$ per la (b), quindi $p_k \neq 0$ e $\alpha_k$ esiste.

Per la (b), $r_k^{\mathsf T} r_j = r_{k - 1}^{\mathsf T} r_j - \alpha_{k - 1} p_{k - 1}^{\mathsf T} A r_j$. Se $j < k - 1$, entrambi i termini sono 0: il primo per induzione, il secondo per la (c), poiché $r_j$ appartiene al sottospazio generato da $p_j$ e $p_{j - 1}$. Se $j = k - 1$, allora $p_{k - 1}^{\mathsf T} A r_{k - 1} = p_{k - 1}^{\mathsf T} A p_{k - 1}$ per la (c), e la scelta di $\alpha_{k - 1}$ rende la differenza pari a 0. Per la (c), $p_k^{\mathsf T} A p_j = r_k^{\mathsf T} A p_j + \beta_{k - 1} p_{k - 1}^{\mathsf T} A p_j$. Se $j < k - 1$, allora $A p_j = (r_j - r_{j + 1}) / \alpha_j$ è ortogonale a $r_k$ per la (b), e il secondo termine è 0 per induzione. Se $j = k - 1$, il primo termine è $-r_k^{\mathsf T} r_k / \alpha_{k - 1}$ e il secondo è $+r_k^{\mathsf T} r_k / \alpha_{k - 1}$.

Ora sia $e_k = x - x_k$. Allora $A e_k = b - A x_k = r_k$, che è ortogonale a $\mathcal{K}_k$ per la (a) e la (b). Per $y \in \mathcal{K}_k$ il termine misto in $\lVert x - y \rVert_A^2 = \lVert e_k + (x_k - y) \rVert_A^2$ è $2 (x_k - y)^{\mathsf T} r_k = 0$. Quindi $\lVert x - y \rVert_A^2 = \lVert e_k \rVert_A^2 + \lVert x_k - y \rVert_A^2$, che è minimo esattamente per $y = x_k$. Al più $n$ vettori non nulli di $\mathbb{R}^n$ possono essere ortogonali tra loro, quindi qualche $r_k$ con $k \le n$ è 0.
:::

Il teorema trasforma la velocità del metodo in una questione su polinomi. Un vettore $y \in \mathcal{K}_k$ è $q(A) b$ per un polinomio $q$ di grado inferiore a $k$, e allora $x - y = p(A) x$ con $p(t) = 1 - t q(t)$. Sviluppando $x$ negli autovettori ortonormali di $A$ si ottiene $\lVert p(A) x \rVert_A \le \max_i \lvert p(\lambda_i) \rvert \, \lVert x \rVert_A$. I polinomi di Chebyshev rendono il massimo piccolo su $[\lambda_{\min}, \lambda_{\max}]$ (@exr:nla-cg-chebyshev) e con $\kappa = \lambda_{\max} / \lambda_{\min}$ ciò dà
$$ \lVert x - x_k \rVert_A \le \min_{p(0) = 1, \ \deg p \le k} \ \max_i \lvert p(\lambda_i) \rvert \, \lVert x \rVert_A \le 2 \left( \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} \right)^{k} \lVert x \rVert_A . $$ {#eq:nla-cg-bound}

Quindi circa $\sqrt{\kappa}$ passi guadagnano ogni cifra decimale, contro circa $\kappa$ passi del metodo della massima discesa. Una matrice con solo $m$ autovalori distinti richiede al massimo $m$ passi, poiché qualche $p$ di grado $m$ si annulla in tutti. La @fig:nla-cg-convergence confronta la maggiorazione con l'errore effettivo. In pratica si risolve $M^{-1} A x = M^{-1} b$ con un precondizionatore $M$ che rende $\kappa$ piccolo, argomento di C3.

::: figure fig:nla-cg-convergence {fig=a2-nla-cg-convergence width=0.95}
L'errore relativo in norma A del gradiente coniugato rispetto al passo $k$, per matrici diagonali di ordine 300 con autovalori distribuiti uniformemente su $[1, \kappa]$, per $\kappa = 10$ e $\kappa = 1000$. Le linee tratteggiate sono la maggiorazione dell'@eq:nla-cg-bound. Per $\kappa = 1000$ l'errore decresce più rapidamente della maggiorazione nei passi successivi, perché questa usa solo gli estremi dello spettro.
:::

::: check chk:nla-krylov
1. Trova $\mathcal{K}_3(A, e_1)$ per la matrice di shift $4 \times 4$ $A$ con $A e_j = e_{j + 1}$ e $A e_4 = 0$.
2. Perché la matrice di Hessenberg del metodo di Arnoldi è tridiagonale quando $A$ è simmetrica?
3. In quanti passi, circa, del gradiente coniugato si guadagnano 10 cifre decimali quando $\kappa = 10^4$, secondo l'@eq:nla-cg-bound?
:::
