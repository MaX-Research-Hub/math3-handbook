---
title: Soluzioni
source: content/A1-linear-algebra/10-orthogonality/solutions.md
source_hash: "6aac0fa7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inner-products
1. No. Il prodotto è $(u_1 + u_2)(v_1 + v_2)$ e per $\mathbf{u} = \mathbf{v} = (1, -1)$ dà $1 - 1 - 1 + 1 = 0$ con $\mathbf{u} \neq \mathbf{0}$. La positività non vale.
2. $\lVert x^2 \rVert^2 = \int_0^1 x^4 \, dx = \tfrac15$, quindi $\lVert x^2 \rVert = 1/\sqrt5$.
3. $(3, -2)$, poiché $2 \cdot 1 \cdot 3 + 3 \cdot 1 \cdot (-2) = 0$. Anche ogni multiplo non nullo funziona.
:::

::: answer chk:orthonormal-bases
1. Ogni vettore ha lunghezza $\sqrt{1 + 4 + 4}/3 = 1$ e i prodotti scalari sono $(2 + 2 - 4)/9$, $(2 - 4 + 2)/9$ e $(4 - 2 - 2)/9$, tutti uguali a 0. Per il @thm:orthogonal-independent tre vettori ortonormali in $\mathbb{R}^3$ formano una base. Le coordinate di $(3, 0, 3)$ sono $(3 + 0 + 6)/3 = 3$, $(6 + 0 - 6)/3 = 0$ e $(6 + 0 + 3)/3 = 3$.
2. $(a, b) = (\tfrac45, -\tfrac35)$ oppure $(a, b) = (-\tfrac45, \tfrac35)$.
3. $\lVert Q\mathbf{x} \rVert^2 = \mathbf{x}^{\mathsf T}Q^{\mathsf T}Q\mathbf{x} = \lVert \mathbf{x} \rVert^2$, quindi $\lVert Q\mathbf{x} \rVert = 5$.
:::

::: answer chk:complements
1. $W^{\perp}$ è la retta dei vettori ortogonali a $(1, 0, 1)$ e $(0, 1, 1)$, cioè le soluzioni di $x + z = 0$ e $y + z = 0$. È la retta per $(1, 1, -1)$.
2. $C(A^{\mathsf T})^{\perp} = N(A)$ ha dimensione $5 - 2 = 3$ e $C(A)^{\perp} = N(A^{\mathsf T})$ ha dimensione $3 - 2 = 1$.
3. No. Il complemento di una retta in $\mathbb{R}^3$ è un piano, per il @thm:complement. Il vettore $(1, 1, 1)$ appartiene al complemento della retta per $(1, -1, 0)$, ma lo stesso vale per $(0, 0, 1)$, che non sta sulla retta per $(1, 1, 1)$.
:::

::: answer chk:projections
1. $\mathbf{a} \cdot \mathbf{b} = 6$ e $\mathbf{a} \cdot \mathbf{a} = 3$, quindi $\mathbf{p} = 2\mathbf{a} = (2, 2, 2)$ e $\mathbf{e} = (-1, 0, 1)$, con $\mathbf{e} \cdot \mathbf{a} = 0$.
2. $P = \tfrac15\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ e $P^2 = \tfrac{1}{25}\begin{bmatrix} 5 & 10 \\ 10 & 20 \end{bmatrix} = P$.
3. $\mathbf{0}$. Il vettore $\mathbf{p} = \mathbf{0}$ appartiene a $W$ e $\mathbf{b} - \mathbf{0} = \mathbf{b}$ appartiene a $W^{\perp}$.
:::

::: answer chk:gram-schmidt
1. $\mathbf{q}_1 = (\tfrac35, \tfrac45)$. Quindi $(1, 0) \cdot \mathbf{q}_1 = \tfrac35$ e $\mathbf{v}_2 = (1, 0) - \tfrac35\mathbf{q}_1 = (\tfrac{16}{25}, -\tfrac{12}{25})$, di lunghezza $\tfrac45$, quindi $\mathbf{q}_2 = (\tfrac45, -\tfrac35)$.
2. $\lVert 1 \rVert = 1$, quindi $q_1 = 1$. Quindi $\langle x, 1 \rangle = \tfrac12$ e $v_2 = x - \tfrac12$, con $\lVert v_2 \rVert^2 = \int_0^1 (x - \tfrac12)^2 \, dx = \tfrac{1}{12}$. Quindi $q_2 = 2\sqrt3\,(x - \tfrac12)$.
3. $Q = A$ e $R = I$. Questa è una scomposizione del tipo di quella del @thm:qr, e ce n'è solo una.
:::

