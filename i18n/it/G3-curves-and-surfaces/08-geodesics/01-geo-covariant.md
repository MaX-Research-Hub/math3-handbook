---
title: La derivata covariante
source: content/G3-curves-and-surfaces/08-geodesics/01-geo-covariant.md
source_hash: "5f15087c"
translator: agent
reviewed_by: ""
---

Un campo vettoriale lungo una curva nel piano è parallelo quando è costante, cioè quando la sua derivata è zero. Su una superficie un campo tangente in generale non può essere costante nello spazio, perché i piani tangenti cambiano lungo la curva. La derivata di un campo tangente ha una parte lungo la normale, che viene dalla curvatura della superficie nello spazio, e una parte tangente. Un insetto sulla superficie vede solo la parte tangente. Mostriamo che questa parte è intrinseca e la usiamo per dire quando un campo tangente non ruota.

In questo capitolo $S$ è una superficie regolare e tutte le curve e i campi sono lisci, a meno che non diciamo che sono lisci a tratti. Per una curva $\boldsymbol{\alpha} \colon I \to S$, un campo tangente lungo $\boldsymbol{\alpha}$ è un'applicazione liscia $\mathbf{w} \colon I \to \mathbb{R}^3$ con $\mathbf{w}(t) \in T_{\boldsymbol{\alpha}(t)}S$ per ogni $t$. La velocità $\boldsymbol{\alpha}'$ è un esempio.

## La parte tangente della derivata

