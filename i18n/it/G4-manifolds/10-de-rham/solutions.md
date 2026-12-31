---
title: Soluzioni
source: content/G4-manifolds/10-de-rham/solutions.md
source_hash: "43a0fefe"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:drc-definition
1. Una forma su un'unione disgiunta è una coppia di forme, una su ogni parte. Quindi $H^0 \cong \mathbb{R}^2$, una costante per ogni componente. $H^1 \cong H^1(\mathbb{R}) \oplus H^1(S^1) = 0 \oplus \mathbb{R} = \mathbb{R}$, per l'@ex:drc-line e la @prop:drc-circle.
2. Sì. $\eta - \omega = d(\cos\theta)$ è esatta. Il prodotto $[\omega] \wedge [\eta]$ è la classe di una $2$-forma su una varietà di dimensione $1$, quindi è $0$.
3. $F^*d\theta = d(3\theta) = 3 \, d\theta$, quindi $F^*[d\theta] = 3[d\theta]$.
:::

::: answer chk:drc-homotopy
1. $\mathbb{R}^n$ e ogni palla aperta sono stellati. Per il @thm:drc-poincare-lemma, $H^0 \cong \mathbb{R}$ e $H^k = 0$ per $k \ge 1$.
2. Sia $i \colon S^2 \to \mathbb{R}^3 \setminus \{0\}$ l'inclusione e $r(x) = x / |x|$. Allora $r \circ i = \mathrm{id}$, e $H(x, t) = (1 - h(t))x + h(t) \, x/|x|$, con la funzione a gradino $h$ dell'@eq:pou-step, è un'omotopia da $\mathrm{id}$ a $i \circ r$ che evita $0$. Per il @thm:drc-homotopy-invariance, $i^*$ è un isomorfismo. La forma $(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy) / |x|^3$ è chiusa e la sua restrizione è la forma d'area.
3. $i_{\partial_t}(t \, dt \wedge dx) = t \, dx$, quindi $K\omega = \int_0^1 t \, dt \; dx = \frac{1}{2} dx$. Come verifica dell'@eq:drc-homotopy-formula: $d\omega = 0$, $dK\omega = 0$, e $i_1^*\omega = i_0^*\omega = 0$, poiché il pullback di $dt$ è $0$.
:::

::: answer chk:drc-mayer-vietoris
1. Sia $\sigma$ uguale a $s_A$ su $A$ e $s_B$ su $B$. In senso antiorario, $\rho_U$ cresce da $0$ a $1$ in $A$ e cala da $1$ a $0$ in $B$. Quindi $\int_{S^1} \delta[\sigma] = s_A - s_B$. Poiché l'integrale è un isomorfismo su $H^1(S^1)$, il nucleo di $\delta$ è dato dalle costanti $s_A = s_B$. Queste sono l'immagine di $H^0(U) \oplus H^0(V)$.
2. Allora $U \cap V = \emptyset$, tutti i suoi gruppi sono $0$, e la successione dà $H^k(M) \cong H^k(U) \oplus H^k(V)$ per ogni $k$.
3. Sia $p \in U \setminus V$. Allora $p \notin \operatorname{supp}\rho_V$, un insieme chiuso, quindi $\rho_V\sigma$ è $0$ vicino a $p$, e il prolungamento con $0$ è liscio. La funzione $\rho_U$ vale $1$ vicino a $p$, quindi $\rho_U\sigma$ lì non tende a $0$, e $\sigma$ non è definita in $p$.
:::

::: answer chk:drc-spheres-tori
1. $\mathbb{R}^3 \setminus \{0\}$ ha i gruppi di $S^2$ (@chk:drc-homotopy): $\mathbb{R}, 0, \mathbb{R}$. L'applicazione radiale $x \mapsto x / |x|$ è una deformazione della palla chiusa privata del centro sulla sua sfera di bordo, quindi ha gli stessi gruppi.
2. Per l'@eq:drc-kunneth i numeri di Betti di un prodotto sono i coefficienti del prodotto dei polinomi $\sum_k b_k t^k$. Ponendo $t = -1$ si ottiene $\chi(M \times N) = \chi(M)\chi(N)$. Quindi $\chi(T^3) = 0$ e $\chi(S^2 \times S^2) = 4$.
3. $d(\cos\theta \, d\theta) = -\sin\theta \, d\theta \wedge d\theta = 0$ e $d(3 \, d\varphi) = 0$. Poiché $\cos\theta \, d\theta = d(\sin\theta)$, si ha $[\omega] = 0 \cdot [d\theta] + 3[d\varphi]$. I periodi $\int_a \omega = 0$ e $\int_b \omega = 6\pi$ danno lo stesso risultato nella @prop:drc-torus.
:::

