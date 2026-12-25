---
title: I sette gruppi di fregio
source: content/G2-classical-geometry/04-wallpaper-groups/02-wpg-frieze.md
source_hash: "e27a0165"
translator: agent
reviewed_by: ""
---

Un fregio su un muro, una fila di impronte nella sabbia e l'ornamento in cima a un tempio greco si ripetono in una sola direzione. La @fig:wpg-friezes mostra sette fregi, ciascuno formato da copie di un'unica bandiera. Alcuni si possono ribaltare, alcuni hanno un mezzo giro e alcuni una glissoriflessione. Dimostriamo che non esistono altri tipi.

::: figure fig:wpg-friezes {fig=g2-wpg-friezes width=0.95}
I sette gruppi di fregio. Ogni riga è l'orbita di una bandiera sotto il gruppo. I nomi di Conway sono a sinistra. A destra sono il nome internazionale e la firma dell'orbifold. Le bandiere grigie sono immagini riflesse di quelle colorate.
:::

::: definition def:wpg-frieze-group (Gruppo di fregio)
Un **gruppo di fregio** è un gruppo discreto di isometrie $G$ il cui insieme dei vettori di traslazione è $\Lambda = \mathbb{Z}\mathbf{u}$ per un vettore $\mathbf{u} \ne 0$.
:::

::: lean def:wpg-frieze-group
:::

Il gruppo della riga superiore della @fig:wpg-friezes è generato da $\tau_{(1, 0)}$. È un gruppo di fregio. Il gruppo della scacchiera dell'@ex:wpg-chessboard non è un gruppo di fregio, poiché ha due traslazioni indipendenti. I gruppi finiti del @thm:ipl-leonardo non sono gruppi di fregio.

Sia $G$ un gruppo di fregio. Coniughiamo $G$ con una similitudine $x \mapsto kQx$, con $k > 0$ e $Q$ una matrice di rotazione, che manda $\mathbf{u}$ in $(1, 0)$. Per la @prop:ipl-conjugation il coniugato è di nuovo un gruppo di isometrie, e le sue traslazioni sono i multipli di $\tau = \tau_{(1, 0)}$. D'ora in poi quindi $\Lambda = \mathbb{Z}(1, 0)$. Scriviamo $S_0 = \operatorname{diag}(1, -1)$ e $S_{\pi/2} = \operatorname{diag}(-1, 1)$ per le matrici di riflessione rispetto all'asse $x$ e all'asse $y$, come nella @prop:ipl-o2.

Per la @prop:wpg-point-group-acts ogni $A$ in $G_0$ manda $\Lambda$ su $\Lambda$, quindi $A(1, 0) = (\pm 1, 0)$. Le matrici di $O(2)$ con questa proprietà sono $I$, $-I$, $S_0$ e $S_{\pi/2}$. Formano un gruppo $V$ con quattro elementi, e $G_0$ è uno dei suoi cinque sottogruppi $\{I\}$, $\{I, -I\}$, $\{I, S_0\}$, $\{I, S_{\pi/2}\}$ e $V$. Ora troviamo gli elementi con ciascuna matrice.

- Un elemento $h(x) = -x + b$ è il mezzo giro attorno a $b/2$.
- Un elemento $r(x) = S_{\pi/2}x + b$ soddisfa $r^2 = \tau_{S_{\pi/2}b + b} = \tau_{(0, 2b_2)}$. Questo appartiene a $T$ solo se $b_2 = 0$, e allora $r$ è la riflessione rispetto alla retta verticale $x = b_1/2$.
- Un elemento $s(x) = S_0 x + b$ soddisfa $s^2 = \tau_{(2b_1, 0)}$, quindi $2b_1$ è un intero. Se $b_1$ è un intero, allora $\tau^{-b_1}s$ è la riflessione rispetto alla retta orizzontale $y = b_2/2$. Se $b_1$ è un intero più $1/2$, allora $s$ è una glissoriflessione lungo quella retta, e nessun elemento con matrice $S_0$ è una riflessione.

::: theorem thm:wpg-seven-friezes (I sette gruppi di fregio) {lean="none: the proof is long and is left to a later pass"}
Ogni gruppo di fregio è coniugato per una similitudine a esattamente uno dei sette gruppi della tabella. Ogni gruppo della tabella è generato da $\tau = \tau_{(1, 0)}$ e dalle applicazioni nell'ultima colonna.

| Nome | Internazionale | Orbifold | $G_0$ | Generatori oltre a $\tau$ |
| --- | --- | --- | --- | --- |
| saltello | p1 | $\infty\infty$ | $\{I\}$ | nessuno |
| passo | p11g | $\infty\times$ | $\{I, S_0\}$ | $x \mapsto S_0 x + (1/2, 0)$ |
| passo di lato | p1m1 | ${*}\infty\infty$ | $\{I, S_{\pi/2}\}$ | $x \mapsto S_{\pi/2} x$ |
| saltello con giravolta | p2 | $22\infty$ | $\{I, -I\}$ | $x \mapsto -x$ |
| passo di lato con giravolta | p2mg | $2{*}\infty$ | $V$ | $x \mapsto S_{\pi/2} x$, $x \mapsto S_0 x + (1/2, 0)$ |
| salto | p11m | $\infty{*}$ | $\{I, S_0\}$ | $x \mapsto S_0 x$ |
| salto con giravolta | p2mm | ${*}22\infty$ | $V$ | $x \mapsto S_{\pi/2} x$, $x \mapsto S_0 x$ |
:::

