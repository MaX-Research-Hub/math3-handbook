---
title: Integrali dalla simmetria
source: content/C8-classical-mechanics/05-symmetry-noether/01-symn-opening.md
source_hash: "79b8df68"
translator: agent
reviewed_by: ""
---

Perché un campo che non cambia per traslazioni lungo $z$ conserva la componente $z$ della quantità di moto? Nella forma newtoniana la risposta è breve. La forza lungo $z$ è $-\partial U/\partial z = 0$, quindi $mz'' = 0$. La forma lagrangiana di questo ragionamento vale per ogni coordinata, anche per un angolo [@landau1976, §7; @arnold1989, Capitolo 3].

## Coordinate cicliche

Sia $(Q, L)$ un [[lagrangian-system|sistema lagrangiano]] e $q = (q^1, \dots, q^n)$ una carta di $Q$, con la carta naturale $(q, v)$ di $TQ$. La funzione
$$ p_i = \frac{\partial L}{\partial v^i} $$ {#eq:symn-momentum}
è la momento coniugato della coordinata $q^i$. Per un punto di massa $m$ con $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$ e coordinate cartesiane, $p_i = mv^i$ è una componente della quantità di moto abituale.

::: definition def:symn-cyclic (Coordinata ciclica)
La coordinata $q^1$ di una carta è una **coordinata ciclica** di $L$ se $\partial L/\partial q^1 = 0$ nella carta naturale. Si dice anche coordinata ignorabile. La velocità $v^1$ può comunque comparire in $L$.
:::

::: lean def:symn-cyclic
:::

::: proposition prop:symn-cyclic (Il momento di una coordinata ciclica)
Sia $q^1$ una coordinata ciclica di $L$. Allora $p_1$ è costante lungo ogni moto, purché il moto resti nella carta. Viceversa, supponi che $L$ non dipenda da $t$, che la matrice $W = (\partial^2L/\partial v^i\partial v^j)$ sia invertibile su $TQ$ e che $p_1$ sia costante lungo ogni moto nella carta. Allora $q^1$ è ciclica.
:::

::: proof
Lungo un moto, l'equazione di Lagrange @eq:lagm-lagrange per $i = 1$ è
$$ \frac{dp_1}{dt} = \frac{\partial L}{\partial q^1}(q, q', t) . $$ {#eq:symn-p-rate}
Se $q^1$ è ciclica, il secondo membro è $0$. Per il viceversa, prendi un punto qualsiasi $(q_0, v_0)$ della carta naturale. Per la @prop:lagm-second-order-field da quel punto parte un moto. Per questo moto il primo membro dell'@eq:symn-p-rate è $0$ all'istante iniziale, quindi $\partial L/\partial q^1 = 0$ in $(q_0, v_0)$.
:::

::: lean prop:symn-cyclic
:::

Quando $W$ è invertibile, i moti sono le curve integrali di un campo $Z$ su $TQ$ (@prop:lagm-second-order-field). Allora una funzione su $TQ$ che è costante lungo ogni moto è una [[first-integral|primo integrale]] di $Z$ nel senso della @def:exu-first-integral. Spesso diciamo in breve integrale, anche per funzioni che dipendono da $t$.

## Traslazioni e rotazioni

*Traslazioni.* Sia $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$ e supponi che $U$ non cambi per traslazioni lungo $z$. Allora $z$ è ciclica e $p_z = mz'$ è costante. Se $U$ non cambia per tutte le traslazioni nel piano $(y, z)$, due componenti della quantità di moto sono costanti.

*Rotazioni.* Prendi le coordinate polari $x = r\cos\theta$, $y = r\sin\theta$ nel piano e un'energia potenziale $U(r)$. Per l'@eq:nwtn-polar-velocity,
$$ L = \tfrac12m\bigl( r'^2 + r^2\theta'^2 \bigr) - U(r) , \qquad p_\theta = mr^2\theta' . $$ {#eq:symn-polar}
Il campo non cambia per rotazioni attorno all'origine, quindi l'angolo $\theta$ è ciclico. Il suo momento $p_\theta$ è il momento angolare $M$ dell'@eq:nwtn-m-polar. La @fig:symn-cyclic mostra un moto in tutte e due le carte.

::: figure fig:symn-cyclic {fig=c8-symn-cyclic width=1.0}
Un moto nel campo centrale $U = \frac12r^2$, con $m = 1$. (a) Nel piano, con alcune delle sue posizioni a intervalli di tempo uguali. (b) Lo stesso moto nella carta polare. Una traslazione verticale della curva in (b) dà un altro moto, poiché $\theta$ non compare in $L$. L'angolo cresce lentamente dove $r$ è grande, e $r^2\theta'$ è costante.
:::

Quindi il momento coniugato a un angolo è un momento angolare, e quello coniugato a una lunghezza è una quantità di moto ordinaria. Le due leggi sono un'unica legge, vista in due carte. La scelta della carta conta: nelle coordinate cartesiane né $x$ né $y$ è ciclica nell'@eq:symn-polar, e la stessa simmetria è difficile da vedere.

::: example ex:symn-two-shifts (Due corpi su una retta)
Siano due punti su una retta che si attraggono a vicenda, con $L = \frac12m_1v_1^2 + \frac12m_2v_2^2 - U(x_1 - x_2)$. Nessuna coordinata è ciclica. Usa la posizione relativa $x = x_1 - x_2$ e $X = x_2$. Le velocità sono $v_1 = x' + X'$ e $v_2 = X'$, quindi $X$ non compare in $L$, e
$$ p_X = m_1(x' + X') + m_2X' = m_1v_1 + m_2v_2 . $$
La quantità di moto totale è costante. La nuova coordinata $X$ muove i due punti insieme, ed è questa la simmetria del sistema.
:::

::: pitfall pit:symn-momentum (Il momento non è sempre $mv$)
Per una carica nel campo magnetico $\mathbf{B} = B\mathbf{e}_3$, prendi $\mathbf{A} = B(0, x, 0)$ nell'@eq:lagm-charge-l e nessun campo elettrico. Allora $L = \frac12m\lvert\mathbf{v}\rvert^2 + eBxv_y$, e $y$ e $z$ sono cicliche. La costante relativa a $y$ è $p_y = my' + eBx$, e $my'$ varia. Calcola ogni volta $\partial L/\partial v^i$.
:::

Il metodo richiede una carta in cui la simmetria sposti una coordinata. Per una parte piccola di $Q$ una carta così esiste spesso, ma può essere difficile da trovare e di rado copre tutto $Q$. Nelle sezioni seguenti eliminiamo la carta. Partiamo dalle applicazioni, non dalle coordinate.

::: check chk:symn-opening
1. Sia $L = \frac12m(x'^2 + y'^2 + z'^2) - U(x^2 + y^2)$. Quali coordinate sono cicliche nella carta $(x, y, z)$ e quali nelle coordinate cilindriche $(r, \theta, z)$?
2. Sia $L = \frac12(1 + q_1^2)v_2^2 + \frac12v_1^2$. Trova la coordinata ciclica e il suo momento. La velocità $v_2$ è costante?
3. Un corpo cade con $L = \frac12mz'^2 - mgz$. La coordinata $z$ è ciclica? Come varia $p_z$?
:::
