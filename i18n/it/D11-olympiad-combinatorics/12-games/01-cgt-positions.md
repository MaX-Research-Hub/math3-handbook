---
title: Posizioni e vittoria
source: content/D11-olympiad-combinatorics/12-games/01-cgt-positions.md
source_hash: "6157f0df"
translator: agent
reviewed_by: ""
---

Nei giochi di questo capitolo ci sono due giocatori, che muovono a turno. Entrambi vedono tutta la posizione, e non ci sono dadi né carte a decidere. Prima diamo le definizioni precise, poi scopriamo quali posizioni sono vinte.

## Giochi e posizioni

::: definition def:cgt-impartial (Gioco combinatorio, gioco imparziale)
Un **gioco combinatorio** ha un insieme di posizioni e una posizione iniziale. Per ogni posizione esiste un insieme di posizioni raggiungibili con una mossa, le opzioni della posizione. I due giocatori muovono a turno a partire dalla posizione iniziale, e ogni mossa porta dalla posizione corrente a una delle sue opzioni. Richiediamo che il gioco sia finito: le posizioni sono in numero finito e nessuna partita visita una posizione due volte. Una posizione senza opzioni è una posizione terminale.

Il gioco è un **gioco imparziale** quando entrambi i giocatori hanno le stesse opzioni in ogni posizione. Si gioca secondo la regola della **vittoria normale** quando il giocatore che non può muovere, in una posizione terminale, perde.
:::

Un gioco in questo senso è un [[state-graph|grafo di stati]], come nella @def:ivt-state-graph, con un arco da ogni posizione a ciascuna delle sue opzioni. La condizione che nessuna partita visiti una posizione due volte dice che gli archi non formano alcun ciclo. Quindi ogni partita finisce, e la sua lunghezza è al massimo il numero delle posizioni.

Il mucchio della @fig:cgt-opening è un gioco imparziale. Le sue posizioni sono i mucchi $0, 1, \dots, n$, le opzioni di $k$ sono $k - 1$ e $k - 2$ quando sono almeno 0, e l'unica posizione terminale è 0. Negli scacchi e nel tris i due giocatori hanno pezzi diversi, quindi questi giochi non sono imparziali. Sono giochi **partigiani**. La maggior parte della teoria di questo capitolo riguarda i giochi imparziali con vittoria normale, ma le Sezioni 2 e 3 trattano anche alcuni giochi partigiani.

Poiché entrambi i giocatori hanno le stesse mosse in un gioco imparziale, l'esito di una posizione dipende solo dal fatto che vinca il giocatore che deve muovere o l'altro giocatore.

::: definition def:cgt-p-position (posizione P e posizione N)
Sia $x$ una posizione di un gioco imparziale con vittoria normale. Allora $x$ è una **posizione P** se il giocatore precedente, quello che ha mosso per ultimo, può assicurarsi la vittoria da $x$. È una **posizione N** se il giocatore successivo, quello che deve muovere adesso, può assicurarsi la vittoria da $x$.
:::

Assicurarsi la vittoria significa avere una **strategia vincente**: una regola che sceglie una mossa a ogni turno, tale che ogni partita che segue la regola finisca con una vittoria, qualunque cosa faccia l'altro giocatore. La definizione non dice che ogni posizione sia di uno dei due tipi. Il teorema seguente lo dimostra.

## Etichettare dalla fine

::: theorem thm:cgt-zermelo (Ogni posizione ha un vincitore)
In un gioco imparziale finito con vittoria normale, ogni posizione è una posizione P oppure una posizione N, non entrambe. Una posizione è una posizione P esattamente quando ciascuna delle sue opzioni è una posizione N. In particolare, ogni posizione terminale è una posizione P.
:::

::: proof
Per una posizione $x$ sia $r(x)$ la lunghezza della partita più lunga che inizia in $x$. È finita, poiché nessuna partita visita una posizione due volte. Ogni opzione $y$ di $x$ ha $r(y) < r(x)$, perché una partita da $y$ con una mossa in più davanti è una partita da $x$. Usiamo l'induzione forte su $r(x)$.

Se $r(x) = 0$, allora $x$ è terminale. Il giocatore che deve muovere perde subito, quindi $x$ è una posizione P e non è una posizione N.

Sia $r(x) \ge 1$. Per induzione ogni opzione di $x$ è una posizione P o una posizione N, non entrambe. Supponi che qualche opzione $y$ sia una posizione P. Allora il giocatore che deve muovere va in $y$ e da lì in poi segue la strategia che vince $y$ per il giocatore precedente. Così vince, quindi $x$ è una posizione N. L'altro giocatore non ha alcuna strategia che vinca $x$, perché quella strategia dovrebbe battere ogni mossa, anche la mossa verso $y$.