::: answer chk:orthogonal-matrices
1. La prima riga deve essere un versore ortogonale a $(\tfrac35, \tfrac45)$, quindi $(a, b) = (\tfrac45, -\tfrac35)$ oppure $(-\tfrac45, \tfrac35)$. Allora le righe sono ortonormali, quindi $QQ^{\mathsf T} = I$, e $Q$ è ortogonale per la @prop:orthogonal-matrix.
2. Tutti e tre sono uguali a $\det Q$, che vale $1$ oppure $-1$: $\det Q^{\mathsf T} = \det Q$, $\det Q^{-1} = 1/\det Q = \det Q$ e $\det Q^3 = (\det Q)^3 = \det Q$.
3. $\lVert \mathbf{x} \rVert = \lVert Q\mathbf{x} \rVert = \sqrt{9 + 16 + 144} = 13$.
:::

::: answer chk:householder
1. Per la @prop:orth-householder-target, $\mathbf{v} = (0, 1) - (1, 0) = (-1, 1)$ e $H = I - \begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$. Lo specchio è la retta $y = x$.
2. Poiché $x_1 = -3 < 0$, si ha $\alpha = 5$ e $\mathbf{v} = (-3 - 5, 4) = (-8, 4)$. La riflessione manda $\mathbf{x}$ in $(5, 0)$.
3. La normale della seconda riflessione ha 0 in prima posizione. Quindi $H_2$ lascia invariata la prima riga e, su ogni colonna, cambia solo gli elementi $2, \dots, m$, per mezzo di un'applicazione lineare. Nella colonna 1 questi elementi sono 0 e un'applicazione lineare manda $\mathbf{0}$ in $\mathbf{0}$.
:::

## Esercizi

::: solution exr:orth-check-inner
1. Sì. È il prodotto pesato dell'@eq:orth-weighted con pesi 2 e 1.
2. No. Non è lineare: $\langle \mathbf{0}, \mathbf{0} \rangle = 1$, mentre la linearità dà $\langle 0\mathbf{x}, \mathbf{y} \rangle = 0$. Anche la positività non vale.
3. No. $\langle \mathbf{e}_1, \mathbf{e}_1 \rangle = 0$ e $\langle (1, -1), (1, -1) \rangle = -2$.
4. Sì. La simmetria e la linearità valgono perché ogni termine è il prodotto di un elemento di $\mathbf{x}$ e uno di $\mathbf{y}$, e i due termini centrali sono simmetrici. Quanto alla positività, $\langle \mathbf{x}, \mathbf{x} \rangle = x_1^2 + 2x_1x_2 + 2x_2^2 = (x_1 + x_2)^2 + x_2^2$, che è 0 solo quando $x_2 = 0$ e $x_1 + x_2 = 0$, cioè quando $\mathbf{x} = \mathbf{0}$.
:::

::: solution exr:orth-project-lines
1. $\mathbf{a} \cdot \mathbf{b} = 7$ e $\mathbf{a} \cdot \mathbf{a} = 25$, quindi $\mathbf{p} = \tfrac{7}{25}(3, 4) = (\tfrac{21}{25}, \tfrac{28}{25})$ e $\mathbf{e} = (\tfrac{4}{25}, -\tfrac{3}{25})$. Verifica: $\tfrac{12 - 12}{25} = 0$.
2. $\mathbf{a} \cdot \mathbf{b} = 3$ e $\mathbf{a} \cdot \mathbf{a} = 2$, quindi $\mathbf{p} = (\tfrac32, 0, \tfrac32)$ e $\mathbf{e} = (-\tfrac12, 2, \tfrac12)$. Verifica: $-\tfrac12 + \tfrac12 = 0$.
3. $\mathbf{a} \cdot \mathbf{b} = 1$ e $\mathbf{a} \cdot \mathbf{a} = 4$, quindi $\mathbf{p} = (\tfrac14, \tfrac14, \tfrac14, \tfrac14)$ e $\mathbf{e} = (\tfrac34, -\tfrac14, -\tfrac14, -\tfrac14)$. Verifica: $\tfrac34 - \tfrac34 = 0$.
:::

