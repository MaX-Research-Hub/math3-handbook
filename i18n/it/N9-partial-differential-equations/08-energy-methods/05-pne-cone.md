---
title: Velocità finita
source: content/N9-partial-differential-equations/08-energy-methods/05-pne-cone.md
source_hash: "27e4a3b8"
translator: agent
reviewed_by: ""
---

Una lampada lampeggia a $300$ metri di distanza. Per un microsecondo nessuno qui può saperlo. La formula di Kirchhoff lo mostra in $\mathbb{R}^3$, e l'energia lo mostra in ogni dimensione. L'idea è di misurare l'energia in una palla che si rimpicciolisce con velocità $1$. Nessuna onda è abbastanza veloce da entrare dall'esterno.

## L'energia in un cono

Sia $x_0 \in \mathbb{R}^n$ e $t_0 > 0$. Il *cono all'indietro* con vertice $(x_0, t_0)$ è l'insieme di tutti gli $(x, t)$ con $0 \le t \le t_0$ e $|x - x_0| \le t_0 - t$. Indichiamo con $B_r$ la palla aperta di centro $x_0$ e raggio $r$. L'energia di $u$ nella fetta al tempo $t$ è
$$ e(t) = \frac12 \int_{B_{t_0 - t}} \big( u_t^2 + |\nabla u|^2 \big) \, dx , \qquad 0 \le t \le t_0 . $$ {#eq:pne-cone-energy}

::: theorem thm:pne-cone (Velocità finita con l'energia) {lean="none: needs the divergence theorem on a truncated cone for the energy identity, which Mathlib does not have"}
Sia $n \ge 1$, sia $\Omega \subseteq \mathbb{R}^n$ aperto con $\bar B_{t_0} \subset \Omega$, e sia $u$ di classe $C^2$ su $\Omega \times [0, t_0]$. Supponi che valga $u_{tt} = \Delta u$ nel cono all'indietro.

1. La funzione $e$ non cresce. Per $0 < t < t_0$
$$ e'(t) = -\frac12 \int_{\partial B_{t_0 - t}} \big( u_t^2 + |\nabla u|^2 - 2 u_t \, \partial_\nu u \big) \, dS \le 0 . $$ {#eq:pne-cone-rate}
2. Se $u = u_t = 0$ su $\bar B_{t_0}$ in $t = 0$, allora $u = 0$ in tutto il cono.
:::

::: proof
Il piano: la palla si rimpicciolisce, e questo toglie l'energia che sta sul bordo. Attraverso il bordo entra energia, ma non più di quella tolta.

*Parte 1.* Sia $q = \frac12 (u_t^2 + |\nabla u|^2)$ e per $0 < t < t_0$ e $0 < r \le t_0$ sia $\Phi(r, t) = \int_{B_r} q(x, t) \, dx$. In coordinate polari (@thm:cvar-polar) $\Phi(r, t)$ è l'integrale su $0 < s < r$ di $\int_{\partial B_s} q \, dS$, che è continuo in $s$. Quindi $\partial_r \Phi = \int_{\partial B_r} q \, dS$. Per il @thm:mct-parameter-derivative $\partial_t \Phi = \int_{B_r} q_t \, dx$. Entrambi sono continui in $(r, t)$. Nel cono
$$ q_t = u_t \, u_{tt} + \nabla u \cdot \nabla u_t = u_t \, \Delta u + \nabla u \cdot \nabla u_t = \operatorname{div} ( u_t \nabla u ) . $$ {#eq:pne-local-balance}
Poiché $e(t) = \Phi(t_0 - t, t)$, la regola della catena e il teorema della divergenza nella palla danno
$$ e'(t) = -\int_{\partial B_{t_0 - t}} q \, dS + \int_{\partial B_{t_0 - t}} u_t \, \partial_\nu u \, dS , $$
cioè l'@eq:pne-cone-rate. La funzione integranda è $\ge 0$, perché
$$ 2 |u_t \, \partial_\nu u| \le 2 |u_t| \, |\nabla u| \le u_t^2 + |\nabla u|^2 . $$ {#eq:pne-flux}
Quindi $e' \le 0$ su $(0, t_0)$. Le derivate di $u$ sono continue fino a $t = 0$ e $t = t_0$, quindi $e$ è continua su $[0, t_0]$ e lì non cresce.

*Parte 2.* Qui $\nabla u = 0$ e $u_t = 0$ su $B_{t_0}$ in $t = 0$, quindi $e(0) = 0$. Poiché $0 \le e(t) \le e(0)$, ottieni $u_t = 0$ nel cono. Se $(x, t)$ è nel cono, allora anche $(x, s)$ lo è per $0 \le s \le t$. Quindi $u(x, t) = u(x, 0) + \int_0^t u_t(x, s) \, ds = 0$.
:::

La @fig:pne-cone mostra questo bilancio. Il vettore $-u_t \nabla u$ è il flusso dell'energia. La sua grandezza è al più la densità $q$, quindi l'energia si muove al più con velocità $1$. Quello che esce dalla palla non va perso: è all'esterno. Nell'esempio della figura $e$ scende in due gradini, poiché $g'^2$ ha due gobbe, una su ogni lato di $x = 0$. Attraversano il bordo una dopo l'altra, e per $t = \frac12$ metà dell'energia è uscita.

::: figure fig:pne-cone {fig=n9-pne-cone width=0.95}
(a) Il cono all'indietro per $n = 1$, con vertice $(0, 1)$. Le fette si rimpiccioliscono con velocità $1$, e l'energia può uscire attraverso il bordo ma non entrare. (b) L'energia $e(t)$ nelle fette per $u = \frac12 (g(x + t) + g(x - t))$ con $g(x) = e^{-10x^2}$, divisa per $e(0)$. Per confronto c'è l'energia nell'intervallo fisso $(-1, 1)$, nella stessa scala.
:::

::: definition def:pne-finite-speed (Velocità finita di propagazione) {lean="none: an informal name for the property that waves move with at most a speed, not a definition to state"}
Un'equazione di evoluzione ha **velocità finita di propagazione** se esiste un numero $c$ con la seguente proprietà. Per ogni $x_0$ e $t_0 > 0$, due soluzioni con gli stessi dati nella palla $|x - x_0| \le c \, t_0$ hanno lo stesso valore in $(x_0, t_0)$.
:::

La differenza di due soluzioni di classe $C^2$ di $u_{tt} = \Delta u$ soddisfa la parte 2 del teorema, quindi l'equazione delle onde ha velocità finita, con $c = 1$ nelle nostre unità (@fig:pne-influence). Per l'equazione del calore non esiste un $c$ di questo tipo, nemmeno tra le soluzioni limitate (@def:pht-infinite-speed). Per dati che differiscono nella palla, la parte 1 confronta le due soluzioni: l'energia della differenza in $B_{t_0 - t}$ è al più la sua energia in $B_{t_0}$ al tempo iniziale.

::: figure fig:pne-influence {fig=n9-pne-influence width=0.95}
Due soluzioni di $u_{tt} = u_{xx}$ che partono da ferme, ai tempi $t = 0$, $0.4$ e $0.8$. La prima parte con $g(x) = e^{-8x^2}$ e la seconda con $g(x) + 0.7 \, \beta(x)$. Qui $\beta(x) = \big( 1 - 4 (x - \frac32)^2 \big)^3$ per $1 < x < 2$ e $\beta = 0$ altrove. I dati coincidono per $|x| \le 1$, e le soluzioni coincidono per $|x| \le 1 - t$, la parte in ombra.
:::

::: corollary cor:pne-support (Onde a supporto compatto) {lean="none: needs the energy inequality on cones for the wave equation, which Mathlib does not have"}
Sia $u$ una soluzione di classe $C^2$ di $u_{tt} = \Delta u$ su $\mathbb{R}^n \times [0, T]$, e sia $u = u_t = 0$ per $|x| > R$ in $t = 0$. Allora $u(x, t) = 0$ per $|x| > R + t$, e l'energia $E(t)$ su $\mathbb{R}^n$ è finita e costante.
:::

::: proof
Se $|x| > R + t$, la palla chiusa di centro $x$ e raggio $t$ non contiene nessun punto con $|y| \le R$. Quindi la parte 2 del teorema dà $u(x, t) = 0$. Sia $U$ la palla $|x| < R + T + 1$. Vicino a $\partial U$ vale $u = 0$ per ogni $t$, quindi l'@eq:pne-wave-energy dà $E' = 0$.
:::

## Il problema di Cauchy in tre dimensioni

::: corollary cor:pne-wave-r3 (Il problema di Cauchy per l'equazione delle onde in $\mathbb{R}^3$) {lean="none: needs Kirchhoff's formula and the energy inequality on cones, which Mathlib does not have"}
Sia $T > 0$. Sia $X$ l'insieme di tutte le coppie $(g, h)$ con $g \in C^3(\mathbb{R}^3)$, $h \in C^2(\mathbb{R}^3)$ e $g$, $\nabla g$, $h$ limitate, munito della distanza
$$ \sup |g - \tilde g| + \sup |\nabla g - \nabla\tilde g| + \sup |h - \tilde h| . $$ {#eq:pne-distance}
Sia $Y$ l'insieme delle funzioni limitate di classe $C^2$ su $\mathbb{R}^3 \times [0, T]$, munito della distanza $\sup |u - \tilde u|$. Allora il problema $u_{tt} = \Delta u$, $u(\cdot, 0) = g$, $u_t(\cdot, 0) = h$ è ben posto nel senso della @def:pcl-well-posed. La sua soluzione è la formula di Kirchhoff, e la distanza di due soluzioni in $Y$ è al più $\max(1, T)$ volte la distanza dei loro dati.
:::

::: proof
*Esistenza.* Per il @thm:pwv-kirchhoff l'@eq:pwv-kirchhoff dà una soluzione di classe $C^2$. È limitata per l'@eq:pwv-kirchhoff-bound: $|u(x, t)| \le \sup |g| + t \sup |\nabla g| + t \sup |h|$.

*Unicità.* La differenza di due soluzioni ha dati nulli. Per $0 < t_0 \le T$ la parte 2 del @thm:pne-cone dice che è $0$ in $(x_0, t_0)$, per ogni $x_0$.

*Dipendenza dai dati.* L'equazione è lineare. Quindi $u - \tilde u$ è la soluzione relativa a $(g - \tilde g, h - \tilde h)$, e la stima vale per questa soluzione con $t \le T$.
:::

Questo è il terzo traguardo del libro, dopo la palla e il problema di Cauchy per il calore. Qui l'unicità non richiede nessuna stima su $u$ all'infinito. Per il calore una stima è necessaria (@thm:pht-tychonoff). Il cono fa la differenza: ciò che accade lontano non ha il tempo di arrivare.

::: check chk:pne-cone
1. Sia $u_{tt} = 4 \Delta u$ in $\mathbb{R}^2$. Su quale insieme due coppie di dati devono coincidere affinché le soluzioni coincidano in $((0, 0), 3)$?
2. Sia $n = 1$. Dimostra che $e' = 0$ per ogni $t$ nell'@eq:pne-cone-rate solo se $u$ è costante nel cono.
3. Un'onda di classe $C^2$ in $\mathbb{R}^n$ ha $h = 0$ e $g = 5$ per $|x| \le 2$. Quanto vale $u(0, t)$ per $t \le 2$?
:::
