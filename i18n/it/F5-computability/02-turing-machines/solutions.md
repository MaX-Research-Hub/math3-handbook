---
title: Soluzioni
source: content/F5-computability/02-turing-machines/solutions.md
source_hash: "1394e756"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:turm-analysis
1. La persona deve ricordare il riporto, $0$ o $1$, e dove si trova nel metodo: sta sommando una colonna, oppure ha finito. Bastano pochi stati, qualunque sia la lunghezza dei numeri. Le cifre stesse, e le cifre della somma, sono scritte: venti cifre sono assai più di quanto una mente possa contenere come stato, e numeri più lunghi ne richiederebbero ancora più.
2. Simboli che una persona riesce a distinguere con certezza stanno a una certa distanza minima l'uno dall'altro, e un quadrato ha spazio solo per un numero finito di forme di questo tipo. Un numero di $20$ cifre è una parola di $20$ simboli. La persona la legge una cifra alla volta, e distingue due numeri di questo tipo solo leggendo la cifra in cui differiscono.
3. La persona legge il primo simbolo, lo ricorda nello stato mentale, e si sposta quadrato per quadrato fino alla fine della parola, dove legge e confronta l'ultimo simbolo. Un segno sulla carta può registrare quali simboli sono già stati confrontati. Questo è il piano della macchina Pal della @sec:turm-examples.
:::

::: answer chk:turm-machine
1. Le configurazioni sono $q_0\,1$, $1\,q_0\,\sqcup$, $11\,q_1\,\sqcup$, $1\,q_2\,1$, $q_3\,1$, $q_3\,\sqcup 1$ e $h\,1$. L'esecuzione richiede $6$ passi, e $2 \cdot 1 + 2 \cdot 0 + 4 = 6$.
2. Sulla parola vuota la testina legge $\sqcup$ all'infinito e si sposta a destra all'infinito, quindi l'esecuzione non si ferma mai. Su $1$ la macchina non ha riga per $(q_0, 1)$, quindi si ferma subito, con $1$ sotto la testina. Su $1^x$ si ferma subito quando $x \ge 1$, con uscita $1^x$. Quindi calcola la funzione parziale che vale $x$ per $x \ge 1$ e non è definita in $0$.
3. È $01\,q\,\sqcup$. Il contenuto dalla prima cella non vuota, cella $0$, fino alla cella a sinistra della testina è $01$. Nessuna cella a destra della testina contiene un simbolo, quindi $v$ è il simbolo vuoto sotto la testina.
:::

::: answer chk:turm-examples
1. Su $0111$, $w = 0\,1^3$ e l'esecuzione richiede $2 \cdot 4 + 2 = 10$ passi e lascia $1000$. Su $111 = 1^3$ richiede $2 \cdot 3 + 3 = 9$ passi e lascia $1000$, un simbolo più lungo.
2. Le righe sono $q_0\,0110$, $r_0\,110$, $1\,r_0\,10$, $11\,r_0\,0$, $110\,r_0\,\sqcup$ e $11\,t_0\,0$. Nella prima riga la testina è sulla cella $0$; nella seconda, la cella $0$ è vuota e la testina è sulla cella $1$.
3. Sulle parole il cui primo e ultimo simbolo sono diversi, come $01000$: il primo giro trova la discrepanza, il che costa $2m + 2 = 12$ passi per $m = 5$. Ogni altra parola di lunghezza $5$ richiede prima un giro di $2 \cdot 5 + 1 = 11$ passi e poi almeno altri $2$.
:::

