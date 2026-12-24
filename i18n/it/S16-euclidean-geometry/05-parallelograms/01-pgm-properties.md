---
title: Le proprietà di un parallelogramma
source: content/S16-euclidean-geometry/05-parallelograms/01-pgm-properties.md
source_hash: "280ac9ea"
translator: agent
reviewed_by: ""
---

Un quadrilatero $ABCD$ ha quattro vertici $A$, $B$, $C$ e $D$, mai tre sulla stessa retta, e quattro lati $AB$, $BC$, $CD$ e $DA$. L'ordine delle lettere conta: $A$ e $C$ sono vertici opposti, e i lati $AB$ e $CD$ sono lati opposti. I segmenti $AC$ e $BD$ sono le sue diagonali. Come in S7, Capitolo 3, un parallelogramma è un quadrilatero con due coppie di lati paralleli. Quindi $ABCD$ è un parallelogramma quando $AB \parallel DC$ e $AD \parallel BC$. Qui diciamo che due segmenti sono paralleli quando le rette che li contengono sono parallele.

S7 ha misurato i lati e gli angoli dei parallelogrammi e ha trovato che i lati opposti sono uguali e gli angoli opposti sono uguali. Ha dato anche un motivo: taglia il parallelogramma lungo una diagonale e sovrapponi una metà all'altra con una rotazione. In questa sezione dimostriamo questi fatti a partire dagli assiomi, e un altro fatto sulle diagonali.

## Le diagonali si intersecano

In ogni disegno di un parallelogramma le due diagonali si intersecano. Una dimostrazione ha bisogno di questo fatto, perché ha bisogno che i vertici $B$ e $D$ stiano da parti opposte della retta $AC$. Solo così gli angoli in $A$ e $C$ nella @fig:pgm-properties formano una coppia di angoli alterni. Dimostriamo il fatto per ogni quadrilatero convesso. Dalla @def:pll-convex sappiamo che un poligono è convesso quando, per ogni lato, tutti gli altri vertici stanno da una parte della retta contenente quel lato. Nessuno sta proprio su quella retta.

::: lemma lem:pgm-convex (Un parallelogramma è convesso)
Ogni parallelogramma è un poligono convesso.
:::

::: proof
Sia $ABCD$ un parallelogramma. Considera il lato $AB$. La retta $DC$ è parallela alla retta $AB$, quindi il segmento $CD$ non incontra la retta $AB$. Per l'Assioma 3 (b), @def:prf-axiom-plane, $C$ e $D$ stanno dalla stessa parte della retta $AB$. Lo stesso ragionamento vale per ciascuno degli altri tre lati, perché ogni lato è parallelo al lato opposto.
:::

::: lemma lem:pgm-diagonals (Le diagonali di un quadrilatero convesso si intersecano)
Sia $ABCD$ un quadrilatero convesso. Allora $B$ e $D$ stanno da parti opposte della retta $AC$, e $A$ e $C$ stanno da parti opposte della retta $BD$. Quindi le diagonali $AC$ e $BD$ si incontrano in un punto $O$ che è compreso tra $A$ e $C$ e tra $B$ e $D$.
:::

::: proof
Innanzitutto, $D$ non sta sulla retta $AC$. Se ci stesse, allora $A$ starebbe sulla retta $CD$, ma la convessità pone $A$ da una parte della retta $CD$. Allo stesso modo $B$ non sta sulla retta $AC$.

