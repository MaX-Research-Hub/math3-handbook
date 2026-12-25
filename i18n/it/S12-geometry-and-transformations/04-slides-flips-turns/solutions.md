---
title: Soluzioni
source: content/S12-geometry-and-transformations/04-slides-flips-turns/solutions.md
source_hash: "c91adbfe"
translator: agent
reviewed_by: ""
---

::: answer chk:mov-moves
1. L'apice ti dice che $A'$ è l'immagine di $A$: il punto dove la trasformazione porta $A$.
2. $(3, 3) \mapsto (3 - 2, \; 3 + 1) = (1, 4)$. Il punto che va in $(0, 0)$ soddisfa $x - 2 = 0$ e $y + 1 = 0$, quindi è $(2, -1)$.
3. No. I punti $(0, 0)$ e $(0, 1)$ distano 1, e le loro immagini $(0, 0)$ e $(0, 3)$ distano 3.
4. Un punto fisso soddisfa $-x = x$, quindi $x = 0$. I punti fissi sono i punti $(0, y)$ dell'asse $y$.
:::

::: answer chk:mov-slides
1. $(-3 + 5, \; 4 - 6) = (2, -2)$.
2. La traslazione è $(-2 - 1, \; 5 - 1) = (-3, 4)$. Porta $(0, 0)$ in $(-3, 4)$.
3. La traslazione di vettore $(-7, 2)$.
4. Per la @prop:mov-two-slides, la traslazione di vettore $(2 - 5, \; 1 + 3) = (-3, 4)$.
:::

::: answer chk:mov-flips
1. Rispetto all'asse $x$: $(3, 5)$. Rispetto all'asse $y$: $(-3, -5)$. Rispetto alla retta $y = x$: $(-5, 3)$.
2. Il segmento da $(2, 6)$ a $(2, -6)$ è verticale e il suo punto medio è $(2, 0)$. L'asse di simmetria è la retta orizzontale per $(2, 0)$: l'asse $x$.
3. L'immagine è il punto con le coordinate scambiate, quindi la simmetria è rispetto alla retta $y = x$. Il punto $(1, 1)$ sta su questa retta. Anche il punto medio del segmento, $(1.5, 1.5)$, sta su di essa.
4. I punti dell'asse $y$, cioè i punti $(0, y)$.
:::

::: answer chk:mov-turns
1. Il mezzo giro dà $(-5, 2)$ e il quarto di giro dà $(2, 5)$.
2. Il punto $(x, y)$ va in $(-y, x) = (-3, 7)$. Quindi $y = 3$ e $x = 7$: il punto era $(7, 3)$.
3. Il mezzo giro: $(x, y) \mapsto (-y, x) \mapsto (-x, -y)$.
4. Qui $p = 3$, $q = 3$, $u = 3$ e $v = -2$. Quindi l'immagine è $(3 + 2, \; 3 + 3) = (5, 6)$.
:::

::: answer chk:mov-what-stays
1. No. Per il @cor:mov-parallel le immagini di rette parallele sono parallele, quindi $k'$ e $l'$ non si incontrano.
2. La simmetria assiale cambia il verso di rotazione da orario a antiorario, mentre la rotazione lo conserva. Quindi le immagini girano in senso antiorario.
3. Le rette distano 3, quindi è la traslazione di vettore $(6, 0)$. Verifica: $(0, 0) \mapsto (2, 0) \mapsto (8 - 2, 0) = (6, 0)$.
4. Di $2 \times 60^\circ = 120^\circ$.
:::

::: solution exr:mov-slide-points
1. $(-1, 3)$
2. $(-3, 4)$
3. $(-8, 0)$
4. $(0, 0)$
:::

::: solution exr:mov-find-slide
1. $(4 - 1, \; -3 - 2) = (3, -5)$
2. $(0, -5)$
3. $(-5, 3)$
:::

::: solution exr:mov-flip-triangle
Rispetto all'asse $x$ le immagini sono $P'(2, -1)$, $Q'(5, -1)$, $R'(5, -3)$. Rispetto all'asse $y$ le immagini sono $P'(-2, 1)$, $Q'(-5, 1)$, $R'(-5, 3)$.
:::

::: solution exr:mov-flip-diagonal-points
1. $(2, 6)$
2. $(1, -3)$
3. $(4, 4)$. Questo punto sta sulla retta, quindi non si muove.
4. $(-5, 0)$
:::

::: solution exr:mov-half-points
$(-3, -7)$, $(2, -5)$, $(0, 4)$ e $(6, 1)$.
:::

::: solution exr:mov-quarter-points
$(0, 3)$, $(-3, 0)$, $(-5, 2)$, $(-1, -4)$ e $(3, -2)$.
:::

::: solution exr:mov-name-the-move
1. La simmetria assiale rispetto all'asse $y$.
2. Il mezzo giro attorno all'origine.
3. La simmetria assiale rispetto alla retta $y = x$.
4. Il quarto di giro attorno all'origine: $(1, 0) \mapsto (0, 1)$, $(3, 0) \mapsto (0, 3)$ e $(1, 2) \mapsto (-2, 1)$.
5. La traslazione di vettore $(3, -1)$.
:::

