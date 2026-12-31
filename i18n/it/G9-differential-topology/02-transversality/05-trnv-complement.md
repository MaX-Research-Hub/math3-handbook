---
title: La posizione generale in azione
source: content/G9-differential-topology/02-transversality/05-trnv-complement.md
source_hash: "307580e7"
translator: agent
reviewed_by: ""
---

Una curva nello spazio può avvolgersi attorno a un filo, ma non attorno a un muro. Una lamina tesa su un laccio può evitare un punto, ma non un filo. Questa sezione dimostra questi fatti per le sottovarietà. Poi elimina i punti doppi di una superficie quando c'è abbastanza spazio.

## Complementi

::: proposition prop:trnv-complement (Complementi di sottovarietà) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $M$ una varietà connessa senza bordo, sia $Z \subseteq M$ una sottovarietà di codimensione $k$ che è un insieme chiuso, e sia $x_0 \in M \setminus Z$. La sottovarietà $Z$ può avere infinite componenti.

1. Se $k \geq 2$, allora $M \setminus Z$ è connessa e l'inclusione induce un omomorfismo suriettivo $\pi_1(M \setminus Z, x_0) \to \pi_1(M, x_0)$.
2. Se $k \geq 3$, allora questo omomorfismo è un isomorfismo.
:::

::: proof
*Cammini.* Sia $k \geq 2$ e sia $a \colon [0, 1] \to M$ un cammino tra due punti di $M \setminus Z$. Il cammino $a_1(t) = a(h(3t - 1))$ è omotopo per cammini a $a$ ed è costante vicino a $0$ e vicino a $1$, quindi lì è liscio. Per il @thm:trnv-whitney-approximation con $A = \{0, 1\}$ esiste un cammino liscio $a_2$, omotopo per cammini a $a_1$. Nei punti di $C = \{0, 1\}$ sia l'applicazione $a_2$ sia la sua restrizione al bordo evitano $Z$. Quindi il @thm:trnv-extension dà un cammino $a_3 \pitchfork Z$, omotopo per cammini a $a_2$. Poiché $1 < k$, il cammino $a_3$ evita $Z$.

Una varietà connessa è connessa per archi. Quindi due punti qualsiasi di $M \setminus Z$ sono uniti da un cammino in $M$, e poi da uno in $M \setminus Z$. Per un laccio in $x_0$ il risultato afferma che la sua classe viene da $\pi_1(M \setminus Z, x_0)$. Questo dimostra l'enunciato 1.

*Dischi.* Sia $k \geq 3$ e sia $a$ un laccio in $M \setminus Z$ con base $x_0$ che è banale in $\pi_1(M, x_0)$. Per il primo passo, usato nella varietà $M \setminus Z$, possiamo supporre che $a$ sia liscia e costante vicino a $0$ e $1$. Allora $\varphi(e^{2\pi i t}) = a(t)$ è un'applicazione liscia $\varphi \colon S^1 \to M \setminus Z$. Poiché $a$ è banale, $\varphi$ si prolunga a un'applicazione continua $u \colon D^2 \to M$ (@prop:htpy-nullhomotopic-extends). L'applicazione
$$ u_1(x) = \begin{cases} u(2x) & \text{se } |x| \leq 1/2, \\ \varphi(x/|x|) & \text{se } |x| \geq 1/2 \end{cases} $$
è continua su $D^2$ e liscia per $|x| > 1/2$. Per il @thm:trnv-whitney-approximation con $A = \{ |x| \geq 3/4 \}$ esiste un'applicazione liscia $u_2 \colon D^2 \to M$ che coincide con $\varphi$ su $S^1$. Su $C = S^1$ sia $u_2$ sia $\partial u_2$ evitano $Z$. Quindi il @thm:trnv-extension dà $u_3 \pitchfork Z$ con $u_3 = \varphi$ su $S^1$. Poiché $2 < k$, l'applicazione $u_3$ evita $Z$. Quindi $\varphi$ si prolunga a un'applicazione $D^2 \to M \setminus Z$. Il laccio $a$ è l'immagine con $u_3$ del laccio $t \mapsto e^{2\pi i t}$ in $D^2$, che è banale. Quindi $a$ è banale in $\pi_1(M \setminus Z, x_0)$.
:::

