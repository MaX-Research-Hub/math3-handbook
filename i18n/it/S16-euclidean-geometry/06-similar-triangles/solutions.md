---
title: Soluzioni
source: content/S16-euclidean-geometry/06-similar-triangles/solutions.md
source_hash: "0f8bc597"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:smr-intercept
1. Per il @thm:smr-intercept, $AE / AC = AD / AB = 2/8$, quindi $AE = 12 \cdot \tfrac{1}{4} = 3$ e $EC = 12 - 3 = 9$.
2. Per il @cor:smr-intercept-third, $DE / BC = AD / AB = \tfrac{1}{4}$, quindi $DE = 2.5$.
3. Il passo che mostra $\operatorname{area}(BDE) = \operatorname{area}(CDE)$. I punti $B$ e $C$ stanno su una retta parallela a $DE$, quindi i due triangoli con base $DE$ hanno la stessa altezza.
4. Se $AD : DB = \sqrt{2} : 1$, nessun pezzo entra un numero intero di volte sia in $AD$ sia in $DB$, perché allora $AD / DB$ sarebbe una frazione. Quindi non esiste un pezzo unico con cui dividere $AB$.
:::

::: answer chk:smr-converse
1. Sì. $AD / AB = 4/10 = 0.4$ e $AE / AC = 6/15 = 0.4$, quindi $DE$ è parallela a $BC$ per il @thm:smr-intercept-converse.
2. $AE / 15 = 3 / 10$, quindi $AE = 4.5$.
3. Segna $4 + 3 = 7$ passi uguali, unisci il settimo passo con $B$ e traccia la parallela per il quarto passo. Taglia $AB$ in $X$ con $AX : XB = 4 : 3$.
4. L'ultimo passo, che conclude $E' = E$ da $AE' / AC = AE / AC$.
:::

::: answer chk:smr-similar
1. $\angle Y = \angle Q$, e $YZ = 3 \cdot QR = 15$.
2. Il primo triangolo ha angoli $40^\circ$, $75^\circ$ e $180^\circ - 40^\circ - 75^\circ = 65^\circ$. Il secondo ha $75^\circ$, $65^\circ$ e $40^\circ$. Quindi sono simili per il @thm:smr-aa, e i vertici con $40^\circ$, con $75^\circ$ e con $65^\circ$ corrispondono.
3. Due triangoli equilateri sono sempre simili: tutti i loro angoli sono $60^\circ$, quindi si applica il criterio AA. Due triangoli isosceli possono non essere simili: uno può avere l'angolo di $20^\circ$ tra i lati uguali e l'altro $100^\circ$.
4. ALA (@thm:cgr-asa), per i triangoli $AB'C'$ e $DEF$.
:::

::: answer chk:smr-sas-sss
1. I lati 15, 21, 30 sono 3 volte 5, 7, 10, quindi quel triangolo è simile per il @thm:smr-sss. Per 10, 14, 21 i rapporti sono $10/5 = 2$, $14/7 = 2$ e $21/10 = 2.1$, quindi non è simile.
2. Sì. Gli angoli uguali sono in $B$ ed $E$, e i lati a questi angoli hanno rapporti $DE / AB = 6/4 = 1.5$ e $EF / BC = 9/6 = 1.5$. Per il @thm:smr-sas, $\triangle ABC \sim \triangle DEF$.
3. I rettangoli 3 per 5 e 6 per 10 sono simili: tutti gli angoli sono retti e i lati stanno in rapporto 2. I rettangoli 3 per 5 e 5 per 7 non lo sono: $5/3 \ne 7/5$, e l'altro accoppiamento dà $5/5 \ne 7/3$.
4. LLL (@thm:cgr-sss), per i triangoli $AB'C'$ e $DEF$.
:::

::: answer chk:smr-uses
1. $H = \tfrac{2}{3.2} \cdot 40 = 25$ m.
2. $AT = \tfrac{30}{10} \cdot 8 = 24$ m.
3. $BD / DC = 5/7$, quindi $BD = \tfrac{5}{12} \cdot 9 = 3.75$.
4. I raggi del sole sono paralleli, il terreno è piano, e il bastone e la piramide stanno perpendicolari al terreno.
:::

