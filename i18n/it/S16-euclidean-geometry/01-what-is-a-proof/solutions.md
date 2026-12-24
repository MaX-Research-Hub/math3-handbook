---
title: Soluzioni
source: content/S16-euclidean-geometry/01-what-is-a-proof/solutions.md
source_hash: "dc3f0a92"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:prf-why
1. Sì, 16, purché non ci siano tre rette per uno stesso punto.
2. $41^2 + 41 + 41 = 41 \cdot 43 = 1763$. Non è un numero primo.
3. No: una misura non è nell'elenco dei motivi. Sì: una definizione è un motivo.
:::

::: answer chk:prf-terms
1. Punto, retta, distanza e misura di un angolo.
2. Troppo ampia. Un quadrilatero con angoli retti alle due estremità di un lato e con angoli di $60^\circ$ e $120^\circ$ negli altri due vertici ha due angoli retti ma non è un rettangolo.
3. 10, una per ogni coppia di punti.
:::

::: answer chk:prf-ruler
1. $PQ = |-3 - 5| = 8$, e il punto medio ha numero $\frac{-3 + 5}{2} = 1$.
2. $A$, perché $BA + AC = 4 + 3 = 7 = BC$.
3. Sì: $A$ è l'origine della semiretta $AB$. Sì: $B$ è l'origine della semiretta $BA$.
4. Sì. $P$ sta dalla parte di $Q$ e $R$ no, quindi $P$ e $R$ stanno da parti diverse e il segmento $PR$ incontra $\ell$ per l'Assioma 3 (b).
:::

::: answer chk:prf-angles
1. No. I lati di un angolo non stanno su un'unica retta, e qui $A$, $O$ e $B$ sono allineati.
2. $180^\circ - 47^\circ = 133^\circ$.
3. Per l'Assioma 4 (c), $2\angle DOB + \angle DOB = 81^\circ$, quindi $\angle DOB = 27^\circ$.
4. Due coppie.
:::

::: answer chk:prf-first-theorems
1. $\angle 1 + 3\angle 1 = 180^\circ$, quindi $\angle 1 = 45^\circ$ e $\angle 2 = 135^\circ$. Per il @thm:prf-vertical-angles, $\angle 3 = \angle 1 = 45^\circ$ e $\angle AOD = \angle 2 = 135^\circ$.
2. Ipotesi: rette diverse $\ell$ e $m$. Tesi: non hanno due punti diversi in comune.

| Enunciato | Motivo |
| --- | --- |
| 1. Supponi che $P \ne Q$ stiano su $\ell$ e su $m$ | ipotesi, per assurdo |
| 2. $\ell$ e $m$ contengono entrambe $P$ e $Q$ | 1 |
| 3. $\ell = m$ | 2 e Assioma 1 (a) |
| 4. Ciò contraddice l'ipotesi, quindi la supposizione è falsa | 3, ed $\ell \ne m$ è ipotesi |

3. I due angoli adiacenti all'angolo retto formano con esso due coppie di angoli adiacenti, quindi ciascuno vale $180^\circ - 90^\circ = 90^\circ$. Il quarto angolo è l'angolo opposto al vertice dell'angolo retto, quindi vale $90^\circ$ per il @thm:prf-vertical-angles.
:::

::: answer chk:prf-converse
1. Ipotesi: un punto sta sulla perpendicolare a $\ell$ per $P$. Tesi: il punto equidista da $A$ e $B$.
2. «Se due rette si incontrano, allora sono perpendicolari.» È falso: due rette possono incontrarsi formando un angolo di $30^\circ$.
3. «Se $n$ non è pari, allora $n^2$ non è pari», cioè se $n$ è dispari, allora $n^2$ è dispari.
:::

## Esercizi

::: solution exr:prf-name-reason
(a) Un teorema, il @thm:prf-lines-meet-once. (b) Un assioma, l'Assioma 1 (a). (c) Una definizione, la @def:prf-between. (d) Un assioma, l'Assioma 4 (d). (e) Un teorema, la @prop:prf-midpoint.
:::

