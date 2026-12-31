---
title: Soluzioni
source: content/D11-olympiad-combinatorics/01-attack/solutions.md
source_hash: "23cdc088"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:atk-read
1. Ci sono dieci persone. Una persona non stringe la propria mano né quella del partner, quindi restano al massimo $10 - 2 = 8$ mani. Per stringere 9 mani, una persona dovrebbe stringere la mano del partner.
2. La signora Smith ha stretto 3 mani, per la @prop:atk-handshake con $n = 3$. Le risposte sono $0, 1, \dots, 6$. Come nella dimostrazione, il 6 e lo 0 sono partner; dopo che se ne vanno, il 5 e l'1 diventano il 4 e lo 0 del gruppo più piccolo, quindi sono partner anche loro. Quindi il partner del 6 è lo 0, e il partner del 5 è l'1.
3. No. Con una sola coppia invitata, Anna e Bob, e senza alcuna regola sui partner, ogni persona può stringere al massimo 3 mani. Se Anna stringe la mano a Bob e al signore Smith, le risposte della signora Smith, di Anna e di Bob sono $0, 2, 1$. Se invece tutti stringono la mano a tutti tranne che Anna e Bob non si scambiano la stretta di mano e il signor Smith non stringe la mano a Bob, le risposte sono $3, 2, 1$. La signora Smith ha detto 0 alla prima festa e 3 alla seconda, quindi la domanda non ha una risposta unica. La regola sui partner è usata nella dimostrazione, al passo «il 6 e lo 0 sono partner».
:::

::: answer chk:atk-small-cases
1. $16 = 2^4 + 0$ dà $J(16) = 1$; $17 = 2^4 + 1$ dà $J(17) = 3$; $31 = 2^4 + 15$ dà $J(31) = 31$; $32 = 2^5 + 0$ dà $J(32) = 1$. In un gioco con 16 o 32 persone, ogni giro del cerchio ne elimina metà e il turno torna alla persona 1, che non viene mai eliminata.
2. Quattro punti danno 4 lati e 2 diagonali che si intersecano una volta: $1 + 6 + 1 = 8$ regioni. Cinque punti in posizione generale danno $1 + 10 + 5 = 16$, per la regola citata nella sezione.
3. I divisori di $n!$ sono in numero $1, 2, 4, 8, 16$ per $n = 1, \dots, 5$, e questo suggerisce 32 per $n = 6$. Ma $720 = 2^4 \cdot 3^2 \cdot 5$ ha $(4 + 1)(2 + 1)(1 + 1) = 30$ divisori. Un altro schema che si interrompe alla sesta voce.
:::

::: answer chk:atk-guess-to-proof
1. $J(20) = 2J(10) - 1 = 9$ e $J(21) = 2J(10) + 1 = 11$. La formula è coerente: $20 = 16 + 4$ e $21 = 16 + 5$.
2. Il peso 1 può essere inserito in 3 posizioni. Prima, dove deve andare a sinistra: «1 a sinistra, 4 a sinistra, 2 a destra». Dopo il 4: «4 a sinistra, 1 a sinistra, 2 a destra» e «4 a sinistra, 1 a destra, 2 a destra». Alla fine: «4 a sinistra, 2 a destra, 1 a sinistra» e «4 a sinistra, 2 a destra, 1 a destra». In ciascuno di essi il piatto sinistro contiene il 4 dal momento in cui viene collocato, e il piatto destro non contiene mai più di $2 + 1 = 3$. Prima che il 4 venga collocato, solo il peso 1 si trova sul piatto sinistro. Quindi tutti e cinque sono validi.
3. Tre. Il peso 1 va a sinistra. Se il 2 viene dopo, è il peso più grande sulla bilancia, quindi va a sinistra, e allora anche il 4 va a sinistra: 1 modo. Se viene prima il 4, esso va a sinistra e il 2 può andare su qualsiasi piatto: 2 modi.
:::

