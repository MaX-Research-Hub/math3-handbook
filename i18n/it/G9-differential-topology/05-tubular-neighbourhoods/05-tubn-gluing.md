---
title: Collari e incollaggio
source: content/G9-differential-topology/05-tubular-neighbourhoods/05-tubn-gluing.md
source_hash: "71b87bcf"
translator: agent
reviewed_by: ""
---

Due pezzi di stoffa possono essere cuciti insieme lungo i loro bordi. Due varietà possono essere incollate lungo i loro bordi, e la cucitura scompare. Per questo ci serve una striscia lungo il bordo che abbia aspetto di prodotto.

## Collari

Sia $X$ una varietà con bordo $\partial X$, compatta o meno. Un **collare del bordo** è un diffeomorfismo $\kappa$ da $\partial X \times [0, 1)$ su un intorno aperto di $\partial X$ in $X$ con $\kappa(y, 0) = y$ per ogni $y \in \partial X$. Per $y$ fissato le curve $s \mapsto \kappa(y, s)$ partono dal bordo e vanno verso l'interno, come nella @fig:tubn-collar.

::: figure fig:tubn-collar {fig=g9-tubn-collar width=0.35}
Un collare di una superficie con due circonferenze di bordo. Le curve $s \mapsto \kappa(y, s)$ sono le linee di flusso di un campo vettoriale che punta verso l'interno lungo il bordo. Le curve chiuse sono le immagini di $\partial X \times \{s\}$ per due valori di $s$.
:::

::: theorem thm:tubn-collar (Teorema del collare) {lean="none: Mathlib has no collar of the boundary of a manifold"}
Sia $X$ una varietà con bordo.

1. Il bordo ha un collare. La sua immagine può essere scelta in un dato intorno aperto di $\partial X$.
2. Sia $\partial X$ compatto, siano $\kappa_0$ e $\kappa_1$ dei collari e sia $U$ un intorno aperto di $\partial X$. Esistono un $\delta > 0$ e un'applicazione liscia $\Phi \colon X \times \mathbb{R} \to X$ con $\Phi_0 = \mathrm{id}$ e con $\Phi_1 \circ \kappa_0 = \kappa_1$ su $\partial X \times [0, \delta]$. Ogni $\Phi_t$ è un diffeomorfismo di $X$ che fissa i punti di $\partial X$ e i punti esterni a un sottoinsieme compatto di $U$.
:::

::: proof
*Parte 1.* Ci servono due applicazioni vicino a $\partial X$: una proiezione su $\partial X$ e un'altezza al di sopra di $\partial X$.

*La proiezione.* La varietà $\partial X$ non ha bordo, quindi per il @thm:msrd-whitney è una sottovarietà chiusa di un certo $\mathbb{R}^K$. L'inclusione di $\partial X$ in $\mathbb{R}^K$ si prolunga a un'applicazione liscia $J \colon X \to \mathbb{R}^K$. In una carta verso un semispazio la si prolunga rendendola costante nell'ultima coordinata, e si sommano i prolungamenti locali con una partizione dell'unità. La @sec:trnv-approximation spiega perché $X$ ne ammetta una, anche con il suo bordo. Con la retrazione $\rho$ del @lem:trnv-retraction sia $r = \rho \circ J$. Questa applicazione è definita e liscia su un intorno aperto $O$ di $\partial X$, a valori in $\partial X$, e coincide con l'identità su $\partial X$.

