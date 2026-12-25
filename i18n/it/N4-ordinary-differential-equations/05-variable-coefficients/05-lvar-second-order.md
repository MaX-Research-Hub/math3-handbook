---
title: Equazioni del secondo ordine
source: content/N4-ordinary-differential-equations/05-variable-coefficients/05-lvar-second-order.md
source_hash: "7fae0c8f"
translator: agent
reviewed_by: ""
---

Le equazioni del secondo ordine $y'' + p(t) y' + q(t) y = 0$ sono le equazioni lineari a coefficienti variabili più comuni. Non esiste un metodo generale per risolverle. Questa sezione dà due strumenti che funzionano: una seconda soluzione a partire da una prima, e le equazioni di Eulero-Cauchy, che con un cambio di variabile diventano equazioni a coefficienti costanti.

## Riduzione d'ordine

Se è nota una soluzione $y_1$, la formula di Abel dà il wronskiano di $y_1$ e di una qualsiasi seconda soluzione $y_2$ a meno di una costante. Dove $y_1 \ne 0$ questo wronskiano è $W = y_1 y_2' - y_1' y_2 = y_1^2 (y_2 / y_1)'$, un'equazione del primo ordine per il quoziente $y_2/y_1$.

::: proposition prop:lvar-reduction (Riduzione d'ordine)
Sia $y_1$ una soluzione di $y'' + p y' + q y = 0$ che non si annulla sull'intervallo $I \subset J$. Fissiamo $t_0 \in I$ e poniamo $w(t) = \exp\big(-\int_{t_0}^t p\big)$. Allora
$$ y_2(t) = y_1(t) \int_{t_0}^t \frac{w(s)}{y_1(s)^2} \, ds $$ {#eq:lvar-reduction}
è una soluzione su $I$ con $W(y_1, y_2) = w$, quindi $y_1$, $y_2$ è un sistema fondamentale su $I$.
:::

::: proof
Sia $v(t) = \int_{t_0}^t w/y_1^2$, così $y_2 = y_1 v$ e $v' = w/y_1^2$. Poiché $w' = -pw$,
$$ v'' = -\frac{p w}{y_1^2} - \frac{2 y_1' w}{y_1^3} = -\Big( p + \frac{2 y_1'}{y_1} \Big) v' . $$
Da $y_2' = y_1' v + y_1 v'$ e $y_2'' = y_1'' v + 2 y_1' v' + y_1 v''$,
$$ y_2'' + p y_2' + q y_2 = v \, (y_1'' + p y_1' + q y_1) + y_1 v'' + (2 y_1' + p y_1) v' = 0 . $$
Il wronskiano è $y_1 y_2' - y_1' y_2 = y_1^2 v' = w$, che non si annulla.
:::

Chiamiamo questo modo di ricavare $y_2$ da $y_1$ **riduzione d'ordine**. Il nome viene da un'altra forma del metodo: la sostituzione $y = y_1 v$ dà un'equazione per $v$ priva del termine in $v$, cioè un'equazione del primo ordine per $v'$. Il risultato è lo stesso.

::: example ex:lvar-legendre-q (La seconda soluzione dell'equazione di Legendre)
Per $(1 - t^2) y'' - 2t y' + 2y = 0$ su $(0, 1)$ sappiamo che $y_1 = t$. Qui $p = -2t/(1 - t^2)$, quindi $\int p = \ln(1 - t^2)$ e $w = 1/(1 - t^2)$ a meno di un fattore costante. Allora
$$ v' = \frac{1}{t^2 (1 - t^2)} = \frac{1}{t^2} + \frac{1}{1 - t^2} , \qquad v = -\frac1t + \frac12 \ln \frac{1 + t}{1 - t} , $$
e $y_2 = t v = \frac{t}{2} \ln \frac{1 + t}{1 - t} - 1$. Questa è $Q_1$ dell'@ex:lvar-legendre. La formula viene dall'intervallo $(0, 1)$, dove $y_1 \ne 0$, ma $Q_1$ risolve l'equazione su tutto $(-1, 1)$.
:::

L'integrale nell'@eq:lvar-reduction spesso si può calcolare in forma chiusa, come qui, ma non sempre. In ogni caso il metodo mostra che la seconda soluzione ha lo stesso tipo di comportamento di $\int w/y_1^2$. Dove $y_1$ decade rapidamente, $y_2$ cresce.

## L'equazione di Eulero-Cauchy

Un'equazione della forma
$$ t^2 y'' + a t y' + b y = 0 , \qquad t > 0 , $$ {#eq:lvar-euler-cauchy}
con costanti reali $a$ e $b$ è un'**equazione di Eulero-Cauchy**. Ogni termine mantiene la sua forma con la dilatazione $t \mapsto ct$, poiché $t^k \frac{d^k}{dt^k}$ non cambia. Questo suggerisce di cercare una soluzione che sia una potenza, $y = t^r$. Si ottiene $t^r \big( r(r - 1) + a r + b \big)$, quindi $t^r$ è una soluzione esattamente quando
$$ r(r - 1) + a r + b = 0 . $$ {#eq:lvar-indicial}

::: proposition prop:lvar-euler-cauchy (Soluzioni dell'equazione di Eulero-Cauchy)
Siano $r_1$, $r_2$ le radici dell'@eq:lvar-indicial. Un sistema fondamentale dell'@eq:lvar-euler-cauchy su $(0, \infty)$ è

1. $t^{r_1}$, $t^{r_2}$ se $r_1 \ne r_2$ sono reali;
2. $t^{r}$, $t^{r} \ln t$ se $r_1 = r_2 = r$;
3. $t^{\alpha} \cos(\beta \ln t)$, $t^{\alpha} \sin(\beta \ln t)$ se $r_{1,2} = \alpha \pm i\beta$ con $\beta \ne 0$.
:::

::: proof
Poniamo $t = e^s$ e $u(s) = y(e^s)$. Allora $u'(s) = t y'(t)$ e $u''(s) = t^2 y''(t) + t y'(t)$, quindi $t^2 y'' = u'' - u'$ e l'@eq:lvar-euler-cauchy diventa
$$ u'' + (a - 1) u' + b u = 0 . $$
Il suo polinomio caratteristico $\lambda^2 + (a - 1)\lambda + b$ è il polinomio dell'@eq:lvar-indicial. Per il @thm:lsys-order-n-basis un sistema fondamentale è $e^{r_1 s}, e^{r_2 s}$, oppure $e^{rs}, s e^{rs}$, oppure $e^{\alpha s}\cos \beta s, e^{\alpha s} \sin \beta s$ nei tre casi. Con $s = \ln t$ queste sono le funzioni dell'elenco. L'applicazione $u \mapsto y = u \circ \ln$ è una biiezione lineare tra gli spazi delle soluzioni, quindi funzioni indipendenti restano indipendenti.
:::

::: lean prop:lvar-euler-cauchy
:::

Su $(-\infty, 0)$ vale lo stesso con $|t|$ al posto di $t$. In $t = 0$ il coefficiente direttore $t^2$ si annulla, e le soluzioni mostrano che cosa può accadere in un punto simile. Possono essere regolari, come $t$ e $t^2$ per $t^2 y'' - 2ty' + 2y = 0$. Possono tendere all'infinito, come $t^{-1}$. Oppure possono oscillare infinite volte, come nel terzo caso. Il Capitolo 6 mostra che vicino a un punto singolare regolare ogni equazione assomiglia a un'equazione di Eulero-Cauchy.

::: example ex:lvar-euler-double (Una radice doppia)
Per $t^2 y'' - t y' + y = 0$, l'@eq:lvar-indicial è $r^2 - 2r + 1 = 0$, con la radice doppia $1$. Le soluzioni sono $c_1 t + c_2 t \ln t$. La riduzione d'ordine a partire da $y_1 = t$ dà lo stesso risultato: $p = -1/t$, $w = t$, $v' = t / t^2 = 1/t$ e $y_2 = t \ln t$.
:::

Per $t^2 y'' + t y' + y = 0$ le radici sono $\pm i$, e le soluzioni $\cos(\ln t)$ e $\sin(\ln t)$ oscillano in $\ln t$ con periodo $2\pi$. La @fig:lvar-euler-cauchy le mostra in funzione di $t$ e in funzione di $\ln t$.

::: figure fig:lvar-euler-cauchy {fig=n4-lvar-euler-cauchy width=0.95}
Le soluzioni $\cos(\ln t)$ (linea continua) e $\sin(\ln t)$ (linea tratteggiata) di $t^2 y'' + t y' + y = 0$. A sinistra: in funzione di $t \in (0, 1.5]$; gli zeri si accumulano in $t = 0$, nei punti $e^{-k\pi}$ e $e^{-k\pi - \pi/2}$. A destra: le stesse funzioni in funzione di $\ln t \in [-12, 0.5]$, dove diventano $\cos s$ e $\sin s$. In entrambi i pannelli gli zeri delle due funzioni si alternano.
:::

## Gli zeri di due soluzioni si alternano

La figura mostra un fatto generale. Siano $y_1$, $y_2$ un sistema fondamentale di $y'' + p y' + q y = 0$ su $J$. Allora tra due zeri consecutivi di $y_1$ in $J$ c'è esattamente uno zero di $y_2$. Diciamo che gli zeri di $y_1$ e di $y_2$ si intrecciano. Il Capitolo 8 dimostra questo fatto con i teoremi di Sturm, che confrontano anche gli zeri delle soluzioni di due equazioni diverse. Per le funzioni $\cos$ e $\sin$ è il fatto noto che i loro zeri si alternano. Per $\mathrm{Ai}$ e $\mathrm{Bi}$ nella @fig:lvar-basis, gli zeri sull'asse negativo si alternano nello stesso modo.

::: check chk:lvar-second-order
1. Trova un sistema fondamentale di $t^2 y'' + 3t y' + y = 0$ su $(0, \infty)$ con la @prop:lvar-euler-cauchy.
2. Una soluzione di $y'' - 2y' + y = 0$ è $e^t$. Trovane una seconda con la riduzione d'ordine.
3. Quali equazioni di Eulero-Cauchy hanno come soluzioni $t^2$ e $t^3$?
:::
