---
title: Soluzioni
source: content/G2-classical-geometry/08-projective-plane/solutions.md
source_hash: "45cf08b6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rpp-perspective
1. La retta è $y = 3x - 7$, quindi il suo punto all'infinito è la classe di pendenza $3$. Tutte le rette $y = 3x + b$ lo contengono.
2. La retta generata da $(2, -1, 1)$. Il piano $x + y - z = 0$.
3. Il punto all'infinito delle rette verticali, che è la retta per $O$ nella direzione $(0, 1, 0)$.
:::

::: answer chk:rpp-homogeneous
1. $(1, 2, 3) \times (1, 1, 1) = (-1, 2, -1)$, quindi la retta è $[1 : -2 : 1]$, cioè $x - 2y + z = 0$.
2. Sì. Il determinante è $1 \cdot (1 - 3) + 1 \cdot (2 - 0) = 0$. Infatti $(2, 1, 3) = 2(1, 0, 1) + (0, 1, 1)$.
3. $[b : -a : 0] = [-3 : -2 : 0] = [3 : 2 : 0]$.
:::

::: answer chk:rpp-axioms
1. Ogni retta ha $6$ punti, e il piano ne ha $25 + 5 + 1 = 31$.
2. La retta per $100$ e $011$ contiene anche la loro somma $111$. È la mediana dal vertice $100$.
3. Il piano affine ha ordine $5$, quindi il suo piano esteso ha $31$ punti e $31$ rette.
:::

::: answer chk:rpp-duality
1. Due rette distinte qualsiasi si incontrano in esattamente un punto. Questo è P2.
2. Il duale è un quadrangolo completo: $4$ punti e $6$ rette, con $3$ rette per ogni punto e $2$ punti su ogni retta.
3. I punti $x$ con $x_1 + x_3 = 0$: $010$, $101$ e $111$.
:::

::: answer chk:rpp-desargues-pappus
1. Dieci punti, $O$, i sei vertici, $P$, $Q$, $R$, e dieci rette: $AA'$, $BB'$, $CC'$, i sei lati e la retta $PQR$.
2. $P = [a - b] = [1 : -1 : 0]$.
3. Qui $ij = k$ e $k^{-1} = -k$, quindi $-(ij)^{-1} = k$. Inoltre $ji = -k$ e $(-k)^{-1} = k$, quindi $-(ji)^{-1} = -k$. Le pendenze $k$ e $-k$ sono diverse, come dice la dimostrazione.
:::

::: answer chk:rpp-topology
1. Il punto antipodale $(-\frac{3}{5}, -\frac{4}{5})$.
2. Sì: il complemento di $z = 0$ è la carta $\mathbb{R}^2$, e $y = 0$ lo divide in $y > 0$ e $y < 0$. No: in $\mathbb{RP}^2$ un cammino da un lato all'altro può passare per la retta $z = 0$, per la @prop:rpp-line-not-separating.
3. $[3 : 4 : 1]$ è esterno, poiché $9 + 16 > 1$. Anche il punto $[1 : 0 : 0]$ è esterno, poiché $1 > 0$. Sta sulla retta all'infinito, che è esterna alla conica.
:::

::: answer chk:rpp-compute
1. L'inverso di $3$ modulo $5$ è $2$, quindi il vettore è $(4, 8, 6) = (4, 3, 1)$.
2. $(1, 2, 1) \times (3, 0, 1) = (2, 2, -6) = (2, 2, 4)$. L'inverso di $4$ è $4$, quindi la retta è $(3, 3, 1)$, cioè $3x + 3y + z = 0$.
3. Ogni retta ha $5$ punti diversi dal punto comune, e ci sono $5 \cdot 4 \cdot 3 = 60$ terne ordinate su ogni retta, quindi $60^2 = 3600$.
:::

## Esercizi

::: solution exr:rpp-join-example
$(1, 2, 1) \times (0, 1, 3) = (5, -3, 1)$, quindi la retta è $5x - 3y + z = 0$. Incontra $z = 0$ in $(5, -3, 1) \times (0, 0, 1) = (-3, -5, 0)$, il punto $[3 : 5 : 0]$.
:::

::: solution exr:rpp-infinity-example
La retta è $2x - y + 1 = 0$, quindi il suo punto all'infinito è $[-1 : -2 : 0] = [1 : 2 : 0]$. Le altre rette per esso sono le rette $y = 2x + b$ con $b \ne 1$.
:::

::: solution exr:rpp-f5-count
Ci sono $31$ punti e $31$ rette. Ogni retta ha $6$ punti, e $6$ punti stanno su $z = 0$: i punti $[x : 1 : 0]$ per i cinque valori di $x$, e $[1 : 0 : 0]$.
:::

