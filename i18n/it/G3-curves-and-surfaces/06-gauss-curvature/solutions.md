---
title: Soluzioni
source: content/G3-curves-and-surfaces/06-gauss-curvature/solutions.md
source_hash: "4878a902"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gcv-definitions
1. $K = 3 \cdot (-1) = -3$ e $H = (3 - 1)/2 = 1$. La normale opposta cambia i segni di tutte e due le curvature principali, quindi abbiamo di nuovo $K = -3$ e $H = -1$.
2. Per l'@eq:gcv-principal-from-kh, $k_{1,2} = -2 \pm \sqrt{4 - 4} = -2$. Quindi $k_1 = k_2$, il punto è un ombelico e $W_{\mathbf{p}} = -2I$.
:::

::: answer chk:gcv-graphs
1. Il gradiente di $h$ è $\mathbf{0}$ nell'origine e la sua matrice hessiana ha righe $(2, 1)$ e $(1, 4)$. Per la @prop:gcv-graph, $K = 8 - 1 = 7$ e $H = (2 + 4)/2 = 3$. Poiché $K > 0$ e $H > 0$, per il @thm:gcv-local-shape il grafico sta sopra il suo piano tangente $z = 0$ vicino all'origine, dal lato della normale verso l'alto.
2. Il gradiente $(\cos x\sin y, \ \sin x\cos y)$ è $\mathbf{0}$ in tutti e due i punti. In $(\pi/2, \pi/2)$ la matrice hessiana è $-I$, quindi $K = 1$ e lì il grafico ha un massimo. In $(0, 0)$ ha righe $(0, 1)$ e $(1, 0)$, quindi $K = -1$ e lì il grafico ha un punto di sella.
:::

::: answer chk:gcv-revolution
1. La calotta ha $\varphi(v) = \cos v$ per $v_0 \le v \le \pi/2$. Per l'@eq:gcv-revolution-total la sua curvatura totale è $-2\pi\big(-\sin(\pi/2) + \sin v_0\big) = 2\pi(1 - \sin v_0)$. Questa è la sua area nell'@ex:ffm-cap, poiché $K = 1$.
2. La funzione $x \mapsto 0.5x/(1.2 + 0.5x)$ cresce, quindi $K$ è massima dove $\sin s = 1$, cioè per $s = \pi/2$, sulla circonferenza più larga del rigonfiamento. Lì $K = 0.5/1.7 \approx 0.294$.
:::

::: answer chk:gcv-area-ratio
1. La sfera di raggio $2$ ha $K = 1/4$. Per il @thm:gcv-area-ratio e il @lem:gcv-normal-cross l'immagine di Gauss ha area $\iint K\,dA = 0.1/4 = 0.025$.
2. Per la dimostrazione della @prop:gcv-torus-total la curvatura totale è $\int_0^{2\pi}\!\int_0^{\pi/2}\cos v\,dv\,du = 2\pi$. La normale esterna in $\mathbf{x}(u, v)$ è $(\cos v\cos u, \ \cos v\sin u, \ \sin v)$. Per $0 \le v \le \pi/2$ questi punti coprono una volta l'emisfero superiore di $S^2$, con area $2\pi$.
:::

::: answer chk:gcv-compact
1. I punti più lontani sono $(\pm a, 0, 0)$, con $r = a$, e il @thm:gcv-compact-elliptic dà $K \ge 1/a^2$. La formula dà $K = a^2/(b^2c^2)$, e $a^2/(b^2c^2) \ge 1/a^2$ perché $a^4 > b^2c^2$.
2. I punti più lontani sono quelli dell'equatore esterno $v = 0$, con $r = A + R$. L'@eq:gcv-torus dà $K = 1/(R(A + R))$, e questo è maggiore di $1/(A + R)^2$ perché $R < A + R$.
:::

::: answer chk:gcv-parallel
1. Il cilindro ha $k_1 = -1/r$ e $k_2 = 0$, quindi $K = 0$ e $H = -1/(2r)$. Per l'@eq:gcv-parallel, $K^t = 0$ e $H^t = H/(1 - 2Ht) = -1/(2(r + t))$ per $t > -r$. La superficie parallela è il cilindro di raggio $r + t$ con lo stesso asse.
2. Con $\iint H\,dA = -4\pi r$ e $\iint K\,dA = 4\pi$, l'@eq:gcv-steiner-volume dà $V(t) = 4\pi r^2t + 4\pi rt^2 + \frac{4\pi}{3}t^3 = \frac{4\pi}{3}\big((r + t)^3 - r^3\big)$. Questo è il volume del guscio per ogni $t > 0$, poiché all'esterno della sfera le sue normali non si incontrano.
:::

