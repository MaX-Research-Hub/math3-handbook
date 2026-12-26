---
title: Attrattori strani
source: content/N10-dynamical-systems/10-chaos/05-chao-attractors.md
source_hash: "6be62aeb"
translator: agent
reviewed_by: ""
---

Le soluzioni della @fig:chao-opening si separano, ma restano su un insieme limitato. Per trovare insiemi di questo tipo usiamo una regione intrappolante (@def:pbt-trapping), ora con la richiesta che la regione vada a finire nel suo interno.

::: definition def:chao-attracting-set (Insieme attrattivo)
Sia $f$ un'applicazione continua di $\mathbb{R}^d$. Un insieme compatto $K$ con $f(K)$ nell'interno di $K$ è una **regione intrappolante** di $f$, e
$$ \Lambda = \bigcap_{n \ge 0} f^n(K) $$
è l'**insieme attrattivo** di $K$. Per un flusso $\varphi_t$, in una regione intrappolante $\varphi_t(K)$ sta nell'interno di $K$ per ogni $t > 0$, e $\Lambda = \bigcap_{t \ge 0} \varphi_t(K)$.
:::

Gli insiemi $f^n(K)$ sono compatti, non vuoti e annidati, quindi $\Lambda$ è compatto e non vuoto. È invariante: $f(\Lambda) \subseteq \Lambda$ è immediato, e ogni $y \in \Lambda$ è $f(x_n)$ con $x_n \in f^n(K)$, quindi un punto limite $x$ degli $x_n$ appartiene a $\Lambda$ con $f(x) = y$. Attira ogni orbita che parte da $K$: una sottosuccessione di $f^n(x)$ che restasse a distanza almeno $\varepsilon$ da $\Lambda$ avrebbe un punto limite in ogni $f^m(K)$, quindi in $\Lambda$. Un insieme attrattivo può essere semplice come un punto fisso attrattivo. È un **attrattore strano** se contiene un'orbita densa con esponente di Ljapunov positivo. Il nome viene da Ruelle e Takens [@ruelle1971], che proposero insiemi di questo tipo come modello di turbolenza.

Il **sistema di Lorenz** è
$$ x' = \sigma (y - x) , \qquad y' = \rho x - y - x z , \qquad z' = x y - \beta z , $$
cioè l'@eq:dep-lorenz, con $\sigma = 10$, $\rho = 28$ e $\beta = \frac83$, se non diciamo altro.

::: proposition prop:chao-lorenz-trapping (Una regione intrappolante del sistema di Lorenz)
Siano $\sigma, \rho, \beta > 0$ e sia $V(x, y, z) = x^2 + y^2 + (z - \sigma - \rho)^2$. Esiste un $c > 0$ tale che $U = \{ V \le c \}$ è una regione intrappolante del sistema di Lorenz. Il suo insieme attrattivo $\Lambda$ ha volume $0$.
:::

::: proof
Per la @prop:dep-lorenz-bounded,
$$ \frac{d}{dt} V = -2 \bigl( \sigma x^2 + y^2 + \beta z^2 - \beta (\sigma + \rho) z \bigr) , $$
che è negativa fuori dall'ellissoide $E = \{ \sigma x^2 + y^2 + \beta (z - \frac{\sigma + \rho}{2})^2 \le \frac{\beta}{4} (\sigma + \rho)^2 \}$. Sia $c$ maggiore del massimo di $V$ su $E$. Sulla superficie $V = c$, che è fuori da $E$, la derivata di $V$ è negativa. Quindi una soluzione che parte in $U$ non può raggiungere $V = c$ a un tempo $t > 0$, poiché $V$ dovrebbe crescere fino a quel momento. Perciò $\varphi_t(U)$ è contenuto nell'interno $\{ V < c \}$ per $t > 0$. La divergenza del campo vettoriale è $-(\sigma + 1 + \beta)$, quindi la formula di Liouville dà $\operatorname{vol} \varphi_t(U) = e^{-(\sigma + 1 + \beta) t} \operatorname{vol} U$. L'insieme $\Lambda$ è contenuto in ogni $\varphi_t(U)$, quindi il suo volume è $0$.
:::

Per i valori standard il volume si riduce del fattore $e^{-41/3}$ a ogni unità di tempo, eppure la @fig:chao-opening mostra un esponente positivo su $\Lambda$. L'insieme si appiattisce in una direzione e si dilata in un'altra. Lorenz trovò un modo di vedere la dilatazione in una variabile. Registrò i massimi successivi $z_1, z_2, \ldots$ di $z(t)$ lungo una soluzione e disegnò $z_{n+1}$ in funzione di $z_n$. La @fig:chao-lorenz-map mostra il risultato: i punti stanno su una curva sottile, il grafico di un'applicazione simile all'applicazione a tenda.

