---
title: L'asse del segmento come luogo geometrico
source: content/S16-euclidean-geometry/04-isosceles-and-bisectors/05-iso-perp-bisector.md
source_hash: "2a013c88"
translator: agent
reviewed_by: ""
---

La domanda iniziale di questo capitolo riguarda i punti equidistanti da due città. Una domanda così chiede un insieme di punti descritto da una condizione. Questi insiemi hanno un nome.

::: definition def:iso-locus (Luogo geometrico)
Un **luogo geometrico** è l'insieme di tutti i punti che soddisfano una data condizione. Il plurale è *luoghi geometrici*.
:::

Per determinare un luogo geometrico, dobbiamo dimostrare due cose: ogni punto che soddisfa la condizione appartiene all'insieme che abbiamo trovato, e ogni punto di quell'insieme soddisfa la condizione. Un verso solo non basta. Per esempio, il punto medio di $AB$ è equidistante da $A$ e $B$, ma non è tutto il luogo geometrico.

Ricorda da S12 che l'*asse del segmento* $AB$ è la retta passante per il punto medio di $AB$ e perpendicolare ad $AB$. Per la @prop:prf-midpoint e il @thm:prf-perpendicular-unique, ogni segmento ha esattamente un asse. Nella @fig:iso-perp-bisector è la retta $m$.

::: figure fig:iso-perp-bisector {fig=s16-iso-perp-bisector width=0.6}
La retta $m$ è l'asse del segmento $AB$, con $M$ punto medio. Un punto $P$ di $m$ determina due triangoli $PMA$ e $PMB$ congruenti per il criterio LAL, quindi $PA = PB$.
:::

