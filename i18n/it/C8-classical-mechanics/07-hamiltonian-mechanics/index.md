---
title: "Meccanica hamiltoniana su $T^*Q$"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/index.md
source_hash: "32c00b4a"
translator: agent
reviewed_by: ""
---

Perché il ritratto di fase del pendolo usa l'angolo $q$ e il momento $p$, e non l'angolo e la velocità? Per il pendolo della @fig:hmec-opening le due immagini differiscono solo per la scala dell'asse verticale. Per la maggior parte dei sistemi la differenza è maggiore. Un flusso nelle variabili $(q, p)$ conserva l'area di ogni regione di stati, mentre nelle variabili $(q, v)$ non è detto che lo faccia. In questo capitolo la meccanica passa dalle velocità ai momenti.

::: figure fig:hmec-opening {fig=c8-hmec-opening width=0.9}
Il ritratto di fase del pendolo $H = \frac12p^2 - \cos q$ nel piano di $q$ e $p$. Le orbite girano in senso orario attorno allo stato di quiete. La separatrice $p = \pm 2\cos(q/2)$ distingue le oscillazioni (in colore) dalle rotazioni. Gli stati al suo interno formano una regione di area $16$.
:::

Un momento è un covettore: prende una velocità e dà un numero. Gli stati $(q, p)$ formano quindi il fibrato cotangente $T^*Q$. La derivata di $L$ rispetto alla velocità trasporta $TQ$ in $T^*Q$ e trasforma le equazioni di Lagrange nelle equazioni di Hamilton. Sono del primo ordine e una sola funzione $H$ le contiene tutte. Il fibrato $T^*Q$ possiede una $2$-forma $\omega$ che ogni flusso di questo tipo conserva. Da ciò ricaviamo il teorema di Liouville sul volume dello spazio delle fasi e il teorema di Poincaré, secondo cui in una regione limitata alcuni stati tornano infinite volte.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare l'applicazione di Legendre di una lagrangiana e dire quando è una biiezione con inversa liscia;
- trovare la trasformata di Legendre di una funzione convessa, a mano e con il metodo di Newton;
- passare da $L$ a $H$ e viceversa, e scrivere le equazioni di Hamilton di un sistema;
- spiegare perché queste equazioni hanno la stessa forma in ogni carta di $Q$ e scriverle sulla sfera;
- dimostrare che un flusso hamiltoniano conserva il volume dello spazio delle fasi e vedere come l'attrito lo riduce;
- calcolare l'area di una regione di stati trasportata da un flusso;
- dimostrare il teorema di ricorrenza di Poincaré e dire che cosa non afferma;
- scrivere la funzione hamiltoniana di un pianeta, di una carica in un campo magnetico e di un pendolo sferico.

## Prerequisiti

Dal Capitolo 2 servono le equazioni di Lagrange su $TQ$ (@thm:lagm-coordinate-free), i sistemi naturali (@def:lagm-natural-system) e la funzione energia (@def:lagm-energy-function). Da G4 serve il [[cotangent-bundle|fibrato cotangente]] con le sue carte naturali (@def:tgt-cotangent-bundle), la forma canonica $\omega$ (@thm:dfm-symplectic-canonical) e i flussi (@thm:vff-fundamental-flows). Da N4 servono i [[hamiltonian-system|sistemi hamiltoniani]] (@def:lyap-hamiltonian), l'equazione variazionale (@thm:dep-differentiable) e il volume di una regione mobile (@prop:dep-volume). Da N2 servono le [[convex-function-rn|funzioni convesse]] su $\mathbb{R}^n$ e il cambio di variabili (@thm:change-of-variables).