Supponi che $B$ e $D$ stiano dalla stessa parte della retta $AC$. Per la convessità, $B$ sta rispetto alla retta $AD$ dalla parte di $C$. Quindi $B$ è all'interno dell'angolo $\angle CAD$ (@def:prf-angle). Inoltre per la convessità, $C$ sta rispetto alla retta $AB$ dalla parte di $D$, e rispetto alla retta $AD$ dalla parte di $B$. Quindi $C$ è all'interno dell'angolo $\angle BAD$. La somma degli angoli, @def:prf-axiom-protractor (c), dà ora due uguaglianze:
$$ \angle CAD = \angle CAB + \angle BAD, \qquad \angle BAD = \angle BAC + \angle CAD. $$
Sommale e semplifica $\angle CAD + \angle BAD$. Il risultato è $0 = 2 \angle BAC$. Ma la misura di un angolo è maggiore di $0$. Questa è una contraddizione, quindi $B$ e $D$ stanno da parti opposte della retta $AC$. Lo stesso ragionamento con le lettere spostate di un posto, per il quadrilatero $BCDA$, mostra che $A$ e $C$ stanno da parti opposte della retta $BD$.

Per l'Assioma 3 (b) il segmento $BD$ incontra la retta $AC$ in un punto $O$, e il segmento $AC$ incontra la retta $BD$ in un punto $O'$. Le rette $AC$ e $BD$ sono diverse, quindi per il @thm:prf-lines-meet-once si incontrano in un solo punto. $O$ e $O'$ stanno su entrambe le rette, quindi $O = O'$. Questo punto sta su entrambe le diagonali. Non è un vertice, perché nessun vertice sta sulla retta contenente l'altra diagonale.
:::

Il lemma è falso per un quadrilatero concavo, come nella @fig:pgm-diagonals (b). Lì la diagonale $AC$ sta all'esterno del quadrilatero, e $B$ e $D$ stanno dalla stessa parte della retta $AC$. Nella dimostrazione, i passi che non valgono sono «$B$ è interno a $\angle CAD$» e «$C$ è interno a $\angle BAD$»: entrambi usavano la convessità. Qui $D$ è interno invece a $\angle BAC$.

::: figure fig:pgm-diagonals {fig=s16-pgm-diagonals width=0.68}
(a) In un quadrilatero convesso le diagonali si intersecano in un punto $O$ interno a entrambe. (b) In un quadrilatero concavo in $D$, la diagonale $BD$ sta all'interno e la diagonale $AC$ (tratteggiata) sta all'esterno. I segmenti $AC$ e $BD$ non si incontrano.
:::

## Tre proprietà

::: theorem thm:pgm-properties (Proprietà di un parallelogramma)
Sia $ABCD$ un parallelogramma le cui diagonali si incontrano in $O$. Allora:

(a) i lati opposti sono uguali: $AB = CD$ e $BC = DA$;

(b) gli angoli opposti sono uguali: $\angle A = \angle C$ e $\angle B = \angle D$;

(c) le diagonali si dimezzano a vicenda: $AO = OC$ e $BO = OD$.
:::

::: figure fig:pgm-properties {fig=s16-pgm-properties width=0.83}
(a) La diagonale $AC$ divide il parallelogramma in due triangoli, e gli angoli alterni in $A$ e $C$ sono uguali a coppie. (b) I triangoli $AOB$ e $COD$ danno le metà delle diagonali.
:::

::: proof
Per il @lem:pgm-convex e il @lem:pgm-diagonals, $B$ e $D$ stanno da parti opposte della retta $AC$, e $A$ e $C$ stanno da parti opposte della retta $BD$. Guarda la @fig:pgm-properties (a).

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle BAC = \angle DCA$ | angoli alterni della trasversale $AC$ delle rette parallele $AB$ e $DC$, @thm:pll-parallel-alternate |
| 2. $\angle BCA = \angle DAC$ | angoli alterni della trasversale $AC$ delle rette parallele $BC$ e $AD$, @thm:pll-parallel-alternate |
| 3. $AC = CA$ | lo stesso segmento |
| 4. $\triangle ABC \cong \triangle CDA$ | ALA, @thm:cgr-asa, con 1, 3 e 2 |
| 5. $AB = CD$, $BC = DA$ e $\angle B = \angle D$ | parti corrispondenti di 4 |
| 6. $\angle A = \angle BAC + \angle CAD$ e $\angle C = \angle DCA + \angle ACB$ | $C$ è interno a $\angle BAD$ e $A$ è interno a $\angle BCD$, per la convessità; somma degli angoli, @def:prf-axiom-protractor |
| 7. $\angle A = \angle C$ | 6, con 1 e 2 |

