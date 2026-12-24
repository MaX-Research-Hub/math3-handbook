---
title: Soluzioni
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/solutions.md
source_hash: "5cb1806c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pll-exterior
1. Ciascun angolo interno non adiacente è minore di $70^\circ$, per il @thm:pll-exterior-inequality. L'angolo interno nello stesso vertice forma con l'angolo esterno una coppia di angoli adiacenti, quindi è $180^\circ - 70^\circ = 110^\circ$.
2. No. I due angoli hanno somma $185^\circ$ e per il @cor:pll-two-angles due angoli qualsiasi di un triangolo hanno somma minore di $180^\circ$.
3. Il triangolo $CEM$, con la corrispondenza $A \leftrightarrow C$, $B \leftrightarrow E$, $M \leftrightarrow M$.
:::

::: answer chk:pll-alternate
1. Sì. Angoli corrispondenti uguali danno rette parallele, per il @cor:pll-corresponding-parallel.
2. L'angolo in $Q$ alterno a $\angle QPR$ sta dalla parte di $t$ opposta a $R$. Per dargli un nome serve un punto di $m$ da quella parte: $S$. Con $Q$ compreso tra $R$ e $S$, la semiretta $QS$ prolunga il lato $RQ$, quindi $\angle SQP$ è un angolo esterno del triangolo $PQR$.
3. Il punto $Q$ sta dalla parte di $\ell$ opposta a $P$, per la costruzione. Per la @def:prf-axiom-plane, il segmento che unisce due punti che stanno da parti opposte di una retta incontra la retta.
:::

::: answer chk:pll-postulate
1. Per un punto che non sta su una retta passa al massimo una retta parallela alla retta data. Il @cor:pll-parallel-exists afferma che ce n'è almeno una, e richiede solo gli Assiomi da 1 a 5. Quindi ce n'è esattamente una.
2. Se l'angolo di $73^\circ$ è compreso tra $\ell$ e $m$, l'angolo coniugato interno su $m$ dalla stessa parte è $180^\circ - 73^\circ = 107^\circ$, per il @thm:pll-parallel-alternate.
3. Si intersecano, perché $85^\circ + 92^\circ = 177^\circ < 180^\circ$. Per il @thm:pll-euclid-fifth si intersecano dalla parte della trasversale in cui si trovano questi due angoli.
:::

::: answer chk:pll-angle-sum
1. Il terzo angolo è $180^\circ - 38^\circ - 57^\circ = 85^\circ$. Gli angoli esterni sono $180^\circ$ meno ciascun angolo: $142^\circ$, $123^\circ$ e $95^\circ$.
2. $90^\circ - 24^\circ = 66^\circ$, per il @cor:pll-angle-facts (a).
3. I passi 2 e 3, che usano il @thm:pll-parallel-alternate. Il passo 1 usa il @cor:pll-parallel-exists, e il passo 4 usa l'assioma del goniometro, quindi non hanno bisogno dell'Assioma 6.
4. No. Primo motivo: i due angoli alla base sono uguali, quindi entrambi sarebbero di $90^\circ$, e il @cor:pll-one-obtuse vieta due angoli così. Secondo motivo: per la somma degli angoli il terzo angolo sarebbe $180^\circ - 90^\circ - 90^\circ = 0^\circ$, e un angolo di un triangolo è maggiore di $0^\circ$. Il primo motivo non richiede l'Assioma 6.
:::

::: answer chk:pll-polygons
1. La somma degli angoli è $6 \cdot 180^\circ = 1080^\circ$, e ciascun angolo di un ottagono regolare è $1080^\circ / 8 = 135^\circ$.
2. Gli angoli esterni di un poligono regolare di $n$ lati sono ciascuno di $360^\circ / n$. Per $25^\circ$ servirebbe $n = 360/25 = 14{,}4$, che non è un numero intero, quindi no. Per $24^\circ$, $n = 15$, quindi sì.
3. Lo usiamo per sapere che ciascuna diagonale $A_1 A_k$ sta all'interno dell'angolo del poligono in $A_1$ e all'interno dell'angolo in $A_k$. Allora, per la somma degli angoli, gli angoli dei triangoli formano esattamente gli angoli del poligono.
:::

