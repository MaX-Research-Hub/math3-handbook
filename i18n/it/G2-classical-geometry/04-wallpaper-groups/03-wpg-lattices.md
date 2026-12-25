---
title: Reticoli piani e restrizione cristallografica
source: content/G2-classical-geometry/04-wallpaper-groups/03-wpg-lattices.md
source_hash: "0e08d95a"
translator: agent
reviewed_by: ""
---

I vettori delle traslazioni della scacchiera nell'@ex:wpg-chessboard sono i punti $(m, n)$ con $m + n$ pari. I vettori $(2, 0)$ e $(0, 2)$ appartengono a questo insieme, ma non lo generano tutto: $(1, 1)$ non è una loro combinazione a coefficienti interi. I vettori $(1, 1)$ e $(1, -1)$ lo generano invece tutto. In questa sezione studiamo insiemi di vettori di questo tipo, come scegliere una buona base e quali rotazioni possono mandarli in sé.

::: definition def:wpg-lattice (Reticolo piano)
Un **reticolo piano** è un insieme $\Lambda = \mathbb{Z}\mathbf{u} + \mathbb{Z}\mathbf{v}$ di vettori, dove $\mathbf{u}$ e $\mathbf{v}$ sono linearmente indipendenti. La coppia $\mathbf{u}, \mathbf{v}$ è una base di $\Lambda$, e il parallelogramma con vertici $0$, $\mathbf{u}$, $\mathbf{u} + \mathbf{v}$ e $\mathbf{v}$ è una [cella]{.idx} di $\Lambda$.
:::

::: lean def:wpg-lattice
:::

Quindi $\mathbb{Z}^2$ è un reticolo piano, e per il @lem:wpg-discrete-translations anche l'insieme $\Lambda$ di ogni gruppo discreto con due traslazioni indipendenti è un reticolo piano. L'insieme $\mathbb{Z}(1, 0) + \mathbb{Z}(\sqrt{2}, 0)$ non è un reticolo piano: i suoi vettori stanno su una retta e si avvicinano a $0$ quanto vogliamo. Come gruppo astratto un reticolo piano è abeliano libero di rango $2$ (@def:fab-free-abelian).

Se $\mathbf{u}', \mathbf{v}'$ è un'altra base, allora $\mathbf{u}' = a\mathbf{u} + b\mathbf{v}$ e $\mathbf{v}' = c\mathbf{u} + d\mathbf{v}$ con interi $a, b, c, d$, e vale la stessa relazione inversa. Le due matrici a coefficienti interi sono inverse una dell'altra, quindi i loro determinanti sono interi con prodotto $1$, cioè $ad - bc = \pm 1$. Quindi l'area $|\det(\mathbf{u}, \mathbf{v})|$ di una cella non dipende dalla base. È l'[area del reticolo]{.idx}.

Il gruppo di un reticolo è $H(\Lambda) = \{A \in O(2) : A\Lambda = \Lambda\}$. Contiene sempre $-I$. Indichiamo con $C_n$ il gruppo ciclico delle $n$ matrici di rotazione $R_{2\pi k/n}$, e con $D_n$ un gruppo diedrale di ordine $2n$, formato da queste rotazioni e da $n$ matrici di riflessione, come nel @thm:ipl-leonardo.

::: definition def:wpg-reduced-basis (Base ridotta)
Una **base ridotta** di un reticolo piano è una base $\mathbf{u}, \mathbf{v}$ con $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$ e $2|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2$.
:::

::: lean def:wpg-reduced-basis
:::

La base $(1, 1)$, $(1, -1)$ del reticolo della scacchiera è ridotta. La base $(1, 0)$, $(1, 1)$ di $\mathbb{Z}^2$ non lo è, poiché $2 (1, 0) \cdot (1, 1) = 2 > 1$.

::: proposition prop:wpg-reduced-basis (Basi ridotte) {lean="none: the proof is long and is left to a later pass"}
1. Ogni reticolo piano ammette una base ridotta.
2. Sia $\mathbf{u}, \mathbf{v}$ una base ridotta. Allora $\mathbf{u}$ è un vettore non nullo di $\Lambda$ di norma minima, e $\mathbf{v}$ è un vettore di $\Lambda$ di norma minima che non sta sulla retta $\mathbb{R}\mathbf{u}$. I vettori di $\Lambda$ fuori da questa retta con lunghezza $\lVert \mathbf{v} \rVert$ sono $\pm\mathbf{v}$, insieme a $\pm(\mathbf{v} - \varepsilon\mathbf{u})$ se $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$ con $\varepsilon = \pm 1$.
:::

