---
title: Il bordo
source: content/G17-geometric-group-theory/04-hyperbolic-groups/07-hypg-boundary.md
source_hash: "07590928"
translator: agent
reviewed_by: ""
---

Nel modello del disco ogni raggio da $0$ termina in un punto della circonferenza unitaria, che non fa parte di $\mathbb{H}^2$. Ogni spazio iperbolico ha un bordo di questo tipo. In questa sezione $X$ è uno spazio $\delta$-iperbolico proprio, per esempio il grafo di Cayley di un gruppo iperbolico.

Due raggi geodetici $c, c'$ in $X$ sono equivalenti se le distanze $d(c(t), c'(t))$, $t \geq 0$, sono limitate.

::: definition def:hypg-boundary (Bordo)
Il **bordo di Gromov** $\partial X$ è l'insieme delle classi di equivalenza dei raggi geodetici in $X$. Per un gruppo iperbolico $G$, $\partial G$ è il bordo del suo grafo di Cayley.
:::

::: lemma lem:hypg-rays (Raggi e classi)
1. Siano $c, c'$ raggi e supponi che $c(t)$ sia entro $K$ dall'immagine di $c'$ per ogni $t \geq 0$. Allora $d(c(t), c'(t)) \leq 2K + d(c(0), c'(0))$ per ogni $t$, quindi $c$ e $c'$ sono equivalenti.
2. Sia $c$ un raggio e $o \in X$. Esiste un raggio da $o$ equivalente a $c$, con ogni suo punto entro $\delta + d(o, c(0)) + 1$ da $c$.
3. Se $c$ e $c'$ sono equivalenti e $c(0) = c'(0)$, allora $d(c(t), c'(t)) \leq 4\delta$ per ogni $t$.
:::

::: proof
1. Sia $d(c(t), c'(s)) \leq K$. Allora $|s - t| \leq K + d(c(0), c'(0))$ e $d(c(t), c'(t)) \leq K + |s - t|$.

2. Sia $c_n$ una geodetica da $o$ a $c(n)$. Nel triangolo $o, c(0), c(n)$ ogni punto di $c_n$ è entro $\delta + d(o, c(0))$ da $c$. Per il @lem:hypg-limit una sottosuccessione delle $c_n$ converge a un raggio da $o$. Ora usa la parte 1.

3. Con $o = c(0)$ si ha $(c(n) \mid c'(n))_o = n - \frac12 d(c(n), c'(n)) \to \infty$. Usa la parte 2 del @lem:hypg-product.
:::

## La topologia

Fissa un punto $o \in X$. Sia $\mathcal{R}_o$ l'insieme di tutti i raggi da $o$ con la metrica $\sum_{n \geq 1} 2^{-n} \min\bigl( 1, \max_{t \leq n} d(c(t), c'(t)) \bigr)$. La sua convergenza è la convergenza uniforme sugli insiemi compatti e, per il @lem:hypg-limit, è compatto. Per la parte 2 del lemma precedente l'applicazione $\pi \colon \mathcal{R}_o \to \partial X$ verso le classi è suriettiva. Dotiamo $\partial X$ della topologia quoziente.

::: proposition prop:hypg-boundary-compact (Il bordo è compatto e metrizzabile)
1. Con questa topologia $\partial X$ è compatto e metrizzabile.
2. Siano $c_n$ e $c$ raggi da $o$ nelle classi $\xi_n$ e $\xi$. Allora $\xi_n \to \xi$ esattamente quando esiste un numero $K$ tale che per ogni $t \geq 0$ si ha $d(c_n(t), c(t)) \leq K$ per ogni $n$ sufficientemente grande.
:::

::: proof
1. Poiché è immagine di uno spazio compatto, $\partial X$ è compatto. Per la parte 3 del @lem:hypg-rays l'insieme $E$ di tutte le coppie di raggi equivalenti in $\mathcal{R}_o \times \mathcal{R}_o$ è dato da $d(c(t), c'(t)) \leq 4\delta$ per ogni $t$. Quindi $E$ è chiuso e compatto.

