---
title: Una stima e un esempio
source: content/D11-olympiad-combinatorics/11-construction-proofs/01-cons-bound-and-example.md
source_hash: "1d3b0208"
translator: agent
reviewed_by: ""
---

Un problema che chiede il numero massimo con una data proprietà ha due metà. Supponi che la risposta sia $N$. La stima mostra che nessun oggetto ne ha più di $N$. L'esempio è un oggetto con esattamente $N$. Una stima senza esempio può essere troppo generosa, e un esempio senza stima può essere troppo piccolo.

## Re su una scacchiera

::: example ex:cons-kings (Re che non si attaccano)
Un re attacca le otto caselle attorno alla propria casella. Quanti re possiamo mettere su una scacchiera $8 \times 8$ in modo che nessun re ne attacchi un altro?

*La stima.* Dividi la scacchiera in 16 blocchi di $2 \times 2$ caselle. Due caselle qualsiasi di uno stesso blocco si toccano, lungo un lato o in un vertice, quindi ogni blocco contiene al massimo un re. Quindi entrano al massimo 16 re.

*L'esempio.* Metti un re su ogni casella la cui riga e la cui colonna siano entrambe dispari, contando a partire da 1. Due di queste caselle differiscono di almeno 2 in una riga o in una colonna, quindi due di questi 16 re non si attaccano mai.

La risposta è 16. La stima e l'esempio coincidono, e i blocchi della stima mostrano come deve essere un esempio: un re in ogni blocco.
:::

L'esempio qui sopra era facile da indovinare. La maggior parte degli esempi olimpici non lo è. Un buon metodo è guardare la stima e chiedersi quando è esatta. Ogni passaggio della stima che può perdere qualcosa ci dice che cosa deve soddisfare un buon esempio. Qui nessun blocco può essere vuoto.

## Le torri del 2014

Una disposizione di $n$ torri su una scacchiera $n \times n$ è **pacifica** quando ogni riga e ogni colonna contiene esattamente una torre. Numeriamo le righe dall'alto in basso e le colonne da sinistra a destra.

::: proposition prop:cons-rooks (IMO 2014, Problema 2)
Sia $n \ge 2$ un intero. Considera una scacchiera $n \times n$ formata da $n^2$ quadratini unitari. Una configurazione di $n$ torri su questa scacchiera è *pacifica* se ogni riga e ogni colonna contiene esattamente una torre. Trova il più grande intero positivo $k$ tale che, per ogni configurazione pacifica di $n$ torri, esista un quadrato $k \times k$ che non contenga una torre in nessuno dei suoi $k^2$ quadratini unitari.

È il Problema 2 delle Olimpiadi tenutesi a Città del Capo [@imo2014]. La risposta è $k = \lfloor \sqrt{n - 1} \rfloor$.
:::

Prima della dimostrazione esaminiamo i casi piccoli. Per $n = 2$ e $n = 3$ la risposta è 1, e una casella vuota esiste sempre. Per $n = 4$ la risposta è ancora 1, quindi qualche disposizione di 4 torri non lascia alcun quadrato $2 \times 2$ vuoto. Per $n = 5$ la risposta diventa 2. I salti avvengono per $n = 2, 5, 10, 17, \dots$, cioè i quadrati perfetti più uno. Quindi la risposta è $k$ esattamente quando $k^2 + 1 \le n \le (k + 1)^2$.

::: proof
Sia $k = \lfloor \sqrt{n - 1} \rfloor$, quindi $k \ge 1$, $k^2 \le n - 1$ e $(k + 1)^2 \ge n$.

*La stima: ogni disposizione pacifica lascia un quadrato $k \times k$ vuoto.* La torre della colonna 1 stia nella riga $r$. Scegli $k$ righe consecutive che contengano la riga $r$. Questo è possibile, poiché $k \le n$. Queste righe contengono $k$ torri. Una di esse è nella colonna 1, e le altre $k - 1$ torri stanno in altre colonne. Poiché $k^2 + 1 \le n$, le colonne $2, 3, \dots, k^2 + 1$ esistono. Esse formano $k$ blocchi di $k$ colonne consecutive. Le $k - 1$ torri incontrano al massimo $k - 1$ blocchi. Quindi un blocco non contiene alcuna torre nelle righe scelte, e le righe scelte insieme a questo blocco formano un quadrato $k \times k$ vuoto. Lo mostra il primo riquadro della @fig:cons-opening.

