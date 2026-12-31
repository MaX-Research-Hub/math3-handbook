---
title: Esercizi
source: content/G4-manifolds/07-tensors-lie-derivative/exercises.md
source_hash: "4a92b872"
translator: agent
reviewed_by: ""
---

::: exercise exr:tlie-dtheta-components {level=1}
Sia $\eta = x \, dy - y \, dx$ su $\mathbb{R}^2$. Trova le componenti di $\eta$ nelle coordinate polari $(r, t)$, con $x = r\cos t$ e $y = r\sin t$. Calcola $\eta(X)$ per il campo di rotazione $X = -y \, \partial_x + x \, \partial_y$ e per il campo di dilatazione $x \, \partial_x + y \, \partial_y$. $\eta$ è il differenziale di una funzione?
:::

::: exercise exr:tlie-equator-length {level=1}
Usa la metrica rotonda @eq:tlie-round-metric nella carta stereografica per calcolare la lunghezza della curva $c(t) = (\cos t, \sin t)$, $0 \le t \le 2\pi$. Quale curva di $S^2$ è? Poi calcola la lunghezza di $c_\rho(t) = (\rho\cos t, \rho\sin t)$ e trova il $\rho$ con la lunghezza massima.
:::

::: exercise exr:tlie-lie-function {level=1}
Sia $X = x \, \partial_x + 2y \, \partial_y$ su $\mathbb{R}^2$ e $f = x^2 y$. Trova il flusso di $X$, calcola $\theta_t^* f = f \circ \theta_t$ e verifica che la sua derivata in $t = 0$ sia $Xf$. Poi calcola $\theta_t^*(dx \otimes dy)$ e $\mathcal{L}_X(dx \otimes dy)$.
:::

::: exercise exr:tlie-polar-metric {level=1}
Sul piano meno una semiretta, la metrica euclidea è $dr^2 + r^2 \, dt^2$ per l'@eq:tlie-polar-metric.

1. Trova gli isomorfismi musicali in queste coordinate: calcola $(\partial_r)^\flat$, $(\partial_t)^\flat$, $(dr)^\sharp$ e $(dt)^\sharp$.
2. Usa l'@eq:tlie-gradient-coordinates per dimostrare che $\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$.
3. Calcola $\operatorname{grad} t$ e confrontalo con la formula del gradiente euclideo dell'angolo.
:::

::: exercise exr:tlie-round-stereo {level=2}
La carta stereografica sud $\varphi_S$ di $S^2$ soddisfa $\varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \mathbf{u}/|\mathbf{u}|^2$.

1. Dimostra che la metrica rotonda nella carta stereografica sud è di nuovo $4(dw_1^2 + dw_2^2)/(1 + |\mathbf{w}|^2)^2$. Usa la simmetria $(x, y, z) \mapsto (x, y, -z)$ di $S^2$.
2. Verifica il risultato con la trasformazione delle componenti @eq:tlie-change-of-components per l'inversione $\mathbf{w} = \mathbf{u}/|\mathbf{u}|^2$.
:::

::: exercise exr:tlie-torus-metric {level=2}
Sia $\mathbf{x}(u, v) = ((a + b\cos v)\cos u, (a + b\cos v)\sin u, b\sin v)$ con $a > b > 0$.

1. Ricava la metrica @eq:tlie-torus-metric del toro di rotazione.
2. L'area di una regione in una carta è $\int \sqrt{\det(g_{ij})} \, du \, dv$. Dimostra che il toro ha area $4\pi^2 ab$.
3. Calcola le lunghezze della circonferenza esterna $v = 0$, della circonferenza interna $v = \pi$ e delle circonferenze $u = \text{const}$.
:::

::: exercise exr:tlie-angle-closed {level=2}
Siano $\omega$ e $\iota$ come nella @prop:tlie-angle-form, e sia $c(t) = (\cos t, \sin t)$ per $t \in [0, 2\pi]$.

1. Dimostra che ogni campo di covettori liscio $\eta$ su $S^1$ è della forma $h \, \iota^*\omega$ per una funzione liscia $h$ su $S^1$.
2. Poni $k = \frac{1}{2\pi} \int_c \eta$. Dimostra che $\eta - k \, \iota^*\omega = df$ per una funzione liscia $f$ su $S^1$.
3. Concludi che $\eta$ è $df$ per una funzione liscia $f$ esattamente quando $\int_c \eta = 0$.
:::

