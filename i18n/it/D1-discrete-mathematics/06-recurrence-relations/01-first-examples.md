---
title: Hanoi, rette e conigli
source: content/D1-discrete-mathematics/06-recurrence-relations/01-first-examples.md
source_hash: "c2c5ccb9"
translator: agent
reviewed_by: ""
---

Questa sezione imposta le ricorrenze per quattro problemi. In ciascuno spezziamo un oggetto di grandezza $n$ in un oggetto di grandezza minore e una piccola parte aggiuntiva. Il conteggio per la grandezza $n$ si ricava allora dai conteggi per le grandezze minori. Poi risolviamo la ricorrenza: qui per tentativi e per induzione, dalla Sezione 2 in poi con un metodo.

## Le torri di Hanoi

Sia $T_n$ il numero minimo di mosse per spostare una torre di $n$ dischi da un piolo a un altro, con le regole dell'introduzione del capitolo. Un disco richiede una mossa, quindi $T_1 = 1$ e $T_0 = 0$. La @fig:rec-hanoi mostra che 7 mosse bastano per tre dischi.

::: proposition prop:hanoi-moves (Le torri di Hanoi)
Per ogni $n \ge 1$, $T_n = 2 T_{n-1} + 1$. Quindi $T_n = 2^n - 1$ per ogni $n \ge 0$.
:::

::: proof
Per prima cosa, $2T_{n-1} + 1$ mosse bastano. Sposta gli $n - 1$ dischi superiori sul terzo piolo in $T_{n-1}$ mosse; il disco più grande resta fermo e non blocca nessuna mossa, poiché ogni disco può stare su di esso. Poi sposta il disco più grande, e infine sposta gli $n - 1$ dischi sopra di esso in $T_{n-1}$ mosse.

In secondo luogo, meno mosse non bastano. Il disco più grande deve muoversi almeno una volta. Quando si muove la prima volta, è solo sul suo piolo e va su un piolo vuoto, quindi gli altri $n - 1$ dischi sono tutti sul terzo piolo. Per portarli lì sono state necessarie almeno $T_{n-1}$ mosse. Quando il disco più grande si muove per l'ultima volta, va sul suo piolo definitivo, e dopo gli $n - 1$ dischi devono salire su di esso da un altro piolo, il che richiede almeno altre $T_{n-1}$ mosse. Quindi ogni soluzione ha almeno $T_{n-1} + 1 + T_{n-1}$ mosse.

La formula segue per induzione: $T_0 = 2^0 - 1$, e se $T_{n-1} = 2^{n-1} - 1$, allora $T_n = 2(2^{n-1} - 1) + 1 = 2^n - 1$.
:::

::: lean prop:hanoi-moves
:::

Quindi 64 dischi richiedono $2^{64} - 1 \approx 1.8 \cdot 10^{19}$ mosse. A una mossa al secondo, ciò corrisponde a più di $5 \cdot 10^{11}$ anni. La dimostrazione fornisce anche l'algoritmo che segue la @fig:rec-hanoi: una funzione che sposta $n$ dischi chiama se stessa due volte per $n - 1$ dischi.

## Rette nel piano

Disegna $n$ rette nel piano. In quante regioni le dividono? La risposta dipende dalle rette. Diciamo che le rette sono in posizione generale quando non ce ne sono due parallele né tre passanti per uno stesso punto. Sia $L_n$ il numero di regioni per $n$ rette in posizione generale. Senza rette c'è una regione, quindi $L_0 = 1$. La @fig:rec-lines mostra i primi quattro casi.

::: figure fig:rec-lines {fig=d1-lines-regions width=0.9}
Una, due, tre e quattro rette in posizione generale dividono il piano in 2, 4, 7 e 11 regioni. Ogni riquadro contiene tutti i punti d'intersezione, quindi ogni regione del piano incontra il riquadro.
:::

::: proposition prop:lines-regions (Rette nel piano)
Per ogni $n \ge 1$, $L_n = L_{n-1} + n$. Quindi $L_n = 1 + \frac{n(n+1)}{2}$ per ogni $n \ge 0$.
:::

::: proof
Prendi $n$ rette in posizione generale, e togli l'ultima. Le altre $n - 1$ rette sono in posizione generale e formano $L_{n-1}$ regioni. Ora ridisegna l'ultima retta. Interseca ciascuna delle altre rette in un punto, e questi $n - 1$ punti sono distinti, poiché non ci sono tre rette passanti per uno stesso punto. I punti dividono l'ultima retta in $n$ pezzi: due semirette e $n - 2$ segmenti. Ogni pezzo attraversa una regione delle $n - 1$ rette e la divide in due. Quindi l'ultima retta aggiunge esattamente $n$ regioni. La formula segue per induzione, poiché $1 + \frac{(n-1)n}{2} + n = 1 + \frac{n(n+1)}{2}$.
:::