::: solution exr:rpp-dual-pappus
Siano $L \ne M$ punti, e sia $o$ la retta $LM$. Siano $a_1$, $a_2$, $a_3$ rette distinte per $L$, e $b_1$, $b_2$, $b_3$ rette distinte per $M$, tutte diverse da $o$. Per $i \ne j$ sia $c_{ij}$ la retta per i punti $a_i \cap b_j$ e $a_j \cap b_i$. Allora le rette $c_{12}$, $c_{13}$, $c_{23}$ passano per un punto. Ciò vale in $\mathbf{P}^2(F)$ perché il duale di $\mathbf{P}^2(F)$ è $\mathbf{P}^2(F)$.
:::

::: solution exr:rpp-order-two
Sia $\Pi$ di ordine $2$, e togliamo una retta $\ell$. Per il @thm:rpp-affine-completion il resto è un piano affine con $4$ punti, in cui ogni retta ha $2$ punti. Le sue $6$ rette sono tutte le coppie di punti, quindi è il modello a quattro punti del Capitolo 1, a meno dei nomi dei punti. Per il punto 2 del teorema, $\Pi$ è isomorfo al piano esteso del modello a quattro punti. Lo stesso vale per il piano di Fano, quindi $\Pi$ è isomorfo al piano di Fano.
:::

::: solution exr:rpp-affine-minus-line
Chiamiamo $A$ la struttura. Ogni retta $m \ne \ell$ incontra $\ell$ in un punto, quindi $m$ contiene almeno due punti, e due rette con due punti in comune sono uguali. Così I1 e I2 seguono da P1. Per I3, al massimo due dei quattro punti di P3 stanno su $\ell$. Se ne sta al massimo uno, ne restano tre. Se $\ell = CD$, prendi $A$, $B$ e il punto $X = AC \cap BD$, che non sta né su $AB$ né su $CD$, come nella dimostrazione del @thm:rpp-counts.

Due rette $m, m' \ne \ell$ sono parallele in $A$ quando il loro punto comune in $\Pi$ sta su $\ell$. Sia $P$ un punto di $A$ non su $m$, e sia $X = m \cap \ell$. Una retta per $P$ è parallela a $m$ esattamente quando passa per $X$, quindi $PX$ è l'unica parallela. Per l'isomorfismo, mandiamo la classe di $m$ nel punto $m \cap \ell$. Questa è una biiezione dalle classi ai punti di $\ell$, poiché ogni punto di $\ell$ appartiene a una retta diversa da $\ell$. Manda la retta all'infinito in $\ell$ e ogni $\bar{m}$ in $m$.
:::

::: solution exr:rpp-desargues-special
$A' = 2A$, $B' = 3B$ e $C' = 2C$, quindi $A'$, $B'$, $C'$ stanno sulle rette $OA$, $OB$, $OC$. Le rette $AB$ e $A'B'$ sono $x + y = 1$ e $3x + 2y = 6$, che si incontrano in $P = (4, -3)$. Le rette $AC$ e $A'C'$ sono $x = 1$ e $x = 2$, che si incontrano nel punto all'infinito $Q = [0 : 1 : 0]$. Le rette $BC$ e $B'C'$ sono $y = 1$ e $x + 2y = 6$, che si incontrano in $R = (4, 1)$. Tutti e tre stanno sulla retta $x = 4$, che è $[1 : 0 : -4]$.
:::

::: hint exr:rpp-f7-pappus
Usa `Lines` e `LineOf`. Ogni retta ha $8$ punti, $7$ dei quali diversi dal punto comune a due rette, quindi una coppia di rette dà $(7 \cdot 6 \cdot 5)^2 = 44100$ configurazioni ordinate. Ci sono $\binom{57}{2} = 1596$ coppie di rette, quindi $70383600$ configurazioni in tutto. Ognuna richiede pochi microsecondi.
:::

::: hint exr:rpp-desargues-lift
I punti $S$, $O$, $B$, $B'$ e $B''$ stanno in un piano, il piano per $S$ e la retta $OB$. Quindi le rette $OB''$ e $SB'$ si incontrano. I triangoli $AB''C$ e $A'B'''C'$ sono in prospettiva da $O$, e i loro piani sono diversi tra loro e dal piano $w = 0$. La proiezione da $S$ manda $B''$ in $B$, $B'''$ in $B'$, e fissa i punti di $w = 0$. Manda rette in rette, quindi manda i tre punti allineati della proposizione in $P$, $Q$ e $R$.
:::

::: solution exr:rpp-moulton-fails
Le rette $OA$, $OB$, $OC$ sono $x = -2$, $y = 2x + 5$ e $y = \frac{2}{3}x + \frac{7}{3}$. Nessuna ha pendenza negativa, quindi sono rette ordinarie, e contengono $A'$, $B'$, $C'$. Le rette $AB$, $A'B'$, $AC$, $A'C'$ hanno pendenze $\frac{3}{2}$, $\frac{5}{4}$, $\frac{1}{3}$, $0$, quindi sono anch'esse ordinarie, e $P = (6, 14)$ e $Q = (4, 4)$ come in $\mathbb{R}^2$.

