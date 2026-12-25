---
title: I diciassette gruppi cristallografici piani
source: content/G2-classical-geometry/04-wallpaper-groups/05-wpg-seventeen.md
source_hash: "52724707"
translator: agent
reviewed_by: ""
---

I gruppi pm e pg hanno lo stesso gruppo puntuale $D_1$ e lo stesso reticolo rettangolare, ma pm ha riflessioni e pg nessuna. Quindi il gruppo puntuale e il reticolo non determinano il gruppo. In questa sezione troviamo ogni gruppo cristallografico piano a partire dal suo gruppo puntuale, dal suo reticolo e da un dato aggiuntivo: le parti di traslazione degli elementi. Scriviamo $(A, \mathbf{b})$ per l'isometria $x \mapsto Ax + \mathbf{b}$, e $A$ per $(A, 0)$. Allora $(A, \mathbf{b})(A', \mathbf{b}') = (AA', A\mathbf{b}' + \mathbf{b})$.

Contiamo i gruppi a meno di un cambio di coordinate. Due gruppi cristallografici piani $G$ e $G'$ sono [affinamente equivalenti]{.idx} se $G' = \varphi G \varphi^{-1}$ per una biiezione affine $\varphi(x) = Mx + \mathbf{c}$, dove $M$ è una matrice invertibile. Una similitudine è un'applicazione di questo tipo, e cambia solo la posizione, la dimensione e l'angolo di un motivo.

Prima ci servono i reticoli che una riflessione manda in sé.

::: lemma lem:wpg-reflection-lattice (Reticoli con uno specchio) {lean="none: the proof is long and is left to a later pass"}
Sia $S$ una matrice di riflessione con $S\Lambda = \Lambda$. Sia $\Lambda_+$ l'insieme dei vettori di $\Lambda$ tali che $S\mathbf{w} = \mathbf{w}$, e $\Lambda_-$ l'insieme di quelli tali che $S\mathbf{w} = -\mathbf{w}$. Allora $\Lambda_+ = \mathbb{Z}\mathbf{a}$ e $\Lambda_- = \mathbb{Z}\mathbf{e}$ per vettori $\mathbf{a}, \mathbf{e} \ne 0$, e vale $\Lambda = \mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e}$ oppure $\Lambda = \mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e} + \mathbb{Z}\frac{\mathbf{a} + \mathbf{e}}{2}$.
:::

::: proof
Per $\mathbf{w}$ in $\Lambda$, il vettore $\mathbf{w} + S\mathbf{w}$ sta in $\Lambda_+$ e $\mathbf{w} - S\mathbf{w}$ sta in $\Lambda_-$. Per $\mathbf{w}$ su nessuna delle due rette entrambi sono non nulli. Quindi $\Lambda_+$ e $\Lambda_-$ sono sottogruppi non nulli di due rette, e per il @lem:wpg-discrete-translations sono $\mathbb{Z}\mathbf{a}$ e $\mathbb{Z}\mathbf{e}$. Ciascun $\mathbf{w}$ in $\Lambda$ è la semisomma di questi due vettori, quindi $\mathbf{w} = (i\mathbf{a} + j\mathbf{e})/2$ con interi $i$ e $j$. Se $i$ è dispari e $j$ è pari, allora $\mathbf{w} - (j/2)\mathbf{e} = (i/2)\mathbf{a}$ sta in $\Lambda_+$, il che è falso. Allo stesso modo $i$ pari e $j$ dispari è impossibile. Quindi $\Lambda$ è $\mathbb{Z}\mathbf{a} + \mathbb{Z}\mathbf{e}$, oppure contiene anche $(\mathbf{a} + \mathbf{e})/2$.
:::

Nel primo caso $\Lambda$ ha una base sulle rette specchio di $S$. Nel secondo caso ha la base $\mathbf{u} = (\mathbf{a} + \mathbf{e})/2$, $S\mathbf{u} = (\mathbf{a} - \mathbf{e})/2$, e i vettori sulle rette specchio di $S$ generano un sottogruppo di indice $2$. Questa è la differenza tra i reticoli rettangolare e rettangolare centrato del @thm:wpg-five-lattices.

