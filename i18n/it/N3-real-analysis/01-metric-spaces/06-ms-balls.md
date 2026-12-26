---
title: Palle, insiemi limitati e diametro
source: content/N3-real-analysis/01-metric-spaces/06-ms-balls.md
source_hash: "d4816bfb"
translator: agent
reviewed_by: ""
---

In N1 un limite è stato definito con gli intervalli: $a_n \to L$ quando ogni intervallo $(L - \varepsilon, L + \varepsilon)$ contiene $a_n$ per ogni $n$ abbastanza grande. L'intervallo è l'insieme dei numeri a distanza minore di $\varepsilon$ da $L$. In uno spazio metrico lo stesso insieme è una palla.

::: definition def:ms-ball (Palle aperte e chiuse)
Sia $(X, d)$ uno spazio metrico, $x \in X$ e $r > 0$. La **palla aperta** di raggio $r$ centrata in $x$ è
$$ B(x, r) = \{ y \in X : d(x, y) < r \} , $$
e la **palla chiusa** di raggio $r$ centrata in $x$ è
$$ \overline{B}(x, r) = \{ y \in X : d(x, y) \le r \} . $$
:::

::: lean def:ms-ball
:::

Ogni palla contiene il suo centro $x$, poiché $d(x, x) = 0 < r$. In $\mathbb{R}$ la palla aperta $B(x, r)$ è l'intervallo $(x - r, x + r)$ e la palla chiusa è $[x - r, x + r]$. Nel piano le palle di raggio 1 centrate nell'origine sono i tre insiemi della @fig:ms-opening, uno per ciascuna delle metriche $d_1$, $d_2$ e $d_\infty$. In un sottospazio $Y$ di $X$, la palla centrata in un punto $y$ di $Y$ è la palla di $X$ ristretta a $Y$: è $B(y, r) \cap Y$. In $[0, 1]$ come sottospazio di $\mathbb{R}$, per esempio, la palla aperta di raggio $\tfrac12$ centrata in $0$ è $[0, \tfrac12)$.

## Una galleria di palle

::: example ex:ms-ball-gallery (Palle in più metriche)
1. Nella metrica discreta, $B(x, r) = \{x\}$ per $r \le 1$ e $B(x, r) = X$ per $r > 1$. La palla chiusa $\overline{B}(x, 1)$ è tutto $X$, mentre la palla aperta con lo stesso raggio è $\{x\}$.
2. Nella distanza 3-adica su $\mathbb{Z}$, la palla aperta $B(0, 1)$ è l'insieme dei numeri interi $n$ con $|n|_3 < 1$, cioè i multipli di 3. Contiene $-6$, $-3$, 0, 3 e 6, e nessuno degli interi compresi tra loro.
:::

Per un altro esempio, immagina un paese in cui ogni linea ferroviaria passa per la capitale, come un tempo si diceva delle linee di Francia e di Parigi. Mettiamo la capitale nell'origine $P$ del piano e scriviamo $\lVert x \rVert$ per la lunghezza euclidea di un punto $x$. Se due punti $x$ e $y$ stanno su una stessa retta per $P$, un treno va dritto da uno all'altro e la distanza è $\lVert x - y \rVert$. Altrimenti il viaggio passa per la capitale e la distanza è $\lVert x \rVert + \lVert y \rVert$. Questa è la [metrica ferroviaria francese]{.idx}, e l'@exr:ms-railway dimostra che è una metrica.

Sia $x$ un punto con $\lVert x \rVert = 1$ e prendiamo il raggio $r = 2$. Un punto $y$ fuori dalla retta per $P$ e $x$ appartiene a $B(x, 2)$ quando $1 + \lVert y \rVert < 2$, cioè quando $\lVert y \rVert < 1$. Un punto su quella retta appartiene alla palla quando $\lVert y - x \rVert < 2$. Quindi la palla è il disco aperto di raggio 1 centrato in $P$ insieme a un segmento della retta, dalla distanza 1 dietro $P$ alla distanza 3 davanti, come nella @fig:ms-balls-gallery (b).

