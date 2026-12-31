---
title: Assi
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/06-chad-axes.md
source_hash: "688386f3"
translator: agent
reviewed_by: ""
---

Un'isometria di $H$ senza punti fissi può spostare ogni punto lungo una retta, come fa una traslazione del piano. Per un'isometria $\varphi$ di $H$ sia $\delta_\varphi(x) = d(x, \varphi(x))$. Se $c$ è una geodetica, allora $\varphi \circ c$ è ancora una geodetica, quindi $\delta_\varphi$ è geodeticamente convessa per la @prop:chad-convex, 2.

::: definition def:chad-axial (Asse)
Un'isometria $\varphi$ di $H$ è un'**isometria assiale** se esistono una geodetica $c \colon \mathbb{R} \to H$ di velocità unitaria e un numero $\ell > 0$ tali che $\varphi(c(t)) = c(t + \ell)$ per ogni $t$. L'insieme $c(\mathbb{R})$ è allora un *asse* di $\varphi$.
:::

::: proposition prop:chad-axis (Spostamento minimo)
Sia $\varphi$ un'isometria di $H$.

1. Se $\delta_\varphi$ ha un valore minimo positivo e lo raggiunge in $x$, allora la geodetica per $x$ e $\varphi(x)$ è un asse di $\varphi$.
2. Se $\varphi$ ha un asse con il numero $\ell$, allora $\delta_\varphi \ge \ell$ su $H$, con uguaglianza esattamente sugli assi. Quindi $\varphi$ non ha punti fissi e tutti gli assi hanno lo stesso $\ell$.
3. Sia $M$ compatta e connessa con $K \le 0$. Ogni trasformazione di rivestimento del rivestimento universale diversa da $\mathrm{id}$ è assiale.
:::

::: proof
Per la parte 1, sia $\ell = \delta_\varphi(x) > 0$ e sia $c$ la geodetica di velocità unitaria con $c(0) = x$ e $c(\ell) = \varphi(x)$. Sia $m = c(\frac{\ell}{2})$. La curva che percorre $c$ da $m$ a $\varphi(x)$ e poi $\varphi \circ c$ da $\varphi(x)$ a $\varphi(m)$ ha lunghezza $\frac{\ell}{2} + \frac{\ell}{2} = \ell \le \delta_\varphi(m)$. Quindi è una curva minima e per il @cor:rgeo-shortest-is-geodesic non ha un angolo in $\varphi(x)$. Quindi $\varphi \circ c$ e $t \mapsto c(t + \ell)$ hanno la stessa velocità in $t = 0$ e coincidono.

Per la parte 2, sia $x \in H$, sia $c$ un asse e sia $D = d(x, c(0))$. Per $k \ge 1$ l'isometria $\varphi^k$ porta $c(0)$ in $c(k\ell)$. Quindi
$$ k\ell = d(c(0), \varphi^k(c(0))) \le D + d(x, \varphi^k(x)) + D \le 2D + k \, \delta_\varphi(x) . $$
Dividi per $k$ e fai tendere $k$ a $\infty$. Ottieni $\delta_\varphi(x) \ge \ell$. Su ogni asse $\delta_\varphi$ vale il suo numero, quindi tutti i numeri sono uguali. Se $\delta_\varphi(x) = \ell$, allora per la parte 1 esiste un asse per $x$.

Per la parte 3, la soluzione dell'@exr:hori-deck mostra che lo spostamento minimo è positivo e viene raggiunto. È quello della curva chiusa minima in una classe di omotopia libera. Ora usa la parte 1.
:::

::: example ex:chad-plane-isometries (Tre isometrie del piano iperbolico)
Sia $\mathbb{H}^2$ il semipiano superiore con $z = x + iy$. Per l'@eq:rmet-half-space-distance si ha $\sinh^2 \frac{d(z, w)}{2} = \frac{|z - w|^2}{4 \operatorname{Im} z \operatorname{Im} w}$.