::: answer chk:turm-variants
1. La cella $-3 = -2 - 1$ è occupata dalla cella $2$ di $M'$, sul binario inferiore. Un movimento a sinistra di $M$ la porta a $-4 = -3 - 1$, sul binario inferiore della cella $3$, quindi la testina di $M'$ si sposta a destra.
2. $\ell = 3$, poiché $2^2 = 4 < 5 \le 8 = 2^3$. Un passo di $M$ costa al massimo $3 \cdot 3 + 2 = 11$ passi di $M_2$.
3. $(28 + 1)(2 \cdot 8 + 2 \cdot 28 + 2 \cdot 2 + 5) + 2 \cdot 8 + 3 = 29 \cdot 81 + 19 = 2368$. Il pacchetto conta $651$, meno di un terzo del limite: le testine di Pal2 restano all'interno delle celle dell'ingresso, quindi nella maggior parte dei cicli i marcatori terminali non si spostano verso l'esterno.
:::

::: answer chk:turm-equivalence
1. Il nastro è $\$\#11\#1\#$, poiché $R_0$ è un blocco vuoto. Dopo $\mathrm{dec}(1, k)$ è $\$\#1\#1\#$ e la macchina entra nello stato dell'istruzione successiva.
2. La testina legge $a = 19 \bmod 3 = 1$ e scrive $b = 0$. Allora $L' = \lfloor 5 / 3 \rfloor = 1$ e $R' = 3 (19 - 1 + 0) + (5 \bmod 3) = 54 + 2 = 56$. Sul nastro, le celle a sinistra della testina contenevano $2, 1$ e quelle dalla testina in poi contenevano $1, 0, 2$; dopo la scrittura contengono $0, 0, 2$. La testina si sposta sulla cella che contiene $2$, quindi le celle dalla testina in poi sono $2, 0, 0, 2$, che è $2 + 2 \cdot 27 = 56$, e la cella a sinistra contiene $1 = L'$.
3. $N = 2^1 \cdot 3^0 \cdot 5^2 = 50$. Dopo $\mathrm{inc}(1)$ è $3 \cdot 50 = 150$.
:::

::: answer chk:turm-busy-beaver
1. $\bigl(4 \cdot 3\bigr)^{4} = 20\,736$. Ogni passo scrive un simbolo, quindi dopo $t$ passi al massimo $t$ celle contengono $1$. Una macchina che lascia $\Sigma(n)$ uni ha dunque eseguito almeno $\Sigma(n)$ passi, e $S(n) \ge \Sigma(n)$.
2. La sequenza è $A$ sulla cella vuota, poi $B$, $A$, $B$, $A$, $B$, e l'ultimo passo entra in $H$: $6$ passi, con $1111$ sul nastro. Questo è il campione con due stati: $\Sigma(2) = 4$ e $S(2) = 6$.
3. Sia $M$ una macchina che lascia $\Sigma(n)$ uni, e sia la sua riga $q, a \mapsto b, D, H$ quella con cui si ferma. Sostituisci quella riga con una nuova riga che porta a uno stato $X$ invece che a $H$, e assegna a $X$ le righe $X, 1 \mapsto 1, \mathrm{R}, X$ e $X, \sqcup \mapsto 1, \mathrm{R}, H$. Allora $X$ cammina verso destra sui $1$ fino alla prima cella vuota, scrive $1$ lì e si ferma. Ci sono un numero finito di $1$, quindi trova una cella vuota, e la nuova macchina lascia $\Sigma(n) + 1$ uni.
:::

## Esercizi

::: solution exr:turm-succ-trace
Su $111$ le configurazioni sono $\mathit{right}\,111$, $1\,\mathit{right}\,11$, $11\,\mathit{right}\,1$, $111\,\mathit{right}\,\sqcup$, $11\,\mathit{carry}\,1$, $1\,\mathit{carry}\,10$, $\mathit{carry}\,100$, $\mathit{carry}\,\sqcup 000$, $\mathit{back}\,\sqcup 1000$ e $h\,1000$: $9 = 2 \cdot 3 + 3$ passi.

