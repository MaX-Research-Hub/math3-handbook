---
title: Soluzioni
source: content/D11-olympiad-combinatorics/04-extremal/solutions.md
source_hash: "5869cfe4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:xtr-largest
1. La dimostrazione usa la circonferenza quando afferma che il numero massimo ha due vicini e la loro media. In una fila questo non vale per i due numeri agli estremi, e i numeri non devono essere uguali: nella fila $1, 2, 3$ si ha $2 = (1 + 3)/2$. Il numero massimo, 3, si trova a un estremo, dove la dimostrazione non dice niente.
2. I vertici sono in numero finito, quindi qualche vertice $v$ porta il numero massimo $M$. I suoi vicini portano numeri al più $M$ con media $M$, quindi portano tutti $M$. Il grafo è connesso, quindi un cammino unisce $v$ a qualsiasi vertice, e $M$ si propaga lungo il cammino.
3. L'insieme dei razionali positivi: ogni $q$ è $\frac q3 + \frac{2q}3$, e $q$, $\frac q3$, $\frac{2q}3$ sono tre numeri distinti.
:::

::: answer chk:xtr-graphs
1. Il vicino $v_2$ chiude il ciclo $v_0 v_1 v_2$, di lunghezza 3. Il grafo ha un ciclo più lungo, $v_0 v_1 v_2 v_3 v_5 v_6 v_4 v_0$, che passa per tutti e sette i vertici. La @prop:xtr-long-cycle dà solo una stima dal basso.
2. Ogni vertice ha un vicino, quindi il grafo ha un arco, e un arco è un cammino con un solo arco. Un singolo arco, o qualsiasi albero, ha $\delta = 1$ e nessun ciclo.
3. Un singolo arco: i suoi due estremi hanno grado 1, e l'unico vicino di ciascuno è l'altro, quindi non hanno un vicino comune.
:::

::: answer chk:xtr-geometry
1. Metti $A$ e $B$ alle due estremità di un lato corto e $C$ e $D$ alle estremità dell'altro lato corto. Sposta leggermente le quattro persone in modo che tutte e sei le distanze siano diverse. Allora $A$ e $B$ si lanciano a vicenda, così come $C$ e $D$. Tutti vengono colpiti.
2. Le due diagonali contengono ciascuna tre punti: due vertici e il centro. I quattro lati ne contengono ciascuno due, e sono le rette ordinarie. Ci sono in totale sei rette.
3. La retta $m$ passa per $P$ e $A$, due punti di $S$, quindi è una retta di $S$. Il punto $B$ appartiene a $S$ e non sta su $m$. Quindi $(B, m)$ è una coppia formata da un punto e una retta che non lo contiene.
:::

::: answer chk:xtr-descent
1. $3^2 + 27^2 = 738 = 9 \cdot 82$ e $3 \cdot 27 + 1 = 82$. Inoltre $27^2 + 240^2 = 58329 = 9 \cdot 6481$ e $27 \cdot 240 + 1 = 6481$. Da $(27, 240)$ il salto sostituisce 240 con $9 \cdot 27 - 240 = 3$, ottenendo $(27, 3)$. Il salto successivo sostituisce 27 con $9 \cdot 3 - 27 = 0$, ottenendo $(0, 3)$, e $9 = 3^2$.
2. L'equazione è $a^2 - ab + b^2 = 1$, cioè $(a - b)^2 + ab = 1$. Se $a$ e $b$ sono entrambi positivi, allora $ab \ge 1$, quindi $ab = 1$ e $a = b = 1$. Se uno dei due è 0, l'altro è 1. Le coppie sono $(1, 1)$, $(1, 0)$ e $(0, 1)$.
3. Nel terzo caso, per ottenere $b^2/a \le a$, serve $b \le a$.
:::

