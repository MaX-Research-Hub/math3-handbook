---
title: Soluzioni
source: content/N2-multivariable-calculus/06-higher-derivatives/solutions.md
source_hash: "c85fb8ce"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hder-hessian
1. Tutte le derivate parziali seconde di $e^x \sin y$ sono $\pm e^x \sin y$ oppure $\pm e^x \cos y$: $f_{xx} = e^x \sin y$, $f_{xy} = f_{yx} = e^x \cos y$ e $f_{yy} = -e^x \sin y$. In $(0, \pi/2)$ si ottiene
$$ H_f(0, \pi/2) = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix} . $$
2. $f_x = 2xy^3$ e $f_{xy} = 6xy^2$. Nell'altro ordine, $f_y = 3x^2 y^2$ e $f_{yx} = 6xy^2$. Coincidono.
:::

::: answer chk:hder-schwarz
1. $S(h, k) = hk - 0 - 0 + 0 = hk$, quindi $S(h, k) / (hk) = 1$ per ogni $h, k \ne 0$. È il valore $f_{xy} = f_{yx} = 1$.
2. Sia $y \ne 0$. Allora $\dfrac{f(h, y) - f(0, y)}{h} = \dfrac{y(h^2 - y^2)}{h^2 + y^2}$, che tende a $\dfrac{y \cdot (-y^2)}{y^2} = -y$ quando $h \to 0$. Per $y = 0$ sappiamo che $f_x(0, 0) = 0 = -0$.
:::

::: answer chk:hder-classes
1. No. Per $y \ne 0$ il rapporto $\big(f(h, y) - f(0, y)\big) / h = |h| y / h$ vale $y$ per $h > 0$ e $-y$ per $h < 0$, quindi $f_x(0, y)$ non esiste. Sul semipiano $x > 0$ si ha $f(x, y) = xy$, un polinomio, quindi $f$ è di classe $C^\infty$ lì.
2. Per la @prop:hder-order-free conta solo il numero di derivate in $x$ e in $y$. Quindi ce ne sono quattro: $f_{xxx}$, $f_{xxy}$, $f_{xyy}$ e $f_{yyy}$.
:::

::: answer chk:hder-taylor
1. Nell'origine $f = 0$, $f_x = \cos(x + 2y) = 1$, $f_y = 2$ e tutte le derivate parziali seconde contengono $\sin 0 = 0$. Quindi $T_2(x, y) = x + 2y$.
2. $\varphi(t) = (1 + t)^2 (1 + 2t) = 1 + 4t + 5t^2 + 2t^3$, quindi $\varphi''(0) = 10$. D'altra parte, $f_{xx} = 2y$, $f_{xy} = 2x$ e $f_{yy} = 0$, quindi in $(1, 1)$ si ottiene $\mathbf{h}^{\mathsf T} H_f \mathbf{h} = 2 \cdot 1^2 + 2 \cdot 2 \cdot 1 \cdot 2 + 0 = 10$.
:::

::: answer chk:hder-multi-index
1. I sei multi-indici sono $(2, 0, 0)$, $(0, 2, 0)$ e $(0, 0, 2)$, con il fattoriale 2, e $(1, 1, 0)$, $(1, 0, 1)$ e $(0, 1, 1)$, con il fattoriale 1. Il conteggio coincide con $\binom{2 + 3 - 1}{3 - 1} = 6$.
2. Il termine con $\alpha = (2, 2)$ è $\dfrac{\partial^{(2, 2)} f(\mathbf{a})}{2! \, 2!} \, h^2 k^2$, quindi il coefficiente è $\tfrac14 f_{xxyy}(\mathbf{a})$.
:::

::: answer chk:hder-laplacian
1. $\Delta(x^3 - 3xy^2) = 6x - 6x = 0$ e $\Delta(e^y \sin x) = -e^y \sin x + e^y \sin x = 0$, quindi queste due sono armoniche. $\Delta(x^3 + y^3) = 6x + 6y$, quindi la seconda non è armonica.
2. Per $u = v(r)$ il termine $v_{\theta\theta}$ è nullo, quindi $u$ è armonica se e solo se $v'' + v'/r = 0$, cioè $(r v')' = 0$. Dunque $r v'(r) = c$ e $v(r) = c \ln r + d$ per costanti $c$ e $d$.
:::

## Esercizi

