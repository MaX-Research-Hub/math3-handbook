---
title: Insiemi aperti, limiti e continuità
source: content/N2-multivariable-calculus/02-open-sets-continuity/index.md
source_hash: "6c6361eb"
translator: agent
reviewed_by: ""
---

Una carta meteorologica mostra la pressione atmosferica come funzione di due variabili, la longitudine e la latitudine. Un meteorologo legge la carta vicino a un punto: se la pressione in una città è alta, la pressione nelle città vicine è alta anch'essa. Questa è la continuità, che richiede una nozione di «attorno a un punto» nel piano. Sulla retta quella nozione è un intervallo $(a - r, a + r)$. In $\mathbb{R}^n$ è una palla, l'insieme dei punti a distanza minore di $r$ dal centro. La @fig:top-open-closed mostra una palla senza il suo bordo, una palla con il suo bordo e un insieme che non è né aperto né chiuso.

::: figure fig:top-open-closed {fig=n2-open-closed width=0.95}
Tre insiemi del piano. (a) Il disco aperto $x^2 + y^2 < 1$: il suo bordo, disegnato tratteggiato, non gli appartiene, e ogni suo punto ha attorno a sé un piccolo disco contenuto nell'insieme. (b) Il disco chiuso $x^2 + y^2 \le 1$, con il suo bordo. (c) Il disco con la sola metà superiore del bordo: non è né aperto né chiuso.
:::

Questo capitolo estende la topologia della retta da N1 a $\mathbb{R}^n$. Le palle forniscono gli insiemi aperti e chiusi, e con essi l'interno, la chiusura e il bordo di un insieme. Le successioni di punti convergono quando converge ogni coordinata, così la maggior parte dei teoremi sulle successioni di N1 si estende coordinata per coordinata. Il teorema di Bolzano-Weierstrass vale in $\mathbb{R}^n$, e fornisce gli insiemi compatti: per il teorema di Heine-Borel, sono gli insiemi chiusi e limitati. Vengono poi i limiti e la continuità delle funzioni di più variabili, con un'avvertenza: una funzione può avere limite 0 lungo ogni retta passante per un punto e non avere comunque limite in quel punto. I due teoremi di N1 sulle funzioni continue su $[a, b]$ diventano teoremi sugli insiemi compatti: una funzione continua ammette un massimo ed è uniformemente continua su di essi. Il capitolo si conclude con gli insiemi connessi per cammini, sui quali vale il teorema dei valori intermedi.

## Obiettivi

Dopo questo capitolo sei in grado di:

- stabilire se un insieme di $\mathbb{R}^n$ è aperto, chiuso, limitato o compatto, e determinare il suo interno, la sua chiusura e il suo bordo;
- calcolare limiti di successioni in $\mathbb{R}^n$ coordinata per coordinata;
- dimostrare che una funzione di più variabili è continua, oppure che un limite non esiste, con due cammini di avvicinamento;
- applicare il teorema di Weierstrass agli insiemi compatti e il teorema dei valori intermedi agli insiemi connessi per cammini.

## Prerequisiti

Dal Capitolo 1 servono la norma euclidea e la distanza (@def:euclidean-norm, @def:distance-rn), la maggiorazione di una coordinata tramite la norma (@eq:rn-coordinate-bound) e l'equivalenza tra norme (@thm:norms-equivalent). Da N1 servono i limiti di successione (@def:sequence-limit), le sottosuccessioni e il teorema di Bolzano-Weierstrass (@def:subsequence, @thm:bolzano-weierstrass), gli intervalli incapsulati (@prop:reals-nested-intervals) e le successioni di Cauchy (@thm:cauchy-criterion). Servono inoltre la continuità e il criterio sequenziale (@def:continuous-at, @thm:sequential-criterion), e i teoremi dei valori intermedi, di Weierstrass e di Heine-Cantor (@thm:intermediate-value, @thm:extreme-value, @thm:heine-cantor).