::: proof
(1) Si parte da una base qualsiasi e si scambiano $\mathbf{u}$ e $\mathbf{v}$ se $\mathbf{v}$ è più corto. Sia $k$ l'intero più vicino a $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$ e si sostituisce $\mathbf{v}$ con $\mathbf{v} - k\mathbf{u}$. Si ottiene ancora una base, e ora $|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2 / 2$. Se $\lVert \mathbf{v} \rVert \ge \lVert \mathbf{u} \rVert$, la base è ridotta. Altrimenti si scambiano e si ripete. Ogni scambio rende $\mathbf{u}$ strettamente più corto, e un disco contiene solo un numero finito di vettori di $\Lambda$, quindi il processo termina.

(2) Sia $\mathbf{w} = a\mathbf{u} + b\mathbf{v}$ con interi $a$ e $b$. Da $2|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert^2$ segue
$$\lVert \mathbf{w} \rVert^2 = a^2 \lVert \mathbf{u} \rVert^2 + 2ab\, \mathbf{u} \cdot \mathbf{v} + b^2 \lVert \mathbf{v} \rVert^2 \ge (a^2 - |ab|) \lVert \mathbf{u} \rVert^2 + b^2 \lVert \mathbf{v} \rVert^2.$$
Sia $b \ne 0$. Se $|a| \ge |b|$, il membro di destra è almeno $b^2 \lVert \mathbf{v} \rVert^2$. Se $|a| < |b|$, allora $a^2 - |ab| \ge -b^2/4$ e $\lVert \mathbf{u} \rVert \le \lVert \mathbf{v} \rVert$ danno almeno $\frac{3}{4} b^2 \lVert \mathbf{v} \rVert^2$. In entrambi i casi $\lVert \mathbf{w} \rVert \ge \lVert \mathbf{v} \rVert$, con uguaglianza solo se $|b| = 1$. Per $b = \pm 1$ la disuguaglianza diventa $\lVert \mathbf{w} \rVert^2 \ge |a|(|a| - 1) \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$, quindi l'uguaglianza richiede $|a| \le 1$. Per $|a| = 1$ richiede $2ab\, \mathbf{u} \cdot \mathbf{v} = -\lVert \mathbf{u} \rVert^2$, che è il caso $\mathbf{w} = \pm(\mathbf{v} - \varepsilon\mathbf{u})$. Se $b = 0$, allora $\lVert \mathbf{w} \rVert = |a| \lVert \mathbf{u} \rVert$. Quindi nessun vettore non nullo è più corto di $\mathbf{u}$.
:::

::: example ex:wpg-reduce (Una base ridotta a mano)
Sia $\mathbf{u} = (5, 3)$ e $\mathbf{v} = (8, 5)$. Allora $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2 = 55/34$, quindi $k = 2$ e $\mathbf{v} - 2\mathbf{u} = (-2, -1)$. Questo è più corto di $\mathbf{u}$, quindi si scambiano: $\mathbf{u} = (-2, -1)$, $\mathbf{v} = (5, 3)$. Ora il rapporto è $-13/5$, $k = -3$ e $\mathbf{v} + 3\mathbf{u} = (-1, 0)$. Si scambiano di nuovo: $\mathbf{u} = (-1, 0)$, $\mathbf{v} = (-2, -1)$. Il rapporto è $2$ e $\mathbf{v} - 2\mathbf{u} = (0, -1)$, che non è più corto di $\mathbf{u}$. La base ridotta $(-1, 0)$, $(0, -1)$ mostra che il reticolo è $\mathbb{Z}^2$. Ciò è coerente con $\det(\mathbf{u}, \mathbf{v}) = 25 - 24 = 1$.
:::

Una base ridotta ci dice il gruppo del reticolo. La @fig:wpg-lattices mostra i cinque casi.

::: theorem thm:wpg-five-lattices (I cinque tipi di reticoli piani) {lean="none: the proof is long and is left to a later pass"}
Sia $\mathbf{u}, \mathbf{v}$ una base ridotta di un reticolo piano $\Lambda$. Allora $H(\Lambda)$ è quello della tabella.

| Tipo | Base ridotta | $H(\Lambda)$ |
| --- | --- | --- |
| obliquo | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ e $0 < 2\lvert \mathbf{u} \cdot \mathbf{v} \rvert < \lVert \mathbf{u} \rVert^2$ | $C_2$ |
| rettangolare | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ e $\mathbf{u} \cdot \mathbf{v} = 0$ | $D_2$ |
| rettangolare centrato | $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ e $2\lvert \mathbf{u} \cdot \mathbf{v} \rvert = \lVert \mathbf{u} \rVert^2$, oppure $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ e $0 < 2\lvert \mathbf{u} \cdot \mathbf{v} \rvert < \lVert \mathbf{u} \rVert^2$ | $D_2$ |
| quadrato | $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ e $\mathbf{u} \cdot \mathbf{v} = 0$ | $D_4$ |
| esagonale | $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$ e $2\lvert \mathbf{u} \cdot \mathbf{v} \rvert = \lVert \mathbf{u} \rVert^2$ | $D_6$ |