Su $1000$ si ottengono $\mathit{right}\,1000$, $1\,\mathit{right}\,000$, $10\,\mathit{right}\,00$, $100\,\mathit{right}\,0$, $1000\,\mathit{right}\,\sqcup$, $100\,\mathit{carry}\,0$, $10\,\mathit{back}\,01$, $1\,\mathit{back}\,001$, $\mathit{back}\,1001$, $\mathit{back}\,\sqcup 1001$ e $h\,1001$: $10 = 2 \cdot 4 + 2$ passi, e $s = 0$ nella dimostrazione della @prop:turm-binary-successor.
:::

::: solution exr:turm-erase
In $q_0$ ogni simbolo viene cancellato e la testina avanza, un passo per simbolo. Al primo simbolo vuoto, la cella $n$, la macchina si sposta ancora una volta a destra e si ferma in $h$. Quindi si ferma dopo $n + 1$ passi con ogni cella vuota. L'uscita si legge dalla testina fino al primo simbolo vuoto, quindi è la parola vuota: Erase calcola la funzione costante $w \mapsto \varepsilon$.
:::

::: solution exr:turm-add-proof
Sia l'ingresso $1^x \sqcup 1^y$ sulle celle $0, \dots, x + y$. In $q_0$ la macchina supera gli $x$ uni in $x$ passi. Sulla cella vuota in posizione $x$ scrive $1$ ed entra in $q_1$, $1$ passo. Ora le celle $0, \dots, x + y$ contengono tutte $1$. In $q_1$ la macchina supera gli $y$ uni sulle celle $x + 1, \dots, x + y$ in $y$ passi e si volta sulla cella vuota in posizione $x + y + 1$, $1$ passo. In $q_2$ la macchina cancella l'$1$ sulla cella $x + y$, $1$ passo. In $q_3$ la macchina cammina verso sinistra sulle celle $x + y - 1, \dots, 0$, che contengono $1$, in $x + y$ passi, e si volta sulla cella vuota in posizione $-1$, $1$ passo, il che la porta in $h$ sulla cella $0$. Il nastro contiene $1^{x + y}$ sulle celle $0, \dots, x + y - 1$ e celle vuote altrove. Il totale è $x + 1 + y + 1 + 1 + (x + y) + 1 = 2x + 2y + 4$.

Quando $x = y = 0$ il nastro è vuoto. L'esecuzione è $q_0\,\sqcup$, $1\,q_1\,\sqcup$, $q_2\,1$, $q_3\,\sqcup$, $h\,\sqcup$: l'$1$ scritto nella cella $0$ viene di nuovo cancellato e la macchina si ferma sulla cella $0$ dopo $4$ passi con l'uscita vuota, il numero $0$. Il conteggio sopra vale anche con $x + y - 1 = -1$, una camminata vuota.
:::

::: solution exr:turm-shift
Trasporta nello stato l'ultimo simbolo letto. Le righe sono $q_0, a \mapsto \sqcup, \mathrm{R}, c_a$ per $a \in \{ 0, 1 \}$, $q_0, \sqcup \mapsto \sqcup, \mathrm{R}, h$; $c_a, e \mapsto a, \mathrm{R}, c_e$ per $a, e \in \{ 0, 1 \}$; $c_a, \sqcup \mapsto a, \mathrm{L}, b$; e $b, e \mapsto e, \mathrm{L}, b$, $b, \sqcup \mapsto \sqcup, \mathrm{R}, h$. Nello stato $c_a$ la macchina scrive il simbolo che trasporta e prende quello che ha letto. Su una parola di lunghezza $n \ge 1$ compie $n + 1$ passi verso destra e $n$ passi indietro, in tutto $2n + 1$; sulla parola vuota compie $1$ passo. Aggiungendo $\$$ e $\#$ all'alfabeto, le stesse righe realizzano lo spostamento dell'@alg:turm-from-regm.
:::

