---
title: Colorazioni per le mosse
source: content/D11-olympiad-combinatorics/08-colouring-tiling/05-tile-moves.md
source_hash: "c47ec93f"
translator: agent
reviewed_by: ""
---

Anche una colorazione segue un pezzo che si muove. Se ogni mossa cambia i colori in modo noto, i colori danno un invariante del processo, nel senso del Capitolo 2. Questa sezione usa le colorazioni per un gioco di solitario e per il cavallo.

## Il solitario dell'IMO 1993

Il Problema 3 delle XXXIV Olimpiadi Internazionali di Matematica, tenutesi a Istanbul nel 1993, è un gioco su una scacchiera infinita [@imo1993]. All'inizio $n^2$ pezzi riempiono un blocco $n \times n$ di caselle, un pezzo in ogni casella. Una mossa è un salto: un pezzo salta lungo una riga o una colonna sopra un pezzo vicino, nella casella vuota subito oltre. Il pezzo che è stato saltato viene tolto. Per quali $n$ il gioco può terminare con un solo pezzo sulla scacchiera?

::: proposition prop:tile-solitaire (IMO 1993, Problema 3)
Il gioco può terminare con un solo pezzo esattamente quando $n$ non è divisibile per 3.
:::

La dimostrazione ha due parti: una colorazione mostra che $n$ divisibile per 3 non funziona, e una costruzione mostra che gli altri $n$ funzionano.

::: proof
Colora la casella $(x, y)$ con $(x + y) \bmod 3$, come nel primo riquadro della @fig:tile-solitaire. Siano $a_0$, $a_1$ e $a_2$ il numero di pezzi sulle caselle dei colori 0, 1 e 2. Un salto usa tre caselle consecutive di una riga o di una colonna. Le somme $x + y$ di queste caselle sono tre interi consecutivi, quindi le tre caselle hanno i tre colori. Il salto toglie i pezzi da due caselle e ne mette uno sulla terza. Quindi due dei numeri $a_0, a_1, a_2$ diminuiscono di 1 e uno aumenta di 1. Ognuno dei tre numeri cambia la propria parità, quindi le parità di $a_0 - a_1$ e $a_1 - a_2$ restano le stesse.

Sia $n = 3m$. Ogni riga del blocco ha $n$ caselle consecutive e contiene $m$ caselle di ciascun colore. Quindi all'inizio $a_0 = a_1 = a_2 = 3m^2$, e $a_0 - a_1$ e $a_1 - a_2$ sono pari. Con un solo pezzo rimasto, i numeri sono 1, 0 e 0 in qualche ordine, e almeno una delle due differenze è dispari. Quindi nessuna sequenza di salti porta dall'inizio a un solo pezzo.

Ora sia $n$ non divisibile per 3. La costruzione usa una mossa di tre salti, mostrata nel secondo riquadro della @fig:tile-solitaire. Supponi che tre pezzi stiano in una colonna, in $(x, y)$, $(x, y - 1)$ e $(x, y - 2)$, che un quarto pezzo stia in $(x - 1, y)$ e che la casella $(x + 1, y)$ sia vuota. Il pezzo in $(x - 1, y)$ salta in $(x + 1, y)$. Il pezzo in $(x, y - 2)$ salta in $(x, y)$. Il pezzo in $(x + 1, y)$ salta di nuovo in $(x - 1, y)$. I tre pezzi della colonna sono spariti, il quarto pezzo è tornato al suo posto e nessuna altra casella è cambiata. La stessa mossa funziona dopo qualsiasi rotazione o riflessione della scacchiera.

Il blocco sia formato dalle colonne da 0 a $w - 1$ e le righe da 0 a $h - 1$, con $w \ge 2$ e $h \ge 4$, e sia $t = h - 1$ la riga superiore. Liberiamo le tre righe superiori. Per $x = w - 1, w - 2, \dots, 2$, in quest'ordine, la mossa sopra toglie i pezzi della colonna $x$ nelle righe $t$, $t - 1$, $t - 2$, con il quarto pezzo in $(x - 1, t)$. La casella $(x + 1, t)$ è vuota, poiché la sua colonna è già stata liberata oppure si trova fuori dal blocco. Sei pezzi restano nelle tre righe superiori, nelle colonne 0 e 1. Il pezzo in $(0, t - 3)$ li toglie con sei salti: $(0, t)$ in $(2, t)$, $(0, t - 1)$ in $(2, t - 1)$, $(0, t - 3)$ in $(0, t - 1)$, $(2, t)$ in $(2, t - 2)$, $(2, t - 2)$ in $(0, t - 2)$, e $(0, t - 1)$ in $(0, t - 3)$. Alla fine il pezzo è di nuovo in $(0, t - 3)$ e il blocco ridotto a $h - 3$ righe.

Comincia con $n \ge 5$. Libera le tre righe superiori del blocco $n \times n$, con $w = n$ e $h = n$. Poi rifletti la figura rispetto a una diagonale e libera le tre colonne di destra nello stesso modo, con $n$ colonne come altezza e $n - 3 \ge 2$ righe come larghezza. Resta un blocco $(n - 3) \times (n - 3)$. Ripeti finché il lato è 1, 2 o 4; poiché 3 non divide $n$, il lato non diventa mai 3. Con il lato 1 il gioco è finito. Con il lato 2, nel blocco delle caselle $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$, i salti da $(0, 0)$ a $(2, 0)$, da $(0, 1)$ a $(2, 1)$ e da $(2, 1)$ a $(2, -1)$ lasciano un solo pezzo. Con il lato 4, nel blocco delle caselle $(x, y)$ con $0 \le x, y \le 3$, i quindici salti nella tabella qui sotto lasciano un solo pezzo in $(3, 3)$.
:::

