---
title: Soluzioni
source: content/S16-euclidean-geometry/08-circle-theorems/solutions.md
source_hash: "05a2a167"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cir-chords
1. 5. Il piede $M$ della perpendicolare da $O$ è il punto medio della corda, quindi $MB = 12$ e $OM^2 = 13^2 - 12^2 = 25$.
2. @cor:cir-line-twice: una retta e una circonferenza hanno al massimo due punti in comune, qualunque sia il raggio.
3. 9 cm, per la @prop:cir-equal-chords.
:::

::: answer chk:cir-tangents
1. $PO = 13$. Il triangolo $OAP$ ha un angolo retto in $A$ (@thm:cir-tangent-radius), quindi $PO^2 = 5^2 + 12^2 = 169$.
2. Due punti, un punto e nessun punto, per la @prop:cir-line-distance.
3. $50^\circ$. Gli angoli dell'aquilone $OAPB$ in $A$ e $B$ sono angoli retti, e la somma dei suoi quattro angoli è $360^\circ$, quindi $\angle APB = 360^\circ - 90^\circ - 90^\circ - 130^\circ$.
:::

::: answer chk:cir-inscribed
1. $70^\circ$ sull'arco maggiore e $110^\circ$ sull'arco minore, per il @thm:cir-inscribed.
2. $56^\circ$. Per il @cor:cir-semicircle, $\angle ACB = 90^\circ$, quindi $\angle ABC = 90^\circ - 34^\circ$.
3. Nel Caso 3 il centro non è interno al triangolo $ABC$. Quindi gli angoli del triangolo in $A$, $B$ e $C$ non sono somme di angoli alla base, e il calcolo del Caso 2 non vale.
:::

::: answer chk:cir-cyclic
1. $\angle C = 180^\circ - 75^\circ = 105^\circ$ e $\angle D = 180^\circ - 110^\circ = 70^\circ$, per il @thm:cir-cyclic.
2. Sì. L'aquilone è convesso, e $\angle B + \angle D = 90^\circ + 90^\circ = 180^\circ$, quindi è inscrittibile per il @thm:cir-cyclic-converse (applicato alla coppia $B$, $D$).
3. $40^\circ$ dall'altra parte, per il @thm:cir-tangent-chord, e $180^\circ - 40^\circ = 140^\circ$ dalla stessa parte, come nella dimostrazione del @thm:cir-cyclic.
:::

::: answer chk:cir-power
1. $PD = 6 \cdot 4 / 3 = 8$, per il @thm:cir-intersecting-chords.
2. $\sqrt{5 \cdot 20} = 10$, per la @prop:cir-tangent-secant.
3. La potenza è $3^2 - 5^2 = -16$, e $PA \cdot PB = 16$, per la @prop:cir-power.
:::

## Soluzioni degli esercizi

::: solution exr:cir-chord-numbers
Per il @thm:cir-chord-perp, la perpendicolare da $O$ incontra la corda nel suo punto medio, quindi $r^2 = d^2 + (c/2)^2$ per il teorema di Pitagora.

(a) $d^2 = 169 - 25 = 144$, quindi $d = 12$.

(b) $(c/2)^2 = 625 - 49 = 576$, quindi $c/2 = 24$ e $c = 48$.

(c) $r^2 = 36 + 64 = 100$, quindi $r = 10$.
:::

::: solution exr:cir-words
(a) Vero: un diametro è un segmento i cui estremi stanno sulla circonferenza.

(b) Vero, per la definizione di tangente a una circonferenza (@def:cir-tangent).

(c) Vero, per il @thm:cir-chord-perp (a).

(d) Falso. L'angolo alla circonferenza è la metà dell'angolo al centro, quando insistono sullo stesso arco minore (@thm:cir-inscribed).

(e) Falso. Un rombo che non è un quadrato non è inscrittibile (@ex:cir-rectangle-cyclic). I soli parallelogrammi inscrittibili sono i rettangoli (@exr:cir-parallelogram).

(f) Vero. I vertici di un triangolo non sono allineati, quindi vale la @prop:cir-three-points.
:::

::: solution exr:cir-angle-numbers
(a) $\angle ACB = 42^\circ$ per il @thm:cir-inscribed (a). Il punto $D$ sta dalla parte di $AB$ opposto a $O$, quindi $\angle ADB = 180^\circ - 42^\circ = 138^\circ$ per il @thm:cir-inscribed (b).

