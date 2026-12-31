---
title: Integrazione su varietà riemanniane
source: content/G4-manifolds/09-integration-stokes/07-stk-riemannian.md
source_hash: "2add344c"
translator: agent
reviewed_by: ""
---

La sfera di raggio $r$ nella carta sferica ha la metrica indotta $g = r^2 \, d\varphi^2 + r^2 \sin^2\varphi \, d\theta^2$. Un piccolo rettangolo di coordinate ha lati $r \, d\varphi$ e $r \sin\varphi \, d\theta$, ad angolo retto, quindi la sua area è $r^2 \sin\varphi \, d\varphi \, d\theta$, e $\sqrt{\det g} = r^2 \sin\varphi$. Su una varietà riemanniana orientata questo fattore dà una forma di volume, e con essa integriamo funzioni, misuriamo volumi e dimostriamo un teorema della divergenza senza coordinate.

## La forma di volume riemanniana

::: definition def:stk-riemannian-volume (Forma di volume riemanniana) {lean="none: this library has orientations and volume forms, but not the Riemannian volume form"}
Sia $(M, g)$ una varietà riemanniana orientata di dimensione $n \ge 1$ (@def:tlie-riemannian-metric). La sua **forma di volume riemanniana** $dV_g$ è la $n$-forma tale che $dV_g(e_1, \dots, e_n) = 1$ per ogni base ortonormale positiva di ogni spazio tangente. Il volume di $M$ è $\operatorname{Vol}(M) = \int_M dV_g$, e una funzione $f$ a supporto compatto ha integrale $\int_M f \, dV_g$.
:::

