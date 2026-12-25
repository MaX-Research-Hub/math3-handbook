---
title: Incartare, dipingere e impilare
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/05-nets-wrap-and-paint.md
source_hash: "164cdcd4"
translator: agent
reviewed_by: ""
---

Prima di sommare, chiediti sempre quali facce ti servono.

## Non tutte le facce

A volte in un problema servono solo alcune facce. Una scatola senza coperchio ha cinque facce. Una stanza ha pareti, pavimento e soffitto, ma noi non dipingiamo il pavimento.

::: example ex:nets-no-lid (Una scatola senza coperchio)
Una scatola senza coperchio è lunga 20 cm, larga 10 cm e alta 5 cm. Il fondo è $20 \times 10 = 200\ \text{cm}^2$. Davanti e dietro sono $2 \times 20 \times 5 = 200\ \text{cm}^2$. I due fianchi corti sono $2 \times 10 \times 5 = 100\ \text{cm}^2$. Il cartoncino per la scatola è $200 + 200 + 100 = 500\ \text{cm}^2$.
:::

Anche una stanza è una scatola. La @fig:nets-room mostra lo sviluppo di una stanza.

::: figure fig:nets-room {fig=s7-nets-room width=0.55}
Lo sviluppo di una stanza lunga 5 m, larga 4 m e alta 2.5 m. Il pavimento è in mezzo, con le quattro pareti intorno. Il soffitto è attaccato alla parete di fondo. Una parete ha una porta alta 2 m e larga 1 m, e un'altra ha una finestra larga 1.5 m e alta 1 m.
:::

::: example ex:nets-room (Dipingere una stanza)
Ben vuole dipingere le quattro pareti e il soffitto della stanza nella @fig:nets-room, ma non la porta, la finestra né il pavimento. Le pareti lunghe sono $5 \times 2.5 = 12.5\ \text{m}^2$ ciascuna, e le pareti corte sono $4 \times 2.5 = 10\ \text{m}^2$ ciascuna. Le quattro pareti insieme sono $2 \times 12.5 + 2 \times 10 = 45\ \text{m}^2$. Il soffitto è $5 \times 4 = 20\ \text{m}^2$. Togli la porta, $2 \times 1 = 2\ \text{m}^2$, e la finestra, $1.5 \times 1 = 1.5\ \text{m}^2$. Ben dipinge $45 + 20 - 2 - 1.5 = 61.5\ \text{m}^2$. Una latta di vernice copre $10\ \text{m}^2$, quindi 6 latte non bastano. Gliene servono 7.
:::

## Incartare un regalo

La carta per un regalo deve coprire tutte le facce, e ne serve un po' di più perché i bordi si sovrappongano. Prima trova l'area della superficie. Con meno carta di così non ce la fai.

::: example ex:nets-present (Un regalo)
Un regalo è una scatola lunga 30 cm, larga 20 cm e alta 10 cm. Per la @prop:nets-box-surface, la sua area della superficie è $2 \times (600 + 300 + 200) = 2 \times 1100 = 2200\ \text{cm}^2$. Un foglio di carta di 50 cm per 40 cm ha un'area di $2000\ \text{cm}^2$. È minore dell'area della superficie, quindi il foglio non può coprire la scatola.
:::

## Dodici cubi in scatole diverse

Kim ha 12 cubi con spigoli di 1 cm. Costruisce quattro scatole diverse usando ogni volta tutti e 12 i cubi, come nella @fig:nets-twelve. Ogni scatola ha lo stesso volume, 12 cubi. Hanno anche la stessa area della superficie?

::: figure fig:nets-twelve {fig=s7-nets-twelve width=1}
Quattro scatole, ognuna formata da 12 cubi con spigoli di 1 cm. (a) 12 per 1 per 1. (b) 6 per 2 per 1. (c) 4 per 3 per 1. (d) 3 per 2 per 2.
:::

::: example ex:nets-twelve (Confronta le scatole)
Usa la @prop:nets-box-surface per ogni scatola.

- (a) $2 \times (12 + 12 + 1) = 50\ \text{cm}^2$.
- (b) $2 \times (12 + 6 + 2) = 40\ \text{cm}^2$.
- (c) $2 \times (12 + 4 + 3) = 38\ \text{cm}^2$.
- (d) $2 \times (6 + 6 + 4) = 32\ \text{cm}^2$.

Le scatole hanno tutte lo stesso volume, ma l'area della superficie è diversa. È più grande per la scatola lunga e sottile, e più piccola per la scatola che somiglia di più a un cubo.
:::

## Incolla i cubi

Incolla due cubi faccia contro faccia. Ogni cubo ha 6 facce, in tutto 12. Ma le due facce che si toccano ora sono dentro, quindi il nuovo solido ha $12 - 2 = 10$ facce all'esterno.

::: proposition prop:nets-tower (Una fila di cubi)
Una fila di $n$ cubi, incollati faccia contro faccia, ha $4 \times n + 2$ quadrati all'esterno.
:::

::: proof (Perché funziona)
Gli $n$ cubi hanno $6 \times n$ quadrati. In una fila di $n$ cubi ci sono $n - 1$ punti dove due cubi si toccano, e ogni punto nasconde 2 quadrati. Quindi all'esterno ci sono $6 \times n - 2 \times (n - 1) = 6 \times n - 2 \times n + 2 = 4 \times n + 2$ quadrati.
:::

Per 12 cubi in fila dà $4 \times 12 + 2 = 50$, lo stesso risultato della scatola (a) della @fig:nets-twelve.

## Il cubo dipinto

Costruisci un cubo grande con 27 cubetti piccoli, 3 lungo ogni spigolo, come nella @fig:nets-cube-grid. Dipingi l'esterno del cubo grande. Poi smontalo. Quanti cubetti piccoli hanno la vernice su 3 facce, su 2 facce, su 1 faccia, o su nessuna faccia?

::: example ex:nets-painted (Conta le facce dipinte)
Un cubetto piccolo in un vertice del cubo grande ha la vernice su 3 facce. Ci sono 8 vertici, quindi 8 cubetti. Un cubetto piccolo in mezzo a uno spigolo ha la vernice su 2 facce. Ci sono 12 spigoli, quindi 12 cubetti. Un cubetto piccolo in mezzo a una faccia ha la vernice su 1 faccia. Ci sono 6 facce, quindi 6 cubetti. Un cubetto è al centro, senza vernice. Controllo: $8 + 12 + 6 + 1 = 27$. Le facce dipinte sono $8 \times 3 + 12 \times 2 + 6 \times 1 = 54$, cioè l'area della superficie del cubo grande in quadratini.
:::

::: check chk:nets-wrap
1. Una scatola senza coperchio è lunga 10 cm, larga 10 cm e alta 6 cm. Quanto cartoncino serve?
2. Trova l'area della superficie di una fila di 5 cubi con spigoli di 1 cm.
3. Kim ha 8 cubi con spigoli di 1 cm. Quale scatola fatta con tutti e 8 i cubi ha la superficie con l'area più piccola? Trovala.
:::