Per $\varphi(z) = 4z$ ottieni $\sinh \frac{\delta(z)}{2} = \frac{3}{4} \cdot \frac{|z|}{y}$. Il valore minimo $\log 4 \approx 1.386$ è raggiunto esattamente sulla retta $x = 0$, che è il solo asse.

Per $\varphi(z) = z + 1$ ottieni $\sinh \frac{\delta(z)}{2} = \frac{1}{2y}$. Lo spostamento è positivo, ma tende a $0$ per $y \to \infty$. Non esiste un punto fisso né un asse.

L'isometria $\varphi(z) = -1/z$ ha il punto fisso $i$, quindi non ha assi.
:::

Lontano dall'asse lo spostamento è maggiore, come nella @fig:chad-axis.

::: figure fig:chad-axis {fig=g8-chad-axis width=0.8}
Un'isometria assiale di $\mathbb{H}^2$ con $\ell = 0.9$. Sposta i punti $y$ dell'asse di $0.9$ e il punto $x$ alla distanza $1$ dall'asse di $1.335$. I punti $\varphi^k(x)$ stanno su una curva a distanza costante dall'asse, che non è una geodetica.
:::

I quozienti dei primi due esempi mostrano la stessa differenza. La metrica $dr^2 + \cosh^2(r) \, d\theta^2$ su $\mathbb{R} \times S^1$ ha $K = -1$ e una sola geodetica chiusa a meno di parametrizzazione, la circonferenza $r = 0$. La metrica $dr^2 + e^{2r} d\theta^2$ ha $K = -1$ e nessuna geodetica chiusa (@exr:chad-no-closed). Tutti e due gli spazi sono completi con gruppo $\mathbb{Z}$ e nessuno dei due è compatto.

## Due assi

Una traslazione del piano ha infiniti assi, e sono paralleli. Il lemma seguente mostra che geodetiche parallele impongono curvatura $0$.

