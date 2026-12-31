---
title: Soluzioni
source: content/G8-riemannian-geometry/12-bochner-method/solutions.md
source_hash: "cc0027da"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:boch-opening
1. Per $x^2 \, dy$: $\delta\omega = -\partial_y(x^2) = 0$ e $\Delta_H\omega = -2 \, dy$. Per $x^2 \, dx$: $\delta\omega = -2x$ e $\Delta_H\omega = -2 \, dx$. Tutti e due seguono anche dalla regola che $\Delta_H$ agisce sui coefficienti come $-\Delta$.
2. $\sqrt2$, perché $dx \wedge dy$ e $dy \wedge dz$ sono ortonormali.
3. La dimostrazione richiede $\int_M \operatorname{div} X \, dV_g = 0$. Su $\mathbb{R}$ prendi $\alpha = f$ e $\beta = dx$ con una funzione $f$ che passa da $0$ a $1$. Allora $(df, dx) = 1$, ma $\delta \, dx = 0$.
:::

::: answer chk:boch-harmonic
1. In dimensione $1$ ogni forma è chiusa. Una forma $u \, dx$ è cochiusa se il suo valore $\frac{u}{a}$ sul campo unitario è costante. Quindi $\omega = \frac{a \, dx}{\int_0^1 a(s) \, ds}$, che ha integrale $1$.
2. Sì, perché $d$, $\nabla$ e i campi ortonormali si trasformano in $d$, $\nabla$ e campi ortonormali. Nel secondo caso $\varphi$ è omotopa all'identità, quindi $\varphi^*\omega$ e $\omega$ stanno nella stessa classe. Per la @prop:boch-shortest $\varphi^*\omega = \omega$.
3. Per $\sigma^*\tilde{\omega} = \tilde{\omega}$: tutte e due le forme sono armoniche e nella stessa classe.
:::

::: answer chk:boch-weitzenbock
1. $\nabla f = x$ e $\operatorname{Hess} f = g$. Il primo membro è $\frac12 \Delta |x|^2 = n$. A destra $|g|^2 = n$, $\Delta f = n$ è costante e $\operatorname{Ric} = 0$.
2. $\operatorname{Ric} = -g$, quindi $\Delta_H\omega = \nabla^*\nabla\omega - \omega$. Per una forma armonica $\nabla^*\nabla\omega = \omega$, quindi non è parallela, tranne che per $\omega = 0$.
3. Nell'@eq:boch-formula il primo membro è $0$. Quindi $0 = |\nabla\omega|^2 + \operatorname{Ric}(\omega^\sharp, \omega^\sharp)$ e tutti e due i termini sono $0$. Qui $M$ può non essere compatta.
:::

::: answer chk:boch-bochner
1. No. $b_1(T^3) = 3 = n$, quindi per la parte 3 del @thm:boch-bochner la metrica è piatta.
2. No. Per una varietà $M$ compatta, connessa e orientabile di dimensione $3$ con $\operatorname{Ric} \ge 0$ il numero $b_1$ vale $0$, $1$ oppure $3$.
3. L'integrale di $\frac12 \Delta|\omega|^2$ non è $0$ e può non esistere. Per esempio $x \, dy + y \, dx = d(xy)$ è armonica e non parallela.
:::

::: answer chk:boch-killing
1. $X$ è parallelo per il @thm:boch-killing, quindi ha lunghezza costante $|X| \ne 0$ e nessun zero.
2. L'integrale di $\frac12 \Delta|X|^2$, poiché $\mathbb{H}^n$ non è compatto. Su un quoziente compatto la funzione $|X|^2$ avrebbe un massimo.
3. No. Il flusso di un'azione così è il flusso di un campo di Killing $X \ne 0$. Se $X_p = 0$, allora $(\nabla X)_p \ne 0$ per la @prop:boch-killing-number. Un'applicazione antisimmetrica di un piano che non è $0$ è invertibile con determinante positivo. Quindi $p$ è uno zero isolato con indice $1$. La somma degli indici è $\ge 0$, ma $\chi(\Sigma_2) = -2$.
:::

