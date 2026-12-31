---
title: Manici
source: content/G9-differential-topology/07-handle-decompositions/02-hndl-handles.md
source_hash: "46d1d005"
translator: agent
reviewed_by: ""
---

In questa sezione $W$ è una varietà $n$-dimensionale con bordo compatto, e $0 \leq \lambda \leq n$. Scrivi $x$ per un punto di $D^\lambda$ e $y$ per un punto di $D^{n-\lambda}$. Il mattone viene incollato lungo un embedding liscio
$$ \varphi \colon S^{\lambda-1} \times D^{n-\lambda} \to \partial W , \qquad A = \varphi(S^{\lambda-1} \times D^{n-\lambda}) , \qquad C = \varphi(S^{\lambda-1} \times S^{n-\lambda-1}) . $$ {#eq:hndl-attaching-map}
Come spazio, $W \cup_\varphi (D^\lambda \times D^{n-\lambda})$ è l'unione disgiunta di $W$ e del mattone, con ogni punto $(x, y)$ con $|x| = 1$ identificato con $\varphi(x, y)$.

## Incollare lungo un lato

La @prop:tubn-gluing incolla lungo componenti intere del bordo. Qui $A$ è solo una parte di $\partial W$, con spigolo $C$. In un punto di $C$ il bordo liscio di $W$ e lo spigolo del mattone si incontrano, come nella @fig:hndl-corner. In una sezione piana $W$ ha lì l'angolo $\pi$ e il mattone l'angolo $\pi/2$. Quindi la somma ha l'angolo $3\pi/2$. Schiacciamo questo angolo fino a $\pi$, nello stesso modo in cui la @prop:tubn-corners apre l'angolo $\pi/2$ fino a $\pi$.

::: figure fig:hndl-corner {fig=g9-hndl-corner width=0.95}
Una sezione piana vicino a un punto di $C$. (a) La varietà $W$ è l'insieme $s \leq 0$ e il mattone è l'insieme $s \geq 0$, $t \leq 0$. Si incontrano lungo il lato $A$, dove $s = 0$ e $t \leq 0$. Il bordo dell'unione ha un angolo di $3\pi/2$. (b) L'immagine con l'applicazione $e$, che moltiplica l'angolo $\psi$ per $2/3$. Le curve sottili sono i livelli dell'altezza $h_0$ dell'@eq:hndl-height.
:::

*Coordinate.* Sul mattone usiamo $s = 1 - |x|^2$ e $t = |y|^2 - 1$. Per $u \in S^{\lambda-1}$ e $w \in S^{n-\lambda-1}$ il punto
$$ \bigl( \sqrt{1 - s} \, u, \ \sqrt{1 + t} \, w \bigr) , \qquad 0 \leq s < 1 , \quad -1 < t \leq 0 , $$ {#eq:hndl-brick-coordinates}
ha le *coordinate d'angolo* $(u, w, s, t)$. Il lato $S^{\lambda-1} \times D^{n-\lambda}$ è $s = 0$, e $s \mapsto (\sqrt{1-s}\, u, y)$ è un collare di questo lato nel mattone, anche in prossimità del suo bordo.

Su $W$ scegli un collare $\kappa \colon \partial W \times [0, 1) \to W$ (@thm:tubn-collar) e un tubo $\tau \colon C \times (-\beta, \beta) \to \partial W$ del bordo che continua la coordinata $t$ di $A$:
$$ \tau\bigl( \varphi(u, w), t \bigr) = \varphi\bigl( u, \sqrt{1 + t} \, w \bigr) \qquad \text{per } t \leq 0 . $$ {#eq:hndl-edge-tube}
Un tale $\tau$ esiste. Prendi un embedding della varietà compatta $\partial W$ in uno spazio $\mathbb{R}^N$ (@prop:pou-compact-embedding). L'embedding $\varphi$ è liscio fino al bordo, quindi si prolunga a un'applicazione liscia di $S^{\lambda-1} \times \{ |y| < 1 + \beta' \}$ in $\mathbb{R}^N$. Per $\beta'$ abbastanza piccolo la retrazione liscia del @lem:trnv-retraction riporta i suoi valori su $\partial W$. La nuova applicazione è un embedding per $\beta'$ abbastanza piccolo, poiché lo è su un insieme compatto e ivi ha derivata invertibile.

*Le carte.* L'unione $Z = W \cup_\varphi (D^\lambda \times D^{n-\lambda})$ ammette tre tipi di carte.

1. Le carte di $W \setminus A$, e quelle del mattone lontano da $s = 0$ e dagli angoli.
2. Lungo il lato aperto $A \setminus C$ il bicollare come nell'@eq:tubn-bicollar: $(\varphi(u, y), s) \mapsto \kappa(\varphi(u, y), -s)$ per $s \leq 0$, e il punto $(\sqrt{1 - s}\, u, y)$ del mattone per $s \geq 0$.
3. Lungo lo spigolo $C$ sia $L = \{ (s, t) : s \leq 0 \text{ oppure } t \leq 0 \}$. L'applicazione
$$ G(c, s, t) = \kappa(\tau(c, t), -s) \ \text{ per } s \leq 0 , \qquad G(c, s, t) = \bigl( \sqrt{1-s} \, u, \sqrt{1+t} \, w \bigr) \ \text{ per } s \geq 0 , t \leq 0 , $$ {#eq:hndl-edge-chart}
con $c = \varphi(u, w)$, è un omeomorfismo da un intorno di $C \times \{(0, 0)\}$ in $C \times L$ su un intorno di $C$ in $Z$. Per l'@eq:hndl-edge-tube le due formule coincidono per $s = 0$. Scrivi $(s, t) = (-\rho \sin \psi, \rho \cos \psi)$ con $0 \leq \psi \leq 3\pi/2$. La carta è $G$ percorsa all'indietro, e poi
$$ e(s, t) = \bigl( \rho \cos \tfrac{2\psi}{3} , \ \rho \sin \tfrac{2\psi}{3} \bigr) , $$ {#eq:hndl-press}
un omeomorfismo da $L$ al semipiano superiore chiuso.

::: lemma lem:hndl-side (Incollaggio lungo un lato) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
1. Queste carte definiscono una struttura liscia su $Z$, e $Z$ è una varietà $n$-dimensionale con bordo
$$ \partial Z = \bigl( \partial W \setminus \varphi(S^{\lambda-1} \times \operatorname{int} D^{n-\lambda}) \bigr) \cup \bigl( D^\lambda \times S^{n-\lambda-1} \bigr) . $$ {#eq:hndl-new-boundary}
I due pezzi sono incollati lungo $C$ come nella @prop:tubn-gluing. Fuori da $C$ sia $W$ sia il mattone sono sottovarietà lisce con bordo di $Z$.
2. Per due scelte di $(\kappa, \tau)$ e per un intorno $U$ di $A$ esiste un omeomorfismo $\Theta \colon Z \to Z$ che è un diffeomorfismo dalla prima struttura alla seconda. È l'identità sul mattone e fuori da $U$, e manda $W$ in $W$.
3. Se $\alpha \colon W \to W'$ è un diffeomorfismo, allora $W \cup_\varphi (D^\lambda \times D^{n-\lambda}) \cong W' \cup_{\alpha\varphi} (D^\lambda \times D^{n-\lambda})$, con $\alpha$ su $W$ e l'identità sul mattone, per una scelta opportuna di $(\kappa, \tau)$ su $W'$.
4. Se $\varphi_0$ e $\varphi_1$ sono embedding isotopi, i due risultati sono diffeomorfi, con un'applicazione che è l'identità sul mattone e fuori da un dato intorno di $\partial W$, e che manda $W$ in $W$.
5. Siano $W$ e il mattone orientati. Allora $Z$ ammette un'orientazione che si restringe a tutti e due esattamente quando $\varphi$ inverte l'orientazione, dove $S^{\lambda-1} \times D^{n-\lambda}$ è orientato come parte del bordo del mattone.
:::

::: proof
*Parte 1.* Togli $C$. Allora $A \setminus C$ è unione di componenti del bordo di $W \setminus C$, e lo stesso vale per il lato aperto del mattone. Quindi la @prop:tubn-gluing si applica a $W \setminus C$ e al mattone privo dei suoi angoli: $Z \setminus C$ è Hausdorff e a base numerabile, e le carte 1 e 2 formano una struttura liscia. In un punto in cui $G$ incontra una carta di secondo tipo, abbiamo $s$ vicino a $0$ e $t < 0$. Lì $G$ è il bicollare, scritto nelle coordinate $(u, w, t)$ di $A$. Dove $G$ incontra $W \setminus A$ o il mattone, è un diffeomorfismo sulla sua immagine, ed è $e$ fuori da $\rho = 0$. Quindi le carte di terzo tipo sono compatibili con le altre. Ora sia $p \in C$ e $q \neq p$. Se $q \in C$, la carta $G$ dà intorni disgiunti. Se $q \notin C$, prendi un piccolo intorno compatto $L_0$ di $(0, 0)$ in $L$ con $q \notin G(C \times L_0)$. Questo insieme è un intorno di $p$. È compatto, e le sue parti in $W$ e nel mattone sono chiuse rispettivamente lì. Quindi è chiuso in $Z$, e il suo complementare è un intorno di $q$.

I punti di bordo sono i punti con $\psi = 0$ e con $\psi = 3\pi/2$, e i punti dei due bordi lontani da $A$. Nella carta in $C$ il bordo è la retta di coordinata $\rho = t$ sul lato di $\partial W$, e $-\rho = -s$ sul lato di $D^\lambda \times S^{n-\lambda-1}$. Questo è il bicollare @eq:tubn-bicollar per il collare $\tau$ di $C$ e il collare $s \mapsto (\sqrt{1-s}\, u, w)$.

*Parte 2, collari diversi.* Tieni fisso $\tau$ e siano $\kappa$, $\kappa'$ due collari. La Parte 2 del @thm:tubn-collar dà diffeomorfismi $\Phi_r$ di $W$ che fissano i punti di $\partial W$, partono dall'identità e soddisfano $\Phi_1 \circ \kappa = \kappa'$ vicino a $\partial W$. Sono il flusso di un campo dipendente dal tempo. Moltiplica il campo per una funzione a supporto compatto in $U$ che vale $1$ vicino ad $A$. I punti di $A$ restano fissi, quindi vicino ad $A$ il nuovo flusso soddisfa ancora $\Phi_1 \circ \kappa = \kappa'$. Sia $\Theta = \Phi_1$ su $W$ e l'identità sul mattone. Nelle carte 2 e 3 di tutte e due le strutture $\Theta$ è l'identità vicino ad $A$, quindi è un diffeomorfismo.

*Parte 2, tubi diversi.* Tieni fisso $\kappa$ e siano $\tau$, $\tau'$ due tubi. Intorno a $C \times \{0\}$ possiamo scrivere $\tau'^{-1} \circ \tau = (p, q)$. Per $t \leq 0$ questa è l'identità. Quindi $p(c, 0) = c$ e $\frac{\partial q}{\partial t}(c, 0) = 1$, poiché questa derivata si può calcolare dal lato $t \leq 0$. Per il @lem:tubn-microscope le applicazioni
$$ f_r(c, t) = \bigl( p(c, rt), \tfrac1r q(c, rt) \bigr) \quad (0 < r \leq 1) , \qquad f_0 = \mathrm{id} $$ {#eq:hndl-edge-microscope}
sono lisce in $(c, t, r)$ ed embedding per $t$ piccolo, e ognuna di esse è l'identità per $t \leq 0$. La velocità di $\tau' \circ f_r$ è un campo vicino a $C$ in $\partial W$ che si annulla su $A$. Prolungalo a $0$ su $A$ e moltiplicalo per una funzione che vale $1$ vicino a $C$ e ha supporto vicino a $C$. Il suo flusso $\Psi_r$ è l'identità su $A$, e $\Psi_1 \circ \tau' = \tau$ vicino a $C$. Prolungalo in $W$: poni $\Theta(\kappa(p, s)) = \kappa(\Psi_{\chi(s)}(p), s)$ con una funzione liscia $\chi$ che vale $1$ vicino a $s = 0$ e $0$ per $s \geq \delta$, e poni $\Theta$ l'identità altrove. Vicino a $\partial W$ questo $\Theta$ commuta con $\kappa$, e sul mattone è l'identità. Quindi è un diffeomorfismo dalla struttura di $(\kappa, \tau')$ a quella di $(\kappa, \tau)$.

*Parte 3.* Prendi $\kappa' = \alpha \circ \kappa \circ (\alpha^{-1} \times \mathrm{id})$ e $\tau' = \alpha \circ \tau \circ (\alpha^{-1} \times \mathrm{id})$. Allora l'applicazione è l'identità in tutte le carte.

*Parte 4.* Per il @thm:tubn-isotopy-extension nella varietà $\partial W$ esiste un'isotopia ambiente $\Phi$ di $\partial W$ con $\Phi_1 \circ \varphi_0 = \varphi_1$. L'applicazione $\alpha(\kappa(p, s)) = \kappa(\Phi_{\chi(s)}(p), s)$, prolungata con l'identità, è un diffeomorfismo di $W$ con $\alpha \circ \varphi_0 = \varphi_1$. Usa la parte 3 con $W' = W$, e poi la parte 2.

*Parte 5.* Per $Z \setminus C$ l'enunciato è la parte 4 della @prop:tubn-gluing. Un'orientazione di $Z \setminus C$ si prolunga su $C$: in una carta in un punto di $C$ il bordo ha codimensione $2$, quindi una piccola semipalla privata del bordo è connesso. La sua orientazione è quella della carta oppure quella opposta, e tutte e due si prolungano.
:::

Il lemma vale allo stesso modo per un numero finito di mattoni le cui facce $A_1, \dots, A_k$ sono disgiunte, con valori diversi di $\lambda$. Poiché la parte 2 richiede solo i punti vicini a $A_i$, non importa se li incolliamo uno dopo l'altro oppure tutti insieme. Se $C$ è vuoto, per $\lambda = n$ servono solo le carte 1 e 2.

Due fatti sulle riflessioni e le rotazioni seguono subito. Per $P \in \mathrm{O}(\lambda)$ e $Q \in \mathrm{O}(n - \lambda)$ le applicazioni $\varphi$ e $\varphi \circ (P \times Q)$ danno risultati diffeomorfi: si usa l'identità su $W$ e $P \times Q$ sul mattone. Le funzioni $s$ e $t$ non cambiano sotto $P \times Q$.

## La definizione

::: definition def:hndl-handle (Manico, anima, coanima) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $W$ una varietà di dimensione $n$ con bordo compatto e sia $\varphi$ un'*applicazione di incollaggio* come nell'@eq:hndl-attaching-map. Diciamo che $W \cup_\varphi (D^\lambda \times D^{n-\lambda})$, con la struttura liscia del @lem:hndl-side, si ottiene da $W$ incollando un **manico di indice $\lambda$**, oppure un $\lambda$-manico. Nel manico $h = D^\lambda \times D^{n-\lambda}$

- l'*anima* è $D^\lambda \times 0$ e la *coanima* è $0 \times D^{n-\lambda}$;
- la **sfera di attaccamento** è $\varphi(S^{\lambda-1} \times 0)$, il bordo dell'anima, in $\partial W$;
- la **sfera di cintura** è $0 \times S^{n-\lambda-1}$, il bordo del coanima, nel nuovo bordo.
:::

La @fig:hndl-parts mostra le parti. Due casi richiedono un esame a parte. Per $\lambda = 0$ la sfera di attaccamento è vuota e $W \cup h$ è l'unione disgiunta di $W$ e di una palla. La sua sfera di cintura è tutta la sfera $S^{n-1}$. Per $\lambda = n$ l'anima è l'intero manico, la sfera di cintura è vuota e un'unione di componenti di $\partial W$ che è una sfera $S^{n-1}$ viene chiusa con una palla.

::: figure fig:hndl-parts {fig=g9-hndl-parts width=0.9}
Un 1-manico in dimensione $3$ e un 2-manico in dimensione $3$, con l'anima, la coanima, la sfera di attaccamento e la sfera di cintura. In (a) la sfera di attaccamento è fatta di due punti e la sfera di cintura è una circonferenza. In (b) è il contrario.
:::

Il tipo di omotopia vede solo l'anima.

::: lemma lem:hndl-core (Un manico si riduce alla sua anima) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $D = D^\lambda \times 0$ l'anima. Allora $W \cup D$ è un retratto per deformazione di $W \cup_\varphi h$. Quindi, a meno di omotopia, un $\lambda$-manico incolla una cella di dimensione $\lambda$, lungo l'applicazione $\varphi|_{S^{\lambda-1} \times 0}$.
:::

::: proof
L'insieme $D^\lambda \times \{0\} \cup S^{\lambda-1} \times [0, 1]$ è un retratto per deformazione di $D^\lambda \times [0, 1]$: si sposta ogni punto lungo la semiretta da $(0, 2)$ che lo contiene. Sia $r_a(x, b) = (\xi_a(x, b), \eta_a(x, b))$ questa deformazione. Per $w \in S^{n-\lambda-1}$ e $b \in [0, 1]$ sia $R_a(x, bw) = (\xi_a(x, b), \eta_a(x, b) w)$. I punti $(x, 0)$ non si muovono, quindi $R_a$ è ben definito e continuo in $b = 0$. Deforma il manico nell'unione dell'anima e del fianco $S^{\lambda-1} \times D^{n-\lambda}$, e fissa questa unione. Prolungala con l'identità su $W$.
:::

## Manici dentro una varietà

Spesso un manico è già contenuto in una varietà, e vogliamo mostrare che si ottiene da una più piccola attaccando questo manico. Il lemma seguente fa proprio questo. Sostituisce l'angolo con un campo vettoriale che punta verso l'esterno di tutto.

::: lemma lem:hndl-recognition (Riconoscimento di un manico) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $X$ una varietà $n$-dimensionale senza bordo e siano $W \subseteq Y$ sottoinsiemi chiusi di $X$ che sono sottovarietà $n$-dimensionali con bordo compatto. Sia $h$ un embedding di un intorno aperto $O$ di $D^\lambda \times D^{n-\lambda}$ in $\mathbb{R}^n$ in $X$ con
$$ h^{-1}(W) = \{ (x, y) \in O : |x| \geq 1 \} , \qquad Z = W \cup h(D^\lambda \times D^{n-\lambda}) \subseteq Y \setminus \partial Y . $$ {#eq:hndl-inside}
Sia $K = \overline{Y \setminus Z}$ compatto. Supponi che un campo liscio $\eta$ e una funzione liscia $g$ su un intorno di $K$ soddisfino $\eta g > 0$. Supponi inoltre che $\eta$ esca da $W$ lungo $\partial W \cap K$ ed esca da $Y$ lungo $\partial Y$. Lungo $h(D^\lambda \times S^{n-\lambda-1})$ supponi che punti verso l'esterno del manico, cioè che $|y|$ cresca lungo $\eta$. Allora
$$ Y \cong W \cup_\varphi (D^\lambda \times D^{n-\lambda}) , \qquad \varphi = h|_{S^{\lambda-1} \times D^{n-\lambda}} , $$
con un diffeomorfismo che è l'identità all'esterno di un dato intorno di $K$. Lo stesso vale per un numero finito di manici con immagini disgiunte, anche di indici diversi. Vale inoltre se $W$ e $Y$ hanno componenti di bordo comuni che non incontrano $K$ né i manici.
:::

::: proof
La dimostrazione si articola in tre passi. Lontano dallo spigolo la struttura astratta su $Z$ coincide con quella di $X$. Un livello di una funzione altezza vicino a $\partial Z$ delimita una copia liscia di $Z$ dentro $X$. Il flusso di $\eta$ riempie il vuoto fino a $\partial Y$. Scrivi i punti di $h(O)$ come punti di $O$.

*Passo 1.* In un intorno del lato $A$ le funzioni $s = 1 - |x|^2$ e $t = |y|^2 - 1$ sono definite in $X$, e $W$ è l'insieme $s \leq 0$ lì. Scegli il collare $\kappa$ di $\partial W$ tale che $\kappa(h(u, y), s) = h(\sqrt{1 + s}\, u, y)$ per $u \in S^{\lambda-1}$, $|y| < 1 + \beta$ e $s$ piccolo. Deriva dal flusso di un campo su $W$ che punta verso l'interno lungo $\partial W$ ed è prescritto vicino ad $A$. Scegli $\tau(h(u, w), t) = h(u, \sqrt{1 + t}\, w)$. Allora il bicollare e l'applicazione $G$ dell'@eq:hndl-edge-chart sono $h$ in coordinate polari. Quindi su $Z \setminus C$ la struttura del @lem:hndl-side è quella di $X$. Scrivi $Z_e$ per $Z$ con la struttura del lemma.

*Passo 2.* Nel semipiano dell'@eq:hndl-press la seconda coordinata è un'altezza. Come funzione su $L$ essa è
$$ h_0(s, t) = \rho \sin \tfrac{2\psi}{3} , \qquad (s, t) = (-\rho \sin\psi, \rho\cos\psi) . $$ {#eq:hndl-height}
è liscio su $Z_e$ vicino a $C$, vale $0$ su $\partial Z$ ed è positiva all'interno, e il suo differenziale non è $0$ su $Z_e$. Per $\rho > 0$ essa è inoltre liscia rispetto alla struttura di $X$, e con $\theta = \psi/3$ un calcolo in coordinate polari dà
$$ \frac{\partial h_0}{\partial s} = -\sin 2\theta \sin 3\theta - \tfrac23 \cos 2\theta \cos 3\theta = - \tfrac16 \bigl( 5 \cos \theta - \cos 5\theta \bigr) . $$ {#eq:hndl-height-derivative}
Qui $0 \leq \theta \leq \pi/2$. Sia $\theta' = \pi/2 - \theta$. Allora $\cos\theta = \sin\theta'$ e $\cos 5\theta = \sin 5\theta'$. Poiché $|\sin 5\theta'| \leq 5 \sin\theta'$, con uguaglianza solo per $\theta' = 0$, la derivata è negativa per $\psi < 3\pi/2$ e vale $0$ per $\psi = 3\pi/2$. La riflessione $\psi \mapsto 3\pi/2 - \psi$ scambia $s$ e $t$ e lascia invariata $h_0$. Quindi $\partial h_0/\partial t$ è negativa per $\psi > 0$ e vale $0$ per $\psi = 0$. Il campo $\eta$ punta verso l'esterno di $W$ e verso l'esterno del manico, quindi $\eta s > 0$ e $\eta t > 0$ vicino a $C$. Perciò $\eta h_0 < 0$ vicino a $C$, all'esterno di $C$.

Negli altri punti di $\partial Z$ una funzione che vale $0$ su $\partial Z$, è positiva all'interno di $Z$ e non ha punti critici ha derivata negativa lungo $\eta$. Con una partizione dell'unità otteniamo da queste funzioni e da $h_0$ una funzione liscia $H$ su $Z_e$ vicino a $\partial Z$, uguale a $h_0$ vicino a $C$. Vale $0$ su $\partial Z$ ed è positiva all'interno, con $dH \neq 0$ lungo $\partial Z$, e $\eta H < 0$ lungo $\partial Z \setminus C$. Poiché $\partial Z$ è compatta, esiste un $\delta > 0$ tale che su $\{ 0 \leq H \leq \delta \}$ si ha $dH \neq 0$ per la struttura di $Z_e$, e $\eta H < 0$ fuori da $C$. Sia $Z_\delta$ l'insieme $Z$ privato di $\{ H < \delta \}$. Non incontra $C$, quindi è una sottovarietà di $X$ con bordo, e $\eta$ punta all'esterno di essa. L'insieme $\{ H \leq \delta \}$ in $Z_e$ è un prodotto $\partial Z \times [0, \delta]$ per il @thm:mrse-regular-interval applicato alla funzione $-H$. Spingi un collare leggermente più grande $\partial Z \times [0, 2\delta']$ sulla sua parte $\partial Z \times [\delta, 2\delta']$. Si tratta di un diffeomorfismo $Z_e \cong Z_\delta$ che è l'identità lontano da $\partial Z$.

*Passo 3.* Sia $K_\delta = \overline{Y \setminus Z_\delta}$, con $\delta$ abbastanza piccolo che $\eta$ e $g$ siano definite vicina con $\eta g > 0$. È compatto. Segui una linea di flusso di $\eta$ all'indietro a partire da un punto di $K_\delta$. Lungo di essa $g$ decresce con una velocità che ha un limite inferiore positivo su $K_\delta$, quindi la linea lascia $K_\delta$ dopo un tempo finito. Non può uscire attraverso $\partial Y$, dove $\eta$ punta verso l'esterno. Quindi entra in $Z_\delta$ attraverso $\partial Z_\delta$. Allo stesso modo ogni linea da $\partial Z_\delta$ raggiunge $\partial Y$ in avanti, dopo un tempo $T > 0$ che è liscio, poiché la linea è trasversale a $\partial Y$. Una linea che è entrata in $K_\delta$ non torna in $Z_\delta$, poiché $\eta$ punta fuori da $Z_\delta$. Quindi $(q, r) \mapsto \theta_{rT(q)}(q)$, con il flusso $\theta$ di $\eta$, è un diffeomorfismo da $\partial Z_\delta \times [0, 1]$ su $K_\delta$, e si prolunga a valori piccoli negativi di $r$. Premendo $(-\varepsilon, 1]$ su $(-\varepsilon, 0]$ ottieni $Y \cong Z_\delta$.
:::

Nel Passo 2 di questa dimostrazione possiamo spingere lungo le linee di flusso di $\eta$ allontanandoci da un piccolo intorno di $C$. Allora il diffeomorfismo sposta i punti lungo le linee di flusso di $\eta$, tranne in prossimità di $C$. In particolare la sfera di cintura in $\partial Z$ va lungo le linee di flusso a una sfera in $\partial Y$.

::: example ex:hndl-ball-pair (Una palla e un tubo non cambiano niente)
Sia $W$ una varietà di dimensione $n$ con bordo compatto, $n \geq 1$. Attacca uno 0-manico $B$ a $W$ e poi un 1-manico che unisce $\partial W$ con $\partial B$. Il risultato è diffeomorfo a $W$.

*Forma normale.* Sia $\varphi$ l'applicazione di attaccamento dell'1-manico, con $\varphi(-1, \cdot) \colon D^{n-1} \to \partial W$ e $\varphi(1, \cdot) \colon D^{n-1} \to \partial B = S^{n-1}$. La prima applicazione si prolunga a un embedding di un disco più grande, quindi possiamo scegliere coordinate $v \in \mathbb{R}^{n-1}$, $|v| < 5$, su una parte aperta di $\partial W$ con $\varphi(-1, y) = \tfrac12 y$. La seconda applicazione è, a meno di un'isotopia di $S^{n-1}$ e di una riflessione di $B$, l'applicazione $y \mapsto (\tfrac12 y, -\sqrt{1 - |y|^2/4})$ nel polo sud della sfera unitaria, per il @thm:tubn-disc. Per $n = 1$ la sfera $S^0$ ha due punti e basta una riflessione. Per il @lem:hndl-side queste modifiche non hanno importanza.

*La figura.* Incolla un collare esterno $\partial W \times [0, 5]$ a $W$ e chiama il risultato $Y$. Allora $Y \cong W$. Nelle coordinate $(v, a)$ con $|v| < 5$ e $0 \leq a \leq 5$ sia $B$ la palla di raggio $1$ intorno a $(0, 3)$, e sia l'1-manico $h$ il tubo verticale $|v| \leq \tfrac12$ da $a = 0$ fino alla palla. Si trova come nell'@eq:hndl-inside, con $W \sqcup B$ al posto di $W$. Ci serve il campo $\eta$ sul resto di $Y$. Sia $m(a) \geq 0$ liscia con $m = 0$ su $[1, 3]$ e $m > 0$ altrove, e sia $0 \leq \chi(|v|) \leq 1$ liscia, uguale a $1$ per $|v| \leq 2$ e a $0$ per $|v| \geq 4$. poni
$$ \eta = \chi \cdot v \, \frac{\partial}{\partial v} + (\chi m + 1 - \chi) \frac{\partial}{\partial a} , $$
e $\eta = \partial/\partial a$ fuori da questa carta. Il campo punta verso l'alto in $a = 0$ e in $a = 5$, e verso l'esterno del tubo. Sulla sfera unitaria intorno a $(0, 3)$ il suo prodotto con la normale esterna è $|v|^2 + m(a)(a - 3)$. Per $a > 3$ questo è positivo. Per $a \leq 3$ i punti della sfera hanno $a \geq 2$, quindi $m = 0$, e fuori dal tubo $|v| > 0$. Poni $g = \gamma(|v|) + a$ con $\gamma' > 0$ per $0 < |v| < 4$ e $\gamma$ costante per $|v| \geq 4$, e $g = \gamma(4) + a$ fuori dalla carta. Allora $\eta g > 0$ fuori dal tubo e dalla palla. Quindi il @lem:hndl-recognition dà $Y \cong (W \sqcup B) \cup h$.
:::

## Quali dati contano

L'embedding $\varphi$ ha due componenti: la sfera di attaccamento e il modo in cui il disco $D^{n-\lambda}$ vi si appoggia.

::: definition def:hndl-framing (framing) {lean="none: Mathlib has no normal bundle of a submanifold"}
Sia $S$ una sottovarietà di una varietà $N$, con fibrato normale $\nu_S$ banale di rango $k$. Una banalizzazione $S \times \mathbb{R}^k \cong \nu_S$ è un *riferimento* di $\nu_S$, e un *framing* di $S$ è una classe di omotopia di banalizzazioni. Una **framing di una sfera di attaccamento** è un framing di $\varphi(S^{\lambda-1} \times 0)$ in $\partial W$. L'applicazione di attaccamento $\varphi$ ne definisce uno: nel punto $\varphi(u, 0)$ il riferimento è la derivata di $y \mapsto \varphi(u, y)$ in $0$.
:::

::: proposition prop:hndl-isotopy (La sfera e il framing decidono) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Siano $\varphi_0, \varphi_1 \colon S^{\lambda-1} \times D^{n-\lambda} \to \partial W$ due applicazioni di attaccamento.

1. Se sono isotope, allora $W \cup_{\varphi_0} h \cong W \cup_{\varphi_1} h$.
2. Se $\varphi_0(u, 0) = \varphi_1(u, 0)$ per ogni $u$ e tutte e due definiscono lo stesso framing, allora sono isotope.
3. Fissa un framing di $S = \varphi_0(S^{\lambda-1} \times 0)$ e una banalizzazione al suo interno. Allora i framing di $S$ corrispondono alle classi di omotopia di applicazioni $S^{\lambda-1} \to \mathrm{O}(n - \lambda)$.
:::

::: proof
*Parte 1* è la parte 4 del @lem:hndl-side.

*Parte 2.* Poni $k = n - \lambda$. Per $k = 0$ non c'è nulla da dimostrare. Le applicazioni $\varphi_i$ si prolungano a un disco aperto leggermente più grande e, con un cambiamento radiale della fibra, danno tubi $e_0, e_1 \colon S^{\lambda-1} \times \mathbb{R}^k \to \partial W$ di $S$ con $e_i(u, y) = \varphi_i(u, y)$ per $|y|$ piccolo. Le derivate normali degli $e_i$ su $S$ sono i due riferimenti. Quindi $A_{e_1}^{-1} \circ A_{e_0}$ è l'applicazione $(u, y) \mapsto (u, M(u)y)$ con un'applicazione liscia $M \colon S^{\lambda-1} \to \mathrm{GL}_k(\mathbb{R})$, e l'ipotesi dà un'omotopia liscia $M_r$ in $\mathrm{GL}_k(\mathbb{R})$ da $M_0 = M$ a $M_1 = I$.

Con un cambio di scala $\varphi_i$ è isotopo a $(u, y) \mapsto e_i(u, \varepsilon y)$ con un piccolo $\varepsilon > 0$, per $i = 0, 1$. Per il @thm:tubn-uniqueness $e_0(u, \varepsilon y)$ è isotopo a $e_1(u, \varepsilon M(u) y)$. Da lì le applicazioni $e_1(u, \varepsilon M_r(u) y)$ conducono a $e_1(u, \varepsilon y)$.

*Parte 3.* Due banalizzazioni differiscono per un'applicazione $S^{\lambda-1} \to \mathrm{GL}_k(\mathbb{R})$, e banalizzazioni omotope per applicazioni omotope. La decomposizione polare $M = OP$ e il cammino da $P$ a $I$ attraverso matrici positive deformano $\mathrm{GL}_k(\mathbb{R})$ in $\mathrm{O}(k)$.
:::

Quindi un manico è una sfera con framing nel bordo, a meno di isotopia. Per $\lambda = 1$ e $n \geq 2$ la sfera è una coppia di punti, e in ogni punto ci sono due riferimenti a meno di omotopia. Cambiarli tutti e due con una riflessione di $D^{n-1}$ non cambia il risultato. Quindi ci sono due modi di unire due punti dati con un 1-manico. Se $W$ è orientata, esattamente uno di essi dà un $W \cup h$ con un'orientazione che prolunga quella di $W$ (parte 5 del @lem:hndl-side).

::: pitfall pit:hndl-framing (Il framing fa parte dei dati)
Un disegno della sfera di attaccamento non determina la varietà. La circonferenza non annodata in $S^3 = \partial D^4$ è la sfera di attaccamento di infiniti 2-manici e, per l'@ex:hndl-framed-unknot, i risultati hanno bordi diversi. Un disegno di un link richiede un numero su ogni componente.
:::

## I framing di un nodo sono numeri interi

Per $\lambda = 2$ e $n = 4$ la sfera di attaccamento è un nodo $K$ nella 3-varietà $\partial W$. Sia $\partial W$ orientata e orientiamo $K$. Usiamo solo i riferimenti $(e_1, e_2)$ di $\nu_K$ per cui $(e_1, e_2, \dot K)$ è positivo, poiché una riflessione trasforma gli altri riferimenti in questi riferimenti. Per la parte 3 i riferimenti corrispondono allora agli elementi di $\pi_1(\mathrm{SO}(2)) = \mathbb{Z}$: si conta quante volte il riferimento compie un giro attorno a $K$. Ma quale riferimento è la classe $0$? In generale non esiste una risposta. In $S^3$ esiste.

*Allacciamento nella sfera.* Siano $K$ e $K'$ nodi orientati disgiunti in $S^3$. Togli un punto $q$ che non sta in nessuno dei due. Un diffeomorfismo che conserva l'orientazione dal resto a $\mathbb{R}^3$ definisce $\operatorname{lk}(K, K')$ con la @def:oint-linking-number.

Questo numero non dipende dalle scelte. Per la @prop:oint-linking-bound conta, con i segni, i punti in cui $K'$ attraversa un disco che viene mandato in $\mathbb{R}^3$ con bordo $K$. Quindi un diffeomorfismo che conserva l'orientazione di $\mathbb{R}^3$ non lo modifica. Il complementare di $K \cup K'$ in $S^3$ è connesso (@prop:trnv-complement). Quindi per il @lem:oint-move-points un diffeomorfismo di $S^3$ che è l'identità vicino a $K \cup K'$ porta $q$ in qualunque altro punto del complementare.

*L'intero di un framing.* Il primo vettore $e_1$ di un framing definisce un *nodo parallelo* $K' = \varphi(S^1 \times w_0)$ con $w_0 \in S^1$. Il framing determina il numero
$$ m = \operatorname{lk}(K, K') . $$ {#eq:hndl-framing-number}
Se si cambia l'orientazione di $K$, cambia anche quella di $K'$ e $m$ resta invariato.

::: example ex:hndl-unknot-framings (framing del nodo banale)
Sia $S^3 = \{ (z_1, z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1 \}$, con l'orientazione come bordo della palla, e $K = \{ (z, 0) \}$. Per $m \in \mathbb{Z}$ e $r > 0$ piccolo sia
$$ \varphi_m(z, y) = \bigl( \sqrt{1 - r^2|y|^2} \, z , \ r y z^m \bigr) , \qquad |z| = 1 , \ y \in \mathbb{C} , |y| \leq 1 . $$ {#eq:hndl-unknot-framing}
Il framing di $\varphi_m$ differisce da quella di $\varphi_0$ di $m$ giri completi. Mostriamo che il suo numero @eq:hndl-framing-number è $m$.

*Attorno a una circonferenza.* Il nodo parallelo $K' = \varphi_m(S^1 \times 1)$ è dato da $z \mapsto (\sqrt{1 - r^2} \, z, r z^m)$. Fai crescere $r$ fino a $1$. La seconda coordinata non è mai $0$, quindi la curva non incontra $K$ durante il cammino. Termina come $z \mapsto (0, z^m)$, che percorre $m$ volte la circonferenza $C$, $z \mapsto (0, z)$. Il numero di allacciamento è un grado, quindi $\operatorname{lk}(K, K') = m \operatorname{lk}(K, C)$.

*Il segno.* Il nodo $K$ è il bordo del disco $F = \{ (z_1, b) : b \geq 0 \}$, dove $b = \sqrt{1 - |z_1|^2}$, con la coordinata $z_1$ e la sua orientazione usuale. La circonferenza $C$ incontra $F$ solo in $(0, 1)$, con la velocità $\partial/\partial y_2$. Lì $(\partial/\partial x_1, \partial/\partial y_1)$ è una base positiva di $F$, e $\partial/\partial x_2$ è la normale esterna della palla. La base $(\partial/\partial x_2, \partial/\partial x_1, \partial/\partial y_1, \partial/\partial y_2)$ di $\mathbb{C}^2$ è positiva. Quindi l'incrocio ha segno $+1$, e $\operatorname{lk}(K, C) = 1$ per la @prop:oint-linking-bound. Questo è il link di Hopf dell'@ex:oint-hopf-link, con le direzioni che danno il numero $1$.
:::

Perciò per il nodo banale i framing sono i numeri interi, e il framing $0$ è quello dato da un disco con bordo $K$. Lo stesso vale per ogni nodo in $S^3$: con un giro completo in più del framing il nodo parallelo $K'$ gira una volta in più attorno a $K$, e questo cambia $\operatorname{lk}(K, K')$ di $1$. La @fig:hndl-framing mostra tre framing.

::: figure fig:hndl-framing {fig=g9-hndl-framing width=1.0}
Un nodo banale $K$ con un nodo parallelo $K'$ e la striscia tra essi, per i framing $0$, $1$ e $2$. La striscia compie $0$, $1$ e $2$ giri completi.
:::

::: check chk:hndl-handles
1. Quali sono la sfera di attaccamento e la sfera di cintura di un 1-manico, di un 2-manico e di un 3-manico in dimensione $4$?
2. Perché @prop:tubn-gluing non basta per un manico di indice $1$ in dimensione $2$?
3. Quale angolo ha il bordo di $W \cup h$ in un punto dello spigolo $C$ prima dell'arrotondamento, visto dall'interno?
4. In quale passo della dimostrazione del @lem:hndl-recognition si usa che $\eta$ punta verso l'esterno del manico?
5. Un manico di indice $2$ in dimensione $3$ viene attaccato lungo una circonferenza su una superficie. Quanti framing ha la circonferenza, e danno risultati diversi?
:::