Per $h > 0$ sia $\Lambda_r = \mathbb{Z}(1, 0) + \mathbb{Z}(0, h)$, $\Lambda_c = \mathbb{Z}(1, 0) + \mathbb{Z}(1/2, h)$, $\Lambda_4 = \mathbb{Z}^2$ e $\Lambda_6 = \mathbb{Z}(1, 0) + \mathbb{Z}(1/2, \sqrt{3}/2)$, e sia $\Lambda_o$ un reticolo piano qualsiasi. La matrice di riflessione $S_0$ fissa l'asse $x$, e $S_{\pi/2}$ fissa l'asse $y$.

::: theorem thm:wpg-seventeen (I diciassette gruppi cristallografici piani) {lean="none: the proof is long and is left to a later pass"}
Sia $T$ il gruppo delle traslazioni di vettore nel reticolo della seconda colonna. Ogni riga della tabella dà il gruppo cristallografico piano generato da $T$ e dagli elementi nell'ultima colonna.

| Gruppo | Reticolo | $G_0$ | Generatori con $T$ |
| --- | --- | --- | --- |
| p1 | $\Lambda_o$ | $C_1$ | nessuno |
| p2 | $\Lambda_o$ | $C_2$ | $-I$ |
| pm | $\Lambda_r$ | $D_1$ | $S_{\pi/2}$ |
| pg | $\Lambda_r$ | $D_1$ | $(S_{\pi/2}, (0, h/2))$ |
| cm | $\Lambda_c$ | $D_1$ | $S_{\pi/2}$ |
| pmm | $\Lambda_r$ | $D_2$ | $-I$, $S_{\pi/2}$ |
| pmg | $\Lambda_r$ | $D_2$ | $-I$, $(S_{\pi/2}, (1/2, 0))$ |
| pgg | $\Lambda_r$ | $D_2$ | $-I$, $(S_{\pi/2}, (1/2, h/2))$ |
| cmm | $\Lambda_c$ | $D_2$ | $-I$, $S_{\pi/2}$ |
| p4 | $\Lambda_4$ | $C_4$ | $R_{\pi/2}$ |
| p4m | $\Lambda_4$ | $D_4$ | $R_{\pi/2}$, $S_0$ |
| p4g | $\Lambda_4$ | $D_4$ | $R_{\pi/2}$, $(S_0, (1/2, 1/2))$ |
| p3 | $\Lambda_6$ | $C_3$ | $R_{2\pi/3}$ |
| p3m1 | $\Lambda_6$ | $D_3$ | $R_{2\pi/3}$, $S_{\pi/2}$ |
| p31m | $\Lambda_6$ | $D_3$ | $R_{2\pi/3}$, $S_0$ |
| p6 | $\Lambda_6$ | $C_6$ | $R_{\pi/3}$ |
| p6m | $\Lambda_6$ | $D_6$ | $R_{\pi/3}$, $S_0$ |

1. Ciascun gruppo cristallografico piano è coniugato per una similitudine a un gruppo della tabella.
2. Due gruppi nella stessa riga sono affinamente equivalenti, e due gruppi in righe diverse non lo sono.

Quindi esistono esattamente diciassette gruppi cristallografici piani a meno di equivalenza affine.
:::

::: proof
Ciascun generatore manda il suo reticolo su sé stesso, e la funzione `New` della @sec:wpg-compute verifica per ogni riga che gli elementi con ciascuna matrice $A$ di $G_0$ sono le applicazioni $(A, \mathbf{b}_A + \boldsymbol{\lambda})$ con $\boldsymbol{\lambda}$ nel reticolo. Quindi ogni riga è un gruppo discreto con il reticolo e il gruppo puntuale dati.

