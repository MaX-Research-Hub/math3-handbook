---
title: Camminare intorno a un poligono
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/05-asum-walk.md
source_hash: "18b69020"
translator: agent
reviewed_by: ""
---

Mai fa un giro completo di un parco a forma di pentagono convesso. A ogni angolo gira a sinistra e cammina lungo il lato successivo. Quando torna al punto di partenza, è rivolta nella stessa direzione di quando ha iniziato. Di quanto ha girato in tutto?

## Gli angoli esterni di un poligono

In ogni vertice di un poligono convesso, prolunga un lato oltre il vertice. L'angolo tra il prolungamento e il lato successivo è un angolo esterno del poligono in quel vertice, come per un triangolo nella @def:asum-exterior. Quando cammini intorno al poligono, l'angolo esterno in un vertice è l'angolo di cui giri in quel punto.

In ogni vertice, l'angolo interno e l'angolo esterno stanno fianco a fianco su una retta, quindi sono supplementari.

::: theorem thm:asum-exterior-sum (Gli angoli esterni di un poligono)
Prendi un angolo esterno in ogni vertice di un poligono convesso. Questi angoli esterni hanno somma $360^\circ$.
:::

::: proof
Supponiamo che il poligono abbia $n$ lati. In ciascuno degli $n$ vertici, l'angolo interno e l'angolo esterno hanno somma $180^\circ$. Quindi tutti gli angoli interni ed esterni insieme hanno somma $n \times 180^\circ$. Gli angoli interni hanno somma $(n - 2) \times 180^\circ$ per il @thm:asum-polygon-sum. Quindi gli angoli esterni hanno somma
$$n \times 180^\circ - (n - 2) \times 180^\circ = 2 \times 180^\circ = 360^\circ.$$
:::

La risposta non dipende da $n$. È la rotazione totale nella passeggiata di Mai, come nella @fig:asum-walk. A ogni angolo del parco Mai gira di un angolo esterno. Alla fine è rivolta di nuovo nella direzione iniziale, dopo un giro completo. In (b) i cinque angoli esterni sono spostati in un punto, e riempiono il giro completo.

::: figure fig:asum-walk {fig=s12-asum-walk width=0.9}
(a) Una passeggiata intorno a un pentagono, con una svolta a sinistra pari all'angolo esterno in ogni vertice. (b) Le cinque svolte, spostate in un punto, formano un giro completo di $360^\circ$.
:::

## Ancora i poligoni regolari

Gli $n$ angoli esterni di un poligono regolare sono uguali, perché gli angoli interni sono uguali. Quindi ogni angolo esterno è $360^\circ \div n$, e ogni angolo interno è $180^\circ - 360^\circ \div n$. Questo è spesso il modo più veloce per trovare l'angolo interno.

::: example ex:asum-twenty (Un poligono regolare con 20 lati)
Ogni angolo esterno è $360^\circ \div 20 = 18^\circ$. Quindi ogni angolo interno è $180^\circ - 18^\circ = 162^\circ$. Con il @cor:asum-regular-angle, lo stesso angolo è $18 \times 180^\circ \div 20 = 162^\circ$.
:::

::: example ex:asum-robot (Un robot disegna un esagono)
Un piccolo robot con una penna avanza e gira a sinistra. Per disegnare un esagono regolare con lati di $10$ cm, ripete sei volte: «avanza $10$ cm, gira a sinistra $60^\circ$». La svolta è l'angolo esterno, $360^\circ \div 6 = 60^\circ$, non l'angolo interno $120^\circ$. Con svolte di $120^\circ$ il robot disegna un triangolo equilatero, e lo percorre due volte.
:::

## Piastrelle su un pavimento

Un pavimento è coperto con piastrelle a forma di un solo poligono regolare, senza spazi vuoti e senza sovrapposizioni. Dove gli angoli delle piastrelle si incontrano in un punto, riempiono il giro completo. Quindi $k$ angoli uguali $\alpha$ formano $k\alpha = 360^\circ$.

::: proposition prop:asum-three-tilings (Tre piastrelle regolari)
Copie di un poligono regolare possono riempire lo spazio intorno a un punto, senza spazi vuoti e senza sovrapposizioni, solo per il triangolo equilatero, il quadrato e l'esagono regolare.
:::

::: proof
Supponiamo che $k$ copie di un poligono regolare con $n$ lati si incontrino in un punto, ognuna con l'angolo interno $\alpha$. Allora $k\alpha = 360^\circ$. Ogni angolo interno di un poligono regolare è almeno $60^\circ$ e minore di $180^\circ$. Quindi $k$ è al massimo 6 e almeno 3. Proviamo i quattro numeri.

- $k = 3$: $\alpha = 120^\circ$. L'angolo esterno è $60^\circ = 360^\circ \div 6$, quindi $n = 6$, l'esagono.
- $k = 4$: $\alpha = 90^\circ$, l'angolo esterno è $90^\circ$, e $n = 4$, il quadrato.
- $k = 5$: $\alpha = 72^\circ$. L'angolo esterno è $108^\circ$, e $360 \div 108$ non è un numero intero. Nessun poligono regolare ha questo angolo.
- $k = 6$: $\alpha = 60^\circ$, l'angolo esterno è $120^\circ$, e $n = 3$, il triangolo.
:::

La @fig:asum-tiles mostra i tre pavimenti. Le api costruiscono i loro favi con celle a forma di esagono.

::: figure fig:asum-tiles {fig=s12-asum-tiles width=0.95}
I tre pavimenti con un solo tipo di piastrella regolare: 6 triangoli, 4 quadrati o 3 esagoni in ogni punto.
:::

Tre pentagoni regolari attorno a un punto danno $3 \times 108^\circ = 324^\circ$, e lasciano uno spazio di $36^\circ$. Un quarto pentagono non entra nello spazio, perché $4 \times 108^\circ = 432^\circ$ è più di un giro completo. La @fig:asum-pentagons mostra lo spazio vuoto.

::: figure fig:asum-pentagons {fig=s12-asum-pentagons width=0.85}
(a) Tre pentagoni regolari in un punto lasciano uno spazio di $36^\circ$. (b) Due ottagoni regolari e un quadrato riempiono lo spazio intorno a un punto: $135^\circ + 135^\circ + 90^\circ = 360^\circ$.
:::

Con due tipi di piastrelle, sono possibili altri pavimenti. Due ottagoni regolari e un quadrato riempiono un punto, come nella @fig:asum-pentagons (b). Molti pavimenti antichi in cucine e corridoi hanno questo motivo.

::: check chk:asum-walk
1. Trova ogni angolo esterno e ogni angolo interno di un poligono regolare con 12 lati.
2. Ogni angolo esterno di un poligono regolare è $24^\circ$. Quanti lati ha?
3. Un robot ripete «avanza $5$ cm, gira a sinistra $45^\circ$». Quale figura disegna?
4. Un esagono regolare, due quadrati e un triangolo equilatero riempiono lo spazio intorno a un punto?
:::
