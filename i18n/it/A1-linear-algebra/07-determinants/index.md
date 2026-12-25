---
title: Determinanti
source: content/A1-linear-algebra/07-determinants/index.md
source_hash: "e31ce754"
translator: agent
reviewed_by: ""
---

Una matrice trasforma il piano. Manda il quadrato unitario in un parallelogramma e ogni altro quadrato della griglia in una copia di quel parallelogramma. Quindi l'applicazione moltiplica tutte le aree per un numero, l'area dell'immagine del quadrato unitario. Per la matrice $\begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$ della @fig:determinants-opening questo numero è $3 \cdot 2 - 1 \cdot 1 = 5$. Il numero ha anche un segno. È negativo quando l'applicazione ribalta il piano, come fa uno specchio. Questo numero con segno è il determinante della matrice.

::: figure fig:determinants-opening {fig=a1-determinants-opening width=0.95}
Il determinante come area. (a) Il quadrato unitario va nel parallelogramma costruito sulle colonne $(3, 1)$ e $(1, 2)$ di $A$, con area $\det A = 5$. L'ordine dei lati resta antiorario. (b) La matrice $B$ con colonne $(1, 2)$ e $(2, 1)$ ribalta il piano: la rotazione dall'immagine di $\mathbf{e}_1$ all'immagine di $\mathbf{e}_2$ avviene in senso orario, e $\det B = -3$.
:::

Il determinante è un numero per ogni matrice quadrata e risponde a diverse domande insieme. La matrice è invertibile? Esattamente quando il suo determinante non è zero. Di quanto l'applicazione cambia i volumi? Del valore assoluto del determinante. Mantiene o inverte l'orientamento? Lo dice il segno. Vedremo quattro modi per calcolarlo: tre regole sulle righe, l'eliminazione, una somma sulle permutazioni e uno sviluppo con determinanti più piccoli. Le regole vengono per prime, perché spiegano le altre tre. Poi dimostriamo la regola del prodotto $\det AB = \det A \det B$, troviamo formule per $A^{-1}$ e per la soluzione di $A\mathbf{x} = \mathbf{b}$ e alla fine torniamo al volume.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare l'area di un parallelogramma e il volume di un parallelepipedo dalle coordinate degli spigoli, con un segno per l'orientamento;
- enunciare le tre regole che definiscono il determinante e ricavarne da esse l'effetto di ogni operazione per righe;
- calcolare un determinante per eliminazione e spiegare perché questo è il metodo che usano i programmi;
- scrivere il determinante come somma sulle permutazioni e trovare il segno di una permutazione dalle sue inversioni;
- sviluppare un determinante lungo una riga o una colonna qualsiasi con i cofattori;
- usare la regola del prodotto e decidere con il determinante se una matrice è invertibile;
- scrivere $A^{-1}$ con l'aggiunta, risolvere un piccolo sistema con la regola di Cramer e dire perché i sistemi grandi richiedono l'eliminazione;
- trovare come un'applicazione lineare cambia aree e volumi.

## Prerequisiti

Ti servono le [[elementary-matrix|matrici elementari]], l'[[inverse-matrix|inversa]] e la [[transpose|trasposta]] del Capitolo 3, le [[row-operation|operazioni per righe]] e la [[echelon-form|forma a scala]] del Capitolo 2. La @sec:volume e la @sec:volume-scaling usano il [[cross-product|prodotto vettoriale]] e il prodotto misto del Capitolo 1. La @sec:permutations usa le [[permutation-matrix|matrici di permutazione]] e spiega quello che serve sulle permutazioni. Dal volume F1 sulle dimostrazioni, il capitolo usa l'induzione.