::: solution exr:prf-six-points-lines
Ogni coppia di punti determina esattamente una retta, per l'Assioma 1 (a). Nessuna coppia determina la stessa retta di un'altra, altrimenti tre dei punti sarebbero allineati, come nell'@ex:prf-four-points. Le coppie sono $\frac{6 \cdot 5}{2} = 15$, quindi le rette sono 15. Se tre dei punti sono allineati, le loro 3 coppie determinano una sola retta invece di tre, quindi le rette sono $15 - 3 + 1 = 13$.
:::

::: solution exr:prf-ruler-numbers
(a) $PQ = |-4 - 3| = 7$, $QR = |3 - 1| = 2$ e $PR = |-4 - 1| = 5$.

(b) $R$, perché il suo numero 1 è compreso tra $-4$ e $3$. Verifica: $PR + RQ = 5 + 2 = 7 = PQ$.

(c) $\frac{-4 + 3}{2} = -\frac{1}{2}$.
:::

::: solution exr:prf-three-lines
$B$ è interno all'angolo $\angle AOC$, quindi per l'Assioma 4 (c) $\angle AOC = 40^\circ + 75^\circ = 115^\circ$. Le semirette $OA$ e $OD$ sono opposte, quindi $\angle AOC$ e $\angle COD$ formano una coppia di angoli adiacenti e $\angle COD = 180^\circ - 115^\circ = 65^\circ$. Inoltre $\angle DOE = \angle AOB = 40^\circ$, $\angle EOF = \angle BOC = 75^\circ$ e $\angle FOA = \angle COD = 65^\circ$, ogni volta per il @thm:prf-vertical-angles, perché $OD$, $OE$ e $OF$ sono opposte a $OA$, $OB$ e $OC$. Verifica: i sei angoli hanno somma $360^\circ$.
:::

::: solution exr:prf-linear-pair-x
$(4x - 12) + (x + 7) = 180$, quindi $5x - 5 = 180$ e $x = 37$. Gli angoli sono $136^\circ$ e $44^\circ$.
:::

::: solution exr:prf-converses
Tutti e quattro gli enunciati sono veri e tutti e quattro i enunciati inversi sono falsi.

(a) «Se un triangolo è isoscele, allora è equilatero.» Un triangolo di lati 5, 5 e 3 è isoscele ma non equilatero.

(b) «Se due angoli sono uguali, allora sono retti.» Due angoli di $40^\circ$.

(c) «Se un numero è divisibile per 3, allora è divisibile per 6.» Il numero 9.

(d) «Se $M$ è compreso tra $A$ e $B$, allora $M$ è il punto medio di $AB$.» Su un righello con $A$ in 0 e $B$ in 4, il punto $M$ in 1.
:::

::: solution exr:prf-definitions
(a) «Figura» è troppo generico. Due rette perpendicolari formano quattro angoli retti, ma non sono un rettangolo. Meglio: un rettangolo è un quadrilatero con quattro angoli retti.

(b) Le rette si estendono senza fine, quindi «nella figura» dipende dal disegno. Meglio: due rette sono parallele se non hanno alcun punto in comune (nel piano).

(c) Troppo ampia. Ogni punto della perpendicolare ad $AB$ per il suo punto medio soddisfa $AM = MB$. Meglio: il punto medio di $AB$ è il punto $M$ compreso tra $A$ e $B$ tale che $AM = MB$.
:::

::: solution exr:prf-vertical-x
Gli angoli opposti al vertice sono uguali, quindi $5x - 20 = 3x + 30$ e $x = 25$. Questi due angoli misurano $105^\circ$. Gli altri due formano con essi una coppia di angoli adiacenti, quindi misurano ciascuno $75^\circ$.
:::

::: solution exr:prf-midpoint-formula
Per la @prop:prf-between-numbers, un punto di numero $m$ è compreso tra $A$ e $B$ esattamente quando $a < m < b$. Per tali $m$, $AM = m - a$ e $MB = b - m$. Quindi $AM = MB$ significa $m - a = b - m$, cioè $m = \frac{a + b}{2}$. Questo numero è compreso tra $a$ e $b$, quindi è il numero del punto medio.
:::

::: solution exr:prf-collinear-test
(a) Supponi, per assurdo, che i punti siano allineati. Per il @cor:prf-one-between uno di loro è compreso tra gli altri due, quindi una delle distanze è la somma delle altre due. Ma $3 + 5 = 8 \ne 7$, $3 + 7 = 10 \ne 5$ e $5 + 7 = 12 \ne 3$. Quindi i punti non sono allineati.

