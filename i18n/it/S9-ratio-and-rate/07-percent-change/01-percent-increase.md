---
title: Aumento percentuale
source: content/S9-ratio-and-rate/07-percent-change/01-percent-increase.md
source_hash: "0ef1d189"
translator: agent
reviewed_by: ""
---

Una cittadina aveva 6000 abitanti. Dieci anni dopo ne ha il 15% in più. Quanti abitanti ha ora? Il numero vecchio è l'intero, il 100%. L'aumento è il 15% di quel numero, e il numero nuovo è il vecchio più l'aumento.

## Due passi

::: definition def:pch-increase (Aumento percentuale) {lean="none: the name of a change; the proposition of this section states the fact about the numbers"}
Una quantità ha un **aumento percentuale** del $p$ %, cioè aumenta del $p$ %, quando ciò che si aggiunge è il $p$ % del suo valore vecchio. Il valore vecchio è l'intero della variazione.
:::

Quindi i due passi sono: trova il $p$ % del valore vecchio e aggiungilo al valore vecchio. Per la città, il 15% di 6000 è $0.15 \times 6000 = 900$, e la città ora ha $6000 + 900 = 6900$ abitanti.

La @fig:pch-increase mostra in due modi un altro aumento: 60 che aumenta del 15%.

::: figure fig:pch-increase {fig=s9-pch-increase width=1}
60 aumenta del 15%. (a) Due passi: l'aumento è il 15% di 60, che è 9, e il valore nuovo è $60 + 9 = 69$. La barra cresce dal 100% al 115%. (b) Un passo: su una doppia retta dei numeri, il 100% sta sopra 60, quindi il 115% sta sopra $1.15 \times 60 = 69$.
:::

## Un passo con un fattore

Il pannello (b) della @fig:pch-increase mostra che il valore nuovo è il 115% del valore vecchio. Quindi puoi trovarlo con una sola moltiplicazione.

::: definition def:pch-multiplier (Fattore) {lean="none: the name of a number in a computation; the proposition states the fact"}
Il **fattore** di una variazione è il numero per cui moltiplichi il valore vecchio per ottenere il valore nuovo.
:::

::: proposition prop:pch-increase (Il fattore di un aumento)
Una quantità $x$ aumenta del $p$ %. Allora il suo valore nuovo è $\left(1 + \tfrac{p}{100}\right) \times x$. Quindi il fattore di un aumento del $p$ % è $1 + \tfrac{p}{100}$.
:::

::: proof
L'aumento è il $p$ % di $x$, cioè $\tfrac{p}{100} \times x$ per la @prop:pct-of. Il valore nuovo è il valore vecchio più l'aumento: $x + \tfrac{p}{100} \times x$. Per la proprietà distributiva, $1 \times x + \tfrac{p}{100} \times x = \left(1 + \tfrac{p}{100}\right) \times x$.
:::

Il fattore di un aumento del 15% è $1 + 0.15 = 1.15$. Il fattore di un aumento del 25% è 1.25, quello di un aumento del 100% è 2: una quantità che aumenta del 100% raddoppia. Un aumento può essere superiore al 100%. Una pianta che cresce da 4 cm a 14 cm è aumentata del 250%, con fattore 3.5.

::: example ex:pch-salary (Uno stipendio che aumenta)
Mai guadagna 1500 al mese. Il suo stipendio aumenta del 4%. Qual è il suo nuovo stipendio?

Il fattore è $1 + 0.04 = 1.04$. Il suo nuovo stipendio è $1.04 \times 1500 = 1560$. Verifica con due passi: il 4% di 1500 è 60, e $1500 + 60 = 1560$.
:::

::: example ex:pch-train (Un treno più lungo)
Un treno ha 8 vagoni da 25 m ciascuno. La compagnia allunga il treno del 50%. Quanto è lungo il nuovo treno?

Il vecchio treno è lungo $8 \times 25 = 200$ m. Il fattore è 1.5, quindi il nuovo treno è lungo $1.5 \times 200 = 300$ m. Sono 4 vagoni da 25 m in più.
:::

::: pitfall pit:pch-multiplier-p (Il fattore non è $\tfrac{p}{100}$)
Leo vuole aumentare 60 del 15% e calcola $0.15 \times 60 = 9$. Si ferma qui e dice che il valore nuovo è 9. Ma 9 è l'aumento, non il valore nuovo. Il fattore $0.15$ dà la parte che si aggiunge. Il fattore $1.15$ dà il valore nuovo intero. Un controllo dell'ordine di grandezza aiuta: dopo un aumento, il valore nuovo deve essere maggiore del vecchio.
:::

::: check chk:pch-increase
1. Aumenta 250 del 12%, in due passi e in un passo.
2. Scrivi il fattore di un aumento dell'8%, del 40% e del 150%.
3. Una scuola aveva 640 studenti, e il numero è aumentato del 5%. Quanti studenti ha ora?
:::