::: solution exr:orth-check-orthonormal
1. Ogni vettore ha quattro elementi $\pm\tfrac12$, quindi la sua lunghezza è $\sqrt{4/4} = 1$. Due vettori diversi concordano in segno esattamente in due posizioni e differiscono nelle altre due, quindi il loro prodotto scalare è $\tfrac14(1 + 1 - 1 - 1) = 0$. Quattro vettori ortonormali in $\mathbb{R}^4$ formano una base per il @thm:orthogonal-independent.
2. $\mathbf{v} \cdot \mathbf{q}_1 = \tfrac{10}{2} = 5$, $\mathbf{v} \cdot \mathbf{q}_2 = \tfrac{1 + 2 - 3 - 4}{2} = -2$, $\mathbf{v} \cdot \mathbf{q}_3 = \tfrac{1 - 2 + 3 - 4}{2} = -1$ e $\mathbf{v} \cdot \mathbf{q}_4 = \tfrac{1 - 2 - 3 + 4}{2} = 0$. Quindi $\mathbf{v} = 5\mathbf{q}_1 - 2\mathbf{q}_2 - \mathbf{q}_3$, e $25 + 4 + 1 + 0 = 30 = 1 + 4 + 9 + 16$.
:::

::: solution exr:orth-gs-hand
$r_{11} = \lVert \mathbf{a}_1 \rVert = 2$ e $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$. Quindi $r_{12} = \mathbf{a}_2 \cdot \mathbf{q}_1 = 5$ e $\mathbf{v}_2 = (1, 2, 3, 4) - \tfrac52(1, 1, 1, 1) = (-\tfrac32, -\tfrac12, \tfrac12, \tfrac32)$, con $r_{22} = \lVert \mathbf{v}_2 \rVert = \sqrt{5}$. Quindi $\mathbf{q}_2 = (-3, -1, 1, 3)/(2\sqrt5)$ e
$$ \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \\ 1 & 4 \end{bmatrix} = \begin{bmatrix} 1/2 & -3/(2\sqrt5) \\ 1/2 & -1/(2\sqrt5) \\ 1/2 & 1/(2\sqrt5) \\ 1/2 & 3/(2\sqrt5) \end{bmatrix} \begin{bmatrix} 2 & 5 \\ 0 & \sqrt5 \end{bmatrix} . $$
:::

::: solution exr:orth-angle-functions
1. $\lVert x \rVert^2 = \tfrac13$, $\lVert x^2 \rVert^2 = \tfrac15$ e $\langle x, x^2 \rangle = \int_0^1 x^3 \, dx = \tfrac14$. Quindi $\lVert x \rVert = 1/\sqrt3$, $\lVert x^2 \rVert = 1/\sqrt5$ e $\cos\theta = \tfrac14\sqrt{15} \approx 0.968$, quindi $\theta \approx 14.5^\circ$. Le due funzioni puntano quasi nella stessa direzione.
2. $\langle x^2 - cx, x \rangle = \tfrac14 - \tfrac{c}{3} = 0$ dà $c = \tfrac34$.
:::

::: solution exr:orth-complement-compute
1. Le soluzioni di $x + 2y + 3z = 0$, con base $(-2, 1, 0)$, $(-3, 0, 1)$.
2. Le soluzioni di $x_1 + x_3 = 0$ e $x_2 + x_4 = 0$, con base $(-1, 0, 1, 0)$, $(0, -1, 0, 1)$.
3. Il piano è $\{(1, 1, 1)\}^{\perp}$, la sua retta è $L$ per $(1, 1, 1)$ e $W = L^{\perp}$. Per il @thm:complement, $W^{\perp} = (L^{\perp})^{\perp} = L$, con base $(1, 1, 1)$.
:::

