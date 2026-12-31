---
title: Rette che ruotano
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/03-cgeo-rotating.md
source_hash: "79cc5755"
translator: agent
reviewed_by: ""
---

Una retta con una direzione scelta ha un lato sinistro e un lato destro. In questa sezione $S$ è un insieme di $n \ge 2$ punti in posizione generale, e osserviamo le rette che passano per uno o due punti di $S$ mentre ruotano. Il numero di punti a sinistra di una retta così cambia solo quando la retta passa per un punto. Perciò è un buon candidato come invariante.

## Rette con un dato conteggio

Una direzione è **speciale** quando è parallela a una retta per due punti di $S$. Ci sono al massimo $\binom{n}{2}$ direzioni speciali, e quando scegliamo una direzione le evitiamo.

::: lemma lem:cgeo-parallel (Una retta per ogni conteggio)
Sia $u$ una direzione non speciale, e sia $0 \le k \le n - 1$. Esiste esattamente un punto $p$ di $S$ con la seguente proprietà: la retta per $p$ con direzione $u$ ha esattamente $k$ punti di $S$ alla sua sinistra.
:::

::: proof
Le $n$ rette con direzione $u$ per i punti di $S$ sono parallele, e sono diverse tra loro, poiché $u$ non è speciale. Elencale da sinistra a destra, guardando lungo $u$. La retta in posizione $j$ ha esattamente i $j - 1$ punti precedenti alla sua sinistra. Quindi il conteggio $k$ appartiene alla retta in posizione $k + 1$ e a nessun'altra.
:::

Ora fissa un punto $q$ di $S$ e fai ruotare una retta attorno a $q$. Gli altri punti attraversano la retta uno alla volta, poiché nessuno di essi è allineato con $q$. Ogni attraversamento sposta un punto da un lato all'altro, quindi il conteggio a sinistra cambia di esattamente uno. La @fig:cgeo-halving mostra entrambi i fatti.

::: figure fig:cgeo-halving {fig=d11-cgeo-halving}
Primo riquadro: sette punti, e per ciascuno di essi la retta con una direzione fissata. Ogni punto porta il numero di punti a sinistra della sua retta. I numeri sono $0, 1, \dots, 6$, e solo una retta ha $3$. Secondo riquadro: una retta ruota in senso orario attorno a $Q$. Nelle sue tre posizioni disegnate ha 1, 2 e 3 punti alla sua sinistra; il conteggio cambia di uno a ogni punto che la retta attraversa.
:::

::: lemma lem:cgeo-turn (Il conteggio centrale)
Sia $k = \lfloor (n - 1)/2 \rfloor$, e sia $q$ un punto di $S$. Esiste una direzione $u$ non speciale tale che la retta per $q$ con direzione $u$ ha esattamente $k$ punti di $S$ alla sua sinistra.
:::

::: proof
Parti da una direzione $u_0$ non speciale, e sia $j$ il numero di punti a sinistra della retta per $q$ con direzione $u_0$. Ruota la direzione di $180°$. La retta per $q$ è allora la stessa retta con la direzione opposta, quindi il suo lato sinistro contiene gli $n - 1 - j$ punti che erano a destra. Lungo il cammino il conteggio cambia di uno alla volta, quindi assume ogni valore tra $j$ e $n - 1 - j$. Uno di questi due numeri è al più $\frac{n-1}{2}$ e l'altro almeno $\frac{n-1}{2}$, quindi $k$ è compreso tra essi. Il conteggio $k$ vale in tutto un intervallo di direzioni: scegli lì una direzione non speciale.
:::

## Il mulino a vento

::: example ex:cgeo-imo2011 (IMO 2011, Problema 2)
Sia $S$ un insieme finito di almeno due punti nel piano. Supponi che i punti di $S$ siano a tre a tre non allineati. Un *mulino a vento* è un processo che inizia con una retta $\ell$ passante per un singolo punto $P \in S$. La retta ruota in senso orario attorno al perno $P$ fino alla prima volta in cui incontra un altro punto appartenente a $S$. Questo punto, $Q$, diventa il nuovo perno, e la retta ora ruota in senso orario attorno a $Q$, fino a quando incontra il prossimo punto di $S$. Il processo continua all'infinito. Dimostra che possiamo scegliere un punto $P$ in $S$ e una retta $\ell$ passante per $P$ tali che il mulino a vento risultante usi ogni punto di $S$ come perno infinite volte.

