---
title: Dove finisce
source: content/D11-olympiad-combinatorics/03-monovariants/06-mono-where-it-ends.md
source_hash: "7ae53e72"
translator: agent
reviewed_by: ""
---

Un monovariante che smette di calare ci dice qualcosa sugli stati in cui resta fisso. Se $f$ è un numero naturale che non cresce mai, allora $f$ è costante da un certo passo in poi, e ogni mossa successiva mantiene $f$ fisso. Quando sappiamo quali mosse mantengono $f$ fisso, sappiamo molto su come finisce il processo. L'ultimo problema del capitolo usa questa idea.

## La Banca di Oslo

::: example ex:mono-oslo (IMO 2022, Problema 1)
La Banca di Oslo emette monete di alluminio, A, e di bronzo, B. Marianne ha $n$ monete di ciascun tipo, in fila in qualsiasi ordine. Una catena è una successione di monete vicine dello stesso tipo. Fissa $k$ con $1 \le k \le 2n$. Marianne ripete questa mossa: prende la catena più lunga che contiene la $k$-esima moneta da sinistra e la sposta, nello stesso ordine, all'estremità sinistra della fila. Trova tutte le coppie $(n, k)$ tali che, per ogni fila iniziale, a un certo momento le $n$ monete più a sinistra siano tutte dello stesso tipo.
:::

È il Problema 1 delle Olimpiadi tenutesi a Oslo [@imo2022]. Il problema dà l'esempio $n = 4$, $k = 4$, con le file AABBBABA, BBBAAABA, AAABBBBA, BBBBAAAA, dopo di che la fila resta la stessa. La @fig:mono-oslo mostra una successione con $n = 4$ e $k = 5$.

::: figure fig:mono-oslo {fig=d11-mono-oslo}
La mossa della Banca di Oslo con $n = 4$ e $k = 5$. Il triangolo contrassegna il quinto posto. In ogni fila la catena evidenziata contiene la quinta moneta, e viene spostata all'estremità sinistra per dare la fila successiva. Il numero di catene cala da 6 a 5, 4 e 2, e l'ultima fila ha quattro monete A a sinistra.
:::

Spezza la fila in blocchi, le catene più lunghe, in modo che blocchi vicini siano di tipo diverso. Ogni mossa porta un blocco intero in testa. Le $n$ monete più a sinistra sono tutte dello stesso tipo esattamente quando il primo blocco contiene tutte le $n$ monete del suo tipo, cioè quando la fila ha 2 blocchi. Quindi osserviamo il numero di blocchi, $c$.

## Il numero di blocchi non cresce mai

I blocchi si alternano per tipo, quindi il primo e l'ultimo blocco hanno lo stesso tipo esattamente quando $c$ è dispari. Una mossa prende il blocco $X$ che contiene la $k$-esima moneta e lo porta in testa. Ci sono tre casi.

- $X$ è il primo blocco. Non cambia niente, e non cambierà mai più niente, poiché la $k$-esima moneta resta nel primo blocco.
- $X$ si trova strettamente tra il primo e l'ultimo blocco. I suoi due vicini hanno lo stesso tipo, e quando $X$ li lascia si uniscono: $c$ cala di 2. In testa, $X$ si unisce al vecchio primo blocco se i due hanno lo stesso tipo; altrimenti $X$ è un nuovo blocco. Quindi $c$ cala di 1 o di 2.
- $X$ è l'ultimo blocco, e $c \ge 2$. Toglierlo abbassa $c$ di 1, e nessun blocco si unisce. In testa, $X$ si unisce al vecchio primo blocco esattamente quando i due hanno lo stesso tipo, cioè quando $c$ è dispari. Quindi $c$ cala di 1 quando $c$ è dispari e non cambia quando $c$ è pari.

In ogni caso $c$ non cresce mai, quindi $c$ è un monovariante. È un numero naturale, quindi da una certa mossa in poi resta costante. Allora ogni mossa successiva o prende il primo blocco, e la fila non cambia mai più, o prende l'ultimo blocco mentre $c$ è pari. Nel secondo caso la mossa mette l'ultimo blocco in testa e sposta gli altri di un posto verso destra, ruotando così l'ordine dei blocchi di un passo.

## La risposta

::: proposition prop:mono-oslo (Le monete della Banca di Oslo)
Per ogni fila iniziale le $n$ monete più a sinistra sono a un certo momento tutte dello stesso tipo se e solo se $n \le k \le \lceil 3n/2 \rceil$.
:::

::: proof
Supponi prima che $n \le k \le \lceil 3n/2 \rceil$. Da una certa mossa in poi, $c$ resta costante. Se $c = 2$ abbiamo finito, quindi supponi che $c \ge 3$ per sempre, e consideriamo le mosse dopo che $c$ è diventato costante.

