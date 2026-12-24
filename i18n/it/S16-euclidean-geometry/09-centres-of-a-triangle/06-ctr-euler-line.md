---
title: La retta di Eulero
source: content/S16-euclidean-geometry/09-centres-of-a-triangle/06-ctr-euler-line.md
source_hash: "78cf5fcd"
translator: agent
reviewed_by: ""
---

Ora abbiamo quattro centri di un triangolo: il circocentro $O$, l'incentro $I$, il baricentro $G$ e l'ortocentro $H$. Disegna un triangolo con cura e segna $O$, $G$ e $H$. Sembra che stiano su una retta, con $G$ compreso tra gli altri due (@fig:ctr-euler). Leonhard Euler lo scoprì negli anni Sessanta del Settecento con un lungo calcolo [@euler1767]. Con i triangoli simili la dimostrazione è breve.

::: theorem thm:ctr-euler-line (La retta di Eulero)
Sia $ABC$ un triangolo non equilatero. Allora il suo circocentro $O$, il baricentro $G$ e l'ortocentro $H$ sono punti distinti di una retta, $G$ è compreso tra $O$ e $H$, e
$$ GH = 2\,OG . $$
Per un triangolo equilatero, $O = G = H$.
:::

::: figure fig:ctr-euler {fig=s16-ctr-euler width=0.64}
La mediana $AD$ passa per $G$ con $AG = 2\,GD$. Il punto $H$ sulla retta $OG$ con $GH = 2\,OG$ sta sull'altezza da $A$, perché i triangoli colorati $GAH$ e $GDO$ sono simili e $AH \parallel DO$.
:::

::: proof
Il caso equilatero è l'@ex:ctr-isosceles-centres. Ora sia $ABC$ un triangolo non equilatero e siano $D$, $E$, $F$ i punti medi di $BC$, $CA$, $AB$.

Per prima cosa, $O \ne G$. Supponi che $O = G$. Il punto $G$ è compreso tra $A$ e $D$, quindi $G \ne D$, e la retta $OD$ è la retta $AD$. La retta $OD$ è l'asse del segmento $BC$, quindi $AD \perp BC$. Allora i triangoli $ADB$ e $ADC$ sono congruenti per il criterio LAL, con $BD = DC$, il lato comune $AD$ e gli angoli retti in $D$. Quindi $AB = AC$. Allo stesso modo $BA = BC$, e il triangolo è equilatero, il che è falso.

Per l'assioma del righello esiste un punto $H'$ sulla semiretta opposta alla semiretta $GO$ tale che $GH' = 2\,OG$. Quindi $G$ è compreso tra $O$ e $H'$. Dimostriamo che $H'$ appartiene all'altezza da $A$.

Supponi prima che $O$ non stia sulla retta $AD$. Allora $O \ne D$, e $H' \ne A$, perché altrimenti la retta $OG$ sarebbe la retta $AD$. Nei triangoli $GAH'$ e $GDO$, gli angoli in $G$ sono angoli opposti al vertice, quindi sono uguali. Per il @thm:ctr-centroid, $GA = 2\,GD$, e $GH' = 2\,GO$ per la scelta di $H'$. Per il criterio LAL di similitudine (@thm:smr-sas), $\triangle GDO \sim \triangle GAH'$ con rapporto 2. Quindi $\angle GAH' = \angle GDO$. I punti $H'$ e $O$ stanno da parti opposte della retta $AD$, perché il segmento $OH'$ la incontra in $G$. Quindi questi sono angoli alterni interni uguali, formati dalle rette $AH'$ e $DO$ tagliate dalla retta $AD$, e $AH' \parallel DO$ (@thm:pll-alternate-parallel). La retta $DO$ è perpendicolare a $BC$, quindi anche $AH'$ è perpendicolare a $BC$ (@cor:pll-perp-to-parallel). Quindi $H'$ sta sull'altezza da $A$.

