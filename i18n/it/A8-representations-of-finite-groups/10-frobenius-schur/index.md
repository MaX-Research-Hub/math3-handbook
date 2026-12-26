---
title: Rappresentazioni reali e quaternioniche, e indicatore di Frobenius-Schur
source: content/A8-representations-of-finite-groups/10-frobenius-schur/index.md
source_hash: "4bfb9c5d"
translator: agent
reviewed_by: ""
---

Nel Capitolo 4 abbiamo trovato che $D_4$ e $Q_8$ hanno la stessa tabella dei caratteri (@prop:ctab-d4-q8). In entrambi, il carattere $\psi$ di grado $2$ è $2, -2, 0, 0, 0$. Per $D_4$ le simmetrie di un quadrato danno $\psi$ con matrici reali. Per $Q_8$ nessuna base lo fa. Quindi la tabella non dice quali rappresentazioni sono reali, ma un conteggio di quadrati sì: sei elementi di $D_4$ hanno quadrato $1$, e due di $Q_8$.

::: figure fig:fsi-opening {fig=a8-fsi-opening width=0.95}
A sinistra: $D_4$ agisce su un quadrato con matrici reali. A destra: gli otto elementi $\pm 1, \pm i, \pm j, \pm k$ di $Q_8$. Entrambi hanno il carattere $\psi = (2, -2, 0, 0, 0)$. Gli elementi con quadrato $1$ sono contrassegnati: sei in $D_4$, due in $Q_8$.
:::

Il capitolo classifica le rappresentazioni irriducibili su $\mathbb{C}$ in tre tipi: reali, complesse e quaternioniche. Una forma bilineare invariante le distingue: è simmetrica, assente o alternante. L'indicatore di Frobenius-Schur $\nu(\chi) = \frac{1}{|G|}\sum_g \chi(g^2)$ vale $1$, $0$ oppure $-1$, e determina il tipo a partire dalla tabella e dall'applicazione di elevamento al quadrato. Gli stessi numeri contano le radici quadrate in $G$ e danno i fattori di $\mathbb{R}[G]$.

## Obiettivi

Dopo questo capitolo saprai:

- determinare il tipo di una rappresentazione irriducibile, con le forme invarianti o con l'indicatore;
- contare le radici quadrate di ogni elemento di un gruppo, e le permutazioni con quadrato $1$;
- contare le classi reali e i caratteri a valori reali di un gruppo;
- scrivere $\mathbb{R}[G]$ come prodotto di anelli di matrici su $\mathbb{R}$, $\mathbb{C}$ e $\mathbb{H}$, e calcolare un indice di Schur in casi piccoli.

## Prerequisiti

Servono il duale (@def:rgal-dual), il prodotto scalare invariante (@thm:msk-invariant-inner-product), i caratteri delle costruzioni e dei due quadrati (@prop:chor-constructions, @prop:chor-sym-alt) e gli idempotenti centrali (@thm:chor-central-idempotents). Da A2 servono le forme bilineari (@def:form-bilinear) e la scomposizione di $V \otimes V$ (@prop:wedge-tensor-square). La @sec:fsi-real-algebra usa A6: il @thm:artw-artin-wedderburn, il @thm:csa-frobenius e il @thm:csa-skolem-noether. La @sec:fsi-square-roots usa anche la @sec:symr-lattice.