::: exercise exr:tlie-bracket-translation {level=2}
1. Sia $X = \partial_x$ su $\mathbb{R}^n$, con flusso $\theta_t(\mathbf{x}) = \mathbf{x} + t\mathbf{e}_1$. Dimostra che $(\theta_t^* Y)(\mathbf{x}) = Y(\mathbf{x} + t\mathbf{e}_1)$ per ogni campo $Y$, quindi $\mathcal{L}_X Y = \partial Y/\partial x$. Verifica con $[X, Y] = DY \cdot X - DX \cdot Y$.
2. Sia $X = -y \, \partial_x + x \, \partial_y$ e $Y = \partial_x$ su $\mathbb{R}^2$, come nella @fig:tlie-lie-derivative. Calcola $\theta_t^* Y$, deriva in $t = 0$ e confronta con $[X, Y]$.
:::

::: exercise exr:tlie-sphere-gradient {level=2}
Sia $h(x, y, z) = z$ sulla sfera rotonda $S^2$. Scrivi $h$ nella carta stereografica $\varphi_N$ e usa l'@eq:tlie-gradient-coordinates per dimostrare che $\operatorname{grad} h = u \, \partial_u + v \, \partial_v$. Verifica il risultato con la @prop:tlie-gradient-height al polo sud.
:::

::: exercise exr:tlie-metric-exists {level=3}
Sia $M$ una varietà compatta.

1. Usa il teorema di Whitney (@thm:pou-whitney) per trovare un embedding di $M$ in un $\mathbb{R}^N$ e dimostra che la metrica indotta è una metrica riemanniana su $M$.
2. Dimostra che le metriche riemanniane su una varietà qualsiasi formano un cono convesso: se $g_1$ e $g_2$ sono metriche e $s, t \ge 0$ non sono tutti e due $0$, allora $s g_1 + t g_2$ è una metrica.
3. L'insieme di tutti i campi tensoriali simmetrici di tipo $2$ semidefiniti positivi in ogni punto è chiuso rispetto alla somma? L'insieme di tutti i campi tensoriali simmetrici di tipo $2$ non degeneri è chiuso rispetto alla somma?
:::

::: exercise exr:tlie-sphere-distance {level=3}
Siano $\mathbf{p}, \mathbf{q} \in S^2$. Dimostra che $d_g(\mathbf{p}, \mathbf{q}) = \arccos(\mathbf{p} \cdot \mathbf{q})$ per la metrica rotonda.

1. L'arco di circonferenza massima da $\mathbf{p}$ a $\mathbf{q}$ ha questa lunghezza, quindi $d_g(\mathbf{p}, \mathbf{q}) \le \arccos(\mathbf{p} \cdot \mathbf{q})$.
2. Sia $f(\mathbf{x}) = \arccos(\mathbf{p} \cdot \mathbf{x})$ su $S^2 \setminus \{\pm\mathbf{p}\}$. Dimostra che $\lvert \operatorname{grad} f \rvert_g = 1$.
3. Per una curva liscia a tratti $\gamma$ da $\mathbf{p}$ a $\mathbf{q}$, dimostra che $L_g(\gamma) \ge f(\mathbf{q}) - f(\mathbf{p})$. Fai attenzione agli istanti in cui $\gamma$ passa per $\pm\mathbf{p}$.
:::

::: exercise exr:tlie-killing-stereo {level=3}
Nella carta stereografica, la metrica rotonda è $g = \lambda \, (du^2 + dv^2)$ con $\lambda = 4/D^2$ e $D = 1 + u^2 + v^2$. Sia $X = uv \, \partial_u + \frac12 (1 - u^2 + v^2) \, \partial_v$, che è $L_x$ in questa carta.

1. Dimostra che $DX = \begin{pmatrix} v & u \\ -u & v \end{pmatrix}$ e $X\lambda = -8v/D^2$.
2. Dimostra che per una metrica $\lambda \bar{g}$ l'equazione di Killing @eq:tlie-killing-equation diventa $(X\lambda) \, \delta_{ij} + \lambda (\partial_i X^j + \partial_j X^i) = 0$.
3. Concludi che $X$ è un campo di Killing, senza usare il @thm:tlie-killing-sphere.
:::

::: exercise exr:tlie-tori-not-isometric {level=3}
Dimostra che il toro piatto @eq:tlie-flat-torus e il toro di rotazione @eq:tlie-torus-metric non sono isometrici, per ogni $a > b > 0$.

1. Dimostra che ogni punto del toro piatto ha un intorno isometrico a un insieme aperto di $\mathbb{R}^2$.
2. Usa il Theorema Egregium (@thm:egr-theorema-egregium) per dimostrare che il toro di rotazione non ha un intorno di questo tipo attorno a un punto della circonferenza esterna $v = 0$.
3. Spiega perché lo stesso ragionamento non funziona per le circonferenze $v = \pm\pi/2$.
:::