Ora sia $G$ un gruppo cristallografico piano con il reticolo $\Lambda$. Per ogni $A$ in $G_0$ scegliamo $\mathbf{b}_A$ con $(A, \mathbf{b}_A) \in G$. Gli elementi di $G$ con matrice $A$ sono le applicazioni $(A, \mathbf{b}_A + \boldsymbol{\lambda})$ con $\boldsymbol{\lambda} \in \Lambda$, quindi $\mathbf{b}_A$ conta solo a meno di $\Lambda$. Due tipi di coniugio cambiano questi dati:
$$\tau_{\mathbf{c}} (A, \mathbf{b}) \tau_{\mathbf{c}}^{-1} = (A, \mathbf{b} + (I - A)\mathbf{c}), \qquad M (A, \mathbf{b}) M^{-1} = (MAM^{-1}, M\mathbf{b}).$$
Il secondo sostituisce anche $\Lambda$ con $M\Lambda$. Se $A$ è una matrice di rotazione con $A \ne I$, allora $I - A$ è invertibile, e $(A, \mathbf{b})$ è una rotazione attorno al punto $\mathbf{c} = (I - A)^{-1}\mathbf{b}$. Dopo un coniugio con $\tau_{-\mathbf{c}}$, la matrice $A$ stessa sta in $G$. Chiamiamo questo «porre l'origine nel centro». Per il @thm:wpg-ten-point-groups ci sono cinque casi.

Caso $G_0 = C_n$. Se $n \ge 2$, poniamo l'origine nel centro di una rotazione con matrice $R = R_{2\pi/n}$. Allora $R \in G$, e ogni elemento $(R^k, \mathbf{b})$ è uguale a $\tau_{\mathbf{b}} R^k$, quindi $G$ è generato da $T$ e $R$. Per $n = 3$, $4$ e $6$ il reticolo è esagonale o quadrato per il @thm:wpg-ten-point-groups, e una rotazione attorno a $O$ seguita da un'omotetia lo manda a $\Lambda_6$ o $\Lambda_4$. Queste applicazioni commutano con $R$. Questo dà p1, p2, p3, p4 e p6.

Caso $G_0 = D_1 = \{I, S\}$. Ruotiamo in modo che sia $S = S_{\pi/2}$, e cambiamo scala in modo che $\Lambda_- = \mathbb{Z}(1, 0)$. Per il @lem:wpg-reflection-lattice, $\Lambda$ è $\Lambda_r$ o $\Lambda_c$ per un qualche $h > 0$. Sia $g = (S, \mathbf{b})$ con $\mathbf{b} = (b_1, b_2)$. Poiché $(I - S)\mathbf{c} = (2c_1, 0)$, un coniugio con una traslazione rende $b_1 = 0$. Allora $g^2 = \tau_{(0, 2b_2)}$, quindi $(0, 2b_2) \in \Lambda_+$. Per $\Lambda_r$ abbiamo $\Lambda_+ = \mathbb{Z}(0, h)$, quindi $b_2$ è $0$ o $h/2$ modulo $h$, e otteniamo pm e pg. Per $\Lambda_c$ abbiamo $\Lambda_+ = \mathbb{Z}(0, 2h)$, quindi $b_2$ è $0$ o $h$ modulo $2h$. Se $b_2 = h$, l'elemento $(S, \mathbf{b} - (1/2, h)) = (S, (-1/2, 0))$ sta in $G$, e un ulteriore coniugio rende la sua parte di traslazione pari a $0$. In entrambi i casi $S \in G$, e il gruppo è cm.

