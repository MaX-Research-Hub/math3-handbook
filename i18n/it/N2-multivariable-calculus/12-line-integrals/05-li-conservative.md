---
title: Campi conservativi
source: content/N2-multivariable-calculus/12-line-integrals/05-li-conservative.md
source_hash: "eed569bb"
translator: agent
reviewed_by: ""
---

Questa sezione si chiede quali campi siano gradienti. Ogni gradiente supera un test con le derivate parziali, e su un insieme senza buchi ogni campo che supera il test è un gradiente. La sezione successiva mostra un campo che supera il test su un insieme con un buco ma non è un gradiente.

## Potenziali e indipendenza dal cammino

::: definition def:conservative-field (Campo conservativo)
Sia $U \subseteq \mathbb{R}^n$ aperto e sia $\mathbf{F} \colon U \to \mathbb{R}^n$ continuo. Il campo $\mathbf{F}$ è un **campo conservativo** se esiste una funzione $f \colon U \to \mathbb{R}$ di classe $C^1$ tale che $\nabla f = \mathbf{F}$ su $U$. Una funzione $f$ di questo tipo è una **funzione potenziale** di $\mathbf{F}$, o semplicemente un potenziale. Diciamo anche che $\mathbf{F}$ è un campo gradiente.
:::

::: lean def:conservative-field
:::

Se $f$ è un potenziale, lo è anche $f + c$ per ogni costante $c$. Su un insieme aperto connesso per cammini non ce ne sono altri. Se $f$ e $g$ sono potenziali, allora $\nabla(f - g) = \mathbf{0}$, e per il @thm:gradient-theorem $f - g$ assume lo stesso valore ai due estremi di ogni curva liscia a tratti in $U$. Il lemma successivo garantisce l'esistenza di una simile curva fra due punti qualsiasi.

::: lemma lem:li-polygonal (Cammini poligonali)
Sia $U \subseteq \mathbb{R}^n$ aperto e connesso per cammini. Allora due punti qualsiasi di $U$ sono uniti da un cammino poligonale in $U$, composto da un numero finito di segmenti.
:::

::: proof
Siano $\mathbf{p}, \mathbf{q} \in U$ e sia $\boldsymbol{\gamma} \colon [0, 1] \to U$ un cammino da $\mathbf{p}$ a $\mathbf{q}$ (@def:path-connected). Sia $S$ l'insieme dei valori $s \in [0, 1]$ tali che $\boldsymbol{\gamma}(s)$ sia unito a $\mathbf{p}$ da un cammino poligonale in $U$. Allora $0 \in S$. Sia $s^* = \sup S$.

Il punto $\boldsymbol{\gamma}(s^*)$ appartiene all'aperto $U$, quindi una palla $B = B(\boldsymbol{\gamma}(s^*), r)$ è contenuta in $U$. Poiché $\boldsymbol{\gamma}$ è continua, esiste $\delta > 0$ tale che $\boldsymbol{\gamma}(s) \in B$ per ogni $s \in [0, 1]$ con $|s - s^*| < \delta$. Per la definizione di estremo superiore esiste $s_1 \in S$ con $s_1 > s^* - \delta$, quindi $\boldsymbol{\gamma}(s_1) \in B$. Ora sia $s \in [0, 1]$ con $|s - s^*| < \delta$. Seguiamo un cammino poligonale da $\mathbf{p}$ a $\boldsymbol{\gamma}(s_1)$, e poi il segmento da $\boldsymbol{\gamma}(s_1)$ a $\boldsymbol{\gamma}(s)$. Il segmento è contenuto nella palla $B$, poiché una palla è convessa, e quindi in $U$. Dunque $s \in S$.

Se $s^* < 1$, questo dà punti di $S$ maggiori di $s^*$, ed è impossibile. Quindi $s^* = 1$, e il ragionamento con $s = 1$ mostra che $1 \in S$. Quindi $\mathbf{q} = \boldsymbol{\gamma}(1)$ è unito a $\mathbf{p}$ da un cammino poligonale in $U$.
:::

::: lean lem:li-polygonal
:::

Un campo $\mathbf{F}$ su $U$ ha integrali di linea indipendenti dal cammino se $\int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$ per ogni coppia di curve lisce a tratti $\boldsymbol{\gamma}_1$ e $\boldsymbol{\gamma}_2$ in $U$ con lo stesso punto iniziale e lo stesso punto finale.