La forma esiste ed è unica. Due basi ortonormali positive differiscono per una matrice ortogonale con determinante $1$, quindi il valore $1$ su una di esse fissa il valore su tutte le basi. In una carta positiva, sia $\partial_i = \sum_j A_{ji} e_j$ per una base ortonormale positiva $(e_j)$. Allora $g_{ij} = (A^{\mathsf T} A)_{ij}$, quindi $\det(g_{ij}) = (\det A)^2$, e $dV_g(\partial_1, \dots, \partial_n) = \det A > 0$. Quindi
$$ dV_g = \sqrt{\det(g_{ij})} \, dx^1 \wedge \dots \wedge dx^n , $$ {#eq:stk-volume-chart}
che è liscia. Per una superficie orientata in $\mathbb{R}^3$ con la metrica indotta, $dV_g$ è la forma d'area $dA$ del @lem:stk-dictionary. La sfera di raggio $r$ ha area $\int_0^{2\pi}\!\int_0^\pi r^2 \sin\varphi \, d\varphi \, d\theta = 4\pi r^2$, e il toro ha area $4\pi^2 R r$ della @prop:stk-torus-area.

::: example ex:stk-so3-volume (Il volume del gruppo delle rotazioni)
Dai a $SO(3)$ la metrica bi-invariante dell'@ex:tlie-so3-metric, indotta da $\mathbb{R}^9$ con $\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$. Per la @prop:smf-so3-ball la rotazione $\exp(\hat w)$, di angolo $t = |w|$ attorno all'asse $w/|w|$, dà una carta sulla palla aperta $|w| < \pi$, che omette le rotazioni di angolo $\pi$, un insieme di dimensione $2$. In questa carta la densità dell'@eq:stk-volume-chart è
$$ \sqrt{\det g} = 2\sqrt{2} \cdot \frac{2(1 - \cos t)}{t^2} . $$
In $w = 0$ vale $2\sqrt{2}$, poiché $\hat e_1, \hat e_2, \hat e_3$ sono ortogonali di lunghezza $\sqrt{2}$ in $\mathbb{R}^9$. Il fattore $2(1 - \cos t)/t^2$ viene dal differenziale di $\exp$, e qui non lo calcoliamo. Lo verifichiamo invece numericamente: il programma `SO3Density` calcola $\sqrt{\det g}$ dalle derivate della rotazione, e coincide con la formula a $10^{-8}$. In coordinate sferiche di $w$, per il @lem:stk-null-sets,
$$ \operatorname{Vol}(SO(3)) = 2\sqrt{2} \int_0^\pi \frac{2(1 - \cos t)}{t^2} \, 4\pi t^2 \, dt = 2\sqrt{2} \cdot 4\pi \cdot 2\pi = 16\sqrt{2} \, \pi^2 \approx 223.3 . $$
Con la metrica $\frac{1}{2} \operatorname{tr}(A^{\mathsf T} B)$, per cui $\hat e_1, \hat e_2, \hat e_3$ sono ortonormali, il volume è $8\pi^2$.
:::

## Divergenza e operatore di Laplace

Su $\mathbb{R}^n$ la divergenza misura come un flusso cambia il volume: $\mathcal{L}_X \mathrm{vol} = (\operatorname{div} X) \, \mathrm{vol}$ (@prop:dfm-divergence-free). Su una varietà riemanniana prendiamo questa come definizione.

::: definition def:stk-divergence (Divergenza e operatore di Laplace-Beltrami) {lean="none: the definition uses the Lie derivative, which this library has not defined yet"}
Sia $(M, g)$ una varietà riemanniana orientata e sia $X$ un campo vettoriale su $M$. La **divergenza su una varietà riemanniana** di $X$ è la funzione $\operatorname{div} X$ tale che
$$ \mathcal{L}_X dV_g = (\operatorname{div} X) \, dV_g . $$ {#eq:stk-divergence}
L'**operatore di Laplace-Beltrami** associa a una funzione $f$ la funzione $\Delta f = \operatorname{div}(\operatorname{grad} f)$.
:::

Per la formula di Cartan (@thm:dfm-cartan), $\mathcal{L}_X dV_g = d(i_X dV_g) + i_X(d \, dV_g) = d(i_X dV_g)$, poiché $d \, dV_g$ è una $(n + 1)$-forma su una varietà di dimensione $n$. In una carta con $\sqrt{g} = \sqrt{\det(g_{ij})}$, l'@eq:dfm-interior-covectors dà $i_X dV_g = \sum_i (-1)^{i-1} \sqrt{g} X^i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$, e la sua derivata esterna dà
$$ \operatorname{div} X = \frac{1}{\sqrt{g}} \sum_{i} \frac{\partial (\sqrt{g} X^i)}{\partial x^i} , \qquad \Delta f = \frac{1}{\sqrt{g}} \sum_{i, j} \frac{\partial}{\partial x^i} \Big( \sqrt{g} \, g^{ij} \frac{\partial f}{\partial x^j} \Big) . $$ {#eq:stk-divergence-chart}
Su $\mathbb{R}^n$ queste sono la divergenza e il [[laplacian|laplaciano]] di N2. Le formule non usano l'orientamento, quindi la divergenza e $\Delta$ sono definite su ogni varietà riemanniana.

::: theorem thm:stk-divergence (Il teorema della divergenza su una varietà riemanniana) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
Sia $(M, g)$ una varietà riemanniana compatta orientata con bordo. Su $\partial M$ prendiamo la metrica indotta, l'orientamento del bordo e la normale esterna unitaria $N$. Per ogni campo vettoriale $X$ su $M$,
$$ \int_M (\operatorname{div} X) \, dV_g = \int_{\partial M} \langle X, N \rangle \, dV_{\partial M} . $$ {#eq:stk-divergence-theorem}
:::

::: proof
Per l'@eq:stk-divergence e la formula di Cartan, $(\operatorname{div} X) \, dV_g = d(i_X dV_g)$, e il teorema di Stokes dà $\int_M (\operatorname{div} X) \, dV_g = \int_{\partial M} \iota^*(i_X dV_g)$. In $p \in \partial M$ scrivi $X = \langle X, N \rangle N + T$ con $T$ tangente a $\partial M$. Su $n - 1$ vettori di $T_p\partial M$, $i_T dV_g$ vale $0$, poiché $n$ vettori di uno spazio di dimensione $n - 1$ sono linearmente dipendenti. Per una base ortonormale positiva $(e_1, \dots, e_{n-1})$ di $T_p\partial M$, la base $(N, e_1, \dots, e_{n-1})$ di $T_pM$ è positiva e ortonormale, quindi $(i_N dV_g)(e_1, \dots, e_{n-1}) = 1$. Quindi $\iota^*(i_X dV_g) = \langle X, N \rangle \, dV_{\partial M}$.
:::

::: example ex:stk-cap (Una calotta della sfera)
Sia $Y = \operatorname{grad} z = e_3 - z p$ su $S^2$ (@eq:tlie-gradient-height). Per l'@eq:dfm-gradient-lie, $\mathcal{L}_Y \omega = -2z \, \omega$, quindi $\operatorname{div} Y = -2z$ e $\Delta z = -2z$. Sia $D$ la calotta $z \ge c$, con $-1 < c < 1$. Per il teorema di Archimede, l'area tra le quote $z$ e $z + dz$ è $2\pi \, dz$, quindi
$$ \int_D (\operatorname{div} Y) \, dA = \int_c^1 (-2z) \, 2\pi \, dz = -2\pi(1 - c^2) . $$
La circonferenza di bordo $z = c$ ha lunghezza $2\pi\sqrt{1 - c^2}$. La normale esterna $N$ della calotta punta a sud lungo il meridiano, e $Y$ punta a nord con lunghezza $\sqrt{1 - c^2}$, quindi $\langle Y, N \rangle = -\sqrt{1 - c^2}$. Il flusso è $-2\pi(1 - c^2)$, come dice il @thm:stk-divergence. La @fig:stk-divergence disegna il campo e la calotta.
:::

::: figure fig:stk-divergence {fig=g4-stk-divergence width=1.0}
Il teorema della divergenza su una calotta di $S^2$. (a) Il campo $\operatorname{grad} z$ sulla sfera, che scorre dal polo sud al polo nord, con la calotta $z \ge 0.3$ ombreggiata e la sua circonferenza di bordo. (b) La funzione $\operatorname{div} Y = -2z$ lungo un meridiano, in funzione di $z$. (c) I due membri dell'@eq:stk-divergence-theorem come funzioni di $c$: l'integrale di $-2z$ sulla calotta come curva e il flusso attraverso il suo bordo come punti, tutti e due sulla curva $-2\pi(1 - c^2)$.
:::

Il campo entra nella calotta attraverso il suo bordo e lì comprime le aree, poiché la divergenza è negativa dove $z > 0$. Sull'intera sfera, che non ha bordo, $\int_{S^2} (-2z) \, dA = 0$, come richiede il teorema.

## Le identità di Green

::: proposition prop:stk-green-identities (Identità di Green) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
Sia $(M, g)$ una varietà riemanniana compatta orientata con bordo, con la normale esterna unitaria $N$ su $\partial M$, e siano $f$ e $h$ funzioni lisce. Allora
$$ \int_M \big( f \, \Delta h + \langle \operatorname{grad} f, \operatorname{grad} h \rangle \big) \, dV_g = \int_{\partial M} f \, \langle \operatorname{grad} h, N \rangle \, dV_{\partial M} , $$ {#eq:stk-green-first}
$$ \int_M (f \, \Delta h - h \, \Delta f) \, dV_g = \int_{\partial M} \big( f \, \langle \operatorname{grad} h, N \rangle - h \, \langle \operatorname{grad} f, N \rangle \big) \, dV_{\partial M} . $$
Se $\partial M$ è vuoto, allora $\int_M \Delta f \, dV_g = 0$ e $\int_M f \, \Delta f \, dV_g = -\int_M |\operatorname{grad} f|^2 \, dV_g$.
:::

::: proof
Per un campo vettoriale $X$, la regola del prodotto per $d$ dà $d(f \, i_X dV_g) = df \wedge i_X dV_g + f \, d(i_X dV_g)$. Poiché $df \wedge dV_g = 0$, la regola dell'antiderivazione per $i_X$ dà $df \wedge i_X dV_g = (Xf) \, dV_g$. Quindi $\operatorname{div}(fX) = Xf + f \operatorname{div} X$. Con $X = \operatorname{grad} h$ e $Xf = \langle \operatorname{grad} f, \operatorname{grad} h \rangle$, il @thm:stk-divergence dà la prima identità. Scambia $f$ e $h$ e sottrai per la seconda. Con $\partial M$ vuoto, prendi $f = 1$, poi $h = f$, nella prima identità.
:::

Su una varietà compatta connessa senza bordo, una funzione con $\Delta f = 0$ ha $\operatorname{grad} f = 0$ per l'ultima identità, quindi è costante. Su $S^2$, $\Delta z = -2z$ dà $\int_{S^2} z \, dA = 0$ e $\int_{S^2} |\operatorname{grad} z|^2 \, dA = 2 \int_{S^2} z^2 \, dA$ (@exr:stk-green-sphere). L'operatore di Laplace su una varietà riemanniana e i suoi autovalori sono l'argomento di G8.

::: check chk:stk-riemannian
1. Trova $dV_g$ per la metrica $g = du^2 + \cosh^2 u \, dv^2$ su $\mathbb{R}^2$.
2. Usa l'@eq:stk-divergence-chart per calcolare $\Delta f$ con $f(\varphi, \theta) = \cos\varphi$ sulla sfera unitaria, e confronta con l'@ex:stk-cap.
3. Su una varietà compatta orientata $M$ senza bordo, dimostra che $\int_M \operatorname{div} X \, dV_g = 0$ per ogni campo vettoriale $X$.
:::
