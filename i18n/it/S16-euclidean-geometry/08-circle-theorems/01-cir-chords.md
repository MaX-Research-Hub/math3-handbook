---
title: Corda e centro
source: content/S16-euclidean-geometry/08-circle-theorems/01-cir-chords.md
source_hash: "9c99af20"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha dato la definizione esatta di circonferenza: la circonferenza di centro $O$ e raggio $r > 0$ è l'insieme di tutti i punti $P$ tali che $OP = r$. In questo capitolo «la circonferenza» significa una circonferenza di centro $O$ e raggio $r$, salvo che non diciamo altro. Un segmento $OP$ con $P$ sulla circonferenza è detto anch'esso raggio, quindi la parola indica sia il segmento sia la sua lunghezza $r$. Un punto $X$ è *interno* alla circonferenza se $OX < r$, ed *esterno* se $OX > r$.

::: definition def:cir-chord (Corda e angolo al centro)
Una **corda** di una circonferenza è un segmento le cui due estremità stanno sulla circonferenza. Una corda che passa per il centro è un diametro. Se la corda $AB$ non è un diametro, l'angolo $\angle AOB$ al centro è il suo **angolo al centro**.
:::

Nella @fig:cir-chord (a), $AB$ è una corda e $\angle AOB$ è il suo angolo al centro. Un diametro $AB$ non ha angolo al centro nel nostro senso, perché $A$, $O$ e $B$ sono allineati.

::: figure fig:cir-chord {fig=s16-cir-chord width=0.85}
(a) La corda $AB$, il suo angolo al centro $\angle AOB$ e il suo punto medio $M$. La retta $OM$ è perpendicolare ad $AB$. (b) Il punto $X$ compreso tra $A$ e $B$ è interno alla circonferenza. Il punto $Y$ oltre $B$ è esterno.
:::

## I punti di una corda

Una figura mostra che una corda è interna alla sua circonferenza. Il primo lemma lo dimostra e ci dice inoltre dove stanno gli altri punti della retta $AB$. Molti fatti di posizione di questo capitolo dipendono da esso.

::: lemma lem:cir-inside (I punti di una corda)
Siano $A$ e $B$ due punti di una circonferenza e sia $X$ un punto della retta $AB$ diverso da $A$ e $B$. Se $X$ è compreso tra $A$ e $B$, allora $X$ è interno alla circonferenza. Se $X$ non è compreso tra $A$ e $B$, allora $X$ è esterno alla circonferenza.
:::

::: proof
Supponi prima che $AB$ sia un diametro. Allora $O$ è il punto medio di $AB$. Appoggia un righello sulla retta $AB$ con $O$ in 0 (@def:prf-axiom-ruler), in modo che $A$ e $B$ stiano in $-r$ e $r$. Un punto $X$ che corrisponde al numero $x$ è compreso tra $A$ e $B$ esattamente quando $-r < x < r$ (@prop:prf-between-numbers), cioè quando $OX = |x| < r$.

Ora supponi che $AB$ non sia un diametro, come nella @fig:cir-chord (b). Il triangolo $OAB$ ha $OA = OB = r$. I suoi angoli alla base $\angle OAB$ e $\angle OBA$ sono uguali per il @thm:cgr-base-angles, e sono acuti per il @cor:pll-one-obtuse.

Sia $X$ compreso tra $A$ e $B$. Gli angoli $\angle OXA$ e $\angle OXB$ formano una coppia di angoli adiacenti, quindi uno di essi è almeno di $90^\circ$. Distingui i punti in modo che sia $\angle OXB$ quello grande. Nel triangolo $OXB$ l'angolo in $X$ è allora maggiore dell'angolo acuto in $B$, quindi per il @thm:iso-larger-side (b) il lato $OB$ opposto a $X$ è più lungo del lato $OX$ opposto a $B$. Quindi $OX < r$.

