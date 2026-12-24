---
title: Soluzioni
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/solutions.md
source_hash: "cfd9837c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ctr-concurrent
1. Un punto, se le rette sono concorrenti, oppure tre punti, uno per ogni coppia di rette.
2. Un disegno mostra il punto solo entro la larghezza di un tratto di matita, e solo per il triangolo disegnato. Le rette possono mancare un punto per meno di 1 mm (@pit:ctr-drawing).
3. $D$ è compreso tra $A$ e $C$, ed $E$ è compreso tra $A$ e $B$, quindi si applica il @lem:ctr-cevians-cross.
4. Dall'Assioma 3, i due lati di una retta (@def:prf-axiom-plane).
:::

::: answer chk:ctr-circumcentre
1. L'ipotenusa è $\sqrt{25 + 144} = 13$ cm e per la @prop:ctr-right-triangle il raggio della circonferenza circoscritta è 6.5 cm.
2. La @prop:cir-three-points, per il passo in cui gli assi $m$ di $AB$ e $n$ di $BC$ si intersecano.
3. Mostriamo che il punto $O$ di $m$ e $n$ appartiene al terzo asse. Allora il terzo asse passa per $O$, e lì incontra $m$ e $n$.
4. $PA = PC$, perché entrambi sono raggi. Per il @thm:iso-perp-bisector, $P$ appartiene all'asse del segmento $AC$.
:::

::: answer chk:ctr-incentre
1. $s = 15$ cm, quindi $r = 30 / 15 = 2$ cm.
2. Per usare il @thm:iso-angle-bisector (b) in $A$, i piedi sulle rette $AB$ e $AC$ devono appartenere ai lati dell'angolo. Per un angolo minore di $90^\circ$ ciò vale per l'@exr:iso-feet-on-arms. Per un angolo ottuso può non valere (@rem:iso-feet).
3. $\angle BIC = 90^\circ + 40^\circ = 130^\circ$.
4. La circonferenza circoscritta passa per i vertici. La circonferenza inscritta tocca i lati.
:::

::: answer chk:ctr-centroid
1. $CG = 6$ cm e $GF = 3$ cm.
2. Il teorema della corda dei punti medi (@thm:pgm-midpoint) nel triangolo $ABC$.
3. $E$ è compreso tra $A$ e $C$, e $F$ è compreso tra $A$ e $B$, quindi si applica il @lem:ctr-cevians-cross.
4. $\left(\tfrac{1 + 5 + 3}{3}, \tfrac{2 + 2 + 8}{3}\right) = (3, 4)$.
:::

::: answer chk:ctr-orthocentre
1. In $B$: i cateti $BA$ e $BC$ sono due delle altezze, e si incontrano in $B$.
2. I lati opposti del parallelogramma $ABA'C$ sono uguali (@thm:pgm-properties).
3. Nessuna proprietà come distanze uguali descrive i punti di un'altezza, quindi non possiamo verificare in questo modo che un punto appartiene alla terza altezza.
4. Sia $D$ il punto medio di $BC$. Allora $AD \perp BC$ e $AD = \sqrt{25 - 9} = 4$ cm. Il baricentro sta su $AD$ con $GD = \tfrac{1}{3} AD = \tfrac{4}{3}$ cm, e questa è la sua distanza da $BC$.
:::

::: answer chk:ctr-euler-line
1. $GH = 6$ cm e $OH = 9$ cm.
2. Il criterio di similitudine LAL (@thm:smr-sas). I lati $GA$ e $GH'$ sono il doppio dei lati $GD$ e $GO$.
3. Se $O$ sta sulla retta $AD$, allora i triangoli $GAH'$ e $GDO$ non esistono: i loro vertici sono allineati.
4. Sono tutti lo stesso punto (@ex:ctr-isosceles-centres).
:::

## Esercizi

::: solution exr:ctr-match
(a) Il circocentro, dove si incontrano gli assi dei lati. (b) L'incentro, dove si incontrano le bisettrici. (c) Il baricentro, dove si incontrano le mediane. (d) L'ortocentro, dove si incontrano le altezze.
:::

::: solution exr:ctr-right-numbers
(a) $AB = \sqrt{81 + 144} = 15$ cm, e $R = 7.5$ cm per la @prop:ctr-right-triangle.

(b) In $C$, come nella @sec:ctr-orthocentre.

