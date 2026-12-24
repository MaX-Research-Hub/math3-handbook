---
title: Il criterio AAL, e un criterio che non funziona
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/06-pll-aas.md
source_hash: "b84d9292"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha dato tre criteri di congruenza per i triangoli: LAL (@def:cgr-axiom-sas), ALA (@thm:cgr-asa) e LLL (@thm:cgr-sss). In ALA il lato dato è compreso tra i due angoli dati. E se non lo è?

::: theorem thm:pll-aas (Il criterio AAL)
Siano $ABC$ e $DEF$ triangoli con $\angle A = \angle D$, $\angle B = \angle E$ e $BC = EF$. Allora $\triangle ABC \cong \triangle DEF$.
:::

::: proof
| Enunciato | Motivo |
| --- | --- |
| 1. $\angle A = \angle D$ e $\angle B = \angle E$ | ipotesi |
| 2. $\angle C = \angle F$ | 1 e @cor:pll-angle-facts (c) |
| 3. $BC = EF$ | ipotesi |
| 4. $\triangle ABC \cong \triangle DEF$ | $\angle B = \angle E$, $BC = EF$, $\angle C = \angle F$, e ALA, @thm:cgr-asa |
:::

Il lato $BC$ è compreso tra gli angoli nei vertici $B$ e $C$, quindi una volta noti i terzi angoli si applica ALA. L'ordine dei vertici conta come sempre: il lato uguale $BC$ è opposto all'angolo $A$, e $EF$ è opposto all'angolo corrispondente $D$.

La dimostrazione usa la somma degli angoli, e quindi l'Assioma 6. AAL vale anche nella geometria neutra, ma la dimostrazione deve allora evitare la somma degli angoli. L'@exr:pll-aas-neutral ne fornisce una con la disuguaglianza dell'angolo esterno.

::: example ex:pll-equal-altitudes
In un triangolo isoscele $ABC$ con $AB = AC$, la perpendicolare da $B$ alla retta $AC$ la incontra in $D$, e la perpendicolare da $C$ alla retta $AB$ la incontra in $E$. Dimostriamo che $BD = CE$, quando $D$ ed $E$ stanno sui lati. Confronta i triangoli $BDC$ e $CEB$. Hanno gli angoli retti $\angle BDC = \angle CEB$. I loro angoli $\angle DCB$ e $\angle EBC$ sono gli angoli alla base del triangolo isoscele, che sono uguali per il @thm:cgr-base-angles. Il lato $BC$ è comune, ed è opposto all'angolo retto in entrambi. Per AAL con la corrispondenza $B \leftrightarrow C$, $D \leftrightarrow E$, $C \leftrightarrow B$, si ha $\triangle BDC \cong \triangle CEB$, quindi $BD = CE$.
:::

::: example ex:pll-aas-bridge
Due rette parallele $\ell$ e $m$ sono intersecate da due segmenti $AC$ e $BD$ con $A$, $B$ su $\ell$ e $C$, $D$ su $m$. I segmenti si incrociano in $M$, e $AB = CD$. Dimostriamo che $M$ è il punto medio di entrambi i segmenti. Per il @thm:pll-parallel-alternate, $\angle BAM = \angle DCM$, angoli alterni della trasversale $AC$. Per il @thm:prf-vertical-angles, $\angle AMB = \angle CMD$. I lati dati $AB$ e $CD$ sono opposti a questi angoli opposti al vertice. Per AAL, $\triangle AMB \cong \triangle CMD$, quindi $AM = CM$ e $BM = DM$.
:::

Ora il criterio che non funziona. Due lati e un angolo che non è compreso non determinano un triangolo.

::: pitfall pit:pll-ssa (LLA non è un criterio)
Siano due triangoli con due lati uguali e un angolo uguale, dove l'angolo non è compreso tra i due lati. Non devono essere congruenti. Nella @fig:pll-ssa, i triangoli $ABC$ e $ABC'$ hanno il lato comune $AB$, l'angolo comune in $A$, e $BC = BC'$. Ma $AC \ne AC'$, quindi non sono congruenti. La circonferenza di centro $B$ incontra la semiretta da $A$ in due punti, e ogni punto determina un triangolo. Una dimostrazione che scrive «LLA» come motivo è sbagliata. Il Capitolo 4 mostra che il criterio funziona quando l'angolo dato è un angolo retto.
:::

::: figure fig:pll-ssa {fig=s16-pll-ssa width=0.57}
I triangoli $ABC$ e $ABC'$ hanno lo stesso lato $AB$, lo stesso angolo in $A$ e $BC = BC'$, ma non sono congruenti.
:::

Non esiste nemmeno un criterio AAA. Due triangoli con gli stessi tre angoli possono avere dimensioni diverse, come mostra un ingrandimento in S12. Triangoli di questo tipo sono simili, e il Capitolo 6 dimostra i criteri per i triangoli simili.

Ecco i criteri di congruenza per i triangoli finora.

| Criterio | ipotesi | Che cos'è |
| --- | --- | --- |
| LAL | due lati e l'angolo compreso | Assioma 5 |
| ALA | due angoli e il lato compreso | @thm:cgr-asa |
| LLL | tre lati | @thm:cgr-sss |
| AAL | due angoli e un lato non compreso | @thm:pll-aas |
| LLA | due lati e un angolo non compreso | non è un criterio |
| AAA | tre angoli | non è un criterio |

::: check chk:pll-aas
1. Due triangoli hanno $\angle A = \angle D = 40^\circ$, $\angle C = \angle F = 75^\circ$ e $AB = DE$. Sono congruenti? Con quale criterio?
2. Un triangolo ha $AB = 7$, $BC = 5$ e $\angle A = 30^\circ$. Questi dati determinano il triangolo? Usa la @fig:pll-ssa.
3. Perché AAA non è un criterio di congruenza per i triangoli?
:::
