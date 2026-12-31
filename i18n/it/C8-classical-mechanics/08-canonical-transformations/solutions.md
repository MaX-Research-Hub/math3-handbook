---
title: Soluzioni
source: content/C8-classical-mechanics/08-canonical-transformations/solutions.md
source_hash: "f2156e39"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cano-opening
1. $d(aq + bp) \wedge d(cq + dp) = (ad - bc)\,dq \wedge dp$. Quindi l'applicazione è canonica esattamente quando $ad - bc = 1$.
2. poni $\bar{q} = q/p$. Allora $d\bar{q} \wedge d\bar{p} = \bigl( \frac1pdq - \frac{q}{p^2}dp \bigr) \wedge p\,dp = dq \wedge dp$. L'applicazione è iniettiva per $p > 0$, poiché $p = \sqrt{2\bar{p}}$ e $q = p\bar{q}$. Qui $H = \bar{p}$, quindi $\bar{q}' = 1$ e $\bar{p}' = 0$.
3. Il multiplo $\frac1cH \circ \Phi$. Sia $X$ il suo campo. Allora $\bar\omega(d\Phi X, d\Phi w) = c\,\omega(X, w) = d(H \circ \Phi)(w) = \bar\omega(X_H, d\Phi w)$. Poiché $d\Phi_z$ è un isomorfismo, $d\Phi X = X_H$. Per $z \mapsto 2z$ e $H = \frac12(q^2 + p^2)$ si ha $c = 4$ e $\frac14H \circ \Phi = H$, come nel @pit:cano-one-hamiltonian.
:::

::: answer chk:cano-poisson
1. $\{q, H\} = p/m$ e $\{p, H\} = -U'(q)$. Questi sono i membri destri delle equazioni di Hamilton: $q' = \{q, H\}$ e $p' = \{p, H\}$.
2. $\partial_q(qp)\,\partial_p(q^ap^b) - \partial_p(qp)\,\partial_q(q^ap^b) = p \cdot bq^ap^{b - 1} - q \cdot aq^{a - 1}p^b = (b - a)q^ap^b$.
3. $\{f, g\} = 0$, poiché nessuna derivata rispetto a $p$ compare. Per la regola 2, $\{f, p_ig\} = \{f, p_i\}g + p_i\{f, g\} = \frac{\partial f}{\partial q^i}g$.
:::

::: answer chk:cano-integrals
1. $\{p_1 + p_2, H\} = -\frac{\partial H}{\partial q^1} - \frac{\partial H}{\partial q^2} = -U' + U' = 0$.
2. Le equazioni sono $(q^i)' = p_i$ e $p_i' = -q^i$. Quindi $f' = -q^1p_2 - p_1q^2 + p_1q^2 + q^1p_2 = 0$ e $g' = p_1p_2 - q^1q^2 - p_2p_1 + q^2q^1 = 0$. Dall'@eq:cano-bracket-coordinates,
$$ \{f, g\} = q^2 \cdot (-q^2) - p_2 \cdot p_2 + q^1 \cdot q^1 - p_1 \cdot (-p_1) = \bigl( p_1^2 + (q^1)^2 \bigr) - \bigl( p_2^2 + (q^2)^2 \bigr) . $$
Questa è il doppio della differenza delle energie dei due oscillatori, ed è un integrale.
3. Per $\mathbf{M} \ne \mathbf{0}$, $\lvert\mathbf{A}\rvert^2 = k^2e^2 = k^2 + 2H\lvert\mathbf{M}\rvert^2/m$. Questo vale anche per $\mathbf{M} = \mathbf{0}$, dove $\mathbf{A} = -k\mathbf{q}/\lvert\mathbf{q}\rvert$. Moltiplica per $m/(-2H)$: $\lvert\mathbf{D}\rvert^2 = mk^2/(-2H) - \lvert\mathbf{M}\rvert^2$.
:::

::: answer chk:cano-tests
1. $\{q + p^2, p\} = 1$, quindi la prima applicazione è canonica. È una traslazione. $\{qp, p\} = p$ non è $1$ su tutto $p > 0$, quindi la seconda non lo è.
2. $h'(q) = 3q^2$, quindi $\hat{h}(q, p) = (q^3, p/(3q^2))$. Su $\mathbb{R}$ l'applicazione $h$ è una biiezione, ma $h'(0) = 0$. La sua inversa non è derivabile in $0$, quindi $h$ non è un diffeomorfismo.
3. Il generatore delle traslazioni è il campo costante $\mathbf{a}$, quindi $M_\xi = \mathbf{a} \cdot \mathbf{p}$. Il generatore delle dilatazioni è $\mathbf{q}$, quindi $M_\xi = \mathbf{q} \cdot \mathbf{p}$.
:::

::: answer chk:cano-darboux
1. Con $X = r$ prendi $Y = r\theta$: $dr \wedge d(r\theta) = r\,dr \wedge d\theta$. Con $Y = \theta$ prendi $X = \frac12r^2$. Tutte e due le applicazioni sono iniettive sull'insieme dato.
2. $X = x$ e $Y = y + \frac13y^3$.
3. La forma non è chiusa: $d\sigma = 2q^2\,dq^2 \wedge dq^1 \wedge dp_1$, e questa non è $0$ dove $q^2 \ne 0$. Una forma in coordinate canoniche è chiusa.
:::