::: solution exr:hder-hessian-practice
1. $f_x = 2xy$ e $f_y = x^2 + 3y^2$, quindi $f_{xx} = 2y$, $f_{xy} = 2x$ e $f_{yy} = 6y$. In $(1, 1)$, $H_f = \begin{bmatrix} 2 & 2 \\ 2 & 6 \end{bmatrix}$.
2. $f_x = y \cos(xy)$ e $f_y = x \cos(xy)$. Allora $f_{xx} = -y^2 \sin(xy)$, $f_{xy} = \cos(xy) - xy \sin(xy)$ e $f_{yy} = -x^2 \sin(xy)$. Nell'origine, $H_f = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, la matrice hessiana di $xy$.
3. $\nabla f = (y + z, \ x + z, \ x + y)$, quindi $H_f = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$ in ogni punto. La funzione è una forma quadratica, come nell'@ex:hder-quadratic-hessian.
:::

::: solution exr:hder-mixed-practice
1. $f_x = (1 + xy) e^{xy}$, quindi $f_{xy} = x e^{xy} + (1 + xy) x e^{xy} = (2x + x^2 y) e^{xy}$. Nell'altro ordine, $f_y = x^2 e^{xy}$, quindi $f_{yx} = 2x e^{xy} + x^2 y e^{xy}$, la stessa funzione.
2. $f_{xx} = 6xy^4$ dà $f_{xxy} = 24xy^3$. $f_{xy} = 12x^2 y^3$ dà $f_{xyx} = 24xy^3$. $f_{yx} = 12x^2 y^3$ dà $f_{yxx} = 24xy^3$. La funzione è un polinomio, quindi è di classe $C^\infty$, e la @prop:hder-order-free dice che l'ordine delle derivate non conta.
:::

::: solution exr:hder-taylor-practice
1. All'origine $f = 1$ e $\nabla f = \mathbf{0}$. Le derivate parziali seconde sono $f_{xx} = -\cos x \cos y = -1$, $f_{xy} = \sin x \sin y = 0$ e $f_{yy} = -1$. Quindi $T_2(x, y) = 1 - \tfrac12 (x^2 + y^2)$.
2. Con $w = 1 + x + 2y$ si ha $f_x = 1/w$, $f_y = 2/w$, $f_{xx} = -1/w^2$, $f_{xy} = -2/w^2$ e $f_{yy} = -4/w^2$. All'origine $w = 1$, dunque
$$ T_2(x, y) = x + 2y - \tfrac12 (x^2 + 4xy + 4y^2) = x + 2y - \tfrac12 (x + 2y)^2 . $$
Questo è il polinomio $t - t^2/2$ di $\ln(1 + t)$ con $t = x + 2y$.
3. In $(1, 1)$: $f = 1$, $f_x = 1/y = 1$, $f_y = -x/y^2 = -1$, $f_{xx} = 0$, $f_{xy} = -1/y^2 = -1$ e $f_{yy} = 2x/y^3 = 2$. Quindi
$$ T_2 = 1 + h - k + \tfrac12 (0 \cdot h^2 - 2hk + 2k^2) = 1 + h - k - hk + k^2 . $$
Il prodotto $(1 + h)(1 - k + k^2) = 1 + h - k - hk + k^2 + hk^2$ coincide fino al termine $hk^2$ di ordine tre.
:::

::: solution exr:hder-multi-index-practice
1. $|\alpha| = 3$, $\alpha! = 2! \, 0! \, 1! = 2$ e $\mathbf{h}^\alpha = 1^2 \cdot 2^0 \cdot 3^1 = 3$. Due derivate in $x$ e una in $z$ danno $\partial^\alpha f = \partial_z (6xyz^2) = 12xyz$.
2. Sono $\binom{3 + 3 - 1}{3 - 1} = 10$: $(3, 0, 0)$, $(0, 3, 0)$, $(0, 0, 3)$, $(2, 1, 0)$, $(2, 0, 1)$, $(1, 2, 0)$, $(0, 2, 1)$, $(1, 0, 2)$, $(0, 1, 2)$ e $(1, 1, 1)$.
3. Per $m = 2$, si ha $m!/\alpha! = 1$ quando $\alpha$ ha una componente pari a 2, e $m!/\alpha! = 2$ quando $\alpha$ ha due componenti pari a 1. Quindi $(h_1 + h_2 + h_3)^2 = h_1^2 + h_2^2 + h_3^2 + 2h_1 h_2 + 2h_1 h_3 + 2h_2 h_3$.
:::