(c) La mediana da $C$ va al punto medio $M$ di $AB$, e $CM = MA = 7.5$ cm. Quindi $CG = \tfrac{2}{3} \cdot 7.5 = 5$ cm.

(d) L'area è $\tfrac{1}{2} \cdot 9 \cdot 12 = 54\ \text{cm}^2$ e $s = 18$ cm, quindi $r = 3$ cm.
:::

::: solution exr:ctr-median-lengths
(a) $GD = 5$ cm e $AD = 15$ cm. (b) $BG = 5$ cm, quindi $BE = 7.5$ cm. (c) $CG = \tfrac{2}{3} \cdot 13.5 = 9$ cm.
:::

::: solution exr:ctr-inradius-numbers
(a) Il triangolo ha un angolo retto, perché $25 + 144 = 169$. La sua area è $\tfrac{1}{2} \cdot 5 \cdot 12 = 30\ \text{cm}^2$ e $s = 15$ cm, quindi $r = 2$ cm.

(b) $s = 21$ cm, quindi $r = 84 / 21 = 4$ cm.

(c) $s = 9$ cm, quindi $r = 9\sqrt{3} / 9 = \sqrt{3} \approx 1.73$ cm.
:::

::: solution exr:ctr-draw
Un disegno accurato dà $OG \approx 0.7$ cm e $GH \approx 1.4$ cm, quindi $GH : OG \approx 2$. I valori esatti sono $OG \approx 0.715$ cm e $GH \approx 1.430$ cm. Il triangolo è acutangolo, perché $8^2 < 6^2 + 7^2$, quindi tutti e tre i punti stanno all'interno.
:::

::: solution exr:ctr-folds
(a) La piega è l'asse del segmento $AB$: la piega porta $A$ su $B$, quindi ogni punto della piega è equidistante da $A$ e $B$. Le tre pieghe si incontrano nel circocentro.

(b) La piega è la bisettrice di $\angle A$, perché la piega porta un lato dell'angolo sull'altro. Le tre pieghe si incontrano nell'incentro.

(c) Trova prima il punto medio di ogni lato piegando un estremo sull'altro. Poi piega lungo la retta per ogni vertice e il punto medio del lato opposto. Le tre pieghe si incontrano nel baricentro.
:::

::: solution exr:ctr-euler-coordinates
(a) $G = \left(\tfrac{0 + 8 + 2}{3}, \tfrac{0 + 0 + 6}{3}\right) = \left(\tfrac{10}{3}, 2\right)$.

(b) L'asse del segmento $AB$ è la retta $x = 4$. Il punto medio di $AC$ è $(1, 3)$, e $AC$ ha coefficiente angolare 3, quindi il suo asse è $y - 3 = -\tfrac{1}{3}(x - 1)$. Per $x = 4$ si ottiene $y = 2$, quindi $O = (4, 2)$.

(c) L'altezza da $C$ è la retta $x = 2$. Il lato $BC$ ha coefficiente angolare $\tfrac{6 - 0}{2 - 8} = -1$, quindi l'altezza da $A$ ha coefficiente angolare 1 ed è la retta $y = x$. Quindi $H = (2, 2)$.

(d) I tre punti appartengono alla retta $y = 2$. $GH = \tfrac{10}{3} - 2 = \tfrac{4}{3}$ e $OG = 4 - \tfrac{10}{3} = \tfrac{2}{3}$, quindi $GH = 2\,OG$, e $G$ è compreso tra $H$ e $O$.
:::

::: solution exr:ctr-collinear
I punti medi di $AB$ e $BC$ sono punti distinti, perché $A \ne C$. Gli assi di $AB$ e $BC$ sono entrambi perpendicolari a $\ell$, e passano per punti distinti di $\ell$, quindi sono rette diverse. Per il @cor:pll-corresponding-parallel sono parallele, quindi non hanno punti in comune. Il centro di una circonferenza passante per $A$, $B$, $C$ equidisterebbe dai tre punti, quindi per il @thm:iso-perp-bisector appartiene a entrambi gli assi. Quindi non esiste una tale circonferenza.
:::

::: solution exr:ctr-right-converse
$OA = OC$, quindi $\angle OCA = \angle OAC = \angle A$ per il teorema sugli angoli alla base (@thm:cgr-base-angles). Allo stesso modo $\angle OCB = \angle B$. Il punto $O$ è compreso tra $A$ e $B$, quindi è interno a $\angle ACB$, e $\angle C = \angle OCA + \angle OCB = \angle A + \angle B$ per l'Assioma 4. Con la somma degli angoli, $180^\circ = \angle A + \angle B + \angle C = 2 \angle C$, quindi $\angle C = 90^\circ$.
:::