::: answer chk:smr-area
1. Il perimetro è $3 \cdot 12 = 36$ cm e l'area è $3^2 \cdot 6 = 54\ \text{cm}^2$.
2. $k^2 = 50 / 8 = 6.25$, quindi $k = 2.5$.
3. $AD / AB = 1/3$, quindi il triangolo $ADE$ ha $\tfrac{1}{9}$ dell'area di $ABC$, e il trapezio $DBCE$ ne ha $\tfrac{8}{9}$.
4. La figura divide un triangolo in 4 copie di metà dimensione, il che dà $k = 2$. Per $k = 3$ si può dividere in 9 copie, ma per $k = \sqrt{2}$ non esiste una divisione in copie uguali. La dimostrazione del @thm:smr-area-ratio copre ogni $k$.
:::

## Esercizi

::: solution exr:smr-intercept-numbers
Per il @thm:smr-intercept, $AE / EC = AD / DB = 3/5$, quindi $EC = 4.5 \cdot \tfrac{5}{3} = 7.5$ cm e $AC = 4.5 + 7.5 = 12$ cm. Per il @cor:smr-intercept-third, $DE / BC = AD / AB = 3/8$, quindi $DE = 12 \cdot \tfrac{3}{8} = 4.5$ cm.
:::

::: solution exr:smr-converse-numbers
(a) $AD / DB = 6/4 = 1.5$ e $AE / EC = 9/6 = 1.5$. I rapporti sono uguali, quindi $DE$ è parallela a $BC$ per il @thm:smr-intercept-converse.

(b) $AD / AB = 5/8 = 0.625$ e $AE / AC = 7/11 \approx 0.636$. I rapporti sono diversi, quindi $DE$ non è parallela a $BC$; se se se se se se se lo fosse, il @thm:smr-intercept li renderebbe uguali.
:::

::: solution exr:smr-divide-board
(a) Segna 7 passi uguali su una semiretta da $A$, unisci il settimo passo con $B$ e traccia la parallela per il secondo passo. I pezzi dovrebbero essere $\tfrac{2}{7} \cdot 11 \approx 3.14$ cm e $\tfrac{5}{7} \cdot 11 \approx 7.86$ cm.

(b) Segna 3 passi uguali, unisci il terzo con $B$ e traccia le parallele per il primo e per il secondo passo. Ogni parte è $10 / 3 \approx 3.33$ cm. Un righello con i millimetri non può segnare esattamente questa lunghezza, ma la costruzione sì.
:::

::: solution exr:smr-matching
(a) $\angle P = \angle X$, $\angle Q = \angle Y$, $\angle R = \angle Z$.

(b) $XY = 2.5 \cdot PQ = 10$, $YZ = 2.5 \cdot QR = 15$, e $PR = XZ / 2.5 = 8$.
:::

::: solution exr:smr-which-test
(a) I terzi angoli sono $\angle C = 180^\circ - 35^\circ - 85^\circ = 60^\circ$ e $\angle F = 180^\circ - 60^\circ - 35^\circ = 85^\circ$. Quindi gli angoli di entrambi sono $35^\circ$, $60^\circ$ e $85^\circ$, e per il criterio AA, $\triangle ABC \sim \triangle EDF$, con $A \to E$, $B \to F$, $C \to D$.

(b) In ordine crescente i lati sono 3, 5, 7 e 4.5, 7.5, 10.5, con rapporto $1.5$. Quindi i triangoli sono simili per il criterio LLL. La corrispondenza manda $AB = 3$ in $EF = 4.5$, $BC = 5$ in $FD = 7.5$ e $CA = 7$ in $DE = 10.5$. Il vertice $B$ è comune ad $AB$ e $BC$, quindi va nel vertice comune $F$ di $EF$ e $FD$. Allo stesso modo $A \to E$ e $C \to D$: $\triangle ABC \sim \triangle EFD$.

