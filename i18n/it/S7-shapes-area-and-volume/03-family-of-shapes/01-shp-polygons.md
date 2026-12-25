---
title: Poligoni
source: content/S7-shapes-area-and-volume/03-family-of-shapes/01-shp-polygons.md
source_hash: "a659e18c"
translator: agent
reviewed_by: ""
---

Un triangolo, un quadrato e l'aquilone di Lan hanno tutti i lati diritti. In questa sezione scopri che cosa hanno in comune queste figure e dai un nome a ciascuna di esse in base al numero dei suoi lati.

## Che cos'è un poligono?

Un **poligono** è una figura piana e chiusa formata da [[line-segment|segmenti]], i suoi lati. Il punto dove si incontrano due lati, cioè una punta della figura, si chiama anche qui [[vertex-of-angle|vertice]]. Una figura è un poligono quando sono vere tutte e quattro queste condizioni:

1. è piana, come un disegno su una pagina;
2. tutti i suoi lati sono diritti;
3. è chiusa: puoi percorrerla tutta e tornare al punto di partenza;
4. i suoi lati si incontrano solo alle estremità, due in ogni vertice.

Verifica le sei figure della @fig:shp-polygon-or-not con queste quattro condizioni.

::: figure fig:shp-polygon-or-not {fig=s7-shp-polygon-or-not width=0.8}
Sei figure. Quali sono poligoni?
:::

::: example ex:shp-which-polygons (Poligono o non poligono?)
Guarda la @fig:shp-polygon-or-not. La figura A ha cinque lati diritti ed è chiusa, quindi è un poligono. La figura B non è chiusa: le sue due estremità non si incontrano. La figura C sembra una freccia. Ha una rientranza, ma i suoi sette lati sono diritti, si incontrano solo alle estremità e la figura è chiusa. Quindi C è un poligono. La figura D ha un lato curvo, quindi non è un poligono. La figura E è un triangolo, quindi è un poligono. Nella figura F due lati si incrociano in mezzo, quindi F non è un poligono.
:::

## Nomi in base al numero dei lati

Diamo un nome al poligono in base al numero dei suoi lati. Un poligono con tre lati è un triangolo. Un poligono con quattro lati è un quadrilatero. La Sezione 4 parla dei quadrilateri. Un poligono con cinque lati è un **pentagono**. Un poligono con sei lati è un **esagono**. Un poligono con otto lati è un **ottagono**. La @fig:shp-polygon-names mostra un poligono per ogni tipo.

::: figure fig:shp-polygon-names {fig=s7-shp-polygon-names width=0.85}
Poligoni con 3, 4, 5, 6 e 8 lati. Un punto segna ogni vertice.
:::

I nomi vengono da parole antiche per i numeri. «Tri» significa tre, «penta» significa cinque, «esa» significa sei e «otta» significa otto.

::: proposition prop:shp-sides-corners (Lati e vertici)
Un poligono ha lo stesso numero di vertici e di lati.
:::

::: proof (Perché funziona)
Percorri il poligono e fermati a ogni vertice. Tra due vertici che vengono uno dopo l'altro cammini lungo un lato. Quando torni al punto di partenza, hai percorso ogni lato una volta e ti sei fermato a ogni vertice una volta. Quindi per ogni lato c'è un vertice, quello alla sua fine. I due numeri sono uguali.
:::

Il nome ti dice solo il numero dei lati. Un esagono può essere lungo o corto e può anche avere una rientranza.

## Poligoni regolari

Alcuni poligoni sono speciali, perché tutte le loro parti sono uguali. Un **poligono regolare** è un poligono con tutti i lati uguali e tutti gli angoli uguali. Un quadrato è un poligono regolare con quattro lati. Un triangolo con tre lati uguali è un poligono regolare con tre lati.

Per mostrare che due lati sono uguali, disegniamo sopra lo stesso numero di trattini. Per mostrare che due angoli sono uguali, disegniamo dentro lo stesso numero di archetti. La @fig:shp-regular usa questi segni.

::: figure fig:shp-regular {fig=s7-shp-regular width=0.75}
(a) Un esagono regolare. (b) Un esagono con lati uguali, ma i suoi angoli non sono tutti uguali. (c) Un rettangolo con angoli uguali, ma i suoi lati non sono tutti uguali.
:::

::: pitfall pit:shp-two-things (Un poligono regolare richiede due condizioni)
Ben guarda l'esagono nella @fig:shp-regular (b) e dice: «Tutti i suoi lati sono uguali, quindi è regolare». Ma due dei suoi angoli sono più piccoli degli altri quattro. Un poligono regolare richiede lati uguali e anche angoli uguali. Il rettangolo in (c) ha l'altro difetto: i suoi quattro angoli sono uguali, ma i suoi lati non lo sono. Nessuna delle due figure è un poligono regolare.
:::

## Gli angoli di un poligono regolare

Nel Capitolo 2 hai scoperto che gli angoli di un triangolo hanno somma $180^\circ$ (@prop:prot-triangle-sum) e gli angoli di una figura con quattro lati hanno somma $360^\circ$ (@prop:prot-four-sides). Lo stesso ragionamento funziona per qualsiasi poligono senza rientranze. Da un vertice, traccia i segmenti verso tutti i vertici che non gli sono accanto. Questi segmenti dividono il poligono in triangoli. Un poligono con 5 lati dà 3 triangoli, e un poligono con 6 lati dà 4 triangoli. Ogni volta ci sono due triangoli in meno rispetto al numero dei lati. In un poligono regolare tutti gli angoli sono uguali, quindi dividiamo la somma per il numero degli angoli.

::: example ex:shp-regular-angles (L'angolo di un pentagono regolare)
Un pentagono regolare dà 3 triangoli, quindi i suoi angoli hanno somma $3 \times 180 = 540$ gradi. Ciascuno dei suoi cinque angoli è $540 \div 5 = 108$ gradi. La tabella mostra gli altri poligoni regolari.
:::

| Poligono regolare | Lati | Triangoli | Somma degli angoli | Ciascun angolo |
|:--|--:|--:|--:|--:|
| triangolo | 3 | 1 | $180^\circ$ | $60^\circ$ |
| quadrato | 4 | 2 | $360^\circ$ | $90^\circ$ |
| pentagono | 5 | 3 | $540^\circ$ | $108^\circ$ |
| esagono | 6 | 4 | $720^\circ$ | $120^\circ$ |
| ottagono | 8 | 6 | $1080^\circ$ | $135^\circ$ |

Più lati ha un poligono regolare, più grande è ciascun angolo. Ma ogni angolo resta più piccolo di un angolo piatto di $180^\circ$.

::: check chk:shp-polygons
1. Un cerchio è un poligono? Spiega perché.
2. Un poligono ha 8 vertici. Quanti lati ha e come si chiama?
3. Una figura ha quattro lati uguali e quattro angoli retti. È un poligono regolare? Qual è il suo nome comune?
:::