(b) $\angle AOB = 2 \cdot 62^\circ = 124^\circ$, e $\angle ADB = 180^\circ - 62^\circ = 118^\circ$.

(c) $\angle ACB = 90^\circ$ per il @cor:cir-semicircle, quindi $\angle CBA = 90^\circ - 27^\circ = 63^\circ$.
:::

::: solution exr:cir-cyclic-numbers
(a) Per il @thm:cir-cyclic, $\angle C = 180^\circ - 68^\circ = 112^\circ$ e $\angle D = 180^\circ - 97^\circ = 83^\circ$.

(b) $2x + 3x = 180$, quindi $x = 36$, e gli angoli sono $72^\circ$ e $108^\circ$.

(c) Gli angoli $\angle ABC$ e $\angle CBE$ formano una coppia di angoli adiacenti, quindi $\angle ABC = 106^\circ$. Allora $\angle D = 180^\circ - 106^\circ = 74^\circ$. L'angolo esterno in $B$ è uguale all'angolo interno nel vertice opposto $D$.
:::

::: solution exr:cir-power-numbers
(a) $8 \cdot 3 = 4 \cdot PD$, quindi $PD = 6$, per il @thm:cir-intersecting-chords.

(b) $PB = PA + AB = 16$, quindi $PT^2 = 4 \cdot 16 = 64$ e $PT = 8$, per la @prop:cir-tangent-secant.

(c) $3 \cdot 10 = 5 \cdot PD$, quindi $PD = 6$ e $CD = PD - PC = 1$, per la @prop:cir-secants.
:::

::: solution exr:cir-tangent-numbers
(a) L'angolo $\angle OAP$ è retto (@thm:cir-tangent-radius), quindi $PA^2 = 10^2 - 6^2 = 64$ e $PA = 8$.

(b) Gli angoli dell'aquilone $OAPB$ in $A$ e $B$ sono retti, quindi $\angle AOB = 360^\circ - 180^\circ - 74^\circ = 106^\circ$. L'@exr:cir-tangent-angle dimostra questa regola.
:::

::: solution exr:cir-diameter-longest
Ogni diametro ha lunghezza $2r$. Sia $AB$ una corda che non è un diametro. Allora $O$ non sta sulla retta $AB$ (si veda la dimostrazione del @thm:cir-chord-perp), e $OAB$ è un triangolo. Per la disuguaglianza triangolare (@thm:iso-triangle-inequality), $AB < OA + OB = 2r$.
:::

::: solution exr:cir-parallel-chords
Nel quadrilatero convesso $ABDC$ i lati sono $AB$, $BD$, $DC$ e $CA$, e i quattro vertici stanno sulla circonferenza, quindi è inscrittibile. I suoi angoli opposti in $A$ e $D$ danno $\angle BAC + \angle BDC = 180^\circ$ (@thm:cir-cyclic). Le rette $AB$ e $CD$ sono parallele, e $B$ e $D$ stanno dalla stessa parte della loro trasversale $AC$, per la convessità. Quindi gli angoli coniugati interni hanno somma $180^\circ$: $\angle BAC + \angle ACD = 180^\circ$ (@thm:pll-parallel-alternate con una coppia di angoli adiacenti). Quindi $\angle ACD = \angle BDC$.

I punti $B$ e $D$ stanno dalla stessa parte della retta $AC$, quindi per il @cor:cir-same-arc, $\angle ADC = \angle ABC$. Le rette parallele danno gli angoli alterni uguali $\angle ABC = \angle BCD$ rispetto alla trasversale $BC$, perché $A$ e $D$ stanno da parti opposte di $BC$ (@lem:pgm-diagonals). Quindi $\angle ADC = \angle BCD$.

I triangoli $ACD$ e $BDC$ hanno il lato comune $CD$, $\angle ACD = \angle BDC$ e $\angle ADC = \angle BCD$. Per il criterio ALA (@thm:cgr-asa), con $A \to B$, $C \to D$, $D \to C$, sono congruenti. Quindi $AC = BD$.
:::