(c) Gli angoli uguali sono in $A$ ed $E$. I lati in $A$ sono 4 e 6, e i lati in $E$ sono $ED = 8$ ed $EF = 12$, in rapporto 2. Per il criterio LAL, $\triangle ABC \sim \triangle EDF$, con $A \to E$, $B \to D$, $C \to F$.
:::

::: solution exr:smr-shadow
L'asta della bandiera e la ragazza sono perpendicolari al terreno, e i raggi sono paralleli, quindi i triangoli sono simili per il criterio AA. L'altezza è $\tfrac{1.5}{1.8} \cdot 9.6 = 8$ m.
:::

::: solution exr:smr-area-numbers
(a) Il perimetro è $3 \cdot 14 = 42$ cm, per la @prop:smr-lengths, e l'area è $9 \cdot 9 = 81\ \text{cm}^2$, per il @thm:smr-area-ratio.

(b) $k^2 = 2$, quindi $k = \sqrt{2} \approx 1.41$.
:::

::: solution exr:smr-x-shape
Gli angoli $\angle AOB$ e $\angle COD$ sono angoli opposti al vertice, quindi sono uguali (@thm:prf-vertical-angles). Gli angoli $\angle OAB$ e $\angle OCD$ sono angoli alterni tra le parallele $AB$ e $CD$ tagliate dalla retta $AC$, quindi sono uguali (@thm:pll-parallel-alternate). Per il @thm:smr-aa, $\triangle OAB \sim \triangle OCD$ con $O \to O$, $A \to C$, $B \to D$. I lati corrispondenti danno $OA / OC = OB / OD = AB / CD$. Con i numeri, $AB = 5 \cdot \tfrac{6}{4} = 7.5$.
:::

::: solution exr:smr-altitude-mean
Gli angoli del triangolo $ABC$ in $A$ e $B$ hanno somma $90^\circ$ (@cor:pll-angle-facts (a)). Nel triangolo rettangolo $ACH$, l'angolo in $C$ è $90^\circ - \angle A$, quindi è uguale a $\angle B$. I triangoli $ACH$ e $CBH$ hanno angoli retti in $H$, e $\angle ACH = \angle CBH$. Per il criterio AA, $\triangle ACH \sim \triangle CBH$ con $A \to C$, $C \to B$, $H \to H$. Quindi $AH / CH = CH / BH$, cioè $CH^2 = AH \cdot HB$.

Con $AH = 4$ e $HB = 9$: $CH^2 = 36$ e $CH = 6$. Per l'@ex:smr-altitude, $AC^2 = AH \cdot AB = 4 \cdot 13 = 52$ e $BC^2 = BH \cdot AB = 9 \cdot 13 = 117$, quindi $AC = 2\sqrt{13} \approx 7.21$ e $BC = 3\sqrt{13} \approx 10.82$.
:::

::: solution exr:smr-bisector-numbers
Per il @thm:smr-angle-bisector, $BD / DC = AB / AC = 8/12 = 2/3$, quindi $BD = \tfrac{2}{5} \cdot 15 = 6$ e $DC = 9$. Per la bisettrice da $B$, $AE / EC = BA / BC = 8/15$, quindi $AE = \tfrac{8}{23} \cdot 12 = \tfrac{96}{23} \approx 4.17$ e $EC = \tfrac{15}{23} \cdot 12 = \tfrac{180}{23} \approx 7.83$.
:::

::: solution exr:smr-trapezoid
(a) Come nell'@exr:smr-x-shape, $\triangle OAB \sim \triangle OCD$ con rapporto $AB / CD = 3$ di $OAB$ rispetto a $OCD$, quindi $AO : OC = 3 : 1$.

(b) Per il @thm:smr-area-ratio, $\operatorname{area}(AOB) : \operatorname{area}(COD) = 9 : 1$.

(c) L'area di $AOB$ è 27. I triangoli $AOD$ e $COD$ hanno basi $AO$ e $OC$ sulla retta $AC$ e vertice comune $D$, quindi per il @lem:smr-same-height, $\operatorname{area}(AOD) = 3 \cdot \operatorname{area}(COD) = 9$. Allo stesso modo $\operatorname{area}(BOC) = 9$. Il trapezio ha area $27 + 9 + 9 + 3 = 48$.
:::