::: answer chk:cano-integrators
1. $p_+ = p - hq$ e $q_+ = q + hp - h^2q$. Nell'ordine $(q, p)$ la matrice è $\begin{pmatrix} 1 - h^2 & h \\ -h & 1 \end{pmatrix}$ e il suo determinante è $1 - h^2 + h^2 = 1$.
2. Scrivi la funzione come $p^2 + q(q - hp)$. Vale $q_+ - hp_+ = q$. Quindi il nuovo valore è $p_+^2 + q_+q = p^2 - 2hpq + h^2q^2 + q^2 + hpq - h^2q^2 = p^2 - hpq + q^2$.
3. La forma quadratica $p^2 - hqp + q^2$ è definita positiva esattamente per $h < 2$. Allora i punti restano su un'ellisse per tutti i tempi. Per $h = 2$ la traccia della matrice è $-2$, la matrice non è $-I$ e i punti possono andare all'infinito con crescita lineare. Per $h > 2$ la traccia $2 - h^2$ è minore di $-2$. C'è un autovalore minore di $-1$ e la maggior parte dei punti va all'infinito in modo esponenziale.
:::

::: answer chk:cano-link-c1
1. Il quoziente è $1.44 \cdot 10^{-2}/(4.58 \cdot 10^{-4}) \approx 31$, vicino a $2^5$. Quindi l'errore di energia qui è dell'ordine di $th^5$. Questo è migliore rispetto alla stima generale $th^4$ per un metodo dell'ordine $4$.
2. Sul livello $\tilde{H}$ è costante e $p = 0$ all'inizio. Quindi $H(z_k) - H(z_0) = \frac{h}{2}p\sin q + O(h^2)$ su intervalli di tempo limitati. Al primo ordine è $0$ dove $p = 0$, nei due punti di inversione, e dove $q = 0$, in fondo.
:::

## Esercizi

::: solution exr:cano-quarter-turn
Con $Q^i = p_i$ e $P_i = -q^i$ ottieni $\sum dQ^i \wedge dP_i = -\sum dp_i \wedge dq^i = \sum dq^i \wedge dp_i$. Due volte dà $(q, p) \mapsto (-q, -p)$. La matrice dell'applicazione è $J$ e $J^2 = -I$.
:::

::: solution exr:cano-squares
$\frac{\partial q^2}{\partial q}\frac{\partial p^2}{\partial p} - \frac{\partial q^2}{\partial p}\frac{\partial p^2}{\partial q} = 2q \cdot 2p - 0 = 4qp$. Le regole danno lo stesso risultato: $\{q^2, p^2\} = 2q\{q, p^2\} = 2q \cdot 2p\{q, p\} = 4qp$.
:::

::: solution exr:cano-scaling
$\sum d(aq^i) \wedge d(bp_i) = ab\,\omega$. Quindi l'applicazione è canonica esattamente quando $ab = 1$. Con $a = c$ e $b = 1/c$ questo è verificato.
:::

::: solution exr:cano-bracket-rules
1. Per l'@eq:cano-bracket la parentesi è $\omega(X_f, X_g)$. Il campo $X_f$ dipende linearmente da $f$, poiché lo fa anche $df$ e $\omega$ è non degenere. Quindi la parentesi è bilineare. È antisimmetrica, come $\omega$.
2. $\{fg, h\} = d(fg)(X_h) = f\,dg(X_h) + g\,df(X_h) = f\{g, h\} + \{f, h\}g$. Per una costante $c$ si ha $dc = 0$, quindi $\{c, f\} = 0$ e $\{f, c\} = -\{c, f\} = 0$.
3. La regola della catena dà $d\bigl( F(f_1, \dots, f_k) \bigr) = \sum_j\frac{\partial F}{\partial x_j}(f_1, \dots, f_k)\,df_j$. Applica tutti e due i membri a $X_h$.
:::

::: solution exr:cano-angular
Per la @prop:triple-product, $\mathbf{a} \cdot \mathbf{M} = \mathbf{a} \cdot (\mathbf{q} \times \mathbf{p}) = \mathbf{p} \cdot (\mathbf{a} \times \mathbf{q}) = \mathbf{q} \cdot (\mathbf{p} \times \mathbf{a})$. Quindi il gradiente di $\mathbf{a} \cdot \mathbf{M}$ rispetto a $\mathbf{q}$ è $\mathbf{p} \times \mathbf{a}$, e rispetto a $\mathbf{p}$ è $\mathbf{a} \times \mathbf{q}$. Quindi
$$ \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{q}\} = -(\mathbf{a} \times \mathbf{q}) \cdot \mathbf{b} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{q} , \qquad \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{p}\} = (\mathbf{p} \times \mathbf{a}) \cdot \mathbf{b} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{p} . $$
Con $\mathbf{a} = \mathbf{e}_i$ e $\mathbf{b} = \mathbf{e}_j$ si ha $\mathbf{e}_i \times \mathbf{e}_j = \sum_k\varepsilon_{ijk}\mathbf{e}_k$, e queste sono le prime due formule dell'@eq:cano-angular.

Sia $\delta f = \{\mathbf{a} \cdot \mathbf{M}, f\}$, agendo su ogni componente dei vettori. Le formule danno $\delta\mathbf{q} = \mathbf{q} \times \mathbf{a}$ e $\delta\mathbf{p} = \mathbf{p} \times \mathbf{a}$. Per la regola del prodotto $\delta$ agisce sui prodotti come una derivata. Quindi
$$ \delta\mathbf{M} = (\mathbf{q} \times \mathbf{a}) \times \mathbf{p} + \mathbf{q} \times (\mathbf{p} \times \mathbf{a}) = \mathbf{p} \times (\mathbf{a} \times \mathbf{q}) + \mathbf{q} \times (\mathbf{p} \times \mathbf{a}) = -\mathbf{a} \times (\mathbf{q} \times \mathbf{p}) = \mathbf{M} \times \mathbf{a} , $$
per l'identità di Jacobi del prodotto vettoriale. Allora $\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{M}\} = \mathbf{b} \cdot (\mathbf{M} \times \mathbf{a}) = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{M}$, il che dà la terza formula.