::: answer chk:boch-eigenvalue
1. Nell'@eq:boch-lichnerowicz dividiamo per $n - 1$. Per $n = 1$ la disuguaglianza dice $0 \ge 0$. La circonferenza di raggio $R$ ha $\operatorname{Ric} = 0$ e $\lambda_1 = 1/R^2$, che può essere qualsiasi numero positivo.
2. I prodotti di funzioni dei due fattori bastano per il @lem:boch-spectrum. Gli autovalori sono $\frac{m^2}{R^2} + l(l+1)$, quindi $\lambda_1 = \min(\frac{1}{R^2}, 2)$, che tende a $0$ per $R \to \infty$. La curvatura di Ricci è $0$ nella direzione della circonferenza, quindi non si può ammettere alcun $k > 0$.
3. Le funzioni $f(x) = \langle a, x \rangle$ con $a \in \mathbb{R}^{n+1}$. Infatti $f$ soddisfa $u'' = -u$ lungo ogni geodetica da un punto $p$. Quindi è determinata da $f(p)$ e $df_p$, e lo spazio delle soluzioni ha dimensione al più $n + 1$.
:::

::: answer chk:boch-forms
1. È $0$. Un'applicazione $\Xi$ che riscalca ha traccia $0$, quindi $\Xi\omega = 0$ per ogni $n$-forma $\omega$.
2. Per i versori $e_1, e_2$ del primo fattore e $e_3, e_4$ del secondo, $\hat{R}$ vale $1$ su $e_1 \wedge e_2$ e $e_3 \wedge e_4$, e vale $0$ sul loro complemento ortogonale. Quindi $\hat{R} \ge 0$, e una forma armonica è parallela e soddisfa $(e_1 \wedge e_2)\omega = (e_3 \wedge e_4)\omega = 0$. Solo $a \, e^1 \wedge e^2 + b \, e^3 \wedge e^4$ ha questa proprietà. Quindi le $2$-forme armoniche sono $a \, \omega_1 + b \, \omega_2$, con le forme di area $\omega_1, \omega_2$ dei fattori e costanti $a, b$. La dimensione è $2$, e il limite è $\binom42 = 6$.
3. No. La forma $d\theta$ della circonferenza è chiusa e non esatta, quindi $b_1 \ne 0$.
:::

::: answer chk:boch-computing
1. $u' = -\frac{\sinh t}{\cosh^2 t}$ e $u'' = \frac{1}{\cosh t} - \frac{2}{\cosh^3 t} = \big( 1 - \frac{2}{\cosh^2 t} \big) u$. Questo è $(m^2 - \lambda A^2) u$ per $m = 1$ e $\lambda = 2$.
2. $u = \tanh t$, l'altezza $z$. La sua derivata seconda è $-\frac{2 \tanh t}{\cosh^2 t} = -2A^2u$.
3. Solo per $a = b = 0$. L'integrale di $\omega_0 + df$ lungo una retta orizzontale chiusa è $a$, mentre lungo una verticale è $b$.
:::

## Esercizi

::: solution exr:boch-divergence
Per l'@eq:boch-codifferential e l'@eq:boch-nabla-form si ha $\delta\omega = -\sum_i (\nabla_{e_i}\omega)(e_i)$. Poiché $\nabla g = 0$, vale $(\nabla_Y \omega)(Z) = \langle \nabla_Y X, Z \rangle$. Quindi $\delta\omega = -\sum_i \langle \nabla_{e_i} X, e_i \rangle = -\operatorname{div} X$. In una carta $X^i = \sum_j g^{ij}\omega_j$ e per la @prop:lcc-divergence
$$ \delta\omega = -\frac{1}{\sqrt{\det g}} \sum_{i,j} \partial_i \big( \sqrt{\det g} \; g^{ij} \omega_j \big) . $$
:::

::: solution exr:boch-circle-sphere
La curvatura di Ricci è $0$ nella direzione della circonferenza e $1$ sulla sfera, e i termini misti sono $0$. Quindi $\operatorname{Ric} \ge 0$. Per la dimostrazione del @thm:boch-bochner una $1$-forma armonica $\omega$ è parallela, e $\operatorname{Ric}(\omega^\sharp, \omega^\sharp) = 0$. Quindi $\omega^\sharp$ è tangente alla circonferenza in ogni punto, e $\omega = c \, d\theta$. La sua lunghezza è costante, quindi $c$ è costante. Viceversa $d\theta$ è parallela, quindi armonica. Le $1$-forme armoniche sono le forme $c \, d\theta$, con $c \in \mathbb{R}$.
:::

