---
title: Soluzioni
source: content/S16-euclidean-geometry/10-area-of-polygons/solutions.md
source_hash: "c6cba0fb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ara-axioms
1. L'Assioma 7 (d) dà le aree 16 cm² e 12 cm², e (c) le somma, perché i pezzi non si sovrappongono: 28 cm².
2. Sì. Ogni triangolo è una regione triangolare, e i due si incontrano al massimo in un vertice comune.
3. La congruenza è stata definita per i triangoli nel Capitolo 2. Per due poligoni congruenti l'uguaglianza delle aree è una conseguenza: lo stesso taglio in triangoli funziona per entrambi, e si conclude con (b) e (c).
:::

::: answer chk:ara-formulas
1. L'area è $10 \cdot 4 = 40$ cm², e l'altezza sul lato di 6 cm è $40 / 6 \approx 6.67$ cm.
2. $\tfrac12 (7 + 13) h = 60$, quindi $h = 6$ cm.
3. $A$ e $D$ stanno da parti opposte della retta $BC$, per il @lem:pgm-convex e il @lem:pgm-diagonals.
:::

::: answer chk:ara-same-base
1. Il triangolo ha per base $AB$, e la sua altezza è la distanza da $P$ alla retta $AB$, che è l'altezza $h$ del parallelogramma. Quindi la sua area è $\tfrac12 \cdot AB \cdot h$.
2. $PQ \parallel AB$, oppure $P = Q$ (per il @thm:ara-same-base-converse).
3. Parte (c): la diagonale $BD$ taglia il quadrilatero convesso in due triangoli che non si sovrappongono.
:::

::: answer chk:ara-proofs
1. 15 cm² ciascuno (per la @prop:ara-median).
2. $\tfrac13 \cdot \tfrac12 = \tfrac16$, per la @prop:ara-common-angle.
3. $9 - 2 - 3 = 4$ cm, per la @prop:ara-viviani.
:::

::: answer chk:ara-polygons
1. $8 - 2 = 6$ triangoli.
2. $\tfrac12 \cdot 30 \cdot 4 = 60$ cm² (per la @prop:ara-inradius).
3. Il quadrato con vertici $(0, 0)$ e $(4, 4)$ ha area 16. Togli i triangoli con cateti 1 e 4 in $(0, 4)$ e 3 e 1 in $(4, 4)$: $16 - 2 - 1.5 = 12.5$.
:::

::: answer chk:ara-bolyai
1. Taglia lungo il lato lungo in due rettangoli con lati 4 cm e 2 cm, e mettili uno sull'altro. Il quadrato ha lato 4 cm.
2. 10 cm e 3 cm.
3. Le aree 4 cm² e 5 cm² sono diverse, e le regioni equiscomponibili hanno aree uguali (per la @prop:ara-equal-area).
:::

## Esercizi

::: solution exr:ara-numbers
(a) $12 \cdot 5 = 60$ cm². (b) $\tfrac12 \cdot 9 \cdot 4 = 18$ cm². (c) $\tfrac12 (8 + 14) \cdot 6 = 66$ cm². (d) $\tfrac12 \cdot 10 \cdot 24 = 120$ cm² per la @prop:ara-diagonals. Le diagonali di un rombo si dimezzano a vicenda e sono perpendicolari, quindi il lato è $\sqrt{5^2 + 12^2} = 13$ cm, e l'altezza è $120 / 13 \approx 9.23$ cm.
:::

::: solution exr:ara-which-part
(a) Assioma 7 (b). (b) Assioma 7 (d). (c) Assioma 7 (c), con (d) per i pezzi. (d) @thm:ara-triangle. (e) @thm:ara-same-base.
:::

::: solution exr:ara-heights
L'area è $\tfrac12 \cdot 14 \cdot 12 = 84$ cm². Per il @cor:ara-heights, l'altezza su 13 è $168 / 13 \approx 12.92$ cm, e l'altezza su 15 è $168 / 15 = 11.2$ cm.
:::

::: solution exr:ara-grid
Il rettangolo con vertici $(1, 1)$ e $(7, 6)$ ha area 30. Fuori dal quadrilatero ci sono quattro triangoli e il quadrato unitario in $(1, 5)$. I triangoli hanno cateti 6 e 1 in basso, 4 e 1 a destra, 4 e 1 in alto, e 1 e 4 a sinistra. Hanno area $3 + 2 + 2 + 2 + 1 = 10$, quindi il quadrilatero ha area 20. Verifica: la diagonale da $(1, 1)$ a $(6, 6)$ dà i triangoli con aree 12.5 e 7.5, per esempio con l'@exr:ara-shoelace.
:::

