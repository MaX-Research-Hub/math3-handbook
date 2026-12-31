---
title: Soluzioni
source: content/G17-geometric-group-theory/10-mapping-class-groups/solutions.md
source_hash: "ace5aa01"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mcgs-opening
1. Vale $T^{-1}(\theta, t) = (\theta - t, t)$. Lungo il percorso dalla circonferenza esterna a quella interna $t$ decresce da $1$ a $0$, quindi l'angolo cresce. Chi cammina verso il centro nella direzione degli angoli crescenti gira a destra. Quindi $T^{-1}$ gira a destra, da qualunque parte arrivi.
2. Lungo il segmento l'angolo cresce da $\theta$ a $\theta + 3$. Quindi l'intero è $3$.
:::

::: answer chk:mcgs-curves
1. Qui $\binom pq = \binom32$. Con $a = \binom10$ ottieni $|3 \cdot 0 - 2 \cdot 1| = 2$ intersezioni, mentre con $b = \binom01$ ne ottieni $|3 \cdot 1 - 2 \cdot 0| = 3$.
2. Nessuna. Una curva divide la sfera in due dischi. Uno dei due contiene al più uno dei tre punti marcati.
:::

::: answer chk:mcgs-definition
1. L'applicazione $-1$ inverte la direzione di ogni curva. Agisce su $H_1(\mathbb{T})$ come $-1$, mentre l'identità agisce come $1$. L'azione sulle curve senza direzione non vede la differenza.
2. Due tipi. I pezzi hanno generi $1$ e $3$, oppure $2$ e $2$. Per la parte 3 della @prop:mcgs-change sono i generi a decidere. Un pezzo di genere $0$ sarebbe un disco.
:::

::: answer chk:mcgs-twists
1. $T_a^3(b) = 3a + b$ e $T_a^{-1}(b) = b - a$. Per l'@eq:mcgs-algebraic incontrano $b$ almeno $3$ volte e una volta. La formula dà $|3| \cdot 1^2 = 3$ e $|-1| \cdot 1^2 = 1$.
2. $i(T_a^2(b), b) = 2 \cdot 3^2 = 18$.
:::

::: answer chk:mcgs-generators
1. Il @thm:mcgs-birman richiede una caratteristica di Eulero negativa, e $2 - 2g - n = 0$ per $(1, 0)$. Non è un problema, perché il @thm:mcgs-torus dà direttamente il gruppo per $(1, 1)$.
2. Le due curve si incontrano due volte, con segni uguali. Tra due intersezioni $b$ va verso destra di $1$ e sale di $\frac12$. Un arco di $a$ chiude questo pezzo, verso l'alto o verso il basso. Quindi $c$ ha pendenza $\frac11$ oppure $\frac01$. In tutti e due i casi incontra $a$ una volta e $b$ una volta.
:::

::: answer chk:mcgs-lantern
1. Supponi che $L$ stia in $S_2$. Il resto ha caratteristica di Eulero $-2 - (-2) = 0$. Se tutti i $d_j$ sono non banali, nessuna parte del resto è un disco, quindi il resto è formato da due anelli. Ogni anello unisce due delle circonferenze di $L$. Se uno unisce $d_2$ e $d_3$, allora la curva $y$ separa $S_2$. Allo stesso modo $z$ o $x$ separa negli altri due casi. Quindi i sette twist non sono tutti coniugati.
2. Un sottogruppo di indice $2$ è normale. Il quoziente ha ordine $2$, quindi è abeliano, e l'applicazione su di esso non è banale. Questo contraddice il @thm:mcgs-perfect.
:::

::: answer chk:mcgs-homology
1. Sia $c = b_1 - b_2$ la classe di $c_1$. Allora $a_1 \cdot c = -1$, $a_2 \cdot c = 1$ e $b_1 \cdot c = b_2 \cdot c = 0$. Quindi $a_1 \mapsto a_1 - b_1 + b_2$ e $a_2 \mapsto a_2 + b_1 - b_2$, e nella base $a_1, b_1, a_2, b_2$ la matrice è
$$ \begin{pmatrix} 1 & 0 & 0 & 0 \\ -1 & 1 & 1 & 0 \\ 0 & 0 & 1 & 0 \\ 1 & 0 & -1 & 1 \end{pmatrix} . $$
2. La formula @eq:mcgs-transvection contiene solo la classe della curva. I twist sono uguali solo se $a$ e $b$ sono isotope, per il @cor:mcgs-twist-facts.
:::