È il Problema 2 delle Olimpiadi tenutesi ad Amsterdam [@imo2011]. La soluzione non richiede formule, solo un conteggio attento.
:::

Assegna una direzione alla retta del mulino a vento all'inizio, e fai ruotare la direzione insieme alla retta. Mentre la retta ruota attorno a un perno, nessun punto la attraversa, poiché un punto che raggiunge la retta ferma la rotazione. La domanda è che cosa succede a un cambio di perno.

::: lemma lem:cgeo-swap (Il conteggio sopravvive a un cambio di perno)
Subito prima e subito dopo un cambio di perno, la retta di un mulino a vento ha lo stesso numero di punti alla sua sinistra.
:::

::: proof
La retta ruoti attorno a $P$ e incontri $Q$. Scegli le coordinate con $P = (0, 0)$, la retta lungo l'asse $x$ e la sua direzione $(1, 0)$. Supponi dapprima che $Q = (t, 0)$ con $t > 0$. Subito prima del cambio, la retta passa per $P$ con direzione $(1, \varepsilon)$ per un piccolo $\varepsilon > 0$, poiché ruota in senso orario verso l'asse $x$. A $x = t$ questa retta ha altezza $\varepsilon t > 0$, quindi $Q$ sta sotto di essa, alla sua destra. Subito dopo il cambio, la retta passa per $Q$ con direzione $(1, -\varepsilon)$. A $x = 0$ ha altezza $\varepsilon t > 0$, quindi $P$ sta sotto di essa, anch'esso alla sua destra.

Se $Q = (t, 0)$ con $t < 0$, lo stesso calcolo dà altezze $\varepsilon t < 0$ in entrambi i casi, e sia $Q$ prima sia $P$ dopo stanno a sinistra. In entrambi i casi $P$ finisce sul lato dove stava $Q$. Gli altri punti non passano da un lato all'altro, poiché nessuno di essi sta sulla retta $PQ$. Quindi il conteggio a sinistra è lo stesso prima e dopo.
:::

::: proposition prop:cgeo-windmill (Il mulino a vento)
Sia $k = \lfloor (n - 1)/2 \rfloor$. Avvia un mulino a vento con una retta per un singolo punto di $S$ che ha una direzione non speciale ed esattamente $k$ punti di $S$ alla sua sinistra. Allora ogni punto di $S$ è un perno infinite volte.
:::

::: proof
Un avvio così esiste per il @lem:cgeo-parallel. Per il @lem:cgeo-swap, ogni volta che la retta passa per un singolo punto, ha esattamente $k$ punti alla sua sinistra.

La retta ruota sempre in senso orario. A ogni cambio di perno la sua direzione è speciale, e due cambi consecutivi avvengono in direzioni speciali diverse, poiché i punti sono a tre a tre non allineati. Quindi tra due cambi la retta ruota almeno dell'angolo minimo tra due direzioni speciali. Perciò la rotazione totale cresce senza fine, e la direzione passa per ogni angolo una volta a ogni giro completo.

Prendi un punto $q$ di $S$. Per il @lem:cgeo-turn esiste una direzione $u_q$ non speciale per cui la retta per $q$ con direzione $u_q$ ha esattamente $k$ punti alla sua sinistra. Considera un momento in cui la direzione del mulino a vento è $u_q$. Poiché $u_q$ non è speciale, la retta passa solo per il suo perno. Ha la direzione $u_q$ e $k$ punti alla sua sinistra, quindi per l'unicità nel @lem:cgeo-parallel è la retta per $q$. Quindi $q$ è il perno in questo momento. Questo succede una volta a ogni giro completo, quindi $q$ è un perno infinite volte.
:::

La dimostrazione non segue il mulino a vento passo per passo. Usa due invarianti, il conteggio a sinistra e il fatto che la direzione continua a ruotare, e un enunciato di esistenza per ogni punto. Un avvio con un altro conteggio può fallire: una retta senza punti alla sua sinistra gira attorno all'inviluppo convesso, e i suoi perni sono solo i vertici (@exr:cgeo-windmill-hull).

Il programma examples/D11/hull esegue il mulino a vento. A ogni passo trova il punto che la retta incontra per primo. Per ogni altro punto $a$ misura l'angolo di cui la retta deve ruotare in senso orario attorno al perno per raggiungere $a$, modulo $180°$, e prende il più piccolo.