::: figure fig:ms-balls-gallery {fig=n3-ms-balls-gallery width=0.95}
Palle aperte in tre metriche. (a) Nella metrica discreta del piano, $B(x, 1)$ è il punto $x$ e $B(x, 2)$ è tutto il piano $X$. (b) Nella metrica ferroviaria francese con centro $P$, la palla $B(x, 2)$ di un punto $x$ con $\lVert x \rVert = 1$ è un disco aperto di centro $P$ unito a un segmento della retta per $P$ e $x$. Gli estremi non appartengono alla palla. (c) Nella distanza 3-adica su $\mathbb{Z}$, la palla $B(0, 1)$ è l'insieme $3\mathbb{Z}$ dei multipli di 3.
:::

## Insiemi limitati e diametro

::: definition def:ms-bounded (Insieme limitato)
Un insieme $A$ in uno spazio metrico $X$ è un **insieme limitato** quando è contenuto in una palla: esistono un punto $x \in X$ e un raggio $r > 0$ tali che $A \subseteq B(x, r)$. L'insieme vuoto è limitato.
:::

::: lean def:ms-bounded
:::

Quindi un insieme $A$ è **limitato** quando le distanze da un punto ai punti di $A$ hanno un maggiorante. La scelta del punto non conta. Se $A \subseteq B(x, r)$ e $z$ è un altro punto qualsiasi, allora ogni $a \in A$ soddisfa $d(z, a) \le d(z, x) + d(x, a) < d(z, x) + r$, quindi $A \subseteq B(z, r + d(z, x))$. In $\mathbb{R}$ gli insiemi limitati sono quelli di N1 con un minorante e un maggiorante (@def:reals-bounded).

Che un insieme sia limitato dipende dalla metrica. La retta $\mathbb{R}$ non è limitata con la metrica usuale. Con la metrica $|\arctan x - \arctan y|$ dell'@ex:ms-metric-from-injection essa è contenuta nella palla di raggio 4 centrata in 0, quindi è limitata. Nella metrica discreta ogni insieme è limitato. Una misura di un insieme che non dipende da un centro è il suo diametro.

::: definition def:ms-diameter (Diametro)
Il **diametro** di un insieme non vuoto $A$ di uno spazio metrico è
$$ \operatorname{diam} A = \sup \{ d(x, y) : x, y \in A \} , $$
un numero non negativo o $\infty$. Il diametro dell'insieme vuoto è 0.
:::

::: lean def:ms-diameter
:::

Un insieme non vuoto è limitato esattamente quando il suo diametro è finito. Se $A \subseteq B(x, r)$, allora $d(a, b) \le d(a, x) + d(x, b) < 2r$ per ogni $a$ e $b$ in $A$, quindi $\operatorname{diam} A \le 2r$. Viceversa, se $\operatorname{diam} A = D$ è finito e $a \in A$, allora ogni punto di $A$ è a distanza al più $D$ da $a$, quindi $A \subseteq B(a, D + 1)$.

::: example ex:ms-diameters (Diametri)
1. In $\mathbb{R}^n$ con $d_2$, la palla $B(x, r)$ ha diametro $2r$: i punti $x \pm t\,e$ con un versore $e$ e $t < r$ sono a distanza $2t$, che si avvicina a $2r$ quanto si vuole. Il diametro di un intervallo aperto $(a, b)$ è $b - a$, benché nessun paio di suoi punti sia a quella distanza.
2. Il quadrato $[0, 1]^2$ ha diametro $\sqrt{2}$ per $d_2$, $2$ per $d_1$ e $1$ per $d_\infty$, raggiunto in ogni caso da due vertici opposti.
3. Nella metrica discreta, un insieme con almeno due punti ha diametro 1. In particolare $B(x, 2) = X$ ha diametro 1, molto meno del doppio del suo raggio.
4. In uno spazio ultrametrico, $\operatorname{diam} \overline{B}(x, r) \le r$, poiché due punti $y$ e $z$ della palla soddisfano $d(y, z) \le \max(d(y, x), d(x, z)) \le r$.
:::

## La distanza da un punto a un insieme

La distanza da un punto a un insieme è la minima distanza dal punto a un punto dell'insieme, se una minima esiste.