Nel caso rettangolare $\Lambda$ ha una base di vettori sugli specchi di $H(\Lambda)$. Nel caso rettangolare centrato i vettori di $\Lambda$ sugli specchi generano solo un sottogruppo di indice $2$.
:::

::: proof
Ogni $A$ in $H(\Lambda)$ conserva le lunghezze, quindi permuta i vettori non nulli più corti. Usiamo l'elenco della @prop:wpg-reduced-basis.

Sia $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$. I vettori più corti sono $\pm\mathbf{u}$, quindi ogni $A$ in $H(\Lambda)$ lascia invariante la retta $\mathbb{R}\mathbf{u}$. Allora $A$ è $\pm I$ oppure $\pm\sigma$, dove $\sigma$ è la matrice di riflessione che fissa $\mathbf{u}$. Poiché $\sigma\mathbf{u} = \mathbf{u}$ e
$$\sigma\mathbf{v} = \frac{2\,\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert^2}\, \mathbf{u} - \mathbf{v},$$
$\sigma$ appartiene a $H(\Lambda)$ esattamente quando $2\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$ è un intero, cioè $0$ oppure $\pm 1$. Questo dà $C_2$ nel caso obliquo e $D_2$ negli altri due casi. Gli specchi sono $\mathbb{R}\mathbf{u}$ e la retta perpendicolare a esso. Se $\mathbf{u} \cdot \mathbf{v} = 0$, allora $\mathbf{u}$ e $\mathbf{v}$ stanno su tali rette. Se $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$, allora $a\mathbf{u} + b\mathbf{v}$ è perpendicolare a $\mathbf{u}$ solo se $a + \varepsilon b/2 = 0$, quindi $b$ è pari. I vettori sugli specchi appartengono allora a $\mathbb{Z}\mathbf{u} + 2\mathbb{Z}\mathbf{v}$.

Sia $\lVert \mathbf{u} \rVert = \lVert \mathbf{v} \rVert$. Se $2\mathbf{u} \cdot \mathbf{v} = \varepsilon \lVert \mathbf{u} \rVert^2$, i vettori di norma minima sono $\pm\mathbf{u}$, $\pm\mathbf{v}$ e $\pm(\mathbf{v} - \varepsilon\mathbf{u})$: sei vettori con angoli di $60^\circ$, i vertici di un esagono regolare. Ogni elemento di $H(\Lambda)$ è una simmetria dell'esagono, quindi $H(\Lambda) \subseteq D_6$. Ogni simmetria dell'esagono manda $\mathbf{u}$ e $\mathbf{v}$ in vertici, che stanno in $\Lambda$, quindi $H(\Lambda) = D_6$. Se $\mathbf{u} \cdot \mathbf{v} = 0$, i vettori di norma minima $\pm\mathbf{u}$, $\pm\mathbf{v}$ sono i vertici di un quadrato e con lo stesso ragionamento $H(\Lambda) = D_4$. Altrimenti i vettori di norma minima $\pm\mathbf{u}$, $\pm\mathbf{v}$ sono i vertici di un rombo che non è un quadrato. Le sue simmetrie sono $\pm I$ e le riflessioni rispetto alle rette $\mathbb{R}(\mathbf{u} + \mathbf{v})$ e $\mathbb{R}(\mathbf{u} - \mathbf{v})$, ed esse conservano $\Lambda$, quindi $H(\Lambda) = D_2$. Il vettore $a\mathbf{u} + b\mathbf{v}$ sta su queste rette solo se $a = \pm b$, e questi vettori generano $\mathbb{Z}(\mathbf{u} + \mathbf{v}) + \mathbb{Z}(\mathbf{u} - \mathbf{v})$, di indice $2$.
:::

::: figure fig:wpg-lattices {fig=g2-wpg-lattices width=1}
I cinque tipi di reticoli piani. In ogni pannello due frecce indicano una base ridotta, e il parallelogramma tratteggiato è la cella che essa genera.
:::

