---
title: Convessità
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/03-chad-convexity.md
source_hash: "19ed0f7f"
translator: agent
reviewed_by: ""
---

::: definition def:chad-hadamard-manifold (Varietà di Hadamard)
Una **varietà di Hadamard** è una varietà riemanniana completa, connessa e semplicemente connessa con $K \le 0$.
:::

In questo capitolo $H$ è una varietà di Hadamard di dimensione $n \ge 1$. Esempi sono $\mathbb{R}^n$, $\mathbb{H}^n$, i loro prodotti (@exr:chad-product) e il rivestimento universale di ogni $M$ completa connessa con $K \le 0$. Per il @thm:chad-cartan-hadamard due punti qualsiasi sono uniti da esattamente una geodetica $[0, 1] \to H$, e $d(p, \exp_p v) = |v|$. La chiamiamo *la geodetica da $x$ a $y$*. Per $x = y$ è costante. L'applicazione $(x, v) \mapsto (x, \exp_x v)$ da $TH$ a $H \times H$ è biiettiva e la sua derivata è invertibile. Quindi $\exp_x^{-1}(y)$ dipende in modo liscio da $x$ e $y$.

::: definition def:chad-convex-function (Insiemi e funzioni convessi)
Un sottoinsieme $C \subseteq H$ è *convesso* se contiene la geodetica tra due suoi punti qualsiasi. Una funzione $f \colon C \to \mathbb{R}$ su un insieme convesso è una **funzione geodeticamente convessa** se $f \circ c \colon [0, 1] \to \mathbb{R}$ è convessa per ogni geodetica $c \colon [0, 1] \to C$.
:::

Ogni geodetica di $H$ è minima, quindi qui non c'è scelta delle geodetiche. Su $H = \mathbb{R}^n$ queste sono le nozioni abituali. Una funzione liscia su $H$ è geodeticamente convessa esattamente se $\operatorname{Hess} f \ge 0$, poiché $(f \circ c)'' = \operatorname{Hess} f(c', c')$.

::: proposition prop:chad-convex (La distanza è convessa)
1. Per $p \in H$ la funzione $f = \frac{1}{2} d(p, \cdot)^2$ è liscia, e $\operatorname{Hess} f(w, w) \ge |w|^2$ per ogni vettore tangente $w$.
2. Siano $c_0, c_1 \colon I \to H$ geodetiche su un intervallo, ognuna a velocità costante. Allora $s \mapsto d(c_0(s), c_1(s))$ è convessa.
3. La funzione $d(p, \cdot)$ è geodeticamente convessa, e le palle chiuse sono convesse.
:::

*Piano:* metti le geodetiche da $c_0(s)$ a $c_1(s)$ in un'unica applicazione $F(s, t)$ e deriva due volte la sua energia. La curvatura entra con un segno.

