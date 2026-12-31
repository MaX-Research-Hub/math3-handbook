---
title: Energia
source: content/C8-classical-mechanics/02-lagrangian-mechanics/05-lagm-energy.md
source_hash: "8f299d69"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha dimostrato che $T + U$ è costante quando le forze hanno un potenziale. Un sistema lagrangiano ha solo una funzione $L$. Questa sezione ricava l'energia da $L$.

## La funzione energia

::: definition def:lagm-energy-function (Funzione energia)
La funzione energia di una lagrangiana $L$ è la funzione $E$ su $TQ$ (o su $TQ \times J$) data da
$$ E(q, v, t) = \sum_{i=1}^n v^i\frac{\partial L}{\partial v^i}(q, v, t) - L(q, v, t) $$ {#eq:lagm-energy}
in ogni carta naturale.
:::

La somma è la derivata di $s \mapsto L(p, sv, t)$ in $s = 1$. Questa non contiene coordinate, quindi $E$ è la stessa funzione in ogni carta.

::: theorem thm:lagm-energy (Conservazione dell'energia)
Lungo ogni moto di $(Q, L)$,
$$ \frac{d}{dt}E(q, q', t) = -\frac{\partial L}{\partial t}(q, q', t) . $$ {#eq:lagm-energy-rate}
Quindi se $L$ non dipende da $t$, allora $E$ è costante lungo ogni moto. Se inoltre la matrice $W$ è invertibile su $TQ$, allora $E$ è una [[first-integral|primo integrale]] del campo $Z$ della @prop:lagm-second-order-field.
:::

::: proof
Lungo un moto, la regola del prodotto e la regola della catena danno
$$ \frac{dE}{dt} = \sum_i (q^i)''\frac{\partial L}{\partial v^i} + \sum_i (q^i)'\frac{d}{dt}\frac{\partial L}{\partial v^i} - \sum_i\frac{\partial L}{\partial q^i}(q^i)' - \sum_i\frac{\partial L}{\partial v^i}(q^i)'' - \frac{\partial L}{\partial t} . $$
La prima e la quarta somma si cancellano. La seconda e la terza si cancellano per le equazioni di Lagrange. Ogni curva integrale di $Z$ è il sollevamento di un moto, quindi $E$ è costante su di essa.
:::

::: example ex:lagm-natural-energy (Sistemi naturali)
Sia $L = T - U$ con $T = \frac12\sum g_{ij}(q)v^i v^j$. Allora $\sum_i v^i\,\partial T/\partial v^i = 2T$, poiché $T(q, sv) = s^2T(q, v)$. Quindi $E = 2T - (T - U) = T + U$, l'energia totale del Capitolo 1. Poiché $T \ge 0$, un moto con energia $E$ resta dove $U \le E$. Il pendolo doppio della @fig:lagm-opening parte da fermo, quindi la sua energia è $E = -2\cos 2.5 - \cos 2 = 2.018434$. L'energia potenziale ha massimo $3$, quando tutte e due le aste sono verticali verso l'alto. Quindi il moto non si avvicina mai a quella posizione.
:::

::: example ex:lagm-one-degree (Un grado di libertà)
Sia $n = 1$ e $L = \frac12 a(q)v^2 - U(q)$ con $a > 0$. L'energia determina tutto il moto: $\frac12 a(q)q'^2 = E - U(q)$. Dove $q' > 0$, il tempo da $q_1$ a $q_2$ è
$$ t_2 - t_1 = \int_{q_1}^{q_2}\sqrt{\frac{a(q)}{2(E - U(q))}} \, dq . $$ {#eq:lagm-quadrature}
Per $a = m$ questo è l'integrale del Capitolo 1.
:::

::: pitfall pit:lagm-energy-not-t-plus-u (La funzione energia può non essere $T + U$)
Per la perlina sull'anello rotante, l'@eq:lagm-hoop dà
$$ E = \tfrac12 mR^2\bigl( q'^2 - \Omega^2\sin^2 q \bigr) - mgR\cos q = (T + U) - mR^2\Omega^2\sin^2 q . $$ {#eq:lagm-hoop-energy}
La funzione $L$ non dipende da $t$, quindi $E$ è costante. Ma $T + U = E + mR^2\Omega^2\sin^2 q$ varia con $q$. Il motore compie lavoro sulla perlina, come dice il @pit:lagm-moving-constraint. La formula $E = T + U$ richiede un'energia cinetica quadratica in $v$.
:::

::: check chk:lagm-energy
1. Trova la funzione energia di $L = \frac12 v^2 + a(q)v - U(q)$ su $\mathbb{R}$.
2. Un pendolo ha lunghezza $\ell(t)$, che una mano fa variare. Calcola $\partial L/\partial t$ per $L = \frac12 m(\ell^2v^2 + \ell'^2) + mg\ell\cos q$ in un istante con $\ell'' = 0$. Quando $E$ cresce?
3. La lagrangiana $L = \sqrt{1 + v^2}$ su $\mathbb{R}$ non è della forma $T - U$. Calcola $E$ e concludi che $q'$ è costante.
:::
