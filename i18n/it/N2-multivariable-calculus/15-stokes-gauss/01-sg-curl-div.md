---
title: Rotore e divergenza
source: content/N2-multivariable-calculus/15-stokes-gauss/01-sg-curl-div.md
source_hash: "73231e98"
translator: agent
reviewed_by: ""
---

In questo capitolo un campo vettoriale nello spazio è un'applicazione $\mathbf{F} = (P, Q, R)$ da un aperto $U \subseteq \mathbb{R}^3$ a $\mathbb{R}^3$. Nel piano, il Capitolo 13 ha dato a un campo due funzioni: il rotore scalare $Q_x - P_y$, che misura la rotazione, e la divergenza $P_x + Q_y$, che misura la dispersione. Nello spazio la divergenza resta una funzione. Il rotore diventa un vettore, perché un fluido nello spazio può ruotare attorno a ciascun asse, e la quantità di rotazione dipende dall'asse.

## Le due definizioni

::: definition def:curl (Rotore)
Sia $\mathbf{F} = (P, Q, R)$ un campo vettoriale di classe $C^1$ su un aperto $U \subseteq \mathbb{R}^3$. Il **rotore** di $\mathbf{F}$ è il campo vettoriale
$$ \operatorname{curl} \mathbf{F} = \Big( \frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}, \ \frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}, \ \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \quad \text{su } U . $$ {#eq:sg-curl}
:::

::: lean def:curl
:::

::: definition def:divergence (Divergenza)
Sia $\mathbf{F} = (F_1, \dots, F_n)$ un campo vettoriale di classe $C^1$ su un aperto $U \subseteq \mathbb{R}^n$. La [divergenza]{.idx} di $\mathbf{F}$ è la funzione
$$ \operatorname{div} \mathbf{F} = \frac{\partial F_1}{\partial x_1} + \dots + \frac{\partial F_n}{\partial x_n} \quad \text{su } U . $$
Per $\mathbf{F} = (P, Q, R)$ nello spazio vale $P_x + Q_y + R_z$.
:::

::: lean def:divergence
:::

Per $n = 2$ questa è la divergenza della @def:divergence-plane. La terza coordinata del rotore è il rotore scalare della @def:scalar-curl. In particolare, un campo piano $(P(x, y), Q(x, y))$, esteso al campo $(P, Q, 0)$ nello spazio, ha rotore $(0, 0, Q_x - P_y)$: ruota solo attorno ad assi verticali.

C'è una regola per ricordare entrambe le formule. Scriviamo $\nabla = (\partial_x, \partial_y, \partial_z)$ come un vettore le cui coordinate sono gli operatori di derivazione parziale. Questo vettore è l'**operatore nabla**. Allora
$$ \operatorname{div} \mathbf{F} = \nabla \cdot \mathbf{F} , \qquad \operatorname{curl} \mathbf{F} = \nabla \times \mathbf{F} = \det \begin{pmatrix} \mathbf{e}_1 & \mathbf{e}_2 & \mathbf{e}_3 \\ \partial_x & \partial_y & \partial_z \\ P & Q & R \end{pmatrix} , $$
dove il determinante è sviluppato lungo la sua prima riga, come per il prodotto vettoriale in A1, e $\partial_x$ per $Q$ significa $Q_x$. Per una funzione $f$, il gradiente è $\nabla f$. Molti testi scrivono $\nabla \cdot \mathbf{F}$ e $\nabla \times \mathbf{F}$ invece di $\operatorname{div} \mathbf{F}$ e $\operatorname{curl} \mathbf{F}$.

::: example ex:sg-rotation (Una rotazione rigida)
Un corpo solido ruota attorno all'asse $z$ con velocità angolare $\omega$. La velocità del suo punto $\mathbf{x} = (x, y, z)$ è $\mathbf{F} = (-\omega y, \ \omega x, \ 0)$. Allora
$$ \operatorname{curl} \mathbf{F} = \big( 0 - 0, \ 0 - 0, \ \omega - (-\omega) \big) = (0, 0, 2\omega) , \qquad \operatorname{div} \mathbf{F} = 0 . $$
Il rotore è diretto lungo l'asse di rotazione e la sua lunghezza è il doppio della velocità angolare. In generale, la rotazione con vettore velocità angolare $\boldsymbol{\omega}$ ha campo di velocità $\boldsymbol{\omega} \times \mathbf{x}$, e il suo rotore è $2\boldsymbol{\omega}$ (@exr:sg-compute).
:::

::: example ex:sg-radial (Campi radiali)
Il campo $\mathbf{F}(\mathbf{x}) = \mathbf{x}$ ha $\operatorname{div} \mathbf{F} = 1 + 1 + 1 = 3$ e $\operatorname{curl} \mathbf{F} = \mathbf{0}$. Il campo inversamente proporzionale al quadrato della distanza $\mathbf{E}(\mathbf{x}) = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ dell'@ex:surf-inverse-square è definito per $\mathbf{x} \ne \mathbf{0}$. Scriviamo $\rho = \lVert \mathbf{x} \rVert$, così che $\partial \rho / \partial x = x/\rho$. Allora
$$ \frac{\partial}{\partial x} \Big( \frac{x}{\rho^3} \Big) = \frac{1}{\rho^3} - \frac{3x^2}{\rho^5} , $$
e lo stesso vale per $y$ e $z$. La somma è $3/\rho^3 - 3(x^2 + y^2 + z^2)/\rho^5 = 0$. Quindi $\operatorname{div} \mathbf{E} = 0$ in ogni punto $\mathbf{x} \ne \mathbf{0}$, e anche $\operatorname{curl} \mathbf{E} = \mathbf{0}$.
:::

## Il rotore come densità di circolazione

Immergiamo una piccola ruota a palette in un fluido in movimento nel punto $\mathbf{p}$, con il suo asse lungo un versore $\mathbf{n}$. Il fluido spinge sulle palette, e la ruota gira quando la spinta su un lato è più forte che sull'altro. Nella @sec:sg-stokes-patch dimostriamo che
$$ \mathbf{n} \cdot \operatorname{curl} \mathbf{F}(\mathbf{p}) = \lim_{\rho \to 0} \frac{1}{\pi \rho^2} \oint_{C_\rho} \mathbf{F} \cdot d\mathbf{r} , $$ {#eq:sg-curl-limit}
dove $C_\rho$ è la circonferenza di raggio $\rho$ attorno a $\mathbf{p}$ nel piano ortogonale a $\mathbf{n}$. La circonferenza è percorsa in senso antiorario vista dalla punta di $\mathbf{n}$. Quindi $\mathbf{n} \cdot \operatorname{curl} \mathbf{F}(\mathbf{p})$ è la circolazione per unità di area attorno all'asse $\mathbf{n}$, e la ruota gira più velocemente quando il suo asse è diretto lungo $\operatorname{curl} \mathbf{F}(\mathbf{p})$. Un campo con $\operatorname{curl} \mathbf{F} = \mathbf{0}$ su $U$ è [irrotazionale]{.idx}.

La @fig:sg-curl-paddle confronta due campi che scorrono entrambi attorno all'asse $z$. Le linee di flusso non mostrano il rotore. Il vortice del pannello (b) scorre su circonferenze, ma non fa girare la ruota.

::: figure fig:sg-curl-paddle {fig=n2-curl-paddle width=0.95}
Due campi che scorrono su circonferenze attorno all'asse $z$, visti dall'alto, con una ruota a palette nel punto $(1, 0, 0)$. (a) La rotazione rigida $(-y, x, 0)$ ha rotore $(0, 0, 2)$, e la ruota gira in senso antiorario, come mostra la freccia curva. (b) Il vortice $(-y, x, 0)/(x^2 + y^2)$ è più veloce vicino all'asse, e il suo rotore è $\mathbf{0}$ lontano dall'asse. Il fluido si muove più velocemente sulla paletta interna che su quella esterna, ma le linee di flusso si curvano anche attorno all'asse, e i due effetti si annullano a vicenda: la ruota non gira.
:::

## La divergenza come densità di sorgenti

La divergenza misura quanto fluido esce da una piccola regione attorno a un punto. Sia $Q_h$ il cubo di lato $h$ con centro $\mathbf{p}$. Nella @sec:sg-gauss-box dimostriamo che
$$ \operatorname{div} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^3} \iint_{\partial Q_h} \mathbf{F} \cdot d\mathbf{S} , $$ {#eq:sg-div-limit}
dove $\partial Q_h$ ha la normale esterna. Quindi la divergenza è il flusso uscente per unità di volume. Dove $\operatorname{div} \mathbf{F} > 0$ il campo ha una sorgente, dove $\operatorname{div} \mathbf{F} < 0$ ha un pozzo, e un campo con $\operatorname{div} \mathbf{F} = 0$ su $U$ è [a divergenza nulla]{.idx}. La @fig:sg-divergence-source mostra i tre casi.

::: figure fig:sg-divergence-source {fig=n2-divergence-source width=0.95}
Tre campi nel piano $xy$ e un piccolo quadrato attorno al punto $(0.5, 0.5)$. (a) Il campo $(x, y, 0)$ ha divergenza 2: dal quadrato esce più fluido di quanto ne entra. (b) Il campo $(-x, -y, 0)$ ha divergenza $-2$. (c) La rotazione $(-y, x, 0)$ ha divergenza 0: il fluido entra nel quadrato attraverso due lati ed esce attraverso gli altri due con la stessa portata.
:::

Il campo inversamente proporzionale al quadrato della distanza dell'@ex:sg-radial è a divergenza nulla, ma il suo flusso attraverso ogni sfera centrata nell'origine è $4\pi$ per l'@ex:surf-inverse-square. Non c'è contraddizione. Il campo non è definito nell'origine, e la sorgente di tutto il flusso si trova proprio lì. Riprendiamo questo punto nella @sec:sg-applications.

::: check chk:sg-curl-div
1. Calcola il rotore e la divergenza di $\mathbf{F} = (yz, \ xz, \ xy)$ e di $\mathbf{G} = (x^2, \ -2xy, \ z)$.
2. Sia $\mathbf{F} = (0, 0, f(x, y))$, con $f$ di classe $C^1$. Dimostra che $\operatorname{curl} \mathbf{F} = (f_y, -f_x, 0)$, e che questo vettore è ortogonale a $\nabla f$.
:::
