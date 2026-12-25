---
title: Coppie di angoli
source: content/S12-geometry-and-transformations/01-angles-and-parallels/01-apl-angle-pairs.md
source_hash: "f15664a4"
translator: agent
reviewed_by: ""
---

Un angolo ha un vertice e due lati. Quando il vertice è $B$ e i lati passano per i punti $A$ e $C$, scriviamo $\angle ABC$ per l'angolo. La lettera del vertice sta sempre in mezzo. Quindi $\angle ABC$ e $\angle CBA$ sono lo stesso angolo, mentre $\angle BAC$ ha il vertice in $A$. Scriviamo $\angle ABC$ anche per l'ampiezza dell'angolo, come in $\angle ABC = 65^\circ$. Una lettera minuscola dentro un angolo, come $x$, indica l'ampiezza dell'angolo in gradi.

## Due fatti di S7

In S7 hai misurato gli angoli e hai scoperto due fatti. Li usiamo in ogni sezione.

- Gli angoli su una retta in un punto hanno per somma $180^\circ$ (@prop:prot-on-a-line).
- Gli angoli attorno a un punto hanno per somma $360^\circ$ (@prop:prot-around-point).

Un angolo piatto è un mezzo giro, e un giro completo è due mezzi giri.

## Angoli supplementari e complementari

Due angoli che insieme formano un angolo piatto hanno un nome. Gli angoli possono condividere un lato, oppure possono essere in posizioni diverse.

::: definition def:apl-supplementary (Angoli supplementari)
Due angoli sono **supplementari** se le loro misure hanno per somma $180^\circ$. Ognuno di essi è il supplementare dell'altro.
:::

::: definition def:apl-complementary (Angoli complementari)
Due angoli sono **complementari** se le loro misure hanno per somma $90^\circ$. Ognuno di essi è il complementare dell'altro.
:::

La @fig:apl-pairs mostra tre coppie. In (a) i due angoli condividono un lato e gli altri lati formano una retta, quindi sono supplementari per il primo fatto di S7. In (b) gli angoli di $120^\circ$ e $60^\circ$ sono in posizioni diverse, ma sono comunque supplementari, perché $120 + 60 = 180$. In (c) una semiretta divide un angolo retto in $35^\circ$ e $55^\circ$, due angoli complementari.

::: figure fig:apl-pairs {fig=s12-apl-pairs width=0.95}
(a) Due angoli su una retta: $50^\circ$ e $130^\circ$ sono supplementari. (b) Angoli supplementari in posizioni diverse. (c) $35^\circ$ e $55^\circ$ formano un angolo retto, quindi sono complementari.
:::

Per trovare un supplementare, sottrai l'angolo da $180^\circ$. Il supplementare di $70^\circ$ è $180^\circ - 70^\circ = 110^\circ$. Per trovare un complementare, sottrai l'angolo da $90^\circ$. Il complementare di $70^\circ$ è $20^\circ$.

::: pitfall pit:apl-no-complement (Non ogni angolo ha un complementare)
Il complementare di $120^\circ$ sarebbe $90^\circ - 120^\circ = -30^\circ$. Un angolo non ha ampiezza negativa, quindi un angolo di $120^\circ$ non ha complementare. Solo un angolo minore di $90^\circ$ ha un complementare. Allo stesso modo, solo un angolo minore di $180^\circ$ ha un supplementare.
:::

## Angoli incogniti ed equazioni

Quando un angolo è incognito, chiama la sua ampiezza $x$. Un fatto sugli angoli dà allora un'equazione, che risolvi con le mosse di S11. Alla fine, sostituisci la risposta nella figura e verifica il fatto.

::: example ex:apl-on-a-line (Un angolo incognito su una retta)
Una semiretta esce da un punto di una retta e forma gli angoli $(2x + 30)^\circ$ e $x^\circ$. Trova entrambi gli angoli.

I due angoli stanno su una retta, quindi sono supplementari:
$$(2x + 30) + x = 180.$$
Allora $3x + 30 = 180$. Sottrai $30$ da entrambi i membri: $3x = 150$. Moltiplica entrambi i membri per $\frac{1}{3}$: $x = 50$. Gli angoli sono $2 \cdot 50 + 30 = 130$ gradi e $50$ gradi. Verifica: $130 + 50 = 180$.
:::

::: example ex:apl-round-point (Angoli incogniti attorno a un punto)
Quattro semirette che escono da un punto formano gli angoli $x^\circ$, $(x + 20)^\circ$, $2x^\circ$ e $100^\circ$. Trova $x$.

I quattro angoli compiono un giro completo attorno al punto, quindi hanno per somma $360^\circ$:
$$x + (x + 20) + 2x + 100 = 360.$$
Riduci i termini simili: $4x + 120 = 360$. Allora $4x = 240$ e $x = 60$. I quattro angoli sono $60^\circ$, $80^\circ$, $120^\circ$ e $100^\circ$. Verifica: $60 + 80 + 120 + 100 = 360$.
:::

L'equazione in ogni esempio deriva da un fatto, non dall'aspetto della figura.

::: check chk:apl-pairs
1. Trova il supplementare e il complementare di $34^\circ$.
2. Gli angoli $95^\circ$ e $85^\circ$ sono supplementari? Devono per forza condividere un lato?
3. Due angoli su una retta sono $x^\circ$ e $(3x - 20)^\circ$. Trova entrambi gli angoli.
4. Un angolo è $30^\circ$ più grande del suo supplementare. Trova l'angolo.
:::
