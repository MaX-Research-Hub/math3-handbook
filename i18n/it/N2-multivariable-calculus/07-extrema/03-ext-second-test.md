---
title: Il criterio della derivata seconda
source: content/N2-multivariable-calculus/07-extrema/03-ext-second-test.md
source_hash: "24b55783"
translator: agent
reviewed_by: ""
---

Il criterio di N1 dice che $f'(c) = 0$ e $f''(c) > 0$ danno un minimo locale stretto (@thm:second-derivative-test). In più variabili la matrice hessiana prende il posto di $f''(c)$, e il suo tipo, nel senso della @sec:ext-quadratic, prende il posto del segno.

::: theorem thm:second-derivative-test-rn (Il criterio della derivata seconda in $\mathbb{R}^n$) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $f \colon U \to \mathbb{R}$ di classe $C^2$ e sia $\mathbf{a} \in U$ un punto critico di $f$. Poniamo $H = H_f(\mathbf{a})$.

1. Se $H$ è definita positiva, allora $f$ ha un minimo locale stretto in $\mathbf{a}$.
2. Se $H$ è definita negativa, allora $f$ ha un massimo locale stretto in $\mathbf{a}$.
3. Se $H$ è indefinita, allora $f$ non ha un estremo locale in $\mathbf{a}$. Esistono direzioni $\mathbf{u}$ e $\mathbf{v}$ tali che $f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$ e $f(\mathbf{a} + t\mathbf{v}) < f(\mathbf{a})$ per ogni $t \ne 0$ sufficientemente piccolo.
:::

::: proof
1. Per la formula di Taylor con resto di Peano (@eq:hder-taylor-peano) e $\nabla f(\mathbf{a}) = \mathbf{0}$,
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) = \tfrac12 \, \mathbf{h}^{\mathsf T} H \mathbf{h} + r(\mathbf{h}), \qquad \frac{r(\mathbf{h})}{\lVert \mathbf{h} \rVert^2} \to 0 \text{ per } \mathbf{h} \to \mathbf{0} . $$
Scegliamo $m > 0$ dal @lem:ext-definite-bound, in modo che $\mathbf{h}^{\mathsf T} H \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2$. Scegliamo $\delta > 0$ tale che $B(\mathbf{a}, \delta) \subseteq U$ e $|r(\mathbf{h})| \le \tfrac{m}{4} \lVert \mathbf{h} \rVert^2$ per $\lVert \mathbf{h} \rVert < \delta$. Allora per $0 < \lVert \mathbf{h} \rVert < \delta$,
$$ f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) \ge \tfrac{m}{2} \lVert \mathbf{h} \rVert^2 - \tfrac{m}{4} \lVert \mathbf{h} \rVert^2 = \tfrac{m}{4} \lVert \mathbf{h} \rVert^2 > 0 . $$
Quindi $f$ ha un minimo locale stretto in $\mathbf{a}$.
2. Applichiamo il punto 1 a $-f$, la cui matrice hessiana $-H$ è definita positiva.
3. Poiché $H$ è indefinita, esistono vettori $\mathbf{u}$ e $\mathbf{v}$ tali che $\mathbf{u}^{\mathsf T} H \mathbf{u} > 0$ e $\mathbf{v}^{\mathsf T} H \mathbf{v} < 0$. Poniamo $\varphi(t) = f(\mathbf{a} + t\mathbf{u})$ per $|t|$ sufficientemente piccolo. Per la regola della catena, $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{u} = 0$, e per l'@eq:hder-second-along-segment, $\varphi''(0) = \mathbf{u}^{\mathsf T} H \mathbf{u} > 0$. Il criterio di N1 (@thm:second-derivative-test) dà un minimo locale stretto di $\varphi$ in 0, quindi $f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$ per $t \ne 0$ sufficientemente piccolo. Allo stesso modo, $f(\mathbf{a} + t\mathbf{v}) < f(\mathbf{a})$ per $t \ne 0$ sufficientemente piccolo. Quindi ogni intorno di $\mathbf{a}$ contiene valori maggiori e minori di $f(\mathbf{a})$.
:::

L'@exr:ext-second-test-full fornisce una seconda dimostrazione, con la forma di Lagrange del resto.

Il teorema non dice nulla quando $H$ è semidefinita ma non definita. Allora un autovalore è 0, e i termini di ordine tre e superiore decidono. La @sec:ext-saddle mostra che cosa può accadere.

## Due variabili

In due variabili, la @prop:ext-two-by-two-forms trasforma il teorema in un criterio con un solo numero, il determinante della matrice hessiana.

::: proposition prop:two-by-two-test (Il criterio della derivata seconda in due variabili) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
Sia $U \subseteq \mathbb{R}^2$ un insieme aperto, sia $f \colon U \to \mathbb{R}$ di classe $C^2$ e sia $\mathbf{a} \in U$ un punto critico di $f$. Poniamo
$$ D = f_{xx}(\mathbf{a}) \, f_{yy}(\mathbf{a}) - f_{xy}(\mathbf{a})^2 . $$

