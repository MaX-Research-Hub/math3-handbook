---
title: Angoli alterni interni uguali danno rette parallele
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/02-pll-alternate.md
source_hash: "9d611e32"
translator: agent
reviewed_by: ""
---

Due rette del piano sono parallele quando non hanno alcun punto in comune. Questo è il significato di [[parallel|parallele]] da S7, ed è la nostra definizione. Per il @thm:prf-lines-meet-once, due rette diverse si incontrano in un punto o in nessun punto, quindi due rette diverse non parallele si incontrano esattamente in un punto.

Come possiamo sapere che due rette non si incontrano mai? Non possiamo seguirle fino in fondo. Ci serve un criterio da verificare in un posto solo, e il criterio usa una terza retta.

::: definition def:pll-transversal-angles (Gli angoli su una trasversale)
Siano $\ell$ e $m$ due rette, e sia una terza retta $t$ che incontra $\ell$ in $P$ e $m$ in $Q$, con $P \ne Q$. La retta $t$ è una trasversale di $\ell$ e $m$. Forma quattro angoli in $P$ e quattro in $Q$.

- Due angoli, uno in $P$ e uno in $Q$, sono angoli alterni interni quando stanno entrambi tra $\ell$ e $m$, da parti opposte di $t$.
- Due angoli, uno in $P$ e uno in $Q$, sono angoli corrispondenti quando stanno dalla stessa parte di $t$, e l'angolo in $P$ sta rispetto a $\ell$ dalla stessa parte in cui l'angolo in $Q$ sta rispetto a $m$.
- Due angoli, uno in $P$ e uno in $Q$, sono angoli coniugati interni quando stanno entrambi tra $\ell$ e $m$, dalla stessa parte di $t$.
:::

Questi sono i nomi di S12, Capitolo 1, dove le forme Z e F aiutano l'occhio. La @fig:pll-angle-names mostra una coppia di angoli alterni interni e una coppia di angoli corrispondenti. La definizione non richiede che $\ell$ e $m$ siano parallele: nella figura non lo sono.

::: figure fig:pll-angle-names {fig=s16-pll-angle-names width=0.91}
Una trasversale $t$ di due rette $\ell$ e $m$, che qui non sono parallele. (a) Una coppia di angoli alterni interni, tra $\ell$ e $m$ e da parti opposte di $t$. (b) Una coppia di angoli corrispondenti, nella stessa posizione in $P$ e in $Q$.
:::

Gli otto angoli formano coppie di angoli opposti al vertice e di angoli adiacenti. Quindi, se due angoli alterni interni sono uguali, sappiamo tutto anche sulle altre coppie.

::: lemma lem:pll-angle-pairs (Una coppia uguale dà le altre)
Sia $t$ una trasversale di $\ell$ e $m$. Gli enunciati seguenti sono equivalenti: ciascuno implica gli altri.

(a) Una coppia di angoli alterni interni è uguale.

(b) L'altra coppia di angoli alterni interni è uguale.

(c) Ogni coppia di angoli corrispondenti è uguale.

(d) Ogni coppia di angoli coniugati interni ha somma $180^\circ$.
:::

::: proof
Siano $\alpha$ in $P$ e $\alpha'$ in $Q$ i due angoli alterni interni di (a). L'altro angolo alterno interno in $P$ forma un angolo adiacente con $\alpha$, quindi vale $180^\circ - \alpha$ per la @def:prf-axiom-protractor, e l'altro in $Q$ è $180^\circ - \alpha'$. Sono uguali esattamente quando $\alpha = \alpha'$. Quindi (a) e (b) sono equivalenti. L'angolo in $Q$ corrispondente ad $\alpha$ è opposto al vertice di $\alpha'$, quindi è uguale ad $\alpha'$ per il @thm:prf-vertical-angles. Quindi questa coppia di angoli corrispondenti è uguale esattamente quando $\alpha = \alpha'$, e le altre coppie di angoli corrispondenti si trattano allo stesso modo, con angoli adiacenti e angoli opposti al vertice. Infine, l'angolo coniugato interno in $P$ sul lato di $\alpha'$ è $180^\circ - \alpha$, e il suo partner in $Q$ è $\alpha'$. La loro somma è $180^\circ$ esattamente quando $\alpha = \alpha'$.
:::

