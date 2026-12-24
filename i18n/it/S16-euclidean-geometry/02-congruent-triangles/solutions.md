---
title: Soluzioni
source: content/S16-euclidean-geometry/02-congruent-triangles/solutions.md
source_hash: "4f62907d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cgr-matching
1. $YZ = VW$ e $\angle W = \angle Z$.
2. Sì. Entrambi mandano $A \to Q$, $B \to R$ e $C \to P$; cambia solo l'ordine delle coppie.
3. No. La seconda manda $C \to Q$, $A \to R$ e $B \to P$, che è una corrispondenza diversa.
:::

::: answer chk:cgr-sas
1. L'angolo $\angle PQR$ in $Q$, dove si incontrano i due lati.
2. Sì: $\angle B$ è compreso tra $AB$ e $BC$, e $\triangle ABC \cong \triangle XYZ$.
3. No. L'angolo in $A$ non è compreso tra i lati $AB$ e $BC$, quindi non si applica il criterio LAL.
:::

::: answer chk:cgr-base-angles
1. $\angle Q = \angle R$, e la base è $QR$.
2. $\angle C = \angle B = 73^\circ$. Le lunghezze non servono.
3. La corrispondenza $A \to A$, $B \to B$, $C \to C$ dà solo $\angle B = \angle B$. Serve la corrispondenza che manda $B$ in $C$.
:::

::: answer chk:cgr-asa
1. $KM$.
2. $B \to Q$ e $C \to R$, quindi $A \to P$, e $\triangle ABC \cong \triangle PQR$.
3. Sulla semiretta opposta, $C'$ formerebbe con $DE$ un angolo di $180^\circ - \angle EDF$, per gli angoli adiacenti. Allora la riga 2 sarebbe falsa e il criterio LAL non si potrebbe applicare.
:::

::: answer chk:cgr-sss
1. $A \to Y$, $B \to Z$ e $C \to X$, quindi $\triangle ABC \cong \triangle YZX$.
2. Allora il segmento $CG$ incontra la retta $AB$ in un punto $H$, per l'Assioma 3, ed esistono i due triangoli isosceli $ACG$ e $BCG$.
3. Sì. La diagonale divide il telaio in due triangoli. Per il criterio LLL gli angoli di ogni triangolo sono fissati, quindi anche gli angoli del telaio, che sono angoli dei triangoli o loro somme, sono fissati.
:::

::: answer chk:cgr-using
1. LLL, con il lato comune $AC$.
2. No. L'angolo in $P$ non è compreso tra $PQ$ e $QR$. Questo è il caso LLA, che non è un criterio.
3. Passo 4. Il punto $E$ è oltre $B$, quindi $AB = AE - EB$ e non $AE + EB$. La figura mette $P$ dentro il triangolo, e la dimostrazione lo ricavava dalla figura.
:::

## Esercizi

::: solution exr:cgr-list-parts
(a) $PQ = ST$, $QR = TU$, $RP = US$, $\angle P = \angle S$, $\angle Q = \angle T$ e $\angle R = \angle U$.

(b) $\angle R = \angle U$, e $QR = TU$.

(c) $\triangle RPQ \cong \triangle UST$.
:::

::: solution exr:cgr-find-matching
(a) $K \to X$, $L \to Z$ e $M \to Y$.

(b) LAL: $KL = XZ$, $\angle L = \angle Z$ e $LM = ZY$, e l'angolo è compreso tra i due lati. Quindi $\triangle KLM \cong \triangle XZY$.

(c) $\angle X$.
:::

::: solution exr:cgr-which-test
(a) LAL, $\triangle ABC \cong \triangle DEF$. (b) ALA, $\triangle ABC \cong \triangle DEF$. (c) Nessun criterio: l'angolo in $A$ non è compreso tra $AB$ e $BC$. (d) Nessun criterio. (e) LLL, $\triangle ABC \cong \triangle EFD$. (f) ALA con la corrispondenza $C \to E$, $A \to D$, $B \to F$, quindi $\triangle ABC \cong \triangle DFE$.
:::

::: solution exr:cgr-included
(a) $\angle HGI$, l'angolo in $G$. (b) $HI$. (c) I lati $HI$ e $IG$ si incontrano in $I$. Gli angoli in $G$ e in $H$ non sono compresi.
:::

::: solution exr:cgr-letter-error
(a) I dati corrispondono ad $A \to E$, $B \to F$ e $C \to D$, non ad $A \to D$, $B \to E$ e $C \to F$.

(b) $\triangle ABC \cong \triangle EFD$.

(c) No. I dati danno $\angle A = \angle E$. Non dicono nulla su $\angle A$ e $\angle D$.
:::

::: solution exr:cgr-base-angle-values
(a) $\angle C = 52^\circ$ e $\angle A = 180^\circ - 104^\circ = 76^\circ$.

