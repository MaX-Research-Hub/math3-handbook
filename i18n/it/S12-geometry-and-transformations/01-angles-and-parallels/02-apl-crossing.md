---
title: Due rette che si incrociano
source: content/S12-geometry-and-transformations/01-angles-and-parallels/02-apl-crossing.md
source_hash: "e8a4a572"
translator: agent
reviewed_by: ""
---

Apri un paio di forbici. Le due lame si incrociano nella vite e formano quattro angoli. Quando apri di più le forbici, tutti e quattro gli angoli cambiano, ma gli angoli opposti restano uguali. In S7 hai visto questo con un goniometro. Qui lo dimostri.

## Angoli opposti al vertice

Nella @fig:apl-crossing (a), le rette $l$ e $m$ si incrociano nel punto $O$ e formano gli angoli $a$, $b$, $c$ e $d$. Gli angoli $a$ e $b$ hanno un lato in comune, e anche $b$ e $c$. Gli angoli $a$ e $c$ non hanno un lato in comune: si fronteggiano attraverso $O$.

::: figure fig:apl-crossing {fig=s12-apl-crossing width=0.85}
(a) Due rette si incrociano e formano quattro angoli. Gli angoli $a$ e $c$ sono opposti al vertice, e anche $b$ e $d$. (b) L'idea della dimostrazione: $a$ e $b$ formano un angolo piatto su $l$, e $b$ e $c$ formano un angolo piatto su $m$.
:::

::: definition def:apl-vertically-opposite (Angoli opposti al vertice)
Due rette si incrociano in un punto $O$ e formano quattro angoli in $O$. Due di questi angoli che non hanno un lato in comune sono **angoli opposti al vertice**.
:::

I lati di $c$ sono i lati di $a$, prolungati attraverso $O$. Il nome dice che i due angoli sono opposti rispetto al vertice comune. Non significa «uno in alto e uno in basso».

## Il teorema e la sua dimostrazione

::: theorem thm:apl-vertically-opposite (Gli angoli opposti al vertice sono uguali)
Quando due rette si incrociano, gli angoli opposti al vertice sono uguali.
:::

::: proof
Le rette $l$ e $m$ si incrocino in $O$ e formino gli angoli $a$, $b$, $c$ e $d$, come nella @fig:apl-crossing. Dimostriamo che $a = c$.

Gli angoli $a$ e $b$ stanno sulla retta $l$ nel punto $O$, quindi $a + b = 180^\circ$. Gli angoli $b$ e $c$ stanno sulla retta $m$ nel punto $O$, quindi $b + c = 180^\circ$. Allora
$$a = 180^\circ - b \quad \text{e} \quad c = 180^\circ - b,$$
quindi $a = c$. Gli stessi passi con $b$, $c$ e $d$ danno $b = d$.
:::

In S7 hai trovato lo stesso fatto con un goniometro (@prop:prot-opposite), con la precisione di un grado e solo per gli incroci che hai misurato. La dimostrazione mostra che gli angoli sono esattamente uguali per ogni coppia di rette che si incrociano.

::: example ex:apl-opposite-equation (Un'equazione dagli angoli opposti al vertice)
Due rette si incrociano e formano gli angoli opposti al vertice $(3x + 10)^\circ$ e $(5x - 30)^\circ$. Trova tutti e quattro gli angoli.

Gli angoli opposti al vertice sono uguali, quindi $3x + 10 = 5x - 30$. Togli $3x$ da entrambi i membri: $10 = 2x - 30$. Aggiungi $30$ a entrambi i membri: $40 = 2x$, quindi $x = 20$. I due angoli sono $3 \cdot 20 + 10 = 70$ gradi e $5 \cdot 20 - 30 = 70$ gradi. Ciascuno degli altri due angoli è il supplementare di $70^\circ$, quindi è $110^\circ$.
:::

::: pitfall pit:apl-opposite-not-next (Opposto non significa vicino)
Nella @fig:apl-crossing (a) gli angoli $a$ e $b$ hanno un lato in comune. Non sono opposti al vertice ma supplementari, quindi la loro equazione è $a + b = 180$, non $a = b$. Prima di scrivere l'equazione, chiediti: i due angoli hanno un lato in comune?
:::

## Angoli retti in un incrocio

Due rette sono perpendicolari quando si incrociano formando un angolo retto. In S7 hai visto che se un incrocio ha un angolo retto, li ha tutti e quattro retti (@prop:pla-one-right-four). Ora il teorema dà una dimostrazione breve. Nella @fig:apl-perp (a), sia $a = 90^\circ$. L'angolo $c$ è opposto al vertice di $a$, quindi $c = 90^\circ$. L'angolo $b$ è il supplementare di $a$, quindi $b = 180^\circ - 90^\circ = 90^\circ$. Allora $d = b = 90^\circ$.

::: figure fig:apl-perp {fig=s12-apl-perp width=0.85}
(a) Un angolo retto in un incrocio rende retti tutti e quattro gli angoli. (b) Nel punto $P$ di $l$, la retta $m$ è perpendicolare a $l$. La retta $n$ forma $70^\circ$ con $l$, quindi non è perpendicolare a $l$.
:::

Quante rette per un punto $P$ di una retta $l$ sono perpendicolari a $l$? Per la risposta ci serve un fatto sul goniometro visto in S7. Metti il centro di un goniometro su $P$ e la sua linea di base su $l$. Allora ogni numero da $0$ a $180$ sul goniometro dà una semiretta uscente da $P$ da quella parte di $l$, e due numeri diversi danno due semirette diverse. Chiamiamo questo il fatto del goniometro, e lo usiamo di nuovo nella @sec:apl-parallel-test.

::: proposition prop:apl-one-perpendicular (Una perpendicolare in un punto di una retta)
Sia $P$ un punto di una retta $l$. Esiste esattamente una retta per $P$ perpendicolare a $l$.
:::

::: proof
Scegliamo una delle due parti di $l$ e una semiretta di $l$ uscente da $P$. Per il fatto del goniometro, da quella parte esiste una semiretta uscente da $P$ che forma $90^\circ$ con la semiretta di $l$. La retta di questa semiretta incrocia $l$ formando un angolo retto, quindi è perpendicolare a $l$.

Ora siano $m$ e $n$ due rette per $P$ entrambe perpendicolari a $l$. Ciascuna di esse ha, dalla parte scelta, una semiretta uscente da $P$ che forma un angolo retto con la semiretta di $l$. Per il fatto del goniometro, si tratta dello stessa semiretta, quindi $m$ e $n$ hanno due punti in comune. Una sola retta passa per due punti distinti, quindi $m = n$.
:::

::: check chk:apl-crossing
1. Due rette si incrociano. Uno dei quattro angoli è $38^\circ$. Trova gli altri tre.
2. Due angoli opposti al vertice sono $(2x + 25)^\circ$ e $(4x - 15)^\circ$. Trova $x$ e i quattro angoli.
3. Due angoli in un incrocio hanno un lato in comune. Uno è $(x + 40)^\circ$ e l'altro è $(2x + 20)^\circ$. Trova entrambi gli angoli.
:::