::: solution exr:boch-sphere-radius
$K = \frac{1}{r^2}$, quindi $\operatorname{Ric} = \frac{n-1}{r^2} g$ e $k = \frac{1}{r^2}$. Il limite è $\frac{n}{r^2}$. Se la metrica viene moltiplicata per $r^2$, allora $\Delta$ viene moltiplicata per $r^{-2}$. Quindi per l'@ex:boch-sphere-spectrum si ha $\lambda_1 = \frac{n}{r^2}$ e il limite è raggiunto.
:::

::: solution exr:boch-flat-killing
Qui $\operatorname{Ric} = 0$. Per il @thm:boch-killing ogni campo di Killing è parallelo, quindi il suo sollevamento a $\mathbb{R}^n$ è costante. Viceversa ogni campo costante scende sul toro ed è parallelo, quindi è un campo di Killing. Quindi lo spazio ha dimensione $n$. È $\frac12 n(n+1)$ solo per $n = 1$.
:::

::: solution exr:boch-star
Sulle $k$-forme $\star\star = (-1)^{k(n-k)}$. Applica $\star$ all'@eq:boch-star. La forma $d\star\omega$ ha grado $n - k + 1$, quindi
$$ \star\delta\omega = (-1)^{n(k+1)+1+(n-k+1)(k-1)} \, d\star\omega = (-1)^k \, d\star\omega . $$
Infatti $(n-k+1)(k-1) = n(k-1) - (k-1)^2$ e l'esponente è $2nk + 1 - (k-1)^2$, che ha la parità di $k$. Poni $\star\omega$ al posto di $\omega$ nell'@eq:boch-star. Il grado è $n - k$ e
$$ \delta\star\omega = (-1)^{n(n-k+1)+1+k(n-k)} \star d\omega = (-1)^{k+1} \star d\omega . $$
Qui l'esponente è $n(n+1) + 1 - k^2$. Con tutte e due le regole $\star \, d\delta\omega = (-1)^{k} \, \delta\star\delta\omega = \delta d\star\omega$, poiché $\delta\omega$ ha grado $k - 1$. Allo stesso modo $\star \, \delta d\omega = (-1)^{k+1} \, d \star d\omega = d\delta\star\omega$. La somma è $\star\Delta_H = \Delta_H\star$.

Quindi $\star$ è un isomorfismo da $\mathcal{H}^k(M)$ su $\mathcal{H}^{n-k}(M)$. Per $M$ compatta tutte e due le dimensioni sono uguali, e $b_k = b_{n-k}$ per il @thm:boch-hodge.
:::

::: solution exr:boch-product-tori
Siano $x^i$ le coordinate piatte di $S$ e $y^j$ quelle di $T$. Il prodotto $S \times T$ è un toro piatto con coordinate $(x, y)$. Per l'@ex:boch-torus le $k$-forme armoniche sono le somme a coefficienti costanti delle forme $dx^I \wedge dy^J$ con $|I| + |J| = k$. La forma $dx^I$ è armonica su $S$ e $dy^J$ su $T$. Conta queste forme: ottieni
$$ b_k(S \times T) = \sum_{i=0}^{k} b_i(S) \, b_{k-i}(T) . $$
:::

::: solution exr:boch-normal
Scrivi $f_i = \partial_i f$ e così via, e calcola in $p$. Poiché $\partial_l g^{ij} = 0$ in $p$, per ogni funzione $h$ si ha $\Delta h = \sum_l \partial_l^2 h$ in quel punto. Quindi
$$ \tfrac12 \Delta |\nabla f|^2 = \tfrac12 \sum_l \partial_l^2 \Big( \sum_{i,m} g^{im} f_i f_m \Big) = \sum_{i,l} f_{il}^2 + \sum_{i,l} f_i f_{ill} + \tfrac12 \sum_{i,m,l} (\partial_l^2 g^{im}) f_i f_m . $$
La prima somma è $|\operatorname{Hess} f|^2$. Da $\Delta f = \sum g^{lm} \big( f_{lm} - \sum_k \Gamma^k_{lm} f_k \big)$ ottieni $\partial_i \Delta f = \sum_l f_{lli} - \sum_{l,m} (\partial_i \Gamma^m_{ll}) f_m$. Quindi
$$ \tfrac12 \Delta |\nabla f|^2 = |\operatorname{Hess} f|^2 + \langle \nabla f, \nabla \Delta f \rangle + \sum_{i,m} f_i f_m \sum_l \Big( \tfrac12 \partial_l^2 g^{im} + \partial_i \Gamma^m_{ll} \Big) . $$
In $p$ si ha $\partial_l^2 g^{im} = -\partial_l^2 g_{im}$ e $\partial_i \Gamma^m_{ll} = \partial_i\partial_l g_{lm} - \frac12 \partial_i\partial_m g_{ll}$. Prendi la media dell'ultima parentesi con quella con $i$ e $m$ scambiati. Si ottiene
$$ -\tfrac12 \sum_l \big( \partial_l^2 g_{im} + \partial_i\partial_m g_{ll} - \partial_i\partial_l g_{lm} - \partial_m\partial_l g_{li} \big) = \operatorname{Ric}_{im} , $$
perché $\operatorname{Ric}_{im} = \sum_l (\partial_l \Gamma^l_{im} - \partial_i \Gamma^l_{lm})$ in $p$, dove i prodotti di due $\Gamma$ sono $0$.
:::

