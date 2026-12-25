---
title: Riconoscere uno schema
source: content/G2-classical-geometry/04-wallpaper-groups/06-wpg-recognize.md
source_hash: "d1314bcd"
translator: agent
reviewed_by: ""
---

Dato un motivo su un muro, quale dei diciassette gruppi è il suo gruppo? La dimostrazione del @thm:wpg-seventeen dà una serie di domande a cui possiamo rispondere guardando: l'ordine massimo di una rotazione, se ci sono specchi, e dove stanno gli assi di glissoriflessione e i centri di rotazione. Li disponiamo come uno schema nella @fig:wpg-flowchart e poi incontriamo un secondo nome per ogni gruppo, che dice anche come si divide il motivo in pezzi.

::: figure fig:wpg-flowchart {fig=g2-wpg-flowchart width=1}
Uno schema che dà il nome al gruppo di un motivo. Si parte dall'ordine massimo $n$ di una rotazione e si risponde ad al massimo tre domande. Ogni foglia dà il nome internazionale e la firma dell'orbifold.
:::

Ogni domanda della @fig:wpg-flowchart ha la stessa risposta per gruppi affinemente equivalenti, come nella dimostrazione del @thm:wpg-seventeen, e le foglie sono le diciassette righe. Quindi lo schema è corretto. Per usarlo, cerca prima i centri di rotazione. Un centro di rotazione di ordine $n$ è un punto attorno al quale $n$ copie di una figura si dispongono a rotazione. Uno specchio è una retta con il motivo uguale dalle due parti, ma riflesso. Un asse di glissoriflessione è una retta per cui il motivo torna uguale solo dopo la riflessione e uno scorrimento.

::: example ex:wpg-chessboard-chart (La scacchiera)
Prendi le piastrelle dell'@ex:wpg-chessboard. La scacchiera ha quarti di giro attorno ai centri delle caselle e solo mezzi giri attorno agli angoli, poiché un quarto di giro attorno a un angolo scambia i colori. Quindi $n = 4$. Le rette per i centri delle caselle, parallele ai lati o alle diagonali, sono specchi. Le rette dei lati non lo sono, poiché una riflessione rispetto a esse scambia i colori. Ogni centro di quarto di giro sta su uno specchio e lo schema dà p4m. Confronta la @fig:wpg-opening: lì i centri delle quarti di giro non stanno su alcuno specchio e lo schema dà p4g.
:::

Ora dividiamo un motivo nei suoi pezzi più piccoli.

::: definition def:wpg-fundamental-domain (Dominio fondamentale) {lean="none: Mathlib has fundamental domains for a measure, but not domains bounded by finitely many arcs"}
Un **dominio fondamentale** di un gruppo cristallografico piano $G$ è un insieme chiuso $D$, limitato da un numero finito di archi, tale che gli insiemi $g(D)$ con $g \in G$ coprano il piano. Inoltre gli interni di $g(D)$ e $g'(D)$ sono disgiunti per $g \ne g'$.
:::

Una cella è un dominio fondamentale del gruppo delle sole traslazioni, il gruppo p1. Per la scacchiera un dominio fondamentale è il triangolo con vertici $(1/2, 1/2)$, $(3/2, 1/2)$ e $(1, 1)$, i centri di due caselle vicine e un angolo in comune. I suoi lati stanno su tre specchi. La @fig:wpg-domains mostra altri quattro esempi.

::: figure fig:wpg-domains {fig=g2-wpg-domains width=1}
Domini fondamentali di p1, p2, p4m e p6m, in colore. Le loro aree sono l'area di una cella divisa per $1$, $2$, $8$ e $12$.
:::

