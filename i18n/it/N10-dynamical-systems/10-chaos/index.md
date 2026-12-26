---
title: Caos, entropia topologica ed esponenti di Ljapunov
source: content/N10-dynamical-systems/10-chaos/index.md
source_hash: "bbbebc9c"
translator: agent
reviewed_by: ""
---

Lorenz studiava un modello di convezione su un piccolo calcolatore, e lo fece ripartire da numeri stampati con tre cifre. I nuovi risultati seguirono i vecchi per un po', e poi presero la loro strada. La @fig:chao-opening ripete l'esperimento con il sistema di Lorenz (@eq:dep-lorenz). Due soluzioni partono alla distanza $10^{-8}$. Restano insieme fino a $t = 20$, e dopo $t = 33$ oscillano ognuna per conto suo. Eppure restano tutte e due nello stesso insieme limitato, e oscillano tra gli stessi due livelli nello stesso modo irregolare.

::: figure fig:chao-opening {fig=n10-chao-opening panels=1 width=1.0}
La coordinata $x(t)$ di due soluzioni del sistema di Lorenz con $\sigma = 10$, $\rho = 28$ e $\beta = \frac83$, da $(1, 1, 1)$ (linea continua) e da $(1 + 10^{-8}, 1, 1)$ (tratteggiata), per $0 \le t \le 40$, con il metodo di Runge-Kutta con passo $0.005$. Fino a $t = 20$ differiscono meno di $10^{-4}$. La retta verticale indica $t = 32.5$, dove differiscono per la prima volta più di $1$.
:::

Questo capitolo trasforma quell'osservazione in matematica. Nei Capitoli 7 e 8 abbiamo incontrato applicazioni con punti periodici di ogni periodo, orbite dense e orbite che si separano. Qui queste proprietà diventano una definizione di caos, e due numeri misurano quanto è caotica un'applicazione. Il numero di orbite di $n$ passi che si possono distinguere a una risoluzione fissata cresce come $e^{nh}$, e $h$ è l'entropia topologica. L'esponente di Ljapunov misura quanto rapidamente si separano orbite vicine, ed è il tasso nella @fig:chao-opening. Valgono tutti e due $\log 2$ per l'applicazione a tenda, e in questo capitolo li calcoliamo per la famiglia logistica. Il capitolo si occupa poi degli insiemi su cui vivono le orbite caotiche: insiemi attrattivi, gli attrattori di Lorenz e di Hénon, e le loro dimensioni frazionarie. Il lemma di shadowing risponde a un dubbio che nasce dalla figura iniziale. Se ogni errore cresce, perché fidarsi di un'orbita calcolata?

## Obiettivi

Dopo questo capitolo potrai:

- dire la definizione di caos di Devaney, dimostrare che la transitività e i punti periodici densi danno la dipendenza sensibile, e verificare la definizione per lo shift, l'applicazione a tenda e l'applicazione del gatto;
- definire l'entropia topologica con insiemi separati e insiemi ricoprenti, dimostrare che la coniugazione la conserva, e calcolarla per rotazioni e sottoshift di tipo finito;
- contare i tratti delle iterate di un'applicazione di un intervallo, e ricavarne una stima dell'entropia;
- definire e calcolare gli esponenti di Ljapunov di applicazioni e flussi, con prodotti di matrici e passi QR;
- trovare insiemi attrattivi con le regioni intrappolanti, e descrivere gli attrattori di Lorenz e di Hénon;
- dimostrare il lemma di shadowing per l'applicazione del gatto, e dire che cosa significa per le orbite calcolate;
- calcolare la dimensione di box-counting e la dimensione di Kaplan e Yorke.

## Prerequisiti

Dal Capitolo 1 ti servono la coniugazione e la semiconiugazione (@def:orb-conjugacy, @thm:orb-conjugacy-keeps), l'applicazione di raddoppio e l'applicazione a tenda con la coniugazione tra quest'ultima e l'applicazione logistica (@prop:orb-tent-logistic), le rotazioni (@thm:orb-irrational-rotation) e la derivata lungo un ciclo (@prop:orb-cycle-derivative). Dal Capitolo 4 servono l'applicazione del gatto e la sua espansività (@def:sst-cat-map, @prop:sst-expansive). Il Capitolo 7 dà la famiglia logistica e il kneading (@def:logi-logistic-map, @def:logi-kneading), e il Capitolo 8 dà lo shift e i sottoshift di tipo finito (@thm:symb-shift, @thm:symb-growth). Da N4 servono la dipendenza sensibile dalle condizioni iniziali (@def:dep-sensitive), il sistema di Lorenz (@prop:dep-lorenz-bounded) e le regioni intrappolanti (@def:pbt-trapping), e da N3 l'insieme di Cantor (@def:cpt-cantor-set) e i sistemi di funzioni iterate (@thm:cmap-hutchinson).
