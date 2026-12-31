---
title: Soluzioni
source: content/G4-manifolds/12-lie-groups/solutions.md
source_hash: "aaa63cb2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lgp-lie-groups
1. Il prodotto delle matrici di $(x, y, z)$ e $(x', y', z')$ è la matrice di $(x + x', y + y', z + z' + xy')$, e l'inversa di $(x, y, z)$ è $(-x, -y, xy - z)$. Tutte e due sono polinomiali, quindi il gruppo è un gruppo di Lie sulla varietà $\mathbb{R}^3$.
2. $(1 + i)(1 + j) = 1 + i + j + k$ e $(1 + j)(1 + i) = 1 + i + j - k$. Tutti e due hanno norma $2 = \sqrt{2} \cdot \sqrt{2}$.
3. $L_{(a, b)}(x, y) = (ax, by)$ ha differenziale $\operatorname{diag}(a, b)$, quindi $E_1 = x \, \partial/\partial x$ e $E_2 = y \, \partial/\partial y$.
:::

::: answer chk:lgp-matrix-groups
1. $6$, $8$ e $9$.
2. Con $a = b = c = d = \frac{1}{2}$ la matrice è $\frac{1}{2}\begin{pmatrix} 1 + i & -1 - i \\ 1 - i & 1 - i \end{pmatrix}$, con determinante $\frac{1}{4}\big( (1 + i)(1 - i) + (1 + i)(1 - i) \big) = 1$.
3. I due insiemi sono aperti, disgiunti e coprono $\mathrm{GL}_n(\mathbb{R})$. Il secondo è l'immagine del primo con $A \mapsto \operatorname{diag}(-1, 1, \dots, 1) A$, un omeomorfismo, quindi è anch'esso connesso. La componente dell'identità è $\det > 0$.
:::

::: answer chk:lgp-lie-algebra
1. $L_a(x) = ax$, quindi i campi invarianti a sinistra sono $c \, x \, \partial/\partial x$. Per $c = 1$ la curva integrale per $1$ soddisfa $x' = x$, quindi è $e^t$.
2. $\mathbf{a} \times \mathbf{b} = (0, -1, 1)$, e il commutatore delle due matrici è la matrice $\hat{\mathbf{w}}$ di $\mathbf{w} = (0, -1, 1)$.
3. $EF = \operatorname{diag}(1, 0)$ e $FE = \operatorname{diag}(0, 1)$, quindi $EF - FE = H$.
:::

::: answer chk:lgp-exponential
1. $\operatorname{diag}(e^t, e^{-t})$, e $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$, poiché il quadrato della seconda matrice è $0$.
2. $\gamma(t) = (1, t)$: per l'@eq:lgp-affine, $(1, s)(1, t) = (1, s + t)$, e $\gamma'(0) = \partial/\partial b$.
3. No. La sua traccia è $-2$, e per la dimostrazione della @prop:lgp-sl2-not-onto un esponenziale di traccia $-2$ è $-I$.
:::

::: answer chk:lgp-closed-subgroups
1. Per $\mathbf{x} \in \mathbb{R}^3$, $R \hat{\mathbf{w}} R^{\mathsf{T}} \mathbf{x} = R(\mathbf{w} \times R^{\mathsf{T}}\mathbf{x}) = R\mathbf{w} \times RR^{\mathsf{T}}\mathbf{x} = R\mathbf{w} \times \mathbf{x}$.
2. Se $e^{tX}$ è triangolare superiore con $1$ sulla diagonale per ogni $t$, la sua derivata $X$ in $t = 0$ è strettamente triangolare superiore. Viceversa $e^{tcE} = I + tcE$. Quindi l'algebra di Lie è generata da $E$.
3. Sì: $e^{i\theta} \mapsto R_{2\theta}$ è liscia e moltiplicativa. La sua derivata manda $i$ in $2J_2$, e il suo nucleo è $\{1, -1\}$.
:::

::: answer chk:lgp-actions
1. Le orbite sono $\{0\}$, con stabilizzatore $SO(2)$, e le circonferenze $\lVert x \rVert = r > 0$, con stabilizzatori banali. Ogni circonferenza è $SO(2)/\{I\}$, e il punto è $SO(2)/SO(2)$.
2. $\operatorname{Im}\frac{az + b}{cz + d} = \frac{\operatorname{Im} z}{|cz + d|^2} > 0$, e a comporre le applicazioni si moltiplicano le matrici. L'equazione $ai + b = i(ci + d)$ dà $a = d$ e $b = -c$, con $a^2 + b^2 = 1$, una matrice di rotazione. La differenza di dimensioni è $3 - 1 = 2$.
3. $\exp(tv_1) = (e^t, 0)$ agisce come $x \mapsto e^t x$, con generatore $V_1 = x \, \partial/\partial x$. $\exp(tv_2) = (1, t)$ agisce come $x \mapsto x + t$, con generatore $V_2 = \partial/\partial x$. Quindi $[V_1, V_2] = -\partial/\partial x = -V_2$, mentre $[v_1, v_2] = v_2$, come dice la regola della @sec:lgp-actions.
:::

::: answer chk:lgp-su2-so3
1. $q = \cos\frac{\pi}{4} + \sin\frac{\pi}{4} j$ dà la rotazione di $\pi/2$ attorno a $e_2$. Con $a = c = 1/\sqrt{2}$ e $b = d = 0$, l'@eq:lgp-rotation-matrix dà la matrice con righe $(0, 0, 1)$, $(0, 1, 0)$, $(-1, 0, 0)$, che manda $e_1$ in $-e_3$ e $e_3$ in $e_1$.
2. $\pm\mathbf{n}$ danno la rotazione di $\pi$ attorno a $\mathbf{n}$, e $\pm 1$ danno l'identità.
3. Poiché $\mathbf{n}^2 = -1$, la curva $\varphi \mapsto \cos\varphi + \sin\varphi \, \mathbf{n}$ è un sottogruppo a un parametro di $S^3$ con velocità $\mathbf{n}$, come per $e^{i\varphi}$. Quindi è $\exp(\varphi\mathbf{n})$. Per la parte 2 del @thm:lgp-su2-so3 e l'@eq:lgp-rodrigues, $\rho(\exp(\frac{\theta}{2}\mathbf{n})) = R(\mathbf{n}, \theta) = \exp(\theta\hat{\mathbf{n}})$, e $d\rho_1(\frac{\theta}{2}\mathbf{n}) = \theta\hat{\mathbf{n}}$.
:::

::: answer chk:lgp-link-g2
1. $RK_1 - K_1R = E_{23} + E_{32} = K_2$, e $K_1K_2 - K_2K_1 = E_{12} - E_{21} = -R$, dove $E_{ij}$ è la matrice con $1$ in posizione $(i, j)$.
2. $[K_2 - R, K_2 + R] = 2[K_2, R] = -2[R, K_2] = 2K_1$, l'immagine di $H$.
3. Le matrici $\operatorname{diag}(Q, 1)$ con $Q \in O(2)$. Quelle con $\det Q = -1$, le riflessioni nei piani per $e_3$, invertono l'orientamento.
:::

## Esercizi

::: solution exr:lgp-so4-dimension
Le matrici $E_{ij} - E_{ji}$ con $i < j$ formano una base di $\mathfrak{so}(4)$, e ce ne sono $\binom{4}{2} = 6$. $\dim U(2) = 4$. Il gruppo $SL(2, \mathbb{C})$ è definito dentro $\mathrm{GL}_2(\mathbb{C})$, di dimensione reale $8$, dall'equazione complessa $\det = 1$, due equazioni reali, quindi la sua dimensione è $6$. I gruppi $SO(4)$ e $U(2)$ sono compatti, come insiemi chiusi e limitati di matrici. $SL(2, \mathbb{C})$ non lo è, poiché contiene $\operatorname{diag}(t, 1/t)$ per ogni $t > 0$.
:::

::: solution exr:lgp-so3-commutator
$\mathbf{a} \times \mathbf{b} = (2 \cdot (-1) - 0 \cdot 1, \ 0 \cdot 0 - 1 \cdot (-1), \ 1 \cdot 1 - 2 \cdot 0) = (-2, 1, 1)$. Il prodotto delle matrici dà $\hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}} = \begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & 2 \\ -1 & -2 & 0 \end{pmatrix}$, che è $\hat{\mathbf{w}}$ per $\mathbf{w} = (-2, 1, 1)$.
:::