::: lemma lem:chad-flat-strip (Striscia piatta)
Siano $c_0, c_1 \colon \mathbb{R} \to H$ geodetiche di velocità unitaria tali che $d(c_0(s), c_1(s))$ sia limitata per $s \in \mathbb{R}$. Allora una traslazione del parametro di $c_1$ rende $c_1(s)$ il punto più vicino di $c_1(\mathbb{R})$ a $c_0(s)$ per ogni $s$, e la distanza $a = d(c_0(s), c_1(s))$ è costante. Se $a > 0$, esiste un'applicazione $F \colon \mathbb{R} \times [0, a] \to H$ con $F(s, 0) = c_0(s)$, $F(s, a) = c_1(s)$ e
$$ d(F(u), F(v)) = |u - v| \qquad \text{per ogni } u, v \in \mathbb{R} \times [0, a] . $$ {#eq:chad-strip}
Quindi l'immagine è una striscia piatta, regolare e totalmente geodetica.
:::

Questo è il **lemma della striscia piatta**. *Idea:* una funzione convessa limitata su $\mathbb{R}$ è costante. Quindi $E'' = 0$ nell'@eq:chad-second e tutti e due i termini dell'integrale si annullano.

::: proof
*La traslazione.* Per $b \in \mathbb{R}$ la funzione $D_b(s) = d(c_0(s), c_1(s + b))$ è convessa e $|D_b - D_0| \le |b|$. Quindi è limitata su $\mathbb{R}$ e quindi costante. Il numero $D_b$ dipende continuamente da $b$ e $D_b \ge |b| - D_0$. Quindi ha un valore minimo $a$. Trasliamo il parametro di $c_1$ in modo che questo accada per $b = 0$. Allora $d(c_0(s), c_1(s')) = D_{s' - s} \ge a = d(c_0(s), c_1(s))$ per ogni $s, s'$. Quindi $c_1(s)$ è il punto più vicino di $c_1(\mathbb{R})$ a $c_0(s)$ e $c_0(s)$ è il punto più vicino di $c_0(\mathbb{R})$ a $c_1(s)$. Se $a = 0$, le geodetiche coincidono. Sia $a > 0$.

*La striscia.* Sia $F(s, \cdot) \colon [0, a] \to H$ la geodetica di velocità unitaria da $c_0(s)$ a $c_1(s)$, con $T = \partial_t F$ e $J = \partial_s F$. Per il @cor:rgeo-perpendicular si ha $\langle J, T \rangle = 0$ in $t = 0$ e in $t = a$. La distanza è costante, quindi $E'' = 0$ nell'@eq:chad-second, applicata a $F(s, at)$. Tutti e due i termini sotto l'integrale sono almeno $0$, quindi $D_t J = 0$ e $\langle R(J, T)T, J \rangle = 0$. Da $D_t J = 0$ e $D_t T = 0$ segue che $|J|$ e $\langle J, T \rangle$ non dipendono da $t$. Quindi $J, T$ è ortonormale in ogni punto.

*Le rette danno geodetiche.* Vale $D_t T = 0$ e $D_s T = D_t J = 0$. Resta da mostrare che $D_s J = 0$. In un punto fisso la forma $w \mapsto \langle R(w, J)J, w \rangle$ è simmetrica ed è al più $0$, poiché $K \le 0$, ed è $0$ per $w = T$. Un vettore per cui una forma di questo tipo vale $0$ sta nel suo nucleo, quindi $R(T, J)J = 0$. Per l'@eq:jac-commute
$$ D_t D_s J = D_s D_t J + R(T, J)J = 0 . $$
Quindi $D_s J$ è parallelo lungo $F(s, \cdot)$. In $t = 0$ è $D_s c_0' = 0$, quindi è $0$ ovunque. Ora sia $u(\tau) = (s_0 + \alpha\tau, t_0 + \beta\tau)$ una retta nella striscia. La velocità di $F \circ u$ è $\alpha J + \beta T$, di lunghezza costante $|(\alpha, \beta)|$, e la sua derivata covariante è $0$. Quindi $F \circ u$ è una geodetica e ogni geodetica di $H$ è minima. Questa è l'@eq:chad-strip.
:::

La @fig:chad-strip mostra una striscia che proviene da un cilindro.

::: figure fig:chad-strip {fig=g8-chad-strip width=1.0}
(a) Una superficie di rotazione con $K \le 0$. Le due circonferenze spesse sono geodetiche chiuse e la parte in mezzo è un cilindro piatto. (b) La striscia tra due sollevamenti $c_0$ e $c_1$ delle circonferenze nel rivestimento universale. Tutti e due sono assi della stessa trasformazione di rivestimento. Fuori dalla striscia $K < 0$. Le linee sottili in quella regione hanno distanza costante dalla striscia. Non sono geodetiche.
:::

::: corollary cor:chad-one-axis (Due assi)
Due assi distinti di un'isometria di $H$ delimitano una striscia piatta. Se $K < 0$ su $H$, allora ogni isometria assiale ha esattamente un asse.
:::

::: proof
Sia $\varphi(c_i(t)) = c_i(t + \ell)$ per $i = 0, 1$, con lo stesso $\ell$ per la @prop:chad-axis. Allora $d(c_0(s), c_1(s))$ ha periodo $\ell$ in $s$. È continua, quindi è limitata, e si può applicare il @lem:chad-flat-strip. Una striscia di larghezza $a > 0$ ha un piano con $K = \langle R(J, T)T, J \rangle = 0$ in ogni suo punto.
:::

::: check chk:chad-axes
1. Quali traslazioni di $\mathbb{R}^2$ hanno l'asse $x$ come asse? Quali sono tutti i loro assi?
2. Una trasformazione di rivestimento del rivestimento universale di una varietà compatta $M$ con $K \le 0$ può avere lo spostamento $\delta(z)$ di $z \mapsto z + 1$?
3. Dove nella dimostrazione del lemma della striscia piatta si usa che $c_0$ e $c_1$ sono definite su tutto $\mathbb{R}$?
:::
