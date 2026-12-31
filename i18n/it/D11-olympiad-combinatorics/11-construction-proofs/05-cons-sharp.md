---
title: Quando la stima e l'esempio si incontrano
source: content/D11-olympiad-combinatorics/11-construction-proofs/05-cons-sharp.md
source_hash: "b6826e50"
translator: agent
reviewed_by: ""
---

La maggior parte dei problemi che chiedono un valore massimo o un valore minimo ha la forma della @sec:cons-bound-and-example. Nei problemi di questa sezione entrambe le metà sono difficili, e l'esempio ci indica quale ragionamento cercare. La costruzione mostra dove non c'è margine, e la dimostrazione della stima deve essere esatta in quei punti.

## I cammini ninja

::: proposition prop:cons-japanese (IMO 2023, Problema 5)
<!-- mhb:allow W003 the problem statement is quoted from the IMO -->
Sia $n$ un intero positivo. Un *triangolo giapponese* è formato da $1 + 2 + \dots + n$ cerchi disposti a forma di triangolo equilatero, in modo che per ogni $i = 1, 2, \dots, n$, la $i$-esima riga contenga esattamente $i$ cerchi, uno dei quali è colorato di rosso. Un *cammino ninja* in un triangolo giapponese è una successione di $n$ cerchi ottenuta partendo dalla riga superiore e poi ripetendo il passaggio da un cerchio a uno dei due cerchi subito sottostanti, fino ad arrivare alla riga inferiore.

In termini di $n$, trova il più grande $k$ tale che in ogni triangolo giapponese esista un cammino ninja contenente almeno $k$ cerchi rossi.

È il Problema 5 delle Olimpiadi tenutesi a Chiba [@imo2023]; il testo ufficiale mostra anche un esempio con $n = 6$. La risposta è $k = \lfloor \log_2 n \rfloor + 1$.
:::

Numeriamo i cerchi della riga $i$ da 1 a $i$, da sinistra a destra. Dal cerchio $j$ della riga $i$ un cammino va al cerchio $j$ o al cerchio $j + 1$ della riga $i + 1$. Così lungo un cammino la posizione del cerchio aumenta di 0 o di 1 passando da ogni riga alla successiva.

*L'esempio.* Ogni numero di riga $i$ si scrive in una forma $i = 2^t + s$ con $0 \le s < 2^t$. Metti il cerchio rosso della riga $2^t + s$ nella posizione $2s + 1$. Questa posizione esiste, poiché $2s + 1 \le s + 2^t$. Le righe da $2^t$ a $2^{t+1} - 1$ formano un gruppo, e i cerchi rossi di un gruppo stanno su una retta che scende di due posizioni per ogni riga, come nel primo riquadro della @fig:cons-japanese.

::: figure fig:cons-japanese {fig=d11-cons-japanese}
Primo riquadro: l'esempio per $n = 7$. La riga $2^t + s$ ha il suo cerchio rosso (un punto pieno) in posizione $2s + 1$. Le linee tratteggiate dividono le righe nei gruppi: la riga 1, le righe 2 e 3, le righe da 4 a 7. Un cammino ottimo (spesso) incontra un cerchio rosso in ogni gruppo, 3 in tutto. Secondo riquadro: lo stesso triangolo, con il numero $f$ in ogni cerchio: il numero massimo di cerchi rossi su un cammino dalla cima a quel cerchio.
:::

::: lemma lem:cons-japanese-group (Un cerchio rosso per gruppo)
Nell'esempio, un cammino ninja contiene al più un cerchio rosso da ciascun gruppo.
:::

::: proof
Supponi che un cammino contenga il cerchio rosso della riga $2^t + s_1$, nella posizione $2 s_1 + 1$. Sia $s_1 < s_2 < 2^t$. Dalla riga $2^t + s_1$ alla riga $2^t + s_2$ la posizione sale di al più $s_2 - s_1$. Quindi alla riga $2^t + s_2$ il cammino si trova in una posizione al più $2 s_1 + 1 + s_2 - s_1 = s_1 + s_2 + 1$. Questo è minore di $2 s_2 + 1$, la posizione del cerchio rosso in quella riga.
:::

Le righe da 1 a $n$ incontrano i gruppi con $t = 0, 1, \dots, \lfloor \log_2 n \rfloor$. Quindi nell'esempio nessun cammino ha più di $\lfloor \log_2 n \rfloor + 1$ cerchi rossi, e $k \le \lfloor \log_2 n \rfloor + 1$.

