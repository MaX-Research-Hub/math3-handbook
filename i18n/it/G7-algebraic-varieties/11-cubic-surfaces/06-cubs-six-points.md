---
title: Sei punti del piano
source: content/G7-algebraic-varieties/11-cubic-surfaces/06-cubs-six-points.md
source_hash: "18af780c"
translator: agent
reviewed_by: ""
---

## Cinque punti di una quadrica

Teniamo le due rette sghembe $l$ e $m$ di $S$, le coordinate della @sec:cubs-rational e le forme $P$ e $R$. Il morfismo $\varphi : S \to \mathbb{P}^1 \times \mathbb{P}^1$ manda ogni trasversale $n_i$ di $l$ e $m$ in un punto $q_i$. Nient'altro viene contratto.

::: proposition prop:cubs-contraction (L'applicazione sulla quadrica è uno scoppiamento) {lean="none: Mathlib has no blow-up of P^1 x P^1 at points, so the map from the cubic surface to the quadric has no statement there"}
1. I punti $q_1, \dots, q_5$ sono gli zeri comuni di $P$ e $R$. Due di questi non hanno mai la stessa prima componente né la stessa seconda componente.
2. Intorno a ogni $q_i$, nelle coordinate affini dei due fattori, $P$ e $R$ sono parametri locali in $q_i$.
3. $\varphi$ è lo scoppiamento di $\mathbb{P}^1 \times \mathbb{P}^1$ nei punti $q_1, \dots, q_5$, con curve eccezionali $n_1, \dots, n_5$.
:::

::: proof
*Parte 1.* Sia $q$ uno zero comune. Per l'@eq:cubs-third-point la retta per $q$ sta in $S$. Incontra $l$ e $m$, quindi è una delle $n_i$. Viceversa, $F$ è $0$ sulla retta $n_i$, quindi $P$ e $R$ sono $0$ in $q_i$. Se $q_i$ e $q_j$ hanno la stessa prima componente, allora $n_i$ e $n_j$ incontrano $l$ nello stesso punto. Questo contraddice la @prop:cubs-transversals. Per la seconda componente il ragionamento è analogo.

*Parte 2.* Scambiando $x$ con $y$ e $z$ con $w$ possiamo supporre $q_i = ([1 : y_0], [1 : w_0])$. Sia
$$ \hat{P}(y, w) = P(1, y, 1, w) = P_1(1, y) + wP_2(1, y) , \qquad \hat{R}(y, w) = R(1, y, 1, w) . $$
Poiché $P_1(1, y_0) + w_0P_2(1, y_0) = 0$ e $P_1$, $P_2$ non hanno uno zero comune, $\partial \hat{P}/\partial w = P_2(1, y_0) \ne 0$ in $q_i$. Quindi la parte lineare di $\hat{P}$ in $q_i$ non è $0$. Lo stesso vale per $\hat{R}$. Supponi che le due parti lineari siano dipendenti. Allora $\sigma\hat{P} + \tau\hat{R}$ non ha parte lineare in $q_i$ per qualche $\sigma, \tau \ne 0$. In
$$ F(\sigma, \sigma y, \tau, \tau w) = \sigma\tau(\sigma\hat{P} + \tau\hat{R}) $$ {#eq:cubs-chart}
prendiamo le derivate rispetto a $y$ e $w$, e poi quelle rispetto a $\sigma$ e $\tau$. Tutte e quattro sono $0$ in questo punto. Quindi tutte le derivate di $F$ sono $0$ in $[\sigma : \sigma y_0 : \tau : \tau w_0]$. Questo è impossibile, poiché $F$ è liscia.

*Parte 3.* Sia $U = \mathbb{A}^2$ la carta con coordinate $y, w$, e sia
$$ T = \{ (q, [\sigma : \tau]) \in U \times \mathbb{P}^1 : \sigma\hat{P}(q) + \tau\hat{R}(q) = 0 \} . $$
Mostriamo che $\varphi^{-1}(U)$ è isomorfo a $T$ su $U$. Per l'@eq:cubs-chart esiste un morfismo $T \to S$, $(y, w, [\sigma : \tau]) \mapsto [\sigma : \sigma y : \tau : \tau w]$. In direzione opposta mandiamo $p = [x : y : z : w]$ in $(\varphi(p), [x : z])$. Questa è definita su $\varphi^{-1}(U)$: su $l$ si ha $x \ne 0$, su $m$ si ha $z \ne 0$, e altrove tutti e due non sono $0$. Ha immagine in $T$ ed è inversa destra della prima applicazione, poiché tutte e due le affermazioni sono condizioni chiuse che valgono fuori da $l$ e $m$. Resta da vedere che un punto $(q, [\sigma : \tau])$ di $T$ ritorna a se stesso. Per $\sigma, \tau \ne 0$ questo è chiaro dalle formule. Per $\tau = 0$ si ha $\hat{P}(q) = 0$, quindi $P_1(1, y) = -wP_2(1, y)$ e $P_2(1, y) \ne 0$. L'immagine è il punto $[1 : y : 0 : 0]$ di $l$, e $\varphi$ lo manda in $([1 : y], [-P_2 : P_1]) = ([1 : y], [1 : w])$. Il caso $\sigma = 0$ è analogo.

Nei punti $q$ diversi dai $q_i$ l'applicazione $T \to U$ è un isomorfismo, con inversa $q \mapsto (q, [\hat{R}(q) : -\hat{P}(q)])$. Intorno a $q_i$ usiamo la @prop:blw-local con i parametri locali $s = \hat{P}$ e $t = -\hat{R}$. L'insieme $sb = ta$ con $[a : b] = [\tau : \sigma]$ è $T$. Quindi lì $T$ è lo scoppiamento di $q_i$. Quattro carte di questo tipo ricoprono $\mathbb{P}^1 \times \mathbb{P}^1$.
:::

## Dalla quadrica al piano

::: definition def:cubs-general (Sei punti in posizione generale)
Diciamo che sei punti distinti di $\mathbb{P}^2$ sono sei **punti in posizione generale per le cubiche** se tra loro non ce ne sono tre allineati e se non stanno tutti e sei su una conica.
:::

::: lean def:cubs-general
:::

La @fig:cubs-six-points mostra un esempio. Le forme cubiche in $u_0, u_1, u_2$ hanno $10$ coefficienti. Ogni punto dà una condizione lineare.

::: lemma lem:cubs-dimension (Cubiche per sei punti) {lean="none: Mathlib does not count the conditions that six points in general position put on cubic forms, which needs the linear algebra of the space of cubic forms in three variables"}
Siano $p_1, \dots, p_6$ sei punti in posizione generale per le cubiche. Le forme cubiche che si annullano nei sei punti formano uno spazio vettoriale $W$ di dimensione $4$.
:::

::: proof
La conica per i cinque punti $p_i$ con $i \ne j$ non contiene $p_j$ (@prop:pvar-five-points). Moltiplica la sua equazione per una forma lineare che non è $0$ in $p_j$. Il prodotto è una forma cubica che si annulla nei cinque punti, ma non in $p_j$. Quindi nessuna delle sei condizioni segue dalle altre, e $\dim W = 10 - 6 = 4$.
:::

Una base $G_0, \dots, G_3$ di $W$ dà un'applicazione razionale $\mathbb{P}^2 \dashrightarrow \mathbb{P}^3$, $u \mapsto [G_0(u) : \dots : G_3(u)]$. Un'altra base la cambia per un'applicazione proiettiva di $\mathbb{P}^3$.

::: theorem thm:cubs-six-points (Superfici cubiche e sei punti) {lean="none: Mathlib has no blow-up of P^2 at six points and no rational maps given by cubics, so this theorem has no statement there"}
1. Sia $S$ una superficie cubica liscia. Esistono sei punti di $\mathbb{P}^2$ in posizione generale per le cubiche tali che $S$ sia isomorfa allo scoppiamento di $\mathbb{P}^2$ in questi punti. L'applicazione razionale $\mathbb{P}^2 \dashrightarrow S$ è data da una base dello spazio $W$ delle cubiche per questi punti.
2. Viceversa, siano $p_1, \dots, p_6$ sei punti in posizione generale per le cubiche. Allora una base di $W$ definisce un isomorfismo dallo scoppiamento di $\mathbb{P}^2$ nei punti $p_1, \dots, p_6$ a una superficie cubica liscia.
3. Le $27$ rette sono le immagini di tre tipi di curve. Ci sono le $6$ curve eccezionali $a_i$ sopra i $p_i$, e le trasformate strette $c_{ij}$ delle $15$ rette per $p_i$ e $p_j$. E ci sono le trasformate strette $b_j$ delle $6$ coniche per i cinque punti $p_i$ con $i \ne j$.
:::

::: proof
*Parte 1, i sei punti.* Scegli le coordinate in modo che $q_1 = ([0 : 1], [0 : 1])$. L'applicazione birazionale
$$ \chi : \mathbb{P}^2 \dashrightarrow \mathbb{P}^1 \times \mathbb{P}^1 , \qquad [u_0 : u_1 : u_2] \mapsto ([u_0 : u_1], [u_0 : u_2]) $$ {#eq:cubs-chi}
non è definita in $p_1 = [0 : 0 : 1]$ e $p_2 = [0 : 1 : 0]$. Per la @prop:blw-quadric con $[X : Y : Z] = [u_0 : u_2 : u_1]$, lo scoppiamento di $\mathbb{P}^1 \times \mathbb{P}^1$ in $q_1$ è lo scoppiamento di $\mathbb{P}^2$ in $p_1$ e $p_2$. L'applicazione $\chi$ è un isomorfismo dalla parte $u_0 \ne 0$ alla parte $x \ne 0$, $z \ne 0$. Questa parte contiene $q_2, \dots, q_5$, per la parte 1 della @prop:cubs-contraction. Siano $p_3, \dots, p_6$ i punti del piano corrispondenti. Allora per la @prop:cubs-contraction $S$ è lo scoppiamento di $\mathbb{P}^2$ nei punti $p_1, \dots, p_6$.

*Parte 1, le equazioni.* Poiché $P$ e $R$ si annullano in $q_1$, non hanno termini $y^2w$ né $yw^2$. Gli altri termini di $P(u_0, u_1, u_0, u_2)$ e $R(u_0, u_1, u_0, u_2)$ contengono $u_0$. Quindi
$$ P(u_0, u_1, u_0, u_2) = u_0C , \qquad R(u_0, u_1, u_0, u_2) = u_0D $$ {#eq:cubs-two-conics}
con forme $C$ e $D$ di grado $2$. Sostituiamo $\chi$ nell'@eq:cubs-psi e dividiamo per il fattore comune $u_0$. Si ottiene
$$ \psi \circ \chi : \ [u_0 : u_1 : u_2] \mapsto [u_0D : u_1D : -u_0C : -u_2C] . $$ {#eq:cubs-four-cubics}
La sostituzione di $\chi$ trasforma i termini di $P$ e $R$ come segue, dopo la divisione per $u_0$:
$$ \begin{array}{c|ccccc} P & x^2z & xyz & y^2z & x^2w & xyw \\ \hline C & u_0^2 & u_0u_1 & u_1^2 & u_0u_2 & u_1u_2 \end{array} \qquad \begin{array}{c|ccccc} R & xz^2 & xzw & xw^2 & yz^2 & yzw \\ \hline D & u_0^2 & u_0u_2 & u_2^2 & u_0u_1 & u_1u_2 \end{array} $$ {#eq:cubs-table}
Non c'è un termine $u_2^2$ in $C$ e nessun termine $u_1^2$ in $D$, quindi $C(p_1) = 0$ e $D(p_2) = 0$. Inoltre $C$ e $D$ si annullano in $p_3, \dots, p_6$. Quindi le quattro cubiche nell'@eq:cubs-four-cubics si annullano in tutti e sei i punti. Sono linearmente indipendenti, poiché $S$ non sta in un piano.

*Parte 1, nessun fattore comune.* Supponi che una forma irriducibile $g$ divida tutte e quattro le cubiche. Allora $g$ divide $C$ e $D$. Per la parte 1 della @prop:cubs-contraction $C$ e $D$ hanno solo un numero finito di zeri comuni con $u_0 \ne 0$. Quindi $g = u_0$ a meno di una costante. Allora dall'@eq:cubs-table non ci sono termini $xyw$ e $y^2z$ in $P$ e nessun termine $xw^2$ e $yzw$ in $R$. Ponendo $y = w = 1$, le forme $P$ e $R$ non hanno parte lineare in $q_1$. Questo contraddice la parte 2 della @prop:cubs-contraction.

*Parte 1, posizione generale.* Sia $V$ lo spazio delle quattro cubiche. Supponi che $C'$ sia una retta per tre dei punti, oppure che non ci siano tre punti allineati e $C'$ sia una conica per tutti e sei. Nel secondo caso $C'$ è irriducibile. Sia $u \in C'$ un punto, non uno dei sei, in cui non tutte le forme di $V$ sono $0$. Questi punti sono infiniti. Le forme di $V$ che si annullano in $u$ formano un sottospazio $V_u$ di dimensione $3$. Ognuna di queste ha con $C'$ almeno $3 \deg C' + 1$ zeri comuni. Quindi per il teorema di Bézout (@thm:bzt-bezout) è $0$ su $C'$. Se $u'$ è un altro punto di questo tipo, allora $V_u \subseteq V_{u'}$, e i due spazi coincidono. Quindi $u$ e $u'$ hanno la stessa immagine in $S$. Ma l'applicazione $S \to \mathbb{P}^2$ rimanda l'immagine di $u$ a $u$. Questa è una contraddizione. Quindi i sei punti sono in posizione generale per le cubiche. Per il @lem:cubs-dimension, $V$ è lo spazio $W$.

*Parte 2, l'equazione.* Scegli le coordinate in modo che $p_1 = [0 : 0 : 1]$ e $p_2 = [0 : 1 : 0]$. Allora $u_0 = 0$ è la retta per $p_1$ e $p_2$, e $u_0 \ne 0$ negli altri punti. Sia $C$ la conica per tutti i punti tranne $p_2$, e $D$ la conica per tutti i punti tranne $p_1$. Per la @prop:pvar-five-points esistono e sono irriducibili. Si ha $C(p_2) \ne 0$ e $D(p_1) \ne 0$, perché i sei punti non stanno su una conica. Poiché $C(p_1) = 0$ e $D(p_2) = 0$, possiamo leggere l'@eq:cubs-table dal basso verso l'alto. Esistono quindi forme $P$ e $R$ con l'@eq:cubs-two-conics. Poniamo $F = P + R$ e mostriamo che $F$ è liscia.

*Parte 2, zeri comuni di $P$ e $R$.* Mostriamo che in ogni zero comune $q$ di $\mathbb{P}^1 \times \mathbb{P}^1$ le parti lineari di $P$ e $R$ sono indipendenti. Se $x \ne 0$ e $z \ne 0$, allora $q = \chi(u)$ con $u_0 = 1$, e intorno a $q$ le funzioni $P$ e $R$ sono i polinomi $C(1, u_1, u_2)$ e $D(1, u_1, u_2)$. Le coniche $C$ e $D$ hanno i quattro punti comuni $p_3, \dots, p_6$. Per il @thm:bzt-bezout non ce ne sono altri, e i numeri di intersezione sono $1$. Quindi le rette tangenti sono diverse (@prop:bzt-multiplicities). Ora sia $x = 0$. Allora $P = \beta y^2z$, dove $\beta$ è il coefficiente di $u_1^2$ in $C$. È $C(p_2) \ne 0$. Quindi $z = 0$. Allo stesso modo $z = 0$ dà $x = 0$, poiché $D(p_1) \ne 0$. Quindi l'unico altro zero comune è $q_1 = ([0 : 1], [0 : 1])$. Per $y = w = 1$ lì le parti lineari sono $\alpha x + \beta z$ e $\gamma x + \delta z$, e per l'@eq:cubs-table
$$ C(0, u_1, u_2) = u_1(\beta u_1 + \alpha u_2) , \qquad D(0, u_1, u_2) = u_2(\gamma u_2 + \delta u_1) . $$
Se le parti lineari sono dipendenti, allora $\alpha\delta = \beta\gamma$, e $[0 : -\alpha : \beta]$ è uno zero comune di $C$ e $D$. Questo è impossibile, poiché $p_3, \dots, p_6$ non stanno sulla retta $u_0 = 0$.

*Parte 2, $F$ è liscia.* Supponi che $F$ e le sue derivate siano $0$ in $p = [x : y : z : w]$. Prima di tutto sia $p$ un punto di $l$, la retta $z = w = 0$. Allora $P_1$ e $P_2$ sono $0$ in $[x : y]$, quindi $P = gB$ con una forma lineare $g$ in $x, y$ e una forma $B$ di grado $1$ in $x, y$ e di grado $1$ in $z, w$. In $u_0C = g(u_0, u_1) \, B(u_0, u_1, u_0, u_2)$ la forma irriducibile $C$ divide il secondo fattore. Quindi $C(p_2)$ è un multiplo di $B(0, 1, 0, 0) = 0$, una contraddizione. Il caso della retta $x = y = 0$ è lo stesso con $R$, $D$ e $p_1$. Ora sia $p$ fuori da queste due rette. Allora
$$ 0 = xF_x + yF_y = 2P + R , \qquad 0 = zF_z + wF_w = P + 2R , \qquad 0 = F = P + R $$
in $p$. Quindi $P = R = 0$ in $p$, e $q = ([x : y], [z : w])$ è uno zero comune. Dividiamo $p$ per una coordinata non nulla tra $x$ e $y$, normalizziamo le altre due e usiamo l'@eq:cubs-chart. Le derivate di $F$ sono $0$, quindi qualche $\sigma\hat{P} + \tau\hat{R}$ con $\sigma, \tau \ne 0$ non ha parte lineare in $q$. Questo contraddice il passo precedente.

*Parte 2, conclusione.* Quindi $S = V(F)$ è una superficie cubica liscia, e $F = P + R$ come nell'@eq:cubs-pr. Il punto $q_1$ è uno zero comune di $P$ e $R$, e gli altri sono $\chi(p_3), \dots, \chi(p_6)$. Per la dimostrazione della parte 1, $S$ è lo scoppiamento di $\mathbb{P}^2$ nei punti $p_1, \dots, p_6$, e l'applicazione su $S$ è data da una base di $W$.

*Parte 3.* In questa costruzione $a_3, \dots, a_6$ sono le trasversali $n_2, \dots, n_5$, e $c_{12}$, la trasformata stretta di $u_0 = 0$, è $n_1$. In un punto della conica $C = 0$ fuori da $D = 0$ il valore dell'@eq:cubs-four-cubics sta su $z = w = 0$. Quindi $b_2 = l$, e nello stesso modo $b_1 = m$. Tutte queste sono rette di $S$. Lo spazio $W$ non dipende dall'ordine dei punti, e quindi non ne dipende nemmeno $S$, a meno di un'applicazione proiettiva. Quindi, con un altro ordine, si vede che tutte le $a_i$, $b_j$ e $c_{ij}$ sono rette. Queste sono $6 + 6 + 15 = 27$ curve distinte, quindi sono tutte le rette di $S$.
:::

::: figure fig:cubs-six-points {fig=g7-cubs-six-points width=0.85}
Sei punti in posizione generale per le cubiche, qui i vertici di un pentagono regolare e il suo centro. A sinistra: le $15$ rette per due dei punti. A destra: le $6$ coniche per cinque di questi. Sul piano scoppiato queste curve e le sei curve eccezionali diventano le $27$ rette di una superficie cubica.
:::

Una sezione piana di $S$ corrisponde a una curva cubica per i sei punti. Per un piano tritangente questa cubica è formata da una retta $c_{ij}$ e di una conica, oppure di tre rette.

::: check chk:cubs-six-points
1. Sei punti stanno su una conica e non ce ne sono tre allineati. Quale curva manda in un solo punto l'applicazione data dalle cubiche per questi punti?
2. Sia $u$ un punto diverso dai sei punti. Quale condizione su $u$ dice che la sua immagine su $S$ non sta su nessuna delle $27$ rette?
3. Quale curva cubica per i sei punti corrisponde al piano delle tre rette $a_1$, $b_2$ e $c_{12}$?
:::