::: lean prop:lines-regions
:::

Il conteggio non dipende dalla scelta delle rette, purché siano in posizione generale. Due rette parallele, o tre rette per uno stesso punto, producono meno regioni (@chk:rec-first-examples).

## Conigli

In F1, Capitolo 7, abbiamo incontrato i conigli di Leonardo di Pisa. Una coppia di conigli neonati viene messa in un campo nel mese 1. Una coppia si riproduce dal suo secondo mese in poi: una coppia che si trova nel campo nel mese $m$ genera una nuova coppia nel mese $m + 2$ e in ogni mese successivo. Nessun coniglio muore. La @fig:rec-rabbits segue le coppie.

::: figure fig:rec-rabbits {fig=d1-fibonacci-rabbits width=0.85}
Le coppie di conigli nei mesi da 1 a 6. I punti vuoti sono coppie giovani, e i punti pieni sono coppie abbastanza grandi per riproducersi. Una linea grigia unisce una coppia a sé stessa un mese dopo. Una linea colorata unisce una coppia piena alla nuova coppia che genera nel mese successivo.
:::

Sia $R_n$ il numero di coppie nel mese $n$. Le coppie del mese $n$ sono le coppie del mese $n - 1$ e le coppie appena nate. Una coppia si riproduce nel mese $n$ esattamente quando era nel campo nel mese $n - 2$. Quindi per $n \ge 3$,
$$ R_n = R_{n-1} + R_{n-2} , \qquad R_1 = R_2 = 1 , $$
e $R_n = F_n$ per la definizione dei numeri di Fibonacci (@def:fibonacci). Nel mese 12 ci sono $F_{12} = 144$ coppie. I conigli non sono un buon modello di un campo reale, ma la stessa ricorrenza compare in molti conteggi.

## Ricoprimenti con quadrati e domino

Una striscia di $1 \times n$ celle deve essere coperta con quadrati, che riempiono una cella, e domino, che riempiono due celle contigue. Sia $t_n$ il numero di ricoprimenti. Un ricoprimento di una striscia equivale a un modo di scrivere $n$ come somma ordinata di 1 e 2: leggi le dimensioni dei pezzi da sinistra a destra. Quindi $t_3 = 3$, da $1 + 1 + 1$, $1 + 2$ e $2 + 1$.

::: proposition prop:rec-square-domino (Ricoprimenti di una striscia)
Per ogni $n \ge 0$, la striscia di $1 \times n$ celle ha $t_n = F_{n+1}$ ricoprimenti con quadrati e domino.
:::

::: proof
La striscia vuota ha un ricoprimento, senza pezzi, quindi $t_0 = 1 = F_1$, e $t_1 = 1 = F_2$. Sia $n \ge 2$. I ricoprimenti della striscia si dividono in due classi in base al primo pezzo. Se è un quadrato, il resto è un ricoprimento della striscia di $n - 1$ celle, e ogni ricoprimento di questo tipo compare una volta. Se è un domino, il resto è un ricoprimento di $n - 2$ celle. Per la [[sum-rule|regola della somma]], $t_n = t_{n-1} + t_{n-2}$. Le successioni $(t_n)$ e $(F_{n+1})$ obbediscono alla stessa regola e coincidono per $n = 0$ e $n = 1$, quindi coincidono per ogni $n$ per induzione forte.
:::

::: lean prop:rec-square-domino
:::

La dimostrazione ha lo schema di tutta la sezione. Spezza gli oggetti di grandezza $n$ in base al loro primo pezzo, o al loro disco più grande o alla loro ultima retta, e il resto è un oggetto di grandezza minore. La @fig:rec-dominoes mostra un altro problema con gli stessi conteggi. L'@exr:rec-domino-strip chiede la dimostrazione, e l'@exr:rec-no-adjacent-ones dà un terzo problema dello stesso tipo.

::: figure fig:rec-dominoes {fig=d1-domino-tilings width=0.85}
Tutti i ricoprimenti di una striscia di $2 \times n$ celle con domino, per $n = 1, 2, 3, 4$. Sono rispettivamente 1, 2, 3 e 5. I domino verticali sono più scuri. Ogni ricoprimento inizia con un domino verticale o con due domino orizzontali uno sopra l'altro.
:::

::: check chk:rec-first-examples
1. Quante mosse richiede la soluzione della @prop:hanoi-moves per 10 dischi?
2. In quante regioni 3 rette dividono il piano quando due di esse sono parallele? E quando tutte e tre passano per uno stesso punto?
3. Elenca i 5 ricoprimenti di una striscia di $1 \times 4$ celle come somme di 1 e 2.
:::