Ecco il criterio. Usa la disuguaglianza dell'angolo esterno, quindi richiede solo gli Assiomi da 1 a 5.

::: theorem thm:pll-alternate-parallel (Angoli alterni interni uguali danno rette parallele)
Se una trasversale di due rette forma una coppia di angoli alterni interni uguali, allora le due rette sono parallele.
:::

::: proof
Dimostriamo per assurdo. La trasversale $t$ incontra $\ell$ in $P$ e $m$ in $Q$, e gli angoli alterni interni sono uguali. Supponi che $\ell$ e $m$ non siano parallele. Allora si incontrano in un punto $R$, che sta da una parte di $t$. La @fig:pll-alternate-proof mostra il triangolo $PQR$. Sia $S$ un punto di $m$ dall'altra parte di $t$, in modo che $Q$ sia compreso tra $R$ e $S$.

L'angolo $\angle SQP$ è un angolo esterno del triangolo $PQR$ in $Q$, e $\angle QPR$ è uno dei suoi angoli interni non adiacenti. I due angoli formano una coppia di angoli alterni interni di $t$, quindi sono uguali per ipotesi, oppure l'altra coppia è uguale, e allora sono uguali per il @lem:pll-angle-pairs. Ma per il @thm:pll-exterior-inequality, $\angle SQP > \angle QPR$. Questo è una contraddizione. Quindi $\ell$ e $m$ sono parallele.
:::

::: figure fig:pll-alternate-proof {fig=s16-pll-alternate-proof width=0.57}
Se le rette $\ell$ e $m$ si incontrassero in $R$, l'angolo alterno interno in $Q$ sarebbe un angolo esterno del triangolo $PQR$, e l'angolo alterno interno in $P$ sarebbe un angolo interno non adiacente. Non possono essere uguali.
:::

Con il @lem:pll-angle-pairs, il criterio prende tre forme.

::: corollary cor:pll-corresponding-parallel (Tre criteri per rette parallele)
Due rette sono parallele se una trasversale forma una coppia di angoli corrispondenti uguali, o una coppia di angoli alterni interni uguali, o una coppia di angoli coniugati interni con somma $180^\circ$. In particolare, due rette diverse perpendicolari a una stessa retta sono parallele.
:::

Per l'ultima frase, prendi come trasversale la retta a cui entrambe sono perpendicolari: gli angoli corrispondenti sono entrambi di $90^\circ$.

## La perpendicolare da un punto

L'@ex:pll-no-two-perpendiculars ha mostrato che da un punto $P$ non su una retta $\ell$ passa al massimo una perpendicolare a $\ell$. Ora dimostriamo che ce n'è una.

::: theorem thm:pll-perpendicular-exists (La perpendicolare da un punto a una retta)
Sia $\ell$ una retta e $P$ un punto non su $\ell$. Esiste esattamente una retta per $P$ perpendicolare a $\ell$.
:::

::: proof
L'unicità è data dall'@ex:pll-no-two-perpendiculars. Per l'esistenza, prendi due punti $A$ e $B$ di $\ell$ (@def:prf-axiom-incidence). La @fig:pll-perpendicular mostra la costruzione. Per la @def:prf-axiom-protractor esiste una semiretta da $A$, dalla parte di $\ell$ opposta a $P$, che forma l'angolo $\angle PAB$ con la semiretta $AB$. Per la @def:prf-axiom-ruler esiste un punto $Q$ su questa semiretta con $AQ = AP$.

