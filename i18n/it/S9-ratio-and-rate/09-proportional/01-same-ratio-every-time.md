---
title: Lo stesso rapporto ogni volta
source: content/S9-ratio-and-rate/09-proportional/01-same-ratio-every-time.md
source_hash: "606ebd24"
translator: agent
reviewed_by: ""
---

Mai prepara la limonata. Ogni 2 limoni usa 5 tazze d'acqua. Per una festa ne prepara di più: 4 limoni con 10 tazze, 6 limoni con 15 tazze, 10 limoni con 25 tazze. La limonata ha lo stesso sapore ogni volta, perché ogni miscela ha il rapporto $2 : 5$. Quando due quantità mantengono sempre lo stesso rapporto, la loro relazione ha un nome.

## Quantità proporzionali

::: definition def:prp-proportional (Proporzionalità diretta) {lean="none: school name for y = k x; the proposition of section 2 states the content"}
Due quantità $x$ e $y$ sono in una **proporzionalità diretta** quando tutte le coppie di valori corrispondenti danno rapporti $y : x$ equivalenti. Diciamo anche che $y$ è proporzionale a $x$, oppure che $x$ e $y$ sono proporzionali.
:::

Per controllarlo va bene una tabella dei rapporti. Metti i valori di $x$ in una riga e i valori di $y$ nell'altra riga. Le quantità sono proporzionali quando ogni colonna ha lo stesso rapporto. Con la @prop:eqr-values basta una divisione per ogni colonna: il valore $y \div x$ deve essere lo stesso in ogni colonna. La @fig:prp-table fa il controllo con le mele della pagina iniziale.

::: figure fig:prp-table {fig=s9-prp-table width=1}
Una tabella dei rapporti per il prezzo delle mele. Sotto ogni colonna c'è il valore del rapporto, prezzo diviso massa. È 4 in ogni colonna, quindi il prezzo è proporzionale alla massa.
:::

::: example ex:prp-lemonade (La limonata è proporzionale?)
La tabella di Mai ha le coppie (limoni, tazze d'acqua) $(2, 5)$, $(4, 10)$, $(6, 15)$ e $(10, 25)$. L'acqua è proporzionale ai limoni?

I valori $y \div x$ sono $5 \div 2 = 2.5$, $10 \div 4 = 2.5$, $15 \div 6 = 2.5$ e $25 \div 10 = 2.5$. Sono tutti uguali, quindi sì. Ci sono 2.5 tazze d'acqua per ogni limone.
:::

## Un controesempio

Leo ha 5 anni e suo fratello Ben ne ha 8. Quando Leo ne ha 10, Ben ne ha 13. Quando Leo ne ha 20, Ben ne ha 23. Entrambe le età aumentano. Sono proporzionali? La @fig:prp-not-table fa il controllo.

::: figure fig:prp-not-table {fig=s9-prp-not-table width=1}
Le età di Leo e Ben. L'età di Ben divisa per l'età di Leo dà 1.6, 1.3 e 1.15. I valori non sono uguali, quindi le età non sono proporzionali. A restare uguale è la differenza: Ben ha sempre 3 anni in più.
:::

I valori non sono uguali, quindi le età non sono proporzionali. Entrambe le età aumentano, ma non con lo stesso rapporto. Quando l'età di Leo raddoppia da 5 a 10, l'età di Ben non raddoppia: passa da 8 a 13. Quindi «entrambe aumentano» non basta per una proporzionalità diretta.

## Se moltiplichi una, si moltiplica l'altra

::: proposition prop:prp-times (Tutte e due per lo stesso numero)
Sia $y$ proporzionale a $x$, con valori diversi da 0. Se un valore di $x$ si moltiplica per un numero $n$ maggiore di 0, allora anche il valore corrispondente di $y$ si moltiplica per $n$. In particolare, se $x$ raddoppia, $y$ raddoppia.
:::

::: proof
Sia $(x_1, y_1)$ una coppia, e sia $(n \times x_1, y_2)$ la coppia il cui primo valore è $n \times x_1$. Per la @prop:eqr-same-mix, il rapporto $y_1 : x_1$ è equivalente a $n \times y_1 : n \times x_1$. La relazione è proporzionale, quindi anche $y_2 : n \times x_1$ è equivalente a $y_1 : x_1$. Due rapporti equivalenti con lo stesso secondo termine $n \times x_1$ hanno lo stesso primo termine, perché i loro valori $\tfrac{y_2}{n \times x_1}$ e $\tfrac{n \times y_1}{n \times x_1}$ sono uguali (@prop:eqr-values). Quindi $y_2 = n \times y_1$.
:::

Abbiamo così un controllo rapido. Se raddoppi una quantità e l'altra non raddoppia, le due non sono proporzionali. L'età di Leo raddoppia da 5 a 10, ma l'età di Ben passa da 8 a 13, non a 16.

::: pitfall pit:prp-both-grow (Aumentare insieme non vuol dire essere proporzionali)
Un taxi chiede una quota fissa di 5 e poi 2 per ogni chilometro. Leo dice: «Più lungo è il viaggio, più pago, quindi il prezzo è proporzionale alla distanza.» Ma 1 km costa 7 e 2 km costano 9. La distanza raddoppia e il prezzo non raddoppia. Il prezzo non è proporzionale alla distanza.
:::

::: check chk:prp-same-ratio
1. $y$ è proporzionale a $x$? Coppie $(x, y)$: $(3, 12)$, $(5, 20)$, $(8, 32)$.
2. $y$ è proporzionale a $x$? Coppie $(x, y)$: $(2, 7)$, $(4, 14)$, $(6, 20)$.
3. Un'auto consuma 6 L di carburante ogni 100 km, con un [[rate|rapporto]] costante. Costruisci una tabella dei rapporti per 100, 200 e 300 km, e verifica. Calcola il carburante per 250 km.
:::
