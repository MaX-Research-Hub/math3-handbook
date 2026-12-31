---
title: Generalizzare per rendere più facile
source: content/D11-olympiad-combinatorics/01-attack/05-atk-generalize.md
source_hash: "3e6ea9e3"
translator: agent
reviewed_by: ""
---

Sembra strano, ma una domanda più generale è spesso più facile di una particolare. Pólya lo chiamò il paradosso dell'inventore [@polya2014]. Un enunciato generale dà alla dimostrazione più materiale su cui lavorare. In un'induzione, un enunciato più forte è un'ipotesi più forte per il passo successivo. Una regola generale si può dimostrare un passo alla volta, mentre il caso particolare non offre appigli.

## Un enunciato più forte per l'induzione

::: example ex:atk-inverse-squares-weak (Una stima che resiste all'induzione)
Dimostra che per ogni $n \ge 1$,
$$ 1 + \frac{1}{4} + \frac{1}{9} + \dots + \frac{1}{n^2} < 2 . $$
:::

Scrivi $s(n)$ per la somma. Prova con l'induzione. Il caso base vale: $s(1) = 1 < 2$. Per il passo, supponi $s(n) < 2$. Allora $s(n + 1) = s(n) + \frac{1}{(n+1)^2} < 2 + \frac{1}{(n+1)^2}$, e questo non dimostra che $s(n + 1) < 2$. L'ipotesi $s(n) < 2$ non lascia margine: ammette che $s(n)$ sia poco sotto 2, e allora un termine positivo spinge la somma oltre.

Quindi serve un'ipotesi che lasci margine per il termine successivo, e quel margine deve ridursi al crescere di $n$. Un enunciato della forma $s(n) \le 2 - g(n)$, con $g(n) > 0$, andrebbe bene, se il passo riesce. Prova con $g(n) = 1/n$. Per $n = 1$ dà la stima $2 - 1 = 1 = s(1)$, quindi il caso base vale con uguaglianza, e $g(n)$ tende a 0 al crescere di $n$.

::: proposition prop:atk-inverse-squares (Una stima più forte)
Per ogni $n \ge 1$,
$$ 1 + \frac{1}{4} + \dots + \frac{1}{n^2} \le 2 - \frac{1}{n} . $$
In particolare la somma è minore di 2.
:::

::: proof
Per $n = 1$ entrambi i membri valgono 1. Supponi la stima per $n$. Allora
$$ s(n + 1) \le 2 - \frac{1}{n} + \frac{1}{(n+1)^2} , $$
e vogliamo che sia al più $2 - \frac{1}{n+1}$. Questo equivale a
$$ \frac{1}{(n+1)^2} \le \frac{1}{n} - \frac{1}{n+1} = \frac{1}{n(n+1)} , $$
che vale poiché $n(n+1) \le (n+1)^2$. Quindi la stima vale per $n + 1$.
:::

::: lean prop:atk-inverse-squares
:::

L'enunciato più forte era più facile da dimostrare, perché l'ipotesi era più forte. La @fig:atk-strengthen confronta le somme con la stima $2 - 1/n$. Trovare il rafforzamento giusto richiede qualche tentativo. Scrivi il passo che ti serve, guarda che cosa chiede all'ipotesi e scegli l'ipotesi adatta; qui il passo richiesto era $\frac{1}{(n+1)^2} \le g(n) - g(n+1)$, e $g(n) = 1/n$ è stata la scelta più semplice.

::: figure fig:atk-strengthen {fig=d11-atk-strengthen}
Le somme $s(n) = 1 + \frac14 + \dots + \frac{1}{n^2}$, punti pieni, e la stima $2 - \frac{1}{n}$, punti vuoti. La stima parte uguale alla somma e resta sopra di essa, con uno scarto che cresce. La linea tratteggiata è l'altezza 2, che usa l'enunciato debole.
:::

::: pitfall pit:atk-too-strong
Si può rafforzare troppo. La stima $s(n) \le 2 - \frac{2}{n}$ è già falsa per $n = 1$, e $s(n) \le \frac{3}{2} - \frac{1}{2n}$ è vera per $n = 1$ e $n = 2$ ma falsa per $n = 3$, dove $s(3) \approx 1.361 > 1.333$. Prima di cercare di dimostrare un enunciato più forte, provalo sui casi piccoli, come nella Sezione 2.
:::

## La circonferenza, con una regola generale

Torniamo alla circonferenza della figura iniziale. Contare le regioni per $n$ punti è difficile se guardiamo solo punti su una circonferenza. Quindi facciamo una domanda più generale: quante regioni formano delle corde qualsiasi? Una corda qui è un segmento le cui due estremità stanno sulla circonferenza. Prendi un insieme finito di corde tale che nessun punto interno al disco giaccia su tre di esse. La risposta dipende solo da due numeri: quante corde ci sono e quante volte si intersecano.

::: lemma lem:atk-chords (Regioni da corde)
Traccia $m$ corde di una circonferenza, tali che nessun punto interno al disco giaccia su tre o più corde. Sia $c$ il numero di punti interni al disco in cui due corde si intersecano. Allora le corde dividono il disco in esattamente $1 + m + c$ regioni.
:::

Verifica la regola sui casi piccoli: una corda dà $1 + 1 + 0 = 2$ regioni, due corde che si intersecano danno $1 + 2 + 1 = 4$, e due corde che non si intersecano danno $1 + 2 + 0 = 3$. La regola ammette corde qualsiasi, quindi la possiamo dimostrare aggiungendo una corda alla volta. Il caso particolare di $n$ punti non ha un passo del genere.

::: proof
Descriviamo prima le regioni. La retta di una corda incontra il disco solo nella corda stessa, poiché le estremità della corda stanno sulla circonferenza. Quindi la corda divide il resto del disco nei due lati aperti della sua retta. Un punto del disco che non sta su nessuna corda sta, per ogni corda, da una parte della sua retta. Due punti di questo tipo stanno nella stessa regione esattamente quando stanno dalla stessa parte di ogni corda. Se stanno dalla stessa parte di ogni retta, il segmento che li unisce non attraversa nessuna corda. Se stanno da parti diverse di qualche retta, ogni cammino tra loro nel disco attraversa quella corda. Quindi ogni regione è la parte del disco aperto che sta da parti date di tutte le rette, e come intersezione di un disco con semipiani è un insieme convesso.

Ora traccia le corde una alla volta. Prima della prima corda c'è una regione, il disco. Supponi che alcune corde siano già tracciate e che la nuova corda ne intersechi $j$ all'interno del disco. I $j$ punti di intersezione sono distinti, poiché nessun punto sta su tre corde, quindi dividono la nuova corda in $j + 1$ pezzi. Ogni pezzo non incontra alcuna corda vecchia, quindi sta in una regione vecchia, e la attraversa da un lato all'altro. Poiché la regione è convessa, la retta della nuova corda la divide in due parti convesse. Due pezzi non possono stare nella stessa regione. La regione è convessa, quindi conterrebbe la parte della nuova corda compresa tra i due pezzi, ma quella parte contiene un punto di intersezione, che sta su una corda vecchia. Quindi la nuova corda divide esattamente $j + 1$ regioni vecchie in due ciascuna, e aggiunge $j + 1$ regioni. La @fig:atk-chord-add mostra un passo con $j = 3$.

Ogni punto d'intersezione appartiene esattamente a due corde, quindi viene contato una sola volta, sulla corda che compare più tardi. Sommando su tutte le corde, il numero di regioni alla fine è
$$ 1 + \sum_{\text{corde}} (j + 1) = 1 + m + c . $$
:::

::: figure fig:atk-chord-add {fig=d11-atk-chord-add}
Una nuova corda, in evidenza, ne interseca tre delle quattro corde vecchie. I tre punti di intersezione la dividono in quattro pezzi, numerati lungo la corda. Ogni pezzo attraversa una regione vecchia e la divide in due, quindi le regioni passano da $1 + 4 + 4 = 9$ a $1 + 5 + 7 = 13$.
:::

Ora il caso particolare è un conteggio di intersezioni.

::: proposition prop:atk-circle-regions (Punti su una circonferenza)
Metti $n$ punti su una circonferenza e traccia tutte le corde tra loro, in modo che per nessun punto interno al disco passino tre corde. Allora le corde dividono il disco in
$$ R(n) = 1 + \binom{n}{2} + \binom{n}{4} $$
regioni.
:::

::: proof
Ci sono $m = \binom{n}{2}$ corde, una per ogni coppia di punti. Due corde che condividono un'estremità si incontrano solo sulla circonferenza. Prendi due corde con quattro estremità distinte $A, B, C, D$, in questo ordine lungo la circonferenza. Si intersecano all'interno del disco esattamente quando sono le diagonali $AC$ e $BD$ del quadrilatero convesso $ABCD$. Gli altri due modi di accoppiare i quattro punti danno i lati $AB, CD$ oppure $AD, BC$, che non si intersecano. Quindi ogni insieme di 4 punti dà esattamente un'intersezione, e per la condizione sulle corde insiemi diversi danno punti di intersezione diversi. Perciò $c = \binom{n}{4}$, e il @lem:atk-chords dà la formula.
:::

La formula dà $1, 2, 4, 8, 16, 31, 57, 99, 163, 256$ per $n = 1, \dots, 10$. Gli esercizi mostrano perché i primi cinque valori sono potenze di 2, ed estendono il @lem:atk-chords all'esagono della @fig:atk-circle-six, dove tre corde si incontrano nel centro.

Il programma `CircleRegions` in `examples/D11/smallcases` conta le regioni in un terzo modo: trova i punti di intersezione, costruisce il grafo piano del disegno e usa la formula di Eulero, il @thm:euler-formula del Capitolo 13 di D1. Su punti casuali dà gli stessi valori della @prop:atk-circle-regions, e sugli angoli di un esagono regolare dà 30.

In entrambe le parti di questa sezione l'enunciato generale non era un obiettivo in sé. Era uno strumento, e il caso particolare ne è derivato.

::: check chk:atk-generalize
1. Dimostra per induzione che $s(n) \le \frac{7}{4} - \frac{1}{n}$ per $n \ge 2$, e deduci che $s(n) < \frac{7}{4}$ per ogni $n \ge 1$.
2. Due corde si intersecano, e una terza corda le interseca entrambe in due punti distinti. Quante regioni ci sono? Verifica con il @lem:atk-chords.
3. Calcola $R(7)$ e $R(8)$ dalla @prop:atk-circle-regions.
:::
