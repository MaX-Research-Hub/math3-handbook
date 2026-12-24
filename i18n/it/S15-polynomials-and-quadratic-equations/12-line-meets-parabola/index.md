---
title: "Una retta incontra una parabola: sistemi con un'equazione di secondo grado"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/index.md
source_hash: "896a3f84"
translator: agent
reviewed_by: ""
---

Una palla lascia la mano a 2 m di altezza. Segue la traiettoria $y = 2 + x - 0.1x^2$, dove $x$ è la distanza lungo il terreno e $y$ è l'altezza, entrambi in metri. Una rampa rettilinea parte dai piedi di chi lancia e sale lungo la retta $y = 0.4x + 0.4$. Dove la palla colpisce la rampa?

Nel punto d'impatto la palla e la rampa hanno la stessa altezza per lo stesso $x$. Quindi servono i valori di $x$ e $y$ che soddisfano insieme entrambe le equazioni:
$$ 2 + x - 0.1x^2 = 0.4x + 0.4. $$
Moltiplica per $-10$ e porta tutti i termini da una parte: $x^2 - 6x - 16 = 0$, cioè $(x - 8)(x + 2) = 0$. Le radici sono $8$ e $-2$. La rampa parte da $x = 0$, quindi la radice $-2$ non è un punto della rampa. La palla colpisce la rampa in $x = 8$, all'altezza $0.4 \cdot 8 + 0.4 = 3.6$ m (@fig:sys-opening).

::: figure fig:sys-opening {fig=s15-sys-opening width=0.8}
La traiettoria $y = 2 + x - 0.1x^2$ della palla e la rampa $y = 0.4x + 0.4$ per $x \ge 0$. Si incontrano in $(8, 3.6)$. Le parti tratteggiate prolungano i due grafici verso sinistra. Lì si incontrano una seconda volta, in $(-2, -0.4)$, ma questo punto non sta sulla rampa.
:::

In S14 hai risolto sistemi di due equazioni di primo grado. Il grafico di ogni equazione era una retta, e la soluzione era il punto in cui le rette si incontrano. In questo capitolo una delle due equazioni è di secondo grado. Il metodo di sostituzione di S14 funziona ancora e porta a un'equazione di secondo grado. Il discriminante di questa equazione dice quanti punti in comune hanno la retta e la parabola. Quando c'è esattamente un punto, la retta tocca la parabola: è una tangente. Con le formule di Viète del Capitolo 11 risolviamo anche sistemi come $x + y = 5$, $xy = 6$.

::: note {for=teachers}
La Sezione 1 risolve sistemi con un'equazione di primo grado e una di secondo grado per sostituzione. La Sezione 2 conta i punti comuni tra una retta e una parabola con il discriminante. La Sezione 3 definisce la tangente a una parabola come una retta con esattamente un punto comune, non parallela all'asse, e ne trova la pendenza dalla radice doppia. La Sezione 4 risolve sistemi simmetrici con la somma e il prodotto. La Sezione 5 interseca due parabole. Il capitolo usa tutti gli strumenti del volume, quindi è anche un ripasso. Gli errori più comuni sono trovare $x$ e dimenticare $y$, calcolare $y$ dall'equazione sbagliata e perdere la seconda soluzione $(y, x)$ di un sistema simmetrico. La tangente prepara la derivata in N1; qui la troviamo solo con l'algebra.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. risolvere un sistema con un'equazione di primo grado e una di secondo grado per sostituzione, e verificare le soluzioni in entrambe le equazioni;
2. stabilire con il discriminante se una retta incontra una parabola in due punti, in un punto o in nessun punto;
3. trovare la tangente a una parabola in un punto dato e le tangenti che passano per un punto dato;
4. risolvere sistemi simmetrici in $x + y$ e $xy$ con le formule di Viète;
5. trovare i punti comuni di due parabole, e di una retta e una circonferenza $x^2 + y^2 = r^2$.

## Che cosa ti serve

Da S14 ti servono le rette $y = mx + n$ con pendenza $m$ e il metodo di sostituzione per un sistema di due equazioni di primo grado (S14, Capitoli 3 e 7). Dal Capitolo 6 ti servono la legge di annullamento del prodotto (@thm:zp-zero-product) e il fatto che un'equazione di secondo grado ha al massimo due radici (@prop:zp-at-most-two). Dal Capitolo 8 ti servono il discriminante e il numero di radici (@thm:qf-discriminant) e la radice doppia (@def:qf-double-root). Dal Capitolo 9 ti serve la parabola (@def:par-parabola). Dal Capitolo 11 ti servono i numeri con una data somma e un dato prodotto (@prop:vieta-converse).