::: solution exr:ara-perimeter
(a) Per esempio $1 \times 11$, $3 \times 9$ e $5 \times 7$, con aree 11, 27 e 35 cm². I lati sono $x$ e $12 - x$, e $x (12 - x) = 36 - (x - 6)^2$, quindi il quadrato con lato 6 cm ha l'area massima, 36 cm².

(b) Per esempio $0.24 \times 100$: l'area è 24 cm², e il perimetro è 200.48 cm.
:::

::: solution exr:ara-parallelogram-point
Sia $h$ l'altezza del parallelogramma sulla base $AB$. La perpendicolare per $P$ alla retta $AB$ incontra le rette $AB$ e $DC$, e $P$ è compreso tra i due punti d'incontro, quindi le distanze $x$ e $y$ da $P$ a tali rette soddisfano $x + y = h$. I triangoli $PAB$ e $PCD$ hanno basi $AB = CD$ e altezze $x$ e $y$. Quindi la somma delle loro aree è $\tfrac12 \cdot AB \cdot (x + y) = \tfrac12 \cdot AB \cdot h$, metà dell'area del parallelogramma.
:::

::: solution exr:ara-butterfly
I triangoli $ABD$ e $ABC$ hanno la stessa base $AB$, e $D$ e $C$ stanno su una parallela a $AB$. Per il @thm:ara-same-base hanno aree uguali. Il primo è composto da $ABO$ e $AOD$, il secondo da $ABO$ e $BOC$. Sottrai l'area di $ABO$ (per la @prop:ara-parts).
:::

::: solution exr:ara-varignon
Nel triangolo $ABD$, il segmento $DP$ è una mediana, quindi $\operatorname{area}(APD) = \tfrac12 \operatorname{area}(ABD)$. Nel triangolo $APD$, il segmento $PS$ è una mediana, quindi $\operatorname{area}(APS) = \tfrac12 \operatorname{area}(APD) = \tfrac14 \operatorname{area}(ABD)$. Allo stesso modo $\operatorname{area}(CRQ) = \tfrac14 \operatorname{area}(CDB)$, e i due angoli in $A$ e $C$ hanno insieme un quarto di $\operatorname{area}(ABCD)$, perché la diagonale $BD$ taglia $ABCD$ in $ABD$ e $CDB$. La diagonale $AC$ dà lo stesso risultato per gli angoli in $B$ e $D$. I quattro angoli hanno metà dell'area, quindi $PQRS$ ha l'altra metà.
:::

::: solution exr:ara-midpoint-triangle
La mediana $CF$ dà $\operatorname{area}(AFC) = \tfrac12 \operatorname{area}(ABC)$. Nel triangolo $AFC$, il segmento $FE$ è una mediana, quindi $\operatorname{area}(AFE) = \tfrac14 \operatorname{area}(ABC)$. Allo stesso modo i triangoli $BDF$ e $CED$ hanno ciascuno un quarto dell'area. I quattro triangoli riempiono $ABC$ senza sovrapposizioni, quindi $DEF$ ha il quarto rimanente.
:::

::: solution exr:ara-dart
La retta $BD$ incontri $AC$ in $O$. Con la rientranza in $D$, il punto $D$ è interno al triangolo $ABC$ e compreso tra $B$ e $O$. Il quadrilatero è il triangolo $ABC$ meno il triangolo $ADC$, quindi per la @prop:ara-parts la sua area è $\tfrac12 \cdot AC \cdot BO - \tfrac12 \cdot AC \cdot DO = \tfrac12 \cdot AC \cdot BD$.
:::

::: solution exr:ara-divide
(a) I triangoli hanno la stessa altezza da $A$, quindi le loro aree stanno nel rapporto $2 : 3$ (per il @lem:smr-same-height).

(b) Il triangolo piccolo ha metà dell'area, quindi $(AD / AB)^2 = \tfrac12$ per il @thm:smr-area-ratio, e $AD = 10 / \sqrt2 = 5\sqrt2 \approx 7.07$ cm.

(c) $(AD / AB)^2 = \tfrac13$, quindi $AD = AB / \sqrt3 \approx 0.577 \cdot AB$.
:::

