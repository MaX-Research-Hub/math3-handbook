---
title: I triangoli secondo i lati
source: content/S7-shapes-area-and-volume/03-family-of-shapes/02-shp-triangles-by-sides.md
source_hash: "d4cef712"
translator: agent
reviewed_by: ""
---

Ogni triangolo ha tre lati. A volte i tre lati sono uguali, a volte due sono uguali, e a volte nessun lato è uguale a un altro. In questa sezione classifichi i triangoli in base ai lati e scopri che cosa ti dicono i lati uguali sugli angoli.

## Tre tipi di triangolo

Misura i tre lati di un triangolo con un righello. Poi confronta le tre lunghezze.

- Un **triangolo equilatero** ha tre lati uguali.
- Un **triangolo isoscele** ha almeno due lati uguali.
- Un **triangolo scaleno** ha tre lati di lunghezze diverse: nessun lato è uguale a un altro.

La @fig:shp-by-sides mostra un triangolo di ogni tipo. I trattini ti dicono quali lati sono uguali. Nel triangolo scaleno ogni lato ha un numero diverso di trattini, quindi nessun lato è uguale a un altro.

::: figure fig:shp-by-sides {fig=s7-shp-by-sides width=0.75}
Triangoli classificati in base ai lati. I lati con lo stesso numero di trattini sono uguali.
:::

Osserva le parole «almeno due» nella definizione di triangolo isoscele. Un triangolo equilatero ha tre lati uguali, quindi ha almeno due lati uguali. Perciò ogni triangolo equilatero è anche un triangolo isoscele. In un triangolo isoscele con solo due lati uguali, il terzo lato è la base. Il vertice opposto alla base è il vertice in alto, e il suo angolo si chiama angolo al vertice.

Il nome «isoscele» significa «gambe uguali»: le gambe sono i due lati uguali.

::: example ex:shp-sort-sides (Classificare misurando)
Kim misura tre triangoli. Il primo ha lati di 5 cm, 5 cm e 3 cm. Due lati sono uguali, quindi è un triangolo isoscele con una base di 3 cm. Il secondo ha lati di 4 cm, 4 cm e 4 cm. È un triangolo equilatero, ed è anche isoscele. Il terzo ha lati di 3 cm, 4 cm e 5 cm. Nessun lato è uguale a un altro, quindi è un triangolo scaleno.
:::

## Piegare un triangolo isoscele

Disegna un triangolo isoscele ABC su un foglio da riciclo, con AB e AC uguali, e ritaglialo. Piegalo in modo che il lato AB cada sul lato AC. La @fig:shp-iso-fold (a) mostra la piega come una linea tratteggiata da A al punto M su BC.

::: figure fig:shp-iso-fold {fig=s7-shp-iso-fold width=0.7}
(a) La piega da A a M porta una metà del triangolo isoscele sull'altra metà. (b) Un triangolo equilatero si può piegare in tre modi.
:::

::: proposition prop:shp-iso-base (Gli angoli alla base di un triangolo isoscele)
In un triangolo isoscele, i due angoli agli estremi della base sono uguali.
:::

::: proof (Perché funziona)
Piega il triangolo lungo la retta per A che divide l'angolo in A in due parti uguali. Allora il lato AB cade sul lato AC. I due lati sono uguali, quindi il punto B cade sul punto C. Il lato BM cade sul lato CM, quindi l'angolo in B cade sull'angolo in C e lo ricopre esattamente. Due angoli che si sovrappongono sono uguali.
:::

La piega mostra anche che M è il punto medio di BC e che la piega incontra BC formando un angolo retto.

::: proposition prop:shp-equi-angles (Gli angoli di un triangolo equilatero)
Ogni angolo di un triangolo equilatero è $60^\circ$.
:::

::: proof (Perché funziona)
Chiama il triangolo ABC. AB e AC sono uguali, quindi per la @prop:shp-iso-base gli angoli in B e in C sono uguali. Anche BA e BC sono uguali, quindi per lo stesso motivo gli angoli in A e in C sono uguali. Perciò tutti e tre gli angoli sono uguali. La loro somma è $180^\circ$ (@prop:prot-triangle-sum), quindi ciascuno è $180 \div 3 = 60$ gradi.
:::

Perciò un triangolo equilatero ha lati uguali e angoli uguali. È il poligono regolare con tre lati, ed è il triangolo regolare della tabella nella Sezione 1.

::: pitfall pit:shp-iso-turned (I lati uguali possono puntare in qualsiasi direzione)
Lan pensa che un triangolo isoscele debba stare sulla base, con il vertice in alto. Ma puoi girare il triangolo sulla pagina, e i suoi lati mantengono le loro lunghezze. Un triangolo isoscele può appoggiarsi su una delle sue gambe, o puntare verso il basso. Per trovare la base, cerca prima i due lati uguali. Il terzo lato è la base, ovunque si trovi.
:::

::: check chk:shp-sides
1. Un triangolo ha lati di 6 cm, 4 cm e 6 cm. Che tipo di triangolo è? Quale lato è la base?
2. Ogni triangolo isoscele è equilatero? Ogni triangolo equilatero è isoscele?
3. In un triangolo isoscele, l'angolo a un estremo della base è $70^\circ$. Quanto misura l'angolo all'altro estremo della base? Quanto misura l'angolo al vertice?
:::