::: answer chk:xtr-arrangements
1. La somma minima si ottiene con $c$ decrescente: $1 \cdot 7 + 2 \cdot 5 + 3 \cdot 3 + 4 \cdot 2 = 34$. La massima si ottiene con $c$ crescente: $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 5 + 4 \cdot 7 = 51$.
2. Poni $R_1 = (0, 0)$, $B_1 = (1, -0.1)$, $R_2 = (2, 0)$, $B_2 = (3, 0.1)$. L'accoppiamento $R_1 B_2$, $R_2 B_1$ non ha incroci, poiché $R_2$ e $B_1$ stanno entrambi sotto la retta $R_1 B_2$, e la sua lunghezza è circa $4.01$. L'accoppiamento $R_1 B_1$, $R_2 B_2$ ha lunghezza circa $2.01$.
3. Il monovariante è la lunghezza totale, non il numero di incroci. La lunghezza totale diminuisce a ogni scambio, quindi nessun accoppiamento può tornare indietro, e gli accoppiamenti sono in numero finito.
:::

## Esercizi

::: solution exr:xtr-choose
(a) Prendi un cammino di lunghezza massima $v_0 \dots v_m$. L'albero è connesso con almeno due vertici, quindi $m \ge 1$. Per il @lem:xtr-end ogni vicino di $v_0$ sta sul cammino. Un vicino $v_j$ con $j \ge 2$ chiuderebbe il ciclo $v_0 v_1 \dots v_j$, e un albero non ha cicli. Quindi $v_1$ è l'unico vicino, e $v_0$ ha grado 1.

(b) Ci sono tre punti non allineati, quindi esistono triangoli di area positiva. Prendine uno, $ABC$, di area minima. Un punto $D$ dell'insieme interno ad esso dà il triangolo $DAB$ di area positiva minore. Un punto $D$ su un lato, diciamo strettamente tra $A$ e $B$, dà il triangolo $DBC$, di area $\frac{|DB|}{|AB|}$ volte quella di $ABC$. Entrambi i casi contraddicono la scelta.

(c) Prendi l'elemento minimo. Non è la somma di due elementi minori, poiché non ce ne sono.
:::

::: solution exr:xtr-integer-board
(a) Aggiungi 10 a ogni numero. I nuovi numeri sono numeri naturali, e ciascuno è ancora la media dei suoi quattro vicini, poiché aggiungere 10 a quattro numeri aggiunge 10 alla loro media. Per l'@ex:xtr-board i nuovi numeri sono tutti uguali, quindi lo sono anche quelli originali.

(b) Metti $c + r$ nella casella della colonna $c$ e riga $r$. I quattro vicini contengono $c + r \pm 1$ due volte, con media $c + r$. Nessuna riga e nessuna colonna è costante. Il passo 2 non vale: non esiste un numero minimo.
:::

::: solution exr:xtr-path-length
Prendi un cammino di lunghezza massima $v_0 v_1 \dots v_m$. Per il @lem:xtr-end almeno $d$ vicini di $v_0$ sono tra $v_1, \dots, v_m$, quindi $m \ge d$. Nel grafo completo $K_{d+1}$ ogni vertice ha grado $d$, e un cammino ha al più $d + 1$ vertici, quindi al più $d$ archi.
:::

::: solution exr:xtr-imo1988-chain
$240^2 + 27^2 = 58329$ e $240 \cdot 27 + 1 = 6481$, e $58329 = 9 \cdot 6481$, quindi $k = 9$. Il salto sostituisce 240 con $9 \cdot 27 - 240 = 3$, ottenendo $(3, 27)$. Il salto successivo sostituisce 27 con $9 \cdot 3 - 27 = 0$, ottenendo $(3, 0)$. Quindi la discesa termina in $(\sqrt 9, 0)$.
:::

::: solution exr:xtr-rearrange-small
La somma minima si ottiene con $c$ decrescente: $1 \cdot 4 + 2 \cdot 3 + 3 \cdot 2 + 4 \cdot 1 = 20$. La massima si ottiene con $c$ crescente: $1 + 4 + 9 + 16 = 30$. I numeri $1, 2, 3, 4$ sono distinti, e per l'@ex:xtr-rearrange ogni ordine minimo è decrescente. Un solo ordine di $1, 2, 3, 4$ è decrescente, quindi solo un ordine dà 20.
:::

