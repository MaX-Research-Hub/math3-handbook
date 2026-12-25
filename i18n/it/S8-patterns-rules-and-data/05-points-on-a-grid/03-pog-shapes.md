---
title: Figure sulla griglia
source: content/S8-patterns-rules-and-data/05-points-on-a-grid/03-pog-shapes.md
source_hash: "1fb57b89"
translator: agent
reviewed_by: ""
---

Lan segna quattro punti: $(1, 1)$, $(5, 1)$, $(5, 3)$ e $(1, 3)$. Li unisce in quest'ordine, e poi unisce l'ultimo punto al primo. Ottiene un rettangolo, come mostra la @fig:pog-shapes (a).

::: figure fig:pog-shapes {fig=s8-pog-shapes width=1}
(a) Il rettangolo con vertici $(1, 1)$, $(5, 1)$, $(5, 3)$ e $(1, 3)$. Il suo lato inferiore è lungo $5 - 1 = 4$, e il suo lato sinistro è lungo $3 - 1 = 2$. (b) Tre vertici di un quadrato. Dov'è il quarto vertice?
:::

Quanto è lungo il lato inferiore? I suoi estremi $(1, 1)$ e $(5, 1)$ hanno la stessa seconda coordinata, quindi il lato è orizzontale. Comincia a 1 e finisce a 5, quindi è lungo $5 - 1 = 4$ quadretti. Il lato sinistro sale da $(1, 1)$ a $(1, 3)$, quindi è lungo $3 - 1 = 2$ quadretti.

::: proposition prop:pog-length (Lati in orizzontale e in verticale)
Due punti con la stessa seconda coordinata stanno su una linea orizzontale. La distanza tra loro è la prima coordinata più grande meno quella più piccola. Allo stesso modo, due punti con la stessa prima coordinata stanno su una linea verticale, e la distanza tra loro è la differenza delle loro seconde coordinate.
:::

::: proof (Perché funziona)
I due punti sono alla stessa altezza. Quindi puoi andare dall'uno all'altro lungo una linea della griglia, un quadratino alla volta. La prima coordinata aumenta di 1 per ogni quadratino. Quindi il numero di quadretti è la differenza delle prime coordinate.
:::

::: example ex:pog-area (L'area del rettangolo)
Il rettangolo di Lan è lungo 4 quadretti e alto 2 quadretti. La sua area è $4 \times 2 = 8$ quadretti, e il suo perimetro è $4 + 2 + 4 + 2 = 12$ unità.
:::

::: example ex:pog-fourth (Il quarto vertice)
Nella @fig:pog-shapes (b), un quadrato ha i vertici $(2, 1)$, $(4, 1)$ e $(4, 3)$. Il lato inferiore è lungo $4 - 2 = 2$. Quindi il lato sinistro sale di 2 da $(2, 1)$, e il quarto vertice è $(2, 3)$.
:::

::: pitfall pit:pog-count-points (Conta i quadretti, non i punti)
Da $(1, 1)$ a $(5, 1)$, Ben conta i punti 1, 2, 3, 4, 5 e dice che il lato è lungo 5. Ci sono 5 punti ma solo 4 quadretti tra loro. Conta i quadretti, oppure fai la sottrazione: $5 - 1 = 4$.
:::

::: check chk:pog-shapes
1. Segna $(2, 2)$, $(7, 2)$, $(7, 5)$ e $(2, 5)$, e uniscili in ordine. Che figura ottieni? Trova la sua area.
2. Quanto sono distanti $(3, 6)$ e $(3, 1)$?
3. Un rettangolo ha i vertici $(0, 0)$, $(6, 0)$ e $(6, 4)$. Trova il suo quarto vertice.
:::