L'applicazione $\pi$ è chiusa. Se $F \subseteq \mathcal{R}_o$ è chiuso, allora $\pi^{-1}(\pi(F))$ è la proiezione dell'insieme compatto $E \cap (F \times \mathcal{R}_o)$, quindi è chiuso. Quindi per ogni aperto $U \subseteq \mathcal{R}_o$ l'insieme $U^* = \{ \xi : \pi^{-1}(\xi) \subseteq U \}$ è aperto, poiché il suo complementare è $\pi(\mathcal{R}_o \setminus U)$.

Due classi diverse sono insiemi compatti disgiunti in $\mathcal{R}_o$, quindi hanno intorni aperti disgiunti $U_1$ e $U_2$, e $U_1^*$ e $U_2^*$ separano i due punti di $\partial X$. Quindi $\partial X$ è uno spazio compatto di Hausdorff, quindi regolare. Sia $\mathcal{B}$ una base numerabile di $\mathcal{R}_o$. Gli insiemi $U^*$ con $U$ unione finita di elementi di $\mathcal{B}$ formano una base numerabile di $\partial X$. Per vederlo, sia $W$ un intorno aperto di $\xi$. Un numero finito di elementi di $\mathcal{B}$ contenuti in $\pi^{-1}(W)$ ricopre il compatto $\pi^{-1}(\xi)$. Per la loro unione $U$ si ha $\xi \in U^* \subseteq W$. Per il @thm:metz-urysohn, $\partial X$ è metrizzabile.

2. Supponi $\xi_n \to \xi$ e che la condizione non valga per $K = 4\delta + 1$. Allora esistono un $t$ e una sottosuccessione con $d(c_n(t), c(t)) > 4\delta + 1$, e una parte di essa converge a un raggio $c'$. Per la continuità di $\pi$ la classe di $c'$ è $\xi$, ma $d(c'(t), c(t)) \geq 4\delta + 1$. Questo contraddice il @lem:hypg-rays. Ora supponi che la condizione valga. Ogni sottosuccessione delle $c_n$ ha una parte che converge a un raggio $c'$. Allora $d(c'(t), c(t)) \leq K$ per ogni $t$, quindi $c'$ sta nella classe $\xi$, e $\xi_n \to \xi$ lungo questa parte. Quindi $\xi_n \to \xi$.
:::

::: theorem thm:hypg-boundary-map (Quasi-isometrie e bordo)
Sia $f \colon X \to Y$ una quasi-isometria tra spazi geodetici iperbolici propri. Per ogni raggio $c$ in $X$ esiste un raggio in $Y$ a distanza limitata da $f \circ c$, e la sua classe dipende solo dalla classe di $c$. L'applicazione $\partial f \colon \partial X \to \partial Y$ così ottenuta è un omeomorfismo, per ogni scelta dei punti base in $X$ e $Y$. In particolare la topologia di $\partial X$ non dipende da $o$.
:::

::: proof
Siano $o \in X$ e $o' \in Y$ i punti base. Per un raggio $c$ da $o$ l'applicazione $f \circ c$ è una quasi-geodetica. Per il @cor:hypg-rays esiste un raggio da $f(o)$ vicino ad essa, e per il @lem:hypg-rays uno da $o'$. Quindi esistono una costante $K_1$, non dipendente da $c$, e un raggio $c^f$ da $o'$ tali che ogni punto di $c^f$ è entro $K_1$ da un punto di $f \circ c$, e viceversa. Se $c_1$ e $c_2$ sono equivalenti, allora $f \circ c_1$ e $f \circ c_2$ sono a distanza limitata, quindi $c_1^f$ e $c_2^f$ sono equivalenti per la parte 1 del @lem:hypg-rays. Quindi $\partial f$ è ben definita e non dipende dalla scelta di $c^f$.

*Continuità.* Sia $\xi_n \to \xi$ con raggi $c_n, c$ da $o$, e sia $K$ come nella @prop:hypg-boundary-compact. Sia $s \geq 0$. Allora $c^f(s)$ è entro $K_1$ da qualche $f(c(t))$. Per ogni $n$ sufficientemente grande questo punto è entro $LK + C$ da $f(c_n(t))$, che è entro $K_1$ da qualche $c^f_n(s')$. Quindi $d(c^f(s), c^f_n(s')) \leq K_2 = 2K_1 + LK + C$. Tutti e due i raggi partono da $o'$, quindi $|s - s'| \leq K_2$ e $d(c^f(s), c_n^f(s)) \leq 2K_2$. Per la stessa proposizione $\partial f(\xi_n) \to \partial f(\xi)$.

*L'inversa.* Per definizione $\partial(f' \circ f) = \partial f' \circ \partial f$, e $\partial f$ è l'identità se $f \colon X \to X$ è a distanza limitata dall'identità. Quindi una quasi-inversa di $f$ dà un'inversa continua di $\partial f$. Per $f = \mathrm{id}_X$ con due punti base si ottiene l'ultima affermazione.
:::