(b) $\angle B + \angle C = 140^\circ$ e $\angle B = \angle C$, quindi ciascuno vale $70^\circ$.

(c) $\angle A = \angle B = \angle C$, quindi ciascuno vale $60^\circ$.
:::

::: solution exr:cgr-perp-midpoint
La corrispondenza è $A \to B$, $M \to M$, $P \to P$.

| Enunciato | Motivo |
| --- | --- |
| 1. $AM = BM$ | $M$ è il punto medio di $AB$ |
| 2. $\angle AMP = \angle BMP = 90^\circ$ | $PM$ è perpendicolare ad $AB$ |
| 3. $MP = MP$ | lo stesso segmento |
| 4. $\triangle AMP \cong \triangle BMP$ | LAL, con 1, 2 e 3 |
| 5. $PA = PB$ | parti corrispondenti del 4 |
:::

::: solution exr:cgr-bisect-other
Confronta $\triangle AMD$ con $\triangle BMC$, con $A \to B$, $M \to M$, $D \to C$. Abbiamo $AM = BM$ e $DM = CM$, perché $M$ è il punto medio di entrambi i segmenti. Gli angoli $\angle AMD$ e $\angle BMC$ sono angoli opposti al vertice, quindi sono uguali per il @thm:prf-vertical-angles. Per il criterio LAL, $\triangle AMD \cong \triangle BMC$. Quindi $AD = BC$ e $\angle MAD = \angle MBC$.
:::

::: solution exr:cgr-quad-diagonal
(a) La corrispondenza è $A \to C$, $B \to D$, $C \to A$. Allora $AB = CD$ e $BC = DA$ sono dati, e $CA = AC$ è lo stesso segmento. Per il criterio LLL, $\triangle ABC \cong \triangle CDA$.

(b) L'angolo $\angle ABC$ corrisponde a $\angle CDA$, quindi sono uguali.

(c) $\angle BAC$ corrisponde a $\angle DCA$, e $\angle BCA$ corrisponde a $\angle DAC$.
:::

::: solution exr:cgr-bisector-points
Confronta $\triangle ABP$ con $\triangle ACP$, con $A \to A$, $B \to C$, $P \to P$. Abbiamo $AB = AC$, $\angle BAP = \angle CAP$ perché $AP$ divide a metà l'angolo, e $AP = AP$. Per il criterio LAL, $\triangle ABP \cong \triangle ACP$, quindi $PB = PC$ e $\angle ABP = \angle ACP$.
:::

::: solution exr:cgr-medians-isosceles
Prima dimostrazione. $AM = \tfrac{1}{2}AB = \tfrac{1}{2}AC = AN$. Nei triangoli $\triangle ABN$ e $\triangle ACM$, con $A \to A$, $B \to C$, $N \to M$: $AB = AC$, l'angolo in $A$ è lo stesso angolo in entrambi, e $AN = AM$. Per il criterio LAL i triangoli sono congruenti, quindi $BN = CM$.

Seconda dimostrazione. $MB = \tfrac{1}{2}AB = \tfrac{1}{2}AC = NC$. Gli angoli $\angle MBC$ e $\angle NCB$ sono gli angoli alla base $\angle B$ e $\angle C$, quindi sono uguali per il @thm:cgr-base-angles. Con $BC = CB$, il criterio LAL dà $\triangle MBC \cong \triangle NCB$, con $M \to N$, $B \to C$, $C \to B$. Quindi $MC = NB$.
:::

::: solution exr:cgr-base-points
Confronta $\triangle ABD$ con $\triangle ACE$, con $A \to A$, $B \to C$, $D \to E$. Abbiamo $AB = AC$ e $BD = CE$. Il punto $D$ sta sulla semiretta $BC$ e $E$ sulla semiretta $CB$, quindi $\angle ABD = \angle ABC$ e $\angle ACE = \angle ACB$. Questi sono uguali per il @thm:cgr-base-angles. Per il criterio LAL, $\triangle ABD \cong \triangle ACE$, quindi $AD = AE$.
:::

::: solution exr:cgr-overlap-columns
(a) La corrispondenza è $A \to A$, $B \to C$, $E \to D$.

| Enunciato | Motivo |
| --- | --- |
| 1. $AB = AC$ | ipotesi |
| 2. $\angle BAE = \angle CAD$ | lo stesso angolo: $E$ sta sulla semiretta $AC$ e $D$ sulla semiretta $AB$ |
| 3. $AE = AD$ | ipotesi |
| 4. $\triangle ABE \cong \triangle ACD$ | LAL, con 1, 2 e 3 |
| 5. $BE = CD$ | parti corrispondenti del 4 |