Caso $G_0 = D_2 = \{\pm I, \pm S\}$. Di nuovo poniamo $S = S_{\pi/2}$, quindi $\Lambda$ è $\Lambda_r$ oppure $\Lambda_c$. Poniamo l'origine in un centro di mezzo giro, così $-I \in G$. Sia $g = (S, \mathbf{b})$. Allora $g^2 = \tau_{(0, 2b_2)}$ e $((-I)g)^2 = (-S, -\mathbf{b})^2 = \tau_{(-2b_1, 0)}$, quindi $(2b_1, 0) \in \Lambda_-$ e $(0, 2b_2) \in \Lambda_+$. Per $\Lambda_r$, $\mathbf{b}$ è modulo $\Lambda$ uno tra $0$, $(1/2, 0)$, $(0, h/2)$, $(1/2, h/2)$. Il primo dà pmm, il secondo pmg e il quarto pgg. Nel terzo caso, $(S, (0, h/2))$ è una glissoriflessione e $(-S, (0, h/2))$ è la riflessione rispetto alla retta $y = h/4$. Una rotazione di $\pi/2$ e un'omotetia di fattore $1/h$ scambiano i ruoli dei due assi e mandano il gruppo su pmg, per il reticolo $\Lambda_r$ con $1/h$ al posto di $h$. Per $\Lambda_c$, il vettore $\mathbf{b}$ è $(i/2, jh)$ con interi $i$ e $j$. Modulo $\Lambda_c$ è $0$ oppure $(1/2, 0)$, poiché $(1/2, h) \in \Lambda_c$. Il coniugio con $\tau_{\mathbf{c}}$ con $\mathbf{c} = (1/4, h/2)$ mantiene $-I$ in $G$, poiché $2\mathbf{c} \in \Lambda_c$, e aggiunge $(1/2, 0)$ a $\mathbf{b}$. Quindi possiamo avere $\mathbf{b} = 0$, e il gruppo è cmm.

Caso $G_0 = D_n$ con $n \ge 3$. Poniamo l'origine nel centro di una rotazione con matrice $R = R_{2\pi/n}$, e mandiamo $\Lambda$ su $\Lambda_6$ o $\Lambda_4$ con una rotazione e un'omotetia. Ora $G_0 \subseteq H(\Lambda)$. Per $n = 4$ e $n = 6$ i due gruppi sono uguali e $S_0 \in G_0$. Per $n = 3$, $G_0$ è uno dei due sottogruppi $D_3$ di $D_6$, e contiene $S_0$ oppure $S_{\pi/2}$. Sia $S$ questa matrice di riflessione e $g = (S, \mathbf{b}) \in G$. Poiché $SRS^{-1} = R^{-1}$,
$$g R g^{-1} = (R^{-1}, (I - R^{-1})\mathbf{b}),$$
che è una rotazione attorno al punto $\mathbf{b}$. Le rotazioni di $G$ con matrice $R^{-1}$ sono le applicazioni $(R^{-1}, \boldsymbol{\lambda})$ con $\boldsymbol{\lambda} \in \Lambda$, quindi $\mathbf{b} \in (I - R^{-1})^{-1}\Lambda$. Questo insieme contiene $\Lambda$ con indice $\lvert\det(I - R^{-1})\rvert = 2 - 2\cos(2\pi/n)$, che vale $1$, $2$ e $3$ per $n = 6$, $4$ e $3$.

Per $n = 6$, $\mathbf{b} \in \Lambda$, quindi $S_0 \in G$ e il gruppo è p6m. Per $n = 4$, $\mathbf{b}$ è $0$ o $(1/2, 1/2)$ modulo $\Lambda_4$. Questo dà p4m e p4g. Per $n = 3$, $\mathbf{b}$ è $0$, $C$ o $2C$ modulo $\Lambda_6$, dove $C = (1/2, \sqrt{3}/6)$ è il centro del triangolo con vertici $0$, $(1, 0)$ e $(1/2, \sqrt{3}/2)$, e $3C \in \Lambda_6$. Se $S = S_{\pi/2}$, allora $SC = C - (1, 0)$, quindi $S\mathbf{b} \equiv \mathbf{b}$ e $g^2 = \tau_{\mathbf{b} + S\mathbf{b}}$ con $\mathbf{b} + S\mathbf{b} \equiv 2\mathbf{b}$. Questo sta in $\Lambda_6$ solo se $\mathbf{b} \equiv 0$. Quindi $S_{\pi/2} \in G$ e il gruppo è p3m1. Se $S = S_0$, allora $SC = (1, 0) - C$, quindi $S\mathbf{b} \equiv -\mathbf{b}$. L'insieme $(I - R^{-1})^{-1}\Lambda$ è uguale a $(I - R)^{-1}\Lambda$, poiché $I - R^{-1} = -R^{-1}(I - R)$ e $R\Lambda = \Lambda$. Quindi $(I - R)\mathbf{b} \in \Lambda$, e il coniugio con $\tau_{\mathbf{b}}$ mantiene $R$ in $G$. Sostituisce $\mathbf{b}$ con $\mathbf{b} + (I - S)\mathbf{b} \equiv 3\mathbf{b} \equiv 0$. Quindi $S_0 \in G$ e il gruppo è p31m. Questo dimostra (1).

