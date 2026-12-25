---
title: La trasformata di Laplace
source: content/N4-ordinary-differential-equations/02-linear-systems/07-lsys-laplace.md
source_hash: "b1cac5ea"
translator: agent
reviewed_by: ""
---

La trasformata di Laplace trasforma un'equazione lineare a coefficienti costanti e le sue condizioni iniziali in un'unica equazione algebrica. È adatta a problemi che partono dal tempo $0$ con una forza che si accende o salta, come nei circuiti e nel controllo. Trattiamo funzioni su $[0, \infty)$ che non crescono troppo rapidamente.

## La trasformata

Una funzione $f \colon [0, \infty) \to \mathbb{C}$ è di [ordine esponenziale]{.idx} $\alpha$ se esistono costanti $M$ e $\alpha$ tali che $|f(t)| \le Me^{\alpha t}$ per ogni $t \ge 0$. È continua a tratti se ogni intervallo limitato contiene solo un numero finito di salti di $f$, con limiti laterali in ogni salto, e $f$ è continua altrove.

::: definition def:lsys-laplace (Trasformata di Laplace)
Sia $f$ continua a tratti su $[0, \infty)$ e di ordine esponenziale $\alpha$. La **trasformata di Laplace** di $f$ è la funzione
$$ F(s) = \mathcal{L}\{f\}(s) = \int_0^\infty e^{-st} f(t) \, dt \qquad (s > \alpha) . $$ {#eq:lsys-laplace}
:::

::: lean def:lsys-laplace
:::

L'integrale è un [[improper-integral|integrale improprio]], e converge assolutamente per $s > \alpha$, poiché $|e^{-st}f(t)| \le Me^{-(s - \alpha)t}$ e $\int_0^\infty Me^{-(s - \alpha)t} \, dt = M/(s - \alpha).$ La stessa maggiorazione dà $|F(s)| \le M/(s - \alpha)$, quindi $F(s) \to 0$ quando $s$ cresce. La trasformata è lineare: $\mathcal{L}\{af + bg\} = aF + bG$.

::: example ex:lsys-laplace-table (Le prime trasformate)
1. Per $f = e^{at}$ con $a$ complesso, $F(s) = \int_0^\infty e^{-(s - a)t} \, dt = \dfrac{1}{s - a}$ per $s > \operatorname{Re} a$. Con $a = 0$, $\mathcal{L}\{1\} = 1/s$.
2. Con $a = \pm ib$ e per linearità, $\mathcal{L}\{\cos bt\} = \frac12\big(\frac{1}{s - ib} + \frac{1}{s + ib}\big) = \dfrac{s}{s^2 + b^2}$ e $\mathcal{L}\{\sin bt\} = \dfrac{b}{s^2 + b^2}$, per $s > 0$.
3. Per $f = t^n$, l'integrazione per parti dà $\mathcal{L}\{t^n\} = \frac{n}{s}\mathcal{L}\{t^{n-1}\}$, quindi $\mathcal{L}\{t^n\} = \dfrac{n!}{s^{n+1}}$ per $s > 0$.
4. La regola di traslazione: $\mathcal{L}\{e^{at}f\}(s) = F(s - a)$, direttamente dalla definizione. Quindi $\mathcal{L}\{t^n e^{at}\} = n!/(s - a)^{n + 1}$.
:::

## Le derivate diventano prodotti

::: theorem thm:lsys-laplace-derivative (La trasformata di una derivata)
Sia $f$ continua su $[0, \infty)$ e di ordine esponenziale $\alpha$, e sia $f'$ continua a tratti e di ordine esponenziale. Allora per $s > \alpha$,
$$ \mathcal{L}\{f'\}(s) = sF(s) - f(0) . $$ {#eq:lsys-laplace-derivative}
:::

::: proof
Sia $T > 0$ e siano $t_1 < \dots < t_k$ i salti di $f'$ in $(0, T)$. Su ciascun intervallo tra loro $f$ è continua e derivabile, e l'integrazione per parti su ogni pezzo dà
$$ \int_0^T e^{-st}f'(t) \, dt = \Big[e^{-st}f(t)\Big]_0^T + s\int_0^T e^{-st}f(t) \, dt , $$
poiché $f$ è continua, i termini di bordo nei salti si annullano. Ora $|e^{-sT}f(T)| \le Me^{-(s - \alpha)T} \to 0$ per $T \to \infty$. Facciamo tendere $T \to \infty$: il membro di sinistra tende a $\mathcal{L}\{f'\}(s)$ e quello di destra a $-f(0) + sF(s)$.
:::

Applicato due volte, il teorema dà $\mathcal{L}\{f''\} = s^2F - sf(0) - f'(0)$, quando $f$ e $f'$ sono continue, e in generale
$$ \mathcal{L}\{f^{(n)}\} = s^n F(s) - s^{n-1}f(0) - s^{n-2}f'(0) - \dots - f^{(n-1)}(0) . $$
Quindi la trasformata di $p(D)y$ è $p(s)Y(s)$ meno un polinomio in $s$ formato dalle condizioni iniziali.

Per tornare da $Y$ a $y$ occorre che la trasformata sia iniettiva. Enunciamo questo fatto senza dimostrazione: se due funzioni continue di ordine esponenziale hanno la stessa trasformata per ogni $s$ abbastanza grande, allora sono uguali. Grazie a questo, una tabella di trasformate letta al contrario fornisce la soluzione.

::: example ex:lsys-laplace-solve (Un problema di Cauchy)
Risolvi $y'' + 3y' + 2y = 1$ con $y(0) = y'(0) = 0$. La soluzione è di ordine esponenziale per il @thm:lsys-variation-constants e l'@eq:lsys-exp-bound, quindi possiamo trasformare entrambi i membri:
$$ s^2Y + 3sY + 2Y = \frac{1}{s}, \qquad Y(s) = \frac{1}{s(s + 1)(s + 2)} = \frac{1/2}{s} - \frac{1}{s + 1} + \frac{1/2}{s + 2} , $$
con la decomposizione in fratti semplici. La tabella dà $y(t) = \frac12 - e^{-t} + \frac12 e^{-2t}$. Soddisfa $y(0) = 0$, $y'(0) = 0$, e $y \to \frac12$, l'equilibrio dell'equazione forzata.
:::

Il metodo fa in un passo ciò che la @sec:lsys-order-n faceva in tre: le soluzioni omogenee, una soluzione particolare e l'adattamento alle condizioni iniziali. Il lavoro si sposta nella decomposizione in fratti semplici di una funzione razionale. Le radici del suo denominatore sono le radici del polinomio caratteristico e del denominatore di $G$.

## Convoluzione

::: proposition prop:lsys-convolution (Trasformata di una convoluzione)
Siano $f$ e $g$ continue a tratti di ordine esponenziale $\alpha$, e sia
$$ (f * g)(t) = \int_0^t f(t - u)g(u) \, du . $$
Allora $f * g$ è di ordine esponenziale $\alpha'$ per ogni $\alpha' > \alpha$, e $\mathcal{L}\{f * g\}(s) = F(s)G(s)$ per $s > \alpha$.
:::

::: proof
Con $|f|, |g| \le Me^{\alpha t}$, si ottiene $|(f * g)(t)| \le M^2 te^{\alpha t}$, che è al massimo una costante volte $e^{\alpha' t}$ con $\alpha' > \alpha$. Per $s > \alpha$, scriviamo $F(s)G(s)$ come integrale doppio di $e^{-s(v + u)}f(v)g(u)$ sul quadrante $u, v \ge 0$, e poniamo $t = u + v$. La nuova regione è $0 \le u \le t$, e il teorema di Fubini (@thm:fubini-region, sui triangoli $t \le T$, seguito da $T \to \infty$) dà
$$ F(s)G(s) = \int_0^\infty e^{-st} \int_0^t f(t - u)g(u) \, du \, dt = \mathcal{L}\{f * g\}(s) . $$
Lo scambio dell'ordine di integrazione è lecito perché l'integrale di $|e^{-s(u+v)}f(v)g(u)|$ è al massimo $M^2/(s - \alpha)^2$.
:::

Per l'equazione $p(D)y = g$ con condizioni iniziali nulle, $p(s)Y(s) = G(s)$, quindi
$$ Y(s) = H(s)G(s), \qquad H(s) = \frac{1}{p(s)} . $$ {#eq:lsys-transfer}
La funzione $H$ è la [funzione di trasferimento]{.idx} dell'equazione, e la sua trasformata inversa $h$ è la [risposta impulsiva]{.idx}. Per la @prop:lsys-convolution la soluzione è $y = h * g$, un integrale della forza per la risposta impulsiva. Questo è di nuovo il metodo di variazione delle costanti: per il sistema $\mathbf{x}' = A\mathbf{x} + \mathbf{b}$, la trasformata di $e^{tA}$ è $(sI - A)^{-1}$ per $s$ abbastanza grande, e l'integrale nell'@eq:lsys-variation è la convoluzione di $e^{tA}$ con $\mathbf{b}$. Sull'asse immaginario, $H(i\omega)$ è l'ampiezza complessa $Y$ dell'@ex:lsys-forced-spring, e $|H(i\omega)|$ è la curva di risonanza.

## Un ingresso a gradino

Il [gradino unitario]{.idx} $u(t)$ vale $0$ per $t < 0$ e $1$ per $t \ge 0$; una batteria accesa al tempo $t = 0$ dà la tensione $E\,u(t)$. Prendi il circuito @eq:lsys-rlc con $L = 1$, $R = 0.5$, $C = 1$ ed $E = 1$, a riposo al tempo $t = 0$. Con $q(0) = q'(0) = 0$,
$$ (s^2 + 0.5s + 1)Q(s) = \frac{1}{s}, \qquad Q(s) = \frac{1}{s} - \frac{s + 0.5}{s^2 + 0.5s + 1} . $$
Completa il quadrato, $s^2 + 0.5s + 1 = (s + 0.25)^2 + \beta^2$ con $\beta = \sqrt{15}/4 \approx 0.968$, e usa la regola di traslazione:
$$ q(t) = 1 - e^{-t/4}\Big(\cos \beta t + \frac{1}{4\beta}\sin \beta t\Big) . $$ {#eq:lsys-rlc-step}
La carica supera il suo valore finale $1$, scende sotto e si assesta, come mostra la @fig:lsys-laplace-step. Il primo massimo è in $\beta t = \pi$, dove $q = 1 + e^{-\pi/(4\beta)} \approx 1.44$. La sovraelongazione del $44$ per cento è il prezzo della resistenza piccola.

::: figure fig:lsys-laplace-step {fig=n4-lsys-laplace-step width=0.8}
L'ingresso a gradino $E\,u(t)$ con $E = 1$ (tratteggiata) e la carica $q(t)$ del circuito RLC con $L = 1$, $R = 0.5$ e $C = 1$ (continua). La carica sale fino a $1.44$ al tempo $t = \pi/\beta \approx 3.24$ e si assesta a $1$ con oscillazioni che si smorzano come $e^{-t/4}$.
:::

::: pitfall pit:lsys-laplace-initial
La trasformata parte da $t = 0$, e l'@eq:lsys-laplace-derivative prende $f(0)$ da destra. Un problema con condizioni iniziali in un altro istante $t_0$ richiede prima la traslazione $t \mapsto t - t_0$. Inoltre la trasformata non vede nulla di $f$ per $t < 0$: due funzioni che coincidono su $[0, \infty)$ hanno la stessa trasformata.
:::

::: check chk:lsys-laplace
1. Calcola $\mathcal{L}\{e^{-t}\cos 2t\}$.
2. Risolvi $y' + y = 1$ con $y(0) = 0$ mediante la trasformata.
3. Qual è la funzione di trasferimento di $y'' + 4y = g$, e qual è la risposta impulsiva?
:::
