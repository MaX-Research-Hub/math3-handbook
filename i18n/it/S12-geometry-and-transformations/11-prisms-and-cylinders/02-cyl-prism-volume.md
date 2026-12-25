---
title: Il volume di un prisma
source: content/S12-geometry-and-transformations/11-prisms-and-cylinders/02-cyl-prism-volume.md
source_hash: "12f66556"
translator: agent
reviewed_by: ""
---

In S7, Capitolo 10, hai riempito un parallelepipedo rettangolo con strati di cubi. In questa sezione tagli i parallelepipedi in pezzi e trovi il volume di ogni prisma retto a partire dal volume di un parallelepipedo rettangolo.

## Un parallelepipedo rettangolo, strato per strato

Ricorda la regola per un parallelepipedo rettangolo con lunghezza $l$, larghezza $w$ e altezza $h$. La faccia inferiore ha area $lw$, quindi uno strato di cubi unitari contiene $lw$ cubi, e il parallelepipedo contiene $h$ strati così. Quindi il volume del parallelepipedo è
$$V = lwh = (\text{area della base}) \times (\text{altezza}).$$
Un parallelepipedo rettangolo è un prisma con base un rettangolo. Ora mostriamo che la stessa regola vale quando la base è un triangolo o qualsiasi altro poligono.

## Metà di un parallelepipedo

Prendi un parallelepipedo rettangolo lungo 4 cm, largo 3 cm e alto 2 cm, come nella @fig:cyl-half-box. Taglialo con un piano verticale passante per una diagonale della faccia inferiore. Il taglio scende anche per una diagonale della faccia superiore e divide il parallelepipedo in due pezzi.

::: figure fig:cyl-half-box {fig=s12-cyl-half-box width=0.8}
(a) Un parallelepipedo rettangolo lungo 4 cm, largo 3 cm e alto 2 cm, tagliato da un piano verticale passante per una diagonale della base. (b) I due pezzi sono prismi con un triangolo rettangolo come base, e sono uguali.
:::

Ogni pezzo è un prisma con un triangolo rettangolo come base. I due pezzi sono uguali: un mezzo giro attorno alla retta verticale per il centro del parallelepipedo porta un pezzo sull'altro. Quindi ogni pezzo ha metà del volume del parallelepipedo:
$$V = \frac{4 \times 3 \times 2}{2} = 12\ \text{cm}^3.$$
La base di ogni pezzo è un triangolo rettangolo con cateti 4 cm e 3 cm, quindi $B = \frac{4 \times 3}{2} = 6\ \text{cm}^2$, e l'altezza è 2 cm. Il prodotto $Bh = 6 \times 2 = 12$ dà lo stesso volume. La regola «base per altezza» è vera per questi due prismi.

Lo stesso taglio funziona per ogni parallelepipedo rettangolo. Un parallelepipedo con base $a$ per $b$ e altezza $h$ dà due prismi con base un triangolo rettangolo. Ognuno ha volume $\frac{abh}{2} = \frac{ab}{2} \times h$, e $\frac{ab}{2}$ è l'area del triangolo.

## Qualsiasi triangolo, qualsiasi poligono

Ora prendi un triangolo $ABC$ che non è rettangolo. Scegli il lato più lungo come $AB$ e traccia l'altezza $CD$ da $C$ ad $AB$, come nella @fig:cyl-cut-base (a). I due angoli in $A$ e $B$ sono allora minori di $90^\circ$, quindi il piede $D$ sta tra $A$ e $B$. L'altezza divide il triangolo in due triangoli rettangoli.

::: figure fig:cyl-cut-base {fig=s12-cyl-cut-base width=0.8}
(a) L'altezza $CD$ divide il triangolo $ABC$ in due triangoli rettangoli. Ogni triangolo rettangolo è metà di un rettangolo (tratteggiato). (b) Due diagonali da un vertice dividono un pentagono in tre triangoli.
:::

Costruisci un prisma retto sul triangolo $ABC$ e taglialo con il piano verticale passante per $CD$. Ottieni due prismi retti, ciascuno con base un triangolo rettangolo. Ogni poligono può essere diviso in triangoli nello stesso modo, come nella @fig:cyl-cut-base (b). Con questi tagli dimostriamo la regola per ogni prisma retto.

::: theorem thm:cyl-prism-volume (Il volume di un prisma retto)
Per un prisma retto con area della base $B$ e altezza $h$, il **volume del prisma** è
$$V = Bh.$$
:::