Per (2), l'applicazione lineare $M(x, y) = (x, yh'/h)$ manda $\Lambda_r$ e $\Lambda_c$ con $h$ negli stessi reticoli con $h'$. Commuta con $-I$, $S_0$ e $S_{\pi/2}$, quindi coniuga ogni riga con $h$ nell'analoga riga con $h'$. Per p1 e p2, un'applicazione lineare che porta una base di un reticolo in una base dell'altro commuta con $-I$. Le altre righe hanno un solo reticolo.

Ora sia $G' = \varphi G \varphi^{-1}$ con $\varphi(x) = Mx + \mathbf{c}$. Allora $\varphi\tau_{\mathbf{v}}\varphi^{-1} = \tau_{M\mathbf{v}}$, quindi $\varphi$ manda traslazioni in traslazioni. Un elemento di ordine $n \ge 2$ con esattamente un punto fisso $P$, una rotazione di ordine $n$ attorno a $P$, va in un elemento dello stesso tipo con punto fisso $\varphi(P)$. Una riflessione è un elemento di ordine $2$ che fissa puntualmente una retta, e viene mandata in una riflessione, che ha per specchio la retta immagine. Una glissoriflessione è un elemento $g$ con $g^2$ una traslazione diversa da $1$ e $g$ non una traslazione, e il suo asse è l'unica retta che $g$ manda su sé stessa. Quindi le glissoriflessioni vanno in glissoriflessioni, e i loro assi nei loro assi. L'applicazione $\varphi$ manda anche rette parallele in rette parallele. Perciò queste risposte sono le stesse per $G$ e $G'$. Qual è l'ordine massimo $n$ di una rotazione? C'è uno specchio? C'è una riflessione o una glissoriflessione? C'è un asse di glissoriflessione che non è uno specchio? Ci sono specchi in due direzioni? Ciascun centro di una rotazione di ordine $n$ sta su uno specchio?

Mostriamo che queste risposte separano le righe. I gruppi p1, p2, p3, p4 e p6 non hanno riflessioni né glissoriflessioni, mentre le altre righe le hanno. In pm gli elementi con matrice $S_{\pi/2}$ sono $(x, y) \mapsto (-x + m, y + kh)$ con interi $m$ e $k$, quindi ogni specchio glciata è uno specchio $x = m/2$. In pg essi sono $(-x + m, y + (k + 1/2)h)$, quindi non c'è alcuno specchio. In cm la glissoriflessione $(-x + 1/2, y + h)$ ha asse $x = 1/4$, che non è uno specchio. In pgg non c'è alcuno specchio, e in pmg gli elementi $(x + 1/2 + m, -y + kh)$ con matrice $S_0$ non sono riflessioni, per cui tutti gli specchi sono verticali. In pmm e cmm gli specchi sono le rette $x = m/2$ insieme a $y = kh/2$ e $y = kh$. Il centro $\boldsymbol{\lambda}/2$ del mezzo giro $(-I, \boldsymbol{\lambda})$ sta su queste rette in pmm, ma in cmm il centro $(1/4, h/2)$ non ci sta.

