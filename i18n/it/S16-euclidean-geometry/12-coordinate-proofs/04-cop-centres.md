---
title: I centri di un triangolo
source: content/S16-euclidean-geometry/12-coordinate-proofs/04-cop-centres.md
source_hash: "e588aae1"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra di nuovo con le coordinate i fatti principali del Capitolo 9, e usa i nomi di quel capitolo: mediana, baricentro, altezza, ortocentro e retta di Eulero. Le dimostrazioni usano solo i Capitoli da 1 a 7 e le sezioni precedenti. Chi arriva qui dal Capitolo 7 ha bisogno soltanto della @def:ctr-median, della @def:ctr-centroid e della @def:ctr-altitude, e del fatto che il circocentro è il punto equidistante dai tre vertici (@thm:ctr-circumcentre).

## Il baricentro è la media dei vertici

::: theorem thm:cop-centroid (Il baricentro con le coordinate)
Le tre mediane di un triangolo $ABC$ si incontrano nel punto
$$ G = \left( \frac{x_A + x_B + x_C}{3},\ \frac{y_A + y_B + y_C}{3} \right) , $$ {#eq:cop-centroid}
e $G$ divide ciascuna mediana nel rapporto $2 : 1$ a partire dal vertice.
:::

::: proof
Sia $D$ il punto medio di $BC$, quindi $D = \left( \frac{x_B + x_C}{2}, \frac{y_B + y_C}{2} \right)$ per il @cor:cop-midpoint. Per la formula di divisione di un segmento (@eq:cop-section) con $m = 2$ e $n = 1$, il punto della mediana $AD$ che la divide nel rapporto $2 : 1$ a partire da $A$ ha coordinata $x$
$$ \frac{1 \cdot x_A + 2 \cdot \frac{x_B + x_C}{2}}{3} = \frac{x_A + x_B + x_C}{3} , $$
e nello stesso modo la coordinata $y$ è $\frac{y_A + y_B + y_C}{3}$. Quindi questo punto è $G$.

La formula per $G$ non cambia quando cambiamo i nomi dei vertici. Quindi lo stesso calcolo per la mediana da $B$ e per la mediana da $C$ dà lo stesso punto $G$. Quindi $G$ sta su tutte e tre le mediane e divide ciascuna nel rapporto $2 : 1$.
:::

Questo dimostra di nuovo il @thm:ctr-centroid. La dimostrazione nel Capitolo 9 aveva bisogno del teorema della corda dei punti medi e di due triangoli simili. Qui bastano la formula di divisione di un segmento e un'osservazione sui nomi.

::: example ex:cop-centroid (Un baricentro con numeri)
Il triangolo con vertici $(1, 2)$, $(7, 0)$ e $(4, 7)$ ha baricentro $\left( \frac{1 + 7 + 4}{3}, \frac{2 + 0 + 7}{3} \right) = (4, 3)$.
:::

## Il circocentro di un triangolo rettangolo

::: example ex:cop-right-circumcentre (Il punto medio dell'ipotenusa)
Sia $ABC$ un triangolo con angolo retto in $C$. Dimostriamo di nuovo la @prop:ctr-right-triangle: il punto medio $M$ dell'ipotenusa $AB$ è equidistante da $A$, $B$ e $C$.

Metti $C$ nell'origine, l'asse $x$ lungo $CB$ e l'asse $y$ lungo $CA$. Questo è possibile perché $CA \perp CB$. Allora $C = (0, 0)$, $B = (2a, 0)$ e $A = (0, 2b)$, con $a, b > 0$. Un triangolo rettangolo ha bisogno di sole due lettere, perché l'angolo retto è una condizione. Il punto medio è $M = (a, b)$, e per l'@eq:cop-distance
$$ MC^2 = a^2 + b^2 , \qquad MB^2 = (a - 2a)^2 + b^2 = a^2 + b^2 , \qquad MA^2 = a^2 + (b - 2b)^2 = a^2 + b^2 . $$
:::

## L'ortocentro, il circocentro e la retta di Eulero

Per le dimostrazioni seguenti mettiamo il lato $BC$ sull'asse $x$ e l'altezza da $A$ sull'asse $y$. Allora
$$ A = (0, a) , \qquad B = (b, 0) , \qquad C = (c, 0) , $$
con $a \ne 0$ e $b \ne c$ (@fig:cop-centres). Sono tre lettere, come richiede un triangolo generico (@pit:cop-special-position). I numeri $b$ e $c$ possono avere qualsiasi segno. Se $b$ e $c$ hanno lo stesso segno, il piede $(0, 0)$ dell'altezza è esterno al lato $BC$, e l'angolo in $B$ o in $C$ è ottuso. Se $b = 0$ o $c = 0$, il triangolo ha un angolo retto in $B$ o in $C$.

::: figure fig:cop-centres {fig=s16-cop-centres width=0.85}
La collocazione $A = (0, a)$, $B = (b, 0)$, $C = (c, 0)$ con il circocentro $O$, il baricentro $G$ e l'ortocentro $H$. (a) Un triangolo acutangolo con $a = 4$, $b = -2$, $c = 5$. (b) Un triangolo con un angolo ottuso in $B$, con $a = 3$, $b = 1$, $c = 5$; i punti $H$ e $O$ sono esterni al triangolo.
:::

::: theorem thm:cop-orthocentre (L'ortocentro con le coordinate)
Con la collocazione qui sopra, le tre altezze del triangolo $ABC$ si incontrano nel punto
$$ H = \left( 0,\ -\frac{bc}{a} \right) . $$
:::

::: proof
L'altezza da $A$ è la retta per $A$ perpendicolare a $BC$. La retta $BC$ è l'asse $x$, quindi questa altezza è l'asse $y$, la retta $x = 0$.

L'altezza da $B$ è la retta per $B$ perpendicolare ad $AC$. Se $c \ne 0$, la retta $AC$ ha coefficiente angolare $\frac{0 - a}{c - 0} = -\frac{a}{c}$, e per il @thm:cop-perpendicular l'altezza ha coefficiente angolare $\frac{c}{a}$. La sua equazione è
$$ y = \frac{c}{a}\,(x - b) . $$
Se $c = 0$, la retta $AC$ è l'asse $y$, e l'altezza da $B$ è l'asse $x$, cioè la retta $y = 0$. Questa è la stessa equazione con $c = 0$. Quindi in tutti i casi l'altezza da $B$ incontra la retta $x = 0$ in $y = -\frac{bc}{a}$.

Nello stesso modo, scambiando $b$ e $c$, l'altezza da $C$ è la retta $y = \frac{b}{a}(x - c)$, che incontra $x = 0$ in $y = -\frac{cb}{a}$. Questo è lo stesso punto. Quindi tutte e tre le altezze passano per $H = \left( 0, -\frac{bc}{a} \right)$.
:::

::: theorem thm:cop-circumcentre (Il circocentro con le coordinate)
Con la collocazione qui sopra, il punto equidistante da $A$, $B$ e $C$ è
$$ O = \left( \frac{b + c}{2},\ \frac{a^2 + bc}{2a} \right) . $$
:::

::: proof
Sia $O = (p, q)$ un punto con $OB = OC$. Per l'@eq:cop-distance, $(p - b)^2 + q^2 = (p - c)^2 + q^2$, quindi $-2bp + b^2 = -2cp + c^2$, cioè $2(c - b)\,p = c^2 - b^2$. Poiché $b \ne c$, $p = \frac{b + c}{2}$.

Ora aggiungi la condizione $OA = OB$:
$$ p^2 + (q - a)^2 = (p - b)^2 + q^2 , $$
quindi $-2aq + a^2 = -2bp + b^2 = -b(b + c) + b^2 = -bc$. Poiché $a \ne 0$, si ha $q = \frac{a^2 + bc}{2a}$. Quindi esiste esattamente un punto equidistante da $A$, $B$ e $C$, ed è $O$.
:::

::: theorem thm:cop-euler-line (La retta di Eulero con le coordinate)
Siano $O$, $G$ e $H$ il circocentro, il baricentro e l'ortocentro di un triangolo. Se $H \ne O$, allora $G$ è compreso tra $H$ e $O$ su una retta, e $GH = 2\,OG$. Se $H = O$, allora $G = H = O$.
:::

::: proof
Usa la collocazione qui sopra. Per l'@eq:cop-centroid, $G = \left( \frac{b + c}{3}, \frac{a}{3} \right)$. Per il @thm:cop-orthocentre e il @thm:cop-circumcentre,
$$ x_H + 2\,x_O = 0 + (b + c) , \qquad y_H + 2\,y_O = -\frac{bc}{a} + \frac{a^2 + bc}{a} = a . $$
Quindi
$$ x_G = \frac{x_H + 2\,x_O}{3} , \qquad y_G = \frac{y_H + 2\,y_O}{3} . $$
Se $H \ne O$, allora $G$ è il punto che divide il segmento $HO$ nel rapporto $2 : 1$ a partire da $H$ (@eq:cop-section con $m = 2$ e $n = 1$). Per la @prop:cop-section, $G$ è compreso tra $H$ e $O$ con $HG = \frac23 HO$ e $GO = \frac13 HO$, quindi $GH = 2\,OG$. Se $H = O$, le formule danno $G = H$.
:::

Questo è di nuovo il @thm:ctr-euler-line. La dimostrazione nel Capitolo 9 usava una coppia di triangoli simili, e aveva bisogno di un ragionamento a parte quando $O$ sta su una mediana. La dimostrazione qui sopra non ha casi: le stesse formule valgono per triangoli acutangoli, rettangoli e ottusangoli.

::: remark rem:cop-equilateral (Quando i tre centri coincidono)
Quando è $H = O$? Abbiamo bisogno di $\frac{b + c}{2} = 0$, quindi $c = -b$, e allora $\frac{b^2}{a} = \frac{a^2 - b^2}{2a}$, quindi $a^2 = 3b^2$. Allora $AB^2 = AC^2 = a^2 + b^2 = 4b^2$ e $BC^2 = 4b^2$, quindi il triangolo è equilatero. Quindi $H = O$ solo per un triangolo equilatero, come diceva il Capitolo 9.
:::

Il triangolo della pagina iniziale, $A = (0, 6)$, $B = (-2, 0)$, $C = (3, 0)$ ha $a = 6$, $b = -2$ e $c = 3$. Le formule danno $H = (0, 1)$, $O = \left( \frac12, \frac{36 - 6}{12} \right) = \left( \frac12, \frac52 \right)$ e $G = \left( \frac13, 2 \right)$, come avevamo trovato a mano.

::: check chk:cop-centres
1. Trova il baricentro del triangolo con vertici $(-2, 1)$, $(4, -3)$ e $(1, 8)$.
2. Con la collocazione di questa sezione, prendi $a = 2$, $b = -1$ e $c = 4$. Trova $H$, $O$ e $G$, e verifica che $G = \frac13 (H + 2O)$ coordinata per coordinata.
3. Nella dimostrazione del @thm:cop-orthocentre, perché l'altezza da $A$ non ha bisogno di alcun coefficiente angolare?
:::
