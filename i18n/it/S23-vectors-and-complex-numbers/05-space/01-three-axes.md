---
title: Tre assi
source: content/S23-vectors-and-complex-numbers/05-space/01-three-axes.md
source_hash: "19734756"
translator: agent
reviewed_by: ""
---

Guarda un angolo di una stanza, dove due pareti incontrano il pavimento. Tre spigoli partono dall'angolo: due lungo il pavimento e uno verso l'alto. Ogni punto della stanza si raggiunge dall'angolo con tre spostamenti lungo questi spigoli: alcuni metri lungo il primo, alcuni lungo il secondo e alcuni verso l'alto. Quindi tre numeri individuano un punto nello spazio, come due numeri individuano un punto nel piano.

## Punti e scatole

Scegli un punto $O$, l'origine, e tre rette per $O$ perpendicolari a due a due. Sono l'asse $x$, l'asse $y$ e l'asse $z$. Su ogni asse segniamo un'unità di lunghezza e un verso positivo. Siano $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$ i vettori di lunghezza 1 lungo i versi positivi dei tre assi. Molti libri li chiamano $\mathbf{i}$, $\mathbf{j}$ e $\mathbf{k}$; noi teniamo la lettera $i$ per i numeri complessi del Capitolo 6.

I tre assi possono essere disposti in due modi, uno immagine speculare dell'altro (@fig:space-axes).

::: definition def:right-handed-system (Sistema destrorso)
Gli assi formano un **sistema destrorso** quando, vista dalla punta di $\mathbf{e}_3$, la rotazione di un quarto di giro che porta $\mathbf{e}_1$ in $\mathbf{e}_2$ è antioraria.
:::

::: lean def:right-handed-system
:::

C'è una regola con la mano. Piega le dita della mano destra da $\mathbf{e}_1$ verso $\mathbf{e}_2$. In un sistema destrorso, il pollice indica allora $\mathbf{e}_3$. In questo libro usiamo sempre un sistema destrorso, con l'asse $z$ verso l'alto e l'asse $x$ verso il lettore, come nella @fig:space-axes (a).

::: figure fig:space-axes {fig=s23-space-axes width=0.75}
(a) Un sistema destrorso: visto dall'alto, la rotazione da $\mathbf{e}_1$ a $\mathbf{e}_2$ è antioraria. (b) Un sistema sinistrorso: i nomi $x$ e $y$ sono scambiati, e la rotazione è oraria.
:::