Infine, $\delta\lvert\mathbf{q}\rvert^2 = 2\mathbf{q} \cdot (\mathbf{q} \times \mathbf{a}) = 0$, e lo stesso vale per $\lvert\mathbf{p}\rvert^2$. Inoltre $\delta(\mathbf{q} \cdot \mathbf{p}) = (\mathbf{q} \times \mathbf{a}) \cdot \mathbf{p} + \mathbf{q} \cdot (\mathbf{p} \times \mathbf{a}) = \mathbf{a} \cdot (\mathbf{p} \times \mathbf{q}) + \mathbf{a} \cdot (\mathbf{q} \times \mathbf{p}) = 0$. Per l'@eq:cano-bracket-chain si ha $\delta f = 0$ per una funzione $f$ di queste tre quantità. Infine $\delta\lvert\mathbf{M}\rvert^2 = 2\mathbf{M} \cdot (\mathbf{M} \times \mathbf{a}) = 0$.
:::

::: solution exr:cano-linear
Sia $\Phi(z) = Pz$. La sua derivata è $P$ in ogni punto, quindi $(\Phi^*\omega)(u, w) = \omega(Pu, Pw) = u^{\mathsf T}P^{\mathsf T}JPw$. Questa è $u^{\mathsf T}Jw$ per ogni $u, w$ esattamente quando $P^{\mathsf T}JP = J$. Quindi 1 e 2 sono equivalenti.

Sia vera la 2. Allora $(J^{-1}P^{\mathsf T}J)P = I$. Quindi la matrice quadrata $P$ è invertibile, con $P^{-1} = J^{-1}P^{\mathsf T}J = -JP^{\mathsf T}J$. Da $PP^{-1} = I$ si ha $PJ^{-1}P^{\mathsf T}J = I$, quindi $PJ^{-1}P^{\mathsf T} = J^{-1}$. Poiché $J^{-1} = -J$, questa è la condizione 3. La condizione 3 per $P$ è la condizione 2 per $P^{\mathsf T}$. Per il passaggio precedente, applicato a $P^{\mathsf T}$, essa implica la condizione 3 per $P^{\mathsf T}$, e questa è $P^{\mathsf T}JP = J$.

Se $\Phi$ è canonica, allora $\Phi^*(\omega^n) = \omega^n$. La forma $\omega^n$ è una costante non nulla moltiplicata per la forma di volume delle coordinate. Quindi la @prop:dfm-top-pullback dà $\det P = 1$. Per $n = 1$ si ha $\Phi^*(dq \wedge dp) = \det P\,dq \wedge dp$, quindi $\det P = 1$ è una condizione sufficiente.
:::

::: solution exr:cano-euler-canonical
Con la notazione dell'@ex:cano-shears il passo è $L_h \circ K_h$. Il colpo $K_h$ manda $W \times \mathbb{R}^n$ su se stesso, con l'inversa liscia $K_{-h}$. La deriva $L_h$ è un diffeomorfismo di $\mathbb{R}^{2n}$, con inversa $L_{-h}$. Tutti e due sono canonici per l'@ex:cano-shears. Quindi la composizione è un diffeomorfismo canonico su $L_h(W \times \mathbb{R}^n)$, e questo insieme è aperto.
:::

::: solution exr:cano-verlet-composition
$S_h = K_{h/2} \circ L_h \circ K_{h/2}$: prima $p_{1/2}$ da $p$, poi $q_+$, poi $p_+$ con il gradiente in $q_+$. Il passo è definito esattamente dove $L_h(K_{h/2}(q, p))$ appartiene a $W \times \mathbb{R}^n$, e questo insieme è aperto. Le tre applicazioni sono diffeomorfismi canonici su insiemi aperti, quindi anche $S_h$ lo è. La sua inversa è $K_{h/2}^{-1} \circ L_h^{-1} \circ K_{h/2}^{-1} = K_{-h/2} \circ L_{-h} \circ K_{-h/2} = S_{-h}$. È definita sull'immagine di $S_h$: da $(q_+, p_+)$ il colpo riporta a $p_{1/2}$ e la deriva riporta a $q \in W$.
:::

::: solution exr:cano-log-map
Vale $Q_q = -1/q$, $Q_p = \cot p$, $P_q = \cot p$ e $P_p = -q/\sin^2p$. Quindi
$$ \{Q, P\} = Q_qP_p - Q_pP_q = \frac1{\sin^2p} - \cot^2p = 1 , $$
e l'applicazione è canonica per il @thm:cano-characterization. Poiché $e^Q = \sin p/q$, ottieni $Pe^Q = \cos p$. Su $(0, \pi)$ il coseno è iniettivo, quindi $(Q, P)$ determina $p$, e poi $q = e^{-Q}\sin p$.
:::

