---
title: La bisettrice come luogo geometrico
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/06-iso-angle-bisector.md
source_hash: "931a1c86"
translator: agent
reviewed_by: ""
---

L'asse del segmento è il luogo geometrico dei punti equidistanti da due punti. Ora sostituiamo i due punti con due rette. Quali punti sono equidistanti dai due lati di un angolo? La risposta è la *bisettrice* (S12, e @exr:prf-bisector-unique): la semiretta $OD$ interna all'angolo $\angle AOB$ con $\angle AOD = \angle DOB$. Le distanze dalle rette si misurano lungo perpendicolari, come nella @def:iso-distance-to-line, quindi la dimostrazione usa triangoli rettangoli, come nella @fig:iso-angle-bisector.

::: figure fig:iso-angle-bisector {fig=s16-iso-angle-bisector width=0.6}
La semiretta $OD$ divide a metà l'angolo $\angle AOB$. Il punto $P$ della semiretta ha come piedi delle perpendicolari $F$ su $OA$ e $G$ su $OB$. I triangoli rettangoli $OFP$ e $OGP$ hanno in comune l'ipotenusa $OP$, quindi sono congruenti, e $PF = PG$.
:::

::: theorem thm:iso-angle-bisector (Teorema della bisettrice)
Sia $\angle AOB$ un angolo e sia $P \ne O$ un punto. Siano $F$ e $G$ i piedi delle perpendicolari da $P$ alle rette $OA$ e $OB$.

(a) Se $P$ appartiene alla bisettrice di $\angle AOB$, allora $F$ appartiene alla semiretta $OA$, $G$ appartiene alla semiretta $OB$, e $PF = PG$.

(b) Se $P$ è interno all'angolo $\angle AOB$, i piedi $F$ e $G$ appartengono alle semirette $OA$ e $OB$ e sono diversi da $O$, e $PF = PG$, allora $P$ appartiene alla bisettrice di $\angle AOB$.
:::

::: proof
(a) Sia $P$ sulla bisettrice, come nella @fig:iso-angle-bisector. Allora $\angle AOP = \frac{1}{2}\angle AOB < 90^\circ$. Mostriamo prima che $F$ appartiene alla semiretta $OA$ e $F \ne O$. Se $F = O$, allora $\angle AOP = 90^\circ$, il che è falso. Se $F$ appartiene alla semiretta opposta a $OA$, allora $\angle POF = 180^\circ - \angle AOP > 90^\circ$ (angoli adiacenti), e il $\triangle POF$ ha un angolo retto in $F$ e un angolo ottuso in $O$, contro la somma degli angoli (@thm:pll-angle-sum). Quindi $F$ appartiene alla semiretta $OA$, e $\angle POF = \angle AOP$. Allo stesso modo $G$ appartiene alla semiretta $OB$, e $\angle POG = \angle BOP$.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle POF = \angle POG$ | tutti e due uguali a $\frac{1}{2}\angle AOB$ |
| 2. $\angle PFO = \angle PGO = 90^\circ$ | $F$ e $G$ sono piedi di perpendicolari |
| 3. $OP = OP$ | lo stesso segmento, opposto agli angoli retti |
| 4. $\triangle POF \cong \triangle POG$ | 1, 2, 3 e AAL (@thm:pll-aas) |
| 5. $PF = PG$ | 4 |

(b) Ora sia $P$ interno, con $PF = PG$ e i piedi sui lati.

| Enunciato | Motivo |
| --- | --- |
| 1. $\angle PFO = \angle PGO = 90^\circ$ | $F$ e $G$ sono piedi di perpendicolari |
| 2. $OP = OP$, $PF = PG$ | la stessa ipotenusa, e ipotesi |
| 3. $\triangle OFP \cong \triangle OGP$ | 1, 2 e IC (@thm:iso-rhs) |
| 4. $\angle FOP = \angle GOP$ | 3 |
| 5. $\angle AOP = \angle POB$ | 4, perché $F$ appartiene alla semiretta $OA$ e $G$ appartiene alla semiretta $OB$ |
| 6. La semiretta $OP$ è la bisettrice | 5, $P$ è interno, e @exr:prf-bisector-unique |
:::

