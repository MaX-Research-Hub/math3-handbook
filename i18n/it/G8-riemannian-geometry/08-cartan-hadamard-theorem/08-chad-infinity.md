---
title: La sfera all'infinito
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/08-chad-infinity.md
source_hash: "ea364ddf"
translator: agent
reviewed_by: ""
---

In una varietà di Hadamard ogni geodetica a velocità unitaria $c \colon [0, \infty) \to H$ è minima tra due qualsiasi dei suoi punti, quindi è una [[geodesic-ray|semiretta]]. Le semirette che restano insieme hanno lo stesso estremo.

::: definition def:chad-boundary (Punti all'infinito)
Due semirette $c, c'$ in $H$ sono *asintotiche* se $d(c(t), c'(t))$ è limitata per $t \ge 0$. Questa è una relazione di equivalenza. L'insieme $H(\infty)$ delle sue classi è la **sfera all'infinito** di $H$, e $c(\infty)$ è la classe di $c$.
:::

In $\mathbb{R}^n$ le semirette $t \mapsto x + tu$ e $t \mapsto x' + tu'$ sono asintotiche esattamente quando $u = u'$. Quindi un punto all'infinito è una direzione.

::: proposition prop:chad-rays (Una semiretta da ogni punto)
Sia $p \in H$ e $\xi \in H(\infty)$. Esiste esattamente una semiretta da $p$ nella classe $\xi$. Se $c$ è una semiretta in $\xi$, allora la semiretta $\sigma$ da $p$ soddisfa $d(\sigma(t), c(t)) \le d(p, c(0))$ per ogni $t \ge 0$.
:::

*Piano:* unisci $p$ ai punti $c(s)$ e fai tendere $s$ a $\infty$. La disuguaglianza del coseno mostra che le direzioni convergono.

::: proof
*Al più uno.* Se $\sigma, \sigma'$ sono semirette asintotiche da $p$, allora $d(\sigma(t), \sigma'(t))$ è convessa, limitata e vale $0$ in $t = 0$. Una funzione convessa limitata su $[0, \infty)$ non cresce, quindi è identicamente $0$.