Un punto $P$ ha coordinate $(x, y, z)$ quando si raggiunge da $O$ con $x$ unità lungo $\mathbf{e}_1$, poi $y$ unità lungo $\mathbf{e}_2$, poi $z$ unità lungo $\mathbf{e}_3$. Quindi il suo vettore posizione è
$$ \mathbf{p} = \overrightarrow{OP} = x\mathbf{e}_1 + y\mathbf{e}_2 + z\mathbf{e}_3 = \begin{bmatrix} x \\ y \\ z \end{bmatrix}. $$ {#eq:space-components}
I tre numeri sono le [[component|componenti]] di $\mathbf{p}$. Nel testo scriviamo $(x, y, z)$, come nel piano.

::: example ex:space-point-box
Per raggiungere $P = (3, 4, 2)$, percorri 3 unità lungo l'asse $x$, poi 4 unità parallelamente all'asse $y$, poi 2 unità verso l'alto (@fig:space-box). I tre spostamenti sono $3\mathbf{e}_1$, $4\mathbf{e}_2$ e $2\mathbf{e}_3$, e la loro somma è $\mathbf{p}$. La [scatola]{.idx sub="per un punto"} con vertici opposti $O$ e $P$ e con tre spigoli lungo gli assi ha spigoli 3, 4 e 2. Un disegno di questa scatola mostra dove si trova $P$, mentre un punto da solo, su una pagina piatta, non lo può mostrare.
:::

::: figure fig:space-box {fig=s23-space-box width=0.95}
Il punto $P = (3, 4, 2)$, raggiunto in tre passi. (a) 3 unità lungo l'asse $x$. (b) Poi 4 unità parallelamente all'asse $y$. (c) Poi 2 unità verso l'alto; la scatola con vertici opposti $O$ e $P$ mostra tutti e tre i numeri.
:::

I punti con $z = 0$ formano il pavimento della @fig:space-box, il piano $xy$. Allo stesso modo, i punti con $x = 0$ formano il piano $yz$, e i punti con $y = 0$ formano il piano $xz$. Un punto con una coordinata negativa si trova dall'altra parte di uno di questi piani.

Somme e multipli si calcolano componente per componente, come nel piano: $(1, 2, 3) + (4, 0, -1) = (5, 2, 2)$ e $3(1, 2, 3) = (3, 6, 9)$. Le dimostrazioni del Capitolo 2 restano le stesse, con una riga in più. Il vettore da $A$ a $B$ è di nuovo $\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$.

## Lunghezza nello spazio

::: theorem thm:space-length (Lunghezza nello spazio)
Il vettore $\mathbf{v} = (x, y, z)$ ha lunghezza
$$ \lVert \mathbf{v} \rVert = \sqrt{x^2 + y^2 + z^2}. $$ {#eq:space-length}
Quindi la distanza tra i punti $A = (a_1, a_2, a_3)$ e $B = (b_1, b_2, b_3)$ è $\sqrt{(b_1 - a_1)^2 + (b_2 - a_2)^2 + (b_3 - a_3)^2}$.
:::

::: proof
Idea: usiamo due volte il teorema di Pitagora, una sul pavimento e una su una parete verticale (@fig:space-diagonal).

Sia $P = (x, y, z)$, così che $\overrightarrow{OP} = \mathbf{v}$, e sia $Q = (x, y, 0)$ il punto del pavimento sotto o sopra $P$. Nel piano $xy$, la formula della lunghezza del Capitolo 2 dà $OQ^2 = x^2 + y^2$. Il segmento $QP$ è parallelo all'asse $z$ e ha lunghezza $|z|$. È perpendicolare al pavimento, quindi è perpendicolare a $OQ$, e il triangolo $OQP$ ha un angolo retto in $Q$. Per Pitagora, $OP^2 = OQ^2 + QP^2 = x^2 + y^2 + z^2$. Per la distanza, applichiamo questo a $\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$.
:::

::: lean thm:space-length
:::

Il riquadro qui sopra mostra il teorema così come lo enuncia l'assistente alle dimostrazioni Lean, nella libreria di questo libro. Per continuare a leggere non serve.

::: figure fig:space-diagonal {fig=s23-space-diagonal width=0.85}
Pitagora due volte per $P = (3, 4, 2)$. (a) Sul pavimento, $OQ = \sqrt{3^2 + 4^2} = 5$. (b) Il triangolo $OQP$ sta in piedi, con un angolo retto in $Q$, quindi $OP = \sqrt{5^2 + 2^2} = \sqrt{29}$.
:::

::: example ex:space-string
Mettiamo l'origine in un angolo della stanza della @fig:space-opening, con l'asse $x$ lungo i 3 m, l'asse $y$ lungo i 6 m e l'asse $z$ lungo i 2 m verso l'alto. Il filo di luci va da $P = (3, 0, 0)$ a $Q = (0, 6, 2)$. Allora $\overrightarrow{PQ} = (-3, 6, 2)$, e per il @thm:space-length il filo è lungo $\sqrt{9 + 36 + 4} = \sqrt{49} = 7$ m.
:::

::: pitfall pit:space-left-handed (Non scambiare due assi)
Se disegni l'asse $x$ e l'asse $y$ scambiati di posto, ottieni un sistema sinistrorso, come nella @fig:space-axes (b). Lunghezze e prodotti scalari sono uguali nei due sistemi. Ma il [[cross-product>|prodotto vettoriale]] di A1, *Algebra lineare*, segue la regola della mano destra solo in un sistema destrorso. Controlla il tuo disegno con la mano destra prima di calcolare.
:::

::: check chk:three-axes
1. Descrivi la scatola con vertici opposti $O$ e $(2, 5, 1)$. Quale suo vertice si trova sull'asse $y$?
2. Trova la lunghezza di $(2, -3, 6)$ e la distanza tra $(1, 0, 2)$ e $(3, 4, 6)$.
3. Il sistema con l'asse $x$ verso l'alto, l'asse $y$ verso il lettore e l'asse $z$ a destra è destrorso?
:::
