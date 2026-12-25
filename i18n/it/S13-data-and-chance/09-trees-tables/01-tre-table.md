---
title: Tabella degli esiti
source: content/S13-data-and-chance/09-trees-tables/01-tre-table.md
source_hash: "13a48b9d"
translator: agent
reviewed_by: ""
---

Nel Capitolo 7 abbiamo elencato in una tabella le 36 coppie di due dadi. Lo stesso metodo funziona per due fasi qualsiasi: una moneta e un dado, due ruote, oppure due rigori.

## Due fasi in una tabella

::: definition def:tre-table (Esperimento in due fasi e tabella degli esiti) {lean="none: the school names for an experiment whose outcomes are pairs, and the grid that lists the pairs"}
Un esperimento che si svolge in due passi, prima una fase e poi un'altra, è un **esperimento in due fasi**. I suoi esiti sono coppie: il risultato della prima fase e il risultato della seconda fase. Una **tabella degli esiti** elenca queste coppie con i risultati della prima fase in verticale a sinistra, i risultati della seconda fase in orizzontale in alto, e una coppia in ogni cella.
:::

Quando ogni fase ha risultati equiprobabili e la prima fase non cambia la seconda, le celle della tabella sono esiti equiprobabili. Questo vale per due dadi, per una moneta e un dado e per due ruote. Esperimenti come quelli del Capitolo 8 confermano questa regola.

La @fig:tre-coin-die mostra la tabella di una moneta e un dado.

::: figure fig:tre-coin-die {fig=s13-tre-coin-die width=0.8}
La tabella di una moneta e un dado: 2 righe e 6 colonne, quindi 12 esiti. Le celle colorate T2, T4 e T6 formano l'evento «una testa e un numero pari».
:::

::: example ex:tre-coin-die (Una moneta e un dado)
Le 12 celle sono equiprobabili. L'evento «una testa e un numero pari» ha 3 celle, quindi la sua probabilità è $\tfrac{3}{12} = \tfrac{1}{4}$. L'evento «una croce o un 6» ha le 6 celle della riga C e la cella T6, quindi la sua probabilità è $\tfrac{7}{12}$.
:::

::: example ex:tre-two-colours (Un controesempio: una tabella di colori)
In un sacchetto ci sono 2 gettoni rossi e 1 gettone blu. Leo prende un gettone, lo rimette dentro e ne prende un secondo. Disegna una tabella con le righe R e B e le colonne R e B, e assegna a ciascuna delle sue 4 celle la probabilità $\tfrac{1}{4}$. Ma in ciascuna fase rosso e blu non sono equiprobabili. La tabella deve elencare i gettoni, $\text{R}_1$, $\text{R}_2$ e B, e allora ha $3 \times 3 = 9$ celle equiprobabili.
:::

## Una simmetria di due dadi

Nel grafico a barre delle somme di due dadi nel Capitolo 7, le barre salgono da 2 a 7 e poi scendono da 7 a 12, come in uno specchio. La tabella spiega perché.

::: proposition prop:tre-mirror (Le somme $s$ e $14 - s$)
Con due dadi, le somme $s$ e $14 - s$ hanno la stessa probabilità.
:::

::: proof
Capovolgi ogni dado. In un dado normale la somma di due facce opposte è 7. La faccia $a$, che era in alto, va in basso, e la faccia opposta $7 - a$ viene in alto. Quindi la coppia $(a, b)$ diventa la coppia $(7 - a, 7 - b)$, con somma $14 - (a + b)$. Ogni cella con somma $s$ va in una cella con somma $14 - s$, e capovolgendo di nuovo i dadi si torna al punto di partenza. Quindi le due somme hanno lo stesso numero di celle e la stessa probabilità.
:::

Così 2 e 12 hanno la stessa probabilità, $\tfrac{1}{36}$, e anche 5 e 9, con $\tfrac{4}{36}$.

::: example ex:tre-spinners (Il prodotto di due ruote)
La ruota 1 ha tre parti uguali con i numeri 1, 2 e 3. La ruota 2 ha quattro parti uguali con i numeri 1, 2, 3 e 4. Mai fa girare entrambe e moltiplica i due numeri. Trova la probabilità che il prodotto sia pari.

Passo 1. Disegna la tabella con 3 righe e 4 colonne. Ha 12 celle equiprobabili.

Passo 2. Scrivi i prodotti. La riga 1 contiene 1, 2, 3, 4; la riga 2 contiene 2, 4, 6, 8; la riga 3 contiene 3, 6, 9, 12.

Passo 3. Conta i prodotti pari: 2 nella riga 1, 4 nella riga 2 e 2 nella riga 3, quindi 8 celle.

Passo 4. La probabilità è $\tfrac{8}{12} = \tfrac{2}{3}$. Controlla con «non pari»: i 4 prodotti dispari 1, 3, 3 e 9 danno $1 - \tfrac{4}{12} = \tfrac{2}{3}$.
:::

::: pitfall pit:tre-order (Le coppie (1, 2) e (2, 1) sono due esiti)
Leo vuole la probabilità di «un 1 e un 2» con due dadi. Conta una cella e ottiene $\tfrac{1}{36}$. Ma il primo dado può mostrare 1 e il secondo 2, oppure il contrario. Sono due celle diverse, quindi la probabilità è $\tfrac{2}{36} = \tfrac{1}{18}$. Se un dado è rosso, i due esiti si distinguono subito.
:::

::: check chk:tre-table
1. Disegna la tabella di due monete. Trova la probabilità di una testa e una croce.
2. Usa la @fig:tre-coin-die. Trova la probabilità di una croce e un numero maggiore di 4.
3. Con due dadi, trova la probabilità della somma 10. Quale altra somma ha la stessa probabilità?
4. Due ruote hanno ciascuna i numeri 1, 2 e 3 su parti uguali. Trova la probabilità che i due numeri siano uguali.
:::
