---
title: Potenze, esponenziali e stabilità
source: content/A2-advanced-linear-algebra/06-jordan-form/07-jor-functions.md
source_hash: "1d4c2b5d"
translator: agent
reviewed_by: ""
---

A1 ha risolto $x' = Ax$ e $u_{k+1} = Au_k$ per una matrice diagonalizzabile $A$, e ha annunciato che una matrice difettosa produce termini come $t e^{\lambda t}$ (@rem:eig-jordan). La forma di Jordan dà questi termini in generale. Se $A = S J S^{-1}$, allora $A^m = S J^m S^{-1}$ ed $e^{tA} = S e^{tJ} S^{-1}$, con lo stesso ragionamento del @thm:exp-diagonal. Una potenza o un esponenziale di una matrice a blocchi diagonali è la matrice a blocchi diagonali delle potenze o degli esponenziali dei blocchi. Perciò basta conoscerli per un singolo blocco $J_k(\lambda) = \lambda I + N$, con $N = N_k$.

Le matrici $\lambda I$ e $N$ commutano, e $N^j$ ha uni negli elementi $(i, i + j)$ e zeri altrove, con $N^k = 0$. Perciò il teorema del binomio si applica, e la sua somma si interrompe dopo $k$ termini.

::: proposition prop:jor-power (Potenze di un blocco di Jordan) {lean="none: this library has not stated it yet: the proof is the binomial theorem for the commuting matrices lambda I and N"}
Per $m \geq 0$,
$$ J_k(\lambda)^m = \sum_{j=0}^{k-1} \binom{m}{j} \lambda^{m-j} N^j . $$
Perciò l'elemento $(i, i + j)$ di $J_k(\lambda)^m$ è $\binom{m}{j} \lambda^{m-j}$, con $\binom{m}{j} = 0$ per $j > m$, e gli elementi sotto la diagonale sono $0$.
:::

Per esempio,
$$ J_3(\lambda)^m = \begin{bmatrix} \lambda^m & m \lambda^{m-1} & \binom{m}{2} \lambda^{m-2} \\ 0 & \lambda^m & m \lambda^{m-1} \\ 0 & 0 & \lambda^m \end{bmatrix}. $$

::: theorem thm:jor-exp-block (L'esponenziale di un blocco di Jordan) {lean="none: Mathlib has the matrix exponential, but not its value on a Jordan block"}
Per ogni $t$ reale,
$$ e^{t J_k(\lambda)} = e^{\lambda t} \sum_{j=0}^{k-1} \frac{t^j}{j!} N^j = e^{\lambda t} \begin{bmatrix} 1 & t & \frac{t^2}{2!} & \cdots & \frac{t^{k-1}}{(k-1)!} \\ & 1 & t & \ddots & \vdots \\ & & \ddots & \ddots & \frac{t^2}{2!} \\ & & & 1 & t \\ & & & & 1 \end{bmatrix}. $$
:::

::: proof
Le matrici $t\lambda I$ e $tN$ commutano, quindi $e^{t\lambda I + tN} = e^{t\lambda I} e^{tN}$ (@pit:dyn-exp-sum). Il primo fattore è $e^{\lambda t} I$. Nella serie per $e^{tN}$ ogni termine con $j \geq k$ è $0$, poiché $N^k = 0$. Ciò che resta è la somma finita.
:::

Ogni elemento di $e^{tJ}$ sulla $j$-esima diagonale sopra quella principale è $t^j e^{\lambda t} / j!$. Perciò il programma per $e^{tJ_k(\lambda)}$ calcola questi $k$ numeri, partendo dall'ultimo, e li copia lungo le diagonali.

::: algorithm alg:jor-exp-block (Esponenziale di un blocco di Jordan)
1. Poni $c_0 = e^{\lambda t}$
2. per $j = 1, \dots, k - 1$, poni $c_j = c_{j-1} \cdot t / j$
3. per ogni $i \leq j'$, poni l'elemento $(i, j')$ uguale a $c_{j' - i}$, e gli altri elementi a $0$
:::

```go file=examples/A2/jordan/jordan.go region=expblock
c := make([]float64, n) // c[k] = t^k e^(λt) / k!
c[0] = math.Exp(lambda * t)
for k := 1; k < n; k++ {
    c[k] = c[k-1] * t / float64(k)
}
e := make([][]float64, n)
for i := range n {
    e[i] = make([]float64, n)
    for j := i; j < n; j++ {
        e[i][j] = c[j-i]
    }
}
```

Il test in `examples/A2/jordan` confronta il risultato con le somme parziali della serie @eq:dyn-exp. La @fig:jor-exp-entries disegna gli elementi per $\lambda = -1$. Ciascuno dapprima cresce, poiché il fattore $t^j$ aumenta, e poi decade a $0$, poiché $e^{-t}$ prevale.

::: figure fig:jor-exp-entries {fig=a2-jor-exp-entries width=0.8}
Gli elementi $t^j e^{-t} / j!$ di $e^{t J_4(-1)}$, per $j = 0, 1, 2, 3$. L'elemento relativo a $j$ ha il suo massimo in $t = j$. Tutti e quattro tendono a $0$.
:::

::: example ex:jor-degenerate-node (Il nodo degenere)
Per $x' = J_2(\lambda) x$, cioè $x_1' = \lambda x_1 + x_2$ e $x_2' = \lambda x_2$, il teorema dà
$$ x(t) = e^{\lambda t} \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix} x(0), \qquad x_1(t) = e^{\lambda t} (x_1(0) + t\, x_2(0)), \quad x_2(t) = e^{\lambda t} x_2(0). $$
Per $\lambda < 0$, ogni soluzione tende a $0$, e ogni soluzione fuori dall'asse $x_1$ entra in $0$ tangente a tale asse, l'unica retta di autovettori. Questo è il nodo degenere della @fig:jor-degenerate-node. Una matrice diagonalizzabile con un autovalore doppio $\lambda < 0$ ha $e^{tA} = e^{\lambda t} I$, e le sue soluzioni entrano in linea retta.
:::