(b) $D$ è compreso tra $A$ e $B$, e $E$ è compreso tra $A$ e $C$, quindi per l'assioma del righello $DB = AB - AD = AC - AE = EC$. Nei triangoli $\triangle DBC$ e $\triangle ECB$, con $D \to E$, $B \to C$, $C \to B$: $DB = EC$, $\angle DBC = \angle ECB$ per il @thm:cgr-base-angles, e $BC = CB$. Per il criterio LAL i triangoli sono congruenti, quindi $\angle BDC = \angle CEB$.
:::

::: solution exr:cgr-circular
In questo capitolo la dimostrazione del criterio LLL (@thm:cgr-sss) usa il @thm:cgr-base-angles in ogni caso. Quindi una dimostrazione del teorema sugli angoli alla base con il criterio LLL presuppone ciò che deve dimostrare: è circolare. Quella dello studente è una dimostrazione corretta in un libro in cui il criterio LLL è dimostrato in altro modo, oppure è assunto come assioma.
:::

::: solution exr:cgr-pond
Confronta $\triangle ACB$ con $\triangle DCE$, con $A \to D$, $C \to C$, $B \to E$. Abbiamo $CA = CD$ e $CB = CE$. La semiretta $CD$ è opposta alla semiretta $CA$, e la semiretta $CE$ è opposta alla semiretta $CB$, quindi $\angle ACB$ e $\angle DCE$ sono angoli opposti al vertice, uguali per il @thm:prf-vertical-angles. Per il criterio LAL i triangoli sono congruenti, quindi $AB = DE = 46$ m.
:::

::: solution exr:cgr-ssa-draw
(a) Disegna il lato dell'angolo in $A$, e disegna una circonferenza di raggio 6 cm con centro in $B$. Incontra il lato in due punti, quindi ci sono due triangoli. Hanno $AC \approx 9.2$ cm e $AC \approx 3.0$ cm.

(b) Un solo triangolo, con $AC \approx 13.5$ cm. La circonferenza di raggio 9 cm incontra la retta del lato due volte, ma il secondo punto sta sulla semiretta opposta, dall'altra parte di $A$. Lì l'angolo in $A$ è $140^\circ$, non $40^\circ$.

(c) Nessun triangolo. La distanza da $B$ alla retta del lato è circa 5.1 cm, che è più di 4 cm, quindi la circonferenza di raggio 4 cm non raggiunge il lato.
:::

::: solution exr:cgr-bisect-construction
$AB = AC$, perché $B$ e $C$ stanno su una circonferenza di centro $A$. $BD = CD$, perché le due circonferenze hanno lo stesso raggio. $AD = AD$. Per il criterio LLL, $\triangle ABD \cong \triangle ACD$, con $A \to A$, $B \to C$, $D \to D$. Quindi $\angle BAD = \angle CAD$. Poiché $D$ è dentro l'angolo, la semiretta $AD$ divide a metà $\angle BAC$.
:::

::: hint exr:cgr-pentagon
Confronta i triangoli $ABC$, $BCD$, $CDE$, $DEA$ ed $EAB$. Ognuno ha due lati del pentagono e l'angolo compreso.
:::

::: solution exr:cgr-pentagon
(a) Nei triangoli $\triangle ABC$ e $\triangle BCD$, con $A \to B$, $B \to C$, $C \to D$: $AB = BC$, $\angle ABC = \angle BCD$ e $BC = CD$. Per il criterio LAL sono congruenti, quindi $AC = BD$. Allo stesso modo $BD = CE$, $CE = DA$ e $DA = EB$. Queste sono le cinque diagonali.

(b) Il triangolo $ABC$ ha $BA = BC$, quindi $\angle BAC = \angle BCA$ per il @thm:cgr-base-angles. Il triangolo $ACD$ ha $AC = AD$ per il punto (a), quindi è isoscele con vertice in $A$.
:::

::: hint exr:cgr-equilateral-outward
Confronta $\triangle ABQ$ con $\triangle APC$. Ogni angolo di un triangolo equilatero misura $60^\circ$, per il @cor:cgr-equilateral e la somma degli angoli. Dimostra che $\angle BAQ = \angle PAC = \angle BAC + 60^\circ$.
:::

::: solution exr:cgr-equilateral-outward
Il punto $Q$ sta dall'altra parte della retta $AC$ rispetto a $B$, e $\angle BAC + 60^\circ < 180^\circ$. Quindi per l'assioma del goniometro $C$ è dentro l'angolo $\angle BAQ$, e $\angle BAQ = \angle BAC + \angle CAQ = \angle BAC + 60^\circ$. Allo stesso modo $\angle PAC = \angle PAB + \angle BAC = 60^\circ + \angle BAC$. Quindi $\angle BAQ = \angle PAC$. Inoltre $AB = AP$ e $AQ = AC$, come lati dei triangoli equilateri. Per il criterio LAL, con $A \to A$, $B \to P$, $Q \to C$, si ha $\triangle ABQ \cong \triangle APC$. Quindi $BQ = PC$.
:::

