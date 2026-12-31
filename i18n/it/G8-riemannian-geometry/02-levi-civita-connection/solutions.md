---
title: Soluzioni
source: content/G8-riemannian-geometry/02-levi-civita-connection/solutions.md
source_hash: "c9b735cb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lcc-opening
1. Poiché $\lvert \cos\varphi \rvert = 1/\sqrt{2}$, vale $\varphi = 45^\circ$ e $\varphi = 135^\circ$.
2. $\partial_y = \sin\theta \, \partial_r + \frac{\cos\theta}{r} \, \partial_\theta$. Le componenti $\sin\theta$ e $\cos\theta/r$ non sono costanti.
3. $f = 1 + y$. Allora $[fX, Y] = -(Yf) X = -\partial_x$, mentre $[X, Y] = 0$.
:::

::: answer chk:lcc-connections
1. La prima è una connessione, per la @prop:lcc-affine: il termine aggiuntivo è lineare rispetto alle funzioni in $X$ e $Y$. La seconda non lo è. Nella regola del prodotto compare $2(Xf) Y$.
2. Con $a = e^h$ nell'@eq:lcc-change-of-frame, $\omega' = \omega + dh$.
3. $\partial_r = e_1$ e $\partial_\theta = r e_2$. Quindi $\nabla \partial_r = d\theta \, e_2 = \frac{1}{r} \, d\theta \, \partial_\theta$ e $\nabla \partial_\theta = dr \, e_2 - r \, d\theta \, e_1 = \frac{1}{r} \, dr \, \partial_\theta - r \, d\theta \, \partial_r$. Quindi $\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$ e $\Gamma^r_{\theta\theta} = -r$. Gli altri sono $0$.
:::

::: answer chk:lcc-curves
1. $D_t s = -(\sin t) u + (\cos t) v$, la derivata ordinaria in $E_p$. Le sezioni parallele sono quelle costanti.
2. Il vettore ruota di $-2\pi\cos\varphi$ in un giro. Questo è un multiplo di $2\pi$ per $0 < \varphi < \pi$ solo se $\varphi = 90^\circ$. Dopo due giri la condizione è $2\cos\varphi \in \mathbb{Z}$, quindi $\varphi = 60^\circ$, $90^\circ$ o $120^\circ$.
3. L'equazione $\dot{y} = -\alpha(c') y$ dà $P_c = e^{-\int_c \alpha}$.
:::

::: answer chk:lcc-induced
1. L'identità. Per la regola 4, $(\nabla_X \mathrm{id})(s) = \nabla_X s - \nabla_X s = 0$.
2. $(\nabla_{\partial_i} dx^k)(\partial_j) = \partial_i(\delta^k_j) - dx^k(\Gamma^l_{ij} \partial_l) = -\Gamma^k_{ij}$. Quindi $\nabla_{\partial_i} dx^k = -\Gamma^k_{ij} \, dx^j$.
3. $P_c$ è ortogonale per la @prop:lcc-metric. Prendi un riferimento ortonormale orientato lungo $c$. In esso il determinante del trasporto da $c(a)$ a $c(t)$ è continuo in $t$, vale $\pm 1$ e parte da $1$. Quindi alla fine vale $1$. I due riferimenti in $c(a) = c(b)$ differiscono per un'applicazione di determinante $1$, quindi $\det P_c = 1$.
:::

::: answer chk:lcc-curvature
1. $A \wedge A = 0$, poiché solo $A^1_2$ non è $0$. Quindi $\Omega^1_2 = dx \wedge dy$ e gli altri elementi sono $0$.
2. $\omega$ è antisimmetrica, quindi anche $d\omega$ lo è. Inoltre $\omega^i_k \wedge \omega^k_j = \omega^k_i \wedge \omega^j_k = -\omega^j_k \wedge \omega^k_i$, quindi $\omega \wedge \omega$ è antisimmetrica. Quindi anche $\Omega$ lo è.
3. In un riferimento di lunghezza $1$ la matrice $1 \times 1$ $\omega$ è antisimmetrica, quindi è $0$.
:::

