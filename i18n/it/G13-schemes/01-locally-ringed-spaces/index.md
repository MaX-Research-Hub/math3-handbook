---
title: Fasci e spazi localmente anellati
source: content/G13-schemes/01-locally-ringed-spaces/index.md
source_hash: "7d9fb339"
translator: agent
reviewed_by: ""
---

La retta $y = 0$ tocca la parabola $y = x^2$ nell'origine, mentre la retta $y = 1$ la interseca in due punti. Abbassa la seconda retta fino a farla coincidere con la prima. I due punti si avvicinano e alla fine c'è un solo punto comune. Questo punto da solo non ti dice che la retta è tangente. Lo dicono le equazioni: danno l'anello $k[x]/(x^2)$ per la prima retta e $k \times k$ per la seconda, se $1 + 1 \ne 0$ nel campo $k$. Entrambi gli anelli hanno dimensione $2$ su $k$ (@fig:lrs-opening).

::: figure fig:lrs-opening {fig=g13-lrs-opening width=0.95}
La parabola $y = x^2$ con le rette $y = 0$ e $y = 1$, su un campo $k$ in cui $1 + 1 \ne 0$. A sinistra: un punto di contatto e due punti di intersezione. A destra: l'anello $k[x]$ della parabola e due suoi quozienti, con una base di ciascuno su $k$.
:::

Vogliamo quindi uno spazio con un solo punto il cui anello delle funzioni sia $k[x]/(x^2)$. La funzione $x$ su di esso ha valore $0$ nell'unico punto, eppure non è la funzione $0$. Che cos'è uno spazio con funzioni, quando una funzione non è determinata dai suoi valori?

Questo capitolo risponde in due passi. Un fascio di anelli assegna un anello a ogni aperto, e impariamo a costruire questi fasci a partire da pezzi piccoli. Poi una condizione restituisce i valori: ogni spiga deve avere esattamente un ideale massimale. Il risultato è uno spazio localmente anellato, e gli schemi del Capitolo 3 sono di questo tipo.

## Obiettivi

Dopo questo capitolo potrai:

- costruire un fascio a partire dai suoi valori su una base di aperti, e incollare fasci lungo un ricoprimento aperto;
- determinare spighe e supporti, e dire che cosa fanno l'immagine diretta e la controimmagine a una successione esatta;
- distinguere un morfismo di spazi localmente anellati da altri morfismi di spazi anellati, e incollare questi spazi;
- usare il valore di una funzione, l'aperto $X_f$ e le funzioni idempotenti;
- calcolare le sezioni di un fascio su uno spazio finito come nucleo di una matrice.

## Prerequisiti

Ti servono i [[sheaf|fasci]] e le [[stalk|spighe]] di F6, Capitolo 12, che la @sec:g13-recall elenca con le loro etichette, e gli [[space-with-functions|spazi con funzioni]] di G7, Sezione 12.2. Da A6 e A7 ti servono gli [[local-ring|anelli locali]], la [[ring-localization|localizzazione]] rispetto a un ideale primo e gli [[discrete-valuation-ring|anelli di valutazione discreta]]. Da G1 ti serve una [[topological-space|base di una topologia]] e gli [[top-connected-space|spazi connessi]].
