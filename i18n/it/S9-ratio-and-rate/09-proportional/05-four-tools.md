---
title: Quattro punti di vista su una stessa relazione
source: content/S9-ratio-and-rate/09-proportional/05-four-tools.md
source_hash: "f1760475"
translator: agent
reviewed_by: ""
---

Una relazione di proporzionalità diretta si può raccontare a parole, mettere in una tabella, disegnare come grafico o scrivere come equazione. Ogni punto di vista mostra le stesse coppie. In un problema, scegli quello che rende più breve il passo che ti serve.

## Una relazione, quattro punti di vista

Un ciclista va a una velocità costante di 15 km all'ora. La @fig:prp-four mostra questa relazione da quattro punti di vista.

::: figure fig:prp-four {fig=s9-prp-four width=1}
Una relazione da quattro punti di vista. A parole: 15 km per ogni ora. In una tabella: le coppie $(1, 15)$, $(2, 30)$, $(3, 45)$ e $(4, 60)$. Come equazione: $d = 15 \times t$. Come grafico: una retta che passa per l'origine e per $(1, 15)$.
:::

La costante $k = 15$ si ritrova ogni volta. A parole è il valore unitario. Nella tabella è il valore $y \div x$ di ogni colonna. Nell'equazione è il numero che moltiplica $x$. Sul grafico è l'altezza della retta sopra $x = 1$.

| da | per trovare $k$ | che cosa vedi |
| --- | --- | --- |
| parole | la quantità per un'unità | «15 km per ogni ora» |
| tabella | $y \div x$ in una colonna qualsiasi | $30 \div 2 = 15$ |
| equazione | il numero davanti a $x$ | $d = 15 \times t$ |
| grafico | l'altezza per $x = 1$, oppure $y \div x$ in un punto qualsiasi | $(1, 15)$ |

## Stesse coppie, figure diverse

Una doppia retta dei numeri e un grafico mostrano le stesse coppie. Su una doppia retta dei numeri, ogni coppia è una tacca sulla retta superiore sopra una tacca sulla retta inferiore. Su un grafico, ogni coppia è un punto. La @fig:prp-same-pairs mostra le coppie del ciclista nei due modi.

::: figure fig:prp-same-pairs {fig=s9-prp-same-pairs width=1}
Le coppie del ciclista in due figure. (a) Una doppia retta dei numeri con 0, 1, 2 e 4 ore sopra 0, 15, 30 e 60 km. (b) Le stesse coppie come punti su una griglia. Passi uguali sulla retta superiore corrispondono a passi uguali sulla retta inferiore, e sul grafico a passi orizzontali uguali corrispondono salite uguali.
:::

Quindi per una proporzionalità diretta funzionano tutti gli strumenti di questo volume: una tabella dei rapporti, una doppia retta dei numeri, il valore unitario, l'equazione e il grafico. La regola della @prop:dnl-same-ratio e la regola $y = k \times x$ dicono la stessa cosa.

## Risolvere con i quattro punti di vista

::: example ex:prp-fuel (Carburante per un viaggio)
Un'auto consuma 6 L di carburante ogni 100 km, a ritmo costante. Quanto carburante consuma per 350 km? Quanta strada fa con 45 L?

Il carburante è proporzionale alla distanza. Con l'equazione: $k = 6 \div 100 = 0.06$ L per ogni km, quindi il carburante è $f = 0.06 \times d$. Per 350 km, $f = 0.06 \times 350 = 21$ L. Per 45 L, $d = 45 \div 0.06 = 750$ km.

Con la tabella: 100 km e 6 L. Moltiplica entrambi per 3.5: 350 km e 21 L. Per arrivare a 45 L moltiplica 6 L per 7.5, quindi la distanza è $7.5 \times 100 = 750$ km.
:::

::: example ex:prp-table-gaps (Completa una tabella)
$y$ è proporzionale a $x$. Completa la tabella: $x$ è 2, 5, ?, 12 e $y$ è 7, ?, 28, ?.

$k = 7 \div 2 = 3.5$. Per $x = 5$, $y = 3.5 \times 5 = 17.5$. Per $y = 28$, $x = 28 \div 3.5 = 8$. Per $x = 12$, $y = 3.5 \times 12 = 42$.
:::

::: example ex:prp-story (Scrivi una storia)
Scrivi una storia per l'equazione $y = 2.5 \times x$.

Una storia: una bottiglia contiene 2.5 L di succo, $x$ è il numero di bottiglie e $y$ è il numero di litri di succo. 4 bottiglie contengono $2.5 \times 4 = 10$ L. Un'altra storia: un'auto percorre 2.5 km ogni minuto.
:::

::: pitfall pit:prp-graph-scale (Leggere le scale di un grafico)
Leo legge il punto $(2, 30)$ su un grafico e dice che $k = 2 \div 30$. Ha diviso $x$ per $y$. La costante di $y$ rispetto a $x$ è $y \div x = 30 \div 2 = 15$. Controlla l'ordine di grandezza: la retta sale di 15 per ogni passo di 1 in orizzontale, quindi $k$ è 15, non un numero piccolo.
:::

::: check chk:prp-four
1. Un negozio vende stoffa a 8 al metro. Scrivi l'equazione, fai una tabella per 1, 2, 5 e 10 m, e di' dove passa la retta del grafico sopra 1 m.
2. $y$ è proporzionale a $x$, e $y = 12$ quando $x = 16$. Completa una tabella per $x = 4$, 8, 20 e 40.
3. Scrivi una storia per $y = 0.5 \times x$.
:::
