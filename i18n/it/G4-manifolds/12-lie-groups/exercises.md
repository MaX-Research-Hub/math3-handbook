---
title: Esercizi
source: content/G4-manifolds/12-lie-groups/exercises.md
source_hash: "72604282"
translator: agent
reviewed_by: ""
---

::: exercise exr:lgp-so4-dimension {level=1}
Scrivi una base di $\mathfrak{so}(4)$, le matrici antisimmetriche $4 \times 4$, e concludi che $\dim SO(4) = 6$. Trova le dimensioni di $U(2)$ e di $SL(2, \mathbb{C})$ come gruppi di Lie reali. Quali dei tre gruppi sono compatti?
:::

::: exercise exr:lgp-so3-commutator {level=1}
Siano $\mathbf{a} = (1, 2, 0)$ e $\mathbf{b} = (0, 1, -1)$. Calcola $\hat{\mathbf{a}}\hat{\mathbf{b}} - \hat{\mathbf{b}}\hat{\mathbf{a}}$ come prodotto di matrici, e verifica che sia $\widehat{\mathbf{a} \times \mathbf{b}}$.
:::

::: exercise exr:lgp-rotation-exp {level=1}
Calcola $e^{tJ_2}$ per $J_2 = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ dalla serie, usando $J_2^2 = -I$. Dimostra che $t \mapsto e^{tJ_2}$ è un sottogruppo a un parametro di $SO(2)$ con nucleo $2\pi\mathbb{Z}$.
:::

::: exercise exr:lgp-gl-bracket {level=2}
Su $\mathrm{GL}_2(\mathbb{R})$ usa i quattro elementi come coordinate. Per $A = E_{12}$ e $B = E_{21}$, scrivi i campi $A^L(g) = gA$ e $B^L(g) = gB$ in coordinate, calcola $[A^L, B^L]$ con la @prop:vff-bracket-coordinates, e verifica che sia $(AB - BA)^L$. Poi fai lo stesso per i campi invarianti a destra $A^R(g) = Ag$ e $B^R(g) = Bg$, e trova il segno.
:::

::: exercise exr:lgp-log-rotation {level=2}
Sia $R \in SO(3)$ con $\operatorname{tr} R \ne -1$, e $R \ne I$.

1. Dimostra che $R = R(\mathbf{n}, \theta)$ con $0 < \theta < \pi$, dove $\cos\theta = \frac{1}{2}(\operatorname{tr} R - 1)$ e $\hat{\mathbf{n}} = (R - R^{\mathsf{T}})/(2\sin\theta)$. Usa l'@eq:lgp-rodrigues.
2. Trova $\theta$ e $\mathbf{n}$ per la matrice che permuta ciclicamente gli assi, $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$.
:::

::: exercise exr:lgp-det-diagonal {level=2}
Dimostra l'@eq:lgp-det-exp senza usare il @thm:lgp-homomorphism per una matrice diagonalizzabile $A = P D P^{-1}$, con $D$ diagonale su $\mathbb{C}$. Poi estendila a tutte le $A$, usando che le matrici diagonalizzabili sono dense in $M(n, \mathbb{C})$ e che i due membri sono continui.
:::

::: exercise exr:lgp-unitary-sphere {level=2}
Il gruppo $U(n)$ agisce sulla sfera unitaria $S^{2n - 1} \subset \mathbb{C}^n$ con $A \cdot z = Az$.

1. Dimostra che l'azione è transitiva e che lo stabilizzatore di $e_n$ è una copia di $U(n - 1)$.
2. Verifica che $\dim U(n) - \dim U(n - 1) = 2n - 1$.
3. Per $n = 2$, dimostra che $SU(2)$ agisce già in modo transitivo su $S^3$ con stabilizzatori banali, e confronta con l'@eq:lgp-su2.
:::

::: exercise exr:lgp-section {level=3}
Sia $s \colon V_I \to S^3$ l'applicazione dell'@eq:lgp-section.

1. Calcola $s(A)$ per la rotazione $A = R(e_1, \pi/2)$, e confronta con il @thm:lgp-su2-so3, parte 2.
2. Dimostra che $s$ è liscia sull'insieme aperto $V_I$ di $SO(3)$.
3. Dimostra che nessuna applicazione continua $S \colon SO(3) \to S^3$ soddisfa $\rho \circ S = \mathrm{id}$. Usa il laccio $\gamma$ e il @lem:lgp-lifting.
:::