*L'esempio: qualche disposizione pacifica non lascia alcun quadrato $(k + 1) \times (k + 1)$ vuoto.* Scrivi $m = k + 1$, quindi $m^2 \ge n$. Supponi dapprima $n = m^2$, e per questo passaggio numera le righe e le colonne da 0 a $m^2 - 1$. Ogni riga ha la forma $im + j$ con $0 \le i, j \le m - 1$. Metti la torre della riga $im + j$ nella colonna $jm + i$. L'applicazione da $(i, j)$ a $(j, i)$ è una biiezione, quindi ogni colonna contiene una torre.

Prendi $m$ righe consecutive. Sono le righe $im + j$ per $j = j_0, \dots, m - 1$, seguite dalle righe $(i + 1)m + j$ per $j = 0, \dots, j_0 - 1$, per certi $i$ e $j_0$. Le torri di queste righe stanno nelle colonne

$$
i + 1, \ m + i + 1, \ \dots, \ (j_0 - 1)m + i + 1, \quad j_0 m + i, \ \dots, \ (m - 1)m + i.
$$

Due numeri vicini in questo elenco differiscono di $m$ oppure di $m - 1$. La prima colonna è al massimo $m - 1$. Se $j_0 = 0$, vale $i \le m - 1$. Se $j_0 \ge 1$, allora la riga $(i + 1)m$ esiste, quindi $i \le m - 2$ e $i + 1 \le m - 1$. L'ultima colonna è $(m - 1)m + i \ge m^2 - m$. Ora prendi $m$ colonne consecutive $c, c + 1, \dots, c + m - 1$ con $0 \le c \le m^2 - m$. La prima colonna con una torre è al massimo $c + m - 1$ e l'ultima è almeno $c$. Quindi se nessuna colonna con una torre cadesse tra queste $m$ colonne, due vicini nell'elenco differirebbero di più di $m$. Questo è impossibile. Quindi ogni quadrato $m \times m$ contiene una torre.

Ora sia $n < m^2$. Tieni il quadrato $n \times n$ in alto a sinistra della scacchiera di lato $m^2$, con le sue torri. Alcune righe di questo quadrato perdono la loro torre, e così alcune colonne. Le torri rimaste sono $n$ meno il numero di righe vuote, e anche $n$ meno il numero di colonne vuote. Quindi il quadrato ha tante righe vuote quante colonne vuote. Abbina ogni riga vuota con una colonna vuota, e metti una nuova torre all'intersezione di ogni coppia. Il risultato è una disposizione pacifica di $n$ torri. Ogni suo quadrato $m \times m$ è un quadrato $m \times m$ della scacchiera grande, e contiene una torre della scacchiera grande, che abbiamo tenuto. Qui serve $m \le n$, e questo vale poiché $m - 1 = k \ge 1$ e $n > (m - 1)^2 \ge m - 1$.
:::

Il secondo riquadro della @fig:cons-opening mostra l'esempio per $m = 3$. Le torri salgono con passi di tre colonne, e ogni gruppo di tre righe incontra ogni blocco di tre colonne.

Il caso $n = m^2$ mostra anche come trovare un esempio. La dimostrazione della stima ha usato $k$ righe consecutive e blocchi di $k$ colonne. In un esempio in cui la stima è esatta, ogni insieme di $m$ righe consecutive deve incontrare ogni blocco di $m$ colonne consecutive. Righe e colonne hanno lo stesso ruolo, e questo suggerisce lo scambio tra $i$ e $j$.

::: check chk:cons-bound-and-example
1. Dimostra che 16 re su una scacchiera $8 \times 8$, a due a due non attaccati, occupano uno per uno tutti i 16 blocchi dell'@ex:cons-kings.
2. Quanto vale $\lfloor \sqrt{n - 1} \rfloor$ per $n = 9$, $10$ e $17$?
3. Per $m = 2$, scrivi la colonna della torre di ciascuna delle righe $0, 1, 2, 3$ nell'esempio, e verifica che ogni quadrato $2 \times 2$ contenga una torre.
4. Dove la dimostrazione della stima usa $k^2 \le n - 1$ e non solo $k^2 \le n$?
:::
