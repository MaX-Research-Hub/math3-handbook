---
title: I triangoli secondo gli angoli
source: content/S7-shapes-area-and-volume/03-family-of-shapes/03-shp-triangles-by-angles.md
source_hash: "b168afaa"
translator: agent
reviewed_by: ""
---

Nella Sezione 2 hai classificato i triangoli in base ai lati. Ora li classifichi in base agli angoli. Usa la tua squadra di carta del Capitolo 1, o un goniometro.

## Tre tipi di triangolo

Guarda l'angolo più grande di un triangolo. È lui a decidere il tipo di triangolo.

- Un **triangolo rettangolo** ha un [[right-angle|angolo retto]].
- Un **triangolo acutangolo** ha tre [[acute-angle|angoli acuti]].
- Un **triangolo ottusangolo** ha un [[obtuse-angle|angolo ottuso]].

La @fig:shp-by-angles mostra un triangolo di ogni tipo. Il quadratino segna l'angolo retto. Gli archetti segnano gli angoli acuti in (b) e l'angolo ottuso in (c).

::: figure fig:shp-by-angles {fig=s7-shp-by-angles width=0.75}
Triangoli classificati in base agli angoli: un triangolo rettangolo, un triangolo acutangolo e un triangolo ottusangolo.
:::

In un triangolo rettangolo, i due lati che formano l'angolo retto sono [[perpendicular|perpendicolari]]. Se tagli via la punta di una pagina con un taglio diritto, da un bordo all'altro, ottieni un triangolo rettangolo. Anche una squadretta è un triangolo rettangolo.

## Un solo angolo grande

Le definizioni qui sopra dicono «un angolo retto» e «un angolo ottuso». Un triangolo potrebbe avere due angoli retti, oppure un angolo retto e un angolo ottuso? Prova. Disegna un lato AB. In A e in B, disegna gli altri due lati in modo che formino angoli retti con AB. La @fig:shp-two-right (a) mostra che cosa succede.

::: figure fig:shp-two-right {fig=s7-shp-two-right width=0.65}
(a) Con angoli retti in A e in B, i due lati salgono paralleli e non si incontrano mai. (b) Con angoli ottusi in A e in B, si allontano l'uno dall'altro.
:::

I due lati sono entrambi perpendicolari ad AB, quindi sono [[parallel|paralleli]] e non si incontrano mai. Non c'è un terzo vertice, quindi non c'è un triangolo. In (b) i lati si allargano, e a maggior ragione non si incontrano.

::: proposition prop:shp-one-large (Al più un angolo grande)
Un triangolo ha al massimo un angolo che è un angolo retto o un angolo ottuso. Gli altri due angoli sono acuti.
:::

::: proof (Perché funziona)
Un angolo retto è $90^\circ$, e un angolo ottuso è più di $90^\circ$. Immagina che un triangolo abbia due angoli di $90^\circ$ o più. Insieme questi due angoli farebbero $90 + 90 = 180$ gradi o più. Ma i tre angoli di un triangolo fanno esattamente $180^\circ$ (@prop:prot-triangle-sum). Quindi non resterebbe nulla per il terzo angolo, e un triangolo ha tre angoli. Quindi al massimo un angolo è $90^\circ$ o più, e gli altri due sono minori di $90^\circ$: sono acuti.
:::

Quindi ogni triangolo ha almeno due angoli acuti. Per classificare un triangolo in base agli angoli, basta guardare il suo angolo più grande. Se è acuto, tutti e tre gli angoli sono acuti.

::: example ex:shp-third-angle (Trova il tipo da due angoli)
Un triangolo ha angoli di $50^\circ$ e $60^\circ$. Il terzo angolo è $180 - 50 - 60 = 70$ gradi. L'angolo più grande è $70^\circ$, quindi il triangolo è acutangolo. Un triangolo con angoli di $35^\circ$ e $55^\circ$ ha un terzo angolo di $180 - 35 - 55 = 90$ gradi, quindi è un triangolo rettangolo. Un triangolo con angoli di $20^\circ$ e $40^\circ$ ha un terzo angolo di $120^\circ$, quindi è ottusangolo.
:::

## Classificare in due modi insieme

Ogni triangolo ha un tipo in base ai lati e un tipo in base agli angoli. Possiamo mettere insieme i due in una tabella con tre righe e tre colonne, come nella @fig:shp-sort-table.

::: figure fig:shp-sort-table {fig=s7-shp-sort-table width=0.7}
Triangoli classificati in base ai lati (le righe) e in base agli angoli (le colonne). Due caselle restano vuote.
:::

Sette delle nove caselle contengono un triangolo. Le due caselle con una croce restano vuote. Ogni angolo di un triangolo equilatero è $60^\circ$ (@prop:shp-equi-angles), quindi un triangolo equilatero è sempre acutangolo. Non è mai un triangolo rettangolo e mai un triangolo ottusangolo.

::: example ex:shp-set-squares (Due squadrette)
In un astuccio da disegno ci sono spesso due squadrette. Entrambe sono triangoli rettangoli. Nella prima, i due lati che formano l'angolo retto sono uguali. Quindi è un triangolo rettangolo isoscele. I suoi due angoli alla base sono uguali per la @prop:shp-iso-base, e insieme fanno $90^\circ$, quindi ciascuno è $45^\circ$. La seconda squadretta ha angoli di $30^\circ$, $60^\circ$ e $90^\circ$. I suoi tre angoli sono diversi. Se due suoi lati fossero uguali, due dei suoi angoli sarebbero uguali per la @prop:shp-iso-base. Quindi non ci sono lati uguali: è un triangolo rettangolo scaleno.
:::

::: check chk:shp-angles
1. Un triangolo ha angoli di $45^\circ$ e $45^\circ$. Trova il terzo angolo. Classifica il triangolo in base agli angoli e in base ai lati.
2. Un triangolo può avere angoli di $100^\circ$ e $85^\circ$? Spiega perché.
3. Un triangolo isoscele può essere ottusangolo? Disegnane uno, oppure spiega perché no.
:::
