---
title: Triangoli simili e il criterio AA
source: content/S16-euclidean-geometry/06-similar-triangles/03-smr-similar.md
source_hash: "4c480fb4"
translator: agent
reviewed_by: ""
---

In S12, Capitolo 6, un ingrandimento da un punto produceva una figura della stessa forma e di dimensione diversa, e due figure di questo tipo si chiamavano simili. Il Capitolo 2 di questo libro ha definito i triangoli congruenti con una corrispondenza tra vertici, senza movimenti del piano. Facciamo lo stesso per i triangoli simili.

::: definition def:smr-similar (Triangoli simili)
Due triangoli $ABC$ e $DEF$ sono simili, con la corrispondenza $A \to D$, $B \to E$, $C \to F$, se gli angoli corrispondenti sono uguali,
$$ \angle A = \angle D, \quad \angle B = \angle E, \quad \angle C = \angle F , $$
e i lati corrispondenti stanno tutti nello stesso rapporto:
$$ \frac{DE}{AB} = \frac{EF}{BC} = \frac{FD}{CA} = k . $$
Il numero $k$ è il **rapporto di similitudine** di $DEF$ rispetto a $ABC$. Scriviamo $\triangle ABC \sim \triangle DEF$, con le lettere nell'ordine della corrispondenza.
:::

Nella @fig:smr-similar il rapporto di similitudine di $DEF$ rispetto a $ABC$ è $\tfrac{2}{3}$, e il rapporto di similitudine di $ABC$ rispetto a $DEF$ è $\tfrac{3}{2}$. Un rapporto di similitudine $k = 1$ significa che i lati corrispondenti sono uguali, quindi due triangoli simili con $k = 1$ sono congruenti. I rapporti si possono anche scrivere come un'unica catena, $AB : BC : CA = DE : EF : FD$: i lati dei due triangoli stanno nella stessa proporzione.

::: figure fig:smr-similar {fig=s16-smr-similar width=0.75}
I triangoli $ABC$ e $DEF$ sono simili con la corrispondenza $A \to D$, $B \to E$, $C \to F$. Gli archetti uguali indicano gli angoli corrispondenti, e ogni lato di $DEF$ è $\tfrac{2}{3}$ del lato corrispondente di $ABC$.
:::

Come per i triangoli congruenti, l'ordine delle lettere esprime la corrispondenza. $\triangle ABC \sim \triangle DEF$ e $\triangle ABC \sim \triangle EDF$ dicono cose diverse.

::: pitfall pit:smr-matching (La corrispondenza viene prima)
Due triangoli hanno lati 4, 6, 8 e 9, 12, 6. I loro rapporti non sono $9/4$, $12/6$ e $6/8$, nell'ordine degli elenchi. Ordina ogni elenco: 4, 6, 8 e 6, 9, 12. I rapporti $6/4$, $9/6$ e $12/8$ sono tutti $1.5$, quindi il lato più corto corrisponde al più corto, e così via. In una figura, fa' corrispondere prima i vertici, a partire dagli angoli uguali, e solo dopo scrivi i rapporti. Il lato opposto a un angolo corrisponde al lato opposto all'angolo uguale.
:::

## Il taglio parallelo

La Sezione 1 ci ha già fornito una coppia di triangoli simili.

::: lemma lem:smr-parallel-similar (Un taglio parallelo produce un triangolo simile)
Sia $ABC$ un triangolo, con $D$ sul lato $AB$ ed $E$ sul lato $AC$. Se $DE$ è parallela a $BC$, allora $\triangle ADE \sim \triangle ABC$, con rapporto di similitudine $AD / AB$ di $ADE$ rispetto ad $ABC$.
:::

::: proof
L'angolo in $A$ è comune a entrambi i triangoli. Gli angoli $\angle ADE$ e $\angle ABC$ sono angoli corrispondenti delle parallele $DE$ e $BC$ tagliate dalla retta $AB$, quindi sono uguali per il @thm:pll-parallel-alternate e per gli angoli opposti al vertice (@thm:prf-vertical-angles). Allo stesso modo $\angle AED = \angle ACB$. I lati stanno tutti nello stesso rapporto: $AE / AC = AD / AB$ per il @thm:smr-intercept, e $DE / BC = AD / AB$ per il @cor:smr-intercept-third.
:::

## Il criterio AA

Per dimostrare che due triangoli sono simili dalla definizione, dobbiamo controllare tre angoli e tre rapporti. Come per i triangoli congruenti, bastano meno condizioni. Il primo criterio richiede due angoli e nessun lato.

::: theorem thm:smr-aa (Il criterio AA)
Se due angoli di un triangolo sono uguali a due angoli di un altro triangolo, $\angle A = \angle D$ e $\angle B = \angle E$, allora $\triangle ABC \sim \triangle DEF$.
:::