::: figure fig:jor-degenerate-node {fig=a2-jor-degenerate-node width=0.6}
Soluzioni di $x' = J_2(-1)x$. C'è una sola retta di autovettori, l'asse $x_1$. Ogni soluzione fuori da essa ruota, ed entra in $0$ tangente all'asse.
:::

Gli elementi di $J^m$ e $e^{tJ}$ danno il criterio di stabilità per ogni matrice. A1 l'ha dimostrato solo per matrici diagonalizzabili (@prop:stability).

::: corollary cor:jor-stability (Stabilità per ogni matrice) {lean="none: the proof needs the exponential of a Jordan block and the Jordan form of A, and it is long"}
Sia $A$ una matrice reale o complessa $n \times n$.

1. Il sistema $x' = Ax$ è stabile esattamente quando ogni autovalore di $A$ ha parte reale negativa.
2. L'iterazione $u_{k+1} = Au_k$ è stabile esattamente quando ogni autovalore di $A$ ha $|\lambda| < 1$. In tal caso $A^m \to 0$.
:::

::: proof
Scriviamo $A = S J S^{-1}$ su $\mathbb{C}$ (@cor:jor-complex). Allora $e^{tA} \to 0$ esattamente quando $e^{tJ} \to 0$, e $A^m \to 0$ esattamente quando $J^m \to 0$.

Parte 1. Supponiamo che ogni autovalore soddisfi $\operatorname{Re} \lambda < 0$. Gli elementi di $e^{tJ}$ sono $0$ oppure $t^j e^{\lambda t} / j!$, con $|t^j e^{\lambda t}| = t^j e^{t \operatorname{Re} \lambda} \to 0$ per $t \to \infty$. Quindi $e^{tA} \to 0$ e ogni soluzione $e^{tA} x_0$ tende a $0$ (@thm:linear-ode). Viceversa, sia $A v = \lambda v$ con $v \neq 0$ e $\operatorname{Re} \lambda \geq 0$. Allora $e^{\lambda t} v$ è una soluzione con $|e^{\lambda t}| \geq 1$, quindi non tende a $0$. Se $A$ è reale e $v$ no, le parti reale e immaginaria di $e^{\lambda t} v$ sono soluzioni reali e non tendono entrambe a $0$.

Parte 2. Supponiamo che ogni $|\lambda| < 1$. Un elemento di $J^m$ è $0$ oppure $\binom{m}{j} \lambda^{m-j}$ con $j < n$, e $\binom{m}{j} |\lambda|^{m-j} \leq m^j |\lambda|^{m-j} \to 0$, poiché una successione geometrica di rapporto minore di $1$ prevale su ogni potenza di $m$. Perciò $A^m \to 0$. Viceversa, se $Av = \lambda v$ con $|\lambda| \geq 1$, allora $u_m = \lambda^m v$ non tende a $0$.
:::

La forma di Jordan cambia la velocità, non il limite. Le soluzioni decrescono come $t^{k-1} e^{t \operatorname{Re} \lambda}$, dove $k$ è la dimensione del blocco più grande, e un blocco grande può far crescere una soluzione per un lungo periodo prima che decada (@fig:jor-exp-entries). Per un autovalore con $\operatorname{Re} \lambda = 0$, un blocco di dimensione $1$ dà soluzioni limitate, e un blocco di dimensione $2$ o maggiore dà soluzioni che crescono come $t^{k-1}$.

