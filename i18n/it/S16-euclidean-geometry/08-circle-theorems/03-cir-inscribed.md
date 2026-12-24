---
title: Il teorema dell'angolo alla circonferenza
source: content/S16-euclidean-geometry/08-circle-theorems/03-cir-inscribed.md
source_hash: "6b29b392"
translator: agent
reviewed_by: ""
---

Due punti $A$ e $B$ di una circonferenza la dividono in due parti, una per parte rispetto alla retta $AB$. Per parlare di angoli sulla circonferenza, diamo un nome a queste parti e assegniamo loro una misura.

::: definition def:cir-arc (Arco e sua misura)
Siano $A$ e $B$ due punti di una circonferenza di centro $O$. I punti $A$ e $B$, insieme ai punti della circonferenza situati da una parte della retta $AB$, formano un **arco** $AB$. I punti dall'altra parte danno il secondo arco $AB$.

Se $AB$ è un diametro, entrambi gli archi sono semicirconferenze e la misura di ciascuno è $180^\circ$. Altrimenti l'arco dalla parte di $AB$ opposto a $O$ è l'arco minore, di misura $\angle AOB$, e l'arco dalla parte di $O$ è l'arco maggiore, di misura $360^\circ - \angle AOB$.
:::

Per dire quale dei due archi intendiamo, indichiamo un punto su di esso: l'arco $ACB$ è l'arco $AB$ che contiene $C$. I due archi $AB$ hanno misure la cui somma è $360^\circ$, come gli angoli attorno a un punto.

::: definition def:cir-inscribed-angle (Angolo alla circonferenza)
Siano $A$, $B$ e $C$ tre punti di una circonferenza. L'angolo $\angle ACB$ è un **angolo alla circonferenza**. Insiste sull'arco $AB$ che non contiene $C$.
:::

L'angolo al centro $\angle AOB$ e l'angolo alla circonferenza $\angle ACB$ guardano la stessa corda $AB$, uno dal centro e l'altro da un punto della circonferenza. Il teorema dice come sono legati.