::: solution exr:turm-copy-count
Sia $w = a_0 \cdots a_{n - 1}$. Affermazione: prima del giro $j$, per $0 \le j < n$, le celle $0, \dots, n - 1$ contengono $w$ e la cella $n$ è vuota. Le celle $n + 1, \dots, n + j$ contengono la copia $a_0 \cdots a_{j - 1}$ e la macchina si trova in $q_0$ sulla cella $j$. Il giro $j$ segna $a_j$ in $1$ passo, supera le $n - j - 1$ celle fino alla cella $n$, la cella vuota in $1$ passo e le $j$ celle della copia; scrive $a_j$ sulla cella $n + j + 1$ in $1$ passo. Sono $n + 2$ passi. Al ritorno, $b$ supera le $j$ celle più vecchie della copia e passa in $a$ sulla cella vuota, $j + 1$ passi; $a$ supera le $n - j - 1$ celle di $w$ e ripristina il segno in $1$ passo. Sono $n + 1$ passi e la macchina si trova in $q_0$ sulla cella $j + 1$, come richiede l'affermazione per $j + 1$. Un giro costa $2n + 3$ passi.

Dopo il giro $n - 1$ la macchina si trova in $q_0$ sullo spazio vuoto. Passa in $e$, $1$ passo, cammina verso sinistra sulle $n$ celle di $w$ e sulla cella $-1$ passa in $h$ sulla cella $0$, $n + 1$ passi. Il totale è $n(2n + 3) + n + 2 = 2n^2 + 4n + 2 = 2(n + 1)^2$.
:::

::: solution exr:turm-unary-binary
1. Scrivi $0$ a sinistra dell'input con uno spazio vuoto in mezzo, come contatore. Poi ripeti: cammina verso destra fino all'ultimo $1$ dell'input e cancellalo; cammina verso sinistra fino al contatore ed esegui Succ su di esso, fermandoti sul suo primo simbolo. Quando la camminata verso destra non trova più alcun $1$, cancella lo spazio vuoto e fermati sul contatore. Dopo $j$ giri il contatore contiene il numerale di $j$, quindi alla fine contiene quello di $x$. Un giro costa $O(x + \log x)$ passi, quindi la macchina compie $O(x^2)$ passi.
2. Ripeti: se il numerale è $0$, cancellalo e fermati sul blocco di $1$ alla sua destra; altrimenti sottrai $1$ dal numerale e aggiungi un $1$ a un blocco unario alla sua destra. Sottrarre è Succ con i ruoli di $0$ e $1$ scambiati. Uno zero iniziale viene cancellato quando appare. Dopo $x$ giri il numerale è $0$ e il blocco è $1^x$.
3. Se $M$ calcola $f$ in unario, allora la macchina che converte dal binario all'unario, esegue $M$ e riconverte calcola $f$ in binario, eseguendo le tre macchine una dopo l'altra. La condizione sull'uscita della @def:turm-computable, che ogni altra cella sia vuota, è ciò che permette a ciascuna macchina di iniziare dove quella precedente si è fermata. L'altro verso è analogo con le conversioni nell'ordine opposto.
:::

::: solution exr:turm-anbn
In $q_0$, una $a$ viene cancellata e la macchina cammina verso destra in $r$ fino alla fine, passa in $t$ e cancella lì una $b$. Poi $k$ torna indietro fino al primo simbolo rimasto e va in $q_0$. Un simbolo vuoto in $q_0$ significa che ogni simbolo è stato accoppiato, quindi la macchina scrive $1$. Una $b$ in $q_0$, oppure una $a$ o un simbolo vuoto in $t$, indica una mancata corrispondenza: la macchina cancella il resto e scrive $0$. Questa è la tabella di AnBn nel pacchetto. Ogni giro rimuove una $a$ dall'inizio e una $b$ dalla fine, e $w = a\,u\,b$ appartiene all'insieme esattamente quando $u$ vi appartiene, il che dà la correttezza per induzione sulla lunghezza. Su $a^m b^m$ un giro costa $1 + (2m - 1) + 1 + 1 + (2m - 2) + 1 = 4m + 1$ passi, e la fine costa $2$. Quindi l'esecuzione su $a^n b^n$ richiede $\sum_{m = 1}^{n} (4m + 1) + 2 = 2n^2 + 3n + 2$ passi, dell'ordine di $n^2$.
:::