::: definition def:wpg-lattice-type (Tipo di reticolo) {lean="none: the definition uses the group of the symmetries of a lattice, which this library has not defined yet"}
Un reticolo piano $\Lambda$ è obliquo se $H(\Lambda) = C_2$, quadrato se $H(\Lambda) = D_4$ ed esagonale se $H(\Lambda) = D_6$. Se $H(\Lambda) = D_2$, è rettangolare quando ha una base di vettori sui due specchi di $H(\Lambda)$, e rettangolare centrato quando non ne ha. Questi sono i cinque **tipi di reticolo**.
:::

La definizione usa solo $\Lambda$, e il @thm:wpg-five-lattices determina il tipo a partire da una qualsiasi base ridotta. Il reticolo della scacchiera dell'@ex:wpg-chessboard ha la base ridotta $(1, 1)$, $(1, -1)$, quindi è quadrato. Il reticolo con base $(2, 0)$, $(1, 3)$ è rettangolare centrato: la base è ridotta, $\lVert \mathbf{u} \rVert < \lVert \mathbf{v} \rVert$ e $2\mathbf{u} \cdot \mathbf{v} = 4 = \lVert \mathbf{u} \rVert^2$.

Ora la restrizione principale, la **restrizione cristallografica**. Un pentagono regolare ammette una rotazione di ordine $5$, ma nessun reticolo la ammette.

::: theorem thm:wpg-crystallographic (Restrizione cristallografica) {lean="none: the proof is long and is left to a later pass"}
Se una matrice di rotazione $R_\theta$ manda un reticolo piano $\Lambda$ in sé, allora l'ordine di $R_\theta$ è $1$, $2$, $3$, $4$ oppure $6$.
:::

::: proof
Sia $\mathbf{u}, \mathbf{v}$ una base di $\Lambda$. I vettori $R_\theta\mathbf{u}$ e $R_\theta\mathbf{v}$ appartengono a $\Lambda$, quindi la matrice $M$ dell'applicazione lineare $R_\theta$ nella base $\mathbf{u}, \mathbf{v}$ ha elementi interi. La traccia non dipende dalla base, quindi $\operatorname{tr} M = \operatorname{tr} R_\theta = 2\cos\theta$ è un intero. Allora $2\cos\theta$ vale $-2$, $-1$, $0$, $1$ oppure $2$, e di conseguenza $\theta$ è un multiplo di $2\pi$ oppure uno tra $\pm 2\pi/3$, $\pm\pi/2$, $\pm\pi/3$, $\pi$, a meno di un multiplo di $2\pi$. Gli ordini sono $1$, $3$, $4$, $6$ e $2$.
:::

Una seconda dimostrazione è geometrica. Sia $\mathbf{u}$ un vettore non nullo di $\Lambda$ di norma minima e sia $\rho = R_\theta$ una rotazione che conserva $\Lambda$. Se $0 < \theta < \pi/3$, allora $\rho\mathbf{u} - \mathbf{u}$ è un vettore non nullo di $\Lambda$ di lunghezza $2\sin(\theta/2)\lVert \mathbf{u} \rVert < \lVert \mathbf{u} \rVert$. Quindi nessuna rotazione di angolo minore di $60^\circ$ conserva $\Lambda$, il che esclude gli ordini $n \ge 7$. Per $n = 5$, il vettore $\mathbf{u} + \rho^2\mathbf{u}$ ha lunghezza $2|\cos 72^\circ| \lVert \mathbf{u} \rVert < \lVert \mathbf{u} \rVert$. La @fig:wpg-crystallographic mostra entrambi i casi.

::: figure fig:wpg-crystallographic {fig=g2-wpg-crystallographic width=0.75}
Perché nessun reticolo ammette una rotazione di ordine $5$ o $8$. Qui $\mathbf{u}$ è un vettore di norma minima del reticolo. (a) Se la rotazione $\rho$ di $72^\circ$ conservasse il reticolo, allora $\mathbf{u} + \rho^2\mathbf{u}$ sarebbe un vettore più corto di esso. (b) Se la rotazione di $45^\circ$ lo conservasse, allora $\rho\mathbf{u} - \mathbf{u}$ sarebbe un vettore più corto di esso.
:::

::: pitfall pit:wpg-unreduced-basis
Leggi il tipo di un reticolo solo da una base ridotta. La base $(1, 0)$, $(1, 1)$ forma un angolo di $45^\circ$ e ha due lunghezze diverse, quindi sembra dare un reticolo obliquo. Però genera $\mathbb{Z}^2$, che è quadrato. Il teorema non dice nulla su una base che non è ridotta.
:::

::: check chk:wpg-lattices
1. La base $(3, 0)$, $(1, 2)$ è ridotta? Qual è il tipo del reticolo che genera?
2. Qual è l'area del reticolo con base $(2, 1)$, $(1, 3)$?
3. Una rotazione di $90^\circ$ può conservare un reticolo esagonale?
:::
