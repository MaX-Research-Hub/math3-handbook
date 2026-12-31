---
title: Dimensione
source: content/G7-algebraic-varieties/04-dimension-of-varieties/index.md
source_hash: "2e6c0c32"
translator: agent
reviewed_by: ""
---

In algebra lineare ogni nuova equazione toglie una dimensione oppure nessuna. Due equazioni lineari nello spazio lasciano di solito una retta. Per i polinomi di grado superiore ci si aspetta lo stesso. Ma guarda le due equazioni $xz = 0$ e $yz = 0$. Sono indipendenti eppure un piano intero le soddisfa tutte e due (@fig:vdim-opening). Quindi contare le equazioni non basta. Qual è la dimensione di un insieme di soluzioni e quanto può essere lontana dal numero che ci aspettiamo?

::: figure fig:vdim-opening {fig=g7-vdim-opening width=0.62}
Gli zeri comuni di $xz$ e $yz$ nello spazio: il piano $z = 0$ e la retta $x = y = 0$. Due equazioni hanno lasciato una parte di dimensione $2$ e una parte di dimensione $1$.
:::

Questo capitolo assegna una dimensione a ogni varietà. La definizione non usa coordinate: conta quanti insiemi chiusi irriducibili si contengono strettamente l'uno nell'altro. Il teorema che la rende calcolabile dice che questo numero è un grado di trascendenza, il numero di funzioni indipendenti sulla varietà. Così possiamo trovare la dimensione dal campo delle funzioni.

Seguono altri due modi. Uno passa dalle equazioni. Prendi una singola equazione che non vale su tutta una varietà irriducibile. Allora ogni componente del suo insieme degli zeri ha dimensione una in meno, oppure non ci sono zeri. Con $m$ equazioni ogni componente ne perde al più $m$. L'altro passa dalle applicazioni. Se un'applicazione distende una varietà sopra un'altra, la sua dimensione è la dimensione della base più la dimensione di una fibra generale. Con questo teorema possiamo calcolare la dimensione di un insieme di matrici senza risolvere una sola equazione. Nel Capitolo 10 dimostreremo che ogni superficie cubica contiene una retta.

## Obiettivi

Dopo questo capitolo potrai:

- trovare la dimensione di una varietà con catene, dal suo campo delle funzioni, dalle sue equazioni e da un'applicazione;
- decidere se un morfismo è finito e proiettare una varietà proiettiva su uno spazio proiettivo con un'applicazione finita;
- stimare la dimensione di un'intersezione e dimostrare che due varietà proiettive devono incontrarsi;
- usare il teorema sulla dimensione delle fibre, anche per dimostrare che una varietà è irriducibile;
- trovare la dimensione della varietà delle matrici di rango al massimo $r$;
- sostituire una varietà con un'ipersuperficie con lo stesso campo delle funzioni;
- dimostrare che la cubica sghemba è l'intersezione di due superfici, mentre il suo ideale richiede tre generatori;
- indovinare una dimensione dal numero di punti sui campi finiti, e dire quale teorema c'è dietro.

## Prerequisiti

Da questo libro servono i primi tre capitoli.

- Capitolo 1: varietà irriducibili e componenti, anelli delle coordinate, prodotti.
- Capitolo 2: varietà proiettive, il cono affine, il Nullstellensatz proiettivo, la cubica sghemba.
- Capitolo 3: morfismi, l'immagine chiusa di una varietà proiettiva, il campo delle funzioni.

Da A5 serve il [[transcendence-degree|grado di trascendenza]] (Capitolo 11) e le [[separable-extension|estensioni separabili]] con il [[primitive-element-theorem|teorema dell'elemento primitivo]] (Capitolo 4). Da A7 servono la [[krull-dimension|dimensione di Krull]] (Capitolo 1), gli [[integral-element|elementi interi]] e le [[finite-algebra|algebre finite]] (Capitolo 5), la [[noether-normalization|normalizzazione di Noether]] (Capitolo 6) e il [[krull-principal-ideal-theorem|teorema dell'ideale principale di Krull]] (Capitolo 7).
