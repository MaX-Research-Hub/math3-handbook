---
title: Gli angoli di un triangolo
source: content/S7-shapes-area-and-volume/02-measuring-angles/05-prot-triangle-sum.md
source_hash: "9847e3a1"
translator: agent
reviewed_by: ""
---

Disegna un triangolo qualsiasi, grande o piccolo, stretto o largo. Misura i suoi tre angoli e sommali. In questa sezione scopri che risultato ottieni, e perché è sempre lo stesso.

## Misura e somma

Lan, Ben e Kim disegnano ciascuno un triangolo e misurano i suoi angoli.

| Chi | Angoli | Somma |
| --- | --- | --- |
| Lan | $40^\circ$, $62^\circ$, $76^\circ$ | $178^\circ$ |
| Ben | $90^\circ$, $35^\circ$, $56^\circ$ | $181^\circ$ |
| Kim | $105^\circ$, $30^\circ$, $45^\circ$ | $180^\circ$ |

I tre triangoli sono diversi, ma le tre somme sono vicine a $180^\circ$. Ogni misura può sbagliare di un grado, quindi Lan e Ben possono aver fatto piccoli errori. La somma è sempre $180^\circ$? Misurare tanti triangoli non basta per esserne certi. Serve un motivo.

## Strappa gli angoli

Ritaglia un triangolo di carta. Colora i suoi tre angoli. Poi strappali e mettili uno accanto all'altro, con le punte nello stesso punto, come nella @fig:prot-tear.

::: figure fig:prot-tear {fig=s7-prot-tear width=1}
(a) Un triangolo di carta con angoli di $50^\circ$, $60^\circ$ e $70^\circ$. (b) I tre angoli strappati stanno uno accanto all'altro su una linea retta: $50^\circ + 70^\circ + 60^\circ = 180^\circ$.
:::

I tre angoli stanno insieme su una linea retta. Riempiono un angolo piatto, quindi formano $180^\circ$. Prova con un triangolo diverso. Ottieni sempre una linea retta. Questo è un buon controllo, ma non è ancora un motivo. Eccolo.

## Perché la somma è sempre 180 gradi

Prima serve un fatto sulle rette parallele. Disegna due rette parallele e una terza retta che le attraversa entrambe, in modo che si veda la lettera Z. I due angoli della Z sono uguali. Per vederlo, ritaglia la forma della Z e falle fare mezzo giro attorno al centro del suo tratto obliquo. La Z torna su sé stessa, e ogni angolo cade sull'altro.

::: proposition prop:prot-triangle-sum (Gli angoli di un triangolo)
In ogni triangolo, i tre angoli hanno somma $180^\circ$.
:::

::: proof (Perché funziona)
Prendi un triangolo ABC, come nella @fig:prot-parallel. Chiama i suoi angoli a in A, b in B e c in C. Disegna la retta per C parallela al lato AB. Il lato CA e le due rette parallele formano una Z, quindi l'angolo tra la nuova retta e CA, a sinistra di C, è uguale ad a. Allo stesso modo, il lato CB forma una seconda Z, quindi l'angolo a destra di C è uguale a b. In C i tre angoli a, c e b stanno uno accanto all'altro sulla nuova retta. Per la @prop:prot-on-a-line hanno somma $180^\circ$. Quindi $a + b + c = 180^\circ$. Non abbiamo usato nessuna misura di questo triangolo, quindi la dimostrazione vale per ogni triangolo.
:::

::: figure fig:prot-parallel {fig=s7-prot-parallel width=0.6}
Un triangolo ABC con la retta per C parallela ad AB. Le frecce indicano le due rette parallele. L'angolo a in A ricompare in C a sinistra, e l'angolo b in B ricompare in C a destra.
:::

::: example ex:prot-missing-triangle (L'angolo che manca)
Due angoli di un triangolo sono $48^\circ$ e $67^\circ$. Insieme formano $48 + 67 = 115$ gradi. Quindi il terzo angolo è $180 - 115 = 65$ gradi.
:::

::: example ex:prot-right-triangle (Un triangolo con un angolo retto)
Un angolo di un triangolo è retto e un secondo è $34^\circ$. Gli altri due angoli insieme formano $180 - 90 = 90$ gradi. Quindi il terzo angolo è $90 - 34 = 56$ gradi.
:::

::: pitfall pit:prot-two-obtuse (Due angoli grandi non stanno insieme)
Ben prova a disegnare un triangolo con due angoli ottusi, $100^\circ$ e $95^\circ$. Non ci riesce: i due angoli formano $195^\circ$, più di quanto valgono tutti e tre gli angoli insieme. Un triangolo ha al massimo un angolo retto o ottuso. Gli altri due angoli sono sempre acuti.
:::

## Quattro lati e oltre

Una figura con quattro lati ha quattro angoli. Disegna un segmento da un vertice al vertice opposto, come nella @fig:prot-polygons (a). Questo segmento è una diagonale. Divide la figura in due triangoli.

::: figure fig:prot-polygons {fig=s7-prot-polygons width=0.95}
(a) Una diagonale divide una figura con quattro lati in due triangoli, quindi i suoi angoli formano $2 \times 180^\circ = 360^\circ$. (b) Due diagonali da un vertice dividono una figura con cinque lati in tre triangoli, quindi i suoi angoli formano $3 \times 180^\circ = 540^\circ$.
:::

::: proposition prop:prot-four-sides (Gli angoli di una figura con quattro lati)
In una figura con quattro lati, senza vertici rientranti, i quattro angoli hanno somma $360^\circ$.
:::

::: proof (Perché funziona)
La diagonale divide la figura in due triangoli. Gli angoli dei due triangoli insieme formano i quattro angoli della figura: due angoli della figura sono divisi in due parti dalla diagonale, e le parti appartengono a triangoli diversi. Ogni triangolo dà $180^\circ$, quindi i quattro angoli formano $180 + 180 = 360$ gradi.
:::

Un rettangolo conferma la regola: ha quattro angoli retti, e $4 \times 90 = 360$. Allo stesso modo, una figura con cinque lati è fatta di tre triangoli, quindi i suoi angoli formano $3 \times 180 = 540$ gradi.

::: check chk:prot-triangle
1. Due angoli di un triangolo sono $70^\circ$ e $50^\circ$. Quanto è grande il terzo angolo?
2. Un triangolo può avere gli angoli $90^\circ$, $60^\circ$ e $40^\circ$? Spiega perché.
3. Tre angoli di una figura con quattro lati sono $90^\circ$, $90^\circ$ e $70^\circ$. Quanto è grande il quarto?
:::
