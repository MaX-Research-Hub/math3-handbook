---
title: Soluzioni
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/solutions.md
source_hash: "92e6df3d"
translator: agent
reviewed_by: ""
---

::: answer chk:asum-measure
1. Ogni lettura può avere un errore di circa un grado, quindi la somma vera può stare ovunque tra $179^\circ$ e $185^\circ$. La sua misura è coerente con $180^\circ$. Una misura non può mostrare che un triangolo è un'eccezione, e il @thm:asum-triangle-sum mostra che nessun triangolo lo è.
2. No. Cinquanta prove mostrano cinquanta triangoli, non tutti i triangoli, e l'occhio non può vedere una piccola apertura.
3. No. Il terzo angolo è maggiore di $0^\circ$. Nella @fig:asum-ball è $90^\circ$. Se $B$ si muove lungo l'equatore verso $A$, l'angolo in $N$ diventa più piccolo, ma il triangolo resta un triangolo.
:::

::: answer chk:asum-proof
1. $180^\circ - 38^\circ - 97^\circ = 45^\circ$.
2. No. Due degli angoli sono di $90^\circ$ o più, cosa che il @cor:asum-one-large vieta. Un angolo di $-1^\circ$ non è un angolo di un triangolo.
3. $90^\circ - 27^\circ = 63^\circ$, per il @cor:asum-right-triangle.
4. $3x + (x + 20) + (2x - 20) = 180$, quindi $6x = 180$ e $x = 30$. Gli angoli sono $90^\circ$, $50^\circ$ e $40^\circ$.
5. $\angle ECB$ in $C$ e $\angle CBA$ in $B$.
:::

::: answer chk:asum-exterior
1. L'angolo esterno è $48^\circ + 67^\circ = 115^\circ$. Il terzo angolo è il suo supplementare, $65^\circ$.
2. L'angolo del triangolo adiacente è $180^\circ - 90^\circ = 90^\circ$. Quindi è un triangolo rettangolo.
3. No. Per il @cor:asum-exterior-larger l'angolo esterno è maggiore di $35^\circ$.
4. $180^\circ - 40^\circ - 32^\circ - 28^\circ - 45^\circ = 35^\circ$, per la @prop:asum-star.
:::

::: answer chk:asum-polygons
1. $(7 - 2) \times 180^\circ = 900^\circ$.
2. La somma degli angoli è $540^\circ$, e $100 + 110 + 95 + 125 = 430$. Il quinto angolo è $110^\circ$.
3. $13 \times 180^\circ \div 15 = 156^\circ$.
4. $180n - 360 = 165n$ dà $15n = 360$ e $n = 24$. Sì, un poligono regolare con 24 lati.
:::

::: answer chk:asum-walk
1. L'angolo esterno è $360^\circ \div 12 = 30^\circ$, e l'angolo interno è $150^\circ$.
2. $360 \div 24 = 15$ lati.
3. Un ottagono regolare, perché $360 \div 45 = 8$.
4. Sì: $120^\circ + 90^\circ + 90^\circ + 60^\circ = 360^\circ$.
:::

::: solution exr:asum-third
1. $60^\circ$. 2. $48^\circ$. 3. $30^\circ$.
:::

::: solution exr:asum-ex-figure
Per il @thm:asum-exterior, $x + 48^\circ = 115^\circ$, quindi $x = 67^\circ$. L'angolo in $C$ è $180^\circ - 115^\circ = 65^\circ$. Verifica: $67 + 48 + 65 = 180$.
:::

::: solution exr:asum-three-x
$3x + 45 = 180$, quindi $x = 45$. Gli angoli sono $45^\circ$, $60^\circ$ e $75^\circ$.
:::

::: solution exr:asum-ratio
Siano gli angoli $2k$, $3k$ e $4k$. Allora $9k = 180$ e $k = 20$. Gli angoli sono $40^\circ$, $60^\circ$ e $80^\circ$.
:::

::: solution exr:asum-sums
$7 \times 180^\circ = 1260^\circ$ e $9 \times 180^\circ = 1620^\circ$.
:::

::: solution exr:asum-regular-table
Con 9 lati: $40^\circ$ e $140^\circ$. Con 10 lati: $36^\circ$ e $144^\circ$. Con 18 lati: $20^\circ$ e $160^\circ$.
:::

::: solution exr:asum-parallel-triangle
L'angolo in $Q$ è alterno interno all'angolo $50^\circ$ in $P$ tra $l$ e $PQ$, quindi è $50^\circ$ per il @thm:apl-alternate. Allo stesso modo, l'angolo in $R$ è $65^\circ$. Gli angoli $50^\circ$, $\angle QPR$ e $65^\circ$ riempiono l'angolo piatto in $P$ su $l$, quindi $\angle QPR = 65^\circ$. Verifica con il @thm:asum-triangle-sum: $50 + 65 + 65 = 180$.
:::