In p3m1 gli specchi comprendono le rette $x = k/2$. Ciascun centro di una rotazione di ordine $3$ è un punto $0$, $C$ oppure $2C$ più un vettore di $\Lambda_6$, quindi sta su una di queste rette. In p31m gli elementi $(S_0, \boldsymbol{\lambda})$ sono riflessioni quando $\lambda_1 = 0$, il che dà gli specchi $y = k\sqrt{3}/2$. Il coniugio con $R$ e $R^2$ dà gli altri specchi. Quindi gli specchi sono le rette della griglia di triangoli equilateri con vertici in $\Lambda_6$, e il centro $C$ di un triangolo non sta su nessuno di essi. In p4m le rette $y = k/2$ sono specchi e passano per tutti i centri $\Lambda_4$ e $(1/2, 1/2) + \Lambda_4$ delle quarti di giro. In p4g gli elementi con matrici $\pm S_0$ sono glissoriflessioni con scorrimento non nullo. Gli elementi con matrice $S_{\pi/4} = R_{\pi/2}S_0$ sono $(x, y) \mapsto (y - 1/2 - k, x + 1/2 + m)$, riflessioni solo quando $m = k$, sulle rette $y = x + 1/2 + k$. Queste rette non passano per $0$, e lo stesso calcolo per $S_{3\pi/4}$ dà le rette $x + y = k + 1/2$, che non passano nemmeno loro per $0$. Infine p6m ha specchi e p6 non ne ha alcuno.
:::

La @fig:wpg-seventeen-a e la @fig:wpg-seventeen-b mostrano un motivo per ciascun gruppo. I nomi sono la [notazione internazionale]{.idx} della cristallografia. La lettera p o c indica il tipo di cella, primitiva o centrata. La cifra è l'ordine massimo di una rotazione. Le lettere successive indicano se ci sono specchi (m) o assi di glissoriflessione che non sono specchi (g) in date direzioni rispetto alla cella, e 1 significa nessuno dei due [@schattschneider1978].

::: figure fig:wpg-seventeen-a {fig=g2-wpg-seventeen-a width=0.9}
I nove gruppi cristallografici piani le cui rotazioni hanno ordine al massimo $2$. Ciascun motivo è l'orbita di una bandiera. Le copie ribaltate da una riflessione o da una glissoriflessione sono grigie, e il parallelogramma tratteggiato è una cella del reticolo.
:::

::: figure fig:wpg-seventeen-b {fig=g2-wpg-seventeen-b width=1}
Gli otto gruppi cristallografici piani con una rotazione di ordine $3$, $4$ o $6$, disegnati come nella @fig:wpg-seventeen-a.
:::

::: example ex:wpg-find-p4g (Trovare la riga di un gruppo)
Sia $G$ generato dalle traslazioni di $\mathbb{Z}^2$, dal quarto di giro $R = R_{\pi/2}$ e da $h(x, y) = (y + 1/2, x + 1/2)$. Il gruppo puntuale è $D_4$ e $R \in G$. L'elemento $R^{-1}h$ ha matrice $R^{-1}S_{\pi/4} = S_0$ e parte di traslazione $R^{-1}(1/2, 1/2) = (1/2, -1/2)$. Modulo $\mathbb{Z}^2$ questa è $(1/2, 1/2)$, quindi la dimostrazione dà p4g. Infatti $h$ è una glissoriflessione e $\tau_{(-1, 0)}h$ è la riflessione rispetto alla retta $y = x + 1/2$.
:::

::: pitfall pit:wpg-p3m1-p31m
I nomi p3m1 e p31m sono facili da scambiare. Entrambi hanno gruppo puntuale $D_3$ e un reticolo esagonale. In p3m1 gli specchi sono perpendicolari ai vettori più corti del reticolo, e ogni centro di una rotazione di ordine $3$ sta su uno specchio. In p31m gli specchi seguono la direzione dei vettori più corti, e alcuni centri non stanno su nessuno specchio.
:::

::: check chk:wpg-seventeen
1. Quali dei diciassette gruppi non hanno riflessioni né glissoriflessioni?
2. Un gruppo ha gruppo puntuale $D_1$ e reticolo $\Lambda_c$. Quale gruppo è?
3. In pmg, quante direzioni hanno gli specchi?
:::