::: solution exr:cir-tangent-angle
Per il @thm:cir-equal-tangents (c), la retta $OP$ è l'asse del segmento $AB$; sia $Y$ il punto in cui incontra $AB$, cioè il punto medio. Nel triangolo rettangolo $OAP$ gli angoli in $O$ e $P$ sono acuti, quindi il piede $Y$ della perpendicolare da $A$ è compreso tra $O$ e $P$. Se non fosse così, uno dei triangoli $AYO$ e $AYP$ avrebbe due angoli di almeno $90^\circ$, contro il @cor:pll-one-obtuse. Poiché $Y$ è compreso tra $A$ e $B$, è interno a entrambi gli angoli $\angle AOB$ e $\angle APB$, quindi
$$\angle AOB + \angle APB = (\angle AOY + \angle YOB) + (\angle APY + \angle YPB).$$
Nei triangoli rettangoli $OAP$ e $OBP$ gli angoli acuti hanno somma $90^\circ$ (@cor:pll-angle-facts), quindi $\angle AOP + \angle APO = 90^\circ$ e $\angle BOP + \angle BPO = 90^\circ$. La somma è $180^\circ$.

Se $C$ sta sull'arco maggiore, è dalla parte di $O$, quindi $\angle ACB = \tfrac{1}{2}\angle AOB$ per il @thm:cir-inscribed (a), e $\angle APB = 180^\circ - 2\angle ACB$.
:::

::: solution exr:cir-pitot
La circonferenza tocca $AB$, $BC$, $CD$ e $DA$ in $K$, $L$, $M$ e $N$. Per il @thm:cir-equal-tangents (a), i due segmenti di tangente da ciascun vertice sono uguali: $AK = AN = a$, $BK = BL = b$, $CL = CM = c$ e $DM = DN = d$. Ciascun punto di tangenza sta sul rispettivo lato, quindi $AB = a + b$, $CD = c + d$, $BC = b + c$ e $DA = d + a$. Entrambe le somme $AB + CD$ e $BC + DA$ valgono $a + b + c + d$.
:::

::: solution exr:cir-parallelogram
Un parallelogramma ha angoli opposti uguali, $\angle A = \angle C$ (@thm:pgm-properties). Se è inscrittibile, allora $\angle A + \angle C = 180^\circ$ (@thm:cir-cyclic), quindi $\angle A = \angle C = 90^\circ$, e nello stesso modo $\angle B = \angle D = 90^\circ$. Dunque è un rettangolo.

Sia $ABCD$ un trapezio con $AB \parallel DC$; è convesso. Le rette parallele danno $\angle A + \angle D = 180^\circ$ e $\angle B + \angle C = 180^\circ$, come angoli coniugati interni delle trasversali $AD$ e $BC$. Se $ABCD$ è inscrittibile, allora $\angle A + \angle C = 180^\circ$, quindi $\angle C = \angle D$, e $\angle A = 180^\circ - \angle D = 180^\circ - \angle C = \angle B$. Viceversa, se $\angle A = \angle B$, allora $\angle A + \angle C = \angle B + \angle C = 180^\circ$, e $ABCD$ è inscrittibile per il @thm:cir-cyclic-converse.
:::

::: solution exr:cir-median-right
Il punto $M$ è il punto medio di $AB$, quindi $MA = MB = \tfrac{1}{2}AB = MC$. Quindi $A$, $B$ e $C$ stanno sulla circonferenza di centro $M$ e raggio $MA$, e $AB$ è un suo diametro. Per il @cor:cir-semicircle (a), $\angle ACB = 90^\circ$.
:::

::: solution exr:cir-horizon
Lavoriamo in chilometri, con $2R = 12\,742$. Come nell'@ex:cir-horizon, la distanza dall'orizzonte a un'altezza $h$ è $\sqrt{h(2R + h)}$. Per il faro, $\sqrt{0.045 \cdot 12\,742.045} \approx \sqrt{573.4} \approx 23.9$ km. Per la nave, $\sqrt{0.010 \cdot 12\,742.01} \approx \sqrt{127.4} \approx 11.3$ km. La linea dello sguardo tra le luci deve passare sopra il mare. Alla distanza massima tocca il mare in un punto dell'orizzonte di entrambe le luci, quindi la distanza è circa $23.9 + 11.3 = 35.2$ km.
:::

::: solution exr:cir-common-chord
I centri sono distinti: due circonferenze con lo stesso centro e un punto in comune hanno lo stesso raggio, quindi sono la stessa circonferenza. Il centro $O_1$ è equidistante da $A$ e $B$, perché entrambi stanno sulla prima circonferenza, e lo stesso vale per $O_2$. Per il @thm:iso-perp-bisector, entrambi i centri stanno sull'asse del segmento $AB$. Due punti distinti fissano una retta, quindi la retta $O_1 O_2$ è questo asse.
:::

