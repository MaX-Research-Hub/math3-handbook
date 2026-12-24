---
title: Angoli e goniometro
source: content/S16-euclidean-geometry/01-what-is-a-proof/04-prf-angles.md
source_hash: "06bb84e4"
translator: agent
reviewed_by: ""
---

In S7 hai misurato gli angoli con un goniometro, in gradi da 0 a 180. Il quarto assioma rende il goniometro uno strumento della geometria, come l'Assioma 2 ha fatto con il righello. Prima definiamo un angolo.

::: definition def:prf-angle (Angolo e suo interno)
Siano $A$, $O$ e $B$ tre punti non allineati. L'angolo $\angle AOB$ è la figura formata dalle due semirette $OA$ e $OB$. Il punto $O$ è il suo vertice e le semirette sono i suoi lati. Un punto $D$ appartiene all'interno di $\angle AOB$ se $D$ sta dalla stessa parte di $B$ rispetto alla retta $OA$, e dalla stessa parte di $A$ rispetto alla retta $OB$.
:::

Quindi un angolo in questo libro è sempre minore di un angolo piatto: i suoi lati non stanno su un'unica retta. L'interno è la regione compresa tra i lati, colorata nella @fig:prf-angle (a). Scriviamo $\angle AOB$ sia per l'angolo sia per la sua misura in gradi, come in $\angle AOB = 62^\circ$.

::: figure fig:prf-angle {fig=s16-prf-angle width=0.95}
(a) L'interno di $\angle AOB$ è colorato; $D$ sta nell'interno, quindi $\angle AOD + \angle DOB = \angle AOB$. (b) Le semirette $OA$ e $OB$ sono opposte, quindi $\angle AOC$ e $\angle COB$ formano una coppia di angoli adiacenti e $x + y = 180^\circ$.
:::

::: definition def:prf-axiom-protractor (Assioma 4: il goniometro)
(a) A ogni angolo $\angle AOB$ corrisponde un numero tra 0 e 180, la sua misura in gradi.

(b) Sia $OA$ una semiretta su una retta $\ell$ e scegli una delle due parti di $\ell$. Per ogni numero $x$ con $0 < x < 180$ esiste esattamente una semiretta $OB$, con $B$ nella parte scelta, tale che $\angle AOB = x^\circ$.

(c) Se $D$ appartiene all'interno di $\angle AOB$, allora $\angle AOD + \angle DOB = \angle AOB$.

(d) Se $OA$ e $OB$ sono semirette opposte e $C$ non sta sulla retta $AB$, allora $\angle AOC + \angle COB = 180^\circ$.
:::

La parte (b) è il goniometro stesso: mettilo lungo $OA$, da una parte della retta, e ogni numero della scala determina una semiretta. La parte (c) è la somma degli angoli. La parte (d) è il fatto che gli angoli su una retta hanno somma $180^\circ$; diamo un nome alla coppia di angoli.

::: definition def:prf-linear-pair (Angoli adiacenti)
Due angoli $\angle AOC$ e $\angle COB$ formano una **coppia di angoli adiacenti** se $OA$ e $OB$ sono semirette opposte e $C$ non sta sulla retta $AB$.
:::

Per l'Assioma 4 (d), i due angoli di una coppia di angoli adiacenti hanno somma $180^\circ$. Come in S7, un angolo di $90^\circ$ è un angolo retto e due rette sono perpendicolari se si incontrano e uno degli angoli nel loro punto d'incontro è retto. La definizione seguente prepara il primo teorema della @sec:prf-first-theorems.

::: definition def:prf-vertical (Angoli opposti al vertice)
Siano due rette che si incontrano in un punto $O$. Due angoli in $O$ sono *angoli opposti al vertice* se i lati dell'uno sono le semirette opposte ai lati dell'altro.
:::

Nella @fig:prf-vertical (nella sezione seguente), il lato $OA$ dell'angolo 1 è opposto al lato $OB$ dell'angolo 3 e $OC$ è opposto a $OD$. Quindi gli angoli 1 e 3 sono angoli opposti al vertice. Questo è il nome usato in S12, Capitolo 1. In inglese si chiamano *vertical angles*.

::: example ex:prf-linear-pair-algebra (Un'equazione da una coppia di angoli adiacenti)
Gli angoli $\angle AOC = (3x + 10)^\circ$ e $\angle COB = (2x - 5)^\circ$ formano una coppia di angoli adiacenti. Trovali.

Per l'Assioma 4 (d), $(3x + 10) + (2x - 5) = 180$, quindi $5x + 5 = 180$ e $x = 35$. Gli angoli sono $3 \cdot 35 + 10 = 115^\circ$ e $2 \cdot 35 - 5 = 65^\circ$. Verifica: $115 + 65 = 180$.
:::

::: example ex:prf-angle-addition (Somma degli angoli)
Nella @fig:prf-angle (a), $\angle AOB = 62^\circ$ e $D$ è nell'interno con $\angle AOD = 30^\circ$. Per l'Assioma 4 (c), $\angle DOB = 62^\circ - 30^\circ = 32^\circ$. Se invece ci dicessero che $\angle AOD = 70^\circ$, allora $D$ non potrebbe trovarsi nell'interno di $\angle AOB$: per l'Assioma 4 (c) l'angolo $\angle DOB$ sarebbe $62^\circ - 70^\circ < 0$, e l'Assioma 4 (a) non lo permette.
:::

::: check chk:prf-angles
1. La figura formata dalle semirette $OA$ e $OB$ è un angolo in questo libro se $O$ è compreso tra $A$ e $B$?
2. Un angolo di una coppia di angoli adiacenti è $47^\circ$. Trova l'altro.
3. $D$ è nell'interno di $\angle AOB$, con $\angle AOD = 2\angle DOB$ e $\angle AOB = 81^\circ$. Trova $\angle DOB$.
4. Due rette si incontrano in $O$. Quante coppie di angoli opposti al vertice formano?
:::