::: definition def:geo-covariant-derivative (Derivata covariante)
Sia $\mathbf{w}$ un campo tangente lungo una curva $\boldsymbol{\alpha} \colon I \to S$ e sia $\mathbf{N}$ una normale unitaria di $S$ nei punti di $\boldsymbol{\alpha}$. La **derivata covariante** di $\mathbf{w}$ è la proiezione ortogonale di $\mathbf{w}'(t)$ su $T_{\boldsymbol{\alpha}(t)}S$,
$$ \frac{D\mathbf{w}}{dt} = \mathbf{w}' - \langle \mathbf{w}', \mathbf{N} \rangle \, \mathbf{N} . $$ {#eq:geo-covariant}
:::

::: lean def:geo-covariant-derivative
:::

La proiezione non dipende dal segno di $\mathbf{N}$, quindi non serve un'orientazione di $S$. Su un piano la normale è costante e $\langle \mathbf{w}, \mathbf{N} \rangle = 0$, quindi $\langle \mathbf{w}', \mathbf{N} \rangle = 0$ e $D\mathbf{w}/dt = \mathbf{w}'$. Su una superficie curva le due quantità differiscono. Lungo l'equatore $\boldsymbol{\alpha}(t) = (\cos t, \sin t, 0)$ della sfera unitaria, la velocità ha derivata $\boldsymbol{\alpha}'' = -\boldsymbol{\alpha}$, che è normale, quindi $D\boldsymbol{\alpha}'/dt = \mathbf{0}$. Vista dalla sfera, la direzione dell'equatore non ruota, anche se ruota nello spazio.

La definizione usa la normale, un oggetto estrinseco. Il teorema seguente mostra che il risultato dipende solo da $E$, $F$, $G$.

::: theorem thm:geo-covariant-intrinsic (La derivata covariante in una carta)
Sia $\mathbf{x}$ una carta, sia $\boldsymbol{\alpha}(t) = \mathbf{x}(u(t), v(t))$ e sia $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ un campo tangente lungo $\boldsymbol{\alpha}$, con funzioni lisce $a$, $b$ di $t$. Allora
$$ \begin{aligned} \frac{D\mathbf{w}}{dt} &= \big( a' + \Gamma^1_{11}\,a u' + \Gamma^1_{12}\,(a v' + b u') + \Gamma^1_{22}\,b v' \big)\,\mathbf{x}_u \\ &\quad + \big( b' + \Gamma^2_{11}\,a u' + \Gamma^2_{12}\,(a v' + b u') + \Gamma^2_{22}\,b v' \big)\,\mathbf{x}_v , \end{aligned} $$ {#eq:geo-covariant-chart}
con i simboli di Christoffel in $(u(t), v(t))$. Quindi $D\mathbf{w}/dt$ dipende solo dalla curva, da $a$, $b$ e da $E$, $F$, $G$ e dalle loro derivate prime.
:::

::: proof
Per la regola della catena, $(\mathbf{x}_u)' = u'\,\mathbf{x}_{uu} + v'\,\mathbf{x}_{uv}$ e $(\mathbf{x}_v)' = u'\,\mathbf{x}_{uv} + v'\,\mathbf{x}_{vv}$. Quindi
$$ \mathbf{w}' = a'\,\mathbf{x}_u + b'\,\mathbf{x}_v + a u'\,\mathbf{x}_{uu} + (a v' + b u')\,\mathbf{x}_{uv} + b v'\,\mathbf{x}_{vv} . $$
Sostituiamo le derivate seconde con l'@eq:egr-frame. I termini con $\mathbf{N}$ sono la parte normale di $\mathbf{w}'$ e la proiezione li elimina. Gli altri termini sono l'@eq:geo-covariant-chart. I simboli dipendono solo da $E$, $F$, $G$ e dalle loro derivate prime, per la @prop:egr-christoffel-formulas.
:::

::: lean thm:geo-covariant-intrinsic
:::

Con la notazione a indici del Capitolo 7, poni $x^1 = u$, $x^2 = v$ e $\mathbf{w} = w^1\mathbf{x}_u + w^2\mathbf{x}_v$. Allora l'@eq:geo-covariant-chart diventa
$$ \Big( \frac{D\mathbf{w}}{dt} \Big)^k = (w^k)' + \sum_{i, j = 1}^{2} \Gamma^k_{ij}\,(x^i)'\,w^j , \qquad k = 1, 2 . $$ {#eq:geo-covariant-index}
Per una superficie astratta (@def:egr-abstract-metric) non esiste una normale e prendiamo l'@eq:geo-covariant-index come definizione della derivata covariante di un campo $(w^1, w^2)$ lungo una curva $(u(t), v(t))$ in $U$.

Sia $\boldsymbol{\varphi}$ un'isometria locale e sia $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$. Le due carte hanno gli stessi simboli di Christoffel. Un campo $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ lungo $\boldsymbol{\alpha}$ va nel campo $d\boldsymbol{\varphi}(\mathbf{w}) = a\,\bar{\mathbf{x}}_u + b\,\bar{\mathbf{x}}_v$ lungo $\boldsymbol{\varphi} \circ \boldsymbol{\alpha}$, con le stesse $a$ e $b$. Quindi l'@eq:geo-covariant-chart dà
$$ \frac{D}{dt}\, d\boldsymbol{\varphi}(\mathbf{w}) = d\boldsymbol{\varphi}\Big( \frac{D\mathbf{w}}{dt} \Big) . $$ {#eq:geo-covariant-isometry}
Un'isometria locale conserva le derivate covarianti, come tutte le quantità intrinseche.

La derivata covariante segue le regole della derivata ordinaria.

::: proposition prop:geo-covariant-rules (Regole della derivata covariante)
Siano $\mathbf{v}$ e $\mathbf{w}$ campi tangenti lungo $\boldsymbol{\alpha}$ e sia $f$ una funzione liscia su $I$. Allora
$$ \frac{D(\mathbf{v} + \mathbf{w})}{dt} = \frac{D\mathbf{v}}{dt} + \frac{D\mathbf{w}}{dt} , \qquad \frac{D(f\mathbf{w})}{dt} = f'\,\mathbf{w} + f\,\frac{D\mathbf{w}}{dt} , \qquad \frac{d}{dt} \langle \mathbf{v}, \mathbf{w} \rangle = \Big\langle \frac{D\mathbf{v}}{dt}, \mathbf{w} \Big\rangle + \Big\langle \mathbf{v}, \frac{D\mathbf{w}}{dt} \Big\rangle . $$ {#eq:geo-covariant-rules}
:::

::: proof
La proiezione su $T_{\boldsymbol{\alpha}(t)}S$ è lineare, quindi la prima regola segue da $(\mathbf{v} + \mathbf{w})' = \mathbf{v}' + \mathbf{w}'$. La seconda segue da $(f\mathbf{w})' = f'\mathbf{w} + f\mathbf{w}'$, poiché $f'\mathbf{w}$ è tangente. Per la terza, $\langle \mathbf{v}, \mathbf{w} \rangle' = \langle \mathbf{v}', \mathbf{w} \rangle + \langle \mathbf{v}, \mathbf{w}' \rangle$. Il vettore $\mathbf{w}$ è tangente, quindi $\langle \mathbf{v}', \mathbf{w} \rangle = \langle D\mathbf{v}/dt, \mathbf{w} \rangle$, e nello stesso modo $\langle \mathbf{v}, \mathbf{w}' \rangle = \langle \mathbf{v}, D\mathbf{w}/dt \rangle$.
:::

::: lean prop:geo-covariant-rules
:::

## Campi paralleli e trasporto parallelo

::: definition def:geo-parallel-field (Campo parallelo)
Un campo tangente $\mathbf{w}$ lungo $\boldsymbol{\alpha}$ è un **campo parallelo**, o è parallelo, se $D\mathbf{w}/dt = \mathbf{0}$ per ogni $t$.
:::

::: lean def:geo-parallel-field
:::

Un campo parallelo cambia solo nella direzione normale, quindi un insetto sulla superficie lo vede come costante. Su un piano i campi paralleli sono i campi costanti. La velocità dell'equatore della sfera è parallela lungo l'equatore stesso. Per l'@eq:geo-covariant-chart, un campo $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ è parallelo esattamente quando
$$ \begin{aligned} a' &= -\Gamma^1_{11}\,a u' - \Gamma^1_{12}\,(a v' + b u') - \Gamma^1_{22}\,b v' , \\ b' &= -\Gamma^2_{11}\,a u' - \Gamma^2_{12}\,(a v' + b u') - \Gamma^2_{22}\,b v' . \end{aligned} $$ {#eq:geo-transport-system}
Per una curva data, questo è un sistema lineare in $(a, b)$, con coefficienti che sono funzioni lisce di $t$.

::: proposition prop:geo-transport-exists (Esistenza dei campi paralleli)
Sia $\boldsymbol{\alpha} \colon [t_0, t_1] \to S$ una curva e sia $\mathbf{w}_0 \in T_{\boldsymbol{\alpha}(t_0)}S$. Esiste esattamente un campo parallelo $\mathbf{w}$ lungo $\boldsymbol{\alpha}$ con $\mathbf{w}(t_0) = \mathbf{w}_0$.
:::

::: proof
Supponiamo prima che $\boldsymbol{\alpha}$ stia nell'immagine di una carta. Allora l'@eq:geo-transport-system è un sistema lineare su $[t_0, t_1]$ e per il @thm:scv-linear-ode esiste esattamente una soluzione con il valore dato in $t_0$. In generale $[t_0, t_1]$ è compatto, quindi esistono punti $t_0 = s_0 < s_1 < \dots < s_m = t_1$ tali che ogni $\boldsymbol{\alpha}([s_{i-1}, s_i])$ sta nell'immagine di una carta. Risolviamo su $[s_0, s_1]$, poi su $[s_1, s_2]$ dal valore in $s_1$, e così via. La condizione $D\mathbf{w}/dt = \mathbf{0}$ non dipende dalla carta, quindi le soluzioni coincidono dove due carte si sovrappongono, e il campo è liscio e unico.
:::

::: definition def:geo-parallel-transport (Trasporto parallelo)
Sia $\boldsymbol{\alpha} \colon [t_0, t_1] \to S$ una curva da $\mathbf{p} = \boldsymbol{\alpha}(t_0)$ a $\mathbf{q} = \boldsymbol{\alpha}(t_1)$. Il **trasporto parallelo** lungo $\boldsymbol{\alpha}$ è l'applicazione $P_{\boldsymbol{\alpha}} \colon T_{\mathbf{p}}S \to T_{\mathbf{q}}S$ che manda $\mathbf{w}_0$ in $\mathbf{w}(t_1)$, dove $\mathbf{w}$ è il campo parallelo con $\mathbf{w}(t_0) = \mathbf{w}_0$. Per una curva liscia a tratti, si trasporta il vettore lungo un tratto liscio dopo l'altro.
:::

::: lean def:geo-parallel-transport
:::

::: theorem thm:geo-transport-isometry (Il trasporto conserva i prodotti scalari)
Il trasporto parallelo $P_{\boldsymbol{\alpha}}$ è un'isometria lineare di $T_{\mathbf{p}}S$ su $T_{\mathbf{q}}S$.
:::

::: proof
Se $\mathbf{v}$ e $\mathbf{w}$ sono paralleli, allora anche $c\mathbf{v} + \mathbf{w}$ lo è per ogni numero $c$, per l'@eq:geo-covariant-rules. Per l'unicità è il campo parallelo con valore iniziale $c\mathbf{v}_0 + \mathbf{w}_0$, quindi $P_{\boldsymbol{\alpha}}$ è lineare. Per la terza regola dell'@eq:geo-covariant-rules, $\langle \mathbf{v}, \mathbf{w} \rangle' = 0$, quindi $\langle \mathbf{v}(t_1), \mathbf{w}(t_1) \rangle = \langle \mathbf{v}_0, \mathbf{w}_0 \rangle$. Un'applicazione lineare che conserva i prodotti scalari è iniettiva, e $T_{\mathbf{p}}S$ e $T_{\mathbf{q}}S$ hanno la stessa dimensione, quindi $P_{\boldsymbol{\alpha}}$ è suriettiva.
:::

::: lean thm:geo-transport-isometry
:::

Quindi un campo parallelo ha lunghezza costante, e due campi paralleli conservano l'angolo tra loro. Su un piano il trasporto lungo ogni curva da $\mathbf{p}$ a $\mathbf{q}$ è l'identità. Su una superficie curva il trasporto dipende dalla curva, e il trasporto lungo una curva chiusa può ruotare un vettore.

## Trasporto lungo un parallelo

::: example ex:geo-transport-latitude (Lungo un parallelo)
Prendi la carta $\mathbf{x}(u, v) = (\cos v\cos u, \cos v\sin u, \sin v)$ della sfera unitaria, con la longitudine $u$ e la latitudine $v$. È la carta di una superficie di rotazione con $\varphi = \cos v$, quindi per l'@ex:egr-revolution i simboli non nulli sono $\Gamma^1_{12} = -\tan v$ e $\Gamma^2_{11} = \sin v\cos v$. Sia $0 < v_0 < \pi/2$ e sia $\boldsymbol{\alpha}(t) = \mathbf{x}(t, v_0)$ per $0 \le t \le 2\pi$. Allora $u' = 1$ e $v' = 0$, e l'@eq:geo-transport-system diventa
$$ a' = \tan v_0 \, b , \qquad b' = -\sin v_0\cos v_0 \, a . $$
I vettori $\mathbf{e}_1 = \mathbf{x}_u/\cos v_0$ e $\mathbf{e}_2 = \mathbf{x}_v$ formano una base ortonormale del piano tangente lungo $\boldsymbol{\alpha}$, e $\mathbf{w} = A\,\mathbf{e}_1 + B\,\mathbf{e}_2$ con $A = a\cos v_0$ e $B = b$. Con $s = \sin v_0$ il sistema diventa $A' = sB$, $B' = -sA$, quindi
$$ \begin{pmatrix} A(t) \\ B(t) \end{pmatrix} = \begin{pmatrix} \cos st & \sin st \\ -\sin st & \cos st \end{pmatrix} \begin{pmatrix} A(0) \\ B(0) \end{pmatrix} . $$ {#eq:geo-latitude-rotation}
Il campo ruota con velocità costante $s$ rispetto alla base $\mathbf{e}_1$, $\mathbf{e}_2$, che dopo un giro completo torna uguale a quella iniziale. Dopo un giro completo il vettore ha ruotato dell'angolo $-2\pi\sin v_0$. Sull'equatore non ruota, e vicino al polo ruota di quasi un giro completo.
:::

Un cono spiega l'angolo. Sia $C$ il cono che tocca la sfera lungo il parallelo, con vertice sull'asse all'altezza $1/\sin v_0$. Lungo il parallelo il cono e la sfera hanno gli stessi piani tangenti. La derivata covariante di un campo lungo il parallelo usa solo il campo e questi piani tangenti. Quindi un campo lungo il parallelo è parallelo sulla sfera esattamente quando è parallelo sul cono. La distanza dal vertice al parallelo lungo il cono è $\cos v_0/\sin v_0$, e il parallelo ha lunghezza $2\pi\cos v_0$. Quindi il cono, tagliato lungo una retta dal vertice e srotolato, è un settore del piano di raggio $\cot v_0$ e angolo $2\pi\cos v_0/\cot v_0 = 2\pi\sin v_0$ (@exr:ffm-cone). Srotolare è un'isometria locale, quindi per l'@eq:geo-covariant-isometry trasforma i campi paralleli sul cono in campi paralleli nel piano, che sono costanti. La @fig:geo-transport-latitude mostra il campo costante sul settore. Quando arrotoliamo di nuovo il settore, i due bordi si ricongiungono. La direzione verso il vertice alla fine e quella all'inizio formano l'angolo del settore.

::: figure fig:geo-transport-latitude {fig=g3-geo-transport-latitude width=1.0}
(a) Un vettore tangente alla sfera unitaria trasportato parallelamente lungo il parallelo $v_0 = 0.6$, disegnato in dodici punti, e il cono che tocca la sfera lungo il parallelo. Il vettore finale differisce dal vettore iniziale dell'angolo $2\pi\sin v_0$. (b) Il cono disteso come settore di raggio $\cot v_0$ e angolo $2\pi\sin v_0$, sul quale il campo parallelo è costante. Il computer ha risolto l'@eq:geo-transport-system con il metodo di Runge-Kutta dell'@alg:geo-transport e ha verificato l'@eq:geo-latitude-rotation con precisione $10^{-9}$.
:::

L'area della calotta sopra il parallelo è $2\pi(1 - \sin v_0)$. A meno di un multiplo di $2\pi$, l'angolo $-2\pi\sin v_0$ del trasporto è uguale a quest'area, che è l'integrale di $K = 1$ sulla calotta. Non è un caso. Il Capitolo 9 dimostra che l'angolo con cui il trasporto lungo il bordo di una regione piccola ruota un vettore è l'integrale di $K$ sulla regione.

::: check chk:geo-covariant
1. Sia $\mathbf{w}$ un campo tangente lungo una curva nel piano $xy$. Dimostra che $D\mathbf{w}/dt = \mathbf{w}'$.
2. Il campo $\mathbf{x}_v$ è parallelo lungo l'equatore $v = 0$ della carta della sfera dell'@ex:geo-transport-latitude? È parallelo lungo il parallelo $v = \pi/4$?
3. A quale latitudine il trasporto lungo un giro completo del parallelo trasforma ogni vettore nel suo opposto?
:::