::: solution exr:boch-bi-invariant
Sia $\omega$ una $k$-forma biinvariante. Poiché $\nu(ax) = \nu(x) a^{-1}$, l'applicazione $\nu$ scambia le traslazioni sinistra e destra. Quindi $\nu^*\omega$ è anch'essa biinvariante. La derivata di $\nu$ in $1$ è $-1$, quindi $\nu^*\omega = (-1)^k\omega$ in $1$, e per invarianza in ogni punto.

La forma $d\omega$ è biinvariante di grado $k + 1$. Quindi $(-1)^{k+1} d\omega = \nu^* d\omega = d\nu^*\omega = (-1)^k d\omega$, e $d\omega = 0$.

Le traslazioni sono isometrie. Lo è anche $\nu$, poiché $\nu(ax) = \nu(x)a^{-1}$ porta l'enunciato nel punto $1$, dove la derivata è $-1$. Le isometrie commutano con $\delta$. Quindi $\delta\omega$ è biinvariante di grado $k - 1$ e lo stesso calcolo dà $\delta\omega = 0$. Quindi $\omega$ è armonica.
:::

::: solution exr:boch-parallel
Se $\nabla\omega = 0$, allora $d\omega = 0$ per il @lem:boch-d e $\delta\omega = 0$ per definizione. Quindi $\Delta_H\omega = 0$.

Su $\mathbb{R}^2$ considera $x \, dy + y \, dx = d(xy)$. Questa forma è chiusa e cochiusa, e i suoi coefficienti non sono costanti.

Su $\Sigma_2$ con qualsiasi metrica $b_1 = 4$. Quindi per il @thm:boch-hodge esiste una $1$-forma armonica $\omega \ne 0$. Per la Sezione 12.1 essa ha uno zero. Una forma parallela con uno zero è $0$, quindi $\omega$ non è parallela.
:::

::: solution exr:boch-low-dimension
1. Ci sono $n - 1$ $1$-forme armoniche indipendenti, e sono parallele. Quindi ci sono $n - 1$ campi paralleli $Z_i$, ortonormali in ogni punto. Sia $e$ un versore ortogonale a questi campi in un punto. Allora $R(x, y)Z_i = 0$, quindi $\langle R(x, y)e, Z_i \rangle = 0$, e $\langle R(x, y)e, e \rangle = 0$. Quindi $R = 0$. Se $M$ fosse orientabile, allora la stella di Hodge del prodotto delle $n - 1$ forme sarebbe un'altra $1$-forma parallela ortogonale a queste. Questo darebbe $b_1 = n$. Quindi $M$ non è orientabile. Per $n = 2$ è la bottiglia di Klein per la @prop:scc-flat-surfaces, e $b_1 = 1$ è corretto per l'@exr:drc-klein. Per $n = 3$ prendi $K \times S^1$ con la metrica prodotto. Le forme $dx$ della bottiglia di Klein e $d\theta$ sono parallele, quindi $b_1 \ge 2$. La varietà non è orientabile, quindi non è un toro piatto e $b_1 = 2$.

2. Per il @thm:rcur-gauss-bonnet, per $M$ o per il suo rivestimento doppio degli orientamenti, $\chi(M) \ge 0$. Per il @thm:cw-classification $M$ è $S^2$, $\mathbb{R}P^2$, il toro o la bottiglia di Klein. I loro numeri di Betti $b_1$ sono $0, 0, 2, 1$. Quindi $S^2$ e $\mathbb{R}P^2$ compaiono, e compaiono con le loro metriche rotonde.