::: exercise exr:lgp-right-invariant {level=3}
Nel gruppo affine con l'@eq:lgp-affine, trova i campi invarianti a destra $v^R(g) = d(R_g)_e v$ per $v_1 = \partial/\partial a$ e $v_2 = \partial/\partial b$ in $(1, 0)$, dove $R_g(h) = hg$. Calcola il loro parentesi di Lie e confrontalo con $[E_1, E_2] = E_2$ della @sec:lgp-lie-algebra. Poi dimostra che per ogni gruppo di Lie l'inversione $\iota(g) = g^{-1}$ trasforma $v^L$ in $-v^R$, e concludi che $[v^R, w^R] = -[v, w]^R$.
:::

::: exercise exr:lgp-gl2-not-onto {level=3}
1. Dimostra che $-I$ è un esponenziale in $\mathrm{GL}_2(\mathbb{R})$, benché non sia l'esponenziale di nessuna matrice reale $2 \times 2$ con autovalore reale.
2. Sia $g = \begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix}$. Dimostra che se $e^X = g$, allora $X$commuta con $g$, e quindi $X = aI + bE$ con $E$ dell'@eq:lgp-sl2-brackets.
3. Concludi che $g$ non è l'esponenziale di nessuna matrice reale, benché $\det g = 1$.
:::

::: exercise exr:lgp-so4 {level=3}
Identifica $\mathbb{R}^4$ con $\mathbb{H}$, e per i quaternioni unitari $p$ e $q$ poni $F_{(p, q)}(x) = p x \bar{q}$.

1. Dimostra che $(p, q) \mapsto F_{(p, q)}$ è un omomorfismo di gruppi di Lie $S^3 \times S^3 \to SO(4)$.
2. Trova il suo nucleo.
3. Dimostra che la sua derivata in $(1, 1)$ è un isomorfismo $\mathfrak{su}(2) \oplus \mathfrak{su}(2) \to \mathfrak{so}(4)$. Usa $\dim SO(4) = 6$.
:::

::: exercise exr:lgp-closed-real {level=3}
Sia $H$ un sottogruppo chiuso di $(\mathbb{R}, +)$.

1. Dimostra che $\{ x : tx \in H \text{ per ogni } t \}$ è $\{0\}$ oppure $\mathbb{R}$, come suggerisce l'@eq:lgp-closed-algebra.
2. Nel primo caso, dimostra come nel Passo 2 della dimostrazione del @thm:lgp-closed-subgroup che $H \cap (-\varepsilon, \varepsilon) = \{0\}$ per qualche $\varepsilon > 0$, e concludi che $H = c\mathbb{Z}$ per qualche $c \ge 0$.
3. Deduci che i sottogruppi chiusi di $S^1$ sono $S^1$ e i gruppi ciclici finiti.
:::

::: exercise exr:lgp-lie1888 {level=4 source=lie1888}
Lie studiò i gruppi di trasformazioni attraverso i loro generatori infinitesimali [@lie1888]. Fai agire $SL(2, \mathbb{R})$ sulla retta, dove è possibile, con $x \mapsto \frac{ax + b}{cx + d}$.

1. Dimostra che i generatori dei sottogruppi a un parametro $e^{tE}$, $e^{tH}$ e $e^{tF}$ sono $\partial/\partial x$, $2x \, \partial/\partial x$ e $-x^2 \, \partial/\partial x$.
2. Calcola le loro parentesi e confronta con l'@eq:lgp-sl2-brackets. Spiega il segno con la @sec:lgp-actions.
3. Lie dimostrò che un'algebra di Lie a dimensione finita di campi sulla retta ha localmente dimensione al più $3$. Dimostra che $\partial/\partial x$, $x\,\partial/\partial x$, $x^2\,\partial/\partial x$ e $x^3\,\partial/\partial x$ generano uno spazio che non è chiuso rispetto alla parentesi.
:::

::: exercise exr:lgp-vonneumann1929 {level=4 source=vonneumann1929}
Von Neumann dimostrò che ogni gruppo chiuso di matrici è un gruppo di Lie [@vonneumann1929]. Un passo del suo metodo mostra che i gruppi continui a un parametro di matrici sono esponenziali.