Quindi, all'interno di un angolo, la bisettrice è il luogo geometrico dei punti equidistanti dai due lati, purché i piedi cadano sui lati.

::: remark rem:iso-feet (Quando i piedi cadono sui lati)
La condizione sui piedi in (b) è necessaria solo per angoli ottusi. Se $\angle AOB \le 90^\circ$ e $P$ è interno all'angolo, i piedi stanno tutti e due sui lati; l'@exr:iso-feet-on-arms chiede la dimostrazione. Per un angolo ottuso, prendi $P$ interno, lontano da $O$ e vicino al lato $OA$. Il piede della perpendicolare alla retta $OB$ può cadere sulla semiretta opposta a $OB$. Allora $P$ può essere equidistante dalle due rette senza appartenere alla bisettrice.
:::

Se misuriamo le distanze dalle rette intere $OA$ e $OB$, non dalle semirette, il luogo geometrico è più grande. Due rette che si intersecano in $O$ formano quattro angoli, e i punti equidistanti da entrambe le rette sono i punti delle due rette che dividono a metà questi quattro angoli. Queste due bisettrici sono perpendicolari, perché metà di un angolo più metà del suo supplementare dà $90^\circ$.

::: example ex:iso-bisector-distance (Un punto sulla bisettrice di un angolo di 60 gradi)
Sia $\angle AOB = 60^\circ$ e sia $P$ sulla sua bisettrice con $OP = 10$ cm. Per (a), i piedi $F$ e $G$ stanno sui lati, e $PF = PG$. Il triangolo $OFP$ ha angoli $30^\circ$ in $O$, $90^\circ$ in $F$ e quindi $60^\circ$ in $P$. È metà di un triangolo equilatero di lato $OP$, come nel @pit:iso-proportional, quindi $PF = \frac{1}{2} OP = 5$ cm. Quindi $P$ dista 5 cm da ciascun lato.
:::

::: example ex:iso-bisector-two-column (Una dimostrazione con il teorema della bisettrice)
Nel $\triangle ABC$, la bisettrice di $\angle A$ incontra $BC$ in $D$, e $AB = AC$. Siano $F$ e $G$ i piedi delle perpendicolari da $D$ ad $AB$ e $AC$. Dimostriamo che $BF = CG$.

| Enunciato | Motivo |
| --- | --- |
| 1. $DF = DG$ | $D$ è sulla bisettrice di $\angle A$: @thm:iso-angle-bisector (a) |
| 2. $BD = CD$ | la bisettrice dal vertice va al punto medio: @prop:iso-apex-line |
| 3. $\angle DFB = \angle DGC = 90^\circ$ | $F$ e $G$ sono piedi di perpendicolari |
| 4. $\triangle DFB \cong \triangle DGC$ | 1, 2, 3 e IC (@thm:iso-rhs) |
| 5. $BF = CG$ | 4 |
:::

::: example ex:iso-incentre-preview (Tre bisettrici di un triangolo)
Nel $\triangle ABC$, le bisettrici di $\angle B$ e $\angle C$ si incontrano in $I$. Per (a), $I$ è equidistante dalle rette $BA$ e $BC$, ed equidistante dalle rette $CB$ e $CA$. Quindi $I$ è equidistante dalle rette $AB$ e $AC$. Il Capitolo 9 verifica la condizione sui piedi e conclude con (b) che $I$ appartiene anche alla bisettrice di $\angle A$. Il punto $I$ è il centro della circonferenza che tocca i tre lati.
:::

::: check chk:iso-angle-bisector
1. $P$ è sulla bisettrice di $\angle AOB$ e dista 4 cm dalla retta $OA$. Quanto dista dalla retta $OB$?
2. All'interno dell'angolo $\angle AOB = 70^\circ$, un punto $P$ dista 3 cm da ciascun lato. Quanto misura $\angle AOP$?
3. Perché la dimostrazione di (a) ha bisogno della somma degli angoli del Capitolo 3?
:::
