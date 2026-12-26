---
title: Smorzamento e le due metà dell'energia
source: content/N9-partial-differential-equations/08-energy-methods/08-pne-damping.md
source_hash: "f58ee5ff"
translator: agent
reviewed_by: ""
---

## Onde smorzate

Le corde reali si fermano. Il modello più semplice aggiunge un attrito proporzionale alla velocità,
$$ u_{tt} + a \, u_t = \Delta u \ \text{ in } U \times [0, \infty) , \qquad u = 0 \ \text{ su } \partial U \times [0, \infty) , $$ {#eq:pne-damped}
con una costante $a > 0$. Come nell'@eq:pne-wave-energy ottieni $E' = -a \int_U u_t^2 \, dx \le 0$. Ma con quale rapidità decade $E$? In un istante con $u_t = 0$ non decade affatto. Il rimedio è modificare un po' l'energia.

::: proposition prop:pne-damped (Decadimento esponenziale) {lean="none: needs the energy identity for the damped wave equation on a bounded domain, which Mathlib does not have"}
Sia $U$ un insieme limitato con bordo regolare, sia $\lambda_1$ il suo primo autovalore di Dirichlet, e sia $u$ una soluzione di classe $C^2$ dell'@eq:pne-damped su $\bar U \times [0, \infty)$. Sia $0 < \beta \le \frac a2$ e $\gamma = \beta (a - \beta) < \lambda_1$. Allora
$$ E(t) \le \frac{6 \lambda_1}{\lambda_1 - \gamma} \, e^{-2\beta t} \, E(0) \qquad (t \ge 0) . $$ {#eq:pne-damped-decay}
:::

La dimostrazione è l'oggetto dell'@exr:pne-damped. L'energia modificata è $F = \frac12 \int_U \big( (u_t + \beta u)^2 + |\nabla u|^2 - \gamma u^2 \big) \, dx$. Soddisfa $F' \le -2\beta F$, e per la disuguaglianza di Poincaré è confrontabile con $E$.

Quali tassi di decadimento si ottengono? Se $a < 2\sqrt{\lambda_1}$, puoi prendere $\beta = \frac a2$, poiché $\gamma = \frac{a^2}{4}$. Il tasso è $a$. Se $a \ge 2\sqrt{\lambda_1}$, ogni $\beta$ minore di
$$ \beta^* = \frac{a - \sqrt{a^2 - 4\lambda_1}}{2} $$ {#eq:pne-best-rate}
va bene, perché $\beta^* (a - \beta^*) = \lambda_1$. Quindi tutti i tassi minori di $2\beta^*$ sono possibili. Il primo modo mostra che questi tassi sono ottimali. Sia $\varphi_1$ la prima autofunzione e supponi che sia di classe $C^2$ su $\bar U$, come in un intervallo. Allora $e^{-\beta t} \varphi_1$ risolve l'@eq:pne-damped se $\beta^2 - a\beta + \lambda_1 = 0$. Per $a < 2\sqrt{\lambda_1}$ le radici hanno parte reale $\frac a2$, e l'energia decade come $e^{-at}$ a meno di un fattore limitato. Per $a > 2\sqrt{\lambda_1}$ la radice minore è $\beta^*$. Per $a = 2\sqrt{\lambda_1}$ la radice è doppia, e $(1 + \frac a2 t) \, e^{-at/2} \varphi_1$ è anche lei una soluzione. La sua energia è dell'ordine di $t^2 e^{-at}$. Quindi qui il tasso $a$ non è esatto, mentre vale ogni tasso minore.

Quindi $a = 2\sqrt{\lambda_1}$ è il valore migliore. Con un attrito maggiore la corda torna indietro lentamente.

::: example ex:pne-damped-string (Lo smorzamento migliore di una corda)
Sia $U = (0, 1)$, quindi $\lambda_1 = \pi^2$. Lo smorzamento migliore è $a = 2\pi$, lo *smorzamento critico* del primo modo. Allora per $t$ grande l'energia si moltiplica in ogni unità di tempo per un fattore vicino a $e^{-2\pi} = 0.0019$. Quando il primo modo parte da fermo, la prima unità di tempo dà solo il fattore $0.050$, a causa del termine $\frac a2 t$. Con $a = 1$ il tasso è $1$. Con $a = 20$ è $20 - \sqrt{400 - 4\pi^2} = 1.013$, appena di più. La @fig:pne-damped mostra il tasso per ogni $a$.
:::

::: figure fig:pne-damped {fig=n9-pne-damped width=0.75}
Il tasso di decadimento dell'energia di una corda smorzata di lunghezza $1$ in funzione dello smorzamento $a$: il tasso $a$ per $a \le 2\pi$ e $a - \sqrt{a^2 - 4\pi^2}$ per $a \ge 2\pi$. Il valore massimo è $2\pi$ in $a = 2\pi$. La curva sottile è il tasso del secondo modo, con $4\pi^2$ al posto di $\pi^2$. Non è mai minore del primo.
:::

## Energia cinetica ed energia potenziale

Ora poni $a = 0$. Che cosa fa ciascuna delle due metà dell'energia?

::: example ex:pne-plucked (La corda pizzicata)
Nell'@ex:pwv-plucked la corda di lunghezza $1$ viene tirata all'altezza $1$ in $x = \frac14$, e $c = 1$. I suoi coefficienti dei seni sono $b_k = \frac{32 \sin(k\pi/4)}{3 k^2 \pi^2}$. Sostituisci la serie di $g$ nella formula di quell'esempio. Allora $u = \sum_k b_k \cos k\pi t \, \sin k\pi x$, come nella @prop:psv-string, anche se qui $g$ ha un punto angoloso. Il modo $k$ ha energia $\frac14 k^2 \pi^2 b_k^2$ a ogni istante, con la parte cinetica $\frac14 k^2 \pi^2 b_k^2 \sin^2 k\pi t$. Il totale è
$$ E = \sum_{k=1}^\infty \frac{k^2 \pi^2 b_k^2}{4} = \frac{256}{9\pi^2} \sum_{k=1}^\infty \frac{\sin^2 (k\pi/4)}{k^2} = \frac{256}{9\pi^2} \cdot \frac{3\pi^2}{32} = \frac83 . $$
Questo è $\frac12 \int_0^1 g'^2 \, dx = \frac12 \big( 16 \cdot \frac14 + \frac{16}{9} \cdot \frac34 \big)$. All'inizio tutta l'energia è potenziale. Per $0 < t < \frac14$ si muove solo il pezzo tra i due punti angolosi. Ha lunghezza $2t$ e velocità $\frac83$ verso il basso, quindi l'energia cinetica è $\frac{64}{9} t$. Cresce fino a $\frac{16}{9}$ in $t = \frac14$, resta a quel valore fino a $t = \frac34$, e scende a $0$ in $t = 1$. Poi tutto si ripete. La @fig:pne-string lo mostra. Le due metà sono uguali solo in singoli istanti, ma le loro medie su $0 \le t \le 1$ sono entrambe $\frac43$.
:::

::: figure fig:pne-string {fig=n9-pne-string width=0.8}
Energia cinetica ed energia potenziale della corda pizzicata dell'@ex:pne-plucked, calcolate con $4000$ termini della serie, e la loro somma $\frac83$.
:::

Sulla retta reale l'onda si allontana, e allora l'equilibrio è esatto.

::: proposition prop:pne-equipartition (Metà uguali) {lean="none: needs the Fourier transform solution of the wave equation in R^n with the Riemann-Lebesgue lemma for the energies, a long computation not done here"}
Siano $g \in C^2(\mathbb{R})$ e $h \in C^1(\mathbb{R})$ nulli per $|x| \ge R$, e sia $u$ la soluzione di $u_{tt} = u_{xx}$ con questi dati. Allora per ogni $t \ge R$
$$ \frac12 \int_{\mathbb{R}} u_t^2 \, dx = \frac12 \int_{\mathbb{R}} u_x^2 \, dx = \frac E2 . $$ {#eq:pne-equipartition}
:::

Questa è l'**equipartizione dell'energia**: ogni metà ne riceve la stessa quantità. Il motivo è la formula di d'Alembert: $u$ è un'onda verso sinistra più un'onda verso destra. Per ciascuna delle due $u_t = \pm u_x$, quindi le sue due metà sono uguali. All'istante $R$ le due onde si sono separate. La dimostrazione è l'oggetto dell'@exr:pne-equipartition.

::: check chk:pne-damping
1. Quale smorzamento $a$ è il migliore per una membrana quadrata di lato $1$, e qual è il tasso migliore?
2. Sia $U = (0, 1)$ e $a = 3$. Trova $\beta$ e $\omega > 0$ per cui $e^{-\beta t} \cos(\omega t) \sin \pi x$ risolve l'@eq:pne-damped. Quale tasso dà la @prop:pne-damped?
3. Sia $g = 0$ e sia $h \ne 0$ con $h = 0$ per $|x| \ge R$. Quali sono le due metà per $t = 0$ e per $t = R$?
:::
