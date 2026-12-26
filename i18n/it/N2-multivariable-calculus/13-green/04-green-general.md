---
title: Il teorema generale
source: content/N2-multivariable-calculus/13-green/04-green-general.md
source_hash: "75d0ea63"
translator: agent
reviewed_by: ""
---

In molti problemi una curva chiusa viene prima, e ci si chiede quale regione racchiude. Perché questo abbia senso la curva non deve incrociare se stessa.

::: definition def:simple-closed-curve (Curva chiusa semplice)
Una **curva chiusa semplice** è una curva $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ con $\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ iniettiva su $[a, b)$.
:::

::: lean def:simple-closed-curve
:::

Una circonferenza, il bordo di un rettangolo e il bordo di un poligono convesso sono curve chiuse semplici. Una curva a forma di otto è una curva chiusa, ma non semplice, perché passa due volte per il suo centro.

Sembra evidente che una curva chiusa semplice divida il piano in un interno e un esterno. Per una curva continua generale si tratta invece di un teorema difficile.

::: theorem thm:jordan-curve (Teorema della curva di Jordan) {lean="none: Mathlib has no Jordan curve theorem"}
Sia $C$ l'immagine di una curva chiusa semplice in $\mathbb{R}^2$. Allora $\mathbb{R}^2 \setminus C$ è l'unione di due insiemi aperti disgiunti e connessi per cammini, l'[interno]{.idx} di $C$, che è limitato, e l'[esterno]{.idx} di $C$, che non è limitato. La curva $C$ è il bordo di entrambi.
:::

Non dimostriamo il **teorema della curva di Jordan**.

Nella forma generale del teorema di Green, la regione $D$ è l'interno di una curva insieme alla curva stessa, e $\partial D$ è la curva percorsa con $D$ alla sua sinistra. Equivalentemente, il numero di avvolgimento di $\partial D$ attorno a ogni punto interno è $+1$ (@def:winding-number). Una regione può anche avere buchi, ciascuno dei quali è l'interno di un'altra curva chiusa semplice.

::: theorem thm:green-general (Teorema di Green) {lean="none: the proof needs the Jordan curve theorem and Green's theorem for an elementary region, which this library has not stated yet"}
Siano $C_0, C_1, \dots, C_k$ curve chiuse semplici di classe $C^1$ a tratti che non si intersecano, tali che $C_1, \dots, C_k$ stiano all'interno di $C_0$ e ogni $C_i$ con $i \ge 1$ stia all'esterno delle altre curve $C_j$ con $j \ge 1$. Sia $D$ l'insieme dei punti che stanno su $C_0$ o al suo interno e che non stanno all'interno di nessuna $C_i$ con $i \ge 1$. Sia $\mathbf{F} = (P, Q)$ di classe $C^1$ su un insieme aperto che contiene $D$. Allora
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA , $$
dove $\partial D$ è composto da $C_0$ percorsa in senso antiorario e da $C_1, \dots, C_k$ percorse in senso orario.
:::

Quando $D$ si può dividere in un numero finito di regioni elementari, il teorema è la @prop:green-pieces. La dimostrazione generale approssima $D$ con unioni di quadratini di una griglia, come nella @fig:green-circulation-cells, e controlla l'errore vicino alla curva di bordo. Non la riportiamo.

## Il campo angolare