::: proof
Sia $F(s, t) = \exp_{c_0(s)}(t \exp_{c_0(s)}^{-1} c_1(s))$ per $t \in [0, 1]$, sia $T = \partial_t F$ e $J = \partial_s F$, e scrivi $J' = D_t J$. Le curve $F(s, \cdot)$ sono geodetiche, quindi $D_t T = 0$, e $J$ è un campo di Jacobi lungo ognuna. Sia $D(s) = d(c_0(s), c_1(s)) = |T|$ ed $E = \frac{1}{2} D^2$. Per la variazione prima (@thm:rgeo-first-variation) $E' = \langle J, T \rangle |_{t=0}^{1}$. Per $t = 0$ e $t = 1$ il campo $J$ è la velocità di una geodetica, quindi lì $D_s J = 0$. Con $D_s T = J'$ e l'equazione di Jacobi ottieni
$$ E'' = \langle J, J' \rangle \Big|_{t=0}^{1} = \int_0^1 \big( |J'|^2 - \langle R(J, T)T, J \rangle \big) \, dt . $$ {#eq:chad-second}

Per la parte 1, sia $c_0 = p$ costante e $c_1$ una geodetica con $c_1'(0) = w$. Allora $f(c_1(s)) = E(s)$, e $f$ è liscia. Per $s = 0$ si ha $J(0) = 0$ e $J(1) = w$, quindi $\operatorname{Hess} f(w, w) = E''(0) = \langle J(1), J'(1) \rangle$. Se $c_1(0) = p$, allora $J(t) = tw$, e il valore è $|w|^2$. Altrimenti $u = |J|$ è convessa su $[0, 1]$ con $u(0) = 0$, per la @prop:jac-nonpositive. Per $w \ne 0$ questo dà $u'(1) \ge u(1)$, quindi $\langle J, J' \rangle(1) = u(1) u'(1) \ge |w|^2$.

Per la parte 2, sia $D(s) > 0$. Poiché $D_t T = 0$, vale $E' = \int_0^1 \langle J', T \rangle \, dt$. Quindi $|E'| \le D \, (\int_0^1 |J'|^2 dt)^{1/2}$, e $D' = E'/D$ soddisfa $D'^2 \le \int_0^1 |J'|^2 dt$. Da $E'' = D'^2 + D D''$ segue
$$ D D'' \ge - \int_0^1 \langle R(J, T)T, J \rangle \, dt \ge 0 . $$ {#eq:chad-distance}
Quindi $D$ è convessa su ogni intervallo in cui è positiva. Supponi che $D > \ell$ in un punto tra $a$ e $b$, dove $\ell$ è la funzione lineare con i valori di $D$ in $a$ e $b$. Sull'intervallo più grande attorno a questo punto con $D > \ell$ si ha $D > \ell \ge 0$, quindi lì $D$ è convessa, e coincide con $\ell$ agli estremi. Questo dà $D \le \ell$, e questa è una contraddizione.

Per la parte 3 prendi $c_0 = p$ costante. Se $d(p, c(0)) \le r$ e $d(p, c(1)) \le r$, allora $d(p, c(t)) \le r$ per la convessità.
:::

::: example ex:chad-hessian (Dove la limitazione è ottimale)
In $\mathbb{R}^n$ si ha $\operatorname{Hess} f(w, w) = |w|^2$. In $\mathbb{H}^n$ sia $\gamma$ la geodetica a velocità unitaria da $p$ a un punto alla distanza $r$. Per $w \perp \gamma'$ il campo di Jacobi ha $|J|$ proporzionale a $\sinh(rt)$ su $[0, 1]$. Quindi $\operatorname{Hess} f$ ha autovalore $1$ nella direzione $\gamma'$, e $r \coth r \ge 1$ sul complemento ortogonale. Sulla sfera unitaria $\sin$ sostituisce $\sinh$, e l'autovalore $r \cot r$ è minore di $1$. Per $r > \frac{\pi}{2}$ è negativo (@exr:chad-sphere-square).
:::

La @fig:chad-convex mostra l'enunciato 2 per due geodetiche di $\mathbb{H}^2$.

::: figure fig:chad-convex {fig=g8-chad-convex width=1.0}
(a) Due geodetiche $c_0$ e $c_1$ di $\mathbb{H}^2$ a velocità unitaria e i segmenti tra $c_0(s)$ e $c_1(s)$ per $s = -2, \dots, 2$. Partono alla distanza $1$. (b) La distanza $d(c_0(s), c_1(s))$, continua, e la distanza con lo stesso punto di partenza nel piano, tratteggiata. Tutte e due le funzioni sono convesse. Per $s = 2$ i valori sono $1.333$ e $0.248$.
:::

## La disuguaglianza del coseno

Per tre punti $x, y, z$ il *triangolo* è formato dalle tre geodetiche che li uniscono. L'angolo in $z$ è l'angolo tra i vettori iniziali delle geodetiche da $z$ a $x$ e da $z$ a $y$, se $x, y \ne z$.

::: theorem thm:chad-cosine (Disuguaglianza del coseno e somma degli angoli)
Siano $x, y, z \in H$ tre punti distinti, $a = d(z, x)$, $b = d(z, y)$, $c = d(x, y)$, e sia $\gamma$ l'angolo in $z$.

1. $c^2 \ge a^2 + b^2 - 2ab \cos \gamma$.
2. I tre angoli sono al più gli angoli di un triangolo nel piano con lati $a, b, c$. La loro somma è al più $\pi$.
3. Se i punti non stanno su un'unica geodetica, e vale l'uguaglianza nella parte 1 oppure la somma è $\pi$, allora il triangolo delimita un triangolo piatto. Più precisamente, sia $\Delta$ il triangolo nel piano con lati $a, b, c$. Allora esiste un'applicazione $\Phi \colon \Delta \to H$ con $d(\Phi(u), \Phi(v)) = |u - v|$ che manda i vertici in $x, y, z$. È un embedding e la sua immagine è totalmente geodetica.
:::

La dimostrazione della parte 1 richiede una disuguaglianza, cioè l'@eq:chad-expand per punti al posto di vettori:
$$ |\exp_z^{-1}(x) - \exp_z^{-1}(y)| \le d(x, y) \qquad \text{per ogni } x, y, z \in H . $$ {#eq:chad-log}
Infatti sia $c$ la geodetica da $x$ a $y$ e sia $u = \exp_z^{-1} \circ c$. Per l'@eq:chad-expand si ha $|u'| \le |c'|$, quindi $u$ è una curva di lunghezza al più $d(x, y)$.

::: proof
Per la parte 1, i vettori $v = \exp_z^{-1}(x)$ e $w = \exp_z^{-1}(y)$ hanno lunghezze $a$ e $b$ e angolo $\gamma$. Quindi l'@eq:chad-log è l'enunciato, elevato al quadrato.

Per la parte 2, i lati soddisfano le disuguaglianze triangolari, quindi esiste un triangolo nel piano con lati $a, b, c$. Sia $\bar{\gamma}$ il suo angolo tra $a$ e $b$. Allora $a^2 + b^2 - 2ab \cos \bar{\gamma} = c^2 \ge a^2 + b^2 - 2ab \cos \gamma$, quindi $\gamma \le \bar{\gamma}$. Lo stesso vale in $x$ e $y$, e $\bar{\alpha} + \bar{\beta} + \bar{\gamma} = \pi$.

Per la parte 3, una somma di $\pi$ dà $\gamma = \bar{\gamma}$, quindi vale l'uguaglianza nella parte 1. I punti $0, v, w$ non stanno su un'unica retta, perché i punti $x, y, z$ non stanno su un'unica geodetica. Sia $\Delta \subset T_zH$ il triangolo con vertici $0, v, w$. Mostriamo che $\Phi = \exp_z|_\Delta$ ha le proprietà enunciate.

*Il terzo lato.* Sia $c$ la geodetica da $x$ a $y$ e $u = \exp_z^{-1} \circ c$. La lunghezza di $u$ è al più $d(x, y) = |v - w|$. Quindi $u$ percorre il segmento da $v$ a $w$, e $|u'(s)| = |c'(s)|$ per ogni $s$. La velocità è costante, quindi $u(s) = v + s(w - v)$.

*Gli altri punti.* Sia $J(t) = \partial_s \exp_z(t u(s))$ per un $s$ fissato. Questo è un campo di Jacobi lungo $t \mapsto \exp_z(tu(s))$ con $J(0) = 0$, $J'(0) = u'$ e $|J(1)| = |c'(s)| = |u'|$. La funzione $|J|$ è convessa, quindi $|J(t)| \le t|J(1)| = t|u'|$, e vale sempre $|J(t)| \ge t|u'|$. Quindi $\exp_z$ conserva la lunghezza del vettore $tu'$ nel punto $tu(s)$. Per il lemma di Gauss (@thm:rgeo-gauss-lemma) conserva lì la lunghezza di $u(s)$ e il prodotto scalare di $u(s)$ e $tu'$. Questi due vettori generano il piano di $\Delta$. Quindi $\exp_z$ conserva le lunghezze di tutti i vettori tangenti a $\Delta$.

*Distanze.* L'immagine di un segmento di $\Delta$ ha la lunghezza del segmento. Quindi $d(\Phi(u_1), \Phi(u_2)) \le |u_1 - u_2|$, e l'@eq:chad-log dà la disuguaglianza opposta. Quindi l'immagine di un segmento è una curva minima a velocità costante, e quindi una geodetica. Così $\Phi$ è iniettiva e manda le rette di $\Delta$ in geodetiche di $H$. Questo dimostra che l'immagine è totalmente geodetica.
:::

Se i punti stanno su un'unica geodetica, gli angoli sono $0$, $0$ e $\pi$, con somma $\pi$ in ogni $H$. Sulla sfera la disuguaglianza si inverte: un triangolo con tre angoli retti ha somma $\frac{3\pi}{2}$.

::: example ex:chad-equilateral (Due triangoli nel piano iperbolico)
La Sezione 8.9 dà $\cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma$ per $\mathbb{H}^2$. Per $a = b = 1$ e $\gamma = 60°$ il terzo lato è $c = 1.11633$, mentre nel piano è $1$. Il triangolo con tre lati $1$ ha tre angoli di $52.643°$, con somma $157.93°$.
:::

::: check chk:chad-convexity
1. Perché la dimostrazione della parte 2 della @prop:chad-convex richiede un argomento aggiuntivo per due geodetiche che si incontrano?
2. Trova una varietà completa con $K = 0$ e un punto $p$ per cui $\frac{1}{2}d(p, \cdot)^2$ non è liscia.
3. In $\mathbb{H}^2$, un triangolo può avere angoli $90°$, $60°$ e $30°$?
:::