::: solution exr:ara-pentagon
Per $D$ traccia la parallela alla diagonale $CE$, che incontra la retta $BC$ in $F$, oltre $C$. I triangoli $CDE$ e $CFE$ hanno la stessa base $CE$ e i vertici opposti su una parallela a questa base, quindi hanno la stessa area (per il @thm:ara-same-base). Quindi il pentagono ha l'area del quadrilatero $ABFE$. Ora applica l'@ex:ara-quad-to-triangle a $ABFE$: per $F$ traccia la parallela a $BE$, che incontra la retta $AB$ in $G$. Il triangolo $AGE$ ha l'area del pentagono.
:::

::: solution exr:ara-hexagon
Ogni triangolo equilatero con lato 6 cm ha altezza $\sqrt{36 - 9} = 3\sqrt3$ cm e area $\tfrac12 \cdot 6 \cdot 3\sqrt3 = 9\sqrt3$ cm². L'esagono ha area $54\sqrt3 \approx 93.5$ cm². La distanza da $O$ a ciascun lato è l'altezza $3\sqrt3$ cm, e la @prop:ara-inradius dà $\tfrac12 \cdot 36 \cdot 3\sqrt3 = 54\sqrt3$ cm².
:::

::: solution exr:ara-opposite-sides
Aree uguali sulla base $AB$ danno altezze uguali: $PP' = QQ'$, dove $P'$ e $Q'$ sono i piedi delle perpendicolari sulla retta $AB$. Il segmento $PQ$ interseca la retta $AB$ in un punto $K$ (Assioma 3). Se $P' = K$, allora $PK$ è perpendicolare ad $AB$, quindi anche $Q' = K$, e $PK = QK$. Altrimenti i triangoli rettangoli $PP'K$ e $QQ'K$ hanno angoli opposti al vertice uguali in $K$ e $PP' = QQ'$, quindi sono congruenti per il criterio AAL (per il @thm:pll-aas), e $PK = QK$.
:::

::: hint exr:ara-equal-thirds
I triangoli $PCA$ e $PCB$ hanno il lato comune $CP$. Usa l'@exr:ara-opposite-sides con $CP$ come base.
:::

::: solution exr:ara-equal-thirds
La retta $CP$ passa per il punto $P$ interno al triangolo, quindi separa $A$ da $B$. I triangoli $CPA$ e $CPB$ hanno base $CP$ e aree uguali, quindi per l'@exr:ara-opposite-sides la retta $CP$ divide a metà $AB$: passa per il punto medio di $AB$. Quindi $P$ sta sulla mediana da $C$. Allo stesso modo sta sulle mediane da $A$ e $B$.
:::

::: hint exr:ara-fractions
Scrivi entrambi i membri con denominatore 12, e taglia il quadrato unitario in quadratini con lato $\tfrac1{12}$.
:::

::: solution exr:ara-fractions
Il quadrato unitario è formato da 144 quadratini congruenti con lato $\tfrac1{12}$. Per (b) e (c) hanno aree uguali, che sommate danno 1, quindi ciascuno ha area $\tfrac1{144}$. Il rettangolo con lati $\tfrac8{12}$ e $\tfrac{15}{12}$ è formato da $8 \cdot 15 = 120$ quadratini, quindi per (c) la sua area è $\tfrac{120}{144} = \tfrac56$.
:::

::: hint exr:ara-heron
Sia $c = AB$, sia $H$ il piede dell'altezza $h$ da $C$, e sia $x = AH$, preso negativo se $H$ sta dalla parte opposta di $A$ rispetto a $B$. Il teorema di Pitagora nei due triangoli rettangoli dà $b^2 - x^2 = h^2 = a^2 - (c - x)^2$. Risolvi per $x$, poi scrivi $4c^2h^2$ come differenza di due quadrati, due volte.
:::

::: solution exr:ara-heron
Da $b^2 - x^2 = a^2 - (c - x)^2$ si ottiene $x = \frac{b^2 + c^2 - a^2}{2c}$. Allora
$$ 4c^2 h^2 = 4b^2c^2 - (b^2 + c^2 - a^2)^2 = (2bc - b^2 - c^2 + a^2)(2bc + b^2 + c^2 - a^2) = \bigl(a^2 - (b - c)^2\bigr)\bigl((b + c)^2 - a^2\bigr) , $$
cioè $(a - b + c)(a + b - c)(b + c - a)(a + b + c) = 16 (s - b)(s - c)(s - a) s$. L'area al quadrato è $\tfrac14 c^2 h^2 = s(s - a)(s - b)(s - c)$. Per 13, 14, 15: $s = 21$, e $\sqrt{21 \cdot 8 \cdot 7 \cdot 6} = \sqrt{7056} = 84$, come nell'@exr:ara-heights.
:::

