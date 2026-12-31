---
title: Trasformazioni di rivestimento e azioni di gruppi
source: content/G5-algebraic-topology/04-covering-spaces/04-covr-deck.md
source_hash: "5beb9aa2"
translator: agent
reviewed_by: ""
---

Questa sezione studia le simmetrie di un rivestimento, come le traslazioni di $\mathbb{R}$ su $S^1$. Poi mostra che un gruppo che agisce bene su uno spazio semplicemente connesso è il gruppo fondamentale dello spazio delle orbite.

## Il gruppo di rivestimento

In questa sezione $p \colon \tilde{X} \to X$ è un rivestimento, $X$ è connesso per archi e localmente connesso per archi, e $\tilde{X}$ è connesso per archi. Fissiamo $x_0 \in X$ e $\tilde{x}_0 \in p^{-1}(x_0)$, e scriviamo $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$.

::: definition def:covr-deck (Trasformazione di rivestimento)
Una **trasformazione di rivestimento** di $p$ è un omeomorfismo $\varphi \colon \tilde{X} \to \tilde{X}$ tale che $p \circ \varphi = p$. Le trasformazioni di rivestimento formano un gruppo rispetto alla composizione, il gruppo di rivestimento $\operatorname{Deck}(\tilde{X})$.
:::

Una trasformazione di rivestimento è un sollevamento di $p$ attraverso $p$. Quindi per la @prop:covr-unique-lift, una trasformazione di rivestimento è determinata dall'immagine di un punto, e solo l'identità ha un punto fisso. Se $\tilde{f}$ solleva $f$, allora anche $\varphi \circ \tilde{f}$ lo solleva, quindi in termini dell'azione @eq:covr-fiber-action,
$$ \varphi(\tilde{x} \cdot [f]) = \varphi(\tilde{x}) \cdot [f] \quad \text{per } \tilde{x} \in p^{-1}(x_0), \ [f] \in \pi_1(X, x_0) . $$ {#eq:covr-deck-commutes}

::: example ex:covr-deck-examples (Gruppi di rivestimento)
Per la retta sulla circonferenza, le traslazioni $x \mapsto x + n$ sono trasformazioni di rivestimento. Ogni trasformazione di rivestimento manda $0$ in un intero $n$, quindi è la traslazione di $n$, e $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$. Per $z \mapsto z^n$ il gruppo di rivestimento è il gruppo delle rotazioni $z \mapsto \zeta z$ con $\zeta^n = 1$, un gruppo ciclico di ordine $n$. Per il piano sul toro è il gruppo $\mathbb{Z}^2$ delle traslazioni intere, e per $S^n \to \mathbb{R}P^n$ è $\{ \mathrm{id}, -\mathrm{id} \}$. Per l'albero sulla figura a otto, ogni $g \in F_2$ dà una trasformazione di rivestimento. Manda il lato da $w$ a $w a$ nel lato da $g w$ a $g w a$, e analogamente per $b$, e il gruppo di rivestimento è $F_2$.
:::

In ognuno di questi esempi il gruppo di rivestimento agisce transitivamente su ogni fibra. Non succede sempre.

::: definition def:covr-normal (Rivestimento normale)
Il rivestimento $\tilde{X}$ è un **rivestimento normale** di $X$ quando $\operatorname{Deck}(\tilde{X})$ agisce transitivamente su ogni fibra di $p$.
:::

Alcuni testi dicono «rivestimento regolare». Poiché le trasformazioni di rivestimento mandano sollevamenti di cammini in sollevamenti di cammini, basta che il gruppo di rivestimento agisca transitivamente su una fibra. Richiamiamo da A3 il normalizzatore $N(H) = \{ g : g H g^{-1} = H \}$ di un sottogruppo $H$ (@def:act-centralizer). È il più grande sottogruppo di $\pi_1(X, x_0)$ in cui $H$ è normale.

::: theorem thm:covr-deck-group (Il gruppo di rivestimento) {lean="none: Mathlib has the deck group, but not its description by the normalizer"}
Sia $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ come sopra, con $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$, e sia $N(H)$ il normalizzatore di $H$ in $\pi_1(X, x_0)$.

1. Il rivestimento è normale se e solo se $H$ è un sottogruppo normale di $\pi_1(X, x_0)$.
2. Per $[g] \in N(H)$, sia $\varphi_g$ la trasformazione di rivestimento tale che $\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$. L'applicazione $[g] \mapsto \varphi_g$ è un omomorfismo suriettivo $N(H) \to \operatorname{Deck}(\tilde{X})$ con nucleo $H$. Quindi
$$ \operatorname{Deck}(\tilde{X}) \cong N(H) / H . $$ {#eq:covr-deck-group}

Se $\tilde{X}$ è normale, allora $\operatorname{Deck}(\tilde{X}) \cong \pi_1(X, x_0) / H$. Se $\tilde{X}$ è semplicemente connesso, allora $\operatorname{Deck}(\tilde{X}) \cong \pi_1(X, x_0)$.
:::

::: proof
Ogni punto della fibra sopra $x_0$ è della forma $\tilde{x}_1 = \tilde{x}_0 \cdot [g]$ per un opportuno laccio $g$, come nella dimostrazione della @prop:covr-sheets. Una trasformazione di rivestimento con $\tilde{x}_0 \mapsto \tilde{x}_1$ è un isomorfismo del rivestimento con se stesso che porta il punto base $\tilde{x}_0$ in $\tilde{x}_1$. Per la @prop:covr-isomorphic esiste se e solo se $p_* \pi_1(\tilde{X}, \tilde{x}_1) = H$. Per il @lem:covr-conjugate questo significa $[g]^{-1} H [g] = H$, cioè $[g] \in N(H)$. Quindi $\varphi_g$ esiste esattamente per $[g] \in N(H)$ ed è unico.

1. Il rivestimento è normale esattamente quando $\varphi_g$ esiste per ogni $[g]$, cioè quando $N(H) = \pi_1(X, x_0)$. Questo significa che $H$ è normale.

2. Per $[g], [h] \in N(H)$, per l'@eq:covr-deck-commutes,
$$ \varphi_g \varphi_h (\tilde{x}_0) = \varphi_g(\tilde{x}_0 \cdot [h]) = \varphi_g(\tilde{x}_0) \cdot [h] = \tilde{x}_0 \cdot [g] [h] . $$
Quindi $\varphi_g \varphi_h$ e $\varphi_{gh}$ coincidono in $\tilde{x}_0$, e quindi sono uguali. L'applicazione è suriettiva: una trasformazione di rivestimento $\varphi$ manda $\tilde{x}_0$ in un elemento $\tilde{x}_0 \cdot [g]$, e allora $[g] \in N(H)$ e $\varphi = \varphi_g$. Il suo nucleo è l'insieme dei $[g]$ con $\tilde{x}_0 \cdot [g] = \tilde{x}_0$, che è $H$ per la @prop:covr-injective. L'isomorfismo @eq:covr-deck-group segue dal primo teorema di isomorfismo (@thm:hom-first-isomorphism). Se $H$ è normale, allora $N(H)$ è tutto il gruppo, e se $\tilde{X}$ è semplicemente connesso, allora $H$ è banale.
:::

Il gruppo fondamentale agisce sulla fibra a destra, e il gruppo di rivestimento agisce a sinistra. L'isomorfismo del teorema trasforma un'azione nell'altra: $\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$.

## Azioni di tipo rivestimento

Ora partiamo da un gruppo $G$ che agisce su uno spazio $Y$ con omeomorfismi (@def:act-action), con l'applicazione quoziente $q \colon Y \to Y / G$ della @def:spq-orbit-space.

::: definition def:covr-action (Azione di tipo rivestimento)
Supponi che un gruppo $G$ agisca su uno spazio $Y$ con omeomorfismi. L'azione è un'**azione di tipo rivestimento** quando ogni punto $y \in Y$ ha un intorno aperto $V$ tale che gli insiemi $g V$, con $g \in G$, sono a due a due disgiunti.
:::

Poiché $g V \cap h V = g (V \cap g^{-1} h V)$, basta che $V \cap g V$ sia vuoto per ogni $g \ne 1$. Un'azione di tipo rivestimento è libera: $g y = y$ implica $g = 1$. Alcuni testi dicono «azione propriamente discontinua», ma questo nome ha altri significati.

::: lemma lem:covr-finite-free (Azioni libere di gruppi finiti) {lean="none: this library has not stated it yet"}
Un'azione libera di un gruppo finito $G$ su uno spazio di Hausdorff $Y$ è un'azione di tipo rivestimento.
:::

::: proof
Sia $y \in Y$ e sia $G = \{ g_1, \dots, g_k \}$. I punti $g_1 y, \dots, g_k y$ sono distinti, poiché l'azione è libera. Poiché $Y$ è di Hausdorff, esistono insiemi aperti $W_i$ a due a due disgiunti con $g_i y \in W_i$: separa ogni coppia e prendi come $W_i$ l'intersezione dei $k - 1$ intorni di $g_i y$. Sia $V = g_1^{-1} W_1 \cap \dots \cap g_k^{-1} W_k$. È un intorno aperto di $y$, e $g_i V \subseteq W_i$, quindi gli insiemi $g_i V$ sono a due a due disgiunti.
:::

::: theorem thm:covr-orbit (Spazi delle orbite di azioni di tipo rivestimento) {lean="none: this library has the covering map of part 1 and part 3, but not the normality and the deck group of part 1, and not part 2"}
Supponi che un gruppo $G$ agisca su uno spazio $Y$ con un'azione di tipo rivestimento, e sia $q \colon Y \to Y / G$ l'applicazione quoziente.

1. L'applicazione $q$ è un rivestimento. Se $Y$ è connesso per archi, è un rivestimento normale, e il suo gruppo di rivestimento è $G$.
2. Se $Y$ è connesso per archi e localmente connesso per archi, allora $G \cong \pi_1(Y / G) / q_* \pi_1(Y)$.
3. Se $Y$ è semplicemente connesso e localmente connesso per archi, allora $\pi_1(Y / G) \cong G$.
:::

::: proof
1. L'applicazione $q$ è continua e aperta (@prop:spq-orbit-open). Sia $y \in Y$, sia $V$ come nella @def:covr-action, e sia $U = q(V)$, un insieme aperto. La sua controimmagine $q^{-1}(U)$ è l'unione degli insiemi $g V$, che sono aperti e a due a due disgiunti. L'applicazione $q$ è continua e aperta su $g V$, e manda $g V$ su $U$. È iniettiva su $g V$: se $q(g v) = q(g v')$ con $v, v' \in V$, allora $g v' = h g v$ per un qualche $h \in G$, quindi $g v'$ appartiene a $g V \cap h g V$, e così $h g = g$ e $v = v'$. Quindi $q$ manda ogni $g V$ omeomorficamente su $U$, e $U$ è uniformemente rivestito.

Ogni $g \in G$ è un omeomorfismo di $Y$ con $q \circ g = q$, quindi è una trasformazione di rivestimento. Le fibre di $q$ sono le orbite, quindi $G$ agisce transitivamente su ogni fibra, e $q$ è normale. Sia $Y$ connesso per archi e sia $\varphi$ una trasformazione di rivestimento. Fissa $y_0 \in Y$. Allora $\varphi(y_0)$ appartiene all'orbita di $y_0$, quindi $\varphi(y_0) = g y_0$ per un qualche $g$. Le trasformazioni di rivestimento $\varphi$ e $g$ coincidono in $y_0$, quindi $\varphi = g$. L'azione è libera, quindi elementi distinti di $G$ danno trasformazioni di rivestimento distinte, e $G = \operatorname{Deck}(Y)$.

2. Lo spazio delle orbite è connesso per archi, essendo l'immagine di $Y$. È localmente connesso per archi, poiché $q$ è un omeomorfismo locale e aperto. Per la parte 1 e per il @thm:covr-deck-group, $G = \operatorname{Deck}(Y) \cong \pi_1(Y / G) / q_* \pi_1(Y)$.

3. Se $Y$ è semplicemente connesso, allora $q_* \pi_1(Y)$ è banale.
:::

L'isomorfismo della parte 3 manda la classe di un laccio $f$ in $q(y_0)$ nell'elemento $g$ tale che $g y_0 = \tilde{f}(1)$, dove $\tilde{f}$ è il sollevamento di $f$ da $y_0$.

::: corollary cor:covr-rpn (Il gruppo dello spazio proiettivo) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
Per $n \ge 2$, $\pi_1(\mathbb{R}P^n) \cong \mathbb{Z}/2$. Il generatore è la classe dell'immagine di un cammino in $S^n$ da un punto al suo antipode.
:::

::: proof
Il gruppo $\{ 1, -1 \}$ agisce liberamente sullo spazio di Hausdorff $S^n$, quindi per il @lem:covr-finite-free si tratta di un'azione di tipo rivestimento. La sfera $S^n$ è semplicemente connessa per $n \ge 2$ (@prop:fgrp-sphere) e localmente connessa per archi. Per il @thm:covr-orbit, $\pi_1(\mathbb{R}P^n) \cong \{ 1, -1 \} \cong \mathbb{Z}/2$. L'immagine di un cammino da $x$ a $-x$ è un laccio il cui sollevamento da $x$ termina in $-x$, quindi viene mandato in $-1$.
:::

Questo dimostra l'enunciato di G2 secondo cui $\pi_1(\mathbb{R}P^2)$ ha ordine $2$, ed è coerente con la @prop:svk-surfaces. Per $n = 1$ non funziona, poiché $S^1$ non è semplicemente connesso.

## La bottiglia di Klein e gli spazi lenticolari

::: example ex:covr-klein (La bottiglia di Klein come spazio delle orbite)
Siano $a$ e $b$ le applicazioni del piano
$$ a(x, y) = (x + 1, y) , \qquad b(x, y) = (-x, y + 1) , $$ {#eq:covr-klein-maps}
e sia $G$ il gruppo degli omeomorfismi che generano. Un breve calcolo dà $b a b^{-1} = a^{-1}$, e
$$ a^m b^n (x, y) = ((-1)^n x + m, y + n) \quad \text{per } m, n \in \mathbb{Z} . $$
La relazione permette di spostare ogni $b^{\pm 1}$ in una parola alla destra di ogni $a^{\pm 1}$, quindi ogni elemento di $G$ è della forma $a^m b^n$, e queste applicazioni sono distinte. Ogni $g \ne 1$ in $G$ sposta ogni punto di una distanza almeno $1$: se $n \ne 0$ cambia $y$ di $n$, e se $n = 0$ cambia $x$ di $m \ne 0$. Quindi per un disco aperto $V$ di raggio $\frac12$, il disco $g V$ non incontra $V$, e l'azione è un'azione di tipo rivestimento.

Il quadrato unitario $[0, 1]^2$ incontra ogni orbita, e solo sui suoi bordi incontra un'orbita più di una volta. L'applicazione $a$ incolla $(0, y)$ a $(1, y)$, e $a b$ incolla $(x, 0)$ a $(1 - x, 1)$. Questi sono gli incollaggi della bottiglia di Klein $K$, quindi $\mathbb{R}^2 / G \cong K$, e il @thm:covr-orbit dà $\pi_1(K) \cong G$. La relazione $b a b^{-1} = a^{-1}$ è la relazione $a b a b^{-1} = 1$ della @prop:svk-surfaces.
:::

Sia $m \ge 2$ e sia $r$ un intero primo con $m$. Poni $\zeta = e^{2 \pi i / m}$ e considera $S^3$ come l'insieme delle coppie $(z_1, z_2) \in \mathbb{C}^2$ con $|z_1|^2 + |z_2|^2 = 1$. Il gruppo ciclico $\mathbb{Z}/m$ agisce su $S^3$ con
$$ k \cdot (z_1, z_2) = (\zeta^k z_1, \zeta^{k r} z_2) . $$ {#eq:covr-lens-action}
Lo spazio delle orbite $L(m, r) = S^3 / (\mathbb{Z}/m)$ è lo **spazio lenticolare**. Per $m = 2$ e $r = 1$ l'azione è $x \mapsto -x$, e $L(2, 1) = \mathbb{R}P^3$.

::: proposition prop:covr-lens (Il gruppo di uno spazio lenticolare) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
L'azione @eq:covr-lens-action è un'azione di tipo rivestimento, e $\pi_1(L(m, r)) \cong \mathbb{Z}/m$.
:::

::: proof
Sia $k \cdot (z_1, z_2) = (z_1, z_2)$. Uno tra $z_1$ e $z_2$ non è $0$. Se $z_1 \ne 0$, allora $\zeta^k = 1$, quindi $m$ divide $k$. Se $z_2 \ne 0$, allora $\zeta^{k r} = 1$, quindi $m$ divide $k r$, e poiché $r$ è primo con $m$, $m$ divide $k$. Quindi l'azione è libera. Il gruppo è finito e $S^3$ è di Hausdorff, quindi l'azione è un'azione di tipo rivestimento (@lem:covr-finite-free). La sfera $S^3$ è semplicemente connessa e localmente connessa per archi, e il @thm:covr-orbit dà $\pi_1(L(m, r)) \cong \mathbb{Z}/m$.
:::

Gli spazi lenticolari $L(m, r)$ per un $m$ fissato hanno lo stesso gruppo fondamentale, ma non necessariamente sono omeomorfi. Per esempio $L(7, 1)$ e $L(7, 2)$ sono omotopicamente equivalenti ma non omeomorfi [@reidemeister1935].

::: check chk:covr-deck
1. Trova la trasformazione di rivestimento $\varphi_g$ del piano sul toro per la classe $g = (2, -1)$ in $\pi_1(T^2) \cong \mathbb{Z}^2$.
2. Supponi che $G = \mathbb{Z}$ agisca su $\mathbb{R}$ con $n \cdot x = 2^n x$. Si tratta di un'azione di tipo rivestimento? E la stessa azione su $(0, \infty)$?
3. Quale elemento di $\mathbb{Z}/m$ dà il laccio $t \mapsto (e^{2 \pi i t / m}, 0)$, letto in $L(m, r)$, con l'isomorfismo della @prop:covr-lens?
:::
