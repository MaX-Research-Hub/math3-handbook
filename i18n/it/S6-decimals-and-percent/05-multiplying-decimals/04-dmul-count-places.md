---
title: Conta le cifre dopo la virgola
source: content/S6-decimals-and-percent/05-multiplying-decimals/04-dmul-count-places.md
source_hash: "15f99f22"
translator: agent
reviewed_by: ""
---

Disegnare le caselle richiede tempo. Una regola dà il prodotto di due numeri decimali in poco tempo, e il modello dell'area mostra perché la regola funziona.

## Moltiplica, poi conta

Guarda questi prodotti. In ogni riga, le cifre sono quelle di $23 \times 14 = 322$. Cambia solo la posizione della virgola.

| Moltiplicazione | Cifre dopo la virgola nei fattori | Prodotto | Cifre dopo la virgola nel prodotto |
|---|---|---|---|
| $23 \times 14$ | $0 + 0$ | 322 | 0 |
| $2.3 \times 14$ | $1 + 0$ | 32.2 | 1 |
| $2.3 \times 1.4$ | $1 + 1$ | 3.22 | 2 |
| $0.23 \times 1.4$ | $2 + 1$ | 0.322 | 3 |

Ogni cifra dopo la virgola in un fattore rende il prodotto 10 volte più piccolo, quindi il prodotto ha una cifra in più dopo la virgola.

::: proposition prop:dmul-count-places (Conta le cifre dopo la virgola)
Per moltiplicare due numeri decimali, moltiplicali come numeri naturali, senza virgole. Poi conta le cifre dopo la virgola nei due fattori insieme. Il prodotto ha quel numero di cifre dopo la virgola.
:::

::: proof (Perché funziona)
2.3 è 23 decimi, e 1.4 è 14 decimi. Un decimo per un decimo fa un centesimo, come mostrano i caselle nella @fig:dmul-area-tenths. Quindi $2.3 \times 1.4$ è $23 \times 14 = 322$ centesimi, cioè 3.22. Allo stesso modo, centesimi per decimi fanno millesimi. Ogni cifra dopo la virgola in un fattore aggiunge una cifra dopo la virgola nel prodotto.
:::

Puoi controllare questo prodotto con un modello dell'area. Nella @fig:dmul-split, un rettangolo di 2.3 per 1.4 è diviso in quattro parti: 2 per 1, 0.3 per 1, 2 per 0.4 e 0.3 per 0.4.

::: figure fig:dmul-split {fig=s6-dmul-split width=0.7}
Un rettangolo di 2.3 per 1.4. La larghezza è divisa in 2 e 0.3, e l'altezza in 1 e 0.4. Le quattro parti sono 2; 0.3; 0.8 e 0.12.
:::

Le quattro parti sono $2 + 0.3 + 0.8 + 0.12 = 3.22$. Questo è il prodotto che dà la regola.

## Zeri nel prodotto

A volte il prodotto dei numeri naturali ha poche cifre. Allora scrivi degli zeri alla sua sinistra prima di mettere la virgola.

La @fig:dmul-zeros mostra $0.2 \times 0.4$ sul quadrato da cento. Il rettangolo ha $2 \times 4 = 8$ caselle, cioè 8 centesimi, 0.08.

::: figure fig:dmul-zeros {fig=s6-dmul-zeros width=0.4}
Un quadrato da cento. Le prime 2 colonne sono colorate e le ultime 4 righe sono tratteggiate. Le 8 caselle che stanno in tutte e due hanno un altro colore: $0.2 \times 0.4 = 0.08$.
:::

::: example ex:dmul-zeros (Riempi con zeri)
Calcola $0.2 \times 0.4$ con la regola. Come numeri naturali, $2 \times 4 = 8$. Il prodotto ha bisogno di $1 + 1 = 2$ cifre dopo la virgola, ma 8 è una cifra sola. Scrivi 8 come 08 e metti la virgola: 0.08. Allo stesso modo, $0.05 \times 0.3$: $5 \times 3 = 15$, e il prodotto ha bisogno di $2 + 1 = 3$ cifre dopo la virgola, quindi è 0.015.
:::

::: example ex:dmul-end-zero (Conta prima di togliere uno zero)
Calcola $2.5 \times 0.4$. Come numeri naturali, $25 \times 4 = 100$. Il prodotto ha bisogno di 2 cifre dopo la virgola, quindi è 1.00. Ora togli gli zeri in fondo: $2.5 \times 0.4 = 1$. Se togli gli zeri di 100 prima, ottieni una risposta sbagliata.
:::

::: pitfall pit:dmul-addition-rule (La regola dell'addizione non è la regola della moltiplicazione)
Nell'addizione, la somma ha tante cifre dopo la virgola quante ne ha il numero più lungo: $0.2 + 0.4 = 0.6$. Nella moltiplicazione, sommi quante cifre dopo la virgola hanno i due fattori: $0.2 \times 0.4 = 0.08$. Alcuni scrivono $0.2 \times 0.4 = 0.8$. Ma 0.8 è 2 volte 0.4, e 0.2 è molto meno di 2.
:::

::: check chk:dmul-count-places
1. Sai che $36 \times 7 = 252$. Calcola $3.6 \times 0.7$ e $0.36 \times 0.7$.
2. Calcola $0.3 \times 0.3$ e $0.04 \times 0.2$.
3. Calcola $1.5 \times 0.6$. Scrivi il prodotto senza zeri in fondo.
:::