::: answer chk:pll-aas
1. Sì, per AAL. Il lato $AB$ è opposto all'angolo $C$ e $DE$ è opposto all'angolo corrispondente $F$. La corrispondenza è $A \leftrightarrow D$, $B \leftrightarrow E$, $C \leftrightarrow F$.
2. No. La distanza da $B$ alla retta $AC$ è $3.5$, la metà di $AB$, perché l'angolo in $A$ è $30^\circ$. Il raggio 5 è maggiore di $3.5$ e minore di $AB = 7$. Quindi la circonferenza di centro $B$ e raggio 5 incontra la semiretta da $A$ due volte, come nella @fig:pll-ssa. Ci sono due triangoli, con $AC \approx 9.6$ e $AC \approx 2.5$.
3. Un ingrandimento conserva tutti gli angoli e cambia le lunghezze. Per esempio, i triangoli equilateri di lato 1 e 2 hanno gli stessi tre angoli, $60^\circ$ ciascuno, ma non sono congruenti.
:::

## Esercizi

::: solution exr:pll-eight-angles
Nell'incrocio in cui si trova l'angolo di $72^\circ$, l'angolo opposto al vertice è di $72^\circ$ (@thm:prf-vertical-angles), e gli altri due angoli sono $180^\circ - 72^\circ = 108^\circ$ (coppie di angoli adiacenti, @eq:pll-linear-pair). Le rette sono parallele, quindi ciascun angolo nell'altro incrocio è uguale all'angolo corrispondente nel primo incrocio, per il @thm:pll-parallel-alternate. Quindi i sette angoli sono tre di $72^\circ$ e quattro di $108^\circ$.
:::

::: solution exr:pll-exterior-numbers
Per il @cor:pll-exterior-angle l'altro angolo interno non adiacente è $125^\circ - 50^\circ = 75^\circ$. L'angolo nel vertice dell'angolo esterno è $180^\circ - 125^\circ = 55^\circ$. Verifica: $50^\circ + 75^\circ + 55^\circ = 180^\circ$.
:::

::: solution exr:pll-ratio-angles
Siano gli angoli $x$, $2x$ e $3x$. Allora $6x = 180^\circ$, quindi $x = 30^\circ$, e gli angoli sono $30^\circ$, $60^\circ$ e $90^\circ$. È un triangolo rettangolo.
:::

::: solution exr:pll-polygon-numbers
(a) $(10 - 2) \cdot 180^\circ = 1440^\circ$.

(b) $1440^\circ / 10 = 144^\circ$.

(c) Gli angoli esterni hanno somma $360^\circ$ per il @cor:pll-exterior-sum, quindi ci sono $360 / 24 = 15$ lati.
:::

::: solution exr:pll-which-parallel
(a) Sì, perché $100^\circ + 80^\circ = 180^\circ$, per il @cor:pll-corresponding-parallel.

(b) No, non sono parallele. Se lo fossero, gli angoli alterni sarebbero uguali per il @thm:pll-parallel-alternate.

(c) Sì, angoli corrispondenti uguali danno rette parallele, per il @cor:pll-corresponding-parallel.
:::

::: solution exr:pll-isosceles-apex
Entrambi gli angoli alla base sono di $34^\circ$ per il @thm:cgr-base-angles. L'angolo tra i lati uguali è $180^\circ - 2 \cdot 34^\circ = 112^\circ$. L'angolo esterno in quel vertice è $180^\circ - 112^\circ = 68^\circ$, che è anche $34^\circ + 34^\circ$, come afferma il @cor:pll-exterior-angle.
:::

