---
title: La colorazione a scacchiera
source: content/D11-olympiad-combinatorics/08-colouring-tiling/01-tile-chessboard.md
source_hash: "98654f0e"
translator: agent
reviewed_by: ""
---

In questo capitolo una scacchiera è disegnata su carta a quadretti. I quadretti della carta sono le caselle, e la casella $(x, y)$ è il quadrato di lato 1 con il vertice in basso a sinistra nel punto $(x, y)$, per interi $x$ e $y$. Quindi $x$ conta le colonne da sinistra e $y$ le righe dal basso, entrambi a partire da 0. La scacchiera $m \times n$ ha $m$ righe e $n$ colonne: è l'insieme delle caselle $(x, y)$ con $0 \le x < n$ e $0 \le y < m$.

## Scacchiere e tassellazioni

::: definition def:tile-tiling (Tassellazione)
Una scacchiera è un insieme finito di caselle. Una forma è un insieme finito di caselle, e una tessera di una forma è una sua copia portata in un'altra posizione, anche ruotata o riflessa se il problema lo permette. Una **tassellazione** di una scacchiera $B$ mediante un insieme di forme è un insieme di tessere di queste forme che sono sottoinsiemi di $B$, a due a due disgiunte, e che insieme coprono $B$.
:::

Quindi le tessere di una tassellazione formano una [[partition|partizione]] della scacchiera. Un domino è una forma di due caselle con un lato in comune, e una tassellazione a domino è una tassellazione con domino, disposti in una delle due direzioni. Il grafo della griglia di una scacchiera $B$ ha come vertici le caselle di $B$ e un arco tra due caselle con un lato in comune. Una tassellazione a domino di $B$ è la stessa cosa di un [[perfect-matching|accoppiamento perfetto]] di questo grafo. Ogni domino è un arco dell'accoppiamento.

Colora la casella $(x, y)$ di scuro quando $x + y$ è pari e di chiaro quando $x + y$ è dispari. Questa è la colorazione a scacchiera, e l'angolo $(0, 0)$ è scuro. Due caselle con un lato in comune differiscono di 1 in una coordinata, quindi hanno colori diversi. Nel linguaggio dei grafi, i colori dividono il grafo della griglia in due parti, e il grafo è [[bipartite-graph|bipartito]].

::: proposition prop:tile-balance (I domino equilibrano i colori)
Se una scacchiera si può ricoprire con i domino, allora ha tante caselle scure quante caselle chiare.
:::

::: proof
Ogni domino copre due caselle con un lato in comune, una scura e una chiara. Una tassellazione con $t$ domino copre $t$ caselle scure e $t$ caselle chiare, e queste sono tutte le caselle della scacchiera.
:::

::: lean prop:tile-balance
:::

::: example ex:tile-mutilated (La scacchiera mutilata)
togli le caselle $(0, 0)$ e $(7, 7)$ dalla scacchiera $8 \times 8$, come nella @fig:tile-opening. Entrambe hanno somma pari delle coordinate, quindi entrambe sono scure. La scacchiera aveva 32 caselle di ciascun colore, quindi restano 30 caselle scure e 32 caselle chiare. Per la @prop:tile-balance non esiste nessuna tassellazione a domino.
:::

Questa dimostrazione è il modello di un **ragionamento per colorazione**. Colora le caselle della scacchiera. Trova una quantità a cui ogni tessera dà sempre lo stesso contributo, qui il numero di caselle scure meno il numero di caselle chiare, che è 0 per ogni domino. Somma su tutte le tessere per trovare quale deve essere la quantità su una scacchiera ricoperta. Se la scacchiera ha un altro valore, non può essere ricoperta. La quantità è un invariante nel senso del Capitolo 2: mettere una tessera in più non la cambia.

Un ragionamento per colorazione dimostra che una tassellazione non esiste. Non può dimostrare che una tassellazione esiste. La scacchiera con sei caselle $(0, 1)$, $(1, 0)$, $(1, 1)$, $(2, 1)$, $(2, 2)$, $(3, 1)$ ha tre caselle scure e tre caselle chiare, ma non ha tassellazione a domino. La casella $(1, 0)$ ha un solo vicino, $(1, 1)$, quindi una tassellazione deve mettere un domino su queste due caselle. Allora la casella $(0, 1)$ non ha più vicini liberi. Quando la condizione sulla colorazione è soddisfatta, la questione resta aperta, e per deciderla serve una costruzione o un altro ragionamento.