::: proof
Sia prima la base un triangolo rettangolo con cateti $a$ e $b$. Due di questi prismi formano un parallelepipedo rettangolo $a$ per $b$ per $h$, quindi il prisma ha volume $\frac{abh}{2}$. La sua base ha area $B = \frac{ab}{2}$, quindi $V = Bh$.

Sia ora la base un triangolo qualsiasi. L'altezza relativa al lato più lungo lo divide in due triangoli rettangoli con aree $B_1$ e $B_2$, quindi $B = B_1 + B_2$. Il piano verticale per questa altezza divide il prisma in due prismi di altezza $h$. Per il primo passo i loro volumi sono $B_1 h$ e $B_2 h$, quindi
$$V = B_1 h + B_2 h = (B_1 + B_2)h = Bh.$$

Infine sia la base un poligono qualsiasi. Dividilo in triangoli con aree $B_1, B_2, \ldots, B_k$. I piani verticali lungo i tagli dividono il prisma in prismi triangolari di altezza $h$. Sommiamo i loro volumi: $V = B_1 h + \cdots + B_k h = (B_1 + \cdots + B_k)h = Bh$.
:::

La dimostrazione usa due fatti sul volume che conosci da S7. Solidi uguali hanno volumi uguali. Se tagli un solido in pezzi, i volumi dei pezzi si sommano al volume del solido.

::: example ex:cyl-tent (Una tenda)
Una tenda è un prisma sdraiato sul fianco. La faccia anteriore è un triangolo largo 2 m alla base e alto 1.5 m, e la tenda è lunga 2.5 m. La base è il triangolo anteriore, con area
$$B = \frac{2 \times 1.5}{2} = 1.5\ \text{m}^2.$$
L'altezza del prisma è la lunghezza della tenda, quindi $V = 1.5 \times 2.5 = 3.75\ \text{m}^3$. La tenda contiene $3750$ litri d'aria.
:::

::: example ex:cyl-pool (Una piscina)
La piscina della @fig:cyl-pool è lunga 25 m e larga 10 m. La profondità dell'acqua è 1 m a un'estremità e 3 m all'altra, e il fondo ha pendenza costante. L'acqua è un prisma sdraiato sul fianco. La sua base è il trapezio sul lato lungo della piscina, con lati paralleli 1 m e 3 m e distanza 25 m tra loro. In S7, Capitolo 7, l'area di un trapezio è «metà della somma dei lati paralleli per la distanza tra loro»:
$$B = \frac{1 + 3}{2} \times 25 = 50\ \text{m}^2.$$
L'altezza del prisma è la larghezza della piscina, quindi $V = 50 \times 10 = 500\ \text{m}^3$. Sono $500\,000$ litri d'acqua.
:::

::: figure fig:cyl-pool {fig=s12-cyl-pool width=0.8}
L'acqua di una piscina lunga 25 m e larga 10 m. La profondità dell'acqua è 1 m all'estremità sinistra e 3 m all'estremità destra. L'acqua è un prisma con base un trapezio. Le profondità sono disegnate due volte più grandi delle lunghezze, così che la pendenza si veda.
:::

::: example ex:cyl-bar-length (Una lunghezza mancante)
Una barretta di cioccolato è un prisma a base triangolare. L'area della base è $6\ \text{cm}^2$, e la barretta ha volume $120\ \text{cm}^3$. Quanto è lunga la barretta? Chiama la lunghezza $h$. Allora $6h = 120$, quindi $h = 20$ cm.
:::

::: pitfall pit:cyl-half (Dimenticare la metà)
Sara trova il volume della tenda dell'@ex:cyl-tent come $2 \times 1.5 \times 2.5$ e ottiene $7.5\ \text{m}^3$. Ha dimenticato il fattore $\frac{1}{2}$ nell'area del triangolo. Il suo numero è il volume di un parallelepipedo rettangolo attorno alla tenda, che è il doppio della tenda.
:::

::: pitfall pit:cyl-which-height (Due altezze)
Un prisma triangolare ha due altezze diverse: l'altezza del triangolo di base e l'altezza del prisma, che è la distanza tra le basi. Usa l'altezza del triangolo per trovare $B$, e l'altezza del prisma per trovare $V = Bh$.
:::

::: check chk:cyl-prism-volume
1. Un prisma ha per base un triangolo rettangolo con cateti 5 cm e 8 cm, ed è lungo 12 cm. Trova il suo volume.
2. Un prisma ha base di area $35\ \text{cm}^2$ e volume $280\ \text{cm}^3$. Quanto è alto?
3. Perché abbiamo scelto il lato più lungo del triangolo nella dimostrazione del @thm:cyl-prism-volume?
:::
