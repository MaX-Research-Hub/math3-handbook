---
title: Percentuali, frazioni e decimali
source: content/S9-ratio-and-rate/06-percent/02-percent-fraction-decimal.md
source_hash: "e73d61b8"
translator: agent
reviewed_by: ""
---

Una percentuale, una frazione e un decimale sono tre modi di scrivere una parte di un intero. Tre quarti di una torta, il 75% della torta e 0.75 della torta sono la stessa quantità di torta.

## Da una forma all'altra

Una percentuale $p\,\%$ è il rapporto $p : 100$, quindi come parte di un intero è la frazione $\tfrac{p}{100}$.

::: proposition prop:pct-fraction (Percentuali come frazioni e decimali)
La percentuale $p\,\%$ è la frazione $\tfrac{p}{100}$ dell'intero, e il suo decimale è $p \div 100$. Una parte che è la frazione $q$ dell'intero è il $(q \times 100)\,\%$ dell'intero.
:::

::: proof
La parte è il $p\,\%$ dell'intero, quindi la parte e l'intero sono nel rapporto $p : 100$. Come nella @prop:rat-part-to-whole, pensiamo alla parte come a $p$ caselle uguali e al resto come a $100 - p$ caselle. L'intero è $p + (100 - p) = 100$ caselle, quindi la parte è $\tfrac{p}{100}$ dell'intero. Una frazione con denominatore 100 è il decimale $p \div 100$. Per la seconda affermazione, la parte è $q = \tfrac{q \times 100}{100}$ dell'intero. Per la prima affermazione, è il $(q \times 100)\,\%$.
:::

Quindi il 75% è $\tfrac{75}{100} = \tfrac{3}{4}$, cioè 0.75. Nel verso opposto, $\tfrac{2}{5}$ è $\tfrac{2}{5} \times 100 = 40$ %, e 0.08 è $0.08 \times 100 = 8$ %. La @fig:pct-three-forms mostra le tre forme su una stessa barra.

::: figure fig:pct-three-forms {fig=s9-pct-three-forms width=1}
Una barra che rappresenta l'intero, con le percentuali sopra e i decimali sotto. La parte colorata è il 75% della barra. È anche 0.75 della barra, ed è 3 dei 4 quarti uguali, quindi è $\tfrac{3}{4}$ della barra.
:::

Per trasformare una percentuale in un decimale, dividi per 100: sposta la virgola di due posti verso sinistra. Quindi il 37% è 0.37, il 5% è 0.05 e il 120% è 1.2. Per trasformare un decimale in una percentuale, moltiplica per 100: 0.6 è 60% e 0.025 è 2.5%.

## Percentuali di riferimento

Alcune percentuali compaiono così spesso che conviene sapere a memoria le loro frazioni. La @fig:pct-fractions ne mostra tre.

::: figure fig:pct-fractions {fig=s9-pct-fractions width=1}
Tre frazioni su una griglia di 100 caselle. (a) Metà della griglia sono 50 caselle, quindi $\tfrac{1}{2} = 50$ %. (b) Un quarto sono 25 caselle, quindi $\tfrac{1}{4} = 25$ %. (c) Un decimo sono 10 caselle, quindi $\tfrac{1}{10} = 10$ %.
:::

| Percentuale | Frazione | Decimale |
| --- | --- | --- |
| 1% | $\tfrac{1}{100}$ | 0.01 |
| 5% | $\tfrac{1}{20}$ | 0.05 |
| 10% | $\tfrac{1}{10}$ | 0.1 |
| 20% | $\tfrac{1}{5}$ | 0.2 |
| 25% | $\tfrac{1}{4}$ | 0.25 |
| 50% | $\tfrac{1}{2}$ | 0.5 |
| 75% | $\tfrac{3}{4}$ | 0.75 |
| 100% | 1 | 1 |

Alcune frazioni non danno una percentuale intera. Un terzo è $\tfrac{1}{3} \times 100 = 33\tfrac{1}{3}$ %, e due terzi sono $66\tfrac{2}{3}$ %. Puoi arrotondare a 33.3% e 66.7% quando basta una cifra decimale.

::: example ex:pct-convert (Tre forme)
Scrivi $\tfrac{7}{20}$ come percentuale e come decimale. Scrivi 64% come frazione ridotta ai minimi termini.

$\tfrac{7}{20} = \tfrac{7 \times 5}{20 \times 5} = \tfrac{35}{100}$, quindi è 35% e 0.35. Poi, il 64% è $\tfrac{64}{100}$. Dividi numeratore e denominatore per 4: ottieni $\tfrac{16}{25}$.
:::

## Oltre 100 e sotto 1

Una percentuale può superare 100. In questo caso non confronta una parte con il suo intero, ma due quantità, e la prima è maggiore della seconda. Per esempio, un albero era alto 2 m e ora è alto 2.6 m. La nuova altezza è il 130% di quella vecchia, perché $2.6 : 2$ è lo stesso rapporto di $130 : 100$. La @fig:pct-over mostra il 130% come una griglia intera di 100 caselle più 30 caselle di una seconda griglia.

::: figure fig:pct-over {fig=s9-pct-over width=1}
Una percentuale oltre 100. (a) Una griglia intera è 100%. (b) Una seconda griglia con 30 caselle colorate è un altro 30%. Insieme fanno 130%, cioè la frazione $\tfrac{130}{100} = 1.3$.
:::

Una percentuale può anche essere minore di 1. Allora la parte è minore di una casella della griglia di 100. Per esempio, lo 0.5% è la metà dell'1%, cioè $\tfrac{0.5}{100} = \tfrac{1}{200}$ dell'intero, oppure 0.005.

::: pitfall pit:pct-half-percent (0.5% non è 50%)
Leo legge che lo 0.5% delle uova di una fornitura è rotto, e pensa che sia rotta la metà delle uova. È sbagliato. La metà delle uova è il 50%. Lo 0.5% è la metà dell'1%, quindi è 1 uovo ogni 200. Lo 0.5% è meno dell'1%: non è 0.5 dell'intero.
:::

::: check chk:pct-forms
1. Scrivi 45% come decimale e come frazione ridotta ai minimi termini.
2. Scrivi $\tfrac{3}{8}$ e 0.07 come percentuali.
3. Una pianta era alta 40 cm e ora è alta 50 cm. Che percentuale della vecchia altezza è la nuova altezza?
4. Scrivi 0.2% come decimale.
:::