::: answer chk:mcgs-graphs
1. Ci sono sei vertici. Ogni coppia di tre punti è unita da una classe di archi, e così ne ottieni $3$. In ogni punto c'è una classe di lacci, che separano gli altri due punti, e così ne ottieni altre $3$.
2. Sia $\pi$ l'intersezione. Ogni scelta dà un cammino $(a, c, b)$ con un arco unicorno $c = [\alpha, \pi]_a \cup [\pi, \beta]_b$. Quindi le quattro scelte danno i quattro modi per andare da un estremo di $a$ a $\pi$ e poi a un estremo di $b$.
:::

::: answer chk:mcgs-classification
1. La traccia è $6 > 2$, quindi la classe è pseudo-Anosov. Il fattore di dilatazione è $\frac12(6 + \sqrt{32}) = 3 + 2\sqrt2 = 5.828$.
2. È riducibile, perché conserva $a$ e $b$. Non è periodica se $a$ e $b$ non sono isotope, poiché allora $T_a^kT_b^k = 1$ solo per $k = 0$, come nella dimostrazione della @prop:mcgs-not-hyperbolic. Se sono isotope, la classe è $T_a^2$, che ha pure ordine infinito.
:::

## Esercizi

::: solution exr:mcgs-slopes
Per la @prop:mcgs-torus-curves i numeri sono $|1 \cdot 4 - 2 \cdot 3| = 2$, $|2 \cdot 3 - 5 \cdot (-1)| = 11$ e $|5 \cdot 5 - 8 \cdot 3| = 1$.
:::

::: solution exr:mcgs-diagonal-twist
La classe è $c = a + b$. Da $a \cdot b = -1$ e $b \cdot a = 1$ ottieni $a \cdot c = -1$ e $b \cdot c = 1$. Quindi l'@eq:mcgs-transvection dà $T_c(a) = a - c = -b$ e $T_c(b) = b + c = a + 2b$. Le colonne della matrice sono queste immagini:
$$ T_c = \begin{pmatrix} 0 & 1 \\ -1 & 2 \end{pmatrix} . $$
D'altra parte $T_c = T_aT_bT_a^{-1}$ per l'@eq:mcgs-conjugation, e
$$ \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 2 \end{pmatrix} . $$
:::

::: solution exr:mcgs-finite-order
Le tracce sono $1$, $3$ e $-2$. Per la @prop:mcgs-torus-classes la prima matrice ha ordine $6$. La seconda ha ordine infinito, perché $|t| > 2$. La terza è $-T_a^{-1}$. Non è $\pm 1$, quindi ha pure ordine infinito.
:::

::: solution exr:mcgs-regions
I punti di intersezione e gli archi che li collegano formano un grafo su $S_2$. Ha $n$ vertici e $2n$ lati, perché in ogni vertice si incontrano quattro estremità di lati. Le regioni sono dischi, quindi $n - 2n + F = -2$, e ce ne sono $F = n - 2$.

In ogni vertice di una regione un lato su $a$ incontra un lato su $b$. Quindi i lati si alternano e il loro numero è pari. Una regione con due lati sarebbe un bigono, ma le curve sono strette. Quindi ogni disco ha almeno $4$ lati.

Poiché $F \geq 1$, si ha $n \geq 3$. Ogni lato del grafo è lato di un disco due volte, quindi tutti i dischi insieme hanno $4n$ lati. Per $n = 4$ ci sono due dischi con $16$ lati in tutto. (Il caso $n = 3$ in realtà non si presenta.) In generale i numeri di lati meno $4$ hanno somma $4n - 4(n - 2) = 8$.
:::

