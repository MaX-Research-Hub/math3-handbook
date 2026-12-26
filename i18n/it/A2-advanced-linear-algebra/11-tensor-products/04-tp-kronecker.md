---
title: Prodotti tensoriali di applicazioni e prodotto di Kronecker
source: content/A2-advanced-linear-algebra/11-tensor-products/04-tp-kronecker.md
source_hash: "e9f5f318"
translator: agent
reviewed_by: ""
---

Due applicazioni lineari $S : V \to V'$ e $T : W \to W'$ agiscono insieme sui due fattori di $V \otimes W$. In coordinate questo dà un prodotto di matrici che non è quello abituale.

::: proposition prop:tp-map-product (Prodotto tensoriale di applicazioni)
Siano $S : V \to V'$ e $T : W \to W'$ applicazioni lineari. Esiste una sola applicazione lineare $S \otimes T : V \otimes W \to V' \otimes W'$ tale che
$$ (S \otimes T)(v \otimes w) = Sv \otimes Tw \quad \text{per ogni } v \in V, \ w \in W. $$
Per applicazioni lineari $S' : V'' \to V$ e $T' : W'' \to W$ si ha $(S \otimes T)(S' \otimes T') = SS' \otimes TT'$, e $\mathrm{id}_V \otimes \mathrm{id}_W$ è l'identità di $V \otimes W$. Se $S$ e $T$ sono invertibili, anche $S \otimes T$ lo è, con inversa $S^{-1} \otimes T^{-1}$.
:::

::: proof
L'applicazione $(v, w) \mapsto Sv \otimes Tw$ è bilineare, quindi la proprietà universale dà esattamente un'applicazione lineare di questo tipo. I due membri della regola del prodotto sono applicazioni lineari che mandano $v \otimes w$ in $SS'v \otimes TT'w$, e i tensori puri generano lo spazio, quindi sono uguali. L'enunciato sull'identità si dimostra nello stesso modo, e l'inversa segue dalla regola del prodotto.
:::

::: lean prop:tp-map-product
:::

## Il prodotto di Kronecker