::: solution exr:ctr-six-triangles
I triangoli $GBD$ e $GDC$ hanno le basi uguali $BD = DC$ sulla retta $BC$ e la stessa altezza, la distanza da $G$ a $BC$. Quindi le loro aree sono uguali; chiama $x$ ciascuna delle due. Lo stesso ragionamento dà due triangoli di area $y$ in $E$ e due di area $z$ in $F$. I triangoli $ABD$ e $ADC$ hanno anche loro basi uguali e la stessa altezza, quindi $\operatorname{area}(ABD) = \operatorname{area}(ADC)$, cioè $2z + x = 2y + x$, e $y = z$. Allo stesso modo, le mediane $BE$ e $CF$ danno $x = z$ e $x = y$. Quindi tutte e sei le aree sono uguali, ciascuna pari a un sesto dell'area di $ABC$.
:::

::: solution exr:ctr-median-strips
Nel triangolo $ABD$, il segmento $PR$ è parallelo a $BD$. Per il @cor:smr-intercept-third, $PR / BD = AR / AD$. Nel triangolo $ADC$, il segmento $RQ$ è parallelo a $DC$, quindi $RQ / DC = AR / AD$. Poiché $BD = DC$, si ottiene $PR = RQ$.
:::

::: solution exr:ctr-centroid-mean
Il punto medio di $BC$ è $D = \left(\tfrac{1}{2}(x_2 + x_3), \tfrac{1}{2}(y_2 + y_3)\right)$. Il punto che sta a due terzi del cammino da $A$ a $D$ ha prima coordinata
$$ x_1 + \tfrac{2}{3} \left(\tfrac{1}{2}(x_2 + x_3) - x_1\right) = \tfrac{1}{3} x_1 + \tfrac{1}{3}(x_2 + x_3) , $$
e la seconda coordinata si trova allo stesso modo.
:::

::: solution exr:ctr-obtuse-h
Il punto $P$ non è $C$: altrimenti $\angle ACB = 90^\circ$. Supponi che $P$ stia sulla semiretta $CB$. Allora $\angle ACP = \angle ACB$ è ottuso, e il triangolo $ACP$ ha un angolo retto in $P$ e un angolo ottuso in $C$. Ciò è impossibile per il @cor:pll-one-obtuse. Quindi $P$ sta sulla semiretta opposta a $CB$.
:::

::: solution exr:ctr-incentre-euler
Per l'@ex:ctr-isosceles-centres, i quattro centri appartengono alla retta $AD$, dove $D$ è il punto medio di $BC$. Il triangolo non è equilatero, quindi $O \ne G$ per il @thm:ctr-euler-line, e la retta di Eulero è la retta $OG$, che è $AD$. Quindi $I$ le appartiene.
:::

::: solution exr:ctr-student-gap
La parte (b) richiede che i piedi di $I$ sulle rette $AB$ e $AC$ appartengano alle semirette $AB$ e $AC$ e siano diversi da $A$. Per un angolo ottuso ciò può non valere. L'@rem:iso-feet descrive un punto interno, vicino a un lato, il cui piede sull'altra retta cade sulla semiretta opposta; è equidistante dalle due rette ma non appartiene alla bisettrice. Il testo sceglie i nomi dei vertici in modo che $\angle A$ sia acuto, e usa la parte (b) solo in quel vertice. Negli altri due vertici usa la parte (a), che non ha questa condizione.
:::

::: solution exr:ctr-circumcentre-position
L'angolo $\angle AOB$ è un angolo del triangolo $OAB$, quindi $\angle AOB < 180^\circ$. I punti $C$ e $O$ non stanno sulla retta $AB$, quindi stanno dalla stessa parte oppure da parti opposte. Se stanno dalla stessa parte, allora $\angle C = \tfrac{1}{2} \angle AOB < 90^\circ$ per il @thm:cir-inscribed (a). Se stanno da parti opposte, allora $\angle C = 180^\circ - \tfrac{1}{2} \angle AOB > 90^\circ$ per il @thm:cir-inscribed (b). Quindi $\angle C < 90^\circ$ esclude il secondo caso, e $\angle C > 90^\circ$ esclude il primo.

