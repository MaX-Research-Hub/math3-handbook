---
title: "Misura e dimensione di Hausdorff"
source: content/N6-measure/13-hausdorff/index.md
source_hash: "408b9bee"
translator: agent
reviewed_by: ""
---

La misura di Lebesgue assegna all'insieme di Cantor e a una circonferenza nel piano la misura $0$. Ma questi insiemi non sono vuoti: la circonferenza ha una lunghezza, e l'insieme di Cantor ha più punti di qualunque insieme numerabile. Come si possono misurare insiemi così sottili? Si ricopre l'insieme con insiemi piccoli e si somma una potenza dei loro diametri. La @fig:haus-opening mostra come fare per una curva, per l'insieme di Cantor e per un quadrato. Ciascun insieme ha un esponente per cui le somme restano limitate e non tendono a $0$, ed è proprio questo esponente la sua dimensione.

::: figure fig:haus-opening {fig=n6-haus-opening width=0.95}
Tre insiemi ricoperti da insiemi piccoli. A sinistra: un quarto di circonferenza unitaria in $12$ dischi di diametro $2 \sin(\pi/48)$, con $\sum d_j \approx 1.570$, vicino alla lunghezza $\pi/2$. Al centro: gli stadi $C_0, \dots, C_3$ dell'insieme di Cantor e gli $8$ intervalli di $C_3$, con $\sum d_j^{\,s} = 1$ per $s = \log 2/\log 3$. A destra: il quadrato unitario in $16$ dischi di diametro $\sqrt2/4$, con $\sum d_j^{\,2} = 2$.
:::

Le somme richiedono una misura che funzioni in uno spazio metrico qualsiasi, per questo cominciamo con il criterio di Carathéodory per le misure esterne metriche (@sec:haus-metric-outer). Da qui seguono le misure di Hausdorff $\mathcal{H}^s$ (@sec:haus-measure) e con esse la dimensione di Hausdorff (@sec:haus-dimension). Per gli insiemi autosimili la dimensione è la radice di un'equazione (@sec:haus-self-similar). La dimensione di box-counting è più facile da calcolare, e un calcolatore può stimarla a partire da punti (@sec:haus-box). L'ultima sezione riguarda indietro a tutto il volume (@sec:haus-next).

## Obiettivi

Dopo questo capitolo potrai:

- definire le misure di Hausdorff e dire perché gli insiemi di Borel sono misurabili;
- confrontare $\mathcal{H}^s$ con la misura di conteggio e con la misura di Lebesgue, e dire quale costante compare;
- trovare la dimensione di Hausdorff di insiemi numerabili, insiemi aperti, curve e insiemi autosimili;
- dimostrare minorazioni con il principio della distribuzione di massa;
- calcolare la dimensione di box-counting di un insieme a partire dai suoi punti.

## Prerequisiti

Dal Capitolo 3 servono le misure esterne, il teorema di Carathéodory, l'unicità della misura di Lebesgue e la misura di Cantor $\mu_c$ (@def:omeas-outer-measure, @thm:omeas-caratheodory, @thm:omeas-translation-unique, @prop:omeas-cantor-measure). Da N3 servono gli spazi metrici, l'insieme di Cantor, i sistemi di funzioni iterate e i loro attrattori (@def:cpt-cantor-set, @def:cmap-ifs, @thm:cmap-hutchinson).
