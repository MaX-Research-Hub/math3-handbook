---
title: Quando non c'è proporzionalità
source: content/S9-ratio-and-rate/09-proportional/04-not-proportional.md
source_hash: "39c177ea"
translator: agent
reviewed_by: ""
---

Molte quantità cambiano insieme senza essere proporzionali. Il prezzo di un taxi cresce con la distanza, l'area di un quadrato cresce con il suo lato, e l'età di Ben cresce con l'età di Leo. In nessun caso c'è proporzionalità. Questa sezione raccoglie i criteri per dimostrarlo.

## Tre criteri

Le ultime sezioni ci hanno dato tre criteri. Uno qualsiasi basta per dimostrare che due quantità sono proporzionali, e se non lo sono nessuno dei tre è soddisfatto.

- Il criterio della tabella: il valore $y \div x$ è lo stesso per ogni coppia con $x$ diverso da 0 (@def:prp-proportional).
- Il criterio dell'equazione: $y = k \times x$ per un numero $k$ (@prop:prp-equation).
- Il criterio del grafico: i punti stanno su una retta che passa per l'origine (@prop:prp-line e @prop:prp-line-converse).

C'è anche un controllo rapido, che può dimostrare che una relazione non è di proporzionalità diretta.

::: proposition prop:prp-zero (A zero corrisponde zero)
Sia $y$ proporzionale a $x$. Allora il valore di $y$ che corrisponde a $x = 0$ è 0.
:::

::: proof
Per la @prop:prp-equation, $y = k \times x$ per ogni coppia. Per $x = 0$, $y = k \times 0 = 0$.
:::

Quindi se $y$ non è 0 quando $x$ è 0, le due quantità non sono proporzionali. Una corsa di 0 km costa comunque 5, la quota fissa. Quindi il prezzo non è proporzionale alla distanza.

## Tre tipi di controesempi

La @fig:prp-not-origin mostra i grafici di due relazioni che non sono di proporzionalità.

::: figure fig:prp-not-origin {fig=s9-prp-not-origin width=1}
Due relazioni che non sono di proporzionalità. (a) Il prezzo di un taxi, 5 di quota fissa e 2 per ogni chilometro: i punti stanno su una retta, ma la retta parte da 5, non da 0. (b) L'area di un quadrato rispetto al suo lato: i punti stanno su una curva che sale sempre più in fretta.
:::

### Un valore iniziale

Il prezzo del taxi è $5 + 2 \times d$ per $d$ km. Il suo grafico è una retta, perché ogni chilometro aggiunge sempre 2. Ma la retta parte da 5. Nel Capitolo 8 il montante con l'[[simple-interest|interesse semplice]] è dello stesso tipo: parte dal [[principal|capitale]].

### Una differenza fissa

L'età di Ben è l'età di Leo $+ 3$. A restare uguale è la differenza, non il rapporto. Il suo grafico è una retta che parte da 3.

### Una curva

L'area di un quadrato di lato $s$ è $s \times s$. Un lato di 1 cm dà 1 cm², un lato di 2 cm dà 4 cm², e un lato di 3 cm dà 9 cm². I valori $y \div x$ sono 1, 2 e 3. Non sono uguali, e i punti stanno su una curva. Nel Capitolo 11 c'è un'altra curva: in una proporzionalità inversa, $y$ diminuisce quando $x$ aumenta.

::: example ex:prp-phone (Un piano telefonico)
Un piano telefonico costa 10 al mese, più 3 per ogni gigabyte di dati. Il costo mensile è proporzionale ai dati?

Per 0 GB il costo è 10, non 0, quindi per la @prop:prp-zero il costo non è proporzionale ai dati. Lo mostra anche una tabella: 1 GB costa 13 e 2 GB costano 16, e $13 \div 1$ non è $16 \div 2$.
:::

::: example ex:prp-two-plans (Un piano proporzionale)
Un altro piano non ha un costo mensile fisso, e costa 4 per ogni gigabyte. Il suo costo è proporzionale ai dati? Quale piano è più conveniente per 8 GB?

Sì: il costo è $4 \times g$ per $g$ GB, un'equazione $y = k \times x$ con $k = 4$. Per 8 GB, questo piano costa 32, mentre il piano dell'@ex:prp-phone costa $10 + 3 \times 8 = 34$. Quindi questo piano è più conveniente per 8 GB. Per 12 GB costa 48, mentre l'altro piano costa 46.
:::

::: pitfall pit:prp-one-pair (Una coppia non basta)
Leo vede che 2 GB costano 16 nel primo piano, e dice: «$k = 16 \div 2 = 8$, quindi 4 GB costano 32». Ma il piano non è proporzionale, e 4 GB costano $10 + 12 = 22$. Puoi trovare $k$ da una sola coppia solo se sai già che la relazione è di proporzionalità diretta.
:::

::: check chk:prp-not
1. Una piscina contiene 500 L di acqua, e una pompa ne aggiunge 40 L ogni minuto. L'acqua nella piscina è proporzionale al tempo? Spiega perché.
2. Quali di queste sono proporzionalità dirette: $y = 7 \times x$, $y = x + 7$, $y = x \times x$, $y = \tfrac{x}{7}$?
3. Una tabella ha le coppie $(2, 6)$, $(4, 12)$ e $(5, 16)$. $y$ è proporzionale a $x$?
:::