::: theorem thm:conservative-iff-path-independent (Campi conservativi e indipendenza dal cammino)
Sia $U \subseteq \mathbb{R}^n$ aperto e connesso per cammini, e sia $\mathbf{F} \colon U \to \mathbb{R}^n$ continuo. I tre enunciati seguenti sono equivalenti.

1. $\mathbf{F}$ è conservativo.
2. $\mathbf{F}$ ha integrali di linea indipendenti dal cammino in $U$.
3. $\oint_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = 0$ per ogni curva chiusa liscia a tratti $\boldsymbol{\gamma}$ in $U$.
:::

::: proof (Dimostrazione)
1 implica 2. Questo è il @thm:gradient-theorem: entrambi gli integrali valgono $f(\text{fine}) - f(\text{inizio})$.

2 implica 3. Una curva chiusa $\boldsymbol{\gamma}$ da $\mathbf{p}$ a $\mathbf{p}$ ha gli stessi estremi della curva costante in $\mathbf{p}$, la cui velocità è $\mathbf{0}$. Quindi il suo integrale di linea è 0.

3 implica 2. Siano $\boldsymbol{\gamma}_1$ e $\boldsymbol{\gamma}_2$ due cammini da $\mathbf{p}$ a $\mathbf{q}$. La curva concatenata $\boldsymbol{\gamma}_1 + (-\boldsymbol{\gamma}_2)$ è chiusa. Per la @prop:li-rules e il @thm:line-integral-reparametrization il suo integrale di linea è $\int_{\boldsymbol{\gamma}_1} \mathbf{F} \cdot d\mathbf{r} - \int_{\boldsymbol{\gamma}_2} \mathbf{F} \cdot d\mathbf{r}$, e per 3 è 0.

