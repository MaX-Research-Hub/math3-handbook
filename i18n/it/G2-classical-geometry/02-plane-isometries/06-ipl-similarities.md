---
title: Similitudini
source: content/G2-classical-geometry/02-plane-isometries/06-ipl-similarities.md
source_hash: "d9c0eee6"
translator: agent
reviewed_by: ""
---

Una fotografia e il suo ingrandimento hanno la stessa forma e dimensioni diverse. Le applicazioni dall'una all'altra moltiplicano tutte le distanze per un numero.

::: definition def:ipl-similarity (Similitudine)
Sia $k > 0$. Una **similitudine** con rapporto $k$ è un'applicazione $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ tale che $|f(P) f(Q)| = k |PQ|$ per tutti i punti $P$ e $Q$.
:::

::: lean def:ipl-similarity
:::

Le isometrie sono le similitudini con rapporto $1$. Le similitudini più semplici che non sono isometrie dilatano il piano rispetto a un punto.

::: definition def:ipl-dilation (Omotetia)
Sia $C$ un punto e $k \ne 0$ un numero. L'**omotetia** con centro $C$ e fattore $k$ è l'applicazione $\delta_{C, k}(x) = C + k(x - C)$.
:::

::: lean def:ipl-dilation
:::

L'omotetia $\delta_{C, k}$ è una similitudine con rapporto $|k|$. Fissa $C$ e trasforma ogni retta in una retta parallela. Il fattore $k = -1$ dà la rotazione $\rho_{C, \pi}$, il mezzo giro attorno a $C$.

::: proposition prop:ipl-similarity-form (Le similitudini sono affini)
Un'applicazione $f$ è una similitudine con rapporto $k$ esattamente quando $f(x) = kAx + b$ per una matrice ortogonale $A$ e un vettore $b$.
:::

::: proof
Se $f$ è una similitudine con rapporto $k$, allora $g = \delta_{O, 1/k} f$ è un'isometria, quindi $g(x) = Ax + b'$ per il @thm:ipl-affine. Allora $f = \delta_{O, k} g$, e $f(x) = kAx + kb'$. Il viceversa è un calcolo diretto.
:::

::: lean prop:ipl-similarity-form
:::

Quindi una similitudine è diretta o opposta secondo il segno di $\det A$, e conserva gli angoli. Una similitudine con rapporto $k \ne 1$ ha un centro.

::: theorem thm:ipl-similarity-fixed-point (Il centro di una similitudine)
Una similitudine $f$ con rapporto $k \ne 1$ ha esattamente un punto fisso.
:::

::: proof
Scriviamo $f(x) = kAx + b$. Un punto fisso è una soluzione di $(I - kA)x = b$. Se $(I - kA)x = 0$, allora $\lVert x \rVert = k \lVert Ax \rVert = k \lVert x \rVert$, quindi $x = 0$. Quindi $I - kA$ è invertibile, e la soluzione esiste ed è unica.
:::

::: lean thm:ipl-similarity-fixed-point
:::

Sia $f$ una similitudine diretta con rapporto $k \ne 1$ e punto fisso $c$. Allora $A = R_\theta$, e $f(x) = c + kR_\theta(x - c)$. Quindi $f = \delta_{c, k} \rho_{c, \theta}$, una rotazione e un'omotetia con lo stesso centro, che commutano. Un'applicazione di questo tipo è una **rotomotetia** con centro $c$, angolo $\theta$ e rapporto $k$. La @fig:ipl-spiral mostra come essa trasforma un triangolo e una successione di punti.

::: figure fig:ipl-spiral {fig=g2-ipl-spiral width=0.6}
Una rotomotetia $f$ con centro $c$, angolo $30^\circ$ e rapporto $0.8$. I triangoli $T$, $f(T)$, $f^2(T)$ e così via ruotano attorno a $c$ e si restringono verso di esso. I punti $x$, $f(x)$, $f^2(x)$ stanno su una spirale che si avvolge attorno a $c$.
:::

Le similitudini hanno una forma breve nei numeri complessi. Identifichiamo il punto $(x, y)$ con $z = x + iy$. La rotazione $R_\theta$ è il prodotto per $e^{i\theta}$, e la riflessione rispetto all'asse $x$ è la coniugazione $z \mapsto \overline{z}$.

::: proposition prop:ipl-complex-form (Similitudini in forma complessa) {lean="none: this library has not stated it yet"}
Le similitudini dirette sono le applicazioni $z \mapsto az + b$ con $a \ne 0$, e le similitudini opposte sono le applicazioni $z \mapsto a\overline{z} + b$ con $a \ne 0$. Il rapporto è $|a|$, quindi le isometrie sono le applicazioni con $|a| = 1$. Se $a \ne 1$, l'applicazione $z \mapsto az + b$ ha il punto fisso $b/(1 - a)$.
:::

::: proof
Scriviamo $a = ke^{i\theta}$ con $k = |a|$. Per la @prop:ipl-similarity-form una similitudine diretta è $x \mapsto kR_\theta x + b$, e questa è $z \mapsto ke^{i\theta}z + b$. Una similitudine opposta ha $A = S_\varphi = R_{2\varphi} S_0$, dove $S_0$ è la riflessione rispetto all'asse $x$, e quindi è $z \mapsto ke^{2i\varphi}\overline{z} + b$. Il punto fisso risolve $z = az + b$.
:::

::: example ex:ipl-segment-similarity (Una similitudine da due punti)
Per due segmenti $AB$ e $A'B'$ con $A \ne B$ e $A' \ne B'$, esiste esattamente una similitudine diretta con $A \mapsto A'$ e $B \mapsto B'$. Risolviamo $aA + b = A'$ e $aB + b = B'$ nei numeri complessi: $a = (B' - A')/(B - A)$ e $b = A' - aA$. Per $A = 0$, $B = 1$, $A' = 1$, $B' = 1 + i$ si ottiene $a = i$ e $b = 1$. L'applicazione $z \mapsto iz + 1$ è la rotazione di $\pi/2$ attorno a $1/(1 - i) = (1 + i)/2$.
:::

::: check chk:ipl-similarities
1. Trova il rapporto e il punto fisso di $z \mapsto 2z + 3$.
2. Scrivi l'omotetia $\delta_{C, 3}$ con $C = 1 + i$ in forma complessa.
3. L'applicazione $z \mapsto 2\overline{z}$ è una rotomotetia?
:::