::: theorem thm:iso-perp-bisector (Teorema dell'asse del segmento)
Siano $A \ne B$ due punti. Un punto $P$ soddisfa $PA = PB$ esattamente quando $P$ appartiene all'asse del segmento $AB$. Quindi l'asse del segmento $AB$ è il luogo geometrico dei punti equidistanti da $A$ e $B$.
:::

::: proof
Sia $m$ l'asse del segmento e $M$ il punto medio di $AB$, come nella @fig:iso-perp-bisector.

*I punti di $m$ sono equidistanti da $A$ e $B$.* Sia $P$ un punto su $m$. Se $P = M$, allora $PA = PB$ per la definizione di punto medio. Se $P \ne M$, vale l'@exr:cgr-perp-midpoint:

| Enunciato | Motivo |
| --- | --- |
| 1. $MA = MB$ | $M$ è il punto medio |
| 2. $\angle PMA = \angle PMB = 90^\circ$ | $m \perp AB$ in $M$ |
| 3. $PM = PM$ | lo stesso segmento |
| 4. $\triangle PMA \cong \triangle PMB$ | 1, 2, 3 e LAL (@def:cgr-axiom-sas) |
| 5. $PA = PB$ | 4 |

*I punti equidistanti da $A$ e $B$ appartengono a $m$.* Sia $PA = PB$. Se $P$ appartiene alla retta $AB$, allora $P$ è compreso tra $A$ e $B$. Altrimenti un estremo, diciamo $A$, coincide con $P$ oppure è compreso tra $P$ e $B$, e allora $PB = PA + AB > PA$ (@prop:prf-between-numbers). Quindi $P$ è il punto medio $M$, per la @prop:prf-midpoint, e appartiene a $m$. Se $P$ non appartiene alla retta $AB$:

| Enunciato | Motivo |
| --- | --- |
| 1. $PA = PB$, $MA = MB$, $PM = PM$ | Ipotesi, punto medio, lo stesso segmento |
| 2. $\triangle PMA \cong \triangle PMB$ | 1 e criterio LLL (@thm:cgr-sss) |
| 3. $\angle PMA = \angle PMB$ | 2 |
| 4. $\angle PMA + \angle PMB = 180^\circ$ | angoli adiacenti (@def:prf-linear-pair) |
| 5. $\angle PMA = 90^\circ$ | 3 e 4 |
| 6. La retta $PM$ è $m$ | 5, e il @thm:prf-perpendicular-unique in $M$ |
:::

La seconda parte della dimostrazione è lo stesso ragionamento della @prop:iso-apex-line: nel triangolo isoscele $PAB$, la retta che va dal vertice al punto medio della base è perpendicolare alla base.

Il teorema ha una conseguenza utile. Una retta è determinata da due suoi punti (Assioma 1), quindi bastano due punti equidistanti da $A$ e $B$ per determinare l'asse del segmento.

::: corollary cor:iso-two-points (Due punti determinano l'asse del segmento)
Siano $P \ne Q$ due punti tali che $PA = PB$ e $QA = QB$. Allora la retta $PQ$ è l'asse del segmento $AB$.
:::

::: proof
Per il @thm:iso-perp-bisector, $P$ e $Q$ appartengono all'asse del segmento $AB$. Per l'Assioma 1 per $P$ e $Q$ passa una sola retta, quindi è l'asse del segmento.
:::

È il motivo per cui la costruzione con riga e compasso di S12 funziona. Disegna due circonferenze con lo stesso raggio con centro in $A$ e $B$. Nei punti in cui si intersecano, $P$ e $Q$, vale $PA = PB$ e $QA = QB$. La retta $PQ$ è l'asse del segmento. (Il fatto che le circonferenze si intersechino richiede l'assioma delle circonferenze del Capitolo 11.)

::: example ex:iso-kite (Le diagonali di un aquilone)
Un aquilone $ABCD$ ha $AB = AD$ e $CB = CD$, con $A \ne C$. Per il @cor:iso-two-points, la retta $AC$ è l'asse dell'altra diagonale $BD$. Quindi le diagonali di un aquilone sono perpendicolari, e la retta $AC$ passa per il punto medio di $BD$.
:::

::: example ex:iso-station (La stazione tra due città)
Due città $A$ e $B$ si trovano dalla stessa parte di una ferrovia rettilinea $r$. Dove deve essere costruita la stazione $S$ su $r$ affinché $SA = SB$? Per il @thm:iso-perp-bisector, $S$ deve appartenere all'asse $m$ del segmento $AB$, e anche a $r$. Quindi $S$ è il punto in cui $m$ incontra $r$. Se $m$ non è parallela a $r$, esiste esattamente un punto di questo tipo (@thm:prf-lines-meet-once). Se $m$ è parallela a $r$, il che accade quando $AB$ è perpendicolare a $r$, la stazione non esiste. Questo risponde alla domanda iniziale.
:::

::: example ex:iso-two-loci (Un punto che soddisfa due condizioni)
Trova i punti $P$ equidistanti da $A$ e $B$, e anche equidistanti da $B$ e $C$, dove $A$, $B$, $C$ non sono allineati. Per il @thm:iso-perp-bisector, la prima condizione impone che $P$ appartenga all'asse $m_1$ del segmento $AB$, e la seconda che $P$ appartenga all'asse $m_2$ del segmento $BC$. Quindi la risposta è l'insieme dei punti comuni a $m_1$ e $m_2$: un punto se si intersecano, nessun punto se sono parallele. Due luoghi geometrici insieme individuano spesso, come qui, un solo punto.
:::

::: pitfall pit:iso-one-direction (Dimostrare un verso solo)
Uno studente scrive: «Ogni punto sull'asse del segmento è equidistante da $A$ e $B$, quindi l'asse del segmento è il luogo geometrico». Questo dimostra solo che l'asse è parte del luogo geometrico. Anche un punto fuori dalla retta potrebbe essere equidistante da $A$ e $B$. Per determinare un luogo geometrico, dimostra tutti e due i versi, come nel @thm:iso-perp-bisector.
:::

Il Capitolo 9 usa questo teorema per tre punti $A$, $B$, $C$ non allineati. Un punto sugli assi dei segmenti $AB$ e $BC$ è equidistante da $A$, $B$ e $C$, quindi appartiene anche all'asse del segmento $AC$. I tre assi si incontrano in un punto, il centro della circonferenza passante per $A$, $B$ e $C$.

::: check chk:iso-perp-bisector
1. $PA = PB = 7$ cm e $AB = 10$ cm. Quanto dista il punto medio $M$ di $AB$ da $A$, e quanto vale $\angle PMA$?
2. Descrivi il luogo geometrico dei punti del piano che distano 3 cm da un punto fisso $O$.
3. $P$ e $Q$ distano entrambi 5 cm da $A$ e da $B$, e $P \ne Q$. Qual è l'angolo tra le rette $PQ$ e $AB$?
:::
