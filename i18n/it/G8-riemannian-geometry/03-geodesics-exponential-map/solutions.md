---
title: Soluzioni
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/solutions.md
source_hash: "3fd479e3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rgeo-opening
1. Il cammino ha velocità costante ed è una retta, quindi $\gamma'' = 0$.
2. $c'' = 4\gamma''$ è normale, quindi $c$ la soddisfa. La curva $\gamma(t^2)$ no. La sua derivata seconda ha parte tangenziale $2\gamma'(t^2)$.
3. L'accelerazione di una circonferenza a velocità costante è diretta verso il centro. Per l'equatore è il centro della sfera, quindi l'accelerazione è normale alla sfera. Per le altre circonferenze ha una parte tangenziale.
:::

::: answer chk:rgeo-geodesics
1. L'applicazione $x \mapsto e^x$ è un'isometria su $(0, \infty)$ con la metrica di $\mathbb{R}$. Quindi $x(t) = \log(at + b)$, definita per $at + b > 0$.
2. No. Le due velocità possono essere diverse. Sul cono dell'@exr:rgeo-cone con $\beta < \pi$ una geodetica si incontra sotto un angolo.
3. Su $(-\frac13, 2)$, con $\gamma_{3v}(t) = \gamma_v(3t)$.
:::

::: answer chk:rgeo-exp
1. Per $|v| = \pi$. L'intera circonferenza va in $-p$. Per $|v| < \pi$ la derivata ha i fattori $1$ e $\sin|v|/|v| > 0$.
2. Sia $\varphi \circ \varphi$ sia l'identità fissano $p$ e hanno la derivata $1$ lì. Quindi sono uguali per il @thm:rgeo-isometry-rigidity.
3. No. Una componente di dimensione $1$ è totalmente geodetica, quindi è una geodetica. La circonferenza non lo è.
:::

::: answer chk:rgeo-gauss
1. Qui $\exp_p v = p + v$, quindi $A$ è l'identità.
2. Per l'@eq:rgeo-exp-sphere, $|Aw|^2 = \sin^2(1) \, |w|^2 = 0.708 \, |w|^2$. Quindi $A$ non è un'isometria, benché conservi i prodotti con $v$.
3. $\frac12$. Se $|v|, |w| < \frac12$, la differenza $v - w$ è più corta di $1$, quindi non è un elemento non nullo del reticolo. I vettori $(\pm\frac12, 0)$ danno un punto.
:::

::: answer chk:rgeo-first-variation
1. La funzione $|\partial_t f|$ in generale non ha derivata in $s$ dove vale $0$. La formula divide inoltre per $\ell$.
2. Agli estremi ottieni $\langle V(b), c'(b) \rangle - \langle V(a), c'(a) \rangle$ con $V(a) = V(b)$. Quindi le curve critiche sono le geodetiche con $c'(b) = c'(a)$: le geodetiche chiuse e le curve costanti.
3. $L = 1$ ed $E = \frac12 \int_0^1 4t^2 \, dt = \frac23$. Quindi $L^2 = 1 \le 2E = \frac43$. I due membri differiscono, perché la velocità non è costante.
:::

::: answer chk:rgeo-convex
1. Quelli di lunghezza al massimo $\pi$. Uno più lungo contiene due punti opposti, che hanno due geodetiche minime.
2. Sì. La palla è l'immagine di una palla di raggio $\frac14$ in $\mathbb{R}^2$. Due suoi punti hanno sollevamenti lì a distanza minore di $\frac12 = \operatorname{inj}$, e il segmento che unisce i sollevamenti sta nella palla. La sua immagine è l'unica geodetica minima.
3. $h(x) = \int_0^x \frac{d\tau}{1 - \tau^2} = \operatorname{artanh} x$.
:::