::: solution exr:pll-zigzag
Sia $k$ la retta per $X$ parallela alla retta per $U$ (@cor:pll-parallel-exists). Per il @cor:pll-transitive, $k$ è parallela anche alla retta per $V$. Sia $Y$ un punto di $k$ dalla parte di $U$ e $V$, come in figura. La retta $k$ sta tra le due parallele, quindi $U$ e $V$ stanno da parti opposte di $k$, e la semiretta $XY$ sta all'interno dell'angolo $\angle UXV$.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle UXY = a$ | angoli alterni della trasversale $UX$ tra due parallele, @thm:pll-parallel-alternate |
| 2. $\angle YXV = b$ | angoli alterni della trasversale $VX$, @thm:pll-parallel-alternate |
| 3. $x = \angle UXY + \angle YXV$ | $Y$ è interno a $\angle UXV$; somma degli angoli |
| 4. $x = a + b$ | 1, 2 e 3 |
:::

::: solution exr:pll-co-interior-columns
La trasversale $t$ interseca le parallele $\ell$ in $P$ e $m$ in $Q$. Sia $\alpha$ un angolo in $P$ tra le rette, e $\beta$ il suo angolo coniugato interno in $Q$. Sia $\gamma$ l'altro angolo in $Q$ tra le rette.

| Enunciato | Motivo |
| --- | --- |
| 1. $\ell$ e $m$ sono parallele | ipotesi |
| 2. $\gamma = \alpha$ | $\alpha$ e $\gamma$ sono angoli alterni; 1 e @thm:pll-parallel-alternate |
| 3. $\beta + \gamma = 180^\circ$ | $\beta$ e $\gamma$ formano una coppia di angoli adiacenti, @eq:pll-linear-pair |
| 4. $\alpha + \beta = 180^\circ$ | 2 e 3 |
:::

::: solution exr:pll-isosceles-parallel
Sia $F$ un punto sulla semiretta opposta a $AB$, in modo che $\angle CAF$ sia l'angolo esterno in $A$. Sia $E$ un punto di $\ell$ dalla parte opposta a $B$ rispetto alla retta $AC$. Allora la semiretta $AE$ sta all'interno di $\angle CAF$.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle EAC = \angle ACB$ | angoli alterni della trasversale $AC$, @thm:pll-parallel-alternate |
| 2. $\angle FAE = \angle ABC$ | angoli corrispondenti della trasversale $BF$, @thm:pll-parallel-alternate |
| 3. $\angle ABC = \angle ACB$ | $AB = AC$ e @thm:cgr-base-angles |
| 4. $\angle FAE = \angle EAC$ | 1, 2 e 3 |

Quindi $\ell$ divide a metà l'angolo esterno in $A$.
:::

::: solution exr:pll-median-right
| Enunciato | Motivo |
| --- | --- |
| 1. $MA = MB = MC$ | ipotesi, e $M$ è il punto medio di $BC$ |
| 2. $\angle MAB = \angle B$ | 1, triangolo $MAB$ e @thm:cgr-base-angles |
| 3. $\angle MAC = \angle C$ | 1, triangolo $MAC$ e @thm:cgr-base-angles |
| 4. $\angle BAC = \angle MAB + \angle MAC$ | $M$ è compreso tra $B$ e $C$, quindi è interno a $\angle BAC$; somma degli angoli |
| 5. $\angle BAC = \angle B + \angle C$ | 2, 3 e 4 |
| 6. $\angle B + \angle C + \angle BAC = 180^\circ$ | @thm:pll-angle-sum |
| 7. $2\angle BAC = 180^\circ$, quindi $\angle BAC = 90^\circ$ | 5 e 6 |
:::