::: solution exr:xtr-pie-even
Metti le persone a coppie. In ogni coppia le due persone stanno a 1 metro di distanza, con distanze leggermente diverse tra coppie diverse, e le coppie distano 100 metri l'una dall'altra, in posizioni scelte in modo che tutte le distanze siano diverse. Allora la persona più vicina a ciascuno è il compagno, e i compagni si lanciano a vicenda. Tutti vengono colpiti.
:::

::: solution exr:xtr-descent-three
Un quadrato è $0$ o $1$ modulo 3. Quindi $x^2 + y^2 \equiv 0$ modulo 3 implica $x \equiv y \equiv 0$. Se $z = 0$, allora $x^2 + y^2 = 0$ e $x = y = 0$. Altrimenti prendi una soluzione con $\lvert z \rvert$ positivo minimo. Poiché $3z^2 = x^2 + y^2$ è divisibile per 3, sia $x$ sia $y$ sono multipli di 3. Allora $x^2 + y^2$ è divisibile per 9, quindi 3 divide $z^2$, e 3 divide $z$. Ora $(x/3, y/3, z/3)$ è una soluzione con $0 < \lvert z/3 \rvert < \lvert z \rvert$, e questa è una contraddizione.
:::

::: solution exr:xtr-sqrt-three
Supponi $\sqrt3 = a/b$ con interi positivi, e prendi $b$ minimo. Poiché $1 < \sqrt3 < 2$, si ha $b < a < 2b$, quindi $0 < a - b < b$, e inoltre $3b - a > 0$. Da $a^2 = 3b^2$,
$$ (3b - a)^2 - 3(a - b)^2 = 6b^2 - 2a^2 = 0 . $$
Quindi $\sqrt3 = (3b - a)/(a - b)$, con denominatore positivo minore $a - b$. Questo contraddice la minimalità di $b$.
:::

::: solution exr:xtr-pie-five
Siano $A$ e $B$ due persone che lanciano verso $P$. Poiché $P$ è la persona più vicina ad $A$, $\lvert AP \rvert < \lvert AB \rvert$, e allo stesso modo $\lvert BP \rvert < \lvert AB \rvert$. Quindi $AB$ è il lato più lungo del triangolo $APB$, e l'angolo in $P$ è il suo angolo maggiore. La somma dei tre angoli è $180°$ e non sono tutti uguali, quindi il maggiore supera $60°$. In particolare, $A$ e $B$ non stanno nella stessa direzione da $P$. Ora ordina le persone che lanciano verso $P$ per direzione da $P$. Direzioni vicine formano angoli di più di $60°$, e la somma di questi angoli è $360°$. Quindi ce ne sono al massimo cinque.
:::

::: solution exr:xtr-polygon
Sia $O$ il punto più in basso, e tra i punti più bassi quello più a sinistra. Ogni altro punto si trova sopra la retta orizzontale per $O$, oppure su di essa a destra di $O$. Quindi le direzioni da $O$ agli altri punti hanno angoli in $[0°, 180°)$. Nessuno di essi è uguale a un altro, poiché i punti sono a tre a tre non allineati. Elenca gli altri punti come $P_1, \dots, P_k$ per angolo crescente, e prendi il poligono $O P_1 P_2 \dots P_k O$. Il lato $P_i P_{i+1}$ sta nel settore tra i raggi $O P_i$ e $O P_{i+1}$, e settori diversi si incontrano solo lungo questi raggi. Quindi due lati non vicini non si intersecano, e lati vicini si incontrano solo nel loro vertice comune.
:::

::: solution exr:xtr-max-principle
Le caselle sono in numero finito, quindi qualche casella contiene il numero massimo $M$. Se si trova sul bordo, abbiamo finito. Altrimenti i suoi quattro vicini contengono numeri al più $M$ con media $M$, quindi contengono tutti $M$, e in particolare la casella alla sua sinistra contiene $M$. Ripeti con quella casella. Dopo un numero finito di passi verso sinistra si raggiunge la prima colonna, che è sul bordo, e la casella lì contiene $M$.
:::