2 implica 1. Fissiamo un punto $\mathbf{x}_0 \in U$. Per $\mathbf{x} \in U$ poniamo
$$ f(\mathbf{x}) = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} , $$ {#eq:li-potential-path}
dove $\boldsymbol{\gamma}$ è una qualsiasi curva liscia a tratti in $U$ da $\mathbf{x}_0$ a $\mathbf{x}$. Una curva di questo tipo esiste per il @lem:li-polygonal, e per 2 il valore non dipende dalla scelta. Mostriamo che $\partial f / \partial x_i = F_i$.

Sia $\mathbf{x} \in U$ e scegliamo $r > 0$ tale che $B(\mathbf{x}, r) \subseteq U$. Per $0 < |h| < r$ il segmento $\boldsymbol{\sigma}(t) = \mathbf{x} + t h \mathbf{e}_i$, $0 \le t \le 1$, è contenuto nella palla. Una curva da $\mathbf{x}_0$ a $\mathbf{x}$, seguita da $\boldsymbol{\sigma}$, va da $\mathbf{x}_0$ a $\mathbf{x} + h\mathbf{e}_i$. Quindi
$$ f(\mathbf{x} + h \mathbf{e}_i) - f(\mathbf{x}) = \int_{\boldsymbol{\sigma}} \mathbf{F} \cdot d\mathbf{r} = \int_0^1 \mathbf{F}(\mathbf{x} + t h \mathbf{e}_i) \cdot h \mathbf{e}_i \, dt = h \int_0^1 F_i(\mathbf{x} + t h \mathbf{e}_i) \, dt . $$
Sia $\varepsilon > 0$. Poiché $F_i$ è continua in $\mathbf{x}$, esiste $\delta \in (0, r)$ tale che $|F_i(\mathbf{y}) - F_i(\mathbf{x})| < \varepsilon$ per $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$. Per $0 < |h| < \delta$ si ottiene
$$ \Big| \frac{f(\mathbf{x} + h\mathbf{e}_i) - f(\mathbf{x})}{h} - F_i(\mathbf{x}) \Big| = \Big| \int_0^1 \big( F_i(\mathbf{x} + t h \mathbf{e}_i) - F_i(\mathbf{x}) \big) \, dt \Big| \le \varepsilon . $$
Quindi $\partial f / \partial x_i (\mathbf{x}) = F_i(\mathbf{x})$. Le derivate parziali di $f$ sono continue, quindi $f$ è di classe $C^1$ (@def:class-c1-rn), e $\nabla f = \mathbf{F}$.
:::

::: lean thm:conservative-iff-path-independent
:::

La dimostrazione di «2 implica 1» è la dimostrazione del primo teorema fondamentale (@thm:ftc-first) in più variabili. La @fig:li-path-independence confronta un campo con integrali di linea indipendenti dal cammino con uno che non li ha.

::: figure fig:li-path-independence {fig=n2-path-independence width=0.9}
Due curve da $O = (0, 0)$ a $P = (1, 2)$: il segmento $\boldsymbol{\gamma}_1$ e il cammino $\boldsymbol{\gamma}_2$ lungo l'asse $x$ fino a $(1, 0)$ e poi verso l'alto. A sinistra $\mathbf{F} = (y, x)$, il gradiente di $xy$, ed entrambi gli integrali di linea valgono $2$. A destra $\mathbf{F} = (-y, x)$, e l'integrale di linea lungo $\boldsymbol{\gamma}_1$ vale $0$, ma lungo $\boldsymbol{\gamma}_2$ vale $2$.
:::

## Il test con le derivate parziali

Se $\mathbf{F} = \nabla f$ è di classe $C^1$, allora $f$ è di classe $C^2$, e il teorema di Schwarz (@thm:schwarz) dà
$$ \frac{\partial F_j}{\partial x_i} = \frac{\partial^2 f}{\partial x_i \, \partial x_j} = \frac{\partial^2 f}{\partial x_j \, \partial x_i} = \frac{\partial F_i}{\partial x_j} . $$
Questo è un test che possiamo applicare senza conoscere $f$.

::: definition def:closed-field (Campo chiuso)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto. Un campo vettoriale $\mathbf{F} \colon U \to \mathbb{R}^n$ di classe $C^1$ è un **campo chiuso** se
$$ \frac{\partial F_i}{\partial x_j} = \frac{\partial F_j}{\partial x_i} \quad \text{su } U \text{ per ogni } i, j . $$ {#eq:li-closed}
Nel piano, con $\mathbf{F} = (P, Q)$, la condizione è $\partial P / \partial y = \partial Q / \partial x$.
:::

::: lean def:closed-field
:::

::: proposition prop:li-conservative-closed (I campi conservativi sono chiusi)
Un campo conservativo di classe $C^1$ è chiuso.
:::

::: proof
È il calcolo che precede la @def:closed-field.
:::

::: lean prop:li-conservative-closed
:::

Il nome «chiuso» deriva dal linguaggio delle forme differenziali, che N3 introduce, e non ha nulla a che fare con gli insiemi chiusi. In $\mathbb{R}^3$, con $\mathbf{F} = (P, Q, R)$, ci sono tre condizioni: $\partial P / \partial y = \partial Q / \partial x$, $\partial P / \partial z = \partial R / \partial x$ e $\partial Q / \partial z = \partial R / \partial y$.

::: example ex:li-test (Usare il test)
Il campo di rotazione $(-y, x)$ ha $\partial P / \partial y = -1$ e $\partial Q / \partial x = 1$. Non è chiuso, quindi non è conservativo. Questo è coerente con la @fig:li-path-independence e con il valore $2\pi$ attorno alla circonferenza nell'@ex:li-circle.

Il campo $\mathbf{F}(x, y, z) = (yz, \, xz + 2y, \, xy)$ su $\mathbb{R}^3$ è chiuso: $\partial P / \partial y = z = \partial Q / \partial x$, $\partial P / \partial z = y = \partial R / \partial x$ e $\partial Q / \partial z = x = \partial R / \partial y$. Per trovare un potenziale, integriamo $P$ rispetto a $x$: $f = xyz + g(y, z)$. Allora $\partial f / \partial y = xz + \partial g / \partial y$ deve essere $xz + 2y$, quindi $g = y^2 + k(z)$. Allora $\partial f / \partial z = xy + k'(z)$ deve essere $xy$, quindi $k$ è una costante. Dunque $f(x, y, z) = xyz + y^2$ è un potenziale.
:::

## Insiemi stellati

Il viceversa della @prop:li-conservative-closed vale sugli insiemi senza buchi. La classe più semplice di insiemi di questo tipo è quella seguente.

::: definition def:star-shaped (Insieme stellato)
Un insieme $U \subseteq \mathbb{R}^n$ è **stellato** rispetto a un punto $\mathbf{c} \in U$ se il segmento da $\mathbf{c}$ a $\mathbf{x}$ è contenuto in $U$ per ogni $\mathbf{x} \in U$.
:::

::: lean def:star-shaped
:::

Un [[convex-set|insieme convesso]] è stellato rispetto a ciascuno dei suoi punti. Quindi le palle, le scatole e $\mathbb{R}^n$ sono stellati. Il piano privato di una semiretta, come $\mathbb{R}^2 \setminus \{(x, 0) : x \le 0\}$, è stellato rispetto a $(1, 0)$ ma non è convesso. Una corona circolare non è stellata (@fig:li-star-shaped).

::: figure fig:li-star-shaped {fig=n2-star-shaped width=0.85}
(a) L'interno di una stella a cinque punte è stellato rispetto al suo centro $\mathbf{c}$: il segmento da $\mathbf{c}$ a ogni punto della stella resta nella stella. Non è convesso. (b) Una corona circolare non è stellata. Per ogni suo punto $\mathbf{c}$ esiste un punto $\mathbf{x}$ sull'altro lato del buco, e il segmento da $\mathbf{c}$ a $\mathbf{x}$ attraversa il buco.
:::

La dimostrazione del viceversa deriva un integrale lungo i segmenti da $\mathbf{c}$ rispetto al punto finale, una variabile che non è la variabile di integrazione.

::: lemma lem:li-differentiate-under (Derivazione sotto il segno di integrale) {lean="none: the proof needs a bound of the partial derivative near each point from its continuity, and it is long"}
Sia $V \subseteq \mathbb{R}^n$ aperto e sia $\varphi \colon [0, 1] \times V \to \mathbb{R}$ continua. Supponiamo che la derivata parziale $\partial \varphi / \partial x_i$ rispetto alla $i$-esima coordinata di $\mathbf{x} \in V$ esista e sia continua su $[0, 1] \times V$. Allora $h(\mathbf{x}) = \int_0^1 \varphi(t, \mathbf{x}) \, dt$ ha la derivata parziale
$$ \frac{\partial h}{\partial x_i}(\mathbf{x}) = \int_0^1 \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) \, dt , $$ {#eq:li-differentiate-under}
e questa è una funzione continua di $\mathbf{x}$ su $V$.
:::

::: proof
Fissiamo $\mathbf{x} \in V$ e scegliamo $r > 0$ tale che la palla chiusa $\bar B$ di raggio $r$ centrata in $\mathbf{x}$ sia contenuta in $V$. L'insieme $K = [0, 1] \times \bar B$ è chiuso e limitato in $\mathbb{R}^{n+1}$, quindi $\psi = \partial \varphi / \partial x_i$ è uniformemente continua su $K$ per il @thm:uniform-continuity-rn. Sia $\varepsilon > 0$. Esiste $\delta \in (0, r)$ tale che $|\psi(t, \mathbf{y}) - \psi(t, \mathbf{x})| < \varepsilon$ per ogni $t \in [0, 1]$ e ogni $\mathbf{y}$ con $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$. Questo $\delta$ non dipende da $t$.

Sia $0 < |s| < \delta$ e fissiamo $t$. La funzione $u \mapsto \varphi(t, \mathbf{x} + u \mathbf{e}_i)$ è derivabile su un intervallo che contiene $0$ e $s$, con derivata $\psi(t, \mathbf{x} + u \mathbf{e}_i)$. Per il teorema di Lagrange (@thm:mean-value) esiste un numero $u$ compreso tra $0$ e $s$ tale che
$$ \frac{\varphi(t, \mathbf{x} + s\mathbf{e}_i) - \varphi(t, \mathbf{x})}{s} = \psi(t, \mathbf{x} + u \mathbf{e}_i) . $$
Poiché $|u| < \delta$, il secondo membro differisce da $\psi(t, \mathbf{x})$ di meno di $\varepsilon$. Ciò vale per ogni $t$. Il primo membro e $\psi(t, \mathbf{x})$ sono continui in $t$, quindi possiamo integrare su $[0, 1]$ e ottenere
$$ \Big| \frac{h(\mathbf{x} + s\mathbf{e}_i) - h(\mathbf{x})}{s} - \int_0^1 \psi(t, \mathbf{x}) \, dt \Big| \le \varepsilon . $$
Questo dimostra l'@eq:li-differentiate-under. Per la continuità, $\big| \int_0^1 \psi(t, \mathbf{y}) \, dt - \int_0^1 \psi(t, \mathbf{x}) \, dt \big| \le \varepsilon$ per $\lVert \mathbf{y} - \mathbf{x} \rVert < \delta$, con la stessa scelta di $\delta$.
:::

::: theorem thm:poincare-lemma (Campi chiusi su insiemi stellati) {lean="none: the proof needs differentiation under the integral, which this library has not stated yet"}
Sia $U \subseteq \mathbb{R}^n$ aperto e stellato rispetto a $\mathbf{c}$, e sia $\mathbf{F} \colon U \to \mathbb{R}^n$ un campo chiuso. Allora $\mathbf{F}$ è conservativo, e
$$ f(\mathbf{x}) = \int_0^1 \mathbf{F}\big( \mathbf{c} + t(\mathbf{x} - \mathbf{c}) \big) \cdot (\mathbf{x} - \mathbf{c}) \, dt $$ {#eq:li-poincare}
è un potenziale. È l'integrale di linea di $\mathbf{F}$ lungo il segmento da $\mathbf{c}$ a $\mathbf{x}$.
:::

::: proof
Dopo una traslazione possiamo supporre $\mathbf{c} = \mathbf{0}$. Allora $t\mathbf{x} \in U$ per $\mathbf{x} \in U$ e $0 \le t \le 1$, e
$$ f(\mathbf{x}) = \int_0^1 \varphi(t, \mathbf{x}) \, dt , \qquad \varphi(t, \mathbf{x}) = \sum_{j=1}^n F_j(t\mathbf{x}) \, x_j . $$
La funzione $\varphi$ è continua su $[0, 1] \times U$. Per la regola della catena e la regola del prodotto, la sua derivata parziale rispetto a $x_i$ è
$$ \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) = \sum_{j=1}^n t \, \frac{\partial F_j}{\partial x_i}(t\mathbf{x}) \, x_j + F_i(t\mathbf{x}) , $$
che è continua su $[0, 1] \times U$. Ora usiamo che $\mathbf{F}$ è chiuso: $\partial F_j / \partial x_i = \partial F_i / \partial x_j$. Quindi
$$ \frac{\partial \varphi}{\partial x_i}(t, \mathbf{x}) = F_i(t\mathbf{x}) + t \sum_{j=1}^n \frac{\partial F_i}{\partial x_j}(t\mathbf{x}) \, x_j = \frac{d}{dt} \big( t \, F_i(t\mathbf{x}) \big) , $$
dove l'ultimo passaggio è la regola del prodotto e la regola della catena in $t$. Per il @lem:li-differentiate-under e il secondo teorema fondamentale (@thm:ftc-second),
$$ \frac{\partial f}{\partial x_i}(\mathbf{x}) = \int_0^1 \frac{d}{dt} \big( t \, F_i(t\mathbf{x}) \big) \, dt = 1 \cdot F_i(\mathbf{x}) - 0 \cdot F_i(\mathbf{0}) = F_i(\mathbf{x}) . $$
Il lemma dice inoltre che queste derivate parziali sono continue. Quindi $f$ è di classe $C^1$ con $\nabla f = \mathbf{F}$.
:::

Questo teorema è un caso del lemma di Poincaré. Per il campo dell'@ex:li-test, l'@eq:li-poincare con $\mathbf{c} = \mathbf{0}$ dà
$$ f(x, y, z) = \int_0^1 \big( t^2 yz \cdot x + (t^2 xz + 2ty) \cdot y + t^2 xy \cdot z \big) \, dt = xyz + y^2 , $$
lo stesso potenziale.

::: pitfall pit:li-closed-not-enough
Un campo chiuso non è sempre conservativo se l'insieme non è stellato. Il campo angolare della sezione successiva è chiuso su $\mathbb{R}^2 \setminus \{\mathbf{0}\}$, ma il suo integrale di linea attorno alla circonferenza unitaria vale $2\pi$, non 0. Quindi prima di concludere «chiuso, dunque conservativo», controlla l'insieme.
:::

::: check chk:li-conservative
1. Il campo $(e^y, \, x e^y + 1)$ è conservativo su $\mathbb{R}^2$? Se sì, trova un potenziale.
2. Il campo $(x^2 y, \, x y^2)$ è conservativo su $\mathbb{R}^2$?
3. L'insieme $\{(x, y) : y > x^2\}$ è stellato? È convesso?
:::
