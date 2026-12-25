---
title: Facce, spigoli e vertici
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/01-nets-faces-edges-vertices.md
source_hash: "ae233510"
translator: agent
reviewed_by: ""
---

Una scatola, un dado e una tenda hanno facce piane.

## Le parti di un solido

Guarda il cubo nella @fig:nets-parts. Ogni faccia è un quadrato. Due facce si incontrano lungo una linea. Questa linea è uno **spigolo** del solido. In ogni punta del cubo si incontrano tre spigoli. Una punta di un solido è un **vertice**. Quando sono più di uno, diciamo vertici.

::: figure fig:nets-parts {fig=s7-nets-parts width=0.45}
Un cubo con una faccia colorata, uno spigolo disegnato spesso e un vertice segnato con un punto. Le linee tratteggiate sono gli spigoli dietro, che non si vedono.
:::

Nel disegno di un solido la parte dietro non si vede. Disegniamo gli spigoli dietro con linee tratteggiate, così possiamo contarli.

::: example ex:nets-count-cube (Conta le parti di un cubo)
Un cubo ha 6 facce: sopra, sotto, davanti, dietro, sinistra e destra. Ha 4 vertici in alto e 4 in basso, quindi ha 8 vertici. Ha 4 spigoli intorno alla faccia in alto, 4 intorno alla faccia in basso e 4 che vanno dal basso in alto, quindi ha 12 spigoli.
:::

Una scatola ha le stesse parti di un cubo. Le sue facce sono rettangoli, non per forza quadrati. Anche una scatola ha 6 facce, 8 vertici e 12 spigoli.

::: pitfall pit:nets-count-twice (Non contare uno spigolo due volte)
Ben conta gli spigoli del cubo faccia per faccia. Ogni faccia ha 4 spigoli, e $6 \times 4 = 24$. Ma ogni spigolo sta su due facce, quindi Ben lo conta due volte. Il numero giusto è $24 \div 2 = 12$. Per contare gli spigoli, gira intorno alla faccia in alto, poi intorno a quella in basso, poi conta quelli che le uniscono.
:::

## Prismi e piramidi

La @fig:nets-solids mostra altri solidi con facce piane. Guarda i primi due. Ognuno ha due facce che sono lo stesso poligono, una a ogni estremità: sono le basi. Le altre facce sono rettangoli che uniscono le due basi. Un solido così è un **prisma**. Una scatola è un prisma che ha per basi due rettangoli. Una tenda e una barra di cioccolato con un triangolo a ogni estremità sono prismi triangolari.

Ora guarda gli ultimi due. Ognuno ha una faccia in basso, la base, e tutte le altre facce sono triangoli che si incontrano in un vertice in alto. Un solido così è una **piramide**. Le piramidi d'Egitto hanno per base un quadrato, quindi sono piramidi quadrangolari.

::: figure fig:nets-solids {fig=s7-nets-solids width=1}
Quattro solidi con facce piane. (a) Un prisma triangolare. (b) Un prisma esagonale, con un esagono a ogni estremità. (c) Una piramide quadrangolare. (d) Una piramide triangolare.
:::

Un prisma o una piramide prende il nome dalla forma della sua base: un prisma triangolare, un prisma esagonale, una piramide quadrangolare. Un cilindro non è un prisma e un cono non è una piramide, perché hanno una superficie curva.

## Una tabella per contare

Conta le facce, i vertici e gli spigoli dei solidi nella @fig:nets-solids. Conta anche gli spigoli tratteggiati. I numeri sono nella tabella.

| Solido | Facce | Vertici | Spigoli |
| --- | --- | --- | --- |
| cubo | 6 | 8 | 12 |
| prisma triangolare | 5 | 6 | 9 |
| prisma esagonale | 8 | 12 | 18 |
| piramide quadrangolare | 5 | 5 | 8 |
| piramide triangolare | 4 | 4 | 6 |

Per un prisma c'è un modo veloce per contare.

::: proposition prop:nets-prism (Le parti di un prisma)
Un prisma con le basi di $n$ lati ha $n + 2$ facce, $2 \times n$ vertici e $3 \times n$ spigoli.
:::

::: proof (Perché funziona)
C'è un rettangolo per ogni lato della base, quindi ci sono $n$ rettangoli. Con le due basi, le facce sono $n + 2$. Ogni base ha $n$ vertici, e il prisma non ha altri vertici, quindi ne ha $2 \times n$. Ogni base ha $n$ spigoli. C'è anche uno spigolo da ogni vertice di una base al vertice dell'altra, quindi altri $n$. In tutto sono $n + n + n = 3 \times n$ spigoli.
:::

Per il prisma esagonale, $n = 6$. Ha $6 + 2 = 8$ facce, 12 vertici e 18 spigoli, come nella tabella. Allo stesso modo, una piramide con $n$ lati alla base ha $n + 1$ facce, $n + 1$ vertici e $2 \times n$ spigoli. La dimostrazione è negli esercizi.

## Una regolarità da trovare

Prendi il numero di facce in una riga della tabella. Aggiungi il numero di vertici, e togli il numero di spigoli. Per il cubo, $6 + 8 - 12 = 2$. Per la piramide quadrangolare, $5 + 5 - 8 = 2$. Prova con le altre righe. Ottieni sempre 2.

È vero per ogni solido con facce piane e senza buchi. Si chiama formula di Eulero [@richeson2008]. Non la dimostriamo in questo libro, ma puoi usarla per controllare un conto.

::: check chk:nets-parts
1. Quante facce, vertici e spigoli ha un prisma triangolare? Controlla la tua risposta con la formula di Eulero.
2. Un prisma ha le basi con 5 lati. Quante facce, vertici e spigoli ha?
3. Una piramide ha una base con 8 lati. Quante facce ha?
4. Kim dice che una scatola ha 6 facce, 8 vertici e 14 spigoli. Usa la formula di Eulero per dimostrare che si sbaglia.
:::
