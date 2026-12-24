---
title: Soluzioni
source: content/S19-trigonometry/04-sine-cosine-laws/solutions.md
source_hash: "54f6a6e7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:law-obtuse
1. $\sin 135^\circ = \sin 45^\circ = \frac{\sqrt2}{2}$ e $\cos 150^\circ = -\cos 30^\circ = -\frac{\sqrt3}{2}$.
2. $\sin 155^\circ = \sin 25^\circ \approx 0.4226$ e $\cos 155^\circ = -\cos 25^\circ \approx -0.9063$.
3. $\sin \theta = \frac{\sqrt2}{2}$ per $\theta = 45^\circ$ e $\theta = 135^\circ$. $\cos \theta = -\frac12$ solo per $\theta = 120^\circ$.
:::

::: answer chk:law-sines
1. L'area è $\frac12 \cdot 6 \cdot 9 \sin 150^\circ = 27 \cdot \frac12 = 13.5$.
2. $B = 180^\circ - 35^\circ - 100^\circ = 45^\circ$, quindi $b = \frac{10 \sin 45^\circ}{\sin 35^\circ} \approx 12.33$.
3. Per il @thm:law-sines-circle i lati sono $2R \sin 30^\circ = 5$, $2R \sin 60^\circ = 5\sqrt3$ e $2R \sin 90^\circ = 10$.
:::

::: answer chk:law-cosines
1. $a^2 = 25 + 64 - 80 \cos 60^\circ = 49$, quindi $a = 7$.
2. L'angolo maggiore è opposto al lato 13: $\cos C = \frac{49 + 64 - 169}{112} = -\frac12$, quindi $C = 120^\circ$.
3. $11^2 = 121 > 6^2 + 9^2 = 117$, quindi l'angolo opposto a 11 ha coseno negativo e il triangolo è ottusangolo.
:::

::: answer chk:law-solving
1. $h = 10 \sin 50^\circ \approx 7.66$. Per $a = 8$, $h < a < b$, quindi ci sono due triangoli. Per $a = 7$, $a < h$, quindi non ce n'è nessuno.
2. $\cos A = \frac{64 + 81 - 49}{144} = \frac23$, quindi $A \approx 48.19^\circ$. $\cos B = \frac{81 + 49 - 64}{126} = \frac{11}{21}$, quindi $B \approx 58.41^\circ$. Poi $C \approx 73.40^\circ$.
3. Qui $A$ è ottuso e $a > b$, quindi c'è un solo triangolo. $\sin B = \frac{10 \sin 120^\circ}{14} \approx 0.6186$, e $B$ è acuto, quindi $B \approx 38.21^\circ$. Poi $C \approx 21.79^\circ$ e $c = \frac{14 \sin C}{\sin 120^\circ} \approx 6.00$. Il teorema del coseno conferma $c = 6$: $196 = 100 + 36 + 60$.
:::

## Esercizi

::: solution exr:law-supplement
(a) $\sin 160^\circ = \sin 20^\circ \approx 0.3420$, $\cos 160^\circ = -\cos 20^\circ \approx -0.9397$ e $\tan 160^\circ \approx \frac{0.3420}{-0.9397} \approx -0.3640$.

(b) Il seno è $\frac{\sqrt3}{2}$ per $60^\circ$ e $120^\circ$. Il coseno è $-\frac{\sqrt2}{2}$ solo per $135^\circ$.
:::

::: solution exr:law-area-one
L'area è $\frac12 \cdot 8 \cdot 11 \sin 140^\circ = 44 \sin 40^\circ \approx 28.28$.
:::

::: solution exr:law-aas
$C = 180^\circ - 48^\circ - 75^\circ = 57^\circ$. Poi $b = \frac{9 \sin 75^\circ}{\sin 48^\circ} \approx 11.70$ e $c = \frac{9 \sin 57^\circ}{\sin 48^\circ} \approx 10.16$.
:::

::: solution exr:law-sas-exact
$a^2 = 9 + 64 - 48 \cos 60^\circ = 73 - 24 = 49$, quindi $a = 7$. Il triangolo con lati 5, 7 e 8 del @chk:law-cosines ha anch'esso l'angolo $60^\circ$ opposto al lato 7.
:::

::: solution exr:law-sss-exact
L'angolo maggiore è opposto al lato 7: $\cos C = \frac{9 + 25 - 49}{30} = -\frac12$, quindi $C = 120^\circ$.
:::

::: solution exr:law-type
Confronta il quadrato del lato più lungo con la somma dei quadrati degli altri due. (a) $81 < 36 + 49 = 85$: acutangolo. (b) $169 = 25 + 144$: rettangolo. (c) $64 > 16 + 36 = 52$: ottusangolo.
:::

::: solution exr:law-tree
L'angolo in $T$ è $180^\circ - 62^\circ - 48^\circ = 70^\circ$. Il lato $AT$ è opposto a $B$, quindi $AT = \frac{150 \sin 48^\circ}{\sin 70^\circ} \approx 118.63$ m. La larghezza è $AT \sin 62^\circ \approx 104.74$ m.
:::