::: solution exr:pll-quadrilateral-sum
| Enunciato | Motivo |
| --- | --- |
| 1. $C$ è interno a $\angle DAB$, e $A$ è interno a $\angle BCD$ | $ABCD$ è convesso; il fatto dopo la @def:pll-convex |
| 2. $\angle DAB = \angle DAC + \angle CAB$ | 1 e somma degli angoli |
| 3. $\angle BCD = \angle BCA + \angle ACD$ | 1 e somma degli angoli |
| 4. $\angle CAB + \angle B + \angle BCA = 180^\circ$ | triangolo $ABC$, @thm:pll-angle-sum |
| 5. $\angle DAC + \angle ACD + \angle D = 180^\circ$ | triangolo $ACD$, @thm:pll-angle-sum |
| 6. $\angle DAB + \angle B + \angle BCD + \angle D = 360^\circ$ | somma di 4 e 5, poi 2 e 3 |

La convessità è usata nel passo 1. Senza convessità la diagonale $AC$ può stare all'esterno del quadrilatero, come mostra l'@exr:pll-dart.
:::

::: solution exr:pll-find-error
La dimostrazione usa il @thm:pll-polygon-sum, e la dimostrazione di quel teorema usa il @thm:pll-angle-sum. Quindi la «dimostrazione» presuppone ciò che deve dimostrare. È circolare, come nel @pit:pll-circular. C'è anche una lacuna minore: non mostra che $ABDC$ è convesso, cosa di cui il @thm:pll-polygon-sum ha bisogno.
:::

::: solution exr:pll-aas-use
Confronta i triangoli $ABD$ e $ACD$. Hanno $\angle ABD = \angle ACD$ (ipotesi), $\angle ADB = \angle ADC = 90^\circ$, e il lato comune $AD$. In entrambi i triangoli il lato $AD$ è opposto all'angolo in $B$ o in $C$. Per il criterio AAL, @thm:pll-aas, con la corrispondenza $B \leftrightarrow C$, $D \leftrightarrow D$, $A \leftrightarrow A$, i triangoli sono congruenti, quindi $BD = CD$. Il criterio ALA non si applica direttamente, perché il lato noto $AD$ non è compreso tra i due angoli noti.
:::

::: solution exr:pll-ssa-numbers
La circonferenza di centro $B$ e raggio 4 cm incontra in due punti il secondo lato dell'angolo in $A$. I due triangoli hanno $AC \approx 6.2$ cm e $AC \approx 1.4$ cm. Quando $BC = 6$ cm, il punto $A$ è interno alla circonferenza di centro $B$ e raggio 6 cm, perché $AB = 5 < 6$. Supponi che due punti $C$ e $C'$ della semiretta da $A$ soddisfino $BC = BC' = 6$, con $C$ compreso tra $A$ e $C'$. Il triangolo $BCC'$ è isoscele, quindi $\angle BCC'$ è acuto per il @cor:pll-one-obtuse. Allora $\angle BCA$, che è adiacente a questo, è ottuso. Il Capitolo 4 dimostra che in un triangolo il lato opposto all'angolo maggiore è il lato maggiore, quindi nel triangolo $ABC$ si ottiene $AB > BC$, cioè $5 > 6$. Questo è falso, dunque esiste un solo triangolo.
:::

::: solution exr:pll-star
Diamo un nome ai punti d'intersezione che ci servono. Sia $P$ il punto in cui $AC$ interseca $BE$, e $Q$ il punto in cui $AD$ interseca $BE$. Allora $P$ è compreso tra $A$ e $C$, $Q$ è compreso tra $A$ e $D$, e $P$, $Q$ sono entrambi compresi tra $B$ ed $E$, con $P$ più vicino a $B$.

Nel triangolo $PCE$, l'angolo in $C$ è l'angolo della punta $\angle ACE$, e l'angolo in $E$ è l'angolo della punta $\angle CEB$. L'angolo $\angle APE$ è un angolo esterno di questo triangolo in $P$, quindi per il @cor:pll-exterior-angle, $\angle APQ = \angle APE = \angle C + \angle E$. Allo stesso modo, nel triangolo $QDB$, gli angoli in $D$ e $B$ sono gli angoli di quelle punte, e $\angle AQP = \angle AQB = \angle D + \angle B$. Ora il triangolo $APQ$ ha somma degli angoli $180^\circ$:
$$ \angle A + (\angle C + \angle E) + (\angle D + \angle B) = 180^\circ. $$
:::