::: answer chk:atk-change
1. Vuoi dire i totali $1, 12, 23, \dots, 89, 100$ che lasciano resto 1 nella divisione per 11. Finché l'avversario dice questi totali, tu non puoi dirne uno. Supponi che l'avversario dica un totale $t$ che non è di questa forma. Il totale successivo di questa forma è al più 10 in più di $t$, quindi puoi dirlo. Da lì in poi segui la strategia del primo giocatore e vinci.
2. Ci sono $2^5 = 32$ stringhe e $F_7 = 13$ stringhe senza due 1 consecutivi, quindi $32 - 13 = 19$ stringhe contengono il blocco 11. Le 13 stringhe sono 00000; le cinque stringhe con un solo 1; le sei stringhe con due 1 distanziati: 10100, 10010, 10001, 01010, 01001, 00101; e 10101.
3. Per la @prop:atk-consecutive-product con $k = 4$, il prodotto è divisibile per $4! = 24$. Per $5 \cdot 6 \cdot 7 \cdot 8 = 1680$ la dimostrazione lo scrive come $24 \binom{8}{4} = 24 \cdot 70$.
:::

::: answer chk:atk-generalize
1. Sia $t(n) = \frac{7}{4} - \frac{1}{n}$. Per $n = 2$, $s(2) = \frac{5}{4} = t(2)$. Se $s(n) \le t(n)$, allora $s(n + 1) \le \frac{7}{4} - \frac{1}{n} + \frac{1}{(n+1)^2}$, e questo è al più $t(n + 1)$ perché $\frac{1}{(n+1)^2} < \frac{1}{n(n+1)} = \frac{1}{n} - \frac{1}{n+1}$. Quindi $s(n) \le \frac{7}{4} - \frac{1}{n} < \frac{7}{4}$ per $n \ge 2$, e $s(1) = 1 < \frac{7}{4}$.
2. Sette. Ci sono $m = 3$ corde e $c = 3$ intersezioni, quindi il @lem:atk-chords dà $1 + 3 + 3 = 7$.
3. $R(7) = 1 + 21 + 35 = 57$ e $R(8) = 1 + 28 + 70 = 99$.
:::

::: answer chk:atk-write
1. $A = \{1, 4, 5, 8, 9, 12\}$ e $B = \{2, 3, 6, 7, 10, 11\}$. Entrambe le somme valgono 39, la metà di $78 = 1 + \dots + 12$.
2. L'affermazione «il primo membro cresce più in fretta» è tutta la difficoltà, e non ha alcuna dimostrazione. Va resa esatta, per esempio come passo induttivo: se la disuguaglianza vale per $n$, allora vale per $n + 1$. Tre valori verificati non aggiungono nulla a questo.
3. «La signora Smith ha stretto 4 mani. Esiste una festa con queste condizioni: è disegnata nella @fig:atk-handshake. In ogni festa di questo tipo la signora Smith ha stretto 4 mani: per la @prop:atk-handshake con $n = 4$, la cui dimostrazione è ...» seguito dall'induzione. La risposta viene prima, poi l'esistenza, poi la dimostrazione che nessun altro numero è possibile.
:::

## Esercizi

::: solution exr:atk-josephus-values
Scrivi $n = 2^m + l$. Per $n = 17, \dots, 24$ si ha $m = 4$ e $l = 1, \dots, 8$, quindi $J(n) = 3, 5, 7, 9, 11, 13, 15, 17$. Per $100 = 64 + 36$, $J(100) = 73$. Per $1000 = 512 + 488$, $J(1000) = 977$. Per 18 persone il primo giro elimina $2, 4, \dots, 18$ e torna a 1, che viene saltato. Poi $3, 7, 11, 15, 1, 9, 17, 13$ escono in questo ordine, e 5 resta: $J(18) = 5$. Per 19 persone il primo giro elimina $2, 4, \dots, 18$, poi 19 viene saltato e 1 esce. Poi $5, 9, 13, 17, 3, 11, 19, 15$ escono in questo ordine, e 7 resta: $J(19) = 7$.
:::