La retta $BC$ ha pendenza $-2$ sopra l'asse e lo attraversa in $x = \frac{5}{2}$. La retta $B'C'$ ha pendenza $-10$ e lo attraversa in $x = \frac{29}{10}$. Sopra l'asse non si incontrano, poiché le rette ordinarie si incontrano in $(3, -1)$. Sotto l'asse sono $y = -(x - \frac{5}{2})$ e $y = -5(x - \frac{29}{10})$, che si incontrano in $R = (3, -\frac{1}{2})$. La retta di Moulton per $P$ e $Q$ ha pendenza $5$, quindi è la retta ordinaria $y = 5x - 16$. In $x = 3$ ha $y = -1$, quindi non passa per $R$.
:::

::: solution exr:rpp-counting-axioms
Sia $\ell$ una retta. Due rette distinte hanno al massimo un punto in comune, poiché due punti appartengono a una sola retta. Ciascuno degli $n + 1$ punti di $\ell$ appartiene a $n$ rette diverse da $\ell$. Quindi $(n + 1)n$ rette diverse da $\ell$ incontrano $\ell$, e ciascuna di esse è contata una volta. Contando le coppie di un punto e una retta per esso si ottiene $b(n + 1) = (n^2 + n + 1)(n + 1)$, dove $b$ è il numero delle rette. Quindi ci sono $n^2 + n$ rette diverse da $\ell$, e ciascuna di esse incontra $\ell$.
:::

::: solution exr:rpp-fano-axiom
Scrivi $e_1$, $e_2$, $e_3$, $d$ per i quattro vertici. Il lato $e_1 e_2$ è $z = 0$ e il lato $e_3 d$ è $x = y$, quindi si incontrano in $[1 : 1 : 0]$. Allo stesso modo gli altri punti diagonali sono $[1 : 0 : 1]$ e $[0 : 1 : 1]$. Il determinante di queste tre righe è $-2$. È $0$ esattamente quando $1 + 1 = 0$. Nella @fig:rpp-fano i punti $110$, $101$, $011$ stanno sulla circonferenza.
:::

::: hint exr:rpp-desargues-space-converse
Le rette $AB$ e $A'B'$ si incontrano, quindi $A$, $B$, $A'$, $B'$ stanno in un piano, e le rette $AA'$ e $BB'$ si incontrano. Quindi le tre rette si incontrano a coppie. Non stanno in un piano, poiché quel piano conterrebbe $A$, $B$, $C$ e $A'$, $B'$, $C'$. Ora sia $Z = BB' \cap CC'$. Se $Z$ non appartiene ad $AA'$, il piano per $AA'$ e $Z$ contiene $BB'$ e $CC'$, poiché ciascuna di esse incontra $AA'$ e passa per $Z$.
:::

::: hint exr:rpp-moulton-affine
Siano $(x_1, y_1)$ e $(x_2, y_2)$ con $x_1 < x_2$. Se la pendenza ordinaria è almeno $0$, usa la retta ordinaria. Se entrambi i punti sono sull'asse o sopra di esso, usa la retta spezzata con la pendenza superiore $(y_2 - y_1)/(x_2 - x_1)$. Se entrambi sono sull'asse o sotto di esso, usa il doppio di questa pendenza. Se $y_1 > 0 > y_2$, la pendenza superiore deve essere $m = (2y_2 - y_1)/(x_2 - x_1)$, che è negativa. Per le parallele, due rette spezzate con la stessa pendenza superiore sono traslazioni orizzontali l'una dell'altra. Due rette con pendenze diverse si incontrano almeno una volta per il teorema dei valori intermedi, e al massimo una volta per la prima parte.
:::

::: solution exr:rpp-bruck-ryser
I numeri fino a $30$ che non sono potenze di un primo sono $6$, $10$, $12$, $14$, $15$, $18$, $20$, $21$, $22$, $24$, $26$, $28$, $30$. Quelli che lasciano resto $1$ o $2$ nella divisione per $4$ sono $6$, $10$, $14$, $18$, $21$, $22$, $26$, $30$. Di questi, $10 = 9 + 1$, $18 = 9 + 9$ e $26 = 25 + 1$ sono somme di due quadrati, e il teorema esclude $6$, $14$, $21$, $22$ e $30$. Escluso $10$ dalla ricerca di Lam, i casi aperti sono $12$, $15$, $18$, $20$, $24$, $26$, $28$.
:::

::: solution exr:rpp-incidence-matrix
L'elemento $(i, k)$ di $MM^{T}$ è il numero di rette che contengono sia il punto $i$ sia il punto $k$. Per $i = k$ vale $n + 1$, per il @thm:rpp-counts. Per $i \ne k$ vale $1$, per P1. Quindi $MM^{T} = nI + J$. Il vettore con tutte le componenti uguali a $1$ è un autovettore di $J$ con autovalore $N$, e i vettori le cui componenti hanno somma $0$ sono autovettori con autovalore $0$. Quindi $nI + J$ ha gli autovalori $n + N = (n + 1)^2$ una volta e $n$ con molteplicità $N - 1$. Il suo determinante $(n + 1)^2 n^{N - 1}$ non è $0$, ed è $\det(M)^2$, quindi $M$ è invertibile.
:::