3. Sia $\omega$ una forma armonica di lunghezza $1$ e sia $X = \omega^\sharp$. Gli integrali di $\omega$ lungo i lacci formano un sottogruppo $P$ di $\mathbb{R}$. Il gruppo $\pi_1(M)$ è finitamente generato e $b_1(M) = 1$. Quindi tutti gli omomorfismi $\pi_1(M) \to \mathbb{R}$ sono multipli di uno che ha immagine $\mathbb{Z}$. Quindi $P = c\mathbb{Z}$, con $c > 0$, poiché $\omega$ non è esatta: una funzione su una varietà compatta ha un punto critico. Quindi $h(x) = \int_p^x \omega$ è un'applicazione $h \colon M \to \mathbb{R}/c\mathbb{Z}$ con $dh = \omega$.

Il campo $X$ è parallelo, quindi il suo flusso $\varphi_t$ è formato da isometrie, e $h(\varphi_t(x)) = h(x) + t$. Sia $F = h^{-1}(0)$. Si tratta di una superficie compatta, ortogonale a $X$. L'applicazione $\Phi \colon \mathbb{R} \times F \to M$, $\Phi(t, x) = \varphi_t(x)$, è suriettiva. È un'isometria locale rispetto alla metrica prodotto, perché $X$ è un campo unitario ortogonale a tutte le $\varphi_t(F)$. Vale $\Phi(t, x) = \Phi(t', x')$ esattamente quando $t' = t + mc$ e $x' = \varphi_{-mc}(x)$ per un intero $m$. Quindi $M$ è il quoziente rispetto a $(t, x) \mapsto (t + c, \varphi(x))$ con $\varphi = \varphi_{-c}|_F$. Se $F$ avesse $m > 1$ componenti, allora $\varphi$ le permuterebbe in un unico ciclo, perché $M$ è connessa. Allora ogni laccio avrebbe un integrale in $mc\mathbb{Z}$, contro $P = c\mathbb{Z}$. Quindi $F$ è connessa.

La curvatura di Ricci del prodotto è $K$ volte la metrica di $F$ su $TF$, quindi $K \ge 0$. Quindi per la parte 2 e il @thm:rcur-gauss-bonnet, $F$ è $S^2$, $\mathbb{R}P^2$, un toro piatto o una bottiglia di Klein piatta. Tutte e quattro si realizzano. Per $S^2$ e $\mathbb{R}P^2$ prendi $S^1 \times F$. Una $1$-forma armonica su $M$ è $a \, dt$ più una forma parallela di $F$ che $\varphi$ lascia invariata. Quindi per una $F$ piatta serve un $\varphi$ che non lasci invariata alcuna $1$-forma parallela di $F$ tranne $0$. Per $\mathbb{R}^2/\mathbb{Z}^2$ prendi $\varphi(x) = -x$. Per la bottiglia di Klein $K_{a,b}$ prendi $\varphi(x, y) = (-x, y)$. Soddisfa $\varphi\alpha\varphi^{-1} = \alpha^{-1}$ e $\varphi\beta\varphi^{-1} = \beta$, e manda la forma parallela $dx$ in $-dx$.

Se due isometrie $\varphi$ si possono collegare da una famiglia liscia di isometrie $\varphi_s$, allora i quozienti sono diffeomorfi. Per vederlo, fai variare $\varphi$ lungo l'asse $t$ da una all'altra. Il gruppo delle isometrie $O(3)$ della sfera rotonda $S^2$ ha due componenti. Danno $S^1 \times S^2$ e una varietà non orientabile, con $\varphi(x) = -x$. Il gruppo delle isometrie del piano proiettivo reale rotondo $\mathbb{R}P^2$ è $O(3)/\{1, -1\} \cong SO(3)$, che è connesso. Quindi qui $M$ è diffeomorfo a $S^1 \times \mathbb{R}P^2$.
:::