::: solution exr:cano-polar-lift
Un sollevamento soddisfa $p_x\,dx + p_y\,dy = p_r\,dr + p_\theta\,d\theta$ per la @prop:cano-cotangent-lift. Con $x = r\cos\theta$ e $y = r\sin\theta$ il primo membro è $(p_x\cos\theta + p_y\sin\theta)\,dr + (-p_xr\sin\theta + p_yr\cos\theta)\,d\theta$. Quindi $p_r = (xp_x + yp_y)/r$ e $p_\theta = xp_y - yp_x$. Il vettore $(p_x, p_y)$ ha la componente $p_r$ lungo il versore $(\cos\theta, \sin\theta)$ e la componente $p_\theta/r$ lungo $(-\sin\theta, \cos\theta)$. Quindi $\frac12(p_x^2 + p_y^2) = \frac12\bigl( p_r^2 + p_\theta^2/r^2 \bigr)$.
:::

::: solution exr:cano-jacobi
1. Poiché $X_fh = \{h, f\}$, si ha $[X_f, X_g]h = X_f(X_gh) - X_g(X_fh) = \{\{h, g\}, f\} - \{\{h, f\}, g\}$. Per l'@eq:cano-bracket-fields questo è $-X_{\{f, g\}}h = -\{h, \{f, g\}\}$. Per l'antisimmetria $\{\{h, g\}, f\} = \{f, \{g, h\}\}$ e $-\{\{h, f\}, g\} = \{g, \{h, f\}\}$. Quindi
$$ \{f, \{g, h\}\} + \{g, \{h, f\}\} + \{h, \{f, g\}\} = 0 . $$

2. La parentesi $\{g, h\}$ è una somma di prodotti di una derivata prima di $g$ e una derivata prima di $h$. La parentesi con $f$ aggiunge una derivata. Quindi, dopo la regola del prodotto, ogni termine è il prodotto di una costante, di una derivata seconda di una delle funzioni e delle derivate prime delle altre due. Siano $S_f$, $S_g$, $S_h$ le somme dei termini con una derivata seconda di $f$, di $g$ e di $h$. Il primo membro dell'@eq:cano-jacobi è $S_f + S_g + S_h$.

I termini di $S_f$ provengono da $\{g, \{h, f\}\} + \{h, \{f, g\}\}$. Poiché $\{h, f\} = -X_hf$ e $\{g, F\} = -X_gF$, il primo è $X_g(X_hf)$. Allo stesso modo $\{h, \{f, g\}\} = -X_h(X_gf)$. La somma è $[X_g, X_h]f$. Per la @prop:vff-bracket-coordinates questa contiene solo derivate prime di $f$, poiché le derivate seconde si cancellano. Quindi $S_f = 0$. Il primo membro dell'@eq:cano-jacobi non cambia se $f, g, h$ vengono permutati ciclicamente. Quindi anche $S_g = S_h = 0$.
:::

::: solution exr:cano-characterization
Sia $\Phi$ canonica. Per la @prop:cano-fields e per l'@eq:cano-bracket-derivative,
$$ \{f \circ \Phi, g \circ \Phi\} = df\bigl( d\Phi\,X_{g \circ \Phi} \bigr) = df(X_g) \circ \Phi = \{f, g\} \circ \Phi . $$
Ora supponi che $\Phi$ conservi tutte le parentesi. Allora $df\bigl( d\Phi_z X_{g \circ \Phi}(z) \bigr) = df\bigl( X_g(\Phi(z)) \bigr)$ per ogni $f$ e $g$ e ogni $z$. Ogni covettore in $\Phi(z)$ è il valore di un qualche $df$, quindi i due vettori sono uguali. Questa è l'@eq:cano-fields per ogni $g$, e la @prop:cano-fields dice che $\Phi$ è canonica.

Nelle coordinate canoniche $\omega$ e $\bar\omega$ hanno tutte e due la matrice $J$. Quindi $(\Phi^*\bar\omega)_z(u, w) = \bar\omega(Du, Dw) = u^{\mathsf T}D^{\mathsf T}JDw$, e $\Phi^*\bar\omega = \omega$ in $z$ esattamente quando $D^{\mathsf T}JD = J$ in $z$. Le coordinate di un ricoprimento raggiungono ogni $z$, quindi la verifica 1 in tutti i punti è equivalente all'@eq:cano-canonical. Le verifiche 1 e 2 nel punto $z$ sono equivalenti per la @prop:cano-linear relativa alla matrice $D(z)$. Le righe di $D$ sono i gradienti trasposti delle componenti $\Phi^1, \dots, \Phi^{2n}$, cioè $Q^1, \dots, Q^n, P_1, \dots, P_n$. Quindi l'elemento di $DJD^{\mathsf T}$ nella riga $a$ e nella colonna $b$ è $(\nabla\Phi^a)^{\mathsf T}J\,\nabla\Phi^b = \{\Phi^a, \Phi^b\}$. Tutti gli elementi sono uguali a quelli di $J$ esattamente quando vale la verifica 3. Gli elementi $\{P_j, Q^i\} = -\delta^i_j$ seguono dall'antisimmetria.
:::

::: solution exr:cano-darboux-planar
Per $(x, y) \in R$ il segmento da $(x, y_0)$ a $(x, y)$ appartiene a $R$, quindi $Y$ è definito. La sostituzione $s = y_0 + \tau(y - y_0)$ dà
$$ Y(x, y) = (y - y_0)\int_0^1f\bigl( x, y_0 + \tau(y - y_0) \bigr)\,d\tau . $$
La funzione integranda è regolare in $(\tau, x, y)$. Per il @lem:li-differentiate-under l'integrale ha derivate parziali continue, che sono integrali dello stesso tipo. Per induzione $Y$ è regolare. Il teorema fondamentale del calcolo dà $\partial Y/\partial y = f$. Quindi
$$ dX \wedge dY = dx \wedge \Bigl( \frac{\partial Y}{\partial x}\,dx + f\,dy \Bigr) = f\,dx \wedge dy = \sigma . $$
L'applicazione $(X, Y)$ è iniettiva: $X$ determina $x$, e per un $x$ fissato la funzione $f(x, \cdot)$ è continua e non si annulla su un intervallo, quindi ha segno costante, e $Y(x, \cdot)$ è strettamente monotona. Il determinante della sua derivata è $f \ne 0$. Per il @thm:inverse-function l'applicazione è un diffeomorfismo locale. Un diffeomorfismo locale iniettivo è un diffeomorfismo su un insieme aperto.

