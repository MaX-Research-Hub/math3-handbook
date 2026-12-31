---
title: Esercizi
source: content/G4-manifolds/10-de-rham/exercises.md
source_hash: "c69b8450"
translator: agent
reviewed_by: ""
---

::: exercise exr:drc-two-circles {level=1}
Sia $M$ l'unione disgiunta di due circonferenze. Trova $H^0(M)$ e $H^1(M)$ e dai una base di ognuno come classi di forme esplicite.
:::

::: exercise exr:drc-winding-twice {level=1}
Sia $\gamma(t) = (\cos 2t, \sin 2t)$ per $t \in [0, 2\pi]$, un laccio in $\mathbb{R}^2 \setminus \{0\}$ che si avvolge due volte attorno all'origine. Calcola $\int_\gamma d\theta$ dalla definizione. Poi sia $\omega$ una $1$-forma chiusa su $\mathbb{R}^2 \setminus \{0\}$ con $\int_{S^1} \omega = 1$. Trova $\int_\gamma \omega$ senza calcolare.
:::

::: exercise exr:drc-circle-cube {level=1}
Sia $F(z) = z^3$ sulla circonferenza unitaria. Trova $\deg F$ in due modi: con l'@eq:drc-degree e $\omega = d\theta$, e contando le controimmagini di $1$ con i loro segni.
:::

::: exercise exr:drc-punctured-plane {level=2}
Dimostra che $H^1(\mathbb{R}^2 \setminus \{0\}) \cong \mathbb{R}$ senza l'@ex:drc-punctured, usando la primitiva dell'@eq:drc-ray-primitive su un semipiano.

1. Sia $\omega$ una $1$-forma chiusa su $\mathbb{R}^2 \setminus \{0\}$ con $\int_{S^1} \omega = 0$. Sia $P(r, t) = (r\cos t, r\sin t)$ su $(0, \infty) \times \mathbb{R}$. Dimostra che $P^*\omega = dg$ per una funzione $g$, con il @thm:drc-poincare-lemma.
2. Dimostra che $g(r, t + 2\pi) = g(r, t)$, così che $g$ sia il pullback di una funzione $f$ con $df = \omega$.
3. Concludi che $[\omega] \mapsto \int_{S^1} \omega$ è un isomorfismo.
:::

::: exercise exr:drc-antipodal-s2 {level=2}
Sia $a$ l'applicazione antipodale di $S^2$ e $\sigma = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ ristretta a $S^2$.

1. Dimostra che $a^*\sigma = -\sigma$ e concludi che $\deg a = -1$ con l'@eq:drc-degree.
2. Trova $\deg a$ di nuovo con la @prop:drc-degree-count nel valore regolare $(0, 0, 1)$.
:::

