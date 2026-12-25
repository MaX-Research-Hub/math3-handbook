---
title: Soluzioni
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/solutions.md
source_hash: "7f44f52b"
translator: agent
reviewed_by: ""
---

::: answer chk:nets-parts
1. Un prisma triangolare ha 5 facce, 6 vertici e 9 spigoli. Controllo: $5 + 6 - 9 = 2$.
2. Qui $n = 5$. Ha $5 + 2 = 7$ facce, $2 \times 5 = 10$ vertici e $3 \times 5 = 15$ spigoli.
3. Ha 8 triangoli e la base, quindi $8 + 1 = 9$ facce.
4. $6 + 8 - 14 = 0$, e la formula di Eulero dice che il risultato deve essere 2. Quindi il suo conteggio è sbagliato. Un parallelepipedo ha 12 spigoli.
:::

::: answer chk:nets-cube
1. Sì, si piega. È la primo sviluppo nella prima riga della @fig:nets-eleven. Il primo e il terzo quadrato della fila sono in una fila di tre, quindi il terzo quadrato è opposto al primo per la @prop:nets-opposite.
2. No. Una fila di sei quadrati ha cinque quadrati in fila, quindi per la @prop:nets-not-net non si piega. Il primo e il quinto quadrato formano la stessa faccia.
3. Uno sviluppo di un cubo ha 6 quadrati, uno per ogni faccia. Dentro restano 5 spigoli, dove due quadrati sono uniti.
:::

::: answer chk:nets-boxes
1. Due facce di 5 cm per 3 cm (sopra e sotto), due di 5 cm per 2 cm (davanti e dietro) e due di 3 cm per 2 cm (a sinistra e a destra).
2. Ha 3 rettangoli. Sono tutti lunghi 10 cm, e larghi 3 cm, 4 cm e 5 cm.
3. Ha 5 triangoli, uno su ogni lato della base.
4. L'etichetta è lunga quanto la circonferenza: $2 \times 3.14 \times 4 = 25.12$ cm.
:::

::: answer chk:nets-surface
1. $6 \times 5 \times 5 = 150\ \text{cm}^2$.
2. $2 \times (10 \times 5 + 10 \times 4 + 5 \times 4) = 2 \times (50 + 40 + 20) = 220\ \text{cm}^2$.
3. La base è $4 \times 4 = 16\ \text{cm}^2$. Ogni triangolo è $4 \times 3 \div 2 = 6\ \text{cm}^2$. L'area della superficie è $16 + 4 \times 6 = 40\ \text{cm}^2$.
4. Ogni faccia è $150 \div 6 = 25\ \text{cm}^2$. Poiché $5 \times 5 = 25$, ogni spigolo è lungo 5 cm.
:::

::: answer chk:nets-wrap
1. La base è $10 \times 10 = 100\ \text{cm}^2$, e ognuno dei quattro lati è $10 \times 6 = 60\ \text{cm}^2$. Il cartoncino è $100 + 4 \times 60 = 340\ \text{cm}^2$.
2. Per la @prop:nets-tower, $4 \times 5 + 2 = 22\ \text{cm}^2$.
3. I parallelepipedi sono 8 per 1 per 1, 4 per 2 per 1 e 2 per 2 per 2. Le aree delle loro superfici sono $34$, $28$ e $24\ \text{cm}^2$. La più piccola è quella del cubo 2 per 2 per 2.
:::

::: solution exr:nets-count
(a) $n = 10$: $10 + 2 = 12$ facce, $20$ vertici e $30$ spigoli. Controllo: $12 + 20 - 30 = 2$. (b) $n = 6$: $6 + 1 = 7$ facce, $7$ vertici e $12$ spigoli. Controllo: $7 + 7 - 12 = 2$.
:::

::: solution exr:nets-which-fold
P, R e S si piegano in un cubo. Q no: la sua fila di quattro quadrati gira intorno al cubo, e tutti e due i quadrati sopra la fila si piegano per formare la faccia in alto, quindi si sovrappongono. T ha quattro quadrati intorno a un punto, quindi non si piega per la @prop:nets-not-net. In U, prendi come base il quadrato centrale. Il quadrato in basso a sinistra e il quadrato in basso a destra si piegano a sinistra e a destra. Il quadrato in alto a destra è attaccato alla faccia dietro e si piega anche lui a destra. Quindi U non si piega.
:::

::: solution exr:nets-cube-area
(a) $6 \times 2 \times 2 = 24\ \text{cm}^2$. (b) $6 \times 4 \times 4 = 96\ \text{cm}^2$. (c) $6 \times 10 \times 10 = 600\ \text{cm}^2$.
:::

::: solution exr:nets-box-area
(a) $2 \times (40 + 24 + 15) = 158\ \text{cm}^2$. (b) $2 \times (100 + 20 + 20) = 280\ \text{cm}^2$. (c) $2 \times (5 + 10 + 8) = 46\ \text{m}^2$.
:::

::: solution exr:nets-opposite
A, B e C sono in una fila di tre, quindi A è opposto a C. B, C e D sono in una fila di tre, quindi B è opposto a D. Le ultime due lettere, E e F, devono essere una coppia, quindi E è opposto a F.
:::