::: answer chk:gcv-discrete
1. Quattro triangoli equilateri si incontrano in ogni vertice, quindi $D_i = 2\pi - 4\pi/3 = 2\pi/3$. La somma sui sei vertici è $4\pi$.
2. I sei angoli al centro sono $\pi/3$, quindi $D_i = 0$. Tutti gli angoli dei triangoli sono $\pi/3$, quindi ogni spigolo ha peso $\frac12(\cot\frac\pi3 + \cot\frac\pi3) = 1/\sqrt3$. Allora $\mathbf{L}_i = \frac{1}{\sqrt3}\sum_j(\mathbf{x}_j - \mathbf{x}_i)$, ed è $\mathbf{0}$ perché i sei vertici esterni di un esagono regolare hanno come media $\mathbf{x}_i$.
:::

## Esercizi

::: solution exr:gcv-ellipsoid-vertices
1. Scrivi $h = c\sqrt{1 - s}$ con $s = x^2/a^2 + y^2/b^2$. Nell'origine $h_x = h_y = 0$, $h_{xx} = -c/a^2$, $h_{yy} = -c/b^2$ e $h_{xy} = 0$.
2. La normale verso l'alto è quella esterna in $(0, 0, c)$. Per la @prop:gcv-graph, $K = c^2/(a^2b^2)$ e $H = -\frac{c}{2}\big(\frac{1}{a^2} + \frac{1}{b^2}\big)$. La riflessione $z \mapsto -z$ manda l'ellissoide in sé e le normali esterne in normali esterne, quindi $(0, 0, -c)$ ha gli stessi valori. Con lo stesso ragionamento scambiando gli assi, $(\pm a, 0, 0)$ ha $K = a^2/(b^2c^2)$ e $H = -\frac{a}{2}\big(\frac{1}{b^2} + \frac{1}{c^2}\big)$, e $(0, \pm b, 0)$ ha $K = b^2/(a^2c^2)$ e $H = -\frac{b}{2}\big(\frac{1}{a^2} + \frac{1}{c^2}\big)$.
:::

::: solution exr:gcv-hyperbolic-paraboloid
1. Qui $h_x = y$, $h_y = x$, $h_{xx} = h_{yy} = 0$ e $h_{xy} = 1$, e $w^2 = 1 + x^2 + y^2$. Per l'@eq:gcv-graph, $K = -1/w^4$ e $H = -2xy/(2w^3) = -xy/w^3$.
2. $\lvert K \rvert = 1/(1 + x^2 + y^2)^2$ è massimo nell'origine, dove vale $1$, e tende a $0$ per $x^2 + y^2 \to \infty$. Lontano dall'origine la superficie si appiattisce.
:::

::: solution exr:gcv-cylinder-mean
1. $\mathbf{x}_u = (-r\sin u, r\cos u, 0)$ e $\mathbf{x}_v = (0, 0, 1)$, quindi $E = r^2$, $F = 0$, $G = 1$, e la normale della carta $(\cos u, \sin u, 0)$ punta verso l'esterno. $\mathbf{x}_{uu} = (-r\cos u, -r\sin u, 0)$ e $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$ danno $e = -r$, $f = g = 0$. Per l'@eq:gcv-formulas, $K = 0$ e $H = -r/(2r^2) = -1/(2r)$.
2. Sia $D = \sqrt{a^2\sin^2 u + b^2\cos^2 u}$. Allora $\mathbf{x}_u \times \mathbf{x}_v = (b\cos u, a\sin u, 0)$ ha lunghezza $D$, $E = D^2$, $F = 0$, $G = 1$, e $e = \langle (-a\cos u, -b\sin u, 0), \mathbf{N} \rangle = -ab/D$, $f = g = 0$. Quindi $K = 0$ e $H = e/(2E) = -ab/(2D^3)$. L'ellisse $(a\cos u, b\sin u)$ ha curvatura $ab/D^3$, quindi $H$ è meno la metà della curvatura della sezione trasversale, come nel caso della circonferenza.
:::