::: solution exr:mov-fixed
1. Nessuno: $x + 2 = x$ non ha soluzioni.
2. I punti $(t, t)$ della retta $y = x$.
3. Solo l'origine: $-x = x$ e $-y = y$ danno $x = y = 0$.
4. Solo l'origine: $-y = x$ e $x = y$ danno $y = -y$, quindi $y = 0$ e $x = 0$.
:::

::: solution exr:mov-border
1. Una traslazione verso destra, una simmetria assiale rispetto a una retta verticale e un mezzo giro.
2. Una traslazione seguita da una simmetria assiale cambia il verso di rotazione, per la @prop:mov-sense. Quindi i vertici della copia 3 girano nel verso opposto a quelli della copia 1. Una traslazione o una rotazione conserva il verso, quindi nessuna di esse può portare la copia 1 nella copia 3.
3. L'asse di simmetria è l'asse del segmento che unisce un punto della copia 1 alla sua immagine nella copia 3. È la retta verticale equidistante dalle due aste.
:::

::: solution exr:mov-flip-then-flip
$(x, y) \mapsto (x, -y) \mapsto (-y, x)$. È il quarto di giro attorno all'origine. Nel @thm:mov-two-flips, l'angolo dall'asse $x$ alla retta $y = x$ è $45^\circ$, e $2 \times 45^\circ = 90^\circ$.
:::

::: solution exr:mov-quarter-repeat
Due quarti di giro: $(x, y) \mapsto (-x, -y)$. Tre: $(x, y) \mapsto (y, -x)$. Quattro: $(x, y) \mapsto (x, y)$, quindi quattro quarti di giro non spostano nulla. Il punto $(2, 1)$ va in $(-1, 2)$, poi in $(-2, -1)$, poi in $(1, -2)$, poi di nuovo in $(2, 1)$.
:::

::: solution exr:mov-turn-square
Usa la regola $(p + u, q + v) \mapsto (p - v, q + u)$ con $p = 1$ e $q = 2$. Il vertice $A$ resta fisso. $B$ ha $u = 2$ e $v = 0$, quindi $B' = (1, 4)$. $C$ ha $u = 2$ e $v = 2$, quindi $C' = (-1, 4)$. $D$ ha $u = 0$ e $v = 2$, quindi $D' = (-1, 2)$.
:::

::: solution exr:mov-mirror-line
L'asse di simmetria è l'asse del segmento.

1. Il segmento è orizzontale con punto medio $(3, 3)$, quindi la retta è $x = 3$.
2. Le coordinate sono scambiate, quindi la retta è $y = x$. Il suo punto medio $(2, 2)$ sta su questa retta.
3. Il segmento è verticale con punto medio $(2, 2)$, quindi la retta è $y = 2$.
:::

::: solution exr:mov-rigid-or-not
1. È un'isometria: è la traslazione di vettore $(5, -1)$.
2. Non è un'isometria: $(0, 0)$ e $(1, 0)$ distano 1, e le loro immagini $(0, 0)$ e $(3, 0)$ distano 3.
3. È un'isometria: è la simmetria assiale rispetto alla retta $y = x$.
4. Non è un'isometria: $(0, 0)$ e $(0, 2)$ distano 2, e le loro immagini $(0, 0)$ e $(0, 4)$ distano 4.
:::

::: solution exr:mov-sense-test
1. $A'(0, 0)$, $B'(0, 4)$, $C'(-2, 0)$. Girano in senso antiorario.
2. $A'(0, 0)$, $B'(0, 4)$, $C'(2, 0)$. Girano in senso orario.
3. $A'(1, 0)$, $B'(5, 0)$, $C'(1, -2)$. Girano in senso orario.

Per la @prop:mov-sense solo la trasformazione 1 può essere una traslazione o una rotazione. È il quarto di giro attorno all'origine. La trasformazione 2 è la simmetria assiale rispetto alla retta $y = x$. La trasformazione 3 è la simmetria assiale rispetto all'asse $x$ seguita dalla traslazione di vettore $(1, 0)$.
:::

::: solution exr:mov-find-centre-grid
Il punto medio di $AA'$ è $(1, 1)$ e il suo asse è la retta $y = x$. Il punto medio di $BB'$ è $(1, 3)$ e il suo asse passa per $(0, 0)$ e $(1, 3)$. I due assi si incontrano nell'origine. La semiretta dall'origine per $A$ sta sull'asse $x$ e quella per $A'$ è verticale, quindi la rotazione è il quarto di giro attorno all'origine. Verifica: $(2, 0) \mapsto (0, 2)$ e $(4, 2) \mapsto (-2, 4)$.
:::