::: proposition prop:jor-det-exp (Determinante di un esponenziale) {lean="none: Mathlib has the matrix exponential, but not the formula that its determinant is the exponential of the trace"}
Per ogni matrice complessa $A$ di dimensione $n \times n$ si ha $\det e^A = e^{\operatorname{tr} A}$. In particolare $e^A$ è invertibile.
:::

::: proof
Scriviamo $A = S J S^{-1}$. Allora $e^A = S e^J S^{-1}$, quindi $\det e^A = \det e^J$. Per il @thm:jor-exp-block con $t = 1$, $e^J$ è triangolare superiore con elementi diagonali $e^{\lambda_1}, \dots, e^{\lambda_n}$, dove i $\lambda_i$ sono gli autovalori di $A$ con le loro molteplicità. Perciò $\det e^J = e^{\lambda_1 + \dots + \lambda_n} = e^{\operatorname{tr} J} = e^{\operatorname{tr} A}$, poiché matrici simili hanno la stessa traccia.
:::

## La forma di Jordan reale

Una matrice reale con un autovalore non reale non ha forma di Jordan reale nel senso della @def:jor-form, poiché la sua forma ha elementi non reali. A1 ha risolto il caso $2 \times 2$ con il blocco rotazione-dilatazione $C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ (@prop:eig-real-form). La stessa idea funziona per ogni blocco.

::: definition def:jor-real-form (Blocco di Jordan reale, forma di Jordan reale)
Siano $a, b$ reali con $b \neq 0$, sia $C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$, e sia $k \geq 1$. Il **blocco di Jordan reale** $C_k(a, b)$ è la matrice $2k \times 2k$ con $k$ copie di $C$ sulla diagonale a blocchi, $I_2$ in ogni posizione di blocco $(i, i+1)$, e $0$ altrove. Una **forma di Jordan reale** è una matrice a blocchi diagonali i cui blocchi sono blocchi di Jordan $J_k(\lambda)$ con $\lambda$ reale e blocchi di Jordan reali $C_k(a, b)$.
:::

::: lean def:jor-real-form
:::

::: theorem thm:jor-real (La forma di Jordan reale) {lean="none: Mathlib has no real Jordan form"}
Ogni matrice quadrata reale $A$ è simile, per mezzo di una matrice invertibile reale, a una forma di Jordan reale. Ogni coppia di blocchi $J_k(a - bi)$ e $J_k(a + bi)$ nella forma di Jordan complessa di $A$ diventa un singolo blocco $C_k(a, b)$.
:::

::: proof
Poiché $A$ è reale, la coniugazione manda una catena $v_1, \dots, v_k$ di $A - \lambda I$ in una catena $\bar{v}_1, \dots, \bar{v}_k$ di $A - \bar\lambda I$, e manda $G_\lambda$ su $G_{\bar\lambda}$. Perciò possiamo scegliere una base di Jordan in cui le catene per $\bar \lambda$ sono le coniugate delle catene per $\lambda$, e le catene per autovalori reali sono reali. Per una coppia con $\lambda = a - bi$, scriviamo $v_j = x_j + i y_j$. L'equazione $A v_j = \lambda v_j + v_{j-1}$ si spezza in parti reale e immaginaria:
$$ A x_j = a x_j + b y_j + x_{j-1}, \qquad A y_j = -b x_j + a y_j + y_{j-1}. $$
Perciò nei vettori $x_1, y_1, \dots, x_k, y_k$ la matrice di $A$ è $C_k(a, b)$. Questi $2k$ vettori generano lo stesso spazio complesso delle due catene, poiché $x_j = (v_j + \bar{v}_j)/2$ e $y_j = (v_j - \bar{v}_j)/(2i)$. Perciò la nuova lista è ancora una base di $\mathbb{C}^n$, e i suoi vettori sono reali. Una lista reale linearmente indipendente su $\mathbb{C}$ è linearmente indipendente su $\mathbb{R}$, quindi è una base di $\mathbb{R}^n$.
:::

Per un blocco $C_k(a, b)$ le soluzioni di $x' = Ax$ combinano la spirale della @prop:dyn-rotation con i fattori $t^j$. La @fig:jor-real-blocks mostra il caso $k = 2$.

::: figure fig:jor-real-blocks {fig=a2-jor-real-blocks panels=2 width=1.0}
A sinistra: lo schema del blocco di Jordan reale $C_2(a, b)$, con due blocchi rotazione-dilatazione $C$ sulla diagonale e $I_2$ sopra di essi. A destra: le prime due coordinate della soluzione di $x' = C_2(-0.3, 2)\,x$ con $x(0) = e_3$. Il fattore $t e^{-0.3 t}$ fa crescere la spirale dapprima, e poi la riduce a $0$.
:::

::: check chk:jor-functions
Calcola $J_2(\lambda)^{10}$ e $e^{t J_2(0)}$. Il sistema $x' = J_2(0) x$ è stabile? Le sue soluzioni sono limitate?
:::
