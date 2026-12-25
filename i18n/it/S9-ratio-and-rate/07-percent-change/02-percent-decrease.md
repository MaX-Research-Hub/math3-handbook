---
title: Diminuzione percentuale
source: content/S9-ratio-and-rate/07-percent-change/02-percent-decrease.md
source_hash: "26119364"
translator: agent
reviewed_by: ""
---

Un cappotto costa 80. Durante i saldi il negozio applica uno sconto del 20%. Quanto costa il cappotto in saldo? Anche qui il prezzo vecchio è l'intero, ma questa volta se ne toglie una parte. La @fig:pch-decrease mostra la variazione.

::: figure fig:pch-decrease {fig=s9-pch-decrease width=1}
80 diminuisce del 20%. La parte tratteggiata è il 20% di 80, cioè 16, e si toglie. Resta l'80% della barra, cioè $80 - 16 = 64$.
:::

## Il fattore di una diminuzione

::: definition def:pch-decrease (Diminuzione percentuale) {lean="none: the name of a change; the proposition of this section states the fact about the numbers"}
Una quantità ha una **diminuzione percentuale** del $p$ %, cioè diminuisce del $p$ %, quando ciò che perde è il $p$ % del suo valore vecchio. Qui $p$ è al massimo 100.
:::

::: proposition prop:pch-decrease (Il fattore di una diminuzione)
Una quantità $x$ diminuisce del $p$ %. Allora il suo nuovo valore è $\left(1 - \tfrac{p}{100}\right) \times x$. Quindi il fattore di una diminuzione del $p$ % è $1 - \tfrac{p}{100}$.
:::

::: proof
Ciò che si perde è $\tfrac{p}{100} \times x$ per la @prop:pct-of. Il nuovo valore è il valore vecchio senza la parte persa: $x - \tfrac{p}{100} \times x = \left(1 - \tfrac{p}{100}\right) \times x$, per la proprietà distributiva.
:::

Quindi il prezzo scontato del cappotto è $0.8 \times 80 = 64$. Il fattore di una diminuzione è minore di 1, e il fattore di un aumento è maggiore di 1. La @fig:pch-multipliers mette i due tipi di variazione sulla stessa retta delle percentuali.

::: figure fig:pch-multipliers {fig=s9-pch-multipliers width=1}
Variazioni su una retta delle percentuali del valore vecchio. Una diminuzione del 20% torna dal 100% all'80%: il fattore è 0.8. Un aumento del 35% va dal 100% al 135%: il fattore è 1.35.
:::

Una diminuzione del 100% non lascia niente, perché il fattore è $1 - 1 = 0$. Una diminuzione non può essere più del 100%, perché da una quantità non si può togliere più dell'intero.

## Sconti

Uno sconto è una diminuzione di un prezzo. Un negozio che fa uno sconto del 30% su un prezzo di 50 toglie il 30% di 50. La @fig:pch-discount mostra quanto paga il cliente e quanto risparmia.

::: figure fig:pch-discount {fig=s9-pch-discount width=1}
Uno sconto del 30% su un prezzo di 50. Il cliente paga il 70% del prezzo, cioè 35. La parte dal 70% al 100% è quello che risparmia, 15.
:::

Con il fattore: il cliente paga $0.7 \times 50 = 35$. Con due passi: il 30% di 50 è 15, e $50 - 15 = 35$. Il fattore dà subito il prezzo da pagare. I due passi danno anche il risparmio.

::: example ex:pch-sale (Un saldo in un negozio)
Un negozio applica il 15% di sconto su ogni prezzo. Un paio di scarpe costa 60 e una borsa costa 40. Quanto paga Mai per entrambi in saldo?

Il fattore è $1 - 0.15 = 0.85$. Le scarpe costano $0.85 \times 60 = 51$ e la borsa costa $0.85 \times 40 = 34$. Mai paga $51 + 34 = 85$. Si fa prima applicando lo sconto del 15% al totale: $0.85 \times 100 = 85$. Funziona perché $0.85 \times 60 + 0.85 \times 40 = 0.85 \times (60 + 40)$.
:::

::: example ex:pch-water (Uno stagno in estate)
Uno stagno contiene $12{,}000$ L di acqua. In una settimana calda perde l'8% dell'acqua. Quanta acqua resta?

Il fattore è $1 - 0.08 = 0.92$. L'acqua che resta è $0.92 \times 12{,}000 = 11{,}040$ L.
:::

::: pitfall pit:pch-subtract-percent (Non sottrarre la percentuale dal prezzo)
Una camicia costa 40 e lo sconto è del 25%. Leo scrive $40 - 25 = 15$. È sbagliato, perché il 25% non vuol dire 25 unità di prezzo. È un quarto del prezzo, cioè 10. Il prezzo scontato è $40 - 10 = 30$, oppure $0.75 \times 40 = 30$.
:::

::: check chk:pch-decrease
1. Fai diminuire 360 del 25%, in due passi e in un passo.
2. Scrivi il fattore di una diminuzione del 5%, del 40% e del 62%.
3. Una bicicletta costa 300 e il negozio fa uno sconto del 12%. Qual è il prezzo scontato e quanto si risparmia?
:::