1. Se $D > 0$ e $f_{xx}(\mathbf{a}) > 0$, allora $f$ ha un minimo locale stretto in $\mathbf{a}$.
2. Se $D > 0$ e $f_{xx}(\mathbf{a}) < 0$, allora $f$ ha un massimo locale stretto in $\mathbf{a}$.
3. Se $D < 0$, allora $f$ non ha un estremo locale in $\mathbf{a}$.
4. Se $D = 0$, il criterio non dà informazioni.
:::

::: proof
La matrice hessiana è simmetrica (@prop:hessian-symmetric), con $a = f_{xx}(\mathbf{a})$, $b = f_{xy}(\mathbf{a})$ e $c = f_{yy}(\mathbf{a})$, quindi $D$ è il suo determinante. I punti da 1 a 3 seguono dalla @prop:ext-two-by-two-forms e dal @thm:second-derivative-test-rn. Per il punto 4, le funzioni $x^4 + y^4$, $-x^4 - y^4$ e $x^4 - y^4$ hanno tutte $H_f(\mathbf{0}) = 0$, quindi $D = 0$. La prima ha un minimo nell'origine, la seconda un massimo, e la terza né l'uno né l'altro.
:::

Quando $D > 0$, gli elementi $f_{xx}$ e $f_{yy}$ hanno lo stesso segno, poiché il loro prodotto è maggiore di $f_{xy}^2 \ge 0$. Quindi nei punti 1 e 2 possiamo usare $f_{yy}$ o la traccia al posto di $f_{xx}$. L'@exr:ext-two-by-two-from-general fornisce una dimostrazione con gli autovalori.

::: example ex:ext-classify-four (Ancora i quattro punti critici)
Per $f(x, y) = x^3 - 3x + y^3 - 3y$ dell'@ex:ext-four-critical, la matrice hessiana è
$$ H_f(x, y) = \begin{bmatrix} 6x & 0 \\ 0 & 6y \end{bmatrix}, \qquad D = 36xy . $$
In $(1, 1)$, $D = 36 > 0$ e $f_{xx} = 6 > 0$: un minimo locale stretto. In $(-1, -1)$, $D = 36 > 0$ e $f_{xx} = -6 < 0$: un massimo locale stretto. In $(1, -1)$ e $(-1, 1)$, $D = -36 < 0$: nessun estremo. Questo è in accordo con lo studio diretto dell'@ex:ext-four-critical.
:::

::: example ex:ext-box-test (Il criterio per la scatola)
Per la scatola dell'@ex:ext-box, $S_{xx} = 128/x^3$, $S_{yy} = 128/y^3$ e $S_{xy} = 1$. In $(4, 4)$ questo dà $S_{xx} = S_{yy} = 2$ e $D = 4 - 1 = 3 > 0$. Quindi $S$ ha un minimo locale stretto in $(4, 4)$.
:::

## Tre variabili

Con più di due variabili usiamo i minori principali o gli autovalori della matrice hessiana.

::: example ex:ext-three-variables (Un minimo in tre variabili)
Sia $f(x, y, z) = x^2 + 2y^2 + 3z^2 + 2xy + 2yz - 2z$. I punti critici risolvono
$$ 2x + 2y = 0, \qquad 2x + 4y + 2z = 0, \qquad 2y + 6z - 2 = 0 . $$
La prima equazione dà $x = -y$, e poi la seconda dà $z = -y$. La terza diventa $2y - 6y = 2$, quindi $y = -\tfrac12$. L'unico punto critico è $\mathbf{a} = (\tfrac12, -\tfrac12, \tfrac12)$, con $f(\mathbf{a}) = -\tfrac12$. La matrice hessiana è costante:
$$ H = \begin{bmatrix} 2 & 2 & 0 \\ 2 & 4 & 2 \\ 0 & 2 & 6 \end{bmatrix} , $$
con i minori principali $2$, $8 - 4 = 4$ e $2(24 - 4) - 2(12 - 0) = 16$. Sono tutti positivi, quindi $H$ è definita positiva, e $f$ ha un minimo locale stretto in $\mathbf{a}$. Poiché $f$ è un polinomio di grado due, la formula di Taylor è esatta: $f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \tfrac12 \mathbf{h}^{\mathsf T} H \mathbf{h}$. Quindi il minimo è globale.
:::

::: check chk:ext-second-test
1. Classifica il punto critico $(0, 0)$ di $x^2 + 4xy + y^2$.
2. Dimostra che $(0, 0)$ è un punto critico di $x^4 + y^2$ con $D = 0$. La funzione ha un estremo in quel punto?
:::
