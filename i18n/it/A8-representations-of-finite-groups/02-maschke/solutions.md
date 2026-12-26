---
title: Soluzioni
source: content/A8-representations-of-finite-groups/02-maschke/solutions.md
source_hash: "ec7ab8b0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:msk-opening
1. Sì. Infatti $s\pi s^{-1}(x, y) = s\pi(y, x) = (x, x)$, quindi $\bar{\pi}(x, y) = \left(\tfrac{x + y}{2}, \tfrac{x + y}{2}\right)$, la stessa applicazione di prima.
2. È $0$ su $W$. Ogni coniugato $A^j\pi A^{-j}$ è l'identità sulla retta invariante $W$, quindi la somma è $3 \cdot \mathrm{id} = 0$ su $W$ in $\mathbb{F}_3$.
3. Sì. Ha grado $1$, quindi è irriducibile, ed è una somma diretta con un unico addendo.
:::

::: answer chk:msk-maschke
1. Due volte: $\rho(g)$ manda $W$ in $W$, quindi l'immagine di $\bar{\pi}$ sta in $W$; inoltre $\rho(g)^{-1}w \in W$, quindi $\pi$ lo fissa e $\bar{\pi}w = w$.
2. Sì, poiché $2 \nmid 3$. Il complemento è il piano $x_1 + x_2 + x_3 = 0$. È invariante rispetto alla traslazione e non contiene $(1, 1, 1)$, poiché $1 + 1 + 1 = 1$ in $\mathbb{F}_2$.
3. $N^2 = 6N = 0$, poiché $6 = 0$ in $\mathbb{F}_3$. Essendo $hN = N$ per ogni $h$, la retta $kN$ è la rappresentazione banale.
:::

::: answer chk:msk-averaging
1. $\rho(e) = \frac{1}{6}\sum_g \operatorname{sgn}(g) = \frac{3 - 3}{6} = 0$, quindi $V^G = 0$.
2. Ci sono $6$ trasposizioni, $3$ doppie trasposizioni, $8$ $3$-cicli e $6$ $4$-cicli, quindi il conteggio è $(12 + 6 \cdot 2)/24 = 1$. L'azione è transitiva.
3. $\rho(e)$ proietta su $V^G$, una sottorappresentazione. Se $V^G = V$, allora ogni $g \in G$ agisce come identità e $V$ è la rappresentazione banale. Quindi $V^G = 0$ e $\rho(e) = 0$.
:::

::: answer chk:msk-unitary
1. $\rho(g)^*\rho(g) = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}$, quindi $H = \begin{pmatrix} 1 & 1/2 \\ 1/2 & 3/2 \end{pmatrix}$.
2. Le radici seste dell'unità $e^{2\pi ij/6}$, $j = 0, \dots, 5$, poiché $\rho(g)^6 = I$.
3. Una matrice ortogonale è normale, quindi è diagonalizzabile su $\mathbb{C}$. Lo scorrimento ha $1$ come unico autovalore e non è $I$, quindi non è diagonalizzabile. Inoltre cambia le lunghezze: $Ae_2 = (1, 1)$.
:::

::: answer chk:msk-isotypic
1. $V \oplus V$ ha una sola componente isotipica con molteplicità $2$, quindi $\operatorname{End}_G(V \oplus V) \cong M_2(\mathbb{C})$ ha dimensione $4$.
2. $\dim\operatorname{End}_G(\mathbb{C}^3) = 2 = 1 + 1$, quindi $\mathbb{C}^3$ è una somma di due rappresentazioni irriducibili non equivalenti: la retta banale e $V_0$.
3. $2 = 1^2 + 1^2$ è l'unico modo di scrivere $2$ come somma di quadrati. Quindi $V$ è una somma di due rappresentazioni irriducibili non equivalenti.
:::

::: answer chk:msk-group-algebra
1. Un grado $3$ aggiungerebbe $9 > 6$ alla somma dei quadrati.
2. Il resto della somma è $8 - 4 = 4$, e ogni ulteriore grado è almeno $2$. Quindi ce n'è ancora una, di grado $2$.
3. $\hat{f}(\rho) = \rho(1) = I$.
:::