::: hint exr:cgr-two-isosceles
Usa prima il criterio LLL per dimostrare che $AD$ divide a metà $\angle BAC$. Poi sia $M$ il punto in cui il segmento $AD$ incontra la retta $BC$, e confronta $\triangle ABM$ con $\triangle ACM$.
:::

::: solution exr:cgr-two-isosceles
Nei triangoli $\triangle ABD$ e $\triangle ACD$ abbiamo $AB = AC$, $DB = DC$ e $AD = AD$. Per il criterio LLL, $\triangle ABD \cong \triangle ACD$, quindi $\angle BAD = \angle CAD$.

I punti $A$ e $D$ stanno da parti opposte della retta $BC$, quindi il segmento $AD$ incontra questa retta in un punto $M$, per la @def:prf-axiom-plane. La retta $AD$ non passa per $B$ né per $C$, quindi $M$ è diverso da tutti e due. $M$ sta sulla semiretta $AD$, quindi $\angle BAM = \angle CAM$. Con $AB = AC$ e $AM = AM$, il criterio LAL dà $\triangle ABM \cong \triangle ACM$. Quindi $BM = CM$ e $\angle AMB = \angle AMC$.

$M$ sta sulla retta $BC$ con $BM = CM$ e $B \ne C$. Per l'assioma del righello, il numero di $M$ è a metà tra i numeri di $B$ e $C$, quindi $M$ è il punto medio di $BC$. Allora $\angle AMB$ e $\angle AMC$ formano una coppia di angoli adiacenti, quindi la loro somma è $180^\circ$. Sono uguali, quindi ciascuno vale $90^\circ$.
:::

::: hint exr:cgr-hilbert
Usa l'assioma due volte, una volta con le lettere $B$ e $C$ scambiate. Per il terzo lato, prendi il punto $G$ sulla semiretta $EF$ con $EG = BC$, e ripeti la dimostrazione del criterio ALA.
:::

::: solution exr:cgr-hilbert
Sia $AB = DE$, $AC = DF$ e $\angle A = \angle D$. L'assioma dà $\angle B = \angle E$. Applicato ai triangoli $ACB$ e $DFE$, con $AC = DF$, $AB = DE$ e $\angle A = \angle D$, dà $\angle C = \angle F$.

Resta da dimostrare che $BC = EF$. Per l'assioma del righello, la semiretta $EF$ ha un punto $G$ con $EG = BC$. Applica l'assioma ai triangoli $BAC$ ed $EDG$: $BA = ED$, $BC = EG$, e $\angle ABC = \angle DEF = \angle DEG$, perché $G$ sta sulla semiretta $EF$. Quindi $\angle BAC = \angle EDG$. Allora $\angle EDG = \angle EDF$. I punti $G$ e $F$ stanno su un'unica semiretta con origine in $E$, quindi stanno dalla stessa parte della retta $DE$, per il @lem:prf-ray-one-side. Per l'assioma del goniometro, le semirette $DG$ e $DF$ coincidono. Quindi $G$ sta sulle rette $DF$ ed $EF$, che si incontrano solo in $F$, per il @thm:prf-lines-meet-once. Quindi $G = F$, e $EF = EG = BC$. Tutte e sei le parti sono uguali.
:::

::: hint exr:cgr-quadrilateral-test
(b) Calcola ogni lunghezza con la formula della distanza. (c) Chiediti da che parte della retta $AC$ può stare il punto $D$.
:::

::: solution exr:cgr-quadrilateral-test
(a) Un quadrato di lato 1 cm, e un rombo di lato 1 cm con un angolo di $60^\circ$.

(b) $AB = \sqrt{5}$ e $BC = \sqrt{13}$ in entrambi. $CD = CD' = \sqrt{4.25}$ e $DA = D'A = \sqrt{4.25}$, e $AC = 4$. Ma $BD = \sqrt{1 + 6.25} = \sqrt{7.25} \approx 2.69$ e $BD' = \sqrt{1 + 2.25} = \sqrt{3.25} \approx 1.80$. Il primo quadrilatero è convesso, e il secondo è un aquilone.

(c) Per il criterio LLL il triangolo $ABC$ è determinato da $AB$, $BC$ e $CA$, e il triangolo $ACD$ da $AC$, $CD$ e $DA$. Ma i due triangoli possono essere uniti lungo $AC$ in due modi: con $D$ dall'altra parte della retta $AC$ rispetto a $B$, oppure dalla stessa parte. I due modi danno $D$ e la sua immagine simmetrica $D'$.
:::
