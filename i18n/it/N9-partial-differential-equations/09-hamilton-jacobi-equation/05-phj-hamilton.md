---
title: Il problema di Cauchy
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/05-phj-hamilton.md
source_hash: "0094b8fb"
translator: agent
reviewed_by: ""
---

D'ora in poi una variabile è il tempo. Siano dati $H \colon \mathbb{R}^n \to \mathbb{R}$ e $g \colon \mathbb{R}^n \to \mathbb{R}$. Il **problema di Cauchy per l'equazione di Hamilton-Jacobi** è
$$ u_t + H(\nabla u) = 0 \quad \text{in } \mathbb{R}^n \times (0, \infty) , \qquad u(x, 0) = g(x) . $$ {#eq:phj-cauchy}
La funzione $H$ si chiama hamiltoniana. I nomi vengono dalla meccanica, dove $H$ è un'energia e dipende anche da $x$. Il nostro esempio principale è $H(p) = \frac12 |p|^2$. In questa sezione le soluzioni sono regolari.

## Le equazioni di Hamilton

Supponi prima che $H = H(p, x)$ sia di classe $C^2$ e dipenda anche da $x$. L'equazione è l'@eq:phj-general nelle $n + 1$ variabili $(x, t)$, con $F = p_t + H(p, x)$, dove $p_t$ sta per la pendenza $u_t$. Il sistema dell'@eq:phj-system contiene $t' = 1$, quindi usiamo $t$ come parametro. Le altre equazioni sono
$$ x' = D_pH(p, x) , \qquad p' = -D_xH(p, x) , \qquad z' = p \cdot D_pH(p, x) - H(p, x) . $$ {#eq:phj-hamilton}
Per $z'$ abbiamo usato $p_t = -H$. Le prime due sono le equazioni di Hamilton della meccanica, con le posizioni $x$ e gli impulsi $p$. Il valore $z = u$ è allora un integrale lungo la traiettoria.

Nel problema dell'@eq:phj-cauchy $H$ non dipende da $x$. Quindi $p$ è costante lungo ogni caratteristica, e anche $x' = DH(p)$ è costante. La caratteristica che parte da $\xi$ ha $p = \nabla g(\xi)$, e
$$ x = X(\xi, t) = \xi + tDH(\nabla g(\xi)) , \qquad u = g(\xi) + t \big( p \cdot DH(p) - H(p) \big) . $$ {#eq:phj-lines}
Quindi le caratteristiche sono rette. Trasportano la pendenza invariata, e il valore varia a tasso costante.

::: proposition prop:phj-smooth (La soluzione regolare) {lean="none: needs the method of characteristics for the Hamilton-Jacobi equation, which Mathlib does not have"}
Siano $H, g \in C^2(\mathbb{R}^n)$, sia $V = DH \circ \nabla g$ e supponi che $\lVert DV(\xi) \rVert \le M$ per ogni $\xi \in \mathbb{R}^n$, con $M > 0$. Allora l'@eq:phj-cauchy ha una e una sola soluzione di classe $C^2$ su $\mathbb{R}^n \times [0, \frac1M)$. È data dall'@eq:phj-lines.
:::

::: proof
Esistenza. Sia $0 \le t < \frac1M$. L'applicazione $V$ è lipschitziana con costante $M$ (@cor:chain-convex-lipschitz). Per ogni $x$ l'applicazione $\xi \mapsto x - tV(\xi)$ è una contrazione di $\mathbb{R}^n$, e ha uno e un solo punto fisso (@thm:cmap-banach). Quindi $X(\cdot, t)$ è una biiezione di $\mathbb{R}^n$. La sua derivata $I + tDV$ è invertibile, poiché $|tDV w| \le tM|w| < |w|$ per $w \ne 0$. Per il @thm:inverse-function, applicato a $(\xi, t) \mapsto (X(\xi, t), t)$, l'inversa $\xi(x, t)$ è di classe $C^1$, anche in $t = 0$, perché lo stesso ragionamento vale per $-\frac1M < t < 0$.

Sia $p = \nabla g(\xi)$ e $Z(\xi, t) = g(\xi) + t(p \cdot DH(p) - H(p))$, e sia $u(x, t) = Z(\xi(x, t), t)$. Deriviamo $u(X, t) = Z$ rispetto a $\xi_j$. Poiché $\partial_j H(p) = DH(p) \cdot \partial_j p$, due termini si cancellano:
$$ \nabla u \cdot \partial_j X = p_j + t \big( \partial_j p \cdot DH(p) + p \cdot \partial_j V - \partial_j p \cdot DH(p) \big) = p_j + tp \cdot \partial_j V = p \cdot \partial_j X . $$
I vettori $\partial_j X$ formano una base, quindi $\nabla u = p = \nabla g(\xi(x, t))$. La derivata in $t$ dà $u_t + \nabla u \cdot V = p \cdot DH(p) - H(p)$, quindi $u_t = -H(p) = -H(\nabla u)$. Entrambe le derivate sono di classe $C^1$, quindi $u$ è di classe $C^2$, e $u(x, 0) = g(x)$.

Unicità. Sia $v$ un'altra soluzione di classe $C^2$, e $x(t)$ risolva $x' = DH(\nabla v(x, t))$ con $x(0) = \xi$. Come nella @prop:phj-characteristics, $\nabla v(x(t), t)$ è costante, e vale $\nabla g(\xi)$. Quindi $x(t) = X(\xi, t)$ finché esiste. Resta limitata, quindi esiste su $[0, \frac1M)$. Allora $\frac{d}{dt}v(x(t), t) = p \cdot DH(p) - H(p)$ e $v(X(\xi, t), t) = Z(\xi, t)$. Poiché $X(\cdot, t)$ è suriettiva, $v = u$.
:::

## La fine della soluzione regolare

In una dimensione il tempo esatto è già noto. Sia $u$ di classe $C^2$ e sia $w = u_x$. La derivata dell'equazione $u_t + H(u_x) = 0$ rispetto a $x$ è
$$ w_t + H'(w)w_x = 0 , \qquad w(x, 0) = g'(x) . $$ {#eq:phj-slope}
Questa è l'equazione del @thm:pfo-breaking con $a = H'$. Se $\inf (H' \circ g')'$ è negativo e finito, allora $w$ esiste fino a $T = -1/\inf (H' \circ g')'$, e nessuna soluzione $u$ di classe $C^2$ esiste su un intervallo più lungo. Fino a $T$ la soluzione è $u(x, t) = g(0) + \int_0^x w(y, t) \, dy - \int_0^t H(w(0, \tau)) \, d\tau$, poiché questa dà $u_x = w$ e $u_t = -H(w)$.

Per esempio, $H(p) = \frac12 p^2$ e $g(x) = \arctan x$ danno $w_t + ww_x = 0$ con $w(x, 0) = \frac{1}{1 + x^2}$, e $T = \frac{8}{3\sqrt3} = 1.5396$. In questo istante $u_{xx} = w_x$ non è più limitata, ma $0 < u_x \le 1$. Quindi possiamo sperare di proseguire $u$ come funzione continua con punti angolosi. L'esempio che segue mostra che cosa può fare un punto angoloso. La @sec:phj-hopf-lax ricava le sue formule.

::: example ex:phj-corners (Due punti angolosi nei dati)
Sia $n = 1$ e $H(p) = \frac12 p^2$. Per il dato $g(x) = |x|$ sia
$$ u(x, t) = \begin{cases} |x| - \frac t2 , & |x| \ge t , \\ \frac{x^2}{2t} , & |x| \le t . \end{cases} $$ {#eq:phj-ramp}
Per $|x| > t$ vale $u_t = -\frac12$ e $u_x = \pm 1$. Per $|x| < t$ vale $u_t = -\frac{x^2}{2t^2}$ e $u_x = \frac xt$. Quindi l'equazione è soddisfatta in entrambe le regioni. Sulle rette $|x| = t$ i valori e le pendenze coincidono, quindi $u$ è di classe $C^1$ per $t > 0$. Il punto angoloso del dato scompare subito.

Per il dato $g(x) = -|x|$ sia
$$ u(x, t) = -|x| - \tfrac t2 . $$ {#eq:phj-corner}
L'equazione è soddisfatta per $x \ne 0$. Il punto angoloso in $x = 0$ resta per sempre. La @fig:phj-corner mostra entrambe le soluzioni.
:::

::: figure fig:phj-corner {fig=n9-phj-corner width=0.95}
Due soluzioni di $u_t + \frac12 (u_x)^2 = 0$ agli istanti $t = 0, 1, 2$. (a) Il dato $g = |x|$, con un punto angoloso rivolto verso il basso. Per $t > 0$ è sostituito dalla parabola $\frac{x^2}{2t}$ su $|x| \le t$. (b) Il dato $g = -|x|$, con un punto angoloso rivolto verso l'alto. Il punto angoloso resta, e il grafico scende con velocità $\frac12$.
:::

Le caratteristiche spiegano la differenza. Per $g = |x|$ partono con velocità $u_x = -1$ a sinistra e $1$ a destra. Lasciano una regione vuota $|x| < t$, che le rette $x = pt$ con $|p| \le 1$ riempiono. Per $g = -|x|$ le caratteristiche si vengono incontro e finiscono nel punto angoloso.

::: check chk:phj-hamilton
1. Scrivi le equazioni di Hamilton per $H(p, x) = \frac12 p^2 + x$ con $n = 1$, e risolville.
2. Sia $H(p) = \frac12 p^2$ e sia $g \in C^2(\mathbb{R})$ convessa con $g''$ limitata. Per quanto tempo esiste la soluzione regolare?
:::
