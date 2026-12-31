---
title: Vincoli e configurazioni
source: content/C8-classical-mechanics/02-lagrangian-mechanics/01-lagm-opening.md
source_hash: "8c1e180b"
translator: agent
reviewed_by: ""
---

Un sistema di $N$ punti nello spazio ha posizione $\mathbf{x} = (\mathbf{x}_1, \dots, \mathbf{x}_N) \in \mathbb{R}^d$ con $d = 3N$, oppure $d = 2N$ per punti su un piano. Aste, guide e superfici non lasciano che i punti vadano ovunque. Questa sezione descrive le posizioni che restano [@arnold1989, §§17-18].

## Vincoli oonomi

La pallina di un pendolo di lunghezza $\ell$ soddisfa l'equazione $x^2 + y^2 = \ell^2$. Questa è un'equazione tra posizioni e le velocità non vi compaiono.

::: definition def:lagm-holonomic-constraint (Vincolo oonomo)
Sia $W \subseteq \mathbb{R}^d$ aperto, sia $\mathbf{g} = (g_1, \dots, g_k) \colon W \to \mathbb{R}^k$ liscia e sia $\mathbf{c}$ un [[regular-value|valore regolare]] di $\mathbf{g}$ con $\mathbf{g}^{-1}(\mathbf{c})$ non vuoto. Il **vincolo oonomo** dato da $\mathbf{g}$ e $\mathbf{c}$ è la condizione che la posizione soddisfi
$$ \mathbf{g}(\mathbf{x}(t)) = \mathbf{c} \qquad \text{a ogni istante } t . $$ {#eq:lagm-constraint}
:::

::: lean def:lagm-holonomic-constraint
:::

In un valore regolare i gradienti $\nabla g_1(\mathbf{x}), \dots, \nabla g_k(\mathbf{x})$ sono linearmente indipendenti in ogni punto dell'insieme di livello. Così nessuna equazione del vincolo ne ripete un'altra, nemmeno al primo ordine.

::: definition def:lagm-configuration-space (Spazio delle configurazioni)
Lo **spazio delle configurazioni** di un sistema con il vincolo @eq:lagm-constraint è $Q = \mathbf{g}^{-1}(\mathbf{c})$. Per il @thm:sie-regular-level-set è una [[embedded-submanifold|sottovarietà regolare]] di $\mathbb{R}^d$ di dimensione $n = d - k$, con spazi tangenti
$$ T_{\mathbf{x}}Q = \{ \mathbf{v} \in \mathbb{R}^d : \nabla g_j(\mathbf{x}) \cdot \mathbf{v} = 0 \text{ per } j = 1, \dots, k \} . $$ {#eq:lagm-tangent}
Senza vincoli, $Q$ è un insieme aperto di $\mathbb{R}^d$. Il numero $n$ è il numero di gradi di libertà del sistema.
:::

::: lean def:lagm-configuration-space
:::

::: example ex:lagm-spaces (Quattro spazi delle configurazioni)
1. Il pendolo piano: $\lvert\mathbf{x}\rvert^2 = \ell^2$ in $\mathbb{R}^2$. Lì il gradiente $2\mathbf{x}$ non è $\mathbf{0}$. Così $Q$ è una circonferenza e $n = 1$.
2. Il pendolo sferico, con un'asta che ruota in ogni direzione: $\lvert\mathbf{x}\rvert^2 = \ell^2$ in $\mathbb{R}^3$. Così $Q$ è una sfera (@thm:smf-sphere) e $n = 2$.
3. Il pendolo doppio su un piano: $\lvert\mathbf{x}_1\rvert^2 = \ell_1^2$ e $\lvert\mathbf{x}_2 - \mathbf{x}_1\rvert^2 = \ell_2^2$ in $\mathbb{R}^4$. I gradienti $(2\mathbf{x}_1, \mathbf{0})$ e $2(\mathbf{x}_1 - \mathbf{x}_2, \mathbf{x}_2 - \mathbf{x}_1)$ sono indipendenti, poiché $\mathbf{x}_1 \ne \mathbf{0}$ e $\mathbf{x}_2 \ne \mathbf{x}_1$. Così $n = 2$. Nell'@exr:lagm-torus dimostri che $Q$ è il toro $T^2$ dell'@ex:smf-torus.
4. Un corpo rigido con un punto fisso $\mathbf{0}$: sia il corpo in una prima posizione con i suoi punti in $\mathbf{b}_1, \dots, \mathbf{b}_N$, non tutti su una retta per $\mathbf{0}$. Ogni altra posizione è $\mathbf{x}_i = A\mathbf{b}_i$ con un'unica rotazione $A$. Così $Q = SO(3)$, una varietà compatta di dimensione $3$ (@thm:smf-so3). Un corpo libero ha anche la posizione del suo centro di massa, e $Q = \mathbb{R}^3 \times SO(3)$ ha dimensione $6$.
:::

Nell'esempio 4 non abbiamo scritto le equazioni tra le posizioni. Ciò che conta è la varietà, non le funzioni $\mathbf{g}$ che la definiscono.

## Coordinate generalizzate

::: definition def:lagm-generalized-coordinates (Coordinate generalizzate)
Le **coordinate generalizzate** di un sistema con spazio delle configurazioni $Q$ sono le coordinate $q = (q^1, \dots, q^n)$ di una [[smooth-chart|carta liscia]] di $Q$. Per un moto nella carta scriviamo $q(t)$, e $q'(t)$ per le velocità generalizzate. L'inversa della carta è un'applicazione $\mathbf{x} = \mathbf{X}(q)$ in $\mathbb{R}^d$, e i vettori $\partial \mathbf{X}/\partial q^i$ formano una base di $T_{\mathbf{x}}Q$.
:::

::: lean def:lagm-generalized-coordinates
:::

L'ultima affermazione vale perché $\mathbf{X}$ è l'inclusione di $Q$ in una carta. L'inclusione è un'immersione e il suo differenziale manda i vettori coordinati in $\partial\mathbf{X}/\partial q^i$. La @fig:lagm-pendulums mostra le coordinate di tre pendoli. Misuriamo gli angoli dalla posizione più bassa e il terzo asse punta verso l'alto:
$$ \begin{aligned} \text{pendolo:} \quad & \mathbf{X}(q) = \ell(\sin q, -\cos q) , \\ \text{pendolo doppio:} \quad & \mathbf{X}_1 = \ell(\sin\theta_1, -\cos\theta_1) , \quad \mathbf{X}_2 = \mathbf{X}_1 + \ell(\sin\theta_2, -\cos\theta_2) , \\ \text{pendolo sferico:} \quad & \mathbf{X}(\theta, \varphi) = \ell(\sin\theta\cos\varphi, \sin\theta\sin\varphi, -\cos\theta) . \end{aligned} $$ {#eq:lagm-pendulum-charts}
Il pendolo doppio ha qui due aste uguali. Tutti e due i suoi angoli sono misurati dalla verticale: $\theta_2$ non è misurato rispetto all'asta superiore.

::: figure fig:lagm-pendulums {fig=c8-lagm-pendulums width=1.0}
Tre pendoli e le loro coordinate generalizzate. (a) Un angolo $q$. (b) Due angoli, ognuno dalla verticale. (c) L'angolo $\theta$ dalla verticale e l'angolo $\varphi$ attorno ad esso. La circonferenza tratteggiata è il luogo delle posizioni con lo stesso $\theta$.
:::

::: pitfall pit:lagm-one-chart (Una carta basta di rado)
L'angolo $q$ in $(-\pi, \pi)$ esclude la posizione verticale, e nessuna carta copre da sola una circonferenza, un toro o una sfera. Le coordinate $\theta, \varphi$ non funzionano nei due poli, dove $\partial\mathbf{X}/\partial\varphi = \mathbf{0}$. Il difetto è delle coordinate, non della meccanica: vicino a un polo si usa un'altra carta, come $(x, y)$.
:::

Non ogni vincolo è oonomo. Un disco che rotola su un tavolo soddisfa un'equazione tra le sue velocità. Nell'@exr:lagm-rolling-disk dimostri che nessuna equazione tra posizioni può sostituirla.

::: check chk:lagm-opening
1. Due punti si muovono nello spazio e sono uniti da un'asta di lunghezza $1$. Trova la dimensione di $Q$. Quale varietà è?
2. Per $g(x, y) = x^2 - y^2$ su $\mathbb{R}^2$, è $g = 0$ un vincolo oonomo nel senso della @def:lagm-holonomic-constraint? E $g = 1$?
3. Calcola $\partial\mathbf{X}/\partial\theta$ e $\partial\mathbf{X}/\partial\varphi$ per il pendolo sferico, e verifica che sono tangenti alla sfera.
:::
