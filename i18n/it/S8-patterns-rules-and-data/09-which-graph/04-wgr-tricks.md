---
title: Grafici che ingannano l'occhio
source: content/S8-patterns-rules-and-data/09-which-graph/04-wgr-tricks.md
source_hash: "a25ffcdc"
translator: agent
reviewed_by: ""
---

Un grafico può avere i numeri giusti e ingannare lo stesso l'occhio. Kim, Ben e Mai si candidano a rappresentante di classe. Kim prende 48 voti, Ben 50 e Mai 52. Mai disegna i due grafici a barre della @fig:wgr-cut.

::: figure fig:wgr-cut {fig=s8-wgr-cut width=1}
Gli stessi voti, 48, 50 e 52, in due grafici a barre. (a) La scala parte da 0. (b) La scala parte da 46, quindi la barra di Mai sembra alta 3 volte quella di Kim.
:::

Nel grafico (b) la barra di Kim è alta 2 tacche e quella di Mai è alta 6 tacche. La barra di Mai sembra alta 3 volte quella di Kim, come se avesse vinto con un grande vantaggio. In realtà 52 voti sono solo 4 in più di 48. Il grafico (a) racconta la storia vera: i tre risultati sono vicini.

::: proposition prop:wgr-zero (Le barre si confrontano da zero)
In un grafico a barre la cui scala parte da 0 e ha passi uguali, una barra lunga il doppio mostra una quantità doppia.
:::

::: proof (Perché funziona)
Con passi uguali a partire da 0, ogni unità di quantità aggiunge la stessa lunghezza alla barra. Quindi la lunghezza di una barra è la quantità moltiplicata per la lunghezza di un'unità. Una quantità doppia dà una lunghezza doppia. Quando la scala parte da 46, le prime 46 unità sono tagliate via da ogni barra, e le lunghezze non seguono più le quantità.
:::

Un grafico a linee è diverso. In un grafico a linee si guardano le salite e le discese, quindi la sua scala può partire vicino ai valori, come hai visto nella @sec:lgraph-scale. Il segno a zigzag in fondo alla scala avvisa chi legge che una parte è stata tagliata. In un grafico a barre invece si confrontano le lunghezze, quindi fai partire la scala da 0.

Il secondo trucco usa i disegni. La classe di Ben raccoglie 10 kg di carta, e quella di Mai ne raccoglie 20. Nella @fig:wgr-picture (a), la scatola di Mai è alta il doppio della scatola di Ben, e anche larga il doppio.

::: figure fig:wgr-picture {fig=s8-wgr-picture width=1}
La classe di Ben raccoglie 10 kg di carta e la classe di Mai ne raccoglie 20. (a) La scatola di Mai è alta e larga il doppio, quindi sembra 4 volte più grande. (b) Un grafico onesto: una scatola per ogni 10 kg.
:::

L'area di un rettangolo è il lato lungo per il lato corto (@sec:arect-length-times-width). Alto il doppio e largo il doppio fa un'area $2 \times 2 = 4$ volte più grande. Quindi l'occhio vede 4 volte più carta, non il doppio. Il grafico (b) è onesto: ogni scatola vale 10 kg e Mai ha 2 scatole.

::: pitfall pit:wgr-steps (Una scala con passi diversi)
Guarda i numeri su una scala prima di guardare le barre. In alcuni grafici i numeri vanno 0, 5, 10, 50, 100 alla stessa distanza l'uno dall'altro. Allora le barre non seguono le quantità. Incontrerai questo trucco nel gioco della @sec:wgr-story.
:::

::: check chk:wgr-tricks
1. Un grafico a barre delle vendite di due negozi ha la scala che parte da 90. Il negozio A ha venduto 95 giocattoli e il negozio B 100. Di quante volte sembra più alta la barra di B? Quanti giocattoli in più ha venduto B?
2. Un cartello mostra una moneta per 1 bambino e una moneta 3 volte più larga e 3 volte più alta per 3 bambini. Di quante volte sembra più grande la moneta grande?
3. Perché un grafico a linee delle temperature può far partire la scala da 30?
:::
