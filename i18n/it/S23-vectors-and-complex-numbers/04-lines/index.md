---
title: Rette in forma vettoriale
source: content/S23-vectors-and-complex-numbers/04-lines/index.md
source_hash: "4c2cdd2a"
translator: agent
reviewed_by: ""
---

Una stazione radar osserva una nave. Ogni 10 minuti segna la posizione della nave su una griglia, con un passo della griglia pari a 1 km. La @fig:line-opening mostra i punti dalle 12:00 alle 12:40. Ogni punto è 2 km a est e 1 km a nord rispetto al punto precedente. Quindi ogni 10 minuti la nave fa lo stesso spostamento, il vettore $\mathbf{d}$ con componenti 2 e 1. Un faro sorge in $L$, su uno scoglio. La nave passerà vicino allo scoglio? Quando sarà nel punto più vicino, e a che distanza?

::: figure fig:line-opening {fig=s23-line-opening width=0.7}
La posizione della nave ogni 10 minuti. Ogni punto è il punto precedente più lo stesso vettore $\mathbf{d}$, quindi i punti stanno su una retta. Il faro $L$ è vicino alla retta.
:::

I segni stanno su una retta, e un segno insieme al vettore $\mathbf{d}$ individua quella retta. Parti dal segno delle 12:00 e aggiungi $t$ volte $\mathbf{d}$. Per $t = 1, 2, 3$ ottieni i segni successivi, e per tutti i numeri reali $t$ ottieni l'intera retta. Questa è la forma vettoriale di una retta. Descrive una retta con un punto e una direzione, e insieme ti dice dove si trova la nave in ogni istante.

In questo capitolo scriviamo le rette in questa forma e in una seconda forma, con un vettore perpendicolare alla retta. Con le due forme troviamo il punto d'incontro di due rette, l'angolo tra loro e la distanza da un punto a una retta. Nella @sec:distance rispondiamo alle domande sulla nave.

## Obiettivi

Dopo questo capitolo saprai:

1. scrivere un'equazione vettoriale e le equazioni parametriche di una retta per un punto con una data direzione, o per due punti;
2. passare da una retta in forma vettoriale a un'equazione $n_1 x + n_2 y = c$ con un vettore normale, e viceversa;
3. trovare l'angolo tra due rette e stabilire se due rette sono parallele o perpendicolari;
4. trovare il punto d'incontro di due rette, o dimostrare che non si incontrano;
5. trovare il punto di una retta più vicino a un dato punto, e la distanza da un punto a una retta.

## Che cosa ti serve

Dal Capitolo 1 servono le somme e i multipli di vettori e il criterio per punti allineati. Dal Capitolo 2 servono le componenti e i vettori posizione. Dal Capitolo 3 servono il prodotto scalare, il criterio per vettori perpendicolari e l'angolo tra due vettori. Serve inoltre l'equazione $y = mx + k$ di una retta dai volumi di algebra.

::: note {for=teachers}
Gli studenti conoscono le rette come grafici $y = mx + k$. Questo capitolo ne dà altre due descrizioni: mediante un punto e un vettore direzione, e mediante un punto e un vettore normale. La forma vettoriale comprende anche le rette verticali ed è la forma che si estende allo spazio nel Capitolo 5. L'errore più comune è leggere i coefficienti di $3x + 4y = 12$ come una direzione invece che come un vettore normale (@pit:line-normal-not-direction). Un secondo errore comune è usare la stessa lettera per i parametri di due rette diverse (@pit:line-same-parameter). La nave della pagina iniziale ritorna in ogni sezione; una classe può seguirne il moto su carta quadrettata. Le Sezioni 1 e 2 occupano ciascuna una lezione. La Sezione 4 dimostra la formula della distanza; merita una lezione a sé, perché il Capitolo 5 riprende la dimostrazione nello spazio.
:::