::: exercise exr:drc-torus-mv {level=2}
Calcola $H^1(T^2)$ con la successione di Mayer-Vietoris del ricoprimento della parte 4 della dimostrazione della @prop:drc-torus. Trova il rango di ogni applicazione nella parte $0 \to H^0(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2 \to H^1(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2$ e dimostra che $\dim H^1(T^2) = 2$.
:::

::: exercise exr:drc-poincare-one {level=2}
Sia $U \subseteq \mathbb{R}^n$ aperto e stellato rispetto a $0$, e $\omega = \sum_i a_i \, dx^i$ una $1$-forma chiusa su $U$. Sia $f(x) = \int_0^1 \sum_i a_i(tx) \, x^i \, dt$, come nell'@eq:drc-ray-primitive.

1. Deriva sotto il segno di integrale e usa $\partial_j a_i = \partial_i a_j$ per dimostrare che $\partial_j f(x) = \int_0^1 \frac{d}{dt} \big( t \, a_j(tx) \big) \, dt = a_j(x)$.
2. Calcola $f$ per $\omega = 2xy \, dx + x^2 \, dy$ su $\mathbb{R}^2$.
3. Dimostra che la formula non vale per $d\theta$ sul piano privato della semiretta $\{(x, 0) : x \le 0\}$, che è stellato rispetto a $(1, 0)$ ma non rispetto a $0$. Trova una primitiva corretta in questo caso.
:::

::: exercise exr:drc-klein {level=3}
La bottiglia di Klein $K$ è il quoziente di $T^2$ rispetto all'applicazione $g(\theta, \varphi) = (\theta + \pi, -\varphi)$, che non ha punti fissi e soddisfa $g \circ g = \mathrm{id}$.

1. Dimostra l'analogo del @lem:drc-invariant per l'applicazione quoziente $T^2 \to K$.
2. Trova $g^*$ su $H^1(T^2)$ e $H^2(T^2)$ nelle basi della @prop:drc-torus.
3. Concludi che i numeri di Betti di $K$ sono $1, 1, 0$ e che $K$ non è orientabile.
:::

::: exercise exr:drc-points-removed {level=3}
Siano $p_1, \dots, p_m$ punti distinti di $\mathbb{R}^n$, con $n \ge 2$.

1. Dimostra per induzione su $m$, con Mayer-Vietoris, che $H^{n-1}(\mathbb{R}^n \setminus \{p_1, \dots, p_m\}) \cong \mathbb{R}^m$ e che gli altri gruppi di grado positivo sono $0$.
2. Per $n = 2$, dimostra che una $1$-forma chiusa sul piano privato degli $m$ punti è esatta se e solo se i suoi integrali lungo $m$ piccole circonferenze, una attorno a ogni punto, sono $0$.
:::

::: exercise exr:drc-genus-two {level=3}
Sia $\Sigma_2$ la superficie di genere $2$, l'unione di due insiemi aperti $U$ e $V$, ognuno un toro privato di un disco chiuso, con $U \cap V$ una corona circolare aperta.

1. Dimostra che il toro privato di un punto ha numeri di Betti $1, 2, 0$. Usa Mayer-Vietoris per il toro come unione del toro privato di un punto e di un piccolo disco.
2. Dimostra che il toro privato di un disco chiuso ha gli stessi gruppi del toro privato di un punto.
3. Usa Mayer-Vietoris per $\Sigma_2 = U \cup V$ per dimostrare che $b_1(\Sigma_2) = 4$ e $b_2(\Sigma_2) = 1$. Puoi usare $H^2(\Sigma_2) \ne 0$ (parte 1 del @thm:drc-top-cohomology, poiché $\Sigma_2$ è orientabile).
:::

::: exercise exr:drc-fixed-points {level=3}
Sia $F \colon S^n \to S^n$ liscia.

1. Se $F(x) \ne x$ per ogni $x$, dimostra che $F$ è omotopa all'applicazione antipodale, con l'omotopia lungo la circonferenza massima da $F(x)$ a $-x$. Concludi che $\deg F = (-1)^{n+1}$.
2. Se $F(x) \ne -x$ per ogni $x$, dimostra che $\deg F = 1$.
3. Sia $n$ pari. Dimostra che $F$ ha un punto con $F(x) = x$ oppure un punto con $F(x) = -x$.
:::

::: exercise exr:drc-derham1931 {level=4 source=derham1931}
La tesi di de Rham dimostra due enunciati su una varietà chiusa [@derham1931]. Primo: una forma chiusa i cui integrali su tutti i cicli sono $0$ è esatta. Secondo: dati dei numeri su una base dei cicli di dimensione $k$, esiste una $k$-forma chiusa con questi integrali.

1. Dimostra che i due enunciati dicono che l'applicazione di de Rham dell'@eq:drc-de-rham-map è iniettiva e suriettiva.
2. Su $T^2$, trova una $1$-forma chiusa con integrali $c_1$ lungo $a$ e $c_2$ lungo $b$. Verifica il primo enunciato con la @prop:drc-torus.
3. Su $S^2$, ogni curva chiusa è bordo. Che cosa dicono i due enunciati sulle $1$-forme chiuse su $S^2$? Dimostra il risultato direttamente con Mayer-Vietoris.
:::

::: exercise exr:drc-bott1982 {level=4 source=bott1982}
Bott e Tu dimostrano la finitezza, la dualità e la formula di Künneth con un'unica induzione su un ricoprimento buono [@bott1982, Sezione 5].

1. Sia $M$ una varietà con un ricoprimento buono finito. Dimostra che ogni $H^k(M)$ ha dimensione finita, per induzione sul numero di insiemi aperti. Usa l'@eq:drc-mayer-vietoris per $U_1 \cup \dots \cup U_{m-1}$ e $U_m$, e dimostra che l'intersezione ammette un ricoprimento buono con $m - 1$ insiemi.
2. Sia $H^1_c(\mathbb{R})$ lo spazio delle $1$-forme chiuse a supporto compatto su $\mathbb{R}$, modulo le forme $df$ con $f$ a supporto compatto. Dimostra che $\int_{\mathbb{R}}$ è un isomorfismo $H^1_c(\mathbb{R}) \cong \mathbb{R}$.
3. Spiega perché $H^1_c(\mathbb{R}) \ne H^1(\mathbb{R})$ e quale dei due si accoppia con $H^0(\mathbb{R})$ come nell'@eq:drc-poincare-pairing.
:::

::: exercise exr:drc-compute-betti {level=2 compute=true}
Il pacchetto `examples/G4/cohomology` calcola i numeri di Betti con l'@alg:drc-betti.

1. Costruisci il toro e la bottiglia di Klein con la funzione `grid` dei test, su quadrati $3 \times 4$ (i test usano $3 \times 3$ e $4 \times 4$) e calcola i loro numeri di Betti su tutti e due i campi.
2. L'ottaedro ha i $6$ vertici $\pm e_1, \pm e_2, \pm e_3$ e $8$ triangoli. Calcola i suoi numeri di Betti e confrontali con quelli del tetraedro.
3. Calcola i numeri di Betti del bordo del $4$-simplesso, una triangolazione di $S^3$.
:::

::: exercise exr:drc-compute-degree {level=2 compute=true}
Usa `Degree` dell'@alg:drc-degree.

1. Calcola il grado di $z \mapsto z^2 \bar{z}$ e di $z \mapsto (z^3 - 1)/(z^2 + 4)$ in due valori regolari ed elenca le controimmagini con i loro segni.
2. Sia $F(z) = z + 0.1 / \bar{z}$, un'applicazione liscia di $S^2$ con $F(0) = \infty$. Calcola il conteggio con segno in $w = 3$, $w = 1 + 2i$ e $w = 0.5i$. Spiega i tre risultati con le controimmagini di $\infty$.
:::

::: exercise exr:drc-lean {level=2 lean=true}
In grado $0$, la @prop:drc-h0 dice che una funzione con derivata $0$ su un aperto connesso è costante. In Mathlib questo è `IsOpen.is_const_of_deriv_eq_zero`. Dimostra l'enunciato seguente con questo risultato.

```lean
example (f : ℝ → ℝ) (s : Set ℝ) (hs : IsOpen s) (hc : IsPreconnected s)
    (hf : DifferentiableOn ℝ f s) (h0 : ∀ x ∈ s, deriv f x = 0) {x y : ℝ}
    (hx : x ∈ s) (hy : y ∈ s) : f x = f y := by
  sorry
```
:::

::: lean exr:drc-lean
:::
