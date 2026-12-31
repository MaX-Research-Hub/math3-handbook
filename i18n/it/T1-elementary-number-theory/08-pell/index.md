---
title: L'equazione di Pell
source: content/T1-elementary-number-theory/08-pell/index.md
source_hash: "f865dca1"
translator: agent
reviewed_by: ""
---

Quali quadrati superano di 1 il doppio di un quadrato? Provando con numeri piccoli ottieni $3^2 = 2 \cdot 2^2 + 1$ e $17^2 = 2 \cdot 12^2 + 1$, e in mezzo $7^2 = 2 \cdot 5^2 - 1$ sbaglia di uno dall'altra parte. Le coppie $(x, y)$ sono punti a coordinate intere sulle iperboli $x^2 - 2y^2 = \pm 1$ nella @fig:pell-opening. Le frazioni $1/1$, $3/2$, $7/5$, $17/12$ sono le convergenti di $\sqrt 2$.

::: figure fig:pell-opening {fig=t1-pell-opening width=0.8}
Le iperboli $x^2 - 2y^2 = 1$ (blu) e $x^2 - 2y^2 = -1$ (arancione) con i loro primi punti a coordinate intere. Tutte e due si avvicinano alla retta tratteggiata $y = x/\sqrt 2$, e i punti si alternano tra le due: $(1, 1)$, $(3, 2)$, $(7, 5)$, poi $(17, 12)$ fuori dal disegno.
:::

L'equazione $x^2 - d y^2 = 1$ è l'equazione di Pell. Ha una storia di oltre mille anni, da Brahmagupta e Bhaskara II in India a Fermat, Eulero e Lagrange. La sua soluzione minima può essere enorme: per $d = 61$ è $x = 1766319049$. Questo capitolo mostra che l'equazione ha sempre una soluzione, trova la minima a partire dalla frazione continua di $\sqrt d$ e da questa costruisce tutte le altre.

## Obiettivi

Dopo questo capitolo potrai:

- comporre due soluzioni di $x^2 - d y^2 = 1$ in una terza, e leggere le soluzioni come numeri $x + y\sqrt d$ di norma 1;
- trovare la soluzione fondamentale dal periodo di $\sqrt d$, e dimostrare che esiste;
- scrivere ogni soluzione come potenza della fondamentale, e calcolare le soluzioni con una ricorrenza;
- applicare a mano il metodo chakravala di Bhaskara;
- decidere quando $x^2 - d y^2 = -1$ ha una soluzione, e descrivere le soluzioni di $x^2 - d y^2 = N$.

## Prerequisiti

Il Capitolo 7 è il prerequisito principale: [[cf-convergent|le convergenti]] e la loro ricorrenza (@thm:cfr-recurrence), il criterio di Legendre (@thm:cfr-legendre-criterion) e lo sviluppo di $\sqrt d$ calcolato tra interi con il suo periodo (@prop:cfr-sqrt-algorithm, @prop:cfr-galois). Da F1 ti servono [[bezout-identity|l'identità di Bézout]] e [[proof-by-induction|l'induzione]]. La @sec:pell-general usa la legge supplementare per $-1$ del Capitolo 3 (@thm:qres-supplements).
