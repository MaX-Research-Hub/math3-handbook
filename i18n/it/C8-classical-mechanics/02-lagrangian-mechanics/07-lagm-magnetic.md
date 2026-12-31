---
title: Forze dipendenti dalla velocità
source: content/C8-classical-mechanics/02-lagrangian-mechanics/07-lagm-magnetic.md
source_hash: "a227fb95"
translator: agent
reviewed_by: ""
---

La forza di Coriolis deriva da un termine di $L$ lineare in $\mathbf{v}$. Anche la forza di un campo magnetico dipende dalla velocità e non compie lavoro. Anche questa deriva da un termine lineare.

## La lagrangiana di una carica

Un punto di carica $e$ in un campo elettrico $\mathbf{E}(\mathbf{x}, t)$ e in un campo magnetico $\mathbf{B}(\mathbf{x}, t)$ è soggetto alla forza di Lorentz $e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$. Scrivi il grassetto $\mathbf{E}$ per il campo ed $E$ per l'energia. I campi derivano da un potenziale elettrico $\phi(\mathbf{x}, t)$ e da un [[vector-potential|potenziale vettore]] $\mathbf{A}(\mathbf{x}, t)$:
$$ \mathbf{E} = -\nabla\phi - \frac{\partial\mathbf{A}}{\partial t} , \qquad \mathbf{B} = \operatorname{curl}\mathbf{A} . $$ {#eq:lagm-potentials}

::: proposition prop:lagm-lorentz (La forza di Lorentz)
La lagrangiana
$$ L(\mathbf{x}, \mathbf{v}, t) = \tfrac12 m\lvert\mathbf{v}\rvert^2 + e\,\mathbf{A}(\mathbf{x}, t) \cdot \mathbf{v} - e\,\phi(\mathbf{x}, t) $$ {#eq:lagm-charge-l}
ha come equazioni di Lagrange $m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$. La sua funzione energia è $E = \frac12 m\lvert\mathbf{v}\rvert^2 + e\phi$.
:::

::: lean prop:lagm-lorentz
:::

La prima parte si dimostra nell'@exr:lagm-lorentz. Per la seconda, $\mathbf{v} \cdot \partial L/\partial\mathbf{v} = m\lvert\mathbf{v}\rvert^2 + e\,\mathbf{A} \cdot \mathbf{v}$, e sottraendo $L$ ottieni $\frac12 m\lvert\mathbf{v}\rvert^2 + e\phi$. Il potenziale vettore è assente, poiché la forza magnetica non compie lavoro. Quindi se $\mathbf{A}$ e $\phi$ non dipendono da $t$, l'energia è costante per il @thm:lagm-energy.

Confronta l'@eq:lagm-charge-l con l'@eq:lagm-frame-l. Il termine lineare $m(\boldsymbol{\Omega} \times \mathbf{y}) \cdot \mathbf{v}$ è quello di un campo costante con $e\mathbf{B} = 2m\boldsymbol{\Omega}$. Quindi la forza di Coriolis agisce come una forza magnetica.

::: pitfall pit:lagm-canonical-momentum (La derivata rispetto a $v$ non è $mv$)
Qui $\partial L/\partial\mathbf{v} = m\mathbf{v} + e\mathbf{A}$, non $m\mathbf{v}$. Le derivate $p_i = \partial L/\partial v^i$ diventano le coordinate del Capitolo 7. Dipendono dalla scelta di $\mathbf{A}$, mentre $m\mathbf{v}$ no.
:::

## Funzioni diverse, gli stessi moti

Il potenziale vettore di un campo non è unico: $\mathbf{A} + \nabla\chi$ ha lo stesso rotore per ogni $\chi$ liscia (@prop:curl-grad-zero). L'enunciato seguente mostra che una scelta di questo tipo non cambia i moti.

::: proposition prop:lagm-gauge (Aggiunta di una derivata temporale)
Sia $f$ una funzione liscia su $Q \times J$ e sia
$$ \tilde{L}(q, v, t) = L(q, v, t) + \frac{\partial f}{\partial t}(q, t) + \sum_{i=1}^n\frac{\partial f}{\partial q^i}(q, t)\,v^i . $$ {#eq:lagm-gauge}
Allora $L$ e $\tilde{L}$ hanno le stesse equazioni di Lagrange.
:::

::: lean prop:lagm-gauge
:::

Lungo una curva il termine aggiunto è $\frac{d}{dt}f(q(t), t)$. La dimostrazione è nell'@exr:lagm-gauge. Con $f = e\chi(\mathbf{x}, t)$, questa aggiunta porta i potenziali $(\mathbf{A}, \phi)$ dell'@eq:lagm-charge-l in $(\mathbf{A} + \nabla\chi, \phi - \partial\chi/\partial t)$ e, per l'@eq:lagm-potentials, i campi restano gli stessi. L'esempio $L = q^2v$ del @pit:lagm-partial è il caso $f = q^3/3$ aggiunto a $L = 0$.

## Campi costanti

::: example ex:lagm-magnetic (Circonferenze in un campo magnetico)
Sia $\mathbf{B} = (0, 0, B)$ costante con $eB > 0$ e sia $\mathbf{E} = \mathbf{0}$. Prendi $\mathbf{A} = \frac12\mathbf{B} \times \mathbf{x} = \frac{B}{2}(-y, x, 0)$ e $\phi = 0$. Allora $\operatorname{curl}\mathbf{A} = (0, 0, B)$ e
$$ L = \tfrac12 m(x'^2 + y'^2 + z'^2) + \tfrac12 eB(xy' - yx') . $$
L'equazione di Lagrange per $x$ è $\frac{d}{dt}(mx' - \frac12 eBy) = \frac12 eBy'$. Con quelle per $y$ e $z$,
$$ x'' = \frac{eB}{m}y' , \qquad y'' = -\frac{eB}{m}x' , \qquad z'' = 0 . $$ {#eq:lagm-magnetic}
Sia $c = eB/m$ e $w = x' + iy'$. Allora $w' = -icw$, quindi $w(t) = w(0)e^{-ict}$. La velocità nel piano ruota in senso orario con velocità angolare costante $c$, e il suo modulo $s$ è costante. Quindi il punto si muove su una circonferenza di raggio $s/c = ms/(eB)$ con la pulsazione, cioè la velocità angolare,
$$ c = \frac{eB}{m} , $$ {#eq:lagm-cyclotron}
e si muove lungo $z$ con velocità costante. La pulsazione non dipende dalla velocità: una carica più veloce percorre una circonferenza più grande nello stesso tempo.
:::

::: example ex:lagm-drift (Deriva in campi incrociati)
Aggiungi il campo elettrico costante $\mathbf{E} = (0, E_0, 0)$, con $\phi = -E_0y$. Le equazioni sono $x'' = cy'$ e $y'' = cE_0/B - cx'$. Sia $u = E_0/B$. Nella coordinata $\xi = x - ut$ diventano $\xi'' = cy'$ e $y'' = -c\xi'$, le equazioni senza il campo elettrico. Quindi il moto è una circonferenza più una deriva con velocità $u$ lungo $x$, perpendicolare a tutti e due i campi. Partendo da ferma nell'origine,
$$ x = u\Bigl( t - \frac{\sin ct}{c} \Bigr) , \qquad y = \frac{u}{c}(1 - \cos ct) , $$ {#eq:lagm-drift}
la [[cycloid|cicloide]] di una ruota di raggio $u/c$ (@thm:pmc-cycloid). La carica non fugge lungo $\mathbf{E}$. La @fig:lagm-magnetic mostra tutti e due i casi. I test Go trovano la pulsazione $c$ e la deriva $u$ a meno di $10^{-9}$.
:::

::: figure fig:lagm-magnetic {fig=c8-lagm-magnetic width=1.0}
Una carica con $eB/m = 1$; il campo magnetico esce dal foglio. (a) Tre particelle che partono dall'origine con velocità $0.5$, $1$ e $1.5$ verso destra. Tutte e tre le circonferenze sono percorse nel tempo $2\pi$. (b) Campi incrociati con deriva $E_0/B = 0.3$ verso destra. La carica parte da ferma (curva inferiore) e con velocità $(0.9, 0)$ (curva superiore, spostata verso l'alto).
:::

::: check chk:lagm-magnetic
1. Una carica con $eB/m = 2$ parte con velocità $(3, 0, 1)$. Descrivi la sua traiettoria.
2. Dimostra che $\mathbf{A}_1 = (-By, 0, 0)$ ha lo stesso rotore di $\mathbf{A}$ dell'@ex:lagm-magnetic e trova $\chi$ tale che $\mathbf{A}_1 = \mathbf{A} + \nabla\chi$.
3. Con quale velocità iniziale la carica dell'@ex:lagm-drift si muove su una retta?
:::