::: solution exr:atk-handshake-small
La signora Smith strinse $n = 3$ mani. Una festa che va bene: le coppie sono $6$ e $0$, $5$ e $1$, $4$ e $2$, e la signora Smith, contrassegnata con 3, con il signor Smith. Due persone si stringono la mano quando non sono partner e la somma dei loro numeri è almeno 7, con il signor Smith contato come 3. Allora il 6 stringe con $5, 4, 3, 2, 1$ e il signor Smith, il 5 con $6, 4, 3, 2$ e il signor Smith, e il 4 con $6, 5, 3$ e il signor Smith. La signora Smith stringe la mano a $6, 5, 4$, il 2 con $6$ e $5$, l'1 con $6$ e lo 0 con nessuno. I conteggi sono $6, 5, 4, 3, 2, 1, 0$ come contrassegnato, e il signor Smith ha stretto 3 mani: quelle del 6, del 5 e del 4.
:::

::: solution exr:atk-complement-digits
1. Ci sono $10^4$ codici e $9^4 = 6561$ di essi non contengono alcun 7. Quindi $10000 - 6561 = 3439$ contengono un 7.
2. I codici con quattro cifre diverse sono $10 \cdot 9 \cdot 8 \cdot 7 = 5040$, quindi $10000 - 5040 = 4960$ codici hanno due cifre uguali.
3. Codici senza 3: $9^4$; senza 7: $9^4$; senza nessuno dei due: $8^4$. I codici privi del 3 o del 7 sono $2 \cdot 6561 - 4096 = 9026$, poiché quelli senza nessuno dei due sono contati due volte. Quindi $10000 - 9026 = 974$ codici contengono entrambi.
:::

::: solution exr:atk-bachet-small
Il giocatore che dice 30 vince. Da 26 ogni mossa porta a 27, 28 o 29, e da ciascuno di questi il giocatore successivo può dire 30. Tornando indietro di 4 alla volta, il vincitore dice $30, 26, 22, \dots, 6, 2$: i totali che lasciano resto 2 nella divisione per 4. Il primo giocatore vince: dice 2 e risponde a ogni mossa $a$ aggiungendo $4 - a$.
:::

::: solution exr:atk-josephus-binary
1. Se $n = 2^m + l$ con $0 \le l < 2^m$, le cifre binarie di $n$ sono un 1 seguito dalle $m$ cifre di $l$, con zeri davanti come riempimento. Spostando l'1 in fondo si ottengono le cifre di $l$ seguite da un 1, cioè $2l + 1 = J(n)$.
2. $J(n) = 2l + 1 \le 2^m + l = n$ perché $l + 1 \le 2^m$, con uguaglianza esattamente quando $l = 2^m - 1$, cioè $n = 2^{m+1} - 1$.
3. $100 = (1100100)_2$ dà $(1001001)_2 = 73$, poi $(0010011)_2 = 19$, poi $(00111)_2 = 7$, e $J(7) = 7$. Ogni passaggio mantiene il numero di 1 tra le cifre e non lo aumenta. Perde cifre quando gli zeri si spostano in testa, e si ferma quando non c'è più nulla da perdere, il che accade solo quando tutte le cifre sono 1. Quindi si ferma a $2^k - 1$, dove $k$ è il numero di 1 nelle cifre binarie di $n$.
:::

::: solution exr:atk-balance-orders
1. Per il @lem:atk-heaviest la sistemazione è valida esattamente quando, a ogni passo, il peso più pesante sulla bilancia si trova a sinistra. Un record è il peso più pesante sulla bilancia nel momento in cui viene collocato, quindi deve andare a sinistra. Un peso che non è un record arriva dopo un peso più pesante, che si trova a sinistra, e collocarlo su un piatto qualsiasi non cambia il peso più pesante. Quindi può andare su entrambi i piatti. Le scelte per gli altri $n - r$ pesi sono libere, il che dà $2^{n - r}$ sistemazioni.
2. L'ordine $1, 2, 4$ ha i record 1, 2 e 4, e 1 sistemazione. Gli ordini $1, 4, 2$ (record 1 e 4), $2, 1, 4$ e $2, 4, 1$ (record 2 e 4) hanno ciascuno 2 sistemazioni, e $4, 1, 2$ e $4, 2, 1$ (solo il record 4) hanno ciascuno 4. La somma è $1 + 2 + 2 + 2 + 4 + 4 = 15$.
:::

