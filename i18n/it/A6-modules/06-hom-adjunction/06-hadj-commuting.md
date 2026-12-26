---
title: Applicazioni tra moduli di matrici
source: content/A6-modules/06-hom-adjunction/06-hadj-commuting.md
source_hash: "ae195180"
translator: agent
reviewed_by: ""
---

## Matrici che commutano

Siano $k$ un campo, $A$ una matrice $n \times n$ e $B$ una matrice $m \times m$ su $k$. Queste matrici rendono $k^n$ e $k^m$ dei $k[x]$-moduli, $V_A$ e $V_B$ (@def:canf-module-of-operator). Un'applicazione $k$-lineare $X: k^n \to k^m$ è una matrice $m \times n$. È $k[x]$-lineare esattamente quando $X(Av) = B(Xv)$ per ogni $v$, poiché allora $X(f(A)v) = f(B)Xv$ per ogni polinomio $f$. Quindi
$$ \operatorname{Hom}_{k[x]}(V_A, V_B) = \{ X \in k^{m \times n} : XA = BX \} . $$
Per $B = A$ questo è l'anello delle matrici che commutano con $A$, l'anello degli endomorfismi di $V_A$ (@def:lmod-endomorphism-ring). Il Capitolo 1 lo ha trovato risolvendo equazioni lineari (@alg:lmod-commutant). Il teorema di struttura ne dà la dimensione senza risolvere nulla.

::: theorem thm:hadj-commuting-dimension (Le matrici con $XA = BX$) {lean="none: the proof needs the rational canonical form and the dimension of Hom between cyclic modules over a polynomial ring, which Mathlib does not have"}
Sia $A$ con fattori invarianti $d_1 \mid \dots \mid d_s$ e $B$ con fattori invarianti $e_1 \mid \dots \mid e_t$. Allora
$$ \dim_k \{ X \in k^{m \times n} : XA = BX \} = \sum_{i=1}^{s} \sum_{j=1}^{t} \deg \gcd(d_i, e_j) . $$
:::

::: proof
Per il @thm:canf-rational, $V_A \cong \bigoplus_i k[x]/(d_i)$ e $V_B \cong \bigoplus_j k[x]/(e_j)$. Per il punto 3 della @prop:hadj-sums-products,
$$ \operatorname{Hom}_{k[x]}(V_A, V_B) \cong \bigoplus_{i, j} \operatorname{Hom}_{k[x]}\bigl(k[x]/(d_i), k[x]/(e_j)\bigr) $$
come gruppi. Poiché $k[x]$ è commutativo, questa applicazione è $k[x]$-lineare, quindi è anche un isomorfismo di spazi vettoriali su $k$. Per il punto 2 della @prop:hadj-cyclic-hom relativa al dominio a ideali principali $k[x]$, ogni addendo è isomorfo a $k[x]/(g_{ij})$ con $g_{ij} = \gcd(d_i, e_j)$. Questo spazio ha come base $1, x, \dots, x^{\deg g_{ij} - 1}$.
:::

::: example ex:hadj-gcd-table (Una tabella di MCD)
Sia $A$ con fattori invarianti $d_1 = x - 1$ e $d_2 = (x - 1)^2(x - 2)$, e $B$ con fattori invarianti $e_1 = x - 2$ e $e_2 = (x - 1)(x - 2)^2$. Entrambe sono $4 \times 4$. Gli MCD sono $1$, $x - 1$, $x - 2$ e $(x - 1)(x - 2)$, con gradi $0, 1, 1, 2$. Quindi lo spazio delle $X$ tali che $XA = BX$ ha dimensione $4$, su $16$. La @fig:hadj-gcd-table mostra la tabella.
:::

::: figure fig:hadj-gcd-table {fig=a6-hadj-gcd-table width=0.8}
La tabella dei $\deg \gcd(d_i, e_j)$ per i fattori invarianti dell'@ex:hadj-gcd-table. Le righe sono $d_1 = x - 1$ e $d_2 = (x - 1)^2(x - 2)$, e le colonne sono $e_1 = x - 2$ e $e_2 = (x - 1)(x - 2)^2$. Ogni casella mostra il massimo comune divisore e il suo grado. La somma dei gradi è $4$, la dimensione dello spazio delle $X$ tali che $XA = BX$.
:::

## Il commutante di una matrice

