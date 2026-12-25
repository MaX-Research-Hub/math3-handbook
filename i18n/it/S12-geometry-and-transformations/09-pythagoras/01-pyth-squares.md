---
title: Quadrati sui lati
source: content/S12-geometry-and-transformations/09-pythagoras/01-pyth-squares.md
source_hash: "4fe90fc5"
translator: agent
reviewed_by: ""
---

I lati di un triangolo rettangolo hanno dei nomi. La @fig:pyth-names mostra due triangoli rettangoli, il secondo in una posizione ruotata.

::: figure fig:pyth-names {fig=s12-pyth-names width=0.85}
Due triangoli rettangoli $ABC$ con l'angolo retto in $C$. (a) I cateti sono in basso e a sinistra. (b) Il triangolo è ruotato, e l'ipotenusa è in basso. In entrambi, l'ipotenusa è opposta all'angolo retto.
:::

::: definition def:pyth-names (Cateti e ipotenusa)
In un triangolo rettangolo, i due lati che formano l'angolo retto sono i **cateti**. Il lato opposto all'angolo retto è l'**ipotenusa**.
:::

L'ipotenusa non è sempre il lato in alto o il lato inclinato. È il lato che non tocca l'angolo retto. Nella @fig:pyth-names (b), l'ipotenusa è il lato inferiore $AB$. D'ora in poi usiamo le lettere della figura: l'angolo retto è in $C$, i cateti sono $a = BC$ e $b = AC$, e l'ipotenusa è $c = AB$. Ogni lato ha la lettera minuscola corrispondente al vertice opposto.

## Quadrati sulla carta a quadretti

Disegna un triangolo rettangolo con cateti 4 e 3 sulla carta a quadretti, con i vertici sui vertici dei quadretti. Poi disegna un quadrato su ogni lato, all'esterno del triangolo, come nella @fig:pyth-grid.

::: figure fig:pyth-grid {fig=s12-pyth-grid width=0.6}
Un triangolo rettangolo con cateti 4 e 3, e un quadrato su ogni lato. I quadrati sui cateti hanno 16 e 9 quadretti. Il quadrato sull'ipotenusa è inclinato, e il quadrato tratteggiato di lato 7 che lo circonda ne dà l'area, 25.
:::

I quadrati sui cateti sono facili da contare: hanno $4^2 = 16$ e $3^2 = 9$ quadretti. Il quadrato sull'ipotenusa è inclinato, e molti quadretti sono tagliati. Per trovare la sua area, metti intorno a esso il quadrato tratteggiato di lato 7. Il quadrato tratteggiato ha area $7^2 = 49$. Fuori dal quadrato inclinato, contiene quattro triangoli rettangoli con cateti 3 e 4, e ciascuno ha area $\frac{1}{2} \cdot 3 \cdot 4 = 6$. Quindi il quadrato inclinato ha area
$$
49 - 4 \cdot 6 = 25 .
$$
Ora confronta le tre aree: $16 + 9 = 25$. I due quadrati sui cateti insieme hanno la stessa area del quadrato sull'ipotenusa.

::: example ex:pyth-tilted (Altri due quadrati inclinati)
Trova l'area del quadrato sull'ipotenusa di un triangolo rettangolo con cateti 1 e 2, e con cateti 2 e 3.

Soluzione. La @fig:pyth-tilted mostra i due quadrati inclinati. Per i cateti 1 e 2, il quadrato intorno ha lato $1 + 2 = 3$, e i quattro triangoli hanno area $\frac{1}{2} \cdot 1 \cdot 2 = 1$ ciascuno. Quindi il quadrato inclinato ha area $9 - 4 = 5$. Per i cateti 2 e 3, il quadrato intorno ha lato 5, e i quattro triangoli hanno area 3 ciascuno. Quindi il quadrato inclinato ha area $25 - 12 = 13$.
:::

::: figure fig:pyth-tilted {fig=s12-pyth-tilted width=0.75}
(a) Il quadrato inclinato in un quadrato di lato 3 ha area $9 - 4 = 5$. (b) Il quadrato inclinato in un quadrato di lato 5 ha area $25 - 12 = 13$.
:::

Mettiamo i risultati in una tabella.

| Cateti | Quadrati sui cateti | Quadrato sull'ipotenusa |
| --- | --- | --- |
| 1 e 2 | $1 + 4 = 5$ | 5 |
| 2 e 3 | $4 + 9 = 13$ | 13 |
| 3 e 4 | $9 + 16 = 25$ | 25 |

In ogni riga si vede la stessa regolarità. Ma tre righe non sono una dimostrazione. Il Capitolo 8 ha mostrato che una ricerca può trovare molti casi a favore e non dimostrare nulla. Ci serve un motivo che valga per ogni triangolo rettangolo, con cateti di qualsiasi lunghezza, anche lunghezze che non sono numeri interi.

## Un triangolo senza angolo retto

La regolarità vale per ogni triangolo? La @fig:pyth-not-right mostra due triangoli senza angolo retto, e i quadrati sui loro lati. I vertici dei quadrati sono punti della griglia, quindi le loro aree si possono trovare come nella @fig:pyth-grid.

::: figure fig:pyth-not-right {fig=s12-pyth-not-right width=0.95}
(a) L'angolo in $C$ è acuto. I quadrati sui lati che escono da $C$ hanno aree 10 e 16, e il quadrato sul terzo lato ha area 18. (b) L'angolo in $C$ è ottuso. Le aree sono 5, 16 e 29.
:::

In (a), $10 + 16 = 26$, e questo è più di 18. In (b), $5 + 16 = 21$, e questo è meno di 29. Quindi la regola non vale per ogni triangolo: serve l'angolo retto. La @sec:pyth-converse torna su questi due triangoli.

::: check chk:pyth-squares
1. Un triangolo rettangolo $PQR$ ha l'angolo retto in $Q$. Quale lato è l'ipotenusa? Quali lati sono i cateti?
2. Trova l'area del quadrato sull'ipotenusa di un triangolo rettangolo con cateti 1 e 3, con un quadrato intorno come nella @fig:pyth-tilted.
3. Un triangolo rettangolo ha cateti 1 e 1. Qual è l'area del quadrato sulla sua ipotenusa? Confronta con la @prop:irr-diagonal.
:::