```go file=examples/D11/hull/hull.go region=step
next, best := -1, math.Inf(1)
for i, a := range pts {
    if i == p {
        continue
    }
    phi := math.Atan2(float64(a.Y-pts[p].Y), float64(a.X-pts[p].X))
    d := math.Mod(theta-phi, math.Pi)
    if d < 0 {
        d += math.Pi
    }
    if d < 1e-12 {
        d += math.Pi
    }
    if d < best {
        next, best = i, d
    }
}
```

I test eseguono il mulino a vento su insiemi casuali con al più 15 punti. Da un avvio con $k$ punti a sinistra, ogni punto è un perno entro un giro completo, e il conteggio a sinistra non cambia mai.

## Una retta per un punto rosso e uno blu

::: proposition prop:cgeo-red-blue (Una retta che dimezza entrambi i colori)
Sia $S$ formato da $n$ punti rossi e $n$ punti blu in posizione generale, $n \ge 1$. Esiste una retta per un punto rosso e uno blu di $S$ che ha tanti punti rossi quanti punti blu da ciascuna parte.
:::

::: proof
Sia $p$ il punto più basso di $S$, e il più a sinistra tra i più bassi se ce ne sono due. Supponi che $p$ sia rosso; l'altro caso è identico con i colori scambiati. Tutti gli altri punti stanno sopra la retta orizzontale per $p$ o alla sua destra su di essa. Elenca questi punti per l'angolo del raggio da $p$, da $0°$ a $180°$. Gli angoli sono distinti, poiché due altri punti non sono mai allineati con $p$.

Percorri l'elenco. Parti dall'altezza 0, sali di uno per un punto rosso e scendi di uno per un punto blu. L'elenco ha $n - 1$ punti rossi e $n$ punti blu, quindi la passeggiata termina all'altezza $-1$. Sia $q$ il primo punto in cui la passeggiata raggiunge $-1$. Il passo verso $q$ scende, quindi $q$ è blu, e la passeggiata era all'altezza 0 prima di $q$. Quindi i punti prima di $q$ nell'elenco contengono tanti punti rossi quanti punti blu. La @fig:cgeo-red-blue mostra la passeggiata.

I punti prima di $q$ stanno da una parte della retta $pq$, e i punti dopo $q$ dall'altra parte. Il primo gruppo è bilanciato. Tutto l'insieme senza $p$ e $q$ è anch'esso bilanciato, quindi anche il secondo gruppo è bilanciato.
:::

::: figure fig:cgeo-red-blue {fig=d11-cgeo-red-blue}
I punti rossi sono punti pieni e i punti blu sono punti vuoti. Primo riquadro: il punto più basso $p$, e gli altri sette punti numerati secondo l'angolo del raggio da $p$. La retta da $p$ per il punto blu 5 ha due punti di ciascun colore alla sua destra e uno di ciascun colore alla sua sinistra. Secondo riquadro: la passeggiata che sale nei punti rossi e scende nei punti blu. Raggiunge $-1$ per la prima volta al punto 5.
:::

La proposizione dà una seconda dimostrazione dell'accoppiamento del Putnam 1979, Problema A4, che il Capitolo 4 ha ottenuto con la lunghezza totale minima (@ex:xtr-putnam).

::: corollary cor:cgeo-matching (Accoppiamenti senza intersezioni)
Sia $S$ formato da $n$ punti rossi e $n$ punti blu in posizione generale. I punti possono essere uniti in $n$ coppie, ciascuna con un punto rosso e uno blu, con segmenti a due a due senza punti comuni.
:::

::: proof
Usiamo l'induzione su $n$. Per $n = 0$ non c'è niente da fare. Per $n \ge 1$ prendi la retta $pq$ della @prop:cgeo-red-blue e unisci $p$ a $q$. Ogni lato della retta contiene un insieme bilanciato con meno punti, che per ipotesi induttiva ha un accoppiamento senza intersezioni. I segmenti di un lato stanno in un semipiano aperto, quindi non incontrano né i segmenti dell'altro lato né il segmento $pq$.
:::

::: check chk:cgeo-rotating
1. Un insieme ha 6 punti in posizione generale. Qual è $k$ nella @prop:cgeo-windmill, e quanti punti stanno a destra della retta?
2. Nella dimostrazione del @lem:cgeo-swap, esegui il calcolo per $Q = (t, 0)$ con $t < 0$.
3. Nella dimostrazione della @prop:cgeo-red-blue, perché la passeggiata raggiunge $-1$?
4. Perché la direzione del mulino a vento deve essere non speciale al momento usato nella dimostrazione della @prop:cgeo-windmill?
:::
