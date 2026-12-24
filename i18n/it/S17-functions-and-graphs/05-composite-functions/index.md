---
title: "Funzioni composte: macchine in fila"
source: content/S17-functions-and-graphs/05-composite-functions/index.md
source_hash: "a8988152"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 una funzione è una macchina: entra un numero e ne esce uno. Due macchine possono stare in fila. La prima aggiunge 3, la seconda eleva al quadrato. Il numero 2 entra nella prima macchina e ne esce 5. Poi 5 entra nella seconda macchina e ne esce 25. La @fig:fcomp-opening mostra la fila.

::: figure fig:fcomp-opening {fig=s17-fcomp-opening width=1}
Due macchine in fila. La macchina $f$ aggiunge 3 e la macchina $g$ eleva al quadrato. L'ingresso 2 diventa $f(2) = 5$, e poi $g(5) = 25$. L'intera fila è un'unica macchina con la regola $x \mapsto (x + 3)^2$.
:::

L'intera fila è a sua volta una macchina: porta 2 a 25 e $x$ a $(x + 3)^2$. Questa nuova funzione è la composizione delle due. La composizione è il modo più comune di costruire funzioni nuove a partire da quelle note. Le trasformazioni del Capitolo 2 sono composizioni, la formula $\sqrt{x^2 - 4}$ è una composizione, e lo è anche la sostituzione $u = x^2$ in un'equazione biquadrata di S15.

In questo capitolo definiamo la composizione e impariamo a calcolare con essa. L'ordine delle macchine conta e il dominio della fila richiede attenzione. Scomponiamo le funzioni in macchine più semplici e ce ne serviamo per risolvere equazioni. Alla fine facciamo lavorare una macchina più e più volte e osserviamo dove vanno le sue uscite.

::: note {for=teachers}
La Sezione 1 definisce $g \circ f$ con il suo dominio, la calcola a partire da formule, tabelle e grafici e spiega le trasformazioni del Capitolo 2 come composizioni. La Sezione 2 mostra che l'ordine conta, dimostra la legge associativa e determina esattamente quando due funzioni lineari commutano. La Sezione 3 calcola domini e immagini di funzioni composte; l'insidia $(\sqrt x)^2 \ne x$ per $x$ negativo merita tempo. La Sezione 4 scompone le funzioni in funzioni più semplici e risolve equazioni per sostituzione. La Sezione 5 studia le iterate e i punti fissi, dimostra la formula per le iterate di $ax + b$ e traccia diagrammi a ragnatela. Insisti sulla lettura di $g \circ f$ da destra a sinistra.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare la composizione $g \circ f$ a partire da formule, tabelle e grafici e determinarne il dominio;
2. spiegare perché in generale $g \circ f$ e $f \circ g$ sono diversi e usare la legge associativa;
3. determinare l'immagine di una funzione composta dall'immagine della funzione interna;
4. scrivere una funzione come composizione di funzioni più semplici e risolvere equazioni per sostituzione;
5. calcolare iterate e punti fissi e tracciare un diagramma a ragnatela per una funzione lineare.

## Che cosa ti serve

Dal Capitolo 1 servono le funzioni, i domini e le immagini (@def:dom-function, @def:dom-natural, @prop:dom-quadratic-range). Dal Capitolo 2 serve il teorema sulle trasformazioni combinate (@thm:tr-combined). Dal Capitolo 4 serve il valore assoluto (@prop:abs-cases). Da S15 servono la radice di un quadrato (@prop:surd-sqrt-square) e le equazioni biquadrate (@def:qf-biquadratic).