Per $f = y$ e $y_0 = 0$ ottieni $Y = \frac12y^2$. Allora $dX \wedge dY = \sigma$, ma i punti $(x, y)$ e $(x, -y)$ hanno la stessa immagine.
:::

::: solution exr:cano-kepler-algebra
La regola $\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$ dà $\mathbf{p} \times \mathbf{M} = \lvert\mathbf{p}\rvert^2\mathbf{q} - (\mathbf{q} \cdot \mathbf{p})\mathbf{p} = \mathbf{W}$. Quindi $m\mathbf{A} = \mathbf{W} - mk\,\mathbf{u}$. Poni $s = \lvert\mathbf{p}\rvert^2$, $\sigma = \mathbf{q} \cdot \mathbf{p}$, $r = \lvert\mathbf{q}\rvert$ e $N_{ij} = q^ip_j - q^jp_i = \sum_k\varepsilon_{ijk}M_k$.

Prima le parentesi con $\mathbf{M}$. Nella soluzione dell'@exr:cano-angular, $\delta = \{\mathbf{a} \cdot \mathbf{M}, \cdot\}$ soddisfa $\delta\mathbf{q} = \mathbf{q} \times \mathbf{a}$ e $\delta\mathbf{p} = \mathbf{p} \times \mathbf{a}$, ed è nullo su $s$, $\sigma$ e $r$. Il vettore $\mathbf{A}$ è una combinazione di $\mathbf{q}$ e $\mathbf{p}$ i cui coefficienti sono funzioni di $s$, $\sigma$ e $r$. Quindi $\delta\mathbf{A} = \mathbf{A} \times \mathbf{a}$, e $\{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{A}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{A}$.

Successivamente le parentesi di $\mathbf{W}$. Dall'@eq:cano-bracket-coordinates
$$ \{q^i, s\} = 2p_i , \quad \{q^i, \sigma\} = q^i , \quad \{p_i, \sigma\} = -p_i , \quad \{s, \sigma\} = -2s , \quad \{s, p_i\} = 0 . $$
Con la regola del prodotto si ottiene
$$ \{sq^i, sq^j\} = 2s(p_iq^j - q^ip_j) = -2sN_{ij} , \qquad \{\sigma p_i, \sigma p_j\} = -\sigma p_ip_j + \sigma p_ip_j = 0 , $$
$$ \{sq^i, \sigma p_j\} = sq^ip_j + s\sigma\delta_{ij} - 2sq^ip_j = s\sigma\delta_{ij} - sq^ip_j . $$
Quindi $\{W_i, W_j\} = -2sN_{ij} - \{sq^i, \sigma p_j\} + \{sq^j, \sigma p_i\} = -2sN_{ij} + s(q^ip_j - q^jp_i) = -sN_{ij}$.

Ora le parentesi miste. La funzione $u_j$ dipende solo da $\mathbf{q}$, e $\partial u_j/\partial q^l = (\delta_{jl} - u_ju_l)/r$. Inoltre $\partial W_i/\partial p_l = 2p_lq^i - q^lp_i - \sigma\delta_{il}$. Poiché $\sum_lq^l(\delta_{jl} - u_ju_l) = 0$,
$$ \{W_i, u_j\} = -\sum_l\frac{\partial W_i}{\partial p_l}\frac{\partial u_j}{\partial q^l} = -\frac1r\bigl( 2q^ip_j - \sigma u_iu_j - \sigma\delta_{ij} \bigr) , $$
dove si è usata la relazione $2q^iu_j(\mathbf{u} \cdot \mathbf{p}) = 2\sigma u_iu_j$. Gli ultimi due termini sono simmetrici in $i$ e $j$. Quindi $\{W_i, u_j\} + \{u_i, W_j\} = \{W_i, u_j\} - \{W_j, u_i\} = -\frac2rN_{ij}$. Poiché $\{u_i, u_j\} = 0$,
$$ m^2\{A_i, A_j\} = -sN_{ij} + mk\,\frac2rN_{ij} = -2m\Bigl( \frac{s}{2m} - \frac kr \Bigr)N_{ij} = -2mH\,N_{ij} . $$
Questa è la seconda formula dell'@eq:cano-lenz-brackets.

Per il vettore riscalato: le funzioni $M_i$ e $A_i$ sono costanti lungo tutti i moti, quindi $\{M_i, H\} = \{A_i, H\} = 0$ per la @prop:cano-first-integral. Scrivi $\mathbf{D} = c\mathbf{A}$ con $c = \sqrt{m/(-2H)}$, funzione liscia di $H$ su $N_-$. Per l'@eq:cano-bracket-chain tutte le parentesi di $c$ con $M_i$, $A_i$ e $c$ sono uguali a $0$. Quindi $\{M_i, D_j\} = c\{M_i, A_j\}$ e $\{D_i, D_j\} = c^2\{A_i, A_j\} = \frac{m}{-2H} \cdot \frac{-2H}{m}N_{ij} = N_{ij}$. Inoltre $\{D_i, H\} = 0$.