::: solution exr:cir-altitudes
Gli angoli $\angle BEC$ e $\angle BFC$ sono retti, quindi per il @cor:cir-semicircle (b) i punti $E$ e $F$ stanno sulla circonferenza di diametro $BC$. In un triangolo acutangolo i piedi stanno sui lati, quindi $E$ è compreso tra $A$ e $C$, e $F$ è compreso tra $A$ e $B$.

I punti $E$ e $B$ stanno da parti opposte della retta $CF$. Infatti $F$ è compreso tra $A$ e $B$, quindi $A$ e $B$ stanno da parti opposte, ed $E$ sta sulla semiretta $CA$, quindi sta dalla parte di $A$. Come nella dimostrazione del @thm:cir-cyclic, $\angle FEC + \angle FBC = 180^\circ$. Gli angoli $\angle AEF$ e $\angle FEC$ formano una coppia di angoli adiacenti, quindi $\angle AEF = 180^\circ - \angle FEC = \angle FBC = \angle ABC$.
:::

::: solution exr:cir-arc-locus
Sia $M$ il punto medio di $AB$. È interno alla circonferenza (@lem:cir-inside), quindi la retta $MP$ è una secante, e incontra la circonferenza in un punto $P'$ della semiretta $MP$. Il punto $P'$ sta dalla parte di $AB$ in cui stanno $P$ e $C$ (@lem:prf-ray-one-side), quindi $\angle AP'B = \angle ACB = \angle APB$ per il @cor:cir-same-arc. Se $P \ne P'$, uno dei due è compreso tra $M$ e l'altro, e il ragionamento con l'angolo esterno usato nella dimostrazione del @thm:cir-cyclic-converse mostra che gli angoli in $P$ e $P'$ sono diversi. Quindi $P = P'$.
:::

::: solution exr:cir-tangent-chord-converse
La tangente in $A$ non è la retta $AB$, quindi ha punti da entrambe le parti di $AB$; sia $T'$ uno di essi, dalla parte di $T$. Per il @thm:cir-tangent-chord, $\angle T'AB = \angle ACB = \angle TAB$. Le semirette $AT$ e $AT'$ stanno dalla stessa parte della retta $AB$ e formano lo stesso angolo con $AB$, quindi per l'Assioma 4 (b) sono la stessa semiretta. Quindi $T$ sta sulla tangente in $A$.
:::

::: solution exr:cir-two-tangent-circles
Siano $O_1$ e $O_2$ i centri. Entrambi i raggi $O_1 P$ e $O_2 P$ sono perpendicolari a $\ell$ (@thm:cir-tangent-radius), e le circonferenze stanno da parti opposte di $\ell$, quindi $P$ è compreso tra $O_1$ e $O_2$ su una retta $m \perp \ell$.

Se la retta $AB$ è $m$, allora le tangenti in $A$ e $B$ sono entrambe perpendicolari a $m$, quindi sono parallele. Altrimenti i triangoli $O_1 PA$ e $O_2 PB$ sono isosceli. I loro angoli in $P$ sono angoli opposti al vertice, quindi sono uguali, e lo sono anche gli angoli alla base: $\angle O_1 AP = \angle O_2 BP$. Questi sono angoli alterni per le rette $O_1 A$ e $O_2 B$ e la trasversale $AB$, quindi $O_1 A \parallel O_2 B$ (@thm:pll-alternate-parallel). La tangente in $A$ è perpendicolare a $O_1 A$, quindi è perpendicolare anche a $O_2 B$ (@cor:pll-perp-to-parallel). Anche la tangente in $B$ è perpendicolare a $O_2 B$. Due rette distinte perpendicolari a una stessa retta sono parallele (@cor:pll-corresponding-parallel), quindi basta mostrare che le due tangenti sono rette distinte. La tangente in $A$ incontra la prima circonferenza solo in $A$, e la retta $AB$ contiene anche il punto $P \ne A$ di quella circonferenza, quindi la tangente in $A$ non è la retta $AB$. Una retta passante per $A$ e $B$ è la retta $AB$, quindi la tangente in $A$ non passa per $B$ e non è la tangente in $B$. Quindi le tangenti sono distinte, e sono parallele.
:::

