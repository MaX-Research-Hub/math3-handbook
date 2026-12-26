---
title: Periodo tre e Li e Yorke
source: content/N10-dynamical-systems/07-logistic-family/04-logi-li-yorke.md
source_hash: "04996e4a"
translator: agent
reviewed_by: ""
---

Il periodo $3$ è il primo nell'ordine di Sharkovskii, e appare per ultimo nella famiglia logistica, a $\mu = 1 + \sqrt8$. Questa sezione esamina la finestra che si apre lì e il teorema di Li e Yorke. I due autori scoprirono il caso del periodo tre undici anni dopo Sharkovskii, senza conoscere il suo lavoro, e ne trassero una nozione di caos.

## La finestra del periodo tre

I $3$-cicli di $f_\mu$ sono punti fissi di $f_\mu^3$ che $f_\mu$ non fissa. Il polinomio $f_\mu^3(x) - x$ ha grado $8$, e se dividi per il fattore $x (\mu x - (\mu - 1))$ dei punti fissi resta un polinomio $Q_\mu$ di grado $6$, le cui radici sono i punti dei $3$-cicli. Un sistema di algebra computerizzata ne calcola il discriminante rispetto a $x$:
$$ \mu^{30} (\mu^2 - 5\mu + 7)^2 (\mu^2 + \mu + 1)^2 (\mu^2 - 2\mu - 7)^3 . $$
Le radici di $Q_\mu$ si muovono in modo continuo al variare di $\mu$, e le radici reali possono apparire o scomparire solo a coppie, quando due radici si incontrano e il discriminante si annulla. I primi due fattori quadratici non hanno radici reali, quindi per $\mu > 0$ questo accade solo quando $\mu^2 - 2\mu - 7 = 0$, cioè a $\mu = 1 + \sqrt8 = 3.828427$. A $\mu = 3$ il polinomio $Q_\mu$ non ha radici reali, e a $\mu = 4$ tutte e sei le radici sono reali. Sono le immagini, con la coniugazione della @prop:orb-tent-logistic, dei due $3$-cicli $\{ \frac27, \frac47, \frac67 \}$ e $\{ \frac29, \frac49, \frac89 \}$ dell'applicazione a tenda. Una radice reale fuori da $[0, 1]$ non può appartenere a un ciclo, poiché la sua orbita tende a $-\infty$. Quindi $f_\mu$ non ha $3$-cicli per $\mu < 1 + \sqrt8$ e ne ha due per $1 + \sqrt8 < \mu \le 4$.

A $\mu = 1 + \sqrt8$ il grafico di $f_\mu^3$ tocca la diagonale in tre punti, e al crescere di $\mu$ ogni punto di contatto si spezza in due intersezioni. Uno dei due nuovi cicli ha moltiplicatore maggiore di $1$ e respinge. L'altro inizia con moltiplicatore $1$, che decresce al crescere di $\mu$, e attira. Il Capitolo 5 chiama questo evento una biforcazione sella-nodo. Per il @thm:logi-sharkovskii l'applicazione ha cicli di ogni periodo da lì in poi.

La @fig:logi-window ingrandisce la finestra. Poco sotto $1 + \sqrt8$ l'orbita di $\frac12$ vaga su strisce. Poco sopra, si assesta sul $3$-ciclo attrattivo. Poi il $3$-ciclo attraversa una sua cascata di raddoppi, ai periodi $6$, $12$, $24$ e così via, con le stesse proporzioni della cascata principale, e vicino a $3.857$ le strisce riappaiono. Ognuno dei tre rami della finestra è una piccola copia dell'intero diagramma.

::: figure fig:logi-window {fig=n10-logi-window panels=2 width=1.0}
La finestra del periodo tre. (a) Il diagramma di biforcazione per $3.82 \le \mu \le 3.86$, calcolato come nella @fig:logi-opening, con $1 + \sqrt8$ segnato (tratteggiato). Il $3$-ciclo attrattivo appare lì, raddoppia al periodo $6$ vicino a $3.8415$, e le strisce riappaiono vicino a $3.857$. (b) Il ramo centrale, $0.44 \le x \le 0.56$, ingrandito. Ripete la cascata della @fig:logi-opening su piccola scala.
:::