::: solution exr:gcv-catenoid-helicoid
1. $\mathbf{x}_u \times \mathbf{x}_v = \cosh v\,(\cos u, \sin u, -\sinh v)$, quindi $\mathbf{N} = (\cos u, \sin u, -\sinh v)/\cosh v$. Con $\mathbf{x}_{uu} = (-\cosh v\cos u, -\cosh v\sin u, 0)$, $\mathbf{x}_{uv} = (-\sinh v\sin u, \sinh v\cos u, 0)$ e $\mathbf{x}_{vv} = (\cosh v\cos u, \cosh v\sin u, 0)$ otteniamo $e = -1$, $f = 0$, $g = 1$. Con $E = G = \cosh^2 v$ e $F = 0$, l'@eq:gcv-formulas dà $K = -1/\cosh^4 v$ e $H = (-\cosh^2 v + \cosh^2 v)/(2\cosh^4 v) = 0$.
2. $\mathbf{y}_u = (-w\sin u, w\cos u, 1)$ e $\mathbf{y}_w = (\cos u, \sin u, 0)$ danno $E = 1 + w^2$, $F = 0$, $G = 1$ e $\mathbf{y}_u \times \mathbf{y}_w = (-\sin u, \cos u, -w)$. Allora $e = 0$, $f = 1/\sqrt{1 + w^2}$ e $g = 0$. Quindi $K = -f^2/(EG) = -1/(1 + w^2)^2$ e $H = (eG - 2fF + gE)/(2EG) = 0$.
3. Per $w = \sinh v$, $1 + w^2 = \cosh^2 v$, quindi l'elicoide ha $K = -1/\cosh^4 v$ in $\mathbf{y}(u, \sinh v)$, il valore del catenoide in $\mathbf{x}(u, v)$. Le due superfici sono localmente isometriche per la @prop:ffm-helicoid-catenoid, ma il catenoide è una superficie di rotazione e l'elicoide è rigata. Il Capitolo 7 dimostra che un'isometria locale conserva $K$.
:::

::: solution exr:gcv-level-set
1. Su $S$ vicino a $\mathbf{p}$, $F(x, y, h(x, y)) = c$. La derivata rispetto a $x$ è $F_x + F_zh_x = 0$, e $F_x = 0$ in $\mathbf{p}$, quindi $h_x = 0$; nello stesso modo $h_y = 0$. La derivata seconda rispetto a $x$ è $F_{xx} + 2F_{xz}h_x + F_{zz}h_x^2 + F_zh_{xx} = 0$, quindi $h_{xx} = -F_{xx}/F_z$ in $\mathbf{p}$. La derivata mista e quella rispetto a $y$ si trattano nello stesso modo.
2. Per la @prop:gcv-graph nel punto critico, $K = h_{xx}h_{yy} - h_{xy}^2 = (F_{xx}F_{yy} - F_{xy}^2)/F_z^2$. Il secondo membro della formula è $F_z^2$ volte l'elemento $(3, 3)$ dell'aggiunta, che è $F_{xx}F_{yy} - F_{xy}^2$, diviso per $F_z^4$. Quindi i due membri sono uguali. Sia $G(\mathbf{y}) = F(Q\mathbf{y})$ per una rotazione $Q$. Allora $\nabla G = Q^{\mathsf T}\nabla F$ e $D^2G = Q^{\mathsf T}(D^2F)Q$, e $\operatorname{adj}(Q^{\mathsf T}D^2F\,Q) = Q^{\mathsf T}(\operatorname{adj}D^2F)\,Q$ poiché $\operatorname{adj}Q = Q^{-1} = Q^{\mathsf T}$. Quindi il numeratore e $\lVert \nabla F \rVert$ non cambiano, e $K$ è una proprietà di $S$. Quindi la formula vale con assi qualsiasi.
3. $\nabla F = 2(x/a^2, y/b^2, z/c^2)$ e $D^2F = \operatorname{diag}(2/a^2, 2/b^2, 2/c^2)$, con aggiunta $4\operatorname{diag}(1/(b^2c^2), 1/(a^2c^2), 1/(a^2b^2))$. Il numeratore è $\frac{16}{a^2b^2c^2}\big(\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2}\big) = \frac{16}{a^2b^2c^2}$ su $S$, e il denominatore è $16\big(x^2/a^4 + y^2/b^4 + z^2/c^4\big)^2$.
:::

