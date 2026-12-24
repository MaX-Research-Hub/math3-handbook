---
title: Angoli uguali danno lati uguali
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/01-iso-converse.md
source_hash: "1186f605"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo dimostrato che gli angoli alla base di un triangolo isoscele sono uguali (@thm:cgr-base-angles). Il suo inverso dice che un triangolo con due angoli uguali ha due lati uguali. Nel Capitolo 1 abbiamo visto che un inverso può essere falso, quindi ha bisogno di una dimostrazione propria. Qui l'inverso è vero, e la dimostrazione usa la stessa idea della dimostrazione di Pappo del teorema sugli angoli alla base: si fa corrispondere il triangolo con sé stesso.

::: theorem thm:iso-converse (Angoli uguali danno lati uguali)
Se due angoli di un triangolo sono uguali, allora i lati opposti sono uguali. In simboli: in $\triangle ABC$, se $\angle B = \angle C$, allora $AC = AB$.
:::

La dimostrazione confronta il triangolo con sé stesso, letto in un altro ordine, come nella @fig:iso-converse.

::: figure fig:iso-converse {fig=s16-iso-converse width=0.7}
(a) Un triangolo con $\angle B = \angle C$. (b) Lo stesso triangolo con i nomi nell'ordine $A$, $C$, $B$. La corrispondenza $A \leftrightarrow A$, $B \leftrightarrow C$, $C \leftrightarrow B$ soddisfa le ipotesi di ALA, quindi il lato $AB$ del primo corrisponde al lato $AC$ del secondo.
:::

::: proof
Ipotesi: $\triangle ABC$ con $\angle B = \angle C$, come nella @fig:iso-converse. Tesi: $AB = AC$.

Confrontiamo $\triangle ABC$ con $\triangle ACB$, lo stesso triangolo letto in un altro ordine.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | Ipotesi |
| 2. $BC = CB$ | lo stesso segmento |
| 3. $\angle ACB = \angle ABC$ | 1, letto da destra a sinistra |
| 4. $\triangle ABC \cong \triangle ACB$ | 1, 2, 3 e ALA (@thm:cgr-asa), con $A \leftrightarrow A$, $B \leftrightarrow C$, $C \leftrightarrow B$ |
| 5. $AB = AC$ | 4: i lati corrispondenti di triangoli congruenti sono uguali |

Nella riga 4 l'angolo in $B$ del primo triangolo corrisponde all'angolo in $C$ del secondo, e tutti e due sono adiacenti al lato $BC$. Questi sono i dati dell'ALA.
:::

Se la corrispondenza nella riga 4 sembra strana, disegna una seconda copia del triangolo su carta straccia, girala e sovrapponila alla prima. Il vertice $B$ della copia cade su $C$, e $C$ cade su $B$. La dimostrazione dice la stessa cosa senza carta.

Il teorema sugli angoli alla base e il suo inverso danno insieme un unico enunciato con «esattamente quando».

::: corollary cor:iso-iff (Isoscele esattamente quando due angoli sono uguali)
Un triangolo ha due lati uguali esattamente quando ha due angoli uguali. Gli angoli uguali sono opposti ai lati uguali.
:::

::: corollary cor:iso-equilateral (Equilatero e equiangolo)
Un triangolo è equilatero esattamente quando i suoi tre angoli sono uguali. Allora ogni angolo è $60^\circ$.
:::

::: proof
Se $AB = BC = CA$, allora $\angle C = \angle A$ perché $AB = BC$, e $\angle A = \angle B$ perché $BC = CA$, per il @thm:cgr-base-angles. Se $\angle A = \angle B = \angle C$, allora $BC = CA$ e $CA = AB$ per il @thm:iso-converse. In entrambi i casi i tre angoli sono uguali e hanno somma $180^\circ$ per il @thm:pll-angle-sum, quindi ciascuno è $60^\circ$.
:::

## La retta dal vertice

