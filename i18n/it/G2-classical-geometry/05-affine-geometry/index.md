---
title: Geometria affine
source: content/G2-classical-geometry/05-affine-geometry/index.md
source_hash: "a333fafe"
translator: agent
reviewed_by: ""
---

Metti un peso di $1$ nel vertice $A$ di un triangolo, un peso di $1$ in $B$ e un peso di $2$ in $C$. Il centro di massa dei tre pesi è il punto $X = \tfrac14 A + \tfrac14 B + \tfrac12 C$ della @fig:afg-opening. Questa descrizione di $X$ non usa né lunghezze né angoli. Se deformi il triangolo con uno scorrimento, i tre pesi descrivono ancora l'immagine di $X$.

::: figure fig:afg-opening {fig=g2-afg-opening width=0.62}
Coordinate baricentriche in un triangolo $ABC$. Su ciascuna retta parallela a un lato, un peso è fisso. Il punto $X$ ha i pesi $(1/4, 1/4, 1/2)$.
:::

La geometria affine lascia perdere distanze e angoli, e tiene le rette, le parallele e i rapporti tra segmenti paralleli. I piani affini finiti della @sec:hax-finite-models sono anch'essi modelli. Lo strumento è l'algebra lineare: la differenza di due punti è un vettore, e una somma pesata di punti ha senso quando i pesi hanno somma $1$.

## Obiettivi

Dopo questo capitolo saprai:

- determinare coordinate baricentriche, inviluppi affini e la dimensione di una congiungente;
- determinare la trasformazione affine che manda una base affine in punti assegnati;
- dimostrare il teorema fondamentale della geometria affine su $\mathbb{R}$;
- dimostrare i teoremi di Ceva e di Menelao;
- dimostrare i teoremi di Radon e di Helly, e calcolare l'inviluppo convesso di punti nel piano.

## Prerequisiti

Da A1 servono spazi vettoriali, applicazioni lineari, basi e dimensione, e le matrici affini della @sec:graphics (@prop:affine-matrix). Da A3 serve il [[general-linear-group|gruppo lineare generale]] e il prodotto semidiretto della @sec:sdp-semidirect.