::: exercise exr:tlie-killing-bracket {level=3}
Siano $X$ e $Y$ campi vettoriali lisci e $A$ un campo tensoriale covariante liscio.

1. Usa l'@eq:tlie-lie-formula e l'identità di Jacobi del @thm:vff-bracket-jacobi per dimostrare che $\mathcal{L}_{[X, Y]} A = \mathcal{L}_X \mathcal{L}_Y A - \mathcal{L}_Y \mathcal{L}_X A$.
2. Concludi che la parentesi di due campi di Killing è un campo di Killing.
3. Verifica il risultato per i campi di Killing $\partial_x$ e $-y \, \partial_x + x \, \partial_y$ di $\mathbb{R}^2$.
:::

::: exercise exr:tlie-riemann {level=4 source=riemann1868}
Leggi la conferenza di Riemann *Ueber die Hypothesen, welche der Geometrie zu Grunde liegen* [@riemann1868], tenuta nel 1854 e pubblicata postuma. Come descrive Riemann una varietà di $n$ dimensioni? Come propone di misurare la lunghezza di una linea, e perché sceglie la radice quadrata di una forma quadratica nei differenziali? Che cosa dice sulla misura di curvatura, e quanti numeri gli servono in ogni punto?
:::

::: exercise exr:tlie-killing {level=4 source=killing1892}
Leggi le sezioni di *Ueber die Grundlagen der Geometrie* di Killing [@killing1892] sui moti di uno spazio con un elemento di linea quadratico. Quale sistema di equazioni soddisfano i moti infinitesimi, e come è legato all'@eq:tlie-killing-equation? Poi dimostra questa maggiorazione. Su una varietà riemanniana $n$-dimensionale connessa, dimostra che un campo di Killing $X$ con $X(p) = 0$ e $DX(p) = 0$ in una carta in $p$ è $0$. Concludi che i campi di Killing formano uno spazio di dimensione al più $n(n + 1)/2$. Segui la dimostrazione della @prop:tlie-killing-plane: le derivate seconde di $X$ sono determinate da $X$ e $DX$.
:::

::: exercise exr:tlie-compute {level=2 compute=true}
Il pacchetto `examples/G4/metric` contiene `Length`, `ImageLength`, `LieFormula` e `LieFlow`, con le metriche `RoundStereo` ed `Euclid`.

1. La curva $c(t) = (\cos t, \frac12 \sin t)$, $0 \le t \le 2\pi$, è un'ellisse nella carta stereografica. Calcola la sua lunghezza su $S^2$ con `Length` e la lunghezza del poligono attraverso le immagini $\psi(c(t_k))$ in $\mathbb{R}^3$ con `ImageLength`. I due valori coincidono?
2. Con quale rapidità convergono i due metodi? Trova il fattore per cui l'errore diminuisce quando il numero di passi raddoppia.
3. Calcola l'elemento massimo di $\mathcal{L}_X g$ per la metrica rotonda sulla griglia di $[-2, 2]^2$ con passo $0.5$, per $X = L_x$ e per il campo di scala $u \, \partial_u + v \, \partial_v$. Usa sia `LieFormula` sia `LieFlow`. Quale campo è un campo di Killing?
:::

::: exercise exr:tlie-lean {level=2 lean=true}
In Mathlib, `Bundle.RiemannianMetric E` è una famiglia di prodotti scalari `g.inner b` sulle fibre `E b` di un fibrato vettoriale. Ognuno è un'applicazione bilineare continua, simmetrica e definita positiva. Due condizioni tecniche richiedono che induca la topologia della fibra. Dimostra che il doppio di una metrica riemanniana è una metrica riemanniana.

```lean
example {B : Type*} [TopologicalSpace B] {F : Type*} [NormedAddCommGroup F] [NormedSpace ℝ F]
    {E : B → Type*} [TopologicalSpace (Bundle.TotalSpace F E)]
    [∀ b, TopologicalSpace (E b)] [∀ b, AddCommGroup (E b)] [∀ b, Module ℝ (E b)]
    [∀ b, IsTopologicalAddGroup (E b)] [∀ b, ContinuousConstSMul ℝ (E b)]
    [FiberBundle F E] [VectorBundle ℝ F E] (g : Bundle.RiemannianMetric E) :
    ∃ g' : Bundle.RiemannianMetric E, ∀ b (v w : E b), g'.inner b v w = 2 * g.inner b v w := by
  sorry
```
:::

::: lean exr:tlie-lean
:::
