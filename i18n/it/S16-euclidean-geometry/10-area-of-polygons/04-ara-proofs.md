---
title: Dimostrazioni con le aree
source: content/S16-euclidean-geometry/10-area-of-polygons/04-ara-proofs.md
source_hash: "45a33908"
translator: agent
reviewed_by: ""
---

L'area è uno strumento per le dimostrazioni, anche per teoremi che non menzionano l'area. L'idea del @cor:ara-heights è tipica: calcolare un'area in due modi e confrontare. Questa sezione dà altri esempi.

## Mediane e altezze in comune

::: proposition prop:ara-median (Una mediana dimezza l'area)
Sia $M$ il punto medio del lato $BC$ del triangolo $ABC$. Allora la mediana $AM$ divide il triangolo in due triangoli di area uguale.
:::

::: proof
I triangoli $ABM$ e $AMC$ hanno le basi $BM$ e $MC$ sulla retta $BC$ e lo stesso vertice $A$. Quindi hanno la stessa altezza $h$, cioè la distanza da $A$ alla retta $BC$. Poiché $BM = MC$, il @thm:ara-triangle dà $\operatorname{area}(ABM) = \tfrac12 \cdot BM \cdot h = \tfrac12 \cdot MC \cdot h = \operatorname{area}(AMC)$.
:::

Le due metà non sono in generale congruenti, come mostra la @fig:ara-median (a). Aree uguali non richiedono congruenza. Allo stesso modo le tre mediane dividono un triangolo in sei triangoli di area uguale (@exr:ctr-six-triangles).

::: figure fig:ara-median {fig=s16-ara-median width=0.95}
(a) La mediana $AM$ divide il triangolo in due metà di area uguale, che non sono congruenti. (b) I triangoli $ADE$ e $ABC$ hanno in comune l'angolo in $A$. (c) Un punto $P$ interno a un triangolo equilatero e le sue distanze dai tre lati.
:::

La dimostrazione della @prop:ara-median è un caso del @lem:smr-same-height del Capitolo 6: triangoli con un vertice in comune e le basi su una retta hanno aree nel rapporto delle loro basi. Quel lemma usava la formula dell'area del triangolo, che ora si fonda sull'Assioma 7. Due passi con essa danno una regola per i triangoli con un angolo in comune.

::: proposition prop:ara-common-angle (Triangoli con un angolo in comune)
Sia $D$ un punto della semiretta $AB$ e $E$ un punto della semiretta $AC$, diversi da $A$. Allora
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABC)} = \frac{AD \cdot AE}{AB \cdot AC} . $$
:::

::: proof
Guarda la @fig:ara-median (b). I triangoli $ADE$ e $ABE$ hanno il vertice $E$ in comune e le loro basi $AD$ e $AB$ sulla retta $AB$. I triangoli $ABE$ e $ABC$ hanno il vertice $B$ in comune e le loro basi $AE$ e $AC$ sulla retta $AC$. Per il @lem:smr-same-height,
$$ \frac{\operatorname{area}(ADE)}{\operatorname{area}(ABE)} = \frac{AD}{AB} , \qquad \frac{\operatorname{area}(ABE)}{\operatorname{area}(ABC)} = \frac{AE}{AC} . $$
Moltiplica le due equazioni. L'area di $ABE$ si semplifica.
:::

::: example ex:ara-parallelogram-four (Quattro triangoli uguali)
Le diagonali di un parallelogramma $ABCD$ si incontrano in $O$, punto medio di ciascuna (@thm:pgm-properties). Nel triangolo $ABC$, il segmento $BO$ è una mediana, quindi $\operatorname{area}(ABO) = \operatorname{area}(CBO)$. Allo stesso modo le mediane $CO$ del triangolo $BCD$ e $DO$ del triangolo $CDA$ danno $\operatorname{area}(BCO) = \operatorname{area}(DCO)$ e $\operatorname{area}(CDO) = \operatorname{area}(ADO)$. Quindi le diagonali dividono il parallelogramma in quattro triangoli di area uguale, ciascuno pari a un quarto del totale.
:::

