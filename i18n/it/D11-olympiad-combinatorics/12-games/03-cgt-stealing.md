---
title: Furto della strategia
source: content/D11-olympiad-combinatorics/12-games/03-cgt-stealing.md
source_hash: "455e9f15"
translator: agent
reviewed_by: ""
---

Per alcuni giochi possiamo dimostrare che vince il primo giocatore e non avere ancora idea di come. La dimostrazione suppone che il secondo giocatore abbia una strategia vincente e poi fa usare al primo giocatore quella stessa strategia contro il suo proprietario. Questo è il **furto della strategia**. Serve una proprietà del gioco: una mossa in più, o un pezzo in più sulla scacchiera, non nuoce mai al giocatore che la possiede.

## Tris su una scacchiera qualsiasi

Prendi un insieme finito di caselle e alcuni suoi sottoinsiemi, le **linee**. Due giocatori, a turno, prendono una casella ancora libera. Il primo che possiede tutte le caselle di una linea vince e, se tutte le caselle sono prese e nessuno ha vinto, la partita è pari. Il tris ha 9 caselle e 8 linee. Il gioco del $k$ in riga su una scacchiera $m \times n$ ha come linee le file di $k$ caselle contigue in orizzontale, in verticale e lungo le diagonali. Questi giochi sono partigiani, poiché ogni giocatore ha un proprio segno.

::: proposition prop:cgt-tic-tac-toe (Il primo giocatore non perde)
In un gioco di questo tipo il secondo giocatore non ha una strategia vincente. Quindi il primo giocatore può assicurarsi la vittoria o il pareggio.
:::

::: proof
Supponi che il secondo giocatore abbia una strategia vincente $\sigma$. Il primo giocatore gioca nel modo seguente. Con la prima mossa prende una casella qualsiasi, che chiamiamo casella extra. Da lì in poi finge che la casella extra sia libera e di essere il secondo giocatore, e risponde a ogni mossa dell'avversario con la mossa che $\sigma$ indica. Se $\sigma$ chiede la casella extra, che ha già, prende invece una casella libera qualsiasi, che diventa la nuova casella extra. Se nessuna casella è libera, la partita è finita.

In ogni momento il primo giocatore possiede le caselle del secondo giocatore fittizio più una casella extra, e l'avversario possiede esattamente le caselle del primo giocatore fittizio. Quindi ogni mossa è legale. Una casella extra non nuoce mai: possedere più caselle può solo completare più linee, e non toglie niente all'avversario. Nel gioco fittizio $\sigma$ vince, quindi il secondo giocatore fittizio completa prima una linea. Nel gioco reale il primo giocatore completa allora una linea non più tardi, e l'avversario non prima. Quindi questa strategia vince per il primo giocatore contro ogni gioco del secondo.

Ora lascia che il secondo giocatore usi $\sigma$ contro questa strategia. Entrambe le strategie vincono contro ogni gioco, e due giocatori non possono entrambi vincere la stessa partita. Questa contraddizione mostra che $\sigma$ non esiste. Per la forma del teorema di Zermelo per i giochi con pareggi, dopo il @thm:cgt-zermelo, il primo giocatore può quindi assicurarsi almeno il pareggio.
:::

Per il tris su 9 caselle, entrambi i giocatori possono assicurarsi il pareggio. Il programma examples/D11/tictactoe lo dimostra con una ricerca su tutte le 5478 posizioni che si possono incontrare in una partita. La dimostrazione qui sopra non dice niente su quale dei due risultati valga per una scacchiera più grande.

## Chomp

Una tavoletta di cioccolato ha $m$ righe e $n$ colonne di caselle. La casella nell'angolo in basso a sinistra è avvelenata. Due giocatori si alternano nel scegliere una casella ancora presente e mangiarla, insieme a tutte le caselle sopra di essa e alla sua destra. Il giocatore che deve mangiare la casella avvelenata perde. Nel linguaggio della Sezione 1, la casella avvelenata non può essere scelta, e il giocatore che non può muovere perde. D. Gale descrisse questo gioco nel 1974 [@gale1974], e il nome Chomp venne dopo.

Scrivi le caselle come coppie $(x, y)$, con $x$ la colonna da sinistra e $y$ la riga dal basso, entrambe a partire da 0. La mossa in $(a, b)$ toglie ogni casella $(x, y)$ con $x \ge a$ e $y \ge b$, il blocco della mossa. Chomp è imparziale, ed è finito, poiché ogni mossa toglie almeno una casella. La @fig:cgt-chomp mostra nel primo riquadro una mossa su una scacchiera con 4 righe e 7 colonne.

::: theorem thm:cgt-chomp (Il primo giocatore vince a Chomp)
Su ogni scacchiera di $m$ righe e $n$ colonne diversa da quella con una sola casella, $m = n = 1$, la scacchiera piena è una posizione N.
:::

::: proof
Sia $c = (n - 1, m - 1)$ la casella nell'angolo in alto a destra. Non è la casella avvelenata, poiché la scacchiera ha più di una casella. Quindi il primo giocatore può scegliere quella casella, e la mossa mangia solo $c$. Sia $X$ la scacchiera senza $c$.

Per il @thm:cgt-zermelo, $X$ è una posizione P o una posizione N. Se $X$ è una posizione P, la scacchiera piena ha una mossa che porta a una posizione P, ed è quindi una posizione N.

