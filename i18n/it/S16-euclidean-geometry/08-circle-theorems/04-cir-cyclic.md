---
title: Quadrilateri inscrittibili
source: content/S16-euclidean-geometry/08-circle-theorems/04-cir-cyclic.md
source_hash: "573df91b"
translator: agent
reviewed_by: ""
---

Per la @prop:cir-three-points, i tre vertici di ogni triangolo stanno su una circonferenza. Quattro punti non è detto che stiano su una circonferenza: la circonferenza per tre di loro può non passare per il quarto. Un quadrilatero i cui quattro vertici stanno su una circonferenza ha una proprietà particolare.

::: definition def:cir-cyclic (Quadrilatero inscrittibile)
Un **quadrilatero inscrittibile** è un quadrilatero convesso i cui quattro vertici stanno su una circonferenza.
:::

::: theorem thm:cir-cyclic (Angoli opposti di un quadrilatero inscrittibile)
In un quadrilatero inscrittibile $ABCD$, gli angoli opposti hanno somma $180^\circ$:
$$\angle A + \angle C = 180^\circ \quad \text{e} \quad \angle B + \angle D = 180^\circ.$$
:::

La @fig:cir-cyclic (a) mostra un quadrilatero inscrittibile con i suoi angoli in $A$ e $C$.

::: figure fig:cir-cyclic {fig=s16-cir-cyclic width=0.85}
(a) Un quadrilatero inscrittibile $ABCD$: $\angle A + \angle C = 180^\circ$. (b) La dimostrazione dell'inverso. La circonferenza per $A$, $B$ e $D$ incontra la retta $AC$ di nuovo in $C'$, e $C$ è esterno alla circonferenza. Allora $\angle BC'D > \angle BCD$.
:::

::: proof
Il quadrilatero è convesso, quindi per il @lem:pgm-diagonals i vertici $A$ e $C$ stanno da parti opposte della retta $BD$. Se il centro $O$ sta sulla retta $BD$, allora $BD$ è un diametro, e $\angle A = \angle C = 90^\circ$ per il @cor:cir-semicircle. Altrimenti $O$ sta dalla parte di uno dei due vertici; scegli i nomi in modo che sia dalla parte di $C$. Per il @thm:cir-inscribed, $\angle C = \angle BCD = \tfrac{1}{2}\angle BOD$ e $\angle A = \angle BAD = 180^\circ - \tfrac{1}{2}\angle BOD$. Quindi $\angle A + \angle C = 180^\circ$. I quattro angoli di un quadrilatero convesso hanno somma $360^\circ$ (@thm:pll-polygon-sum), quindi anche $\angle B + \angle D = 180^\circ$.
:::

La dimostrazione usa un solo fatto riguardo a $A$ e $C$: sono punti della circonferenza da parti opposte della retta $BD$. Quindi per due punti qualsiasi di questo tipo, $\angle BAD + \angle BCD = 180^\circ$. Un'altra forma del teorema: un angolo esterno di un quadrilatero inscrittibile è uguale all'angolo interno nel vertice opposto. Infatti l'angolo esterno in $A$ è $180^\circ - \angle A$, e questo è $\angle C$.

L'inverso è un criterio perché quattro punti stiano su una circonferenza.

::: theorem thm:cir-cyclic-converse (Un criterio per un quadrilatero inscrittibile)
Se un quadrilatero convesso $ABCD$ ha $\angle A + \angle C = 180^\circ$, allora è inscrittibile.
:::

::: proof
Prendi la circonferenza per $A$, $B$ e $D$ (@prop:cir-three-points), di centro $O$. Mostriamo che $C$ le appartiene. Per il @lem:pgm-diagonals, le diagonali si incontrano in un punto $M$ che è compreso tra $A$ e $C$ e tra $B$ e $D$. Per il @lem:cir-inside, $M$ è interno alla circonferenza. Quindi la retta $AC$ è una secante (@prop:cir-line-distance) e interseca la circonferenza in $A$ e in un secondo punto $C'$, con $M$ compreso tra $A$ e $C'$. I punti $C$ e $C'$ stanno entrambi sulla semiretta da $M$ opposta a $MA$, quindi per il @lem:prf-ray-one-side stanno dalla parte della retta $BD$ opposta ad $A$.

I punti $A$ e $C'$ stanno sulla circonferenza e da parti opposte della retta $BD$, quindi, come nella dimostrazione del @thm:cir-cyclic, $\angle BC'D = 180^\circ - \angle A = \angle BCD$.