::: answer chk:rgeo-symmetry
1. Le traslazioni danno le componenti di $\gamma'$. La rotazione $x \mapsto e^{tA} x$ con $A$ antisimmetrica dà $\langle A\gamma, \gamma' \rangle$, il momento angolare.
2. $c = 3 \sin 30^\circ = 1.5$, e $2 + \cos r = 1.5$ vale per $r = \pm\frac{2\pi}{3}$.
3. Le immagini delle rette $x + tv$. I sottogruppi a un parametro sono le immagini delle rette per $0$.
:::

::: answer chk:rgeo-submersions
1. Quelle con una componente costante in $F$.
2. Il sollevamento da $t = 0$ a $t = 2\pi$ copre la geodetica chiusa due volte. I punti in $t$ e $t + \pi$ sono $\zeta$ e $-\zeta$, che stanno su una stessa fibra.
3. $\frac{\pi}{2}$. Per l'@eq:rgeo-cpn una geodetica da $[z]$ di lunghezza $s \in (\frac{\pi}{2}, \pi]$ termina in un punto che l'altra direzione raggiunge dopo la lunghezza $\pi - s$. Quindi nessuna distanza è maggiore di $\frac{\pi}{2}$. Per l'@ex:rgeo-cpn i punti $[\cos t \, z + \sin t \, w]$ con $t < \frac{\pi}{2}$ hanno distanza $t$ da $[z]$, quindi $[w]$ ha distanza $\frac{\pi}{2}$.
:::

::: answer chk:rgeo-computing
1. $|\gamma'|$ è costante lungo una geodetica. La lunghezza euclidea di $(\dot{x}^1, \dot{x}^2)$ dipende dalle coordinate e non è costante.
2. $2n + 1$ volte: $2n$ volte per la derivata e una volta per il nuovo punto finale. Il primo passo ne richiede una in più per il primo vettore.
3. $\exp_p v = p + v$, e il primo passo dà esattamente $v = q - p$.
:::

## Esercizi

::: solution exr:rgeo-cone
1. Una geodetica del settore è una retta, e prosegue oltre i bordi incollati. Quando rotoli il cono sul piano, la geodetica diventa una retta. Se non incontra il vertice, ha distanza $\delta > 0$ dal vertice. Vista dal vertice, la retta copre le direzioni comprese tra due direzioni opposte, un intervallo aperto di lunghezza $\pi$.
2. Misura l'angolo dal piede della perpendicolare. I punti della retta agli angoli $\alpha_1 < \alpha_2$ sono uno stesso punto del cono esattamente quando hanno la stessa distanza dal vertice e $\alpha_2 - \alpha_1 = k\beta$ con $k \ge 1$. Quindi $\alpha_2 = -\alpha_1 = k\beta/2$, e questo deve essere minore di $\frac{\pi}{2}$. Il numero di punti doppi è il numero di $k \ge 1$ con $k\beta < 180^\circ$. Questo è $0$ per $\beta = 200^\circ$, $1$ per $90^\circ$ e $3$ per $50^\circ$.
:::

::: solution exr:rgeo-half-circle
È un arco di semicerchio con centro $(m, 0)$. Da $m^2 + 1 = (1 - m)^2 + 1$ ottieni $m = \frac12$ e il raggio $R = \frac{\sqrt5}{2}$. Con velocità unitaria il semicerchio è
$$ x = \tfrac12 + R \tanh t , \qquad y = \frac{R}{\cosh t} , $$
dato che allora $x'^2 + y'^2 = R^2/\cosh^2 t = y^2$. Gli estremi hanno $\tanh t = \pm\frac{1}{\sqrt5}$. Quindi la lunghezza è
$$ 2 \operatorname{artanh} \tfrac{1}{\sqrt5} = \log \frac{\sqrt5 + 1}{\sqrt5 - 1} = \log \frac{3 + \sqrt5}{2} = 0.9624 . $$
:::

::: solution exr:rgeo-parallels
Per $r$ costante e $\theta' = 1/f$ la prima equazione dell'@eq:rgeo-geodesic è $0 = f f' \theta'^2$, e la seconda è verificata. Quindi la circonferenza è una geodetica esattamente se $f'(r) = 0$. Sul toro queste sono l'equatore esterno $r = 0$ e l'equatore interno $r = \pi$. Sul catenoide $f' = r/\sqrt{1 + r^2}$, quindi solo il collo $r = 0$.
:::