Sia $X$ sulla retta $AB$ ma non compreso tra $A$ e $B$. Tra tre punti di una retta, uno è compreso tra gli altri due (@prop:prf-between-numbers), quindi o $A$ è compreso tra $X$ e $B$, oppure $B$ è compreso tra $A$ e $X$. Distingui i punti in modo che $B$ sia compreso tra $A$ e $X$. Gli angoli $\angle OBA$ e $\angle OBX$ formano una coppia di angoli adiacenti, quindi $\angle OBX = 180^\circ - \angle OBA$, che è maggiore di $90^\circ$. Nel triangolo $OBX$ il lato $OX$ è opposto all'angolo ottuso, quindi è il lato più lungo, per il @cor:iso-longest-side. Quindi $OX > OB = r$.
:::

::: corollary cor:cir-line-twice (Una retta incontra una circonferenza al massimo in due punti)
Una retta e una circonferenza hanno al massimo due punti in comune.
:::

::: proof
Supponi che tre punti di una retta stiano sulla circonferenza. Uno di essi è compreso tra gli altri due. Per il @lem:cir-inside è interno alla circonferenza, quindi non sta sulla circonferenza. Questa è una contraddizione.
:::

## La perpendicolare dal centro

Nella @fig:cir-chord (a), la retta dal centro al punto medio della corda sembra perpendicolare ad essa. Lo è davvero.

::: theorem thm:cir-chord-perp (La perpendicolare dal centro divide a metà una corda)
Sia $AB$ una corda di una circonferenza di centro $O$ e sia $M$ il punto medio di $AB$.

(a) L'asse del segmento $AB$ passa per $O$.

(b) Se $AB$ non è un diametro, allora la retta $OM$ è perpendicolare ad $AB$ e $M$ è il piede della perpendicolare da $O$ alla retta $AB$.
:::

::: proof
(a) Abbiamo $OA = OB = r$. Quindi $O$ equidista da $A$ e $B$ e, per il @thm:iso-perp-bisector, sta sull'asse del segmento $AB$.

(b) Intanto $O$ non sta sulla retta $AB$. Se ci fosse, allora $O$ sarebbe un punto della retta con $OA = OB$, e l'unico tale punto è il punto medio $M$. (Un punto della retta oltre $A$ o oltre $B$ è più vicino a un estremo che all'altro.) Allora $AB$ sarebbe un diametro. Quindi $O \ne M$. L'asse del segmento $AB$ passa per $M$ e, per la (a), per $O$, quindi è la retta $OM$. Quindi $OM \perp AB$. Per il @thm:pll-perpendicular-exists esiste una sola retta per $O$ perpendicolare alla retta $AB$, quindi il suo piede è $M$.
:::

A parole: la perpendicolare dal centro a una corda incontra la corda nel suo punto medio, e la retta dal centro al punto medio di una corda è perpendicolare alla corda stessa.

::: example ex:cir-chord-length (La lunghezza di una corda)
Una circonferenza ha raggio 10 cm e una corda $AB$ dista 6 cm dal centro. Sia $M$ il piede della perpendicolare da $O$ ad $AB$. Per il @thm:cir-chord-perp, $M$ è il punto medio di $AB$. Il triangolo $OMB$ ha un angolo retto in $M$, quindi per il teorema di Pitagora (Capitolo 7) si ha $MB^2 = 10^2 - 6^2 = 64$. Quindi $MB = 8$ cm e $AB = 16$ cm.
:::

## La circonferenza per tre punti

Si trova nel terreno un frammento di un piatto rotondo rotto. Per disegnare il piatto intero serve il suo centro. Segna tre punti $A$, $B$ e $C$ sul bordo del frammento. Per il @thm:cir-chord-perp (a), il centro sta sull'asse del segmento $AB$ e sull'asse del segmento $BC$. Il centro è il punto dove le due rette si incontrano (@fig:cir-three-points). La proposizione seguente mostra che questo funziona sempre.

::: proposition prop:cir-three-points (Una circonferenza per tre punti)
Siano $A$, $B$ e $C$ tre punti non allineati. Esiste esattamente una circonferenza che passa per $A$, $B$ e $C$. Il suo centro è il punto dove si incontrano gli assi dei segmenti $AB$ e $BC$.
:::

