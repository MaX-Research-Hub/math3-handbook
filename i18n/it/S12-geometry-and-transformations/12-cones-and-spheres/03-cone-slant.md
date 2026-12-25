---
title: La superficie di un cono
source: content/S12-geometry-and-transformations/12-cones-and-spheres/03-cone-slant.md
source_hash: "978f64da"
translator: agent
reviewed_by: ""
---

Un cappello da festa, un cono di carta per i popcorn e un paralume sono fatti con un foglio piano. Quanta carta serve? In questa sezione apriamo su un piano la superficie curva di un cono retto e ne calcoliamo l'area. In questa sezione tutti i coni sono retti.

## L'apotema

::: definition def:cone-slant-height (Apotema)
L'**apotema** $l$ di un cono retto è la lunghezza di un segmento rettilineo sulla sua superficie curva, dal vertice al bordo della base.
:::

Tutti questi segmenti hanno la stessa lunghezza, perché il vertice sta esattamente sopra il centro della base e ogni punto del bordo dista $r$ dal centro. L'apotema è più lungo dell'altezza. Lo trovi con un triangolo rettangolo dentro il cono, come nella @fig:cone-slant.

::: figure fig:cone-slant {fig=s12-cone-slant width=0.75}
(a) Un cono retto con il raggio $r$, l'altezza $h$ e l'apotema $l$. (b) Il triangolo rettangolo ricavato dal cono. I suoi cateti sono $h$ e $r$, e la sua ipotenusa è $l$.
:::

L'altezza va dal vertice in giù fino al centro della base. Il raggio va dal centro a un punto del bordo. Si incontrano ad angolo retto, perché l'altezza è perpendicolare alla base. L'apotema unisce gli altri due estremi. Quindi i tre segmenti formano un triangolo rettangolo con cateti $h$ e $r$ e ipotenusa $l$.