::: solution exr:orth-projection-matrix
1. Con $A$ la matrice a colonne $(1, 0, 1)$ e $(1, 1, 0)$, $A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ e $(A^{\mathsf T}A)^{-1} = \tfrac13\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$. Quindi
$$ P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T} = \frac13\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & -1 \\ 1 & -1 & 2 \end{bmatrix} . $$
È simmetrica e un prodotto diretto dà $P^2 = \tfrac19\begin{bmatrix} 6 & 3 & 3 \\ 3 & 6 & -3 \\ 3 & -3 & 6 \end{bmatrix} = P$.
2. $\mathbf{n} = (1, -1, -1)$ è ortogonale a entrambe le colonne. Quindi $I - P = \tfrac13\begin{bmatrix} 1 & -1 & -1 \\ -1 & 1 & 1 \\ -1 & 1 & 1 \end{bmatrix} = \mathbf{n}\mathbf{n}^{\mathsf T}/3$.
3. $P\mathbf{b}$ appartiene a $C(P)$. Per ogni vettore $P\mathbf{y}$ di $C(P)$, $(\mathbf{b} - P\mathbf{b}) \cdot P\mathbf{y} = (P^{\mathsf T}(\mathbf{b} - P\mathbf{b})) \cdot \mathbf{y} = (P\mathbf{b} - P^2\mathbf{b}) \cdot \mathbf{y} = 0$ per l'@eq:transpose-dot. Quindi $P\mathbf{b}$ è la proiezione ortogonale di $\mathbf{b}$ su $C(P)$.
:::

::: solution exr:orth-qr-small
$\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$ con $r_{11} = 2$, $r_{12} = (3 + 1 + 1 + 3)/2 = 4$, $\mathbf{v}_2 = (3, 1, 1, 3) - 2(1, 1, 1, 1) = (1, -1, -1, 1)$, $r_{22} = 2$ e $\mathbf{q}_2 = \tfrac12(1, -1, -1, 1)$. Quindi
$$ Q = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \\ 1 & -1 \\ 1 & 1 \end{bmatrix}, \qquad R = \begin{bmatrix} 2 & 4 \\ 0 & 2 \end{bmatrix} . $$
Quindi $Q^{\mathsf T}\mathbf{b} = (5, 0)$ e $R\hat{\mathbf{x}} = (5, 0)$ dà $\hat x_2 = 0$ e $\hat x_1 = \tfrac52$. La proiezione è $A\hat{\mathbf{x}} = (\tfrac52, \tfrac52, \tfrac52, \tfrac52)$ e l'errore $(-\tfrac32, -\tfrac12, \tfrac12, \tfrac32)$ è ortogonale a entrambe le colonne.
:::

::: solution exr:orth-four-subspaces
L'operazione per righe $R_2 \to R_2 - 2R_1$ dà le righe $(1, 2, 0)$ e $(0, 0, 1)$, quindi $\operatorname{rank} A = 2$. Lo spazio delle righe ha base $(1, 2, 0)$, $(0, 0, 1)$ e lo spazio nullo ha base $(-2, 1, 0)$; entrambe le righe sono ortogonali a $(-2, 1, 0)$ e $2 + 1 = 3$. Lo spazio delle colonne è tutto $\mathbb{R}^2$, con base $(1, 2)$, $(0, 1)$, e lo spazio nullo sinistro è $\{\mathbf{0}\}$, con base vuota; $2 + 0 = 2$. Per la scomposizione, $\mathbf{x}_n$ è la proiezione di $\mathbf{x}$ sullo spazio nullo, $\tfrac{-2 + 1}{5}(-2, 1, 0) = (\tfrac25, -\tfrac15, 0)$, e $\mathbf{x}_r = \mathbf{x} - \mathbf{x}_n = (\tfrac35, \tfrac65, 1) = \tfrac35(1, 2, 0) + (0, 0, 1)$. Quindi $A\mathbf{x} = (3, 7)$ e $A\mathbf{x}_r = (\tfrac35 + \tfrac{12}{5}, \tfrac65 + \tfrac{24}{5} + 1) = (3, 7)$.
:::