::: figure fig:cir-three-points {fig=s16-cir-three-points width=0.5}
Gli assi $m$ del segmento $AB$ e $n$ del segmento $BC$ si incontrano in $O$. La circonferenza di centro $O$ per $B$ passa anche per $A$ e $C$.
:::

::: proof
Siano $m$ e $n$ gli assi dei segmenti $AB$ e $BC$.

Le rette $m$ e $n$ si incontrano. Supponi che non sia così, cioè che $m \parallel n$. La retta $AB$ è perpendicolare a $m$, quindi per il @cor:pll-perp-to-parallel è perpendicolare anche a $n$. La retta $BC$ è pure perpendicolare a $n$. Quindi le rette $AB$ e $BC$ sono entrambe perpendicolari a $n$ e passano per $B$. Il punto $B$ non sta su $n$, perché $B$ non equidista da $B$ e $C$. Quindi per il @thm:pll-perpendicular-exists le due rette coincidono e $A$, $B$, $C$ sono allineati. Questa è una contraddizione.

Sia $O$ il punto dove $m$ e $n$ si incontrano. Per il @thm:iso-perp-bisector, $OA = OB$ e $OB = OC$. Quindi la circonferenza di centro $O$ e raggio $OB$ passa per tutti e tre i punti.

C'è una sola circonferenza di questo tipo. Il centro di qualsiasi circonferenza passante per $A$, $B$ e $C$ equidista da $A$ e $B$ e da $B$ e $C$, quindi si trova su $m$ e su $n$. Due rette diverse si incontrano al massimo una volta (@thm:prf-lines-meet-once), dunque il centro è $O$ e il raggio è $OB$.
:::

Dunque due circonferenze distinte hanno al massimo due punti in comune: se ne avessero tre, coinciderebbero. Il Capitolo 9 dà un nome a questa circonferenza e mostra che anche il terzo asse passa per $O$.

## Corda uguali

Le corda di uguale lunghezza equidistano dal centro, e vale anche l'inverso.

::: proposition prop:cir-equal-chords (Corda uguali)
Siano $AB$ e $CD$ due corda di una circonferenza, nessuna delle quali è un diametro. I tre enunciati seguenti sono equivalenti: (i) $AB = CD$; (ii) $\angle AOB = \angle COD$; (iii) le corda equidistanto dal centro.
:::

::: proof
(i) e (ii). I triangoli $OAB$ e $OCD$ hanno $OA = OC$ e $OB = OD$, perché tutti e quattro sono raggi. Se $AB = CD$, allora per il criterio LLL (@thm:cgr-sss) i triangoli sono congruenti e $\angle AOB = \angle COD$. Se $\angle AOB = \angle COD$, allora per il criterio LAL sono congruenti e $AB = CD$.

(i) e (iii). Siano $M$ e $N$ i punti medi di $AB$ e $CD$. Per il @thm:cir-chord-perp, $OM$ e $ON$ sono le distanze da $O$ alle corda, e i triangoli $OMB$ e $OND$ hanno un angolo retto in $M$ e in $N$. Le loro ipotenuse $OB$ e $OD$ sono uguali. Se $AB = CD$, allora $MB = ND$ e per il criterio CAT (@thm:iso-rhs) i triangoli sono congruenti, quindi $OM = ON$. Se $OM = ON$, allora il criterio CAT dà di nuovo la congruenza, quindi $MB = ND$ e $AB = 2MB = 2ND = CD$.
:::

::: check chk:cir-chords
1. Una circonferenza ha raggio 13 e una corda ha lunghezza 24. Quanto dista la corda dal centro?
2. Uno studente dice che una retta può tagliare una circonferenza in tre punti se la circonferenza è abbastanza grande. Quale risultato mostra che questa affermazione è falsa?
3. Due corda di una circonferenza distano entrambe 4 cm dal centro, e una di esse è lunga 9 cm. Quanto è lunga l'altra?
:::