::: solution exr:xtr-rearrange-max
Prendi un ordine con la somma massima, e supponi che $c_i > c_j$ per qualche $i < j$. Scambiarli modifica la somma di $(a_i - a_j)(c_j - c_i)$, un prodotto di due numeri negativi, quindi la somma aumenta. Questo è impossibile, quindi l'ordine è crescente. Quando entrambi gli elenchi sono crescenti, l'ordine $b_1, \dots, b_n$ è crescente e dà la somma massima, e l'ordine $b_n, \dots, b_1$ è decrescente e dà la somma minima, per l'@ex:xtr-rearrange. Questo dimostra la disuguaglianza.
:::

::: solution exr:xtr-matching-code
Genera i punti come fa `randomPoints` nei test, ed esegui `Uncross` da `rand.Perm(n)`. Poi confronta la lunghezza dell'ultimo accoppiamento con quella di `Least`. Abbiamo eseguito 300 insiemi per ogni $n$. Le proporzioni di esecuzioni terminate all'accoppiamento minimo erano circa 0.44 per $n = 3$, 0.36 per $n = 4$, 0.22 per $n = 5$, 0.13 per $n = 6$ e 0.04 per $n = 7$. Il numero massimo di scambi era 3, 6, 7, 9 e 9. I tuoi numeri differiranno leggermente, ma la proporzione diminuisce rapidamente al crescere di $n$.
:::

::: solution exr:xtr-lean
Per un `s : Finset ℝ` non vuoto, il lemma `Finset.exists_max_image s id h` fornisce un `x ∈ s` con `y ≤ x` per ogni `y ∈ s`; qui `h : s.Nonempty`. Per un `s : Set ℕ` non vuoto, il termine `wellFounded_lt.min s h` è un elemento di `s` per `WellFounded.min_mem`, e `WellFounded.not_lt_min` afferma che nessun elemento di `s` gli è minore. La prima affermazione richiede che l'insieme sia finito e ammette qualsiasi ordine lineare. La seconda non lo richiede, ma richiede un ordine ben fondato, come l'ordine di ℕ. Sono i due casi del passo 2.
:::

::: solution exr:xtr-area-four
Prendi un triangolo $ABC$ di area massima tra i triangoli con vertici tra i punti; la sua area è al più 1. Traccia per ogni vertice la retta parallela al lato opposto. Le tre rette formano un triangolo $A'B'C'$ i cui lati hanno punti medi $A$, $B$, $C$, quindi la sua area è 4 volte quella di $ABC$, al più 4. Sia $X$ uno dei punti. Supponi che $X$ sia oltre la retta per $A$ parallela a $BC$, dal lato opposto rispetto a $BC$. Allora $X$ è più lontano da $BC$ di $A$, e il triangolo $XBC$ ha area maggiore di $ABC$, e questo è impossibile. Lo stesso vale per le altre due rette. Quindi $X$ appartiene ad $A'B'C'$.
:::

::: solution exr:xtr-de-bruijn-erdos
Per induzione su $n$. Per $n = 3$ i tre punti formano un triangolo con tre rette. Sia $n \ge 4$. Per il @thm:xtr-sylvester-gallai esiste una retta ordinaria per due punti $P$ e $Q$ di $S$. Togli $P$, e sia $S' = S \setminus \{P\}$, con $n - 1 \ge 3$ punti.

Se i punti di $S'$ sono tutti su un'unica retta $m$, allora $P$ non sta su $m$. Le rette di $S$ sono $m$ e le $n - 1$ rette da $P$ ai punti di $S'$, che sono tutte distinte. Sono $n$ rette.

Altrimenti, per induzione $S'$ ha almeno $n - 1$ rette, e ciascuna è una retta di $S$. La retta $PQ$ è una retta di $S$, ma non di $S'$, poiché contiene solo $Q$ da $S'$. Quindi $S$ ha almeno $n$ rette.
:::