::: proposition prop:wpg-domain-area (L'area di un dominio fondamentale) {lean="none: the statement uses fundamental domains bounded by finitely many arcs, which this library has not defined yet"}
Sia $D$ un dominio fondamentale di un gruppo cristallografico piano $G$. Allora l'area di $D$ è l'area di $\Lambda$ divisa per $\lvert G_0 \rvert$.
:::

::: proof
Sia $k = \lvert G_0 \rvert$ e siano $g_1, \ldots, g_k$ elementi di $G$, uno per ogni matrice di $G_0$. Ogni elemento di $G$ è $\tau g_i$ per un unico $i$ e un unico $\tau \in T$. Quindi l'unione $D'$ degli insiemi $g_i(D)$ ha area $k$ volte l'area di $D$, e le immagini di $D'$ sotto $T$ coprono il piano con interni disgiunti. Tagliamo $D'$ lungo le rette della griglia di celle di $\Lambda$ e spostiamo ogni pezzo nella cella $Q$ in $O$ mediante un vettore di $\Lambda$. I pezzi spostati coprono $Q$, poiché le immagini di $D'$ coprono il piano, e non si sovrappongono, poiché le immagini hanno interni disgiunti. Quindi l'area di $D'$ è l'area di $Q$.
:::

Un dominio fondamentale non deve essere un poligono. La @fig:wpg-tiling parte dal rombo che è un dominio fondamentale di p3, piega un lato e piega nello stesso modo il lato in cui la rotazione attorno a $O$ lo manda. Fa lo stesso per gli altri due lati. Il risultato è di nuovo un dominio fondamentale e le sue copie ricoprono il piano. È il metodo delle tassellazioni di Escher.

::: figure fig:wpg-tiling {fig=g2-wpg-tiling width=0.95}
Una piastrella per p3. (a) Il rombo $OC_1C_2C_1'$ è un dominio fondamentale. Il lato $OC_1$ è piegato nella curva $f$ e la rotazione di $120^\circ$ attorno a $O$ copia $f$ sul lato $OC_1'$. Il lato $C_2C_1'$ è piegato in $g$ e la rotazione attorno a $C_2$ copia $g$ su $C_2C_1$. (b) Le copie della piastrella riempiono il piano. Ogni colore appartiene a una matrice del gruppo puntuale.
:::

Un dominio fondamentale con i suoi lati incollati dal gruppo è una superficie con alcuni punti speciali. Conway descrive questa superficie con una breve parola [@conway2008].

::: definition def:wpg-orbifold-signature (Firma dell'orbifold) {lean="none: the definition uses classes of rotation centres and of mirror lines, which this library has not defined yet"}
La **firma dell'orbifold** di un gruppo cristallografico piano è una parola con queste parti, in quest'ordine. Per ogni classe di centri di rotazione che non stanno su uno specchio, l'ordine della rotazione. Poi, per ogni classe di specchi che delimitano il pezzo, una stella $*$ seguita dagli ordini delle rotazioni nei punti in cui gli assi si incontrano su di esso. Poi una croce $\times$ per ogni classe di glissoriflessioni che fanno il giro del dominio senza attraversare uno specchio, oppure $\mathrm{o}$ se non ci sono rotazioni, specchi o glissoriflessioni. Due punti o due rette stanno nella stessa classe se un elemento del gruppo manda uno sull'altro.
:::

Per i gruppi della @fig:wpg-seventeen-a le firme sono o (p1), 2222 (p2), ${*}{*}$ (pm), $\times\times$ (pg), ${*}\times$ (cm), ${*}2222$ (pmm), $22{*}$ (pmg), $22\times$ (pgg), $2{*}22$ (cmm). Con rotazioni di ordine almeno $3$ sono 442 (p4), ${*}442$ (p4m), $4{*}2$ (p4g), 333 (p3), ${*}333$ (p3m1), $3{*}3$ (p31m), 632 (p6) e ${*}632$ (p6m). Per p4g, le quarti di giro non stanno su uno specchio, il che dà il 4. Le mezzi giri stanno agli angoli degli specchi, il che dà ${*}2$.

::: theorem thm:wpg-cost (Il costo di una firma) {lean="none: the statement uses orbifold signatures, which this library has not defined yet"}
Assegna a ogni parte di una firma un costo: $2$ per $\mathrm{o}$, $1$ per $*$ e per $\times$, $(n - 1)/n$ per una cifra $n$ prima della prima stella e $(n - 1)/(2n)$ per una cifra $n$ dopo di essa. Allora la firma di ogni gruppo cristallografico piano ha costo totale $2$. Viceversa, ogni parola di questo tipo con costo $2$ è la firma di un gruppo cristallografico piano.
:::

Qui non dimostriamo questo teorema. Segue dalla caratteristica di Eulero della superficie e la dimostrazione si trova in [@conway2008]. Lo verifichiamo sull'elenco: per p4g, $\frac{3}{4} + 1 + \frac{1}{4} = 2$, e per p6, $\frac{5}{6} + \frac{2}{3} + \frac{1}{2} = 2$.

::: pitfall pit:wpg-domain-cell
Una cella del reticolo è un dominio fondamentale solo per p1. Per qualsiasi altro gruppo, la cella contiene $\lvert G_0 \rvert$ domini fondamentali. Non contare le copie di un motivo in una cella per trovare il reticolo: conta le copie che sono traslazioni di una copia.
:::

::: check chk:wpg-recognize
1. Un motivo ha rotazioni di ordine $3$ e nessuno specchio, ma ha assi di glissoriflessione. È possibile?
2. Qual è l'area di un dominio fondamentale di p6m con il reticolo $\Lambda_6$?
3. Verifica il @thm:wpg-cost per $2{*}22$.
:::
