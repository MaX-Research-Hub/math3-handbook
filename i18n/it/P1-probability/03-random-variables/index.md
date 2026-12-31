---
title: Variabili aleatorie e distribuzioni
source: content/P1-probability/03-random-variables/index.md
source_hash: "d01b51bc"
translator: agent
reviewed_by: ""
---

Lancia una moneta tre volte. Lo spazio campionario ha otto esiti, da TTT a HHH, e ognuno ha probabilità $\frac18$. Spesso non ti interessa quale degli otto esiti sia uscito. Ti interessa un numero, per esempio il numero di teste. Questo numero dipende dall'esito: HHT dà 2 e TTT dà 0. È quindi una funzione sullo spazio campionario, a valori in $\mathbb{R}$. La @fig:rv-map rappresenta questa funzione con frecce dagli esiti ai punti 0, 1, 2 e 3 della retta.

::: figure fig:rv-map {fig=p1-random-variable-map width=0.8}
Tre lanci di una moneta e il numero $X$ di teste. Ogni esito a sinistra va al suo numero di teste sulla retta. L'insieme $B = [2, \infty)$ della retta corrisponde all'evento $X^{-1}(B)$ «almeno due teste», che ha quattro esiti e probabilità $\frac12$.
:::

Una funzione dagli esiti ai numeri è una variabile aleatoria, ed è l'oggetto principale della probabilità da questo capitolo in poi. La domanda «qual è la probabilità che $X$ sia almeno 2?» diventa una domanda su un insieme di esiti: l'insieme degli $\omega$ con $X(\omega) \ge 2$. Nella @fig:rv-map questo insieme è in grigio. È la controimmagine di $[2, \infty)$ con $X$, e la sua probabilità è $\frac48 = \frac12$.

In un modello finito ogni insieme di esiti è un evento, così qui funziona sempre. Nei modelli del Capitolo 1 con infiniti esiti, non ogni insieme è un evento. Perciò una variabile aleatoria deve essere una funzione le cui controimmagini sono eventi. Questa condizione è la misurabilità, e la @sec:rv-random-variables la spiega con cura. Dopo, gli esiti passano in secondo piano. I numeri $\mathbb{P}(X \in B)$ formano una probabilità sulla retta, la distribuzione di $X$, e una funzione di una variabile, $F_X(x) = \mathbb{P}(X \le x)$, contiene tutto.

La maggior parte delle variabili aleatorie di questo corso è discreta, descritta da un elenco di probabilità, oppure ha una densità, descritta da un integrale. Alla fine la funzione quantile trasforma un numero uniforme in una variabile aleatoria con qualsiasi distribuzione assegnata, e un breve programma Go la verifica.

## Obiettivi

Dopo questo capitolo potrai:

- spiegare perché una variabile aleatoria deve essere una funzione misurabile, e verificare la misurabilità con le semirette;
- trovare la distribuzione di una variabile aleatoria e distinguere la distribuzione dalla variabile aleatoria;
- enunciare e dimostrare le proprietà di una funzione di ripartizione, e calcolare le probabilità degli intervalli;
- lavorare con le funzioni di massa e con le densità, e riconoscere quale delle due ha una variabile aleatoria, se ne ha una;
- trovare la funzione di ripartizione e la densità di una funzione di una variabile aleatoria;
- calcolare quantili e mediane, e simulare una variabile aleatoria a partire da un numero uniforme.

## Prerequisiti

Ti serve il Capitolo 1: spazi di probabilità, la σ-algebra $\mathcal{B}(\mathbb{R})$ dei boreliani, la continuità della probabilità e la probabilità uniforme su un intervallo. Il Capitolo 2 dà gli eventi indipendenti che usano alcuni esempi ed esercizi. Da N1 ti servono le serie a termini non negativi (Capitolo 4), la derivata (Capitolo 7) e l'integrale di Riemann (Capitolo 10). Ti serve inoltre il teorema fondamentale del calcolo (Capitolo 11), la regola di sostituzione e gli integrali impropri su semirette (Capitolo 12). Da F1 ti servono immagini e controimmagini degli insiemi con una funzione.
