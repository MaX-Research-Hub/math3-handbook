---
title: "Curve disegnate nel tempo: equazioni parametriche"
source: content/S24-precalculus/06-parametric-curves/index.md
source_hash: "cc4aa8bf"
translator: agent
reviewed_by: ""
---

Una bicicletta percorre di notte una strada rettilinea e un piccolo catarifrangente è fissato sul bordo della ruota anteriore. Una macchina fotografica su treppiede tiene l'otturatore aperto mentre la bicicletta passa. La ruota ha raggio 0.35 metri. Che forma disegna il catarifrangente sulla fotografia? A che distanza tra loro sono i punti in cui tocca la strada? Quanto sale in alto? Quando la bicicletta procede a velocità costante, anche il catarifrangente si muove a velocità costante?

::: figure fig:pmc-opening {fig=s24-pmc-opening width=0.95}
Una ruota di raggio 1 rotola verso destra senza slittare, mostrata dopo un quarto, mezzo, tre quarti e un giro completo. Il catarifrangente sul bordo parte dal punto più basso e disegna un arco, largo $2\pi$ e alto 2.
:::

La @fig:pmc-opening mostra la curva. Non è il grafico di nessuna delle dodici funzioni della @sec:twelve-functions, e non è una conica. Eppure è facile da descrivere se si dice dove si trova il catarifrangente a ogni istante. Il centro della ruota si muove lungo una retta, il catarifrangente gira attorno al centro, e la posizione all'istante $t$ è la somma dei due moti. La curva è una cicloide. Questo capitolo descrive le curve in questo modo, con due coordinate che sono entrambe funzioni di un numero $t$. Molte curve che non hanno un'equazione $y = f(x)$ diventano semplici in questa forma, e il moto lungo la curva ha una velocità che possiamo calcolare. Alla fine del capitolo rispondiamo a tutte e tre le domande. L'ultima risposta è una sorpresa: il punto più alto della ruota va a velocità doppia rispetto alla bicicletta, e quello più basso non si muove affatto.

::: note {for=teachers}
La @sec:pmc-motion definisce una curva parametrica come una coppia di funzioni di $t$, la rappresenta da una tabella e sottolinea che una curva è più della sua traiettoria. La @sec:pmc-eliminate trasforma le equazioni parametriche in un'unica equazione in $x$ e $y$ e mostra come si perde l'informazione su quale parte viene percorsa. La @sec:pmc-cycloid ricava la cicloide dalla condizione di rotolamento ed esamina i punti interni ed esterni alla ruota. La @sec:pmc-lissajous studia le curve $x = \sin(at + \varphi)$, $y = \sin(bt)$ e spiega quando si chiudono. La @sec:pmc-speed calcola le velocità riducendo il passo temporale, per la circonferenza goniometrica, per la palla lanciata e per la ruota che rotola, senza usare la parola derivata. Gli errori tipici sono cercare $t$ come un angolo nel disegno, dimenticare gli intervalli di $x$ e $y$ dopo aver eliminato $t$ e lavorare in gradi dove la condizione di rotolamento richiede radianti. Un software per grafici che rappresenta curve parametriche aiuta molto in questo capitolo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. tracciare una curva data da $x = f(t)$, $y = g(t)$ a partire da una tabella, indicandone il verso, e trovare gli istanti in cui passa per un punto dato;
2. eliminare il parametro per trovare un'equazione in $x$ e $y$, e dire quale parte di quella curva viene percorsa;
3. scrivere equazioni parametriche di rette, segmenti, circonferenze ed ellissi, e ricavare la cicloide $x = r(t - \sin t)$, $y = r(1 - \cos t)$;
4. decidere quando una curva di Lissajous si chiude, e leggere dal disegno il rapporto tra le sue due frequenze;
5. trovare la velocità di un punto in movimento e il suo modulo, con intervalli di tempo sempre più piccoli, per la circonferenza goniometrica, una palla lanciata e una ruota che rotola.

## Che cosa ti serve

Da S9 servono la [[speed|velocità]]e la [[average-speed|velocità media]]. Da S15 serve la [[quadratic-function|funzione di secondo grado]] e la sua parabola. Da S19 servono i [[radian|radianti]], la [[unit-circle|circonferenza goniometrica]], le [[trigonometric-function|funzioni seno e coseno di un numero reale]], l'[[pythagorean-identity|identità pitagorica]], le [[addition-formulas|formule di addizione]], le [[double-angle-formulas|formule di duplicazione]], le [[periodic-function|funzioni periodiche]] e la @prop:rad-arc-sector sulla lunghezza di un arco. Da S23 servono i [[position-vector|vettori posizione]] e le [[parametric-equations|equazioni parametriche]] di una retta. Da questo libro serve $\frac{\sin x}{x}$ vicino a 0 dal @thm:nfo-sinc, e l'ellisse e l'iperbole della @sec:con-ellipse e della @sec:con-hyperbola.