1. Sia $\gamma \colon \mathbb{R} \to \mathrm{GL}_n(\mathbb{R})$ un omomorfismo continuo. Dimostra che $\gamma(t)$ appartiene al dominio di $\log$ per $t$ sufficientemente piccolo.
2. Dimostra che $\log\gamma(t/2) = \frac{1}{2}\log\gamma(t)$ per $t$ sufficientemente piccolo, e poi $\log\gamma(rt) = r \log\gamma(t)$ per i razionali diadici $r \in [0, 1]$.
3. Concludi che $\gamma(t) = e^{tA}$ per una qualche $A$, e quindi $\gamma$ è liscia.
:::

::: exercise exr:lgp-hamilton1844 {level=4 source=hamilton1844}
Hamilton trovò i quaternioni nel 1843 [@hamilton1844].

1. Dimostra che $q \bar{q} = |q|^2$ e che $q^{-1} = \bar{q}/|q|^2$ per $q \ne 0$, così che $\mathbb{H}$ è un'algebra a divisione.
2. Deduci l'identità di Eulero per il prodotto di due somme di quattro quadrati da $|pq| = |p| \, |q|$.
3. Dimostra che un quaternione $q$ con $q^2 = -1$ è un quaternione puro unitario, e quindi le radici quadrate di $-1$ formano una sfera $S^2$.
:::

::: exercise exr:lgp-rodrigues1840 {level=4 source=rodrigues1840}
Rodrigues trovò la composizione delle rotazioni con gli angoli dimezzati [@rodrigues1840]. Per $R(\mathbf{n}, \theta)$ con $|\theta| < \pi$, poni $\mathbf{r} = \tan\frac{\theta}{2} \, \mathbf{n}$.

1. Dimostra che $q = \cos\frac{\theta}{2}(1 + \mathbf{r})$ è un quaternione unitario con $\rho(q) = R(\mathbf{n}, \theta)$.
2. Per due rotazioni con vettori $\mathbf{r}_1$ e $\mathbf{r}_2$, dimostra con l'@eq:lgp-pure-product che la composizione $R_2 R_1$ ha vettore
$$ \mathbf{r} = \frac{\mathbf{r}_1 + \mathbf{r}_2 + \mathbf{r}_2 \times \mathbf{r}_1}{1 - \mathbf{r}_1 \cdot \mathbf{r}_2} , $$
quando $\mathbf{r}_1 \cdot \mathbf{r}_2 \ne 1$.
3. Componi le rotazioni di $\pi/2$ attorno a $e_1$ e poi attorno a $e_2$.
:::

::: exercise exr:lgp-compute {level=2 compute=true}
Usa `Exp`, `Rodrigues`, `RotationOf` e `Det` del pacchetto `examples/G4/liegroup`.

1. Per $\mathbf{w} = (1, 2, 2)$ calcola `Exp` di $\hat{\mathbf{w}}$ e confronta con `Rodrigues`. Poi fai lo stesso per $t\mathbf{w}$ con $t = 10, 100, 1000$, e riporta come cresce l'errore.
2. Per la matrice $\begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix} \in \mathfrak{su}(2)$, scritta come matrice reale $4 \times 4$, calcola `Exp` di $t$ volte questa matrice, e trova il più piccolo $t > 0$ che dà il valore $-I$ e il più piccolo che dà $I$.
3. Verifica $\det e^A = e^{\operatorname{tr} A}$ per una matrice casuale $5 \times 5$ con elementi in $[-2, 2]$, e verifica che `RotationOf` dà la stessa matrice per $q$ e $-q$.
:::

::: exercise exr:lgp-lean {level=2 lean=true}
In Mathlib la circonferenza unitaria `Circle` è un gruppo di Lie, un'istanza di `LieGroup (𝓡 1) ω Circle`, dove `ω` richiede operazioni analitiche. Dimostra le tre affermazioni seguenti: l'istanza stessa, che l'inversione è analitica, e che ogni traslazione a sinistra è analitica. Usa `contMDiff_inv` e `ContMDiff.mul`.

```lean
import Mathlib.Geometry.Manifold.Instances.Sphere
open scoped Manifold ContDiff

example : LieGroup (𝓡 1) ω Circle := by
  sorry

example : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => z⁻¹) := by
  sorry

example (w : Circle) : ContMDiff (𝓡 1) (𝓡 1) ω (fun z : Circle => w * z) := by
  sorry
```
:::

::: lean exr:lgp-lean
:::
