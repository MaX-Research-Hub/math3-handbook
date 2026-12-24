---
title: Soluzioni
source: content/S16-euclidean-geometry/11-constructions/solutions.md
source_hash: "6833f4a3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cns-rules
1. Qui $|r - s| = 3$ e $r + s = 11$. Con $d = 2$ non c'è alcun punto in comune, perché $2 < 3$: la circonferenza piccola è interna a quella grande. Con $d = 12$ non c'è nemmeno, perché $12 > 11$. Con $d = 5$ ce ne sono due, per la @prop:cns-two-circles.
2. Due punti comuni $P$ e $Q$ dalla stessa parte danno triangoli congruenti $ABP$ e $ABQ$ per il criterio LLL. Allora $\angle BAP = \angle BAQ$ dalla stessa parte, quindi le semirette $AP$ e $AQ$ coincidono, e $AP = AQ$ dà $P = Q$.
3. No: $3 + 4 = 7 < 8$. Sì: $5 + 5 = 10 > 9$, e 9 è il lato più lungo.
:::

::: answer chk:cns-basic
1. LLL (@thm:cgr-sss), per i triangoli $BPQ$ ed $EXY$.
2. No con 3 cm: allora $d = 6 = r + s$, e le circonferenze si toccano solo nel punto medio, quindi non danno alcuna retta. Con 4 cm, sì: $0 < 6 < 8$.
3. La trasversale $m$ forma angoli retti con entrambe le rette, quindi gli angoli alterni sono uguali, e il @thm:pll-alternate-parallel dà $n \parallel \ell$. L'assioma delle parallele ammette una sola parallela per $P$.
:::

::: answer chk:cns-triangles-tangents
1. Gli angoli hanno somma $185^\circ \ge 180^\circ$. Le due semirette non si incontrano dalla parte in cui sono disegnate, e non esiste alcun triangolo, per il teorema della somma degli angoli.
2. Uno. La circonferenza di centro $B$ e raggio 10 incontra la retta $AF$ in $A$ stesso e nel punto $C$ con $AC = 2 \cdot 5\sqrt3 = 10\sqrt3$. Solo $C$ dà un triangolo, ed è isoscele.
3. $\sqrt{13^2 - 5^2} = 12$ cm.
:::

::: answer chk:cns-lengths
1. Dividi l'unità in tre parti uguali con la @prop:cns-divide e prendine due. Oppure usa la @prop:cns-fourth con $a = 3$, $b = 2$ e $c = 1$.
2. $HC = \sqrt{9 \cdot 1} = 3$.
3. Sì: $2 = 1 + 1$, poi $\sqrt2$, poi $1 + \sqrt2$, poi la sua radice quadrata, per il @thm:cns-field. No: se $\sqrt\pi$ fosse ottenuto in questo modo, lo sarebbe anche $\pi = \sqrt\pi \cdot \sqrt\pi$, e allora $\pi$ sarebbe radice di un polinomio a coefficienti interi, contro il @thm:cns-lindemann.
:::

::: answer chk:cns-impossible
1. Lo spigolo $3\sqrt[3]{2}$, perché $(3\sqrt[3]{2})^3 = 2 \cdot 27$.
2. Sì. Il suo terzo è $15^\circ$, la metà di $30^\circ$, e $30^\circ$ è la metà dell'angolo di un triangolo equilatero.
3. I poligoni regolari di 12 lati ($12 = 4 \cdot 3$), di 20 lati ($20 = 4 \cdot 5$) e di 51 lati ($51 = 3 \cdot 17$) sono costruibili. Quello di 14 lati non lo è: $14 = 2 \cdot 7$, e 7 non è della forma $2^{2^k} + 1$.
:::

## Soluzioni degli esercizi

