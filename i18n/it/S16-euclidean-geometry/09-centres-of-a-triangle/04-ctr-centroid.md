---
title: Il baricentro
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/04-ctr-centroid.md
source_hash: "057510a2"
translator: agent
reviewed_by: ""
---

Ritaglia un triangolo di cartoncino rigido e prova a equilibrarlo sulla punta di una matita. C'è un punto in cui si equilibra. Questa sezione trova quel punto con la geometria.

::: definition def:ctr-median (Mediana di un triangolo)
Una **mediana di un triangolo** è il segmento che va da un vertice al punto medio del lato opposto.
:::

Un triangolo $ABC$ ha tre mediane. In questa sezione $D$, $E$ e $F$ sono i punti medi di $BC$, $CA$ e $AB$, quindi le mediane sono $AD$, $BE$ e $CF$ (@fig:ctr-centroid). In statistica, la mediana di una lista di numeri è un concetto diverso con lo stesso nome.

::: theorem thm:ctr-centroid (Le mediane sono concorrenti)
Le tre mediane di un triangolo $ABC$ si incontrano in un punto $G$. Questo punto divide ciascuna mediana nel rapporto $2 : 1$ a partire dal vertice:
$$ AG = 2\,GD , \qquad BG = 2\,GE , \qquad CG = 2\,GF . $$
:::

::: figure fig:ctr-centroid {fig=s16-ctr-centroid width=0.57}
Le mediane $AD$, $BE$ e $CF$ si incontrano in $G$. La corda dei punti medi $FE$ è parallelo a $BC$ e lungo la metà, e i triangoli colorati $GFE$ e $GCB$ sono simili nel rapporto $1 : 2$.
:::

::: proof
Il punto $E$ è compreso tra $A$ e $C$, e $F$ è compreso tra $A$ e $B$. Per il @lem:ctr-cevians-cross, le mediane $BE$ e $CF$ si incontrano in un punto $G$ che è compreso tra $B$ ed $E$ e tra $C$ e $F$.

Per il teorema della corda dei punti medi (@thm:pgm-midpoint), $FE \parallel BC$ e $FE = \tfrac{1}{2} BC$. Confronta i triangoli $GFE$ e $GCB$. Gli angoli $\angle FGE$ e $\angle CGB$ sono angoli opposti al vertice, quindi sono uguali (@thm:prf-vertical-angles). Gli angoli $\angle GFE$ e $\angle GCB$ sono angoli alterni interni tra le parallele $FE$ e $BC$ tagliate dalla retta $CF$. I punti $E$ e $B$ stanno da parti opposte di $CF$, perché il segmento $BE$ incontra $CF$ in $G$. Quindi questi angoli sono uguali (@thm:pll-parallel-alternate). Per il criterio AA (@thm:smr-aa), $\triangle GFE \sim \triangle GCB$, e il rapporto è
$$ \frac{GE}{GB} = \frac{GF}{GC} = \frac{FE}{CB} = \frac{1}{2} . $$
Quindi $BG = 2\,GE$ e $CG = 2\,GF$. In particolare, $G$ è il punto del segmento $BE$ tale che $BG = \tfrac{2}{3} BE$.

Ora fai lo stesso con le mediane $BE$ e $AD$. Si incontrano in un punto $G'$ del segmento $BE$ tale che $BG' = 2\,G'E$, quindi $BG' = \tfrac{2}{3} BE$. Per l'assioma del righello (@def:prf-axiom-ruler) esiste un solo punto del segmento $BE$ alla distanza $\tfrac{2}{3} BE$ da $B$. Quindi $G' = G$, la mediana $AD$ passa per $G$, e lo stesso ragionamento dà $AG = 2\,GD$.
:::

::: definition def:ctr-centroid (Baricentro)
Il punto $G$ in cui si incontrano le tre mediane è il baricentro del triangolo.
:::

La dimostrazione ha trovato $G$ come il punto che si trova i due terzi del cammino da ogni vertice al punto medio del lato opposto. Una volta nota una mediana, questo fatto determina $G$ su di essa senza bisogno delle altre due mediane.

::: remark rem:ctr-balance (Perché il cartoncino si equilibra nel baricentro)
Ritaglia il triangolo di cartoncino in strisce sottili parallele a $BC$. La mediana $AD$ taglia ogni striscia nel suo punto medio, per il teorema di Talete del Capitolo 6 (@exr:ctr-median-strips). Quindi ogni striscia si equilibra sulla mediana, e l'intero triangolo si equilibra sulla retta $AD$. Allo stesso modo si equilibra su $BE$ e su $CF$, quindi si equilibra nel punto $G$ che appartiene a tutte e tre le rette. Archimede diede questo ragionamento nel suo libro sull'equilibrio delle figure piane [@heath1897]. In N2 lo stesso punto appare come centro di massa, calcolato con gli integrali.
:::

::: example ex:ctr-median-numbers (Lunghezze su una mediana)
In un triangolo $ABC$ la mediana $AD$ è lunga 12 cm. Allora $AG = 8$ cm e $GD = 4$ cm. Se $BG = 7$ cm, la mediana $BE$ è lunga $7 + 3.5 = 10.5$ cm.
:::

::: example ex:ctr-centroid-coordinates (Il baricentro in coordinate)
Sia $A = (0, 0)$, $B = (6, 0)$ e $C = (0, 9)$. Il punto medio di $BC$ è $D = (3, 4.5)$. Il punto che si trova due terzi del cammino da $A$ a $D$ è $G = (2, 3)$. Le sue coordinate sono le medie delle coordinate dei vertici: $\tfrac{1}{3}(0 + 6 + 0) = 2$ e $\tfrac{1}{3}(0 + 0 + 9) = 3$. L'@exr:ctr-centroid-mean mostra che ciò vale per ogni triangolo.
:::

::: check chk:ctr-centroid
1. La mediana $CF$ di un triangolo è lunga 9 cm. Trova $CG$ e $GF$.
2. Nella dimostrazione del @thm:ctr-centroid, quale teorema dà $FE \parallel BC$?
3. Perché le mediane $BE$ e $CF$ si incontrano?
4. I vertici di un triangolo sono $(1, 2)$, $(5, 2)$ e $(3, 8)$. Trova il suo baricentro.
:::