::: solution exr:lgp-rotation-exp
$J_2^{2m} = (-1)^m I$ e $J_2^{2m+1} = (-1)^m J_2$, quindi $e^{tJ_2} = \cos t \, I + \sin t \, J_2 = R_t$. Allora $e^{sJ_2}e^{tJ_2} = e^{(s + t)J_2}$ poiché $sJ_2$ e $tJ_2$ commutano, e $R_t = I$ esattamente quando $t \in 2\pi\mathbb{Z}$.
:::

::: solution exr:lgp-gl-bracket
Con $g = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$, $A^L = (0, p, 0, r)$ e $B^L = (q, 0, s, 0)$ nelle coordinate $(p, q, r, s)$. Allora $D B^L \, A^L = (p, 0, r, 0)$ e $D A^L \, B^L = (0, q, 0, s)$, quindi $[A^L, B^L] = (p, -q, r, -s)$. Questo è $gH$ con $H = AB - BA = \operatorname{diag}(1, -1)$. Per i campi invarianti a destra, $A^R = (r, s, 0, 0)$ e $B^R = (0, 0, p, q)$, quindi $[A^R, B^R] = (0, 0, r, s) - (p, q, 0, 0) = (-p, -q, r, s)$, che è $-Hg$. Il segno è invertito.
:::