Supponi invece che ogni opzione di $x$ sia una posizione N. Qualunque mossa faccia il giocatore che deve muovere, l'altro giocatore diventa allora il giocatore successivo in una posizione N e lì ha una strategia vincente. Quindi $x$ è una posizione P e, come prima, non è una posizione N.
:::

::: lean thm:cgt-zermelo
:::

La dimostrazione è un algoritmo. Etichetta di P le posizioni terminali. Poi etichetta di N una posizione appena una delle sue opzioni ha etichetta P, ed etichetta di P una posizione appena tutte le sue opzioni hanno etichetta N. Le posizioni con $r(x)$ più piccolo ricevono prima la propria etichetta. Nella @fig:cgt-opening le etichette salgono lungo l'albero dalle foglie.

La dimostrazione dà anche una strategia vincente. Da una posizione N, muovi verso una posizione P. L'altro giocatore muove poi verso una posizione N, poiché ogni opzione di una posizione P è una posizione N, e tu muovi di nuovo verso una posizione P. La partita finisce in una posizione terminale, che è una posizione P, e il giocatore che ci arriva con l'ultima mossa vince.

Nel 1913 E. Zermelo scrisse sugli scacchi, un gioco partigiano che può finire in parità [@zermelo1913]. I libri spesso presentano il suo risultato come un teorema di questo tipo, benché il suo articolo ponesse altre domande [@schwalbe2001]. La stessa induzione lo dimostra. Prendi un gioco finito con due giocatori, a informazione completa e senza caso, dove una partita può finire con una vittoria per uno dei due giocatori o con un pareggio. Allora vale esattamente una di queste tre cose: il primo giocatore può assicurarsi la vittoria, il secondo giocatore può assicurarsi la vittoria, oppure ciascun giocatore può assicurarsi almeno il pareggio. Usiamo questa forma per il tris e per Hex nella Sezione 3.

## Giochi di sottrazione

Sia $S$ un insieme di interi positivi. Nel **gioco di sottrazione** con l'insieme $S$, la posizione è un mucchio di sassi e una mossa toglie $s$ sassi per qualche $s$ in $S$. Il giocatore che non può muovere perde. Il gioco della @fig:cgt-opening è il gioco di sottrazione con $S = \{1, 2\}$.

::: example ex:cgt-take-one-two (Prendi uno o due)
Nel gioco di sottrazione con $S = \{1, 2\}$, un mucchio di $n$ sassi è una posizione P esattamente quando $3$ divide $n$.

Verifichiamo la condizione del @thm:cgt-zermelo per l'insieme $P = \{0, 3, 6, \dots\}$. Il mucchio 0 sta in $P$. Da un mucchio $3m$ con $m \ge 1$, le mosse portano a $3m - 1$ e $3m - 2$, che non stanno in $P$. Da un mucchio $3m + 1$, la mossa che toglie un sasso porta a $3m$, che sta in $P$. Da un mucchio $3m + 2$, togliere due sassi porta a $3m$. Quindi ogni posizione fuori da $P$ ha un'opzione in $P$, e le opzioni delle posizioni in $P$ stanno fuori da $P$. Per induzione forte su $n$, le posizioni P sono esattamente le posizioni in $P$.
:::

La dimostrazione dell'esempio ha una forma che useremo più volte. Per dimostrare che un insieme $P$ di posizioni è l'insieme delle posizioni P, basta verificare due cose:

1. Nessuna mossa porta da una posizione di $P$ a una posizione di $P$;
2. Da ogni posizione fuori da $P$, qualche mossa porta dentro $P$.

Le posizioni terminali stanno allora in $P$ per la seconda condizione, poiché non hanno mosse. Un'induzione su $r(x)$ come nella dimostrazione del @thm:cgt-zermelo mostra che $P$ è esattamente l'insieme delle posizioni P.

::: example ex:cgt-one-three-four (Prendi uno, tre o quattro)
Nel gioco di sottrazione con $S = \{1, 3, 4\}$, un mucchio di $n$ sassi è una posizione P esattamente quando $n$ lascia resto 0 o 2 dividendo per 7.