::: solution exr:atk-consecutive-square
1. $n(n + 3) = n^2 + 3n$ e $(n + 1)(n + 2) = n^2 + 3n + 2$. Con $x = n^2 + 3n + 1$ il prodotto è $(x - 1)(x + 1) = x^2 - 1$, quindi il prodotto più 1 è $x^2$.
2. Per $n \ge 1$ il prodotto è $x^2 - 1$ con $x = n^2 + 3n + 1 \ge 5$. Sta strettamente tra $(x - 1)^2 = x^2 - 2x + 1$ e $x^2$, poiché $2x - 1 > 1$. Non esiste un quadrato strettamente compreso tra due quadrati consecutivi, quindi il prodotto non è un quadrato.
:::

::: solution exr:atk-bachet-general
Lavora a ritroso come nell'@ex:atk-bachet. Il giocatore che dice $N$ vince; da $N - k - 1$ ogni mossa porta a un totale compreso tra $N - k$ e $N - 1$, dal quale il giocatore successivo dice $N$. Tornando indietro di $k + 1$ alla volta, i totali da dire sono quelli congruenti a $N$ modulo $k + 1$. Rispondendo a una mossa di $a$ con $k + 1 - a$, che è di nuovo un numero da 1 a $k$, un giocatore che ha detto un totale così può dire quello successivo.

Se $k + 1$ non divide $N$, sia $r$ il resto della divisione di $N$ per $k + 1$, quindi $1 \le r \le k$. Il primo giocatore dice $r$ e mantiene i totali congruenti a $N$, e vince. Se $k + 1$ divide $N$, i totali segnati sono $0, k + 1, 2(k + 1), \dots, N$. Il totale 0 è già stato detto, quindi il secondo giocatore può seguire la stessa strategia e vincere. Il primo giocatore non potrà mai dire un totale segnato, poiché sono distanti di $k + 1$ e una mossa aggiunge al più $k$.
:::

::: solution exr:atk-induction-gap
1. Il passo $2n^2 > (n + 1)^2$ non ha alcuna giustificazione. È equivalente a $n^2 > 2n + 1$, cioè $(n - 1)^2 > 2$, che vale per $n \ge 3$ e non vale per $n = 1, 2$.
2. $2^3 = 8 < 9 = 3^2$ e $2^4 = 16 = 4^2$, quindi l'enunciato non vale per $n = 3$ e $n = 4$. Partendo da $n = 1$, dove $2 > 1$ vale, lo stesso testo concluderebbe che $2^n > n^2$ per ogni $n \ge 1$, il che è falso. Il testo non usa da nessuna parte $n \ge 5$ nel passo, ed è proprio questo il segno della lacuna.
3. **Enunciato.** $2^n > n^2$ per ogni intero $n \ge 5$. **Dimostrazione.** Per induzione su $n$. Per $n = 5$, $32 > 25$. Sia $n \ge 5$ e supponi $2^n > n^2$. Allora $2^{n+1} > 2n^2 = n^2 + n^2 \ge n^2 + 5n > n^2 + 2n + 1 = (n + 1)^2$, dove $n^2 \ge 5n$ usa $n \ge 5$, e $5n > 2n + 1$ usa $n \ge 1$.
:::

::: solution exr:atk-strengthen-product
1. Supponi $P_n \le \frac{1}{\sqrt{3n}}$. Allora $P_{n+1} = P_n \frac{2n + 1}{2n + 2} \le \frac{2n + 1}{(2n + 2)\sqrt{3n}}$, e perché il passo funzioni serve che questa sia al più $\frac{1}{\sqrt{3n + 3}}$, cioè $(2n + 1)^2 (3n + 3) \le (2n + 2)^2 \cdot 3n$. Dividendo per 3, il primo membro è $4n^3 + 8n^2 + 5n + 1$ e il secondo è $4n^3 + 8n^2 + 4n$. Il primo membro supera l'altro di $n + 1$, quindi il passo non funziona per nessun $n$.
2. Per $n = 1$, $P_1 = \frac12 = \frac{1}{\sqrt4}$. Se $P_n \le \frac{1}{\sqrt{3n + 1}}$, allora $P_{n+1} \le \frac{2n + 1}{(2n + 2)\sqrt{3n + 1}}$, e questa è al più $\frac{1}{\sqrt{3n + 4}}$ quando $(2n + 1)^2 (3n + 4) \le (2n + 2)^2 (3n + 1)$. Il primo membro è $12n^3 + 28n^2 + 19n + 4$ e il secondo è $12n^3 + 28n^2 + 20n + 4$, quindi la disuguaglianza vale, con un margine di $n$. Infine $\frac{1}{\sqrt{3n + 1}} < \frac{1}{\sqrt{3n}}$. Come nella Sezione 5, l'enunciato più forte dà all'induzione un'ipotesi più forte con cui lavorare.
:::

