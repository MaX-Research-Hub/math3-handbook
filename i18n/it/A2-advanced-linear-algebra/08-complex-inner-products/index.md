---
title: Spazi complessi con prodotto interno
source: content/A2-advanced-linear-algebra/08-complex-inner-products/index.md
source_hash: "399a5d14"
translator: agent
reviewed_by: ""
---

Una scheda audio registra un segnale come una lista di numeri, otto campioni $x_0, \dots, x_7$. Per trovare le frequenze nel segnale, si scrive $x$ nella base delle onde pure della @fig:cip-opening. Le componenti di questi vettori sono numeri complessi su una circonferenza. Gli otto vettori sono ortonormali, quindi ogni coefficiente è un prodotto scalare, come in A1. Ma il prodotto scalare deve essere nuovo. Il prodotto scalare $\sum_j z_jw_j$ di A1 dà $(1, i) \cdot (1, i) = 1 + i^2 = 0$, e un vettore non nullo di lunghezza 0 invalida ogni teorema sulle lunghezze.

::: figure fig:cip-opening {fig=a2-cip-opening width=0.95}
La base di Fourier di $\mathbb{C}^8$. La riga $k$ mostra il vettore $f_k$: l'elemento $j$ è il numero complesso $e^{2\pi i jk/8}/\sqrt8$, disegnato come una freccia nel proprio piccolo piano complesso. La riga 0 sta ferma, la riga 1 (colorata) ruota di un ottavo di giro verso sinistra a ogni passo, la riga 4 si inverte, e la riga 7 (colorata) ruota di un ottavo verso destra. Le otto righe sono ortonormali rispetto al prodotto scalare di questo capitolo.
:::

La soluzione è coniugare le componenti di uno dei due vettori: $\langle z, w \rangle = \overline{z_1}w_1 + \dots + \overline{z_n}w_n$. Allora $\langle z, z \rangle = |z_1|^2 + \dots + |z_n|^2$ è positivo per $z \neq 0$. Con questa sola modifica, la geometria di A1 si estende agli spazi complessi. Il capitolo studia quindi l'aggiunta $T^*$ di un operatore, gli operatori unitari, che preservano le lunghezze, e gli operatori autoaggiunti $T = T^*$, che hanno autovalori reali. La meccanica quantistica è scritta in questo linguaggio. L'ultima sezione torna al segnale: le sue coordinate nella base di Fourier sono la trasformata discreta di Fourier.

## Obiettivi

Dopo questo capitolo saprai:

- fare calcoli con il prodotto scalare di $\mathbb{C}^n$ e di funzioni complesse;
- dimostrare la disuguaglianza di Cauchy-Schwarz e applicare il processo di Gram-Schmidt su $\mathbb{C}$;
- scrivere un funzionale lineare come prodotto scalare con un vettore fissato;
- trovare l'aggiunta di un'applicazione come trasposta coniugata della sua matrice;
- verificare se un operatore è unitario;
- dimostrare che un operatore autoaggiunto ha autovalori reali, e scomporre un operatore qualsiasi come $A + iB$;
- calcolare coefficienti di Fourier e la trasformata discreta di Fourier.

## Prerequisiti

Da A1 servono il [[inner-product|prodotto scalare]], le [[orthonormal-basis|basi ortonormali]], il processo di [[gram-schmidt|Gram-Schmidt]], le [[orthogonal-projection|proiezioni ortogonali]], le [[orthogonal-matrix|matrici ortogonali]] e le [[symmetric-matrix|matrici simmetriche]]. Dall'algebra della scuola servono i numeri complessi, il coniugato $\bar z$, il modulo $|z|$ e la forma $e^{i\theta}$. Da questo libro servono lo spazio duale del Capitolo 3 (@def:dual-space) e l'applicazione duale $T'$ (@def:dual-map). La @sec:cip-fourier usa integrali di funzioni continue da N1.
