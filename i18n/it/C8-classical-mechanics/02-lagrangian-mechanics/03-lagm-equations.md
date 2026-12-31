---
title: Le equazioni di Lagrange
source: content/C8-classical-mechanics/02-lagrangian-mechanics/03-lagm-equations.md
source_hash: "055dbae7"
translator: agent
reviewed_by: ""
---

Il principio di d'Alembert dà $n$ equazioni per $n$ coordinate. In questa forma ognuna richiede l'accelerazione di ogni punto. Lagrange trovò che l'energia cinetica e quella potenziale sono sufficienti [@lagrange1788].

## Dal principio alle equazioni

Supponi che le forze note abbiano un potenziale, $\mathbf{F} = -\nabla U(\mathbf{x}, t)$, con il gradiente rispetto a $\mathbf{x}$. Sia $\mathbf{x} = \mathbf{X}(q, t)$, dove per ogni $t$ fissato l'applicazione $\mathbf{X}(\cdot, t)$ è l'inversa di una carta di $Q_t$. Per un vincolo che non si muove, $\mathbf{X}$ non dipende da $t$. La velocità di un moto $q(t)$ è $\mathbf{x}' = \mathbf{V}(q, q', t)$ con
$$ \mathbf{V}(q, v, t) = \sum_{i=1}^n v^i \frac{\partial\mathbf{X}}{\partial q^i}(q, t) + \frac{\partial\mathbf{X}}{\partial t}(q, t) . $$ {#eq:lagm-velocity}
Quindi l'energia cinetica diventa una funzione $T(q, v, t) = \frac12\mathbf{V} \cdot m\mathbf{V}$, e l'energia potenziale una funzione $U(q, t) = U(\mathbf{X}(q, t), t)$. Qui $q$ e $v$ sono $2n$ variabili indipendenti.

::: proposition prop:lagm-lagrange-equations (Le equazioni di Lagrange)
Sia $L(q, v, t) = T(q, v, t) - U(q, t)$. Per ogni curva liscia $q(t)$ e $\mathbf{x}(t) = \mathbf{X}(q(t), t)$,
$$ (m\mathbf{x}'' + \nabla U) \cdot \frac{\partial\mathbf{X}}{\partial q^i} = \frac{d}{dt}\frac{\partial L}{\partial v^i}(q, q', t) - \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n . $$ {#eq:lagm-identity}
Quindi $\mathbf{x}(t)$ è un moto con vincolo ideale esattamente quando $q(t)$ soddisfa
$$ \frac{d}{dt}\frac{\partial L}{\partial v^i}(q, q', t) = \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n . $$ {#eq:lagm-lagrange}
:::

::: proof
Piano: due identità spostano la derivata da $\mathbf{x}''$ a $T$.

Per l'@eq:lagm-velocity, $\partial\mathbf{V}/\partial v^i = \partial\mathbf{X}/\partial q^i$. Inoltre, lungo la curva,
$$ \frac{d}{dt}\frac{\partial\mathbf{X}}{\partial q^i} = \sum_j \frac{\partial^2\mathbf{X}}{\partial q^j \partial q^i}(q^j)' + \frac{\partial^2\mathbf{X}}{\partial t \, \partial q^i} = \frac{\partial\mathbf{V}}{\partial q^i}(q, q', t) . $$
Quindi $\partial T/\partial v^i = m\mathbf{x}' \cdot \partial\mathbf{X}/\partial q^i$ e $\partial T/\partial q^i = m\mathbf{x}' \cdot \partial\mathbf{V}/\partial q^i$, e la regola del prodotto dà
$$ \frac{d}{dt}\frac{\partial T}{\partial v^i} = m\mathbf{x}'' \cdot \frac{\partial\mathbf{X}}{\partial q^i} + m\mathbf{x}' \cdot \frac{\partial\mathbf{V}}{\partial q^i} = m\mathbf{x}'' \cdot \frac{\partial\mathbf{X}}{\partial q^i} + \frac{\partial T}{\partial q^i} . $$
Per la regola della catena $\nabla U \cdot \partial\mathbf{X}/\partial q^i = \partial U/\partial q^i$, e $\partial U/\partial v^i = 0$. Sommando i due risultati ottieni l'@eq:lagm-identity. L'ultimo enunciato è la parte 3 del @thm:lagm-dalembert, a ogni istante fissato per un vincolo mobile.
:::

::: lean prop:lagm-lagrange-equations
:::

Le equazioni @eq:lagm-lagrange sono le **equazioni di Lagrange**. Non richiedono alcuna reazione vincolare né alcuna accelerazione. Se agiscono altre forze $\mathbf{F}_1$ che non hanno potenziale, la stessa dimostrazione aggiunge $\mathbf{F}_1 \cdot \partial\mathbf{X}/\partial q^i$ al secondo membro.

Il metodo ha quattro passaggi. Scegli le coordinate $q$. Calcola le posizioni, poi le velocità, poi $T$ e $U$. Poni $L = T - U$. Scrivi un'equazione per ogni coordinata.

## Quattro sistemi

::: example ex:lagm-pendulum (Il pendolo)
Da $\mathbf{X}(q) = \ell(\sin q, -\cos q)$ ottieni $\mathbf{x}' = \ell q'(\cos q, \sin q)$. Quindi
$$ L = \frac12 m\ell^2 v^2 + mg\ell\cos q , \qquad \frac{d}{dt}(m\ell^2 q') = -mg\ell\sin q , \qquad q'' = -\frac{g}{\ell}\sin q . $$
Questa è l'equazione del Capitolo 1. La tensione dell'asta non compare mai.
:::

::: example ex:lagm-double-pendulum (Il pendolo doppio)
Siano tutte e due le masse $m$ ed tutte e due le aste $\ell$. Con l'@eq:lagm-pendulum-charts, $\mathbf{x}_1' = \ell\theta_1'(\cos\theta_1, \sin\theta_1)$ e $\mathbf{x}_2' = \mathbf{x}_1' + \ell\theta_2'(\cos\theta_2, \sin\theta_2)$. I due versori formano l'angolo $\theta_1 - \theta_2$, quindi
$$ \begin{aligned} T &= \tfrac12 m\lvert\mathbf{x}_1'\rvert^2 + \tfrac12 m\lvert\mathbf{x}_2'\rvert^2 = m\ell^2\bigl( \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) \bigr) , \\ U &= -mg\ell(2\cos\theta_1 + \cos\theta_2) . \end{aligned} $$
Dividi $L$ per $m\ell^2$, il che non cambia le equazioni, e scegli l'unità di tempo con $g/\ell = 1$:
$$ L = \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) + 2\cos\theta_1 + \cos\theta_2 . $$ {#eq:lagm-double-l}
Sia $\Delta = \theta_1 - \theta_2$. Per $\theta_1$ vale
$$ \frac{d}{dt}\bigl( 2\theta_1' + \theta_2'\cos\Delta \bigr) = 2\theta_1'' + \theta_2''\cos\Delta - \theta_2'(\theta_1' - \theta_2')\sin\Delta , \qquad \frac{\partial L}{\partial\theta_1} = -\theta_1'\theta_2'\sin\Delta - 2\sin\theta_1 . $$
I prodotti $\theta_1'\theta_2'\sin\Delta$ si cancellano. L'equazione per $\theta_2$ è analoga, e insieme danno
$$ \begin{aligned} 2\theta_1'' + \cos\Delta \, \theta_2'' &= -\sin\Delta \, \theta_2'^2 - 2\sin\theta_1 , \\ \cos\Delta \, \theta_1'' + \theta_2'' &= \sin\Delta \, \theta_1'^2 - \sin\theta_2 . \end{aligned} $$ {#eq:lagm-double-equations}
Per angoli piccoli queste sono le equazioni lineari $2\theta_1'' + \theta_2'' = -2\theta_1$ e $\theta_1'' + \theta_2'' = -\theta_2$. Con $\theta_2 = \mp\sqrt2\,\theta_1$ hanno soluzioni con pulsazioni $\sqrt{2 \pm \sqrt2}$, cioè $1.847759$ e $0.765367$. Il Capitolo 4 trova queste pulsazioni per ogni equilibrio.
:::

::: example ex:lagm-spherical-pendulum (Il pendolo sferico)
Nelle coordinate $\theta, \varphi$ dell'@eq:lagm-pendulum-charts i vettori $\partial\mathbf{X}/\partial\theta$ e $\partial\mathbf{X}/\partial\varphi$ sono ortogonali, con lunghezze $\ell$ e $\ell\sin\theta$. Quindi
$$ L = \tfrac12 m\ell^2\bigl( \theta'^2 + \sin^2\theta \, \varphi'^2 \bigr) + mg\ell\cos\theta , $$ {#eq:lagm-spherical-l}
e le equazioni di Lagrange sono
$$ \theta'' = \sin\theta\cos\theta \, \varphi'^2 - \frac{g}{\ell}\sin\theta , \qquad \frac{d}{dt}\bigl( m\ell^2\sin^2\theta \, \varphi' \bigr) = 0 . $$ {#eq:lagm-spherical}
L'angolo $\varphi$ non compare in $L$, quindi la quantità $m\ell^2\sin^2\theta \, \varphi'$ è costante. È il momento angolare rispetto all'asse verticale. Il Capitolo 5 mostra che ogni simmetria di $L$ dà una costante di questo tipo.
:::

::: example ex:lagm-hoop-equation (La perlina su un anello rotante)
Una perlina scivola su un anello liscio di raggio $R$, e un motore fa ruotare l'anello attorno al suo diametro verticale alla velocità costante $\Omega$. Con l'angolo $q$ a partire dal punto più basso,
$$ \mathbf{X}(q, t) = R(\sin q\cos\Omega t, \sin q\sin\Omega t, -\cos q) . $$
Questo vincolo si muove. La velocità ha la componente $Rq'$ lungo l'anello e la componente $R\Omega\sin q$ perpendicolare all'anello, quindi
$$ L = \tfrac12 mR^2\bigl( v^2 + \Omega^2\sin^2 q \bigr) + mgR\cos q , \qquad q'' = \Omega^2\sin q\cos q - \frac{g}{R}\sin q . $$ {#eq:lagm-hoop}
Per $\Omega = 0$ questo è un pendolo. La @sec:lagm-rotating trova i nuovi equilibri che compaiono quando l'anello è veloce.
:::

::: check chk:lagm-equations
1. Un punto di massa $m$ si muove nel piano con $U = U(r)$. Scrivi $L$ in coordinate polari $(r, \theta)$ e trova le equazioni di Lagrange.
2. Nell'@ex:lagm-double-pendulum, verifica l'equazione per $\theta_2$ nell'@eq:lagm-double-equations.
3. Nell'@ex:lagm-spherical-pendulum la pallina parte con $\varphi' = 0$ e $\theta \ne 0$. Che moto ne risulta?
:::
