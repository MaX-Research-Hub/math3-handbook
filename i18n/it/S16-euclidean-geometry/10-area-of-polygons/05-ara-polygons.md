---
title: L'area di un qualsiasi poligono
source: content/S16-euclidean-geometry/10-area-of-polygons/05-ara-polygons.md
source_hash: "6ee15a0d"
translator: agent
reviewed_by: ""
---

Ogni poligono può essere suddiviso in triangoli, e la sua area è la somma delle aree dei triangoli. Per un poligono convesso la suddivisione è facile. Per un poligono con rientri serve un ragionamento.

## Poligoni convessi

::: proposition prop:ara-convex (L'area di un poligono convesso)
Sia $A_1 A_2 \dots A_n$ un poligono convesso. Le diagonali da $A_1$ lo suddividono nei triangoli $A_1 A_2 A_3$, $A_1 A_3 A_4$, $\dots$, $A_1 A_{n-1} A_n$, che non si sovrappongono (@fig:ara-polygon (a)), e la sua area è la somma delle loro aree.
:::

::: proof
La @sec:pll-polygons ha mostrato che ogni vertice $A_k$ con $3 \le k \le n - 1$ sta all'interno dell'angolo $\angle A_2 A_1 A_n$, e che le semirette $A_1 A_3, \dots, A_1 A_{n-1}$ si susseguono in ordine. Quindi i triangoli stanno negli angoli tra semirette consecutive, che non hanno punto interno in comune, e riempiono il poligono. L'Assioma 7 (c) somma le loro aree.
:::

::: figure fig:ara-polygon {fig=s16-ara-polygon width=0.8}
(a) Le diagonali da un vertice suddividono un esagono convesso in 4 triangoli. (b) Un poligono con rientri, suddiviso in triangoli da diagonali che stanno al suo interno.
:::

C'è un secondo modo. Se si unisce un punto $O$ interno al poligono convesso a tutti i vertici, il poligono viene suddiviso in $n$ triangoli $O A_1 A_2$, $O A_2 A_3$, $\dots$, $O A_n A_1$, uno per ogni lato. Questa suddivisione dà una formula breve quando $O$ è equidistante da tutti i lati.

::: proposition prop:ara-inradius (Un punto equidistante da tutti i lati)
Se un punto $O$ interno a un poligono convesso ha la stessa distanza $r$ dalle rette di tutti i suoi lati, e il poligono ha perimetro $p$, allora la sua area è $\tfrac12 p r$.
:::

::: proof
Ogni triangolo $O A_k A_{k+1}$ ha per base $A_k A_{k+1}$ e per altezza $r$. Somma le aree $\tfrac12 \cdot A_k A_{k+1} \cdot r$ su tutti i lati. La somma delle basi è $p$.
:::

Il Capitolo 9 mostra che ogni triangolo ha un tale punto, il suo incentro (@thm:ctr-incentre), e per un triangolo la formula è $\operatorname{area}(ABC) = rs$ con il semiperimetro $s$ (@sec:ctr-incentre). Anche ogni poligono regolare ne ha uno, il suo centro. Per un quadrato di lato $a$, il centro ha $r = \tfrac12 a$, e la formula dà $\tfrac12 \cdot 4a \cdot \tfrac12 a = a^2$.

## Poligoni con rientri

::: remark rem:ara-diagonal (Ogni poligono può essere scomposto in triangoli)
Ecco uno schizzo della dimostrazione che ogni poligono i cui lati non si intersecano può essere scomposto in triangoli mediante diagonali che stanno all'interno. È sufficiente trovare una tale diagonale, perché una diagonale interna al poligono lo taglia in due poligoni con meno vertici, e si può ripetere il procedimento. Prendi un vertice $V$ in cui l'angolo interno è minore di $180^\circ$; in un disegno va bene il vertice più in basso. Siano $U$ e $W$ i suoi vicini. Se nessun altro vertice si trova nel triangolo $UVW$, allora $UW$ è una diagonale interna al poligono. Se invece ce ne sono, prendi quello più lontano dalla retta $UW$, diciamo $X$. Allora $VX$ è una diagonale interna al poligono. Un poligono con $n$ vertici viene così suddiviso in $n - 2$ triangoli, come nella @fig:ara-polygon (b). Nel 1975 Gary Meisters diede una dimostrazione affine: ogni poligono di questo tipo con almeno quattro vertici ha un «orecchio», cioè un vertice i cui due vicini possono essere uniti da una diagonale interna al poligono [@meisters1975].
:::

Quindi ogni poligono ha un'area, e possiamo calcolarla a partire da qualsiasi suddivisione in triangoli. In pratica un altro trucco è spesso più veloce: inscrivere il poligono in un rettangolo e togliere i pezzi esterni ad esso.

::: example ex:ara-coordinates (Un poligono su una griglia)
Il pentagono con vertici $(1, 0)$, $(5, 1)$, $(6, 4)$, $(3, 6)$ e $(0, 3)$, in centimetri, è contenuto nel quadrato con angoli $(0, 0)$ e $(6, 6)$, di area 36 (@fig:ara-coordinates). La parte del quadrato esterna al pentagono si divide in sei pezzi lungo le linee della griglia. Nell'angolo $(0, 0)$ c'è un triangolo rettangolo con cateti $1$ e $3$. Accanto al vertice $(5, 1)$ ci sono triangoli rettangoli con cateti $4$ e $1$ e con cateti $1$ e $3$, e il quadrato unità tra loro. In $(6, 6)$ c'è un triangolo rettangolo con cateti $2$ e $3$, e in $(0, 6)$ uno con cateti $3$ e $3$. Le loro aree danno $1.5 + 2 + 1.5 + 1 + 3 + 4.5 = 13.5$. Per la @prop:ara-parts il pentagono ha area $36 - 13.5 = 22.5$ cm².
:::

::: figure fig:ara-coordinates {fig=s16-ara-coordinates width=0.42}
Il pentagono nel quadrato di lato 6. I sei pezzi colorati all'esterno del pentagono hanno area 13.5, quindi il pentagono ha area $36 - 13.5 = 22.5$.
:::

::: remark rem:ara-safe (L'Assioma 7 è sicuro?)
La @sec:ara-axioms si chiedeva se due smacchiamenti di una regione potessero dare due somme diverse. Se fosse stato così, nessuna funzione area sarebbe esistita e l'Assioma 7 sarebbe entrato in contraddizione con gli Assiomi da 1 a 6. Invece no. David Hilbert dimostrò nei suoi *Fundamentals of Geometry* che la somma di $\tfrac12 \cdot \text{base} \cdot \text{height}$ sui triangoli di uno smacchamento è la stessa per ogni smacchamento di un poligono in triangoli [@hilbert1902]. Con le coordinate esiste una formula che dà l'area direttamente dai vertici, e l'@exr:ara-shoelace la dimostra per un triangolo. Possiamo quindi fidarci dell'assioma: descrive un numero che esiste.
:::

::: check chk:ara-polygons
1. In quanti triangoli le diagonali da un vertice suddividono un ottono convesso?
2. Un poligono convesso ha perimetro 30 cm, e un punto interno ha distanza 4 cm da ogni lato. Qual è la sua area?
3. Trova l'area del quadrilatero con vertici $(0, 0)$, $(4, 0)$, $(4, 3)$ e $(1, 4)$.
:::
