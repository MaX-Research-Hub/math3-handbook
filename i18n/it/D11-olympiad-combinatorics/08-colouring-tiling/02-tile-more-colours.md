---
title: Più colori
source: content/D11-olympiad-combinatorics/08-colouring-tiling/02-tile-more-colours.md
source_hash: "dd72c189"
translator: agent
reviewed_by: ""
---

Un domino ha due caselle, e per lui bastano due colori. Per una barra di $k$ caselle in una riga o in una colonna, la barra $1 \times k$, servono $k$ colori. Assegna alla casella $(x, y)$ il colore $(x + y) \bmod k$, uno tra $0, 1, \dots, k - 1$. Lungo una riga i colori sono $0, 1, \dots, k - 1, 0, 1, \dots$, e lo stesso vale lungo una colonna. Così ogni barra di $k$ caselle consecutive in una riga o in una colonna copre ogni colore esattamente una volta. Una scacchiera ricoperta da $t$ barre ha esattamente $t$ caselle di ciascun colore.

## Barre di lunghezza $k$

::: theorem thm:tile-bars (Barre)
Sia $k \ge 1$. La scacchiera $a \times b$ può essere ricoperta da barre $1 \times k$, in righe e in colonne, se e solo se $k$ divide $a$ oppure $k$ divide $b$.
:::

::: proof
Se $k$ divide $b$, disponi $b/k$ barre una di seguito all'altra in ogni riga. Se $k$ divide $a$, fai lo stesso in ogni colonna.

Ora supponi che $k$ non divida né $a$ né $b$. Scrivi $a = qk + r$ e $b = sk + t$ con $0 < r < k$ e $0 < t < k$ e, per la simmetria tra righe e colonne, poni $r \le t$. Dividi la scacchiera in tre parti, come nel secondo riquadro della @fig:tile-strips. Le righe da 0 a $qk - 1$ formano una scacchiera con $qk$ righe. Le colonne rimanenti da 0 a $sk - 1$ formano una scacchiera con $sk$ colonne. L'angolo restante ha $r$ righe e $t$ colonne. Le prime due parti possono essere ricoperte con barre, quindi contengono ciascun colore lo stesso numero di volte. Resta da dimostrare che questo non vale per l'angolo.

Numera le caselle dell'angolo come $(u, v)$ a partire dalla sua casella in basso a sinistra, con $0 \le u < t$ e $0 \le v < r$. Il colore di una casella è $(u + v) \bmod k$, poiché l'angolo inizia dalla casella $(sk, qk)$. La somma $u + v$ è al massimo $r + t - 2 < 2k$. Il colore $r - 1$ deriva solo dalla somma $u + v = r - 1$, poiché $r - 1 + k > r + t - 2$. Quella somma ha $r$ soluzioni, con $v = 0, 1, \dots, r - 1$. Il colore $t$ deriva solo dalla somma $u + v = t$, che ha le $r - 1$ soluzioni con $v = 1, \dots, r - 1$, poiché $u \le t - 1$ richiede $v \ge 1$. I colori $r - 1$ e $t$ sono diversi, poiché $r - 1 < t < k$. Quindi l'angolo, e con esso tutta la scacchiera, ha più caselle di colore $r - 1$ che di colore $t$. Una tassellazione con barre darebbe numeri uguali, quindi non esiste.
:::

::: figure fig:tile-strips {fig=d11-tile-strips}
Il colore $(x + y) \bmod 4$ sulla scacchiera $6 \times 6$. Primo riquadro: ogni barra di quattro caselle copre i colori 0, 1, 2, 3 una volta, ma la scacchiera ha 9, 10, 9 e 8 caselle dei quattro colori. Secondo riquadro: la scacchiera come una parte $4 \times 6$, una parte $2 \times 4$ e un angolo $2 \times 2$. Le due parti contengono ogni colore lo stesso numero di volte, e l'angolo ha due caselle di colore 1 e nessuna di colore 3.
:::