::: solution exr:hder-laplacian-practice
1. $\Delta = 2 + 2 + 2 = 6$. Non è armonica.
2. $f_{xx} = 12x^2 - 12y^2$ e $f_{yy} = -12x^2 + 12y^2$, quindi $\Delta f = 0$ e $f$ è armonica.
3. $f_{xx} = a^2 f$ e $f_{yy} = -b^2 f$, quindi $\Delta f = (a^2 - b^2) e^{ax} \sin(by)$. La funzione è armonica se e solo se $a^2 = b^2$ oppure $b = 0$ (in tal caso $f = 0$).
:::

::: solution exr:hder-second-counterexample
1. Per $(x, y) \ne (0, 0)$ la regola del quoziente dà
$$ \begin{gathered} f_x = \frac{3x^2 y (x^2 + y^2) - x^3 y \cdot 2x}{(x^2 + y^2)^2} = \frac{x^2 y (x^2 + 3y^2)}{(x^2 + y^2)^2} , \\[6pt] f_y = \frac{x^3 (x^2 + y^2) - x^3 y \cdot 2y}{(x^2 + y^2)^2} = \frac{x^3 (x^2 - y^2)}{(x^2 + y^2)^2} . \end{gathered} $$
Nell'origine $f(x, 0) = 0$ e $f(0, y) = 0$, quindi $f_x(0, 0) = f_y(0, 0) = 0$.
2. Sia $r^2 = x^2 + y^2$. Poiché $x^2 \le r^2$ e $x^2 + 3y^2 \le 3r^2$, si ottiene $|f_x| \le |y| \cdot r^2 \cdot 3r^2 / r^4 = 3|y|$. Poiché $|x^2 - y^2| \le r^2$ e $x^2 \le r^2$, si ottiene $|f_y| \le |x| \cdot x^2 \cdot r^2 / r^4 \le |x|$. Lontano dall'origine $f_x$ e $f_y$ sono quozienti di funzioni continue. Nell'origine le limitazioni danno $f_x \to 0$ e $f_y \to 0$, i valori in quell'origine. Quindi $f$ è di classe $C^1$.
3. La formula di $f_x$ ha il fattore $x^2$, quindi $f_x(0, y) = 0$ per ogni $y$, e $f_{xy}(0, 0) = 0$. Per $x \ne 0$, $f_y(x, 0) = x^5 / x^4 = x$, e $f_y(0, 0) = 0$, quindi $f_y(x, 0) = x$ per ogni $x$ e $f_{yx}(0, 0) = 1$. Per il @thm:schwarz, le derivate parziali miste non possono essere entrambe continue nell'origine.
:::

::: solution exr:hder-harmonic-examples
1. Per la regola della catena si ha $\partial_i u = g'(r) \, x_i / r$, poiché $\partial_i r = x_i / r$. Ancora per la regola del prodotto e la regola della catena,
$$ \partial_i^2 u = g''(r) \frac{x_i^2}{r^2} + g'(r) \Big( \frac1r - \frac{x_i^2}{r^3} \Big) . $$
La somma su $i$ usa $\sum x_i^2 = r^2$ e dà $g''(r) + g'(r) (n - 1)/r$.
2. Per $n = 2$ e $g(r) = \ln r^2 = 2\ln r$: $g' = 2/r$ e $g'' = -2/r^2$, quindi $\Delta u = -2/r^2 + 2/r^2 = 0$. Per $n \ge 3$ e $g(r) = r^{2 - n}$: $g' = (2 - n) r^{1 - n}$ e $g'' = (2 - n)(1 - n) r^{-n}$, quindi $\Delta u = (2 - n) r^{-n} \big( (1 - n) + (n - 1) \big) = 0$.
3. $\partial_i (uv) = (\partial_i u) v + u \, \partial_i v$, e ancora una volta $\partial_i^2 (uv) = (\partial_i^2 u) v + 2 \, \partial_i u \, \partial_i v + u \, \partial_i^2 v$. La somma su $i$ dà la formula. Se $u$ e $v$ sono armoniche, $\Delta(uv) = 2 \nabla u \cdot \nabla v$, quindi $uv$ è armonica se e solo se $\nabla u \cdot \nabla v = 0$ in ogni punto. Per $x$ e $y$ i gradienti $(1, 0)$ e $(0, 1)$ sono ortogonali, e $xy$ è armonica. Per $x$ e $x$ si ottiene $\Delta(x^2) = 2 \cdot 1 = 2$.
:::