::: solution exr:xtr-empty-circle
Siano $A$ e $B$ una coppia di punti più vicini. Per ogni altro punto $X$, il lato $AB$ è un lato minimo del triangolo $AXB$, quindi l'angolo $AXB$ è al più $60°$. Un punto sulla retta $AB$ dà angolo 0, e qualche punto è fuori da questa retta. Prendi un punto $C$ che rende l'angolo $ACB$ massimo; allora $0 < \angle ACB \le 60°$. Sia $\Gamma$ la circonferenza per $A$, $B$, $C$. Un punto $D$ interno a $\Gamma$ dalla stessa parte di $C$ rispetto ad $AB$ vedrebbe $AB$ con un angolo maggiore di $\angle ACB$, per il teorema dell'angolo alla circonferenza, in contraddizione con la scelta di $C$. Poiché $\angle ACB < 90°$, l'arco di $\Gamma$ dall'altra parte di $AB$ è l'arco minore. Un punto $D$ interno a $\Gamma$ da quel lato vede $AB$ con un angolo maggiore di $180° - \angle ACB > 90°$, in contraddizione con $\angle ADB \le 60°$. Un punto interno a $\Gamma$ sulla retta $AB$ sta tra $A$ e $B$, ed è più vicino ad $A$ di quanto $B$ non lo sia, in contraddizione con la scelta di $A$ e $B$. Quindi nessun punto è interno a $\Gamma$.
:::

::: hint exr:xtr-even-cycle
Sia $v_0 v_1 \dots v_m$ un cammino di lunghezza massima. Per il @lem:xtr-end, $v_0$ ha tre vicini sul cammino, $v_1$, $v_i$ e $v_j$ con $1 < i < j$. Considera i tre cicli $v_0 v_1 \dots v_i$, $v_0 v_1 \dots v_j$ e $v_0 v_i v_{i+1} \dots v_j$. Le loro lunghezze sono $i + 1$, $j + 1$ e $j - i + 2$. Se i primi due sono dispari, allora $i$ e $j$ sono pari, e il terzo è pari.
:::

::: hint exr:xtr-imo2007
Modulo $4ab - 1$ si ha $4ab \equiv 1$, quindi $b(4a^2 - 1) = a \cdot 4ab - b \equiv a - b$. Deduci che $4ab - 1$ divide $(a - b)^2$. Supponi che qualche coppia con $a \ne b$ abbia $(a - b)^2 = k(4ab - 1)$ con $k \ge 1$, e prendi una tale coppia con $a + b$ minimo e $a > b$. Come equazione di secondo grado in $a$, l'equazione è $a^2 - (2b + 4kb)a + b^2 + k = 0$, e l'altra radice $a' = (2 + 4k)b - a = (b^2 + k)/a$ è un intero positivo. Non è $b$, poiché $a' = b$ darebbe $k = 0$. La coppia $(a', b)$ appartiene alla famiglia, quindi per la scelta $a' + b \ge a + b$. Allora $a' \ge a$, quindi $b^2 + k = a a' \ge a^2$. Ma $k = (a - b)^2/(4ab - 1) < (a - b)^2 < (a - b)(a + b) = a^2 - b^2$. Questa è una contraddizione.
:::

::: hint exr:xtr-hesse
Tutti e nove i punti stanno sulla curva $x^3 + y^3 + z^3 = 0$. I tre punti con $z = 0$ stanno sulla retta $z = 0$, e allo stesso modo per $x = 0$ e $y = 0$. Ogni altra retta per due dei punti contiene un punto da ciascuno dei tre gruppi. Moltiplicare una coordinata per $\omega$, e scambiare ciclicamente le coordinate, trasforma l'insieme in sé stesso e conserva le rette, quindi bastano pochi determinanti. Ci sono 12 rette, ogni punto sta su 4 di esse, e le 36 coppie di punti si suddividono in 12 rette di 3 coppie ciascuna.
:::