Per $B = A$, $\gcd(d_i, d_j) = d_{\min(i, j)}$. L'indice $i$ è quello minore per la coppia $(i, i)$ e per $2(s - i)$ altre coppie. Quindi le matrici che commutano con $A$ formano uno spazio di dimensione
$$ \sum_{i=1}^{s} \bigl(2(s - i) + 1\bigr) \deg d_i . $$ {#eq:hadj-commutant}
Questa dimensione è almeno $\sum_i \deg d_i = n$. I polinomi in $A$ commutano con $A$. Formano uno spazio di dimensione $\deg d_s$, il grado del polinomio minimo (@cor:canf-char-min). Quando $s = 1$ entrambi i numeri sono $n$, quindi ogni matrice che commuta con $A$ è un polinomio in $A$.

Un blocco di Jordan $J = \lambda I + N$ di dimensione $n$ ha l'unico fattore invariante $(x - \lambda)^n$. Quindi le matrici che commutano con $J$ sono i polinomi $c_0 I + c_1 N + \dots + c_{n-1} N^{n-1}$: le matrici triangolari superiori costanti lungo ogni diagonale. La @fig:hadj-commuting le mostra.

::: figure fig:hadj-commuting {fig=a6-hadj-commuting width=0.95}
Matrici che commutano con matrici di Jordan nilpotenti. (a) Per un blocco di dimensione $4$: una matrice $X$ con $XJ = JX$ è costante lungo ogni diagonale e $0$ sotto di essa, con $4$ elementi liberi. (b) Per blocchi di dimensioni $2$ e $1$: le matrici che commutano, $\begin{bmatrix} a & b & c \\ 0 & a & 0 \\ 0 & d & e \end{bmatrix}$, hanno $5$ elementi liberi, il numero $\sum_{i, j} \min(p_i, p_j)$ per $p = (2, 1)$.
:::

Per una matrice nilpotente con blocchi di Jordan di dimensioni $p_1 \geq \dots \geq p_s$, i fattori invarianti sono $x^{p_s} \mid \dots \mid x^{p_1}$. La dimensione è $\sum_{i, j} \min(p_i, p_j)$. Per i blocchi $(2, 1)$ si ottiene $2 + 1 + 1 + 1 = 5$, come nella @fig:hadj-commuting.

## L'equazione di Sylvester

L'applicazione $L(X) = XA - BX$ è lineare su $k^{m \times n}$. Il suo nucleo è $\operatorname{Hom}_{k[x]}(V_A, V_B)$. Quindi l'equazione $XA - BX = C$ ammette esattamente una soluzione per ogni $C$ quando ogni $\gcd(d_i, e_j)$ vale $1$. Poiché $d_i \mid d_s$ e $e_j \mid e_t$, ciò vale esattamente quando i polinomi minimi $d_s$ ed $e_t$ sono coprimi. Il massimo comune divisore non cambia quando si ingrandisce $k$, poiché è determinato dall'algoritmo di Euclide. Quindi la condizione è che $A$ e $B$ non abbiano alcun autovalore comune in un campo algebricamente chiuso che contiene $k$. Su $\mathbb{C}$ questo è il @cor:tp-sylvester per le matrici $-B$ e $A$. La dimostrazione data qui funziona su ogni campo.

Ad esempio, sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e $B = \operatorname{diag}(1, 2)$. Allora $d_1 = (x - 1)^2$, $e_1 = (x - 1)(x - 2)$ e l'MCD è $x - 1$. Quindi le soluzioni di $XA = BX$ formano una retta, generata da $X = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, e $XA - BX = C$ per qualche $C$ non ha soluzione.

::: algorithm alg:hadj-commutant-dimension (La dimensione dello spazio delle $X$ con $XA = BX$) {lean="none: the proof that the method is correct rests on the dimension formula for the matrices X with XA = BX, which is not in Lean yet"}
Ingressi: una matrice $A$ di tipo $n \times n$ e una matrice $B$ di tipo $m \times m$ su $\mathbb{Q}$. Uscita: $\dim \{X : XA = BX\}$, calcolato in due modi.

1. costruisci il sistema $mn \times mn$ nelle incognite di $X$: $(XA - BX)_{ij} = \sum_l X_{il} A_{lj} - \sum_l B_{il} X_{lj}$
2. $D_1 \gets mn - \operatorname{rank}$ del sistema, per riduzione per righe
3. $d_1, \dots, d_s \gets$ i fattori invarianti di $A$, e $e_1, \dots, e_t$ quelli di $B$ (@alg:canf-rational)
4. $D_2 \gets \sum_{i, j} \deg \gcd(d_i, e_j)$
5. restituisci $D_1$ e $D_2$
:::

Per il @thm:hadj-commuting-dimension, $D_1 = D_2$. La funzione `EliminationDim` in `examples/A6/hom` costruisce il sistema del passo 1, mentre `GcdDim` segue i passi 3 e 4. Il test `TestRandom` le confronta su matrici casuali con autovalori ripetuti.

```go file=examples/A6/hom/hom.go region=system
n, m := len(a), len(b)
sys := make([][]*big.Rat, 0, m*n)
for i := 0; i < m; i++ {
    for j := 0; j < n; j++ {
        row := make([]*big.Rat, m*n)
        for t := range row {
            row[t] = new(big.Rat)
        }
        for l := 0; l < n; l++ { // (XA)_ij = sum_l X_il A_lj
            row[i*n+l].Add(row[i*n+l], a[l][j])
        }
        for l := 0; l < m; l++ { // (BX)_ij = sum_l B_il X_lj
            row[l*n+j].Sub(row[l*n+j], b[i][l])
        }
        sys = append(sys, row)
    }
}
return len(modules.NullSpace[*big.Rat](field.Q{}, sys, m*n))
```

::: check chk:hadj-commuting
1. Trova la dimensione dello spazio delle matrici che commutano con $\operatorname{diag}(2, 2, 3, 3, 3)$, usando l'@eq:hadj-commutant e direttamente.
2. Trova tutte le matrici $2 \times 2$ che commutano con $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$.
3. Per quali $\lambda$ l'equazione $X \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} - \lambda X = C$ ammette esattamente una soluzione $X \in k^{1 \times 2}$ per ogni $C$?
:::
