---
title: Esercizi
source: content/G3-curves-and-surfaces/06-gauss-curvature/exercises.md
source_hash: "02cd8966"
translator: agent
reviewed_by: ""
---

::: exercise exr:gcv-ellipsoid-vertices {level=1}
Sia $S$ l'ellissoide $x^2/a^2 + y^2/b^2 + z^2/c^2 = 1$ con la normale esterna.

1. Intorno a $(0, 0, c)$, $S$ è il grafico di $h(x, y) = c\sqrt{1 - x^2/a^2 - y^2/b^2}$. Trova la matrice hessiana di $h$ nell'origine.
2. Usa la @prop:gcv-graph per trovare $K$ e $H$ in $(0, 0, c)$, e poi negli altri cinque vertici.
:::

::: exercise exr:gcv-hyperbolic-paraboloid {level=1}
Sia $S$ il paraboloide iperbolico $z = xy$.

1. Dimostra che $K = -1/(1 + x^2 + y^2)^2$ e $H = -xy/(1 + x^2 + y^2)^{3/2}$ per la normale verso l'alto.
2. Dove su $S$ è $\lvert K \rvert$ massimo? Dimostra che $K \to 0$ allontanandosi dall'origine.
:::

::: exercise exr:gcv-cylinder-mean {level=1}
1. Usa la carta $\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$ e il @thm:gcv-formulas per trovare $K$ e $H$ del cilindro di raggio $r$.
2. Il cilindro ellittico $\mathbf{x}(u, v) = (a\cos u, b\sin u, v)$ ha $K = 0$. Dimostra che $H = -ab/\big(2(a^2\sin^2 u + b^2\cos^2 u)^{3/2}\big)$ e collega $H$ con la curvatura dell'ellisse.
:::

::: exercise exr:gcv-catenoid-helicoid {level=2}
Siano $\mathbf{x}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ il catenoide e $\mathbf{y}(u, w) = (w\cos u, w\sin u, u)$ l'elicoide.

1. Dimostra che il catenoide ha $K = -1/\cosh^4 v$ e $H = 0$.
2. Dimostra che l'elicoide ha $K = -1/(1 + w^2)^2$ e $H = 0$.
3. Nell'@ex:ffm-catenoid le carte $\mathbf{x}(u, v)$ e $\mathbf{y}(u, \sinh v)$ hanno gli stessi coefficienti $E$, $F$, $G$. Dimostra che $K$ è lo stesso nei punti $\mathbf{x}(u, v)$ e $\mathbf{y}(u, \sinh v)$. Il Capitolo 7 spiega questo fatto.
:::

::: exercise exr:gcv-level-set {level=2}
Sia $S$ l'insieme di livello $F(x, y, z) = c$ di una funzione liscia con $\nabla F \ne \mathbf{0}$ su $S$, come nel @thm:rsf-level-set. Sia $\operatorname{adj} D^2F$ la matrice aggiunta della matrice hessiana di $F$, cioè la trasposta della sua matrice dei cofattori.

1. Ruota gli assi in modo che $\nabla F(\mathbf{p}) = (0, 0, F_z)$ con $F_z > 0$. Intorno a $\mathbf{p}$, $S$ è un grafico $z = h(x, y)$. Dimostra che $h_x = h_y = 0$ in $\mathbf{p}$ e che $h_{xx} = -F_{xx}/F_z$, $h_{xy} = -F_{xy}/F_z$ e $h_{yy} = -F_{yy}/F_z$ in quel punto.
2. Concludi che
$$ K = \frac{\nabla F^{\mathsf T}\,(\operatorname{adj} D^2F)\,\nabla F}{\lVert \nabla F \rVert^4} , $$
e spiega perché tutti e due i membri non cambiano con una rotazione degli assi. Gauss trovò questa formula nell'Articolo 9 di [@gauss1827].
3. Applicala all'ellissoide $F = x^2/a^2 + y^2/b^2 + z^2/c^2$ e dimostra la formula $K = 1/\big(a^2b^2c^2\,(x^2/a^4 + y^2/b^4 + z^2/c^4)^2\big)$ dell'@exr:gmap-ellipsoid-compute.
:::