::: solution exr:mov-slide-as-flips
1. La simmetria assiale rispetto all'asse $y$ seguita dalla simmetria assiale rispetto alla retta $x = 3$.
2. La simmetria assiale rispetto all'asse $x$ seguita dalla simmetria assiale rispetto all'asse $y$, perché l'angolo tra le due rette è $90^\circ$.
3. La simmetria assiale rispetto all'asse $x$ seguita dalla simmetria assiale rispetto alla retta $y = x$, perché l'angolo tra le due rette è $45^\circ$.
:::

::: hint exr:mov-order-matters
Scrivi la regola di ogni simmetria assiale e segui un punto $(x, y)$ attraverso le due simmetrie.
:::

::: solution exr:mov-order-matters
1. $(x, y) \mapsto (x, -y) \mapsto (-x, -y)$, e nell'altro ordine $(x, y) \mapsto (-x, y) \mapsto (-x, -y)$. L'ordine non conta: entrambi danno il mezzo giro.
2. $(x, y) \mapsto (x, -y) \mapsto (-y, x)$, il quarto di giro. Nell'altro ordine $(x, y) \mapsto (y, x) \mapsto (y, -x)$, la rotazione di $270^\circ$. L'ordine conta.
3. Nella parte 1 l'angolo da $m$ a $n$ è $90^\circ$ in entrambi gli ordini, quindi entrambi danno la rotazione di $180^\circ$. Nella parte 2 l'angolo dall'asse $x$ alla retta $y = x$ è $45^\circ$, che dà $90^\circ$. L'angolo dalla retta $y = x$ all'asse $x$, in senso antiorario, è $135^\circ$, che dà $270^\circ$.
:::

::: hint exr:mov-turn-fixed
Per la rotazione, prendi un punto $P$ diverso da $O$. Confronta le semirette $OP$ e $OP'$.
:::

::: solution exr:mov-turn-fixed
La rotazione lascia fisso $O$. Prendi un punto $P$ diverso da $O$. L'angolo dalla semiretta $OP$ alla semiretta $OP'$ è $\theta$, che non è né $0^\circ$ né $360^\circ$. Quindi $OP'$ è una semiretta uscente da $O$ diversa da $OP$. Due semirette diverse con origine $O$ hanno in comune solo il punto $O$. Il punto $P'$ non è $O$, perché $OP' = OP$ non è 0. Quindi $P'$ non sta sulla semiretta $OP$, e $P' \ne P$. Quindi $O$ è l'unico punto fisso.

Per la traslazione, un punto fisso soddisfa $x + a = x$ e $y + b = y$. Allora $a = 0$ e $b = 0$, ma la traslazione non è di vettore $(0, 0)$. Quindi non esiste alcun punto fisso.
:::

::: hint exr:mov-flip-antidiagonal
Segui la dimostrazione della @prop:mov-flip-diagonal. Trova il punto medio del segmento da $P(x, y)$ a $Q(-y, -x)$ e gli spostamenti da $P$ a $Q$ in orizzontale e in verticale.
:::

::: solution exr:mov-flip-antidiagonal
Prendi un punto $P(x, y)$ con $y \ne -x$, quindi $P$ non sta sulla retta, e sia $Q = (-y, -x)$. Il punto medio di $PQ$ è $M = \bigl(\tfrac{x - y}{2}, \tfrac{y - x}{2}\bigr)$. La sua seconda coordinata è l'opposta della prima, quindi $M$ sta sulla retta $y = -x$.

Per andare da $P$ a $Q$ ci si sposta di $-y - x$ in orizzontale e di $-x - y$ in verticale. Questi due numeri sono uguali, quindi su carta a quadretti $PQ$ segue le diagonali dei quadrati che salgono verso destra. La retta $y = -x$ segue le altre diagonali, che scendono verso destra. Le due diagonali di un quadrato sono perpendicolari, quindi $PQ$ è perpendicolare alla retta, e $Q = P'$. Un punto con $y = -x$ sta sulla retta, e $(-y, -x) = (x, y)$ lo lascia dov'è.
:::

::: hint exr:mov-triangle-symmetries
Segui l'@ex:mov-square. Conta i vertici a cui può andare $A$, e poi a cui può andare $B$.
:::

::: solution exr:mov-triangle-symmetries
Sia il triangolo $ABC$ con centro $O$. Come nell'@ex:mov-square, una simmetria porta vertici in vertici e lati in lati. Il vertice $A$ può andare in uno qualsiasi dei 3 vertici. Poi $B$ può andare in uno degli altri 2 vertici, e $C$ deve andare nell'ultimo vertice. Quindi ci sono al massimo $3 \times 2 = 6$ simmetrie.

Le rotazioni attorno a $O$ di $0^\circ$, $120^\circ$ e $240^\circ$ sono tre simmetrie, e conservano il verso. Le simmetrie assiali rispetto alle tre rette che uniscono un vertice al punto medio del lato opposto sono altre tre, e cambiano il verso. Quindi un triangolo equilatero ha esattamente 6 simmetrie.
:::