::: solution exr:gcv-torus-regions
1. $K = c/(R(A + Rc))$ con $c = \cos v$, e $\frac{d}{dc}\frac{c}{A + Rc} = \frac{A}{(A + Rc)^2} > 0$. Quindi $K$ è massima in $v = 0$, l'equatore esterno, con $K = 1/(R(A + R))$, e minima in $v = \pi$, l'equatore interno, con $K = -1/(R(A - R))$.
2. Per l'@eq:gcv-torus, $H = 0$ quando $\cos v = -A/(2R)$. Questa equazione ha una soluzione esattamente quando $A/(2R) \le 1$. Allora i punti sono le due circonferenze $v = \pm\arccos(-A/(2R))$ sulla metà interna, che diventano un'unica circonferenza, l'equatore interno, quando $A = 2R$.
3. $\int_0^{2\pi}\!\int_0^{\pi/2}\cos v\,dv\,du = 2\pi$, per la dimostrazione della @prop:gcv-torus-total.
:::

::: solution exr:gcv-revolution-flat
1. $K = 0$ significa $\varphi'' = 0$, quindi $\varphi(v) = \alpha v + \beta$ con $\lvert\alpha\rvert \le 1$, e $\psi' = \pm\sqrt{1 - \alpha^2}$ è costante. Se $\alpha = 0$, $\varphi$ è costante e la superficie è un cilindro. Se $\lvert\alpha\rvert = 1$, $\psi$ è costante e la superficie è un pezzo di piano $z = \psi$. Altrimenti il meridiano è un segmento di una retta che incontra l'asse con un angolo in $(0, \pi/2)$, e la superficie è un pezzo di cono.
2. Con $\varphi'' = \psi'' = 0$, l'@eq:gcv-revolution dà $H = -\psi'/(2\varphi)$, e $\psi' \ne 0$ su un cono.
3. $\varphi' = \alpha$ in tutti e due gli estremi, quindi $-2\pi(\alpha - \alpha) = 0$.
:::

::: solution exr:gcv-polyhedron-corners
1. Tre quadrati si incontrano in un vertice di un cubo, quindi $D = 2\pi - 3\pi/2 = \pi/2$. Tre triangoli equilateri si incontrano in un vertice di un tetraedro, quindi $D = 2\pi - \pi = \pi$.
2. Ogni vertice del prisma ha un triangolo e due quadrati, quindi $D = 2\pi - \pi/3 - \pi = 2\pi/3$.
3. $8 \cdot \pi/2 = 4 \cdot \pi = 6 \cdot 2\pi/3 = 4\pi$. Il Capitolo 10 dimostra che la somma è $4\pi$ per ogni poliedro convesso.
:::

::: solution exr:gcv-area-ratio-proof
1. La matrice $M^{-1}B$, con $B$ dell'@eq:gmap-matrix, abbia colonne $(a, c)$ e $(b, d)$, così $W\mathbf{x}_u = a\mathbf{x}_u + c\mathbf{x}_v$ e $W\mathbf{x}_v = b\mathbf{x}_u + d\mathbf{x}_v$. Allora $\mathbf{N}_u \times \mathbf{N}_v = (a\mathbf{x}_u + c\mathbf{x}_v) \times (b\mathbf{x}_u + d\mathbf{x}_v) = (ad - bc)\,\mathbf{x}_u \times \mathbf{x}_v$, e $ad - bc = \det W = K$.
2. La normale unitaria di $S^2$ in $\mathbf{N}$ è $\mathbf{N}$. Quindi per la parte 1 l'area con segno di $\mathbf{N}(R_n)$ è $\iint_{Q_n} \langle \mathbf{N}_u \times \mathbf{N}_v, \mathbf{N} \rangle\,du\,dv = \iint_{Q_n} K\sqrt{EG - F^2}\,du\,dv$, quando $\mathbf{N}$ è iniettiva su $R_n$. Il rapporto con $\iint_{Q_n}\sqrt{EG - F^2}\,du\,dv$ sta tra il valore minimo e il valore massimo di $K$ su $R_n$, e tutti e due tendono a $K(\mathbf{p})$ per continuità.
3. $\lVert \mathbf{N}_u \times \mathbf{N}_v \rVert = \lvert K \rvert\sqrt{EG - F^2}$, quindi il quoziente sta tra $0$ e il valore massimo di $\lvert K \rvert$ su $R_n$, che tende a $\lvert K(\mathbf{p}) \rvert = 0$. L'integrale è almeno l'area di $\mathbf{N}(R_n)$, quindi quest'area divisa per $A(R_n)$ tende a $0$.
:::

