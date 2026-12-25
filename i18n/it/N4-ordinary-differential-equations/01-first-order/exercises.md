---
title: Esercizi
source: content/N4-ordinary-differential-equations/01-first-order/exercises.md
source_hash: "f5b20c22"
translator: agent
reviewed_by: ""
---

::: exercise exr:foe-classify {level=1}
Indica a quali classi appartiene ciascuna equazione: a variabili separabili, lineari, esatte, omogenee, di Bernoulli e di Riccati. Alcune appartengono a più di una classe.

1. $y' = t^2 + y^2$.
2. $x' = 1 - \dfrac{4x}{100 + t}$, il serbatoio della @sec:foe-models con un'uscita di $4$ litri al minuto.
3. $y' = t y + t y^3$.
4. $(y + 2t) + (t + 1) y' = 0$.
5. $y' = \dfrac{t + y}{t - y}$.

Poi risolvi l'equazione 2 con $x(0) = 0$, e trova il limite della concentrazione $x/(100 + t)$.
:::

::: exercise exr:foe-isoclines-linear {level=1}
Disegna le isocline di pendenza $-1$, $0$, $1$ e $2$ di $y' = t - y$, con qualche breve segmento su ciascuna. Una delle isocline è una soluzione. Quale, e perché tutte le altre soluzioni le si avvicinano? Verifica la risposta con la formula @eq:foe-linear-solution.
:::

::: exercise exr:foe-sine {level=1}
Disegna la retta di fase di $y' = \sin y$ su $[-2\pi, 2\pi]$. Classifica ogni equilibrio con la @prop:foe-sign-test, e traccia le soluzioni con $y(0) = 1$, $3$ e $-4$. Qual è il limite di ciascuna per $t \to \infty$?
:::

::: exercise exr:foe-cooling {level=1}
Un corpo viene trovato a mezzanotte con temperatura $30^\circ$ in una stanza a $20^\circ$. Un'ora dopo la sua temperatura è $28^\circ$. Supponi che al momento della morte la temperatura fosse $37^\circ$. Usando la legge di raffreddamento di Newton @eq:foe-cooling, stima l'ora della morte.
:::

::: exercise exr:foe-solve-exact {level=2}
Dimostra che l'equazione
$$ \big( y e^{ty} + 2t \big) + \big( t e^{ty} + 2y \big) y' = 0 $$
è esatta sul piano, trova un potenziale con l'@eq:foe-rectangle-potential, e trova la soluzione con $y(0) = 1$ in forma implicita. Su quale intervallo di $t$ è una funzione di $t$?
:::

::: exercise exr:foe-mu-t {level=2}
Trova un fattore integrante $\mu(t)$ per $(t^2 + y^2 + t) + t y \, y' = 0$ con la @prop:foe-integrating-factor, trova un potenziale, e risolvi l'equazione con $y(1) = 1$.
:::

::: exercise exr:foe-bernoulli-solve {level=2}
Risolvi l'equazione di Bernoulli $y' + y/t = t y^2$ per $t > 0$. Per quali valori iniziali $y(1) = y_0 > 0$ la soluzione esiste su tutto $[1, \infty)$?
:::

::: exercise exr:foe-homogeneous {level=2}
Risolvi l'equazione omogenea $y' = (y^2 + 2ty)/t^2$ per $t > 0$ con la @prop:foe-homogeneous. Quali soluzioni sono semirette $y = ct$? Dimostra che la soluzione con $y(1) = 1$ tende all'infinito per un valore finito di $t$, e trova quel valore.
:::

::: exercise exr:foe-riccati-t {level=2}
Dimostra che $y = t$ risolve l'equazione di Riccati $y' = y^2 - t^2 + 1$. Usa il @thm:foe-riccati-linear per trovare l'equazione lineare in $v$, e scrivi le sue soluzioni con un integrale. Quale soluzione ha $y(0) = 0$, e quale ha $y(0) = 1$? Per la seconda, dimostra che $y$ tende all'infinito in un punto $t^* \in (0, \infty)$, e limita $t^*$ inferiormente e superiormente.
:::

::: exercise exr:foe-transcritical {level=2}
Per $y' = ry - y^2$, trova gli equilibri e il loro tipo per ogni $r$, e disegna il diagramma di biforcazione. Dimostra che $r = 0$ è un valore di biforcazione, e spiega perché la @prop:foe-saddle-node non si applica. Poi aggiungi una costante: dimostra che $y' = ry - y^2 + \varepsilon$ con $\varepsilon > 0$ non ha biforcazioni, mentre con $\varepsilon < 0$ ne ha due di tipo sella-nodo.
:::

::: exercise exr:foe-exact-test-proof {level=3}
Siano $M$ e $N$ di classe $C^1$ su un rettangolo aperto $R$ che contiene $(t_0, y_0)$, con $M_y = N_t$ su $R$. Dimostra che la funzione $F$ dell'@eq:foe-rectangle-potential soddisfa $F_t = M$ e $F_y = N$ su $R$. Puoi derivare sotto il segno di integrale. Così si dimostra il @thm:foe-exact-test su un rettangolo senza il lemma di Poincaré.
:::