::: solution exr:atk-greedy-split
Sia $d$ la differenza tra la somma di $A$ e la somma di $B$. Supponi che $d = 0$ prima dei numeri $a + 3, a + 2, a + 1, a$, dove $a \ge 1$. Le somme sono uguali, quindi $a + 3$ va in $A$ e $d = a + 3 > 0$. Poi $a + 2$ va in $B$ e $d = 1 > 0$. Poi $a + 1$ va in $B$ e $d = -a < 0$. Poi $a$ va in $A$ e $d = 0$. Così dopo ogni blocco di quattro numeri le somme sono di nuovo uguali.

Se $n = 4q$, i numeri da $n$ a 1 formano $q$ blocchi di questo tipo, con $a = n - 3, n - 7, \dots, 1$, e le somme restano uguali. Se $n = 4q + 3$, i $q$ blocchi con $a = n - 3, \dots, 4$ vengono per primi e lasciano $d = 0$; poi 3 va in $A$ ($d = 3$), 2 in $B$ ($d = 1$) e 1 in $B$ ($d = 0$). In entrambi i casi le somme sono uguali. La partizione golosa è la partizione della @prop:atk-equal-split, letta dall'altra estremità.
:::

::: solution exr:atk-balance-code
Sostituisci i pesi $2^i$ con le voci di una slice `w` e mantieni il resto: la ricorsione sui pesi non usati, i due piatti e il controllo che il piatto destro non sia più pesante. I conteggi sono 17 per $1, 2, 3$; 15 per $1, 3, 9$; 115 per $1, 2, 3, 4$; e 105 per $1, 3, 9, 27$. Gli elenchi $1, 3, 9$ e $1, 3, 9, 27$ danno $1 \cdot 3 \cdots (2n - 1)$, come le potenze di 2. In questi elenchi ogni peso è più pesante della somma di tutti quelli più leggeri, quindi il peso più pesante sulla bilancia decide, come nel @lem:atk-heaviest. L'@exr:atk-balance-superincreasing dimostra che questa condizione è sufficiente.
:::

::: solution exr:atk-lean
Una definizione ricorsiva che dimezza $n$ richiede una dimostrazione che $n / 2 < n$ per $n \ge 2$, che `omega` fornisce in una clausola `decreasing_by`. L'induzione su `m` si divide poi secondo la parità di `l`, come nella dimostrazione della @prop:atk-josephus, e riscrive `2 ^ (m + 1) + l` come il doppio di `2 ^ m + l / 2`, oppure quello più 1. I valori di $R(n)$ per $n \le 10$ costituiscono un calcolo finito, quindi `decide` li verifica. Il conteggio della bilancia è espresso come `f n = (2 * n - 1)‼`.
:::

::: solution exr:atk-euler-regions
Per $n = 1$ non ci sono corde e c'è 1 regione, quindi supponi $n \ge 2$. Ogni punto d'intersezione appartiene esattamente a due corde, e ogni insieme di 4 punti tra gli $n$ determina esattamente un'intersezione, quella delle due diagonali del quadrilatero che essi determinano. Quindi $V = n + \binom{n}{4}$.

