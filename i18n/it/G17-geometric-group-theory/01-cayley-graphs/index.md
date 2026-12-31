---
title: "Grafi di Cayley e metrica delle parole"
source: content/G17-geometric-group-theory/01-cayley-graphs/index.md
source_hash: "cb3e8d3c"
translator: agent
reviewed_by: ""
---

Puoi camminare sugli interi con passi di ampiezza $1$, oppure con passi di ampiezza $2$ e $3$. Da vicino, i due grafi di questi cammini sembrano diversi: il primo è una retta, il secondo è una striscia di lati incrociati (@fig:wmet-opening). Da lontano, tutti e due sembrano un'unica lunga retta. In questo capitolo assegniamo a ogni gruppo finitamente generato una distanza e ci chiediamo quali proprietà del gruppo si possono leggere da questa distanza.

::: figure fig:wmet-opening {fig=g17-wmet-opening width=1.0}
Due grafi di Cayley di $\mathbb{Z}$, da $-7$ a $7$. (a) Il generatore $1$. (b) I generatori $2$ e $3$, con lati continui per $2$ e lati tratteggiati per $3$. I numeri sotto i punti sono le distanze da $0$. Il cammino in grassetto in (b) va da $0$ a $7$ in tre passi.
:::

I grafi di Cayley di A3 e i rivestimenti di G5 diventano qui strumenti: le relazioni diventano lacci e dischi, e i sottogruppi di indice finito diventano rivestimenti finiti.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare lunghezze di parola e palle, e confrontare le metriche di due insiemi di generatori;
- riconoscere un grafo di Cayley da un gruppo che agisce su di esso;
- costruire il complesso di Cayley di una presentazione e usarlo per i sottogruppi di indice finito;
- trovare l'area di una parola e dire che cosa dice la funzione di Dehn sul problema della parola;
- calcolare nel gruppo di Heisenberg, nel gruppo del lampionaio e nel gruppo $BS(1, 2)$, e trovare sottogruppi distorti;
- dimostrare che un gruppo è residualmente finito e usarlo per risolvere il problema della parola.

## Prerequisiti

Da A3 servono le classi laterali e i grafi di Cayley (@def:cos-cayley-graph, @prop:cos-words), i gruppi liberi (@def:pres-free-group, @thm:pres-universal), le presentazioni (@def:pres-presentation, @thm:pres-dyck) e il problema della parola (@def:pres-word-problem). Da G5 servono i grafi come spazi (@def:svk-graph, @thm:svk-graph-free), i dischi incollati (@thm:svk-attach-cell) e i rivestimenti (@def:covr-covering, @prop:covr-injective, @thm:covr-orbit).

In questo volume $G$ è un gruppo, $1$ è il suo elemento neutro e $S$ è un insieme di generatori, finito se non diciamo altro. Il gruppo libero su $S$ è $F(S)$ e $F_n$ è il gruppo libero di rango $n$. Le lettere $a$ e $b$ sono i generatori di $F_2$. I gruppi agiscono a sinistra e $[x, y] = xyx^{-1}y^{-1}$.
