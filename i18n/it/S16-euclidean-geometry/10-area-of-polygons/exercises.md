---
title: Esercizi
source: content/S16-euclidean-geometry/10-area-of-polygons/exercises.md
source_hash: "22e6ca7c"
translator: agent
reviewed_by: ""
---

::: exercise exr:ara-numbers {level=1}
Trova le aree, in cm².

(a) Un parallelogramma con la base 12 cm e l'altezza 5 cm.

(b) Un triangolo con la base 9 cm e l'altezza 4 cm.

(c) Un trapezio con i lati paralleli 8 cm e 14 cm, distanti 6 cm.

(d) Un rombo con le diagonali 10 cm e 24 cm. Trova anche il suo lato e la sua altezza.
:::

::: exercise exr:ara-which-part {level=1}
Indica quale parte dell'Assioma 7, o quale teorema di questo capitolo, dà ciascun fatto.

(a) Due triangoli congruenti hanno la stessa area.

(b) Un quadrato di lato 7 cm ha area 49 cm².

(c) Una L formata da un quadrato e un rettangolo ha l'area data dalla somma delle loro aree.

(d) Un triangolo con la base 6 e l'altezza 5 ha area 15.

(e) I triangoli $ABP$ e $ABQ$ hanno aree uguali quando $PQ \parallel AB$.
:::

::: exercise exr:ara-heights {level=1}
Un triangolo ha i lati di 13 cm, 14 cm e 15 cm, e l'altezza relativa al lato di 14 cm è 12 cm. Trova la sua area e le altre due altezze.
:::

::: exercise exr:ara-grid {level=1}
Trova l'area del quadrilatero di vertici $(1, 1)$, $(7, 2)$, $(6, 6)$ e $(2, 5)$ col metodo dell'@ex:ara-coordinates. Verifica la risposta tagliando il quadrilatero lungo una diagonale.
:::

::: exercise exr:ara-perimeter {level=1}
(a) Disegna tre rettangoli di perimetro 24 cm e aree diverse. Quale rettangolo con questo perimetro ha l'area maggiore?

(b) Disegna un rettangolo di area 24 cm² e perimetro superiore a 100 cm.
:::

::: exercise exr:ara-parallelogram-point {level=2}
Sia $P$ un punto interno al parallelogramma $ABCD$. Dimostra che $\operatorname{area}(PAB) + \operatorname{area}(PCD) = \tfrac12 \operatorname{area}(ABCD)$.
:::

::: exercise exr:ara-butterfly {level=2}
Le diagonali del trapezio $ABCD$ con $AB \parallel DC$ si incontrano in $O$. Dimostra che i triangoli $AOD$ e $BOC$ hanno aree uguali.
:::

::: exercise exr:ara-varignon {level=2}
Siano $P$, $Q$, $R$, $S$ i punti medi dei lati $AB$, $BC$, $CD$, $DA$ di un quadrilatero convesso $ABCD$. Dimostra che il parallelogramma $PQRS$ (@thm:pgm-varignon) ha la metà dell'area di $ABCD$. (Suggerimento: prima mostra che il triangolo $APS$ ha un quarto dell'area di $ABD$.)
:::

::: exercise exr:ara-midpoint-triangle {level=2}
Siano $D$, $E$, $F$ i punti medi dei lati $BC$, $CA$, $AB$ del triangolo $ABC$. Dimostra con le mediane, senza usare triangoli simili, che il triangolo $DEF$ ha un quarto dell'area di $ABC$.
:::

::: exercise exr:ara-dart {level=2}
Un quadrilatero $ABCD$ con un'rientranza in $D$ ha le diagonali perpendicolari: la retta $BD$ è perpendicolare ad $AC$ e incontra il segmento $AC$. Dimostra che la sua area è comunque $\tfrac12 \cdot AC \cdot BD$.
:::

::: exercise exr:ara-divide {level=2}
(a) Un punto $D$ sul lato $BC$ del triangolo $ABC$ tale che $BD : DC = 2 : 3$. Trova il rapporto tra le aree di $ABD$ e $ADC$.