::: definition def:ms-distance-to-set (Distanza da un punto a un insieme)
Sia $A$ un insieme non vuoto di uno spazio metrico $X$, e sia $x \in X$. La **distanza dall'insieme** $A$ del punto $x$ è
$$ d(x, A) = \inf \{ d(x, a) : a \in A \} . $$
:::

::: lean def:ms-distance-to-set
:::

L'estremo inferiore esiste, poiché le distanze sono almeno 0 (@def:reals-infimum). Il numero $d(x, A)$ è il raggio della più grande palla aperta centrata in $x$ che non incontra $A$. La palla $B(x, d(x, A))$ non contiene alcun punto di $A$, poiché ogni $a \in A$ soddisfa $d(x, a) \ge d(x, A)$. Ogni palla più grande $B(x, r)$ con $r > d(x, A)$ contiene invece un punto di $A$, poiché $r$ non è un minorante delle distanze (@fig:ms-distance-to-set).

::: figure fig:ms-distance-to-set {fig=n3-ms-distance-to-set width=0.65}
La distanza $d(x, A)$ da un punto $x$ a un insieme $A$ del piano. La circonferenza tratteggiata delimita la più grande palla aperta centrata in $x$ che non incontra $A$, e tocca $A$ nel punto più vicino $a$. Un secondo punto $y$ ha $d(y, A) \le d(y, x) + d(x, A)$: un percorso da $y$ a $A$ attraverso $x$ non è più breve del percorso migliore.
:::

::: example ex:ms-distance-to-set (Distanze da insiemi)
1. In $\mathbb{R}$, $d(x, \mathbb{Z})$ è la distanza da $x$ al più vicino intero. Quindi $d(2.3, \mathbb{Z}) = 0.3$ e $d(2.5, \mathbb{Z}) = 0.5$.
2. In $\mathbb{R}$, $d(\sqrt{2}, \mathbb{Q}) = 0$, poiché ogni intorno di $\sqrt 2$ contiene numeri razionali, benché $\sqrt{2}$ non appartenga a $\mathbb{Q}$. Allo stesso modo $d(0, (0, 1]) = 0$. Quindi $d(x, A) = 0$ non implica $x \in A$ e l'estremo inferiore può non essere un minimo. Il Capitolo 2 chiama chiusura di $A$ l'insieme dei punti con $d(x, A) = 0$.
:::

La distanza da un insieme varia lentamente al variare del punto.

::: proposition prop:ms-distance-to-set-lipschitz (La distanza da un insieme è una funzione lipschitziana)
Sia $A$ un insieme non vuoto di uno spazio metrico $X$. Per ogni $x$ e $y$ in $X$,
$$ |d(x, A) - d(y, A)| \le d(x, y) . $$
:::

::: proof
Per ogni $a \in A$, la disuguaglianza triangolare dà $d(x, A) \le d(x, a) \le d(x, y) + d(y, a)$. Quindi $d(x, A) - d(x, y)$ è un minorante dei numeri $d(y, a)$ con $a \in A$. L'estremo inferiore è il massimo dei minoranti, quindi $d(x, A) - d(x, y) \le d(y, A)$, cioè $d(x, A) - d(y, A) \le d(x, y)$. Scambiando $x$ e $y$ si ottiene la disuguaglianza per $d(y, A) - d(x, A)$.
:::

::: lean prop:ms-distance-to-set-lipschitz
:::

Per $A = \{z\}$ questa è la @prop:ms-reverse-triangle. Nel linguaggio di N1, la funzione $x \mapsto d(x, A)$ soddisfa una condizione di Lipschitz con costante 1.

::: check chk:ms-balls
1. Descrivi la palla aperta $B(0, 1)$ di $\mathbb{R}$ con la metrica $|\arctan x - \arctan y|$.
2. Calcola il diametro dell'insieme $\{(0, 0), (3, 0), (0, 4)\}$ per $d_1$, $d_2$ e $d_\infty$.
3. Nel piano con $d_2$, calcola la distanza dal punto $(3, 4)$ al disco chiuso $\overline{B}(0, 1)$ e alla circonferenza di raggio 1 centrata nell'origine.
:::