Le finestre di altri periodi sono ovunque oltre $\mu_\infty$. I test del pacchetto `logistic` trovano un $5$-ciclo a $\mu = 3.74$, in una finestra di periodo $5$ che si apre vicino a $3.738$. Un teorema di Graczyk, Świątek e Lyubich, del 1997, dice che i parametri con un ciclo attrattivo sono densi in $[0, 4]$.

## Insiemi rimescolati

All'interno della finestra, $f_\mu$ ha cicli di ogni periodo, per il @thm:logi-period-three, ma l'immagine mostra solo il $3$-ciclo attrattivo. Gli altri cicli respingono, e le orbite restano vicine a questi cicli solo per un po'. Li e Yorke dimostrarono che un'applicazione con periodo tre ha sempre un insieme grande di orbite che non si assestano mai, benché queste orbite possano essere invisibili in un'immagine [@li1975].

::: definition def:logi-scrambled (Insieme rimescolato)
Sia $f$ un'applicazione continua di un intervallo $I$ in se stesso. Un insieme $S \subseteq I$ è un **insieme rimescolato** per $f$ se per ogni $x \ne y$ in $S$
$$ \limsup_{n \to \infty} |f^n(x) - f^n(y)| > 0 \quad \text{e} \quad \liminf_{n \to \infty} |f^n(x) - f^n(y)| = 0 . $$
:::

Due orbite di un insieme rimescolato si avvicinano quanto vuoi, e poi si separano di nuovo, senza fine. Al più un punto di un insieme rimescolato ha un'orbita che tende a un ciclo. Due orbite che tendono allo stesso ciclo in fase hanno $|f^n(x) - f^n(y)| \to 0$. Due orbite che tendono a cicli diversi, o a un ciclo in fase diversa, restano distanti, quindi il $\liminf$ è positivo.

::: theorem thm:logi-li-yorke (Li e Yorke)
Sia $f$ un'applicazione continua di un intervallo $I$ in se stesso con un punto di periodo $3$. Allora

1. $f$ ha un punto di periodo minimo $n$ per ogni $n \ge 1$;
2. esiste un insieme rimescolato non numerabile $S \subseteq I$, e per ogni $x \in S$ e ogni punto periodico $p$
$$ \limsup_{n \to \infty} |f^n(x) - f^n(p)| > 0 . $$
:::

La prima parte è il @thm:logi-period-three. La dimostrazione della seconda usa gli stessi intervalli $I$ e $J$. Per ogni successione in una grande famiglia di cammini nel grafo di copertura, costruisce un punto la cui orbita segue il cammino; l'@exr:logi-li-yorke-chaos la ripercorre. Li e Yorke chiamarono la conclusione caos, e il titolo del loro articolo, «Period three implies chaos», diede alla parola il suo uso matematico.

Il teorema non dice niente su quante orbite siano rimescolate. Quando $f_\mu$ ha un ciclo attrattivo, come a $\mu = 3.835$, l'orbita di quasi ogni punto di $[0, 1]$, nel senso della lunghezza, tende al ciclo [@demelo1993]. L'insieme rimescolato esiste, ma ha lunghezza $0$, e un computer che sceglie punti a caso non lo vede mai. Il Capitolo 10 tratta le nozioni più forti di caos che misurano quante orbite si separano.

::: check chk:logi-li-yorke
1. Quali periodi ha $f_\mu$ per $\mu = 3.835$? Quali dei suoi cicli attraggono?
2. L'insieme $\{ x, y \}$, dove $x$ e $y$ sono i due punti del $2$-ciclo di $f_{3.2}$, è un insieme rimescolato?
3. Un'applicazione di un intervallo con un punto di periodo minimo $5$ soddisfa l'ipotesi del @thm:logi-li-yorke?
:::