::: answer chk:drc-projective
1. No. $a^*$ cambia i segni di $x$, $dy$ e $dz$, quindi $a^*(x \, dy \wedge dz) = -x \, dy \wedge dz$, e analogamente per gli altri termini. Così $a^*\sigma = -\sigma$, come richiede la @prop:drc-projective per $n = 2$.
2. $\mathbb{R}P^4$ ha $1, 0, 0, 0, 0$ e $\chi = 1$. $\mathbb{R}P^5$ ha $1, 0, 0, 0, 0, 1$ e $\chi = 0$.
3. $S^1 \times \mathbb{R}P^2$ è compatta, connessa e di dimensione $3$. Non è orientabile: un suo orientamento, insieme all'orientamento di $S^1$, orienterebbe $\mathbb{R}P^2$, dicendo positiva $(v, w)$ quando $(\partial_\theta, v, w)$ è positiva. Quindi $H^3 = 0$ per la parte 2 del @thm:drc-top-cohomology.
:::

::: answer chk:drc-degree
1. Su $S^1$, $\bar{z} = z^{-1}$, quindi l'applicazione è $z \mapsto z^{-1}$, con sollevamento $\theta \mapsto -\theta$. Il grado è $-1$.
2. Se $w$ non è nell'immagine, allora $w$ è un valore regolare senza controimmagini, e la @prop:drc-degree-count dà $\deg F = 0$. Su $S^1$, l'applicazione con sollevamento $\theta \mapsto 2\pi \sin\theta$ ha grado $0$, poiché il sollevamento è periodico. È suriettiva, poiché il sollevamento assume tutti i valori in $[-2\pi, 2\pi]$.
3. Per la sfera unitaria, $N$ è l'identità, di grado $1$. Come verifica, $K = 1$ e $\int K \, dA = 4\pi = \operatorname{Vol}(S^2)$.
:::

::: answer chk:drc-de-rham-theorem
1. Su $a$, $\varphi$ è costante e $\int_0^{2\pi} (2 + \cos\theta) \, d\theta = 4\pi$. Su $b$, $\int_0^{2\pi} -d\varphi = -2\pi$. Su $a + b$ l'integrale è $4\pi - 2\pi = 2\pi$.
2. L'intersezione è $S^2$ privata dei due poli, cioè una corona circolare. Il suo $H^1$ è $\mathbb{R}$, quindi non è diffeomorfa a $\mathbb{R}^2$.
3. Per la @prop:drc-poincare-duality, $b_3 = b_1 = 0$ e $b_4 = b_0 = 1$. Quindi $\chi = 1 - 0 + 5 - 0 + 1 = 7$.
:::

::: answer chk:drc-link-g3
1. $\chi = 1 - 1 + 0 = 0$, quindi $16 - 48 + F = 0$ e $F = 32$. Come verifica, ogni triangolo ha $3$ lati e ogni lato appartiene a $2$ triangoli, quindi $3F = 2E = 96$.
2. $\chi(\Sigma_3) = -4$, quindi $\deg N = \frac{1}{2}\chi = -2$ per l'@eq:drc-gauss-map-degree.
3. $\int_{T^2} K \, dA = 2\pi\chi(T^2) = 0$. Per la @prop:drc-torus, che dimostra l'iniettività nella parte 1 del @thm:drc-top-cohomology per $T^2$, la classe è $0$, quindi $K \, dA$ è esatta. La curvatura positiva della parte esterna e la curvatura negativa della parte interna si cancellano.
:::