::: solution exr:boch-torus-group
Sia $G$ la componente dell'identità di $\operatorname{Iso}(M)$. Per il @thm:hori-myers-steenrod e la Sezione 6.8, $\operatorname{Iso}(M)$ è un gruppo di Lie, ed è compatto per la @prop:hori-isometry-compact. I suoi gruppi a un parametro sono flussi di campi di Killing. Per il @thm:boch-killing questi campi sono paralleli. Per campi paralleli $[X, Y] = \nabla_X Y - \nabla_Y X = 0$, quindi i loro flussi commutano. Il gruppo connesso $G$ è generato dai suoi gruppi a un parametro, quindi è abeliano. Un gruppo di Lie connesso, compatto e abeliano è $\mathbb{R}^d/L$ con un reticolo $L$: l'applicazione esponenziale $\mathbb{R}^d \to G$ è un omomorfismo, è suriettiva e il suo nucleo è discreto. Quindi $G$ è un toro. La sua dimensione $d$ è al più la dimensione dello spazio dei campi paralleli, che è al più $n$.
:::

::: solution exr:boch-gradient-sum
1. Queste funzioni sono $f(x) = \langle a, x \rangle$, e $\operatorname{Hess} f = -fg$. La derivata di $C$ nella direzione $Y$ è $2\operatorname{Hess} f(\nabla f, Y) + 2f \, Yf = 0$. Infatti $C = |a|^2$, poiché $\nabla f$ è la parte di $a$ ortogonale a $x$.

2. Se $C$ è costante, allora $\operatorname{Hess} f(\nabla f, Y) = -f \, Yf$ per ogni $Y$. Quindi dove $\nabla f \ne 0$, il vettore $\nabla f$ è un autovettore di $\operatorname{Hess} f$ con autovalore $-f$. La traccia è $-\lambda f$, quindi l'altro autovalore è $(1 - \lambda)f$. Quindi $|\operatorname{Hess} f|^2 = f^2 + (1 - \lambda)^2 f^2$. Il primo membro dell'@eq:boch-functions è $\frac12 \Delta (C - f^2) = -|\nabla f|^2 + \lambda f^2$. Quindi
$$ (K - \lambda + 1) \, |\nabla f|^2 = (\lambda - 1)(2 - \lambda) \, f^2 . $$
    I punti con $\nabla f \ne 0$ sono densi: su un insieme aperto dove $f$ è costante, $\lambda f = -\Delta f = 0$, quindi $f = 0$ e lì $C = 0$, ma $C \ge \max f^2 > 0$. Ora $|\nabla f|$ è $0$ in un massimo di $f^2$. Fai tendere a questo punto i punti con $\nabla f \ne 0$. Il primo membro tende a $0$, poiché $K$ è limitato, e $f^2$ tende a $\max f^2 > 0$. Quindi $\lambda = 1$ oppure $\lambda = 2$. Allora il secondo membro è $0$ ovunque, e $K = \lambda - 1$ su un insieme denso, quindi su $M$.

3. Per l'@ex:rcur-spheroid si ha $K = c^2$ ai poli e $K = \frac{1}{c^2}$ all'equatore. Per $c \ne 1$ questi valori sono diversi, quindi $K$ non è costante. Per la parte 2, $C$ non è costante per nessuna autofunzione.
:::

::: solution exr:boch-dual-lattice
Per $\xi \in \Lambda^*$ le funzioni $\cos 2\pi\langle \xi, x \rangle$ e $\sin 2\pi\langle \xi, x \rangle$ sono funzioni su $T$, e vale $-\Delta f = 4\pi^2|\xi|^2 f$ per tutte e due. Le loro somme finite formano un'algebra per i teoremi di addizione, e contengono $1$. Separa i punti di $T$: se $\langle \xi, x - y \rangle \in \mathbb{Z}$ per ogni $\xi$ in una base di $\Lambda^*$, allora $x - y \in \Lambda$. Per il @thm:sw-stone-weierstrass l'algebra è densa in $C(T)$. Per il @lem:boch-spectrum l'elenco degli autovalori è completo, e $\lambda_1 = 4\pi^2 \min_{\xi \ne 0}|\xi|^2$.

Per $a \ge 1$ sia $\Lambda$ il reticolo con base $a e_1, \frac{1}{a} e_2, e_3, \dots, e_n$. Il suo toro è piatto e ha volume $1$. Il vettore $\frac{1}{a} e_1$ appartiene a $\Lambda^*$. Quindi $\lambda_1 \le \frac{4\pi^2}{a^2}$, che tende a $0$ per $a \to \infty$.
:::

