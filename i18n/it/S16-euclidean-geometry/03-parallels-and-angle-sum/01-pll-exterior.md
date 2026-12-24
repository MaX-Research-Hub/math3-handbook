---
title: La disuguaglianza dell'angolo esterno
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/01-pll-exterior.md
source_hash: "5fe92ebb"
translator: agent
reviewed_by: ""
---

In questa sezione e nella successiva usiamo solo gli Assiomi da 1 a 5. Tutto ciò che dimostriamo qui è vero senza alcun assioma sulle parallele. La geometria degli Assiomi da 1 a 5 ha un nome: *geometria neutra*, perché non prende posizione sulle parallele.

Sia $ABC$ un triangolo. Prolunga il lato $BC$ oltre $C$ fino a un punto $D$, in modo che $C$ sia compreso tra $B$ e $D$. L'angolo $\angle ACD$ è esterno al triangolo, accanto al suo angolo in $C$.

::: definition def:pll-exterior-angle (Angolo esterno e angoli interni non adiacenti)
Sia $ABC$ un triangolo e sia $D$ un punto con $C$ compreso tra $B$ e $D$. L'angolo $\angle ACD$ è un angolo esterno del triangolo in $C$. Gli angoli $\angle A$ e $\angle B$ del triangolo, negli altri due vertici, sono gli **angoli interni non adiacenti** di questo angolo esterno.
:::

