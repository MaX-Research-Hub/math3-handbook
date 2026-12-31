---
title: Tempo ed energia
source: content/C8-classical-mechanics/05-symmetry-noether/05-symn-time.md
source_hash: "a5417ad8"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha dimostrato che l'energia è costante quando $L$ non dipende da $t$. Questa è una simmetria rispetto alle traslazioni temporali. Ma una traslazione temporale non è un'applicazione di $Q$. Aggiungiamo il tempo allo spazio delle configurazioni [@arnold1989, §20].

## Il tempo come coordinata

Sia $L$ una lagrangiana su $Q$ che può dipendere da $t$. Descrivi una curva in $Q$ con un parametro $\tau$ che può non essere il tempo: $q = q(\tau)$, $t = t(\tau)$ con $dt/d\tau > 0$. Questa è una curva nello spazio delle configurazioni esteso $Q \times \mathbb{R}$. Scrivi $(w, u)$ per la sua velocità $(dq/d\tau, dt/d\tau)$. La velocità in $Q$ è $w/u$, e $dt = u\,d\tau$. Quindi l'azione $\int L\,dt$ è l'integrale rispetto a $\tau$ di
$$ \hat{L}(q, t, w, u) = L\Bigl(q, \frac wu, t\Bigr)u , \qquad u > 0 . $$ {#eq:symn-extended}
Questa è una lagrangiana su $Q \times \mathbb{R}$, definita sulla parte aperta $u > 0$ del fibrato tangente. Le equazioni di Lagrange e la dimostrazione del @thm:symn-noether usano solo i valori della lagrangiana vicino alla curva sollevata, quindi valgono anche per $\hat{L}$.

::: proposition prop:symn-energy (L'energia è l'integrale delle traslazioni temporali)
1. Il momento coniugato alla coordinata $t$ è $\partial\hat{L}/\partial u = -E(q, w/u, t)$, con la funzione energia $E$ di $L$.
2. Una curva $q(t)$ è un moto di $(Q, L)$ esattamente quando, per ogni parametro $\tau$ con $dt/d\tau > 0$, la curva $(q(\tau), t(\tau))$ soddisfa le equazioni di Lagrange di $\hat{L}$.
3. Se $L$ non dipende da $t$, le traslazioni $h_s(q, t) = (q, t + s)$ lasciano invariata $\hat{L}$, e il loro integrale di Noether è $-E$.
:::

::: proof
1. La regola della catena e la @def:lagm-energy-function danno, posto $v = w/u$,
$$ \frac{\partial\hat{L}}{\partial u} = L - \sum_i \frac{w^i}{u}\frac{\partial L}{\partial v^i} = L - \sum_i v^i\frac{\partial L}{\partial v^i} = -E , \qquad \frac{\partial\hat{L}}{\partial w^i} = \frac{\partial L}{\partial v^i} . $$ {#eq:symn-extended-momenta}
2. Poiché $d/d\tau = u\,d/dt$, l'equazione di $\hat{L}$ per $q^i$ è $u\bigl( \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i} \bigr) = 0$, che è l'equazione di Lagrange di $L$. L'equazione per $t$ è $u\bigl( -\frac{dE}{dt} - \frac{\partial L}{\partial t} \bigr) = 0$. Vale lungo ogni moto per il @thm:lagm-energy.
3. Se $L$ non dipende da $t$, allora $t$ non compare in $\hat{L}$. Il generatore è $\partial/\partial t$, e l'@eq:symn-noether-integral con la parte 1 dà $-E$.
:::

Quindi l'energia appartiene al tempo come la quantità di moto appartiene allo spazio, con un segno meno. L'equazione per $t$ segue dalle altre $n$ equazioni, perché possiamo scegliere liberamente il parametro $\tau$. L'@exr:symn-noether1918 lo rende preciso.

::: example ex:symn-turning-field (Un campo che ruota)
Un campo ruota attorno all'asse $z$ con velocità angolare $\Omega$, quindi $U(\mathbf{x}, t) = U_0(R_{-\Omega t}\mathbf{x})$, dove $R_\alpha$ è la rotazione di angolo $\alpha$. In generale né $E$ né $M_z$ sono costanti. Ma le applicazioni
$$ h_s(\mathbf{x}, t) = (R_{\Omega s}\mathbf{x}, t + s) $$
di $\mathbb{R}^3 \times \mathbb{R}$ lasciano invariata $\hat{L}$. Il loro generatore è $(\Omega\mathbf{e}_3 \times \mathbf{x}, 1)$, quindi l'integrale di Noether è
$$ I = \Omega M_z - E . $$ {#eq:symn-turning}
Nel sistema di riferimento che ruota con il campo, $\mathbf{x} = R_{\Omega t}\mathbf{y}$ e $\mathbf{x}' = R_{\Omega t}(\mathbf{y}' + \Omega\mathbf{e}_3 \times \mathbf{y})$. Questo dà
$$ E - \Omega M_z = \tfrac12m\lvert\mathbf{y}'\rvert^2 + U_0(\mathbf{y}) - \tfrac12m\lvert\Omega\mathbf{e}_3 \times \mathbf{y}\rvert^2 . $$
Questa è la funzione energia dell'@eq:lagm-frame-energy del sistema rotante. In astronomia è chiamata integrale di Jacobi [@jacobi1836], e la userai nell'@exr:symn-jacobi.
:::

## Applicazioni che cambiano L di una derivata temporale

Un moto uniforme $\mathbf{x} \mapsto \mathbf{x} + \mathbf{u}t$ trasforma i moti di $N$ punti in moti, per il principio di Galileo. Ma cambia l'energia cinetica, quindi non lascia invariata $L$. Cambia $L$ di una derivata temporale di una funzione, e un termine di questo tipo non cambia le equazioni (@prop:lagm-gauge). Il teorema di Noether ha una versione per questo caso.

::: proposition prop:symn-up-to-derivative (Simmetria a meno di una derivata temporale)
Sia $X(q, t)$ un campo vettoriale su $Q$ e $f(q, t)$ una funzione, tutte e due lisce. Supponi che per ogni curva liscia $q(t)$ in una carta valga
$$ \sum_i \Bigl( \frac{\partial L}{\partial q^i}X^i + \frac{\partial L}{\partial v^i}\frac{d}{dt}X^i(q, t) \Bigr) = \frac{d}{dt}f(q, t) . $$ {#eq:symn-quasi}
Allora $\sum_i \frac{\partial L}{\partial v^i}X^i - f$ è costante lungo ogni moto.
:::

Il primo membro dell'@eq:symn-quasi è la variazione del primo ordine di $L$ lungo la curva quando la curva si muove nella direzione $X$. Per $f = 0$ e un $X$ indipendente da $t$, questa è la prima parte del @thm:symn-noether. Dimostri la proposizione nell'@exr:symn-noether.

::: proposition prop:symn-boost (I boost danno il moto del centro di massa)
Sia $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x})$, dove $U$ non cambia quando tutti i punti si traslano dello stesso vettore. Sia $m = \sum_i m_i$. Per $\mathbf{u} \in \mathbb{R}^3$ sia $h_s(\mathbf{x}_i) = \mathbf{x}_i + st\mathbf{u}$. Lungo ogni curva $h_s$ cambia $L$ di
$$ \frac{d}{dt}\Bigl( s\,m\mathbf{X} \cdot \mathbf{u} + \tfrac12s^2m\lvert\mathbf{u}\rvert^2t \Bigr) , $$ {#eq:symn-boost}
e lungo ogni moto $\mathbf{K} \cdot \mathbf{u}$ è costante, dove $\mathbf{K} = m\mathbf{X} - t\mathbf{P}$.
:::

::: lean prop:symn-boost
:::

La dimostrazione è nell'@exr:symn-boost. La formula per $\mathbf{K}$ contiene $t$. Quindi $\mathbf{K}$ è una funzione su $TQ \times \mathbb{R}$, e non un primo integrale del campo $Z$ su $TQ$.

| Simmetria | Integrale | Richiede |
| --- | --- | --- |
| traslazioni dello spazio | $\mathbf{P}$ | $U$ non cambia sotto traslazioni |
| rotazioni | $\mathbf{M}$ | $U$ non cambia sotto rotazioni attorno all'origine |
| traslazione del tempo | $E$ | $L$ non dipende da $t$ |
| boost, a meno di $df/dt$ | $m\mathbf{X} - t\mathbf{P}$ | $U$ non cambia sotto traslazioni |

::: check chk:symn-time
1. Calcola $\hat{L}$ per $L = \frac12mv^2 - U(q)$, e verifica che $\partial\hat{L}/\partial u = -E$.
2. Un'ancia si muove su un anello che un motore fa ruotare attorno al suo diametro verticale con velocità angolare costante. La funzione energia è costante? È $T + U$?
3. Per un punto libero su una retta, scrivi $K = mx - tp$ lungo $x = x_0 + v_0t$. Qual è il suo valore?
:::