::: solution exr:hder-hessian-gradient
1. $f(\mathbf{x}) = \tfrac12 \sum_{i, j} a_{ij} x_i x_j + \sum_i b_i x_i$. La variabile $x_k$ compare nei termini con $i = k$ e nei termini con $j = k$, quindi
$$ \partial_k f = \tfrac12 \Big( \sum_j a_{kj} x_j + \sum_i a_{ik} x_i \Big) + b_k = \tfrac12 \big( (A + A^{\mathsf T}) \mathbf{x} \big)_k + b_k . $$
Questa è una funzione lineare di $\mathbf{x}$ più una costante, dunque $\partial_l \partial_k f = \tfrac12 (a_{kl} + a_{lk})$ e $H_f = \tfrac12 (A + A^{\mathsf T})$. Contiamo solo la parte simmetrica di $A$, perché $\mathbf{x}^{\mathsf T} A \mathbf{x} = \mathbf{x}^{\mathsf T} A^{\mathsf T} \mathbf{x}$.
2. Sia $r = \lVert \mathbf{x} \rVert$. Allora $\partial_i r = x_i / r$ e
$$ \partial_j \partial_i r = \frac{\delta_{ij}}{r} - \frac{x_i x_j}{r^3} = \frac1r (\delta_{ij} - u_i u_j) , $$
cioè l'elemento $(i, j)$ di $\frac1r (I - \mathbf{u}\mathbf{u}^{\mathsf T})$. Poiché $\mathbf{u}^{\mathsf T} \mathbf{u} = 1$ si ottiene $H_f \mathbf{u} = \frac1r (\mathbf{u} - \mathbf{u}) = \mathbf{0}$, e per $\mathbf{v} \perp \mathbf{u}$ si ottiene $H_f \mathbf{v} = \mathbf{v} / r$. Il cono è una retta lungo ogni raggio, quindi la derivata seconda nella direzione $\mathbf{u}$ è 0. Attraverso i raggi il cono si piega come una circonferenza di raggio $r$, e la derivata seconda è $1/r$.
:::

::: solution exr:hder-taylor-error
1. La funzione è di classe $C^\infty$. Per il @thm:taylor-higher-order-rn con $\mathbf{a} = \mathbf{0}$, $\mathbf{h} = (x, y)$ e $k = 2$,
$$ f(x, y) - T_2(x, y) = \sum_{|\alpha| = 3} \frac{\partial^\alpha f(\mathbf{c})}{\alpha!} \, \mathbf{h}^\alpha $$
per un punto $\mathbf{c}$ del segmento da $\mathbf{0}$ a $(x, y)$. Ogni derivata parziale di ordine 3 di $e^x \cos y$ è $\pm e^x \cos y$ oppure $\pm e^x \sin y$. La prima coordinata di $\mathbf{c}$ è al più $0.1$, quindi $|\partial^\alpha f(\mathbf{c})| \le e^{0.1}$. Allora l'@eq:hder-multinomial con $m = 3$ e i numeri $|x|$, $|y|$ dà
$$ |f(x, y) - T_2(x, y)| \le e^{0.1} \sum_{|\alpha| = 3} \frac{|x|^{\alpha_1} |y|^{\alpha_2}}{\alpha!} = \frac{e^{0.1}}{3!} (|x| + |y|)^3 . $$
2. Sul quadrato $|x| + |y| \le 0.2$, quindi la maggiorazione è $1.10517 \cdot 0.008 / 6 = 0.001474 \le 0.00148$. All'angolo, $f(0.1, 0.1) = 1.105171 \cdot 0.995004 = 1.099650$ e $T_2(0.1, 0.1) = 1.1$, quindi l'errore è $0.00035$. La maggiorazione è circa quattro volte troppo grande: assegna a tutti i termini di ordine tre lo stesso segno e la dimensione massima.
:::

::: solution exr:hder-stencil-error
1. $u(\pm h, 0) = u(0, \pm h) = h^4$ e $u(\mathbf{0}) = 0$, quindi il rapporto è $4h^4 / h^2 = 4h^2$. Poiché $\Delta u = 12x^2 + 12y^2$ è nullo nell'origine, l'errore è $4h^2$.
2. $u_{xxxx} = u_{yyyy} = 24$, quindi $M = 24$ e $M h^2 / 6 = 4h^2$. La limitazione è raggiunta per ogni $h$, quindi nessuna costante minore funziona per tutte le funzioni di classe $C^4$.
:::