Una corda con $c$ punti di intersezione viene tagliata in $c + 1$ pezzi. Ogni intersezione appartiene a due corde, quindi i punti di intersezione contati su tutte le corde sono in totale $2\binom{n}{4}$, e le corde producono $\binom{n}{2} + 2\binom{n}{4}$ lati. Gli archi della circonferenza danno $n$ lati. Per evitare due lati con gli stessi estremi, si pone un vertice supplementare nel punto medio di ogni arco; questo aggiunge $n$ a $V$ e $n$ a $E$, e non modifica $V - E$. Senza i vertici supplementari,
$$ V - E = n + \binom{n}{4} - n - \binom{n}{2} - 2\binom{n}{4} = -\binom{n}{2} - \binom{n}{4} . $$
Il grafo è connesso, poiché le corde uniscono tutti i punti della circonferenza e ogni intersezione sta su una corda tra due di essi. La formula di Eulero dà $F = 2 - V + E = 2 + \binom{n}{2} + \binom{n}{4}$. Una faccia è l'esterno della circonferenza, quindi il disco ha $1 + \binom{n}{2} + \binom{n}{4}$ regioni.
:::

::: solution exr:atk-josephus-three
1. Con una sola persona, quella persona sopravvive. Sia $n \ge 2$. Contando $1, 2, 3$ lungo la circonferenza, la prima persona a uscire è $q = (2 \bmod n) + 1$: la persona 3 se $n \ge 3$, e la persona 1 se $n = 2$. Il conteggio continua dalla persona successiva a $q$. Dai le $n - 1$ persone rimaste i nuovi nomi $1, \dots, n - 1$ in ordine lungo la circonferenza, a partire dalla persona dopo $q$. Il gioco prosegue esattamente come un gioco con $n - 1$ persone, e il nuovo nome $i$ appartiene alla vecchia persona $((q + i - 1) \bmod n) + 1$. Poiché $q - 1 = 2 \bmod n$, questo è $((i + 2) \bmod n) + 1$. La persona che resta nel gioco ridotto ha il nuovo nome $J_3(n - 1)$, quindi $J_3(n) = ((J_3(n - 1) + 2) \bmod n) + 1$.
2. $J_3(n) = 1, 2, 2, 1, 4, 1, 4, 7, 1, 4, 7, 10$ per $n = 1, \dots, 12$. Con 7 persone, l'ordine di uscita è $3, 6, 2, 7, 5, 1$, e resta 4.
3. Se $J_3(n - 1) \le n - 3$, allora $J_3(n - 1) + 2 < n$, quindi il resto è $J_3(n - 1) + 2$ e $J_3(n) = J_3(n - 1) + 3$. Poiché $J_3(n - 1) \le n - 1$, gli altri casi sono $J_3(n - 1) = n - 2$, che dà $J_3(n) = 1$, e $J_3(n - 1) = n - 1$, che dà $J_3(n) = 2$. Quindi i valori crescono di 3 finché possono e poi tornano a 1 o 2.
:::

::: hint exr:atk-josephus-three
Dopo che la prima persona esce, rinomina le persone rimanenti $1, \dots, n - 1$ a partire dalla persona successiva a quella che è uscita. Il nuovo nome $i$ appartiene alla vecchia persona $i + 3$, contando intorno alla circonferenza.
:::

::: solution exr:atk-three-sets
**Risposta.** Gli interi $n \ge 5$ con $n \equiv 0$ oppure $2 \pmod 3$.

**Nient'altro funziona.** Se i tre insiemi hanno la stessa somma $s$, allora $3s = n(n + 1)/2$, quindi 3 divide $n(n + 1)$ e $n \equiv 0$ oppure $2 \pmod 3$. L'insieme che contiene $n$ ha somma almeno $n$, quindi $n(n + 1)/6 \ge n$ e $n \ge 5$.