::: answer chk:msk-fields
1. Il suo polinomio caratteristico $x^2 + 1$ non ha radici reali, quindi è irriducibile su $\mathbb{R}$. Su $\mathbb{C}$ ha gli autovalori $i$ e $-i$, e si spezza in due rette.
2. $s_3$ scambia $v_1$ e $v_2$, quindi $av_1 + bv_2$ è fissato quando $a = b$: i multipli di $v_1 + v_2$.
3. Sì, poiché $-1 = 2 \neq 1$ in $\mathbb{F}_3$.
:::

## Esercizi

::: solution exr:msk-swap-average
1. Scriviamo $(x, y) = a(1, 1) + b(1, 2)$. Allora $b = y - x$ e $a = 2x - y$, quindi $\pi(x, y) = (2x - y)(1, 1)$.
2. Poiché $s$ fissa $(1, 1)$, $s\pi s(x, y) = (2y - x)(1, 1)$. Quindi $\bar{\pi}(x, y) = \tfrac{1}{2}(x + y)(1, 1)$, la stessa applicazione della @sec:msk-opening. Il suo nucleo è $x + y = 0$, la retta di $(1, -1)$.
:::

::: solution exr:msk-nilpotent-f3
$gN = g + g^2 + g^3 = N$, e $N^2 = (1 + g + g^2)N = 3N = 0$. Quindi $kN$ è una sottorappresentazione con azione banale. Se $k[C_3] = kN \oplus L$ con $L$ invariante, allora $L$ è un ideale sinistro. Scriviamo $1 = cN + l$ e moltiplichiamo per $N$: $N = cN^2 + Nl = Nl \in L$. Questo contraddice $kN \cap L = 0$, come nella @prop:msk-converse.
:::

::: solution exr:msk-regular-invariants
Sia $v = \sum_x a_x x$ con $hv = v$ per ogni $h$. Il coefficiente di $hx$ in $hv$ è $a_x$, quindi $a_{hx} = a_x$ per ogni $h$ e $x$. Poiché $G$ agisce transitivamente su sé stesso, tutti gli $a_x$ sono uguali, e $v = aN$. Viceversa $hN = N$. Questo non richiede divisioni, quindi vale in ogni caratteristica. Quando $\operatorname{char} k \nmid |G|$, $\rho(e)1 = e = N/|G|$.
:::

::: solution exr:msk-square-vertices
Numera i vertici $1, 2, 3, 4$ attorno al quadrato. L'identità fissa $4$ vertici. Le rotazioni di $90^\circ$, $180^\circ$ e $270^\circ$ non ne fissano nessuno. Le due riflessioni nelle diagonali ne fissano $2$ ciascuna, e le due riflessioni nelle rette per i punti medi di lati opposti non ne fissano nessuno. Quindi c'è $(4 + 2 + 2)/8 = 1$ orbita sui vertici e $(16 + 4 + 4)/8 = 3$ orbite sulle coppie ordinate. Per la @sec:msk-isotypic, $\dim\operatorname{End}_G(\mathbb{C}^4) = 3 = 1 + 1 + 1$, quindi $\mathbb{C}^4$ è una somma di tre rappresentazioni irriducibili non equivalenti, ciascuna una volta.
:::

::: solution exr:msk-converse-augmentation
Poiché $\varepsilon(ha) = \varepsilon(a)$, $I$ è una sottorappresentazione, di dimensione $|G| - 1$. Sia $L$ un complemento invariante, la retta di $l$. Allora $\varepsilon(l) \neq 0$, poiché $l \notin I$. Per $h \in G$, $hl = c_hl$ per un certo $c_h \in k$, e $\varepsilon(l) = \varepsilon(hl) = c_h\varepsilon(l)$ dà $c_h = 1$. Quindi $l$ è invariante, e $l = aN$ per l'@exr:msk-regular-invariants. Ma $\varepsilon(N) = |G| = 0$, quindi $l \in I$, una contraddizione. Per il @thm:ssm-equivalent, $k[G]$ non è semisemplice.
:::