::: solution exr:asum-isosceles
1. Un angolo di $100^\circ$ non può essere un angolo alla base, perché due angoli così hanno somma maggiore di $180^\circ$. Quindi gli angoli alla base sono uguali e hanno somma $80^\circ$: ciascuno è $40^\circ$.
2. Se $50^\circ$ è un angolo alla base, gli angoli sono $50^\circ$, $50^\circ$ e $80^\circ$. Se $50^\circ$ è l'angolo tra i lati uguali, gli angoli alla base sono $65^\circ$ e $65^\circ$.
:::

::: solution exr:asum-how-many
$(n - 2) \times 180 = 2340$ dà $n - 2 = 13$ e $n = 15$.
:::

::: solution exr:asum-exterior-ratio
Siano i due angoli $k$ e $3k$. Allora $4k = 120$ e $k = 30$. Gli angoli sono $30^\circ$, $90^\circ$ e l'angolo accanto all'angolo esterno, $180^\circ - 120^\circ = 60^\circ$. È un triangolo rettangolo.
:::

::: solution exr:asum-three-exterior
Siano gli angoli $a$, $b$ e $c$. Gli angoli esterni in $A$, $B$ e $C$ sono $b + c$, $a + c$ e $a + b$ per il @thm:asum-exterior. La loro somma è $2(a + b + c) = 2 \times 180^\circ = 360^\circ$.
:::

::: solution exr:asum-centre
Gli $n$ triangoli hanno somma degli angoli $n \times 180^\circ$. I loro angoli in $O$ riempiono lo spazio attorno a $O$, quindi hanno somma $360^\circ$ (@prop:prot-around-point). Gli altri angoli dei triangoli formano gli angoli interni del poligono. Quindi gli angoli interni hanno somma $n \times 180^\circ - 360^\circ = (n - 2) \times 180^\circ$.
:::

::: solution exr:asum-regular-star
L'angolo in $B$ è $108^\circ$, e $BA = BC$. Quindi il triangolo è isoscele, e i suoi angoli alla base sono $(180^\circ - 108^\circ) \div 2 = 36^\circ$. Al vertice $A$, le diagonali $AC$ e $AD$ dividono l'angolo $108^\circ$ in tre parti. Le due parti esterne sono $36^\circ$ ciascuna, come nel triangolo $ABC$ e nel triangolo $AED$. Quindi la punta della stella in $A$ è $108^\circ - 36^\circ - 36^\circ = 36^\circ$. Verifica: $5 \times 36^\circ = 180^\circ$, come dice la @prop:asum-star.
:::

::: hint exr:asum-bisectors
Scrivi $\angle B = 2y$ e $\angle C = 2z$. Usa la somma degli angoli nel triangolo $BIC$ e nel triangolo $ABC$.
:::

::: solution exr:asum-bisectors
Nel triangolo $BIC$, gli angoli in $B$ e $C$ sono $y$ e $z$. Quindi $\angle BIC = 180^\circ - y - z$. Nel triangolo $ABC$, $\angle A + 2y + 2z = 180^\circ$, quindi $y + z = 90^\circ - \tfrac{1}{2}\angle A$. Allora $\angle BIC = 180^\circ - 90^\circ + \tfrac{1}{2}\angle A = 90^\circ + \tfrac{1}{2}\angle A$.
:::

::: hint exr:asum-half-circle
Chiama gli angoli alla base $x$ nel triangolo $AMC$ e $y$ nel triangolo $BMC$. Qual è l'angolo in $C$ in termini di $x$ e $y$?
:::

::: solution exr:asum-half-circle
Il triangolo $AMC$ ha $MA = MC$, quindi i suoi angoli in $A$ e $C$ sono uguali, diciamo $x$ (@prop:shp-iso-base). Il triangolo $BMC$ ha $MB = MC$, quindi i suoi angoli in $B$ e $C$ sono uguali, diciamo $y$. Il segmento $CM$ divide l'angolo in $C$ in $x$ e $y$, quindi $\angle ACB = x + y$. Gli angoli del triangolo $ABC$ sono $x$, $y$ e $x + y$. Quindi $2x + 2y = 180^\circ$, e $\angle ACB = x + y = 90^\circ$.
:::

::: hint exr:asum-any-quadrilateral
Usa il @thm:asum-polygon-sum con $n = 4$. Per mettere due copie affiancate, fai mezzo giro a una copia attorno al punto medio di un lato.
:::

::: solution exr:asum-any-quadrilateral
I quattro angoli $a$, $b$, $c$ e $d$ del quadrilatero hanno somma $360^\circ$. Quindi i quattro angoli diversi insieme riempiono lo spazio attorno a un punto. Metti la prima copia con il suo angolo $a$ nel punto. Gira una seconda copia di mezzo giro attorno al punto medio del lato tra gli angoli $a$ e $b$. Combacia lungo questo lato, e porta il suo angolo $b$ nel punto. Fai lo stesso con i lati successivi per gli angoli $c$ e $d$. I quattro angoli riempiono il giro completo senza spazi vuoti e senza sovrapposizioni.
:::