Per mostrare l'indipendenza, supponi che $\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D} = 0$ su $N_-$. Gli stati su orbite circolari hanno $\mathbf{A} = \mathbf{0}$, poiché $\lvert\mathbf{A}\rvert = ke$ (per il @cor:nwtn-orbit-from-a). Lì $\mathbf{M}$ assume ogni direzione, quindi $\mathbf{a} = \mathbf{0}$. Gli stati con $\mathbf{p} = \mathbf{0}$ hanno $H = -k/r < 0$ e $\mathbf{A} = -k\mathbf{u}$. Quindi $\mathbf{D}$ assume ogni direzione, e $\mathbf{b} = \mathbf{0}$.

Rimane da trovare l'isomorfismo. Per l'@eq:cano-so4 l'insieme generato è chiuso rispetto alla parentesi, e
$$ \{\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D}, \; \mathbf{a}' \cdot \mathbf{M} + \mathbf{b}' \cdot \mathbf{D}\} = (\mathbf{a} \times \mathbf{a}' + \mathbf{b} \times \mathbf{b}') \cdot \mathbf{M} + (\mathbf{a} \times \mathbf{b}' + \mathbf{b} \times \mathbf{a}') \cdot \mathbf{D} . $$
Le matrici $R(\mathbf{a}, \mathbf{b})$ sono esattamente le matrici antisimmetriche $4 \times 4$. In $RR' - R'R$ il blocco in alto a sinistra è $[\hat{\mathbf{a}}, \hat{\mathbf{a}}'] - (\mathbf{b}\mathbf{b}'^{\mathsf T} - \mathbf{b}'\mathbf{b}^{\mathsf T})$. Poiché $(\mathbf{b}\mathbf{b}'^{\mathsf T} - \mathbf{b}'\mathbf{b}^{\mathsf T})\mathbf{x} = \mathbf{b}(\mathbf{b}' \cdot \mathbf{x}) - \mathbf{b}'(\mathbf{b} \cdot \mathbf{x}) = -(\mathbf{b} \times \mathbf{b}') \times \mathbf{x}$, e per la @prop:lgp-so3-cross, questo blocco appartiene al vettore $\mathbf{a} \times \mathbf{a}' + \mathbf{b} \times \mathbf{b}'$. Il blocco in alto a destra è $\mathbf{a} \times \mathbf{b}' - \mathbf{a}' \times \mathbf{b} = \mathbf{a} \times \mathbf{b}' + \mathbf{b} \times \mathbf{a}'$. Quindi l'applicazione $\mathbf{a} \cdot \mathbf{M} + \mathbf{b} \cdot \mathbf{D} \mapsto R(\mathbf{a}, \mathbf{b})$ trasforma la parentesi nel commutatore. Per l'indipendenza è ben definita e biiettiva. Quindi è un isomorfismo su $\mathfrak{so}(4)$. In particolare l'insieme generato soddisfa l'identità di Jacobi, come deve essere per il @thm:cano-jacobi-identity.
:::

::: solution exr:cano-moser
1. $\int_M(\mu_1 - \mu_0) = 0$. Per il @thm:drc-top-cohomology la classe di $\mu_1 - \mu_0$ in $H^n(M)$ è $0$, quindi $\mu_1 - \mu_0 = d\alpha$ per una $(n - 1)$-forma liscia $\alpha$. Per $0 \le t \le 1$ la forma $\mu_t = (1 - t)\mu_0 + t\mu_1$ è positiva. Poiché $M$ è compatta, è positiva per ogni $t$ in un intervallo aperto $I$ che contiene $[0, 1]$. In un punto $p$ l'applicazione lineare $Z \mapsto i_Z\mu_t$ da $T_pM$ alle $(n - 1)$-forme alternanti è iniettiva, poiché $\mu_t \ne 0$. Tutti e due gli spazi hanno dimensione $n$, quindi è biiettiva. In coordinate locali $Z_t$ è la soluzione di un sistema lineare con matrice invertibile che dipende in modo liscio da $(t, p)$. Quindi $Z_t$ esiste, è unica ed è liscia in $(t, p)$.

2. Su $I \times M$ considera $\hat{Z} = \partial_t + Z_t$. Le sue curve integrali sono $(t, \psi_t(p))$, con uno spostamento nel tempo. Finché $t$ appartiene a $[0, 1]$, restano nel compatto $[0, 1] \times M$. Quindi esistono per tutti questi istanti, in avanti e all'indietro. Per il @thm:vff-fundamental-flows $\psi_t$ è un diffeomorfismo di $M$ per $0 \le t \le 1$.

Sia $\hat\mu$ la $n$-forma su $I \times M$ che ha i coefficienti di $\mu_t$ in $(t, p)$ e nessun $dt$. Sia $j_t(p) = (t, p)$ e sia $\Theta$ il flusso di $\hat{Z}$. Allora $\Theta_t \circ j_0 = j_t \circ \psi_t$ e $j_t^*\hat\mu = \mu_t$. Quindi $\psi_t^*\mu_t = j_0^*\Theta_t^*\hat\mu$ e per il @lem:tlie-flow-derivative
$$ \frac{d}{dt}\psi_t^*\mu_t = j_0^*\Theta_t^*\mathcal{L}_{\hat{Z}}\hat\mu = \psi_t^*\bigl( j_t^*\mathcal{L}_{\hat{Z}}\hat\mu \bigr) . $$
Qui $i_{\hat{Z}}\hat\mu$ è $i_{Z_t}\mu_t$ senza $dt$, e $d\hat\mu = dt \wedge \partial_t\mu_t + d\mu_t$ con $d\mu_t$ preso su $M$. La formula di Cartan (@thm:dfm-cartan) e $j_t^*dt = 0$ danno
$$ j_t^*\mathcal{L}_{\hat{Z}}\hat\mu = d(i_{Z_t}\mu_t) + \partial_t\mu_t + i_{Z_t}d\mu_t = -d\alpha + (\mu_1 - \mu_0) + 0 = 0 . $$
Quindi $\psi_t^*\mu_t$ non dipende da $t$. Per $t = 0$ è $\mu_0$ e per $t = 1$ è $\psi_1^*\mu_1$.