Supponi che $C \ne C'$. Entrambi i punti stanno sulla stessa semiretta da $M$, quindi uno dei due è compreso tra $M$ e l'altro. Diciamo che $C'$ è compreso tra $M$ e $C$, come nella @fig:cir-cyclic (b). L'angolo $\angle BC'M$ è un angolo esterno del triangolo $BC'C$, quindi è maggiore dell'angolo interno non adiacente $\angle BCC'$, per il @thm:pll-exterior-inequality. Allo stesso modo $\angle DC'M > \angle DCC'$. Il punto $M$ è compreso tra $B$ e $D$, quindi è interno a entrambi gli angoli $\angle BC'D$ e $\angle BCD$. Sommando si ottiene
$$\angle BC'D = \angle BC'M + \angle MC'D > \angle BCM + \angle MCD = \angle BCD.$$
Questo contraddice $\angle BC'D = \angle BCD$. Se $C$ è compreso tra $M$ e $C'$, lo stesso ragionamento con $C$ e $C'$ scambiati dà $\angle BCD > \angle BC'D$, di nuovo una contraddizione. Quindi $C = C'$, e $C$ appartiene alla circonferenza.
:::

::: example ex:cir-rectangle-cyclic (Quali quadrilateri sono inscrittibili)
Un rettangolo ha $\angle A + \angle C = 90^\circ + 90^\circ = 180^\circ$, quindi è inscrittibile per il @thm:cir-cyclic-converse. La sua circonferenza ha come centro il punto d'incontro delle diagonali. Un rombo che non è un quadrato ha $\angle A = \angle C \ne 90^\circ$, quindi $\angle A + \angle C \ne 180^\circ$, e per il @thm:cir-cyclic non è inscrittibile. Un parallelogramma è inscrittibile solo se è un rettangolo (@exr:cir-parallelogram).
:::

## L'angolo tra una tangente e una corda

Sia $B$ un punto della circonferenza che si avvicina a un punto fisso $A$. La retta $AB$ ruota e si avvicina sempre più alla tangente in $A$. Quindi si può intuire che l'angolo tra la tangente in $A$ e una corda $AB$ si comporti come un angolo alla circonferenza su $AB$. L'intuizione è giusta.

::: theorem thm:cir-tangent-chord (L'angolo tra una tangente e una corda)
Sia $AB$ una corda di una circonferenza, e sia $T$ un punto della tangente in $A$ diverso da $A$. Sia $C$ un punto della circonferenza dalla parte opposta della retta $AB$ rispetto a $T$. Allora $\angle TAB = \angle ACB$.
:::

La @fig:cir-tangent-chord mostra i due angoli uguali.

::: figure fig:cir-tangent-chord {fig=s16-cir-tangent-chord width=0.5}
La tangente in $A$ e la corda $AB$ formano l'angolo $\angle TAB$. È uguale all'angolo alla circonferenza $\angle ACB$ dalla parte opposta di $AB$. Entrambi valgono $90^\circ - z$, dove $z$ è un angolo alla base del triangolo isoscele $OAB$.
:::

::: proof
Per il @thm:cir-tangent-radius, $\angle TAO = 90^\circ$. Per il @rem:cir-one-side, $B$ e $O$ stanno dalla stessa parte della tangente.

Se $AB$ è un diametro, allora $\angle TAB = 90^\circ$, e $\angle ACB = 90^\circ$ per il @cor:cir-semicircle.

Altrimenti il triangolo $OAB$ è isoscele; sia $z$ il suo angolo alla base, quindi $\angle OAB = z$ e $\angle AOB = 180^\circ - 2z$.

Supponi che $O$ stia dalla parte di $AB$ dove c'è $C$, come nella @fig:cir-tangent-chord. Le semirette $AB$ e $AO$ stanno dalla stessa parte della tangente, quindi una delle due è interna all'angolo che l'altra forma con $AT$. Se la semiretta $AO$ fosse interna a $\angle TAB$, allora $O$ starebbe dalla parte di $AB$ dove c'è $T$. Quindi la semiretta $AB$ è interna a $\angle TAO$, e $\angle TAB = 90^\circ - z$. Per il @thm:cir-inscribed (a), $\angle ACB = \tfrac{1}{2}(180^\circ - 2z) = 90^\circ - z$.

Supponi che $O$ stia dalla parte di $AB$ dove c'è $T$. Allora $O$ è interno all'angolo $\angle TAB$: sta dalla parte di $AB$ dove c'è $T$, e dalla parte della tangente dove c'è $B$. Quindi $\angle TAB = 90^\circ + z$. Per il @thm:cir-inscribed (b), $\angle ACB = 180^\circ - \tfrac{1}{2}(180^\circ - 2z) = 90^\circ + z$.

In ogni caso $\angle TAB = \angle ACB$.
:::

Euclide dimostra questo teorema come Libro III, Proposizione 32. Nel linguaggio degli archi: l'angolo tra una tangente e una corda è metà dell'arco che l'angolo intercetta.

::: check chk:cir-cyclic
1. Nel quadrilatero inscrittibile $ABCD$, $\angle A = 75^\circ$ e $\angle B = 110^\circ$. Trova $\angle C$ e $\angle D$.
2. Un aquilone $ABCD$ ha $AB = AD$, $CB = CD$, e angoli retti in $B$ e $D$. È inscrittibile?
3. La tangente in $A$ forma un angolo di $40^\circ$ con la corda $AB$. Trova l'angolo alla circonferenza su $AB$ dalla parte opposta della corda rispetto a questo angolo, e quello dalla stessa parte.
:::