(b) $PQ + QR = 2 + 6 = 8 = PR$, quindi $Q$ è compreso tra $P$ e $R$.
:::

::: solution exr:prf-right-angle-four
| Enunciato | Motivo |
| --- | --- |
| 1. $\angle AOC = 90^\circ$ | Ipotesi |
| 2. $OA$, $OB$ sono semirette opposte; $OC$, $OD$ sono semirette opposte | Ipotesi, @def:prf-segment-ray |
| 3. $\angle AOC + \angle COB = 180^\circ$ | 2, Assioma 4 (d) |
| 4. $\angle COB = 90^\circ$ | 1 e 3 |
| 5. $\angle BOD = \angle AOC = 90^\circ$ | 2, @thm:prf-vertical-angles e 1 |
| 6. $\angle DOA = \angle COB = 90^\circ$ | 2, @thm:prf-vertical-angles e 4 |
:::

::: solution exr:prf-bisectors-perpendicular
$P$ è interno all'angolo $\angle AOC$, quindi per l'Assioma 4 (c) $\angle AOC = \angle AOP + \angle POC = 2\angle POC$. Allo stesso modo, $\angle COB = 2\angle COQ$. Gli angoli $\angle AOC$ e $\angle COB$ formano una coppia di angoli adiacenti, quindi $2\angle POC + 2\angle COQ = 180^\circ$ e $\angle POC + \angle COQ = 90^\circ$. Poiché $C$ è interno all'angolo $\angle POQ$, l'Assioma 4 (c) dà $\angle POQ = \angle POC + \angle COQ = 90^\circ$.
:::

::: solution exr:prf-find-error
Il passo 1 è errato. Afferma la conclusione del teorema e anche il suo motivo è sbagliato: dal fatto che $N$ è un punto medio segue $AN = \frac{1}{2}AM$, non $\frac{1}{4}AB$. È un ragionamento circolare, come nel @pit:prf-circular. Se togli il passo 1, i passi da 2 a 4 sono una dimostrazione corretta.
:::

::: solution exr:prf-pattern-fails
No. $2^{11} - 1 = 2047 = 23 \cdot 89$, che non è un numero primo, benché 11 sia primo. Quattro casi non dimostrano un enunciato su tutti i numeri primi.
:::

::: solution exr:prf-sides-same-opposite
Le parti sono solo due. $C$ non sta dalla parte di $B$, mentre $A$ sta dalla parte di $B$, quindi $A$ e $C$ stanno in parti diverse. Per l'Assioma 3 (b), il segmento $AC$ incontra $\ell$.
:::

::: hint exr:prf-regions-formula
Disegna le rette una alla volta. Una nuova retta che incontra $k$ rette già disegnate viene divisa in $k + 1$ pezzi. Che cosa fa ogni pezzo alle regioni?
:::

::: solution exr:prf-regions-formula
Parti dalla circonferenza senza rette: 1 regione. Disegna le rette una alla volta. Una nuova retta che incontra $k$ rette già disegnate, in $k$ punti distinti, viene divisa in $k + 1$ pezzi e ogni pezzo divide una regione in due. Quindi la retta aggiunge $k + 1$ regioni: 1 per la retta e 1 per ogni intersezione. In tutto, ogni retta aggiunge 1 e ogni punto d'intersezione aggiunge 1. Un punto d'intersezione interno alla circonferenza viene da due rette con quattro estremi distinti. Quattro qualsiasi degli $n$ punti determinano esattamente un'intersezione: l'intersezione delle due diagonali del quadrilatero che formano. Quindi le intersezioni sono $\binom{n}{4}$ e il numero di regioni è $1 + \binom{n}{2} + \binom{n}{4}$. Per $n = 1, \dots, 6$ si ottiene $1$, $1 + 1 = 2$, $1 + 3 = 4$, $1 + 6 + 1 = 8$, $1 + 10 + 5 = 16$ e $1 + 15 + 15 = 31$. Per $n = 7$ si ottiene $1 + 21 + 35 = 57$.
:::

::: hint exr:prf-segment-in-ray
Metti un righello sulla retta con $A$ in 0 e $B$ in $b > 0$, e trova i numeri dei punti di ciascuna semiretta.
:::