3. Prendi una carta in cui il punto è $0$. Per il @thm:form-symplectic-basis possiamo cambiarlo linearmente in modo che $\omega = \omega_0 = \sum dq^i \wedge dp_i$ nel punto $0$. Sia $\omega_t = \omega_0 + t(\omega - \omega_0)$. In $0$ è $\omega_0$ per ogni $t$, quindi il suo determinante non è $0$ lì. Il determinante è continuo in $(t, z)$ e $[0, 1]$ è compatto. Esistono quindi una palla $B$ intorno a $0$ e un intervallo aperto $I$ che contiene $[0, 1]$ tali che $\omega_t$ è non degenere su $B$ per $t \in I$.

La forma $\omega - \omega_0$ è chiusa. Per il @thm:drc-poincare-lemma essa è $d\alpha$ su $B$. Sottrai ad $\alpha$ la forma con i coefficienti costanti di $\alpha$ nel punto $0$. Questa forma è chiusa, quindi $d\alpha$ non cambia, e ora $\alpha = 0$ nel punto $0$. Sia $i_{Z_t}\omega_t = -\alpha$. Questa ha un'unica soluzione liscia, poiché $\omega_t$ è non degenere, e $Z_t(0) = 0$.

La curva $\psi_t(0) = 0$ esiste per $0 \le t \le 1$. Il dominio del flusso di $\hat{Z}$ è aperto e contiene $[0, 1] \times \{(0, 0)\}$. Quindi $\psi_1$ è definito su un intorno $V$ di $0$ ed è un diffeomorfismo su un intorno aperto di $0$. Il calcolo della parte 2 vale per $\omega_t$ al posto di $\mu_t$, poiché $d\omega_t = 0$. Dà $\psi_1^*\omega = \omega_0$ su $V$. Quindi $\psi_1^{-1}$, composto con la carta, dà coordinate canoniche per $\omega$ vicino al punto.
:::

::: solution exr:cano-modified-hamiltonian
1. Per l'@eq:cano-bracket-derivative $\mathsf{A}$ è la derivata lungo $X_T$. Il flusso di $X_T$ nel tempo $s$ è la deriva $L_s$, quindi $\frac{d}{ds}(G \circ L_s) = (\mathsf{A}G) \circ L_s$. Quindi la serie di Taylor di $G \circ L_s$ è $\sum\frac{s^j}{j!}\mathsf{A}^jG = e^{s\mathsf{A}}G$. Allo stesso modo $G \circ K_s$ ha serie $e^{s\mathsf{B}}G$. Ora $G \circ S_h = ((G \circ K_{h/2}) \circ L_h) \circ K_{h/2}$. Quindi l'operatore della prima applicazione $K_{h/2}$ viene applicato per ultimo, e la serie è $E(h)G$ con $E(h) = e^{\frac h2\mathsf{B}}e^{h\mathsf{A}}e^{\frac h2\mathsf{B}}$.

