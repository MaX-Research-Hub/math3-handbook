---
title: L'algebra di Lie
source: content/G4-manifolds/12-lie-groups/03-lgp-lie-algebra.md
source_hash: "1ca81017"
translator: agent
reviewed_by: ""
---

Nel gruppo affine dell'@eq:lgp-affine, nella @sec:lgp-lie-groups abbiamo trovato i campi $E_1 = a \, \partial/\partial a$ e $E_2 = a \, \partial/\partial b$ traslando una base in $(1, 0)$. La loro parentesi, per l'@eq:vff-bracket-coordinates con $E_1 = (a, 0)$ e $E_2 = (0, a)$, è
$$ [E_1, E_2] = DE_2 \cdot E_1 - DE_1 \cdot E_2 = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} a \\ 0 \end{pmatrix} - \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 0 \\ a \end{pmatrix} = \begin{pmatrix} 0 \\ a \end{pmatrix} = E_2 . $$
La parentesi dei due campi traslati è di nuovo un campo traslato. Questa sezione mostra che succede sempre e trasforma lo spazio tangente in $e$ in un'algebra.

## Campi invarianti a sinistra

::: definition def:lgp-left-invariant (Campo vettoriale invariante a sinistra)
Un campo vettoriale $X$ su un gruppo di Lie $G$ è un **campo vettoriale invariante a sinistra** se $d(L_g)_h X(h) = X(gh)$ per ogni $g, h \in G$. In parole, $X$ è $L_g$-correlato a se stesso per ogni $g$.
:::

::: lean def:lgp-left-invariant
:::

Su $S^1$ i campi invarianti a sinistra sono i multipli costanti di $\partial_\theta$, poiché una rotazione porta $\partial_\theta$ in un punto in $\partial_\theta$ in un altro. Nel gruppo affine la matrice jacobiana di $L_{(c, d)}$ è $cI$, quindi un campo invariante a sinistra soddisfa $X(ca, cb + d) = c X(a, b)$. Con $(a, b) = (1, 0)$ questo dice che $X(c, d) = c X(1, 0)$, quindi i campi invarianti a sinistra sono le combinazioni $u E_1 + v E_2$ con $u$ e $v$ costanti. La @fig:lgp-left-invariant disegna un campo su ognuno dei due gruppi.

::: figure fig:lgp-left-invariant {fig=g4-lgp-left-invariant width=1.0}
Campi invarianti a sinistra. (a) Il campo $\partial_\theta$ su $S^1$, della stessa lunghezza in ogni punto. (b) Il campo $E_1 + E_2 = a(\partial/\partial a + \partial/\partial b)$ nel gruppo affine, nel semipiano $a > 0$. Le frecce crescono con $a$, poiché le traslazioni le stirano. La curva per $(1, 0)$ è la curva integrale $t \mapsto (e^t, e^t - 1)$.
:::

Per $v \in T_eG$ scriviamo $v^L$ per il campo $v^L(g) = d(L_g)_e v$. Questi sono i campi $E_k$ della @prop:lgp-orientable, e il teorema seguente mostra che sono tutti i campi invarianti a sinistra.