Supponi ora che $O$ stia sulla retta $AD$. Se $O \ne D$, allora la retta $AD$ è la retta $OD$, che è perpendicolare a $BC$, quindi la retta $AD$ è l'altezza da $A$. Il punto $H'$ sta sulla retta $OG$, che è la retta $AD$. Se $O = D$, allora $G$ è compreso tra $D$ e $H'$ con $GH' = 2\,GD = GA$. Anche il punto $A$ sta sulla semiretta da $G$ opposta a $GD$, alla distanza $GA$, quindi $H' = A$. In entrambi i casi $H'$ sta sull'altezza da $A$.

Lo stesso ragionamento con le mediane da $B$ e da $C$ mostra che $H'$ sta sulle altezze da $B$ e da $C$. Quindi $H'$ sta su tutte e tre le altezze, e $H' = H$ per il @thm:ctr-orthocentre. Quindi $O$, $G$, $H$ stanno su una retta, $G$ è compreso tra $O$ e $H$, e $GH = 2\,OG$.
:::

::: definition def:ctr-euler-line (Retta di Eulero)
La retta per il circocentro, il baricentro e l'ortocentro di un triangolo non equilatero è la **retta di Eulero** del triangolo.
:::

::: example ex:ctr-euler-right (La retta di Eulero di un triangolo rettangolo)
Sia $ABC$ con un angolo retto in $C$. Allora $H = C$ (@sec:ctr-orthocentre), e $O$ è il punto medio $M$ di $AB$ (@prop:ctr-right-triangle). La retta di Eulero è la mediana $CM$, e $G$ è il punto di $CM$ con $CG = 2\,GM$. Per il triangolo con vertici $C = (0, 0)$, $B = (6, 0)$ e $A = (0, 9)$, si ottiene $H = (0, 0)$, $O = (3, 4.5)$ e $G = (2, 3)$. Da $H$ a $G$ le coordinate aumentano di 2 e 3, e da $G$ a $O$ di 1 e 1.5, la metà nello stesso verso. Quindi $G$ sta sul segmento $HO$ e $GH = 2\,OG$.
:::

L'incentro in genere non sta sulla retta di Eulero. Se $AB = AC$, ci sta (@exr:ctr-incentre-euler). Se i tre lati sono tutti diversi, non ci sta; non dimostriamo questo fatto.

## La circonferenza dei nove punti

La retta di Eulero contiene un altro centro. Segna i punti medi $D$, $E$, $F$ dei tre lati, i piedi delle tre altezze e i punti medi dei segmenti $AH$, $BH$ e $CH$. Questi sono nove punti, e stanno su una circonferenza (@fig:ctr-nine-point).

::: figure fig:ctr-nine-point {fig=s16-ctr-nine-point width=0.64}
I punti medi dei lati, i piedi delle altezze e i punti medi di $AH$, $BH$ e $CH$ stanno su una circonferenza. Il suo centro $N$ è il punto medio di $OH$.
:::

::: remark rem:ctr-nine-point (La circonferenza dei nove punti)
Per ogni triangolo, i nove punti sopra stanno su una circonferenza, la **circonferenza dei nove punti**. Il suo centro $N$ è il punto medio di $OH$, sulla retta di Eulero, e il suo raggio è $\tfrac{1}{2} R$, metà del raggio della circonferenza circoscritta. L'@exr:ctr-nine-point ti guida in una dimostrazione con il teorema della corda dei punti medi. Nel 1822 Karl Feuerbach dimostrò un ulteriore fatto: la circonferenza dei nove punti è tangente alla circonferenza inscritta [@oconnor2010fe].
:::

::: check chk:ctr-euler-line
1. Sulla retta di Eulero di un triangolo, $OG = 3$ cm. Trova $GH$ e $OH$.
2. Nella dimostrazione del @thm:ctr-euler-line, quale criterio di similitudine usiamo, e quale coppia di lati è in rapporto 2?
3. Perché la dimostrazione tratta a parte il caso in cui $O$ sta sulla retta $AD$?
4. Dove si trovano $O$, $G$ e $H$ per un triangolo equilatero?
:::