Se $X$ è una posizione N, allora $X$ ha una mossa $Y$ che è una posizione P, raggiunta con una mossa in una casella $(a, b)$. Il blocco di $(a, b)$ contiene $c$, poiché $n - 1 \ge a$ e $m - 1 \ge b$. Quindi la mossa in $(a, b)$ sulla scacchiera piena toglie le stesse caselle, $c$ compresa, e dà anch'essa $Y$. Anche in questo caso la scacchiera piena ha una mossa che porta a una posizione P, ed è quindi una posizione N.
:::

::: figure fig:cgt-chomp {fig=d11-cgt-chomp}
Chomp su 4 righe e 7 colonne, con la casella avvelenata barrata. Primo riquadro: la mossa nella casella in colonna 3 e riga 1 toglie il blocco ombreggiato. Secondo riquadro: la prima mossa della dimostrazione del @thm:cgt-chomp mangia la casella in alto a destra. Terzo riquadro: una risposta nella stessa casella del primo. La casella in alto a destra, scura, è già sparita, ma il blocco della risposta la contiene, quindi la scacchiera dopo la risposta è la scacchiera dopo una prima mossa in quella casella.
:::

Il primo giocatore ruba la risposta alla mossa nell'angolo. Se la risposta è buona, il primo giocatore avrebbe potuto farla come prima mossa. La dimostrazione mostra che esiste una prima mossa vincente, ma non quale. Per le scacchiere quadrate e per le scacchiere di due righe, la mossa vincente è nota (@exr:cgt-chomp-square, @exr:cgt-chomp-two-rows). Per un rettangolo generico, non si conosce nessuna regola per la mossa vincente.

## Hex

Hex si gioca su una scacchiera a forma di rombo, con $n$ righe di $n$ caselle esagonali. Ogni giocatore possiede due lati opposti della scacchiera: il primo giocatore quello superiore e quello inferiore, il secondo giocatore quello sinistro e quello destro. I giocatori si alternano nel mettere un sasso del proprio tipo su una casella vuota. Il primo giocatore vince con una catena di sassi del proprio tipo, ciascuno adiacente al precedente, dal lato superiore al lato inferiore. Il secondo giocatore vince con una catena simile dal lato sinistro al lato destro.

Il gioco non ha pareggi. Il fatto seguente è il teorema di Hex.

::: theorem thm:cgt-hex (Il teorema di Hex)
Quando ogni casella della scacchiera contiene un sasso, esattamente uno dei due giocatori ha una catena che unisce i due lati di quel giocatore.
:::

D. Gale diede una dimostrazione con una passeggiata lungo i lati tra caselle con sassi diversi, e mostrò che il teorema è equivalente al teorema del punto fisso di Brouwer nel piano [@gale1979]. Lasciamo la dimostrazione all'@exr:cgt-hex-theorem. Il programma della @fig:cgt-hex verifica il teorema su 2000 scacchiere piene, scelte a caso, con 7 righe.

::: figure fig:cgt-hex {fig=d11-cgt-hex}
Due scacchiere piene di Hex con 7 righe di 7 caselle. Il primo giocatore possiede le caselle scure e i lati superiore e inferiore, disegnati con linee continue. Il secondo giocatore possiede le caselle chiare e i lati sinistro e destro, disegnati tratteggiati. Primo riquadro: una catena di caselle scure, segnata da punti, unisce il lato superiore e quello inferiore. Secondo riquadro: una catena di caselle chiare unisce il lato sinistro e quello destro. Su ogni scacchiera solo uno dei giocatori ha una catena simile.
:::

::: proposition prop:cgt-hex-first (Il primo giocatore vince a Hex)
Su ogni scacchiera di $n$ righe di $n$ caselle, il primo giocatore ha una strategia vincente.
:::

::: proof
Una partita finisce dopo al massimo $n^2$ mosse, quando la scacchiera è piena o un giocatore ha vinto. Per il @thm:cgt-hex non può finire in parità. Quindi per il teorema di Zermelo uno dei giocatori ha una strategia vincente.

Supponi che il secondo giocatore ne abbia una. Il primo giocatore la ruba come nella dimostrazione della @prop:cgt-tic-tac-toe. Metti un sasso in qualsiasi punto, poi gioca la strategia del secondo giocatore e ignora il sasso extra. Quando la strategia richiede la casella del sasso extra, metti un sasso in un altro punto qualsiasi. Un sasso extra non nuoce mai in Hex, poiché può solo aggiungere alle catene del suo proprietario. Quindi la strategia rubata vince per il primo giocatore, contro ogni gioco. Allora le due strategie, giocate l'una contro l'altra, vincerebbero entrambe, e questo è impossibile. Quindi il primo giocatore ha la strategia vincente.
:::

La strategia vincente è nota solo per scacchiere piccole. Sulla scacchiera con 2 righe e sulla scacchiera con 3 righe, un primo sasso nel punto giusto vince in fretta (@exr:cgt-hex-small). Per le scacchiere grandi, nessuno conosce una prima mossa vincente.

::: check chk:cgt-stealing
1. Perché la dimostrazione del @thm:cgt-chomp non funziona sulla scacchiera con una sola casella?
2. Su una scacchiera di Chomp con 1 riga e $n \ge 2$ caselle, qual è la mossa vincente?
3. Nella dimostrazione della @prop:cgt-tic-tac-toe, perché il problema nasce solo quando $\sigma$ chiede la casella extra, e non un'altra casella che il primo giocatore possiede?
4. Dove la dimostrazione della @prop:cgt-hex-first usa il @thm:cgt-hex?
:::
