---
title: Reti e bilanci
source: content/A1-linear-algebra/02-systems/06-networks.md
source_hash: "0f567662"
translator: agent
reviewed_by: ""
---

I sistemi lineari appaiono ogni volta che una quantità si conserva: la carica elettrica in un nodo di un circuito, le auto a un incrocio, gli atomi in una reazione chimica. In ogni caso una legge afferma che ciò che entra è uguale a ciò che esce, e ogni punto in cui la legge si applica fornisce un'equazione lineare. Questa sezione costruisce tre sistemi di questo tipo e li risolve con i metodi della @sec:row-reduction. Ogni volta il rango ci dice qualcosa sulla rete.

## Correnti in un circuito

La @fig:circuit mostra un circuito elettrico con due batterie e tre resistori. Le incognite sono le correnti $I_1$, $I_2$ e $I_3$, in ampere, nei tre rami, con i versi delle frecce. Una corrente negativa scorre nel verso opposto alla sua freccia. Due leggi determinano le correnti. La legge di Ohm afferma che una corrente $I$ attraverso una resistenza di $R$ ohm produce una caduta di tensione di $RI$ volt ai capi del resistore. Kirchhoff enunciò le altre due leggi nel 1845 [@kirchhoff1845]. La legge dei nodi: in ogni nodo la somma delle correnti che entrano è uguale alla somma delle correnti che escono. La legge delle maglie: lungo ogni maglia chiusa la somma delle tensioni delle batterie è uguale alla somma delle cadute ai capi dei resistori.

::: figure fig:circuit {fig=a1-circuit width=0.55}
Un circuito con due batterie. Le correnti $I_1$, $I_2$, $I_3$ scorrono nel verso delle frecce quando sono positive. I nodi $A$ e $B$ danno la legge dei nodi, e le maglie di sinistra e di destra danno la legge delle maglie.
:::

Al nodo $A$ le correnti $I_1$ e $I_3$ entrano e $I_2$ esce, quindi $I_1 + I_3 = I_2$. Lungo la maglia di sinistra, la batteria da 14 volt spinge $I_1$ attraverso 2 ohm e $I_2$ attraverso 4 ohm, quindi $2I_1 + 4I_2 = 14$. Lungo la maglia di destra, la batteria da 6 volt spinge $I_3$ attraverso 2 ohm e $I_2$ attraverso 4 ohm, quindi $2I_3 + 4I_2 = 6$. Il sistema e la sua riduzione sono

$$ \left[\begin{array}{rrr|r} 1 & -1 & 1 & 0 \\ 2 & 4 & 0 & 14 \\ 0 & 4 & 2 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & -1 & 1 & 0 \\ 0 & 6 & -2 & 14 \\ 0 & 4 & 2 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & -1 & 1 & 0 \\ 0 & 6 & -2 & 14 \\ 0 & 0 & 10 & -10 \end{array}\right], $$

con $R_2 \to R_2 - 2R_1$ prima e poi $R_3 \to 3R_3 - 2R_2$, nello stile senza frazioni dell'@ex:nine-chapters. La sostituzione all'indietro dà $I_3 = -1$, poi $6I_2 = 14 + 2I_3 = 12$, quindi $I_2 = 2$, poi $I_1 = I_2 - I_3 = 3$. Le correnti sono 3 A nel ramo sinistro verso l'alto, 2 A in quello centrale verso il basso e 1 A in quello destro verso il basso. Il segno meno indica che la corrente nel ramo destro scorre nel verso opposto alla sua freccia, quindi la batteria più forte a sinistra sta caricando quella più debole a destra.

Ci sono più leggi di quelle che abbiamo usato. Il nodo $B$ dà $I_2 = I_1 + I_3$, la stessa equazione del nodo $A$. La maglia esterna, che passa per entrambe le batterie, dà $2I_1 - 2I_3 = 14 - 6 = 8$, che è l'equazione della maglia sinistra meno quella della maglia destra. Se si mettono tutte e cinque le equazioni in un'unica matrice completa, la riduzione per righe trasforma le righe di troppo in righe nulle e il rango resta 3. Le leggi di Kirchhoff producono sempre equazioni dipendenti, e il rango conta quante di esse portano informazione.

## Il traffico in una rete di strade

La @fig:traffic-network mostra quattro strade a senso unico attorno a un isolato, con incroci $A$, $B$, $C$, $D$. I numeri sono conteggi di auto all'ora che entrano nell'isolato o ne escono, misurati ai suoi bordi. I flussi $x_1, x_2, x_3, x_4$ all'interno dell'isolato non sono stati misurati. In ogni incrocio le auto che arrivano devono uscire, quindi ogni incrocio dà un'equazione:

$$ \begin{aligned} A&: & 500 + x_4 &= 300 + x_1 \\ B&: & 200 + x_1 &= 600 + x_2 \\ C&: & 400 + x_2 &= 300 + x_3 \\ D&: & 300 + x_3 &= 200 + x_4 \end{aligned} $$

::: figure fig:traffic-network {fig=a1-traffic-network width=0.55}
Quattro strade a senso unico attorno a un isolato. I numeri all'esterno sono conteggi misurati di auto all'ora; i flussi da $x_1$ a $x_4$ all'interno dell'isolato sono le incognite. In ogni incrocio entrano tante auto quante ne escono.
:::

Portando le incognite a sinistra si ottiene $x_1 - x_4 = 200$, $x_1 - x_2 = 400$, $-x_2 + x_3 = 100$ e $-x_3 + x_4 = 100$. La riduzione per righe applica $R_2 \to R_2 - R_1$, $R_2 \to -R_2$, $R_3 \to R_3 + R_2$ e $R_4 \to R_4 + R_3$:

