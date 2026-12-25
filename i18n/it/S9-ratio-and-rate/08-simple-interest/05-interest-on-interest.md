---
title: L'interesse sull'interesse
source: content/S9-ratio-and-rate/08-simple-interest/05-interest-on-interest.md
source_hash: "86b7c205"
translator: agent
reviewed_by: ""
---

Molte banche pagano l'interesse in un altro modo. Alla fine di ogni anno aggiungono l'interesse al capitale. L'anno dopo il tasso si applica alla nuova somma, più grande. Quindi anche l'interesse del primo anno produce interesse.

::: definition def:sint-compound (Interesse composto) {lean="none: the name of a kind of interest; the proposition of this section states the formula"}
L'**interesse composto** è l'interesse che alla fine di ogni anno si aggiunge al capitale, così l'interesse dell'anno dopo si calcola sul capitale e sull'interesse accumulato fino a quel momento.
:::

## Anno per anno

Mai risparmia $10{,}000$ al 10% l'anno, con interesse composto. Nel primo anno l'interesse è il 10% di $10{,}000$, cioè 1000, e Mai arriva a $11{,}000$. Nel secondo anno l'interesse è il 10% di $11{,}000$, cioè 1100, e arriva a $12{,}100$. Nel terzo anno l'interesse è il 10% di $12{,}100$, cioè 1210, e arriva a $13{,}310$. La @fig:sint-compound fa il confronto con l'interesse semplice.

::: figure fig:sint-compound {fig=s9-sint-compound width=1}
$10{,}000$ al 10% all'anno per 3 anni. L'interesse semplice (S) aggiunge 1000 ogni anno. L'interesse composto (C) aggiunge i 1000 sul capitale e anche il 10% dell'interesse già maturato: 100 nell'anno 2 e 210 nell'anno 3. Il blocco scuro è l'interesse sull'interesse.
:::

Ogni anno, la somma aumenta del 10%. Quindi ogni anno c'è un [[percent-increase|aumento percentuale]] con fattore 1.1 (@prop:pch-increase), e gli anni sono variazioni una di seguito all'altra (@prop:pch-row).

::: proposition prop:sint-compound (Interesse composto)
Un capitale $P$ produce interesse composto al tasso dell'$r$ % l'anno. Sia $m = 1 + \tfrac{r}{100}$. Allora il montante dopo $t$ anni interi è
$$A = P \times \underbrace{m \times m \times \cdots \times m}_{t \text{ fattori}},$$
che si scrive brevemente $P \times m^t$.
:::

::: proof
Ogni anno la somma aumenta dell'$r$ %. Per la @prop:pch-increase, la somma alla fine dell'anno è $m$ volte la somma all'inizio. Quindi dopo 1 anno il montante è $P \times m$, dopo 2 anni è $P \times m \times m$, e ogni anno successivo aggiunge un altro fattore $m$. Dopo $t$ anni ci sono $t$ fattori.
:::

Per Mai: $10{,}000 \times 1.1 \times 1.1 \times 1.1 = 10{,}000 \times 1.331 = 13{,}310$. L'interesse composto è $13{,}310 - 10{,}000 = 3310$. Con l'interesse semplice sarebbe $3 \times 1000 = 3000$.

::: example ex:sint-compound-small (Tre anni al 5%)
Leo risparmia 8000 al 5% l'anno per 3 anni. Confronta l'interesse composto con l'interesse semplice.

Il fattore è 1.05. Composto: $8000 \times 1.05 = 8400$, poi $8400 \times 1.05 = 8820$, poi $8820 \times 1.05 = 9261$. Semplice: l'interesse è 400 ogni anno, quindi $8000 + 3 \times 400 = 9200$. L'interesse composto dà $9261 - 9200 = 61$ in più.
:::

## Perché l'interesse composto rende di più

Nel primo anno i due tipi di interesse sono uguali. Dal secondo anno in poi, con l'interesse composto si guadagna anche sull'interesse già accumulato. La @fig:sint-square mostra due anni come area.

::: figure fig:sint-square {fig=s9-sint-square width=1}
Due anni di interesse composto come area; qui $r$ sta per la frazione $\tfrac{r}{100}$. Il quadrato di lato $1 + r$ è formato dal capitale 1, da due strisce $r$ (l'interesse sul capitale in ogni anno) e da un quadratino $r \times r$ (l'interesse sull'interesse del primo anno).
:::

::: proposition prop:sint-two-years (Due anni di interesse composto)
Un capitale $P$ rende l'$r$ % l'anno per 2 anni. Allora l'interesse composto supera l'interesse semplice di $P \times \left(\tfrac{r}{100}\right)^2$.
:::

::: proof
Sia $s = \tfrac{r}{100}$. Per la @prop:sint-compound, il montante composto è $P \times (1 + s) \times (1 + s)$. Per la proprietà distributiva, $(1 + s) \times (1 + s) = 1 + s + s + s \times s = 1 + 2 \times s + s^2$. Per la @prop:sint-formula, il montante semplice è $P \times (1 + 2 \times s)$. La differenza è $P \times s^2$.
:::

Per Mai, $P \times s^2 = 10{,}000 \times 0.1 \times 0.1 = 100$: il blocco scuro dell'anno 2 nella @fig:sint-compound. Con il passare degli anni la differenza cresce sempre più in fretta. La @fig:sint-compare mostra 1000 al 10% per 10 anni.

::: figure fig:sint-compare {fig=s9-sint-compare width=1}
1000 al 10% l'anno per 10 anni. Con l'interesse semplice i punti stanno su una retta, da 1000 a 2000. Con l'interesse composto ogni punto è 1.1 volte il precedente, quindi i punti seguono una curva che sale sempre di più. Dopo 10 anni il montante è circa 2594.
:::

Con l'interesse semplice, i 1000 crescono ogni anno di 100. Con l'interesse composto crescono ogni anno della stessa percentuale, quindi ogni anno di più. Al 10%, con l'interesse semplice i 1000 raddoppiano in 10 anni. Con l'interesse composto il montante è circa 1949 dopo 7 anni e circa 2144 dopo 8 anni, quindi raddoppiano nell'ottavo anno.

::: pitfall pit:sint-compound-add (Non sommare i tassi)
Leo dice che 3 anni al 10% con interesse composto danno il 30%. Questo è l'interesse semplice. I fattori si moltiplicano: $1.1 \times 1.1 \times 1.1 = 1.331$, quindi l'interesse composto è il 33.1% del capitale.
:::

::: check chk:sint-compound
1. Trova il montante di 5000 dopo 2 anni al 4% l'anno, con interesse composto e con interesse semplice.
2. Usa la @prop:sint-two-years per trovare la differenza nella domanda 1 senza calcolare i montanti.
3. L'interesse composto è mai minore dell'interesse semplice, a parità di capitale, tasso e durata? Spiega perché.
:::