::: definition def:lgp-lie-algebra (Algebra di Lie)
Un'**algebra di Lie** è uno spazio vettoriale reale $\mathfrak{g}$ con un'applicazione bilineare $[\cdot, \cdot] \colon \mathfrak{g} \times \mathfrak{g} \to \mathfrak{g}$, la parentesi, che è antisimmetrica, $[y, x] = -[x, y]$, e soddisfa l'identità di Jacobi
$$ [x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0 . $$
:::

::: lean def:lgp-lie-algebra
:::

I campi vettoriali lisci $\mathfrak{X}(M)$ su una varietà formano un'algebra di Lie di dimensione infinita per il @thm:vff-bracket-jacobi. Lo spazio $\mathbb{R}^3$ con il prodotto vettoriale è un'algebra di Lie, per l'identità di Jacobi del prodotto vettoriale nella dimostrazione della @prop:vff-rotation-brackets. Ogni spazio vettoriale con la parentesi $0$ è un'algebra di Lie abeliana. Lo spazio $M(n, \mathbb{R})$ con il commutatore $[A, B] = AB - BA$ è un'algebra di Lie: sviluppando l'identità di Jacobi, i dodici prodotti si cancellano a coppie.

::: theorem thm:lgp-lie-algebra (L'algebra di Lie di un gruppo di Lie)
Sia $G$ un gruppo di Lie.

1. Per ogni $v \in T_eG$ il campo $v^L$ è liscio e invariante a sinistra. Ogni campo invariante a sinistra $X$ è uguale a $X(e)^L$, quindi $v \mapsto v^L$ è un isomorfismo lineare da $T_eG$ allo spazio dei campi invarianti a sinistra.
2. La parentesi di due campi invarianti a sinistra è invariante a sinistra.
3. Quindi $[v, w] = [v^L, w^L](e)$ definisce una struttura di algebra di Lie su $T_eG$, con $[v, w]^L = [v^L, w^L]$.
:::

::: proof
1. Il campo $v^L$ è il campo $E_k$ della @prop:lgp-orientable per $v_k = v$, quindi è liscio. Per $g, h \in G$ la regola della catena e $L_g \circ L_h = L_{gh}$ danno
$$ d(L_g)_h \, v^L(h) = d(L_g)_h \, d(L_h)_e \, v = d(L_{gh})_e \, v = v^L(gh) , $$
quindi $v^L$ è invariante a sinistra. Se $X$ è invariante a sinistra, allora $X(g) = X(g e) = d(L_g)_e X(e) = X(e)^L(g)$. L'applicazione $v \mapsto v^L$ è lineare, è iniettiva poiché $v^L(e) = v$, ed è suriettiva sui campi invarianti a sinistra per quanto abbiamo dimostrato.
2. Siano $X$ e $Y$ invarianti a sinistra. Per ogni $g$, i due campi sono $L_g$-correlati a se stessi. Per la parte 4 del @thm:vff-bracket-jacobi, $[X, Y]$ è $L_g$-correlato a se stesso, quindi è invariante a sinistra.
3. Per 1 e 2, $[v^L, w^L] = u^L$ con $u = [v^L, w^L](e) = [v, w]$. Quindi l'isomorfismo della parte 1 trasporta la parentesi di $T_eG$ in quella dei campi. La parentesi dei campi è bilineare, antisimmetrica e soddisfa l'identità di Jacobi (@thm:vff-bracket-jacobi), quindi la parentesi di $T_eG$ ha le stesse proprietà.
:::

::: lean thm:lgp-lie-algebra
:::

Lo spazio $T_eG$ con questa parentesi è l'**algebra di Lie di un gruppo di Lie** $G$, scritta $\mathfrak{g}$ oppure $\operatorname{Lie}(G)$. La sua dimensione è la dimensione di $G$. Per il gruppo affine, il calcolo all'inizio della sezione dà $[v_1, v_2] = v_2$ per $v_1 = \partial/\partial a$ e $v_2 = \partial/\partial b$ in $(1, 0)$. Per un gruppo abeliano come $T^n$ i campi invarianti a sinistra sono le combinazioni costanti dei campi angolari, le cui parentesi sono nulle, quindi la parentesi di $\mathfrak{t}^n = \mathbb{R}^n$ è $0$.

## Gruppi di matrici e commutatore

Per i gruppi di matrici la parentesi ha una formula.

::: proposition prop:lgp-commutator (La parentesi di un gruppo di matrici è il commutatore) {lean="none: this library has not stated it yet"}
L'algebra di Lie di $\mathrm{GL}_n(\mathbb{R})$ è $\mathfrak{gl}(n, \mathbb{R}) = M(n, \mathbb{R})$ con la parentesi $[A, B] = AB - BA$. Sia $H$ un gruppo di Lie di matrici. Allora $\mathfrak{h} = T_I H$ è chiuso rispetto al commutatore, e la parentesi di $\mathfrak{h}$ è il commutatore.
:::

::: proof
Il gruppo $\mathrm{GL}_n(\mathbb{R})$ è aperto in $M(n, \mathbb{R})$, quindi il suo spazio tangente in ogni punto è $M(n, \mathbb{R})$. Per la @sec:lgp-lie-groups, $d(L_g)(A) = gA$, quindi $A^L(g) = gA$. Questa è la restrizione di un'applicazione lineare di $M(n, \mathbb{R})$, la cui derivata in $g$ manda $K$ in $KA$. Per l'@eq:vff-bracket-coordinates,
$$ [A^L, B^L](g) = DB^L(g) \, A^L(g) - DA^L(g) \, B^L(g) = (gA)B - (gB)A = g(AB - BA) . $$
In $g = I$ questo dà $AB - BA$.

Sia $\iota \colon H \to \mathrm{GL}_n(\mathbb{R})$ l'inclusione e sia $A \in T_I H$. Per $h \in H$ la traslazione a sinistra di $H$ è la restrizione della traslazione a sinistra di $\mathrm{GL}_n(\mathbb{R})$. Quindi il campo invariante a sinistra di $A$ su $H$ è $h \mapsto hA$, ed è $\iota$-correlato ad $A^L$ su $\mathrm{GL}_n(\mathbb{R})$. Per la parte 4 del @thm:vff-bracket-jacobi, la parentesi di due di questi campi su $H$ è $\iota$-correlata ad $[A^L, B^L]$. In $I$ questo dice che la parentesi di $A$ e $B$ in $\mathfrak{h}$ è $AB - BA$, che quindi appartiene a $T_I H$.
:::

La tabella della @prop:lgp-dimensions dà ora le algebre di Lie $\mathfrak{so}(n)$ delle matrici antisimmetriche, $\mathfrak{sl}(n, \mathbb{R})$ delle matrici di traccia $0$, $\mathfrak{u}(n)$ e $\mathfrak{su}(n)$, ognuna con il commutatore. Un calcolo diretto lo conferma: se $A^{\mathsf{T}} = -A$ e $B^{\mathsf{T}} = -B$, allora $(AB - BA)^{\mathsf{T}} = BA - AB$, e $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ dà $\operatorname{tr}[A, B] = 0$ per ogni $A$ e $B$. Nella forma a matrici del gruppo affine, $v_1 = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ e $v_2 = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ soddisfano $v_1 v_2 - v_2 v_1 = v_2$, come nel primo calcolo della sezione.

## Tre algebre di Lie di dimensione tre

Per $\mathbf{w} \in \mathbb{R}^3$ sia $\hat{\mathbf{w}}$ la matrice antisimmetrica tale che $\hat{\mathbf{w}} \mathbf{x} = \mathbf{w} \times \mathbf{x}$ (@sec:smf-rotations).

::: proposition prop:lgp-so3-cross (L'algebra delle rotazioni è il prodotto vettoriale)
L'applicazione $\mathbf{w} \mapsto \hat{\mathbf{w}}$ è un isomorfismo lineare da $\mathbb{R}^3$ su $\mathfrak{so}(3)$, e $[\hat{\mathbf{a}}, \hat{\mathbf{b}}] = (\mathbf{a} \times \mathbf{b})^\wedge$. Quindi $\mathfrak{so}(3)$ è $\mathbb{R}^3$ con il prodotto vettoriale.
:::

::: proof
Una matrice antisimmetrica $3 \times 3$ ha tre elementi liberi sopra la diagonale, che sono gli elementi di $\mathbf{w}$ a meno di segno, quindi l'applicazione è un isomorfismo. Per $\mathbf{x} \in \mathbb{R}^3$, l'identità di Jacobi del prodotto vettoriale dà
$$ [\hat{\mathbf{a}}, \hat{\mathbf{b}}] \mathbf{x} = \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) - \mathbf{b} \times (\mathbf{a} \times \mathbf{x}) = (\mathbf{a} \times \mathbf{b}) \times \mathbf{x} . $$
:::

::: lean prop:lgp-so3-cross
:::

Con $A_1 = \hat{\mathbf{e}}_1$, $A_2 = \hat{\mathbf{e}}_2$, $A_3 = \hat{\mathbf{e}}_3$ questo si scrive
$$ [A_1, A_2] = A_3 , \qquad [A_2, A_3] = A_1 , \qquad [A_3, A_1] = A_2 . $$ {#eq:lgp-so3-brackets}
I campi delle rotazioni $V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$ del Capitolo 5 sono i campi lineari $\mathbf{x} \mapsto \hat{\mathbf{a}} \mathbf{x}$, ma la @prop:vff-rotation-brackets ha dato loro la parentesi $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$, con un segno meno. I campi $V_{\mathbf{a}}$ vivono su $\mathbb{R}^3$, non sul gruppo, e la @sec:lgp-actions spiega il segno.

Il gruppo $SU(2)$ ha algebra di Lie $\mathfrak{su}(2)$ delle matrici antihermitiane di traccia $0$, che l'@eq:lgp-quaternion-matrix identifica con i quaternioni $bi + cj + dk$ con parte reale $0$. Su questi, $ij - ji = 2k$, e così via in modo ciclico. Quindi $X_1 = \frac{1}{2}\varphi(i)$, $X_2 = \frac{1}{2}\varphi(j)$, $X_3 = \frac{1}{2}\varphi(k)$ soddisfano $[X_1, X_2] = X_3$, $[X_2, X_3] = X_1$, $[X_3, X_1] = X_2$, le parentesi dell'@eq:lgp-so3-brackets. L'applicazione $X_k \mapsto A_k$ è un isomorfismo di algebre di Lie $\mathfrak{su}(2) \cong \mathfrak{so}(3)$, sebbene $SU(2) = S^3$ e $SO(3)$ siano varietà diverse. La @sec:lgp-su2-so3 trova l'applicazione tra i gruppi che spiega questo isomorfismo.

L'algebra $\mathfrak{sl}(2, \mathbb{R})$ ha la base
$$ H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} , \quad E = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} , \quad F = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} , \qquad [H, E] = 2E , \quad [H, F] = -2F , \quad [E, F] = H . $$ {#eq:lgp-sl2-brackets}
Non è isomorfa a $\mathfrak{so}(3)$. In $\mathfrak{sl}(2, \mathbb{R})$ l'applicazione $Y \mapsto [H, Y]$ ha l'autovettore $E$ con autovalore $2$. In $\mathfrak{so}(3)$ l'applicazione $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$ non ha autovalori reali diversi da $0$, poiché $\mathbf{a} \times \mathbf{y}$ è ortogonale a $\mathbf{y}$. Un isomorfismo trasporterebbe un'applicazione nell'altra con gli stessi autovalori.

## Forme invarianti

Una $k$-forma $\omega$ su $G$ è invariante a sinistra se $L_g^* \omega = \omega$ per ogni $g$. Una forma di questo tipo è determinata dal suo valore in $e$, una $k$-forma alternata su $\mathfrak{g}$, come per i campi. Poiché $d$ commuta con i pullback, anche $d\omega$ è invariante a sinistra. Quindi le forme invarianti a sinistra formano un complesso di dimensione finita dentro il complesso di de Rham. Prendi una base $v_1, \dots, v_n$ di $\mathfrak{g}$ con $[v_i, v_j] = \sum_k c^k_{ij} v_k$, e le $1$-forme invarianti a sinistra duali $\theta^1, \dots, \theta^n$. Le funzioni $\theta^k(v_j^L)$ sono costanti, quindi l'@eq:dfm-invariant-formula dà $d\theta^k(v_i^L, v_j^L) = -c^k_{ij}$, cioè
$$ d\theta^k = -\sum_{i < j} c^k_{ij} \, \theta^i \wedge \theta^j . $$ {#eq:lgp-maurer-cartan}
Per un gruppo di Lie compatto e connesso questo piccolo complesso calcola i gruppi di de Rham del Capitolo 10: $H^k(G)$ è la coomologia delle forme invarianti a sinistra. L'idea risale a Cartan [@cartan1929], e la enunciamo senza dimostrazione. Riduce una questione di topologia all'algebra lineare su $\mathfrak{g}$, come mostrano due esempi.

Per il toro $T^n$ tutti i $c^k_{ij}$ si annullano, quindi $d = 0$ sulle forme invarianti, e $H^k(T^n)$ ha dimensione $\binom{n}{k}$, quella delle $k$-forme alternate su $\mathbb{R}^n$. Per $n = 2$ questo dà la @prop:drc-torus. Per $S^3 = SU(2)$ con la base $X_1, X_2, X_3$ vista sopra, l'@eq:lgp-maurer-cartan dà $d\theta^1 = -\theta^2 \wedge \theta^3$, $d\theta^2 = -\theta^3 \wedge \theta^1$ e $d\theta^3 = -\theta^1 \wedge \theta^2$. Quindi $d$ è iniettiva sulle $1$-forme invarianti e suriettiva sulle $2$-forme invarianti. Allora $H^1 = H^2 = 0$ e $H^3 \cong \mathbb{R}$, generato dalla classe di $\theta^1 \wedge \theta^2 \wedge \theta^3$, come il @thm:drc-spheres aveva trovato con Mayer-Vietoris.

::: check chk:lgp-lie-algebra
1. Trova i campi invarianti a sinistra sul gruppo $\mathbb{R}_{>0}$ con la moltiplicazione, e la curva integrale per $1$ del campo con valore $1$ in $1$.
2. Calcola $[\hat{\mathbf{a}}, \hat{\mathbf{b}}]$ per $\mathbf{a} = (1, 0, 0)$ e $\mathbf{b} = (0, 1, 1)$, sia come commutatore di matrici sia con il prodotto vettoriale.
3. Verifica $[E, F] = H$ nell'@eq:lgp-sl2-brackets.
:::