Questo dimostra (a) e (b). Per (c), guarda la @fig:pgm-properties (b).

| Enunciato | Motivo |
| --- | --- |
| 8. $\angle OAB = \angle OCD$ | gli stessi angoli di 1, perché $O$ sta sulla semiretta $AC$ e sulla semiretta $CA$ |
| 9. $\angle OBA = \angle ODC$ | angoli alterni della trasversale $BD$ delle rette parallele $AB$ e $DC$, @thm:pll-parallel-alternate |
| 10. $\triangle OAB \cong \triangle OCD$ | ALA, con 8, $AB = CD$ da 5, e 9 |
| 11. $AO = CO$ e $BO = DO$ | parti corrispondenti di 10 |
:::

Nella riga 9 gli angoli sono alterni perché $A$ e $C$ stanno da parti opposte della retta $BD$. È qui che si usa la seconda metà del @lem:pgm-diagonals.

Gli angoli interni dalla stessa parte di due rette parallele hanno somma $180^\circ$ (@thm:pll-parallel-alternate). Il lato $AB$ è una trasversale delle rette parallele $AD$ e $BC$, e $C$ e $D$ stanno dalla stessa parte di questa trasversale. Quindi $\angle A + \angle B = 180^\circ$. Allo stesso modo ogni coppia di angoli consecutivi di un parallelogramma somma a $180^\circ$. Quindi un angolo determina tutti e quattro.

::: example ex:pgm-numbers
Nel parallelogramma $PQRS$, $\angle P = 58^\circ$, $PQ = 9$, $QR = 5$, e le diagonali si incontrano in $O$ con $PO = 6$ e $QO = 4$. Allora $\angle R = 58^\circ$ e $\angle Q = \angle S = 180^\circ - 58^\circ = 122^\circ$. I lati sono $RS = 9$ e $SP = 5$. Le diagonali sono $PR = 2 \cdot 6 = 12$ e $QS = 2 \cdot 4 = 8$. Le diagonali non sono uguali. Nulla nel teorema dice che lo siano.
:::

## Rette parallele a distanza costante

La parte (a) ha una forma utile per due rette parallele.

::: corollary cor:pgm-parallel-segments (Segmenti paralleli tra rette parallele)
Siano $\ell$ e $m$ rette parallele. Se due rette parallele intersecano $\ell$ in $A$ e $B$, e $m$ in $D$ e $C$, allora $AD = BC$. In particolare, tutti i segmenti perpendicolari a $\ell$ con un estremo su $\ell$ e l'altro su $m$ hanno la stessa lunghezza.
:::

::: proof
Il quadrilatero $ABCD$ ha $AB \parallel DC$, su $\ell$ e $m$, e $AD \parallel BC$. Quindi è un parallelogramma, e il @thm:pgm-properties (a) dà $AD = BC$. Due rette perpendicolari a $\ell$ sono parallele per il @cor:pll-corresponding-parallel, quindi la seconda frase è un caso della prima.
:::

Quindi la lunghezza di un segmento perpendicolare tra $\ell$ e $m$ non dipende da dove lo tracciamo. La chiamiamo distanza tra le due parallele. I binari ferroviari, le righe di un quaderno e i due bordi di un righello sono rette parallele, e il corollario dice che la distanza misurata in un punto è la stessa ovunque.

::: check chk:pgm-properties
1. Nel parallelogramma $ABCD$, $\angle B = 107^\circ$. Trova gli altri tre angoli.
2. Le diagonali di un parallelogramma misurano 10 e 14. Quanto misurano le quattro metà delle diagonali?
3. Nella dimostrazione del @thm:pgm-properties, quale riga usa l'Assioma 6?
:::
