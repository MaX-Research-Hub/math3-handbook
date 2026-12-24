---
title: Gli assi dagli assiomi
source: content/S16-euclidean-geometry/12-coordinate-proofs/01-cop-axes.md
source_hash: "a7094434"
translator: agent
reviewed_by: ""
---

In S8 e in S10 hai incontrato le coordinate su carta quadrettata, dove la griglia era già data. Nel Capitolo 7 le abbiamo usate per la formula della distanza. Lì abbiamo preso due fatti dai volumi precedenti: su una retta orizzontale la distanza è la differenza delle coordinate $x$, e le rette orizzontali sono perpendicolari alle rette verticali. Questa sezione costruisce gli assi dai nostri assiomi e dimostra questi fatti. Dopo, ogni dimostrazione con le coordinate si fonda sugli assiomi dei Capitoli 1-3.

## Coordinate di un punto

::: definition def:cop-axes (Assi e coordinate)
Scegli una retta e chiamala $x$-asse. Scegli un punto $O$ su di essa, e sia $y$-asse la retta per $O$ perpendicolare all'$x$-asse (@thm:prf-perpendicular-unique). Su ciascun asso scegli una corrispondenza con i numeri reali come nell'assioma del righello (@def:prf-axiom-ruler), con il numero 0 in $O$.

Sia $P$ un punto. Sia $X$ il piede della perpendicolare da $P$ all'$x$-asse (@thm:pll-perpendicular-exists), con $X = P$ se $P$ sta sull'$x$-asse. Sia $Y$ il piede della perpendicolare da $P$ al $y$-asse nello stesso modo. Il numero di $X$ sull'$x$-asse è la coordinata $x$ di $P$, e il numero di $Y$ sul $y$-asse è la sua coordinata $y$. Scriviamo $P = (x, y)$ (@fig:cop-axes).

Una retta perpendicolare all'$x$-asse è verticale, e una retta perpendicolare al $y$-asse è orizzontale.
:::

::: figure fig:cop-axes {fig=s16-cop-axes width=0.45}
Le coordinate di $P$. I piedi delle perpendicolari da $P$ agli assi sono $X$ e $Y$. Il numero di $X$ sull'$x$-asse è $x$, e il numero di $Y$ sul $y$-asse è $y$.
:::

La @fig:cop-axes mostra la definizione. Il $y$-asse è verticale e l'$x$-asse è orizzontale. Ogni punto ha esattamente un piede su ciascun asse, quindi ogni punto ha esattamente una coppia di coordinate. I due risultati seguenti mostrano che ogni coppia di numeri appartiene a esattamente un punto.

::: lemma lem:cop-vertical (Rette verticali e orizzontali)
Sia $a$ un numero, e sia $X_a$ il punto dell'$x$-asse con numero $a$. I punti con coordinata $x$ uguale ad $a$ sono esattamente i punti della retta verticale $v_a$ per $X_a$. Allo stesso modo, i punti con coordinata $y$ uguale a $b$ sono esattamente i punti della retta orizzontale $h_b$ per il punto $Y_b$ del $y$-asse con numero $b$.
:::

::: proof
Sia $P$ un punto di $v_a$. Se $P = X_a$, il suo piede sull'$x$-asse è $X_a$. Se $P \ne X_a$, la retta $P X_a$ è $v_a$, che è perpendicolare all'$x$-asse, quindi il piede di $P$ è di nuovo $X_a$. In entrambi i casi $P$ ha coordinata $x$ uguale ad $a$.

Viceversa, sia $P$ un punto con coordinata $x$ uguale ad $a$, così che il suo piede sia $X_a$. O $P = X_a$, che sta su $v_a$, oppure la retta $P X_a$ è perpendicolare all'$x$-asse in $X_a$. Esiste una sola tale retta (@thm:prf-perpendicular-unique), quindi è $v_a$, e $P$ sta su $v_a$. La dimostrazione per $h_b$ è identica.
:::