::: solution exr:cns-which-meet
Per la @prop:cns-two-circles e per l'@exr:cns-touching. (a) $2 < 7 < 8$: due punti. (b) $9 > 8$: nessuno. (c) $1 < 2$: nessuno, la circonferenza piccola è interna a quella grande. (d) $d = 2 = |r - s|$: un punto, dove le circonferenze si toccano. (e) $0 < 0.5 < 8$: due punti.
:::

::: solution exr:cns-words
(a) Falso. Due circonferenze di raggio $r$ con centri distanti $d$ si incontrano solo quando $d \le 2r$.

(b) Vero. Per un raggio $r > \frac12 AB$ vale la condizione $0 < AB < 2r$ dell'Assioma 8, e la dimostrazione della @prop:cns-perp-bisector funziona.

(c) Vero, per la @prop:cns-angle-bisector.

(d) Falso. Alcuni angoli possono essere trisecati, come $90^\circ$. Nessuna costruzione funziona per ogni angolo.

(e) Vero. Una frazione $\frac{m}{n}$ è il quoziente di due somme di unità, quindi è costruibile per il @thm:cns-field.

(f) Falso. Con riga e compasso non si può costruire esattamente $\sqrt[3]{2}$. Con altri strumenti sì: una riga con le tacche, oppure le curve di Menecmo. E un cubo vicino al doppio del volume è facile da realizzare.
:::