::: solution exr:msk-invariants-dim
1. Ogni $v$ è $Pv + (v - Pv)$, con $P(v - Pv) = Pv - P^2v = 0$. Se $v = Pw$ e $Pv = 0$, allora $v = P^2w = Pv = 0$. Quindi $V = \operatorname{im} P \oplus \ker P$. Prendiamo una base di $\operatorname{im} P$ seguita da una di $\ker P$. In essa $P$ è diagonale con $\operatorname{rank} P$ elementi $1$ seguiti da zeri, quindi $\operatorname{tr} P = \operatorname{rank} P$ in $k$.
2. Per la @prop:msk-diagonalizable, $\rho(g)$ ha autovalori $\lambda_j$ con $|\lambda_j| = 1$, e $\rho(g^{-1})$ ha gli autovalori $\lambda_j^{-1} = \bar{\lambda}_j$. Quindi $\operatorname{tr}\rho(g^{-1}) = \overline{\operatorname{tr}\rho(g)}$. Per l'@eq:msk-hom-dim, $\dim\operatorname{Hom}_G(W, V)$ è il complesso coniugato di $\dim\operatorname{Hom}_G(V, W)$. Entrambi sono interi, quindi sono uguali.
:::

::: solution exr:msk-diagonalizable
Per la @sec:msk-unitary esiste una base in cui $U = \rho(g)$ è unitaria. Allora $U^*U = I = UU^*$, quindi $U$ è normale, e il teorema spettrale complesso (@thm:spec-complex) dà una base ortonormale di autovettori. Da $U^n = I$, ogni autovalore soddisfa $\lambda^n = 1$. Su $\mathbb{F}_2$ lo scorrimento soddisfa $A^2 = I$ ma ha $1$ come unico autovalore e non è $I$, quindi non è diagonalizzabile. Su $\mathbb{R}$ la rotazione di $120^\circ$ soddisfa $r^3 = I$ ma non ha autovalori reali.
:::

::: solution exr:msk-unitary-subgroup
$G$ agisce su $\mathbb{C}^n$ tramite le proprie matrici. Per il @thm:msk-invariant-inner-product, $H = \frac{1}{|G|}\sum_{g} g^*g$ è definito positivo e $g^*Hg = H$. Scriviamo $H = LL^*$ e poniamo $P = L^*$ come nell'@alg:msk-unitarize. Allora $(PgP^{-1})^*(PgP^{-1}) = P^{-*}g^*HgP^{-1} = P^{-*}HP^{-1} = I$. Su $\mathbb{R}$ prendiamo $H = \frac{1}{|G|}\sum_g g^{\mathsf{T}}g$, il fattore di Cholesky reale del @thm:cholesky, e le trasposte al posto delle aggiunte. Allora $PgP^{-1} \in O(n)$.
:::

::: solution exr:msk-integers
1. $\rho(m)\rho(n) = \begin{pmatrix} 1 & m + n \\ 0 & 1 \end{pmatrix} = \rho(m + n)$ e $\rho(0) = I$. Una retta invariante è generata da un autovettore di $\rho(1)$, il cui unico autovalore è $1$ con autospazio la retta di $e_1$. Quindi quella retta è l'unica retta invariante.
2. Un complemento della retta di $e_1$ sarebbe una seconda retta invariante, quindi non esiste. Un prodotto scalare invariante renderebbe invariante il complemento ortogonale, come nel @cor:msk-unitary-complement. Inoltre $\lVert\rho(n)e_2\rVert$ sarebbe costante, ma $\rho(n)e_2 = (n, 1)$ non è limitato.
3. Il primo: non esiste una media $\frac{1}{|G|}\sum_g$ sul gruppo infinito $\mathbb{Z}$, e la somma $\sum_n \rho(n)\pi\rho(n)^{-1}$ non converge.
:::

::: solution exr:msk-c2-reps
1. $e_+ + e_- = 1$, $e_+e_- = \tfrac{1}{4}(1 - g^2) = 0$ e $e_{\pm}^2 = \tfrac{1}{4}(1 \pm 2g + g^2) = \tfrac{1}{2}(1 \pm g) = e_{\pm}$.
2. Poniamo $V_{\pm} = e_{\pm}V$. Allora $v = e_+v + e_-v$, e $ge_{\pm} = \pm e_{\pm}$, quindi $g$ agisce come $\pm 1$ su $V_{\pm}$. Se $v \in V_+ \cap V_-$, allora $v = e_+v$ e $v = e_-v$, quindi $v = e_+e_-v = 0$.
3. L'applicazione $a + bg \mapsto (a + b, a - b)$ è il prodotto delle rappresentazioni banale e segno, quindi è un omomorfismo di algebre. È biiettiva, con inversa $(c, d) \mapsto \tfrac{c + d}{2} + \tfrac{c - d}{2}g$.
:::