::: exercise exr:gcv-torus-regions {level=2}
Sia $T$ il toro dell'@eq:gmap-torus con $A > R > 0$.

1. Trova il valore massimo e il valore minimo di $K$ su $T$, e i punti in cui si assumono.
2. Dimostra che $H = 0$ in qualche punto di $T$ esattamente quando $A \le 2R$, e trova questi punti.
3. Dimostra che la regione $0 \le v \le \pi/2$ di $T$ ha curvatura totale $2\pi$, per ogni $A$ e $R$.
:::

::: exercise exr:gcv-revolution-flat {level=2}
Usa la @prop:gcv-revolution.

1. Trova tutte le superfici di rotazione con $K = 0$ in tutti i punti. Dimostra che ognuna è un pezzo di un piano, di un cilindro o di un cono.
2. Dimostra che un cono ha $H \ne 0$ in tutti i punti.
3. Usa l'@eq:gcv-revolution-total per dimostrare che ogni pezzo $a \le v \le b$ di un cono ha curvatura totale $0$.
:::

::: exercise exr:gcv-polyhedron-corners {level=2}
1. Dimostra che ogni vertice di un cubo ha difetto angolare $\pi/2$, e che ogni vertice di un tetraedro regolare ha difetto angolare $\pi$.
2. Un prisma triangolare ha due triangoli equilateri e tre quadrati come facce. Trova i difetti angolari dei suoi sei vertici.
3. In tutti e tre i casi, trova la somma dei difetti angolari su tutti i vertici.
:::

::: exercise exr:gcv-area-ratio-proof {level=3}
Questo esercizio completa il @thm:gcv-area-ratio.

1. Scrivi $\mathbf{N}_u$ e $\mathbf{N}_v$ nella base $\mathbf{x}_u$, $\mathbf{x}_v$ usando il @thm:gmap-weingarten, e calcola $\mathbf{N}_u \times \mathbf{N}_v$. Questo dà una seconda dimostrazione del @lem:gcv-normal-cross.
2. Dà all'area di una regione su $S^2$ il segno $+$ quando $\mathbf{N}$ conserva l'orientazione e $-$ quando la inverte. Dimostra che il rapporto tra le aree con segno tende a $K(\mathbf{p})$.
3. Supponi $K(\mathbf{p}) = 0$. Dimostra che $\frac{1}{A(R_n)}\iint_{Q_n} \lVert \mathbf{N}_u \times \mathbf{N}_v \rVert\,du\,dv \to 0$.
:::

::: exercise exr:gcv-local-shape-proof {level=3}
Questo esercizio dimostra il @thm:gcv-local-shape senza fare di $S$ un grafico. Sia $\mathbf{x}$ una carta con $\mathbf{x}(u_0, v_0) = \mathbf{p}$, e sia $f(u, v) = \langle \mathbf{x}(u, v) - \mathbf{p}, \mathbf{N}(\mathbf{p}) \rangle$, l'altezza sopra il piano tangente.

1. Dimostra che $(u_0, v_0)$ è un punto critico di $f$, e che la matrice hessiana di $f$ in quel punto è la matrice $B$ dell'@eq:gmap-matrix.
2. Dimostra che $\det B = K(\mathbf{p})\,(EG - F^2)$, e che quando $K(\mathbf{p}) > 0$ il segno di $e$ è quello di $H(\mathbf{p})$.
3. Ricava il @thm:gcv-local-shape dal @thm:second-derivative-test-rn.
:::

::: exercise exr:gcv-total-at-least {level=3}
Sia $S$ una superficie compatta, connessa e orientata con $K > 0$ in tutti i punti.

