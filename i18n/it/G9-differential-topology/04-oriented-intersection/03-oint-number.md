---
title: Il numero
source: content/G9-differential-topology/04-oriented-intersection/03-oint-number.md
source_hash: "28b0d09c"
translator: agent
reviewed_by: ""
---

Ora contiamo i punti con i loro segni. Le dimostrazioni seguono il Capitolo 3, e l'@eq:oint-sum-zero sostituisce il numero pari di punti terminali.

## La definizione

::: definition def:oint-intersection-number (Numero di intersezione orientato) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $X$ una varietà compatta orientata e $N$ una varietà, tutte e due senza bordo. Sia $Z \subseteq N$ una sottovarietà senza bordo che è un insieme chiuso di $N$, con fibrato normale orientato, e sia $\dim X + \dim Z = \dim N$. Sia $f \colon X \to N$ continua. Scegli un'applicazione liscia $g$ omotopa a $f$ e trasversale a $Z$. Il **numero di intersezione orientato** di $f$ e $Z$ è
$$ I(f, Z) = \sum_{x \in g^{-1}(Z)} \operatorname{sign}(x) \in \mathbb{Z} , $$ {#eq:oint-number}
dove $\operatorname{sign}(x)$ è l'orientazione di controimmagine del punto $x$. Per una sottovarietà compatta orientata $S \subseteq N$ con $\dim S + \dim Z = \dim N$ e la sua inclusione $i$, scriviamo $S \cdot Z = I(i, Z)$.
:::

Una tale $g$ esiste, e $g^{-1}(Z)$ è un insieme finito, per le ragioni date dopo la @def:mint-intersection-number. Se è vuoto, la somma è $0$. Modulo $2$ i segni scompaiono, quindi $I(f, Z) \equiv I_2(f, Z)$. Una nuova orientazione di $X$ cambia il segno del numero, e lo stesso vale per una nuova orientazione del fibrato normale.

*Che cosa deve essere orientato?* La definizione richiede $X$ e il fibrato normale di $Z$, e nessuna orientazione di $N$. Nella maggior parte dei casi $N$ e $Z$ sono orientate. Allora il fibrato normale ha l'orientazione della @def:oint-preimage-orientation, e il segno è quello dell'@eq:oint-sign.

::: theorem thm:oint-homotopy (Il numero è un invariante di omotopia) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $X$, $N$ e $Z$ come nella @def:oint-intersection-number.

1. Se $g_0, g_1 \colon X \to N$ sono lisce, omotope e trasversali a $Z$, allora le somme @eq:oint-number per $g_0$ e $g_1$ sono uguali.
2. Quindi $I(f, Z)$ è ben definito, e applicazioni continue omotope hanno lo stesso numero.
:::

::: proof
La dimostrazione del @thm:mint-homotopy dà un'applicazione liscia $H \colon [0, 1] \times X \to N$ con $H \pitchfork Z$ che coincide con $g_0$ su $\{0\} \times X$ e con $g_1$ su $\{1\} \times X$. L'insieme $W = H^{-1}(Z)$ è una varietà compatta di dimensione $1$, e per la @def:oint-preimage-orientation è orientata. Come bordo orientato, $\partial([0, 1] \times X) = \{1\} \times X - \{0\} \times X$. Quindi per il @lem:oint-boundary-sign e l'@eq:oint-sum-zero
$$ 0 = \sum_{x \in (\partial H)^{-1}(Z)} \operatorname{sign}(x) = \sum_{x \in g_1^{-1}(Z)} \operatorname{sign}(x) - \sum_{x \in g_0^{-1}(Z)} \operatorname{sign}(x) . $$
La parte 2 segue come nel Capitolo 3: due applicazioni che la definizione ammette per $f$ sono omotope.
:::

La @fig:oint-cancel mostra la curva $W$. Un arco da un lato all'altro unisce due punti dello stesso segno. Un arco che ritorna al suo lato unisce due punti di segno opposto. Quindi i punti possono annullarsi solo a coppie $+1$, $-1$.

::: figure fig:oint-cancel {fig=g9-oint-cancel width=0.85}
La curva $W = H^{-1}(Z)$ in $[0, 1] \times X$, dove $X$ è un arco di circonferenza e $Z$ ha codimensione $1$. È orientata in modo che il vettore normale, che punta verso l'alto in un punto $+1$ e verso il basso in un punto $-1$, e la direzione di $W$ formino una base positiva. I punti $+1$ e $-1$ dell'arco inferiore si annullano.
:::

::: theorem thm:oint-boundary (Applicazioni che si prolungano) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $V$ una varietà compatta orientata con bordo $X = \partial V$, munito dell'orientazione del bordo. Siano $N$ e $Z$ come nella @def:oint-intersection-number. Se $f \colon X \to N$ si prolunga a un'applicazione continua $F \colon V \to N$, allora $I(f, Z) = 0$.
:::

::: proof
Come nella dimostrazione del @thm:mint-boundary, $F$ è omotopa a un'applicazione liscia $H \colon V \to N$ con $H \pitchfork Z$ e $\partial H \pitchfork Z$, e $\partial H$ è omotopa a $f$. L'insieme $H^{-1}(Z)$ è una varietà compatta orientata di dimensione $1$. Per il @lem:oint-boundary-sign e l'@eq:oint-sum-zero, i segni dei punti di $(\partial H)^{-1}(Z)$ hanno somma $0$.
:::

::: example ex:oint-torus (Curve rette sul toro)
Sia $f$ un laccio di classe $(a, b)$ su $T^2 = \mathbb{R}^2/\mathbb{Z}^2$, e $Z_{(c, d)}$ l'immagine della retta per $\mathbf{0}$ e $(c, d)$ con questa direzione, come nell'@ex:mint-torus. Per $ad - bc \neq 0$ il laccio retto ha $|ad - bc|$ intersezioni con $Z_{(c, d)}$. In ognuna di esse il segno è quello di $\det \begin{pmatrix} a & c \\ b & d \end{pmatrix}$. Se $ad - bc = 0$, una traslazione del laccio non incontra $Z_{(c, d)}$. Quindi
$$ I(f, Z_{(c, d)}) = ad - bc . $$ {#eq:oint-torus}
Il parallelo piegato della @fig:oint-opening (b) ha classe $(1, 0)$, e il meridiano ha classe $(0, 1)$. Il numero è $1$, come abbiamo contato.
:::

## Due applicazioni e lo scambio dei fattori

Spesso si vuole scambiare i due oggetti che si incontrano. La regola richiede una riga per i sottospazi: $B \oplus A = (-1)^{ab} A \oplus B$. Per le classi di omotopia di applicazioni si passa alla diagonale, come nel Capitolo 3. La diagonale $\Delta \subset N \times N$ ha l'orientazione di $N$ con $z \mapsto (z, z)$.

::: proposition prop:oint-symmetry (Due applicazioni, e lo scambio) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Siano $X$ e $Y$ compatte e $N$ una varietà, tutte orientate e senza bordo, con $\dim X = p$, $\dim Y = q$ e $p + q = \dim N = n$. Per le applicazioni continue $f \colon X \to N$ e $g \colon Y \to N$ sia
$$ I(f, g) = (-1)^{q} \, I(f \times g, \Delta) . $$ {#eq:oint-two-maps}

1. Il numero dipende solo dalle classi di omotopia di $f$ e $g$. Se $f$ e $g$ sono lisce e $f \times g \pitchfork \Delta$, è la somma sulle coppie $(x, y)$ con $f(x) = g(y) = z$ del segno di $df_x(T_xX) \oplus dg_y(T_yY)$ in $T_zN$.
2. $I(g, f) = (-1)^{pq} I(f, g)$.
3. Se $g$ è l'inclusione di una sottovarietà compatta orientata $Z$, allora $I(f, g) = I(f, Z)$. Quindi $Z \cdot S = (-1)^{pq} S \cdot Z$ per sottovarietà compatte orientate delle dimensioni $p$ e $q$.
4. Se $S$ è una sottovarietà compatta orientata di dimensione dispari $p$ e $n = 2p$, allora $S \cdot S = 0$.
:::

::: proof
1. La prima affermazione è il @thm:oint-homotopy. Siano $A$ e $B$ le matrici di $df_x$ e $dg_y$ in basi positive. Per l'@eq:oint-sign il segno di $(x, y)$ in $I(f \times g, \Delta)$ è quello del determinante della matrice con colonne $(A, \mathbf{0})$, $(\mathbf{0}, B)$ e $(I, I)$. Sottrai le $n$ righe inferiori dalle superiori:
$$ \det \begin{pmatrix} A & 0 & I \\ 0 & B & I \end{pmatrix} = \det \begin{pmatrix} A & -B & 0 \\ 0 & B & I \end{pmatrix} = \det \begin{pmatrix} A & -B \end{pmatrix} = (-1)^q \det \begin{pmatrix} A & B \end{pmatrix} . $$ {#eq:oint-diagonal-det}
Il fattore $(-1)^q$ nella definizione annulla questo segno.

2. Sia $\tau(u, v) = (v, u)$ su $N \times N$ e $\sigma(x, y) = (y, x)$ su $X \times Y$. Allora $\tau \circ (f \times g) = (g \times f) \circ \sigma$. L'applicazione $\tau$ è l'identità su $\Delta$, e moltiplica l'orientazione di $N \times N$ per $(-1)^{n^2} = (-1)^n$. Quindi moltiplica l'orientazione del fibrato normale di $\Delta$ per $(-1)^n$, e $I(\tau \circ (f \times g), \Delta) = (-1)^n I(f \times g, \Delta)$. L'applicazione $\sigma$ moltiplica le orientazioni per $(-1)^{pq}$, quindi $I((g \times f) \circ \sigma, \Delta) = (-1)^{pq} I(g \times f, \Delta)$. Insieme
$$ I(g, f) = (-1)^p I(g \times f, \Delta) = (-1)^{p + pq + n} I(f \times g, \Delta) = (-1)^{p + q + n + pq} I(f, g) , $$
e $p + q + n = 2n$ è pari.

3. Rendi $f$ trasversale a $Z$. Per la dimostrazione della @prop:mint-symmetry, $f \times g$ è trasversale a $\Delta$, e i punti $(x, z)$ corrispondono ai punti di $f^{-1}(Z)$. Per la parte 1 e l'@eq:oint-sign anche i segni coincidono. La seconda affermazione è la parte 2 per le due inclusioni.

4. Per la parte 2 il numero $S \cdot S = I(i, i)$ è uguale a $(-1)^{p^2} S \cdot S = - S \cdot S$.
:::

Il numero $S \cdot S$ è l'autointersezione di $S$. Per calcolarlo, sposta una copia di $S$ finché è trasversale all'altra. La parte 4 richiede tutte le sue ipotesi. Una curva chiusa in una superficie orientata ha $C \cdot C = 0$. L'asse di un nastro di Möbius ha numero $1$ modulo $2$ per la @prop:mint-one-sided, e lì l'intero non è definito. In dimensione $4$ l'autointersezione di una superficie può essere qualsiasi intero.

::: example ex:oint-projective-plane (Rette e coniche nel piano proiettivo complesso)
Gli spazi vettoriali complessi hanno un'orientazione naturale: per una base $v_1, \dots, v_m$ su $\mathbb{C}$ la base $v_1, iv_1, \dots, v_m, iv_m$ è positiva. Un cambio di base complesso $A$ ha determinante reale $|\det A|^2 > 0$, quindi questo non dipende dalla base. Se $A \oplus B$ è una somma di sottospazi complessi, allora le orientazioni sono compatibili. Quindi *sottovarietà complesse trasversali di dimensioni complementari si incontrano con segno $+1$ in ogni punto*.

In $\mathbb{C}P^2$ sia $L$ la retta $y = 0$ e $L'$ la retta $x = 0$, nelle coordinate $[x, y, z]$. Si incontrano solo in $[0, 0, 1]$, e sono trasversali lì. Il gruppo $\mathrm{GL}(3, \mathbb{C})$ è connesso per archi, quindi l'inclusione di $L$ è omotopa a un'applicazione con immagine $L'$. Quindi $L \cdot L = L \cdot L' = 1$. Sia $C$ la conica $xz = y^2$. È una curva liscia: vicino a $z \neq 0$ è il grafico $x = y^2$ per $z = 1$, e vicino a $x \neq 0$ il grafico $z = y^2$. Incontra $L$ in $[1, 0, 0]$ e $[0, 0, 1]$. Le tangenti lì sono le rette $z = 0$ e $x = 0$, che non sono $L$. Quindi $C \cdot L = 2$.
:::

## Il grado come numero di intersezione

Sia $X$ compatta e orientata senza bordo, e sia $N$ connessa e orientata, con $\dim X = \dim N = n$. Per $y \in N$ con segno $+1$ abbiamo il numero $I(f, \{y\})$. È la somma dei segni di $\det df_x$ sui punti $x$ con $f(x) = y$, se $f$ è liscia con $y$ valore regolare. Per la parte 3 della @prop:oint-symmetry è $I(f, c_y)$ per l'applicazione $c_y$ da un punto a $y$. Un cammino in $N$ da $y$ a $y'$ è un'omotopia da $c_y$ a $c_{y'}$, quindi il numero non dipende da $y$. Lo chiamiamo il [[degree-of-smooth-map|grado]] $\deg f$. Il lemma successivo dice che questo è il grado che conosciamo da G4 e da G5.

::: lemma lem:oint-degree-homology (Tre definizioni del grado) {lean="none: Mathlib has no degree of maps between manifolds"}
Siano $M$ e $N$ varietà compatte, connesse, orientate, senza bordo, di dimensione $n \geq 1$, e sia $f \colon M \to N$ continua.

1. Se $f$ è liscia, allora $\deg f$ è il grado della @def:drc-degree, quindi $\int_M f^* \omega = \deg f \int_N \omega$ per tutte le $n$-forme $\omega$ su $N$.
2. In $H_n(N)$ si ha $f_*[M] = \deg f \cdot [N]$, per le classi fondamentali delle orientazioni.
:::

::: proof
1. Per il @thm:pou-sard esiste un valore regolare $y$. Per la @prop:drc-degree-count il grado di G4 è la somma dei segni di $\det df_x$ su $f^{-1}(y)$, e questo è $I(f, \{y\})$.

2. Tutti e due i membri dipendono solo dalla classe di omotopia di $f$, quindi sia $f$ liscia, con un valore regolare $y$ e $f^{-1}(y) = \{x_1, \dots, x_r\}$. Scegli palle aperte disgiunte $B_i$ attorno agli $x_i$ che $f$ applicazione in modo diffeomorfo su insiemi aperti. Come nella dimostrazione del @lem:cell-local-sum per le sfere, $H_n(M, M \setminus f^{-1}(y))$ è la somma diretta dei gruppi $H_n(M \mid x_i)$, e $[M]$ va nella somma delle orientazioni locali $\mu_{x_i}$, che le carte positive danno. In carte $f$ è omotopa all'applicazione lineare $df_{x_i}$ vicino a $x_i$, con $f(t\mathbf{x})/t$, senza altri zeri lungo il cammino. Un isomorfismo lineare $A$ agisce su $H_n(\mathbb{R}^n \mid \mathbf{0})$ con il segno di $\det A$: il gruppo $GL_n(\mathbb{R})$ ha due componenti per archi, e una riflessione agisce con $-1$ (@thm:cell-degree-properties). Quindi $f_*$ manda $\mu_{x_i}$ in $\operatorname{sign}(\det df_{x_i}) \, \mu_y$. Quindi $f_*[M]$ va in $\deg f \cdot \mu_y$ in $H_n(N \mid y) \cong \mathbb{Z}$, e $[N]$ va in $\mu_y$. Per il @thm:pdual-fundamental-class il gruppo $H_n(N)$ è generato da $[N]$, quindi l'affermazione segue.
:::

Quindi $\deg(g \circ f) = \deg g \cdot \deg f$, e l'identità ha grado $1$. Se $N$ è connessa ma non orientabile, possiamo comunque orientare $T_yN$ in un punto e contare. Il numero è allora $0$. Prendi un laccio da $y$ a $y$ che inverte l'orientazione. I diffeomorfismi $\phi_t$ nella dimostrazione del @lem:oint-move-points possono trasportare $y$ e l'orientazione di $T_yN$ lungo questo laccio. Le applicazioni $f$ e $\phi_1 \circ f$ sono omotope, quindi hanno lo stesso conteggio in $y$. Ma i segni di $\phi_1 \circ f$ sono opposti a quelli di $f$, quindi il conteggio è anche il suo opposto. Per la proiezione $S^2 \to \mathbb{R}P^2$ le due controimmagini di un punto sono antipodali, e hanno segni opposti, poiché l'applicazione antipodale di $S^2$ ha grado $-1$.

## Il grado di una direzione

Per il resto del capitolo ci serve il grado della direzione di un'applicazione in $\mathbb{R}^{n+1}$. Il caso $n = 0$ è ammesso. La sfera $S^0 = \{1, -1\}$ non è connessa. Definiamo il grado di un'applicazione da un insieme finito di punti segnati in $S^0$ come la somma dei segni dei punti che vanno in $1$.

::: lemma lem:oint-direction (Il grado sul bordo) {lean="none: Mathlib has no degree of maps between manifolds"}
Sia $W$ una varietà compatta orientata di dimensione $n + 1 \geq 1$ con bordo. Sia $F \colon W \to \mathbb{R}^{n+1}$ continua, senza zeri su $\partial W$ e con un numero finito di zeri $p_1, \dots, p_r$. Siano $B_1, \dots, B_r$ palle chiuse disgiunte in carte, con $p_i$ dentro $B_i$ e $B_i$ dentro $W \setminus \partial W$. Sia $u = F/|F|$.

1. $\deg \bigl( u|_{\partial W} \bigr) = \sum_i \deg \bigl( u|_{\partial B_i} \bigr)$, dove $\partial W$ e $\partial B_i$ sono orientate come bordi.
2. Se $F$ è liscia vicino a $p_i$ e $dF_{p_i}$ è invertibile, allora $\deg(u|_{\partial B_i})$ è il segno di $\det dF_{p_i}$ in una base positiva di $T_{p_i}W$.
:::

::: proof
1. Togli gli interni delle palle da $W$. Il resto $W'$ è una varietà compatta orientata, e il suo bordo orientato è $\partial W - \partial B_1 - \dots - \partial B_r$. L'applicazione $u$ è definita su $W'$. Per il @thm:oint-boundary con $Z = \{y\}$ in $S^n$, il numero di $u|_{\partial W'}$ e $y$ è $0$. Per $n = 0$ prendi $y = 1$.

2. Per la parte 1 per la varietà $B_i$, possiamo prendere una piccola palla rotonda attorno a $p_i = \mathbf{0}$ in una carta positiva. Sia $A = dF_{\mathbf{0}}$, e sia $c > 0$ il minimo di $|A\mathbf{v}|$ per $|\mathbf{v}| = 1$. Per $\mathbf{x} \neq \mathbf{0}$ piccolo si ha $|F(\mathbf{x}) - A\mathbf{x}| < c|\mathbf{x}|$, quindi $(1 - t) F(\mathbf{x}) + tA\mathbf{x}$ non è $\mathbf{0}$ per $t \in [0, 1]$. Quindi $u$ è omotopa ad $A\mathbf{x}/|A\mathbf{x}|$ su una piccola sfera. Il gruppo delle matrici con determinante positivo è connesso per archi. Quindi possiamo sostituire $A$ con $I$ se $\det A > 0$, e con la matrice diagonale $R$ con elementi $-1, 1, \dots, 1$ se $\det A < 0$. L'identità di $S^n$ ha grado $1$, e $R$ ha grado $-1$: sopra il punto $\mathbf{e}_{n+1}$, o $1$ per $n = 0$, c'è un punto, e ha segno $-1$.
:::

::: check chk:oint-number
1. Un'applicazione $f \colon S^2 \to S^2$ ha un valore regolare con tre controimmagini. Quali gradi sono possibili?
2. Due superfici orientate $S$ e $T$ in una varietà orientata di dimensione $4$ sono trasversali. Come sono correlati $S \cdot T$ e $T \cdot S$? E per due curve in una superficie orientata?
3. Sia $W$ un disco con due buchi, e sia $u \colon \partial W \to S^1$ con grado $2$ sulla circonferenza esterna. Le due circonferenze interne sono percorse anch'esse in senso antiorario, con gradi $5$ e $d$. Per quali $d$ l'applicazione $u$ può prolungarsi a $W$?
:::
