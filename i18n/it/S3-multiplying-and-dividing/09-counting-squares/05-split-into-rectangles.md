---
title: Dividere in rettangoli
source: content/S3-multiplying-and-dividing/09-counting-squares/05-split-into-rectangles.md
source_hash: "2be3bf6d"
translator: agent
reviewed_by: ""
---

La figura nella @fig:csq-split non è un rettangolo. È una L. Ma puoi tagliarla in due rettangoli con una linea. La parte in alto ha 2 righe di 3 quadratini, quindi 6 quadratini. La parte in basso ha 2 righe di 6 quadratini, quindi 12 quadratini. L'area della L è $6 + 12 = 18$ quadratini.

::: figure fig:csq-split {fig=s3-csq-split width=0.8}
Una L divisa in due rettangoli: (a) la L; (b) una parte di 6 quadratini e una parte di 12 quadratini.
:::

::: proposition prop:csq-split (Somma le parti)
Se tagli una figura in parti senza sovrapposizioni, l'area della figura è la somma delle aree delle parti.
:::

::: proof (Perché funziona)
Ogni quadratino della figura sta in una parte, e solo in una parte. Quindi quando sommi i quadratini delle parti, conti ogni quadratino della figura una volta sola.
:::

::: example ex:csq-big (Un rettangolo grande)
Un rettangolo ha 4 righe di 13 quadratini. Dividi ogni riga in 10 quadratini e 3 quadratini, come nella @sec:split-tens-and-ones. Le due parti hanno $4 \times 10 = 40$ e $4 \times 3 = 12$ quadratini. L'area è $40 + 12 = 52$ quadratini.
:::

::: pitfall pit:csq-overlap (Non contare una parte due volte)
Ben divide la L della @fig:csq-split in una parte alta di 4 righe di 3 e una parte larga di 2 righe di 6. Ottiene $12 + 12 = 24$. Ma le due parti si sovrappongono: le 2 righe di 3 in basso a sinistra stanno in tutte e due. Taglia la figura in modo che ogni quadratino stia in una sola parte.
:::

## Gioco: Riempi la griglia

Un gioco per due giocatori, con due dadi, una griglia di 10 righe di 10 quadratini e una matita per ogni giocatore. A turno, lanciate i due dadi. Un dado dà le righe e l'altro dà i quadratini in ogni riga. Disegnate quel rettangolo sulla griglia, dove i quadratini sono ancora liberi, e scriveteci dentro la sua area. Se il rettangolo non ci sta, perdete il turno. Quando nessuno può più disegnare, ognuno somma le aree dei suoi rettangoli. Vince chi ha il totale più grande. La @fig:csq-game mostra una partita dopo quattro turni.

::: figure fig:csq-game {fig=s3-csq-game width=0.6}
Riempi la griglia dopo quattro turni: Lan ha disegnato 3 per 4 e 2 per 5, e Ben ha disegnato 6 per 1 e 4 per 4.
:::

::: check chk:csq-split
1. Una figura è fatta di un rettangolo di 3 righe di 4 quadratini e un rettangolo di 2 righe di 2 quadratini. Trova la sua area.
2. Trova l'area di un rettangolo con 3 righe di 12 quadratini. Dividilo in decine e unità.
3. Nel gioco, a Ben escono 5 e 6. Che area scrive nel rettangolo?
:::
