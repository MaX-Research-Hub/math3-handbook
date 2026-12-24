---
title: Gli angoli alla base di un triangolo isoscele
source: content/S16-euclidean-geometry/02-congruent-triangles/03-cgr-base-angles.md
source_hash: "b5a3a412"
translator: agent
reviewed_by: ""
---

Un triangolo isoscele ha due lati uguali. Sia $ABC$ un triangolo con $AB = AC$. Il terzo lato $BC$ si chiama base e $A$ è il vertice. Gli angoli $\angle B$ e $\angle C$ agli estremi della base sono gli **angoli alla base**. Un disegno suggerisce che siano uguali, e S12 lo ha scoperto piegando il triangolo lungo una retta per $A$. Ecco una dimostrazione a partire dagli assiomi.

::: theorem thm:cgr-base-angles (Angoli alla base)
In un triangolo $ABC$ con $AB = AC$, gli angoli alla base sono uguali: $\angle B = \angle C$.
:::

La dimostrazione confronta il triangolo con sé stesso. Leggi il triangolo una volta come $ABC$ e una volta come $ACB$, come nella @fig:cgr-base-angles. La corrispondenza è $A \to A$, $B \to C$ e $C \to B$.

::: figure fig:cgr-base-angles {fig=s16-cgr-base-angles width=0.68}
(a) Un triangolo con $AB = AC$. (b) Lo stesso triangolo, capovolto e letto come $ACB$. La corrispondenza $A \to A$, $B \to C$, $C \to B$ è una congruenza, quindi gli angoli alla base sono uguali.
:::

::: proof
| Enunciato | Motivo |
| --- | --- |
| 1. $AB = AC$ | ipotesi |
| 2. $\angle BAC = \angle CAB$ | lo stesso angolo, letto nell'altro ordine |
| 3. $AC = AB$ | ipotesi |
| 4. $\triangle ABC \cong \triangle ACB$ | LAL, @def:cgr-axiom-sas, con 1, 2 e 3 |
| 5. $\angle ABC = \angle ACB$ | parti corrispondenti del 4: $B \to C$ |
:::

La dimostrazione può sembrare un trucco. LAL parla di due triangoli, e qui ce n'è solo uno. Ma la definizione di congruenza (@def:cgr-congruent) riguarda una corrispondenza tra vertici, e nulla in essa richiede due triangoli diversi. La corrispondenza $A \to A$, $B \to C$, $C \to B$ del triangolo con sé stesso è una corrispondenza valida, e LAL si può applicare. Questa dimostrazione è dovuta a Pappo di Alessandria, più di 1500 anni fa. La dimostrazione di Euclide è più lunga; le note di questo capitolo la descrivono.

Ne segue subito un fatto. Un triangolo equilatero ha tre lati uguali, quindi è isoscele in tre modi.

::: corollary cor:cgr-equilateral (Triangoli equilateri)
I tre angoli di un triangolo equilatero sono uguali.
:::

::: proof
Sia $AB = BC = CA$. Da $AB = AC$, il @thm:cgr-base-angles dà $\angle B = \angle C$. Da $BA = BC$, lo stesso teorema con $B$ come vertice dà $\angle A = \angle C$. Quindi tutti e tre gli angoli sono uguali.
:::

E l'inverso? L'inverso del @thm:cgr-base-angles dice: se $\angle B = \angle C$, allora $AB = AC$. Anche questo è vero. La sua dimostrazione richiede il criterio ALA della sezione successiva, e il Capitolo 4 lo fornisce.

L'esempio successivo usa il teorema insieme alla parte sugli angoli adiacenti dell'assioma del goniometro, @def:prf-axiom-protractor: due angoli che formano un angolo piatto hanno somma $180^\circ$.

::: example ex:cgr-extended
Sia $ABC$ un triangolo con $AB = AC$. Prolunga $AB$ oltre $B$ fino a un punto $D$, e prolunga $AC$ oltre $C$ fino a un punto $E$, con $BD = CE$. Dimostra che $\angle DBC = \angle ECB$ e che $DC = EB$. Disegna la figura prima di continuare.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | angoli alla base, @thm:cgr-base-angles |
| 2. $\angle DBC = 180^\circ - \angle ABC$ | $A$, $B$, $D$ su una retta: angoli adiacenti, @def:prf-axiom-protractor |
| 3. $\angle ECB = 180^\circ - \angle ACB$ | $A$, $C$, $E$ su una retta: angoli adiacenti |
| 4. $\angle DBC = \angle ECB$ | 1, 2 e 3 |
| 5. $BD = CE$ | ipotesi |
| 6. $BC = CB$ | lo stesso segmento |
| 7. $\triangle DBC \cong \triangle ECB$ | LAL, con 5, 4 e 6 |
| 8. $DC = EB$ | parti corrispondenti del 7 |

Nella riga 7 la corrispondenza è $D \to E$, $B \to C$, $C \to B$. L'angolo in $B$ è compreso tra $DB$ e $BC$, e l'angolo in $C$ tra $EC$ e $CB$, come richiede LAL.
:::

Gli angoli $\angle DBC$ e $\angle ECB$ sotto la base sono uguali. Euclide dimostrò questo insieme al teorema sugli angoli alla base, nella quinta proposizione del suo primo libro [@heath1908].

::: check chk:cgr-base-angles
1. Nel triangolo $PQR$ si sa che $PQ = PR$. Quali due angoli sono uguali? Quale lato è la base?
2. In un triangolo $ABC$ con $AB = AC = 7$ cm, $BC = 4$ cm e $\angle B = 73^\circ$, quanto vale $\angle C$?
3. Nella dimostrazione del @thm:cgr-base-angles, perché non si può scrivere $\triangle ABC \cong \triangle ABC$ alla riga 4 e ottenere lo stesso risultato?
:::