::: solution exr:prf-segment-in-ray
Metti un righello sulla retta $AB$ con $A$ in 0 e $B$ in $b > 0$ (Assioma 2 (c)). Per la @prop:prf-between-numbers, il segmento $AB$ è l'insieme dei punti di numero in $[0, b]$. Un punto $C$ ha $B$ compreso tra $A$ e $C$ esattamente quando $c > b$, quindi la semiretta $AB$ è l'insieme dei numeri $\ge 0$. Un punto $C$ ha $A$ compreso tra $B$ e $C$ esattamente quando $c < 0$, quindi la semiretta $BA$ è l'insieme dei numeri $\le b$. I punti che stanno su entrambe le semirette hanno numero $\ge 0$ e $\le b$: sono i punti del segmento $AB$.
:::

::: hint exr:prf-four-point-model
Nel punto (b), elenca le rette per il punto. Una retta per il punto non incontra la retta data quando il suo secondo punto non sta sulla retta data.
:::

::: solution exr:prf-four-point-model
(a) Ogni coppia di punti è una retta, quindi per due punti diversi passa esattamente una retta. Ogni retta ha 2 punti. Nessuna retta ne ha 3, quindi $A$, $B$ e $C$ non stanno su una stessa retta.

(b) Prendi un punto, per esempio $A$, e una retta che non lo contiene, per esempio $\{B, C\}$. Le rette per $A$ sono $\{A, B\}$, $\{A, C\}$ e $\{A, D\}$. Le prime due incontrano $\{B, C\}$, mentre $\{A, D\}$ no. Quindi esattamente una retta per $A$ non incontra la retta data. Lo stesso vale per ogni scelta: la retta data contiene 2 degli altri 3 punti e il terzo determina l'unica retta che non la incontra. Questo piccolo mondo ha persino la proprietà dell'assioma delle parallele del Capitolo 3, benché abbia solo 4 punti. L'Assioma 2 lo esclude.
:::

::: hint exr:prf-bisector-unique
Per l'esistenza, usa l'Assioma 4 (b) con il numero $\frac{1}{2}\angle AOB$. Per l'unicità, dimostra che ogni bisettrice forma l'angolo $\frac{1}{2}\angle AOB$ con $OA$.
:::

::: solution exr:prf-bisector-unique
Esiste una bisettrice. Per l'Assioma 4 (b), esiste una semiretta $OD$ con $D$ dalla parte di $OA$ che contiene $B$ e tale che $\angle AOD = \frac{1}{2}\angle AOB$. Poiché $\angle AOD < \angle AOB$, il punto $D$ è interno all'angolo $\angle AOB$, per il fatto dato. Per l'Assioma 4 (c), $\angle DOB = \angle AOB - \angle AOD = \frac{1}{2}\angle AOB = \angle AOD$.

È unica. Sia $OE$ una bisettrice. Allora $E$ è interno, quindi per l'Assioma 4 (c) $\angle AOE + \angle EOB = \angle AOB$, e le due parti sono uguali, quindi $\angle AOE = \frac{1}{2}\angle AOB$. Inoltre $E$ sta dalla parte di $OA$ che contiene $B$. Per l'unicità nell'Assioma 4 (b), le semirette $OE$ e $OD$ coincidono.
:::

::: hint exr:prf-pasch
Dove stanno $A$ e $B$ rispetto a $\ell$? Poi guarda la parte di $\ell$ che contiene $C$.
:::

::: solution exr:prf-pasch
La retta $\ell$ incontra il segmento $AB$ in un punto diverso da $A$ e $B$. Se $A$ e $B$ stessero dalla stessa parte di $\ell$, allora $AB$ non incontrerebbe $\ell$, per l'Assioma 3 (a). Quindi $A$ e $B$ stanno da parti diverse. Il punto $C$ non sta su $\ell$, quindi sta in una delle due parti. Se $C$ sta dalla parte di $A$, allora $C$ e $B$ stanno da parti diverse e il segmento $BC$ incontra $\ell$ per l'Assioma 3 (b). Se $C$ sta dalla parte di $B$, allora $A$ e $C$ stanno da parti diverse e il segmento $AC$ incontra $\ell$.
:::