2. Scrivi $E(h) = \sum h^jE_j$. Allora $E_0 = 1$, $E_1 = \mathsf{A} + \mathsf{B}$ e $E_2 = \frac12(\mathsf{A} + \mathsf{B})^2$, e
$$ E_3 = \frac{\mathsf{A}^3}{6} + \frac{\mathsf{B}^3}{6} + \frac{\mathsf{A}^2\mathsf{B} + \mathsf{B}\mathsf{A}^2}{4} + \frac{\mathsf{B}^2\mathsf{A} + \mathsf{A}\mathsf{B}^2}{8} + \frac{\mathsf{B}\mathsf{A}\mathsf{B}}{4} . $$
Vale $(\mathsf{A} + \mathsf{B})G = \{G, H\}$, quindi $E_1H = E_2H = 0$. Sia $G = \mathsf{A}H = \{U, T\} = U'p$. Allora $\mathsf{B}H = -G$, e
$$ E_3H = \Bigl( \frac16 - \frac14 \Bigr)\mathsf{A}^2G + \Bigl( \frac18 - \frac16 \Bigr)\mathsf{B}^2G - \frac18\mathsf{A}\mathsf{B}G + \Bigl( \frac14 - \frac14 \Bigr)\mathsf{B}\mathsf{A}G . $$
Per $T = \frac12p^2$ gli operatori sono $\mathsf{A} = p\,\partial_q$ e $\mathsf{B} = -U'\,\partial_p$. Quindi $\mathsf{A}^2G = U'''p^3$, $\mathsf{B}G = -U'^2$, $\mathsf{B}^2G = 0$ e $\mathsf{A}\mathsf{B}G = -2U'U''p$. Questo dà
$$ E_3H = -\frac1{12}U'''p^3 + \frac14U'U''p . $$
Il coefficiente di $h^3$ in $E(h)\tilde{H}_h - \tilde{H}_h$ è $E_3H + (\mathsf{A} + \mathsf{B})H_2$. Prendi
$$ H_2 = \frac1{12}p^2U'' - \frac1{24}U'^2 . $$
Allora $\mathsf{A}H_2 = \frac1{12}p^3U''' - \frac1{12}pU'U''$ e $\mathsf{B}H_2 = -\frac16pU'U''$. La somma è $\frac1{12}U'''p^3 - \frac14U'U''p = -E_3H$. Quindi il coefficiente di $h^3$ è $0$. Per $U = -\cos q$ questo è @eq:cano-modified-verlet.

Sia $R(h) = E(h)\tilde{H}_h - \tilde{H}_h$ e sia $ch^4$ il suo termine di grado $4$. I termini di grado inferiore sono $0$. Poiché $E(-h)E(h) = 1$ e $\tilde{H}_{-h} = \tilde{H}_h$,
$$ E(-h)R(h) = \tilde{H}_h - E(-h)\tilde{H}_h = -R(-h) . $$
I termini di grado $4$ danno $c = -c$, quindi $c = 0$. La funzione $(h, z) \mapsto \tilde{H}_h(S_h(z)) - \tilde{H}_h(z)$ è liscia, e le sue derivate in $h$ fino all'ordine $4$ sono $0$ per $h = 0$. La formula di Taylor dà la stima $Ch^5$ per $z$ in un insieme compatto e $0 \le h \le 1$.

3. Sia $C_1h^5$ la maggiorante della parte 2 sull'insieme compatto, e sia $\lvert H_2 \rvert \le C_2$ lì. Dopo $k$ passi con $kh \le t$, $\tilde{H}_h$ è cambiato al più di $kC_1h^5 \le C_1th^4$. Inoltre $H = \tilde{H}_h - h^2H_2$, quindi $\lvert H(S_h^kz_0) - H(z_0) \rvert \le C_1th^4 + 2C_2h^2$.

Quindi fino a tempi di ordine $h^{-2}$ l'errore è $O(h^2)$, senza crescita di questo ordine. Una parte più lunga della serie dà tempi più lunghi, e l'@eq:cano-long-time è un risultato di questo tipo per tempi esponenzialmente lunghi.

4. All'ordine $h^2$ l'errore di energia in un punto $(q, p)$ è $-h^2\bigl( H_2(q, p) - H_2(1, 0) \bigr)$ e i punti stanno su $\frac12p^2 = \cos q - \cos 1$ a meno di $O(h^2)$. Con $c = \cos q$ in $[\cos 1, 1]$,
$$ H_2(q, p) - H_2(1, 0) = \frac{c(c - \cos 1)}{6} - \frac{1 - c^2}{24} + \frac{\sin^21}{24} . $$
Questa espressione vale $0$ per $c = \cos 1$ e cresce al crescere di $c > 0$. Quindi il valore massimo si ha per $c = 1$, in fondo:
$$ \frac{1 - \cos 1}{6} + \frac{\sin^21}{24} \approx 0.1061 . $$
La previsione $0.1061h^2$ dà $0.00106$ per $h = 0.1$ e $0.00424$ per $h = 0.2$. La tabella dell'@ex:cano-pendulum-energy ha gli stessi valori fino a $t = 10$.
:::

::: solution exr:cano-compute
Chiama `EnergyError` con i metodi `ExplicitEuler`, `SymplecticEuler`, `StormerVerlet` e `RK4`.

| Metodo | $h$ | $t = 10$ | $t = 10^3$ | $t = 10^4$ |
| --- | --- | --- | --- | --- |
| Eulero esplicito | $0.1$ | $0.540$ | più di $40$ | più di $100$ |
| Eulero esplicito | $0.2$ | $1.32$ | più di $40$ | più di $100$ |
| Eulero simplettico | $0.1$ | $0.0226$ | $0.0226$ | $0.0226$ |
| Eulero simplettico | $0.2$ | $0.0473$ | $0.0473$ | $0.0473$ |
| Störmer-Verlet | $0.1$ | $0.00106$ | $0.00106$ | $0.00106$ |
| Störmer-Verlet | $0.2$ | $0.00424$ | $0.00425$ | $0.00425$ |
| RK4 | $0.1$ | $5.27 \cdot 10^{-7}$ | $4.59 \cdot 10^{-5}$ | $4.58 \cdot 10^{-4}$ |
| RK4 | $0.2$ | $1.54 \cdot 10^{-5}$ | $1.46 \cdot 10^{-3}$ | $1.44 \cdot 10^{-2}$ |

Gli errori di Eulero esplicito e di RK4 crescono con $t$. Da $10^3$ a $10^4$ l'errore di RK4 cresce di un fattore vicino a $10$. Gli errori dei due metodi simplettici non crescono. Quando $h$ viene dimezzato, l'errore a $t = 10^4$ viene diviso per circa $2.1$ per Eulero simplettico, per $4.0$ per Störmer-Verlet e per circa $31$ per RK4. Il test del pacchetto controlla questi numeri.
:::

::: solution exr:cano-lean
Mathlib contiene tutti e due i fatti, per ogni tipo di indice finito e per ogni anello commutativo.

```lean
open Matrix in
example : Matrix.J (Fin 2) ℝ * Matrix.J (Fin 2) ℝ = -1 :=
  Matrix.J_squared (Fin 2) ℝ

open Matrix in
example : (Matrix.J (Fin 2) ℝ)ᵀ = -Matrix.J (Fin 2) ℝ :=
  Matrix.J_transpose (Fin 2) ℝ
```

Tutti e due i membri di ogni equazione restano invarianti o cambiano insieme di segno se si sostituisce $J$ con $-J$.
:::
