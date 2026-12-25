---
title: "Pronti per l'analisi"
source: content/S24-precalculus/12-ready-for-calculus/index.md
source_hash: "d89d5505"
translator: agent
reviewed_by: ""
---

Ecco tre problemi. Primo: disegna il grafico di $y = x^2 e^{-x}$. Una calcolatrice dà $0.368$ in $x = 1$, $0.541$ in $x = 2$ e $0.448$ in $x = 3$. Ma dà $3710$ in $x = -5$ e $0.000\,000\,8$ in $x = 20$. A destra $0.541$ è il valore più alto? E com'è fatto il grafico nel suo insieme? Secondo: disegna l'ellisse $\frac{x^2}{9} + \frac{y^2}{4} = 1$. Terzo: trova la pendenza del grafico di $y = 2^x$ nel punto in cui attraversa l'asse verticale. La retta secante da $(0, 1)$ a $(0.001, 2^{0.001})$ ha pendenza $0.6934$. Dietro c'è un numero esatto?

::: figure fig:rfc-opening {fig=s24-rfc-opening width=1}
(I tre problemi del capitolo.) (a) Il grafico di $y = x^2 e^{-x}$, con il suo punto più alto a destra in $x = 2$. (b) L'ellisse $\frac{x^2}{9} + \frac{y^2}{4} = 1$. (c) Il grafico di $y = 2^x$ vicino a $(0, 1)$, una retta secante e la retta tratteggiata per $(0, 1)$ che ha la pendenza della curva in quel punto.
:::

La @fig:rfc-opening mostra le risposte a cui arriva questo capitolo. I tre problemi sono il traguardo del libro e usano quasi tutti i capitoli. Richiedono le dodici funzioni del Capitolo 1, l'ellisse del Capitolo 4, la scala di crescita del Capitolo 8 e le pendenze e le aree dei Capitoli 9 e 10. Per strada risolviamo equazioni come $\cos x = x$ e vediamo perché una curva sembra una retta quando la si ingrandisce.

::: note {for=teachers}
La @sec:rfc-sketch dà un piano per lo schizzo: dominio, zeri e segno, simmetria, comportamento agli estremi e una tabella. Dimostra che $x^2 e^{-x}$ raggiunge il massimo in $x = 2$, usando $e^u \ge 1 + u$ e senza analisi. La @sec:rfc-equations risolve equazioni come $\cos x = x$ e $x e^x = 1$ con i grafici, i cambi di segno e il metodo di bisezione, con la stima dell'errore di mezzo intervallo. La @sec:rfc-slope-area mette fianco a fianco le due domande dell'analisi per $y = 2^x$. La pendenza in 0 è $\ln 2$, l'area su $[0, 1]$ è $\frac{1}{\ln 2}$ e la pendenza della funzione area è l'altezza. La @sec:rfc-approximation tratta cinque approssimazioni lineari, come $e^x \approx 1 + x$, con errori che si riducono come $x^2$. La @sec:rfc-review ripassa il libro e dà una mappa per mettersi alla prova. Gli errori tipici sono fidarsi di una sola finestra di un programma di grafica e scambiare per uno zero un cambio di segno attraverso un buco nel dominio. Altri sostituiscono $h = 0$ nella pendenza di una retta secante, oppure usano un'approssimazione lontano dal suo punto.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. disegnare il grafico di una funzione costruita con le dodici funzioni del Capitolo 1 a partire dal dominio, dagli zeri, dal segno, dalla simmetria, dal comportamento agli estremi e da una tabella, e disegnare un'ellisse dalla sua equazione;
2. individuare le soluzioni di un'equazione come $\cos x = x$ con i grafici e i cambi di segno, e trovarle con la precisione voluta con il metodo di bisezione;
3. stimare la pendenza di una curva in un punto con le pendenze delle rette secanti, e l'area sotto una curva con somme di rettangoli, e spiegare perché le due operazioni si annullano a vicenda;
4. usare le approssimazioni lineari di $\sqrt{1 + x}$, $(1 + x)^n$, $\sin x$, $e^x$ e $\ln(1 + x)$ vicino a 0, e stimarne l'errore;
5. metterti alla prova su tutto il libro, e dire che cosa aggiungono N1, *Analisi*, A1, *Algebra lineare*, e F1, *Dimostrazioni*.

## Che cosa ti serve

Da S9 ti serve l'[[compound-interest|interesse composto]]. Da S14 ti serve la [[slope-of-line|pendenza]] di una retta. Da S17 ti servono il [[natural-domain|dominio naturale]], i [[sign-chart|diagrammi dei segni]], le funzioni [[even-function|pari]] e [[odd-function|dispari]], i [[fixed-point-of-function|punti fissi]] e la regola del cambio di segno (@thm:pgr-ivt). Da S18 ti serve la disuguaglianza di Bernoulli (@prop:dbl-bernoulli), il [[number-e|numero $e$]] con l'interesse composto continuo (@def:enum-continuous) e il [[natural-log|logaritmo naturale]]. Da S19 ti servono i [[radian|radianti]] e l'[[small-angle-approximation|approssimazione per angoli piccoli]]. Da S20 ti servono le [[geometric-sequence|successioni geometriche]] e le loro somme. Da S21 ti serve il [[binomial-theorem-school|teorema del binomio]]. Da questo libro ti servono le proprietà da guardare della @sec:twf-features, i domini della @sec:nfo-domain-hunt e il confronto del @thm:nfo-sinc. Ti servono anche l'ellisse della @sec:con-ellipse, le curve parametriche della @sec:pmc-motion, i limiti della @sec:sql-tends e la scala di crescita (@prop:sql-ladder).