::: solution exr:cns-steps
(a) Un triangolo rettangolo con cateti 1 e 2 (perpendicolare all'estremo di un segmento di lunghezza 2) ha ipotenusa $\sqrt5$. Oppure la @prop:cns-root con $a = 5$.

(b) La @prop:cns-root con $a = 6$.

(c) Dividi l'unità in quattro parti uguali (@prop:cns-divide, oppure dividi a metà due volte) e prendine tre.

(d) La diagonale del quadrato di lato unitario è $\sqrt2$; riporta l'unità sul suo prolungamento.

(e) La @prop:cns-root con $a = 3$ dà $\sqrt3$; la @prop:cns-root ancora, con $a = \sqrt3$, dà $\sqrt{\sqrt3} = \sqrt[4]{3}$.
:::

::: solution exr:cns-angles
(a) Un angolo del triangolo equilatero della @prop:cns-equilateral. (b) Biseca $60^\circ$ (@prop:cns-angle-bisector). (c) Biseca $30^\circ$. (d) Costruisci una perpendicolare (@prop:cns-perpendiculars) e dividi a metà l'angolo retto. (e) Metti a fianco $45^\circ$ e $30^\circ$ con la @prop:cns-copy-angle, oppure prendi l'angolo tra una perpendicolare e una semiretta che forma $15^\circ$ con questa. (f) Biseca $45^\circ$.
:::

::: solution exr:cns-touching
Sia $d = r + s$, e sia $X$ un punto comune. Se $X$ non fosse sulla retta $AB$, la disuguaglianza triangolare nel triangolo $ABX$ darebbe $d < r + s$. Quindi $X$ sta sulla retta. Appoggia il righello sopra con $A$ a 0 e $B$ a $d$, e sia $x$ il numero di $X$. Allora $|x| = r$ e $|x - d| = s$. Se $x = -r$, allora $s = r + d > d$, contro $d = r + s$. Quindi $x = r$, e infatti $|r - d| = d - r = s$. Quindi c'è esattamente un punto comune, il punto di numero $r$, e sta tra $A$ e $B$ perché $0 < r < d$.

Se $d = |r - s|$, diciamo con $r > s$, lo stesso ragionamento dà esattamente un punto comune, il punto di numero $r$. Ora $r > d$, quindi questo punto sta oltre $B$ sulla semiretta $AB$. La circonferenza piccola è interna a quella grande e la tocca lì.
:::

::: solution exr:cns-same-side
Si ha $D'B = D'C$ e $AB = AC$. Se $D' \ne A$, allora per il @cor:iso-two-points la retta $AD'$ è l'asse del segmento $BC$. Passa per il punto medio $M$ di $BC$, e la semiretta $AM$ divide a metà l'angolo (@cor:cgr-isosceles-half). Quindi la retta $AD'$ contiene la bisettrice. Il caso $D' = A$ avviene quando $AB = BC$, cioè quando $ABC$ è equilatero e l'angolo è $60^\circ$.
:::

::: solution exr:cns-square
Costruisci le perpendicolari a $AB$ per $A$ e per $B$ (la @prop:cns-perpendiculars (a)). Da una parte di $AB$, segna $D$ sulla prima e $C$ sulla seconda con $AD = BC = AB$. Le rette $AD$ e $BC$ sono entrambe perpendicolari ad $AB$, quindi sono parallele (per il @cor:pll-corresponding-parallel). Quindi i lati $AD$ e $BC$ sono uguali e paralleli, e $C$, $D$ stanno dalla stessa parte di $AB$, quindi $ABCD$ è un parallelogramma (per il @thm:pgm-tests). I suoi lati opposti sono uguali, quindi tutti e quattro i lati sono uguali ad $AB$. I suoi angoli in $A$ e $B$ sono angoli retti, e gli angoli opposti sono uguali (per il @thm:pgm-properties), quindi tutti e quattro sono angoli retti. Quindi $ABCD$ è un quadrato.
:::

::: solution exr:cns-hexagon
La circonferenza di centro $A_k$ e raggio $r$ incontra la prima circonferenza in due punti (Assioma 8 con $0 < r < 2r$), e noi prendiamo quello che non è $A_{k-1}$. Ogni triangolo $O A_k A_{k+1}$ ha tre lati uguali a $r$, quindi è equilatero, e $\angle A_k O A_{k+1} = 60^\circ$. I sei angoli in $O$ si susseguono attorno a $O$, nello stesso verso, e $6 \cdot 60^\circ = 360^\circ$. Quindi la semiretta $O A_7$ è la semiretta $O A_1$, e $A_7 = A_1$. Tutti e sei i lati sono uguali a $r$, e ogni angolo dell'esagono è $60^\circ + 60^\circ = 120^\circ$, la somma di due angoli di triangoli equilateri. Quindi l'esagono è regolare.
:::

::: solution exr:cns-perp-end
Il punto $E$ sta sulla semiretta $DC$ oltre $C$, con $CE = CD$. Il punto $A$ sta sulla circonferenza di diametro $DE$, e $A \ne D$. Inoltre $A \ne E$: altrimenti $AD$ sarebbe un diametro e il suo punto medio $C$ starebbe sulla retta $AB$. Per il @cor:cir-semicircle (a), $\angle DAE = 90^\circ$, quindi $AE$ è perpendicolare alla retta $AD$, che è la retta $AB$.

Se la circonferenza incontra la retta $AB$ solo in $A$, la retta è tangente in $A$. Allora $CA \perp AB$ per il @thm:cir-tangent-radius (b), e la retta $AC$ è già la perpendicolare.
:::

::: solution exr:cns-ssa-count
Sia $F$ il piede della perpendicolare da $B$ all'altro lato. Il triangolo $ABF$ ha angoli $45^\circ$, $45^\circ$, $90^\circ$ e ipotenusa 8, quindi $BF = AF = \frac{8}{\sqrt2} = 4\sqrt2 \approx 5.66$ (@prop:pyt-special). La circonferenza di centro $B$ e raggio $a$ incontra la retta $AF$ nei punti alla distanza $\sqrt{a^2 - 32}$ da $F$.

- $a < 4\sqrt2$: nessun triangolo.
- $a = 4\sqrt2$: un triangolo, con angolo retto in $C = F$.
- $4\sqrt2 < a < 8$: due triangoli, perché $AF - \sqrt{a^2 - 32} > 0$ esattamente quando $a^2 - 32 < 32$.
- $a = 8$: un triangolo; il secondo punto è $A$ stesso.
- $a > 8$: un triangolo; il secondo punto sta sulla semiretta opposta al lato.
:::

::: solution exr:cns-mean
(a) Come nella @prop:cns-root, ma con $AH = a$ e $HB = b$. Per il @thm:pyt-altitude, $HC^2 = AH \cdot HB = ab$.

(b) Sia $M$ il centro, quindi $MC = \frac{a + b}{2}$. Se $a \ne b$, allora $H \ne M$, e il triangolo $MHC$ ha un angolo retto in $H$. La sua ipotenusa $MC$ è il lato più lungo, quindi $\sqrt{ab} = HC < MC = \frac{a + b}{2}$. Se $a = b$, allora $H = M$ e i due sono uguali.
:::

::: solution exr:cns-ratio
(a) Dividi $AB$ in cinque parti uguali con la @prop:cns-divide, e prendi $P = B_2$. Allora $AP = \frac25 AB$ e $PB = \frac35 AB$.

(b) Dividi un segmento di lunghezza 5 in sette parti uguali, oppure usa la @prop:cns-fourth con $a = 7$, $b = 5$, $c = 1$.

(c) La @prop:cns-fourth con le lunghezze $b$, $a$, $a$ dà $\frac{a \cdot a}{b}$.
:::

::: solution exr:cns-tangent-numbers
Il triangolo $O T_1 P$ ha un angolo retto in $T_1$, quindi $PT_1 = \sqrt{100 - 36} = 8$ cm. Per il @thm:cir-equal-tangents (c), la retta $OP$ è l'asse del segmento $T_1 T_2$; sia $H$ il punto in cui incontra la corda. Allora $T_1 H$ è l'altezza del triangolo rettangolo $O T_1 P$, e per il @thm:pyt-altitude, $O T_1^2 = OH \cdot OP$, quindi $OH = \frac{36}{10} = 3.6$ cm. Inoltre $T_1 H^2 = OH \cdot HP = 3.6 \cdot 6.4 = 23.04$, quindi $T_1 H = 4.8$ cm, e la corda è lunga $9.6$ cm.
:::

::: solution exr:cns-no-fraction
(a) Moltiplicando per $n^3$ si ottiene $m^3 - 3mn^2 - n^3 = 0$. Quindi $m^3 = n^2(3m + n)$, e $n$ divide $m^3$. Inoltre $n^3 = m(m^2 - 3n^2)$, e $m$ divide $n^3$. Un primo che divide $n$ divide $m^3$, quindi divide $m$; ma questo è impossibile, perché la frazione è ridotta ai minimi termini. Quindi $n = 1$, e nello stesso modo $m$ non ha fattori primi, quindi $m = \pm 1$. Ma $1 - 3 - 1 = -3$ e $-1 + 3 - 1 = 1$, quindi né $1$ né $-1$ sono radici.

(b) Da $m^3 = 2n^3$, $n$ divide $m^3$, quindi $n = 1$ come in (a). Allora $m^3 = 2$, e nessun numero intero ha cubo 2.
:::

::: hint exr:cns-common-tangents
Il punto $O_2$ è esterno alla circonferenza di centro $O_1$ e raggio $r_1 - r_2$, perché $O_1 O_2 > r_1 + r_2$. Una tangente da $O_2$ tocchi questa circonferenza in $T'$ (@thm:cns-tangents). La semiretta $O_1 T'$ incontra la prima circonferenza in $T_1$, con $T' T_1 = r_2$. Sia $T_2$ il punto tale che $O_2 T_2$ sia uguale e parallelo a $T' T_1$, nello stesso verso. Allora $T' T_1 T_2 O_2$ è un rettangolo, quindi la retta $T_1 T_2$ è perpendicolare sia a $O_1 T_1$ sia a $O_2 T_2$, e per il @thm:cir-tangent-radius (a) tocca entrambe le circonferenze. La seconda tangente da $O_2$ dà una seconda retta di questo tipo.
:::

::: solution exr:cns-wrong-trisection
I triangoli $ABD$ e $ACE$ hanno $AB = AC$, $\angle B = \angle C$ (@thm:cgr-base-angles) e $BD = CE$, quindi sono congruenti per il criterio LAL, e $\angle BAD = \angle EAC$.

Sia $F$ il punto della semiretta $AD$ oltre $D$ con $DF = AD$. I triangoli $ADB$ e $FDE$ hanno $AD = FD$, $DB = DE$, e angoli opposti al vertice uguali in $D$. Per il criterio LAL sono congruenti, quindi $EF = AB$ e $\angle DFE = \angle DAB$.

Il punto $E$ è compreso tra $B$ e $C$, e $B$, $C$ stanno sulla circonferenza di centro $A$ e raggio $AB$, quindi $AE < AB$ per il @lem:cir-inside. Quindi nel triangolo $AEF$ il lato $EF = AB$ è più lungo del lato $AE$. Per il @thm:iso-larger-side l'angolo opposto a $EF$ è maggiore dell'angolo opposto ad $AE$: $\angle EAF > \angle AFE$. Qui $\angle EAF = \angle DAE$, e $\angle AFE = \angle DFE = \angle BAD$. Quindi $\angle DAE > \angle BAD$.
:::

::: solution exr:cns-neusis-proof
Sia $x = \angle ODC$. Il triangolo $DCO$ ha $CD = CO$, quindi i suoi angoli alla base sono uguali: $\angle COD = x$. L'angolo $\angle OCB$ è un angolo esterno del triangolo $DCO$, perché $C$ è compreso tra $D$ e $B$. Per il @cor:pll-exterior-angle, $\angle OCB = x + x = 2x$. Il triangolo $OCB$ ha $OC = OB$, quindi $\angle OBC = \angle OCB = 2x$. Infine $\angle AOB$ è un angolo esterno del triangolo $DOB$, perché $O$ è compreso tra $D$ e $A$. Quindi $\angle AOB = \angle ODB + \angle OBD = x + 2x = 3x$.
:::

::: hint exr:cns-pentagon
(a) Ogni angolo del pentagono è $108^\circ$ (@cor:pll-regular). Il triangolo $ABC$ è isoscele con angolo al vertice $108^\circ$, quindi $\angle BCA = 36^\circ$, e $\angle ACD = 108^\circ - 36^\circ = 72^\circ$. Allo stesso modo $\angle ADC = 72^\circ$, e allora $\angle CAD = 36^\circ$.

(b) Il triangolo $CDY$ ha $36^\circ$ in $C$ e $72^\circ$ in $D$, quindi $72^\circ$ in $Y$, e $CY = CD = 1$ per il @thm:iso-converse. Il triangolo $ACY$ ha $36^\circ$ in $A$ e in $C$, quindi $AY = CY = 1$. I triangoli $ACD$ e $CDY$ hanno gli stessi angoli, quindi sono simili per il criterio AA, e $\frac{CD}{AC} = \frac{DY}{CD}$, cioè $\frac1d = \frac{d - 1}{1}$.

(c) Costruisci $d$ come nell'@ex:cns-golden. Costruisci il triangolo $ACD$ con lati $d$, $d$, 1 (@prop:cns-sss-exists). Poi costruisci $B$ con $BA = BC = 1$ dalla parte di $AC$ opposta a $D$, e $E$ con $EA = ED = 1$ dalla parte di $AD$ opposta a $C$.
:::

::: solution exr:cns-quadrature
(a) Un quadrato di lato $\sqrt{ab}$ ha area $ab$, e $\sqrt{ab}$ è costruito nell'@exr:cns-mean.

(b) Un triangolo con base $b$ e altezza $h$ ha area $\frac12 bh$, l'area di un rettangolo di lati $b$ e $\frac12 h$. Costruisci l'altezza con una perpendicolare, dividila a metà, e usa (a).

(c) Il lato del quadrato è costruito dalle lunghezze date con prodotti e radici quadrate. Per un cerchio di raggio 1 il lato sarebbe $\sqrt\pi$, e $\pi$ non si costruisce da 1 in questo modo.
:::

::: solution exr:cns-compass-double
Traccia la circonferenza di centro $B$ passante per $A$. La circonferenza di centro $A$ e raggio $AB$ la incontra in un punto $P_1$. La circonferenza di centro $P_1$ e raggio $AB$ la incontra di nuovo in $P_2 \ne A$, e la circonferenza di centro $P_2$ e raggio $AB$ la incontra di nuovo in $P_3 \ne P_1$. Come nell'@exr:cns-hexagon, i triangoli $B A P_1$, $B P_1 P_2$ e $B P_2 P_3$ sono equilateri, e i tre angoli di $60^\circ$ in $B$ hanno somma $180^\circ$. Quindi $P_3$ sta sulla semiretta opposta a $BA$, con $B P_3 = BA$. Quindi $C = P_3$ sta sulla retta $AB$ oltre $B$, e $AC = 2AB$.
:::

::: hint exr:cns-two-lines
Il centro di una circonferenza così è alla distanza $r$ da entrambe le rette (@prop:cir-line-distance). I punti alla distanza $r$ da una retta formano due parallele, una per parte, alla distanza $r$; costruiscile con una perpendicolare e la @prop:cns-parallel. Le due parallele a una retta incontrano le due parallele all'altra in quattro punti. Ognuno è il centro di una circonferenza di raggio $r$ che tocca entrambe le rette, per la @prop:cir-line-distance (b). Quindi ci sono quattro circonferenze, e i loro centri stanno sulle due bisettrici degli angoli in $O$.
:::

::: solution exr:cns-prove-axiom
(a) La disuguaglianza $|x| < r$ significa $-2dr < d^2 + r^2 - s^2 < 2dr$. La parte destra è $(d - r)^2 < s^2$, cioè $|d - r| < s$. La parte sinistra è $s^2 < (d + r)^2$, cioè $s < d + r$. Entrambe seguono da $|r - s| < d < r + s$: questo dà $r < s + d$, $d < r + s$ e $s < r + d$, e le prime due insieme danno $|d - r| < s$.

(b) Il numero $h$ è positivo per (a). Se $H \ne A$, il triangolo $AHP$ ha un angolo retto in $H$, con $AH = |x|$ e $HP = h$, quindi $PA^2 = x^2 + h^2 = r^2$ per il teorema di Pitagora. Se $H = A$, allora $x = 0$ e $PA = h = r$. Allo stesso modo, con $HB = |d - x|$,
$$ PB^2 = (d - x)^2 + h^2 = d^2 - 2dx + r^2 = d^2 - (d^2 + r^2 - s^2) + r^2 = s^2 , $$
e questo vale anche quando $H = B$. Quindi $P$ sta su entrambe le circonferenze. La perpendicolare per $H$ ha un punto $P$ alla distanza $h$ su ciascun lato di $AB$, quindi c'è un punto comune su ciascun lato.
:::

::: solution exr:cns-degree
(a) Se $x = \sqrt2 + \sqrt3$, allora $x^2 = 5 + 2\sqrt6$, quindi $(x^2 - 5)^2 = 24$, e $x^4 - 10x^2 + 1 = 0$.

(b) Se $x = \sqrt{1 + \sqrt[4]{2}}$, allora $x^2 - 1 = \sqrt[4]{2}$, quindi $(x^2 - 1)^4 = 2$. Sviluppata, si ottiene un'equazione di grado 8.

(c) I gradi 4 e 8 sono potenze di 2, come dice il teorema. Il numero $\sqrt[3]{2}$ ha equazione $x^3 - 2 = 0$ di grado minimo 3, che non è una potenza di 2, quindi non è costruibile.
:::
