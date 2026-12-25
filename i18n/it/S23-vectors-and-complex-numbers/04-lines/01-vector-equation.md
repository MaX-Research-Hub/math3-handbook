---
title: Un punto e una direzione
source: content/S23-vectors-and-complex-numbers/04-lines/01-vector-equation.md
source_hash: "0ca4a0ab"
translator: agent
reviewed_by: ""
---

Alle 12:00 la nave della @fig:line-opening si trova nel punto $A$ con componenti 1 e 1. Ogni 10 minuti si muove del vettore $\mathbf{d}$ con componenti 2 e 1. Dopo due passi si trova in $A$ più $2\mathbf{d}$, e dopo due passi e mezzo, alle 12:25, si trova in $A$ più $2.5\,\mathbf{d}$. Prima di mezzogiorno si trovava in $A$ più un multiplo negativo di $\mathbf{d}$. Tutti questi punti, al variare del numero dei passi tra tutti i numeri reali, formano una retta. In questa sezione descriviamo una retta in questo modo: con un punto e una direzione.

## L'equazione vettoriale di una retta

Come nel Capitolo 2, fissiamo un punto $O$, l'origine, e un punto $P$ ha per [[position-vector|vettore posizione]] $\mathbf{p} = \overrightarrow{OP}$. Indichiamo i vettori posizione con la lettera del punto, minuscola e in grassetto: $\mathbf{a}$ per $A$, $\mathbf{b}$ per $B$. Nel testo scriviamo il vettore con componenti 2 e 1 come $(2, 1)$, come nel Capitolo 2.