::: hint exr:ara-cut-parallelogram
Il lato superiore si sposta di 2 verso sinistra a ogni passo.
:::

::: solution exr:ara-cut-parallelogram
(a) I lati superiori sono da $(5, 1)$ a $(7, 1)$, poi da $(3, 1)$ a $(5, 1)$, poi da $(1, 1)$ a $(3, 1)$. L'ultimo condivide il pezzo da $(1, 1)$ a $(2, 1)$ con il lato superiore del rettangolo, da $(0, 1)$ a $(2, 1)$. Quindi la catena ha tre parallelogrammi, e tre passi del Caso 1 conducono al rettangolo.

(b) Il parallelogramma con lato superiore da $(1, 1)$ a $(3, 1)$ perde il triangolo con vertici $B$, $(2, 1)$ e $(3, 1)$ alla sua estremità destra. Spostato di 2 verso sinistra, questo triangolo riempie il triangolo con vertici $A$, $(0, 1)$ e $(1, 1)$, e i pezzi formano il rettangolo.
:::

::: hint exr:ara-two-squares
Metti i vertici in $(0, 0)$, $(4, 0)$, $(7, 0)$, in modo che $P = (3, 0)$. Ruota ogni triangolo rettangolo tagliato di un quarto di giro attorno al suo vertice superiore.
:::

::: solution exr:ara-two-squares
(a) L'area totale è $9 + 16 = 25$ cm², quindi per il @thm:ara-bolyai i due quadrati sono equiscomponibili con il quadrato di lato 5 cm.

(b) Il quadrato grande ha vertici $(0, 0)$ e $(4, 4)$, quello piccolo $(4, 0)$ e $(7, 3)$. I tagli vanno da $P = (3, 0)$ a $G = (0, 4)$ e a $K = (7, 3)$, entrambi di lunghezza 5 per il teorema di Pitagora. Tagliano il triangolo rettangolo $(0, 0)$, $P$, $G$ con cateti 3 e 4 e il triangolo rettangolo $P$, $(7, 0)$, $K$ con cateti 4 e 3. Un quarto di giro attorno a $G$ porta il primo nel triangolo $G$, $(4, 4)$, $(4, 7)$, e un quarto di giro attorno a $K$ porta il secondo nel triangolo $K$, $(4, 3)$, $(4, 7)$. Con il pezzo centrale riempiono il quadrilatero $P K (4, 7) G$. I suoi quattro lati hanno lunghezza 5, e la diagonale da $P$ a $(4, 7)$ ha lunghezza $\sqrt{50}$, quindi i suoi angoli in $K$ e $G$ sono retti per l'inverso di Pitagora (per il @thm:pyt-converse). Un rombo con un angolo retto è un quadrato.
:::

::: hint exr:ara-shoelace
Il triangolo è contenuto nel rettangolo con vertici $(0, 0)$ e $(x_1, y_2)$. Togli tre triangoli rettangoli. Per la seconda parte, prima sposta il triangolo in modo che un vertice sia nell'origine.
:::

::: solution exr:ara-shoelace
I tre triangoli rettangoli esterni a $OPQ$ hanno aree $\tfrac12 x_1 y_1$, $\tfrac12 x_2 y_2$ e $\tfrac12 (x_1 - x_2)(y_2 - y_1)$. Quindi
$$ \operatorname{area}(OPQ) = x_1 y_2 - \tfrac12 x_1 y_1 - \tfrac12 x_2 y_2 - \tfrac12 (x_1 y_2 - x_1 y_1 - x_2 y_2 + x_2 y_1) = \tfrac12 (x_1 y_2 - x_2 y_1) . $$
Traslare il triangolo di $(-2, -1)$ dà un triangolo congruente (LLL) con vertici $(0, 0)$, $(5, 2)$ e $(2, 7)$, che soddisfa le condizioni. La sua area è $\tfrac12 (35 - 4) = 15.5$.
:::
