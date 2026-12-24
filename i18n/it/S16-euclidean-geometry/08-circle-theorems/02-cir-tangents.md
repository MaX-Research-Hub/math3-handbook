---
title: Tangenti
source: content/S16-euclidean-geometry/08-circle-theorems/02-cir-tangents.md
source_hash: "19da5f45"
translator: agent
reviewed_by: ""
---

Per il @cor:cir-line-twice, una retta incontra una circonferenza in due punti, in un punto oppure in nessun punto. I tre casi hanno un nome.

::: definition def:cir-tangent (Secante e tangente)
Una retta che incontra una circonferenza in due punti è una **secante** della circonferenza. Una retta che incontra una circonferenza in esattamente un punto è una **tangente a una circonferenza**. Il punto comune è il punto di contatto, e si dice che la retta tocca la circonferenza lì.
:::

Una ruota su una strada piana mostra una tangente: la strada tocca la ruota in un punto, direttamente sotto l'asse. La strada è perpendicolare alla razza che punta verso il basso. Il primo teorema dice che questo accade sempre.

::: theorem thm:cir-tangent-radius (Una tangente è perpendicolare al raggio)
Sia $P$ un punto di una circonferenza di centro $O$, e sia $\ell$ una retta per $P$.

(a) Se $\ell \perp OP$, allora $\ell$ è una tangente alla circonferenza in $P$.

(b) Se $\ell$ è una tangente alla circonferenza in $P$, allora $\ell \perp OP$.
:::

La @fig:cir-tangent mostra le due parti del teorema.

::: figure fig:cir-tangent {fig=s16-cir-tangent width=0.85}
(a) La retta $\ell$ è perpendicolare a $OP$. Ogni altro punto $Q$ di $\ell$ ha $OQ > OP$, quindi è esterno alla circonferenza. (b) La retta $\ell$ non è perpendicolare a $OP$. Il punto $Q$ con $FQ = FP$ è un secondo punto di $\ell$ sulla circonferenza.
:::

::: proof
(a) Qui $P$ è il piede della perpendicolare da $O$ a $\ell$ (@fig:cir-tangent (a)). Per ogni punto $Q \ne P$ di $\ell$, il @thm:iso-shortest dà $OQ > OP = r$. Quindi $Q$ è esterno alla circonferenza, e $\ell$ incontra la circonferenza solo in $P$.

(b) Dimostriamo il contronominale: se $\ell$ non è perpendicolare a $OP$, allora $\ell$ incontra la circonferenza in un secondo punto. Se $\ell$ passa per $O$, allora per l'assioma del righello la semiretta opposta a $OP$ ha un punto $Q$ con $OQ = r$, e $Q$ è un secondo punto di $\ell$ sulla circonferenza. Se $\ell$ non passa per $O$, sia $F$ il piede della perpendicolare da $O$ a $\ell$ (@fig:cir-tangent (b)). Allora $F \ne P$, perché $\ell$ non è perpendicolare a $OP$. Per l'assioma del righello esiste un punto $Q$ di $\ell$ con $F$ compreso tra $P$ e $Q$ e $FQ = FP$. I triangoli $OFP$ e $OFQ$ hanno il lato comune $OF$, angoli retti in $F$, e $FP = FQ$. Per il primo criterio di congruenza sono congruenti, quindi $OQ = OP = r$. Quindi $Q \ne P$ sta sulla circonferenza.
:::

Per il @thm:prf-perpendicular-unique esiste esattamente una retta per $P$ perpendicolare a $OP$, quindi una circonferenza ha esattamente una tangente in ciascuno dei suoi punti. La dimostrazione di (a) mostra anche che ogni punto della tangente diverso da $P$ è esterno alla circonferenza. L'osservazione seguente dice da quale lato della tangente si trova la circonferenza.

::: remark rem:cir-one-side (Una circonferenza sta da una parte di ogni tangente)
Sia $\ell$ la tangente in $P$. Ogni punto $Q \ne P$ della circonferenza sta dalla stessa parte di $\ell$ del centro $O$. Infatti ogni punto $X \ne Q$ del segmento $OQ$ ha $OX < OQ = r$, quindi è interno alla circonferenza e non sta su $\ell$. Il punto $Q$ non sta su $\ell$ nemmeno per definizione, perché $Q \ne P$. Quindi il segmento $OQ$ non incontra $\ell$ e, per l'Assioma 3 (b), $Q$ sta dal lato di $O$.
:::

## La distanza dal centro

Che una retta sia secante o tangente dipende solo dalla sua distanza dal centro (@def:iso-distance-to-line).

::: proposition prop:cir-line-distance (Una retta e una circonferenza)
Sia $d$ la distanza dal centro $O$ a una retta $\ell$.

(a) Se $d > r$, la retta non incontra la circonferenza.

(b) Se $d = r$, la retta è tangente alla circonferenza.

(c) Se $d < r$, la retta è secante della circonferenza.
:::

::: proof
Sia $F$ il piede della perpendicolare da $O$ a $\ell$, così che $OF = d$. Per il @thm:iso-shortest, ogni punto $Q$ di $\ell$ ha $OQ \ge d$.

(a) Ciascun punto di $\ell$ dista almeno $d > r$ da $O$, quindi si trova all'esterno della circonferenza.

