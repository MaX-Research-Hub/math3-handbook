---
title: Moduli su un anello di matrici
source: content/A6-modules/14-morita-equivalence/01-mrt-matrices.md
source_hash: "9b0b6fa6"
translator: agent
reviewed_by: ""
---

Ogni modulo su $M_n(k)$ è una somma di copie del modulo semplice $k^n$ di colonne (@prop:ssm-matrix-simple, @thm:ssm-ring-modules).

## Due copie di uno spazio

Siano $S = M_2(k)$ e $N$ un $S$-modulo sinistro. Gli idempotenti $E_{11}$ e $E_{22}$ hanno somma $1$ e prodotto $0$, quindi $N = E_{11}N \oplus E_{22}N$. Poniamo $V = E_{11}N$. Poiché $E_{21}E_{11} = E_{22}E_{21}$, la matrice $E_{21}$ manda $V$ in $E_{22}N$, e $E_{12}$ torna indietro, con $E_{12}E_{21} = E_{11}$ e $E_{21}E_{12} = E_{22}$. Quindi $N = V \oplus E_{21}V$, e scriviamo l'elemento $v + E_{21}v'$, con $v, v' \in V$, come la colonna $(v, v')$. Allora
$$ \begin{bmatrix} a & b \\ c & d \end{bmatrix} \begin{bmatrix} v \\ v' \end{bmatrix} = \begin{bmatrix} av + bv' \\ cv + dv' \end{bmatrix} . $$
Quindi $N$ è formato da due copie di $V$ (@fig:mrt-columns).

::: figure fig:mrt-columns {fig=a6-mrt-columns width=0.85}
Un modulo $N$ su $M_2(k)$ come $V \oplus E_{21}V$ con $V = E_{11}N$. Le matrici $E_{21}$ e $E_{12}$ mandano ogni copia di $V$ sull'altra.
:::

## I due passaggi

Sia $R$ un anello, $n \geq 1$ e $S = M_n(R)$. Scriviamo $E_{ij}$ per le matrici elementari e $rE_{ij}$ per la matrice con l'elemento $r$ nella posizione $(i, j)$ e $0$ altrove. Per un $R$-modulo sinistro $M$, le colonne $M^n$ formano un $S$-modulo sinistro con $(Am)_i = \sum_j a_{ij}m_j$. Per un $S$-modulo sinistro $N$, l'insieme $E_{11}N$ è un $R$-modulo sinistro con $r \cdot x = (rE_{11})x$. Il risultato è un elemento di $E_{11}N$, poiché $E_{11}(rE_{11}) = rE_{11}$.

::: theorem thm:mrt-matrix (Moduli su un anello di matrici)
Sia $R$ un anello, $n \geq 1$ e $S = M_n(R)$.

1. Per ogni $R$-modulo sinistro $M$, l'applicazione $m \mapsto (m, 0, \dots, 0)$ è un isomorfismo di $R$-moduli $M \to E_{11}M^n$.
2. Per ogni $S$-modulo sinistro $N$, l'applicazione
$$ \varphi_N \colon (E_{11}N)^n \to N, \qquad (x_1, \dots, x_n) \mapsto E_{11}x_1 + E_{21}x_2 + \dots + E_{n1}x_n , $$
è un isomorfismo di $S$-moduli.
3. Le applicazioni $L \mapsto L^n$ e $U \mapsto \{m : (m, 0, \dots, 0) \in U\}$ sono biiezioni inverse tra i sottomoduli di $M$ e i sottomoduli di $M^n$, e conservano le inclusioni.

Un omomorfismo $f \colon M \to M'$ dà l'applicazione $f^n$, che applica $f$ a ogni elemento, e un'applicazione $S$-lineare $g \colon N \to N'$ manda $E_{11}N$ in $E_{11}N'$. Gli isomorfismi del punto 1 e del punto 2 commutano con queste applicazioni.
:::

::: proof
1. $E_{11}(m_1, \dots, m_n) = (m_1, 0, \dots, 0)$, quindi $E_{11}M^n$ è l'insieme delle colonne $(m, 0, \dots, 0)$, e $(rE_{11})(m, 0, \dots, 0) = (rm, 0, \dots, 0)$.

2. In $S$, $A E_{j1} = \sum_i a_{ij}E_{i1}$ e $E_{i1}(aE_{11}) = aE_{i1}$. Quindi
$$ A\varphi_N(x) = \sum_{i,j} a_{ij}E_{i1}x_j = \sum_i E_{i1} \sum_j (a_{ij}E_{11})x_j = \varphi_N(Ax) , $$
dove $Ax$ è il prodotto nell'$S$-modulo $(E_{11}N)^n$. Quindi $\varphi_N$ è $S$-lineare. Sia $\psi(y) = (E_{11}y, E_{12}y, \dots, E_{1n}y)$, con elementi in $E_{11}N$ poiché $E_{11}E_{1j} = E_{1j}$. Allora $\varphi_N\psi(y) = \sum_j E_{j1}E_{1j}y = \sum_j E_{jj}y = y$. Inoltre $\psi\varphi_N(x)_i = E_{1i}\sum_j E_{j1}x_j = E_{11}x_i = x_i$, poiché $x_i \in E_{11}N$.