::: solution exr:rgeo-product
Nelle coordinate prodotto la metrica è una matrice a blocchi e ogni blocco dipende solo dalle coordinate del proprio fattore. Per l'@eq:lcc-christoffel i simboli di Christoffel misti sono $0$. Quindi l'@eq:rgeo-geodesic è un sistema per ogni fattore.

Le geodetiche di $S^2 \times \mathbb{R}$ sono $(\sigma(t), \alpha t + \beta)$, dove $\sigma$ è una circonferenza massima a velocità costante oppure un punto. Una geodetica chiusa ha $\alpha = 0$. Quindi le geodetiche chiuse sono le circonferenze massime nelle sfere $S^2 \times \{\beta\}$.
:::

::: solution exr:rgeo-cylinder
1. L'applicazione $(s, z) \mapsto (\rho \cos\frac{s}{\rho}, \rho \sin\frac{s}{\rho}, z)$ da $\mathbb{R}^2$ al cilindro è un'isometria locale. Due punti hanno una stessa immagine esattamente quando differiscono di un multiplo di $(2\pi\rho, 0)$. Quindi $\exp_p$ è un diffeomorfismo locale su $T_pM$. È iniettiva su $B_{\pi\rho}(0)$, poiché due vettori lì differiscono di meno di $2\pi\rho$. I vettori $(\pm\pi\rho, 0)$ danno un solo punto.
2. Sia $\gamma$ con velocità $\ell$. Allora $|r'| \le \ell$, quindi in un tempo limitato $r$ resta in un intervallo compatto $J$. I vettori di lunghezza $\ell$ su $J \times S^1$ formano un insieme compatto. Per la @prop:vff-escape la geodetica esiste per tutti i tempi.

Con una rotazione possiamo supporre che $\theta = 0$, e poni $p = (r, 0)$ e $q = (r, \pi)$. La semicirconferenza dà $d(p, q) \le \pi e^{-r}$. Supponi che $d(p, q) < \operatorname{inj}(p)$. Allora esiste esattamente una geodetica minima da $p$ a $q$. L'isometria $\theta \mapsto -\theta$ fissa $p$ e $q$, quindi manda questa geodetica in sé con gli stessi tempi. Quindi la geodetica è formata da punti fissi. Ma l'insieme dei punti fissi è l'unione delle due rette $\theta = 0$ e $\theta = \pi$, che non si incontrano. Questa è una contraddizione, quindi $\operatorname{inj}(p) \le d(p, q) \le \pi e^{-r}$.
:::