::: theorem thm:cop-coordinates (Ogni coppia appartiene a un punto)
Per ogni coppia di numeri $a$ e $b$ esiste esattamente un punto con coordinate $(a, b)$. È il punto comune della retta verticale $v_a$ e della retta orizzontale $h_b$, e queste due rette sono perpendicolari.
:::

::: proof
Le rette $v_a$ e il $y$-asse sono entrambe perpendicolari all'$x$-asse. Quindi o $v_a$ è il $y$-asse (quando $a = 0$), oppure le due rette sono parallele (@cor:pll-corresponding-parallel). La retta $h_b$ è perpendicolare al $y$-asse. Nel primo caso $h_b$ è perpendicolare a $v_a$ per definizione. Nel secondo caso $h_b$ incontra $v_a$ ed è perpendicolare ad essa, per il @cor:pll-perp-to-parallel, che usa l'assioma delle parallele. Le due rette sono diverse, quindi si incontrano in esattamente un punto $P$ (@thm:prf-lines-meet-once). Per il @lem:cop-vertical, $P$ ha coordinate $(a, b)$, e ogni punto con queste coordinate sta su entrambe le rette, quindi è $P$.
:::

Così le coordinate corrispondono ai punti del piano con le coppie di numeri reali, ogni punto con una coppia e ogni coppia con un punto. Il teorema dà anche il secondo fatto che il Capitolo 7 ha preso in prestito: ogni retta orizzontale è perpendicolare a ogni retta verticale.

## Distanze

::: proposition prop:cop-level-distance (Distanza lungo una retta orizzontale)
Se $P = (x_1, b)$ e $Q = (x_2, b)$ stanno su una retta orizzontale, allora $PQ = |x_2 - x_1|$. Se $P = (a, y_1)$ e $Q = (a, y_2)$ stanno su una retta verticale, allora $PQ = |y_2 - y_1|$.
:::

::: proof
Consideriamo il caso orizzontale con $x_1 \ne x_2$; se $x_1 = x_2$, allora $P = Q$ e entrambi i membri sono 0. Siano $X_1$ e $X_2$ i piedi di $P$ e $Q$ sull'$x$-asse. Se $b = 0$, allora $P = X_1$ e $Q = X_2$, e l'assioma del righello dà $PQ = |x_2 - x_1|$.

Sia $b \ne 0$. Le rette $P X_1$ e $Q X_2$ sono rette verticali distinte, quindi sono parallele (@cor:pll-corresponding-parallel). La retta $PQ$ è $h_b$ e l'asse delle $x$ è $h_0$. Entrambe sono perpendicolari all'asse delle $y$ e sono distinte, quindi anch'esse sono parallele. Quindi il quadrilatero $X_1 X_2 Q P$ ha entrambe le coppie di lati opposti paralleli ed è un parallelogramma. I suoi lati opposti sono uguali (@thm:pgm-properties), quindi $PQ = X_1 X_2 = |x_2 - x_1|$ per l'assioma del righello. Il caso verticale è analogo.
:::