::: solution exr:smr-equivalence
(a) Con l'accoppiamento $A \to A$, $B \to B$, $C \to C$, ogni angolo è uguale a sé stesso e ogni rapporto è 1.

(b) Gli angoli uguali restano uguali quando leggiamo le uguaglianze da destra a sinistra. I rapporti sono $AB / DE = 1/k$, $BC / EF = 1/k$ e $CA / FD = 1/k$.

(c) Gli angoli: $\angle A = \angle D = \angle G$, e allo stesso modo negli altri vertici. I rapporti: $GH / AB = (GH / DE) \cdot (DE / AB) = m k$, e allo stesso modo per l'altra coppia di lati.
:::

::: solution exr:smr-find-error
L'angolo $A$ è compreso tra i lati $AB$ e $AC$, ma i lati dati di $ABC$ sono $AB$ e $BC$. L'angolo compreso tra $AB$ e $BC$ è l'angolo $B$. Quindi l'angolo uguale non è compreso tra i lati proporzionali, e questo è LLA, non LAL (@pit:smr-ssa). La conclusione diventa corretta se sostituiamo $\angle A = \angle D$ con $\angle B = \angle E$: allora LAL dà $\triangle ABC \sim \triangle DEF$.
:::

::: solution exr:smr-mirror
Siano $T$ il piede e $P$ la cima dell'albero, $M$ lo specchio, $L$ il punto sul terreno sotto gli occhi $E$ di Lan. I raggi $PM$ e $ME$ formano angoli uguali con il terreno, quindi $\angle PMT = \angle EML$. L'albero e Lan sono perpendicolari al terreno, quindi gli angoli in $T$ e $L$ sono retti. Per il criterio AA, $\triangle PTM \sim \triangle ELM$, e $PT / EL = TM / LM$. Quindi $PT = 1.5 \cdot \tfrac{12}{1.6} = 11.25$ m.
:::

::: solution exr:smr-half-area
(a) Il triangolo $ADE$ è simile ad $ABC$ con rapporto $k = AD / AB$, e la sua area è $k^2$ volte l'area di $ABC$. Da $k^2 = \tfrac{1}{4}$ si ha $k = \tfrac{1}{2}$, quindi $AD = 6$ cm: $D$ è il punto medio di $AB$.

(b) Ora $k^2 = \tfrac{1}{2}$, quindi $k = 1 / \sqrt{2}$ e $AD = 12 / \sqrt{2} = 6\sqrt{2} \approx 8.49$ cm, cioè circa 84.9 mm.
:::

::: solution exr:smr-midsegment
Siano $D$ ed $E$ i punti medi di $AB$ e $AC$. Allora $AD / AB = \tfrac{1}{2} = AE / AC$, quindi $DE$ è parallela a $BC$ per il @thm:smr-intercept-converse. Per il @cor:smr-intercept-third, $DE / BC = AD / AB = \tfrac{1}{2}$, quindi $DE = \tfrac{1}{2} BC$.
:::

::: hint exr:smr-medians
Confronta i triangoli $ABM$ e $DEN$: che cosa sai sugli angoli in $B$ ed $E$, e sui lati a questi angoli?
:::

::: solution exr:smr-medians
Gli angoli in $B$ ed $E$ sono uguali, $DE = k \cdot AB$, e $EN = \tfrac{1}{2} EF = \tfrac{1}{2} k \cdot BC = k \cdot BM$. Per il criterio LAL (@thm:smr-sas), $\triangle ABM \sim \triangle DEN$ con rapporto $k$, quindi $DN = k \cdot AM$.

Per le bisettrici: la bisettrice dell'angolo $A$ incontra $BC$ in $P$, e quella dell'angolo $D$ incontra $EF$ in $Q$. Allora $\angle BAP = \tfrac{1}{2} \angle A = \tfrac{1}{2} \angle D = \angle EDQ$ e $\angle B = \angle E$. Per il criterio AA, $\triangle ABP \sim \triangle DEQ$, con rapporto $DE / AB = k$, quindi $DQ = k \cdot AP$.
:::