::: solution exr:lgp-log-rotation
1. Per il @lem:smf-axis, $R = R(\mathbf{n}, \theta)$ con $0 \le \theta \le \pi$. Dall'@eq:lgp-rodrigues, $\operatorname{tr} R = 3 + (1 - \cos\theta) \operatorname{tr} K^2 = 3 - 2(1 - \cos\theta) = 1 + 2\cos\theta$, poiché $\operatorname{tr} K^2 = -2$. Le condizioni escludono $\theta = 0$ e $\theta = \pi$. I termini $I$ e $K^2$ sono simmetrici e $K$ è antisimmetrica, quindi $R - R^{\mathsf{T}} = 2\sin\theta \, K$.
2. La matrice ha colonne $e_2, e_3, e_1$ e traccia $0$, quindi $\cos\theta = -\frac{1}{2}$ e $\theta = 2\pi/3$. Allora $R - R^{\mathsf{T}} = \hat{\mathbf{w}}$ con $\mathbf{w} = (1, 1, 1)$, e $\mathbf{n} = (1, 1, 1)/\sqrt{3}$.
:::

::: solution exr:lgp-det-diagonal
$e^A = P e^D P^{-1}$ dalla serie, quindi $\det e^A = \det e^D = \prod e^{d_i} = e^{\sum d_i} = e^{\operatorname{tr} D} = e^{\operatorname{tr} A}$. Una matrice con $n$ autovalori distinti è diagonalizzabile, e ogni matrice è limite di matrici così, con una piccola variazione della diagonale della sua forma triangolare. $\det e^A$ e $e^{\operatorname{tr} A}$ sono continui in $A$, quindi l'identità vale sulla chiusura, che è tutto $M(n, \mathbb{C})$.
:::

::: solution exr:lgp-unitary-sphere
1. Ogni versore $z$ è l'ultima colonna di una matrice unitaria: completalo a una base ortonormale di $\mathbb{C}^n$ con Gram-Schmidt. Se $Ae_n = e_n$, le altre colonne sono ortogonali a $e_n$, quindi $A = \operatorname{diag}(B, 1)$ con $B \in U(n - 1)$.
2. $n^2 - (n - 1)^2 = 2n - 1$.
3. Per l'@eq:lgp-su2 una matrice di $SU(2)$ è determinata dalla sua prima colonna $(\alpha, \beta)$, che può essere qualsiasi versore di $\mathbb{C}^2$. Quindi $A \mapsto Ae_1$ è una biiezione $SU(2) \to S^3$, e lo stabilizzatore di $e_1$ è $\{I\}$.
:::