## Esercizi

::: solution exr:drc-two-circles
$H^0 \cong \mathbb{R}^2$, e una base sono le funzioni che valgono $1$ su una circonferenza e $0$ sull'altra. Una $1$-forma è una coppia di $1$-forme, quindi $H^1 \cong H^1(S^1) \oplus H^1(S^1) \cong \mathbb{R}^2$ per la @prop:drc-circle. Una base è la classe di $(d\theta, 0)$ e la classe di $(0, d\theta)$.
:::

::: solution exr:drc-winding-twice
Localmente $\theta \circ \gamma(t) = 2t + c$, quindi $\gamma^* d\theta = 2 \, dt$ e $\int_\gamma d\theta = 4\pi$. Ognuna delle due metà $[0, \pi]$ e $[\pi, 2\pi]$ è una parametrizzazione che conserva l'orientamento della circonferenza unitaria. Quindi $\int_\gamma \omega = 2\int_{S^1} \omega = 2$.
:::

::: solution exr:drc-circle-cube
Il sollevamento di $F$ è $\theta \mapsto 3\theta$, quindi $F^*d\theta = 3 \, d\theta$ e $\int_{S^1} F^*d\theta = 6\pi = 3 \int_{S^1} d\theta$. Quindi $\deg F = 3$. Le controimmagini di $1$ sono le tre radici cubiche dell'unità. In ognuna, la derivata del sollevamento è $3 > 0$, quindi ognuna conta $+1$, e la somma è $3$.
:::

::: solution exr:drc-punctured-plane
1. $P^*\omega$ è chiusa, poiché $d$ commuta con il pullback (@thm:dfm-pullback-d). Il semipiano $(0, \infty) \times \mathbb{R}$ è convesso, quindi stellato rispetto a $(1, 0)$, e $P^*\omega = dg$ per il @thm:drc-poincare-lemma, con la primitiva dell'@eq:drc-ray-primitive centrata in $(1, 0)$.
2. Sia $\tau(r, t) = (r, t + 2\pi)$. Poiché $P \circ \tau = P$, $d(g \circ \tau) = \tau^*P^*\omega = P^*\omega = dg$. Quindi $g \circ \tau - g$ è costante sul semipiano connesso. Per $r = 1$ vale $\int_0^{2\pi} \frac{\partial g}{\partial t}(1, t) \, dt = \int_{S^1} \omega = 0$. Quindi $f(P(r, t)) = g(r, t)$ definisce una funzione $f$. È liscia, poiché $P$ è un diffeomorfismo locale, e $P^*(df) = dg = P^*\omega$ dà $df = \omega$.
3. L'applicazione $[\omega] \mapsto \int_{S^1} \omega$ è ben definita, poiché le forme esatte hanno integrale $0$ sulle curve chiuse (@prop:stk-exact-zero). È lineare e suriettiva, poiché $d\theta$ ha integrale $2\pi$. Le parti 1 e 2 mostrano che il suo nucleo è $0$.
:::

::: solution exr:drc-antipodal-s2
1. Come nel @chk:drc-projective, $a^*\sigma = -\sigma$. La forma $\sigma$ è la forma d'area di $S^2$, con $\int_{S^2} \sigma = 4\pi \ne 0$. Quindi $\int a^*\sigma = -\int \sigma$ e $\deg a = -1$.
2. L'unica controimmagine di $(0, 0, 1)$ è $p = (0, 0, -1)$, e $da_p = -\mathrm{id}$. Una base $(u, v)$ di $T_pS^2$ è positiva quando $(n(p), u, v)$ è positiva in $\mathbb{R}^3$, con $n$ la normale esterna. Ora $n(-p) = -n(p)$, quindi la terna $\big(n(-p), -u, -v\big)$ è $-\mathrm{id}_{\mathbb{R}^3}$ applicata a $(n(p), u, v)$. Il suo determinante ha segno $(-1)^3 = -1$. Quindi $a$ inverte l'orientamento in $p$, e $\deg a = -1$.
:::