Ora sia il triangolo acutangolo. Se $O$ stesse sulla retta $AB$, allora starebbe su $AB$ e sull'asse del segmento $AB$, quindi sarebbe il punto medio di $AB$. Allora $AB$ sarebbe un diametro della circonferenza circoscritta, e $\angle C = 90^\circ$ per il @cor:cir-semicircle (a), il che è falso. Quindi $O$ non sta sulla retta $AB$, e per la prima parte, $O$ sta dalla stessa parte di $C$ rispetto ad $AB$. Allo stesso modo, $O$ sta dalla stessa parte di $A$ rispetto a $BC$ e dalla stessa parte di $B$ rispetto a $CA$. Quindi $O$ è dentro il triangolo.
:::

::: solution exr:ctr-centroid-parallelogram
Per il teorema della corda dei punti medi nel triangolo $ABC$, $FE \parallel BC$ e $FE = \tfrac{1}{2} BC$. Nel triangolo $GBC$, $PQ \parallel BC$ e $PQ = \tfrac{1}{2} BC$. Quindi $FE = PQ$, e $FE \parallel PQ$ per il @cor:pll-transitive. Per il @thm:pgm-tests (d), $FPQE$ è un parallelogramma. Le sue diagonali $PE$ e $FQ$ stanno sulle rette $BE$ e $CF$, quindi si incontrano in $G$, e si dimezzano a vicenda (@thm:pgm-properties). Quindi $GE = GP = PB$, e $BG = 2\,GE$. Allo stesso modo $CG = 2\,GF$.
:::

::: solution exr:ctr-orthocentre-swap
Il triangolo è acutangolo, quindi $H$ è al suo interno e non sta su un lato. Nel triangolo $HBC$, l'altezza da $H$ è la retta per $H$ perpendicolare a $BC$, che è la retta $AH$: passa per $A$. L'altezza da $B$ è perpendicolare a $HC$. La retta $HC$ è l'altezza di $ABC$ da $C$, quindi è perpendicolare ad $AB$, e la retta per $B$ perpendicolare a $HC$ è la retta $BA$. Passa per $A$. Allo stesso modo l'altezza da $C$ è la retta $CA$. Quindi $A$ è l'ortocentro di $HBC$. Allo stesso modo $B$ è l'ortocentro di $HCA$, e $C$ di $HAB$.
:::

::: solution exr:ctr-equal-centres
Sia $D$ il punto medio di $BC$. In ogni caso mostriamo $AB = AC$. Lo stesso ragionamento per un altro vertice dà $BA = BC$, quindi il triangolo è equilatero.

(a) La retta $AG$ è la mediana $AD$, e la retta $AH$ è l'altezza da $A$. Se $G = H$, sono la stessa retta, quindi $AD \perp BC$. I triangoli $ADB$ e $ADC$ sono congruenti per il criterio LAL, e $AB = AC$.

(b) Se $O = H$ e $O \ne D$, allora la retta $OD$ è l'asse del segmento $BC$ e anche la retta per $O$ perpendicolare a $BC$, che è l'altezza da $A$. Quindi $A$ appartiene all'asse del segmento $BC$, e $AB = AC$. Se $O = D$, l'angolo in $A$ è un angolo retto (@exr:ctr-right-converse), quindi $H = A \ne D = O$, il che è falso.

(c) Se $I = G$, allora la bisettrice di $\angle A$ passa per $G$, quindi incontra $BC$ in $D$. Per il teorema della bisettrice del Capitolo 6 (@thm:smr-angle-bisector), $AB / AC = BD / DC = 1$.
:::

::: solution exr:ctr-tangent-lengths
(a) I triangoli $AYI$ e $AZI$ hanno angoli retti in $Y$ e $Z$, l'ipotenusa comune $AI$ e $IY = IZ$. Per il criterio IC (@thm:iso-rhs) sono congruenti, quindi $AY = AZ$. Le altre due uguaglianze si ottengono allo stesso modo.

(b) Sia $x = AY = AZ$, $y = BZ = BX$ e $z = CX = CY$. I punti $X$, $Y$, $Z$ appartengono ai lati, quindi $x + y = c$, $y + z = a$ e $z + x = b$. Sommando si ottiene $x + y + z = s$, quindi $x = s - a$, $y = s - b$ e $z = s - c$. Quindi $BX = s - b$ e $CX = s - c$.