::: solution exr:law-across
$AB^2 = 420^2 + 380^2 - 2 \cdot 420 \cdot 380 \cos 65^\circ \approx 185900$, quindi $AB \approx 431.2$ m.
:::

::: solution exr:law-circumradius
Sia $c = 9$. Allora $\cos C = \frac{49 + 64 - 81}{112} = \frac27$, e $\sin C = \sqrt{1 - \frac{4}{49}} = \frac{3\sqrt5}{7}$. Per il @thm:law-sines-circle,
$$ R = \frac{c}{2 \sin C} = \frac{9 \cdot 7}{6\sqrt5} = \frac{21}{2\sqrt5} = \frac{21\sqrt5}{10} \approx 4.70 . $$
:::

::: solution exr:law-count
Qui $h = 12 \sin 40^\circ \approx 7.71$. (a) $a = 7 < h$: nessuno. (b) $h < 9 < 12$: due. (c) $15 \ge 12$: uno. (d) $A$ è ottuso e $a = 4 \le 5 = b$: nessuno.
:::

::: solution exr:law-parallelogram
I due angoli del parallelogramma sono $60^\circ$ e $120^\circ$. Ogni diagonale è il terzo lato di un triangolo con lati 6 e 10. Quindi le diagonali sono $\sqrt{36 + 100 - 120 \cos 60^\circ} = \sqrt{76} \approx 8.72$ e $\sqrt{36 + 100 - 120 \cos 120^\circ} = \sqrt{196} = 14$.
:::

::: solution exr:law-ships
Dopo 2 ore le navi si trovano a 36 km e 48 km dal porto. L'angolo tra le loro rotte è $155^\circ - 40^\circ = 115^\circ$. Quindi la loro distanza è $\sqrt{36^2 + 48^2 - 2 \cdot 36 \cdot 48 \cos 115^\circ} \approx 71.14$ km.
:::

::: solution exr:law-area-angles
Per il teorema dei seni, $b = \frac{a \sin B}{\sin A}$. Sostituisci questo valore nell'area $\frac12 ab \sin C$ della @prop:law-area:
$$ \frac12 a \cdot \frac{a \sin B}{\sin A} \cdot \sin C = \frac{a^2 \sin B \sin C}{2 \sin A} . $$
:::

::: solution exr:law-projection
Per il @cor:law-cos-angle,
$$ b \cos C + c \cos B = \frac{a^2 + b^2 - c^2}{2a} + \frac{c^2 + a^2 - b^2}{2a} = \frac{2a^2}{2a} = a . $$
Quando $B$ e $C$ sono acuti, il piede $H$ dell'altezza da $A$ cade tra $B$ e $C$. Allora $CH = b \cos C$ e $HB = c \cos B$, e la loro somma è $a$.
:::

::: hint exr:law-heron
Scrivi $1 - \cos C = \frac{2ab - a^2 - b^2 + c^2}{2ab} = \frac{c^2 - (a - b)^2}{2ab}$, e trova $1 + \cos C$ nello stesso modo. Poi scomponi ciascuna differenza di due quadrati.
:::

::: solution exr:law-heron
(a) Per il @cor:law-cos-angle,
$$ 1 - \cos C = \frac{c^2 - (a - b)^2}{2ab} = \frac{(c - a + b)(c + a - b)}{2ab}, \qquad 1 + \cos C = \frac{(a + b)^2 - c^2}{2ab} = \frac{(a + b - c)(a + b + c)}{2ab} . $$
L'area è $\frac12 ab \sin C$, quindi $16 \cdot (\text{area})^2 = 4a^2b^2 \sin^2 C = 4a^2b^2 (1 - \cos C)(1 + \cos C)$. I fattori $2ab$ si cancellano, e rimane il prodotto delle quattro parentesi.

(b) Dividi ciascuna delle quattro parentesi per 2: diventano $s$, $s - a$, $s - b$ e $s - c$, e $16 \cdot (\text{area})^2 = 16 s(s - a)(s - b)(s - c)$. Per 13, 14 e 15, $s = 21$, e l'area è $\sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$.
:::

::: hint exr:law-median
Gli angoli $AMB$ e $AMC$ sono supplementari, quindi i loro coseni sono numeri opposti (@prop:law-supplement). Somma le due equazioni del teorema del coseno.
:::

::: solution exr:law-median
Sia $\theta = \angle AMB$, quindi $\angle AMC = 180^\circ - \theta$, e $BM = MC = \frac{a}{2}$. Per il teorema del coseno,
$$ c^2 = m^2 + \frac{a^2}{4} - am \cos \theta, \qquad b^2 = m^2 + \frac{a^2}{4} + am \cos \theta . $$
Somma: $b^2 + c^2 = 2m^2 + \frac{a^2}{2}$. Quindi $m^2 = \frac{2b^2 + 2c^2 - a^2}{4}$.
:::

