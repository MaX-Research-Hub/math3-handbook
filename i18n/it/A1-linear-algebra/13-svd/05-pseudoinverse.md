---
title: La pseudoinversa
source: content/A1-linear-algebra/13-svd/05-pseudoinverse.md
source_hash: "c061c373"
translator: agent
reviewed_by: ""
---

Una matrice che non è quadrata, oppure quadrata e singolare, non ha inversa. Eppure l'@eq:svd-inverse ha ancora senso se si invertono solo i valori singolari positivi. Il risultato è il miglior sostituto di un'inversa e risolve problemi di minimi quadrati di ogni tipo.

::: definition def:pseudoinverse (Pseudoinversa)
Sia $A = U\Sigma V^{\mathsf T}$ una decomposizione ai valori singolari della matrice $A$ di dimensioni $m \times n$ di rango $r$. La **pseudoinversa** di $A$ è la matrice $n \times m$
$$ A^{+} = V\Sigma^{+}U^{\mathsf T} = \frac{1}{\sigma_1}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} + \dots + \frac{1}{\sigma_r}\mathbf{v}_r\mathbf{u}_r^{\mathsf T} , $$ {#eq:pinv}
dove $\Sigma^{+}$ è la matrice $n \times m$ con $1/\sigma_1, \dots, 1/\sigma_r$ sulla diagonale e zeri altrove.
:::

La pseudoinversa disfa l'azione di $A$ dove può. Riporta $\mathbf{u}_i$ in $\mathbf{v}_i/\sigma_i$ per $i \le r$ e manda lo spazio nullo sinistro a zero. Quindi $A^{+}A\mathbf{v}_i = \mathbf{v}_i$ per $i \le r$ e $A^{+}A\mathbf{v}_i = \mathbf{0}$ per $i > r$. A parole, $A^{+}A$ è la proiezione ortogonale sullo spazio delle righe e allo stesso modo $AA^{+}$ è la proiezione ortogonale sullo spazio delle colonne. Nello spazio delle righe e nello spazio delle colonne, $A$ e $A^{+}$ sono inverse l'una dell'altra.

La definizione sembra dipendere dalla scelta di $U$ e $V$, che non è unica. In realtà no: il @thm:pseudoinverse descrive $A^{+}\mathbf{b}$ senza la decomposizione, quindi tutte le scelte danno la stessa matrice.

::: theorem thm:pseudoinverse (La pseudoinversa risolve i minimi quadrati)
Per ogni $\mathbf{b}$ in $\mathbb{R}^m$, il vettore $\mathbf{x}^{+} = A^{+}\mathbf{b}$ minimizza $\lVert A\mathbf{x} - \mathbf{b} \rVert$. Tra tutti i vettori che lo minimizzano, $\mathbf{x}^{+}$ è l'unico di lunghezza minima ed è l'unico nello spazio delle righe di $A$.
:::

::: proof
Poniamo $\mathbf{y} = V^{\mathsf T}\mathbf{x}$ e $\mathbf{c} = U^{\mathsf T}\mathbf{b}$. Le matrici ortogonali conservano le lunghezze, quindi
$$ \lVert A\mathbf{x} - \mathbf{b} \rVert^2 = \lVert U^{\mathsf T}(U\Sigma V^{\mathsf T}\mathbf{x} - \mathbf{b}) \rVert^2 = \lVert \Sigma\mathbf{y} - \mathbf{c} \rVert^2 = \sum_{i=1}^{r} (\sigma_iy_i - c_i)^2 + \sum_{i=r+1}^{m} c_i^2 . $$
L'ultima somma non dipende da $\mathbf{y}$. La prima somma è zero esattamente quando $y_i = c_i/\sigma_i$ per $i \le r$, e $y_{r+1}, \dots, y_n$ sono liberi. Quindi i punti di minimo sono i vettori $\mathbf{x} = V\mathbf{y}$ con questi $y_1, \dots, y_r$ e le altre componenti qualsiasi. Poiché $\lVert \mathbf{x} \rVert = \lVert \mathbf{y} \rVert$, quello più corto ha $y_{r+1} = \dots = y_n = 0$. Quel vettore è $\mathbf{x} = \sum_{i \le r} (c_i/\sigma_i)\mathbf{v}_i = \sum_{i \le r} \mathbf{v}_i(\mathbf{u}_i^{\mathsf T}\mathbf{b})/\sigma_i = A^{+}\mathbf{b}$. È l'unico punto di minimo nel sottospazio generato da $\mathbf{v}_1, \dots, \mathbf{v}_r$, che è lo spazio delle righe per il @thm:svd-rank.
:::

::: lean thm:pseudoinverse
:::

La @fig:pseudoinverse-geometry mostra il teorema per una matrice $2 \times 2$ singolare. In $\mathbb{R}^m$, il vettore $\mathbf{b}$ non appartiene allo spazio delle colonne e il meglio che possiamo raggiungere è la sua proiezione $\mathbf{p}$. In $\mathbb{R}^n$, tutte le soluzioni di $A\mathbf{x} = \mathbf{p}$ formano una retta parallela allo spazio nullo. La pseudoinversa sceglie il punto di quella retta più vicino all'origine, cioè dove la retta interseca lo spazio delle righe.

::: figure fig:pseudoinverse-geometry {fig=a1-pseudoinverse-geometry width=0.9}
La pseudoinversa di $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ e $\mathbf{b} = (3, 1)$. A destra, in $\mathbb{R}^m$: lo spazio delle colonne è la retta per $(1, 2)$ e $\mathbf{p} = (1, 2)$ è la proiezione di $\mathbf{b}$. A sinistra, in $\mathbb{R}^n$: le soluzioni di $A\mathbf{x} = \mathbf{p}$ formano una retta parallela allo spazio nullo. Il suo punto nello spazio delle righe è $\mathbf{x}^{+} = A^{+}\mathbf{b} = (0.2, 0.4)$, la soluzione più corta.
:::

::: example ex:pinv-rank-one
Per $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \mathbf{w}\mathbf{w}^{\mathsf T}$ con $\mathbf{w} = (1, 2)$, la SVD ridotta ha un solo termine: $\sigma_1 = 5$ e $\mathbf{u}_1 = \mathbf{v}_1 = (1, 2)/\sqrt5$. Quindi
$$ A^{+} = \frac{1}{5}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} = \frac{1}{25}\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \frac{A}{25} . $$
Per $\mathbf{b} = (3, 1)$ si ha $\mathbf{x}^{+} = (3 + 2, 6 + 4)/25 = (0.2, 0.4)$, e $A\mathbf{x}^{+} = (1, 2) = \mathbf{p}$, come nella figura.
:::