**Questi valori funzionano.** Per $n = 5$: $\{5\}, \{1, 4\}, \{2, 3\}$. Per $n = 6$: $\{1, 6\}, \{2, 5\}, \{3, 4\}$. Per $n = 8$: $\{1, 3, 8\}, \{2, 4, 6\}, \{5, 7\}$, ciascuno con somma 12. Per $n = 9$: $\{6, 9\}, \{7, 8\}, \{1, 2, 3, 4, 5\}$, ciascuno con somma 15. Se $\{1, \dots, n\}$ si può dividere così, allora anche $\{1, \dots, n + 6\}$ si può: i nuovi numeri formano le coppie $(n + 1, n + 6)$, $(n + 2, n + 5)$, $(n + 3, n + 4)$, ciascuna con somma $2n + 7$, e aggiungiamo una coppia a ciascun insieme. I numeri $n \ge 5$ con $n \equiv 0$ oppure $2 \pmod 3$ lasciano resto 5, 0, 2 o 3 nella divisione per 6, e i più piccoli di ogni tipo sono 5, 6, 8 e 9. Aggiungendo più volte 6 a questi si raggiungono tutti.
:::

::: hint exr:atk-three-sets
Il totale $n(n + 1)/2$ deve essere divisibile per 3 e la somma di ogni insieme deve essere almeno $n$. Per la costruzione, trova suddivisioni per $n = 5, 6, 8, 9$ a mano, e aggiungi sei numeri consecutivi alla volta in tre coppie con somme uguali.
:::

::: solution exr:atk-balance-superincreasing
1. La dimostrazione del @lem:atk-heaviest usava solo il fatto che ogni peso sia più pesante della somma di tutti quelli più leggeri. Quindi il lemma vale anche per questi pesi: una sistemazione è valida esattamente quando il peso più pesante sulla bilancia si trova sempre a sinistra. Ora ripeti la dimostrazione della @prop:atk-balance con $w_1$ al posto del peso 1. I pesi $w_2, \dots, w_n$ soddisfano di nuovo la condizione, quindi per induzione su $n$ (per tutte queste liste insieme) possono essere sistemati in $1 \cdot 3 \cdots (2n - 3)$ modi. Il peso $w_1$ può essere inserito per primo, a sinistra, oppure dopo uno qualsiasi degli altri $n - 1$ passi, su qualunque piatto, e questo dà $2n - 1$ modi; cancellarlo è l'applicazione inversa. Quindi il conteggio è $1 \cdot 3 \cdots (2n - 1)$.
2. Ci sono 17 sistemazioni. Se si posiziona prima 3, va a sinistra, e allora il piatto destro non contiene mai più di $1 + 2 = 3$, quindi gli altri due pesi vanno in qualunque ordine su qualunque piatto: 8 sistemazioni. Se 2 è il primo, va a sinistra. Allora «1 a sinistra, 3 a sinistra», «1 a sinistra, 3 a destra» (3 contro 3), «1 a destra, 3 a sinistra», «3 a sinistra, 1 a sinistra» e «3 a sinistra, 1 a destra» sono valide: 5 sistemazioni. Ma «1 a destra, 3 a destra» non lo è, e nessuna sistemazione che inizia con «3 a destra» lo è. Se 1 è il primo, va a sinistra. Allora «2 a sinistra, 3 a sinistra», «2 a sinistra, 3 a destra», «3 a sinistra, 2 a sinistra» e «3 a sinistra, 2 a destra» sono valide: 4 sistemazioni. Il totale è $8 + 5 + 4 = 17$, non 15. La sistemazione «1 a sinistra, 2 a sinistra, 3 a destra» è valida anche se il peso più pesante è a destra, quindi il @lem:atk-heaviest non vale per questi pesi.
:::

::: hint exr:atk-balance-superincreasing
Per la parte 1, verifica quali proprietà delle potenze di 2 usano le dimostrazioni del @lem:atk-heaviest e della @prop:atk-balance. Per la parte 2, il piatto destro potrebbe essere uguale a quello sinistro.
:::