In un triangolo isoscele $ABC$ con $AB = AC$, il punto $A$ tra i lati uguali si chiama semplicemente vertice, e $BC$ è la base. Quattro rette legate ad $A$ hanno un nome. La bisettrice dell'angolo $\angle A$ divide l'angolo a metà. La mediana da $A$ va al punto medio $M$ di $BC$. L'altezza da $A$ è la retta per $A$ perpendicolare a $BC$. L'asse del segmento $BC$ passa per $M$ ed è perpendicolare a $BC$. In un triangolo qualsiasi queste quattro rette sono diverse. In un triangolo isoscele sono tutte la stessa retta.

::: proposition prop:iso-apex-line (Un'unica retta dal vertice)
Sia $AB = AC$, e sia $M$ il punto medio di $BC$. Allora la retta $AM$ divide a metà $\angle BAC$ ed è perpendicolare a $BC$. Quindi la bisettrice dell'angolo al vertice, la mediana dal vertice, l'altezza dal vertice e l'asse del segmento di base sono la stessa retta.
:::

::: proof
La prima frase è il @cor:cgr-isosceles-half, dimostrato nel Capitolo 2 con il criterio LLL. Quindi $AM$ divide a metà $\angle BAC$ ed è perpendicolare a $BC$ nel suo punto medio. Ciascuna delle quattro rette è unica: la bisettrice per l'@exr:prf-bisector-unique, la mediana per l'Assioma 1, l'altezza per il @thm:pll-perpendicular-exists e l'asse del segmento per il @thm:prf-perpendicular-unique. La retta $AM$ ha tutte e quattro le proprietà, quindi coincide con tutte e quattro.
:::

::: example ex:iso-angles (Angoli di triangoli isosceli)
(a) Un triangolo isoscele ha l'angolo al vertice di $40^\circ$. Gli angoli alla base sono uguali, e i tre angoli hanno somma $180^\circ$, quindi ogni angolo alla base è $\frac{180^\circ - 40^\circ}{2} = 70^\circ$.

(b) In $\triangle PQR$, $\angle P = 50^\circ$ e $\angle Q = 80^\circ$. Allora $\angle R = 180^\circ - 50^\circ - 80^\circ = 50^\circ = \angle P$. Per il @thm:iso-converse, i lati opposti a $P$ e $R$ sono uguali: $QR = PQ$. Il triangolo è isoscele, anche se non è stata data nessuna lunghezza.
:::

::: example ex:iso-two-column (Una dimostrazione con l'inverso)
Ipotesi: $AB = AC$ in $\triangle ABC$, e i punti $D$ su $AB$ ed $E$ su $AC$ tali che $\angle ADE = \angle ABC$ e $\angle AED = \angle ACB$. Tesi: $AD = AE$.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle ABC = \angle ACB$ | Ipotesi $AB = AC$, e il @thm:cgr-base-angles |
| 2. $\angle ADE = \angle AED$ | Ipotesi, e 1 |
| 3. $AD = AE$ | 2, e il @thm:iso-converse in $\triangle ADE$ |

La dimostrazione usa il teorema sugli angoli alla base in un triangolo e il suo inverso in un altro. Questo schema è frequente.
:::

::: pitfall pit:iso-wrong-sides (I lati uguali sono opposti agli angoli uguali)
Da $\angle B = \angle C$ in $\triangle ABC$, uno studente scrive «quindi $AB = BC$». I lati uguali sono quelli opposti agli angoli uguali: $AC$ è opposto a $B$, e $AB$ è opposto a $C$. Quindi $AC = AB$. Per trovare il lato opposto a un angolo, prendi le due lettere che non sono il vertice dell'angolo.
:::

::: check chk:iso-converse
1. In $\triangle XYZ$, $\angle X = \angle Z = 72^\circ$. Quali due lati sono uguali? Calcola $\angle Y$.
2. Un triangolo isoscele ha un angolo alla base di $35^\circ$. Calcola il suo angolo al vertice.
3. Un triangolo ha gli angoli $(2x)^\circ$, $(x + 35)^\circ$ e $(x + 5)^\circ$. Calcola $x$, e di' se il triangolo è isoscele.
4. In $\triangle ABC$ con $AB = AC$, la bisettrice dell'angolo $\angle A$ incontra $BC$ in $D$, e $BC = 10$ cm. Calcola $BD$ e $\angle ADB$.
:::