::: solution exr:turm-bounded-space
1. Sia $m = n + 2c + 1$. Ogni cella fuori da $-c, \dots, n + c$ è vuota all'inizio e non viene mai visitata, quindi resta vuota. Una configurazione dell'esecuzione è allora determinata dallo stato, dalla posizione della testa tra le $m$ celle e dal contenuto delle $m$ celle: al massimo $N = |Q| \cdot m \cdot |\Gamma|^m$ configurazioni. Se l'esecuzione dura $N$ passi, tra le sue prime $N + 1$ configurazioni ce ne sono due uguali, e un'esecuzione che torna a una configurazione non va mai in arresto.
2. Fai funzionare la macchina per $N$ passi. Se si è fermata, la risposta è sì; se ha lasciato le celle, l'ipotesi non vale; altrimenti non va mai in arresto. Il limite richiede di conoscere $c$ in anticipo. Un'esecuzione che non si ferma può visitare sempre più celle, e per essa non si conosce alcun $c$. Il Capitolo 6 mostra che nessun algoritmo decide l'arresto in generale.
:::

::: solution exr:turm-regm-input
1. Il nastro contiene $1, 1, 0, 1$ nelle celle $0, \dots, 3$, quindi $R = 1 + 2 + 0 + 8 = 11$ e $L = 0$.
2. In $q_0$ la testa legge $11 \bmod 2 = 1$; la macchina scrive $1$ e si sposta a destra, quindi $L = 2 \cdot 0 + 1 = 1$ e $R = \lfloor (11 - 1 + 1)/2 \rfloor = 5$. Poi legge $5 \bmod 2 = 1$, scrive $1$, si sposta a destra: $L = 3$, $R = \lfloor 5/2 \rfloor = 2$. Infine legge $2 \bmod 2 = 0$, il simbolo vuoto, scrive $1$ e si sposta a destra in $q_1$: $L = 2 \cdot 3 + 1 = 7$ e $R = \lfloor 3/2 \rfloor = 1$. Sul nastro la configurazione è $111\,q_1\,1$: tre $1$ a sinistra della testa, il numero $7$, e un $1$ dalla testa in poi, il numero $1$.
:::

::: solution exr:turm-two-tapes-copy
In $c$, copia ogni simbolo del nastro $1$ sul nastro $2$, spostando entrambe le teste verso destra; sulla cella vuota sposta la testa $1$ verso destra sulla cella successiva alla separazione e la testa $2$ verso sinistra, poi entra in $d$. In $d$, sposta la testa $2$ verso sinistra fino alla cella vuota che precede la sua parola e poi torna sul primo simbolo. In $e$, copia il nastro $2$ sul nastro $1$, spostando entrambe le teste verso destra; sulla cella vuota riporta la testa $1$ alla cella $0$, attraversando la copia, la separazione e la parola, cioè $2n + 1$ celle. Ogni fase attraversa la parola una o due volte, e la macchina si ferma dopo al massimo $5n + 5$ passi. La simulazione con $k = 2$ richiede allora al massimo $(5n + 6)(12n + 19) + 2n + 3$ passi per l'@eq:turm-square-bound, circa $60 n^2$, più $O(n)$ per l'output. La copia richiede $2(n + 1)^2$, circa $2 n^2$. Entrambi sono quadrati; la macchina diretta ha la costante minore, poiché trasporta un simbolo per ogni giro invece di scorrere tutte le colonne a ogni passo.
:::

