---
title: Curvatura parallela
source: content/G8-riemannian-geometry/11-symmetric-spaces/03-rsym-local.md
source_hash: "a644701c"
translator: agent
reviewed_by: ""
---

La simmetria in $p$ conserva il tensore di curvatura $R$ e la sua derivata $\nabla R$. Ma $\nabla R$ manda quattro vettori in uno, e $-1$ su tutti e cinque dà un segno. Quindi $\nabla R = 0$. Questa sezione mostra che $\nabla R = 0$ è anche sufficiente, vicino a ogni punto, e su tutto $M$ se $M$ è completa e semplicemente connessa.

::: definition def:rsym-locally-symmetric (Spazio localmente simmetrico)
Una varietà riemanniana $M$ è uno **spazio localmente simmetrico** se ogni $p \in M$ ha una palla normale sulla quale $\exp_p(v) \mapsto \exp_p(-v)$ è un'isometria.
:::

::: theorem thm:rsym-parallel-curvature (Simmetria e curvatura parallela)
Per una varietà riemanniana $M$ le condizioni seguenti sono equivalenti.

1. $M$ è localmente simmetrica.
2. $\nabla R = 0$.
3. Se $X, Y, Z$ sono campi paralleli lungo una geodetica, allora $R(X, Y)Z$ è parallelo.

Se valgono, allora $\exp_p(v) \mapsto \exp_p(-v)$ è un'isometria di ogni palla normale attorno a $p$.
:::

Il passo da $\nabla R = 0$ a un'isometria usa il metodo del @thm:jac-cartan, per due varietà. Diciamo che un'isometria lineare $I \colon T_xM \to T_{\bar{x}}\bar{M}$ *conserva la curvatura* se $I(R(u, v)w) = \bar{R}(Iu, Iv)Iw$ per ogni $u, v, w$.

::: lemma lem:rsym-local-map (Estensione a una palla normale)
Siano $M$ e $\bar{M}$ con $\nabla R = 0$ e $\nabla \bar{R} = 0$, e sia $I \colon T_qM \to T_{\bar{q}}\bar{M}$ un'isometria lineare che conserva la curvatura. Sia $B = \exp_q(B_\rho(0))$ una palla normale, e sia $\exp_{\bar{q}}$ definita su $B_\rho(0)$. Allora
$$ \varphi = \exp_{\bar{q}} \circ I \circ (\exp_q|_{B_\rho(0)})^{-1} \colon B \to \bar{M} $$
è un'isometria locale, e $d\varphi_x$ conserva la curvatura per ogni $x \in B$.
:::

::: proof
Sia $v \in B_\rho(0) \subset T_qM$, $\gamma(t) = \exp_q(tv)$ e $\bar{\gamma}(t) = \exp_{\bar{q}}(tIv)$ per $0 \le t \le 1$. Siano $P_t$ e $\bar{P}_t$ i trasporti paralleli lungo queste dal tempo $0$ al tempo $t$, e $I_t = \bar{P}_t \, I \, P_t^{-1}$. Poiché $\nabla R = 0$ e $\nabla \bar{R} = 0$, i trasporti paralleli conservano la curvatura. Quindi $I_t$ è un'isometria lineare che conserva la curvatura, e $I_t \gamma'(t) = \bar{\gamma}'(t)$.

Sia $J$ un campo di Jacobi lungo $\gamma$ con $J(0) = 0$. Poni $\bar{J}(t) = I_t J(t)$. L'applicazione $I_t$ manda campi paralleli in campi paralleli, quindi $\bar{J}'' = I_t J'' = -I_t(R(J, \gamma')\gamma') = -\bar{R}(\bar{J}, \bar{\gamma}')\bar{\gamma}'$. Quindi $\bar{J}$ è un campo di Jacobi con $\bar{J}(0) = 0$ e $\bar{J}'(0) = I J'(0)$. Per la @prop:jac-dexp si ha $J(1) = d(\exp_q)_v J'(0)$ e $\bar{J}(1) = d(\exp_{\bar{q}})_{Iv} I J'(0)$. Quindi $d\varphi(J(1)) = \bar{J}(1) = I_1 J(1)$. I vettori $J(1)$ riempiono lo spazio tangente in $x = \gamma(1)$, perché $\exp_q$ è un diffeomorfismo vicino a $v$. Quindi $d\varphi_x = I_1$.
:::

