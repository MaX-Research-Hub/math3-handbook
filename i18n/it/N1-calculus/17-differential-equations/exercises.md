---
title: Esercizi
source: content/N1-calculus/17-differential-equations/exercises.md
source_hash: "e43f8738"
translator: agent
reviewed_by: ""
---

::: exercise exr:ode-verify {level=1}
Verifica che ogni funzione risolva l'equazione, sull'intervallo indicato.

1. $y = x e^x$ risolve $y' = y + e^x$ su $\mathbb{R}$.
2. $y = 1/(1 + x^2)$ risolve $y' = -2x y^2$ su $\mathbb{R}$.
3. $y = \sqrt{x}$ risolve $2 x y' = y$ su $(0, \infty)$.
4. $y = 3 \cos x - \sin x$ risolve $y'' + y = 0$ con $y(0) = 3$, $y'(0) = -1$.
:::

::: exercise exr:ode-separable-practice {level=1}
Risolvi, e indica il più grande intervallo attorno a 0 su cui esiste la soluzione.

1. $y' = x^2/y$, $y(0) = 1$.
2. $y' = 1 + y^2$, $y(0) = 1$.
3. $y' = y \cos x$, $y(0) = 2$.
:::

::: exercise exr:ode-linear-practice {level=1}
Risolvi con un fattore integrante.

1. $y' + 3y = 6$, $y(0) = 0$.
2. $y' - 2xy = x$, $y(0) = 0$.
3. $x y' + y = x^2$ su $(0, \infty)$, $y(1) = 1$.
:::

::: exercise exr:ode-euler-hand {level=1}
Esegui quattro passi del metodo di Eulero con $h = 0.25$ per $y' = -2xy$, $y(0) = 1$. Confronta $y_4$ con la soluzione $e^{-x^2}$ in $x = 1$.
:::

::: exercise exr:ode-cooling {level=2}
Per la legge di raffreddamento di Newton, la temperatura $T$ di un corpo in un ambiente a temperatura costante $A$ soddisfa $T' = -k(T - A)$ con una costante $k > 0$.

1. Risolvi l'equazione con $T(0) = T_0$.
2. Una tazza di tè è a $90\,^\circ\mathrm{C}$ in un ambiente a $20\,^\circ\mathrm{C}$, e raggiunge $80\,^\circ\mathrm{C}$ cinque minuti dopo. Trova $k$.
3. Quando il tè raggiunge i $50\,^\circ\mathrm{C}$?
:::

::: exercise exr:ode-logistic-solve {level=2}
1. Verifica con una derivata che l'@eq:ode-logistic-solution risolve l'equazione logistica per ogni $y_0 > 0$.
2. Dimostra che per $0 < y_0 < K/2$ la soluzione attraversa $K/2$ in $t^* = \ln(K/y_0 - 1)/r$, e che il suo grafico è simmetrico rispetto al punto $(t^*, K/2)$: $y(t^* + s) + y(t^* - s) = K$.
3. Che cosa accade per $y_0 < 0$? Ha senso per una popolazione?
:::

::: exercise exr:ode-oscillator {level=2}
Sia $\omega > 0$.

1. Sia $y'' + \omega^2 y = 0$ su $\mathbb{R}$, e sia $z(x) = y(x/\omega)$. Dimostra che $z'' + z = 0$, e concludi con il @thm:sin-cos-ode che $y = a \cos \omega x + b \sin \omega x$.
2. Una massa di 0.5 kg è appesa a una molla con $\kappa = 50$ newton per metro. Trova il suo periodo.
:::

::: exercise exr:ode-blow-up {level=2}
1. Risolvi $y' = y^3$, $y(0) = 1$. In quale punto la soluzione tende a infinito?
2. Risolvi $y' = y^3$, $y(0) = c$ con $c > 0$, e mostra che la soluzione esiste su $(-\infty, 1/(2c^2))$.
3. Spiega con il @thm:linear-first-order perché nessuna equazione lineare con $p$ e $q$ continue su $\mathbb{R}$ ha una soluzione di questo tipo.
:::

::: exercise exr:ode-picard-practice {level=2}
1. Calcola le iterate di Picard $\varphi_1, \varphi_2, \varphi_3$ per $y' = x + y$, $y(0) = 0$.
2. Indovina $\varphi_n$ e trova il limite.
3. Risolvi l'equazione come equazione lineare e confronta.
:::

::: exercise exr:ode-bernoulli {level=2}
Un'equazione $y' + p(x) y = q(x) y^m$ con $m$ reale, $m \ne 0, 1$, è un'equazione di Bernoulli.

1. Mostra che per una soluzione positiva $y$ la funzione $v = y^{1 - m}$ soddisfa l'equazione lineare $v' + (1 - m) p\, v = (1 - m) q$.
2. Scrivi l'equazione logistica in questa forma, risolvila per $v = 1/y$, e ritrova l'@eq:ode-logistic-solution.
:::