Le due condizioni non si possono migliorare. Una sfera $S^{n-1}$ in $\mathbb{R}^n$ ha codimensione $1$ e disconnette lo spazio. Per l'enunciato 2, sia $Z$ una circonferenza in $S^3 = \mathbb{R}^3 \cup \{\infty\}$, che ha codimensione $2$. In $\mathbb{R}^3$ il suo complemento ha gruppo $\mathbb{Z}$ (@prop:svk-circle-complement). Questo spazio è $S^3 \setminus Z$ privato del punto $\infty$. Un punto ha codimensione $3$, quindi per l'enunciato 2 il gruppo di $S^3 \setminus Z$ è anch'esso $\mathbb{Z}$. Ma $\pi_1(S^3)$ è banale (@prop:fgrp-sphere).

## Punti doppi delle curve

Sia $f \colon S^1 \to \mathbb{R}^n$ liscia. Un punto doppio è una coppia $x \neq y$ con $f(x) = f(y)$. Modifica $f$ con una piccola applicazione lineare $L \colon \mathbb{R}^2 \to \mathbb{R}^n$ ottenendo $f_L(x) = f(x) + Lx$, per $x \in S^1 \subset \mathbb{R}^2$. Sulle coppie $(x, y)$ con $x \neq y$, che formano una varietà di dimensione $2$, considera $d(x, y, L) = f(x) - f(y) + L(x - y)$. Per $x \neq y$ fissati l'applicazione $L \mapsto L(x - y)$ è suriettiva su $\mathbb{R}^n$. Quindi $d$ è una submersione e per la @prop:pou-parametric l'applicazione $d(\cdot, \cdot, L)$ ha $\mathbf{0}$ come valore regolare per quasi ogni $L$. Per $n \geq 3$ questo significa che evita $\mathbf{0}$, poiché $2 < n$. Quindi $f_L$ è iniettiva e due archi in $\mathbb{R}^3$ che si incontrano possono essere separati con una piccola modifica, come nella @fig:trnv-double-point. Per $n = 2$ i punti doppi sono coppie isolate e una piccola modifica non li elimina. Per esempio, la figura a otto $(\sin t, \sin 2t)$ passa per $\mathbf{0}$ in $t = 0$ e in $t = \pi$, con velocità $(1, 2)$ e $(-1, 2)$. Quindi $(x, y) \mapsto f(x) - f(y)$ ha derivata invertibile in quei punti. Per il teorema della funzione implicita $f_L$ ha un punto doppio lì vicino per ogni $L$ piccola.

::: figure fig:trnv-double-point {fig=g9-trnv-double-point width=0.95}
Due figure in $\mathbb{R}^3$. (a) Due fogli di una superficie si incontrano lungo una curva. Una piccola modifica sposta la curva ma non la elimina, poiché $2 + 2 > 3$. (b) Due archi di una curva si incontrano in un punto. Una piccola modifica di un arco, disegnato tratteggiato, li separa, poiché $1 + 1 < 3$.
:::

Le coppie di punti di una varietà di dimensione $s$ hanno dimensione $2s$. Per le superfici in $\mathbb{R}^3$ i punti doppi formano curve, e in dimensione $4$ sono isolati. Dalla dimensione $5$ in poi spariscono.

## Le superfici diventano embedding

::: proposition prop:trnv-discs (Superfici in dimensione 5 o più) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $S$ una superficie compatta, con o senza bordo, sia $N$ una varietà senza bordo di dimensione $n \geq 5$ e sia $f \colon S \to N$ continua. Supponi che $f$ sia un'immersione liscia e iniettiva su un intorno aperto $V$ di $\partial S$. Sia $\delta > 0$. Allora $f$ è omotopa a un embedding liscio $g$ con un'omotopia che è costante su un intorno di $\partial S$ e resta entro $\delta$ da $f$.

