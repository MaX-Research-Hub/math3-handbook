---
title: Rapporti tra lunghezze e tra aree
source: content/S16-euclidean-geometry/06-similar-triangles/06-smr-area.md
source_hash: "7fa376c7"
translator: agent
reviewed_by: ""
---

Una foto ingrandita al doppio della larghezza e al doppio dell'altezza richiede quattro volte più carta. Questa sezione dimostra la stessa regola per i triangoli simili: le lunghezze variano secondo il rapporto $k$ e le aree secondo $k^2$.

## Altezze e perimetri

I lati di triangoli simili stanno in rapporto $k$. Altre lunghezze che appartengono ai triangoli cambiano come i lati.

::: proposition prop:smr-lengths (Lunghezze corrispondenti)
Se $\triangle ABC \sim \triangle DEF$ con rapporto $k$ di $DEF$ rispetto ad $ABC$, allora:

(a) l'altezza di $DEF$ da $D$ è $k$ volte l'altezza di $ABC$ da $A$;

(b) il perimetro di $DEF$ è $k$ volte il perimetro di $ABC$.
:::

::: proof
(a) Sia $H$ il piede dell'altezza da $A$ sulla retta $BC$, e $H'$ il piede dell'altezza da $D$ sulla retta $EF$. Se $H = B$, l'angolo $B$ è retto, lo è anche l'angolo $E$, e $H' = E$; allora le altezze sono $AB$ e $DE$, e $DE = k \cdot AB$. Altrimenti i triangoli $ABH$ e $DEH'$ hanno angoli retti in $H$ e $H'$. I loro angoli in $B$ e $E$ sono uguali. Sono gli angoli $B$ ed $E$ dei triangoli quando $H$ e $H'$ stanno sulle semirette $BC$ ed $EF$. Sono i supplementari di questi angoli quando gli angoli $B$ ed $E$ sono ottusi. Per il @thm:smr-aa, $\triangle ABH \sim \triangle DEH'$, quindi $DH' / AH = DE / AB = k$.

(b) Il perimetro di $DEF$ è $DE + EF + FD = k \cdot AB + k \cdot BC + k \cdot CA = k (AB + BC + CA)$.
:::

Lo stesso vale per le mediane e le bisettrici (@exr:smr-medians): ogni lunghezza legata al triangolo viene moltiplicata per $k$.

## Aree

::: theorem thm:smr-area-ratio (Le aree di triangoli simili)
Se $\triangle ABC \sim \triangle DEF$ con rapporto $k$ di $DEF$ rispetto ad $ABC$, allora
$$ \frac{\operatorname{area}(DEF)}{\operatorname{area}(ABC)} = k^2 . $$
:::

::: proof
Sia $h$ l'altezza di $ABC$ da $A$. Per la @prop:smr-lengths, l'altezza di $DEF$ da $D$ è $kh$, e $EF = k \cdot BC$. Con la formula dell'area,
$$ \operatorname{area}(DEF) = \tfrac{1}{2} \cdot EF \cdot kh = \tfrac{1}{2} \cdot k \cdot BC \cdot kh = k^2 \cdot \tfrac{1}{2} \cdot BC \cdot h = k^2 \operatorname{area}(ABC) . $$
:::

La @fig:smr-area (a) mostra il caso $k = 2$ senza formula. Le tre corde dei punti medi di un triangolo sono lunghe la metà dei lati a cui sono parallele (teorema della corda dei punti medi, @thm:pgm-midpoint). Dividono il triangolo in 4 triangoli, ciascuno con lati lunghi la metà di quelli del triangolo intero. Questi 4 triangoli sono congruenti per il criterio LLL, quindi il triangolo intero ha area 4 volte quella di ciascuno.

::: figure fig:smr-area {fig=s16-smr-area width=0.75}
(a) Le corde dei punti medi dividono un triangolo in 4 triangoli, ciascuno simile all'intero con rapporto $\tfrac{1}{2}$. (b) Due triangoli simili: base e altezza vengono moltiplicate per $k$.
:::

::: example ex:smr-map
Su una mappa in scala $1 : 50\,000$, un campo triangolare è disegnato con un'area di $2\ \text{cm}^2$. Il rapporto tra campo reale e disegno è $k = 50\,000$, quindi l'area reale è $50\,000^2 \cdot 2\ \text{cm}^2 = 5 \cdot 10^9\ \text{cm}^2$. Un metro quadrato è $10^4\ \text{cm}^2$, quindi questa è $500\,000\ \text{m}^2$, cioè 50 ettari. Un modo più rapido: 1 cm sulla mappa corrisponde a 500 m, quindi $1\ \text{cm}^2$ sulla mappa è $500 \cdot 500 = 250\,000\ \text{m}^2$, e $2\ \text{cm}^2$ è $500\,000\ \text{m}^2$.
:::

::: example ex:smr-half-area
Una retta parallela a $BC$ taglia il triangolo $ABC$ in un triangolo $ADE$ e in un trapezio di uguale area. Dove si trova $D$? Il triangolo $ADE$ è simile ad $ABC$ (@lem:smr-parallel-similar) e ha la metà della sua area, quindi $k^2 = \tfrac{1}{2}$ e $k = AD / AB = 1/\sqrt{2} \approx 0.707$. Se $AB = 10$ cm, allora $AD \approx 7.07$ cm. Qui il rapporto $AD : AB$ non è una frazione, il caso dell'@rem:smr-not-fractions, e il teorema di Talete si applica comunque.
:::

::: pitfall pit:smr-area-not-k (Le aree non si moltiplicano per k)
Un triangolo con lati doppi non ha area doppia. Raddoppiano sia la base sia l'altezza, quindi l'area diventa $2 \cdot 2 = 4$ volte più grande. Nella direzione opposta, un triangolo con area doppia ha lati $\sqrt{2} \approx 1.41$ volte più lunghi, non doppi.
:::

::: remark rem:smr-polygons-area (Altre figure simili)
Ogni poligono può essere suddiviso in triangoli mediante diagonali da un vertice. Se due poligoni sono simili con rapporto $k$, i triangoli corrispondenti sono simili con lo stesso rapporto $k$, quindi ogni area viene moltiplicata per $k^2$, e così la somma. Per i solidi la stessa idea dà $k^3$: un cubo con spigolo doppio è formato da $2^3 = 8$ cubi delle dimensioni originali.
:::

::: check chk:smr-area
1. Due triangoli simili hanno rapporto 3. Il più piccolo ha perimetro 12 cm e area $6\ \text{cm}^2$. Trova il perimetro e l'area del più grande.
2. Due triangoli simili hanno aree $8\ \text{cm}^2$ e $50\ \text{cm}^2$. Qual è il rapporto tra i loro lati?
3. Nella @fig:smr-intercept (a), $AD : DB = 1 : 2$. Quale frazione dell'area di $ABC$ è il triangolo $ADE$? E il trapezio $DBCE$?
4. Perché la @fig:smr-area (a) dimostra la regola solo per $k = 2$?
:::