::: theorem thm:cir-inscribed (Teorema dell'angolo alla circonferenza)
Siano $A$, $B$ e $C$ tre punti di una circonferenza di centro $O$, e supponi che $O$ non stia sulla retta $AB$.

(a) Se $C$ e $O$ stanno dalla stessa parte della retta $AB$, allora $\angle ACB = \tfrac{1}{2} \angle AOB$.

(b) Se $C$ e $O$ stanno da parti opposte della retta $AB$, allora $\angle ACB = 180^\circ - \tfrac{1}{2} \angle AOB$.

In entrambi i casi, un angolo alla circonferenza è la metà della misura dell'arco su cui insiste.
:::

L'ultima frase segue da (a) e (b). In (a) l'angolo insiste sull'arco dalla parte opposta a $O$, cioè l'arco minore, di misura $\angle AOB$. In (b) insiste sull'arco maggiore, di misura $360^\circ - \angle AOB$, e la metà di questa è $180^\circ - \tfrac{1}{2}\angle AOB$.

## La dimostrazione

Sia $D$ l'altro estremo del diametro per $C$, in modo che $O$ sia il punto medio di $CD$. Dimostriamo (a) in tre casi: il centro sta su un lato dell'angolo $\angle ACB$, dentro l'angolo, o fuori dall'angolo (@fig:cir-inscribed).

::: figure fig:cir-inscribed {fig=s16-cir-inscribed width=1.0}
I tre casi del teorema dell'angolo alla circonferenza. (a) Il centro $O$ sta sul lato $CB$, e $\angle AOB$ è un angolo esterno del triangolo isoscele $OAC$. (b) Il centro è dentro l'angolo $\angle ACB$; i tre triangoli isosceli hanno angoli alla base $x$, $y$ e $z$. (c) Il centro è fuori dall'angolo; $D$ è l'altro estremo del diametro per $C$.
:::

*Caso 1: il centro sta su un lato.* Supponi che $O$ stia sulla semiretta $CB$. La retta $CB$ incontra la circonferenza solo in $C$ e $B$, per il @cor:cir-line-twice, quindi $B = D$ e $O$ è compreso tra $C$ e $B$. Il triangolo $OAC$ ha $OA = OC$, quindi $\angle OAC = \angle OCA$ per il @thm:cgr-base-angles; chiama questo angolo $x$. L'angolo $\angle AOB$ è un angolo esterno del triangolo $OAC$ in $O$, quindi per il @cor:pll-exterior-angle, $\angle AOB = x + x = 2x$. Poiché $\angle ACB = \angle ACO = x$, si ha $\angle ACB = \tfrac{1}{2}\angle AOB$.

Il Caso 1 dà un fatto che useremo ancora due volte. Per ogni punto $X$ della circonferenza diverso da $C$ e $D$,
$$\angle XCD = \tfrac{1}{2} \angle XOD. \qquad (*)$$

*Caso 2: il centro è dentro l'angolo.* Per la definizione di interno, $O$ sta dalla parte di $CA$ dove c'è $B$, e dalla parte di $CB$ dove c'è $A$. Per l'ipotesi di (a), $O$ sta anche dalla parte di $AB$ dove c'è $C$. Quindi $O$ è interno a ciascuno dei tre angoli del triangolo $ABC$, e l'Assioma 4(c) divide ciascuno in due. I triangoli $OBC$, $OCA$ e $OAB$ sono isosceli; chiamiamo $x$, $y$ e $z$ i loro angoli alla base, come nella @fig:cir-inscribed (b). Allora
$$\angle A = y + z, \qquad \angle B = z + x, \qquad \angle C = x + y.$$
La somma degli angoli di $ABC$ è $180^\circ$ (@thm:pll-angle-sum), quindi $2x + 2y + 2z = 180^\circ$ e $x + y = 90^\circ - z$. La somma degli angoli di $OAB$ dà $\angle AOB = 180^\circ - 2z$. Perciò
$$\angle ACB = x + y = 90^\circ - z = \tfrac{1}{2}\angle AOB.$$

*Caso 3: il centro è fuori dall'angolo.* Anzitutto, $A$ e $B$ stanno dalla stessa parte della retta $CD$. Supponi il contrario. Allora il segmento $AB$ incontra la retta $CD$ in un punto $Y$. Per il @lem:cir-inside, $Y$ è interno alla circonferenza, perché è compreso tra $A$ e $B$, e allora $Y$ è compreso tra $C$ e $D$, di nuovo per il @lem:cir-inside. Quindi $Y$ sta sulla semiretta $CO$. Ma $Y$ è compreso tra $A$ e $B$, quindi per il @lem:prf-ray-one-side è interno all'angolo $\angle ACB$, e lo è anche ogni punto della semiretta $CY$ diverso da $C$, tra cui il punto $O$. Questo contraddice l'ipotesi del caso.

Gli angoli $\angle ACD$ e $\angle BCD$ non sono uguali, perché altrimenti le semirette $CA$ e $CB$ sarebbero la stessa semiretta (Assioma 4(b)). Scegli i nomi in modo che $\angle BCD < \angle ACD$, come nella @fig:cir-inscribed (c). Le semirette $CA$ e $CB$ stanno dalla stessa parte della retta $CD$, quindi per l'assioma del goniometro la semiretta $CB$ è interna all'angolo $\angle ACD$, e
$$\angle ACB = \angle ACD - \angle BCD = \tfrac{1}{2}\angle AOD - \tfrac{1}{2}\angle BOD,$$
per $(*)$. Allo stesso modo, $\angle BOD < \angle AOD$ e $A$ e $B$ stanno dalla stessa parte della retta $OD$, che è la retta $CD$. Quindi la semiretta $OB$ è interna a $\angle AOD$, e $\angle AOD - \angle BOD = \angle AOB$. Quindi $\angle ACB = \tfrac{1}{2}\angle AOB$, e (a) è dimostrato.

*Parte (b).* Ora $C$ e $O$ stanno da parti opposte della retta $AB$, come nella @fig:cir-far-side. Il segmento $CO$ incontra la retta $AB$ in un punto $X$, per l'Assioma 3. Poiché $X$ è compreso tra $C$ e $O$, si ha $OX < OC = r$, quindi $X$ è interno alla circonferenza e per il @lem:cir-inside è compreso tra $A$ e $B$. Quindi $X$ è interno all'angolo $\angle ACB$ e interno all'angolo $\angle AOB$. Il punto $D$ sta sulla semiretta $CX$, che è la semiretta $CO$, quindi anche $D$ è interno a $\angle ACB$, e per $(*)$
$$\angle ACB = \angle ACD + \angle DCB = \tfrac{1}{2}\angle AOD + \tfrac{1}{2}\angle DOB.$$
La semiretta $OD$ è opposta alla semiretta $OC$, e $X$ sta su $OC$. Quindi $\angle AOD$ e $\angle AOX$ formano una coppia di angoli adiacenti, e così $\angle DOB$ e $\angle XOB$. Perciò
$$\angle AOD + \angle DOB = (180^\circ - \angle AOX) + (180^\circ - \angle XOB) = 360^\circ - \angle AOB,$$
e $\angle ACB = 180^\circ - \tfrac{1}{2}\angle AOB$.

::: figure fig:cir-far-side {fig=s16-cir-far-side width=0.42}
Parte (b): $C$ e $O$ stanno da parti opposte rispetto ad $AB$. Il segmento $CO$ attraversa $AB$ in $X$, e $\angle ACB = \tfrac{1}{2}\angle AOD + \tfrac{1}{2}\angle DOB$.
:::

::: pitfall pit:cir-one-case (Una dimostrazione per un solo disegno)
Molti libri dimostrano il teorema dell'angolo alla circonferenza con il disegno del Caso 2 e si fermano lì. I triangoli isosceli del Caso 2 non funzionano nel Caso 3: il centro non è interno al triangolo $ABC$, e gli angoli del triangolo non sono somme degli angoli alla base. Una dimostrazione tratta da un solo disegno copre soltanto le posizioni di quel disegno. Prima di concludere una dimostrazione, chiediti se i punti possono stare in un ordine diverso, come nel @pit:cgr-all-isosceles.
:::

## Due corollari

Quando $O$ sta sulla retta $AB$, la corda $AB$ è un diametro e il teorema non si applica. Questo caso ha un risultato a parte. In Euclide è la Proposizione 31 del Libro III, e in molti paesi si chiama teorema di Talete.

::: corollary cor:cir-semicircle (L'angolo in una semicirconferenza)
(a) Se $AB$ è un diametro di una circonferenza e $C$ è un altro punto della circonferenza, allora $\angle ACB = 90^\circ$.

(b) Viceversa, se $\angle ACB = 90^\circ$, allora $C$ sta sulla circonferenza di diametro $AB$.
:::

La @fig:cir-same-arc (b) mostra la parte (a), e la @fig:cir-same-arc (a) mostra il corollario successivo.

::: figure fig:cir-same-arc {fig=s16-cir-same-arc width=0.85}
(a) Gli angoli in $C$ e $D$ insistono sullo stesso arco $AB$, quindi sono uguali. (b) L'angolo in una semicirconferenza: $AB$ è un diametro, e $\angle ACB = 90^\circ$.
:::

::: proof
(a) Il centro $O$ è il punto medio di $AB$, quindi è interno all'angolo $\angle ACB$, e $\angle ACB = \angle ACO + \angle OCB$ (@fig:cir-same-arc (b)). I triangoli $OAC$ e $OBC$ sono isosceli, quindi $\angle ACO = \angle A$ e $\angle OCB = \angle B$. Quindi $\angle ACB = \angle A + \angle B$. Con la somma degli angoli $\angle A + \angle B + \angle ACB = 180^\circ$, ciò dà $2\angle ACB = 180^\circ$.

(b) Sia $M$ il punto medio di $AB$. Per l'assioma del righello esiste un punto $E$ sulla semiretta opposta a $MC$ tale che $ME = MC$. Le diagonali $AB$ e $CE$ del quadrilatero $ACBE$ si dimezzano a vicenda in $M$, quindi è un parallelogramma per il @thm:pgm-tests (c). Un parallelogramma con un angolo retto ha quattro angoli retti, per il @thm:pgm-properties, quindi $ACBE$ è un rettangolo. Per il @thm:pgm-rectangle-rhombus (a) le sue diagonali sono uguali, $CE = AB$. Quindi $MC = \tfrac{1}{2}CE = \tfrac{1}{2}AB = MA$, e $C$ sta sulla circonferenza di centro $M$ e raggio $MA$.
:::

La parte (b) dice che il punto medio dell'ipotenusa di un triangolo rettangolo è equidistante dai tre vertici. Un falegname verifica un taglio semicircolare con una squadretta. Appoggia la punta ad angolo retto dentro il taglio, con i due lati che passano per gli estremi del taglio. Per la parte (b), la punta sta allora sulla circonferenza che ha i due estremi come diametro. Se la punta tocca la curva in ogni posizione, il taglio è una vera semicirconferenza.

::: corollary cor:cir-same-arc (Angoli sullo stesso arco)
Siano $A$, $B$, $C$ e $D$ quattro punti di una circonferenza, con $C$ e $D$ dalla stessa parte della retta $AB$. Allora $\angle ACB = \angle ADB$.
:::

::: proof
Se $AB$ è un diametro, entrambi gli angoli sono $90^\circ$, per il @cor:cir-semicircle. Altrimenti, se $C$ e $D$ stanno dalla parte di $O$, entrambi gli angoli sono $\tfrac{1}{2}\angle AOB$, per il @thm:cir-inscribed (a). Se stanno dall'altra parte, entrambi valgono $180^\circ - \tfrac{1}{2}\angle AOB$, per il @thm:cir-inscribed (b).
:::

Questo risponde alla domanda iniziale. Nella @fig:cir-opening i punti $C_1$, $C_2$ e $C_3$ stanno dalla stessa parte di $AB$, quindi la vedono sotto lo stesso angolo. Il punto $D$ sta dall'altra parte, e il suo angolo è $180^\circ$ meno dei loro.

::: example ex:cir-angles (Trovare angoli)
In una circonferenza di centro $O$, la corda $AB$ ha $\angle AOB = 100^\circ$. Un punto $C$ sull'arco maggiore dà $\angle ACB = 50^\circ$, e un punto $D$ sull'arco minore dà $\angle ADB = 180^\circ - 50^\circ = 130^\circ$. Nel verso opposto: se un angolo alla circonferenza sull'arco minore di una corda $PQ$ è $35^\circ$, allora l'angolo al centro di $PQ$ è $70^\circ$.
:::

::: check chk:cir-inscribed
1. La corda $AB$ ha l'angolo al centro $\angle AOB = 140^\circ$. Trova $\angle ACB$ quando $C$ sta sull'arco maggiore, e quando $C$ sta sull'arco minore.
2. $AB$ è un diametro, $C$ sta sulla circonferenza, e $\angle CAB = 34^\circ$. Trova $\angle ABC$.
3. Nel Caso 3 della dimostrazione, perché non possiamo usare i tre triangoli isosceli del Caso 2?
:::
