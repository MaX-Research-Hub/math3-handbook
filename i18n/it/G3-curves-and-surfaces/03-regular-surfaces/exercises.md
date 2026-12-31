---
title: Esercizi
source: content/G3-curves-and-surfaces/03-regular-surfaces/exercises.md
source_hash: "c1fa7e05"
translator: agent
reviewed_by: ""
---

::: exercise exr:rsf-ellipsoid {level=1}
Siano $a, b, c > 0$ e sia $E$ l'ellissoide $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$.

1. Sia $\mathbf{x}(u, v) = (a\cos v\cos u, \ b\cos v\sin u, \ c\sin v)$ sull'insieme $U$ dell'@eq:rsf-spherical. Dimostra che $\mathbf{x}_u \times \mathbf{x}_v = \cos v\,(bc\cos v\cos u, \ ac\cos v\sin u, \ ab\sin v)$ e che non è $\mathbf{0}$ su $U$.
2. Sia $L(x, y, z) = (ax, by, cz)$. Dimostra che $L \circ \mathbf{y}$ è una carta di $E$ per ogni carta $\mathbf{y}$ di $S^2$. Trova due carte che coprano $E$.
:::

::: exercise exr:rsf-graph-tangent {level=1}
La sella della scimmia è il grafico di $f(x, y) = x^3 - 3xy^2$. Trova il piano tangente e le due normali unitarie nel punto $(1, 1, -2)$, e il piano tangente nell'origine.
:::

::: exercise exr:rsf-level-normal {level=1}
Sia $A > R > 0$ e sia $T$ il toro con la carta $\mathbf{x}(u, v) = \big( (A + R\cos v)\cos u, \ (A + R\cos v)\sin u, \ R\sin v \big)$ della @sec:rsf-gallery. È l'insieme di livello $F = R^2$ con $F = \big( \sqrt{x^2 + y^2} - A \big)^2 + z^2$.

1. Dimostra che $\nabla F = 2R\,(\cos v\cos u, \ \cos v\sin u, \ \sin v)$ nel punto $\mathbf{x}(u, v)$.
2. Dimostra che $\mathbf{x}_u \times \mathbf{x}_v = R(A + R\cos v)\,\nabla F / \lVert \nabla F \rVert$. Così la normale della carta coincide con la normale della @prop:rsf-level-orientable.
:::

::: exercise exr:rsf-cylinder {level=2}
Sia $C$ il cilindro $x^2 + y^2 = 1$, con le applicazioni $\mathbf{x}(u, v) = (\cos u, \sin u, v)$ su $(0, 2\pi) \times \mathbb{R}$ e $\mathbf{y}(\bar u, \bar v) = (\cos\bar u, \sin\bar u, \bar v)$ su $(-\pi, \pi) \times \mathbb{R}$.

1. Dimostra che $\mathbf{x}$ e $\mathbf{y}$ sono carte e che coprono $C$.
2. Trova il cambio di parametri. Il suo dominio ha due pezzi. Dimostra che il suo determinante jacobiano vale $1$ in tutti e due.
3. Trova la normale della carta $\mathbf{x}$ e confrontala con la normale della @prop:rsf-level-orientable.
:::

::: exercise exr:rsf-cone-tangent {level=2}
Sia $\mathbf{a}$ un punto e $\mathbf{w}$ una curva liscia con $\mathbf{w} \times \mathbf{w}' \ne \mathbf{0}$ su un intervallo $I$. Sia $\mathbf{x}(t, v) = \mathbf{a} + v\,\mathbf{w}(t)$ per $t \in I$ e $v > 0$.

1. Dimostra che $\mathbf{x}$ è regolare e che il suo piano tangente in $\mathbf{x}(t, v)$ non dipende da $v$.
2. Dimostra che il piano tangente affine $\mathbf{p} + T_{\mathbf{p}}S$ contiene il vertice $\mathbf{a}$.
3. Verifica tutti e due i fatti sul cono $x^2 + y^2 = z^2$, $z > 0$, con il @cor:rsf-level-tangent.
:::

::: exercise exr:rsf-saddle-ruled {level=2}
Sia $S$ la superficie $z = xy$.

1. Sia $\mathbf{p} = (a, b, ab)$. Trova tutte le direzioni $\mathbf{d}$ tali che la retta $\mathbf{p} + s\mathbf{d}$ stia in $S$. Dimostra che ce ne sono due, così che $S$ è doppiamente rigata.
2. Scrivi $S$ come superficie rigata dell'@eq:rsf-ruled in due modi e verifica l'@eq:rsf-ruled-normal.
:::

::: exercise exr:rsf-helix-tube {level=2}
Sia $a > 0$, $b \in \mathbb{R}$ e sia $\boldsymbol{\beta}$ l'elica $(a\cos t, a\sin t, bt)$. Trova la sua curvatura e la sua torsione. Per quali raggi $r$ l'applicazione dell'@eq:rsf-tube, cioè il tubo attorno a $\boldsymbol{\beta}$ è regolare in ogni punto? Confronta con il toro per $b = 0$.
:::

::: exercise exr:rsf-torus-height {level=2}
Sia $h(x, y, z) = x$ sul toro $T$ dell'@exr:rsf-level-normal.

1. Scrivi $h$ nella carta e trova i punti dove $dh_{\mathbf{p}} = 0$.
2. Dimostra che sono i punti dove la normale è $\pm\mathbf{e}_1$ e trova i valori di $h$ in questi punti. Quali sono il valore massimo e il valore minimo di $h$?
:::

