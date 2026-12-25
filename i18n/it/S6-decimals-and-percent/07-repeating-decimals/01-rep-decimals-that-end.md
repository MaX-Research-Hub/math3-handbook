---
title: I decimali che finiscono
source: content/S6-decimals-and-percent/07-repeating-decimals/01-rep-decimals-that-end.md
source_hash: "ed2f01fa"
translator: agent
reviewed_by: ""
---

Nel Capitolo 6 hai scoperto che $\frac{3}{4} = 3 \div 4 = 0.75$. La divisione in colonna ha dato un resto di 0 e il decimale è finito dopo due cifre. Quali frazioni si comportano così?

## Fai diventare il denominatore 10, 100 o 1000

Una frazione con denominatore 10, 100 o 1000 si scrive facilmente come decimale: $\frac{7}{10} = 0.7$, $\frac{35}{100} = 0.35$ e $\frac{375}{1000} = 0.375$. Un decimale come 0.75 o 0.375, con un'ultima cifra dopo la virgola, è un **decimale finito**.

Per scrivere $\frac{7}{20}$ come decimale, trova una frazione equivalente con denominatore 100. Chiediti: quale numero per 20 fa 100? La risposta è 5. Guarda la @fig:rep-power-of-ten.

::: figure fig:rep-power-of-ten {fig=s6-rep-power-of-ten width=1}
Due frazioni con un nuovo denominatore. A sinistra: $\frac{7}{20}$ per $\frac{5}{5}$ fa $\frac{35}{100} = 0.35$. A destra: $\frac{3}{8}$ per $\frac{125}{125}$ fa $\frac{375}{1000} = 0.375$. Sotto ogni frazione, il denominatore è scritto come prodotto di fattori piccoli.
:::

Per $\frac{3}{8}$, nessun numero naturale moltiplicato per 8 fa 10 o 100. Ma $8 \times 125 = 1000$, quindi $\frac{3}{8} = \frac{375}{1000} = 0.375$.

::: example ex:rep-twenty-fifths (Venticinquesimi)
Scrivi $\frac{9}{25}$ come decimale. Poiché $25 \times 4 = 100$, moltiplica il numeratore e il denominatore per 4: $\frac{9}{25} = \frac{36}{100} = 0.36$. Controlla con una divisione in colonna: $9 \div 25 = 0.36$.
:::

## Guarda i fattori

Perché 8 divide 1000, mentre 3 non divide né 10, né 100, né 1000? Guarda i fattori delle potenze di dieci:
$$10 = 2 \times 5, \qquad 100 = 2 \times 2 \times 5 \times 5, \qquad 1000 = 2 \times 2 \times 2 \times 5 \times 5 \times 5.$$
Ognuna è un prodotto di 2 e di 5, con tanti 2 quanti 5. Nella @fig:rep-power-of-ten, $20 = 2 \times 2 \times 5$ e $8 = 2 \times 2 \times 2$. Anche questi sono fatti solo di 2 e 5.

::: proposition prop:rep-ends (Frazioni che finiscono)
Se il denominatore di una frazione è un prodotto solo di 2 e 5, allora il decimale della frazione finisce.
:::

::: proof (Perché funziona)
Conta i 2 e i 5 nel denominatore. Se ci sono meno 5 che 2, moltiplica il numeratore e il denominatore per 5 finché sono tanti gli uni quanti gli altri. Se ci sono meno 2, moltiplica tutti e due per 2. Ora ogni 2 fa coppia con un 5, e $2 \times 5 = 10$. Quindi il nuovo denominatore è 10, 100, 1000 o una potenza di dieci più grande. Una frazione con un denominatore così è un decimale che finisce.
:::

Per $\frac{3}{8}$, il denominatore ha tre 2 e nessun 5. Moltiplichiamo per $5 \times 5 \times 5 = 125$, come nella @fig:rep-power-of-ten.

## Un test per il denominatore

La proposizione ci dà un test. Scrivi la frazione nella forma più semplice. Poi:

1. Dividi il denominatore per 2 più volte, finché il risultato è un numero naturale.
2. Poi dividi per 5 più volte, nello stesso modo.
3. Se arrivi a 1, il decimale finisce. Se ti fermi a un numero più grande di 1, il decimale non finisce.

L'ultima parte del punto 3 è vera, ma il suo motivo usa i numeri primi, che incontrerai in S10. Nella prossima sezione vedrai il motivo per il denominatore 3.

La @fig:rep-test mostra il test per i denominatori 40 e 12.

::: figure fig:rep-test {fig=s6-rep-test width=0.5}
Il test per 40 e per 12. Ogni freccia è una divisione. Il test su 40 arriva a 1. Il test su 12 si ferma a 3.
:::

::: example ex:rep-test (Il test per due frazioni)
Per $\frac{1}{40}$: $40 \div 2 = 20$, $20 \div 2 = 10$, $10 \div 2 = 5$, poi $5 \div 5 = 1$. Arriviamo a 1, quindi il decimale finisce: $\frac{1}{40} = \frac{25}{1000} = 0.025$.

Per $\frac{1}{12}$: $12 \div 2 = 6$, $6 \div 2 = 3$. Non possiamo dividere 3 per 2 né per 5, e $3 > 1$. Quindi il decimale di $\frac{1}{12}$ non finisce.
:::

La tabella mostra il test per i denominatori da 2 a 12.

| Denominatore | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Ultimo numero del test | 1 | 3 | 1 | 1 | 3 | 7 | 1 | 9 | 1 | 11 | 3 |
| Il decimale finisce? | sì | no | sì | sì | no | no | sì | no | sì | no | no |

::: pitfall pit:rep-simplest-first (Usa prima la forma più semplice)
Kim guarda $\frac{3}{12}$. Il test su 12 si ferma a 3, quindi dice che il decimale non finisce. Invece $\frac{3}{12} = \frac{1}{4} = 0.25$, e finisce. Il 3 del denominatore si semplifica con il numeratore. Scrivi sempre la frazione nella forma più semplice prima di usare il test.
:::

::: check chk:rep-ends
1. Scrivi $\frac{9}{20}$ e $\frac{3}{25}$ come decimali.
2. Usa il test. Il decimale di $\frac{1}{50}$ finisce? Il decimale di $\frac{1}{30}$ finisce?
3. Il decimale di $\frac{6}{15}$ finisce? Scrivi prima la frazione nella forma più semplice.
:::