Una ricerca al calcolatore ha trovato questi quindici salti per il blocco di lato 4. Ogni voce dà la casella da cui il pezzo salta e la casella in cui atterra, e i salti seguono le righe della tabella.

| Salti | 1º | 2º | 3º | 4º | 5º |
| --- | --- | --- | --- | --- | --- |
| da 1 a 5 | $(0, 1) \to (0, -1)$ | $(0, 2) \to (0, 4)$ | $(1, 1) \to (1, -1)$ | $(0, -1) \to (2, -1)$ | $(1, 2) \to (1, 4)$ |
| da 6 a 10 | $(0, 4) \to (2, 4)$ | $(2, 0) \to (4, 0)$ | $(3, 2) \to (3, 0)$ | $(3, 3) \to (1, 3)$ | $(2, 1) \to (2, 3)$ |
| da 11 a 15 | $(2, 4) \to (2, 2)$ | $(4, 0) \to (2, 0)$ | $(2, -1) \to (2, 1)$ | $(2, 1) \to (2, 3)$ | $(1, 3) \to (3, 3)$ |

::: figure fig:tile-solitaire {fig=d11-tile-solitaire}
Il solitario dell'IMO 1993. Primo riquadro: il blocco $6 \times 6$ con il colore $(x + y) \bmod 3$ di ogni casella, 12 caselle di ciascun colore. Un salto verso destra lascia 11, 11 e 13 pezzi nei colori 0, 1 e 2, e cambiano tutte e tre le parità. Secondo riquadro: tre salti tolgono tre pezzi di una colonna con l'aiuto di un quarto pezzo, che finisce dove è cominciato.
:::

Il programma che disegna la @fig:tile-solitaire esegue tutta la costruzione per ogni $n \le 20$ non divisibile per 3, controlla che ogni salto sia legale e controlla che resti un solo pezzo. La parte della dimostrazione relativa alla colorazione è il solito ragionamento di parità del Capitolo 2, con tre colori invece di due. La costruzione è la parte più faticosa del lavoro, come spesso accade: l'invariante dice quali $n$ non possono funzionare, e solo una costruzione mostra che gli altri sì.

## Il cavallo su una scacchiera di quattro righe

Un cavallo si muove di due caselle in una direzione e di una casella nell'altra. Un giro chiuso del cavallo su una scacchiera visita ogni casella una sola volta con mosse di cavallo e ritorna al punto di partenza con un'ultima mossa. Con la colorazione a scacchiera una mossa del cavallo cambia $x + y$ di 1 o di 3, quindi cambia sempre il colore. Una colorazione dà quindi una condizione. La dimostrazione seguente usa due colorazioni insieme.

::: proposition prop:tile-knight (Nessun giro chiuso su quattro righe)
Per nessun $n \ge 1$ la scacchiera $4 \times n$ ha un giro chiuso del cavallo.
:::

::: proof
Supponi che esista un giro chiuso. Chiama caselle esterne le caselle delle righe 0 e 3 e caselle interne le caselle delle righe 1 e 2, come nel secondo riquadro della @fig:tile-knight. Un cavallo su una riga esterna si muove di 1 o 2 righe, quindi atterra su una riga interna. Così nel giro ogni casella esterna è seguita da una casella interna. Il giro visita $2n$ caselle esterne e $2n$ caselle interne. Ognuna delle $2n$ caselle esterne è seguita da una casella interna, e caselle esterne diverse sono seguite da caselle diverse, quindi i successori sono tutte le $2n$ caselle interne. Così nessuna casella interna è seguita da un'altra casella interna e nel giro chiuso le caselle esterne e interne si alternano.

Anche i colori a scacchiera si alternano lungo il giro. Quindi, lungo il giro, le caselle esterne sono esattamente le caselle di un solo colore. Ma la riga 0 contiene caselle di entrambi i colori quando $n \ge 2$, e per $n = 1$ non esiste nessuna mossa di cavallo. Questa contraddizione dimostra la proposizione.
:::

::: figure fig:tile-knight {fig=d11-tile-knight}
Due colorazioni della scacchiera $4 \times 6$. Primo riquadro: la colorazione a scacchiera; le sei mosse di cavallo da $(2, 1)$ cambiano tutte il colore. Secondo riquadro: le righe esterne 0 e 3 ombreggiate; le tre mosse di cavallo da $(1, 0)$ terminano tutte su una riga interna.
:::

Nessuna delle due colorazioni dimostra la proposizione senza l'altra: la colorazione a scacchiera permette un giro con $2n$ caselle di ciascun colore, e le righe esterne contengono esattamente metà delle caselle. La contraddizione nasce dal confronto tra le due. La stessa idea delle due colorazioni era comparsa nell'@ex:tile-monomino.

::: check chk:tile-moves
1. Nel blocco $4 \times 4$ del solitario trova $a_0$, $a_1$ e $a_2$. Impediscono che alla fine resti un solo pezzo?
2. Esegui i salti per il blocco di lato 2 e disegna la scacchiera dopo ogni salto.
3. Perché la dimostrazione della @prop:tile-knight non funziona per una scacchiera di cinque righe, con le righe 0 e 4 come righe esterne?
:::