::: solution exr:boch-einstein-three
1. In un riferimento ortonormale sia $a_{ij} = \langle \nabla_{e_i} X, e_j \rangle$. Allora $\mathcal{L}_X g$ ha elementi $a_{ij} + a_{ji}$, e $d\omega$ ha elementi $a_{ij} - a_{ji}$. Quindi
$$ |\mathcal{L}_X g|^2 = 2\sum_{i,j} a_{ij}^2 + 2\sum_{i,j} a_{ij}a_{ji} , \qquad |d\omega|^2 = \sum_{i<j} (a_{ij} - a_{ji})^2 = \sum_{i,j} a_{ij}^2 - \sum_{i,j} a_{ij}a_{ji} . $$
    Quindi $\frac12 |\mathcal{L}_X g|^2 = 2|\nabla X|^2 - |d\omega|^2$. Per il @thm:boch-weitzenbock e la @prop:boch-rough si ha $\int_M |\nabla X|^2 \, dV_g = (\Delta_H\omega, \omega) - \int_M \operatorname{Ric}(X, X) \, dV_g$. Poiché $\delta\omega = 0$, l'@eq:boch-energy dà $\|d\omega\|^2 = (\Delta_H\omega, \omega)$. Mettendo insieme le due relazioni ottieni la formula.

2. Se $\Delta_H\omega = 4\omega$, allora il secondo membro è $4\|\omega\|^2 - 4\|\omega\|^2 = 0$. Quindi $\mathcal{L}_X g = 0$ e $X$ è un campo di Killing. Viceversa, per un campo di Killing il @lem:boch-killing dà $\nabla^*\nabla\omega = \operatorname{Ric}(\omega) = 2\omega$. Quindi $\Delta_H\omega = 2\omega + 2\omega = 4\omega$.

3. I campi di Killing di $S^3$ formano uno spazio di dimensione $6$. Per la @prop:boch-killing-number non è più grande, e le matrici antisimmetriche di ordine $4$ ne danno altrettanti. Le forme dell'@ex:boch-groups sono $3$ tra loro.
:::

::: solution exr:boch-maximum
1. Sia $\omega = X^\flat$, la $1$-forma tale che $\omega^\sharp = X$. È chiusa poiché $\nabla X$ è simmetrica, e cochiusa poiché $\operatorname{div} X = 0$. Allora l'@eq:boch-formula dà $\frac12 \Delta|X|^2 = |\nabla X|^2 + \operatorname{Ric}(X, X)$. In un massimo di $|X|^2$ il primo membro è $\le 0$. Quindi in quel punto $\operatorname{Ric}(X, X) \le 0$ e $X = 0$. Il massimo di $|X|^2$ è $0$.

2. Un campo con $\nabla X$ antisimmetrico è un campo di Killing. Per l'@eq:boch-killing si ha $\frac12 \Delta|X|^2 = |\nabla X|^2 - \operatorname{Ric}(X, X)$. In un massimo di $|X|^2$ questa espressione è $\le 0$, quindi $\operatorname{Ric}(X, X) \ge 0$, e di nuovo lì $X = 0$.

3. Se supponi soltanto $\operatorname{Ric} \ge 0$, nel massimo ottieni $\nabla X = 0$ e $\operatorname{Ric}(X, X) = 0$ in quel punto, non ovunque. Quindi l'argomento non dà né che $X$ è parallelo né che $b_1 \le n$. Non dà nemmeno il caso di un segno stretto in un solo punto, poiché il massimo può trovarsi in un altro punto. Lo stesso vale per $\operatorname{Ric} \le 0$. L'integrale vede tutti i punti nello stesso tempo. Il confronto con l'articolo è tuo.
:::

::: solution exr:boch-lowest
1. Estendi $\Xi$ alle $k$-forme complesse. È antisimmetrica, quindi $i\Xi$ è simmetrica rispetto al prodotto scalare complesso, e ci servono i suoi autovalori. Con $|\Xi| = 1$ si ha $\sum_j \mu_j^2 = 1$. Sulle $1$-forme $\Xi$ ha come autovettori $e^{2j-1} \pm i e^{2j}$, con autovalori $\pm i\mu_j$ in un certo ordine, e $0$ su $e^n$ per $n$ dispari. I prodotti di $k$ di queste $1$-forme formano una base delle $k$-forme complesse e sono autovettori. Se un prodotto contiene tutti e due i vettori per lo stesso $j$, i suoi due autovalori si cancellano. Così ogni autovalore di $i\Xi$ sulle $k$-forme è della forma $\sum_{j \in S} \pm \mu_j$ per un insieme $S$ con al più $k$ elementi. Per la disuguaglianza di Cauchy-Schwarz il suo quadrato è al più $k \sum_j \mu_j^2 = k$.