::: definition def:tp-kronecker (Prodotto di Kronecker)
Il **prodotto di Kronecker** di una matrice $m \times n$ $A = [a_{ij}]$ e di una matrice $B$ di dimensione $p \times q$ è la matrice a blocchi $mp \times nq$
$$ A \otimes B = \begin{bmatrix} a_{11} B & a_{12} B & \cdots & a_{1n} B \\ \vdots & \vdots & & \vdots \\ a_{m1} B & a_{m2} B & \cdots & a_{mn} B \end{bmatrix}. $$ {#eq:tp-kronecker}
Il suo elemento in riga $(i - 1)p + k$ e colonna $(j - 1)q + l$ è $a_{ij} b_{kl}$.
:::

::: lean def:tp-kronecker
:::

La @fig:tp-kronecker-pattern mostra lo schema a blocchi per due matrici $2 \times 2$. Il prodotto di Kronecker di due vettori colonna è un vettore colonna: per $u \in F^m$ e $w \in F^p$, il vettore $u \otimes w$ ha i blocchi $u_1 w, \dots, u_m w$. Tramite l'isomorfismo dell'@eq:tp-matrices è la matrice $u w^{\mathsf T}$ letta riga per riga.

::: figure fig:tp-kronecker-pattern {fig=a2-tp-kronecker-pattern width=1}
Il prodotto di Kronecker di $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ e $B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. Le linee spesse dividono $A \otimes B$ in quattro blocchi delle dimensioni di $B$, e il blocco in posizione $(i, j)$ è $a_{ij} B$.
:::

Si usa anche il nome prodotto tensoriale di matrici, e il teorema seguente lo giustifica.

::: theorem thm:tp-kronecker-matrix (La matrice di $S \otimes T$)
Sia $S : V \to V'$ l'applicazione con matrice $A$ di dimensione $m \times n$ nelle basi $e_1, \dots, e_n$ di $V$ ed $e'_1, \dots, e'_m$ di $V'$, e sia $T : W \to W'$ dotata della matrice $B$ di dimensione $p \times q$ nelle basi $f_1, \dots, f_q$ di $W$ ed $f'_1, \dots, f'_p$ di $W'$. Ordiniamo in modo lessicografico le basi $e_j \otimes f_l$ di $V \otimes W$ ed $e'_i \otimes f'_k$ di $V' \otimes W'$:
$$ e_1 \otimes f_1, \ e_1 \otimes f_2, \ \dots, \ e_1 \otimes f_q, \ e_2 \otimes f_1, \ \dots, \ e_n \otimes f_q, $$
e analogamente per la seconda base. Allora la matrice di $S \otimes T$ in queste basi è $A \otimes B$.
:::

::: proof
Le colonne di $A$ e $B$ danno $Se_j = \sum_i a_{ij} e'_i$ e $Tf_l = \sum_k b_{kl} f'_k$. Quindi
$$ (S \otimes T)(e_j \otimes f_l) = Se_j \otimes Tf_l = \sum_{i=1}^{m} \sum_{k=1}^{p} a_{ij} b_{kl} \, e'_i \otimes f'_k. $$
Il vettore di base $e_j \otimes f_l$ è il numero $(j - 1)q + l$ nell'ordine di $V \otimes W$, e $e'_i \otimes f'_k$ è il numero $(i - 1)p + k$ nell'ordine di $V' \otimes W'$. Quindi la matrice ha l'elemento $a_{ij} b_{kl}$ in riga $(i - 1)p + k$ e colonna $(j - 1)q + l$, che è l'elemento di $A \otimes B$.
:::

::: lean thm:tp-kronecker-matrix
:::

Con la @prop:tp-map-product, il teorema trasforma regole sulle applicazioni in regole sulle matrici.

::: proposition prop:tp-kronecker-rules (Regole del prodotto di Kronecker)
Per matrici di dimensioni tali che i prodotti siano definiti,

1. $(A \otimes B)(C \otimes D) = AC \otimes BD$;
2. $(A \otimes B)^{\mathsf T} = A^{\mathsf T} \otimes B^{\mathsf T}$;
3. se $A$ e $B$ sono invertibili, $(A \otimes B)^{-1} = A^{-1} \otimes B^{-1}$;
4. se $A$ e $B$ sono quadrate, $\operatorname{tr}(A \otimes B) = \operatorname{tr} A \cdot \operatorname{tr} B$.
:::

::: proof
La regola 1 è la regola del prodotto della @prop:tp-map-product letta attraverso il @thm:tp-kronecker-matrix, con $A$, $B$, $C$, $D$ matrici di applicazioni tra spazi di colonne. La regola 3 segue dalla regola 1. Per la regola 2, l'elemento di $(A \otimes B)^{\mathsf T}$ in riga $(j - 1)q + l$ e colonna $(i - 1)p + k$ è $a_{ij} b_{kl}$, ed è l'elemento di $A^{\mathsf T} \otimes B^{\mathsf T}$ in quella posizione. Per la regola 4, i blocchi diagonali di $A \otimes B$ sono $a_{11} B, \dots, a_{nn} B$, quindi la traccia è $\sum_i a_{ii} \operatorname{tr} B$.
:::

::: lean prop:tp-kronecker-rules
:::

Il prodotto di Kronecker non è commutativo, ma l'isomorfismo $V \otimes W \to W \otimes V$ del @thm:tp-isomorphisms permuta i vettori di base, quindi $B \otimes A = P (A \otimes B) Q$ per due matrici di permutazione $P$ e $Q$, e $P = Q^{-1}$ quando $A$ e $B$ sono quadrate.

La funzione Go `Kron` in `examples/A2/tensor/kron.go` calcola gli elementi $a_{ij} b_{kl}$ della @def:tp-kronecker con indici a partire da 0. I suoi test verificano l'esempio della @fig:tp-kronecker-pattern e la regola 1 della @prop:tp-kronecker-rules su matrici casuali.

## Autovalori e determinante

::: proposition prop:tp-kronecker-eigen (Autovalori di $A \otimes B$) {lean="none: the proof needs the triangular form of A and B over C and the Kronecker product of two triangular matrices, and it is long"}
Sia $A$ una matrice complessa $n \times n$ con autovalori $\lambda_1, \dots, \lambda_n$ e $B$ una matrice complessa $m \times m$ con autovalori $\mu_1, \dots, \mu_m$, ciascuna lista con le molteplicità algebriche. Allora gli $nm$ autovalori di $A \otimes B$ sono i prodotti $\lambda_i \mu_k$, e quelli di $A \otimes I_m + I_n \otimes B$ sono le somme $\lambda_i + \mu_k$.
:::

::: proof
Per il @thm:inv-triangularization, $A = P R P^{-1}$ e $B = Q R' Q^{-1}$ con $R$ e $R'$ triangolari superiori. Per le regole 1 e 3 della @prop:tp-kronecker-rules, $A \otimes B$ è simile a $R \otimes R'$, che è triangolare superiore con elementi diagonali $\lambda_i \mu_k$; l'@exr:tp-kronecker-eigen-proof verifica ciò e l'enunciato per la somma.
:::

Il determinante non richiede numeri complessi e vale su ogni campo.

::: proposition prop:tp-kronecker-det (Determinante di un prodotto di Kronecker)
Per una matrice $A$ di dimensione $n \times n$ e una matrice $B$ di dimensione $m \times m$ su $F$,
$$ \det(A \otimes B) = (\det A)^m (\det B)^n. $$ {#eq:tp-kronecker-det}
:::

::: proof
Per la regola 1 della @prop:tp-kronecker-rules, $A \otimes B = (A \otimes I_m)(I_n \otimes B)$. Il secondo fattore è a blocchi diagonali con $n$ blocchi $B$. Il primo è $P^{-1}(I_m \otimes A)P$ per una matrice di permutazione $P$, per l'osservazione dopo le regole. La regola del prodotto del @thm:det-product dà $(\det A)^m (\det B)^n$.
:::

::: lean prop:tp-kronecker-det
:::

## L'identità con vec

Molte equazioni matriciali hanno l'incognita al centro di un prodotto, come $AXB = C$. Il prodotto tensoriale le trasforma in ordinari sistemi lineari. Scriviamo $\operatorname{vec} X$ per la colonna di lunghezza $np$ ottenuta da una matrice $X$ di dimensione $n \times p$ impilando le sue colonne, la prima in alto, come nella @fig:tp-vec-trick (a). Allora $\operatorname{vec}$ è un isomorfismo da $F^{n \times p}$ a $F^{np}$, e $\operatorname{vec}(u w^{\mathsf T}) = w \otimes u$ per colonne $u \in F^n$ e $w \in F^p$, poiché la colonna $j$ di $u w^{\mathsf T}$ è $w_j u$.

::: proposition prop:tp-vec (L'identità con vec)
Per una matrice $A$ di dimensione $m \times n$, una matrice $X$ di dimensione $n \times p$ e una matrice $B$ di dimensione $p \times q$,
$$ \operatorname{vec}(AXB) = (B^{\mathsf T} \otimes A) \operatorname{vec} X. $$ {#eq:tp-vec}
:::

::: proof
Entrambi i membri sono lineari in $X$, e le matrici $u w^{\mathsf T}$ generano $F^{n \times p}$, quindi basta prendere $X = u w^{\mathsf T}$. Allora $AXB = (Au)(B^{\mathsf T} w)^{\mathsf T}$, e
$$ \operatorname{vec}(AXB) = B^{\mathsf T} w \otimes Au = (B^{\mathsf T} \otimes A)(w \otimes u) = (B^{\mathsf T} \otimes A) \operatorname{vec} X, $$
per la regola 1 della @prop:tp-kronecker-rules applicata ai vettori colonna $w$ e $u$.
:::

::: lean prop:tp-vec
:::

::: figure fig:tp-vec-trick {fig=a2-tp-vec-trick width=1}
(a) L'applicazione $\operatorname{vec}$ impila le colonne di $X$. (b) Le dimensioni nell'@eq:tp-vec per una matrice $A$ di dimensione $3 \times 3$ e una matrice $B$ di dimensione $2 \times 2$: la matrice $B^{\mathsf T} \otimes A$ di dimensione $6 \times 6$ ha quattro blocchi $b_{ji} A$, e agisce sulla colonna $\operatorname{vec} X$ di lunghezza 6.
:::

L'identità funziona anche nella direzione opposta, e questa direzione fa risparmiare tempo. Per moltiplicare la matrice $B^{\mathsf T} \otimes A$ di dimensione $mq \times np$ per un vettore $v$, un programma non ha bisogno di costruirla. Spezza $v$ nelle colonne di una matrice $X$ e calcola $AXB$.

::: algorithm alg:tp-vec-trick (Prodotto per una matrice di Kronecker)
1. sia $A$ una matrice $m \times n$, $B$ una matrice $p \times q$ e $v$ di lunghezza $np$
2. spezza $v$ in $p$ colonne di lunghezza $n$: la matrice $X$ di dimensione $n \times p$ con $\operatorname{vec} X = v$
3. calcola $Y = (AX)B$
4. restituisci $\operatorname{vec} Y$
:::

La funzione Go `KronMulVec` in `examples/A2/tensor/kron.go` segue questi passi.

Con le quattro dimensioni uguali a $n$, il costo passa da $2n^4$ a $4n^3$ operazioni, e la memoria da $n^4$ numeri a $n^2$. Per $n = 40$ i benchmark del pacchetto hanno misurato 28,5 ms con la matrice costruita e 0,59 ms con l'@alg:tp-vec-trick. Il conteggio delle operazioni spiega un fattore 20, e il resto deriva dalla memoria: la matrice costruita occupa 20 MB, più di quanto entra nella cache.

## L'equazione di Sylvester

L'equazione $AX + XB = C$, con $A$ di dimensione $m \times m$, $B$ di dimensione $n \times n$ e l'incognita $X$ di dimensione $m \times n$, è l'equazione di Sylvester. Compare nella teoria del controllo e nello studio della stabilità delle equazioni differenziali. Per l'@eq:tp-vec, scrivendo $AX = AXI_n$ e $XB = I_m X B$, essa è il sistema lineare
$$ (I_n \otimes A + B^{\mathsf T} \otimes I_m) \operatorname{vec} X = \operatorname{vec} C $$ {#eq:tp-sylvester}
di dimensione $mn$.

::: corollary cor:tp-sylvester (Quando l'equazione di Sylvester ha un'unica soluzione) {lean="none: the proof needs the eigenvalues of the Kronecker sum, which this library has not stated yet"}
Siano $A$ e $B$ matrici quadrate complesse. L'equazione $AX + XB = C$ ha esattamente una soluzione $X$ per ogni $C$ se e solo se nessun autovalore $\lambda$ di $A$ e autovalore $\mu$ di $B$ soddisfano $\lambda + \mu = 0$. Equivalentemente, $A$ e $-B$ non hanno autovalori comuni.
:::

::: proof
Il sistema @eq:tp-sylvester ha esattamente una soluzione per ogni termine noto se e solo se la sua matrice è invertibile, il che avviene quando 0 non è un autovalore. La matrice $B^{\mathsf T}$ ha gli stessi autovalori $\mu_k$ di $B$, quindi per la @prop:tp-kronecker-eigen, applicata con i fattori nell'ordine $B^{\mathsf T}$, $A$, gli autovalori di $I_n \otimes A + B^{\mathsf T} \otimes I_m$ sono le somme $\mu_k + \lambda_i$.
:::

::: check chk:tp-kronecker
1. Calcola $\begin{bmatrix} 1 & -1 \end{bmatrix} \otimes \begin{bmatrix} 2 \\ 3 \end{bmatrix}$ e $\begin{bmatrix} 2 \\ 3 \end{bmatrix} \otimes \begin{bmatrix} 1 & -1 \end{bmatrix}$.
2. Una matrice $3 \times 3$ $A$ ha determinante 2 e una matrice $B$ di dimensione $2 \times 2$ ha determinante 5. Trova $\det(A \otimes B)$ e $\operatorname{tr}(I_3 \otimes B)$ se $\operatorname{tr} B = 4$.
3. Scrivi $\operatorname{vec}\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$, e la matrice in cui si trasforma $AX$ nell'@eq:tp-vec quando $B = I$.
:::