Gli angoli $\angle ACB$ e $\angle ACD$ formano una coppia di angoli adiacenti, quindi per la @def:prf-axiom-protractor
$$ \angle ACB + \angle ACD = 180^\circ. $$ {#eq:pll-linear-pair}
Ogni vertice ha due angoli esterni, uno da ogni parte, e sono angoli opposti al vertice. Quindi per il @thm:prf-vertical-angles sono uguali e non importa quale dei due prendi.

S12 afferma che l'angolo esterno è la somma dei due angoli interni non adiacenti. Questo enunciato richiede l'assioma delle parallele e lo dimostriamo nella @sec:pll-angle-sum. Senza quell'assioma possiamo comunque dimostrare una disuguaglianza, che risale a Euclide, Libro I, Proposizione 16 [@heath1908].

::: theorem thm:pll-exterior-inequality (Disuguaglianza dell'angolo esterno)
Un angolo esterno di un triangolo è maggiore di ciascuno dei suoi angoli interni non adiacenti.
:::

L'idea della dimostrazione è nella @fig:pll-exterior-proof. Copiamo l'angolo in $A$ nel vertice $C$, con l'aiuto del punto medio $M$ di $AC$, e vediamo che la copia sta dentro l'angolo esterno.

::: figure fig:pll-exterior-proof {fig=s16-pll-exterior-proof width=0.6}
La dimostrazione della disuguaglianza dell'angolo esterno. $M$ è il punto medio di $AC$ ed $E$ sta sulla semiretta $BM$ con $ME = BM$. I triangoli $ABM$ e $CEM$ sono congruenti, quindi i due angoli colorati sono uguali e l'angolo colorato in $C$ è una parte dell'angolo esterno $\angle ACD$.
:::

::: proof
Dimostriamo che $\angle ACD > \angle A$. Sia $M$ il punto medio di $AC$ e sia $E$ il punto sulla semiretta $BM$ oltre $M$ con $ME = BM$. Entrambi i punti esistono per la @def:prf-axiom-ruler.

| Enunciato | Motivo |
| --- | --- |
| 1. $AM = CM$ | $M$ è il punto medio di $AC$ |
| 2. $BM = EM$ | la scelta di $E$ |
| 3. $\angle AMB = \angle CME$ | angoli opposti al vertice, @thm:prf-vertical-angles |
| 4. $\triangle AMB \cong \triangle CME$ | 1, 3, 2 e LAL, @def:cgr-axiom-sas |
| 5. $\angle BAM = \angle ECM$ | parti corrispondenti del 4 |
| 6. $E$ è interno all'angolo $\angle ACD$ | vedi sotto |
| 7. $\angle ACD = \angle ACE + \angle ECD$ | 6 e somma degli angoli, @def:prf-axiom-protractor |
| 8. $\angle ACD > \angle ACE = \angle A$ | 7, perché $\angle ECD > 0$, e 5 |

Il passo 6 richiede un motivo, perché una figura potrebbe ingannarci. Il segmento $BE$ incontra la retta $AC$ in $M$, quindi $B$ ed $E$ stanno da parti opposte della retta $AC$. Il segmento $BD$ incontra la retta $AC$ in $C$, quindi anche $B$ e $D$ stanno da parti opposte. Per la @def:prf-axiom-plane, $E$ e $D$ stanno dalla stessa parte della retta $AC$. Inoltre il segmento $AM$ non incontra la retta $BC$, perché la retta $AC$ incontra la retta $BC$ solo in $C$, e $C$ non è compreso tra $A$ e $M$. Quindi $M$ sta dalla stessa parte della retta $BC$ di $A$. Anche il segmento $ME$ non incontra la retta $BC$, perché la retta $BM$ incontra la retta $BC$ solo in $B$, e $B$ non sta sul segmento $ME$. Quindi $E$ sta dalla stessa parte di $M$, cioè dalla parte di $A$. Un punto che sta dalla parte di $CA$ dove c'è $D$, e dalla parte di $CD$ dove c'è $A$, è interno all'angolo $\angle ACD$.

Per l'altro angolo interno non adiacente, $\angle B$, usa l'angolo esterno $\angle BCF$, dove $F$ sta sulla semiretta opposta a $CA$. La stessa dimostrazione, con il punto medio di $BC$, dà $\angle BCF > \angle B$. Gli angoli $\angle BCF$ e $\angle ACD$ sono angoli opposti al vertice, quindi anche $\angle ACD > \angle B$.
:::

La disuguaglianza ha due conseguenze immediate.

::: corollary cor:pll-two-angles (Due angoli di un triangolo)
La somma di due angoli qualsiasi di un triangolo è minore di $180^\circ$.
:::

::: proof
Prendi gli angoli in $A$ e $C$ di un triangolo $ABC$, e l'angolo esterno $\angle ACD$ in $C$. Per il @thm:pll-exterior-inequality, $\angle A < \angle ACD$. Aggiungi $\angle ACB$ a entrambi i membri e usa l'@eq:pll-linear-pair: $\angle A + \angle ACB < \angle ACD + \angle ACB = 180^\circ$. Due angoli qualsiasi del triangolo sono l'angolo in un vertice e un angolo interno non adiacente dell'angolo esterno in quel vertice, quindi lo stesso ragionamento vale per ogni coppia.
:::

::: corollary cor:pll-one-obtuse (Al massimo un angolo non acuto)
Un triangolo ha al massimo un angolo retto o ottuso. In particolare, gli angoli alla base di un triangolo isoscele sono acuti.
:::

::: proof
Se due angoli fossero di $90^\circ$ o più, la loro somma sarebbe almeno $180^\circ$, in contraddizione con il @cor:pll-two-angles. Gli angoli alla base di un triangolo isoscele sono uguali per il @thm:cgr-base-angles. Se non fossero acuti, il triangolo avrebbe due angoli di $90^\circ$ o più.
:::

::: example ex:pll-point-on-side
Sia $D$ un punto del lato $BC$ di un triangolo $ABC$, compreso tra $B$ e $C$. Dimostriamo che $\angle ADC > \angle ABC$. Nel triangolo $ABD$, il punto $C$ sta sulla semiretta $BD$ oltre $D$. Quindi $\angle ADC$ è un angolo esterno del triangolo $ABD$ in $D$, e $\angle ABD = \angle ABC$ è uno dei suoi angoli interni non adiacenti. Per il @thm:pll-exterior-inequality, $\angle ADC > \angle ABC$.
:::

::: example ex:pll-no-two-perpendiculars
Mostriamo che da un punto $P$ che non sta su una retta $\ell$ non passano due rette diverse perpendicolari a $\ell$. Supponi che due rette di questo tipo incontrino $\ell$ in due punti $F$ e $G$. Allora il triangolo $PFG$ avrebbe due angoli retti, in $F$ e in $G$. Questo è impossibile per il @cor:pll-one-obtuse. Useremo questo fatto di nuovo nella @sec:pll-alternate.
:::

::: pitfall pit:pll-inequality-not-sum (Maggiore non significa uguale alla somma)
La disuguaglianza dell'angolo esterno dice che $\angle ACD$ è maggiore di $\angle A$ e maggiore di $\angle B$. Non dice che $\angle ACD = \angle A + \angle B$. Questa uguaglianza è vera, ma la sua dimostrazione richiede l'Assioma 6. Prima della @sec:pll-angle-sum, una dimostrazione può usare solo la disuguaglianza.
:::

::: remark rem:pll-sphere (Su una sfera la disuguaglianza non vale)
Sulla superficie della Terra, le «rette» sono le circonferenze massime, come l'equatore e i meridiani. Prendi un triangolo con un vertice al Polo Nord e due vertici sull'equatore, un quarto di giro l'uno dall'altro. Ognuno dei suoi tre angoli è di $90^\circ$, quindi l'angolo esterno in un vertice sull'equatore è di $90^\circ$ e non è maggiore dell'angolo interno non adiacente nell'altro vertice sull'equatore. La dimostrazione qui sopra non funziona perché due circonferenze massime si incontrano due volte, in punti opposti della sfera, e lì l'Assioma 1 è falso. Il punto $E$ della dimostrazione potrebbe allora cadere dalla parte sbagliata.
:::

::: check chk:pll-exterior
1. Un angolo esterno di un triangolo è di $70^\circ$. Che cosa puoi dire dei due angoli interni non adiacenti? Quanto misura l'angolo interno nello stesso vertice?
2. Un triangolo può avere gli angoli $95^\circ$ e $90^\circ$? Indica il teorema.
3. Nella @fig:pll-exterior-proof, quale triangolo è congruente a $\triangle ABM$? Indica la corrispondenza tra i vertici.
:::