::: solution exr:gcv-local-shape-proof
1. $f_u = \langle \mathbf{x}_u, \mathbf{N}(\mathbf{p}) \rangle$ e $f_v = \langle \mathbf{x}_v, \mathbf{N}(\mathbf{p}) \rangle$ sono $0$ in $(u_0, v_0)$. Le derivate seconde sono $\langle \mathbf{x}_{uu}, \mathbf{N}(\mathbf{p}) \rangle$ e così via, che in $(u_0, v_0)$ valgono $e$, $f$ e $g$.
2. $\det B = \det M \det(M^{-1}B) = (EG - F^2)\,K(\mathbf{p})$. Se $K(\mathbf{p}) > 0$, allora $eg > f^2 \ge 0$, quindi $B$ è definita, positiva quando $e > 0$ e negativa quando $e < 0$. Gli autovalori di $M^{-1}B$ sono quelli di $M^{-1/2}BM^{-1/2}$, che è definita con lo stesso segno di $B$. Quindi $2H = k_1 + k_2$ ha il segno di $e$.
3. Se $K(\mathbf{p}) > 0$ e $H(\mathbf{p}) > 0$, $f$ ha un minimo locale stretto per il @thm:second-derivative-test-rn. Quindi vicino a $(u_0, v_0)$, $f > 0$ tranne in $(u_0, v_0)$, e questi punti stanno dal lato di $P$ verso cui punta $\mathbf{N}(\mathbf{p})$. La carta manda un intorno di $(u_0, v_0)$ in un intorno di $\mathbf{p}$ in $S$. Il caso $H(\mathbf{p}) < 0$ è analogo, con un massimo. Se $K(\mathbf{p}) < 0$, $\det B < 0$, quindi $(u_0, v_0)$ è un punto di sella di $f$, e lì vicino $f$ assume tutti e due i segni.
:::

::: solution exr:gcv-total-at-least
1. Il differenziale di $\mathbf{N}$ in $\mathbf{p}$ è $-W_{\mathbf{p}}$, con determinante $K(\mathbf{p}) \ne 0$. Per il teorema della funzione inversa in carte, @thm:rsf-inverse-function, $\mathbf{N}$ è un diffeomorfismo vicino a $\mathbf{p}$.
2. Per la parte 1 ogni punto di $\mathbf{N}(S)$ ha un intorno in $\mathbf{N}(S)$, quindi $\mathbf{N}(S)$ è aperto. È l'immagine continua di un insieme compatto, quindi è compatto e chiuso. Poiché $S^2$ è connesso e $\mathbf{N}(S)$ non è vuoto, $\mathbf{N}(S) = S^2$.
3. Ogni punto ha un intorno su cui $\mathbf{N}$ è iniettiva e, per compattezza, un numero finito di questi intorni copre $S$. Tagliamo $S$ lungo delle curve in pezzi $R_1, \ldots, R_m$, ognuno contenuto in uno di questi intorni. Per il @thm:change-of-variables e la parte 1 dell'@exr:gcv-area-ratio-proof, $\iint_{R_k} K\,dA$ è l'area di $\mathbf{N}(R_k)$. Gli insiemi $\mathbf{N}(R_k)$ coprono $S^2$, quindi la somma delle loro aree è almeno $4\pi$.
4. Per la @prop:gcv-graph, $K = 4/(1 + 4x^2 + 4y^2)^2 > 0$. La normale $(-2x, -2y, 1)/w$ determina $(x, y)$, quindi $\mathbf{N}$ è iniettiva e la sua immagine è l'emisfero superiore aperto di $S^2$. Quindi la curvatura totale è $2\pi$. Qui la parte 2 non vale: il paraboloide non è compatto e la sua immagine di Gauss non è chiusa.
:::