Siano inoltre $Z_1, \dots, Z_r$ sottovarietà di $N$ di codimensione almeno $3$, e supponi che $f(V \setminus \partial S)$ le eviti. Allora possiamo scegliere $g$ tale che anche $g(S \setminus \partial S)$ le eviti.
:::

Il Capitolo 9 ha bisogno della seconda parte. Lì $S$ è un disco il cui bordo sta su sottovarietà date, e il resto del disco deve stare lontano da esse.

::: proof
*Piano.* Spingiamo $f$ con una famiglia che può muovere due punti diversi in modo indipendente e ruotare il piano tangente in ogni punto. I versori tangenti di $S$ formano un insieme di dimensione $3$, e le coppie di punti una di dimensione $4$. Tutti e due i numeri sono minori di $5$.

*Preparazione.* Per il @thm:trnv-whitney-approximation, prendendo come insieme $A$ un intorno chiuso di $\partial S$ in $V$ e con $\delta/2$, una prima omotopia rende $f$ liscia. Restringiamo $V$ in modo che lì $f$ non cambi. Sia $\gamma \colon S \to [0, 1]$ liscia, $0$ su un intorno di $\partial S$ e $1$ su $S \setminus V$. Sia $j \colon S \to \mathbb{R}^q$ un'immersione iniettiva. L'applicazione dell'@eq:pou-compact-embedding funziona anche per una superficie con bordo. I parametri sono le applicazioni affini $\sigma(\mathbf{u}) = \mathbf{a} + L\mathbf{u}$ da $\mathbb{R}^q$ a $\mathbb{R}^K$ con $|\sigma(j(x))| < 1$ su $S$. Formano un aperto $\Pi$ di uno spazio vettoriale. Con $\rho$ e $\eta$ come nell'@eq:trnv-family, per la nuova $f$ e $\delta/2$, sia
$$ f_\sigma(x) = \rho\bigl( f(x) + \eta(x) \gamma(x)^2 \sigma(j(x)) \bigr) . $$ {#eq:trnv-affine-family}
Sia $S' = \{ x \in S : \gamma(x) > 0 \}$, un insieme aperto senza punti di bordo. Per $x \notin S'$ si ha $x \in V$, $f_\sigma(x) = f(x)$ e $d(f_\sigma)_x = df_x$, poiché $\gamma^2$ ha derivata $0$ in $x$.

*Immersione.* Sia $T$ la varietà delle coppie $(x, v)$ con $x \in S'$, $v \in T_xS$ e $|v| = 1$, rispetto alla lunghezza di $dj_x(v)$. La sua dimensione è $3$. Considera l'applicazione $T \times \Pi \to TN$ che manda $(x, v, \sigma)$ in $d(f_\sigma)_x(v)$. Supponi che questo vettore sia $0$ in un certo $(x, v, \sigma)$ e sia $y = f_\sigma(x)$. Modifica $\sigma$ con un'applicazione affine $\tau$ tale che $\tau(j(x)) = \mathbf{0}$ e parte lineare $\Lambda$. Allora $f_\sigma(x)$ non cambia e il punto in cui prendiamo $d\rho$ resta lo stesso. Il termine con la derivata di $\eta \gamma^2$ ha fattore $\tau(j(x)) = \mathbf{0}$. Quindi $d(f_\sigma)_x(v)$ cambia di $\eta(x) \gamma(x)^2 \, d\rho( \Lambda \, dj_x(v) )$. Poiché $dj_x(v) \neq \mathbf{0}$ e $d\rho$ è suriettiva su $T_yN$, queste variazioni riempiono $T_yN$. Quindi l'immagine del differenziale contiene tutti i vettori lungo la fibra $T_yN$ di $TN$. Insieme allo spazio tangente della sezione nulla generano lo spazio tangente di $TN$. Quindi l'applicazione è trasversale alla sezione nulla, la cui codimensione in $TN$ è $n$. Per la @prop:pou-parametric, per quasi ogni $\sigma$ l'applicazione $T \to TN$ è trasversale alla sezione nulla. Poiché $3 < n$, la evita. Quindi $f_\sigma$ è un'immersione su $S'$, e sul resto di $S$ lo è poiché $f$ lo è.

*Iniettività.* Sia $Q$ l'insieme delle coppie $(x, y)$ di punti distinti di $S$ con $x \in S'$. La sua parte $Q_1$ con $y \notin \partial S$ è una varietà di dimensione $4$, e la sua parte $Q_2$ con $y \in \partial S$ è una varietà di dimensione $3$. Mostriamo che $(x, y, \sigma) \mapsto (f_\sigma(x), f_\sigma(y))$ è trasversale alla diagonale $\Delta$ di $N \times N$ su $Q_1 \times \Pi$ e su $Q_2 \times \Pi$. Sia $f_\sigma(x) = f_\sigma(y) = w$. Poiché $j(x) \neq j(y)$, esiste un'applicazione affine $\tau$ con $\tau(j(y)) = \mathbf{0}$ e un valore qualsiasi prefissato in $j(x)$. Una modifica di $\sigma$ con queste applicazioni tiene $f_\sigma(y)$ fisso e muove $f_\sigma(x)$ in ogni direzione di $T_wN$. Quindi l'immagine del differenziale contiene $T_wN \times \{\mathbf{0}\}$, che genera $T_wN \times T_wN$ insieme a $T\Delta$. La codimensione di $\Delta$ è $n > 4$. Quindi per quasi ogni $\sigma$ non esiste alcuna coppia in $Q$ con $f_\sigma(x) = f_\sigma(y)$. Per due punti esterni a $S'$ si ha $f_\sigma = f$ e tutti e due i punti sono in $V$, dove $f$ è iniettiva.

*Fine.* Su $S' \times \Pi$ l'applicazione $(x, \sigma) \mapsto f_\sigma(x)$ è una submersione. Quindi per quasi ogni $\sigma$ è trasversale a ogni $Z_i$ su $S'$, ed evita $Z_i$ poiché $2 < 3$. I punti di $S \setminus S'$ che non stanno su $\partial S$ stanno in $V \setminus \partial S$, e lì $f$ evita $Z_i$. Scegli un $\sigma$ buono per tutte le condizioni e poni $g = f_\sigma$. Poiché $S$ è compatta, l'immersione iniettiva $g$ è un omeomorfismo sulla sua immagine, quindi è un embedding. G4 afferma questo per le varietà senza bordo (@thm:sie-proper-embedding) e la dimostrazione qui è la stessa. L'omotopia è prima quella della preparazione e poi $f_{h(t)\sigma}$. Ogni parte sposta i punti di meno di $\delta/2$.
:::

La dimostrazione funziona per una $S$ compatta di dimensione qualsiasi $s$ se $n \geq 2s + 1$ e la codimensione di ogni $Z_i$ è maggiore di $s$. Per $n = 4$ dà comunque un'immersione di una superficie con punti doppi isolati, e poi si ferma. Il Capitolo 9 elimina i punti doppi a coppie, con ipotesi forti.

::: check chk:trnv-complement
1. Sia $L$ una retta in $\mathbb{R}^n$. Per quali $n$ è $\mathbb{R}^n \setminus L$ connesso? Per quali $n$ è semplicemente connesso?
2. Dove la dimostrazione della @prop:trnv-complement usa che $Z$ è chiuso?
3. Nella dimostrazione della @prop:trnv-discs, perché le traslazioni $\sigma = \mathbf{a}$ non bastano a separare due punti?
:::