::: solution exr:cir-all-isosceles
(a) Per il @thm:cir-inscribed, un angolo alla circonferenza è la metà della misura dell'arco su cui insiste. Gli angoli uguali $\angle BAP$ e $\angle CAP$ insistono sugli archi $BP$ e $CP$ che non contengono $A$, quindi questi archi hanno misure uguali. Entrambi sono minori di $180^\circ$, perché ciascun angolo è la metà di $\angle A < 180^\circ$, quindi sono archi minori con angoli al centro uguali $\angle BOP = \angle COP$. Per la @prop:cir-equal-chords, $PB = PC$, e per il @thm:iso-perp-bisector, $P$ sta sull'asse del segmento $BC$.

La bisettrice in $A$ e l'asse di $BC$ sono rette distinte. Se fossero la stessa retta, $A$ starebbe sull'asse di $BC$ e $AB = AC$. Due rette distinte si incontrano al massimo una volta, quindi $P$ è il punto in cui si incontrano, il punto $P$ del @pit:cgr-all-isosceles.

(b) Il segmento $BC$ incontra la retta $AP$ in $D$, quindi $B$ e $C$ stanno da parti opposte della retta $AP$. Entrambi stanno sulla circonferenza, quindi, come nella dimostrazione del @thm:cir-cyclic con la corda $AP$, $\angle ABP + \angle ACP = 180^\circ$. Se fossero entrambi angoli retti, i triangoli $ABP$ e $ACP$ avrebbero un angolo retto in $B$ e $C$, angoli uguali in $A$ e il lato comune $AP$. Per il criterio AAL (@thm:pll-aas) sarebbero congruenti, e $AB = AC$.

(c) Per il punto (b), uno dei due angoli è ottuso e l'altro è acuto. Diamo i nomi ai punti in modo che $\angle ABP > 90^\circ > \angle ACP$.

Il piede $E$ non è $B$, perché $\angle ABP \ne 90^\circ$. Se $E$ stesse sulla semiretta $BA$, il triangolo $PBE$ avrebbe un angolo retto in $E$ e l'angolo ottuso $\angle PBE = \angle PBA$ in $B$, contro il @cor:pll-one-obtuse. Quindi $E$ sta sulla semiretta opposta a $BA$: appartiene alla retta $AB$ oltre $B$, fuori dal lato $AB$.

Il piede $F$ non è $C$, perché $\angle ACP \ne 90^\circ$, e non è $A$, perché $\angle PAC = \tfrac{1}{2}\angle A < 90^\circ$. Se $F$ stesse oltre $C$, il triangolo $PCF$ avrebbe un angolo retto in $F$ e l'angolo $\angle PCF = 180^\circ - \angle ACP > 90^\circ$ in $C$. Se $F$ stesse oltre $A$, il triangolo $PAF$ avrebbe un angolo retto in $F$ e l'angolo $\angle PAF = 180^\circ - \angle PAC > 90^\circ$ in $A$. Entrambi sono impossibili, quindi $F$ è compreso tra $A$ e $C$, sul suo lato.

Dunque nel passo 4 della dimostrazione errata, $AC = AF + FC$ ma $AB = AE - EB$, e la conclusione non vale.
:::

::: solution exr:cir-power-line
Il punto $P$ sta sulla retta $AB$ ma non è compreso tra $A$ e $B$, quindi per il @lem:cir-inside è esterno a entrambe le circonferenze. Siano $PT_1$ e $PT_2$ i segmenti di tangente alle due circonferenze. Per la @prop:cir-tangent-secant, $PT_1^2 = PA \cdot PB$ e $PT_2^2 = PA \cdot PB$. Quindi $PT_1 = PT_2$.

Una tangente comune tocca le circonferenze in $T_1$ e $T_2$, e incontra la retta $AB$ in $M$. Ciascun punto di una tangente diverso dal punto di tangenza è esterno alla rispettiva circonferenza, quindi $M$ non è compreso tra $A$ e $B$, per il @lem:cir-inside. Se $M$ fosse $A$, allora $A$ starebbe su entrambe le tangenti e sarebbe quindi il punto di tangenza di ciascuna, e $T_1 = T_2 = A$; escludiamo questo caso. Quindi per la prima parte, $MT_1 = MT_2$. Poiché $T_1 \ne T_2$ stanno su una retta passante per $M$, e $M$ è equidistante da loro, $M$ è il punto medio di $T_1 T_2$.
:::
