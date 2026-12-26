---
title: L'equazione iconale
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/04-phj-eikonal.md
source_hash: "9b3b0dea"
translator: agent
reviewed_by: ""
---

Risolviamo $|\nabla u| = 1$ nel piano con $u = 0$ su una curva liscia e cerchiamo il primo punto in cui la soluzione liscia finisce. Sia $\gamma \colon I \to \mathbb{R}^2$ una curva di classe $C^2$ con $|\gamma'| = 1$ su un intervallo aperto $I$, sia $J(x_1, x_2) = (-x_2, x_1)$ e sia $\nu(y) = J\gamma'(y)$ il versore normale sul lato sinistro. La curvatura con segno $\kappa$ dell'@eq:cur-signed-curvature è definita da $\gamma'' = \kappa \nu$. È positiva dove la curva si piega verso $\nu$. Poiché $J^2 = -1$, $\nu' = J\gamma'' = \kappa J\nu = -\kappa\gamma'$.

Poni $F = \frac12 (|p|^2 - 1)$. Il sistema caratteristico (@eq:phj-system) è
$$ x' = p , \qquad z' = |p|^2 = 1 , \qquad p' = 0 . $$
Per l'@eq:phj-admissible, la pendenza sulla curva è normale alla curva e ha lunghezza $1$. Scegli $\nu$. La soluzione è
$$ X(y, s) = \gamma(y) + s\nu(y) , \qquad Z = s , \qquad P = \nu(y) . $$ {#eq:phj-normals}
Quindi le caratteristiche sono le rette normali alla curva, e il valore $s$ è la lunghezza lungo la normale.

::: proposition prop:phj-eikonal (Distanza da una curva e primo punto focale) {lean="none: Mathlib has no distance to a curve with the first focal point and no smoothness of the distance function"}
Siano $\gamma$, $\nu$ e $\kappa$ come sopra.

1. Per ogni $y_0 \in I$ esiste un intervallo $V_0 \ni y_0$ e un aperto $N \supseteq \gamma(V_0)$ con una e una sola soluzione $u$ di classe $C^2$ di $|\nabla u| = 1$ su $N$ con $u = 0$ su $\gamma(V_0)$ e $\nabla u(\gamma(y_0)) = \nu(y_0)$. È data da $u(\gamma(y) + s\nu(y)) = s$.
2. Sia $D \subseteq N$ un disco aperto intorno a $\gamma(y_0)$. Se $x$ è abbastanza vicino a $\gamma(y_0)$, allora $|u(x)|$ è la distanza da $x$ all'arco $\gamma(V_0) \cap D$.
3. La derivata di $X$ è invertibile in $(y, s)$ se e solo se $s\kappa(y) \ne 1$. Per $\kappa(y) > 0$ lungo la normale smette di essere invertibile per la prima volta in $s = \frac{1}{\kappa(y)}$, il centro della circonferenza osculatrice.
4. Se $y \in I$ e $\gamma(y)$ è un punto della curva più vicino a $x$, allora $x = \gamma(y) + s\nu(y)$ con $|s| = |x - \gamma(y)|$ e $s\kappa(y) \le 1$.
:::

::: proof
La parte 1 è il @thm:phj-local con $n = 2$, $g = 0$ e $p_0 = \nu(y_0)$. La matrice dell'@eq:phj-noncharacteristic ha colonne ortonormali $\gamma'(y_0)$ e $\nu(y_0)$. La dimostrazione del teorema dà la formula.

Parte 2. Per $x \in D$ e per ogni punto $\gamma(\eta) \in D$ con $\eta \in V_0$, la disuguaglianza del valor medio lungo il segmento dà $|u(x)| = |u(x) - u(\gamma(\eta))| \le |x - \gamma(\eta)|$. Se $x$ è abbastanza vicino a $\gamma(y_0)$, allora $x = \gamma(y) + s\nu(y)$ con $y$ così vicino a $y_0$ che $\gamma(y) \in D$. Per questo punto $|x - \gamma(y)| = |s| = |u(x)|$. Quindi $|u(x)|$ è il minimo delle distanze.

Parte 3. Per l'@eq:phj-normals, $X_y = \gamma' + s\nu' = (1 - s\kappa)\gamma'$ e $X_s = \nu$, quindi $\det(X_y, X_s) = 1 - s\kappa(y)$. Il centro della circonferenza osculatrice è $\gamma + \frac1\kappa \nu$ (@def:osculating-circle).

Parte 4. La funzione $f(\eta) = \frac12 |x - \gamma(\eta)|^2$ ha un minimo in $\eta = y$. Quindi $f'(y) = -(x - \gamma) \cdot \gamma' = 0$, e perciò $x - \gamma(y) = s\nu(y)$. Inoltre $0 \le f''(y) = |\gamma'|^2 - (x - \gamma) \cdot \gamma'' = 1 - s\kappa(y)$.
:::

Il punto $\gamma(y) + \frac{1}{\kappa(y)}\nu(y)$ è il [punto focale]{.idx} della normale in $y$. Lì diventa intensa la luce che parte dalla curva lungo le sue normali. I punti focali formano la [curva focale]{.idx}, che è la curva dei centri di curvatura. Per la parte 4 la normale dà la distanza dalla curva al più fino al suo punto focale. Può smettere prima, quando un'altra parte della curva è più vicina.

::: example ex:phj-parabola (La distanza da una parabola)
Sia la curva $\gamma(a) = (a, a^2)$ con la normale $\nu = \frac{(-2a, 1)}{\sqrt{1 + 4a^2}}$ diretta verso l'alto. La sua curvatura è $\kappa = 2(1 + 4a^2)^{-3/2}$. Quindi il punto focale è
$$ \gamma + \frac1\kappa \nu = (a, a^2) + \frac{1 + 4a^2}{2} (-2a, 1) = \big( {-4a^3} , \; 3a^2 + \tfrac12 \big) . $$
La curva focale è $16(x_2 - \frac12)^3 = 27x_1^2$, con una cuspide in $(0, \frac12)$. La distanza focale più piccola è $\frac12$, nel vertice, dove la curvatura $2$ è massima.

Il quadrato della distanza dal punto $(0, h)$ sull'asse è il minimo di $a^2 + (a^2 - h)^2$ rispetto ad $a$, una funzione quadratica di $a^2 \ge 0$. Per $h > 0$ dà
$$ d(0, h) = \begin{cases} h , & 0 < h \le \frac12 , \\ \sqrt{h - \frac14} , & h \ge \frac12 . \end{cases} $$
Per $h > \frac12$ ci sono due punti più vicini, con $a = \pm\sqrt{h - 1/2}$. Quindi la soluzione liscia finisce nella cuspide, e da lì parte una linea di punti angolosi (@prop:phj-distance), come nella @fig:phj-parabola.
:::

::: figure fig:phj-parabola {fig=n9-phj-parabola width=0.75}
Le normali della parabola $x_2 = x_1^2$ rivolte verso il suo lato interno, ciascuna disegnata fino al suo punto focale $(-4a^3, 3a^2 + \frac12)$, per $a = -1, -\frac{9}{10}, \dots, 1$. La curva focale ha una cuspide in $(0, \frac12)$, a distanza $\frac12$ dal vertice. Sulla linea tratteggiata sopra la cuspide la distanza dalla parabola ha un punto angoloso.
:::

L'ellisse dell'apertura ha la sua curvatura massima $2$ agli estremi dell'asse maggiore. Quindi lì i punti angolosi iniziano al tempo $\frac12$ (@exr:phj-ellipse).

## Due velocità

Supponi che la luce abbia velocità $c_1$ sotto la retta $x_2 = 0$ e velocità $c_2$ sopra di essa. Un fronte piano arriva dal basso nella direzione $(\sin \theta_1, \cos \theta_1)$, quindi $u = \frac{1}{c_1}(x_1 \sin \theta_1 + x_2 \cos \theta_1)$ per $x_2 \le 0$. Cerchiamo una $u$ continua di classe $C^1$ su ogni semipiano chiuso.

I due semipiani hanno gli stessi valori sulla retta, quindi hanno lì la stessa derivata $u_{x_1}$. Se il gradiente sopra la retta è $\frac{1}{c_2}(\sin \theta_2, \cos \theta_2)$, allora
$$ \frac{\sin \theta_1}{c_1} = \frac{\sin \theta_2}{c_2} . $$ {#eq:phj-snell}
Questa è la legge di rifrazione di Snell. La soluzione sopra la retta è $u = \frac{1}{c_2}(x_1 \sin \theta_2 + x_2 \cos \theta_2)$. Il fronte ha un punto angoloso sulla retta, come mostra la @fig:phj-snell.

::: figure fig:phj-snell {fig=n9-phj-snell width=0.75}
Un fronte piano attraversa la retta tra due mezzi con velocità $c_1 = 1$ sotto e $c_2 = \frac23$ sopra. Qui $\sin \theta_1 = \frac35$ e $\sin \theta_2 = \frac25$, quindi $\theta_1 = 36.9^\circ$ e $\theta_2 = 23.6^\circ$. Le linee sottili sono fronti a intervalli di tempo di $0.36$, e le frecce sono le caratteristiche.
:::

::: check chk:phj-eikonal
1. La curva è la circonferenza unitaria, percorsa in senso antiorario. Dove si trovano i punti focali delle sue normali?
2. Un fronte passa dalla velocità $1$ alla velocità $2$. Per quali angoli $\theta_1$ esiste un fronte sul secondo semipiano?
:::