*La stima.* Prendi ora un triangolo giapponese qualsiasi. Per il cerchio $j$ della riga $i$, sia $f(i, j)$ il numero massimo di cerchi rossi su un cammino dalla cima fino a quel cerchio. Allora $f(1, 1) = 1$, e

$$
f(i + 1, j) = \max\bigl(f(i, j - 1), f(i, j)\bigr) + \varepsilon(i + 1, j),
$$ {#eq:cons-ninja}

dove si omette un termine con una posizione fuori dalla riga, e $\varepsilon(i + 1, j)$ vale 1 quando il cerchio è rosso e 0 quando non lo è. Il secondo riquadro della @fig:cons-japanese mostra questi numeri. Sia $S_i$ la somma e $M_i$ il massimo dei numeri $f(i, 1), \dots, f(i, i)$. Vogliamo $M_n \ge \lfloor \log_2 n \rfloor + 1$. Una singola riga non dà una buona stima dal basso per $M_i$, per questo seguiamo le somme, con una dimostrazione che le note di E. Chen attribuiscono a H. Ng [@chen2023].

::: lemma lem:cons-ninja-sum (Le somme crescono)
Per ogni $i \ge 1$, si ha $S_{i+1} \ge S_i + M_i + 1$ e $M_i \ge S_i / i$.
:::

::: proof
La seconda affermazione vale perché il massimo di $i$ numeri è almeno la loro media. Per la prima, sia $f(i, m) = M_i$. Per l'@eq:cons-ninja, $f(i + 1, j) \ge f(i, j)$ per $j \le m$, e $f(i + 1, j) \ge f(i, j - 1)$ per $j \ge m + 1$. Somma queste $i + 1$ disuguaglianze. I valori $f(i, 1), \dots, f(i, m)$ compaiono una volta a destra, e $f(i, m), \dots, f(i, i)$ compaiono una volta. Quindi il secondo membro è $S_i + f(i, m) = S_i + M_i$. Il cerchio rosso della riga $i + 1$ aggiunge ancora 1.
:::

::: proof (Dimostrazione della @prop:cons-japanese)
L'esempio dà $k \le \lfloor \log_2 n \rfloor + 1$. Per l'altro verso, scrivi $n = 2^c + r$ con $0 \le r < 2^c$, quindi $c = \lfloor \log_2 n \rfloor$. Dimostriamo per induzione su $n$ che

$$
S_n \ge c n + 2 r + 1.
$$

Per $n = 1$ si ha $c = r = 0$ e $S_1 = 1$. Supponi che l'enunciato valga per $n$. Per il @lem:cons-ninja-sum, $M_n \ge S_n / n \ge c + (2r + 1)/n$. Qui $2r + 1 > 0$ e $M_n$ è un intero, quindi $M_n \ge c + 1$. Allora

$$
S_{n+1} \ge S_n + M_n + 1 \ge c n + 2r + 1 + c + 2 = c(n + 1) + 2(r + 1) + 1.
$$

Se $r + 1 < 2^c$, allora $n + 1 = 2^c + (r + 1)$ e questa è l'affermazione per $n + 1$. Se $r + 1 = 2^c$, allora $n + 1 = 2^{c+1}$ e l'affermazione per $n + 1$ diventa $S_{n+1} \ge (c + 1)(n + 1) + 1$. È lo stesso numero, poiché $2(r + 1) = 2^{c+1} = n + 1$.

Il passo precedente ha inoltre mostrato che $M_n \ge c + 1$ per ogni $n$. Il numero più grande nell'ultima riga è il massimo numero di cerchi rossi su un cammino ninja, quindi qualche cammino ha almeno $\lfloor \log_2 n \rfloor + 1$ cerchi rossi.
:::

Nell'esempio, un breve calcolo dà $S_n = c n + 2r + 1$ con uguaglianza per ogni $n$ fino a 40. Quindi ogni disuguaglianza nella dimostrazione è un'uguaglianza per l'esempio. Il caso $n = 4$ nell'@exr:cons-japanese-four è una piccola verifica di entrambe le metà.

## Sassi a distanza radice di 5

::: proposition prop:cons-stones (IMO 2018, Problema 4)
Un *sito* è un qualunque punto $(x, y)$ del piano tale che $x$ e $y$ siano entrambi numeri interi positivi minori o uguali a 20.

Inizialmente, nessuno dei 400 siti è occupato. Amy e Ben mettono a turno dei sassi, e comincia Amy. Al suo turno Amy mette un nuovo sasso rosso su un sito libero, in modo che la distanza tra due siti occupati da sassi rossi non sia uguale a $\sqrt{5}$. Al suo turno Ben mette un nuovo sasso blu su un sito libero qualsiasi. (Un sito occupato da un sasso blu può trovarsi a qualsiasi distanza da un altro sito occupato.) Si fermano appena un giocatore non riesce più a mettere un sasso.

Trova il più grande $K$ tale che Amy possa essere sicura di mettere almeno $K$ sassi rossi, comunque Ben metta i suoi sassi blu.

È il Problema 4 delle Olimpiadi tenutesi a Cluj-Napoca [@imo2018]. La risposta è $K = 100$.
:::

Due siti sono a distanza $\sqrt{5}$ esattamente quando differiscono di 1 in una coordinata e di 2 nell'altra, come le due caselle di una mossa di cavallo. Qui ogni giocatore ha una strategia, e ogni strategia è una costruzione: quella di Amy dà la stima $K \ge 100$, mentre quella di Ben dà $K \le 100$. La @fig:cons-stones mostra le due strategie.

::: figure fig:cons-stones {fig=d11-cons-stones}
Primo riquadro: i punti di un quadrato 6 per 6 in un angolo, con punti pieni dove $x + y$ è pari. Gli otto passi di lunghezza $\sqrt{5}$ da un punto pieno terminano tutti su punti vuoti. Secondo riquadro: un blocco 4 per 4 di punti diviso in quattro cicli di quattro punti, disegnato con quattro tipi di linea. Ogni passo di un ciclo ha lunghezza $\sqrt{5}$.
:::

::: proof (Dimostrazione della @prop:cons-stones)
*Amy può mettere 100 sassi.* Un passo di lunghezza $\sqrt{5}$ cambia $x + y$ di 1 oppure di 3, un numero dispari. Quindi due siti con $x + y$ pari non sono mai a distanza $\sqrt{5}$, come nel primo riquadro della @fig:cons-stones. Questi siti sono 200. Amy mette ogni sasso su un sito libero con $x + y$ pari e la regola sulla distanza è sempre soddisfatta. Prima del suo $i$-esimo turno, i giocatori hanno messo $2(i - 1)$ sassi. Per $i \le 100$ questo è al più 198, quindi qualche sito con $x + y$ pari è ancora libero.

*Ben può fermare Amy a 100.* Taglia la scacchiera in 25 blocchi di 4 per 4 caselle. Taglia ogni blocco in quattro cicli, come nel secondo riquadro della @fig:cons-stones. Numerando le caselle di un blocco da $(0, 0)$ a $(3, 3)$, i cicli sono

- $(0, 0), (1, 2), (3, 3), (2, 1)$;
- $(0, 1), (2, 0), (3, 2), (1, 3)$;
- $(0, 2), (1, 0), (3, 1), (2, 3)$;
- $(0, 3), (2, 2), (3, 0), (1, 1)$.

In ogni ciclo, i siti consecutivi, e anche l'ultimo e il primo, distano $\sqrt{5}$. Questo dà 100 cicli che coprono la scacchiera. Quando Amy mette un sasso, Ben mette il suo sul sito opposto dello stesso ciclo, a due passi di distanza.

Mostriamo che questo è sempre possibile e che ogni ciclo riceve al massimo un sasso rosso. Ben mette un sasso solo nel ciclo del sasso rosso del turno precedente. Quindi un ciclo privo di sasso rosso è vuoto. Quando Amy mette il primo sasso rosso in un ciclo, il sito opposto è libero e Ben lo occupa. Dopo, i due siti rimasti nel ciclo distano $\sqrt{5}$ dal sasso rosso, quindi Amy non potrà mai usarli. Così Amy mette al massimo un sasso in ciascuno dei 100 cicli.
:::

Amy usa metà della scacchiera e Ben fa in modo che ogni sasso rosso occupi quattro caselle. Nell'@exr:cons-stones-small queste stesse due strategie funzionano su una scacchiera più piccola.

::: check chk:cons-sharp
1. Nell'esempio della @prop:cons-japanese per $n = 12$, dove si trova il cerchio rosso della riga 12?
2. Perché l'esempio mostra che $k \le \lfloor \log_2 n \rfloor + 1$, e non la disuguaglianza opposta?
3. Calcola $S_1, S_2, S_3$ per il triangolo nel primo riquadro della @fig:cons-japanese e confrontale con la stima $c n + 2r + 1$.
4. Nella strategia di Ben, perché un ciclo non può mai contenere due sassi rossi?
:::