::: answer chk:lcc-holonomy
1. $\{ 1 \}$ per la connessione banale. Per il nastro di Möbius è $\{ 1, -1 \}$.
2. Il gruppo è generato da $e^{-2\pi ia}$. È finito esattamente quando $a$ è razionale.
3. Per il @thm:lcc-flat-bundles corrispondono alle matrici $B = \rho(\gamma)$ con $B^2 = 1$, a meno di coniugazione. Una matrice di questo tipo è diagonalizzabile con autovalori $1$ e $-1$. La molteplicità di $-1$ è $0, 1, \dots, r$, quindi ci sono $r + 1$ fibrati.
:::

::: answer chk:lcc-levi-civita
1. È metrica, poiché $\langle X \times Y, Z \rangle + \langle Y, X \times Z \rangle = 0$. La torsione è $X \times Y - Y \times X = 2 X \times Y$.
2. La stessa connessione di $g$. Tutti e due i membri dell'@eq:lcc-koszul vengono moltiplicati per $c^2$.
3. $f = r$ dà $\Gamma^r_{\theta\theta} = -r$ e $\Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = 1/r$, come nella Sezione 2.2.
:::

::: answer chk:lcc-frames
1. $d\theta^1 = \frac{1}{y^2} \, dx \wedge dy$ e $d\theta^2 = 0$. La forma $\omega^2_1 = dx/y$ soddisfa l'@eq:lcc-cartan-first: $\omega^2_1 \wedge \theta^2 = \frac{1}{y^2} \, dx \wedge dy$ e $\omega^2_1 \wedge \theta^1 = 0$.
2. $\operatorname{Hess} f(\partial_r, \partial_r) = 1$, $\operatorname{Hess} f(\partial_r, \partial_\theta) = 0$ e $\operatorname{Hess} f(\partial_\theta, \partial_\theta) = -\Gamma^r_{\theta\theta} \, r = r^2$. Quindi $\operatorname{Hess} f = g$.
3. L'integrale di $\Delta f$ su $M$ è $0$ per la @prop:lcc-divergence, mentre l'integrale di $1$ è il volume di $M$, che è positivo.
:::

::: answer chk:lcc-computing
1. $\sin x + \varepsilon \cos x$ e $1/x - \varepsilon/x^2$.
2. L'errore diminuisce di un fattore di circa $10^4$, quindi è circa $3.9 \cdot 10^{-9}$.
:::

## Esercizi

::: solution exr:lcc-half-space
Qui $g_{ij} = \delta_{ij}/z^2$, e solo $\partial_z g_{ii} = -2/z^3$ non è $0$. Con $g^{ii} = z^2$,
$$ \Gamma^x_{xz} = \Gamma^x_{zx} = \Gamma^y_{yz} = \Gamma^y_{zy} = \Gamma^z_{zz} = -\frac{1}{z} , \qquad \Gamma^z_{xx} = \Gamma^z_{yy} = \frac{1}{z} , $$
e tutti gli altri sono $0$.
:::

::: solution exr:lcc-meridian
Per l'@eq:lcc-sphere-forms, $\omega = 0$ su $\partial_\varphi$, quindi lungo un meridiano il riferimento $e_1, e_2$ è parallelo. Sull'equatore $\cos\varphi = 0$, quindi il riferimento è parallelo anche lì. L'angolo del vettore con la direzione sud è costante per tutto il percorso. Al polo, la direzione sud del secondo meridiano è quella del primo ruotata di $\alpha$. Quindi il vettore ha ruotato di $\alpha$. Questa è l'area del triangolo, $\alpha \int_0^{\pi/2} \sin\varphi \, d\varphi = \alpha$.
:::

::: solution exr:lcc-radial-divergence
Qui $\sqrt{G} = f$, quindi l'@eq:lcc-divergence dà $\frac{1}{f}(rf)' = 1 + rf'/f$. I tre risultati sono $2$, $1 + r \cot r$ e $1 + r \coth r$. Per $r = 0.8$ valgono $2$, $1.776972$ e $2.204753$.
:::

::: solution exr:lcc-three-operators
La prima è una connessione, poiché $\langle X, Y \rangle \partial_x$ è lineare rispetto alle funzioni in tutti e due gli argomenti. La seconda non è additiva in $Y$: per $Y = 0$ restituisce $X$ e non $0$. La terza non è additiva in $X$: per $X$ e $-X$ i termini $|X| Y$ danno $2|X| Y$ e non $0$.
:::

