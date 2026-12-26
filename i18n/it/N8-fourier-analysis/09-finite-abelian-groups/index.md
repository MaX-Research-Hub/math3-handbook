---
title: Gruppi abeliani finiti e trasformata rapida di Fourier
source: content/N8-fourier-analysis/09-finite-abelian-groups/index.md
source_hash: "16764717"
translator: agent
reviewed_by: ""
---

Quali onde vivono su un orologio di otto ore? Un'onda assegna a ogni ora un numero complesso di modulo $1$ e trasforma l'addizione delle ore in una moltiplicazione di numeri. Il valore all'ora $1$ determina tutti gli altri, e otto passi devono riportare al punto di partenza. Quindi questo valore è una delle otto radici ottave dell'unità, e l'orologio ha esattamente otto onde (@fig:fagr-opening).

::: figure fig:fagr-opening {fig=n8-fagr-opening width=1.0}
Le otto onde $\chi_k(j) = e^{2\pi i jk/8}$ sull'orologio $\mathbb{Z}/8\mathbb{Z}$. Ogni cerchio mostra i valori di un'onda, con le ore $j$ nei punti in cui cadono, e segmenti da $\chi_k(j)$ a $\chi_k(j + 1)$. Le onde $\chi_k$ e $\chi_{8-k}$ percorrono gli stessi punti in versi opposti.
:::

Ogni funzione su un orologio è una combinazione lineare di queste otto onde, e non c'è nessun problema di convergenza. Lo stesso vale per ogni gruppo abeliano finito. I gruppi $\mathbb{Z}/N\mathbb{Z}$ danno la trasformata discreta del suono e delle immagini. Le classi invertibili modulo $q$ danno lo strumento di Dirichlet per i primi in progressioni aritmetiche, e le sequenze di $n$ bit danno una trasformata con i soli segni $1$ e $-1$. La trasformata rapida di Fourier calcola queste somme in pochi passi, e moltiplica anche numeri lunghi.

## Obiettivi

Dopo questo capitolo potrai:

- trovare tutti i caratteri di un gruppo abeliano finito dato come prodotto di gruppi ciclici;
- sviluppare una funzione su un gruppo di questo tipo con i caratteri e dimostrare la formula di inversione, l'identità di Plancherel e la regola della convoluzione;
- scrivere l'indicatrice di una classe di resto come combinazione lineare di caratteri di Dirichlet e spiegare come questo porta ai primi in progressioni aritmetiche;
- diagonalizzare le matrici circolanti, calcolare una trasformata di Walsh-Hadamard e maggiorare il tempo di mescolamento di una passeggiata aleatoria;
- dedurre la trasformata rapida di Fourier in base 2, contarne le moltiplicazioni e programmarla per ricorsione e sul posto;
- moltiplicare polinomi e interi con tre trasformate.

## Prerequisiti

Da A2 ti serve la trasformata discreta di Fourier (@def:cip-dft, @prop:cip-dft-unitary). Da S23 ti servono le radici dell'unità (@def:uni-root-of-unity) e le somme delle loro potenze (@prop:uni-power-sums). Da F1 ti servono le classi di resto (@def:residue-class), gli inversi modulo $n$ (@prop:inverse-mod-n), la funzione $\varphi$ di Eulero (@def:euler-phi) e il teorema cinese dei resti (@thm:chinese-remainder). Le poche parole sui gruppi che il capitolo usa sono spiegate nella Sezione 9.2. I Capitoli 1 e 3 sono il modello per le formule sulla circonferenza, ma qui nessuna dimostrazione dipende da quei capitoli.