Sia $P$ l'insieme di questi mucchi. Per la prima condizione, prendi $n$ in $P$ e $s$ in $S$. I resti di $n - s$ per $n \equiv 0$ sono $6, 4, 3$, e per $n \equiv 2$ sono $1, 6, 5$, tutti modulo 7. Nessuno di essi è 0 o 2. Per la seconda condizione, un mucchio con resto 1, 3, 4, 5 o 6 ha una mossa dentro $P$. Prendi 1 dai resti 1 e 3, prendi 4 da 4 e da 6, e prendi 3 da 5. Queste mosse sono legali, poiché il mucchio è almeno grande quanto il suo resto.
:::

Il primo riquadro della @fig:cgt-subtraction mostra le posizioni P di questo gioco. Scritte in righe di 7, riempiono due colonne. Un insieme $S$ finito dà spesso un periodo di questo tipo. La Sezione 6 dimostra che vale per ogni $S$ finito. Un $S$ infinito può dare posizioni P senza alcuno schema. Il secondo riquadro mostra il gioco del problema seguente.

::: figure fig:cgt-subtraction {fig=d11-cgt-subtraction}
Primo riquadro: i mucchi da 0 a 34 del gioco di sottrazione con $S = \{1, 3, 4\}$, in righe di 7. Le posizioni P sono evidenziate; sono i mucchi con resto 0 o 2. Secondo riquadro: i mucchi da 0 a 71 del gioco della @prop:cgt-prime-heap, dove una mossa toglie un numero di sassi uguale a un primo meno 1, in righe di 12. Le posizioni P fino a 71 sono 0, 3, 8, 11, 32, 35, 56, 59, 64 e 67.
:::

::: proposition prop:cgt-prime-heap (Putnam 2006, Problema A2)
Alice e Bob giocano a turni togliendo sassi da un mucchio che inizialmente contiene $n$ sassi. Il numero di sassi tolti a ogni turno deve essere un numero primo meno 1. Vince il giocatore che prende l'ultimo sasso. Alice muove per prima. Dimostra che esistono infiniti $n$ tali che Bob ha una strategia vincente. (Per esempio, se $n = 17$, Alice potrebbe togliere 6 sassi, lasciando 11; poi Bob potrebbe togliere 1 sasso, lasciando 10; allora Alice può prendere i sassi rimasti e vincere.)

È il Problema A2 della gara Putnam del 2006 [@putnam2006].
:::

Bob vince da $n$ esattamente quando $n$ è una posizione P del gioco di sottrazione con $S = \{p - 1 : p \text{ primo}\} = \{1, 2, 4, 6, 10, 12, \dots\}$. Abbiamo bisogno di infinite posizioni P. Il nostro elenco fino a 71 ne contiene dieci, ma non mostra alcuna regola, quindi ragioniamo per assurdo.

::: proof
Supponi che l'insieme delle posizioni P sia finito. Contiene 0, quindi ha un elemento massimo $M \ge 0$. Sia
$$ n = (M + 2)! + M + 1 . $$
Allora $n > M$, quindi $n$ è una posizione N. Per il @thm:cgt-zermelo essa ha una posizione P $b$ tra le sue opzioni, con $0 \le b \le M$. La mossa toglie $n - b$ sassi, quindi $n - b + 1$ è un primo. Ma
$$ n - b + 1 = (M + 2)! + (M + 2 - b) , $$
e $2 \le M + 2 - b \le M + 2$. Quindi $M + 2 - b$ divide $(M + 2)!$, e divide anche $n - b + 1$. Poiché $n - b + 1 > M + 2 - b \ge 2$, il numero $n - b + 1$ non è primo. Questa contraddizione mostra che le posizioni P sono infinite, e Bob vince da ciascuna di esse.
:::

La dimostrazione non individua alcuna posizione P. Mostra solo che oltre ogni $M$ esiste un mucchio senza mossa verso un mucchio di al più $M$ sassi. I numeri $(M + 2)! + 2, \dots, (M + 2)! + M + 2$ sono $M + 1$ numeri composti consecutivi, e la dimostrazione li usa per bloccare ogni mossa da $n$ all'insieme $\{0, \dots, M\}$.

::: check chk:cgt-positions
1. Un mucchio di 15 sassi è una posizione P o una posizione N del gioco di sottrazione con $S = \{1, 2\}$? Indica una mossa vincente, se esiste.
2. Nel gioco di sottrazione con $S = \{1, 3, 4\}$, trova una mossa vincente da 20 e da 26.
3. Perché ogni posizione terminale è una posizione P con la vittoria normale?
4. Nella dimostrazione della @prop:cgt-prime-heap con $M = 3$, quanto vale $n$ e quali numeri di sassi può togliere una mossa da $n$ per raggiungere un mucchio di al più 3 sassi?
:::