::: solution exr:turm-beaver-bounds
1. Prendi gli stati $A_1, \dots, A_n$ con le righe $A_i, \sqcup \mapsto 1, \mathrm{R}, A_{i + 1}$ per $i < n$ e $A_n, \sqcup \mapsto 1, \mathrm{R}, H$, le righe su $1$ scelte a piacere. Sul nastro vuoto la testa incontra solo celle vuote, quindi l'esecuzione richiede $n$ passi e lascia $n$ uni. Quindi $\Sigma(n) \ge n$ e $S(n) \ge n$.
2. Sia $M$ che si ferma dopo $S(n)$ passi tramite la riga $q, a \mapsto b, D, H$. Sostituisci quella riga con un nuovo stato $X$ con le righe $X, \sqcup \mapsto \sqcup, \mathrm{R}, H$ e $X, 1 \mapsto 1, \mathrm{R}, H$. La nuova macchina ha $n + 1$ stati e si ferma un passo dopo.
:::

::: solution exr:turm-two-symbols-proof
Per il @thm:turm-equivalence, $f$ è calcolata da un programma $P$ con i registri $R_0, \dots, R_m$. Il nastro contiene $1^{r_0 + 1} \sqcup 1^{r_1 + 1} \sqcup \cdots \sqcup 1^{r_m + 1}$ e la testa attende sulla prima cella.

1. Ogni blocco contiene almeno un $1$, quindi un singolo spazio vuoto separa due blocchi e due spazi vuoti di seguito segnano la fine. $\mathrm{inc}(r)$ supera $r$ spazi vuoti e scrive $1$ sulla prima cella del blocco. Sposta il resto del nastro di una cella verso destra fino ai due spazi vuoti finali, trasportando un simbolo nello stato. Poi torna indietro fino ai due spazi vuoti a sinistra del primo blocco. $\mathrm{dec}(r, k)$ trova il blocco di $R_r$. Se la cella dopo il suo primo $1$ è vuota, il registro è $0$ e la macchina va a $I_k$. Altrimenti sposta il nastro dall'inizio fino al primo $1$ del blocco di una cella verso destra, il che cancella quel $1$, e prosegue.
2. Il numero $k$ di argomenti è fisso, quindi lo stato può contare fino a $k$. I separatori dell'input sono i primi $k - 1$ spazi vuoti a partire dalla cella $0$, e l'input termina al primo spazio vuoto dopo di essi. Per $i = 1, \dots, k$ a turno, la macchina aggiunge un $1$ all'inizio del blocco $i$ e sposta il resto dell'input di una cella verso destra. Durante lo spostamento conta i separatori che supera, così sa quando ha superato l'ultimo e si ferma alla fine dell'ultimo blocco. Poi aggiunge i blocchi $1$ di $R_{k + 1}, \dots, R_m$ alla fine e scrive il blocco $1$ di $R_0$ due celle a sinistra dell'input, il che lascia uno spazio vuoto tra i blocchi. Quando $P$ si ferma, la macchina cancella ogni blocco tranne quello di $R_0$, cancella un $1$ di esso e si ferma sul primo $1$ che resta, o su uno spazio vuoto quando $r_0 = 0$.

Quindi la macchina usa solo $\sqcup$ e $1$, e calcola $f$ tramite la dimostrazione del @thm:turm-simulates-regm con questi blocchi al posto dell'@eq:turm-registers.
:::

::: solution exr:turm-simulates-regm-steps
Il nastro contiene $\$$, gli $1$ dei registri e $m + 1$ separatori. Ogni registro inizia con $x_i$ oppure $0$ e ogni passo di $P$ aggiunge al massimo un $1$, quindi dopo $t$ passi al massimo $x_1 + \cdots + x_k + t + m + 2$ celle non sono vuote e sono contigue. Chiama questo numero $s$. La fase di preparazione percorre l'input due volte, $O(s)$ passi. Un'istruzione cammina da $\$$ al proprio blocco e ritorna a $\$$. Può spostare di una cella la parte di nastro da un lato del blocco, il che richiede un passaggio e un ritorno. Ciò costa $O(s)$ passi. La fase di pulizia cancella il nastro in uno o due passaggi, $O(s)$. Quindi $M_P$ richiede $O(s) + t \cdot O(s) + O(s) = O((t + 1)\,s)$ passi.
:::