(c) Con $a = 5$, $b = 12$, $c = 13$ e $s = 15$: $AY = AZ = 10$, $BZ = BX = 3$ e $CX = CY = 2$. Ogni lato è la somma dei suoi due pezzi: $5 = 3 + 2$, $12 = 10 + 2$, $13 = 10 + 3$.
:::

::: solution exr:ctr-largest-circle
Il punto $P$ divide il triangolo nei triangoli $PBC$, $PCA$ e $PAB$, con le altezze $d_a$, $d_b$, $d_c$ sulle basi $a$, $b$, $c$. Sommando le loro aree si ottiene $\operatorname{area}(ABC) = \tfrac{1}{2}(a\, d_a + b\, d_b + c\, d_c)$. Se la circonferenza è dentro il triangolo, allora $d_a \ge \rho$. Altrimenti il piede della perpendicolare da $P$ a $BC$ sarebbe dentro la circonferenza, e il punto della circonferenza sulla semiretta da $P$ per questo piede starebbe oltre la retta $BC$, fuori dal triangolo. Allo stesso modo $d_b \ge \rho$ e $d_c \ge \rho$. Quindi $2 \operatorname{area}(ABC) \ge \rho\,(a + b + c) = 2 \rho s$. Poiché $\operatorname{area}(ABC) = r s$, si ottiene $\rho \le r$.
:::

::: hint exr:ctr-nine-point
Nella (a), $FL$ è parallela ad $AH$, che è perpendicolare a $BC$. Nella (e), $AK = \tfrac{1}{2} AH = OD$.
:::

::: solution exr:ctr-nine-point
(a) Per il teorema della corda dei punti medi nei triangoli $ABC$ e $HBC$, le rette $FE$ e $LM$ sono parallele a $BC$, quindi $FE \parallel LM$. Nei triangoli $ABH$ e $CAH$, le rette $FL$ ed $EM$ sono parallele ad $AH$, quindi $FL \parallel EM$. Quindi $FEML$ è un parallelogramma. La retta $AH$ è perpendicolare a $BC$, quindi per il @cor:pll-perp-to-parallel ciascuna tra $FL$ ed $EM$ è perpendicolare a ciascuna tra $FE$ e $LM$. I quattro angoli sono retti, e $FEML$ è un rettangolo.

(b) Nei triangoli $ABC$ e $AHC$, le rette $FD$ e $KM$ sono parallele ad $AC$. Nei triangoli $ABH$ e $CBH$, le rette $FK$ e $DM$ sono parallele a $BH$, che è perpendicolare ad $AC$. Come nella (a), $DFKM$ è un rettangolo.

(c) Le diagonali di un rettangolo sono uguali e si dimezzano a vicenda, quindi i quattro vertici distano $\tfrac{1}{2} FM$ dal punto medio $N$ di $FM$. Entrambi i rettangoli hanno la diagonale $FM$, quindi tutti e sei i punti appartengono alla circonferenza di centro $N$ e raggio $\tfrac{1}{2} FM$. L'altra diagonale $DK$ del secondo rettangolo ha anch'essa per punto medio $N$, quindi è un diametro.

(d) Se $P$ è $D$ o $K$, appartiene alla circonferenza per la (c). Altrimenti $P$ sta sulla retta $AH$, che è perpendicolare a $BC$, quindi il triangolo $KPD$ ha un angolo retto in $P$. Per la @prop:ctr-right-triangle, il punto medio $N$ della sua ipotenusa $DK$ soddisfa $NP = ND$. Quindi $P$ appartiene alla circonferenza.

(e) $AK = \tfrac{1}{2} AH = OD$ e $AK \parallel OD$. Nella dimostrazione del @thm:ctr-euler-line, $H$ e $O$ stanno da parti opposte della retta $AD$, e $K$ sta dalla parte di $H$. Quindi $AKDO$ è un quadrilatero convesso con una coppia di lati opposti uguali e paralleli, ed è un parallelogramma per il @thm:pgm-tests (d). Quindi $KD = AO = R$, e il raggio è $\tfrac{1}{2} KD = \tfrac{1}{2} R$. Allo stesso modo $KH = OD$ e $KH \parallel OD$, quindi $KHDO$ è un parallelogramma. Le sue diagonali $KD$ e $HO$ si dimezzano a vicenda, quindi il punto medio $N$ di $KD$ è il punto medio di $OH$.
:::