::: exercise exr:rsf-stereo-diffeo {level=2}
Sia $P$ il piano $z = 0$, una superficie regolare.

1. Dimostra che $\pi_{\mathbf{n}}$ dell'@eq:rsf-stereo è un diffeomorfismo da $S^2 \setminus \{\mathbf{n}\}$ su $P$.
2. Sia $\mathbf{s} = (0, 0, -1)$. Dimostra che $d(\pi_{\mathbf{n}})_{\mathbf{s}}(\mathbf{w}) = \frac12\mathbf{w}$ per $\mathbf{w} \in T_{\mathbf{s}}S^2$ e confronta con l'@eq:rsf-stereo-metric.
:::

::: exercise exr:rsf-enneper {level=2 compute=true}
Sia $\mathbf{x}$ la carta di Enneper dell'@eq:rsf-enneper.

1. Dimostra che $\mathbf{x}_u \cdot \mathbf{x}_v = 0$ e $\lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = 1 + u^2 + v^2$. Quindi l'elemento di area è $(1 + u^2 + v^2)^2$.
2. Dimostra che $\mathbf{x}(u, v) = \mathbf{x}(-u, v)$ quando $u^2 = 3(1 + v^2)$. Quindi $\mathbf{x}$ non è iniettiva su un disco di raggio maggiore di $\sqrt3$.
3. Usa `MinSeparation` con una griglia $80 \times 80$ e $\delta = 0.5$ sui quadrati $[-s, s]^2$ per $s = 1.5, 1.6, 1.7, 1.75, 2$. Dove diminuisce il valore, e perché proprio lì?
:::

::: exercise exr:rsf-lean {level=2 lean=true}
La carta stereografica dell'@eq:rsf-stereo-inverse assume valori in $S^2$, e la superficie rigata $(\cos t - w\sin t, \ \sin t + w\cos t, \ w)$ sta sull'iperboloide $x^2 + y^2 - z^2 = 1$. Completa la dimostrazione di tutti e due i fatti. La tattica `field_simp` elimina i denominatori che non sono $0$.

```lean
example (u v : ℝ) :
    (2 * u / (u ^ 2 + v ^ 2 + 1)) ^ 2 + (2 * v / (u ^ 2 + v ^ 2 + 1)) ^ 2
      + ((u ^ 2 + v ^ 2 - 1) / (u ^ 2 + v ^ 2 + 1)) ^ 2 = 1 ∧
    ∀ t w : ℝ, (Real.cos t - w * Real.sin t) ^ 2 + (Real.sin t + w * Real.cos t) ^ 2 - w ^ 2 = 1 := by
  sorry
```

Quale riga della @prop:rsf-hyperboloid-ruled è la retta con $t$ fisso?
:::

::: lean exr:rsf-lean
:::

::: exercise exr:rsf-two-orientations {level=3}
Sia $S$ una superficie orientabile connessa per archi con un campo di normali unitarie $\mathbf{N}$.

1. Dimostra che ogni campo di normali unitarie su $S$ è $\mathbf{N}$ oppure $-\mathbf{N}$. Così $S$ ha esattamente due orientazioni.
2. Quanti campi di normali unitarie ha la sfera privata del suo equatore?
:::

::: exercise exr:rsf-abs-not-regular {level=3}
Dimostra che l'insieme $S = \{ z = \lvert x \rvert \}$ non è una superficie regolare. Usa la @prop:rsf-local-graph e verifica i tre piani coordinati nell'origine.
:::

::: exercise exr:rsf-compact-normals {level=3}
Sia $S$ una superficie regolare compatta e $\mathbf{w}$ un versore. Dimostra che $T_{\mathbf{p}}S = \mathbf{w}^\perp$ in un punto $\mathbf{p}$ dove $\mathbf{p} \cdot \mathbf{w}$ è massimo. Concludi che ogni versore è normale a $S$ in qualche punto.
:::

::: exercise exr:rsf-mobius-surface {level=3}
Siano $M$ e le applicazioni $\mathbf{r}$, $\mathbf{x}$ e $\mathbf{y}$ come nella @sec:rsf-orientation.

1. Dimostra che $\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \ge 2 + v\cos\frac{u}{2} \ge \frac32$.
2. Dimostra che $\mathbf{x}$ è iniettiva, che la sua immagine è aperta in $M$ e che la sua inversa è continua. Trova una formula per $v$ in termini di $x$, $y$, $z$ e $u$.
3. Concludi che $M$ è una superficie regolare.
:::

::: exercise exr:rsf-gauss-tangent {level=4 source=gauss1827}
Leggi gli Articoli 3 e 4 delle *Disquisitiones generales circa superficie curvas* di Gauss [@gauss1827]. Gauss definisce una superficie in tre modi. Collega ogni modo a un risultato di questo capitolo e confronta le sue formule per la normale con le nostre. Perché chiama il terzo modo un caso particolare dei primi due? Quali punti esclude nell'Articolo 3 e come la @prop:rsf-cone ne tratta uno?
:::

::: exercise exr:rsf-gauss-orientation {level=4 source=gauss1827}
Leggi l'Articolo 2 (VII), l'Articolo 5 e la fine dell'Articolo 6 della stessa opera [@gauss1827]. Come sceglie Gauss tra le due normali in ognuno dei suoi tre modi? Scrivi la sua regola per il secondo modo come segno di un determinante e confrontala con l'@eq:rsf-chart-normal. Perché il segno della sua misura di curvatura richiede una faccia definita della superficie?
:::