::: proof
Dopo il primo coniugio, $\Lambda = \mathbb{Z}(1, 0)$, e $G$ è generato da $\tau$ e da un elemento con ciascuna matrice di $G_0$, per la @prop:wpg-exact-sequence. Un altro coniugio, con una traslazione $\tau_{\mathbf{c}}$ lascia invariato $\tau$ e, per la @prop:ipl-conjugation, sposta di $\mathbf{c}$ ogni centro, ogni specchio e ogni asse di glissoriflessione. Esaminiamo i cinque gruppi puntuali.

$G_0 = \{I\}$: allora $G = \langle \tau \rangle$, il **saltello**.

$G_0 = \{I, -I\}$: $G$ ha un mezzo giro. Portiamo il suo centro in $O$. Allora $G$ è generato da $\tau$ e da $x \mapsto -x$, il **saltello con giravolta**.

$G_0 = \{I, S_{\pi/2}\}$: $G$ ha una riflessione rispetto a una retta verticale. Portiamo la retta sull'asse $y$. Questo dà il **passo di lato**.

$G_0 = \{I, S_0\}$: $G$ ha una riflessione o una glissoriflessione con asse orizzontale, e ha un elemento $S_0 x + b$ con $b_1 = 0$ oppure $b_1 = 1/2$. Portiamo l'asse sull'asse $x$, così che $b_2 = 0$. Con $b_1 = 0$ si ottiene il **salto**, e con $b_1 = 1/2$ il **passo**.

$G_0 = V$: $G$ ha una riflessione rispetto a una retta verticale, per l'elenco qui sopra. Portiamo questa retta sull'asse $y$. Una traslazione verticale lascia invariato l'asse $y$, quindi possiamo anche portare l'asse orizzontale degli elementi con matrice $S_0$ sull'asse $x$. Come prima, $G$ contiene $x \mapsto S_0 x$ (il **salto con giravolta**) oppure $x \mapsto S_0 x + (1/2, 0)$ (il **passo di lato con giravolta**).

I sette gruppi non sono coniugati tra loro. Una similitudine $x \mapsto kQx + \mathbf{c}$ coniuga le parti lineari mediante $Q$ e trasforma riflessioni in riflessioni e glissoriflessioni in glissoriflessioni. Trasforma la direzione di $\Lambda$ nella direzione della nuova $\Lambda$, quindi conserva l'angolo fra uno specchio, o un asse di glissoriflessione, e le traslazioni. Il gruppo puntuale, insieme alla direzione delle sue matrici di riflessione rispetto a $\Lambda$, distingue tutti i gruppi, tranne il passo dal salto e il passo di lato con giravolta dal salto con giravolta. In ciascuna di queste due coppie il secondo gruppo ha una riflessione rispetto a una retta orizzontale e il primo no.
:::

I nomi saltello (*hop*), passo (*step*), passo di lato (*sidle*), salto (*jump*) e le loro forme con giravolta (*spinning*) vengono dal libro di Conway, Burgiel e Goodman-Strauss [@conway2008]. Descrivono le impronte di una persona che cammina lungo il fregio. I nomi internazionali si leggono nel modo seguente: la lettera p, poi la simmetria nella direzione trasversale al fregio, poi la simmetria nella direzione del fregio. Lì $m$ è uno specchio, $g$ un asse di glissoriflessione, $1$ nulla e $2$ un mezzo giro. La firma dell'orbifold è l'oggetto della @sec:wpg-recognize.

::: example ex:wpg-frieze-zigzag (Un fregio a zigzag)
Prendi il fregio formato dai segmenti da $(k, 0)$ a $(k + 1/2, 1)$ e da $(k + 1/2, 1)$ a $(k + 1, 0)$ per tutti i numeri interi $k$, uno zigzag. Le traslazioni sono le potenze di $\tau$. Le rette verticali $x = k/2$ per i punti in alto e per quelli in basso sono specchi, quindi $S_{\pi/2} \in G_0$. Il mezzo giro attorno al punto medio $(1/4, 1/2)$ di un segmento manda quel segmento in sé e manda lo zigzag in sé, quindi $-I \in G_0$. Allora $G_0 = V$. L'applicazione $(x, y) \mapsto (x + 1/2, 1 - y)$ manda ogni punto inferiore $(k, 0)$ nel punto superiore $(k + 1/2, 1)$ e ogni punto superiore in uno inferiore, quindi manda lo zigzag in sé; è una glissoriflessione lungo la retta $y = 1/2$. Gli altri elementi con matrice $S_0$ sono questa glissoriflessione seguita da una potenza di $\tau$, quindi ciascuno di essi scorre di un intero più $1/2$, e nessuno è una riflessione. Quindi il gruppo è il passo di lato con giravolta, p2mg.
:::

::: pitfall pit:wpg-frieze-isomorphic
I sette gruppi di fregio sono sette gruppi a meno di coniugio, non a meno di isomorfismo. Come gruppi astratti il saltello e il passo sono entrambi ciclici infiniti: il passo è generato dalla sua glissoriflessione $\gamma$, con $\gamma^2 = \tau$. Il passo di lato, il saltello con giravolta e il passo di lato con giravolta sono tutti isomorfi al gruppo diedrale infinito. La classificazione conta i modi in cui un gruppo può collocarsi nel piano, non i gruppi astratti.
:::

::: check chk:wpg-frieze
1. Quale gruppo di fregio ha la fila di lettere $\ldots$ D D D $\ldots$?
2. Quale gruppo di fregio ha la fila $\ldots$ N N N $\ldots$?
3. L'applicazione $x \mapsto S_0 x + (1/3, 0)$ appartiene a un gruppo di fregio con $\Lambda = \mathbb{Z}(1, 0)$?
:::