*Convergenza.* Sia $D = d(p, c(0))$, sia $r_s = d(p, c(s))$ e sia $v_s \in T_pH$ il versore della geodetica $\sigma_s$ da $p$ a $c(s)$. Per la disuguaglianza triangolare $|r_s - s| \le D$. Sia $D < s < t$. Il triangolo $p, c(s), c(t)$ ha lati $r_s, r_t, t - s$. Poiché $2 \cos \gamma = 2 - |v_s - v_t|^2$ per l'angolo $\gamma$ tra $v_s$ e $v_t$, il @thm:chad-cosine dà $(t - s)^2 \ge (r_t - r_s)^2 + r_s r_t |v_s - v_t|^2$. Ora $(t - s) - (r_t - r_s) \le 2D$ e $(t - s) + (r_t - r_s) \le 2(t - s)$. Quindi
$$ |v_s - v_t|^2 \le \frac{4D(t - s)}{(s - D)(t - D)} \le \frac{4D}{s - D} . $$ {#eq:chad-cauchy}
Quindi $v_s$ converge per $s \to \infty$ a un versore $v$. Sia $\sigma(u) = \exp_p(uv)$.

*La classe.* Le geodetiche $\tau \mapsto \sigma_s(r_s \tau)$ e $\tau \mapsto c(s\tau)$ su $[0, 1]$ hanno distanza $D$ in $\tau = 0$ e $0$ in $\tau = 1$. Per la @prop:chad-convex in mezzo la distanza è al più $D$. Per $\tau = \frac{u}{s}$ ottieni $d(\sigma_s(u), c(u)) \le D + u|1 - \frac{r_s}{s}| \le D + \frac{uD}{s}$. Per $s \to \infty$ ottieni $d(\sigma(u), c(u)) \le D$.
:::

Quindi per ogni $p$ la sfera unitaria $S_pH = \{v \in T_pH : |v| = 1\}$ è in biiezione con $H(\infty)$ con $v \mapsto$ la classe di $t \mapsto \exp_p(tv)$. Dotiamo $H(\infty)$ della topologia per cui questa è un omeomorfismo.

::: proposition prop:chad-boundary-topology (La topologia)
La topologia di $H(\infty)$ non dipende da $p$. Quindi $H(\infty)$ è omeomorfa a $S^{n-1}$ e ogni isometria di $H$ vi agisce come omeomorfismo.
:::

::: proof
Siano $p, q \in H$ e $D = d(p, q)$. Per $v \in S_pH$ e $s > D$ sia $h_s(v) \in S_qH$ il versore in $q$ che punta verso $\exp_p(sv)$. Dipende continuamente da $v$. Per l'@eq:chad-cauchy, con $t \to \infty$ e con $q$ al posto di $p$, il suo limite $h(v)$ soddisfa $|h_s(v) - h(v)|^2 \le \frac{4D}{s - D}$ per ogni $v$. Quindi $h \colon S_pH \to S_qH$ è un limite uniforme di applicazioni continue, ed è continua. È il cambio di punto base. La sua inversa è il cambio da $q$ a $p$, che è continuo allo stesso modo.

Un'isometria $\varphi$ manda semirette asintotiche in semirette asintotiche. Con i punti base $p$ e $\varphi(p)$ agisce su $H(\infty)$ come $d\varphi_p \colon S_pH \to S_{\varphi(p)}H$.
:::

Nella @fig:chad-infinity le semirette di una stessa classe hanno lo stesso estremo.

::: figure fig:chad-infinity {fig=g8-chad-infinity width=1.0}
(a) Semirette di $\mathbb{H}^2$ da cinque punti nella stessa classe, con i punti agli istanti $0, 1, 2, 3$. Tendono a $\xi$. La semiretta tratteggiata da $p$ tende a $\eta$. La semiretta da $p$ a $\xi$ e quella che parte sopra hanno agli istanti da $0$ a $4$ le distanze $2.28$, $0.99$, $0.38$, $0.14$ e $0.055$. (b) Le semirette asintotiche nel piano sono parallele, con distanza costante.
:::

::: proposition prop:chad-ball-model (Spazio iperbolico)
Nel modello a palla di $\mathbb{H}^n$ ogni semiretta $c$ converge in $\mathbb{R}^n$ a un punto della sfera unitaria $S^{n-1}$. Due semirette sono asintotiche esattamente quando hanno lo stesso limite, e $c(\infty) \mapsto \lim c(t)$ è un omeomorfismo $\mathbb{H}^n(\infty) \to S^{n-1}$.
:::

::: proof
Le semirette dal centro $0$ della palla sono $\sigma(t) = \tanh(\frac{t}{2}) u$ con $|u| = 1$, e tendono a $u$. Sia $c$ una semiretta e $\sigma$ la semiretta asintotica da $0$, con $d(\sigma(t), c(t)) \le D$. Per l'@ex:rmet-hyperbolic-distance
$$ 2|\sigma(t) - c(t)|^2 = (\cosh d(\sigma(t), c(t)) - 1)(1 - |\sigma(t)|^2)(1 - |c(t)|^2) \le \cosh(D) \, (1 - |\sigma(t)|^2) \to 0 . $$
Quindi $c(t) \to u$. Due semirette sono asintotiche esattamente quando hanno lo stesso $\sigma$, cioè lo stesso $u$. Per il punto base $0$ l'applicazione $c(\infty) \mapsto u$ è l'identità di $S^{n-1}$, a meno del fattore per cui la metrica in $0$ differisce da quella di $\mathbb{R}^n$. Quindi è un omeomorfismo.
:::

L'azione all'infinito distingue le isometrie dell'@ex:chad-plane-isometries. Nel semipiano i punti all'infinito sono $\mathbb{R} \cup \{\infty\}$. L'applicazione $z \mapsto 4z$ fissa due di essi, $0$ e $\infty$, e $z \mapsto z + 1$ fissa solo $\infty$. L'applicazione $z \mapsto -1/z$ non fissa nessuno. Se la curvatura è al più $-1$, due punti all'infinito distinti sono gli estremi di una geodetica (@exr:chad-join). Nel piano solo direzioni opposte sono gli estremi di una geodetica, e allora di infinite geodetiche.

::: check chk:chad-infinity
1. Come agiscono le traslazioni di $\mathbb{R}^n$ su $\mathbb{R}^n(\infty)$?
2. Quanti punti ha $\mathbb{R}(\infty)$?
3. Sia $\varphi$ un'isometria assiale di $H$. Nomina due punti di $H(\infty)$ che fissa.
:::