::: solution exr:msk-s4-complement
Il test `TestS4ProjectionAverage` in `examples/A8/maschke/maschke_test.go` fa questo. Costruisce le $24$ matrici con `PermMat`, pone l'ultima colonna di $\pi$ uguale a $(1, 1, 1, 1)$ e chiama `Conjugate`. L'output ha tutti gli elementi uguali a $1/4$, quindi $\bar{\pi}(x) = \frac{x_1 + x_2 + x_3 + x_4}{4}(1, 1, 1, 1)$. `Kernel` restituisce tre vettori di somma $0$, una base di $V_0$. A mano: $\rho(g)\pi\rho(g)^{-1}x = x_{g(4)}(1, 1, 1, 1)$, e $g(4)$ assume ogni valore $6$ volte.
:::

::: solution exr:msk-lean
```lean
import Mathlib

example {k G V : Type*} [Field k] [Group G] [Finite G] [NeZero (Nat.card G : k)]
    [AddCommGroup V] [Module (MonoidAlgebra k G) V] (p : Submodule (MonoidAlgebra k G) V) :
    ∃ q : Submodule (MonoidAlgebra k G) V, IsCompl p q := by
  exact MonoidAlgebra.Submodule.exists_isCompl p
```
`IsCompl p q` afferma che $p \cap q = 0$ e $p + q = V$, quindi $q$ è un complemento invariante. Mathlib dimostra il teorema con la media di una proiezione, come nel @thm:msk-maschke, e fornisce l'istanza `IsSemisimpleModule (MonoidAlgebra k G) V`.
:::

::: solution exr:msk-regular-wedderburn
Sia $A = M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C}) \cong \mathbb{C}[G]$. La moltiplicazione a sinistra agisce su ogni colonna di una matrice separatamente, quindi $M_n(\mathbb{C})$ è la somma delle sue $n$ colonne, ciascuna una copia di $\mathbb{C}^n$. Poniamo $S_i = \mathbb{C}^{n_i}$, con $A$ che agisce tramite il suo $i$-esimo fattore. Per $v \neq 0$ e ogni $w$ esiste una matrice $X$ con $Xv = w$, quindi $S_i$ è irriducibile. L'identità $\varepsilon_i$ dell'$i$-esimo fattore agisce come $1$ su $S_i$ e come $0$ su $S_j$ per $j \neq i$, quindi le $S_i$ sono non equivalenti. Se $W$ è irriducibile e $w \neq 0$, allora $a \mapsto aw$ manda $A = \bigoplus_i S_i^{n_i}$ su $W$. È non nulla su un certo $S_i$, e per il lemma di Schur $W \cong S_i$. Quindi $\mathbb{C}[G] \cong \bigoplus_i S_i^{\dim S_i}$.
:::

::: solution exr:msk-maschke-hom
1. Il gruppo $G$ agisce su $\operatorname{Hom}(V, W)$ tramite $g \cdot f = \rho(g)f\rho(g)^{-1}$, e su $\operatorname{End}(W)$ allo stesso modo. Poiché $\rho(g)^{-1}$ manda $W$ in $W$, $(g \cdot f)|_W = g \cdot (f|_W)$. Ogni $h \in \operatorname{End}(W)$ è la restrizione di $hq$, quindi la restrizione è suriettiva.
2. Poniamo $\bar{q} = \frac{1}{|G|}\sum_g g \cdot q$. È invariante, quindi è un'applicazione equivariante per il @thm:rgal-hom-invariants. La sua restrizione è $\frac{1}{|G|}\sum_g g \cdot \mathrm{id}_W = \mathrm{id}_W$, poiché $\mathrm{id}_W$ è invariante. Con $\pi = q$ vista come applicazione in $V$, il $\bar{\pi}$ dell'@eq:msk-average-projection è $\bar{q}$ seguito dall'inclusione di $W$. Quindi $\ker\bar{q}$ è un complemento invariante.
:::