::: solution exr:lgp-section
1. $A$ fissa $e_1$ e manda $e_2 \mapsto e_3$ e $e_3 \mapsto -e_2$, quindi $\operatorname{tr} A = 1$, $A_{32} = 1$ e $A_{23} = -1$. Allora $a = \frac{1}{2}\sqrt{2}$, $b = 2/(4a) = \frac{1}{2}\sqrt{2}$ e $c = d = 0$. Quindi $s(A) = (1 + i)/\sqrt{2} = \cos\frac{\pi}{4} + \sin\frac{\pi}{4} i$, come dice la parte 2 del teorema per $\mathbf{n} = i$ e $\theta = \pi/2$.
2. Sull'insieme aperto di $M(3, \mathbb{R})$ dove $1 + \operatorname{tr} A > 0$, le formule dell'@eq:lgp-section sono lisce, poiché la radice quadrata è liscia su $(0, \infty)$ e $4a > 0$. Quindi $s$ è la restrizione di un'applicazione liscia alla sottovarietà $V_I$.
3. Se $S$ esistesse, allora $t \mapsto S(\gamma(t))$ sarebbe un sollevamento continuo di $\gamma$ da $q_0 = S(I)$, con lo stesso valore $S(I)$ in $t = 2\pi$. Il sollevamento $q_0 \tilde{\gamma}(t)$ parte anch'esso da $q_0$, quindi per l'unicità nel @lem:lgp-lifting i due coincidono. Ma $q_0 \tilde{\gamma}(2\pi) = -q_0 \ne q_0$.
:::

::: solution exr:lgp-right-invariant
$R_{(c, d)}(a, b) = (ac, ad + b)$, quindi $v_1^R(c, d) = c \, \partial/\partial a + d \, \partial/\partial b$ e $v_2^R = \partial/\partial b$. Per la @prop:vff-bracket-coordinates, $[v_1^R, v_2^R] = -\partial/\partial b = -v_2^R$, mentre $[E_1, E_2] = E_2$. Per l'affermazione generale, $\iota \circ L_g = R_{g^{-1}} \circ \iota$, e $d\iota_e = -\mathrm{id}$, poiché $\iota(\exp tv) = \exp(-tv)$. Quindi $d\iota_g\big( v^L(g) \big) = d(R_{g^{-1}})_e(-v) = -v^R(g^{-1})$: il campo $v^L$ è $\iota$-correlato a $-v^R$. Per la parte 4 del @thm:vff-bracket-jacobi, $[v, w]^L$ è $\iota$-correlato a $[-v^R, -w^R] = [v^R, w^R]$, ed è anche $\iota$-correlato a $-[v, w]^R$. Quindi $[v^R, w^R] = -[v, w]^R$.
:::

::: solution exr:lgp-gl2-not-onto
1. $-I = e^{\pi J_2}$ con $J_2$ dell'@exr:lgp-rotation-exp. Se $X$ ha un autovalore reale $\lambda$, allora $e^X$ ha autovalore $e^\lambda > 0$, quindi $e^X \ne -I$.
2. $X$ commuta con ogni potenza di $X$, quindi con $e^X = g$. Poiché $g = -I + E$, commuta con $E$. Scrivendo $X = \begin{pmatrix} p & q \\ r & s \end{pmatrix}$, la relazione $XE = EX$ dà $r = 0$ e $p = s$, quindi $X = pI + qE$.
3. Allora $e^X = e^p(I + qE)$, con autovalore $e^p > 0$. Ma $g$ ha autovalore $-1$.
:::

::: solution exr:lgp-so4
1. $|p x \bar{q}| = |x|$, quindi $F_{(p, q)}$ è ortogonale, e $F_{(p, q)}F_{(p', q')}(x) = pp' x \bar{q}' \bar{q} = F_{(pp', qq')}(x)$. Gli elementi sono polinomi, e $\det F = 1$ su $S^3 \times S^3$, che è connesso, poiché vale $1$ in $(1, 1)$.
2. Se $p x \bar{q} = x$ per ogni $x$, allora $x = 1$ dà $p = q$, e poi $p$ commuta con ogni $x$, quindi $p = \pm 1$. Il nucleo è $\{(1, 1), (-1, -1)\}$.
3. La derivata è $(u, w) \mapsto (x \mapsto ux - xw)$ per $u$ e $w$ puri. Se $ux = xw$ per ogni $x$, allora $x = 1$ dà $u = w$, e poi $u$ commuta con ogni $x$, quindi $u = 0$. Quindi la derivata è iniettiva da uno spazio di dimensione $6$ in $\mathfrak{so}(4)$, di dimensione $6$.
:::