::: solution exr:orth-parallelogram
1. Per la @prop:orth-pythagoras, $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$ e, con $-\mathbf{v}$ al posto di $\mathbf{v}$, $\lVert \mathbf{u} - \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 - 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$. Sommiamo. In un parallelogramma di lati $\mathbf{u}$ e $\mathbf{v}$, la somma dei quadrati delle due diagonali è la somma dei quadrati dei quattro lati.
2. Per $\mathbf{u} = (1, 0)$ e $\mathbf{v} = (0, 1)$, $\lVert \mathbf{u} + \mathbf{v} \rVert_{\max} = \lVert \mathbf{u} - \mathbf{v} \rVert_{\max} = 1$, quindi il membro di sinistra della legge è 2, mentre quello destro è $2 + 2 = 4$. Poiché la legge vale per ogni prodotto interno, nessun prodotto interno dà queste lunghezze.
:::

::: solution exr:orth-reflector-three
1. $\lVert \mathbf{x} \rVert = 3$ e $x_1 > 0$, quindi $\alpha = -3$ e $\mathbf{v} = (1 + 3, 2, 2) = (4, 2, 2)$, con $\mathbf{v}^{\mathsf T}\mathbf{v} = 24$. quindi
$$ H = I - \frac{1}{12}\begin{bmatrix} 16 & 8 & 8 \\ 8 & 4 & 4 \\ 8 & 4 & 4 \end{bmatrix} = \frac13\begin{bmatrix} -1 & -2 & -2 \\ -2 & 2 & -1 \\ -2 & -1 & 2 \end{bmatrix} . $$
2. $H\mathbf{x} = \tfrac13(-1 - 4 - 4, -2 + 4 - 2, -2 - 2 + 4) = (-3, 0, 0)$. $H$ è simmetrica per la sua forma. Le colonne di $H$ hanno lunghezza $\sqrt{1 + 4 + 4}/3 = 1$ e i loro prodotti scalari sono $(2 - 4 + 2)/9 = 0$, $(2 + 2 - 4)/9 = 0$ e $(4 - 2 - 2)/9 = 0$, quindi $H^{\mathsf T}H = H^2 = I$.
3. $H(0, 3, 0) = (-2, 2, -1)$, la seconda colonna di $H$ per 3, e la sua lunghezza è $\sqrt{4 + 4 + 1} = 3$.
:::

::: solution exr:orth-nearest-line
Le equazioni normali sono $\langle 1, 1 \rangle a + \langle x, 1 \rangle b = \langle x^2, 1 \rangle$ e $\langle 1, x \rangle a + \langle x, x \rangle b = \langle x^2, x \rangle$, cioè $a + \tfrac12 b = \tfrac13$ e $\tfrac12 a + \tfrac13 b = \tfrac14$. Danno $b = 1$ e $a = -\tfrac16$, quindi il polinomio più vicino è $x - \tfrac16$. L'errore $e = x^2 - x + \tfrac16$ soddisfa $\langle e, 1 \rangle = \tfrac13 - \tfrac12 + \tfrac16 = 0$ e $\langle e, x \rangle = \tfrac14 - \tfrac13 + \tfrac{1}{12} = 0$. Poiché $e$ è ortogonale a $x - \tfrac16$, $\lVert e \rVert^2 = \langle e, x^2 \rangle = \tfrac15 - \tfrac14 + \tfrac{1}{18} = \tfrac{1}{180}$ e la distanza è $1/\sqrt{180} = 1/(6\sqrt5) \approx 0.075$.
:::

::: hint exr:orth-complement-proof
1. Scrivi $\mathbf{v} = \sum_i \langle \mathbf{v}, \mathbf{q}_i \rangle \mathbf{q}_i$ per l'@eq:orth-coordinates. Il vettore $\mathbf{v}$ appartiene a $W^{\perp}$ esattamente quando $\langle \mathbf{v}, \mathbf{q}_i \rangle = 0$ per $i \le k$. Allora $\dim W^{\perp} = n - k$ e lo stesso ragionamento con i ruoli delle due parti della base scambiati dà $(W^{\perp})^{\perp} = W$.
2. Per il primo, un vettore è ortogonale a ogni $\mathbf{u} + \mathbf{w}$ esattamente quando è ortogonale a ogni $\mathbf{u}$ e a ogni $\mathbf{w}$. Per il secondo, applica il primo a $U^{\perp}$ e $W^{\perp}$ e prendi i complementi, con $(X^{\perp})^{\perp} = X$.
:::

