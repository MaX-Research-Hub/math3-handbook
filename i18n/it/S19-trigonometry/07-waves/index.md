---
title: "Onde: i grafici del seno e del coseno"
source: content/S19-trigonometry/07-waves/index.md
source_hash: "6ab1c165"
translator: agent
reviewed_by: ""
---

La ruota panoramica del Capitolo 5 ha il raggio di 10 m, e il suo centro è a 12 m da terra. Supponiamo che faccia un giro completo in 8 minuti. Un sedile parte all'altezza del centro e sale. Dopo $t$ minuti la ruota ha compiuto $\frac{t}{8}$ di giro, cioè ha ruotato di un angolo di $\frac{2\pi t}{8} = \frac{\pi t}{4}$ radianti. Per quanto visto nel Capitolo 5, il sedile si trova allora all'altezza di
$$ h(t) = 12 + 10\sin\frac{\pi t}{4} $$
metri. La @fig:wav-opening mostra questa altezza nei primi 16 minuti.

::: figure fig:wav-opening {fig=s19-wav-opening width=0.85}
L'altezza di un sedile della ruota. Sale da 12 m a 22 m, scende a 2 m e torna a 12 m in 8 minuti. Poi la stessa onda si ripete.
:::

Il grafico è un'onda. Si ripete ogni 8 minuti, oscilla di 10 m sopra e sotto la retta $h = 12$, e ha la stessa forma del grafico di $y = \sin x$. In questo capitolo disegniamo i grafici del seno, del coseno e della tangente, e ne dimostriamo le proprietà. Poi dilatiamo e trasliamo il grafico del seno, come in S17, e otteniamo tutte le onde di questo tipo. Onde di questa forma descrivono le maree, le ore di luce, il suono e la corrente alternata.

::: note {for=teachers}
La Sezione 1 ricava $y = \sin x$ e $y = \cos x$ dalla circonferenza goniometrica, definisce le funzioni periodiche e dimostra che $2\pi$ è il più piccolo periodo e che i valori riempiono $[-1, 1]$. La Sezione 2 studia $y = A\sin Bx$, con l'ampiezza $|A|$ e il periodo $\frac{2\pi}{B}$. La Sezione 3 aggiunge le traslazioni e ricava una formula da un grafico. La Sezione 4 disegna la tangente e dimostra che ha asintoti verticali, con la definizione di S17. La Sezione 5 costruisce modelli a partire dai dati. L'errore più comune riguarda lo sfasamento di $\sin(Bx - c)$: il grafico si sposta di $\frac{c}{B}$, non di $c$. Chiedi agli studenti di controllare ogni formula in due punti del grafico.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. disegnare i grafici di $y = \sin x$, $y = \cos x$ e $y = \tan x$, e leggere su di essi gli zeri, i valori massimi e minimi e gli intervalli in cui crescono;
2. spiegare che cosa sono una funzione periodica e il suo periodo, e dimostrare che il periodo del seno è $2\pi$;
3. trovare l'ampiezza, il periodo, la linea media e lo sfasamento di $y = A\sin\big(B(x - h)\big) + D$, e disegnarne il grafico;
4. trovare la formula di un'onda a partire dal suo grafico o da una tabella di dati;
5. dimostrare che le rette $x = \frac{\pi}{2} + k\pi$ sono asintoti verticali del grafico della tangente.

## Che cosa ti serve

Dal Capitolo 6 ti servono il seno, il coseno e la tangente di un numero reale (@def:rad-trig), le regole per $t + 2k\pi$ (@prop:rad-repeat) e le regole di simmetria della @prop:rad-symmetry. Dal Capitolo 1 ti serve la @prop:rtt-increasing: tra gli angoli acuti, a un angolo maggiore corrispondono un seno maggiore e una tangente maggiore. Da S17 ti servono le trasformazioni dei grafici (@thm:tr-horizontal, @thm:tr-vertical-stretch, @thm:tr-horizontal-stretch, @thm:tr-combined), le funzioni [[odd-function|dispari]] e [[even-function|pari]] (@def:eo-odd, @def:eo-even) e gli asintoti verticali (@def:rfn-vertical).