Per la scacchiera $6 \times 6$ e $k = 4$ la dimostrazione ha $r = t = 2$, e l'angolo ha due caselle di colore $r - 1 = 1$ e una casella di colore $t = 2$. L'area della scacchiera, 36, è divisibile per 4, quindi un conteggio delle caselle non esclude una tassellazione. La colorazione invece sì.

## Mattoni

Il caso di un rettangolo ricoperto da rettangoli si riduce alle barre. Un mattone è un rettangolo $a \times b$, messo sulla scacchiera in una delle due direzioni.

::: corollary cor:tile-bricks (Mattoni nel piano)
Se la scacchiera $m \times n$ può essere ricoperta da mattoni $a \times b$, allora $a$ divide $m$ oppure $n$, e $b$ divide $m$ oppure $n$.
:::

::: proof
Ogni mattone, in una delle due direzioni, può essere diviso in barre $1 \times a$: è composto da $b$ barre di lunghezza $a$ affiancate. Quindi una tassellazione con mattoni dà una tassellazione con barre $1 \times a$, e il @thm:tile-bars mostra che $a$ divide $m$ oppure $n$. Lo stesso vale per $b$.
:::

Le due divisibilità possono riguardare lo stesso lato. I mattoni $1 \times 2$ ricoprono la scacchiera $2 \times 3$, e sia 1 che 2 dividono 2. N. G. de Bruijn ha dimostrato il risultato per scatole nello spazio, e ha determinato quali mattoni riempiono una scatola solo in questo modo [@debruijn1969]. La sua dimostrazione usa la colorazione complessa della @sec:tile-weights.

## Diagonali in due direzioni

Una colorazione può anche dire dove sta un pezzo mancante. Qui una scacchiera è ricoperta da barre e una singola casella.

::: example ex:tile-monomino (Barre di tre e una casella)
La scacchiera $8 \times 8$ è ricoperta da 21 barre $1 \times 3$ e una singola casella. Dove può trovarsi la casella singola?

Colora la casella $(x, y)$ con $(x + y) \bmod 3$. Ogni barra copre una volta ciascun colore, e la scacchiera ha 22 caselle di colore 1 e 21 caselle per ciascuno dei colori 0 e 2. Le 21 barre coprono 21 caselle di ogni colore, quindi la casella singola ha colore 1: $x + y \equiv 1 \pmod 3$. Rifletti la scacchiera rispetto alla sua linea mediana verticale, che manda $(x, y)$ in $(7 - x, y)$. La tassellazione riflessa ha la sua casella singola in $(7 - x, y)$, quindi anche $7 - x + y \equiv 1$, cioè $x - y \equiv 0 \pmod 3$. Allora $2x \equiv 1$, da cui $x \equiv 2$ e $y \equiv 2 \pmod 3$. La casella singola è una tra $(2, 2)$, $(2, 5)$, $(5, 2)$ e $(5, 5)$. Ciascuno dei quattro posti funziona: l'@exr:tile-monomino-build chiede la tassellazione.

La seconda colorazione, $(x - y) \bmod 3$, corre lungo le altre diagonali. È arrivata qui grazie a una simmetria della scacchiera. Questo è un trucco comune: quando una colorazione lascia più candidati, applica alla colorazione una simmetria della scacchiera e prendi i candidati comuni.
:::

::: check chk:tile-more-colours
1. Quali tra le scacchiere $6 \times 10$, $8 \times 9$ e $10 \times 15$ possono essere ricoperte da barre $1 \times 4$? E da barre $1 \times 6$?
2. Nella dimostrazione del @thm:tile-bars con $k = 5$, $r = 2$ e $t = 3$, elenca le caselle dell'angolo con i colori 1 e 3.
3. La scacchiera $12 \times 15$ può essere ricoperta da mattoni $2 \times 8$?
:::
