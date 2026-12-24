---
title: Triangoli sulla stessa base
source: content/S16-euclidean-geometry/10-area-of-polygons/03-ara-same-base.md
source_hash: "7af8ef8d"
translator: agent
reviewed_by: ""
---

Fai scorrere il vertice superiore di un triangolo lungo una retta parallela alla sua base. La figura cambia e il triangolo può diventare molto inclinato, ma la sua area resta la stessa. Euclide lo dimostrò come Proposizione 37 del Libro I, e il suo inverso come Proposizione 39 [@joyce1996c]. Entrambi seguono rapidamente dal @thm:ara-triangle.

::: theorem thm:ara-same-base (Triangoli sulla stessa base tra parallele)
Sia $AB$ un segmento e $m$ una retta parallela alla retta $AB$. Tutti i triangoli $ABP$ con $P$ su $m$ hanno la stessa area.
:::

::: proof
Per il @cor:pgm-parallel-segments, ogni punto di $m$ ha la stessa distanza $h$ dalla retta $AB$. Quindi ogni triangolo $ABP$ con $P$ su $m$ ha la base $AB$ e l'altezza $h$, e l'area $\tfrac12 \cdot AB \cdot h$ per il @thm:ara-triangle (@fig:ara-same-base (a)).
:::

::: figure fig:ara-same-base {fig=s16-ara-same-base width=0.9}
(a) I triangoli $ABP$, $ABQ$ e $ABR$ hanno i vertici superiori su una retta $m$ parallela ad $AB$, quindi hanno la stessa area. (b) La retta per $C$ parallela a $BD$ incontra la retta $AB$ in $E$. Il triangolo $AED$ ha la stessa area del quadrilatero $ABCD$.
:::

Lo stesso ragionamento vale per triangoli con basi uguali su una stessa retta, perché nella formula compare solo la lunghezza della base. Per i parallelogrammi, il @thm:ara-parallelogram dà la Proposizione 35 di Euclide: i parallelogrammi sulla stessa base e tra le stesse parallele hanno aree uguali.

::: theorem thm:ara-same-base-converse (Aree uguali sulla stessa base)
Siano $P$ e $Q$ due punti dalla stessa parte della retta $AB$. Se $\operatorname{area}(ABP) = \operatorname{area}(ABQ)$, allora $PQ \parallel AB$ oppure $P = Q$.
:::

::: proof
Siano $h$ e $k$ le altezze dei triangoli rispetto alla base $AB$. Le aree uguali danno $\tfrac12 \cdot AB \cdot h = \tfrac12 \cdot AB \cdot k$, quindi $h = k$. Sia $m$ la retta per $P$ parallela ad $AB$ (@cor:pll-parallel-exists). Sia $F$ il piede della perpendicolare da $Q$ alla retta $AB$. La retta $QF$ è perpendicolare ad $AB$, quindi non è parallela a $m$, e incontra $m$ in un punto $Q'$. Il punto $Q'$ ha distanza $h$ da $AB$ e si trova dalla stessa parte di $AB$ in cui sta $P$, perché $m$ non incontra la retta $AB$. Ora $Q$ e $Q'$ sono entrambi sulla semiretta da $F$ verso quella parte, entrambi alla distanza $h$ da $F$. Per l'Assioma 2 sono lo stesso punto. Quindi $Q$ appartiene a $m$, e $PQ \parallel AB$ a meno che non sia $P = Q$.
:::

I due punti devono trovarsi dalla stessa parte della retta $AB$. Se $P$ e $Q$ stanno da parti opposte alla stessa distanza, i triangoli hanno comunque aree uguali, ma $PQ$ attraversa la retta $AB$. L'@exr:ara-opposite-sides mostra che in tal caso la retta $AB$ divide a metà il segmento $PQ$.

::: example ex:ara-quad-to-triangle (Un quadrilatero trasformato in triangolo)
Sia $ABCD$ un quadrilatero convesso, come nella @fig:ara-same-base (b). Traccia la retta per $C$ parallela alla diagonale $BD$ e falla incontrare la retta $AB$ in $E$. I triangoli $BCD$ e $BED$ hanno la stessa base $BD$, e i loro vertici superiori $C$ ed $E$ stanno su una parallela a $BD$. Per il @thm:ara-same-base hanno la stessa area. Ora $ABCD$ è formato dai triangoli $ABD$ e $BCD$, e il triangolo $AED$ è formato dai triangoli $ABD$ e $BED$. Quindi
$$ \operatorname{area}(AED) = \operatorname{area}(ABD) + \operatorname{area}(BED) = \operatorname{area}(ABD) + \operatorname{area}(BCD) = \operatorname{area}(ABCD) . $$
Lo stesso passo trasforma un poligono con $n$ lati in uno con $n - 1$ lati e la stessa area. Ripetendolo, ogni poligono convesso diventa un triangolo con la stessa area, usando solo riga e squadretta (@exr:ara-pentagon).
:::

::: check chk:ara-same-base
1. Nel parallelogramma $ABCD$, sia $P$ un punto qualsiasi del lato $DC$. Perché l'area del triangolo $ABP$ è la metà dell'area del parallelogramma?
2. I triangoli $ABP$ e $ABQ$ hanno entrambi area 12 cm², e $P$ e $Q$ stanno dalla stessa parte di $AB$. Che cosa puoi dire della retta $PQ$?
3. Nell'@ex:ara-quad-to-triangle, quale parte dell'Assioma 7 dà l'equazione $\operatorname{area}(ABCD) = \operatorname{area}(ABD) + \operatorname{area}(BCD)$?
:::
