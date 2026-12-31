---
title: Gruppi compatti e il teorema di Peter-Weyl
source: content/G12-lie-groups/07-peter-weyl-theorem/index.md
source_hash: "f0f4e76c"
translator: agent
reviewed_by: ""
---

Ruota una sfera di $90^\circ$ attorno a un asse scelto a caso. Poi ruotala di nuovo attorno a un nuovo asse casuale, e ancora. Il punto marchiato sulla sfera si muove sulla superficie, e dopo alcuni giri ogni traccia della sua posizione iniziale è perduta (@fig:pewe-opening). Quanti giri servono?

::: figure fig:pewe-opening {fig=g12-pewe-opening width=1.0}
Una sfera dopo 1, 2 e 4 rotazioni di $90^\circ$ attorno ad assi casuali. I punti sono 400 posizioni possibili del punto che si trovava al polo nord. Dopo un giro sono tutti nell'emisfero superiore. Dopo quattro giri hanno un aspetto uniforme.
:::

Una passeggiata aleatoria sulla circonferenza è facile da studiare con una serie di Fourier, perché le funzioni $e^{imt}$ sono insieme omomorfismi e base ortonormale. Per un gruppo non abeliano, le matrici prendono il posto di questi numeri. In questo capitolo dimostriamo che gli elementi delle rappresentazioni matriciali unitarie di un gruppo compatto bastano a costruire ogni funzione in $L^2(G)$. La dimostrazione trova le rappresentazioni come autospazi di operatori integrali.

La Sezione 7.2 dimostra che gli elementi sono ortogonali, e le Sezioni 7.3 e 7.4 contengono gli operatori e il teorema. La Sezione 7.5 deduce che ogni gruppo di Lie compatto è un gruppo di matrici. La Sezione 7.6 contiene la serie di Fourier, la Sezione 7.7 tutte le rappresentazioni unitarie, e la Sezione 7.8 le funzioni sulle sfere e sugli spazi proiettivi. La Sezione 7.9 risponde alla domanda sulla sfera.

## Obiettivi

Dopo questo capitolo potrai:

- usare l'ortogonalità dei coefficienti matriciali e dei caratteri per decomporre una rappresentazione;
- spiegare perché un operatore di convoluzione è compatto, e come i suoi autospazi dimostrano il teorema di Peter e Weyl;
- dimostrare che un gruppo di Lie compatto è isomorfo a un gruppo chiuso di matrici unitarie;
- scrivere una funzione su un gruppo compatto come serie di Fourier, e calcolare la sua norma dai coefficienti;
- trovare le parti irriducibili di $L^2(G/H)$ mediante la reciprocità di Frobenius;
- limitare la distanza di una passeggiata aleatoria su un gruppo compatto dalla misura di Haar.

## Prerequisiti

 Dai Capitoli 2 e 3: gli omomorfismi continui sono lisci, e i sottogruppi chiusi sono gruppi di Lie. Dal Capitolo 5: la misura di Haar e i prodotti scalari inarianti. Dal Capitolo 6: le rappresentazioni irriducibili di $SU(2)$ e $SO(3)$ e i loro caratteri. Dalla Nota 3: il teorema di Stone-Weierstrass. Dalla Nota 6: gli spazi $L^p$ e il teorema di Fubini. Dalla Nota 7: i sistemi ortonormali completi e il teorema spettrale per operatori autoaggiunti compatti.
