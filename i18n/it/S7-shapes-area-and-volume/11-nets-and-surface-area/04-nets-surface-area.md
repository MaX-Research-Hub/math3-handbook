---
title: L'area della superficie
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/04-nets-surface-area.md
source_hash: "4d7e713f"
translator: agent
reviewed_by: ""
---

Quanto cartoncino serve per fare una scatola? Quanta carta serve per coprire un regalo? Lo sviluppo aiuta, perché mostra ogni faccia una volta sola.

## Somma le facce

L'**area della superficie** di un solido è l'area di tutte le sue facce messe insieme. È l'area del suo sviluppo. Si misura in unità quadrate, come $\text{cm}^2$ o $\text{m}^2$, come qualsiasi altra area.

::: example ex:nets-cube-squares (Un cubo con spigoli di 3 cm)
Guarda la @fig:nets-cube-grid. Ogni faccia del cubo è un quadrato di 3 cm per 3 cm, quindi ha un'area di $3 \times 3 = 9\ \text{cm}^2$. Il cubo ha 6 facce, quindi l'area della superficie è $6 \times 9 = 54\ \text{cm}^2$.
:::

::: figure fig:nets-cube-grid {fig=s7-nets-cube-grid width=0.4}
Un cubo con spigoli di 3 cm. Ogni faccia è divisa in 9 quadratini di 1 cm per 1 cm.
:::

## L'area della superficie di una scatola

Una scatola ha tre coppie di facce, come nella @fig:nets-pairs. Supponi che la scatola sia lunga $l$, larga $w$ e alta $h$. La faccia sopra e quella sotto sono $l$ per $w$. Quella davanti e quella dietro sono $l$ per $h$. Quelle a sinistra e a destra sono $w$ per $h$.

::: figure fig:nets-pairs {fig=s7-nets-pairs width=1}
La stessa scatola tre volte, lunga $l$, larga $w$ e alta $h$. (a) Sono colorate le facce sopra e sotto. (b) Sono colorate le facce davanti e dietro. (c) Sono colorate le facce a sinistra e a destra.
:::

::: proposition prop:nets-box-surface (L'area della superficie di una scatola)
L'area della superficie di una scatola lunga $l$, larga $w$ e alta $h$ è
$$2 \times (l \times w + l \times h + w \times h).$$
Per un cubo di spigolo $a$ è $6 \times a \times a$.
:::

::: proof (Perché funziona)
Le sei facce della scatola sono rettangoli, e ogni coppia ha due facce uguali. Una faccia di ogni coppia ha area $l \times w$, $l \times h$ oppure $w \times h$ (Capitolo 6). La somma di queste tre aree è metà dell'area totale, quindi la moltiplichiamo per 2. Per un cubo, tutte e tre le misure sono $a$, e $2 \times (a \times a + a \times a + a \times a) = 6 \times a \times a$.
:::

::: example ex:nets-box-surface (La scatola della @fig:nets-box-net)
La scatola è lunga 6 cm, larga 4 cm e alta 2 cm. La faccia sopra è $6 \times 4 = 24\ \text{cm}^2$, quella davanti è $6 \times 2 = 12\ \text{cm}^2$ e quella di lato è $4 \times 2 = 8\ \text{cm}^2$. Insieme fanno $24 + 12 + 8 = 44\ \text{cm}^2$. L'area della superficie è $2 \times 44 = 88\ \text{cm}^2$.
:::

::: pitfall pit:nets-units (Unità quadrate, non unità cubiche)
Kim calcola l'area della superficie della scatola e scrive $88\ \text{cm}^3$. Ma è un'area. Conta i quadratini che coprono l'esterno, quindi la sua unità è $\text{cm}^2$. Il volume della scatola conta i cubetti piccoli che la riempiono (Capitolo 10), e la sua unità è $\text{cm}^3$. Per questa scatola, il volume è $6 \times 4 \times 2 = 48\ \text{cm}^3$, un numero diverso con un'unità diversa.
:::

## Prismi e piramidi

Per un prisma o una piramide, trova dallo sviluppo l'area di ogni faccia e somma.

::: example ex:nets-tent (La tenda della @fig:nets-prism-net)
Ogni base è un triangolo con base 6 cm e altezza 4 cm, quindi la sua area è $6 \times 4 \div 2 = 12\ \text{cm}^2$. Le due basi danno $24\ \text{cm}^2$. I tre rettangoli formano un rettangolo lungo 8 cm e largo 16 cm, che è $8 \times 16 = 128\ \text{cm}^2$. L'area della superficie è $24 + 128 = 152\ \text{cm}^2$.
:::

::: example ex:nets-pyramid (La piramide della @fig:nets-pyramid-net)
La base è un quadrato con area $6 \times 6 = 36\ \text{cm}^2$. Ogni triangolo ha base 6 cm e altezza 5 cm, quindi la sua area è $6 \times 5 \div 2 = 15\ \text{cm}^2$. I quattro triangoli danno $4 \times 15 = 60\ \text{cm}^2$. L'area della superficie è $36 + 60 = 96\ \text{cm}^2$.
:::

::: pitfall pit:nets-which-height (Usa l'altezza del triangolo)
Per le facce di una piramide, usa l'altezza di ogni triangolo, che dal centro del lato di base sale lungo la faccia fino alla punta. Non usare l'altezza della piramide, che dal centro della base sale diritta fino alla punta. La piramide della @fig:nets-pyramid-net è alta solo 4 cm, ma ogni triangolo ha altezza 5 cm.
:::

Per una lattina, somma i due cerchi e l'etichetta. Una lattina di raggio 4 cm e altezza 10 cm ha due cerchi di $3.14 \times 4 \times 4 = 50.24\ \text{cm}^2$ ciascuno (Capitolo 9). La sua etichetta è $25.12 \times 10 = 251.2\ \text{cm}^2$. L'area della superficie è $50.24 + 50.24 + 251.2 = 351.68\ \text{cm}^2$.

::: check chk:nets-surface
1. Trova l'area della superficie di un cubo con spigoli di 5 cm.
2. Trova l'area della superficie di una scatola lunga 10 cm, larga 5 cm e alta 4 cm.
3. Una piramide quadrangolare ha una base con lati di 4 cm. Ogni triangolo ha altezza 3 cm. Trova l'area della sua superficie.
4. L'area della superficie di un cubo è $150\ \text{cm}^2$. Quanto è lungo ogni spigolo?
:::
