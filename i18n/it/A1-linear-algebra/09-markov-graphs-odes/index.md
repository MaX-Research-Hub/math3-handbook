---
title: Catene di Markov, grafi ed equazioni differenziali
source: content/A1-linear-algebra/09-markov-graphs-odes/index.md
source_hash: "1ee2474e"
translator: agent
reviewed_by: ""
---

Molti processi evolvono passo dopo passo, o da istante a istante, secondo una regola lineare. La quota di una popolazione che vive in città e nei sobborghi l'anno prossimo è una combinazione fissa delle quote di quest'anno. Il rango di una pagina web è una somma pesata dei ranghi delle pagine che hanno un link verso di essa. I tassi di variazione di due quantità in una reazione chimica o in un modello predatore-preda sono, vicino a un punto di equilibrio, combinazioni delle due quantità. In ogni caso una matrice $A$ trasforma uno stato $\mathbf{x}$, e noi ci chiediamo dove lo stato va a lungo termine.

::: figure fig:dynamics-opening {fig=a1-dynamics-opening width=0.75}
Il flusso di $\mathbf{x}' = A\mathbf{x}$ per $A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$. Ogni curva è una soluzione e le frecce ne indicano il verso. Le due rette degli autovettori (in colore) contengono soluzioni rettilinee: sulla retta per $(1, 2)$ si allontanano come $e^{3t}$, e sulla retta per $(1, -2)$ si avvicinano come $e^{-t}$. Ogni altra soluzione entra lungo la seconda retta ed esce lungo la prima.
:::

La @fig:dynamics-opening mostra la risposta per un sistema di equazioni differenziali. Le soluzioni sono curve, ma due rette contengono soluzioni rettilinee: le rette degli autovettori di $A$. Lungo una di esse la soluzione cresce come $e^{3t}$, e lungo l'altra decade come $e^{-t}$, dove 3 e $-1$ sono gli autovalori. Ogni soluzione è una combinazione di queste due, quindi a lungo termine ogni soluzione segue la retta degli autovettori dell'autovalore maggiore. È l'idea di tutto il capitolo: gli autovalori e gli autovettori del Capitolo 8 determinano il comportamento a lungo termine.

Il capitolo tratta tre tipi di sistema. Una catena di Markov trasforma le probabilità con una matrice le cui colonne hanno somma 1. Una matrice di questo tipo ha sempre l'autovalore 1, e il suo autovettore è lo stato stazionario verso cui la catena tende; il rango delle pagine web secondo PageRank ne è un esempio. Un grafo ha una matrice laplaciana, il cui spazio nullo conta i pezzi connessi del grafo e il cui secondo autovalore misura quanto è ben collegato il grafo. Un sistema di equazioni differenziali $\mathbf{x}' = A\mathbf{x}$ ha soluzione $e^{tA}\mathbf{x}_0$, con l'esponenziale di una matrice, e le parti reali degli autovalori di $A$ decidono se le soluzioni crescono o si spengono.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere una catena di Markov come $\mathbf{x}_{k+1} = P\mathbf{x}_k$, trovare il suo stato stazionario e dire quando la catena vi converge;
- costruire la matrice di PageRank di un piccolo sito web e calcolare i ranghi con il metodo delle potenze;
- scrivere la matrice di incidenza e quella laplaciana di un grafo e leggere dallo spazio nullo del laplaciano il numero di pezzi connessi;
- risolvere $\mathbf{x}' = A\mathbf{x}$ con gli autovettori di $A$ e tracciare il ritratto di fase di un sistema $2 \times 2$;
- calcolare $e^{tA}$ per una matrice diagonalizzabile e per alcune matrici non diagonalizzabili;
- decidere dagli autovalori se un'equazione differenziale o un'iterazione è stabile.

## Prerequisiti

Ti servono gli [[eigenvalue|autovalori]], gli [[eigenvector|autovettori]] e le matrici [[diagonalizable|diagonalizzabili]] del Capitolo 8, insieme alla formula $A^k = PD^kP^{-1}$ della @sec:recurrences, al metodo delle potenze della @sec:power-method e alla forma reale della @sec:complex-eigenvalues. Dal Capitolo 3 ti servono la [[adjacency-matrix|matrice di adiacenza]] di un grafo e le passeggiate della @sec:walks. La @sec:laplacian usa il [[null-space|spazio nullo]] del Capitolo 4 e, per un'osservazione, il teorema spettrale del Capitolo 12. La @sec:linear-odes e la @sec:matrix-exponential usano un po' di analisi: la derivata di $e^{at}$, di $\cos t$ e di $\sin t$, la regola del prodotto e il fatto che una funzione con derivata nulla su un intervallo è costante. Ogni sezione dice quali di questi fatti utilizza.