::: solution exr:hder-taylor-unique
1. Scriviamo $P = \sum_{m = 0}^k P_m$, dove $P_m$ è la somma dei termini di $P$ di grado $m$. Allora $P(t\mathbf{v}) = \sum_m t^m P_m(\mathbf{v})$. Fissiamo $\mathbf{v} \ne \mathbf{0}$ e supponiamo che qualche $P_m(\mathbf{v}) \ne 0$. Sia $m_0 \le k$ il più piccolo di tali $m$. Allora $P(t\mathbf{v}) / t^{m_0} \to P_{m_0}(\mathbf{v}) \ne 0$ quando $t \to 0$. Ma
$$ \frac{|P(t\mathbf{v})|}{|t|^{m_0}} = \frac{|P(t\mathbf{v})|}{\lVert t\mathbf{v} \rVert^k} \, \lVert \mathbf{v} \rVert^k \, |t|^{k - m_0} \to 0 , $$
poiché il primo fattore tende a 0. Questa contraddizione dà $P_m(\mathbf{v}) = 0$ per ogni $m$, quindi $P(\mathbf{v}) = 0$ per ogni $\mathbf{v} \ne \mathbf{0}$, e anche $P(\mathbf{0}) = \lim P(t\mathbf{v}) = 0$. Dunque $P$ è la funzione nulla. I suoi coefficienti sono $\partial^\alpha P(\mathbf{0}) / \alpha! = 0$, quindi $P$ è il polinomio nullo.
2. Sia $T_k$ il polinomio di Taylor. Per l'@eq:hder-taylor-k-peano, $f(\mathbf{a} + \mathbf{h}) = T_k(\mathbf{h}) + o(\lVert \mathbf{h} \rVert^k)$. Sottraiamo: $P - T_k$ è un polinomio di grado al più $k$ ed è $o(\lVert \mathbf{h} \rVert^k)$. Per il punto 1, $P = T_k$.
3. Da N1, $e^x = p(x) + r_1(x)$ con $p(x) = 1 + x + x^2/2 + x^3/6$ e $r_1(x) = o(|x|^3)$, e $\sin y = q(y) + r_2(y)$ con $q(y) = y - y^3/6$ e $r_2(y) = o(|y|^3)$. Allora $e^x \sin y = pq + p r_2 + q r_1 + r_1 r_2$. Il prodotto $pq$ è $P(x, y) = y + xy + \tfrac12 x^2 y - \tfrac16 y^3$ più termini di grado da 4 a 6, che sono $O(\lVert \mathbf{h} \rVert^4)$. Poiché $p$ e $q$ sono limitate vicino a 0 e $|x|, |y| \le \lVert \mathbf{h} \rVert$, gli altri tre termini sono $o(\lVert \mathbf{h} \rVert^3)$. Quindi $e^x \sin y = P(x, y) + o(\lVert \mathbf{h} \rVert^3)$, e per il punto 2 il polinomio di Taylor di ordine 3 è $y + xy + \tfrac12 x^2 y - \tfrac16 y^3$.
4. Sia $\mathbf{a} = \mathbf{0}$ e $\mathbf{h} \in \mathbb{R}^n$. Il segmento $[\mathbf{0}, \mathbf{h}]$ sta in $\mathbb{R}^n$, quindi vale l'@eq:hder-taylor-k-lagrange. La sua ultima somma è 0, perché tutte le derivate parziali di ordine $k + 1$ si annullano. Quindi $f(\mathbf{h}) = \sum_{|\alpha| \le k} \partial^\alpha f(\mathbf{0}) \, \mathbf{h}^\alpha / \alpha!$ per ogni $\mathbf{h}$, un polinomio di grado al più $k$.
:::