*L'altezza.* Siano $(U_i, \varphi_i)$ delle carte che coprono $X$, e sia $(\psi_i)$ una partizione dell'unità subordinata. Sia $b_i$ l'ultima coordinata di $\varphi_i$ se $U_i$ incontra $\partial X$, e $b_i = 1$ altrimenti. Allora
$$ b = \sum_i \psi_i b_i \colon X \to [0, \infty) $$ {#eq:tubn-height}
è liscia, e $b = 0$ esattamente su $\partial X$. Se $v$ è un vettore in un punto di $\partial X$ che punta verso l'interno, allora $db(v) = \sum \psi_i \, db_i(v) > 0$.

*Un diffeomorfismo locale.* Sia $G = (r, b) \colon O \to \partial X \times [0, \infty)$. In $y \in \partial X$ il differenziale di $G$ è l'identità su $T_y\partial X$, e manda un vettore entrante in un vettore con ultima componente positiva. Quindi è un isomorfismo. Nelle carte $G$ si prolunga a un'applicazione liscia tra aperti di $\mathbb{R}^n$. Vicino a $y$ la $b$ prolungata è nulla solo sul bordo del semispazio, positiva da un lato e negativa dall'altro. Quindi per il teorema della funzione inversa $y$ ha un intorno aperto $W_y \subseteq O$ in $X$ che $G$ manda in modo diffeomorfo su un sottoinsieme aperto di $\partial X \times [0, \infty)$.

*Iniettiva vicino al bordo.* Scegli insiemi compatti $C_1, C_2, \dots$ che coprano $\partial X$, tali che ogni punto abbia un intorno che incontra solo un numero finito di essi. Sceglili abbastanza piccoli in modo che ogni $C_j$ sia contenuto in uno degli insiemi $W_y$, e chiama questo insieme $W_j$. Sia
$$ O' = \{ x \in O : x \in W_j \text{ per tutti gli } j \text{ con } r(x) \in C_j \} . $$ {#eq:tubn-injective-near}
Il complementare di $O'$ in $O$ è l'unione degli insiemi chiusi $r^{-1}(C_j) \setminus W_j$, e vicino a ogni punto ce ne sono solo un numero finito. Quindi $O'$ è aperto e contiene $\partial X$. Se $G(x) = G(x')$ con $x, x' \in O'$, allora $y = r(x) = r(x')$ sta in un certo $C_j$, quindi tutti e due i punti stanno in $W_j$, dove $G$ è iniettiva. Quindi $x = x'$, e $G$ è un diffeomorfismo da $O'$ su un insieme aperto.

*Il collare.* Per il @lem:trnv-small-function su $\partial X$ esiste una funzione liscia $\varepsilon \colon \partial X \to (0, \infty)$ tale che $G(O')$ contiene tutti gli $(y, s)$ con $0 \leq s < \varepsilon(y)$. Sia $\kappa(y, s) = (G|_{O'})^{-1}(y, \varepsilon(y) s)$ per $0 \leq s < 1$. Se è dato un intorno di $\partial X$, sostituisci $O$ con la sua intersezione con esso.