::: figure fig:chao-lorenz-map {fig=n10-chao-lorenz-map panels=1 width=0.55}
L'applicazione di Lorenz: le prime $400$ delle $800$ coppie $(z_n, z_{n+1})$ di massimi successivi di $z(t)$ sulla soluzione da $(1, 1, 1)$ per $20 < t \le 620$. Tutte le $800$ coppie stanno su una curva sottile con il picco vicino a $(38.6, 46.3)$, tra i valori $31.1$ e $46.3$. Le rette di regressione dei suoi due rami hanno pendenze $1.48$ e $-1.51$. La diagonale è tratteggiata.
:::

I due rami della curva sono più ripidi di $1$. Quindi, come l'applicazione a tenda, l'applicazione di Lorenz dilata ogni piccolo intervallo, e tutti i suoi cicli sono repulsivi. Lorenz usò questo per sostenere che le soluzioni sull'attrattore non sono periodiche [@lorenz1963]. Il ragionamento non è una dimostrazione: la curva ha un piccolo spessore, e l'applicazione è definita solo dal calcolo. Per renderlo rigoroso sono serviti quasi quarant'anni.

::: theorem thm:chao-tucker (Tucker)
Siano $\sigma = 10$, $\rho = 28$ e $\beta = \frac83$. Il sistema di Lorenz ha una regione intrappolante che contiene l'origine ma non gli equilibri $C_\pm$. Il suo insieme attrattivo contiene un'orbita densa, e su questo insieme il sistema ha dipendenza sensibile dalle condizioni iniziali. Lo stesso vale per tutti i parametri vicini a questi.
:::

La dimostrazione di Tucker [@tucker2002] usa un calcolatore per seguire insiemi di soluzioni con stime rigorose di tutti gli errori, e una forma normale vicino all'origine, dove il calcolatore non può seguire le soluzioni. Così risolse il quattordicesimo dei problemi che Smale pose per il nuovo secolo.

Hénon cercò un'applicazione del piano che mostrasse la stessa struttura con meno calcoli. La sua applicazione è
$$ H(x, y) = (1 - a x^2 + y, \, b x) , \qquad a = 1.4 , \quad b = 0.3 . $$ {#eq:chao-henon}
Piega il piano lungo una parabola, come l'applicazione logistica piega l'intervallo, e contrae le aree del fattore $|\det DH| = b$. Hénon verificò che $H$ manda il quadrilatero con vertici $(-1.33, 0.42)$, $(1.32, 0.133)$, $(1.245, -0.14)$ e $(-1.06, -0.5)$ nel suo interno [@henon1976]. Il suo insieme attrattivo ha area $0$. La @fig:chao-henon-zoom lo mostra a tre scale.

::: figure fig:chao-henon-zoom {fig=n10-chao-henon-zoom panels=3 width=1.0}
L'attrattore di Hénon da $2 \cdot 10^6$ punti di un'orbita. (a) L'attrattore intero, in $[-1.5, 1.5] \times [-0.45, 0.45]$, con un rettangolo attorno al punto fisso $(0.6314, 0.1894)$. (b) Il rettangolo $[0.55, 0.70] \times [0.15, 0.21]$: sei filamenti in tre gruppi. (c) Il rettangolo $[0.625, 0.64] \times [0.186, 0.192]$ dentro (b): ogni filamento è fatto a sua volta di più filamenti.
:::

In direzione trasversale ai filamenti l'attrattore sembra un insieme di Cantor, e lungo i filamenti sembra una curva. I suoi esponenti di Ljapunov $0.4195$ e $-1.6235$ della @sec:chao-lyapunov suggeriscono un attrattore strano. Per questi valori di $a$ e $b$ non sappiamo se lo sia davvero. Il Capitolo 9 studia l'applicazione di Hénon per parametri in cui un ferro di cavallo rende la sua dinamica chiara come quella dello shift.

::: check chk:chao-attractors
1. Trova l'insieme attrattivo della regione intrappolante $[-1, 1]$ di $f(x) = x/2$, e della regione intrappolante $[-2, 2]$ di $f(x) = 2x/(1 + x^2)$.
2. Dimostra che $H$ è un omeomorfismo del piano, e trova la sua inversa.
3. Perché per una regione intrappolante chiediamo $f(K)$ nell'interno di $K$, e non solo $f(K) \subseteq K$, se vogliamo che l'insieme attrattivo attiri anche i punti vicini a $K$?
:::
