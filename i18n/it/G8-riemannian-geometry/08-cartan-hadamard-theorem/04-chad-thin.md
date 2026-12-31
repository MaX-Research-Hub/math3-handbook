---
title: Triangoli sottili
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/04-chad-thin.md
source_hash: "f0a232eb"
translator: agent
reviewed_by: ""
---

La disuguaglianza del coseno confronta un lato con il piano. Il teorema successivo confronta tutte le corde di un triangolo. Per tre punti $x, y, z$ della varietà di Hadamard $H$, un *triangolo di confronto* è un triangolo $\bar{x}, \bar{y}, \bar{z}$ nel piano con gli stessi tre lati. È unico a meno di un'isometria del piano. Un punto $a$ sul lato $xy$ ha il *punto di confronto* $\bar{a}$ sul segmento $\bar{x}\bar{y}$ con $|\bar{x} - \bar{a}| = d(x, a)$.

::: theorem thm:chad-cat0 (I triangoli sono sottili)
1. Sia $p \in H$ e sia $c \colon [0, 1] \to H$ una geodetica di lunghezza $L$. Allora per $t \in [0, 1]$
$$ d(p, c(t))^2 \le (1 - t) \, d(p, c(0))^2 + t \, d(p, c(1))^2 - t(1 - t) L^2 . $$ {#eq:chad-cat0}
2. Siano $a, b$ punti sui lati del triangolo $x, y, z$, con i punti di confronto $\bar{a}, \bar{b}$. Allora $d(a, b) \le |\bar{a} - \bar{b}|$.
:::

::: proof
Per la parte 1, sia $h(t) = d(p, c(t))^2 - L^2 t^2$. Per la @prop:chad-convex, 1, $h'' \ge 2L^2 - 2L^2 = 0$. Quindi $h(t) \le (1 - t)h(0) + t h(1)$, che è la tesi. Nel piano $h'' = 0$, e c'è uguaglianza.

Per la parte 2, se $a$ e $b$ stanno su uno stesso lato, tutte e due le distanze sono uguali. Altrimenti sia $a$ su $xy$ e $b$ su $xz$, alla frazione $t$ del percorso da $x$ a $z$. Considera prima $p = z$ e il lato $xy$ nella parte 1. Nel piano vale l'uguaglianza con gli stessi numeri nel secondo membro, quindi $d(z, a) \le |\bar{z} - \bar{a}|$. Ora prendi $p = a$ e il lato $xz$:
$$ d(a, b)^2 \le (1 - t) \, d(a, x)^2 + t \, d(a, z)^2 - t(1 - t) \, d(x, z)^2 . $$
Qui $d(a, x) = |\bar{a} - \bar{x}|$ e $d(a, z) \le |\bar{a} - \bar{z}|$. Quindi il secondo membro è al più $|\bar{a} - \bar{b}|^2$.
:::

Le due corde della @fig:chad-triangle mostrano l'entità dell'effetto.

::: figure fig:chad-triangle {fig=g8-chad-triangle width=1.0}
(a) Un triangolo in $\mathbb{H}^2$ con i lati $d(x, y) = 3$, $d(x, z) = 2.8$ e $d(y, z) = 3.2$. Il punto $a$ è il punto medio di $xy$, e $b$ sta a $\frac{3}{5}$ del percorso da $x$ a $z$. La corda ha $d(a, b) = 1.175$. (b) Il triangolo di confronto, dove la corda ha lunghezza $1.759$. Le somme degli angoli sono $74.6°$ e $180°$.
:::

L'enunciato 2 parla solo di distanze, non di tensori o derivate. Quindi ha senso in spazi che non sono varietà, e l'ultima sezione di questo capitolo torna su questo. Sulla sfera la disuguaglianza non vale. In un triangolo con tre angoli retti tutti i lati sono $\frac{\pi}{2}$. La distanza da un vertice al punto medio del lato opposto è $\frac{\pi}{2}$, e il valore di confronto è $\frac{\sqrt{3}}{2} \cdot \frac{\pi}{2}$.

## Il punto più vicino di un insieme convesso

::: proposition prop:chad-projection (Proiezione)
Sia $C \subseteq H$ un insieme convesso chiuso non vuoto. Ogni $x \in H$ ha esattamente un punto più vicino $\pi_C(x)$ in $C$. Per ogni $y \in C$
$$ d(x, y)^2 \ge d(x, \pi_C(x))^2 + d(\pi_C(x), y)^2 , $$ {#eq:chad-projection}
e l'applicazione $\pi_C \colon H \to C$ è continua.
:::

::: proof
Le palle chiuse di $H$ sono compatte (@thm:hori-hopf-rinow), quindi $x$ ha un punto più vicino $q$ in $C$. Sia $y \in C$ e sia $c$ la geodetica da $q$ a $y$. Sta in $C$, quindi per l'@eq:chad-cat0
$$ d(x, q)^2 \le d(x, c(t))^2 \le (1 - t) \, d(x, q)^2 + t \, d(x, y)^2 - t(1 - t) \, d(q, y)^2 . $$
Sottrai $(1 - t) d(x, q)^2$, dividi per $t$ e fai tendere $t$ a $0$. Questa è l'@eq:chad-projection per $q$. Se anche $y$ è un punto più vicino, allora ne segue $d(q, y) = 0$.

Per la continuità sia $x_i \to x$ e $q_i = \pi_C(x_i)$. Allora $d(x_i, q_i) \le d(x_i, q)$, quindi la successione $q_i$ è limitata. Il limite $q'$ di una sottosuccessione convergente sta in $C$ e soddisfa $d(x, q') \le d(x, q)$, quindi $q' = q$. Quindi $q_i \to q$.
:::

Sulla sfera l'unicità non vale: ogni punto dell'equatore è un punto più vicino al polo nord. L'@exr:chad-projection mostra di più in $H$: l'applicazione $\pi_C$ non aumenta le distanze.

::: check chk:chad-thin
1. Dove nella dimostrazione della parte 2 del @thm:chad-cat0 si usa due volte la parte 1?
2. Quali triangoli di $\mathbb{R}^n$ hanno l'uguaglianza nella parte 2 del @thm:chad-cat0?
3. Sia $C$ l'immagine di una geodetica di $\mathbb{H}^2$. Per $x \notin C$, qual è l'angolo in $\pi_C(x)$ tra $C$ e la geodetica verso $x$?
:::