::: solution exr:atk-circle-multiplicity
1. Disegna le corde una alla volta. Quando una corda viene disegnata, i punti in cui essa incontra le corde già disegnate la dividono in pezzi. Come nella dimostrazione del @lem:atk-chords, ogni pezzo divide una regione in due, poiché le regioni sono convesse. Se la nuova corda incontra le vecchie in $t$ punti distinti, ha $t + 1$ pezzi e aggiunge $t + 1$ regioni. Quindi il numero di regioni è $1 + \sum (t + 1) = 1 + m + \sum t$, dove la somma è estesa alle corde. Ora conta $\sum t$ per punti: un punto $P$ su $k_P$ corde è contato una volta per ciascuna di queste corde tranne la prima disegnata attraverso di esso, quindi $k_P - 1$ volte. Quindi $\sum t = \sum_P (k_P - 1)$. Quando non ci sono tre corde per uno stesso punto, ogni $k_P = 2$, e la formula è quella del @lem:atk-chords.
2. L'esagono regolare ha $m = 15$ corde. Le tre diagonali lunghe si incontrano nel centro, quindi lì $k_P = 3$. Ogni altra coppia di corde che si incrociano ha un punto tutto suo: delle $\binom{6}{4} = 15$ intersezioni tra coppie di corde, tre sono nel centro e le altre 12 sono in 12 punti distinti. Quindi $\sum_P (k_P - 1) = 2 + 12 = 14$, e ci sono $1 + 15 + 14 = 30$ regioni.
:::

::: hint exr:atk-circle-multiplicity
Ripeti la dimostrazione del @lem:atk-chords, ma conta i punti in cui la nuova corda incontra le vecchie, non le corde che attraversa.
:::

::: solution exr:atk-circle-polynomial
1. Per la regola di Tartaglia, $\binom{n}{2} = \binom{n-1}{1} + \binom{n-1}{2}$ e $\binom{n}{4} = \binom{n-1}{3} + \binom{n-1}{4}$, e $1 = \binom{n-1}{0}$. Sommando si ottiene l'identità.
2. $2^{n-1} = \sum_{k=0}^{n-1} \binom{n-1}{k}$. Per $n \le 5$ la somma non ha termini con $k > 4$ e coincide con la somma della parte 1. Per $n \ge 6$ essa contiene in più i termini positivi $k = 5, \dots, n - 1$, quindi $2^{n-1} > R(n)$.
3. $R(n)$ è un polinomio in $n$ di grado 4 e assume i valori $1, 2, 4, 8, 16$ per la parte 2. Se $q$ è un altro polinomio di grado al più 4 con questi valori, allora $R - q$ ha grado al più 4 e le cinque radici $1, 2, 3, 4, 5$, quindi è il polinomio nullo.
:::

::: hint exr:atk-circle-polynomial
Usa la regola di Tartaglia $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ e il teorema binomiale per $2^{n-1} = (1 + 1)^{n-1}$. Un polinomio non nullo di grado al più 4 ha al più 4 radici.
:::

::: solution exr:atk-no-prime-polynomial
Supponi che $p(n)$ sia primo per ogni intero positivo $n$. Sia $q = p(1)$, un numero primo. Per ogni intero $k \ge 1$, il numero $1 + kq$ è congruente a 1 modulo $q$, e quindi $p(1 + kq) \equiv p(1) \equiv 0 \pmod q$, poiché un polinomio a coefficienti interi rispetta le congruenze. Allora $p(1 + kq)$ è un primo divisibile per $q$, cioè $p(1 + kq) = q$ per ogni $k \ge 1$. Il polinomio $p(x) - q$ ha quindi le infinite radici $1 + q, 1 + 2q, \dots$, e quindi è il polinomio nullo, per cui $p$ è costante. Ciò contraddice l'ipotesi.
:::

::: hint exr:atk-no-prime-polynomial
Sia $q = p(1)$ e considera $p(1 + kq)$ modulo $q$.
:::

::: hint exr:atk-josephus-general
La risposta ha la forma $f(n) = \alpha A(n) + \beta B(n) + \gamma C(n)$, dove $A$, $B$, $C$ non dipendono da $\alpha, \beta, \gamma$. Con $\beta = \gamma = 0$ la ricorrenza dà $A(n) = 2^m$. La funzione $f(n) = 1$ soddisfa la ricorrenza con $\alpha = 1$, $\beta = \gamma = -1$, e $f(n) = n$ la soddisfa con $\alpha = 1$, $\beta = 0$, $\gamma = 1$. Questo dà due equazioni per $B$ e $C$. Poi dimostra la formula per induzione su $m$, come nella @prop:atk-josephus.
:::
