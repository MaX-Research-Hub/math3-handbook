---
title: Le equazioni di Hamilton
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/03-hmec-equations.md
source_hash: "2501daaf"
translator: agent
reviewed_by: ""
---

Le equazioni di Lagrange sono $n$ equazioni del secondo ordine per $q(t)$. Nelle variabili $(q, p)$ diventano $2n$ equazioni del primo ordine, e una sola funzione le dà tutte.

## La funzione hamiltoniana

::: definition def:hmec-hamiltonian-function (Funzione hamiltoniana)
Sia $L$ una lagrangiana iperregolare su $Q$ ed $E$ la sua funzione energia (@def:lagm-energy-function). La **funzione hamiltoniana** di $L$ è la funzione $H = E \circ (\mathbb{F}L)^{-1}$ su $T^*Q$. In una carta naturale
$$ H(q, p) = \sum_{i=1}^n p_iv^i - L(q, v) , \qquad \text{dove } v \text{ risolve } p = \frac{\partial L}{\partial v}(q, v) . $$ {#eq:hmec-hamiltonian}
Se $L$ dipende da $t$, dipende anche $H$.
:::

La funzione energia è $E = \sum v^i\,\partial L/\partial v^i - L$, quindi le due descrizioni coincidono. Se $v \mapsto L(q, v)$ è convessa come nella @prop:hmec-legendre-involution, allora $p \mapsto H(q, p)$ è la sua trasformata di Legendre. In tal caso la trasformata di $H$ restituisce $L$.

Per un sistema naturale $p = Wv$ e $T = \frac12v \cdot Wv$. Per l'@ex:hmec-quadratic,
$$ H(q, p) = \tfrac12p \cdot W(q)^{-1}p + U(q) , \qquad H = T + U . $$ {#eq:hmec-natural}

::: pitfall pit:hmec-express (H è funzione di q e p)
La formula $\sum p_iv^i - L$ dà $H$ solo dopo che $v$ è stato sostituito con la sua espressione in termini di $q$ e $p$. La derivata parziale $\partial H/\partial q^i$ si prende tenendo fisso $p$, e $\partial L/\partial q^i$ tenendo fisso $v$. Per $L = \frac12mr^2\theta'^2$ la prima è $\partial H/\partial r = -p_\theta^2/(mr^3)$ e la seconda è $mr\theta'^2 = p_\theta^2/(mr^3)$. Hanno segni opposti.
:::

## Le equazioni

::: theorem thm:hmec-hamilton-equations (Equazioni di Hamilton)
Sia $L$ una lagrangiana iperregolare su $Q$, che può dipendere da $t$, e sia $H$ la sua funzione hamiltoniana.

1. Una curva $q(t)$ in $Q$ è un moto di $L$ esattamente quando la curva $(q, p)(t) = \mathbb{F}L(q(t), q'(t))$ in $T^*Q$ soddisfa le **equazioni di Hamilton** in carte naturali:
    $$ \frac{dq^i}{dt} = \frac{\partial H}{\partial p_i} , \qquad \frac{dp_i}{dt} = -\frac{\partial H}{\partial q^i} , \qquad i = 1, \dots, n . $$ {#eq:hmec-hamilton}
2. Ogni soluzione $(q, p)(t)$ dell'@eq:hmec-hamilton è di questa forma. Quindi $q(t)$ è un moto, e $p = \mathbb{F}L(q, q')$.
3. Lungo ogni soluzione $dH/dt = \partial H/\partial t$, e nei punti corrispondenti $\partial H/\partial t = -\partial L/\partial t$. In particolare, $H$ è costante lungo ogni soluzione se $L$ non dipende da $t$.
:::

::: proof
Lavoriamo in una carta naturale. L'applicazione $(t, q, v) \mapsto (t, q, \partial L/\partial v)$ è liscia e biiettiva sulla sua immagine, e il determinante della sua derivata è $\det W \ne 0$. Quindi per il @thm:inverse-function la sua inversa è liscia, e ha la forma $(t, q, p) \mapsto (t, q, V(t, q, p))$. Allora
$$ H = \sum_j p_jV^j - L(t, q, V) , \qquad p_j = \frac{\partial L}{\partial v^j}(t, q, V) . $$
Deriviamo. In ogni derivata i termini con derivate di $V$ hanno come fattore $p_j - \partial L/\partial v^j = 0$. Ciò che resta è
$$ \frac{\partial H}{\partial p_i} = V^i , \qquad \frac{\partial H}{\partial q^i} = -\frac{\partial L}{\partial q^i} , \qquad \frac{\partial H}{\partial t} = -\frac{\partial L}{\partial t} , $$ {#eq:hmec-derivatives}
dove le derivate di $L$ sono valutate in $(t, q, V)$.

1. Sia $p(t) = \partial L/\partial v$ lungo $q(t)$. Allora $V = q'$, quindi la prima metà dell'@eq:hmec-hamilton vale per ogni curva $q(t)$. La seconda metà dice $\frac{d}{dt}\partial L/\partial v^i = \partial L/\partial q^i$ lungo la curva, e queste sono le equazioni di Lagrange @eq:lagm-lagrange.
2. Sia $(q, p)(t)$ una soluzione. La prima metà dice $q' = V(t, q, p)$, quindi $p = \mathbb{F}L(q, q')$. Ora si applica la parte 1.
3. Per la regola della catena e l'@eq:hmec-hamilton,
    $$ \frac{dH}{dt} = \sum_i \Bigl( \frac{\partial H}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial p_i}\frac{\partial H}{\partial q^i} \Bigr) + \frac{\partial H}{\partial t} = \frac{\partial H}{\partial t} . $$
    L'altra affermazione è nell'@eq:hmec-derivatives.
:::

La parte 3 è il @thm:lagm-energy in nuove variabili. Se $H$ non contiene $q^i$, la seconda metà dà subito $p_i' = 0$: il momento di una coordinata ciclica è una [[first-integral|primo integrale]].

N4 ha studiato i sistemi $\mathbf{x}' = J\nabla H(\mathbf{x})$ con $J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$ su aperti di $\mathbb{R}^{2n}$ (@def:lyap-hamiltonian). Per $\mathbf{x} = (q, p)$ queste sono le equazioni @eq:hmec-hamilton con un $H$ che non dipende da $t$. N4 ne ha preso la forma come dato. Ora sappiamo da dove viene: ogni lagrangiana iperregolare che non dipende da $t$ dà un sistema di questo tipo in ogni carta naturale.

::: example ex:hmec-pendulum (Il pendolo da L a H)
Sia $\nu > 0$ la pulsazione delle piccole oscillazioni di un pendolo di massa $m$ e lunghezza $\ell$. Allora $L = \frac12m\ell^2q'^2 + m\ell^2\nu^2\cos q$, come nell'@ex:lagm-pendulum, poiché l'accelerazione di gravità è $\ell\nu^2$. Calcoliamo in quattro passaggi.

1. Il momento è $p = m\ell^2q'$, il momento angolare rispetto al fulcro.
2. L'inversa è $q' = p/(m\ell^2)$.
3. Quindi $H = pq' - L = \dfrac{p^2}{2m\ell^2} - m\ell^2\nu^2\cos q$.
4. Le equazioni di Hamilton sono $q' = p/(m\ell^2)$ e $p' = -m\ell^2\nu^2\sin q$. Insieme danno $q'' = -\nu^2\sin q$. In unità di tempo con $\nu = 1$ questa è l'@eq:nwtn-pendulum.

Misuriamo il tempo in unità di $1/\nu$, il momento in unità di $m\ell^2\nu$ e l'energia in unità di $m\ell^2\nu^2$. Allora $H = \frac12p^2 - \cos q$, con $q' = p$ e $p' = -\sin q$. Questo è il sistema della @fig:hmec-opening.
:::

::: example ex:hmec-time (Una lagrangiana che dipende dal tempo)
Sia $L = e^{ct}\bigl( \frac12mv^2 - U(q) \bigr)$ sulla retta, con costanti $m > 0$ e $c > 0$. Allora $p = e^{ct}mv$ e
$$ H = e^{-ct}\frac{p^2}{2m} + e^{ct}U(q) . $$ {#eq:hmec-time}
Le equazioni di Hamilton sono $q' = e^{-ct}p/m$ e $p' = -e^{ct}U'(q)$. Eliminando $p$ ottieni $mq'' = -U'(q) - cmq'$. Questo è un punto con attrito. Quindi l'attrito può avere una funzione hamiltoniana, ma $H$ dipende dal tempo e $p$ non è $mv$. L'energia $\frac12mv^2 + U$ è $e^{-ct}H$, e diminuisce mentre il punto si muove.
:::

::: check chk:hmec-equations (Equazioni di Hamilton)
1. Risolvi le equazioni di Hamilton per $H = \frac12(p^2 + \nu^2q^2)$ con $q(0) = a$ e $p(0) = 0$. Lungo quale curva si muove $(q, p)$ e in quale verso?
2. Quale funzione $L(q, v)$ sulla retta ha come trasformata $H = \frac34\lvert p\rvert^{4/3} + U(q)$ in $v$? Questa $L$ è regolare?
3. Supponi che $H(q, p)$ non dipenda da $t$ e sia $z_*$ uno stato di quiete. Ogni soluzione che parte vicino a $z_*$ può tendere a $z_*$ al crescere di $t$?
:::