La dimostrazione della formula della distanza nel Capitolo 7 (@cor:pyt-distance) usava solo la @prop:cop-level-distance, l'angolo retto tra rette orizzontali e verticali e il teorema di Pitagora. Tutti e tre ora si fondano sugli assiomi. Quindi per punti qualsiasi $P = (x_1, y_1)$ e $Q = (x_2, y_2)$,
$$ PQ^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 . $$ {#eq:cop-distance}
Usiamo la formula in questa forma quadrata, perché non contiene una radice quadrata.

## Punti compresi tra due punti

::: proposition prop:cop-section (Il punto a una data frazione di un segmento)
Siano $A = (x_1, y_1)$ e $B = (x_2, y_2)$ punti distinti, e sia $0 < t < 1$. Il punto
$$ P = \bigl( x_1 + t(x_2 - x_1),\ y_1 + t(y_2 - y_1) \bigr) $$
sta sul segmento $AB$, con $AP = t \cdot AB$ e $PB = (1 - t) \cdot AB$. È l'unico punto del segmento $AB$ con $AP = t \cdot AB$.
:::

::: proof
Scrivi $d^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2$, così che $AB = d$ per l'@eq:cop-distance. La stessa formula dà
$$ AP^2 = t^2 (x_2 - x_1)^2 + t^2 (y_2 - y_1)^2 = t^2 d^2 , \qquad PB^2 = (1 - t)^2 d^2 , $$
quindi $AP = t d$ e $PB = (1 - t) d$, perché $t$ e $1 - t$ sono positivi. Allora $AP + PB = d = AB$.

Se $A$, $P$ e $B$ non stessero su una stessa retta, formerebbero un triangolo, e la disuguaglianza triangolare (@thm:iso-triangle-inequality) darebbe $AP + PB > AB$. Quindi sono allineati. Sono anche tre punti distinti, perché $AP > 0$ e $PB > 0$. Per la definizione di appartenenza a un segmento (@def:prf-between), $P$ è compreso tra $A$ e $B$. Sulla semiretta $AB$ esiste un solo punto alla distanza $t d$ da $A$ (@def:prf-axiom-ruler), quindi $P$ è l'unico tale punto del segmento.
:::

Un punto $P$ del segmento $AB$ lo divide nel rapporto $m : n$ se $AP : PB = m : n$, con $m, n > 0$. Allora $AP = \frac{m}{m + n} AB$, quindi $t = \frac{m}{m + n}$, e $x_1 + t(x_2 - x_1) = \frac{n x_1 + m x_2}{m + n}.$ Questa dà la **formula di divisione di un segmento**: il punto che divide $AB$ nel rapporto $m : n$ è
$$ P = \left( \frac{n x_1 + m x_2}{m + n},\ \frac{n y_1 + m y_2}{m + n} \right) . $$ {#eq:cop-section}
Osserva l'ordine nella @fig:cop-section: il numero $m$, che appartiene al pezzo accanto ad $A$, moltiplica le coordinate di $B$. Il punto è più vicino ad $A$ quando $m$ è più piccolo, quindi $A$ deve ricevere il peso maggiore $n$.

::: corollary cor:cop-midpoint (Formula del punto medio)
Il punto medio del segmento da $(x_1, y_1)$ a $(x_2, y_2)$ è $\left( \frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2} \right)$.
:::

::: proof
Il punto medio divide il segmento in rapporto $1 : 1$. Poniamo $m = n = 1$ nell'@eq:cop-section.
:::

::: figure fig:cop-section {fig=s16-cop-section width=0.55}
Il punto $P$ divide il segmento $AB$ in rapporto $m : n = 1 : 2$. La sua coordinata $x$ divide il segmento da $x_1$ a $x_2$ sull'$x$-asse nello stesso rapporto.
:::

::: example ex:cop-section-numbers (Un punto a un terzo del cammino)
Siano $A = (1, 1)$ e $B = (7, 4)$, come nella @fig:cop-section. Il punto $P$ con $AP : PB = 1 : 2$ è
$$ P = \left( \frac{2 \cdot 1 + 1 \cdot 7}{3},\ \frac{2 \cdot 1 + 1 \cdot 4}{3} \right) = (3, 2) . $$
Verifica con l'@eq:cop-distance: $AP^2 = 4 + 1 = 5$ e $PB^2 = 16 + 4 = 20$, quindi $PB = 2 \sqrt5 = 2\,AP$. Il punto medio di $AB$ è $(4, 2.5)$.
:::

Per $t > 1$ o $t < 0$ la stessa formula dà i punti della retta $AB$ esterni al segmento (@exr:cop-outside). Per esempio, $t = 2$ dà il punto $C$ con $B$ come punto medio di $AC$.

::: check chk:cop-axes
1. Trova il punto medio del segmento da $(-3, 5)$ a $(7, -1)$.
2. Trova il punto che divide il segmento da $(0, 0)$ a $(9, 6)$ in rapporto $2 : 1$.
3. Quale teorema garantisce i piedi $X$ e $Y$ nella @def:cop-axes, e dove la dimostrazione del @thm:cop-coordinates usa l'assioma delle parallele?
:::