(b) Una retta parallela a $BC$ taglia il triangolo $ABC$ in un triangolo e un trapezio di aree uguali. Incontra $AB$ in $D$. Trova $AD$ quando $AB = 10$ cm.

(c) Dove deve incontrare una retta parallela a $BC$ il lato $AB$ per staccare un triangolo con un terzo dell'area?
:::

::: exercise exr:ara-pentagon {level=2}
Disegna un pentagono convesso $ABCDE$. Con la riga e la squadretta, costruisci un triangolo con la stessa area, in due passi come nell'@ex:ara-quad-to-triangle. Spiega perché ogni passo conserva l'area.
:::

::: exercise exr:ara-hexagon {level=2}
Un esagono regolare ha il lato 6 cm. Il suo centro $O$ è unito ai sei vertici, e questo taglia l'esagono in sei triangoli equilateri. Trova l'area dell'esagono e la distanza da $O$ a ciascun lato. Verifica l'area con la @prop:ara-inradius.
:::

::: exercise exr:ara-opposite-sides {level=2}
I punti $P$ e $Q$ stanno da parti opposte della retta $AB$, e $\operatorname{area}(ABP) = \operatorname{area}(ABQ)$. Dimostra che la retta $AB$ divide a metà il segmento $PQ$.
:::

::: exercise exr:ara-equal-thirds {level=3}
Un punto $P$ interno al triangolo $ABC$ è tale che $\operatorname{area}(PAB) = \operatorname{area}(PBC) = \operatorname{area}(PCA)$. Dimostra che la retta $CP$ passa per il punto medio di $AB$. Concludi che $P$ sta su tutte e tre le mediane.
:::

::: exercise exr:ara-fractions {level=3}
Usa solo le parti (a), (b) e (c) dell'Assioma 7 e la regola che il quadrato unitario ha area 1. Dimostra, come nell'@rem:ara-rectangle-axiom, che un rettangolo di lati $\tfrac23$ e $\tfrac54$ ha area $\tfrac56$.
:::

::: exercise exr:ara-heron {level=3}
Dimostra la formula di Erone: un triangolo di lati $a$, $b$, $c$ ha area
$$ \sqrt{s (s - a)(s - b)(s - c)} , \qquad s = \tfrac12 (a + b + c) . $$
Verificala per il triangolo di lati 13, 14 e 15 dell'@exr:ara-heights.
:::

::: exercise exr:ara-cut-parallelogram {level=3}
Il parallelogramma $ABCD$ ha vertici $A = (0, 0)$, $B = (2, 0)$, $C = (7, 1)$ e $D = (5, 1)$. Segui la dimostrazione del @lem:ara-shear da $ABCD$ al rettangolo di vertici $A$, $B$, $(2, 1)$ e $(0, 1)$.

(a) Elenca i lati superiori dei parallelogrammi nella catena.

(b) Nell'ultimo passo della catena, quale triangolo viene tagliato e dove va?
:::

::: exercise exr:ara-two-squares {level=3}
Due quadrati hanno i lati di 3 cm e 4 cm.

(a) Perché si possono tagliare in pezzi che formano un solo quadrato? Quanto è il suo lato?

(b) Metti i quadrati affiancati su una retta, il più grande a sinistra, in modo che formino una figura larga 7 cm. Sia $P$ il punto del bordo inferiore a 3 cm dall'estremità sinistra. Traccia da $P$ un segmento all'angolo in alto a sinistra del quadrato grande e uno all'angolo in alto a destra del quadrato piccolo. Mostra che i tre pezzi formano un quadrato di lato 5 cm.
:::

::: exercise exr:ara-shoelace {level=4}
Siano $O = (0, 0)$, $P = (x_1, y_1)$ e $Q = (x_2, y_2)$ con $0 < x_2 < x_1$ e $0 < y_1 < y_2$. Dimostra che
$$ \operatorname{area}(OPQ) = \tfrac12 (x_1 y_2 - x_2 y_1) . $$
Poi usa la formula per trovare l'area del triangolo di vertici $(2, 1)$, $(7, 3)$ e $(4, 8)$.
:::