::: solution exr:nets-solids-area
(a) Le due basi sono $4 \times 3 \div 2 = 6\ \text{cm}^2$ ciascuna. I tre rettangoli sono lunghi 10 cm, e le loro larghezze hanno somma $3 + 4 + 5 = 12$ cm, quindi formano $10 \times 12 = 120\ \text{cm}^2$. L'area della superficie è $2 \times 6 + 120 = 132\ \text{cm}^2$. (b) La base è $10 \times 10 = 100\ \text{cm}^2$. Ogni triangolo è $10 \times 12 \div 2 = 60\ \text{cm}^2$. L'area della superficie è $100 + 4 \times 60 = 340\ \text{cm}^2$. (c) Ogni base a L è $6 \times 4 - 3 \times 2 = 18\ \text{cm}^2$. I lati della L hanno somma $6 + 2 + 3 + 2 + 3 + 4 = 20$ cm, quindi i rettangoli intorno al prisma formano $20 \times 2 = 40\ \text{cm}^2$. L'area della superficie è $2 \times 18 + 40 = 76\ \text{cm}^2$.
:::

::: solution exr:nets-pyramid-parts
La base ha $n$ lati, e c'è un triangolo su ogni lato. Quindi ci sono $n$ triangoli e la base, $n + 1$ facce. La base ha $n$ vertici, e ce n'è uno in più in alto, quindi $n + 1$ vertici. La base ha $n$ spigoli, e un altro spigolo va da ogni vertice della base al vertice in alto, quindi $n + n = 2 \times n$ spigoli.
:::

::: solution exr:nets-missing
(a) Ogni faccia è $96 \div 6 = 16\ \text{cm}^2$, e $4 \times 4 = 16$, quindi ogni spigolo è lungo 4 cm. (b) Sopra e sotto sono $2 \times 5 \times 4 = 40\ \text{cm}^2$. Le altre quattro facce formano $112 - 40 = 72\ \text{cm}^2$. Girano intorno al parallelepipedo, per $5 + 4 + 5 + 4 = 18$ cm, quindi l'altezza è $72 \div 18 = 4$ cm.
:::

::: solution exr:nets-card
(a) $6 \times 20 \times 20 = 2400\ \text{cm}^2$. (b) Sì. Il foglio è $80 \times 60 = 4800\ \text{cm}^2$, cioè abbastanza. Ogni sviluppo nella prima riga della @fig:nets-eleven è lunga 4 quadrati e alta 3 quadrati, quindi entra in un rettangolo di 80 cm per 60 cm.
:::

::: solution exr:nets-tank
La base è $2 \times 1.5 = 3\ \text{m}^2$. I due lati lunghi sono $2 \times 2 \times 1 = 4\ \text{m}^2$, e i due lati corti sono $2 \times 1.5 \times 1 = 3\ \text{m}^2$. Senza coperchio, Ben dipinge $3 + 4 + 3 = 10\ \text{m}^2$.
:::

::: solution exr:nets-l-cubes
Quattro cubi hanno $4 \times 6 = 24$ quadrati. I cubi si toccano in 3 punti, e ogni punto nasconde 2 quadrati. L'esterno ha $24 - 6 = 18$ quadrati, quindi l'area della superficie è $18\ \text{cm}^2$.
:::

::: solution exr:nets-double
Il cubo piccolo ha $6 \times 2 \times 2 = 24\ \text{cm}^2$, e il cubo grande ha $6 \times 4 \times 4 = 96\ \text{cm}^2$. È 4 volte più grande. Ogni faccia del cubo grande è lunga il doppio e larga il doppio, quindi la sua area è $2 \times 2 = 4$ volte più grande. Tutte e sei le facce crescono nello stesso modo.
:::

::: hint exr:nets-24
Elenca i parallelepipedi in base ai loro lati: 1 per 1 per 24, 1 per 2 per 12, e così via. Il prodotto dei tre lati deve essere 24.
:::

::: solution exr:nets-24
I parallelepipedi sono 1 per 1 per 24 ($98\ \text{cm}^2$), 1 per 2 per 12 ($76\ \text{cm}^2$) e 1 per 3 per 8 ($70\ \text{cm}^2$). Gli altri sono 1 per 4 per 6 ($68\ \text{cm}^2$), 2 per 2 per 6 ($56\ \text{cm}^2$) e 2 per 3 per 4 ($52\ \text{cm}^2$). La superficie più piccola è quella di 2 per 3 per 4, la più grande quella di 1 per 1 per 24.
:::

::: hint exr:nets-painted-4
Guarda i vertici, gli spigoli, le facce e l'interno del cubo grande, come nell'@ex:nets-painted. Ora ogni spigolo ha 2 cubetti piccoli nel mezzo.
:::

::: solution exr:nets-painted-4
Gli 8 cubetti ai vertici hanno la vernice su 3 facce. Ognuno dei 12 spigoli ha 2 cubetti nel mezzo, con la vernice su 2 facce: $12 \times 2 = 24$. Ognuna delle 6 facce ha $2 \times 2 = 4$ cubetti al centro, con la vernice su 1 faccia: $6 \times 4 = 24$. Dentro c'è un cubo di $2 \times 2 \times 2 = 8$ cubetti senza vernice. Controllo: $8 + 24 + 24 + 8 = 64$.
:::

::: hint exr:nets-seven-cuts
Ogni spigolo del cubo o è tagliato, o resta come giuntura dello sviluppo. Quante giunture ha uno sviluppo di sei quadrati?
:::

::: solution exr:nets-seven-cuts
Stendi lo sviluppo un quadrato alla volta. Ogni nuovo quadrato si unisce ai quadrati già stesi lungo uno spigolo. Se si unisse lungo due spigoli, i quadrati formerebbero un anello, e con solo sei quadrati un anello avrebbe quattro quadrati intorno a un punto. Per la @prop:nets-not-net in uno sviluppo non può succedere. Quindi i 5 quadrati dopo il primo danno 5 giunture. Tutti gli altri $12 - 5 = 7$ spigoli del cubo devono essere tagliati.
:::