::: proof (Dimostrazione del @thm:rsym-parallel-curvature)
*1 implica 2.* Sia $s$ l'isometria vicino a $p$ con $ds_p = -1$. Conserva $\nabla R$, quindi $-(\nabla_u R)(v, w)z = (\nabla_{-u} R)(-v, -w)(-z) = (\nabla_u R)(v, w)z$ in $p$. Quindi $\nabla R = 0$ in $p$.

*2 e 3 sono equivalenti.* Per campi paralleli $X, Y, Z$ lungo $\gamma$, la derivata di $R(X, Y)Z$ è $(\nabla_{\gamma'} R)(X, Y)Z$. Ogni terna di vettori in un punto si ottiene così.

*2 implica 1.* Prendi $\bar{M} = M$, $\bar{q} = q = p$ e $I = -1$. Questa $I$ conserva la curvatura, poiché $R(-u, -v)(-w) = -R(u, v)w$. Per il @lem:rsym-local-map l'applicazione $\exp_p(v) \mapsto \exp_p(-v)$ è un'isometria locale di ogni palla normale $B$, ed è una biiezione di $B$.
:::

::: example ex:rsym-constant (Curvatura costante)
Se $K$ è costante e vale $k$, allora $R(X, Y)Z = k(\langle Y, Z \rangle X - \langle X, Z \rangle Y)$ per l'@eq:rcur-constant. Per campi paralleli $X, Y, Z$ questo è parallelo. Quindi ogni varietà con curvatura costante è localmente simmetrica, per esempio una superficie di genere $2$ con $K = -1$. Su una superficie, $\nabla R = 0$ dà $dK = 0$ con la stessa formula. Quindi una superficie connessa è localmente simmetrica esattamente quando $K$ è costante.
:::

## Dal locale al globale

Su una varietà completa e semplicemente connessa l'applicazione del lemma si estende lungo tutte le curve, e l'estremo non dipende dalla curva.

::: theorem thm:rsym-global (Isometrie globali)
Siano $M$ e $\bar{M}$ spazi localmente simmetrici, completi e connessi, e sia $M$ semplicemente connesso. Sia $L \colon T_pM \to T_{\bar{p}}\bar{M}$ un'isometria lineare che conserva la curvatura. Esiste allora un'unica isometria locale $\Phi \colon M \to \bar{M}$ con $\Phi(p) = \bar{p}$ e $d\Phi_p = L$. È un rivestimento. Se anche $\bar{M}$ è semplicemente connesso, $\Phi$ è un'isometria.

In particolare ogni spazio localmente simmetrico completo e semplicemente connesso è uno spazio simmetrico.
:::

*Idea:* i valori possibili di $d\Phi_x$, al variare di $x$, formano uno spazio che riveste $M$. Uno spazio semplicemente connesso ha una sezione per ogni punto dei suoi rivestimenti.

::: proof
Sia $E$ l'insieme di tutte le terne $(x, \bar{x}, I)$ con $x \in M$, $\bar{x} \in \bar{M}$ e $I \colon T_xM \to T_{\bar{x}}\bar{M}$ isometria lineare che conserva la curvatura. Sia $\pi(x, \bar{x}, I) = x$.

*$E$ è un rivestimento di $M$.* Per il @lem:rgeo-uniformly-normal ogni punto di $M$ ha un intorno $W$ e un $\varepsilon > 0$ tali che per ogni $q \in W$ l'insieme $\exp_q(B_\varepsilon(0))$ è una palla normale che contiene $W$. Possiamo supporre $W$ connesso. Sia $e = (q, \bar{q}, I) \in E$ con $q \in W$. Per il @lem:rsym-local-map esiste un'isometria locale $\varphi_e \colon W \to \bar{M}$ con $\varphi_e(q) = \bar{q}$ e $d(\varphi_e)_q = I$. Dà la sezione $\sigma_e(y) = (y, \varphi_e(y), d(\varphi_e)_y)$ su $W$. Se $\sigma_e$ e $\sigma_{e'}$ coincidono in un punto di $W$, allora $\varphi_e = \varphi_{e'}$ per il @thm:rgeo-isometry-rigidity. Quindi gli insiemi $\sigma_e(W)$ sono uguali o disgiunti, e insieme formano $\pi^{-1}(W)$. Dai a $E$ la topologia in cui tutte queste $\sigma_e$ sono omeomorfismi su insiemi aperti. Per la stessa rigidità le topologie relative a intorni $W$ diversi coincidono. Allora $\pi$ è un rivestimento.

*La sezione.* Poiché $M$ è semplicemente connesso, il @cor:covr-simply-connected-lift solleva $\mathrm{id} \colon M \to M$ a un'applicazione continua $\sigma \colon M \to E$ con $\sigma(p) = (p, \bar{p}, L)$. Vicino a ogni punto $\sigma$ coincide con una delle sezioni $\sigma_e$. Quindi la seconda componente di $\sigma$ è un'isometria locale $\Phi$ con $d\Phi_p = L$. È unica per il @thm:rgeo-isometry-rigidity, ed è un rivestimento per il @thm:hori-covering. Un rivestimento di uno spazio semplicemente connesso da parte di uno spazio connesso è un omeomorfismo.

Per l'enunciato finale prendi $\bar{M} = M$, $\bar{p} = p$ e $L = -1$.
:::

Quindi il rivestimento universale di uno spazio localmente simmetrico completo è uno spazio simmetrico. In uno spazio simmetrico semplicemente connesso le isometrie che fissano $p$ corrispondono alle isometrie lineari di $T_pM$ che conservano $R_p$.

::: example ex:rsym-lens (Uno spazio solo localmente simmetrico)
Sia $p \ge 3$, $\omega = e^{2\pi i/p}$, e sia $L(p, 1)$ il quoziente di $S^3 \subset \mathbb{C}^2$ per l'applicazione $x \mapsto \omega x$. Ha $K = 1$, quindi è localmente simmetrico. Il gruppo $\mathrm{U}(2)$ commuta con $\omega$ e agisce in modo transitivo su $S^3$, quindi $L(p, 1)$ è omogeneo.

Non è simmetrico. Supponi che ammetta una simmetria nella classe di un $x \in S^3$. Questa applicazione si solleva a un'isometria $S$ di $S^3$ con $S(x) = x$ e derivata $-1$ in $x$, quindi $S(y) = 2\langle x, y \rangle x - y$. Poiché $S$ è un sollevamento, manda ogni orbita di $\omega$ in un'orbita. Si ha $S(\omega x) = 2\cos(\frac{2\pi}{p})x - \omega x = \bar{\omega}x$. Per continuità esiste un $k$ tale che $S(\omega y) = \omega^k S(y)$ per ogni $y \in S^3$, e con $y = x$ ottieni $\omega^k = \bar{\omega}$. Ora sia $y$ ortogonale a $x$ e a $ix$. Allora $S(y) = -y$ e $S(\omega y) = -\omega y = \omega S(y)$. Quindi $\omega = \bar{\omega}$, e questa è una contraddizione.
:::

::: check chk:rsym-local
1. Lo stesso ragionamento con $-1$ mostra che $R = 0$?
2. Quale ipotesi del @thm:rsym-global non vale per $M = L(5, 1)$ e $L = -1$?
3. Una superficie compatta di genere $2$ con $K = -1$ è uno spazio simmetrico?
:::