(b) Il punto $F$ sta sulla circonferenza, e $\ell \perp OF$. Per il @thm:cir-tangent-radius (a), $\ell$ è la tangente in $F$.

(c) Sia $t = \sqrt{r^2 - d^2}$, un numero positivo. Per l'assioma del righello esistono due punti $Q_1$ e $Q_2$ di $\ell$ con $F$ compreso tra loro e $FQ_1 = FQ_2 = t$. Se $d = 0$, allora $F = O$ e $OQ_1 = OQ_2 = t = r$. Se $d > 0$, il triangolo $OFQ_1$ ha un angolo retto in $F$ e, per il teorema di Pitagora (Capitolo 7), $OQ_1^2 = d^2 + t^2 = r^2$. Allo stesso modo $OQ_2 = r$. Quindi $\ell$ incontra la circonferenza nei due punti $Q_1$ e $Q_2$.
:::

Un punto $X$ interno alla circonferenza ha distanza minore di $r$ da $O$, quindi ogni retta passante per $X$ è a distanza al massimo $OX < r$ da $O$. Per il punto (c), ogni retta passante per un punto interno a una circonferenza è una secante, e per il @lem:cir-inside il punto è compreso tra i due punti in cui la retta incontra la circonferenza.

## Due tangenti da un punto

Da un punto $P$ esterno a una circonferenza si possono tracciare due tangenti alla circonferenza. Che esistano segue dall'assioma della circonferenza del Capitolo 11. Qui dimostriamo che cosa hanno in comune due tangenti di questo tipo.

::: theorem thm:cir-equal-tangents (Le due tangenti da un punto)
Sia $P$ un punto esterno a una circonferenza di centro $O$, e siano due tangenti distinte da $P$ che toccano la circonferenza rispettivamente in $A$ e $B$. Allora

(a) $PA = PB$;

(b) $\angle APO = \angle BPO$ e $\angle AOP = \angle BOP$;

(c) la retta $PO$ è l'asse del segmento $AB$.
:::

La @fig:cir-equal-tangents mostra le due tangenti e l'aquilone che formano con i raggi.

::: figure fig:cir-equal-tangents {fig=s16-cir-equal-tangents width=0.6}
Le tangenti da $P$ toccano la circonferenza in $A$ e $B$. I triangoli rettangoli $OAP$ e $OBP$ sono congruenti, quindi $PA = PB$, e $OAPB$ è un aquilone.
:::

::: proof
Per il @thm:cir-tangent-radius (b), $\angle OAP = \angle OBP = 90^\circ$ (@fig:cir-equal-tangents). I triangoli rettangoli $OAP$ e $OBP$ hanno l'ipotenusa comune $OP$ e i cateti uguali $OA = OB = r$. Per il secondo criterio di congruenza (@thm:iso-rhs), $\triangle OAP \cong \triangle OBP$, con $O \to O$, $A \to B$, $P \to P$. Le parti corrispondenti danno (a) e (b). Per (c), $P$ e $O$ equidistano entrambi da $A$ e $B$, e $P \ne O$. Per il @thm:iso-perp-bisector entrambi stanno sull'asse del segmento $AB$, quindi la retta $PO$ è questo asse.
:::

I segmenti $PA$ e $PB$ sono i segmenti tangenti da $P$. Il teorema dice quindi: i due segmenti tangenti da un punto a una circonferenza sono uguali.

::: example ex:cir-tangent-lengths (Una circonferenza tangente a tre lati)
Un triangolo $ABC$ ha $AB = 7$, $BC = 8$ e $CA = 9$, e una circonferenza tocca i tre lati nei punti $D$ su $BC$, $E$ su $CA$ e $F$ su $AB$. Il Capitolo 9 mostra che una circonferenza di questo tipo esiste. Sia $x = AE = AF$, $y = BF = BD$ e $z = CD = CE$; le coppie sono uguali per il @thm:cir-equal-tangents (a). Allora $x + y = 7$, $y + z = 8$ e $z + x = 9$. Sommando si ottiene $2(x + y + z) = 24$, quindi $x + y + z = 12$. Quindi $z = 12 - 7 = 5$, $x = 12 - 8 = 4$ e $y = 12 - 9 = 3$.
:::

::: pitfall pit:cir-touch-cross (Tangenti ad altre curve)
Per una circonferenza, una retta con un punto comune in comune è la stessa cosa di una retta che tocca la circonferenza senza attraversarla, per il @rem:cir-one-side. Per altre curve le due idee differiscono. La retta $x = 1$ incontra la parabola $y = x^2$ solo nel punto $(1, 1)$, ma lì la attraversa, e non è tangente nel senso di S15. Non usare la definizione con un punto comune per curve diverse dalle circonferenze.
:::

::: check chk:cir-tangents
1. Una tangente da $P$ tocca una circonferenza di raggio 5 in $A$, e $PA = 12$. Trova $PO$.
2. Una circonferenza ha raggio 4. Quanti punti ha in comune con una retta che dista 3 dal centro? Che dista 4? Che dista 5?
3. Le tangenti da $P$ toccano una circonferenza di centro $O$ in $A$ e $B$, e $\angle AOB = 130^\circ$. Trova $\angle APB$.
:::