::: hint exr:law-ssa-solve
Confronta prima $a$ con $h = b \sin A$ e con $b$, come nella @prop:law-ssa.
:::

::: solution exr:law-ssa-solve
$h = 12 \sin 35^\circ \approx 6.88$, e $h < 8 < 12$, quindi ci sono due triangoli. Il teorema dei seni dà $\sin B = \frac{12 \sin 35^\circ}{8} \approx 0.8604$, quindi $B \approx 59.36^\circ$ oppure $B \approx 120.64^\circ$. Nel primo triangolo, $C \approx 85.64^\circ$ e $c = \frac{8 \sin C}{\sin 35^\circ} \approx 13.91$. Nel secondo, $C \approx 24.36^\circ$ e $c \approx 5.75$.
:::

::: hint exr:law-two-points
Trova $AP$ nel triangolo $ABP$ e $AQ$ nel triangolo $ABQ$ con il teorema dei seni. Poi usa il teorema del coseno nel triangolo $APQ$.
:::

::: solution exr:law-two-points
Nel triangolo $ABP$ l'angolo in $P$ è $180^\circ - 100^\circ - 45^\circ = 35^\circ$, quindi $AP = \frac{\sin 45^\circ}{\sin 35^\circ} \approx 1.2328$ km. Nel triangolo $ABQ$ l'angolo in $Q$ è $30^\circ$, quindi $AQ = \frac{\sin 110^\circ}{\sin 30^\circ} \approx 1.8794$ km. L'angolo $PAQ$ è $100^\circ - 40^\circ = 60^\circ$. Quindi
$$ PQ^2 = AP^2 + AQ^2 - 2 \cdot AP \cdot AQ \cos 60^\circ \approx 1.5198 + 3.5321 - 2.3169 = 2.7350 , $$
e $PQ \approx 1.654$ km.
:::

::: hint exr:law-isosceles-right
Sostituisci $\cos A$ e $\cos B$ con il @cor:law-cos-angle, moltiplica per $2abc$ e scomponi $a^2 - b^2$.
:::

::: solution exr:law-isosceles-right
Per il @cor:law-cos-angle l'equazione è $a \cdot \frac{b^2 + c^2 - a^2}{2bc} = b \cdot \frac{c^2 + a^2 - b^2}{2ca}$. Moltiplica per $2abc$:
$$ a^2(b^2 + c^2 - a^2) = b^2(c^2 + a^2 - b^2) . $$
I termini $a^2b^2$ si cancellano, e $a^2c^2 - a^4 = b^2c^2 - b^4$. Quindi $c^2(a^2 - b^2) = a^4 - b^4 = (a^2 - b^2)(a^2 + b^2)$, e $(a^2 - b^2)(c^2 - a^2 - b^2) = 0$. O $a = b$, e il triangolo è isoscele, oppure $c^2 = a^2 + b^2$, e $C = 90^\circ$ per il @thm:pyt-converse.
:::

::: hint exr:law-double
(a) L'angolo $BCD$ è uguale ad $A$. Inoltre il triangolo $ADC$ ha due angoli uguali ad $A$. (b) Il triangolo $ACE$ è isoscele. Dimostra che $\frac{BA}{BC} = \frac{BE}{BA}$.
:::

::: solution exr:law-double
(a) La bisettrice dà $\angle BCD = \angle DCA = \frac{C}{2} = A$. I triangoli $CBD$ e $ABC$ hanno l'angolo $B$ in comune e gli angoli uguali $\angle BCD = \angle BAC$. Quindi sono simili, con $C \to A$, $B \to B$, $D \to C$. Così $\frac{BD}{BC} = \frac{BC}{BA}$ e $\frac{CD}{AC} = \frac{BC}{BA}$, quindi $BD = \frac{a^2}{c}$ e $CD = \frac{ab}{c}$. Il triangolo $ADC$ ha angoli uguali in $A$ e in $C$, quindi $AD = CD = \frac{ab}{c}$ (@thm:iso-converse). Poiché $AD + DB = c$, si ottiene $\frac{ab + a^2}{c} = c$, cioè $c^2 = a(a + b)$.

(b) $6^2 = 36 = 4 \cdot 9$. Ora sia $c^2 = a(a + b)$, e sia $E$ sul prolungamento di $BC$ oltre $C$ con $CE = b$. Allora $BE = a + b$, e $\frac{BA}{BC} = \frac{c}{a} = \frac{a + b}{c} = \frac{BE}{BA}$. I triangoli $ABC$ ed $EBA$ hanno l'angolo $B$ in comune, quindi sono simili per il criterio LAL (@thm:smr-sas), con $A \to E$, $B \to B$, $C \to A$. Quindi $\angle BEA = \angle BAC = A$. Il triangolo $ACE$ è isoscele con $CA = CE$, quindi $\angle CAE = \angle CEA = A$. L'angolo $ACB$ è un angolo esterno del triangolo $ACE$, quindi $C = \angle CAE + \angle CEA = 2A$ (@cor:pll-exterior-angle).
:::
