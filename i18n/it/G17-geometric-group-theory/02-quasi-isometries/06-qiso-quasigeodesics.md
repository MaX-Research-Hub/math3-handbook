---
title: Quasi-geodetiche
source: content/G17-geometric-group-theory/02-quasi-isometries/06-qiso-quasigeodesics.md
source_hash: "6df12821"
translator: agent
reviewed_by: ""
---

::: definition def:qiso-quasi-geodesic (Quasi-geodetica)
Una **quasi-geodetica** in uno spazio metrico $X$ è un embedding quasi-isometrico $\gamma \colon I \to X$ di un intervallo $I \subseteq \mathbb{R}$.
:::

Un embedding quasi-isometrico manda le geodetiche in quasi-geodetiche, che possono avere salti. Una quasi-geodetica può non restare vicina a una geodetica (@fig:qiso-spiral).

::: figure fig:qiso-spiral {fig=g17-qiso-spiral width=1.0}
La spirale $\gamma(t) = t(\cos \log t, \sin \log t)$ per $1 \leq t \leq T$ con $T = e^{2\pi}$, e il segmento da $\gamma(1)$ a $\gamma(T)$. (a) La curva intera. L'estremo della linea tratteggiata è $\gamma(Te^{-\pi/2})$, a distanza $0.2079 \, T$ sotto il segmento. (b) La parte vicino a $0$, ingrandita del fattore $e^{\pi} = 23.14$. È la stessa curva, ruotata di $\pi$.
:::

::: proposition prop:qiso-spiral (La spirale logaritmica)
Sia $\gamma \colon [1, \infty) \to \mathbb{R}^2$, $\gamma(t) = t(\cos \log t, \sin \log t)$. Allora
$$ |s - t| \leq |\gamma(s) - \gamma(t)| \leq \sqrt2 \, |s - t| \qquad \text{per ogni } s, t \geq 1 , $$ {#eq:qiso-spiral}
quindi $\gamma$ è una quasi-geodetica con $L = \sqrt2$ e $C = 0$. Non esiste una costante $D$ tale che per ogni $T$ i punti $\gamma(t)$ con $1 \leq t \leq T$ distino al più $D$ dal segmento da $\gamma(1)$ a $\gamma(T)$.
:::

::: proof
Poiché $|\gamma(t)| = t$, la disuguaglianza triangolare dà la minorazione. La derivata $\gamma'(t) = (\cos \log t, \sin \log t) + (-\sin \log t, \cos \log t)$ è la somma di due vettori unitari ortogonali, quindi ha lunghezza $\sqrt2$. Questo dà la maggiorazione.

Sia $T = e^{2\pi k}$ con un intero $k \geq 1$. Allora $\gamma(1) = (1, 0)$ e $\gamma(T) = (T, 0)$. Il punto $\gamma(Te^{-\pi/2}) = (0, -Te^{-\pi/2})$ ha una distanza di almeno $e^{-\pi/2} T > 0.2 \, T$ dal segmento.
:::

Nel piano iperbolico questo non può accadere. Il Capitolo 4 mostra che una quasi-geodetica in $\mathbb{H}^2$ dista dalla geodetica con gli stessi estremi al più una costante che dipende solo da $L$ e $C$.

::: check chk:qiso-quasigeodesics
1. $t \mapsto (t, \sqrt{t})$, $t \geq 0$, è una quasi-geodetica nel piano? E $t \mapsto (t, t^2)$?
2. Un cammino in $\mathbb{Z}^2$ compie $n$ passi a destra e poi $n$ passi in alto. È una geodetica della metrica delle parole. Quanto dista il suo angolo dal segmento che ne congiunge gli estremi nel piano?
:::
