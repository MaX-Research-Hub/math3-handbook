---
title: Riconoscere le figure dalle lunghezze
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/04-dist-shapes.md
source_hash: "338a27e1"
translator: agent
reviewed_by: ""
---

Con la formula della distanza puoi trovare ogni lato di una figura dalle coordinate dei suoi vertici. Poi i teoremi dei capitoli precedenti ti dicono che figura è. Spesso non hai bisogno delle radici: i quadrati delle lunghezze bastano.

## Un angolo retto senza goniometro

Per l'inverso del teorema di Pitagora (@thm:pyth-converse), un triangolo con $AB^2 + BC^2 = AC^2$ ha un angolo retto in $B$. I quadrati dei lati si ottengono subito dalla formula della distanza, senza radici.

::: example ex:dist-right-test (C'è un angolo retto?)
Dimostra che il triangolo con vertici $A(-1, 0)$, $B(3, 2)$ e $C(1, 6)$ ha un angolo retto ed è isoscele. Calcola la sua area.

Soluzione. Calcola i quadrati dei tre lati.
$$
AB^2 = 4^2 + 2^2 = 20, \qquad BC^2 = (-2)^2 + 4^2 = 20, \qquad AC^2 = 2^2 + 6^2 = 40 .
$$
Poiché $20 + 20 = 40$, l'angolo opposto ad $AC$ è retto per il @thm:pyth-converse. Questo è l'angolo in $B$. Poiché $AB^2 = BC^2$, i lati $AB$ e $BC$ sono uguali per il @thm:sqr-one-root, quindi il triangolo è isoscele. I cateti $AB$ e $BC$ sono perpendicolari, quindi l'area è $\frac{1}{2} \cdot AB \cdot BC = \frac{1}{2} \cdot 20 = 10$. La @fig:dist-right-test mostra il triangolo.
:::

::: figure fig:dist-right-test {fig=s12-dist-right-test width=0.4}
Il triangolo $A(-1, 0)$, $B(3, 2)$, $C(1, 6)$. I quadrati dei lati sono 20, 20 e 40, quindi l'angolo in $B$ è retto e $AB = BC$.
:::

Nell'esempio, il prodotto $AB \cdot BC$ era $\sqrt{20} \cdot \sqrt{20} = 20$. Puoi verificare l'area con un rettangolo attorno al triangolo. Il rettangolo da $(-1, 0)$ a $(3, 6)$ ha area 24, e i tre triangoli rettangoli esterni ad $ABC$ hanno area 4, 4 e 6. Quindi l'area di $ABC$ è $24 - 14 = 10$.

## Punti a distanze uguali

Per il @thm:cng-equidistant del Capitolo 5, i punti a distanza uguale da $A$ e $B$ sono i punti dell'asse del segmento $AB$. Con le coordinate puoi trovare questi punti con un'equazione.

::: example ex:dist-equal (Un punto sull'asse)
Trova il punto $P$ sull'asse $x$ a distanza uguale da $A(1, 3)$ e $B(5, 1)$.

Soluzione. Scrivi $P(x, 0)$. La condizione $PA = PB$ equivale a $PA^2 = PB^2$, perché entrambe le lunghezze sono positive. Quindi
$$
(x - 1)^2 + 3^2 = (x - 5)^2 + 1^2 .
$$
Sviluppa: $x^2 - 2x + 1 + 9 = x^2 - 10x + 25 + 1$. I termini $x^2$ si semplificano nei due membri, e $8x = 16$. Quindi $x = 2$ e $P = (2, 0)$. Verifica: $PA^2 = 1 + 9 = 10$ e $PB^2 = 9 + 1 = 10$.
:::

I quadrati $x^2$ si semplificano sempre in un'equazione di questo tipo. Ecco perché i punti a distanza uguale da due punti formano una retta.

## Il quarto vertice di un parallelogramma

In un parallelogramma, le diagonali si dimezzano a vicenda (@thm:cng-parallelogram). Quindi le due diagonali hanno lo stesso punto medio. Con la formula del punto medio, questo fatto dà il quarto vertice.

::: example ex:dist-parallelogram (Il quarto vertice)
I punti $A(-2, -1)$, $B(3, 0)$ e $D(0, 3)$ sono tre vertici di un parallelogramma $ABCD$. Trova il vertice $C$.

Soluzione. La diagonale $BD$ ha punto medio $M\left(\frac{3 + 0}{2}, \frac{0 + 3}{2}\right) = M(1.5, 1.5)$. La diagonale $AC$ deve avere lo stesso punto medio. Quindi $C$ è l'altro estremo del segmento da $A$ per $M$, come nell'@ex:dist-other-end e nella @fig:dist-parallelogram:
$$
C = (2 \cdot 1.5 - (-2), \ 2 \cdot 1.5 - (-1)) = (5, 4) .
$$
Verifica la risposta. Da $A$ a $B$ ti sposti di 5 a destra e di 1 in alto. Anche da $D$ a $C$ ti sposti di 5 a destra e di 1 in alto. Quindi $DC$ è una traslazione di $AB$, e i due lati sono uguali e paralleli. Per la @prop:cng-para-test, $ABCD$ è un parallelogramma. Tornano anche le lunghezze: $AB^2 = DC^2 = 26$ e $AD^2 = BC^2 = 4 + 16 = 20$.
:::

::: figure fig:dist-parallelogram {fig=s12-dist-parallelogram width=0.5}
Il parallelogramma con vertici $A(-2, -1)$, $B(3, 0)$, $C(5, 4)$ e $D(0, 3)$. Le diagonali $AC$ e $BD$ hanno lo stesso punto medio $M(1.5, 1.5)$.
:::

L'ordine delle lettere conta. Se i tre vertici sono $A$, $B$ e $C$ con $B$ in mezzo, il vertice mancante è opposto a $B$, e usi il punto medio di $AC$.

::: check chk:dist-shapes
1. Il triangolo con vertici $(0, 0)$, $(4, 1)$ e $(3, 5)$ ha un angolo retto? Usa i quadrati dei lati.
2. Dimostra che il triangolo con vertici $(1, 1)$, $(7, 1)$ e $(4, 5)$ è isoscele.
3. I punti $P(1, 1)$, $Q(4, 2)$ e $S(2, 5)$ sono tre vertici di un parallelogramma $PQRS$. Trova $R$.
:::