::: hint exr:pll-bisectors-angle
Nel triangolo $BIC$ gli angoli in $B$ e $C$ sono $\tfrac12 \angle B$ e $\tfrac12 \angle C$. Usa la somma degli angoli due volte, una volta per $BIC$ e una volta per $ABC$.
:::

::: hint exr:pll-exterior-bisectors
Gli angoli esterni in $B$ e $C$ sono $180^\circ - \angle B$ e $180^\circ - \angle C$. Nel triangolo $BJC$ gli angoli in $B$ e $C$ sono la metà di questi. Allora $\angle BJC = 180^\circ - \tfrac12 (360^\circ - \angle B - \angle C) = \tfrac12(\angle B + \angle C)$.
:::

::: hint exr:pll-proclus
Per la prima parte, supponi che una retta $n$ intersechi $\ell$ in $P$ e non intersechi $m$. Allora $\ell$ e $n$ sono due parallele a $m$ per $P$. Per la seconda parte, supponi che $\ell$ e $\ell'$ siano due parallele a $m$ per $P$. Allora $\ell'$ interseca $\ell$ e non è $\ell$, quindi S afferma che $\ell'$ interseca $m$.
:::

::: hint exr:pll-dart
Prolunga $BD$ oltre $D$ fino a un punto $E$. Per il @cor:pll-exterior-angle nei triangoli $ABD$ e $CBD$, $\angle ADE = \angle DAB + \angle ABD$ e $\angle EDC = \angle DCB + \angle DBC$. Somma, e dimostra che $\angle ADC = \angle DAB + \angle ABC + \angle BCD$. Poi somma l'angolo concavo $360^\circ - \angle ADC$.
:::

::: hint exr:pll-aas-neutral
Sia $G$ il punto della semiretta $BA$ con $BG = ED$. Mostra che $\triangle GBC \cong \triangle DEF$ per il criterio LAL, quindi $\angle BGC = \angle D = \angle A$. Se $G$ è compreso tra $B$ e $A$, allora $\angle BGC$ è un angolo esterno del triangolo $AGC$, e $\angle A$ è uno dei suoi angoli interni non adiacenti. Se $A$ è compreso tra $B$ e $G$, scambia i ruoli. Ciascun caso contraddice il @thm:pll-exterior-inequality.
:::

::: hint exr:pll-saccheri
(a) Mostra che $\triangle DAB \cong \triangle CBA$ per il criterio LAL, quindi $BD = AC$. Poi mostra che $\triangle ADC \cong \triangle BCD$ per il criterio LLL. (b) Le rette $AD$ e $BC$ sono entrambe perpendicolari ad $AB$, quindi sono parallele per il @cor:pll-corresponding-parallel. Con la trasversale $DC$, gli angoli in $D$ e $C$ sono coniugati interni, quindi per il @thm:pll-parallel-alternate hanno somma $180^\circ$. Sono uguali per il punto (a).
:::

::: hint exr:pll-legendre
Sia $M$ il punto medio di $BC$, e $E$ il punto della semiretta $AM$ oltre $M$ con $ME = AM$. Allora $\triangle AMB \cong \triangle EMC$ per il criterio LAL. Mostra che il triangolo $AEC$ ha la stessa somma degli angoli di $ABC$, e che i suoi angoli in $A$ e $E$ hanno somma $\angle A$, quindi uno di essi è al massimo $\tfrac12 \angle A$. Ripeti $n$ volte per ottenere un angolo di al massimo $\angle A / 2^n$. Se la somma fosse $180^\circ + \varepsilon$, scegli $n$ con $\angle A / 2^n < \varepsilon$. Gli altri due angoli sommerebbero allora a più di $180^\circ$, in contraddizione con il @cor:pll-two-angles.
:::