1. Dimostra che l'applicazione di Gauss è un diffeomorfismo locale in ogni punto.
2. Dimostra che $\mathbf{N}(S)$ è aperto e chiuso in $S^2$, e concludi che $\mathbf{N}(S) = S^2$.
3. Dividi $S$ in un numero finito di pezzi, su ognuno dei quali $\mathbf{N}$ è iniettiva. Concludi che $\iint_S K\,dA \ge 4\pi$.
4. Dimostra che il paraboloide $z = x^2 + y^2$ ha $K > 0$ in tutti i punti e curvatura totale $2\pi$. Quale passo della dimostrazione non vale in questo caso?
:::

::: exercise exr:gcv-steiner-polyhedron {level=3}
Sia $P$ un poliedro convesso con volume $V$ e area superficiale $A$, e sia $P_t$ l'insieme dei punti alla distanza al più $t$ da $P$.

1. Dimostra che $P_t$ è l'unione di $P$ e di pezzi di tre tipi. Sono un prisma di altezza $t$ su ogni faccia, un cuneo di cilindro lungo ogni spigolo e un pezzo di sfera in ogni vertice.
2. Sia $e$ uno spigolo di lunghezza $\ell_e$ con angolo diedro $\beta_e$. Dimostra che il cuneo in $e$ ha volume $\frac12 \ell_e(\pi - \beta_e)\,t^2$.
3. Dimostra che i pezzi di sfera nei vertici insieme formano una palla intera. Concludi che
$$ \operatorname{vol}(P_t) = V + At + \frac{t^2}{2}\sum_e \ell_e(\pi - \beta_e) + \frac{4\pi}{3}t^3 . $$
4. Trova $\operatorname{vol}(P_t)$ per il cubo unitario, e confronta i coefficienti con l'@eq:gcv-steiner-volume.
:::

::: exercise exr:gcv-gauss1827 {level=4 source=gauss1827}
Nell'Articolo 6 delle sue *Disquisitiones* del 1827 [@gauss1827], Gauss definisce la curvatura integrale di una regione come l'area della figura corrispondente sulla sfera. La misura di curvatura in un punto è il rapporto tra le aree di elementi corrispondenti. È positiva quando la figura sulla sfera ha una posizione simile e negativa quando ne ha una inversa. Nell'Articolo 7 trova $k = (TV - U^2)/(1 + t^2 + u^2)^2$ per una superficie $z = z(x, y)$, dove $t = \partial z/\partial x$, $u = \partial z/\partial y$, e $T$, $U$, $V$ sono le derivate seconde di $z$. Nell'Articolo 8 ruota gli assi in modo che $z = \frac12 Tx^2 + \frac12 Vy^2 + \Omega$, con $\Omega$ di grado maggiore di due.

1. Dimostra che la $k$ di Gauss nell'Articolo 7 è la $K$ della @prop:gcv-graph.
2. Dimostra che la sua regola dei segni dell'Articolo 6 è la regola dei segni dopo il @lem:gcv-normal-cross. Perché il segno non dipende dal lato della superficie da cui si prende la normale?
3. Con gli assi dell'Articolo 8, dimostra che $1/T$ e $1/V$ sono i raggi delle sezioni normali nei piani $xz$ e $yz$. Dimostra che $k = TV$ è il prodotto delle curvature principali.
:::

::: exercise exr:gcv-steiner1840 {level=4 source=steiner1840}
In «Über parallele Flächen», letto all'Accademia di Berlino il 14 maggio 1840 [@steiner1840], Steiner fa rotolare una sfera di raggio $h$ su un poliedro convesso $A$. Il suo centro descrive la superficie parallela $B$, composta di facce piane, pezzi di cilindro lungo gli spigoli e pezzi di sfera nei vertici. Trova $B = A + hk + h^2e$, dove $k$ è la somma degli spigoli moltiplicata per gli angoli esterni e $e$ è la somma delle curvature dei vertici. Per una superficie liscia con raggi principali $r$ e $r_1$ scrive l'elemento d'area di $B$ come $a\,(1 + h/r)(1 + h/r_1)$, dove $a$ è l'elemento d'area di $A$.