::: exercise exr:foe-continuous-f {level=3}
Considera $y' = -2\sqrt{|y|}$ con $y(0) = 1$.

1. Dimostra che $y(t) = (1 - t)^2$ per $0 \le t \le 1$ e $y(t) = 0$ per $t \ge 1$ è una soluzione su $[0, \infty)$.
2. La soluzione raggiunge l'equilibrio $0$ in $t = 1$. Quale ipotesi del @thm:foe-phase-line non vale, e in quali punti della dimostrazione viene usata?
3. Dimostra che il problema $y' = -2\sqrt{|y|}$, $y(1) = 0$ ha più di una soluzione su $[0, 2]$.
:::

::: exercise exr:foe-monotone {level=3}
Sia $f$ continua su un intervallo aperto, e sia $y$ una soluzione di $y' = f(y)$ su un intervallo $J$. Non si suppone la condizione di Lipschitz, quindi le soluzioni possono non essere uniche. Dimostra che $y$ è monotona su $J$. Suggerimento: se $y(t_1) = y(t_2)$ con $t_1 < t_2$ e $y$ non è costante su $[t_1, t_2]$, considera il valore massimo e il valore minimo di $y$ lì, e il segno di $f$ in un valore compreso tra essi.
:::

::: exercise exr:foe-normal-form {level=3}
Considera $y' = r - y - e^{-y}$.

1. Dimostra con la @prop:foe-saddle-node che c'è una biforcazione sella-nodo in $(r, y) = (1, 0)$, e indica da quale parte di $r = 1$ ci sono due equilibri.
2. Sviluppa $f$ al secondo ordine in $(1, 0)$, e dimostra che per $r$ leggermente maggiore di $1$ gli equilibri sono $y \approx \pm\sqrt{2(r - 1)}$.
3. Trova gli equilibri per $r = 1.02$ con alcuni passi del metodo di Newton, e confrontali con la parte 2.
:::

::: exercise exr:foe-bernoulli-history {level=4 source=bernoulli1695}
Nel dicembre 1695 Jakob Bernoulli chiese sugli Acta Eruditorum la soluzione di $a \, dy = y p \, dx + b y^n q \, dx$, con $p$ e $q$ funzioni di $x$. Leibniz rispose che poteva ridurla a un'equazione lineare. Mostra come: trova la potenza di $y$ che soddisfa un'equazione lineare, scrivi tale equazione, e risolvela con un fattore integrante. Poi confronta con la sostituzione $y = uv$ di Johann Bernoulli, in cui $v$ risolve l'equazione senza il termine $y^n$, e dimostra che $u$ si trova da un'equazione a variabili separabili.
:::

::: exercise exr:foe-riccati-history {level=4 source=riccati1724}
Riccati studiò equazioni della forma $y' = a y^2 + b t^m$ con costanti $a$, $b$ e $m$.

1. Per $m = -2$, dimostra che $y = v/t$ dà un'equazione a variabili separabili in $v$ nella variabile $\ln t$, e risolvi $y' = y^2 - 2/t^2$.
2. Per $m = 0$, risolvi l'equazione.
3. Con il @thm:foe-riccati-linear, scrivi l'equazione lineare del secondo ordine per $y' = y^2 + t^m$. Per $m = 1$ e $a = 1$, $b = -1$, quale equazione di questo capitolo si ottiene?
:::

::: exercise exr:foe-pitchfork-compute {level=2 compute=true}
Scrivi un programma che disegni il diagramma di biforcazione di $y' = ry - y^3$ per $-1 \le r \le 1$ in due modi.

1. Per ogni $r$ su una griglia, trova gli zeri di $f(r, \cdot)$ su $[-2, 2]$ con il metodo di bisezione su una griglia di $y$, segna ogni zero, e disegnalo con un tratto continuo o tratteggiato secondo il segno di $f_y$.
2. Per ogni $r$, risolvi l'equazione con il metodo di Runge-Kutta partendo da $40$ valori iniziali in $[-2, 2]$ fino a $t = 50$, e traccia i valori finali in funzione di $r$.

Spiega perché il secondo metodo trova solo i pozzi, e perché è lento vicino a $r = 0$. Poi ripeti entrambi per la forma subcritica $y' = ry + y^3 - y^5$, e trova l'intervallo di $r$ in cui due pozzi coesistono con il pozzo $0$.
:::

::: exercise exr:foe-lean {level=2 lean=true}
Enuncia questi fatti in Lean 4 con Mathlib, dove `HasDerivAt g a t` significa che $g$ ha derivata $a$ in $t$, e dimostrali.

1. La funzione $t \mapsto e^{2t}$ risolve $y' = 2y$: la sua derivata in ogni $t$ è $2 e^{2t}$.
2. Ha valore $1$ in $t = 0$.
3. Per ogni costante $c$, la funzione $t \mapsto c \, e^{2t}$ risolve $y' = 2y$.
4. Il prodotto $e^{-t} \cdot e^{t}$ ha derivata $0$ in ogni $t$, il calcolo alla base del fattore integrante $e^{-t}$ nella @prop:foe-integrating-factor.
:::

::: lean exr:foe-lean
:::