::: solution exr:msk-multiplicity
1. Scriviamo $V = \bigoplus_i W_i^{m_i}$ e $V' = \bigoplus_j W_j^{m'_j}$. Allora $\operatorname{Hom}_G(V, V')$ è la somma di $m_im'_j$ copie di $\operatorname{Hom}_G(W_i, W_j)$, che ha dimensione $1$ quando $i = j$ e $0$ altrimenti, per il @thm:ssm-schur e la @prop:ssm-schur-closed. Quindi la dimensione è $\sum_i m_im'_i$.
2. Per la @prop:msk-multiplicity-hom la condizione dice $m_i = m'_i$ per ogni $i$. Allora $V \cong \bigoplus_i W_i^{m_i} \cong V'$. Il viceversa è chiaro.
3. Per il @thm:msk-regular, $m_i = \dim W_i$, quindi $\dim\operatorname{End}_G(\mathbb{C}[G]) = \sum_i (\dim W_i)^2 = |G|$.
:::

::: solution exr:msk-quadrics
Usiamo la base $x_1^2, x_2^2, x_3^2, x_1x_2, x_1x_3, x_2x_3$. L'identità ha traccia $6$. Una trasposizione come $(1\ 2)$ fissa $x_3^2$ e $x_1x_2$ e scambia a coppie le altre quattro, quindi la sua traccia è $2$. Un $3$-ciclo sposta tutte e sei, con traccia $0$. Il piano ha tracce $2, 0, -1$ su queste classi, di dimensioni $1, 3, 2$. Per la @prop:msk-multiplicity-hom e l'@eq:msk-hom-dim, le molteplicità sono $(6 + 3 \cdot 2)/6 = 2$ per la banale, $(6 - 3 \cdot 2)/6 = 0$ per il segno, e $(6 \cdot 2)/6 = 2$ per il piano. La componente banale è generata da $x_1^2 + x_2^2 + x_3^2$ e $x_1x_2 + x_1x_3 + x_2x_3$. I quadrati e i prodotti formano ciascuno una rappresentazione di permutazione su $3$ punti, quindi la componente del piano è la somma di $\{\sum_i a_ix_i^2 : \sum_i a_i = 0\}$ e $\{a_3x_1x_2 + a_2x_1x_3 + a_1x_2x_3 : \sum_i a_i = 0\}$, di dimensione $4$.
:::

::: solution exr:msk-maschke1899
1. Moltiplicando i blocchi di $\rho(g)\rho(h)$ si ottiene $A(gh) = A(g)A(h)$, $D(gh) = D(g)D(h)$ e $B(gh) = A(g)B(h) + B(g)D(h)$. Poiché $\det\rho(g) = \det A(g)\det D(g) \neq 0$, i blocchi $A(g)$ e $D(g)$ sono invertibili.
2. Per il punto 1, $A(g)B(h) = B(gh) - B(g)D(h)$ e $D(h)^{-1} = D(gh)^{-1}D(g)$. Quindi
$$ A(g)X = \frac{1}{|G|}\sum_h B(gh)D(gh)^{-1}D(g) - B(g) = XD(g) - B(g) , $$
poiché $gh$ percorre $G$ al variare di $h$.
3. $P^{-1} = \begin{pmatrix} I & X \\ 0 & I \end{pmatrix}$, e il blocco in alto a destra di $P\rho(g)P^{-1}$ è $A(g)X + B(g) - XD(g) = 0$ per il punto 2. Il blocco nullo in basso a sinistra di Maschke forza allora un secondo blocco nullo.
:::

::: solution exr:msk-weyl-compact
1. Con $w = e^{i\varphi}$, la sostituzione $\theta \mapsto \theta + \varphi$ e il periodo $2\pi$ danno $\int f(zw)\,dz = \int f(z)\,dz$.
2. Poniamo $\langle u, v \rangle_T = \int \langle \rho(z)u, \rho(z)v \rangle\,dz$. L'integrando è continuo. La forma è hermitiana, e $\langle v, v \rangle_T > 0$ per $v \neq 0$, poiché è l'integrale di una funzione continua positiva. Per il punto 1 è invariante. Allora la dimostrazione del @cor:msk-unitary-complement mostra che i complementi ortogonali sono invarianti, e l'induzione sulla dimensione spezza $\rho$ in pezzi irriducibili.
3. Poiché $T$ è abeliano, ogni $\rho(w)$ commuta con tutti i $\rho(z)$, quindi è un'applicazione equivariante di un'irriducibile $V$. Per la @prop:ssm-schur-closed, è uno scalare. Allora ogni retta è invariante, quindi $\dim V = 1$.
4. $\mathbb{Z}$ non ha una media finita invariante: la somma $\sum_n \langle \rho(n)u, \rho(n)v \rangle$ diverge, per esempio $\lVert\rho(n)e_2\rVert^2 = n^2 + 1$. Per l'@exr:msk-integers non esiste un prodotto scalare invariante.
:::