::: solution exr:rgeo-reparametrize
1. Se $c = \gamma \circ \tau$ con $\tau' > 0$, allora $c' = \tau' \gamma'(\tau)$ e $D_t c' = \tau'' \gamma'(\tau) = (\tau''/\tau') \, c'$. Viceversa, supponi $D_t c' = \lambda c'$. Qui $\lambda = \langle D_t c', c' \rangle/|c'|^2$ è liscio. Sia $\tau$ una soluzione di $\tau'' = \lambda \tau'$ con $\tau' = e^{\int \lambda} > 0$. Per $\gamma = c \circ \tau^{-1}$ si ha $c' = \tau' \gamma'(\tau)$, quindi
$$ \lambda c' = D_t c' = \tau'' \gamma'(\tau) + \tau'^2 (D_t \gamma')(\tau) = \lambda c' + \tau'^2 (D_t \gamma')(\tau) . $$
Quindi $D_t \gamma' = 0$.
2. Per l'@eq:lcc-half-plane-gamma le due componenti di $D_t c'$ sono
$$ \ddot{x} - \frac{2 \dot{x} \dot{y}}{y} = -\cos t + 2 \cos t = \cos t , \qquad \ddot{y} + \frac{\dot{x}^2 - \dot{y}^2}{y} = -\sin t + \frac{\sin^2 t - \cos^2 t}{\sin t} = -\frac{\cos^2 t}{\sin t} . $$
Con $c' = (-\sin t, \cos t)$ questa è $\lambda c'$ con $\lambda = -\cot t$.
:::

::: solution exr:rgeo-parallel-gradient
1. $(f \circ \gamma)' = \langle \operatorname{grad} f, \gamma' \rangle$ è costante lungo $\gamma$, poiché tutti e due i campi sono paralleli.
2. La lunghezza $|\operatorname{grad} f|$ è costante, perché la connessione è metrica e $M$ è connessa. Non è $0$, quindi $df \ne 0$ ovunque, e ogni insieme di livello è una sottovarietà regolare con spazi tangenti $\ker df$. Se $\gamma$ parte da un insieme di livello e $df(\gamma'(0)) = 0$, allora $f \circ \gamma$ è costante per la parte 1.
3. Su una $M$ compatta la funzione ha un massimo, e in quel punto $\operatorname{grad} f = 0$. La lunghezza del gradiente è costante, quindi è $0$ ovunque.
:::

::: solution exr:rgeo-nearest
1. Per il @thm:rgeo-locally-shortest esiste una geodetica da $p$ a $q$ di lunghezza $d(p, q)$. Ogni curva da $p$ a un punto $q'$ di $S$ ha lunghezza almeno $d(p, q') \ge d(p, q)$. Quindi la geodetica è la curva più breve dalla sottovarietà $\{p\}$ a $S$. Per il @cor:rgeo-perpendicular essa è ortogonale a $S$.
2. Il quadrato della distanza da $(0, 1)$ a $(x, x^2)$ è $x^2 + (x^2 - 1)^2 = x^4 - x^2 + 1$. La sua derivata $4x^3 - 2x$ è $0$ per $x = 0$ e $x = \pm\frac{1}{\sqrt2}$. I valori sono $1$ e $\frac34$. Quindi i punti più vicini sono $(\pm\frac{1}{\sqrt2}, \frac12)$, alla distanza $\frac{\sqrt3}{2}$. Tutti e tre gli zeri danno rette che incontrano la parabola ad angolo retto. Anche la retta per $(0, 0)$ lo fa, ma non è la più breve.
:::

::: solution exr:rgeo-one-parameter
1. Per la @prop:lcc-killing, $v \mapsto \nabla_v X$ è antisimmetrica. Per ogni campo $Y$,
$$ \langle \nabla_X X, Y \rangle = -\langle \nabla_Y X, X \rangle = -\tfrac12 \, Y |X|^2 = 0 . $$
Quindi $\nabla_X X = 0$, e $D_t \gamma' = \nabla_X X = 0$ lungo una curva integrale $\gamma$.
2. La curva integrale di $X^L$ da $x$ è $x \exp(tX)$. Quindi il flusso è formato dalle traslazioni a destra $x \mapsto x \exp(tX)$, che sono isometrie. Quindi $X^L$ è un campo di Killing. La sua lunghezza è costante perché le traslazioni a sinistra sono isometrie. Per la parte 1 la curva $g \exp(tX)$ è una geodetica. Ha velocità $dL_g X$ in $t = 0$.
:::

::: solution exr:rgeo-affine
Poiché $\varphi$ conserva la connessione, conserva $D_t$ e il trasporto parallelo: $d\varphi_{c(b)} \circ P_c = P_{\varphi \circ c} \circ d\varphi_{c(a)}$. Sia $q \in M$ e sia $c$ una curva da $p$ a $q$. Allora $d\varphi_q = P_{\varphi \circ c} \circ d\varphi_p \circ P_c^{-1}$. Tutti e tre i fattori conservano il prodotto scalare, quindi anche $d\varphi_q$ lo conserva. Quindi $\varphi$ è un'isometria.

L'applicazione $x \mapsto 2x$ di $\mathbb{R}^n$ conserva la connessione, poiché tutte le $\Gamma^k_{ij}$ sono nulle. Non è un'isometria.
:::

::: solution exr:rgeo-isometry-groups
Sia $\varphi$ un'isometria. In ogni caso cerchiamo un'applicazione $\psi$ della forma data tale che $\psi(p) = \varphi(p)$ e $d\psi_p = d\varphi_p$ in un punto $p$. Allora $\varphi = \psi$ per il @thm:rgeo-isometry-rigidity.

1. Prendi $p = 0$, $A = d\varphi_0 \in \mathrm{O}(n)$ e $b = \varphi(0)$.
2. Sia $e_1, \dots, e_n$ una base ortonormale di $T_pS^n$. Allora $p, e_1, \dots, e_n$ e $\varphi(p), d\varphi(e_1), \dots, d\varphi(e_n)$ sono basi ortonormali di $\mathbb{R}^{n+1}$. Sia $\psi$ l'applicazione lineare che manda la prima nella seconda.
3. Le stesse basi soddisfano $\langle p, p \rangle_* = -1$, $\langle e_i, e_j \rangle_* = \delta_{ij}$ e $\langle p, e_i \rangle_* = 0$ rispetto alla forma di Lorentz, e allo stesso modo le loro immagini. Quindi l'applicazione lineare $\psi$ conserva la forma. Manda l'insieme $\langle x, x \rangle_* = -1$ in se stesso e un punto della falda $\mathbb{H}^n$ in un punto della stessa falda. La falda è connessa, quindi $\psi$ la manda in se stessa.
:::

::: solution exr:rgeo-point-symmetry
1. Su $S^n$ prendi $s_p(x) = 2 \langle p, x \rangle p - x$. Su $\mathbb{CP}^n$ con $p = [z]$, $|z| = 1$, prendi $s_p([\zeta]) = [2 \langle z, \zeta \rangle_{\mathbb{C}} \, z - \zeta]$, con il prodotto hermitiano lineare in $\zeta$. Questa applicazione è $1$ sulla retta di $z$ e $-1$ sul suo complementare, quindi è unitaria e un'isometria. In tutti e due i casi $p$ è fisso. I vettori tangenti in $p$ sono ortogonali a $p$, o a $z$, e vanno nei loro opposti. Per il @thm:rgeo-isometry-rigidity esiste una sola applicazione di questo tipo.
2. Su $S^n$ i punti fissi sono $\pm p$, tutti e due di dimensione $0$. Su $\mathbb{CP}^n$ i punti fissi sono le rette in uno dei due autospazi: il punto $p$, e l'insieme $\{[\zeta] : \zeta \perp z\} \cong \mathbb{CP}^{n-1}$ di dimensione $2n - 2$. Per $n = 1$ si tratta di un solo punto, quello opposto a $p$ sulla sfera.
3. Supponi che $I_v = (a, b)$ con $b < \infty$. Prendi $t_0 \in (0, b)$ con $2t_0 > b$, e $s = s_{\gamma(t_0)}$. La curva $t \mapsto s(\gamma_v(2t_0 - t))$ è una geodetica. In $t_0$ ha lo stesso punto e la stessa velocità di $\gamma_v$. Quindi insieme danno una sola geodetica. La nuova curva è definita per $2t_0 - t \in (a, b)$, quindi per tutti i $t$ da $t_0$ fino a $2t_0 - a$. Poiché $a < 0$, questo è maggiore di $b$, una contraddizione. Lo stesso vale per l'estremo $a$.
:::

::: solution exr:rgeo-euler
1. Nell'@eq:lcc-koszul tutti i prodotti scalari di campi invarianti a sinistra sono costanti, quindi
$$ 2 \langle \nabla_X X, Y \rangle = \langle [X, X], Y \rangle - \langle [X, Y], X \rangle - \langle [X, Y], X \rangle = 2 \langle [Y, X], X \rangle . $$
2. $D_t \gamma' = \sum_i \omega_i' E_i + \sum_{i,j} \omega_i \omega_j \nabla_{E_i} E_j$. A un istante fissato la seconda somma è $\nabla_X X$ per il campo invariante a sinistra $X = \sum \omega_i E_i$ con questi coefficienti. Vale $[E_1, X] = \omega_2 E_3 - \omega_3 E_2$. Quindi il prodotto di $D_t \gamma'$ con $E_1$ è
$$ I_1 \omega_1' + \langle [E_1, X], X \rangle = I_1 \omega_1' + (I_3 - I_2) \, \omega_2 \omega_3 . $$
Questo è $0$ esattamente quando vale la prima equazione. Le altre due sono le stesse con gli indici spostati.
3. $\sum I_i \omega_i \omega_i' = \omega_1 \omega_2 \omega_3 \big( (I_2 - I_3) + (I_3 - I_1) + (I_1 - I_2) \big) = 0$. Quindi la velocità è costante. Inoltre $\sum I_i^2 \omega_i \omega_i' = \omega_1 \omega_2 \omega_3 \big( I_1 (I_2 - I_3) + I_2 (I_3 - I_1) + I_3 (I_1 - I_2) \big) = 0$. La curva $\exp(tX)$ ha $\omega_i$ costanti. È una geodetica esattamente se $\omega_2 \omega_3 = \omega_3 \omega_1 = \omega_1 \omega_2 = 0$, cioè se $X$ è un multiplo di un $E_i$. Con $I_i$ uguali la metrica è biinvariante e tutte le $\exp(tX)$ sono geodetiche, come nella @prop:rgeo-lie-group.
:::

::: solution exr:rgeo-distance
1. Siano $x(t)$ le coordinate normali di $c(t)$. Per il @thm:rgeo-locally-shortest, $d(p, c(t)) = |x(t)|$ per $|t|$ piccolo. Poiché $x(0) = 0$, vale $|x(t)|/|t| \to |x'(0)|$. Le coordinate hanno $\partial_i = e_i$ in $p$, quindi questo è $|v|$. Quindi $d$ determina tutte le lunghezze e, con $\langle u, v \rangle = \frac14 (|u + v|^2 - |u - v|^2)$, tutti i prodotti scalari.
2. In coordinate normali $f = \frac12 |x|^2$, che è liscia, e $df = 0$ in $p$. Tutti i $\Gamma^k_{ij}$ sono $0$ in $p$, quindi $\operatorname{Hess} f(\partial_i, \partial_j) = \partial_i \partial_j f = \delta_{ij} = g_{ij}(0)$.
:::

::: solution exr:rgeo-ellipsoid-jacobi
1. Prima di tutto, i punti stanno sull'ellissoide: come funzione di $\mu$,
$$ \frac{(\mu - u)(\mu - v)}{(\mu - a)(\mu - b)(\mu - c)} = \frac{x^2/a}{\mu - a} + \frac{y^2/b}{\mu - b} + \frac{z^2/c}{\mu - c} , $$
per la scomposizione in fratti semplici. Moltiplica per $\mu$ e fai $\mu \to \infty$: la somma dei tre numeratori è $1$. Da $\partial_u \log x^2 = -1/(a - u)$ si ricava $\partial_u x = -\frac{x}{2(a - u)}$, $\partial_u y = \frac{y}{2(u - b)}$, $\partial_u z = \frac{z}{2(u - c)}$, e lo stesso con $v$ al posto di $u$. Quindi
$$ g_{uv} = \frac14 \Big( \frac{x^2}{(u - a)(v - a)} + \frac{y^2}{(u - b)(v - b)} + \frac{z^2}{(u - c)(v - c)} \Big) = \frac14 \sum_{a, b, c} \frac{a}{(a - b)(a - c)} = 0 . $$
La somma ha i termini in $a$, $b$ e $c$ a turno. È $0$, perché il suo numeratore comune è $a(b - c) - b(a - c) + c(a - b) = 0$. Per $g_{uu}$ moltiplica i fratti semplici per $\mu$. Con $\frac{\mu}{\mu - a} = 1 + \frac{a}{\mu - a}$ il secondo membro diventa $1 + \sum \frac{x^2}{\mu - a}$. La derivata in $\mu = u$ è $-\sum \frac{x^2}{(u - a)^2} = -4g_{uu}$. A sinistra solo il fattore $\mu - u$ richiede una derivata in quel punto, ed è
$$ \frac{u (u - v)}{(u - a)(u - b)(u - c)} . $$
Quindi $g_{uu} = (u - v) A(u)$. Allo stesso modo $g_{vv} = \frac{v(u - v)}{4(v - a)(v - b)(v - c)} = (u - v) B(v)$.
2. Poni $P = (u - v) A u'$. La curva è critica per l'energia, quindi l'equazione di Eulero-Lagrange per $u$ è
$$ P' = \tfrac12 \, \partial_u g(\gamma', \gamma') = \tfrac12 \big( A u'^2 + B v'^2 \big) + \tfrac12 (u - v) A'(u) \, u'^2 . $$
Ora $(u - v)^2 A u'^2 = P^2/A$, e
$$ \Big( \frac{P^2}{A} \Big)' = 2(u - v) u' P' - (u - v)^2 A' u'^3 = u' \, (u - v)(A u'^2 + B v'^2) = u' . $$
 Nell'ultimo passaggio la velocità è $1$. Quindi $u - P^2/A = \kappa$ è costante. La velocità dà anche $(u - v)^2 A u'^2 + (u - v)^2 B v'^2 = u - v$. Sottrai $u - \kappa$ per ottenere $(u - v)^2 B v'^2 = \kappa - v$.
3. Per la parte 2, $\sqrt{A} \, |u'| = \sqrt{u - \kappa}/(u - v)$ e $\sqrt{B} \, |v'| = \sqrt{\kappa - v}/(u - v)$. Lungo $\gamma$, dove $u' \ne 0$ e $v' \ne 0$, dividi la prima per $\sqrt{u - \kappa}$ e la seconda per $\sqrt{\kappa - v}$. Allora tutti e due i secondi membri valgono $1/(u - v)$. Quindi $\int \sqrt{A/(u - \kappa)} \, du \mp \int \sqrt{B/(\kappa - v)} \, dv$ è costante su ogni parte di $\gamma$ dove $u'$ e $v'$ mantengono il loro segno. Questa è un'equazione della curva con due integrali di una variabile.
:::

::: solution exr:rgeo-all-closed
1. Lontano dai poli $g$ è liscia e positiva, poiché $1 + h > 0$. Vicino a $r = 0$ usa le coordinate polari del piano. Vale $g = dr^2 + \sin^2 r \, d\theta^2 + (2h + h^2) \, dr^2$. I primi due termini sono la metrica rotonda. Il numero $h(\cos r)$ è una funzione liscia di $r^2$ che si annulla in $r = 0$. Quindi $2h + h^2 = r^2 k(r^2)$ con una $k$ liscia, e $r^2 k \, dr^2 = k(r^2)(x \, dx + y \, dy)^2$ è liscia. Per $r = \pi$ vale lo stesso, perché $h(-1) = -h(1) = 0$.
2. Il campo $\partial_\theta$ è un campo di Killing, quindi $c$ è costante per la @prop:rgeo-killing-clairaut. La velocità dà $(1 + h)^2 r'^2 = 1 - c^2/\sin^2 r$. Con la nuova coordinata $s$, $ds = (1 + h) \, dr$, questa è l'@ex:rgeo-revolution con $f = \sin r$. Quindi $r$ cresce e decresce tra $r_0$ e $\pi - r_0$ con $\sin r_0 = |c|$.
3. Su una parte dove $r$ cresce, $dt = \frac{(1 + h) \sin r}{\sqrt{\sin^2 r - c^2}} \, dr$. Quindi la lunghezza e la variazione di $\theta$ sono
$$ \int_{r_0}^{\pi - r_0} \frac{(1 + h(\cos r)) \sin r}{\sqrt{\sin^2 r - c^2}} \, dr , \qquad \int_{r_0}^{\pi - r_0} \frac{c \, (1 + h(\cos r))}{\sin r \sqrt{\sin^2 r - c^2}} \, dr . $$
I termini con $h$ sono $0$, perché $h(\cos r)$ cambia segno con lo scambio $r \mapsto \pi - r$. Quindi tutti e due gli integrali sono gli stessi che per $h = 0$. Sulla sfera rotonda sono $\pi$ e $\pm\pi$, metà di una circonferenza massima. Dopo il minimo successivo la lunghezza è $2\pi$ e $\theta$ varia di $\pm 2\pi$, quindi la geodetica è chiusa. Per $c = 0$ la geodetica è una coppia di meridiani con lunghezza $2 \int_0^\pi (1 + h) \, dr = 2\pi$. Per $|c| = 1$ è l'equatore.
4. Nella coordinata $s$ la curvatura è $K = -f_{ss}/f$ con $f_s = \cos r/(1 + h)$. Questo dà
$$ K = \frac{1 + h(x) - x h'(x)}{(1 + h(x))^3} , \qquad x = \cos r . $$
All'equatore $x = 0$ e $K = 1$. Al polo $x = 1$ abbiamo $h = 0$ e $h' = -1$, quindi $K = 2$. Per $x = -1$ ottieni $K = 0$. La curvatura non è costante, quindi la sfera non è quella rotonda.
:::

::: solution exr:rgeo-twenty-pairs
1. Il programma calcola queste lunghezze. L'esecuzione normale di `TestTwentyPairs` controlla le coppie $1$ e $6$, mentre con `GEODESICS_ALL=1` ne controlla tutte e venti.

| Coppie | 1ª | 2ª | 3ª | 4ª | 5ª |
| --- | --- | --- | --- | --- | --- |
| $1$ a $5$ | $0.5638$ | $3.2154$ | $1.9075$ | $0.6881$ | $2.7925$ |
| $6$ a $10$ | $1.5209$ | $0.5097$ | $2.9307$ | $1.4095$ | $3.6594$ |
| $11$ a $15$ | $1.9337$ | $0.9761$ | $3.3523$ | $2.3852$ | $1.5979$ |
| $16$ a $20$ | $3.1721$ | $2.0668$ | $0.5803$ | $3.1843$ | $1.8386$ |

Le coordinate $\theta$ e $\theta - 2\pi$ indicano lo stesso punto. Il metodo di Newton nelle coordinate cerca uno di questi due punti, quindi il programma ha bisogno di tutti e due per aggirare l'ellissoide da qualunque lato. In tutti e venti i casi la più breve che trova va a $\theta$.
2. La curva che trova è una geodetica a meno dell'errore dei passi, quindi la sua lunghezza è una maggiorazione per $d(p, q)$. In tutti e venti i casi è più corta dell'immagine del segmento rettilineo nelle coordinate. Il programma non dimostra che nessun'altra geodetica sia più corta. Le partenze in $24$ direzioni, per le coppie $1$, $6$, $11$ e $16$, danno le stesse lunghezze. Questo è un indizio, non una dimostrazione.
:::

::: solution exr:rgeo-lean
La derivata di $|v|^2$ è $2 \langle v, a \rangle = 0$, quindi $|v|^2$ è costante. Poi confronta le radici.

```lean
example {n : ℕ} (v a : ℝ → EuclideanSpace ℝ (Fin n)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (t : ℝ) : ‖v t‖ = ‖v 0‖ := by
  have hd : ∀ s, HasDerivAt (fun s => ‖v s‖ ^ 2) 0 s := fun s => by
    simpa [h s] using (hv s).norm_sq
  have e : ‖v t‖ ^ 2 = ‖v 0‖ ^ 2 :=
    is_const_of_deriv_eq_zero (fun s => (hd s).differentiableAt) (fun s => (hd s).deriv) t 0
  exact (sq_eq_sq₀ (norm_nonneg _) (norm_nonneg _)).mp e
```
:::