::: solution exr:lgp-closed-real
1. L'insieme è un sottospazio lineare di $\mathbb{R}$, quindi è $\{0\}$ o $\mathbb{R}$.
2. Se esistessero $x_k \in H$ con $x_k \ne 0$ e $x_k \to 0$, allora per ogni $t$ i multipli $m_k x_k$ dove $m_k$ è la parte intera di $t/x_k$ appartengono a $H$ e tendono a $t$. Quindi $t \in H$, e l'insieme della parte 1 è $\mathbb{R}$. Quindi nel primo caso $H \cap (-\varepsilon, \varepsilon) = \{0\}$, e $H$ è discreto. Se $H \ne \{0\}$, sia $c$ l'elemento positivo minimo, che esiste poiché $H$ è chiuso e discreto. Per $h \in H$, $h - c\lfloor h/c \rfloor \in H \cap [0, c)$, quindi è $0$, e $H = c\mathbb{Z}$. Nel secondo caso $H = \mathbb{R}$.
3. Un sottogruppo chiuso di $S^1$ ha una controimmagine chiusa $H$ in $\mathbb{R}$ con $t \mapsto e^{it}$, che contiene $2\pi\mathbb{Z}$. Quindi $H = \mathbb{R}$ oppure $H = c\mathbb{Z}$ con $2\pi = mc$, e l'immagine è $S^1$ oppure il gruppo ciclico di ordine $m$.
:::

::: solution exr:lgp-lie1888
1. $e^{tE}$ agisce come $x \mapsto x + t$, $e^{tH}$ come $x \mapsto e^{2t}x$ e $e^{tF}$ come $x \mapsto x/(tx + 1)$. Le loro derivate in $t = 0$ sono $1$, $2x$ e $-x^2$.
2. Sulla retta $[f\,\partial/\partial x, g\,\partial/\partial x] = (fg' - gf')\,\partial/\partial x$. Quindi $[V_E, V_H] = 2V_E$, $[V_F, V_H] = -2V_F$ e $[V_E, V_F] = -2x\,\partial/\partial x = -V_H$. Ognuna è $-V$ della parentesi nell'@eq:lgp-sl2-brackets, il segno di un'azione a sinistra.
3. $[x^2\,\partial/\partial x, x^3\,\partial/\partial x] = (3x^4 - 2x^4)\,\partial/\partial x = x^4\,\partial/\partial x$, che non sta nello spazio generato.
:::

::: solution exr:lgp-vonneumann1929
1. $\gamma$ è continua con $\gamma(0) = I$, e il dominio di $\log$ è un intorno di $I$.
2. $\gamma(t/2)^2 = \gamma(t)$, e $2\log\gamma(t/2)$ e $\log\gamma(t)$ sono due logaritmi piccoli di $\gamma(t)$, quindi sono uguali per l'iniettività di $\exp$ vicino a $0$. Per induzione $\log\gamma(t/2^k) = 2^{-k}\log\gamma(t)$, e poi $\log\gamma(mt/2^k) = m 2^{-k} \log\gamma(t)$ finché $m/2^k \le 1$, poiché $\gamma(mt/2^k) = \gamma(t/2^k)^m$ resta vicino a $I$.
3. Fissa un $t_0$ piccolo e poni $A = \log\gamma(t_0)/t_0$. Allora $\gamma(s) = e^{sA}$ per $s = rt_0$ con $r$ diadico in $[0, 1]$, per continuità per ogni $s \in [0, t_0]$, e per la proprietà di omomorfismo per ogni $s$.
:::