::: hint exr:smr-bisector-converse
La bisettrice dell'angolo $A$ incontra $BC$ in $D'$. Usa il @thm:smr-angle-bisector e il @lem:smr-one-point per mostrare che $D' = D$.
:::

::: solution exr:smr-bisector-converse
La bisettrice dell'angolo $A$ incontra $BC$ in $D'$. Per il @thm:smr-angle-bisector, $BD' / D'C = AB / AC = BD / DC$. Chiama questo numero $r$. Da $BD' / D'C = r$ si ha $BD' / BC = BD' / (BD' + D'C) = r / (r + 1)$, e allo stesso modo $BD / BC = r / (r + 1)$. Per il @lem:smr-one-point, un solo punto del segmento $BC$ ha questo rapporto, quindi $D' = D$, e $AD$ è la bisettrice.
:::

::: hint exr:smr-square-in-triangle
Sia $s$ il lato del quadrato. Il lato superiore del quadrato taglia un piccolo triangolo in $A$. In che rapporto sta con $ABC$, e qual è la sua altezza?
:::

::: solution exr:smr-square-in-triangle
Sia il quadrato $PQRS$ con $P$ e $Q$ su $BC$, $S$ su $AB$ e $R$ su $AC$, e sia $s$ il suo lato. Il lato $SR$ è opposto a $PQ$ nel quadrato, quindi è parallelo a $BC$. Per il @lem:smr-parallel-similar, $\triangle ASR \sim \triangle ABC$ con rapporto $SR / BC = s / a$. L'altezza di $ASR$ da $A$ è l'altezza di $ABC$ meno la distanza tra le parallele $SR$ e $BC$, cioè $h - s$. Per la @prop:smr-lengths, $(h - s) / h = s / a$. Allora $ah - as = hs$, e $s = ah / (a + h)$. Per $a = h$ il lato è $s = a/2$.
:::

::: hint exr:smr-poles
Le corde si incrociano in $X$; sia $Y$ il punto del terreno sotto $X$. Usa il @cor:smr-intercept-third due volte, una per ciascuno dei due triangoli che hanno per lati una corda e il terreno, e somma le due equazioni.
:::

::: solution exr:smr-poles
Il primo palo è $AB$, con piede $B$; il secondo è $CD$, con piede $D$. Le corde $AD$ e $CB$ si incrociano in $X$, e $Y$ è il piede della perpendicolare da $X$ al terreno, con altezza $y = XY$. I segmenti $AB$, $XY$ e $CD$ sono tutti perpendicolari al terreno, quindi sono paralleli (@thm:pll-alternate-parallel). Nel triangolo $DBA$ la retta $XY$ è parallela ad $AB$, quindi $y / a = DY / DB$ per il @cor:smr-intercept-third. Nel triangolo $BDC$ la retta $XY$ è parallela a $CD$, quindi $y / b = BY / BD$. Somma: $y / a + y / b = (DY + BY) / BD = 1$. Quindi $y = ab / (a + b)$. Per $a = 3$ m e $b = 6$ m, $y = 18 / 9 = 2$ m.
:::

::: hint exr:smr-external-bisector
Da' i nomi in modo che $AB > AC$. Per $C$ traccia la parallela ad $AD$: incontra $AB$ in un punto $E$. Mostra che $AE = AC$, poi applica il @thm:smr-intercept nel triangolo $BAD$. Se $AB = AC$, confronta la bisettrice esterna con la retta $BC$.
:::

::: hint exr:smr-golden
(a) Trova tutti gli angoli: il triangolo $BCD$ ha angoli $36^\circ$, $72^\circ$ e $72^\circ$. (b) Scrivi $DC = 1 - x$ e usa i rapporti della @def:smr-similar. (c) In un pentagono regolare, un lato e le due diagonali dal vertice opposto formano un triangolo con angoli $36^\circ$, $72^\circ$ e $72^\circ$.
:::