::: hint exr:orth-group
1. Segui la @prop:orth-matrix-group.
2. Se $Q$ è triangolare superiore, lo è anche $Q^{-1}$: la sostituzione inversa risolve $Q\mathbf{x} = \mathbf{e}_j$ con $x_i = 0$ per $i > j$, e questo $\mathbf{x}$ è la colonna $j$ di $Q^{-1}$. Ma $Q^{-1} = Q^{\mathsf T}$ è triangolare inferiore. Una matrice che è entrambe le cose è diagonale, e i suoi elementi diagonali $d$ soddisfano $d^2 = 1$.
3. $Q_2^{\mathsf T}Q_1$ è ortogonale e $R_2R_1^{-1}$ è triangolare superiore con diagonale positiva, quindi entrambi valgono $I$.
:::

::: hint exr:orth-legendre
1. $\langle x^k, x^l \rangle = \int_{-1}^1 x^{k+l} \, dx$ vale $2/(k + l + 1)$ quando $k + l$ è pari e 0 quando è dispari. Per $x^3$ ti serve solo la sua proiezione su $x$, e $\langle x^3, x \rangle / \langle x, x \rangle = \tfrac{2/5}{2/3} = \tfrac35$.
2. $P_0 = 1$, $P_1 = x$, $P_2 = \tfrac12(3x^2 - 1)$, $P_3 = \tfrac12(5x^3 - 3x)$.
3. Il prodotto di una potenza dispari e una potenza pari è una funzione dispari.
:::

::: hint exr:orth-reorthogonalize
Il secondo passo elimina la componente lungo $\mathbf{q}_1, \dots, \mathbf{q}_{j-1}$ che gli arrotondamenti reintroducono al primo passo. In doppia precisione la perdita con due passi resta vicino a $10^{-15}$ per tutti e quattro gli ordini, mentre il processo classico con un solo passo raggiunge circa 1 dall'ordine 8 in poi. Il secondo passo costa il doppio delle operazioni.
:::

::: hint exr:orth-householder-count
1. Al passo $k$ il blocco ha $m - k + 1$ righe e $n - k + 1$ colonne. Ogni colonna richiede un prodotto scalare con $\mathbf{v}$ e un aggiornamento, circa $4(m - k + 1)$ operazioni. Somma $4(m - k + 1)(n - k + 1)$ per $k = 1, \dots, n$ con $\sum j \approx n^2/2$ e $\sum j^2 \approx n^3/3$.
2. Il passo $j$ dell'@alg:gram-schmidt calcola $j - 1$ prodotti scalari e $j - 1$ aggiornamenti di lunghezza $m$, circa $4m(j - 1)$ operazioni, quindi in tutto circa $2mn^2$.
3. Conta ogni moltiplicazione e ogni addizione come una unità, all'interno dei cicli più interni.
:::

::: hint exr:orth-cartan-dieudonne
Usa l'induzione su $n$. Per $n = 1$, $Q = \pm 1$ e $-1$ è una riflessione. Per $n > 1$, se $Q\mathbf{e}_1 \neq \mathbf{e}_1$, sia $H$ la riflessione della @prop:orth-householder-target che manda $Q\mathbf{e}_1$ in $\mathbf{e}_1$; altrimenti sia $H = I$. Allora $HQ$ è ortogonale e lascia fermo $\mathbf{e}_1$, quindi manda $\mathbf{e}_1^{\perp}$ in sé stesso, e $HQ = \begin{bmatrix} 1 & 0 \\ 0 & Q' \end{bmatrix}$ con $Q'$ ortogonale di ordine $n - 1$. Una riflessione di $\mathbb{R}^{n-1}$ con normale $\mathbf{v}'$ è il blocco della riflessione di $\mathbb{R}^n$ con normale $(0, \mathbf{v}')$. Per il determinante, ogni riflessione ha $\det H = -1$, per la @prop:orth-householder e una base formata da $\mathbf{v}$ e $\mathbf{v}^{\perp}$.
:::