::: solution exr:drc-torus-mv
$U$, $V$ e le due parti di $U \cap V$ sono quattro cilindri connessi. Quindi la successione è $0 \to \mathbb{R} \to \mathbb{R}^2 \to \mathbb{R}^2 \to H^1(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2$. La prima applicazione è $c \mapsto (c, c)$, di rango $1$. La seconda è $(a, b) \mapsto (b - a, b - a)$, di rango $1$. Per l'esattezza, il nucleo di $\delta$ ha dimensione $1$, quindi $\delta$ ha rango $2 - 1 = 1$. L'applicazione $H^1(U) \oplus H^1(V) \to H^1(U \cap V)$ è di nuovo $(a, b) \mapsto (b - a, b - a)$ nella base $[d\varphi]$, con nucleo di dimensione $1$. Questo nucleo è l'immagine di $H^1(T^2)$, e il nucleo di $H^1(T^2) \to \mathbb{R}^2$ è l'immagine di $\delta$. Quindi $\dim H^1(T^2) = 1 + 1 = 2$.
:::

::: solution exr:drc-poincare-one
1. Derivando sotto il segno di integrale si ottiene $\partial_j f(x) = \int_0^1 \big( \sum_i t \, x^i \, \partial_j a_i(tx) + a_j(tx) \big) \, dt$. Con $\partial_j a_i = \partial_i a_j$, la funzione integranda è $\sum_i t \, x^i \, \partial_i a_j(tx) + a_j(tx) = \frac{d}{dt}\big( t \, a_j(tx) \big)$. Quindi $\partial_j f(x) = 1 \cdot a_j(x) - 0 = a_j(x)$.
2. $f(x, y) = \int_0^1 \big( 2t^2 xy \cdot x + t^2 x^2 \cdot y \big) \, dt = \int_0^1 3t^2 x^2 y \, dt = x^2 y$. Come verifica, $d(x^2 y) = 2xy \, dx + x^2 \, dy$.
3. L'origine sta sulla semiretta tolta, quindi i segmenti da $0$ non sono nel dominio, e la formula non ha senso. Ogni segmento da $(1, 0)$ a un punto del dominio evita la semiretta. L'angolo $\theta \in (-\pi, \pi)$, $\theta(x, y) = 2\arctan\big( y / (x + \sqrt{x^2 + y^2}) \big)$, è una primitiva liscia. È la primitiva che dà la formula centrata in $(1, 0)$.
:::

::: solution exr:drc-klein
1. La dimostrazione del @lem:drc-invariant si applica senza modifiche. L'applicazione quoziente $\pi \colon T^2 \to K$ è un diffeomorfismo locale, e $\pi^*$ manda $\Omega^k(K)$ in modo biunivoco sulle forme $g$-invarianti. Se $\pi^*\omega = d\eta$, allora $\pi^*\omega = d\big( \frac{1}{2}(\eta + g^*\eta) \big)$, e la forma media è invariante, quindi è il $\pi^*$ di una forma su $K$. Così $\pi^* \colon H^k(K) \to H^k(T^2)$ è iniettiva, e la sua immagine sono le classi invarianti.
2. $g^*d\theta = d\theta$ e $g^*d\varphi = -d\varphi$. Quindi $g^*$ è $\operatorname{diag}(1, -1)$ su $H^1(T^2)$, e $g^*[d\theta \wedge d\varphi] = -[d\theta \wedge d\varphi]$.
3. Le classi invarianti sono $\mathbb{R}$ in grado $0$, $\mathbb{R}[d\theta]$ in grado $1$ e $0$ in grado $2$. Quindi i numeri di Betti sono $1, 1, 0$. Una superficie compatta, connessa e orientabile ha $H^2 \cong \mathbb{R}$ per il @thm:drc-top-cohomology, quindi $K$ non è orientabile.
:::

::: solution exr:drc-points-removed
1. Per $m = 1$, $\mathbb{R}^n \setminus \{p\}$ ha i gruppi di $S^{n-1}$, come nell'@ex:drc-punctured. Per $m \ge 2$, ruota in modo che le prime coordinate siano distinte, e sia $p_m$ quella più grande. Scegli $c$ tra la prima coordinata di $p_m$ e le altre, e $\epsilon > 0$ piccolo. Sia $U = \{x_1 < c + \epsilon\} \setminus \{p_1, \dots, p_{m-1}\}$ e $V = \{x_1 > c\} \setminus \{p_m\}$. Un semispazio è diffeomorfo a $\mathbb{R}^n$, quindi $U$ è $\mathbb{R}^n$ privato di $m - 1$ punti e $V$ è $\mathbb{R}^n$ privato di un punto. $U \cap V$ è uno strato, con i gruppi di un punto. Tutti gli insiemi sono connessi, poiché $n \ge 2$. Quindi $H^0(U) \oplus H^0(V) \to H^0(U \cap V)$ è suriettiva, e l'@eq:drc-mayer-vietoris dà $H^k(M) \cong H^k(U) \oplus H^k(V)$ per $k \ge 1$. Per induzione, $H^{n-1}(M) \cong \mathbb{R}^{m-1} \oplus \mathbb{R} = \mathbb{R}^m$, e gli altri gruppi di grado positivo sono $0$.
2. Sia $C_j$ una piccola circonferenza attorno a $p_j$, in un disco che non contiene altri $p_i$. Sia $\theta_i$ l'angolo attorno a $p_i$. La forma $d\theta_i$ è chiusa, con $\int_{C_j} d\theta_i = 2\pi$ per $i = j$. Per $i \ne j$, $d\theta_i$ è esatta sul disco attorno a $p_j$, quindi l'integrale è $0$. Così l'applicazione lineare $H^1(M) \to \mathbb{R}^m$, $[\omega] \mapsto \big( \int_{C_j} \omega \big)_j$, è suriettiva. I due spazi hanno dimensione $m$, quindi è anche iniettiva: una forma chiusa con tutti questi integrali uguali a $0$ è esatta. Il viceversa è la @prop:stk-exact-zero.
:::

::: solution exr:drc-genus-two
1. Siano $W = T^2 \setminus \{p\}$ e $D$ un disco attorno a $p$. Allora $W \cap D = D \setminus \{p\}$, con i gruppi $\mathbb{R}, \mathbb{R}, 0$. La successione inizia come $0 \to \mathbb{R} \to H^0(W) \oplus \mathbb{R} \to \mathbb{R}$, e $W$ è connesso, quindi l'ultima applicazione è suriettiva e il successivo $\delta$ è $0$. Il resto è $0 \to H^1(T^2) \to H^1(W) \to H^1(D \setminus \{p\}) \xrightarrow{\delta} H^2(T^2) \to H^2(W) \to 0$. Sia $\sigma = d\theta / 2\pi$ sul disco forato. Per l'@eq:drc-connecting, $\delta[\sigma]$ è la classe di $d\rho_W \wedge \sigma$. In coordinate polari $\rho_W$ cresce da $0$ vicino a $p$ fino a $1$, quindi l'integrale è $1$. Quindi $\delta \ne 0$, $\delta$ è suriettivo su $\mathbb{R}$, e $H^2(W) = 0$. Allora $H^1(W) \to H^1(D \setminus \{p\})$ è $0$, quindi $H^1(W) \cong H^1(T^2) \cong \mathbb{R}^2$.
2. Sia $\bar{D}$ un disco chiuso di raggio $1$ attorno a $p$, contenuto in un disco $D_2$ di raggio $2$. Scegli un'applicazione liscia crescente $\phi$ da $(0, 2)$ su $(1, 2)$ con $\phi(r) = r$ vicino a $2$. L'applicazione $re^{i\theta} \mapsto \phi(r)e^{i\theta}$ su $D_2 \setminus \{p\}$, e l'identità all'esterno di $D_2$, è un diffeomorfismo di $T^2 \setminus \{p\}$ su $T^2 \setminus \bar{D}$.
3. $U$ e $V$ hanno i gruppi $\mathbb{R}, \mathbb{R}^2, 0$, e $U \cap V$ ha $\mathbb{R}, \mathbb{R}, 0$. Tutti sono connessi, quindi anche il primo $\delta$ è $0$. La successione prosegue come $0 \to H^1(\Sigma_2) \to \mathbb{R}^4 \to \mathbb{R} \xrightarrow{\delta} H^2(\Sigma_2) \to 0$. Quindi $\delta$ è suriettivo, e $H^2(\Sigma_2) \ne 0$ implica $\delta \ne 0$. Un'applicazione lineare non nulla su $\mathbb{R}$ è iniettiva, quindi $H^2(\Sigma_2) \cong \mathbb{R}$. Così $\mathbb{R}^4 \to \mathbb{R}$ è $0$, e $H^1(\Sigma_2) \cong \mathbb{R}^4$. Quindi $b_1(\Sigma_2) = 4$ e $b_2(\Sigma_2) = 1$.
:::

::: solution exr:drc-fixed-points
1. Sia $H(x, t) = \big( (1 - t)F(x) - t x \big) / \big| (1 - t)F(x) - t x \big|$. Il denominatore è $0$ solo se $(1 - t)F(x) = t x$. $F(x)$ e $x$ sono versori, quindi $t = \frac{1}{2}$ e $F(x) = x$, che è escluso. Quindi $H$ è un'omotopia liscia da $F$ all'applicazione antipodale, e $\deg F = (-1)^{n+1}$ per il @thm:drc-homotopy-invariance e la @prop:drc-antipodal.
2. Lo stesso ragionamento con $(1 - t)F(x) + t x$ dà un'omotopia da $F$ all'identità, quindi $\deg F = 1$.
3. Se nessuno dei due punti esiste, allora $\deg F = (-1)^{n+1} = -1$ per la parte 1 e $\deg F = 1$ per la parte 2, una contraddizione.
:::

::: solution exr:drc-derham1931
1. Per l'@eq:drc-de-rham-map, il primo enunciato dice che $I[\omega] = 0$ implica $[\omega] = 0$: $I$ è iniettiva. Un'applicazione lineare $H_k(M; \mathbb{R}) \to \mathbb{R}$ è determinata dai suoi valori su una base. Quindi il secondo enunciato dice che $I$ è suriettiva.
2. $\omega = \frac{c_1}{2\pi} d\theta + \frac{c_2}{2\pi} d\varphi$. Se una forma chiusa $\omega$ ha periodi $0$ su $a$ e $b$, allora $[\omega] = 0$ per la formula della @prop:drc-torus, quindi $\omega$ è esatta.
3. Dicono che ogni $1$-forma chiusa su $S^2$ è esatta. Siano $U$ e $V$ $S^2$ privata del polo nord e $S^2$ privata del polo sud. Tutti e due sono diffeomorfi a $\mathbb{R}^2$ e $U \cap V$ è una corona circolare. In $H^0(U) \oplus H^0(V) \to H^0(U \cap V) \xrightarrow{\delta} H^1(S^2) \to H^1(U) \oplus H^1(V) = 0$, la prima applicazione è suriettiva. Quindi $\delta = 0$ e $H^1(S^2) = 0$.
:::

::: solution exr:drc-bott1982
1. Usa l'induzione su $m$, per tutte le varietà con un ricoprimento buono formato da $m$ insiemi. Per $m = 1$, $M \cong \mathbb{R}^n$. Per il passo, sia $U = U_1 \cup \dots \cup U_{m-1}$ e $V = U_m$. Gli insiemi $U_i \cap U_m$, con $i < m$, coprono $U \cap V$, e ogni loro intersezione non vuota è un'intersezione degli $U_i$. Quindi formano un ricoprimento buono con al più $m - 1$ insiemi. Per l'esattezza in $H^k(M)$ nell'@eq:drc-mayer-vietoris, $\dim H^k(M) \le \dim H^{k-1}(U \cap V) + \dim H^k(U) + \dim H^k(V)$, che è finito per induzione.
2. Se $f$ ha supporto compatto, allora $\int_{\mathbb{R}} f' \, dx = 0$, quindi $\int$ è definita su $H^1_c(\mathbb{R})$. È suriettiva, poiché una funzione a gobba ha integrale non nullo. Sia $\omega = g \, dx$ con supporto compatto e $\int g = 0$. Allora $f(x) = \int_{-\infty}^x g$ vale $0$ a sinistra del supporto ed è costante a destra, dove vale $\int g = 0$. Quindi $f$ ha supporto compatto e $df = \omega$.
3. Ogni $g \, dx$ è $d$ di $\int_0^x g$, quindi $H^1(\mathbb{R}) = 0$. La primitiva nella parte 2 non ha supporto compatto quando $\int g \ne 0$. L'accoppiamento $([\omega], [f]) \mapsto \int_{\mathbb{R}} f \omega$ di $H^1_c(\mathbb{R})$ con $H^0(\mathbb{R})$ è perfetto. Su una varietà non compatta, la dualità accoppia $H^k$ con $H^{n-k}_c$.
:::

::: solution exr:drc-compute-betti
1. Il toro con $3 \times 4$ quadrati ha numeri di Betti $1, 2, 1$ su tutti e due i campi. La bottiglia di Klein ha $1, 1, 0$ su $\mathbb{Q}$ e $1, 2, 1$ su $\mathbb{Z}/2$. I gruppi di de Rham dell'@exr:drc-klein corrispondono al campo $\mathbb{Q}$. Su $\mathbb{Z}/2$ la bottiglia di Klein sembra un toro, poiché modulo $2$ l'orientamento non conta.
2. L'ottaedro ha $1, 0, 1$ su tutti e due i campi, come il tetraedro. Tutti e due sono triangolazioni di $S^2$, e i numeri di Betti non dipendono dalla triangolazione.
3. Il bordo del $4$-simplesso ha $1, 0, 0, 1$ su tutti e due i campi, come dà il @thm:drc-spheres per $S^3$.
:::

::: solution exr:drc-compute-degree
1. Per $z^2\bar{z} = |z|^2 z$, `Degree` trova una controimmagine con segno positivo: $3^{1/3} \approx 1.4422$ per $w = 3$, e $\approx 0.5848 + 1.1696i$ per $w = 1 + 2i$. L'applicazione dilata ogni raggio, quindi il grado è $1$. Per $(z^3 - 1)/(z^2 + 4)$ trova tre controimmagini con segno positivo, per esempio $3.8686$ e $-0.4343 \pm 1.7809i$ per $w = 3$. Per $w = 1 + 2i$ sono $2.1975 + 1.6563i$, $-1.0099 + 1.9157i$ e $-0.1876 - 1.5719i$. L'applicazione è olomorfa, quindi $\det dF = |F'|^2 > 0$, e il grado è $3$.
2. $F(z) = z(1 + 0.1/|z|^2)$ manda ogni raggio in sé, con $r \mapsto r + 0.1/r$. Per $w = 3$ le controimmagini sono $0.0337$ con segno $-1$ e $2.9663$ con segno $+1$. Per $w = 1 + 2i$ sono $0.0204 + 0.0408i$ e $0.9796 + 1.9592i$, di nuovo $-1$ e $+1$. Per $w = 0.5i$ non c'è alcuna controimmagine, poiché $r + 0.1/r \ge 2\sqrt{0.1} \approx 0.632$. Ogni conteggio è $0$. Le controimmagini di $\infty$ sono $0$ e $\infty$. Vicino a $0$, $F$ è vicina a $0.1/\bar{z}$, che inverte l'orientamento, e vicino a $\infty$ è vicina a $z$. Quindi $\deg F = 0$.
:::

::: solution exr:drc-lean
```lean
example (f : ℝ → ℝ) (s : Set ℝ) (hs : IsOpen s) (hc : IsPreconnected s)
    (hf : DifferentiableOn ℝ f s) (h0 : ∀ x ∈ s, deriv f x = 0) {x y : ℝ}
    (hx : x ∈ s) (hy : y ∈ s) : f x = f y := by
  exact hs.is_const_of_deriv_eq_zero hc hf (fun z hz => h0 z hz) hx hy
```
Il lemma richiede `s.EqOn (deriv f) 0`, cioè $f' = 0$ in ogni punto di $s$, e l'ipotesi `h0` la fornisce.
:::
