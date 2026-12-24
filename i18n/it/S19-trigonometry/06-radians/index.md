---
title: "Radianti: angoli misurati con gli archi"
source: content/S19-trigonometry/06-radians/index.md
source_hash: "b6b06f2f"
translator: agent
reviewed_by: ""
---

Un pendolo ha un filo lungo 1 m. Oscilla di $20^\circ$ a destra della verticale, come nella @fig:rad-opening. Di quanto si sposta il peso lungo la sua traiettoria? Il percorso è un arco di circonferenza di raggio 1 m e l'angolo è $\frac{20}{360}$ di un giro completo. Quindi l'arco è $\frac{20}{360}$ della circonferenza $2\pi$ m, cioè $\frac{\pi}{9} \approx 0.349$ m.

::: figure fig:rad-opening {fig=s19-rad-opening width=0.4}
Un pendolo lungo 1 m oscilla di $20^\circ$. Il peso si muove lungo l'arco $s$ di una circonferenza con centro nel punto di sospensione.
:::

La risposta contiene un fastidioso fattore $\frac{2\pi}{360}$. Viene dai 360 gradi di un giro completo, una scelta antica senza alcuna ragione geometrica. In questo capitolo misuriamo un angolo con l'arco che intercetta su una circonferenza di raggio 1. Con questa misura il pendolo lungo 1 m oscilla di un angolo 0.349 e il peso percorre 0.349 m. La nuova unità è il radiante. Rende semplici le formule per gli archi, i settori e le velocità di rotazione. Trasforma inoltre il seno e il coseno in funzioni di numeri reali, che potremo disegnare nel Capitolo 7.

::: note {for=teachers}
La Sezione 1 definisce la misura in radianti di un angolo come l'arco sulla circonferenza goniometrica, con il segno e il numero di giri del Capitolo 5. Ne segue la regola $180^\circ = \pi$ radianti. La Sezione 2 dà l'arco $r\theta$, il settore $\frac12 r^2\theta$ e la velocità $r\omega$ di un punto su una ruota che gira. La Sezione 3 avvolge la retta dei numeri attorno alla circonferenza goniometrica e definisce $\sin t$ e $\cos t$ per ogni numero reale $t$. La Sezione 4 dimostra $\sin x < x < \tan x$ per $0 < x < \frac{\pi}{2}$ con le aree e spiega perché $\sin x \approx x$ per $x$ piccolo. L'errore più comune è una calcolatrice nella modalità sbagliata. Chiedi agli studenti di prevedere il segno e l'entità di ogni valore prima di premere il tasto.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. spiegare che cos'è un angolo di 1 radiante ed effettuare conversioni tra gradi e radianti;
2. calcolare la lunghezza di un arco e l'area di un settore a partire dal raggio e dall'angolo in radianti;
3. usare la velocità angolare di una ruota che gira per calcolare la velocità di un punto su di essa;
4. calcolare $\sin t$, $\cos t$ e $\tan t$ per numeri reali $t$ come $\frac{5\pi}{6}$, $-\frac{\pi}{4}$ e $7\pi$;
5. dimostrare che $\sin x < x < \tan x$ per $0 < x < \frac{\pi}{2}$ e usare $\sin x \approx x$ per angoli piccoli.

## Che cosa ti serve

Dal Capitolo 5 ti servono la [[unit-circle|circonferenza goniometrica]], il punto $P(\theta) = (\cos\theta, \sin\theta)$ di un angolo in posizione normale (@def:uci-sin-cos), gli angoli coterminali e le regole del @thm:uci-symmetry. Da S7 ti servono la lunghezza $2\pi r$ della circonferenza (@prop:circum-formula) e l'area di un settore circolare (@prop:disc-sector).