::: solution exr:lgp-hamilton1844
1. Per $q = a + v$ con $v$ puro, $q\bar{q} = (a + v)(a - v) = a^2 - v^2 = a^2 + |v|^2$. Quindi $q \cdot \bar{q}/|q|^2 = 1$.
2. Scrivi $p = a + bi + cj + dk$ e $q = e + fi + gj + hk$, ed espandi $|p|^2 |q|^2 = |pq|^2$. La parte reale di $pq$ è $ae - bf - cg - dh$, e le altre parti danno l'identità di Eulero $(a^2 + b^2 + c^2 + d^2)(e^2 + f^2 + g^2 + h^2) = (ae - bf - cg - dh)^2 + (af + be + ch - dg)^2 + (ag - bh + ce + df)^2 + (ah + bg - cf + de)^2$.
3. Per $q = a + v$, $q^2 = a^2 - |v|^2 + 2av$. Se $q^2 = -1$, allora $av = 0$ e $a^2 - |v|^2 = -1$. Il caso $v = 0$ dà $a^2 = -1$, che è impossibile, quindi $a = 0$ e $|v| = 1$.
:::

::: solution exr:lgp-rodrigues1840
1. $\cos\frac{\theta}{2}(1 + \tan\frac{\theta}{2}\mathbf{n}) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$, e si applica la parte 2 del @thm:lgp-su2-so3.
2. $q_2 q_1 = c_1 c_2 (1 + \mathbf{r}_2)(1 + \mathbf{r}_1) = c_1 c_2 (1 - \mathbf{r}_2 \cdot \mathbf{r}_1 + \mathbf{r}_1 + \mathbf{r}_2 + \mathbf{r}_2 \times \mathbf{r}_1)$ per l'@eq:lgp-pure-product, con $c_i = \cos\frac{\theta_i}{2}$. La sua parte vettoriale divisa per la parte reale è $\mathbf{r}$.
3. $\mathbf{r}_1 = e_1$ e $\mathbf{r}_2 = e_2$ danno $\mathbf{r} = e_1 + e_2 - e_3$. Quindi $\tan\frac{\theta}{2} = \sqrt{3}$, la rotazione di $2\pi/3$ attorno a $(1, 1, -1)/\sqrt{3}$.
:::

::: solution exr:lgp-compute
1. Per $\mathbf{w} = (1, 2, 2)$ le due matrici coincidono a meno di circa $10^{-15}$. Per $t = 10, 100, 1000$ le differenze sono circa $2 \cdot 10^{-14}$, $2 \cdot 10^{-13}$ e $10^{-12}$. L'errore cresce approssimativamente in proporzione a $\lVert t\mathbf{w} \rVert$, a causa degli elevamenti al quadrato, e resta molto più piccolo di qualsiasi errore visibile.
2. Nelle coordinate reali $(x_1, y_1, x_2, y_2)$ di $\mathbb{C}^2$, riordinate rispetto a quelle della @sec:lgp-matrix-groups, la forma reale di $\operatorname{diag}(i, -i)$ è la matrice a blocchi $\operatorname{diag}(J_2, -J_2)$, e il suo esponenziale è $\operatorname{diag}(R_t, R_{-t})$. È $-I$ per la prima volta in $t = \pi$, e $I$ per la prima volta in $t = 2\pi$, valori che il programma trova con la precisione della sua ricerca.
3. Per la matrice casuale con seme $7$ i due membri danno $1.82005310643$, con una differenza relativa di circa $6 \cdot 10^{-15}$. Per $q = \frac{1}{2}(1 + i - j + k)$ le matrici di $q$ e $-q$ coincidono esattamente, poiché ogni elemento è un prodotto di due coordinate.
:::

::: solution exr:lgp-lean
```lean
import Mathlib.Geometry.Manifold.Instances.Sphere
open scoped Manifold ContDiff

example : LieGroup (𝓡 1) ω Circle := inferInstance

example : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => z⁻¹) :=
  contMDiff_inv (𝓡 1) ω

example (w : Circle) : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => w * z) :=
  contMDiff_const.mul contMDiff_id
```
`inferInstance` trova l'istanza nel file sulle sfere che la dimostra. L'inversione è analitica per `contMDiff_inv`, che vale in ogni gruppo di Lie. Una traslazione a sinistra è il prodotto di un'applicazione costante e dell'identità, quindi si applica `ContMDiff.mul`. Il file è stato verificato con Mathlib.
:::