::: definition def:line-vector-equation (Equazione vettoriale di una retta)
Sia $A$ un punto con vettore posizione $\mathbf{a}$ e sia $\mathbf{d}$ un vettore non nullo. La retta per $A$ con direzione $\mathbf{d}$ è l'insieme dei punti il cui vettore posizione è
$$ \mathbf{r} = \mathbf{a} + t\mathbf{d}, \qquad t \text{ un numero reale}. $$ {#eq:line-vector}
Questa è un'equazione vettoriale della retta. Il vettore $\mathbf{d}$ è un **vettore direzione** della retta e il numero $t$ è il [parametro]{.idx sub="di una retta"}.
:::

::: lean def:line-vector-equation
:::

Questo insieme è una [[line>|retta]] in senso geometrico. Sia $B$ il punto tale che $\overrightarrow{AB} = \mathbf{d}$. Per la @prop:collinear-points, un punto $P$ appartiene alla retta $AB$ esattamente quando $\overrightarrow{AP} = t\mathbf{d}$ per un certo numero $t$. Per l'@eq:difference, $\overrightarrow{AP} = \mathbf{p} - \mathbf{a}$. Quindi $P$ appartiene alla retta $AB$ esattamente quando $\mathbf{p} = \mathbf{a} + t\mathbf{d}$. Ogni punto della retta corrisponde a un unico valore di $t$, perché il numero nella @prop:collinear-points è unico.

La @fig:line-vector-form costruisce la retta in tre passi. Prima vengono un punto e una direzione. Poi ogni valore di $t$ dà un punto, e tutti i valori insieme danno l'intera [retta]{.idx sub="equazione vettoriale di"}.

::: figure fig:line-vector-form {fig=s23-line-vector-form width=0.95}
La retta per $A$ con direzione $\mathbf{d}$. (a) Un punto $A$ e un vettore direzione $\mathbf{d}$. (b) Il valore $t = 2$ dà il punto con vettore posizione $\mathbf{a} + 2\mathbf{d}$. (c) Tutti i valori reali di $t$ danno tutti i punti della retta.
:::

Scriviamo $\mathbf{a} = (a_1, a_2)$, $\mathbf{d} = (d_1, d_2)$ e $\mathbf{r} = (x, y)$ in componenti. Allora l'@eq:line-vector dice $(x, y) = (a_1 + t d_1, \; a_2 + t d_2)$, che sono due equazioni numeriche:
$$ x = a_1 + t d_1, \qquad y = a_2 + t d_2. $$ {#eq:line-parametric}
Queste sono le **equazioni parametriche** della retta. Ogni valore di $t$ dà un punto $(x, y)$ della retta.

::: example ex:line-ship
Misuriamo $t$ in passi di 10 minuti a partire dalle 12:00. La nave si trova allora in $\mathbf{r} = (1, 1) + t(2, 1)$, quindi le sue equazioni parametriche sono $x = 1 + 2t$ e $y = 1 + t$. Alle 12:25 si ha $t = 2.5$ e la nave si trova in $(6, 3.5)$.

La nave passa per il punto $(13, 6)$? Da $x = 13$ si ottiene $1 + 2t = 13$, quindi $t = 6$. Allora $y = 1 + 6 = 7$, non $6$. Quindi il punto $(13, 6)$ non sta sulla rotta della nave.

Per trovare l'equazione usuale della rotta, eliminiamo $t$. La seconda equazione dà $t = y - 1$, e la prima dà allora $x = 1 + 2(y - 1)$, quindi $x - 2y = -1$, oppure $y = \tfrac{1}{2}x + \tfrac{1}{2}$. La pendenza $\tfrac{1}{2}$ è $d_2 / d_1$.
:::

L'ultimo passo dell'@ex:line-ship funziona per ogni retta con $d_1 \ne 0$: la sua pendenza è $d_2 / d_1$. Viceversa, la retta $y = mx + k$ passa per $(0, k)$ con direzione $(1, m)$, quindi ha equazione vettoriale $\mathbf{r} = (0, k) + t(1, m)$. Una retta verticale, come $x = 3$, non ha equazione del tipo $y = mx + k$. Ha equazione vettoriale $\mathbf{r} = (3, 0) + t(0, 1)$ senza alcuna difficoltà. Ecco una buona ragione per usare la forma vettoriale.

## Una retta per due punti

Due punti diversi individuano una retta. Il vettore dall'uno all'altro è un vettore direzione.

::: proposition prop:line-two-points (Retta per due punti)
Siano $A$ e $B$ due punti distinti con vettori posizione $\mathbf{a}$ e $\mathbf{b}$. La retta $AB$ ha equazione vettoriale
$$ \mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a}). $$ {#eq:line-two-points}
Il valore $t = 0$ dà $A$, il valore $t = 1$ dà $B$, e i valori $0 \le t \le 1$ danno i punti del segmento $AB$. Il valore $t = \tfrac{1}{2}$ dà il punto medio di $AB$.
:::

::: proof
Per l'@eq:difference, $\mathbf{b} - \mathbf{a} = \overrightarrow{AB}$, che non è $\mathbf{0}$ poiché $A \ne B$. Quindi l'@eq:line-two-points è la retta per $A$ con direzione $\overrightarrow{AB}$, che è la retta $AB$. Per $t = 0$ si ottiene $\mathbf{a}$, e per $t = 1$ si ottiene $\mathbf{a} + \mathbf{b} - \mathbf{a} = \mathbf{b}$. Per un punto $P$ della retta, $\overrightarrow{AP} = t\overrightarrow{AB}$. Quando $0 \le t \le 1$, questa freccia punta da $A$ verso $B$ e ha modulo $t \cdot AB \le AB$, quindi $P$ appartiene al segmento $AB$. Viceversa, ogni punto del segmento si trova a distanza $t \cdot AB$ da $A$, verso $B$, per un certo $t$ da 0 a 1. Per $t = \tfrac{1}{2}$ si ottiene $\mathbf{a} + \tfrac{1}{2}(\mathbf{b} - \mathbf{a}) = \tfrac{1}{2}(\mathbf{a} + \mathbf{b})$, che è il punto medio per la @prop:midpoint-vector.
:::

::: lean prop:line-two-points
:::

La @fig:line-two-points segna alcuni valori del parametro. I valori di $t$ maggiori di 1 danno punti oltre $B$, e i valori negativi danno punti dall'altra parte di $A$. Poiché $\mathbf{a} + t(\mathbf{b} - \mathbf{a}) = (1 - t)\mathbf{a} + t\mathbf{b}$, puoi anche scrivere la retta come $\mathbf{r} = (1 - t)\mathbf{a} + t\mathbf{b}$.

::: figure fig:line-two-points {fig=s23-line-two-points width=0.6}
La retta per $A = (2, 1.5)$ e $B = (5, 3.5)$ come $\mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$. Il segmento $AB$, a tratto spesso, ha $0 \le t \le 1$, e il suo punto medio $M$ ha $t = \tfrac{1}{2}$.
:::

## Una retta, molte equazioni

Una retta ha molti punti e molti vettori direzione, quindi ha molte equazioni vettoriali. La proposizione seguente dice quando due equazioni vettoriali descrivono la stessa retta.

::: proposition prop:line-same-line (Due equazioni di una retta)
Le equazioni $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ e $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ descrivono la stessa retta se e solo se $\mathbf{e}$ è parallelo a $\mathbf{d}$ e il punto $B$ appartiene alla prima retta.
:::

::: proof
Supponiamo che le due rette coincidano. Allora $B$ appartiene alla prima retta, e così pure il punto con vettore posizione $\mathbf{b} + \mathbf{e}$. Quindi $\mathbf{b} = \mathbf{a} + t_0\mathbf{d}$ e $\mathbf{b} + \mathbf{e} = \mathbf{a} + t_1\mathbf{d}$ per due numeri $t_0$ e $t_1$. Sottraiamo: $\mathbf{e} = (t_1 - t_0)\mathbf{d}$. Poiché $\mathbf{e} \ne \mathbf{0}$, i vettori sono paralleli.

Viceversa, supponiamo $\mathbf{e} = k\mathbf{d}$ con $k \ne 0$, e $\mathbf{b} = \mathbf{a} + t_0\mathbf{d}$. Ogni punto della seconda retta ha $\mathbf{b} + s\mathbf{e} = \mathbf{a} + (t_0 + sk)\mathbf{d}$, quindi appartiene alla prima retta. Ogni punto $\mathbf{a} + t\mathbf{d}$ della prima retta è $\mathbf{b} + s\mathbf{e}$ con $s = (t - t_0)/k$, quindi appartiene alla seconda retta.
:::

::: lean prop:line-same-line
:::

::: pitfall pit:line-many-equations (Una retta ha molte equazioni vettoriali)
Le equazioni $\mathbf{r} = (0, 1) + t(2, 1)$ e $\mathbf{r} = (4, 3) + s(-4, -2)$ sembrano diverse, ma descrivono la stessa retta (@fig:line-same-line). Qui $(-4, -2) = -2(2, 1)$ e $(4, 3) = (0, 1) + 2(2, 1)$. Non decidere confrontando i numeri nelle due equazioni; usa la @prop:line-same-line. Anche i parametri differiscono: $s = 1$ dà il punto $(0, 1)$, che nella prima equazione ha $t = 0$.
:::

::: figure fig:line-same-line {fig=s23-line-same-line width=0.95}
Una retta con due equazioni vettoriali. (a) Per $A$ con direzione $\mathbf{d}$, con $t = -1, 0, 1, 2, 3$ segnati. (b) Per $B$ con direzione $\mathbf{e} = -2\mathbf{d}$, con $s = -\tfrac{1}{2}, 0, \tfrac{1}{2}, 1$ segnati. Il punto con $s = 1$ è $A$.
:::

::: pitfall pit:line-parameter-not-distance (Il parametro non è una distanza)
Il parametro $t$ conta passi di $\mathbf{d}$, non unità di lunghezza. Il punto $\mathbf{a} + t\mathbf{d}$ si trova alla distanza $|t| \, \lVert \mathbf{d} \rVert$ da $A$. Nell'@ex:line-ship, $\lVert \mathbf{d} \rVert = \sqrt{2^2 + 1^2} = \sqrt{5}$. Quindi dalle 12:00 alle 12:30 la nave percorre $3\sqrt{5} \approx 6.7$ km, non 3 km. Se vuoi che $t$ misuri una lunghezza, usa un vettore direzione di modulo 1, un [[unit-vector>|versore]].
:::

::: check chk:vector-equation
1. Scrivi un'equazione vettoriale della retta per $(1, -2)$ con direzione $(3, 5)$. Quale punto ha $t = -1$?
2. Scrivi le equazioni parametriche della retta per $(0, 4)$ e $(2, 0)$. Quale valore di $t$ dà il punto $(1, 2)$?
3. Le equazioni $\mathbf{r} = (1, 1) + t(1, -1)$ e $\mathbf{r} = (3, -1) + s(-2, 2)$ descrivono la stessa retta?
4. Quanta strada percorre la nave dell'@ex:line-ship dalle 12:00 alle 12:20?
:::