::: proof
Anche i terzi angoli sono uguali, $\angle C = \angle F$, per il @cor:pll-angle-facts (c). Ci servono solo i rapporti tra i lati.

Se $DE = AB$, i triangoli sono congruenti per il criterio ALA (@thm:cgr-asa), e sono simili con $k = 1$. Altrimenti uno tra $DE$ e $AB$ è più corto, e possiamo dare i nomi ai triangoli in modo che $DE < AB$. Questo è lecito perché la definizione vale con il rapporto $k$ in un verso esattamente quando vale con $1/k$ nell'altro.

Per l'assioma del righello esiste un punto $B'$ sul lato $AB$ con $AB' = DE$ (@fig:smr-aa). Come nella dimostrazione del @thm:smr-intercept-converse, la retta per $B'$ parallela a $BC$ incontra il lato $AC$ in un punto $C'$. Gli angoli $\angle AB'C'$ e $\angle ABC$ sono angoli corrispondenti su queste parallele, quindi $\angle AB'C' = \angle B = \angle E$. Ora i triangoli $AB'C'$ e $DEF$ hanno $AB' = DE$, l'angolo in $A$ uguale all'angolo in $D$, e l'angolo in $B'$ uguale all'angolo in $E$. Per il criterio ALA, $\triangle AB'C' \cong \triangle DEF$, quindi $AC' = DF$ e $B'C' = EF$.

Per il @lem:smr-parallel-similar, $\triangle AB'C' \sim \triangle ABC$ con rapporto $k = AB'/AB$, cioè
$$ \frac{AB'}{AB} = \frac{B'C'}{BC} = \frac{AC'}{AC} . $$
Sostituisci $AB'$, $B'C'$ e $AC'$ con le lunghezze uguali $DE$, $EF$ e $DF$. Si ottiene $DE / AB = EF / BC = DF / AC$, e con gli angoli uguali, $\triangle ABC \sim \triangle DEF$.
:::

::: figure fig:smr-aa {fig=s16-smr-aa width=0.75}
La dimostrazione del criterio AA. Il punto $B'$ su $AB$ soddisfa $AB' = DE$, e $B'C'$ è parallela a $BC$. Il triangolo $AB'C'$ è una copia di $DEF$ dentro $ABC$.
:::

L'idea della dimostrazione è mettere una copia del triangolo più piccolo dentro quello più grande, nel vertice comune, con un lato lungo il lato corrispondente. Al resto pensa il taglio parallelo. La Sezione 4 dimostra i criteri LAL e LLL con la stessa idea.

::: example ex:smr-aa-lengths
Nei triangoli $ABC$ e $DEF$, gli angoli in $A$ e $D$ sono uguali, e lo sono anche quelli in $B$ ed $E$. I lati sono $AB = 6$, $BC = 5$, $DE = 9$ e $DF = 10.5$, in centimetri. Per il @thm:smr-aa, $\triangle ABC \sim \triangle DEF$ con rapporto $k = DE / AB = 9/6 = 1.5$ di $DEF$ rispetto ad $ABC$. Quindi $EF = 1.5 \cdot 5 = 7.5$ cm e $AC = DF / 1.5 = 7$ cm. Non ci è servita la misura degli angoli: basta sapere che sono uguali.
:::

::: example ex:smr-altitude
Sia $ABC$ un triangolo con angolo retto in $C$, e sia $CH$ l'altezza da $C$ ad $AB$. I triangoli $ACH$ e $ABC$ hanno entrambi un angolo retto, in $H$ e in $C$ rispettivamente, e condividono l'angolo in $A$. Per il @thm:smr-aa, $\triangle ACH \sim \triangle ABC$ con la corrispondenza $A \to A$, $C \to B$, $H \to C$. Quindi $AC / AB = AH / AC$, cioè
$$ AC^2 = AH \cdot AB . $$
Allo stesso modo $\triangle BCH \sim \triangle BAC$ e $BC^2 = BH \cdot AB$. Se $AB = 10$ e $AH = 3.6$, allora $AC^2 = 36$ e $AC = 6$. Il Capitolo 7 somma le due equazioni e ottiene il teorema di Pitagora.
:::

::: check chk:smr-similar
1. $\triangle PQR \sim \triangle XYZ$ con rapporto 3 di $XYZ$ rispetto a $PQR$. Quale angolo è uguale a $\angle Q$? Se $QR = 5$, quanto vale $YZ$?
2. Un triangolo ha angoli $40^\circ$ e $75^\circ$. Un altro ha angoli $75^\circ$ e $65^\circ$. Sono simili? Se sì, indica i vertici corrispondenti.
3. Due triangoli equilateri sono sempre simili? Due triangoli isosceli sono sempre simili?
4. Nella dimostrazione del @thm:smr-aa, quale criterio di congruenza usiamo, e per quali triangoli?
:::