::: solution exr:turm-minsky
1. Chiama i registri $A$ e $B$, con $B = 0$ tra le macro, e usa $z$ per il goto. Per moltiplicare $A$ per $p$: esegui in ciclo $\mathrm{dec}(A, k')$, poi $p$ volte $\mathrm{inc}(B)$, poi goto al ciclo; in $k'$, riporta $B$ in $A$ con $\mathrm{dec}(B, \cdot)$ e $\mathrm{inc}(A)$. Per testare $p$: le righe $a_0, \dots, a_{p - 1}$ eseguono ciascuna $\mathrm{dec}(A, r_j)$, poi vanno a $a_{j + 1}$, tranne $a_{p - 1}$ che aggiunge $1$ a $B$ e va a $a_0$. Quando $A$ si esaurisce in $a_j$, $B = \lfloor N/p \rfloor$ e il resto è $j$, tenuto dalla riga. In $r_0$, sposta $B$ in $A$ e continua: $A = N/p$. In $r_j$ per $j > 0$, moltiplica $B$ per $p$ in $A$, aggiungi $j$ ad $A$ con $j$ righe $\mathrm{inc}(A)$, e vai a $k$: $A = N$ di nuovo.
2. Sostituisci $\mathrm{inc}(i)$ con «moltiplica $A$ per $p_i$», e $\mathrm{dec}(i, k)$ con il test di $p_i$ con destinazione $k$. Invia $\mathrm{halt}$ e le destinazioni esterne al programma alla routine finale della parte 3. Poiché $p_i$ divide $N$ esattamente quando $r_i > 0$, il test continua quando $\mathrm{dec}$ continua, e salta quando salta. Dividere per $p_i$ abbassa $r_i$ di uno e moltiplicare lo alza. Quindi per induzione sui passi di $P$, $A$ contiene il codice $N$ dei registri di $P$ ogni volta che il programma raggiunge il blocco di una riga di $P$.
3. L'input $2^x$ è in $R_1$; prendi $A = R_1$ e $B = R_0$. All'inizio, ripeti: testa $2$; se divide, moltiplica per $3$ e ripeti; altrimenti continua. Quindi $2^x$ diventa $3^x$, il codice di $r_1 = x$ con gli altri registri uguali a $0$. Alla fine, per $i = 1, \dots, m$, ripeti il test di $p_i$ finché non fallisce. Questo lascia $2^{r_0}$ in $A$; spostalo in $R_0$.
:::

::: solution exr:turm-turing1937
1. Con gli stati $b, c, e, f$ e lo stato iniziale $b$, le righe sono $b, \sqcup \mapsto 0, \mathrm{R}, c$; $c, \sqcup \mapsto \sqcup, \mathrm{R}, e$; $e, \sqcup \mapsto 1, \mathrm{R}, f$; $f, \sqcup \mapsto \sqcup, \mathrm{R}, b$. La tabella di Turing consente una riga senza mosse o con più mosse; qui ogni riga scrive una volta e si muove una volta. Il diagramma è diagonale: nella riga $t$ la testa si trova sulla cella $t$, e le celle $0, 2, 4, \dots$ alla sua sinistra contengono $0, 1, 0, \dots$.
2. I quadrati F contengono il risultato, che non viene mai cancellato, e i quadrati E contengono marche che la macchina cancella e riscrive durante il lavoro, come fa Copy con $X$ e $Y$. I binari dell'@alg:turm-multitape usano la stessa idea, con le marche accanto ai simboli anziché tra essi.
3. Una macchina $M$ che calcola la $n$-esima cifra da $1^n$ dà una macchina libera da cerchi. Per $n = 1, 2, 3, \dots$ a turno, scrive $1^n$ su un'area di lavoro ed esegue $M$. Copia la cifra sul quadrato F successivo e cancella l'area di lavoro. Ciascuna cifra viene stampata dopo un numero finito di passi, quindi ne vengono stampate infinite. Viceversa, da una macchina libera da cerchi e $1^n$, eseguila finché ha stampato $n$ cifre, il che avviene poiché è libera da cerchi, e restituisci la $n$-esima. Poiché le macchine di Turing non cancellano mai una cifra già stampata su un quadrato F, la $n$-esima cifra stampata è la $n$-esima cifra del numero.
:::

::: solution exr:turm-minsky1961
1. Minsky dimostra che ogni macchina di Turing è simulata da una macchina con due contatori. La sua dimostrazione prima codifica il nastro con i numeri, come nel @thm:turm-regm-simulates, e poi codifica più contatori con un unico prodotto di potenze di primi, $2^a 3^b 5^c \cdots$, come nella @prop:turm-two-counters.
2. Un sistema di tag ha un alfabeto finito, un numero $v$ e una parola per ogni lettera. Un passo guarda la prima lettera della parola, cancella le prime $v$ lettere e aggiunge la parola corrispondente a quella lettera. Il problema dei tag chiede se un sistema di tag, a partire da una data parola, raggiunga mai la parola vuota. Una riduzione dal problema dell'arresto deve trasformare ogni macchina e ingresso in un sistema di tag e una parola, mediante un algoritmo, tale che la macchina si fermi esattamente quando il sistema di tag si ferma. Minsky costruisce il sistema di tag dalla macchina a due contatori, ed è per questo che i due contatori sono importanti.
:::

::: solution exr:turm-compute
1. Il test `TestStatedCounts` verifica i conteggi $2n + 2$ e $2n + 3$ di Succ, $2(n + 1)^2$ di Copy e il limite $\frac{(n + 1)(n + 2)}{2} + 1$ di Pal su tutte le parole su $\{ 0, 1 \}$ di lunghezza al massimo $10$. Verifica che Pal raggiunga il limite sui palindromi, e i conteggi di Add per $x, y \le 10$.
2. Il test `TestSearch3` trova $\Sigma \ge 1, 4, 6$ e $S \ge 1, 6, 21$ per $n = 1, 2, 3$, con $32$, $9784$ e $7\,571\,840$ macchine che si fermano entro $50$ passi su $64$, $20\,736$ e $16\,777\,216$. Per $n = 3$ richiede qualche secondo.
3. `FromRegm(Mult, 2)` ha $78$ stati. Su $2, 3$ si ferma dopo $1277$ passi, contro $49$ per Mult, e su $3, 4$ dopo $3496$, contro $94$. Ogni istruzione comporta un percorso sul nastro, che cresce con i registri.
:::

::: solution exr:turm-lean
`Turing.Tape Γ` è una struttura con il simbolo `head` sotto la testina e due liste `left` e `right` di tipo `Turing.ListBlank Γ` che si estendono verso l'esterno, ciascuna una lista seguita da simboli vuoti all'infinito. Il simbolo vuoto è l'elemento predefinito di `Γ`, il motivo dell'ipotesi `[Inhabited Γ]`. Quindi un nastro di Mathlib è il nostro nastro a meno di uno spostamento, così come le parole $u\,q\,v$: la testina è sempre nell'origine e un movimento sposta le liste. `Turing.Tape.move_left_right` dice che un movimento a sinistra e poi a destra restituisce il nastro, e `Turing.Tape.move_right_left`, un lemma di simp, dice il viceversa.

```lean
import Mathlib

example {Γ : Type} [Inhabited Γ] (T : Turing.Tape Γ) :
    (T.move Turing.Dir.left).move Turing.Dir.right = T :=
  Turing.Tape.move_left_right T

example {Γ : Type} [Inhabited Γ] (T : Turing.Tape Γ) :
    (T.move Turing.Dir.right).move Turing.Dir.left = T := by
  simp
```
:::