::: solution exr:gcv-steiner-polyhedron
1. Ogni punto $\mathbf{q}$ di $P_t$ esterno a $P$ ha un unico punto più vicino $\mathbf{q}'$ in $P$, poiché $P$ è convesso. Se $\mathbf{q}'$ è interno a una faccia, $\mathbf{q}$ appartiene al prisma su quella faccia. Se $\mathbf{q}'$ è interno a uno spigolo, $\mathbf{q} - \mathbf{q}'$ è ortogonale allo spigolo e sta tra le normali delle due facce, quindi $\mathbf{q}$ appartiene al cuneo. Se $\mathbf{q}'$ è un vertice, $\mathbf{q}$ appartiene alla palla di raggio $t$ centrata nel vertice, dentro il cono delle direzioni che formano un angolo ottuso o retto con tutti gli spigoli uscenti dal vertice.
2. Le normali delle due facce in $e$ formano l'angolo $\pi - \beta_e$. Il cuneo è la parte del cilindro di raggio $t$ e lunghezza $\ell_e$ tra le due normali, di volume $\frac{\pi - \beta_e}{2\pi}\,\pi t^2\ell_e$.
3. A meno di un insieme di volume $0$, ogni direzione $\mathbf{d}$ appartiene al cono della parte 1 di esattamente un vertice. È il vertice in cui la funzione $\langle \mathbf{x}, \mathbf{d} \rangle$ su $P$ raggiunge il suo valore massimo. Così i pezzi dei vertici, traslati in un unico centro, riempiono una palla di raggio $t$ di volume $\frac{4\pi}{3}t^3$. La somma dei volumi di $P$, dei prismi, dei cunei e dei pezzi dei vertici dà la formula.
4. Il cubo unitario ha $V = 1$, $A = 6$ e dodici spigoli di lunghezza $1$ con $\beta_e = \pi/2$. Quindi $\operatorname{vol}(P_t) = 1 + 6t + 3\pi t^2 + \frac{4\pi}{3}t^3$. Nell'@eq:gcv-steiner-volume il coefficiente $-\iint H\,dA$ di $t^2$ diventa $\frac12\sum_e\ell_e(\pi - \beta_e)$: la curvatura media di un poliedro si concentra sui suoi spigoli. La curvatura totale $4\pi$ si concentra nei suoi vertici, e il contributo di ogni vertice è l'area $D_i$ del suo pezzo di sfera unitaria.
:::

::: solution exr:gcv-gauss1827
1. Con $t = h_x$, $u = h_y$, $T = h_{xx}$, $U = h_{xy}$, $V = h_{yy}$, l'@eq:gcv-graph dà $K = (TV - U^2)/(1 + t^2 + u^2)^2$, che è la $k$ di Gauss.
2. Una posizione simile significa che $\mathbf{N}$ conserva l'orientazione di una piccola figura, mentre una posizione inversa lo inverte. Per il @lem:gcv-normal-cross, $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$, quindi l'orientazione è conservata dove $K > 0$ e invertita dove $K < 0$. Se si sostituisce $\mathbf{N}$ con $-\mathbf{N}$, la figura immagine va nella figura antipodale, e $(-\mathbf{N})_u \times (-\mathbf{N})_v = \mathbf{N}_u \times \mathbf{N}_v$. L'orientazione dell'immagine e quello della superficie cambiano insieme, quindi il segno è lo stesso.
3. Nell'origine $t = u = U = 0$. La sezione con il piano $xz$ è la curva $z = \frac12 Tx^2 + \cdots$, con curvatura $T$ in $x = 0$ e raggio $1/T$; il piano $yz$ dà $V$ e $1/V$. Poiché $U = 0$ e $M = I$ nell'origine, $B = \operatorname{diag}(T, V)$ è la matrice di $W$, quindi $T$ e $V$ sono le curvature principali e $k = TV$.
:::

::: solution exr:gcv-steiner1840
1. Con $k_i = -1/r_i$, $(1 + h/r)(1 + h/r_1) = (1 - hk_1)(1 - hk_2) = 1 - 2Hh + Kh^2$, il fattore dell'@eq:gcv-parallel-area alla distanza $h$.
2. Il cubo ha dodici spigoli di lunghezza $1$ con angolo esterno $\pi/2$, quindi $k = 6\pi$. I suoi otto vertici hanno angoli solidi polari $4\pi/8 = \pi/2$, quindi $e = 4\pi$, e $B = 6 + 6\pi h + 4\pi h^2$. Questa è la derivata di $1 + 6h + 3\pi h^2 + \frac{4\pi}{3}h^3$, il volume dell'@exr:gcv-steiner-polyhedron.
3. $H = 0$ dà $A(S^h) = A(S) + h^2\iint K\,dA$ per l'@eq:gcv-steiner-area, mentre le superfici parallele sono regolari. Poiché $K = -k_1^2 \le 0$, vale $A(S^h) \le A(S)$, quindi $S$ ha l'area massima tra le sue superfici parallele. La formula è pari in $h$, quindi le aree a $h$ e $-h$ sono uguali.
:::