Supponi che una qualche mossa prenda il primo blocco. Allora il primo blocco contiene la $k$-esima moneta, quindi ha almeno $k \ge n$ monete. Contiene tutte le $n$ monete del suo tipo, e la fila ha 2 blocchi, contro $c \ge 3$.

Quindi ogni mossa prende l'ultimo blocco, e $c$ è pari, quindi $c \ge 4$. La mossa ruota l'ordine dei blocchi di un passo, quindi entro $c$ mosse ogni blocco è l'ultimo blocco una volta. L'ultimo blocco contiene sempre la $k$-esima moneta, quindi si estende dal posto $k$ o precedente fino al posto $2n$, e ha almeno $2n - k + 1$ monete. Quindi ogni blocco ha almeno $2n - k + 1$ monete. Almeno due blocchi sono formati da A, poiché $c \ge 4$, e ci sono solo $n$ monete A. Quindi $2(2n - k + 1) \le n$, cioè $k \ge \frac{3n}{2} + 1$. Questo è più di $\lceil 3n/2 \rceil$, contro la nostra scelta di $k$. Quindi $c = 2$ a un certo momento.

Ora sia $k < n$. Parti da $\mathrm{A}^{n-1}\mathrm{B}^n\mathrm{A}$, cioè $n - 1$ monete A, poi $n$ monete B, poi una moneta A. La $k$-esima moneta si trova nel primo blocco, quindi la fila non cambia mai, e le sue $n$ monete più a sinistra sono $n - 1$ monete A e una moneta B.

Infine, sia $k > \lceil 3n/2 \rceil$, quindi $n \ge 2$. Scrivi $p = \lceil n/2 \rceil$ e $q = \lfloor n/2 \rfloor$, in modo che $p + q = n$ e $q \ge 1$. Parti da $\mathrm{A}^p \mathrm{B}^p \mathrm{A}^q \mathrm{B}^q$. L'ultimo blocco ha $q$ monete e occupa i posti da $2n - q + 1 = \lceil 3n/2 \rceil + 1$ a $2n$, quindi contiene la $k$-esima moneta. La mossa dà $\mathrm{B}^q \mathrm{A}^p \mathrm{B}^p \mathrm{A}^q$, di nuovo con un ultimo blocco di $q$ monete. La mossa successiva dà $\mathrm{A}^q \mathrm{B}^q \mathrm{A}^p \mathrm{B}^p$, il cui ultimo blocco ha $p \ge q$ monete e quindi contiene anch'esso la $k$-esima moneta. Le file ruotano in un ciclo di quattro file, o di due quando $p = q$, ciascuna con 4 blocchi, e le $n$ monete più a sinistra non sono mai dello stesso tipo.
:::

Per $n = 4$ i valori buoni di $k$ sono 4, 5 e 6. Per $n = 5$ sono da 5 a 8. Una ricerca al computer su tutte le file iniziali conferma la risposta per ogni $n$ fino a 7. La stima dall'alto $\lceil 3n/2 \rceil$ è venuta fuori dalla dimostrazione. Non l'abbiamo indovinata: l'ha imposta il caso dei blocchi che ruotano, e il ciclo di file nell'ultima parte mostra che è quella giusta.

## Leggere la fine di un processo

La dimostrazione ha uno schema che funziona in molti problemi. Un monovariante $c$ resta costante da un certo passo in poi. Allora ogni mossa successiva mantiene $c$ fisso, quindi appartiene a un insieme ristretto di mosse, qui «prendi il primo blocco» e «prendi l'ultimo blocco quando $c$ è pari». Queste mosse sono abbastanza semplici da seguire per sempre, e determinano la forma della fila alla fine. Poi confrontiamo quella forma con i numeri del problema, e o è l'obiettivo oppure contraddice un conteggio.

Il monovariante non deve calare a ogni passo per questo. Gli basta smettere di calare, e lo deve fare, poiché un numero naturale che non cresce mai cala solo un numero finito di volte. Questo è un uso più debole del @thm:mono-stops: il processo può andare avanti per sempre, ma il suo monovariante si stabilizza.

::: check chk:mono-where-it-ends
1. Fai funzionare il processo da ABABBABA con $n = 4$ e $k = 5$, e registra il numero di blocchi dopo ogni mossa.
2. Con $n = 4$ e $k = 7$, verifica che la fila AABBAABB ritorni dopo due mosse. Con $n = 5$ e $k = 9$, fai funzionare il processo da AAABBBAABB finché una fila non ritorna.
3. Spiega perché una mossa del caso centrale può abbassare $c$ di 2 ma mai di 3.
:::