## Il teorema di Gomory

Per la scacchiera meno due caselle, la colorazione dà tutta la risposta. Se le due caselle hanno lo stesso colore, la @prop:tile-balance esclude una tassellazione. Se hanno colori diversi, una tassellazione esiste sempre. R. E. Gomory trovò una dimostrazione con un unico cammino chiuso, che R. Honsberger pubblicò nel 1973 [@honsberger1973].

::: theorem thm:tile-gomory (Gomory)
togli una casella scura e una casella chiara dalla scacchiera $8 \times 8$. Le 62 caselle rimanenti possono essere ricoperte da domino.
:::

::: proof
Percorri la scacchiera come nel primo riquadro della @fig:tile-gomory. Parti da $(0, 0)$ e vai verso destra lungo la riga inferiore fino a $(7, 0)$. Poi vai avanti e indietro attraverso le colonne da 1 a 7: a sinistra lungo la riga 1, a destra lungo la riga 2, e così via fino alla riga 7, che finisce in $(1, 7)$. Poi scendi lungo la colonna 0 da $(0, 7)$ a $(0, 1)$ e fai un passo per tornare a $(0, 0)$. Questo cammino chiuso $c_0, c_1, \dots, c_{63}$ visita ciascuna delle 64 caselle una volta, e due caselle consecutive sul cammino, comprese $c_{63}$ e $c_0$, hanno un lato in comune. Nei termini del Capitolo 10 di D1, è un [[hamiltonian-cycle|ciclo hamiltoniano]] del grafo della griglia.

I vicini sul cammino hanno colori diversi, quindi i colori si alternano lungo di esso. Siano le caselle tolte $c_i$ e $c_j$ con $i < j$. Hanno colori diversi, quindi $j - i$ è dispari. Il cammino si spezza in due pezzi: $c_{i+1}, \dots, c_{j-1}$, con $j - i - 1$ caselle, e $c_{j+1}, \dots, c_{63}, c_0, \dots, c_{i-1}$, con $64 - (j - i) - 1$ caselle. Entrambi i numeri sono pari, e un pezzo può essere vuoto. Dividi ogni pezzo in coppie consecutive, a partire da un estremo. Ogni coppia ha un lato in comune, quindi è un domino, e i domino ricoprono la scacchiera senza $c_i$ e $c_j$, come nel secondo riquadro della @fig:tile-gomory.
:::

::: figure fig:tile-gomory {fig=d11-tile-gomory}
La dimostrazione di Gomory. Primo riquadro: un cammino chiuso attraverso tutte le 64 caselle. Le caselle tolte $(2, 1)$ e $(5, 5)$, di colori diversi, lo tagliano in un pezzo pieno e un pezzo tratteggiato, ciascuno con un numero pari di caselle. Secondo riquadro: i 31 domino ricavati dai due pezzi.
:::

La dimostrazione usa due fatti sulla scacchiera: il grafo della griglia ha un cammino chiuso attraverso tutte le caselle, e i colori si alternano lungo ogni cammino. Il primo fatto vale per ogni scacchiera $m \times n$ con $m$ pari e $n \ge 2$, quindi il teorema di Gomory vale anche per queste scacchiere (@exr:tile-gomory-general). Per una scacchiera con un numero dispari di caselle non esiste un cammino chiuso attraverso tutte le caselle, poiché i colori si alternano lungo di esso.

::: check chk:tile-chessboard
1. La scacchiera $8 \times 8$ privata delle caselle $(0, 0)$ e $(0, 7)$ può essere ricoperta da domino? E privata di $(0, 0)$ e $(2, 6)$?
2. Nella dimostrazione del @thm:tile-gomory, elenca $c_0, \dots, c_9$ e trova $i$ e $j$ per le caselle tolte $(2, 1)$ e $(5, 5)$ della @fig:tile-gomory.
3. Perché la dimostrazione non funziona quando le due caselle tolte hanno lo stesso colore?
:::
