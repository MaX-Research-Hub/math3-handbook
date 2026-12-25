---
title: "Quanto è probabile? La probabilità da 0 a 1"
source: content/S13-data-and-chance/07-how-likely/index.md
source_hash: "1136908a"
translator: agent
reviewed_by: ""
---

Mai ha un sacchetto con sei gettoni: 3 rossi, 2 blu e 1 verde. Leo prende un gettone senza guardare. «Ci sono tre colori», dice Leo, «quindi ogni colore ha probabilità 1 su 3.» Mai scuote la testa. «I gettoni sono sei e tre sono rossi. Il rosso ha probabilità 3 su 6.» Chi ha ragione? La @fig:prb-opening mostra il sacchetto e la risposta.

::: figure fig:prb-opening {fig=s13-prb-opening width=0.95}
Un sacchetto con 3 gettoni rossi (R), 2 blu (B) e 1 verde (V). Ognuno dei sei gettoni ha la stessa probabilità di uscire. Sulla retta da 0 a 1, il verde ha probabilità $\tfrac{1}{6}$, il blu $\tfrac{1}{3}$ e il rosso $\tfrac{1}{2}$.
:::

Mai ha ragione. I sei gettoni sono equiprobabili, ma i tre colori no. In S8 hai incontrato la probabilità come «numero di casi favorevoli su tutti i casi». In questo capitolo quell'idea prende un nome, probabilità, e un simbolo, $P$. Dimostriamo che una probabilità è sempre un numero da 0 a 1, e che la probabilità che qualcosa non accada è 1 meno la probabilità che accada. Impariamo anche a riconoscere gli esiti equiprobabili prima di contare.

::: note {for=teachers}
Il capitolo trasforma la probabilità di S8 in probabilità di un evento. La prima sezione nomina gli esiti di un esperimento e chiede quando sono equiprobabili: per la simmetria di un dado o di una moneta, o per le parti uguali di una ruota. La seconda sezione definisce la probabilità di un evento, con esiti equiprobabili, come un rapporto parte-intero di S9, e la scrive come frazione, decimale o percentuale. La terza sezione dimostra che ogni probabilità è compresa tra 0 e 1 e confronta le probabilità di sacchetti diversi. L'ultima sezione dimostra la regola per «non A» e l'addizione delle probabilità di eventi senza esiti in comune, e tratta le somme di due dadi, che non sono equiprobabili. Gli errori tipici sono una probabilità di $\tfrac{1}{3}$ per tre colori in quantità diverse, un rapporto parte-parte al posto di un rapporto parte-intero, e $\tfrac{1}{11}$ per ogni somma di due dadi.
:::

## Obiettivi

Dopo questo capitolo saprai:

- elencare gli esiti di un esperimento e decidere se sono equiprobabili;
- calcolare la probabilità di un evento con esiti equiprobabili, come frazione, decimale e percentuale;
- collocare una probabilità sulla retta da 0 a 1 e confrontare due probabilità;
- calcolare la probabilità che un evento non accada;
- calcolare le probabilità delle somme di due dadi a partire dalle 36 coppie.

## Prima di cominciare

Da S8 ti servono la probabilità come numero di casi favorevoli su tutti i casi, e i 36 modi in cui possono cadere due dadi. Da S9 ti servono un [[ratio|rapporto]], un [[part-to-whole-ratio|rapporto tra parte e intero]] e una [[percent|percentuale]]. Da S5 e S6 ti serve saper semplificare, confrontare e sommare frazioni, e scrivere una frazione come decimale.
