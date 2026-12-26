---
title: Laplace e il principio di Dirichlet
source: content/N9-partial-differential-equations/08-energy-methods/02-pne-laplace.md
source_hash: "1c93dc8b"
translator: agent
reviewed_by: ""
---

## Tre condizioni al bordo

::: definition def:pne-dirichlet-integral (Integrale di Dirichlet)
L'**integrale di Dirichlet** di una funzione $v$ di classe $C^1$ su un aperto $U$ è
$$ D(v) = \int_U |\nabla v|^2 \, dx \in [0, \infty] . $$ {#eq:pne-dirichlet-integral}
:::

::: lean def:pne-dirichlet-integral
:::

Sia $u$ la temperatura in un corpo $U$ in equilibrio, con una sorgente di calore $f$. Possiamo fissare la temperatura sulla superficie (Dirichlet), oppure il calore che vi entra (Neumann). Oppure la superficie perde calore verso l'aria, di più dove è più calda. Un coefficiente $a \ge 0$ per questa perdita dà la condizione di Robin.

::: proposition prop:pne-elliptic (Unicità per Dirichlet, Neumann e Robin) {lean="none: needs the Green identity with the normal derivative on a bounded domain, which Mathlib does not have"}
Sia $U$ limitato con bordo regolare, e siano $u_1$ e $u_2$ di classe $C^2$ su $\bar U$ con $-\Delta u_1 = -\Delta u_2$ in $U$.

1. (Dirichlet) Se $u_1 = u_2$ su $\partial U$, allora $u_1 = u_2$.
2. (Neumann) Se $\partial_\nu u_1 = \partial_\nu u_2$ su $\partial U$, allora $u_1 - u_2$ è costante su ogni componente di $U$.
3. (Robin) Sia $U$ connesso, e sia $a \ge 0$ una funzione continua su $\partial U$ non identicamente nulla. Se $\partial_\nu u_1 + a u_1 = \partial_\nu u_2 + a u_2$ su $\partial U$, allora $u_1 = u_2$.
:::

::: proof
Sia $w = u_1 - u_2$. Allora $\Delta w = 0$. Nelle parti 1 e 2 l'integrale di bordo nell'@eq:pne-laplace-energy è $0$. Quindi $\nabla w = 0$ e $w$ è costante su ogni componente. Nella parte 1 ogni componente ha un punto di bordo, dove $w = 0$. Quindi le costanti sono $0$. La parte 3 è l'oggetto dell'@exr:pne-robin.
:::

Per il problema di Dirichlet il principio del massimo dà di più, e vale per ogni aperto limitato e per funzioni solo continue su $\bar U$ (@cor:plp-uniqueness). La dimostrazione per energia usa il teorema della divergenza e $\partial_\nu w$, quindi richiede un bordo regolare e funzioni di classe $C^2$ su $\bar U$. In cambio tratta tutte e tre le condizioni con lo stesso ragionamento. Non dimostra niente sull'esistenza. Il problema di Neumann ha soluzione solo se i suoi dati sono in equilibrio (@ex:pcl-neumann, @exr:pne-neumann-condition).

La condizione $a \ge 0$ è necessaria. Su $(-1, 1)$ la funzione $w = x$ ha $w'' = 0$, e $\partial_\nu w - w = 0$ a entrambi gli estremi. Quindi per $a = -1$ l'unicità non vale.

## L'integrale di Dirichlet minimo

**Il principio di Dirichlet per l'equazione di Laplace** afferma: tra tutte le funzioni con valori al bordo assegnati, quella armonica ha il più piccolo integrale di Dirichlet.

::: theorem thm:pne-dirichlet (Principio di Dirichlet) {lean="none: needs the Green identity on a bounded domain and the solution of the Dirichlet problem, which Mathlib does not have"}
Sia $U$ limitato con bordo regolare, e sia $u$ di classe $C^2$ su $\bar U$. Sia $\mathcal{A}$ l'insieme di tutte le $v$ di classe $C^1$ su $\bar U$ con $v = u$ su $\partial U$.

1. Se $\Delta u = 0$ in $U$, allora per ogni $v \in \mathcal{A}$
$$ D(v) = D(u) + D(v - u) . $$ {#eq:pne-pythagoras}
Quindi $D(v) \ge D(u)$, con uguaglianza solo per $v = u$.
2. Viceversa, se $D(u) \le D(v)$ per ogni $v \in \mathcal{A}$, allora $\Delta u = 0$ in $U$.
:::

::: proof
Piano: sviluppiamo $D(u + \varphi)$ e integriamo per parti il termine misto.

*Parte 1.* Sia $\varphi = v - u$. Allora $\varphi = 0$ su $\partial U$, e
$$ D(u + \varphi) = D(u) + 2 \int_U \nabla u \cdot \nabla\varphi \, dx + D(\varphi) . $$ {#eq:pne-expand}
Il campo $\varphi \nabla u$ è di classe $C^1$ su $\bar U$, perché $u$ è di classe $C^2$. Per il teorema della divergenza
$$ \int_U \nabla u \cdot \nabla\varphi \, dx = \int_{\partial U} \varphi \, \partial_\nu u \, dS - \int_U \varphi \, \Delta u \, dx = 0 . $$
Questa è l'@eq:pne-pythagoras. Se $D(v) = D(u)$, allora $D(\varphi) = 0$. Quindi $\varphi$ è costante su ogni componente di $U$, e la costante è $0$ perché $\varphi = 0$ su $\partial U$.

*Parte 2.* Sia $\varphi \in C_c^\infty(U)$ e $s \in \mathbb{R}$. Allora $u + s\varphi \in \mathcal{A}$, e per l'@eq:pne-expand
$$ 0 \le D(u + s\varphi) - D(u) = 2s \int_U \nabla u \cdot \nabla\varphi \, dx + s^2 D(\varphi) . $$
Dividi per $s > 0$ e per $s < 0$ e fai tendere $s \to 0$. Quindi l'integrale è $0$, e per il teorema della divergenza $\int_U \varphi \, \Delta u \, dx = 0$ per ogni $\varphi \in C_c^\infty(U)$. Se $\Delta u$ non fosse $0$ in un punto, avrebbe un segno definito in una palla intorno al punto, e una funzione $\varphi \ge 0$ in questa palla con $\varphi \ne 0$ darebbe un assurdo.
:::

La formula dell'@eq:pne-pythagoras è il teorema di Pitagora per la forma $\int \nabla u \cdot \nabla v \, dx$. La dimostrazione richiede $\partial_\nu u$ su $\partial U$. Una funzione armonica con valori al bordo continui può non averla, e la @sec:pne-counterexample mostra che cosa succede allora.

::: example ex:pne-disc (Funzioni test sul disco)
Sia $U$ il disco unitario nel piano, con coordinate polari $r, \theta$, e sia $m \ge 1$ un intero. In coordinate polari $|\nabla v|^2 = v_r^2 + r^{-2} v_\theta^2$. Per $p > 1$, oppure $p = m = 1$, la funzione $v = r^p \cos m\theta$ è di classe $C^1$ su $\bar U$, con
$$ D(v) = \pi \int_0^1 (p^2 + m^2) \, r^{2p - 1} \, dr = \frac\pi2 \Big( p + \frac{m^2}{p} \Big) . $$
Tutte queste funzioni hanno valori al bordo $\cos m\theta$. Il minimo rispetto a $p$ è in $p = m$, dove $v = r^m \cos m\theta$ è armonica, e $D(v) = \pi m$. La @fig:pne-dirichlet mostra il caso $m = 2$: le potenze $p = 1.2$, $2$ e $5$ danno $2.267 \pi$, $2\pi$ e $2.9 \pi$.
:::

::: figure fig:pne-dirichlet {fig=n9-pne-dirichlet width=0.95}
Funzioni test $v = r^p \cos 2\theta$ sul disco unitario. (a) Il profilo $r^p$ per $p = 1.2$, $2$ e $5$. (b) Il numero $D(v)/\pi = \frac12 \big( p + \frac4p \big)$ in funzione di $p$, con le tre funzioni come punti. La funzione armonica $p = 2$ ha il valore minimo, $2$.
:::

Una sorgente non è un ostacolo. L'@exr:pne-source mostra che la soluzione di $-\Delta u = f$ rende minimo $\frac12 D(v) - \int_U f v \, dx$.

::: check chk:pne-laplace
1. Il problema di Neumann su due dischi disgiunti ha soluzioni. Quante costanti libere ha la soluzione generale?
2. Per $U = (0, 1)$, quale funzione con $v(0) = 0$ e $v(1) = 1$ ha il più piccolo $\int_0^1 v'^2 \, dx$? Dimostra che $v = x^2$ soddisfa l'@eq:pne-pythagoras.
3. Sia $u$ armonica e di classe $C^2$ su $\bar U$, e sia $v \in \mathcal{A}$ con $D(v) \le D(u) + \varepsilon$. Che cosa puoi dire di $\nabla v - \nabla u$?
:::