*Parte 2.* Usiamo il microscopio nella direzione di $s$. Per $s$ piccolo sia $\kappa_1^{-1}(\kappa_0(y, s)) = (p(y, s), q(y, s))$. Allora $p(y, 0) = y$ e $q(y, 0) = 0$, e $a(y) = \frac{\partial q}{\partial s}(y, 0)$ è positiva. Come nel @lem:tubn-microscope le applicazioni
$$ f_t(y, s) = \bigl( p(y, ts) , \ \tfrac1t \, q(y, ts) \bigr) \quad (0 < t \leq 1) , \qquad f_0(y, s) = (y, a(y)s) $$ {#eq:tubn-collar-microscope}
sono lisce in $(y, s, t)$, anche in $t = 0$. Sono diffeomorfismi da $\partial X \times [0, \delta_1)$ su aperti, per un certo $\delta_1 > 0$. Le applicazioni $(y, s) \mapsto (y, ((1 - t) + t \, a(y)) s)$ portano dall'identità a $f_0$. Rendi $\delta_1$ abbastanza piccolo che tutte le altezze lungo tutti e due i cammini siano minori di $1$, così che $\kappa_1$ sia definita lì. Percorriamo questi cammini da $f_1$ all'identità, con la gradino $h$ in ogni tratto. Si ottengono applicazioni $g_t$, $t \in \mathbb{R}$, lisce in tutte le variabili, con $g_t = f_1$ per $t \leq 0$ e $g_t(y, s) = (y, s)$ per $t \geq 1$. Tutte le $g_t$ fissano i punti $(y, 0)$.

La velocità dei punti $\kappa_1(g_t(y, s))$ è un campo liscio $V_t$. È definito su un intorno aperto del compatto $\partial X \times [0, 1]$ in $X \times \mathbb{R}$, poiché l'applicazione $(y, s, t) \mapsto (\kappa_1(g_t(y, s)), t)$ è un diffeomorfismo su un aperto. È nullo su $\partial X$. Moltiplica $V_t$ per una funzione liscia a supporto compatto in questo intorno, e pari a $1$ vicino a $\partial X \times [0, 1]$ dentro $U \times \mathbb{R}$. Per il @lem:tubn-time-flow il nuovo campo ha un flusso $\Phi$. Una curva che parte da un punto $\kappa_0(y, s) = \kappa_1(g_0(y, s))$ con $s$ piccolo resta per $0 \leq t \leq 1$ nella regione dove il fattore è $1$, per la compattezza di $\partial X$. Lì essa è $t \mapsto \kappa_1(g_t(y, s))$. Quindi $\Phi_1(\kappa_0(y, s)) = \kappa_1(y, s)$ per $s$ piccolo.
:::

La dimostrazione mostra due immagini di un'unica cosa. La funzione $b$ dell'@eq:tubn-height è un'altezza, e i suoi insiemi di livello vicino a $0$ sono le copie di $\partial X$ nel collare. L'@exr:tubn-collar-field costruisce un collare nel secondo modo, a partire da un campo che punta verso l'interno.

Un primo uso: l'inclusione di $X \setminus \partial X$ in $X$ è un'equivalenza di omotopia, poiché si può spingere $X$ verso l'interno lungo il collare.

## Incollare due varietà

Siano $X_1$ e $X_2$ due varietà $n$-dimensionali con bordo, e siano $B_1 \subseteq \partial X_1$ e $B_2 \subseteq \partial X_2$ unioni di componenti. Sia $\varphi \colon B_1 \to B_2$ un diffeomorfismo. Sull'unione disgiunta di $X_1$ e $X_2$ identifica ogni $y \in B_1$ con $\varphi(y) \in B_2$. Lo spazio quoziente è
$$ X = X_1 \cup_\varphi X_2 , $$ {#eq:tubn-glued}
il risultato dell'**incollaggio lungo il bordo** con $\varphi$. L'immagine di $B_1$ e $B_2$ è la *cucitura* $B$.

::: proposition prop:tubn-gluing (Incollaggio lungo un bordo) {lean="none: Mathlib has no collar of the boundary of a manifold"}
Siano $\kappa_1$ e $\kappa_2$ dei collari di $\partial X_1$ e $\partial X_2$.

1. Lo spazio $X$ è di Hausdorff e a base numerabile, e $X_1$ e $X_2$ sono sottospazi chiusi.
2. Esiste esattamente una struttura liscia su $X$ per cui $X_1 \setminus B_1$ e $X_2 \setminus B_2$ sono sottovarietà aperte e
$$ \kappa(y, s) = \kappa_1(y, -s) \text{ per } s \leq 0 , \qquad \kappa(y, s) = \kappa_2(\varphi(y), s) \text{ per } s \geq 0 $$ {#eq:tubn-bicollar}
è un diffeomorfismo da $B_1 \times (-1, 1)$ a un sottoinsieme aperto. Il bordo di $X$ è $(\partial X_1 \setminus B_1) \sqcup (\partial X_2 \setminus B_2)$, e $X_1$ e $X_2$ sono sottovarietà lisce con bordo.
3. Sia $B_1$ compatto e sia $U$ un intorno della cucitura. Per due scelte dei collari esiste un omeomorfismo $\Theta \colon X \to X$ che è un diffeomorfismo dalla prima alla seconda struttura liscia. Manda $X_1$ in $X_1$ e $X_2$ in $X_2$, ed è l'identità sulla cucitura e all'esterno di $U$. Se $X$ è orientata, $\Theta$ conserva l'orientazione.
4. Siano $X_1$ e $X_2$ orientati. Allora $X$ ammette un'orientazione che induce quelle date esattamente quando $\varphi$ inverte le orientazioni del bordo.
:::

::: proof
*Parte 1.* Un sottoinsieme di $X$ è aperto se le sue intersezioni con $X_1$ e $X_2$ sono aperte. L'applicazione $\kappa$ dell'@eq:tubn-bicollar è una biiezione su un intorno di $B$, ed è un omeomorfismo su questo aperto, poiché lo sono le sue restrizioni a $s \leq 0$ e $s \geq 0$. Quindi $X$ è localmente euclidea lungo $B$. Due punti all'esterno di $B$ hanno intorni disgiunti. Per un punto $\kappa(y, 0)$ e un punto $x \notin B$ prendi un insieme $\kappa(N \times (-\varepsilon, \varepsilon))$ la cui chiusura sia abbastanza piccola da non incontrare $x$. Due punti della cucitura sono separati dagli insiemi $\kappa(N \times (-1, 1))$. L'insieme $X_1$ è chiuso, poiché il suo complementare $X_2 \setminus B_2$ è aperto, e nello stesso modo $X_2$ è chiuso. Basi numerabili dei tre aperti $X_1 \setminus B_1$, $X_2 \setminus B_2$ e $\kappa(B_1 \times (-1, 1))$ danno una base di $X$.

*Parte 2.* Questi tre aperti coprono $X$, e ognuno di essi ha una struttura liscia. L'intersezione del terzo con il primo è $\kappa(B_1 \times (-1, 0))$, e lì tutte e due le strutture coincidono, poiché $\kappa_1$ è un diffeomorfismo. Lo stesso vale per il secondo. Quindi insieme danno un'unica struttura liscia, e non c'è altra scelta. In essa $X_1$ è, vicino alla cucitura, la parte $s \leq 0$ di un prodotto.

*Parte 3.* Sia $\kappa_i'$ la seconda scelta. Per il @thm:tubn-collar esistono dei diffeomorfismi $\Theta_i$ di $X_i$ con $\Theta_i \circ \kappa_i = \kappa_i'$ vicino a $B_i$. Fissano i punti di $\partial X_i$ e i punti all'esterno di $U$. Per ottenerli applica il teorema alla sottovarietà aperta di $X_i$ priva dell'altro bordo, il cui bordo è il compatto $B_i$. Allora $\Theta_1$ e $\Theta_2$ si combaciano in un omeomorfismo $\Theta$. Vicino alla cucitura esso manda $\kappa(y, s)$ in $\kappa'(y, s)$, quindi lì è un diffeomorfismo. Ogni $\Theta_i$ è il finale di un flusso che parte dall'identità, quindi conserva le orientazioni.

*Parte 4.* Sia $u$ la direzione di crescita di $s$ in un punto $y$ della cucitura, e sia $w = (w_1, \dots, w_{n-1})$ una base di $T_yB_1$. In $X_1$ la direzione $u$ punta verso l'esterno, quindi per la @def:stk-boundary-orientation la coppia $(u, w)$ è positiva in $X_1$ esattamente quando $w$ è positiva in $\partial X_1$. In $X_2$ la direzione uscente è $-u$. Quindi $(u, w)$ è positiva in $X_2$ esattamente quando $d\varphi(w)$ è negativa in $\partial X_2$. Le due orientazioni coincidono attraverso la cucitura esattamente quando $\varphi$ manda basi positive in basi negative. Per $n = 1$ lo stesso vale con i segni dei punti al posto delle basi.
:::

La stessa costruzione e la stessa dimostrazione funzionano se $B_1$ e $B_2$ sono unioni disgiunte di componenti del bordo di un'unica varietà.

La struttura liscia in sé dipende dai collari, e solo la sua classe a meno di diffeomorfismi non dipende. Per esempio, incolla due semi-cilindri $S^1 \times [0, \infty)$ con l'identità della circonferenza, e usa il collare $\kappa_2(y, s) = (y + s, s)$ da un lato, con $y$ l'angolo. Una retta su cui $y$ è costante non è allora una curva liscia sulla cucitura. L'applicazione $\Theta$ raddrizza la figura.

Se tagliamo una varietà in due pezzi, l'incollaggio ce la restituisce.

::: corollary cor:tubn-cut (Taglio e ricomposizione) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $M$ una varietà $n$-dimensionale senza bordo che è l'unione di due sottoinsiemi chiusi $X_1$ e $X_2$. Sia tutti e due sottovarietà $n$-dimensionali con lo stesso bordo $B = X_1 \cap X_2$, e sia $B$ compatto. Allora $M$ è diffeomorfa a $X_1 \cup_{\mathrm{id}} X_2$, con un'applicazione che manda ogni pezzo in se stesso ed è l'identità all'esterno di un dato intorno di $B$. Se $M$ è orientata, l'applicazione conserva l'orientazione, dove $X_1$ e $X_2$ hanno le orientazioni indotte da $M$.
:::

::: proof
In ogni punto di $B$ i vettori che puntano dentro $X_2$ formano un insieme convesso. Quindi una partizione dell'unità dà un campo vettoriale lungo $B$ che punta dentro $X_2$ ovunque, e banalizza il fibrato normale di $B$. Per il @thm:tubn-tubular esiste un tubo $e \colon B \times (-1, 1) \to M$ le cui curve $s \mapsto e(y, s)$ entrano in $X_2$ in $s = 0$. Non incontrano più $B$, quindi $e(y, s)$ sta in $X_2$ esattamente per $s \geq 0$, e in $X_1$ esattamente per $s \leq 0$. Quindi $\kappa_1(y, s) = e(y, -s)$ e $\kappa_2(y, s) = e(y, s)$ sono dei collari. Per questi collari $\kappa = e$ nell'@eq:tubn-bicollar, e l'identità è un diffeomorfismo da $M$ a $X_1 \cup_{\mathrm{id}} X_2$. Per altri collari aggiungi l'applicazione $\Theta$ della @prop:tubn-gluing. L'identità e $\Theta$ conservano l'orientazione.
:::

Se $M$ ha un bordo che non incontra $B$, la stessa dimostrazione funziona in $M \setminus \partial M$.

## Applicazioni di incollaggio diverse

::: proposition prop:tubn-isotopic-gluing (Applicazioni di incollaggio isotope) {lean="none: Mathlib has no collar of the boundary of a manifold"}
Siano $X_1$, $X_2$, $B_1$ e $B_2$ come sopra, con $B_1$ compatto, e siano $\varphi_0, \varphi_1 \colon B_1 \to B_2$ dei diffeomorfismi.

1. Se $\varphi_0$ e $\varphi_1$ sono isotope attraverso diffeomorfismi, esiste un diffeomorfismo da $X_1 \cup_{\varphi_0} X_2$ a $X_1 \cup_{\varphi_1} X_2$ che è l'identità su $X_1$ e all'esterno di un dato intorno di $B_2$ in $X_2$.
2. Siano $X_1'$, $X_2'$, $B_1'$ e $B_2'$ un secondo insieme di dati di questo tipo, e siano $\varphi \colon B_1 \to B_2$ e $\varphi' \colon B_1' \to B_2'$ dei diffeomorfismi. Siano $\alpha \colon X_1 \to X_1'$ e $\beta \colon X_2 \to X_2'$ dei diffeomorfismi con $\alpha(B_1) = B_1'$ e $\beta(B_2) = B_2'$. Se $\varphi' \circ \alpha = \beta \circ \varphi$ su $B_1$, allora $X_1 \cup_\varphi X_2$ e $X_1' \cup_{\varphi'} X_2'$ sono diffeomorfe. Se tutte e due queste varietà sono orientate e $\alpha$ e $\beta$ conservano le orientazioni, lo conserva anche il diffeomorfismo.
:::

::: proof
*Parte 1.* Sia $\varphi_t$ l'isotopia, costante in $t$ per $t \leq 0$ e per $t \geq 1$. Allora $\psi_t = \varphi_t \circ \varphi_0^{-1}$ è un'isotopia di $B_2$ dall'identità a $\varphi_1 \circ \varphi_0^{-1}$. Sia $0 < \delta < 1$. Definisci $\Psi \colon X_2 \to X_2$ sul collare come
$$ \Psi(\kappa_2(y, s)) = \kappa_2\bigl( \psi_{2 - 3s/\delta}(y), \ s \bigr) \qquad \text{per } y \in B_2 , $$ {#eq:tubn-collar-twist}
e come l'identità altrove. È $\varphi_1 \circ \varphi_0^{-1}$ su ogni copia di $B_2$ con $s \leq \delta/3$, e l'identità per $s \geq 2\delta/3$. Quindi $\Psi$ è un diffeomorfismo di $X_2$. L'identità di $X_1$ e $\Psi$ si incollano: un punto $y \in B_1$ è identificato con $\varphi_0(y)$ a sinistra, e $\Psi(\varphi_0(y)) = \varphi_1(y)$ è identificato con $y$ a destra. Vicino alla cucitura questa applicazione manda $\kappa_2(\varphi_0(y), s)$ in $\kappa_2(\varphi_1(y), s)$. Quindi rispetta le applicazioni @eq:tubn-bicollar ed è liscia.

*Parte 2.* Se $y \in B_1$ è identificato con $\varphi(y)$, allora $\alpha(y)$ è identificato con $\varphi'(\alpha(y)) = \beta(\varphi(y))$. Quindi $\alpha$ e $\beta$ si combaciano in un omeomorfismo. È un diffeomorfismo se $X_1' \cup_{\varphi'} X_2'$ ha la struttura liscia dei collari $\alpha \circ \kappa_1 \circ (\alpha^{-1} \times \mathrm{id})$ e $\beta \circ \kappa_2 \circ (\beta^{-1} \times \mathrm{id})$ di $B_1'$ e $B_2'$. Per la parte 3 della @prop:tubn-gluing questa struttura è diffeomorfa a qualsiasi altra, con un'applicazione che conserva l'orientazione.
:::

::: example ex:tubn-solid-tori (Due tori solidi)
Sia $V = D^2 \times S^1$, con punti $(z, w) \in \mathbb{C}^2$, $|z| \leq 1$, $|w| = 1$. Il suo bordo è il toro con gli angoli $\alpha$ di $z$ e $\beta$ di $w$. La curva $\beta = 0$, un *meridiano*, limita un disco in $V$. Una matrice a interi $A$ con determinante $\pm 1$ dà un diffeomorfismo del toro,
$$ \varphi_A(\alpha, \beta) = (a\alpha + b\beta, \ c\alpha + d\beta) , \qquad A = \begin{pmatrix} a & b \\ c & d \end{pmatrix} . $$ {#eq:tubn-torus-matrix}
Incolla due copie $V_1$ e $V_2$ di $V$ con $\varphi_A \colon \partial V_1 \to \partial V_2$ per ottenere una 3-varietà chiusa $M_A$. Il meridiano di $V_1$ va in una curva con angoli $(a\alpha, c\alpha)$.

*Contano solo $a$ modulo $c$ e $|c|$, a meno del segno di $a$.* Le applicazioni $(z, w) \mapsto (zw^m, w)$, $(\bar{z}, w)$ e $(z, \bar{w})$ sono diffeomorfismi di $V$. Sul bordo sono le matrici $\begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$, $\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$. Per la parte 2 della @prop:tubn-isotopic-gluing possiamo moltiplicare $A$ per esse da tutte e due le parti. Moltiplicando a destra cambiano la seconda colonna in un'altra qualsiasi che completi $(a, c)$ con determinante $\pm 1$, e cambiano il segno della prima colonna. Moltiplicando a sinistra cambiano $a$ in $a + mc$ e cambiano i segni di $a$ e $c$. Quindi possiamo supporre $c \geq 0$.

*$c = 0$.* Allora $a = \pm 1$, e possiamo prendere $A = I$. Due copie di $D^2 \times S^1$ incollate con l'identità danno $S^2 \times S^1$, poiché due dischi incollati con l'identità della circonferenza danno $S^2$.

*$c = 1$.* Possiamo prendere $a = 0$ e $\varphi_A(\alpha, \beta) = (\beta, \alpha)$. La sfera $S^3$ delle coppie con $|z_1|^2 + |z_2|^2 = 1$ è l'unione dei tori solidi $|z_1| \leq |z_2|$ e $|z_2| \leq |z_1|$. Il primo ha coordinate $z = z_1/|z_2|$ e $w = z_2/|z_2|$, il secondo $z = z_2/|z_1|$ e $w = z_1/|z_1|$. Sul toro comune il cambio di coordinate scambia i due angoli. Quindi $M_A \cong S^3$ per il @cor:tubn-cut e la parte 2 della @prop:tubn-isotopic-gluing.

*$c = m \geq 2$.* Sia $\zeta = e^{2\pi i/m}$, sia $r$ primo rispetto a $m$, e sia $rs \equiv 1$ modulo $m$. Lo spazio lenticolare $L(m, r)$ è il quoziente di $S^3$ per le applicazioni $(z_1, z_2) \mapsto (\zeta^k z_1, \zeta^{kr} z_2)$ (@prop:covr-lens). Rispettano i due tori solidi. Nel primo l'applicazione $(z, w) \mapsto (zw^{-s}, w^m)$ assume lo stesso valore esattamente nei punti di un'orbita, quindi dà un diffeomorfismo dal quoziente del toro solido a $V$. Nel secondo il gruppo agisce per $(z, w) \mapsto (\zeta^{kr}z, \zeta^k w)$, e usiamo $(z, w) \mapsto (zw^{-r}, w^m)$. Con gli angoli $\theta_1$ e $\theta_2$ di $z_1$ e $z_2$ le nuove coordinate sono $(\alpha, \beta) = (\theta_1 - s\theta_2, m\theta_2)$ e $(\alpha', \beta') = (\theta_2 - r\theta_1, m\theta_1)$. Quindi
$$ \begin{pmatrix} \alpha' \\ \beta' \end{pmatrix} = \begin{pmatrix} -r & (1 - rs)/m \\ m & s \end{pmatrix} \begin{pmatrix} \alpha \\ \beta \end{pmatrix} . $$ {#eq:tubn-lens-matrix}
Quindi, per lo stesso motivo, $M_A \cong L(m, r)$ per ogni $A$ con $c = \pm m$ e $a \equiv \pm r$ modulo $m$.

Il gruppo fondamentale conferma questo. Per il teorema di Seifert e van Kampen, $\pi_1(M_A)$ è il gruppo $\mathbb{Z}$ di $V_2$ con una relazione, data dal disco di $V_1$ incollato lungo una curva della classe $c$. Quindi è $\mathbb{Z}/c$: banale, $\mathbb{Z}$, oppure $\mathbb{Z}/m$. Per esempio, $A = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$ dà $L(2, 1) = \mathbb{R}P^3$.
:::

Il determinante ha il seguente significato. Se tutte e due le copie di $V$ hanno la stessa orientazione, una matrice con determinante $-1$ inverte l'orientazione del bordo, e la parte 4 della @prop:tubn-gluing dà un'orientazione di $M_A$. Se il determinante è $1$, come per l'ultima matrice, dai a una delle due copie l'orientazione opposta.

## Il doppio

::: definition def:tubn-double (Doppio) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Il **doppio di una varietà** $X$ con bordo è $D(X) = X \cup_{\mathrm{id}} X$, due copie di $X$ incollate con l'identità di $\partial X$.
:::

Il doppio di $X$ è una varietà senza bordo, ed è compatto se $X$ è compatta. Lo scambio delle due copie è un diffeomorfismo di $D(X)$ i cui punti fissi formano la cucitura, se tutte e due le copie usano lo stesso collare. Un'orientazione di $X$ e quella opposta sulla seconda copia danno un'orientazione di $D(X)$. Per esempio, $D(D^n) = S^n$, e il doppio dell'anello $S^1 \times [0, 1]$ è il toro. Il doppio del nastro di Möbius è la bottiglia di Klein (@exr:tubn-double-mobius). Il doppio incorpora ogni varietà con bordo in una varietà senza bordo della stessa dimensione.

::: check chk:tubn-gluing
1. Trova un collare della palla chiusa $D^n$, e una funzione altezza $b$ come nell'@eq:tubn-height.
2. Incolla i due estremi di $[0, 1] \times S^1$ tra loro con $(1, w) \mapsto (0, w)$, e con $(1, w) \mapsto (0, \bar{w})$. Quali superfici ottieni? Quale applicazione di incollaggio rispetta la regola dell'orientazione?
3. Quale varietà è $M_A$ nell'@ex:tubn-solid-tori per $A = \begin{pmatrix} 7 & 3 \\ 2 & 1 \end{pmatrix}$?
4. Dove la dimostrazione della parte 3 della @prop:tubn-gluing usa che $B_1$ è compatto?
:::