::: example ex:pinv-tall
Per la matrice alta $B$ dell'@ex:svd-tall, con $\sigma_1 = \sqrt3$ e $\sigma_2 = 1$,
$$ B^{+} = \frac{1}{\sqrt3}\,\frac{1}{\sqrt2}\begin{bmatrix} 1 \\ 1 \end{bmatrix}\frac{1}{\sqrt6}\begin{bmatrix} 2 & 1 & 1 \end{bmatrix} + \frac{1}{\sqrt2}\begin{bmatrix} -1 \\ 1 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 0 & 1 & -1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 1 & -1 & 2 \\ 1 & 2 & -1 \end{bmatrix} . $$
Verifica: $B^{+}B = I$ di ordine 2, perché le colonne di $B$ sono linearmente indipendenti.
:::

Due casi particolari collegano la pseudoinversa ai capitoli precedenti. Se $A$ è quadrata e invertibile, allora $r = m = n$, $\Sigma^{+} = \Sigma^{-1}$ e $A^{+} = A^{-1}$. Se le colonne di $A$ sono linearmente indipendenti, allora $A^{\mathsf T}A$ è invertibile per la @prop:orth-gram-invertible, e
$$ A^{+} = (A^{\mathsf T}A)^{-1}A^{\mathsf T} , $$ {#eq:pinv-full-column-rank}
perché $(A^{\mathsf T}A)^{-1}A^{\mathsf T} = V(\Sigma^{\mathsf T}\Sigma)^{-1}V^{\mathsf T}V\Sigma^{\mathsf T}U^{\mathsf T} = V(\Sigma^{\mathsf T}\Sigma)^{-1}\Sigma^{\mathsf T}U^{\mathsf T}$ e $(\Sigma^{\mathsf T}\Sigma)^{-1}\Sigma^{\mathsf T} = \Sigma^{+}$. È la matrice che compare nelle equazioni normali, l'@eq:orth-normal-equations. Quando le colonne sono linearmente dipendenti, le equazioni normali hanno molte soluzioni e la pseudoinversa sceglie quella più corta, come nell'@ex:lsq-normal-dependent.

::: algorithm alg:pinv (Pseudoinversa tramite la SVD)
1. calcola $A = U\Sigma V^{\mathsf T}$
2. scegli una tolleranza e tratta come zero ogni $\sigma_i \le \text{tol} \cdot \sigma_1$
3. restituisci la somma di $\mathbf{v}_i\mathbf{u}_i^{\mathsf T}/\sigma_i$ sugli altri $\sigma_i$
:::

In Go:

```go file=examples/A1/svd/pinv.go region=pinv
u, sigma, v, _ := SVD(a)
m, n := len(a), len(a[0])
x := zeros(n, m)
for k, s := range sigma {
    if s <= tol*sigma[0] {
        break // the values are sorted, so the rest count as zero too
    }
    for i := 0; i < n; i++ { // add v_k u_k^T / σ_k
        for j := 0; j < m; j++ {
            x[i][j] += v[i][k] * u[j][k] / s
        }
    }
}
return x
```

La tolleranza è importante. In virgola mobile una matrice di rango 1 come $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ può risultare con $\sigma_2 = 10^{-16}$ al posto di 0, e $1/\sigma_2 = 10^{16}$ rovinerebbe il risultato. La pseudoinversa non è una funzione continua di $A$: le matrici $\operatorname{diag}(1, \varepsilon)$ hanno pseudoinverse $\operatorname{diag}(1, 1/\varepsilon)$, che non tendono a $\operatorname{diag}(1, 0)^{+} = \operatorname{diag}(1, 0)$ per $\varepsilon \to 0$. Una tolleranza come $10^{-12}$ è una scelta: i valori singolari più piccoli vengono trattati come rumore. I test del pacchetto usano le quattro condizioni dell'osservazione seguente per verificare il risultato.

::: remark rem:penrose
Penrose dimostrò nel 1955 che $X = A^{+}$ è l'unica matrice che soddisfa
$$ AXA = A , \qquad XAX = X , \qquad (AX)^{\mathsf T} = AX , \qquad (XA)^{\mathsf T} = XA $$
[@penrose1955]. Queste quattro equazioni definiscono $A^{+}$ senza alcuna decomposizione. L'@exr:svd-penrose chiede di verificare che $A^{+}$ le soddisfi.
:::

::: check chk:svd-pinv
1. Qual è la pseudoinversa della matrice nulla di dimensione $m \times n$?
2. Trova $A^{+}$ per $A = \operatorname{diag}(2, 0, -5)$.
3. Per $B$ dell'@ex:svd-tall, calcola $B^{+}\mathbf{b}$ con $\mathbf{b} = (2, 1, 1)$ e verifica che $B\mathbf{x}^{+} = \mathbf{b}$.
:::