I punti $P$ e $Q$ stanno da parti opposte di $\ell$, quindi il segmento $PQ$ incontra $\ell$ in un punto $F$, per la @def:prf-axiom-plane. Se $F = A$, allora $\angle PAB$ e $\angle QAB$ sono uguali e adiacenti, quindi ciascuno vale $90^\circ$, e la retta $PA$ è perpendicolare a $\ell$. Se $F \ne A$, i triangoli $PAF$ e $QAF$ hanno $AP = AQ$, il lato comune $AF$, e $\angle PAF = \angle QAF$. (Se $F$ sta sulla semiretta $AB$, questi sono i due angoli uguali della costruzione. Se $F$ sta sulla semiretta opposta, sono i loro supplementari, uguali anche loro.) Per il criterio LAL, @def:cgr-axiom-sas, $\triangle PAF \cong \triangle QAF$, quindi $\angle PFA = \angle QFA$. Questi due angoli sono adiacenti, quindi ciascuno vale $90^\circ$. La retta $PF$ è perpendicolare a $\ell$.
:::

::: figure fig:pll-perpendicular {fig=s16-pll-perpendicular width=0.49}
La perpendicolare da $P$ a $\ell$. Il punto $Q$ sta dall'altra parte di $\ell$, con $AQ = AP$ e $\angle QAB = \angle PAB$. Il segmento $PQ$ incontra $\ell$ in $F$ formando un angolo retto.
:::

Il punto $F$ è il piede della perpendicolare da $P$ a $\ell$. Il Capitolo 4 dimostra che $PF$ è il segmento più breve da $P$ a un punto di $\ell$.

Dai due teoremi segue che per ogni punto passa una parallela.

::: corollary cor:pll-parallel-exists (Esiste una parallela)
Sia $\ell$ una retta e $P$ un punto non su $\ell$. Esiste almeno una retta per $P$ parallela a $\ell$.
:::

::: proof
Sia $PF$ la perpendicolare da $P$ a $\ell$, per il @thm:pll-perpendicular-exists. Sia $m$ la retta per $P$ perpendicolare alla retta $PF$, per il @thm:prf-perpendicular-unique. Le rette $\ell$ e $m$ sono entrambe perpendicolari a $PF$, e sono diverse perché $P$ sta su $m$ e non su $\ell$. Per il @cor:pll-corresponding-parallel sono parallele.
:::

::: example ex:pll-test-parallel
Una trasversale interseca le rette $\ell$ e $m$. Nel punto in cui incontra $\ell$ un angolo è di $64^\circ$, e nel punto in cui incontra $m$ l'angolo coniugato interno è di $116^\circ$. Poiché $64^\circ + 116^\circ = 180^\circ$, le rette sono parallele per il @cor:pll-corresponding-parallel. Se il secondo angolo fosse di $115^\circ$, il criterio non direbbe nulla, e in effetti le rette si incontrerebbero. La @sec:pll-postulate lo dimostra.
:::

::: pitfall pit:pll-converse-direction (Il criterio vale in un solo verso)
Il @thm:pll-alternate-parallel dice: angoli alterni interni uguali, quindi rette parallele. Il suo inverso dice: rette parallele, quindi angoli alterni interni uguali. Anche l'inverso è vero, ma è un enunciato diverso, e gli Assiomi da 1 a 5 non possono dimostrarlo. Quando una dimostrazione usa «parallele, quindi gli angoli alterni interni sono uguali», deve citare il @thm:pll-parallel-alternate della sezione successiva, che usa l'Assioma 6.
:::

::: check chk:pll-alternate
1. Due rette e una trasversale formano angoli corrispondenti di $81^\circ$ e $81^\circ$. Le rette sono parallele? Quale risultato usi?
2. Perché la dimostrazione del @thm:pll-alternate-parallel richiede un punto $S$ dall'altra parte di $t$?
3. Nella dimostrazione del @thm:pll-perpendicular-exists, perché il segmento $PQ$ e la retta $\ell$ si incontrano?
:::