::: solution exr:hder-mean-value-property
1. Il disco chiuso è un sottoinsieme compatto dell'insieme aperto $U$, quindi un disco chiuso leggermente più grande, di raggio $R' > R$, appartiene anch'esso a $U$. Sia $J = (-R', R')$, $\mathbf{e}(\theta) = (\cos\theta, \sin\theta)$ e $h(r, \theta) = u(\mathbf{a} + r\mathbf{e}(\theta))$. Qui $\mathbf{a} + r\mathbf{e}(\theta)$ sta nel disco chiuso di raggio $R'$ per $r \in J$. Per la regola della catena
$$ \dot h(r, \theta) = \nabla u(\mathbf{a} + r\mathbf{e}) \cdot \mathbf{e} , \qquad \ddot h(r, \theta) = \mathbf{e}^{\mathsf T} H_u(\mathbf{a} + r\mathbf{e}) \, \mathbf{e} , $$
dove il punto indica la derivata rispetto a $r$. Le derivate parziali di ordine 2 di $u$ sono continue sul disco compatto di raggio $R'$, quindi sono limitate lì, e $\ddot h$ è limitata su $J \times [0, 2\pi]$. Il @lem:tech-differentiate-under dà $m'(r) = \frac{1}{2\pi} \int_0^{2\pi} \dot h(r, \theta) \, d\theta$. Lo stesso lemma applicato a $\dot h$ al posto di $h$ richiede una limitazione della derivata terza rispetto a $r$. Si tratta di una somma di derivate parziali di ordine 3 di $u$ moltiplicate per prodotti di $\cos\theta$ e $\sin\theta$, ed è limitata nello stesso modo, poiché $u$ è di classe $C^3$. Quindi $m''(r) = \frac{1}{2\pi} \int_0^{2\pi} \ddot h(r, \theta) \, d\theta$.
2. In coordinate polari attorno a $\mathbf{a}$, $v(r, \theta) = h(r, \theta)$, quindi $v_r = \dot h$ e $v_{rr} = \ddot h$. La funzione $u(\mathbf{a} + \mathbf{x})$ ha laplaciano $\Delta u(\mathbf{a} + \mathbf{x}) = 0$, quindi l'@eq:hder-polar-laplacian dà $\ddot h + \dot h / r + v_{\theta\theta} / r^2 = 0$ per $0 < r < R'$. Integriamo rispetto a $\theta \in [0, 2\pi]$ e dividiamo per $2\pi$. L'ultimo termine dà $\big( v_\theta(r, 2\pi) - v_\theta(r, 0) \big) / (2\pi r^2) = 0$, poiché $v$ ha periodo $2\pi$ in $\theta$. Quindi $m'' + m'/r = 0$, cioè $(r m')' = r m'' + m' = 0$, e $r m'(r) = C$ su $(0, R')$ per il criterio della derivata nulla di N1.
3. Sia $G$ una limitazione superiore di $\lVert \nabla u \rVert$ sul disco di raggio $R$. Allora $|\dot h| \le G$ per la disuguaglianza di Cauchy-Schwarz, quindi $|m'(r)| \le G$, e $|C| = |r m'(r)| \le rG$ per ogni $r > 0$ sufficientemente piccolo. Quindi $C = 0$, $m' = 0$ su $(0, R')$, e $m$ è costante lì. La funzione $m$ è derivabile su $J$, quindi è continua in 0, e $m(0) = u(\mathbf{a})$. Dunque $m(r) = u(\mathbf{a})$ per $0 < r \le R$.
:::

::: solution exr:hder-mixed-zero
1. Fissiamo $x$. La funzione $y \mapsto f_x(x, y)$ ha derivata $f_{xy}(x, y) = 0$, quindi è costante: $f_x(x, y) = f_x(x, 0)$. Sia $F(x, y) = f(x, y) - f(x, 0)$. Allora $F_x(x, y) = f_x(x, y) - f_x(x, 0) = 0$, quindi per $y$ fisso la funzione $x \mapsto F(x, y)$ è costante, e $F(x, y) = F(0, y) = f(0, y) - f(0, 0)$. Dunque $f(x, y) = g(x) + h(y)$ con $g(x) = f(x, 0)$ e $h(y) = f(0, y) - f(0, 0)$.
2. L'applicazione $(\xi, \eta) \mapsto (x, t)$ è lineare, quindi $w$ è di classe $C^2$, e $\partial x / \partial \xi = \partial x / \partial \eta = \tfrac12$, $\partial t / \partial \xi = \tfrac{1}{2c}$, $\partial t / \partial \eta = -\tfrac{1}{2c}$. Per l'@eq:chain-classical, $w_\xi = \tfrac12 u_x + \tfrac{1}{2c} u_t$, e ancora una volta
$$ w_{\xi\eta} = \tfrac12 \big( \tfrac12 u_{xx} - \tfrac{1}{2c} u_{xt} \big) + \tfrac{1}{2c} \big( \tfrac12 u_{tx} - \tfrac{1}{2c} u_{tt} \big) = \frac{1}{4c^2} \big( c^2 u_{xx} - u_{tt} \big) = 0 , $$
dove la @prop:hessian-symmetric dà $u_{xt} = u_{tx}$. Per il punto 1, $w(\xi, \eta) = F(\xi) + G(\eta)$. L'applicazione inversa è $\xi = x + ct$, $\eta = x - ct$, quindi $u(x, t) = F(x + ct) + G(x - ct)$: due onde che si muovono a sinistra e a destra con velocità $c$.
:::

::: solution exr:hder-laplacian-rotation
1. Sia $A(\mathbf{x}) = Q\mathbf{x} + \mathbf{b}$, con $J_A = Q$. Per la regola della catena $\nabla v(\mathbf{x})^{\mathsf T} = \nabla u(A\mathbf{x})^{\mathsf T} Q$, quindi $\nabla v(\mathbf{x}) = Q^{\mathsf T} \nabla u(A\mathbf{x})$. Questa è l'applicazione $\nabla u \circ A$ seguita dall'applicazione lineare $Q^{\mathsf T}$. Per l'@eq:hder-hessian-jacobian e ancora per la regola della catena, $H_v(\mathbf{x}) = Q^{\mathsf T} J_{\nabla u}(A\mathbf{x}) \, Q = Q^{\mathsf T} H_u(A\mathbf{x}) \, Q$.
2. Il laplaciano è la traccia della matrice hessiana, e $\operatorname{tr}(XY) = \operatorname{tr}(YX)$. Quindi $\Delta v(\mathbf{x}) = \operatorname{tr}(Q^{\mathsf T} H_u Q) = \operatorname{tr}(H_u Q Q^{\mathsf T}) = \operatorname{tr} H_u(A\mathbf{x}) = \Delta u(A\mathbf{x})$.
3. Sia $Lu = u_{xx} + 2u_{yy}$, $u = x^2$, e sia $Q$ la rotazione di $\pi/2$, $Q(x, y) = (-y, x)$. Allora $v(x, y) = u(-y, x) = y^2$, e $Lv = 4$, mentre $(Lu) \circ Q = 2$.
:::

::: solution exr:hder-maximum-principle
1. $\Delta v = \Delta u + 2n\varepsilon = 2n\varepsilon > 0$ su $U$. L'insieme $\overline U$ è chiuso e limitato, quindi è compatto, e la funzione continua $v$ raggiunge il suo massimo su $\overline U$ in un punto $\mathbf{p}$. Se $\mathbf{p}$ appartenesse a $U$, sarebbe un massimo locale di $v$ in $U$, il che è escluso dalla @prop:hder-no-interior-max. Quindi $\mathbf{p} \in \overline U \setminus U$. Poiché $U$ è aperto, $\overline U \setminus U = \partial U$.
2. Per $\mathbf{x} \in \overline U$,
$$ u(\mathbf{x}) \le v(\mathbf{x}) \le v(\mathbf{p}) = u(\mathbf{p}) + \varepsilon \lVert \mathbf{p} \rVert^2 \le \max_{\partial U} u + \varepsilon \rho^2 . $$
Il massimo su $\partial U$ esiste, poiché $\partial U$ è chiuso e limitato e $u$ è continua. Facendo $\varepsilon \to 0$: $\max_{\overline U} u \le \max_{\partial U} u$. La disuguaglianza opposta vale perché $\partial U \subseteq \overline U$.
3. La funzione $-u$ è anch'essa armonica, quindi $\max_{\overline U} (-u) = \max_{\partial U} (-u)$, che è l'enunciato per il minimo.
4. La differenza $w$ delle due funzioni è continua su $\overline U$, armonica su $U$ e nulla su $\partial U$. Per i punti 2 e 3, il suo massimo e il suo minimo su $\overline U$ sono entrambi nulli, quindi $w = 0$.

Gauss dimostrò nel 1840 che il potenziale delle masse non ha né massimo né minimo in una regione priva di masse [@gauss1840]. Il ragionamento con $\varepsilon \lVert \mathbf{x} \rVert^2$ è la dimostrazione moderna standard, come in [@evans2010].
:::
