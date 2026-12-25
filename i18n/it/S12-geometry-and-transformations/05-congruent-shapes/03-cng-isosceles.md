---
title: Triangoli isosceli e asse del segmento
source: content/S12-geometry-and-transformations/05-congruent-shapes/03-cng-isosceles.md
source_hash: "79793bd5"
translator: agent
reviewed_by: ""
---

Un [[isosceles-triangle|triangolo isoscele]] ha due lati uguali. Piegalo lungo l'asse di simmetria, e i due angoli alla base coincidono. Il criterio LAL trasforma la piega in una dimostrazione.

## Gli angoli alla base

::: theorem thm:cng-base-angles (Angoli alla base di un triangolo isoscele)
In un triangolo $ABC$ con $AB = AC$, gli angoli in $B$ e in $C$ sono uguali.
:::

La dimostrazione confronta il triangolo con sé stesso, letto in un ordine diverso. La @fig:cng-isosceles mostra lo stesso triangolo due volte: una volta come $ABC$ e una volta come $ACB$.

::: figure fig:cng-isosceles {fig=s12-cng-isosceles width=0.55}
(a) Il triangolo $ABC$ con $AB = AC$. (b) Lo stesso triangolo, letto come $ACB$. Le due letture hanno uguali due lati e l'angolo compreso tra essi.
:::

::: proof
Confrontiamo il triangolo $ABC$ con il triangolo $ACB$. Sono gli stessi tre punti, ma $B$ e $C$ cambiano posto. Abbiamo
$$
AB = AC, \qquad AC = AB, \qquad \angle BAC = \angle CAB.
$$
Quindi le due letture hanno uguali due lati e l'angolo compreso tra essi. Per il @thm:cng-sas, $ABC \cong ACB$. Gli angoli corrispondenti sono uguali per la @prop:cng-parts. L'angolo in $B$ nella prima lettura corrisponde all'angolo in $C$ nella seconda. Quindi $\angle B = \angle C$.
:::

Questa dimostrazione è breve, ma può sorprendere il lettore la prima volta. Non si disegna un secondo triangolo. Il passo della dimostrazione è la simmetria assiale rispetto all'asse di simmetria, che porta $B$ in $C$ e $C$ in $B$.

È vero anche il teorema inverso. Qui il lavoro lo fa il criterio ALA.

::: theorem thm:cng-base-angles-converse (Angoli alla base uguali danno lati uguali)
In un triangolo $ABC$ con $\angle B = \angle C$, i lati $AB$ e $AC$ sono uguali.
:::

::: proof
Confrontiamo ancora $ABC$ con $ACB$. Abbiamo
$$
\angle B = \angle C, \qquad BC = CB, \qquad \angle C = \angle B.
$$
Quindi le due letture hanno uguali un lato e i due angoli ai suoi estremi. Per il @thm:cng-asa, $ABC \cong ACB$. Il lato $AB$ della prima lettura corrisponde al lato $AC$ della seconda, quindi $AB = AC$.
:::

Un triangolo con tre lati uguali è isoscele in tre modi. Quindi per il @thm:cng-base-angles i suoi tre angoli sono uguali. Per il @thm:cng-base-angles-converse, un triangolo con tre angoli uguali ha tre lati uguali.

::: pitfall pit:cng-base-angles (Quali sono gli angoli alla base?)
Gli angoli alla base sono agli estremi del terzo lato, la base. Non c'entra l'angolo nel vertice dove si incontrano i lati uguali. In un triangolo $PQR$ con $PQ = QR$, i lati uguali si incontrano in $Q$, quindi la base è $PR$ e gli angoli uguali sono in $P$ e $R$. Cerca il vertice dove si incontrano i due lati uguali, e prendi gli altri due angoli.
:::

## L'asse del segmento

Nel Capitolo 3 abbiamo usato la @prop:ruc-equidistant senza dimostrazione. Dice che un punto $P$ sta sull'asse del segmento $AB$ esattamente quando $PA = PB$. Ora dimostriamo entrambi i versi. La @fig:cng-equidistant mostra i triangoli della dimostrazione.

::: figure fig:cng-equidistant {fig=s12-cng-equidistant width=0.5}
Il punto $P$ sta sull'asse del segmento $AB$, e $M$ è il punto medio di $AB$. I triangoli $PMA$ e $PMB$ sono congruenti, quindi $PA = PB$.
:::

::: theorem thm:cng-equidistant (I punti equidistanti)
Sia $AB$ un segmento con punto medio $M$.

1. Se $P$ sta sull'asse del segmento $AB$, allora $PA = PB$.
2. Se $PA = PB$, allora $P$ sta sull'asse del segmento $AB$.
:::

::: proof
Parte 1. Se $P = M$, allora $PA = MA = MB = PB$. Se $P \ne M$, confrontiamo i triangoli $PMA$ e $PMB$. Hanno il lato $PM$ in comune, e $MA = MB$. Gli angoli in $M$ sono entrambi angoli retti, perché la retta $PM$ è perpendicolare ad $AB$. Per il @thm:cng-sas, $PMA \cong PMB$, quindi $PA = PB$.

Parte 2. Sia $PA = PB$. Se $P = M$, allora $P$ sta sull'asse. Il punto $P$ non può essere un altro punto della retta $AB$: un punto della retta esterno al segmento è più vicino a un estremo che all'altro, e lo stesso vale per un punto del segmento diverso da $M$.

Quindi sia $P$ fuori dalla retta $AB$. Il triangolo $PAB$ è isoscele con $PA = PB$, quindi $\angle A = \angle B$ per il @thm:cng-base-angles. Allora i triangoli $PMA$ e $PMB$ hanno $PA = PB$, $\angle A = \angle B$ e $MA = MB$. Per il @thm:cng-sas, $PMA \cong PMB$. Quindi gli angoli $PMA$ e $PMB$ sono uguali. Sono anche angoli adiacenti sulla retta $AB$, quindi hanno per somma $180^\circ$. Ciascuno è quindi $90^\circ$, e la retta $PM$ è perpendicolare ad $AB$ in $M$. Per la @prop:apl-one-perpendicular esiste una sola retta con questa proprietà, l'asse del segmento. Quindi $P$ sta su di esso.
:::

Con il @thm:cng-equidistant, la costruzione dell'asse del segmento del Capitolo 3 è ora dimostrata. Lo è anche la @prop:mov-find-centre, che trova il centro di una rotazione a partire da due punti e dalle loro immagini.

::: example ex:cng-isosceles-angle (Un angolo in un triangolo isoscele)
Nel triangolo $ABC$, $AB = AC$ e $\angle A = 40^\circ$. Trova $\angle B$.

Passo 1. Per il @thm:cng-base-angles, $\angle B = \angle C$.

Passo 2. Gli angoli di un triangolo hanno somma $180^\circ$, per il @thm:asum-triangle-sum. Quindi $2\,\angle B = 180^\circ - 40^\circ = 140^\circ$.

Passo 3. Quindi $\angle B = 70^\circ$.
:::

::: check chk:cng-isosceles
1. Nel triangolo $KLM$, $\angle L = \angle M = 55^\circ$ e $KL = 6$. Quanto misura $KM$?
2. Il punto $P$ ha $PA = PB = 5$, e $M$ è il punto medio di $AB$. Quanto misura l'angolo $PMA$?
3. Nella dimostrazione del @thm:cng-base-angles, quale passo porta dalla prima lettura alla seconda?
:::