::: solution exr:mcgs-conjugation
Sia $r(\theta, t) = (-\theta, t)$ la riflessione dell'anello. Allora
$$ rTr^{-1}(\theta, t) = rT(-\theta, t) = r(-\theta + t, t) = (\theta - t, t) = T^{-1}(\theta, t) . $$
Sia $\varphi$ l'omeomorfismo nella definizione di $T_a$. L'applicazione $f\varphi$ inverte l'orientamento, quindi $\psi = f\varphi r$ lo conserva. Manda la circonferenza mediana in $f(a)$. Quindi possiamo usare $\psi$ nella definizione di $T_{f(a)}$. Sull'anello
$$ fT_af^{-1} = f\varphi T\varphi^{-1}f^{-1} = \psi r^{-1}Tr\psi^{-1} = \psi T^{-1}\psi^{-1} , $$
poiché $r^{-1} = r$. All'esterno tutti e due i membri sono l'identità. Il risultato è $T_{f(a)}^{-1}$.

Sul toro prendi $f = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, che lascia fissa $a$. Allora
$$ fT_af^{-1} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = T_a^{-1} . $$
:::

::: solution exr:mcgs-conjugate-twists
La relazione di treccia @eq:mcgs-braid-relation dà $(T_aT_b)T_a = T_bT_aT_b = T_b(T_aT_b)$. Quindi $T_b = (T_aT_b)T_a(T_aT_b)^{-1}$.