2. Sia $\omega \ne 0$ nel punto e sia $a_\alpha = |\Xi_\alpha\omega|^2/|\omega|^2$ nella notazione della @prop:boch-forms, con $\rho_\alpha$ autovalore di $\Xi_\alpha$. Allora $0 \le a_\alpha \le k$ per la parte 1, e $\sum_\alpha a_\alpha = k(n-k)$ per l'@eq:boch-sphere-term. Sia $m = n - k$. Per $\alpha > m$ si ha $\rho_\alpha \ge \rho_m$, e $\sum_{\alpha > m} a_\alpha = \sum_{\alpha \le m} (k - a_\alpha)$. Quindi
$$ \sum_\alpha \rho_\alpha a_\alpha \ge \sum_{\alpha \le m} \rho_\alpha a_\alpha + \rho_m \sum_{\alpha \le m} (k - a_\alpha) \ge \sum_{\alpha \le m} \rho_\alpha a_\alpha + \sum_{\alpha \le m} \rho_\alpha (k - a_\alpha) = k \sum_{\alpha \le m} \rho_\alpha . $$
    Ora supponi che la somma dei $n - k$ autovalori più piccoli sia positiva in ogni punto e sia $\omega$ una $k$-forma armonica. Per la @prop:boch-forms e la @prop:boch-rough si ha $\int_M |\nabla\omega|^2 \, dV_g + \int_M \langle \mathcal{R}(\omega), \omega \rangle \, dV_g = 0$. Tutte e due le funzioni integrande sono $\ge 0$, quindi la seconda è $0$ e $\omega = 0$. Per il @thm:boch-hodge si ha $b_k(M) = 0$. Questo passaggio usa la parte enunciata di quel teorema.

3. Per l'@ex:boch-cpn gli autovalori sono $0, 0, 2, 2, 2, 6$. Per $k = 1$ la somma dei tre più piccoli è $2 > 0$, quindi $b_1 = 0$, e questo è vero. Per $k = 2$ la somma dei due più piccoli è $0$ e il teorema non dice niente. Infatti $b_2 \ge 1$.
:::

::: solution exr:boch-spheroids
`TestSpheroids` in `examples/G8/bochner` calcola tutte e due le parti.

1. I valori per $c = 0.5$, $1$ e $2$ sono nella tabella della Sezione 12.8. Per $c = 0.9$ il secondo autovalore per $m = 0$ è $2.2589$ e il primo per $m = 1$ è $2.0856$. Quindi $\lambda_1 = 2.0856$ e $nk = 1.62$. Per $c = 1.1$ valgono $1.7771$ e $1.9250$, quindi $\lambda_1 = 1.7771$ e $nk = 1.6529$. Per $c < 1$ la frequenza è $m = 1$, mentre per $c > 1$ è $m = 0$. La direzione lunga dà l'autovalore più piccolo. Per $c = 1$ tutti e due coincidono.

2. Serve un passo più piccolo, perché vicino all'equatore $s$ varia di circa $\frac{h}{c}$ in un passo. Con $h = 0.004$ per $c = 0.2$ e $h = 0.002$ per gli altri due si ottengono $\lambda_1 = 3.1215$, $3.2962$ e $3.3602$. La frequenza è $1$. I numeri sembrano tendere a $3.38996$. Le differenze sono $0.268$, $0.094$ e $0.030$. Sul disco piano a due lati un'autofunzione uguale su tutti e due i lati soddisfa la condizione al bordo.
:::

::: solution exr:boch-lean
Per il teorema di Pitagora $\|h + e\|^2 = \|h\|^2 + \|e\|^2$. Confronta poi i quadrati di due numeri $\ge 0$.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (h e : V)
    (he : inner ℝ h e = 0) : ‖h‖ ≤ ‖h + e‖ := by
  have key : ‖h + e‖ ^ 2 = ‖h‖ ^ 2 + ‖e‖ ^ 2 := by
    rw [norm_add_sq_real, he]
    ring
  nlinarith [norm_nonneg h, norm_nonneg (h + e), sq_nonneg ‖e‖]
```
:::