::: solution exr:gcv-meyer2003
1. Sia $O$ il centro della circonferenza circoscritta, interno al triangolo poiché nessun angolo è ottuso. La cella di Voronoi di $P$ è il quadrilatero con vertici $P$, il punto medio di $PQ$, $O$ e il punto medio di $PR$. L'angolo $POQ$ è $2\angle R$, quindi $O$ ha distanza $\frac12\lVert PQ \rVert\cot\angle R$ da $PQ$, e il triangolo $P$, punto medio, $O$ ha area $\frac18\lVert PQ \rVert^2\cot\angle R$. Le celle dei tre vertici riempiono il triangolo, e la somma delle loro aree è $\frac14(a^2\cot\alpha + b^2\cot\beta + c^2\cot\gamma)$. Per il teorema del coseno, $\cot\alpha = (b^2 + c^2 - a^2)/(4\,\mathrm{area})$, e la formula di Erone $16\,\mathrm{area}^2 = 2(a^2b^2 + b^2c^2 + c^2a^2) - a^4 - b^4 - c^4$ dà l'identità.
2. Con il lato $s$ e $\cot\frac\pi3 = 1/\sqrt3$, la cella ha area $\frac18 \cdot 2s^2/\sqrt3 = s^2/(4\sqrt3)$. Il triangolo ha area $\sqrt3 s^2/4 = 3s^2/(4\sqrt3)$.
3. Cinque triangoli si incontrano in un vertice, quindi $D_i = 2\pi - 5\pi/3 = \pi/3 \approx 1.0472$. Lo spigolo è $4/\sqrt{10 + 2\sqrt5} \approx 1.05146$, quindi una faccia ha area $0.47873$ e $A_i = 5 \cdot 0.47873/3 \approx 0.79788$. Allora $D_i/A_i \approx 1.3125$, circa il $31\%$ in più di $K = 1$, perché le $20$ facce piane hanno area minore della sfera. La somma è $12 \cdot \pi/3 = 4\pi$, esattamente come per la sfera.
:::

::: solution exr:gcv-torus-mesh-compute
1. La tabella della @sec:gcv-discrete riappare, con errori che diminuiscono di un fattore vicino a $4$ quando $n$ raddoppia. Su ogni maglia l'errore massimo in $K$ sta sull'equatore interno $v = \pi$, dove $\lvert K \rvert$ è massimo.
2. I vertici con quattro triangoli hanno l'errore massimo $0.521$ per $n = 32$, $64$ e $128$. I vertici con otto triangoli hanno $0.28$, $0.265$ e $0.262$. Nessuno dei due tende a $0$.
3. Gli errori massimi sono $0.0171$, $0.00441$ e $0.00111$, gli stessi della maglia regolare. Le somme $D_i + D_j$ e $A_i + A_j$ sono parti della curvatura totale e dell'area di una piccola regione. La maglia alternata assegna troppa curvatura della regione a un tipo di vertice e troppo poca all'altro, ma non ne perde nessuna. Perciò la curvatura discreta è corretta in media e sbagliata nei singoli vertici, e il totale sul toro resta $0$ su tutte le maglie.
:::

::: solution exr:gcv-lean
Sviluppa il determinante della matrice $2 \times 2$ con elementi $1 - ta$, $-tb$, $-tc$, $1 - td$ e confronta con $1 - t(a + d) + t^2(ad - bc)$. Per la seconda parte, $(H + s)(H - s) = H^2 - s^2$ e $s^2 = H^2 - K$ per `Real.sq_sqrt`, poiché $H^2 - K \ge 0$.

```lean
example (a b c d t H K : ℝ) (hK : K ≤ H ^ 2) :
    Matrix.det (1 - t • !![a, b; c, d])
        = 1 - t * Matrix.trace !![a, b; c, d] + t ^ 2 * Matrix.det !![a, b; c, d] ∧
      (H + Real.sqrt (H ^ 2 - K)) * (H - Real.sqrt (H ^ 2 - K)) = K := by
  constructor
  · rw [Matrix.det_fin_two, Matrix.trace_fin_two, Matrix.det_fin_two_of]
    simp
    ring
  · have h := Real.sq_sqrt (sub_nonneg.mpr hK)
    linear_combination (-1 : ℝ) * h
```
:::
