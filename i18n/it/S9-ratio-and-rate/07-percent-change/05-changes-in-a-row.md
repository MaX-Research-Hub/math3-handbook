---
title: Due variazioni di seguito
source: content/S9-ratio-and-rate/07-percent-change/05-changes-in-a-row.md
source_hash: "f10bc93d"
translator: agent
reviewed_by: ""
---

Una giacca costa 200. Il negozio aumenta il prezzo del 10%. Un mese dopo applica uno sconto del 10% sul nuovo prezzo. La giacca torna a costare 200? Molti pensano di sì. La @fig:pch-row mostra le due variazioni.

::: figure fig:pch-row {fig=s9-pch-row width=1}
La prima variazione è il 10% di 200, cioè 20, quindi il prezzo sale a 220. La seconda variazione è il 10% di 220, cioè 22, quindi il prezzo scende a 198. Il secondo intero è più grande, quindi la seconda variazione è maggiore.
:::

Il prezzo sale a $1.1 \times 200 = 220$. Poi diminuisce del 10% di 220, cioè di 22, e arriva a $220 - 22 = 198$. Le due variazioni hanno la stessa percentuale, ma non hanno lo stesso intero. Quindi non si annullano.

## I fattori si moltiplicano

::: proposition prop:pch-row (Due variazioni di seguito)
Una quantità cambia con il fattore $m$, e poi il nuovo valore cambia con il fattore $n$. Allora le due variazioni insieme hanno fattore $m \times n$.
:::

::: proof
Sia $x$ il primo valore. Dopo la prima variazione, il valore è $m \times x$. Dopo la seconda variazione, è $n \times (m \times x)$. Per le proprietà della moltiplicazione, $n \times (m \times x) = (m \times n) \times x$.
:::

Per la giacca, il fattore delle due variazioni è $1.1 \times 0.9 = 0.99$. Quindi il prezzo finale è il 99% del prezzo iniziale, $0.99 \times 200 = 198$. Le due variazioni insieme sono una diminuzione dell'1%.

::: example ex:pch-two-rises (Due aumenti)
L'affitto di un appartamento era 800. È aumentato del 5% un anno e del 10% l'anno dopo. Quant'è l'affitto ora, e qual è la variazione percentuale nei due anni?

Il fattore è $1.05 \times 1.1 = 1.155$. L'affitto ora è $1.155 \times 800 = 924$. La variazione percentuale è $1.155 - 1 = 0.155$, cioè il 15.5%. È più di $5 + 10 = 15$ %, perché il secondo aumento è il 10% di un affitto più grande.
:::

Quindi non puoi sommare le percentuali di variazioni una dopo l'altra. Ogni variazione ha il suo intero, il valore che la precede. Il prodotto dei fattori usa l'intero giusto per ogni variazione.

## Aumento e diminuzione della stessa percentuale

::: proposition prop:pch-up-down (Aumento e poi diminuzione della stessa percentuale)
Una quantità aumenta del $p$ % e poi diminuisce del $p$ %, con $p$ al massimo 100. Allora le due variazioni insieme sono una diminuzione del $\tfrac{p^2}{100}$ %. Lo stesso vale se la diminuzione viene prima.
:::

::: proof
Sia $r = \tfrac{p}{100}$. I fattori sono $1 + r$ e $1 - r$. Per la @prop:pch-row, le due variazioni hanno fattore $(1 + r) \times (1 - r) = 1 - r + r - r^2 = 1 - r^2$. Quindi il valore perde una parte uguale a $r^2 = \tfrac{p^2}{100^2}$, cioè il $\tfrac{p^2}{100}$ %. Il prodotto $(1 - r) \times (1 + r)$ è lo stesso numero, quindi l'ordine non conta.
:::

Per $p = 10$ si perde il $\tfrac{100}{100} = 1$ %, come con la giacca. Per $p = 50$ si perde il $\tfrac{2500}{100} = 25$ %: un prezzo di 100 sale a 150 e poi scende a 75. La @fig:pch-square mostra il prodotto $(1 + r) \times (1 - r)$ come area.

::: figure fig:pch-square {fig=s9-pch-square width=1}
Il prodotto $(1 + r) \times (1 - r)$ come area. Un quadrato di lato 1 perde una striscia di larghezza $r$ e ne guadagna un'altra di larghezza $r$ sull'altro lato. La nuova striscia è più corta, $1 - r$ e non 1, quindi il rettangolo perde il quadratino d'angolo $r \times r = r^2$.
:::

## L'ordine non conta

Il prodotto $m \times n$ è uguale a $n \times m$. Quindi due variazioni di seguito danno lo stesso risultato in qualsiasi ordine. La @fig:pch-order mostra un prezzo di 100 che aumenta del 20% e diminuisce del 50%, nei due ordini.

::: figure fig:pch-order {fig=s9-pch-order width=1}
In alto: con l'aumento del 20% si va a 120, poi con la diminuzione del 50% a 60. In basso: con la diminuzione del 50% si va a 50, poi con l'aumento del 20% a 60. In entrambi i casi si arriva a 60, perché $1.2 \times 0.5 = 0.5 \times 1.2 = 0.6$.
:::

::: example ex:pch-sale-tax (Uno sconto e una tassa)
Un negozio applica uno sconto del 20% su un prezzo di 150, e poi aggiunge una tassa del 10%. Una cliente chiede di applicare prima la tassa e poi lo sconto. Pagherebbe meno?

No. Il fattore è $0.8 \times 1.1 = 0.88$ in un ordine e $1.1 \times 0.8 = 0.88$ nell'altro. La cliente paga $0.88 \times 150 = 132$ in entrambi i casi.
:::

::: pitfall pit:pch-add-percents (Non sommare le percentuali di variazioni di seguito)
Un prezzo diminuisce del 30% e poi di un altro 20%. Leo dice che è diminuito in tutto del 50%. Ma il fattore è $0.7 \times 0.8 = 0.56$, quindi il prezzo è diminuito del 44%. Il secondo sconto è il 20% di un prezzo più basso.
:::

::: check chk:pch-row
1. Un prezzo di 500 aumenta del 20% e poi diminuisce del 20%. Trova il prezzo finale e la variazione percentuale in tutto.
2. Trova il fattore di un aumento del 10% seguito da un altro aumento del 10%. Qual è la variazione percentuale in tutto?
3. Un negozio applica uno sconto del 10% e poi un altro sconto del 10%. È come uno sconto del 20%? Spiega perché.
:::