::: exercise exr:ode-continuous-dependence {level=3}
Sia $f$ una funzione che soddisfa le ipotesi del @thm:picard-lindelof, e siano $y$ e $z$ soluzioni su $[x_0, x_0 + h]$ con $y(x_0) = y_0$ e $z(x_0) = z_0$.

1. Dimostra che $|y(x) - z(x)| \le |y_0 - z_0|\, e^{L(x - x_0)}$.
2. Mostra per $y' = y$ che questa stima non si può migliorare.
3. Per $y' = y - x$ le soluzioni per $(0, 1)$ e $(0, 1.001)$ si ricavano dall'@ex:ode-linear-direction. A che distanza sono l'una dall'altra in $x = 10$?
:::

::: exercise exr:ode-lipschitz {level=3}
Sia $R = [-1, 1] \times [-1, 1]$.

1. Quali delle funzioni $\sin(xy)$, $xy^2$, $\sqrt{|y|}$ e $x|y|$ soddisfano una condizione di Lipschitz in $y$ su $R$? Dai una costante, oppure dimostra che non ne esiste nessuna.
2. Trova due soluzioni di $y' = \sqrt{|y|}$, $y(0) = 0$.
:::

::: exercise exr:ode-euler-stability {level=3}
Sia $\lambda > 0$ e considera $y' = -\lambda y$, $y(0) = 1$.

1. Mostra che il metodo di Eulero dà $y_k = (1 - \lambda h)^k$, e che $y_k \to 0$ per $k \to \infty$ se e solo se $h < 2/\lambda$.
2. Mostra che il metodo di Heun dà $y_k = (1 - \lambda h + \tfrac12 \lambda^2 h^2)^k$. Per quali $h$ tende a 0?
3. Il metodo di Eulero all'indietro usa $y_{k+1} = y_k + h f(x_{k+1}, y_{k+1})$. Mostra che per questa equazione dà $y_k = (1 + \lambda h)^{-k}$, che tende a 0 per ogni $h > 0$.
:::

::: exercise exr:ode-heun-order {level=3 compute=true}
1. Usa il codice Go di `examples/N1/euler` o un tuo programma per calcolare gli errori dei metodi di Eulero e di Heun in $x = 2$ per $y' = -2xy$, $y(0) = 1$, con $h = 0.1 \cdot 2^{-j}$ per $j = 0, \dots, 6$. Verifica che i rapporti tendono a 2 e a 4.
2. Mostra che un passo del metodo di Heun per $y' = y$ ha errore locale $e^h - (1 + h + h^2/2)$, compreso tra $h^3/6$ e $h^3 e^h/6$.
3. Scrivi un programma per il metodo classico di Runge-Kutta, con le quattro pendenze $s_1 = f(x_k, y_k)$, $s_2 = f(x_k + h/2, y_k + h s_1/2)$, $s_3 = f(x_k + h/2, y_k + h s_2/2)$, $s_4 = f(x_k + h, y_k + h s_3)$ e $y_{k+1} = y_k + h(s_1 + 2s_2 + 2s_3 + s_4)/6$. Quale rapporto trovi?
:::

::: exercise exr:ode-peano {level=4 source=peano1890}
Dimostra il teorema di Peano: se $f$ è continua sul rettangolo $R$ del @thm:picard-lindelof con $|f| \le M$, allora il problema di Cauchy ha almeno una soluzione su $J = [x_0, x_0 + h]$. Usa le poligonali di Eulero $\psi_n$ con passo $h/n$.

1. Mostra che ogni $\psi_n$ resta in $R$ e che $|\psi_n(s) - \psi_n(t)| \le M|s - t|$.
2. Con il @thm:bolzano-weierstrass e un argomento diagonale, trova una sottosuccessione che converge in ogni punto razionale di $J$, e poi uniformemente su $J$.
3. Usa la continuità uniforme di $f$ su $R$ per mostrare che il limite soddisfa l'@eq:ode-integral-equation.
:::

## Parliamone

- L'equazione $y' = 3y^{2/3}$ ammette molte soluzioni con $y(0) = 0$. Discuti con un compagno o una compagna se è un difetto del modello o un fatto della natura. Che cosa farebbe una pallina sulla curva $y = x^3$?
- Spiega a un amico o a un'amica, con la @fig:ode-direction-field, perché un piccolo errore nel valore iniziale di $y' = y - x$ diventa un grande errore in $x = 10$, e perché nessun metodo numerico può evitarlo.
- Un piccolo progetto: risolvi $y' = x^2 + y^2$, $y(0) = 0$ con i metodi di Eulero e di Heun con passi sempre più piccoli. La soluzione tende a infinito vicino a $x = 2.0$. Trova questo punto con tre cifre e discuti come fai a sapere che le tue cifre sono giuste.
