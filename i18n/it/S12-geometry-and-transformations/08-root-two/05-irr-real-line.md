---
title: La retta dei numeri reali
source: content/S12-geometry-and-transformations/08-root-two/05-irr-real-line.md
source_hash: "69d955b4"
translator: agent
reviewed_by: ""
---

Sappiamo che $\sqrt{2}$ non è una frazione. Però è una lunghezza, la diagonale di un quadrato di lato 1. Quindi ha un posto sulla retta dei numeri, e possiamo trovare quel posto con un compasso.

::: algorithm alg:irr-compass (Portare la radice di 2 sulla retta dei numeri)
1. Disegna la retta dei numeri e, sul segmento da 0 a 1, disegna un quadrato di lato 1.
2. Metti la punta del compasso su 0 e aprilo fino al vertice opposto del quadrato. L'apertura è la diagonale, $\sqrt{2}$.
3. Ruota il compasso verso la retta dei numeri. Incontra la retta nel punto $\sqrt{2}$.
:::

La @fig:irr-compass (a) mostra i passi. Questa è una [[ruler-compass-construction|costruzione con riga e compasso]], come nel Capitolo 3. La parte (b) porta $\pi$ sulla retta in un modo diverso, con una ruota di diametro 1 che compie un giro completo.

::: figure fig:irr-compass {fig=s12-irr-compass width=0.95}
(a) La diagonale del quadrato unitario sul segmento da 0 a 1 ruota verso la retta dei numeri e segna $\sqrt{2}$. (b) Una ruota di diametro 1 compie un giro completo da 0, e il punto iniziale del suo bordo arriva a $\pi$.
:::

## Frazioni dappertutto, ma non in ogni punto

Tra due frazioni diverse c'è sempre una terza: la loro media sta in mezzo. Tra $\frac{7}{5}$ e $\frac{3}{2}$ c'è $\frac{29}{20}$, tra $\frac{7}{5}$ e $\frac{29}{20}$ c'è $\frac{57}{40}$, e così via. Quindi le frazioni sono molto vicine in ogni parte della retta. La @fig:irr-closer mostra le frazioni della @sec:irr-search vicino a $\sqrt{2}$. Esse arrivano da sinistra e da destra, sempre più vicine, ma nessuna cade su $\sqrt{2}$.

::: figure fig:irr-closer {fig=s12-irr-closer width=0.9}
La retta in alto va da 1.3 a 1.55. La frazione $\frac{7}{5}$ è a sinistra di $\sqrt{2}$, mentre $\frac{10}{7}$ e $\frac{3}{2}$ sono a destra. La retta in basso ingrandisce la parte da 1.413 a 1.417. La frazione $\frac{41}{29}$ è a sinistra, mentre $\frac{99}{70}$ e $\frac{17}{12}$ sono a destra. Nessuna frazione si trova esattamente su $\sqrt{2}$.
:::

Quindi le frazioni lasciano dei vuoti sulla retta, anche se in ogni piccolo intervallo c'è una frazione. Il punto $\sqrt{2}$ è in uno di questi vuoti, così come $\sqrt{3}$, $1 + \sqrt{2}$ e $\pi$. I vuoti sono molti più delle frazioni, ma la dimostrazione di questo appartiene a un libro successivo.

## Decimali che non finiscono mai e non si ripetono mai

La scrittura decimale di una frazione finisce o si ripete, come $0.25$ e $0.333\ldots$. Inoltre ogni decimale che finisce o si ripete è una frazione. Quindi un numero irrazionale ha una scrittura decimale che non finisce mai e non si ripete mai, come $\sqrt{2} = 1.41421356\ldots$ oppure $0.101001000100001\ldots$. Il secondo numero ha blocchi di 0 che crescono di uno ogni volta.

Ogni punto della retta dei numeri ha una scrittura decimale: il procedimento della @sec:sqr-between ne trova le cifre una dopo l'altra. E ogni decimale, che finisca, si ripeta o non faccia né l'una né l'altra cosa, indica un punto della retta. Questo ci dà la famiglia completa dei numeri.

::: definition def:irr-real (Numero reale)
Un **numero reale** è un numero con una scrittura decimale che finisce, si ripete o va avanti per sempre senza ripetersi. I numeri reali sono esattamente i punti della retta dei numeri. Un numero reale è razionale o irrazionale, non entrambi.
:::

La @fig:irr-families mostra le famiglie dei numeri. I numeri naturali sono dentro gli interi relativi, gli interi relativi sono dentro i numeri razionali, e i numeri razionali e i numeri irrazionali insieme formano i numeri reali.

::: figure fig:irr-families {fig=s12-irr-families width=0.8}
I numeri reali si dividono in due parti. I numeri razionali contengono gli interi relativi, e gli interi relativi contengono i numeri naturali. I numeri irrazionali, come $\sqrt{2}$ e $\pi$, sono fuori dai numeri razionali.
:::

::: example ex:irr-sort (Classificare i numeri)
I numeri $0.25 = \frac{1}{4}$, $\sqrt{9} = 3$, $\frac{1}{3} = 0.333\ldots$ e $-5$ sono razionali. I numeri $\sqrt{2}$, $\sqrt{40}$, $1 + \sqrt{2}$ e $\pi$ sono irrazionali. Tutti e otto sono numeri reali.
:::

::: check chk:irr-real-line
1. Descrivi come portare $\sqrt{2}$ sulla retta dei numeri con un compasso. Dove va $-\sqrt{2}$?
2. Trova una frazione tra $\frac{41}{29}$ e $\frac{3}{2}$.
3. Classifica in razionali e irrazionali: $0.75$, $\sqrt{16}$, $\sqrt{17}$, $0.\overline{12}$, $2\pi$.
:::