::: solution exr:lcc-prove-metric
*1 e 3.* Sia $(s_i)$ un riferimento ortonormale. Poni $s = s_j$ e $u = s_i$ nell'@eq:lcc-metric. Il primo membro è $0$, mentre quello di destra è $\langle \omega^k_j(X) s_k, s_i \rangle + \langle s_j, \omega^k_i(X) s_k \rangle = \omega^i_j(X) + \overline{\omega^j_i(X)}$. Quindi 1 implica 3. Se vale 3, allora l'@eq:lcc-metric vale per le sezioni del riferimento. Tutti e due i membri dell'@eq:lcc-metric cambiano nello stesso modo quando $s$ o $u$ viene moltiplicato per una funzione, quindi la formula vale per tutte le sezioni.

*3 implica 2.* Siano $y$ e $z$ le componenti di due sezioni parallele lungo $c$ in un riferimento ortonormale, e sia $B = \omega(c')$. Allora $\dot{y} = -By$ e $\dot{z} = -Bz$. Quindi $\frac{d}{dt} \sum_i y^i \bar{z}^i = -\sum_{i,j} (B^i_j + \overline{B^j_i}) \, y^j \bar{z}^i = 0$.

*2 implica 1.* Sia $c$ una curva con $c'(0) = X_p$. Trasporta una base ortonormale di $E_p$ lungo $c$. Per 2 si ottengono sezioni parallele ortonormali $u_i(t)$. Scrivi $s = y^i u_i$ e $u = z^i u_i$ lungo $c$. Allora $\langle s, u \rangle = \sum_i y^i \bar{z}^i$, e $D_t s = \dot{y}^i u_i$, $D_t u = \dot{z}^i u_i$. La derivata della somma in $0$ è l'@eq:lcc-metric in $p$.
:::

::: solution exr:lcc-stereographic-frame
1. Scrivi $\theta^1 = e^u dx$ e $\theta^2 = e^u dy$ con $u = \log 2 - \log(1 + x^2 + y^2)$. Allora $d\theta^1 = -u_y e^u \, dx \wedge dy$ e $d\theta^2 = u_x e^u \, dx \wedge dy$. La forma $\omega^2_1 = u_x \, dy - u_y \, dx$ soddisfa l'@eq:lcc-cartan-first. Quindi
$$ \omega^2_1 = \frac{2(y \, dx - x \, dy)}{1 + x^2 + y^2} , \qquad d\omega^2_1 = (u_{xx} + u_{yy}) \, dx \wedge dy = -\frac{4 \, dx \wedge dy}{(1 + x^2 + y^2)^2} = -\theta^1 \wedge \theta^2 . $$
2. Per l'@eq:lcc-sphere-curvature, $d\omega^2_1 = \Omega^2_1 = -\theta^1 \wedge \theta^2$ per ogni riferimento ortonormale, poiché un cambio di orientamento moltiplica tutti e due i membri per $-1$. Supponi che esista un riferimento su tutto $S^2$. Allora $\omega^2_1$ è una $1$-forma su $S^2$, e $\int_{S^2} d\omega^2_1 = 0$ per il @thm:stk-stokes. Ma $\theta^1 \wedge \theta^2$ è $\pm$ la forma d'area con segno costante. Quindi l'integrale è $\pm 4\pi$, una contraddizione.
:::

::: solution exr:lcc-critical-hessian
1. Per l'@eq:lcc-hessian, $\operatorname{Hess} f(X, Y) = X(Yf) - df(\nabla_X Y)$, e $df_p = 0$. Quindi in $p$ vale $X(Yf)$, che non contiene la metrica.
2. Sia $f(x) = x$. Per la metrica $dx^2$ l'hessiana è $0$. Per $h(x)^2 dx^2$ il simbolo è $h'/h$, quindi $\operatorname{Hess} f(\partial_x, \partial_x) = -h'/h$. Le scelte $h = e^x$ e $h = e^{-x}$ danno $-1$ e $1$.
:::

::: solution exr:lcc-product
Siano $X, X'$ sollevate da $M$ e $Y, Y'$ da $N$. Tutte le parentesi $[X, Y]$ si annullano, e $\langle X, X' \rangle$ è costante lungo $N$. Per l'@eq:lcc-koszul, $\nabla_X X'$ è il sollevamento del campo su $M$, $\nabla_Y Y'$ è il sollevamento del campo su $N$, e $\nabla_X Y = \nabla_Y X = 0$. Per esempio, $2 \langle \nabla_X X', Y \rangle = -Y \langle X, X' \rangle = 0$.

Quindi $R(X, Y) X' = \nabla_X \nabla_Y X' - \nabla_Y \nabla_X X' = 0 - 0$, poiché $\nabla_X X'$ è sollevata da $M$. Allo stesso modo $R(X, Y) Y' = 0$. I campi sollevati generano ogni spazio tangente, quindi $R(X, Y) = 0$.
:::

::: solution exr:lcc-conformal
1. Nell'@eq:lcc-koszul per $g'$, il primo termine è $X(e^{2u} \langle Y, Z \rangle) = e^{2u} \big( X \langle Y, Z \rangle + 2(Xu) \langle Y, Z \rangle \big)$, e così via. Dividi per $2e^{2u}$:
$$ \langle \nabla'_X Y, Z \rangle = \langle \nabla_X Y, Z \rangle + (Xu) \langle Y, Z \rangle + (Yu) \langle Z, X \rangle - (Zu) \langle X, Y \rangle . $$
Poiché $Zu = \langle \operatorname{grad} u, Z \rangle$, questa è l'@eq:lcc-conformal.
2. Solo per $u$ costante. Se le connessioni coincidono, poni $X = Y$ con $\langle X, X \rangle = 1$ in un punto: $2(Xu) X = \operatorname{grad} u$. Il prodotto scalare con $X$ dà $2 Xu = Xu$, quindi $Xu = 0$ per ogni versore.
:::

::: solution exr:lcc-same-curves
Per la @prop:lcc-affine, $A(X, Y) = \nabla'_X Y - \nabla_X Y$ è un tensore. Le torsioni coincidono, quindi $A(X, Y) - A(Y, X) = 0$. Sia $v \in T_pM$. In una carta, $D_t c' = 0$ è un'equazione differenziale del secondo ordine per $c$, quindi ha una soluzione vicino a $t = 0$ con $c'(0) = v$. Per l'ipotesi vale anche $D'_t c' = 0$. Per l'@eq:lcc-along-chart, $0 = D'_t c' - D_t c' = A(c', c')$. Quindi $A(v, v) = 0$ per ogni $v$. Allora $2A(v, w) = A(v + w, v + w) - A(v, v) - A(w, w) = 0$.
:::

::: solution exr:lcc-parallel-sections
1. Fissa $p$. Una sezione parallela $s$ soddisfa $s(c(1)) = P_c \, s(p)$ per ogni curva $c$ da $p$. Quindi $s \mapsto s(p)$ è un'applicazione lineare iniettiva $\mathcal{P} \to E_p$.
2. Se $\nabla$ è piatta, allora $E$ con la sua connessione è $M \times \mathbb{R}^r$ per il @thm:lcc-flat-bundles, poiché il gruppo fondamentale è banale. Le sezioni costanti danno $\dim \mathcal{P} = r$. Viceversa, siano $s_1, \dots, s_r$ una base di $\mathcal{P}$. Per la parte 1 i valori sono indipendenti in ogni punto. Quindi formano un riferimento parallelo, e $\nabla$ è piatta per il @thm:lcc-flat.
3. Il nastro di Möbius con $\rho(1) = -1$. Una sezione parallela avrebbe $s(p) = -s(p)$.
:::

::: solution exr:lcc-line-bundle
1. Per l'@exr:lcc-parallel-sections esiste una sezione parallela non nulla. Non ha zeri, perché $P_c$ è un isomorfismo. Una sezione priva di zeri è un riferimento del fibrato in rette.
2. La curvatura $\Omega$ di una connessione metrica su un fibrato in rette è puramente immaginaria. Quindi $\Omega = i \, d\beta$ con la $1$-forma reale $\beta = \operatorname{Im} \alpha$. La connessione $\nabla' = \nabla - i\beta$ è metrica e per l'@eq:lcc-structure la sua curvatura è $\Omega - i \, d\beta = 0$. Usa la parte 1.
:::

::: solution exr:lcc-small-square
Usa le coordinate $(\sigma, \tau)$ sul quadrato del piano, con $p = (0, 0)$. Prendi una base di $E_p$, trasportala lungo $\tau = 0$, poi da ogni punto $(\sigma, 0)$ nella direzione $\tau$. In questo riferimento $\omega(\partial_\tau) = 0$ ovunque, e $\omega(\partial_\sigma) = 0$ per $\tau = 0$. Quindi $(\omega \wedge \omega)(\partial_\sigma, \partial_\tau) = 0$, e l'@eq:lcc-structure dà
$$ \Omega(\partial_\sigma, \partial_\tau) = -\partial_\tau \big( \omega(\partial_\sigma) \big) , \qquad \omega(\partial_\sigma)(\sigma, \tau) = -\int_0^\tau \Omega(\partial_\sigma, \partial_\tau)(\sigma, \tau') \, d\tau' . $$
Quindi sul lato $\tau = t$ si ha $\omega(\partial_\sigma) = -t \, \Omega_p(X, Y)$ a meno di termini del secondo ordine. Il trasporto lungo i primi due lati e lungo l'ultimo è l'identità in questo riferimento. Sul terzo lato la curva ha velocità $-\partial_\sigma$, quindi $\dot{y} = \omega(\partial_\sigma) y$ rispetto al tempo $s$. Questo dà $y \mapsto y - st \, \Omega_p(X, Y) y$ a meno di termini del terzo ordine.

L'altro verso dà l'applicazione inversa, $1 + st \, R(X, Y)$ al terzo ordine. Per il primo verso, sulla sfera con $X = \partial_\varphi$ e $Y = \partial_\theta$, @eq:lcc-sphere-curvature dà $e_1 \mapsto e_1 + st \sin\varphi \, e_2$. Questa è la rotazione della @fig:lcc-loop.
:::

::: solution exr:lcc-lie-group
1. Per campi invarianti a sinistra $\langle Y, Z \rangle$ è costante, e $c \langle [X, Y], Z \rangle + c \langle Y, [X, Z] \rangle = 0$, come nella dimostrazione della @prop:lcc-biinvariant. Quindi $\nabla^c$ è metrica. La torsione è $c[X, Y] - c[Y, X] - [X, Y] = (2c - 1)[X, Y]$.
2. Per l'identità di Jacobi $[X, [Y, Z]] - [Y, [X, Z]] = [[X, Y], Z]$. Quindi
$$ R(X, Y) Z = c^2 [[X, Y], Z] - c[[X, Y], Z] = (c^2 - c) [[X, Y], Z] . $$
Si annulla per $c = 0$ e $c = 1$. Per nessun altro $c$ si annulla su ogni $G$, poiché $[[X, Y], Z] \ne 0$ per opportuni $X, Y, Z$ su $\mathrm{SU}(2)$. Per $c = \frac{1}{2}$ vale $-\frac{1}{4} [[X, Y], Z]$.
3. Per $c = 0$ una base di campi invarianti a sinistra è parallela. Per $c = 1$ prendi campi invarianti a destra. Sia $Z = h^j E_j$ con $E_j$ invarianti a sinistra, e sia $X$ invariante a sinistra. Allora $\nabla^1_X Z = (Xh^j) E_j + h^j [X, E_j] = [X, Z]$. Questo è $0$ per un $Z$ invariante a destra, perché i flussi di $X$ e $Z$ sono moltiplicazioni a destra e a sinistra, che commutano.
:::

::: solution exr:lcc-ambrose-singer
1. Il fibrato $F^*E$ sul quadrato è banale, con una forma di connessione $\omega$. Il trasporto lungo il bordo è $e^{-\int \omega}$ sul bordo, e $\int_{\partial} \omega = \int F^* \Omega$ per il teorema di Stokes. Tre lati sono curve costanti con trasporto $1$. Quindi $P_c^{\pm 1} = \exp \int F^*\Omega$, dove il segno dipende dal verso del lato superiore.
2. Una curva da $q$ seguita dopo $c$ è una curva da $p$. Questo dà la prima affermazione. Trasporta una base di $\mathfrak{h}_q$ lungo le semirette da $q$ in una carta. Si ottiene un riferimento liscio degli spazi $\mathfrak{h}_x$ vicino a $q$. Quindi formano un sottofibrato liscio di $\operatorname{End} E$ che il trasporto conserva. Per la @prop:lcc-from-transport, $\nabla_X$ manda le sue sezioni nelle sue sezioni. Quindi per una sezione $A$ di esso la curvatura di $\operatorname{End} E$ dà $[R(X, Y), A]$, per la regola 4 della @prop:lcc-induced, con valori nel sottofibrato. Quindi $[R(u, v), A] \in \mathfrak{h}_q$ per $A \in \mathfrak{h}_q$. Coniuga con $P_c$: allora $[P_c^{-1} R(u, v) P_c, A] \in \mathfrak{h}_p$ per $A \in \mathfrak{h}_p$.
3. Prendi il riferimento dell'@exr:lcc-small-square per la connessione su $F^*E$, nelle coordinate $(\sigma, \tau) \in [0, 1]^2$. In esso $\omega(\partial_\tau) = 0$ e $\omega(\partial_\sigma) = -\int_0^\tau \Omega(\partial_\sigma, \partial_\tau) \, d\tau'$. Il riferimento è trasportato da $p$ lungo le curve, quindi in tale riferimento ogni valore di $\Omega$ è un'applicazione $P^{-1} R(u, v) P \in \mathfrak{h}_p$. Quindi $\omega(\partial_\sigma) \in \mathfrak{h}_p$. Sul lato superiore il trasporto da $\sigma = 0$ è la matrice $Y(\sigma)$ con $Y' = -\omega(\partial_\sigma) Y$ e $Y(0) = 1$. Per la parte 2 e la @prop:lgp-subalgebra il gruppo $H$ esiste: è la foglia per $1$ dei piani $g \, \mathfrak{h}_p$ (la dimostrazione completa è in [@lee2013]). L'inversa soddisfa $(Y^{-1})' = Y^{-1} \omega(\partial_\sigma)$, quindi la sua velocità sta in questi piani. Quindi $Y^{-1}$ resta nella foglia $H$, e così pure $Y$. I lati $\sigma = 0$ e $\sigma = 1$ sono curve costanti in $M$, e il riferimento è costante lungo di essi. Quindi $P_c = Y(1) \in H$.
4. La parte 3 copre anche una curva liscia a tratti. Un cambio di parametro che si ferma agli angoli la rende liscia, e $P_c$ non cambia. Qui $\mathfrak{h}_p \subseteq \mathfrak{so}(2)$, che ha dimensione $1$. Se $R = 0$, allora $\operatorname{Hol}_p$ è $\{ 1 \}$. Se $R \ne 0$ in qualche punto, allora $\mathfrak{h}_p = \mathfrak{so}(2)$ e $\operatorname{Hol}_p = \mathrm{SO}(2)$.
:::

::: solution exr:lcc-weyl
1. Usa $X \langle Y, Z \rangle = \langle \nabla^\varphi_X Y, Z \rangle + \langle Y, \nabla^\varphi_X Z \rangle - 2\varphi(X) \langle Y, Z \rangle$ nella dimostrazione del @thm:lcc-levi-civita. La dimostrazione funziona con $X \langle Y, Z \rangle + 2\varphi(X) \langle Y, Z \rangle$ al posto di $X \langle Y, Z \rangle$. Come nell'@exr:lcc-conformal il risultato è
$$ \nabla^\varphi_X Y = \nabla_X Y + \varphi(X) Y + \varphi(Y) X - \langle X, Y \rangle \varphi^\sharp , $$
dove $\varphi^\sharp$ è il campo con $\langle \varphi^\sharp, Z \rangle = \varphi(Z)$. Viceversa questa connessione ha tutte e due le proprietà.
2. Per $V$ e $W$ paralleli lungo $c$, $\frac{d}{dt} \langle V, W \rangle = -2\varphi(c') \langle V, W \rangle$. Quindi tutti i prodotti scalari vengono moltiplicati per $e^{-2\int_c \varphi}$. Gli angoli restano, e le lunghezze vengono moltiplicate per $e^{-\int_c \varphi}$. Viceversa, supponi che il trasporto per $\nabla'$ moltiplichi $g$ per un fattore. Per la @prop:lcc-from-transport, per la sezione $g$ di $T^*M \otimes T^*M$ si ha $\nabla'_X g = \mu(X) \, g$ con un numero $\mu(X)$ in ogni punto. In un riferimento ortonormale $\mu(X) = \frac{1}{n} \sum_i (\nabla'_X g)(e_i, e_i)$, quindi $\mu$ è una $1$-forma liscia. Per la parte 1, $\nabla' = \nabla^\varphi$ con $\varphi = -\frac{1}{2} \mu$. Nessun'altra $\varphi$ è possibile, poiché $\nabla^\varphi g$ determina $\varphi$.
3. $\nabla^\varphi_X(e^{2u} g) = (2Xu - 2\varphi(X)) \, e^{2u} g$. Quindi la forma è $\varphi - du$, e $d(\varphi - du) = d\varphi$.
4. Se $d\varphi = 0$, allora $\varphi = du$ vicino a ogni punto. Per la parte 3 la forma che appartiene a $e^{2u} g$ è $0$. Quindi $\nabla^\varphi$ è metrica rispetto a $e^{2u} g$ e non ha torsione. Viceversa, se $\nabla^\varphi$ è la connessione di $e^{2u} g$, allora lì $\varphi - du = 0$.
:::

::: solution exr:lcc-ellipsoid
1. Con $300$ passi i due numeri coincidono fino a sei decimali.

| $p$ | Angolo | $p$ | Angolo |
| --- | --- | --- | --- |
| 0.6 | 0.156850 | 1.6 | 0.907580 |
| 0.8 | 0.267248 | 1.8 | 0.801095 |
| 1.0 | 0.437101 | 2.0 | 0.590360 |
| 1.2 | 0.656210 | 2.2 | 0.380879 |
| 1.4 | 0.847387 | 2.4 | 0.229550 |

2. È massimo per $p = 1.6$. La curvatura dell'ellissoide è massima agli estremi dell'asse più lungo, in $\varphi = \pi/2 = 1.571$ e $\theta = 0$ oppure $\theta = \pi$. Lì $K = 2^2/(1.5^2 \cdot 1^2) = 1.778$. Per l'integrale questo non basta, poiché cambia anche $dA$. Su questo ellissoide
$$ K \, dA = \frac{\sin\varphi}{3h^3} \, d\varphi \, d\theta , \qquad h^2 = \sin^2\varphi \Big( \frac{\cos^2\theta}{4} + \frac{\sin^2\theta}{2.25} \Big) + \cos^2\varphi . $$
Per ogni $\theta$ il primo fattore è simmetrico rispetto a $\varphi = \pi/2$ e decresce su tutti e due i lati, poiché $\sin\varphi$ decresce e $h$ cresce. I dieci dischi differiscono solo per uno spostamento in $\varphi$. Quindi il disco con $p$ più vicino a $\pi/2$ ha l'angolo maggiore, e questo è $p = 1.6$.
:::

::: solution exr:lcc-lean
Usa le due regole sei volte, a turno. Le sei uguaglianze danno $S(x, y, z) = -S(x, y, z)$.

```lean
example {V : Type*} [AddCommGroup V] [Module ℝ V] (S : V →ₗ[ℝ] V →ₗ[ℝ] V →ₗ[ℝ] ℝ)
    (h₁ : ∀ x y z, S x y z = S y x z) (h₂ : ∀ x y z, S x y z = -S x z y) : S = 0 := by
  ext x y z
  have a := h₂ x y z
  have b := h₁ x z y
  have c := h₂ z x y
  have d := h₁ z y x
  have e := h₂ y z x
  have f := h₁ y x z
  simp only [LinearMap.zero_apply]
  linarith
```
:::
