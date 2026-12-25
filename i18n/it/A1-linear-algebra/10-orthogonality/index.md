---
title: Prodotti interni e ortogonalità
source: content/A1-linear-algebra/10-orthogonality/index.md
source_hash: "c55cfb62"
translator: agent
reviewed_by: ""
---

Un punto $\mathbf{b}$ sta sopra un piano $W$ passante per l'origine. Quale punto del piano è il più vicino? Traccia da $\mathbf{b}$ la perpendicolare al piano. Il suo piede $\mathbf{p}$ è il punto più vicino, e l'errore $\mathbf{e} = \mathbf{b} - \mathbf{p}$ è ortogonale a ogni vettore del piano. Per il piano della @fig:orthogonality-opening, generato da $(1, 1, 0)$ e $(0, 1, 1)$, e per $\mathbf{b} = (2, 2, 3)$, il piede è $\mathbf{p} = (1, 3, 2)$ e l'errore è $\mathbf{e} = (1, -1, 1)$. Un angolo retto trasforma la domanda «quale punto è più vicino?» in un sistema di equazioni lineari.

::: figure fig:orthogonality-opening {fig=a1-orthogonality-opening width=0.6}
La proiezione di $\mathbf{b} = (2, 2, 3)$ sul piano $W$ generato da $(1, 1, 0)$ e $(0, 1, 1)$. Il piede $\mathbf{p} = (1, 3, 2)$ è il punto di $W$ più vicino a $\mathbf{b}$, e l'errore $\mathbf{e} = (1, -1, 1)$ incontra $W$ ad angolo retto.
:::

Il Capitolo 1 ha misurato lunghezze e angoli in $\mathbb{R}^n$ con il prodotto scalare. Questo capitolo prende le quattro regole del prodotto scalare e ne fa la definizione di prodotto interno. Gli stessi teoremi valgono poi per funzioni, per polinomi e per dati con pesi. Grazie all'ortogonalità spezziamo uno spazio in un sottospazio e nel suo complemento ortogonale, proiettiamo su sottospazi e troviamo il punto più vicino. Il processo di Gram-Schmidt trasforma una qualsiasi base in una base ortonormale, e in forma matriciale corrisponde alla fattorizzazione $A = QR$. Le matrici quadrate con colonne ortonormali conservano tutte le lunghezze. Il capitolo si conclude con le riflessioni di Householder, il metodo con cui i computer trovano $A = QR$ senza perdere precisione. Il Capitolo 11 usa tutto questo per adattare rette e curve a dati.

## Obiettivi

Dopo questo capitolo saprai:

- verificare se un prodotto su uno spazio vettoriale è un prodotto interno, e calcolare lunghezze e angoli con esso, anche per funzioni;
- trovare le coordinate in una base ortonormale tramite i prodotti interni, senza risolvere alcun sistema;
- trovare il complemento ortogonale di un sottospazio, e spiegare perché lo spazio nullo e lo spazio delle righe di una matrice sono complementi ortogonali;
- proiettare un vettore su un sottospazio con le equazioni normali o con una base ortonormale, e dimostrare che la proiezione è il punto più vicino;
- applicare il processo di Gram-Schmidt e scrivere il risultato come $A = QR$;
- riconoscere le matrici ortogonali e usare il fatto che conservano le lunghezze e che $Q^{-1} = Q^{\mathsf T}$;
- costruire una riflessione di Householder che annulla una colonna, e spiegare perché il QR di Householder è più preciso di Gram-Schmidt.

## Prerequisiti

Ti servono il [[dot-product|prodotto scalare]], la [[vector-length|lunghezza]], l'[[angle|angolo]] e i vettori [[orthogonal|ortogonali]] del Capitolo 1, insieme alla disuguaglianza di Cauchy-Schwarz. Dal Capitolo 3 ti servono la [[transpose|trasposta]] e l'[[inverse-matrix|inversa]], e l'identità $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y})$. Dai Capitoli 4 e 5 ti servono i [[subspace|sottospazi]], le [[direct-sum|somme dirette]], le [[basis|basi]] e la [[dimension|dimensione]], e i quattro spazi fondamentali di una matrice, in particolare lo [[row-space|spazio delle righe]] e lo [[null-space|spazio nullo]]. La @sec:householder usa il [[determinant|determinante]] del Capitolo 7 e il costo dell'eliminazione del Capitolo 2. Dal volume compagno sulle dimostrazioni, questo capitolo usa la dimostrazione per induzione.
