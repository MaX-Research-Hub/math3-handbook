---
title: Tasso, tempo e capitale
source: content/S9-ratio-and-rate/08-simple-interest/03-rate-time-principal.md
source_hash: "8447bbd3"
translator: agent
reviewed_by: ""
---

La formula $I = P \times \tfrac{r}{100} \times t$ mette in relazione quattro numeri: l'interesse, il capitale, il tasso e il tempo. Se conosci tre di questi, puoi trovare il quarto. I problemi di questa sezione chiedono proprio questo.

## Trovare il tasso

Una banca paga 90 di interesse in un anno su 1500. Qual è il tasso? Il tasso dice che percentuale di 1500 è 90. La @fig:sint-find-rate lo trova con una doppia retta dei numeri.

::: figure fig:sint-find-rate {fig=s9-sint-find-rate width=1}
Trovare il tasso. L'1% di 1500 è 15. L'interesse, 90, sono 6 passi da 15, quindi è il 6% del capitale.
:::

Con la @prop:pct-what: $\tfrac{90}{1500} \times 100 = 6$, quindi il tasso è il 6% all'anno. Quando il tempo è più di un anno, prima dividi l'interesse per il tempo, così hai l'interesse di un anno.

::: proposition prop:sint-unknowns (Il tasso, il tempo e il capitale)
Sia $I$ l'interesse semplice su un capitale $P$ al tasso dell'$r$ % annuo per $t$ anni, con $P$, $r$ e $t$ diversi da 0. Allora
$$r = \frac{100 \times I}{P \times t}, \qquad t = \frac{100 \times I}{P \times r}, \qquad P = \frac{100 \times I}{r \times t}.$$
:::

::: proof
Per la @prop:sint-formula, $I = P \times \tfrac{r}{100} \times t$. Moltiplichiamo entrambi i membri per 100: $100 \times I = P \times r \times t$. Per trovare $r$, dividiamo entrambi i membri per $P \times t$. Per trovare $t$, dividiamo entrambi i membri per $P \times r$. Per trovare $P$, dividiamo entrambi i membri per $r \times t$.
:::

Non serve imparare a memoria le tre formule. Parti da $100 \times I = P \times r \times t$ e dividi per i due numeri che conosci.

::: example ex:sint-find-rate (Il tasso di un prestito)
Un prestito di 2000 per 3 anni costa 360 di interesse semplice. Qual è il tasso?

L'interesse per un anno è $360 \div 3 = 120$. E $\tfrac{120}{2000} \times 100 = 6$. Il tasso è il 6% all'anno. Con la formula della @prop:sint-unknowns: $r = \tfrac{100 \times 360}{2000 \times 3} = \tfrac{36{,}000}{6000} = 6$.
:::

## Trovare il tempo

Mai risparmia 800 al 5% annuo. Quanti anni servono per arrivare a 1000? L'interesse per un anno è il 5% di 800, cioè 40. Servono $1000 - 800 = 200$ di interesse. La @fig:sint-find-time conta gli anni.

::: figure fig:sint-find-time {fig=s9-sint-find-time width=1}
Trovare il tempo. Ogni anno si aggiungono 40. Da 800 a 1000 ci sono 5 passi da 40, quindi servono 5 anni.
:::

In un solo passo: $t = \tfrac{100 \times 200}{800 \times 5} = \tfrac{20{,}000}{4000} = 5$ anni.

::: example ex:sint-double (Quanto tempo per raddoppiare)
Quanti anni servono a una somma per raddoppiare al 4% annuo, con interesse semplice?

Per raddoppiare, la somma deve produrre un interesse uguale al capitale: $I = P$. Ogni anno si aggiunge il 4% di $P$. Quindi servono $100 \div 4 = 25$ anni. La risposta non dipende dal capitale.
:::

## Trovare il capitale

Leo vuole un interesse di 150 in 3 anni al 5% annuo. Quanto deve mettere in banca? L'interesse per un anno è $150 \div 3 = 50$. E 50 è il 5% del capitale. Per la @prop:pct-whole, il capitale è $50 \times \tfrac{100}{5} = 1000$.

::: example ex:sint-find-principal (Quanto mettere in banca)
Una famiglia vuole 600 di interesse ogni anno da una banca che paga il 3% annuo. Quanto deve mettere in banca?

600 è il 3% del capitale. L'1% è $600 \div 3 = 200$, quindi il 100% è $100 \times 200 = 20{,}000$. La famiglia deve mettere in banca $20{,}000$.
:::

::: pitfall pit:sint-time-first (Usa l'interesse di un anno)
Un prestito di 1000 costa 240 di interesse in 4 anni. Leo dice che il tasso è $\tfrac{240}{1000} \times 100 = 24$ %. Ma 240 è l'interesse per 4 anni, e il tasso si riferisce a un anno solo. L'interesse per un anno è $240 \div 4 = 60$, quindi il tasso è il 6% all'anno.
:::

::: check chk:sint-unknowns
1. 2500 produce 300 di interesse semplice in 4 anni. Trova il tasso.
2. Quanti anni servono a 1200 al 5% annuo per produrre 240 di interesse semplice?
3. Quale capitale produce 90 di interesse semplice in 2 anni al 3% annuo?
:::