3. $L^n$ è un sottomodulo, e $\{m : (m, 0, \dots, 0) \in L^n\} = L$. Sia $U$ un sottomodulo di $M^n$, e sia $L$ l'insieme degli $m$ tali che $(m, 0, \dots, 0) \in U$. È un sottomodulo, poiché $(rE_{11})(m, 0, \dots, 0) = (rm, 0, \dots, 0)$. Per $u \in U$, la colonna $E_{1i}u$ è $(u_i, 0, \dots, 0)$, quindi $u_i \in L$. Viceversa $E_{i1}$ manda $(m, 0, \dots, 0)$ nella colonna con $m$ nella posizione $i$. Quindi $U = L^n$, e le due applicazioni sono inverse. Entrambe conservano le inclusioni.

L'applicazione $f^n$ commuta con le matrici poiché $f$ è $R$-lineare, e $g$ commuta con ogni matrice, quindi manda $E_{11}N$ in $E_{11}N'$ e $g\varphi_N = \varphi_{N'}g^n$.
:::

::: lean thm:mrt-matrix
:::

Per il punto 3, $M$ è semplice esattamente quando $M^n$ è semplice, e il punto 4 del @thm:mrt-keeps mostra la stessa cosa per i moduli proiettivi. La funzione `Glue` di `examples/A6/morita` calcola $\varphi_N$ per moduli dati con matrici (@alg:mrt-columns).

::: example ex:mrt-lattices (Due reticoli di sottomoduli)
Per $R = k$ e $M = k$, il modulo delle colonne $M^n = k^n$ su $M_n(k)$ ha due sottomoduli, come $k$, ed è semplice, come nella @prop:ssm-matrix-simple. Per $M = k^2$ e $n = 2$, il modulo $M^2$ è l'insieme delle matrici $2 \times 2$ le cui righe appartengono a $k^2$, e $A$ agisce con $X \mapsto AX$. Quindi $M^2 = M_2(k)$, l'anello come modulo sinistro su se stesso. I suoi sottomoduli sono $L^2$ per i sottospazi $L$ di $k^2$: le matrici le cui righe appartengono a $L$. Su $\mathbb{F}_q$ ci sono $q + 1$ rette, quindi $M_2(\mathbb{F}_q)$ ha $q + 3$ ideali sinistri. Ritroviamo così la @prop:artw-left-ideals (@fig:mrt-lattices).
:::

::: figure fig:mrt-lattices {fig=a6-mrt-lattices width=0.95}
Reticoli corrispondenti su $\mathbb{F}_2$. A sinistra: i sottomoduli di $\mathbb{F}_2^2$ su $M_2(\mathbb{F}_2)$ e di $\mathbb{F}_2$ su $\mathbb{F}_2$, due ciascuno. A destra: i cinque ideali sinistri di $M_2(\mathbb{F}_2)$ e i cinque sottospazi di $\mathbb{F}_2^2$.
:::

::: algorithm alg:mrt-columns (I due passaggi per moduli dati con matrici) {lean="none: the proof needs modules over a free algebra given by matrices and a long computation, which are not in Lean yet"}
Ingressi: un primo $p$, $n \geq 1$, e un modulo $N = \mathbb{F}_p^D$ su $M_n(R)$, $R = \mathbb{F}_p\langle t_1, \dots, t_s \rangle$, dato con matrici per le $E_{ij}$ e le $t_kI$. Uscita: il modulo $E_{11}N$ e la matrice di $\varphi_N$.

1. verifica che $E_{ij}E_{kl}$ sia $E_{il}$ per $j = k$ e $0$ altrimenti, che $\sum_i E_{ii} = 1$, e che ogni $t_kI$ commuti con ogni $E_{ij}$
2. sia $B$ una matrice le cui colonne sono una base dell'immagine di $E_{11}$; per ogni $k$, risolvi $BT_k = t_kB$ per l'azione $T_k$ di $t_k$ su $E_{11}N$
3. metti i blocchi $E_{j1}B$, $j = 1, \dots, n$, affiancati per formare $\Phi$
4. verifica che $\Phi$ sia invertibile e che trasporti l'azione su $(E_{11}N)^n$ nell'azione su $N$; restituisci $T_1, \dots, T_s$ e $\Phi$
:::

```go file=examples/A6/morita/morita.go region=glue
// Glue returns the matrix Phi of steps 3 and 4, in the basis B of Corner,
// and checks it.
func Glue(m MatModule) (Mat, error) {
    c, b, err := Corner(m)
    if err != nil {
        return nil, err
    }
    d := c.D // Check gives dim N = n d, as the E_ii are conjugate
    phi := Zero(m.D, m.D)
    for j := range m.N {
        col := Mul(m.P, m.E[j][0], b) // the image of block j
        for r := range m.D {
            copy(phi[r][j*d:j*d+d], col[r])
        }
    }
    if err := IsoCheck(Columns(c, m.N), m, phi); err != nil {
        return nil, err
    }
    return phi, nil
}
```

L'equazione nel passo 2 ha una soluzione, poiché $t_k$ commuta con $E_{11}$ e quindi manda l'immagine di $E_{11}$ in se stessa.

::: check chk:mrt-matrices
1. Quale modulo su $R$ dà il modulo delle colonne $R^3$ su $M_3(R)$?
2. Quanti ideali sinistri ha $M_2(\mathbb{F}_3)$?
3. Quale modulo su $M_2(R)$ si ottiene da $R \oplus R$?
:::