Il teorema richiede un campo di classe $C^1$ su tutto $D$, buchi esclusi. Il campo angolare del Capitolo 12 mostra che cosa succede quando questa condizione non è soddisfatta. Il campo è
$$ \mathbf{A}(x, y) = \Big( \frac{-y}{x^2 + y^2}, \ \frac{x}{x^2 + y^2} \Big) \quad \text{su } \mathbb{R}^2 \setminus \{ \mathbf{0} \} . $$ {#eq:green-angle-field}
Un breve calcolo dà
$$ \frac{\partial}{\partial x} \frac{x}{x^2 + y^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2} = \frac{\partial}{\partial y} \frac{-y}{x^2 + y^2} , $$
quindi $\operatorname{curl} \mathbf{A} = 0$. Sulla circonferenza $C_r$ di raggio $r$, percorsa in senso antiorario come $(r\cos t, r\sin t)$, si ottiene $\mathbf{A} \cdot d\mathbf{r} = (\sin^2 t + \cos^2 t) \, dt$, quindi $\int_{C_r} \mathbf{A} \cdot d\mathbf{r} = 2\pi$. Questo non contraddice il teorema di Green per il disco, perché $\mathbf{A}$ non è definito nel centro. È il motivo per cui $\mathbf{A}$ non è un campo gradiente (@prop:angle-form-not-exact).

::: proposition prop:green-angle-field (Integrali di linea del campo angolare) {lean="none: the proof needs Green's theorem in general and the Jordan curve theorem, which this library has not stated yet"}
Sia $C$ una curva chiusa semplice di classe $C^1$ a tratti che non passa per l'origine, percorsa in senso antiorario. Allora $\int_C \mathbf{A} \cdot d\mathbf{r} = 0$ se l'origine sta all'esterno di $C$, e $\int_C \mathbf{A} \cdot d\mathbf{r} = 2\pi$ se l'origine sta all'interno di $C$.
:::

::: proof
Se l'origine è all'esterno di $C$, allora $\mathbf{A}$ è di classe $C^1$ su un insieme aperto che contiene $C$ e il suo interno. Per il @thm:green-general l'integrale di linea è l'integrale doppio di $\operatorname{curl} \mathbf{A} = 0$, quindi vale 0.

Se l'origine è all'interno di $C$, l'interno è un insieme aperto, quindi contiene un disco chiuso di un certo raggio $r > 0$ centrato nell'origine. Sia $D$ l'insieme dei punti su $C$ o al suo interno che non sono interni a $C_{r/2}$. Questa è la regione con un buco della @fig:green-hole, e $\mathbf{A}$ è di classe $C^1$ su un insieme aperto che la contiene. Per il @thm:green-general, con la circonferenza interna percorsa in senso orario,
$$ \int_C \mathbf{A} \cdot d\mathbf{r} - \int_{C_{r/2}} \mathbf{A} \cdot d\mathbf{r} = \iint_D 0 \, dA = 0 . $$
Quindi $\int_C \mathbf{A} \cdot d\mathbf{r} = \int_{C_{r/2}} \mathbf{A} \cdot d\mathbf{r} = 2\pi$.
:::

::: figure fig:green-hole {fig=n2-green-hole width=0.6}
Una curva chiusa semplice $C$ attorno all'origine, percorsa in senso antiorario, e una circonferenza piccola attorno all'origine, percorsa in senso orario. La regione ombreggiata tra le due non contiene nessun punto in cui il campo angolare non sia definito, e lì il suo rotore scalare è 0. Perciò gli integrali di linea del campo angolare lungo le due curve, entrambe percorse in senso antiorario, sono uguali.
:::

::: remark rem:green-simply-connected (Rotore nullo e campi conservativi)
Sia $\mathbf{F}$ di classe $C^1$ su un insieme aperto $U$ con $\operatorname{curl} \mathbf{F} = 0$. Se $U$ contiene l'interno di ogni curva chiusa semplice contenuta in $U$, allora il teorema di Green dà $\int_C \mathbf{F} \cdot d\mathbf{r} = 0$ per ogni curva chiusa semplice di classe $C^1$ a tratti contenuta in $U$. Da ciò si può dimostrare che $\mathbf{F}$ è un campo gradiente. Il piano privato dell'origine non soddisfa la condizione, e il campo angolare mostra che anche la conclusione non vale lì. In topologia questi insiemi aperti senza buchi sono gli insiemi in cui ogni curva chiusa si può contrarre in un punto.
:::

::: check chk:green-general
1. Sia $C$ il bordo del quadrato $[1, 3] \times [-1, 1]$, percorso in senso antiorario. Quanto vale $\int_C \mathbf{A} \cdot d\mathbf{r}$? E per il bordo del quadrato $[-1, 1]^2$?
2. Sia $C$ l'ellisse $x^2/9 + y^2 = 1$, percorsa in senso orario. Quanto vale $\int_C \mathbf{A} \cdot d\mathbf{r}$?
:::
