---
title: Tornare all'inizio
source: content/S9-ratio-and-rate/07-percent-change/04-back-to-the-start.md
source_hash: "0ebd13e4"
translator: agent
reviewed_by: ""
---

Dopo un aumento del 20%, un biglietto costa 90. Quanto costava prima dell'aumento? Qui conosci il nuovo valore e la percentuale, e cerchi il vecchio valore. Il vecchio valore è l'intero, ed è da trovare.

## Dividi per il fattore

La @fig:pch-back mette le percentuali del prezzo vecchio sopra i prezzi. Il 100% sta sopra il prezzo vecchio, che non conosci. Il 120% sta sopra 90.

::: figure fig:pch-back {fig=s9-pch-back width=1}
Tornare indietro da un prezzo nuovo. Il nuovo prezzo, 90, è il 120% del prezzo vecchio. Quindi il 20% sta sopra $90 \div 6 = 15$, e il 100% sta sopra $5 \times 15 = 75$.
:::

Il 120% sono 6 passi da 20%. Quindi un passo da 20% sta sopra $90 \div 6 = 15$, e il 100% sono 5 passi: $5 \times 15 = 75$. Il prezzo vecchio era 75. Verifica: il 20% di 75 è 15, e $75 + 15 = 90$.

::: proposition prop:pch-back (Il valore prima di una variazione)
Una quantità varia con il fattore $m$, e $m$ non è 0. Se il suo nuovo valore è $y$, allora il suo vecchio valore è $y \div m$.
:::

::: proof
Sia $x$ il vecchio valore. Allora $y = m \times x$. Dividiamo entrambi i membri per $m$: $x = y \div m$.
:::

Questa è di nuovo la @prop:pct-whole: il nuovo valore è il $(100 \times m)$ % del vecchio valore, e il vecchio valore è l'intero. Per il biglietto, $m = 1.2$ e $90 \div 1.2 = 75$.

::: example ex:pch-back-sale (Il prezzo prima di uno sconto)
Con uno sconto del 25% una lampada costa 45. Qual era il prezzo prima dello sconto?

Il fattore è $1 - 0.25 = 0.75$. Il prezzo vecchio è $45 \div 0.75 = 60$. Verifica: il 25% di 60 è 15, e $60 - 15 = 45$.
:::

::: example ex:pch-back-tax (Un prezzo con un'imposta)
Un negozio aggiunge a ogni prezzo un'imposta del 10%, come l'IVA. Con l'imposta, una sedia costa 132. Qual è il prezzo senza imposta?

Il fattore è 1.1. Il prezzo senza imposta è $132 \div 1.1 = 120$. L'imposta è $132 - 120 = 12$, cioè il 10% di 120.
:::

::: pitfall pit:pch-back-wrong (Non prendere la percentuale del nuovo valore)
Il biglietto costa 90 dopo un aumento del 20%. Leo toglie il 20% da 90: $90 - 18 = 72$. Ma 72 è sbagliato. L'aumento era il 20% del prezzo vecchio, non di 90. Il passo da 90 a 72 usa 90 come intero, quindi è una diminuzione del 20% di un intero più grande. Verifica: il 20% di 72 è meno di 15, quindi 72 aumentato del 20% è meno di $72 + 15 = 87$, non 90. Per tornare indietro, dividi per il fattore.
:::

Tornare indietro annulla la variazione. Il fattore $m$ porta dal vecchio valore al nuovo, e la divisione per $m$ riporta dal nuovo al vecchio. Quindi, per tornare indietro, non basta una variazione della stessa percentuale in senso opposto. Per annullare un aumento del 20%, dividi per 1.2. È come moltiplicare per $\tfrac{1}{1.2} = \tfrac{5}{6}$, cioè diminuire di $\tfrac{1}{6}$, circa il 16.7%.

::: check chk:pch-back
1. Dopo un aumento del 25%, un sacco di farina ha una massa di 1.5 kg. Qual era la sua massa prima?
2. Dopo uno sconto del 40%, una giacca costa 72. Qual era il prezzo prima dello sconto?
3. Una cittadina è cresciuta dell'8% e ora ha 5400 abitanti. Quanti abitanti aveva prima?
:::