$$ \left[\begin{array}{rrrr|r} 1 & 0 & 0 & -1 & 200 \\ 1 & -1 & 0 & 0 & 400 \\ 0 & -1 & 1 & 0 & 100 \\ 0 & 0 & -1 & 1 & 100 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 0 & 0 & -1 & 200 \\ 0 & 1 & 0 & -1 & -200 \\ 0 & 0 & 1 & -1 & -100 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$

Il rango è 3 e $x_4$ è libera. Con $x_4 = t$ la soluzione generale è

$$ \mathbf{x} = \begin{bmatrix} 200 \\ -200 \\ -100 \\ 0 \end{bmatrix} + t \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \end{bmatrix}. $$

La soluzione speciale $(1, 1, 1, 1)$ è un flusso di auto che gira all'infinito attorno all'isolato. Aggiungerla a un flusso non cambia il bilancio di nessun incrocio, quindi i conteggi ai bordi non possono rilevarlo, e le quattro equazioni non possono determinare i flussi. Anche la riga nulla ha un significato: le quattro equazioni sommate danno $0 = 0$, perché le auto che entrano nell'isolato sono 1400 all'ora, come quelle che escono. Se i conteggi ai bordi non fossero in equilibrio, l'ultima riga sarebbe $(0, 0, 0, 0 \mid c)$ con $c \ne 0$ e il sistema sarebbe incompatibile, segno di un errore di conteggio.

Le strade sono a senso unico, quindi i flussi non possono essere negativi. Il secondo elemento $t - 200$ impone $t \ge 200$: almeno 200 auto all'ora devono usare la strada da $D$ ad $A$, qualunque cosa decidano i conducenti. L'algebra lineare dà la soluzione generale, e le condizioni del problema scelgono la parte che ha senso. Risolvere sistemi con disuguaglianze di questo tipo è l'oggetto della programmazione lineare, nel volume C4 Ottimizzazione.

## Bilanciamento di un'equazione chimica

Il propano brucia in ossigeno producendo anidride carbonica e acqua. Un'equazione bilanciata ha lo stesso numero di atomi di ciascun elemento da entrambe le parti:

$$ x_1\,\mathrm{C_3H_8} + x_2\,\mathrm{O_2} \longrightarrow x_3\,\mathrm{CO_2} + x_4\,\mathrm{H_2O}. $$

Si conta ogni elemento. Carbonio: $3x_1 = x_3$. Idrogeno: $8x_1 = 2x_4$. Ossigeno: $2x_2 = 2x_3 + x_4$. Questo è un sistema omogeneo di tre equazioni in quattro incognite,

$$ \begin{bmatrix} 3 & 0 & -1 & 0 \\ 8 & 0 & 0 & -2 \\ 0 & 2 & -2 & -1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = \mathbf{0}, $$

e il @cor:more-unknowns promette una soluzione diversa da $\mathbf{0}$ prima ancora di fare qualsiasi calcolo. Per trovarla, si applica $R_2 \to 3R_2 - 8R_1$, che dà $(0, 0, 8, -6)$, e si scambiano le righe 2 e 3:

$$ \begin{bmatrix} 3 & 0 & -1 & 0 \\ 0 & 2 & -2 & -1 \\ 0 & 0 & 8 & -6 \end{bmatrix}. $$

Questa è una forma a scala con pivot nelle colonne 1, 2, 3, quindi $x_4$ è libera. Poniamo $x_4 = t$. Allora $8x_3 = 6t$, $2x_2 = 2x_3 + t$ e $3x_1 = x_3$ danno $x_3 = \frac{3}{4}t$, $x_2 = \frac{5}{4}t$ e $x_1 = \frac{1}{4}t$. I chimici vogliono i numeri interi più piccoli, quindi $t = 4$:

$$ \mathrm{C_3H_8} + 5\,\mathrm{O_2} \longrightarrow 3\,\mathrm{CO_2} + 4\,\mathrm{H_2O}. $$

Si controllano gli atomi: 3 carboni, 8 idrogeni e 10 ossigeni da ciascuna parte. Ogni forma bilanciata dell'equazione è un multiplo di questa, perché il rango è 3 e c'è una sola soluzione speciale. Una reazione la cui matrice avesse due variabili libere sarebbe formata da due reazioni mescolate, e il suo bilanciamento non sarebbe determinato dagli atomi.

Il test del pacchetto Go verifica le forme ridotte di tutti e tre i sistemi di questa sezione, in aritmetica esatta e in virgola mobile.

::: pitfall pit:sign-convention
Il verso di ogni freccia in un circuito o in una rete è una scelta fatta prima di risolvere, e le equazioni devono rispettarla. Una corrente che risulta negativa non è un errore: scorre nel verso opposto. Cambiare una freccia a metà del lavoro, in un'equazione ma non nelle altre, è un errore.
:::

::: pitfall pit:negative-balance
Una soluzione del sistema di bilanciamento può avere elementi negativi se $t$ è negativo, e un numero negativo di molecole non ha senso. Scegli $t$ in modo che tutti gli elementi siano numeri interi positivi. Se nessuna scelta di $t$ lo consente, la reazione così com'è scritta non può avvenire.
:::

::: check chk:networks
1. Quale equazione dà la maglia esterna della @fig:circuit, e perché non cambia la soluzione?
2. La strada da $D$ ad $A$ nella @fig:traffic-network è chiusa, quindi $x_4 = 0$. I conteggi misurati possono ancora essere corretti?
3. Bilancia $x_1\,\mathrm{H_2} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{H_2O}$.
4. Una reazione coinvolge 5 sostanze formate da 3 elementi. Perché il suo sistema di bilanciamento ha una soluzione non nulla?
:::
