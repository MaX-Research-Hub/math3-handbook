---
title: Le algebre classiche
source: content/A9-lie-algebras/01-lie-algebras/03-lalg-classical.md
source_hash: "fc0183fe"
translator: agent
reviewed_by: ""
---

## Matrici a traccia nulla

::: definition def:lalg-classical (Le algebre di Lie classiche)
Sia $V$ uno spazio vettoriale di dimensione $n$ su $k$.

1. L'**algebra di Lie lineare generale** $\mathfrak{gl}(V)$ è lo spazio delle applicazioni lineari $V \to V$ con il commutatore $[x, y] = xy - yx$. La sua forma matriciale è $\mathfrak{gl}_n$, le matrici $n \times n$ su $k$ con lo stesso commutatore.
2. L'**algebra di Lie lineare speciale** $\mathfrak{sl}_n$ è lo spazio degli $x \in \mathfrak{gl}_n$ con $\operatorname{tr} x = 0$.
3. Sia $\beta$ una forma bilineare non degenere su $V$. Se $\beta$ è simmetrica, l'**algebra di Lie ortogonale** $\mathfrak{so}(V, \beta)$ è lo spazio degli $x \in \mathfrak{gl}(V)$ tali che $\beta(xv, w) + \beta(v, xw) = 0$ per ogni $v, w \in V$. Se $\beta$ è alternante, la stessa condizione definisce l'**algebra di Lie simplettica** $\mathfrak{sp}(V, \beta)$.
:::

::: lean def:lalg-classical
:::

Per la @prop:lalg-associative, $\mathfrak{gl}(V)$ e $\mathfrak{gl}_n$ sono algebre di Lie. Per $\mathfrak{sl}_n$, la traccia della @def:trace soddisfa $\operatorname{tr}(xy) = \operatorname{tr}(yx)$, quindi $\operatorname{tr}[x, y] = 0$. Per le forme, se $x$ e $y$ soddisfano la condizione, allora $\beta(xyv, w) = -\beta(yv, xw) = \beta(v, yxw)$, e nello stesso modo $\beta(yxv, w) = \beta(v, xyw)$. Sottraendo: $\beta([x, y]v, w) = -\beta(v, [x, y]w)$, che è la condizione per $[x, y]$.