Siano $a$ ed $a'$ due curve qualsiasi non separanti su $S_g$. Per il @lem:mcgs-connected esistono curve $a = v_0, v_1, \dots, v_m = a'$ con $i(v_j, v_{j+1}) = 1$. I twist attorno a due curve vicine sono coniugati, quindi $T_a$ e $T_{a'}$ sono coniugati. La dimostrazione del lemma taglia superfici e collega punti con archi, ma non usa la @prop:mcgs-change.
:::

::: solution exr:mcgs-orders
La matrice $1$ ha ordine $1$ e $-1$ ha ordine $2$. Sia $M \neq \pm 1$ con traccia $t$. Per la @prop:mcgs-torus-classes l'ordine è $3$, $4$ oppure $6$ se $|t| < 2$, ed è infinito se $|t| = 2$. Se $|t| > 2$, la matrice $M^k$ ha autovalore $\pm\lambda^k \neq \pm 1$ per $k \geq 1$, quindi anche qui l'ordine è infinito.

Con l'@eq:mcgs-torus-twists calcoliamo $T_aT_b = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$ con traccia $1$ e $T_aT_bT_a = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ con traccia $0$. Questo dà tutti gli ordini:

| Ordine | Elemento |
| --- | --- |
| $1$ | $(T_aT_b)^6$ |
| $2$ | $(T_aT_bT_a)^2 = -1$ |
| $3$ | $(T_aT_b)^2$ |
| $4$ | $T_aT_bT_a$ |
| $6$ | $T_aT_b$ |
:::

::: solution exr:mcgs-pants
*Piano.* Riportiamo l'immagine di un arco sull'arco con twist attorno a $d_0$ e $d_1$. Poi tagliamo lungo l'arco e otteniamo un anello.

*I tre twist generano.* L'omeomorfismo $f$ fissi ogni punto di $\partial R$, e sia $e$ un arco da $d_0$ a $d_1$. L'arco $f(e)$ ha gli stessi estremi. Per il suggerimento esiste un'isotopia da $f(e)$ a $e$ in cui gli estremi scorrono lungo le circonferenze. Estendila a una famiglia continua di omeomorfismi $H_s$ di $R$ con $H_0 = \mathrm{id}$ e $H_1(f(e)) = e$, che ruota le circonferenze $d_0, d_1$ e lascia fissa $d_2$. Alla fine ogni circonferenza ha fatto un certo numero di giri completi, quindi $H_1$ fissa ogni punto di $\partial R$. In anelli sottili attorno a $d_0$ e $d_1$ possiamo annullare queste rotazioni. Così $H_1$ è isotopa, con bordo fisso, a un prodotto $T_{d_0}^pT_{d_1}^q$.

Quindi $h = T_{d_0}^pT_{d_1}^qf$ manda $e$ in un arco isotopo a $e$ con estremi fissi. Modifica $h$ con un'isotopia in modo che fissi ogni punto di $e$. Se tagliamo $R$ lungo $e$, otteniamo un anello. Una delle sue circonferenze di bordo è $d_2$. L'applicazione $h$ conserva l'orientamento, quindi non scambia i lati di $e$, e induce un omeomorfismo di quest'anello che fissa il bordo. Per la @prop:mcgs-annulus è una potenza del twist, e cioè $T_{d_2}^k$. Quindi $f = T_{d_0}^{-p}T_{d_1}^{-q}T_{d_2}^k$.

*Sono indipendenti.* I tre twist stanno in anelli disgiunti, quindi commutano. Supponi che $T_{d_0}^pT_{d_1}^qT_{d_2}^r = 1$. Incolla un disco a $d_2$. Allora $R$ diventa un anello. Il twist $T_{d_2}$ diventa $1$, e sia $T_{d_0}$ sia $T_{d_1}$ diventano il twist a sinistra $T$ che genera $\operatorname{Mod}(A) \cong \mathbb{Z}$. Quindi $p + q = 0$. Allo stesso modo $p + r = 0$ e $q + r = 0$. La somma delle prime due meno la terza dà $2p = 0$, e quindi $p = q = r = 0$.
:::

::: solution exr:mcgs-free
Sia $X_a$ l'insieme delle classi di isotopia $c$ con $i(c, b) > i(c, a)$, e $X_b$ l'insieme di quelle con $i(c, a) > i(c, b)$. Sono disgiunti. Non sono vuoti: $i(a, b) = n > 0 = i(a, a)$ mostra che $a \in X_a$, e nello stesso modo $b \in X_b$.

Sia $c \in X_b$ e $k \neq 0$. Poiché $T_a^k(a) = a$, si ha $i(T_a^k(c), a) = i(c, a)$. Per l'@eq:mcgs-twist-formula
$$ i(T_a^k(c), b) \geq |k|\, n\, i(a, c) - i(b, c) \geq 2\, i(a, c) - i(b, c) > i(a, c) = i(T_a^k(c), a) . $$
Quindi $T_a^k(X_b) \subseteq X_a$. Scambiando $a$ e $b$ ottieni $T_b^k(X_a) \subseteq X_b$. Per il @lem:hypg-ping-pong i twist $T_a$ e $T_b$ formano una base di un gruppo libero.
:::

::: solution exr:mcgs-centre
*Idea.* Un elemento del centro conserva ogni curva. Quindi conserva i pezzi di una decomposizione in paia di pantaloni, ed è un prodotto di twist. Le curve che attraversano la decomposizione mostrano che tutti gli esponenti sono $0$.

*Conserva ogni curva.* Sia $f$ nel centro e sia $c$ una curva essenziale. Per l'@eq:mcgs-conjugation si ha $T_{f(c)} = fT_cf^{-1} = T_c$. Quindi $f(c)$ è isotopa a $c$, per il @cor:mcgs-twist-facts.

*Una decomposizione.* Prendi $2g - 2 \geq 4$ paia di pantaloni $R_0, \dots, R_{2g-3}$, con gli indici modulo $2g - 2$. Incolla $R_j$ lungo un bordo a $R_{j+1}$, lungo un altro a $R_{j-1}$ e lungo un terzo a $R_{j+g-1}$, in modo che il risultato sia orientato. È chiuso e connesso con caratteristica di Eulero $-(2g - 2)$, quindi è $S_g$. Siano $u_1, \dots, u_{3g-3}$ le curve lungo cui abbiamo incollato. Paia di pantaloni distinti hanno insiemi di tre curve distinti, perché $g \geq 3$. Nessuna curva $u_j$ è banale e due qualsiasi di esse non sono isotope. Altrimenti alcune parti formerebbero un disco o un anello, ma la caratteristica di Eulero di un'unione di questo tipo è negativa.

*Possiamo spostare $f$ in modo che mandi ogni $u_j$ in se stesso.* Lo facciamo per una curva dopo l'altra. Supponi che le curve precedenti a $u_j$ siano già state trattate. Sono disgiunte da $u_j$ e da $f(u_j)$. Spingi $f(u_j)$ attraverso i bigoni finché è disgiunta da $u_j$. Un bigono non contiene altre curve $u_l$, poiché $u_l$ non è banale. Allora $f(u_j)$ e $u_j$ delimitano un anello per la parte 2 del @thm:mcgs-homotopy-isotopy. L'anello non contiene nessuna $u_l$, poiché $u_l$ non è isotopa a $u_j$. Così possiamo portare $f(u_j)$ su $u_j$ all'interno di questo anello.

*Gli esponenti.* Ora $f$ manda ogni $R_l$ in un pezzo con le stesse tre curve, quindi $f(R_l) = R_l$. L'applicazione conserva l'orientamento di $R_l$, quindi conserva le direzioni delle sue circonferenze di bordo. Quindi possiamo anche ottenere che $f$ fissi ogni punto di ogni $u_j$. Per l'@exr:mcgs-pants, $f$ è su ogni $R_l$ un prodotto di twist attorno alle circonferenze di bordo. Quindi $f = T_{u_1}^{k_1} \cdots T_{u_{3g-3}}^{k_{3g-3}}$.

Fissa $j$. Taglia $S_g$ lungo tutte le $u_l$ con $l \neq j$. Nel pezzo che contiene $u_j$ questa curva è essenziale. Per il @lem:mcgs-partner esiste una curva $v$ nel pezzo che è stretta con $u_j$ e la incontra. È disgiunta dalle altre $u_l$. Quindi $v = f(v) = T_{u_j}^{k_j}(v)$, e
$$ 0 = i(T_{u_j}^{k_j}(v), v) = |k_j|\, i(u_j, v)^2 . $$
Quindi $k_j = 0$ per ogni $j$, e $f = 1$.
:::

::: solution exr:mcgs-braids
*Schema.* Un moto dei punti finisce in una classe di applicazioni. Dimostriamo che questa applicazione è ben definita, suriettiva e iniettiva.

*L'applicazione.* Sia $\gamma$ un laccio $P_t$ con $P_0 = P_1 = P$, e sia $h_t$ come nell'enunciato per questo laccio. Allora $h_1(P) = P$. Sia $\Psi(\gamma)$ la classe di $h_1$ in $\operatorname{Mod}(D)$.

Questo non dipende dalla scelta di $h_t$. Se $h_t'$ è un'altra scelta, allora $h_t^{-1}h_t'$ manda $P$ in $P$ per ogni $t$. Questa è un'isotopia da $\mathrm{id}$ a $h_1^{-1}h_1'$ con applicazioni come nella @def:mcgs-group. Non dipende nemmeno dalla scelta di $\gamma$ nella sua classe di omotopia. Per un'omotopia $\gamma_s$ di lacci il fatto dà applicazioni $h_{t,s}$, e $h_{1,s}$ è un'isotopia che fissa $P$.

*Prodotti.* Sia $\gamma\gamma'$ il laccio che percorre prima $\gamma$ e poi $\gamma'$. Le applicazioni $h_t$, seguite da $h'_th_1$, corrispondono a questo laccio, poiché $h'_th_1(P) = h'_t(P) = P'_t$. Quindi $\Psi(\gamma\gamma') = \Psi(\gamma')\Psi(\gamma)$. L'ordine è invertito, perché leggiamo i prodotti di applicazioni da destra a sinistra e i prodotti di lacci da sinistra a destra. Quindi $\gamma \mapsto \Psi(\gamma)^{-1}$ è un omomorfismo $B_n \to \operatorname{Mod}(D)$.

*Suriettiva.* Sia $f$ una classe in $\operatorname{Mod}(D)$. Se dimentichiamo $P$, allora il @lem:mcgs-alexander dà un'isotopia $h_t$ da $\mathrm{id}$ a $f$ che fissa il bordo. Allora $P_t = h_t(P)$ è un laccio e $\Psi$ lo manda in $f$.

*Iniettiva.* Sia $\Psi(\gamma) = 1$. Allora esiste un'isotopia da $h_1$ a $\mathrm{id}$ che fissa $P$. Se percorriamo prima $h_t$ e poi questa isotopia, i punti seguono $\gamma$ e poi restano fermi. Quindi possiamo supporre che $h_1 = \mathrm{id}$. Per $0 \leq s < 1$ sia
$$ h_{t,s}(x) = (1 - s)\, h_t\!\left( \frac{x}{1 - s} \right) \ \text{ se } |x| \leq 1 - s , \qquad h_{t,s}(x) = x \ \text{ se } |x| \geq 1 - s , $$
e $h_{t,1} = \mathrm{id}$. Questa è continua in $(t, s, x)$, anche in $s = 1$, perché $|h_{t,s}(x) - x| \leq 2(1 - s)$. Ogni $h_{t,s}$ è un omeomorfismo, e $h_{0,s} = h_{1,s} = \mathrm{id}$. Quindi $t \mapsto h_{t,s}(P)$ è un laccio di insiemi di $n$ punti per ogni $s$. Per $s = 0$ è $\gamma$, e per $s = 1$ è costante. Quindi $\gamma = 1$ in $B_n$.
:::

::: solution exr:mcgs-humphries
*Traccia.* Calcoliamo nel gruppo fondamentale di una superficie di genere $3$ con un buco. Se $h(b_i) = b_{i+2}$, allora $T_{b_{i+2}} = hT_{b_i}h^{-1}$ per l'@eq:mcgs-conjugation. Quindi il twist attorno a $b_{i+2}$ è un prodotto di twist attorno a $b_i$, $b_{i+1}$ e alle curve $a_j, c_j$. Con $i = 1, 2, \dots, g - 2$ ottieni tutti i twist attorno a $b_3, \dots, b_g$.

*Il modello.* Le curve $a_i, b_i, c_i, a_{i+1}, b_{i+1}, c_{i+1}, a_{i+2}, b_{i+2}$ stanno in una parte $H \subseteq S_g$ di genere $3$ con una sola circonferenza di bordo. Scrivi $1, 2, 3$ per gli indici $i, i + 1, i + 2$. Scegli il punto base su $\partial H$ e i lacci $a_j, b_j$, che formano una base del gruppo libero $\pi_1(H)$, tali che il bordo sia il prodotto dei commutatori $a_jb_ja_j^{-1}b_j^{-1}$ per $j = 1, 2, 3$. In questa parola compare il pezzo $c_j = b_j^{-1}a_{j+1}b_{j+1}a_{j+1}^{-1}.$ Quindi il laccio $c_j$ percorre un pezzo del bordo ed è semplice. Delimita un paio di pantaloni insieme a $b_j$ e $b_{j+1}$, come nella @fig:mcgs-chain. Come nell'@alg:mcgs-twist i twist a sinistra cambiano le lettere seguenti, mentre tutte le altre restano uguali:

| Twist | Immagini |
| --- | --- |
| $T_{a_j}$ | $b_j \mapsto b_ja_j$ |
| $T_{b_j}$ | $a_j \mapsto a_jb_j^{-1}$ |
| $T_{c_j}$ | $a_j \mapsto a_jc_j$, $\ b_j \mapsto c_j^{-1}b_jc_j$, $\ a_{j+1} \mapsto c_j^{-1}a_{j+1}$ |

Tutte queste applicazioni conservano la parola del bordo.

*Il prodotto.* Cominciamo con $b_1$. Scrivi le curve come parole cicliche, nella direzione più comoda.

| Twist | Immagine | Twist | Immagine |
| --- | --- | --- | --- |
| $a_1$ | $a_1b_1$ | $c_1$ | $a_1b_1^{-1}a_2b_2a_2^{-1}a_3$ |
| $c_1$ | $a_1a_2b_2a_2^{-1}$ | $a_2$ | $a_1b_1^{-1}a_2b_2a_3$ |
| $a_2$ | $a_1a_2b_2$ | $a_1$ | $b_1^{-1}a_2b_2a_3$ |
| $b_2$ | $a_1a_2$ | $c_1$ | $a_2a_3$ |
| $c_2$ | $a_1a_2b_2^{-1}a_3b_3a_3^{-1}$ | $b_2$ | $a_2b_2^{-1}a_3$ |
| $a_3$ | $a_1a_2b_2^{-1}a_3b_3$ | $a_2$ | $b_2^{-1}a_3$ |
| $a_2$ | $a_1b_2^{-1}a_3b_3$ | $c_2$ | $a_3^{-1}b_3$ |
| $c_2$ | $a_1a_3$ | $a_3$ | $b_3$ |

Leggi prima la metà sinistra, da sopra verso il basso, e poi la metà destra. Così il prodotto
$$ h = T_{a_3}T_{c_2}T_{a_2}T_{b_2}T_{c_1}T_{a_1}T_{a_2}T_{c_1} \cdot T_{c_2}T_{a_2}T_{a_3}T_{c_2}T_{b_2}T_{a_2}T_{c_1}T_{a_1} $$
manda $b_1$ in una curva omotopa a $b_3$, a meno di direzione. Per il @thm:mcgs-homotopy-isotopy questa curva è isotopa a $b_3$. Tra le curve $b_j$ solo $b_2$ compare in $h$, come affermato.

La curva centrale $a_1a_3$ gira attorno al primo e al terzo buco. Questo spiega la scelta di $h$: la seconda metà del percorso è la prima metà, riflessa e percorsa all'indietro. Il test `TestHumphries` in `examples/G17/mapping_class` ripete questo calcolo e verifica che $hT_{b_1} = T_{b_3}h$ su tutte le lettere.
:::

::: solution exr:mcgs-growth
Le parole diventano troppo lunghe, quindi teniamo solo la classe $pa + qb$. Per la @prop:mcgs-torus-curves la curva ha $|q|$ intersezioni con $a$. Il twist $T_a$ aggiunge $q$ a $p$, mentre $T_b$ sottrae $p$ da $q$.

```go file=examples/G17/mapping_class/growth.go region=growth
// Growth parte dalla curva a, applica twist casuali e restituisce il numero di cifre del
// numero di intersezione con a dopo ogni 100 passi. La curva ha classe p*a + q*b.
func Growth(seed int64, steps int) []int {
    rng := rand.New(rand.NewSource(seed))
    p, q := big.NewInt(1), big.NewInt(0)
    var digits []int
    for i := 1; i <= steps; i++ {
        switch rng.Intn(4) {
        case 0:
            p.Add(p, q) // la torsione attorno ad a
        case 1:
            p.Sub(p, q)
        case 2:
            q.Sub(q, p) // la torsione attorno a b
        case 3:
            q.Add(q, p)
        }
        if i%100 == 0 {
            digits = append(digits, len(new(big.Int).Abs(q).String()))
        }
    }
    return digits
}
```

Il risultato per il seme $1$ è:

| Passi | $100$ | $200$ | $300$ | $400$ | $500$ | $600$ | $700$ | $800$ | $900$ | $1000$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cifre di $i(\cdot, a)$ | $6$ | $10$ | $12$ | $13$ | $19$ | $24$ | $29$ | $33$ | $36$ | $41$ |

Il numero di cifre cresce approssimativamente come il numero di passi, con circa $4$ cifre per $100$ passi. Quindi il numero di intersezione cresce esponenzialmente, di un fattore circa $1.1$ per passo. L'esperimento non è una dimostrazione. Per i semi $2$ e $3$ si ottengono alla fine $53$ e $40$ cifre.
:::

::: solution exr:mcgs-lean
Tutti gli elementi sono interi concreti, quindi Lean può decidere tutte e due le uguaglianze con il calcolo. L'ultimo teorema afferma che nessuna potenza più piccola funziona.

```lean
def Ta : Matrix (Fin 2) (Fin 2) ℤ := !![1, 1; 0, 1]
def Tb : Matrix (Fin 2) (Fin 2) ℤ := !![1, 0; -1, 1]

theorem braid : Ta * Tb * Ta = Tb * Ta * Tb := by decide

theorem order_six : (Ta * Tb) ^ 6 = 1 := by decide

theorem order_six_least : ∀ k ∈ Finset.Icc 1 5, (Ta * Tb) ^ k ≠ 1 := by decide
```
:::