## Una somma di distanze

::: proposition prop:ara-viviani (Teorema di Viviani)
Per ogni punto $P$ interno a un triangolo equilatero, la somma delle distanze da $P$ ai tre lati è uguale all'altezza del triangolo.
:::

::: proof
Sia il triangolo $ABC$ di lato $s$ e di altezza $h$, e siano $x$, $y$ e $z$ le distanze da $P$ alle rette $BC$, $CA$ e $AB$ (@fig:ara-median (c)). I segmenti $PA$, $PB$ e $PC$ dividono il triangolo nei triangoli $PBC$, $PCA$ e $PAB$, che non si sovrappongono. Ciascuno ha un lato di $ABC$ come base, di lunghezza $s$. Per l'Assioma 7 (c) e il @thm:ara-triangle,
$$ \tfrac12 sh = \operatorname{area}(ABC) = \tfrac12 sx + \tfrac12 sy + \tfrac12 sz = \tfrac12 s (x + y + z) . $$
Dividi per $\tfrac12 s$.
:::

Vincenzo Viviani fu allievo di Galileo. La dimostrazione dice più di quanto affermi il teorema. Se il triangolo non è equilatero ma il punto è interno, lo stesso calcolo dà $a x + b y + c z = 2 \operatorname{area}(ABC)$, con i lati $a$, $b$, $c$.

## Triangoli simili ancora

Dopo la @sec:ara-formulas, i risultati dei Capitoli 6 e 7 tornano a essere usati. Con essi, le aree danno delle lunghezze.

::: example ex:ara-half-area (Un taglio che dimezza un triangolo)
Una retta parallela al lato $BC$ del triangolo $ABC$ incontra $AB$ in $D$ e $AC$ in $E$. Dove deve trovarsi $D$ perché il triangolo $ADE$ abbia la metà dell'area di $ABC$? I triangoli $ADE$ e $ABC$ sono simili per il @lem:smr-parallel-similar, con rapporto $k = AD / AB$. Per il @thm:smr-area-ratio, il rapporto tra le aree è $k^2$. Quindi $k^2 = \tfrac12$, e $AD = AB / \sqrt2 \approx 0.707 \cdot AB$. Non nel punto medio: la linea dei punti medi taglia via solo un quarto dell'area. La @prop:ara-common-angle dà la stessa risposta con $AE / AC = AD / AB = k$.
:::

::: remark rem:ara-pythagoras (Pitagora con le aree, ancora una volta)
Metti quattro copie di un triangolo rettangolo con cateti $a$ e $b$ e ipotenusa $c$ in un quadrato di lato $a + b$, come nella @fig:pyt-garfield (b). I due angoli acuti del triangolo hanno somma $90^\circ$ (@thm:pll-angle-sum), quindi le quattro ipotenuse formano un quadrilatero con quattro angoli retti e quattro lati $c$: un quadrato. L'Assioma 7 (c) e (d) e il @thm:ara-triangle danno $(a + b)^2 = 4 \cdot \tfrac12 ab + c^2$, e quindi $a^2 + b^2 = c^2$. In S12 questa dimostrazione si basava su fatti sulle aree tratti dalle figure. Ora ogni passo si fonda sugli assiomi, e la dimostrazione di Euclide del @thm:pyt-euclid si fonda su di essi nello stesso modo.
:::

::: check chk:ara-proofs
1. Un triangolo ha area 30 cm². Quali sono le aree dei due triangoli che una mediana taglia via?
2. Nel triangolo $ABC$, il punto $D$ sta su $AB$ con $AD = \tfrac13 AB$, ed $E$ è il punto medio di $AC$. Quale frazione di $\operatorname{area}(ABC)$ è $\operatorname{area}(ADE)$?
3. Un triangolo equilatero ha altezza 9 cm. Un punto interno ha distanze 2 cm e 3 cm da due lati. Quanto dista dal terzo lato?
:::
