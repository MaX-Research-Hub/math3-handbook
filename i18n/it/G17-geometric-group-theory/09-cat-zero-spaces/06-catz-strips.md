---
title: Strisce piatte
source: content/G17-geometric-group-theory/09-cat-zero-spaces/06-catz-strips.md
source_hash: "b090222c"
translator: agent
reviewed_by: ""
---

Se due geodetiche restano vicine, allora tra loro c'è una striscia piatta (@fig:catz-strip). In questa sezione una retta è una geodetica. Due rette $c, c'$ sono *parallele* se $d(c(t), c'(t))$ è limitata per $t \in \mathbb{R}$.

::: theorem thm:catz-flat-strip (Il teorema della striscia piatta)
Siano $c$ e $c'$ due rette parallele in uno spazio CAT(0) $X$. Dopo un cambio del parametro di $c'$ esiste un numero $D \geq 0$ tale che
$$ d(c(s), c'(t))^2 = D^2 + (s - t)^2 \qquad \text{per ogni } s, t \in \mathbb{R} . $$ {#eq:catz-strip}
Esiste un'isometria dalla striscia $\mathbb{R} \times [0, D] \subset E^2$ al più piccolo insieme convesso che contiene tutte e due le rette. Manda $(t, 0)$ in $c(t)$ e $(t, D)$ in $c'(t)$.
:::

::: figure fig:catz-strip {fig=g17-catz-strip width=1.0}
(a) Due rette parallele e la striscia fra loro. L'uguaglianza nella disuguaglianza triangolare sul segmento colorato mostra che l'applicazione dal piano della striscia conserva le distanze. (b) Tre rette parallele a due a due, con un cammino che le attraversa tutte. Uno spostamento $b$ nel passaggio da $c_1$ a $c_2$ renderebbe $c$ troppo corta.
:::

::: proof
*Le distanze tra le rette.* Per ogni $a \in \mathbb{R}$ la funzione $t \mapsto d(c(t + a), c'(t))$ è convessa e limitata su $\mathbb{R}$, quindi è costante. Quindi $d(c(s), c'(t))^2 = h(s - t)$ per una funzione continua $h$. Si ha $\sqrt{h(u)} \geq |u| - \sqrt{h(0)}$, quindi $h$ raggiunge un valore minimo $D^2$. Cambia il parametro di $c'$ in modo che $h(0) = D^2$. Allora $c(0)$ è il punto di $c$ più vicino a $c'(0)$, e la @prop:catz-projection dà $h(u) \geq D^2 + u^2$ per ogni $u$. Il quadrilatero $c(0), c(u), c'(u), c'(0)$ ha lati $|u|, D, |u|, D$ e diagonali i cui quadrati sono $h(-u)$ e $h(u)$. Per l'@eq:catz-four-points
$$ h(u) + h(-u) \leq 2D^2 + 2u^2 . $$
Quindi $h(u) = D^2 + u^2$, che è l'@eq:catz-strip. Se $D = 0$, allora $c = c'$. Sia $D > 0$.

*La striscia.* Per $\lambda \in [0, 1]$ sia $c_\lambda(t)$ il punto che divide $[c(t), c'(t)]$ nella frazione $\lambda$. Sia $\Phi(t, \lambda D) = c_\lambda(t)$. Prima dimostriamo che $\Phi$ non aumenta le distanze. Siano $p = (s, \lambda D)$ e $q = (t, \mu D)$. Per l'@eq:catz-strip il triangolo $c(s), c(t), c'(t)$ ha triangolo di confronto $(s, 0), (t, 0), (t, D)$. Quindi $d(c(s), \Phi(q)) \leq |(s, 0) - q|$, e allo stesso modo $d(c'(s), \Phi(q)) \leq |(s, D) - q|$. Il punto $\Phi(p)$ divide $[c(s), c'(s)]$ nella frazione $\lambda$. Con l'@eq:catz-fraction e l'@eq:catz-stewart ottieni $d(\Phi(p), \Phi(q)) \leq |p - q|$.

Ora sia $\lambda < \mu$. La retta per $p$ e $q$ incontra le due rette di bordo nei punti $P = (s_0, 0)$ e $Q = (t_0, D)$, nell'ordine $P, p, q, Q$. Quindi
$$ \begin{aligned} |P - Q| = d(\Phi(P), \Phi(Q)) &\leq d(\Phi(P), \Phi(p)) + d(\Phi(p), \Phi(q)) + d(\Phi(q), \Phi(Q)) \\ &\leq |P - p| + |p - q| + |q - Q| = |P - Q| . \end{aligned} $$
Tutte le disuguaglianze sono uguaglianze, quindi $d(\Phi(p), \Phi(q)) = |p - q|$. Per $\lambda = \mu$ l'affermazione segue per continuità.

*Il più piccolo convesso.* L'isometria $\Phi$ manda segmenti in geodetiche, e queste sono uniche in $X$. Quindi l'immagine della striscia è convessa. Un convesso che contiene $c$ e $c'$ contiene tutti i segmenti $[c(t), c'(t)]$, e quindi tutta l'immagine.
:::

Questo è il **teorema della striscia piatta**. In $\mathbb{H}^2$ la disuguaglianza nella parte 3 della @prop:catz-examples è stretta se i vertici non stanno su una stessa retta. Quindi $\mathbb{H}^2$ non contiene strisce piatte con $D > 0$, e le rette parallele hanno la stessa immagine.

## Tutte le rette parallele

Diciamo che due rette $c, c'$ sono *accoppiate* se l'@eq:catz-strip vale per loro senza cambio di parametro. Per il teorema, ogni retta parallela a $c$ è accoppiata a $c$ dopo esattamente un cambio di parametro. Due rette accoppiate a $c$ sono accoppiate tra loro? Gli spostamenti potrebbero sommarsi se passiamo da una retta all'altra. La dimostrazione seguente lo esclude con un solo cammino.

::: proposition prop:catz-product (Le rette parallele formano un prodotto)
Sia $c$ una retta in uno spazio CAT(0) $X$, e sia $X_c$ l'unione di tutte le rette parallele a $c$. Allora $X_c$ è convesso, ed esiste uno spazio CAT(0) $Y$ e un'isometria $Y \times \mathbb{R} \to X_c$ che manda gli insiemi $\{y\} \times \mathbb{R}$ sulle rette parallele a $c$. Se $X$ è completo, lo sono anche $X_c$ e $Y$.
:::

::: proof
*Nessuno spostamento.* Siano $c_1$ e $c_2$ accoppiate a $c$, con distanze $D_1$ e $D_2$. Sono parallele tra loro, quindi per il @thm:catz-flat-strip esistono $D_3 \geq 0$ e uno spostamento $b$ tali che $d(c_1(s), c_2(t))^2 = D_3^2 + (t - s + b)^2$. Poni $a = D_1 + D_2 + D_3$. Per $s \in \mathbb{R}$ considera i punti
$$ c(0) , \qquad c_1(D_1 s) , \qquad c_2((D_1 + D_3)s - b) , \qquad c(as - b) $$
(@fig:catz-strip). Per l'@eq:catz-strip le loro distanze consecutive sono $D_1\sqrt{1 + s^2}$, $D_3\sqrt{1 + s^2}$ e $D_2\sqrt{1 + s^2}$. Il primo e l'ultimo punto hanno distanza $|as - b|$. Quindi $a^2(1 + s^2) \geq (as - b)^2$, cioè
$$ a^2 \geq b^2 - 2abs \qquad \text{per ogni } s \in \mathbb{R} . $$
Quindi $ab = 0$. Se $a = 0$, allora $c_1 = c = c_2$ e $b = 0$. Quindi $b = 0$ in ogni caso, e $c_1$ e $c_2$ sono accoppiate.

*Il prodotto.* Sia $Y$ l'insieme di tutte le rette accoppiate a $c$, con distanza $d(c_1, c_2) = d(c_1(0), c_2(0))$. Poiché due qualsiasi di esse sono accoppiate, l'applicazione $(c_1, t) \mapsto c_1(t)$ è un'isometria da $Y \times \mathbb{R}$ a $X_c$. Siano $c_1, c_2 \in Y$. La striscia tra loro è formata da rette accoppiate a $c_1$. Per il primo passo, applicato alle rette accoppiate a $c_1$, queste sono accoppiate anche a $c$. Quindi $X_c$ contiene la striscia, ed è convesso. Inoltre $\{c'(0) : c' \in Y\}$ è convesso, quindi $Y$ è uno spazio CAT(0).

*Completezza.* Se $X$ è completo e $c_n \in Y$ è una successione di Cauchy, allora esistono i limiti $c_\infty(t) = \lim c_n(t)$, e $c_\infty$ è una retta accoppiata a $c$. Quindi $Y$ e $X_c$ sono completi.
:::

Per $X = E^n$ lo spazio $Y$ è $E^{n-1}$. Per $X = T \times \mathbb{R}$ con un albero $T$ e la retta $c = \{y\} \times \mathbb{R}$ è $T$.

::: corollary cor:catz-min (L'insieme dello spostamento minimo è un prodotto)
Sia $g$ un'isometria iperbolica di uno spazio CAT(0) $X$. Allora $\operatorname{Min}(g)$ è isometrico a $Y \times \mathbb{R}$ con uno spazio CAT(0) $Y$, e $g(y, t) = (y, t + \ell(g))$. Se un'isometria $h$ di $X$ commuta con $g$, allora $h$ manda $\operatorname{Min}(g)$ in se stesso, ed esistono un'isometria $h'$ di $Y$ e un numero $\tau(h)$ tali che $h(y, t) = (h'(y), t + \tau(h))$. Se $X$ è completo, lo è anche $Y$.
:::

::: proof
Per la @prop:catz-axis l'insieme $\operatorname{Min}(g)$ è l'unione delle rette $c$ con $gc(t) = c(t + \ell(g))$. Per due rette $c, c'$ di questo tipo la funzione $d(c(t), c'(t))$ ha periodo $\ell(g)$. Quindi è limitata, e $c, c'$ sono parallele. Fissa una retta $c$, e sia $X_c = Y_c \times \mathbb{R}$ come nella @prop:catz-product. Allora $\operatorname{Min}(g)$ è un'unione di insiemi $\{y\} \times \mathbb{R}$. Quindi è $Y \times \mathbb{R}$ con $Y \subseteq Y_c$, e $Y$ è convesso, poiché $\operatorname{Min}(g)$ è convesso. Se $X$ è completo, allora l'insieme chiuso $\operatorname{Min}(g)$ è completo, e lo è anche $Y$.

Sia $hg = gh$. Allora $hc$ è di nuovo una retta con $ghc(t) = hc(t + \ell(g))$. Quindi $h$ manda ogni retta $\{y\} \times \mathbb{R}$ in una retta $\{h'(y)\} \times \mathbb{R}$ e $(y, t)$ in $(h'(y), t + \tau_y)$. La distanza di due rette $y, y'$ è la distanza di $(y, 0)$ e $(y', 0)$, e solo punti con seconda coordinata uguale la realizzano. Poiché $h$ conserva le distanze, $h'$ è un'isometria e $\tau_y = \tau_{y'}$. Anche $h^{-1}$ commuta con $g$, quindi $h'$ è suriettiva.
:::

::: check chk:catz-strips
1. Quali rette sono parallele a una retta $c \subset T \times \{0\}$ nel prodotto di un albero $T$ e $\mathbb{R}$?
2. Sia $h$ la glissoriflessione dell'@ex:catz-isometries. Trova $Y$, $h'$ e $\tau(h)$ nel @cor:catz-min per $g = h$ e per $g = h^2$.
:::