Quindi $\partial G$ non dipende dall'insieme finito di generatori, e gruppi iperbolici quasi-isometrici hanno bordi omeomorfi. Per moltiplicazione a sinistra $G$ agisce su $\partial G$ mediante omeomorfismi.

## Due bordi

::: example ex:hypg-boundaries (La circonferenza e l'insieme di Cantor)
1. *Il piano iperbolico.* Nel modello del disco i raggi geodetici da $0$ sono i raggi del disco. Due raggi con angolo $\gamma \neq 0$ soddisfano $\cosh d(c(t), c'(t)) = 1 + \sinh^2 t \, (1 - \cos\gamma)$ per l'@eq:qiso-cosine, che non è limitato. Quindi la direzione dà una biiezione dalla circonferenza $S^1$ a $\partial\mathbb{H}^2$. È continua, quindi è un omeomorfismo (@thm:tcpt-homeomorphism). Per il @thm:qiso-octagon, $\partial\pi_1(M_g) \cong S^1$ per $g \geq 2$.
2. *Gruppi liberi.* Sia $F_n$ libero di rango $n \geq 2$. I raggi da $1$ nell'albero sono le parole ridotte infinite, e parole diverse non sono equivalenti, per la parte 3 del @lem:hypg-rays con $\delta = 0$. Due parole sono vicine se hanno un lungo inizio comune. Per $n = 2$ codifichiamo le quattro lettere iniziali possibili come $00, 01, 10, 11$, e le tre lettere successive possibili come $0, 10, 11$. Ogni successione in $\{0, 1\}^{\mathbb{N}}$ si può decodificare in un unico modo. Questa è una biiezione continua tra spazi compatti di Hausdorff, quindi $\partial F_2 \cong \{0, 1\}^{\mathbb{N}}$, che è l'insieme di Cantor (@thm:tych-cantor-cube, @fig:hypg-boundary). Per $n > 2$ usa i codici $0, 10, 110, \dots, 1 \cdots 10, 1 \cdots 11$ in numero giusto.
:::

::: figure fig:hypg-boundary {fig=g17-hypg-boundary width=1.0}
(a) L'albero di Cayley di $F_2$. Un raggio da $1$ termina in un punto del bordo. (b) Le parti del bordo per le parole con $1$, $2$, $3$ e $4$ lettere, disegnate come intervalli. I punti che restano per ogni numero di lettere formano un insieme di Cantor.
:::

::: corollary cor:hypg-surface-not-free (I gruppi di superficie non sono virtualmente liberi)
Per $g \geq 2$ il gruppo $\pi_1(M_g)$ non ha un sottogruppo libero di indice finito.
:::

::: proof
Sia $F$ un sottogruppo così. È finitamente generato e quasi-isometrico a $\pi_1(M_g)$ (@prop:qiso-first), quindi ha un rango finito $n$, e $\partial F$ è omeomorfo a una circonferenza. Ma $\partial F$ non ha punti per $n = 0$ e ha due punti per $n = 1$, ed è un insieme di Cantor per $n \geq 2$, che non è connesso.
:::

::: check chk:hypg-boundary
1. Qual è il bordo di uno spazio limitato, e di $\mathbb{Z} \times \mathbb{Z}/2$?
2. In $\mathbb{R}^2$ prendi i raggi da $0$ modulo la distanza limitata. Che cosa è questo insieme? La spirale della @prop:qiso-spiral è una quasi-geodetica. Quale enunciato del @cor:hypg-rays non vale per lei?
3. A che distanza sono le parole infinite $ababab\cdots$ e $abbbbb\cdots$ al tempo $t$?
:::