Le unità matriciali $E_{ij}$ formano una base di $\mathfrak{gl}_n$, con $E_{ij} E_{kl} = \delta_{jk} E_{il}$ e
$$ [E_{ij}, E_{kl}] = \delta_{jk} E_{il} - \delta_{li} E_{kj} . $$ {#eq:lalg-matrix-units}
Per $n = 2$, le matrici $e$, $h$, $f$ dell'@eq:lalg-efh formano una base di $\mathfrak{sl}_2$, con
$$ [h, e] = 2e, \qquad [h, f] = -2f, \qquad [e, f] = h . $$ {#eq:lalg-sl2-table}
(@fig:lalg-sl2-table). Il Capitolo 2 costruisce tutte le rappresentazioni di $\mathfrak{sl}_2$ a partire da queste tre regole.

::: figure fig:lalg-sl2-table {fig=a9-lalg-sl2-table width=0.7}
La tabella del commutatore di $\mathfrak{sl}_2$ come triangolo: $h$ moltiplica $e$ per $2$ e $f$ per $-2$, e $[e, f] = h$. La tabella a destra elenca $[x, y]$ con $x$ sulla riga.
:::

## Matrici che conservano una forma

Sia $\beta$ di matrice $S$ in una base di $V$ (@def:form-matrix). Allora $\beta(v, w) = v^{\mathsf T} S w$ per le colonne di coordinate $v$ e $w$, e la condizione della @def:lalg-classical diventa $x^{\mathsf T} S + S x = 0$ per la matrice $x$. Poiché $S^{\mathsf T} = \pm S$, ciò significa $(Sx)^{\mathsf T} = x^{\mathsf T} S^{\mathsf T} = \pm x^{\mathsf T} S = \mp S x$. Quindi l'applicazione $x \mapsto Sx$ è una biiezione lineare dall'algebra sulle matrici antisimmetriche quando $\beta$ è simmetrica, e sulle matrici simmetriche quando $\beta$ è alternante. Per $S = I_n$ la condizione è $x^{\mathsf T} = -x$, e scriviamo $\mathfrak{so}_n$ per le matrici antisimmetriche $n \times n$. Per la matrice
$$ J_n = \begin{bmatrix} 0 & I_n \\ -I_n & 0 \end{bmatrix} $$
della forma alternante standard (@thm:form-symplectic-basis), scriviamo $\mathfrak{sp}_{2n}$ per le matrici $2n \times 2n$ con $x^{\mathsf T} J_n + J_n x = 0$.

::: proposition prop:lalg-classical-dimensions (Dimensioni delle algebre classiche)
Su ogni campo, $\dim \mathfrak{gl}_n = n^2$ e $\dim \mathfrak{sl}_n = n^2 - 1$, e $\mathfrak{sp}(V, \beta)$ ha dimensione $m(2m + 1)$ quando $\dim V = 2m$. Se la caratteristica di $k$ non è $2$, allora $\mathfrak{so}(V, \beta)$ ha dimensione $n(n - 1)/2$ quando $\dim V = n$.
:::

::: proof
Le unità matriciali danno $\dim \mathfrak{gl}_n = n^2$. La traccia manda $\mathfrak{gl}_n$ su $k$, quindi il suo nucleo $\mathfrak{sl}_n$ ha dimensione $n^2 - 1$.

Per l'osservazione che precede l'enunciato, $\mathfrak{sp}(V, \beta)$ ha dimensione $2m(2m + 1)/2 = m(2m + 1)$, quella delle matrici simmetriche $2m \times 2m$. Fuori dalla caratteristica $2$, una matrice antisimmetrica ha diagonale nulla, quindi $\mathfrak{so}(V, \beta)$ ha dimensione $n(n - 1)/2$.
:::

::: lean prop:lalg-classical-dimensions
:::

Per $x$ con righe $(a, b)$ e $(c, d)$, $J_1 x$ ha righe $(c, d)$ e $(-a, -b)$, ed è simmetrica esattamente quando $d = -a$. Quindi $\mathfrak{sp}_2 = \mathfrak{sl}_2$.

::: example ex:lalg-block-shapes (Forme a blocchi)
Scriviamo una matrice $2n \times 2n$ a blocchi come $x = \begin{bmatrix} A & B \\ C & D \end{bmatrix}$ con blocchi $n \times n$. Allora $J_n x = \begin{bmatrix} C & D \\ -A & -B \end{bmatrix}$. Questa è simmetrica esattamente quando $B^{\mathsf T} = B$, $C^{\mathsf T} = C$ e $D = -A^{\mathsf T}$. Quindi
$$ \mathfrak{sp}_{2n} = \left\{ \begin{bmatrix} A & B \\ C & -A^{\mathsf T} \end{bmatrix} : B^{\mathsf T} = B, \ C^{\mathsf T} = C \right\} . $$
Il conteggio è $n^2 + n(n + 1) = n(2n + 1)$. Per la forma simmetrica di matrice $S = \begin{bmatrix} 0 & I_n \\ I_n & 0 \end{bmatrix}$, lo stesso calcolo dà $Sx = \begin{bmatrix} C & D \\ A & B \end{bmatrix}$. Questa è antisimmetrica esattamente quando $B$ e $C$ sono antisimmetriche e $D = -A^{\mathsf T}$, il che dà $n^2 + n(n - 1) = 2n(2n - 1)/2$ dimensioni fuori dalla caratteristica $2$ (@fig:lalg-classical-shapes).
:::

::: figure fig:lalg-classical-shapes {fig=a9-lalg-classical-shapes width=0.95}
Le forme a blocchi per $n = 3$: l'algebra ortogonale di $S$ (a sinistra), con blocchi antisimmetrici negli angoli, e $\mathfrak{sp}_6$ (a destra), con blocchi simmetrici negli angoli. Gli elementi liberi sono ombreggiate, gli elementi fissati dalle altre sono bianche e gli zeri imposti sono contrassegnati con $0$.
:::

Se $S' = P^{\mathsf T} S P$, allora l'applicazione $x \mapsto P^{-1} x P$ trasporta l'algebra di $S$ in quella di $S'$ e conserva i commutatori. Su $\mathbb{C}$ ogni forma simmetrica non degenere ammette una base ortogonale (@thm:form-orthogonal-basis). Se dividiamo ogni vettore $v$ di questa base per una radice quadrata del valore della forma su $(v, v)$, la base diventa ortonormale, quindi l'algebra di $S$ qui sopra è una copia di $\mathfrak{so}_{2n}(\mathbb{C})$.

## Matrici triangolari e algebra di Heisenberg

Le matrici triangolari superiori $n \times n$ formano un'algebra di Lie $\mathfrak{b}_n$, e quelle strettamente triangolari superiori formano $\mathfrak{n}_n$. Ogni commutatore in $\mathfrak{b}_n$ sta in $\mathfrak{n}_n$.

::: definition def:lalg-heisenberg (Algebra di Lie di Heisenberg) {lean="none: Mathlib has no Heisenberg Lie algebra in v4.36.0"}
L'**algebra di Lie di Heisenberg** su $k$ è l'algebra di Lie con base $x, y, z$ e commutatori $[x, y] = z, [x, z] = 0, [y, z] = 0$.
:::

Per la @prop:lalg-jacobi-basis, basta una verifica: $[x, [y, z]] + [y, [z, x]] + [z, [x, y]] = [z, z] = 0$. L'algebra è $\mathfrak{n}_3$: per l'@eq:lalg-matrix-units, $x = E_{12}$, $y = E_{23}$ e $z = E_{13}$ soddisfano $[E_{12}, E_{23}] = E_{13}$, $[E_{12}, E_{13}] = 0$ e $[E_{23}, E_{13}] = 0$ (@fig:lalg-heisenberg).

::: figure fig:lalg-heisenberg {fig=a9-lalg-heisenberg width=0.8}
L'algebra di Heisenberg come $\mathfrak{n}_3$, con $x = E_{12}$, $y = E_{23}$ e $z = E_{13}$ sopra la diagonale. Le frecce mostrano l'unico commutatore non nullo $[x, y] = z$.
:::

## Rotazioni e prodotto vettoriale

Su $\mathbb{R}$, le matrici $L_1$, $L_2$, $L_3$ dell'@eq:lalg-l-matrices formano una base di $\mathfrak{so}_3$. Per $\mathbf{v} = (v_1, v_2, v_3)$ poni
$$ \hat{\mathbf{v}} = v_1 L_1 + v_2 L_2 + v_3 L_3 = \begin{bmatrix} 0 & -v_3 & v_2 \\ v_3 & 0 & -v_1 \\ -v_2 & v_1 & 0 \end{bmatrix} . $$ {#eq:lalg-hat}

::: proposition prop:lalg-so3-cross ($\mathfrak{so}_3$ è il prodotto vettoriale)
L'applicazione $\mathbf{v} \mapsto \hat{\mathbf{v}}$ è una biiezione lineare $\mathbb{R}^3 \to \mathfrak{so}_3$. Per ogni $\mathbf{v}, \mathbf{w} \in \mathbb{R}^3$,
$$ \hat{\mathbf{v}} \mathbf{w} = \mathbf{v} \times \mathbf{w} \qquad \text{e} \qquad \widehat{\mathbf{v} \times \mathbf{w}} = [\hat{\mathbf{v}}, \hat{\mathbf{w}}] . $$
Quindi $\mathbb{R}^3$ con il prodotto vettoriale è isomorfo all'algebra di Lie reale $\mathfrak{so}_3$.
:::

::: proof
L'applicazione è lineare ed è una biiezione poiché $L_1$, $L_2$, $L_3$ formano una base. Gli elementi di $\hat{\mathbf{v}} \mathbf{w}$ sono $v_2 w_3 - v_3 w_2$, $v_3 w_1 - v_1 w_3$ e $v_1 w_2 - v_2 w_1$, gli elementi di $\mathbf{v} \times \mathbf{w}$ nella @def:cross-product.

Entrambi i membri dell'ultima regola sono bilineari e alternanti, quindi basta verificarla sulle coppie $(\mathbf{e}_1, \mathbf{e}_2)$, $(\mathbf{e}_2, \mathbf{e}_3)$, $(\mathbf{e}_3, \mathbf{e}_1)$. Poiché $\hat{\mathbf{e}}_i = L_i$, la Sezione 1.1 e l'@eq:lalg-cross-basis danno $\widehat{\mathbf{e}_1 \times \mathbf{e}_2} = L_3 = [L_1, L_2]$, e le altre due nello stesso modo.
:::

::: lean prop:lalg-so3-cross
:::

L'@exr:lalg-so3-cross fornisce una seconda dimostrazione. Questo spiega la figura iniziale: il commutatore di due piccole rotazioni è la piccola rotazione attorno al prodotto vettoriale dei loro assi.

::: check chk:lalg-classical
1. Scrivi una base di $\mathfrak{so}_4$ e verifica la sua dimensione con la @prop:lalg-classical-dimensions.
2. Calcola $[E_{13}, E_{32}]$ e $[E_{13}, E_{31}]$ in $\mathfrak{gl}_3$ con l'@eq:lalg-matrix-units.
3. Trova $\hat{\mathbf{v}}$ per $\mathbf{v} = (1, 2, 3)$ e verifica che $\hat{\mathbf{v}} \mathbf{v} = \mathbf{0}$.
:::