::: proposition prop:cone-slant (L'apotema di un cono)
Un cono retto con raggio $r$ e altezza $h$ ha apotema
$$l = \sqrt{r^2 + h^2}.$$
:::

::: proof
Il triangolo rettangolo della @fig:cone-slant (b) ha cateti $r$ e $h$ e ipotenusa $l$. Per il teorema di Pitagora (@thm:pyth-theorem), $l^2 = r^2 + h^2$. L'apotema è una lunghezza, quindi è la radice quadrata positiva di $r^2 + h^2$.
:::

Per un cono con raggio 6 cm e altezza 8 cm,
$$l = \sqrt{6^2 + 8^2} = \sqrt{36 + 64} = \sqrt{100} = 10\ \text{cm}.$$

## Lo sviluppo piano di un cono

Taglia la superficie curva di un cono di carta lungo un apotema e stendila su un piano. Ottieni una parte di un cerchio di raggio $l$, un [[sector|settore]], come nella @fig:cone-net. Il centro del settore è il vertice e il suo arco è il bordo della base. Aggiungi la base, un cerchio di raggio $r$, e hai lo sviluppo piano del cono.

::: figure fig:cone-net {fig=s12-cone-net width=0.75}
Lo sviluppo piano di un cono con raggio 3 e apotema 5. La superficie curva si apre in un settore circolare di raggio 5 e angolo $216^\circ$. Il suo arco è lungo quanto il bordo della base, $2\pi \times 3$. La base è un cerchio di raggio 3.
:::

Quanto è grande il settore? Il suo arco è lungo quanto il bordo della base, $2\pi r$. L'intera circonferenza di raggio $l$ ha lunghezza $2\pi l$. Quindi l'arco è la parte
$$\frac{2\pi r}{2\pi l} = \frac{r}{l}$$
della circonferenza intera. Un arco e il suo settore sono la stessa frazione del cerchio, perché angoli uguali al centro intercettano archi uguali e settori uguali. Quindi il settore ha angolo $\frac{r}{l} \times 360^\circ$. Per la @prop:disc-sector, la sua area è la frazione $\frac{r}{l}$ dell'area $\pi l^2$ del cerchio intero.

::: theorem thm:cone-curved-area (La superficie curva di un cono)
Un cono retto con raggio $r$ e apotema $l$ ha una superficie curva di area
$$\pi r l.$$
La sua area della superficie, con la base, è
$$S = \pi r^2 + \pi r l.$$
Lo sviluppo piano della sua superficie curva è un settore di raggio $l$ e angolo $\frac{r}{l} \times 360^\circ$.
:::

::: proof
La superficie curva si apre in un settore di raggio $l$ che è la frazione $\frac{r}{l}$ del suo cerchio. Quindi la sua area è $\frac{r}{l} \times \pi l^2 = \pi r l$. La base è un cerchio di area $\pi r^2$.
:::

Per il cono della @fig:cone-net, $r = 3$ e $l = 5$. Il settore ha angolo $\frac{3}{5} \times 360^\circ = 216^\circ$. La superficie curva ha area $\pi \times 3 \times 5 = 15\pi$, e l'area della superficie è $9\pi + 15\pi = 24\pi \approx 75.4$ unità quadrate.

::: example ex:cone-roof (Il tetto di una torre)
Una torre cilindrica ha un tetto a forma di cono con raggio 6 m e altezza 8 m. Quanti metri quadrati di copertura servono? L'apotema è $l = 10$ m, come abbiamo trovato sopra. Il tetto non ha base, quindi conta solo la superficie curva:
$$\pi \times 6 \times 10 = 60\pi \approx 188.5\ \text{m}^2.$$
:::

::: example ex:cone-hat (Un cappello da festa)
Lan ritaglia da un cartoncino un semicerchio di raggio 20 cm e lo arrotola per farne un cappello. L'apotema è $l = 20$ cm. L'arco è la metà di $2\pi \times 20$, quindi è lungo $20\pi$ cm. Diventa il bordo del cappello, quindi $2\pi r = 20\pi$ e $r = 10$ cm. L'altezza del cappello è
$$h = \sqrt{20^2 - 10^2} = \sqrt{300} \approx 17.3\ \text{cm}.$$
:::

## La superficie di una piramide

Una piramide ha facce piane, quindi il suo sviluppo piano è la base e alcuni triangoli. Per una piramide retta a base quadrata i quattro triangoli sono identici tra loro. Per trovare l'area di un triangolo, ti serve la sua altezza, dal vertice al punto medio di un lato della base. Anche qui la trovi con un triangolo rettangolo dentro la piramide.

::: example ex:cone-pyramid-surface (Una piramide a base quadrata)
Una piramide retta a base quadrata ha lato di base 10 cm e altezza 12 cm. Il vertice sta 12 cm sopra il centro della base, e il punto medio di un lato della base dista 5 cm dal centro. Quindi ogni triangolo ha altezza $\sqrt{5^2 + 12^2} = \sqrt{169} = 13$ cm. La sua area è $\frac{1}{2} \times 10 \times 13 = 65\ \text{cm}^2$. L'area della superficie è
$$S = 10^2 + 4 \times 65 = 100 + 260 = 360\ \text{cm}^2.$$
:::

::: pitfall pit:cone-height-slant (Altezza o apotema)
Kim trova l'area del tetto dell'@ex:cone-roof come $\pi \times 6 \times 8 = 48\pi$. Usa l'altezza $h = 8$ m al posto dell'apotema $l = 10$ m. La formula $\pi r l$ richiede l'apotema, che sta sulla superficie. La formula $\frac{1}{3}\pi r^2 h$ per il volume richiede l'altezza, che attraversa l'interno.
:::

::: check chk:cone-slant
1. Un cono ha raggio 5 cm e altezza 12 cm. Trova il suo apotema e l'area della sua superficie curva.
2. Lo sviluppo piano della superficie curva di un cono è un settore di raggio 10 cm e angolo $144^\circ$. Trova il raggio del cono.
3. Trova l'area della superficie di un cono con raggio 4 cm e apotema 9 cm. Dai la risposta con $\pi$.
:::