1. Dimostra che l'elemento d'area di Steiner è l'@eq:gcv-parallel-area per una superficie convessa con la normale esterna, dove $k_1 = -1/r$ e $k_2 = -1/r_1$.
2. Trova $k$ e $e$ per il cubo unitario, e verifica $B = A + hk + h^2e$ con la derivata del volume nell'@exr:gcv-steiner-polyhedron.
3. Steiner osserva che Gauss dà il nome di curvatura totale solo a $\iint a/(rr_1)$, la parte $e$ dei vertici. Per una superficie minima $r_1 = -r$, quindi $k = 0$. Dimostra che allora $B = A + h^2\iint K\,dA \le A$, e che le superfici parallele alle distanze $h$ e $-h$ hanno la stessa area.
:::

::: exercise exr:gcv-meyer2003 {level=4 source=meyer2003}
Meyer, Desbrun, Schröder e Barr [@meyer2003] ricavano la formula della cotangente come gradiente dell'area dei triangoli attorno a un vertice. Definiscono la curvatura gaussiana discreta come $2\pi$ meno la somma degli angoli nel vertice, diviso per un'area. Per un triangolo senza angoli ottusi prendono l'area della cella di Voronoi del vertice $P$ nel triangolo $PQR$, che è $\frac18\big( \lVert PR \rVert^2\cot\angle Q + \lVert PQ \rVert^2\cot\angle R \big)$.

1. Dimostra che le celle di Voronoi dei tre vertici di un triangolo senza angoli ottusi ricoprono il triangolo. Per farlo, dimostra che $a^2\cot\alpha + b^2\cot\beta + c^2\cot\gamma = 4\,\mathrm{area}$ per un triangolo con i lati $a$, $b$, $c$ opposti agli angoli $\alpha$, $\beta$, $\gamma$.
2. Dimostra che per un triangolo equilatero l'area di Voronoi di un vertice è un terzo dell'area del triangolo, come nell'@alg:gcv-discrete.
3. Un icosaedro regolare è inscritto nella sfera unitaria. Trova il difetto angolare in un vertice e $D_i/A_i$, e confrontalo con $K = 1$. Trova la somma dei difetti angolari.
:::

::: exercise exr:gcv-torus-mesh-compute {level=2 compute=true}
Usa `Torus` e `Curvatures` del pacchetto `examples/G3/mesh` con $A = 2$ e $R = 0.8$ e griglie di $n \times n/2$ punti.

1. Riproduci la tabella della @sec:gcv-discrete per le maglie regolari, e trova la circonferenza del toro su cui l'errore in $K$ è massimo.
2. Nelle maglie alternate, trova l'errore massimo in $K$ nei vertici con quattro triangoli e in quelli con otto.
3. Nelle maglie alternate, sostituisci $D_i/A_i$ con $(D_i + D_j)/(A_i + A_j)$, dove $j$ è il vertice successivo nella direzione $u$. Trova l'errore massimo per $n = 32$, $64$, $128$, e spiega il risultato.
:::

::: exercise exr:gcv-lean {level=2 lean=true}
Il fattore dell'@eq:gcv-parallel-area è il determinante di $I - tW$, e le curvature principali sono $H \pm \sqrt{H^2 - K}$. Completa la dimostrazione dell'identità matriciale e del prodotto delle due radici. I lemmi `Matrix.det_fin_two`, `Matrix.trace_fin_two`, `Matrix.det_fin_two_of` e `Real.sq_sqrt` aiutano.

```lean
example (a b c d t H K : ℝ) (hK : K ≤ H ^ 2) :
    Matrix.det (1 - t • !![a, b; c, d])
        = 1 - t * Matrix.trace !![a, b; c, d] + t ^ 2 * Matrix.det !![a, b; c, d] ∧
      (H + Real.sqrt (H ^ 2 - K)) * (H - Real.sqrt (H ^ 2 - K)) = K := by
  sorry
```
:::

::: lean exr:gcv-lean
:::
