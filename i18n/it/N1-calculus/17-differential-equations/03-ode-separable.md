---
title: Equazioni a variabili separabili
source: content/N1-calculus/17-differential-equations/03-ode-separable.md
source_hash: "f0c0dd3e"
translator: agent
reviewed_by: ""
---

Un'equazione $y' = g(x)\,h(y)$, dove il secondo membro è una funzione di $x$ moltiplicata per una funzione di $y$, è un'**equazione a variabili separabili**. Esempi sono $y' = ky$, $y' = xy$ e $y' = y^2$. L'idea del metodo è dividere per $h(y)$ e integrare i due membri. Supponi che $h(y_0) \ne 0$. Sia $H$ una primitiva di $1/h$ vicino a $y_0$ e $G$ una primitiva di $g$. Per una soluzione $y$, la regola della catena dà
$$ \frac{d}{dx} H\big(y(x)\big) = \frac{y'(x)}{h(y(x))} = g(x) , $$
quindi $H(y(x)) = G(x) + C$. Se riesci a risolvere questa equazione rispetto a $y(x)$, hai la soluzione.

::: proposition prop:ode-separable (Separazione delle variabili)
Sia $g$ continua su un intervallo aperto $I$ e $h$ continua su un intervallo aperto $J$. Sia $x_0 \in I$ e $y_0 \in J$ con $h(y_0) \ne 0$, e sia $J_0 \subseteq J$ un intervallo aperto attorno a $y_0$ su cui $h$ non ha zeri. Sia
$$ G(x) = \int_{x_0}^x g(t)\,dt, \qquad H(y) = \int_{y_0}^y \frac{dt}{h(t)} \quad (y \in J_0) . $$
Una funzione $y$ su un intervallo $I_0 \subseteq I$ contenente $x_0$, a valori in $J_0$, risolve $y' = g(x)h(y)$, $y(x_0) = y_0$, se e solo se $H(y(x)) = G(x)$ per ogni $x \in I_0$. Una soluzione così esiste su un intervallo aperto attorno a $x_0$, e su ogni intervallo è unica.
:::

::: proof
La funzione $1/h$ è continua e non ha zeri su $J_0$, quindi per il teorema dei valori intermedi (@thm:intermediate-value) ha segno costante su $J_0$. Per il @thm:ftc-first, $H' = 1/h$, quindi $H$ è strettamente monotona su $J_0$, e $H(J_0)$ è un intervallo aperto che contiene $H(y_0) = 0$.

Se $y$ è una soluzione, allora $(H \circ y)' = y'/h(y) = g = G'$ per la regola della catena. Le due funzioni $H \circ y$ e $G$ hanno la stessa derivata e il valore 0 in $x_0$, quindi coincidono su $I_0$ per la @prop:zero-derivative-constant. Viceversa, sia $H(y(x)) = G(x)$ su $I_0$. Allora $y = H^{-1} \circ G$. Per il @thm:inverse-derivative l'inversa $H^{-1}$ è derivabile con derivata $1/H'(H^{-1}(s)) = h(H^{-1}(s))$, quindi $y' = h(y)\, g$ per la regola della catena, e $y(x_0) = H^{-1}(0) = y_0$.

La funzione $G$ è continua con $G(x_0) = 0$, e $H(J_0)$ è un intervallo aperto attorno a 0. Quindi $G(x) \in H(J_0)$ per ogni $x$ in un intervallo aperto attorno a $x_0$, e lì $y = H^{-1} \circ G$ è una soluzione. Su ogni intervallo $I_0$ la soluzione deve essere $H^{-1} \circ G$, perché $H$ è iniettiva.
:::

::: lean prop:ode-separable
:::

::: example ex:ode-separable-blowup (L'equazione $y' = y^2$)
Risolvi $y' = y^2$, $y(0) = 1$. Con $g = 1$ e $h(y) = y^2$, otteniamo $\int_1^y dt/t^2 = 1 - 1/y$ e $G(x) = x$. Quindi $1 - 1/y = x$, e
$$ y(x) = \frac{1}{1 - x} \qquad (x < 1) . $$
La soluzione esiste su $(-\infty, 1)$ e tende a $\infty$ per $x \to 1$. Per $y(0) = y_0 > 0$ gli stessi passi danno $y = y_0/(1 - y_0 x)$, che si interrompe in $x = 1/y_0$: più grande è il valore iniziale, prima arriva la fine.
:::

::: pitfall pit:ode-lost-solutions (Dividere per zero fa perdere soluzioni)
Il metodo divide per $h(y)$. Se $h(c) = 0$, allora la funzione costante $y = c$ è una soluzione, e la formula del metodo non la contiene. Per $y' = y^2$ la soluzione $y = 0$ si perde, poiché nessun valore di $C$ in $y = 1/(C - x)$ la dà. Per $y' = 3y^{2/3}$ la perdita è peggiore. Il metodo dà $y = (x - c)^3$, e la soluzione nulla si può incollare a queste curve, quindi il problema con $y(0) = 0$ ha infinite soluzioni (@sec:ode-picard).
:::

## L'equazione logistica

Una popolazione non può crescere come $e^{rt}$ per sempre: il cibo finisce. Nel 1838 Verhulst propose un tasso di crescita che diminuisce quando la popolazione $y$ si avvicina a un limite $K$, la capacità portante. Questo porta all'**equazione logistica**
$$ y' = r y \left( 1 - \frac{y}{K} \right), \qquad r, K > 0 . $$ {#eq:ode-logistic}
Per $y$ piccolo il fattore tra parentesi è vicino a 1, e $y$ cresce come $e^{rt}$. Vicino a $K$ il fattore è vicino a 0, e la crescita si arresta. Le funzioni costanti $y = 0$ e $y = K$ sono soluzioni.

Sia $0 < y_0 < K$. Separa le variabili e usa i fratti semplici $\dfrac{K}{y(K - y)} = \dfrac1y + \dfrac{1}{K - y}$:
$$ \int \frac{K\,dy}{y(K - y)} = \ln \frac{y}{K - y} = rt + C . $$
Per $t = 0$ questo dà $C = \ln(y_0/(K - y_0))$. Risolvendo rispetto a $y$ si ottiene
$$ y(t) = \frac{K}{1 + \left( \dfrac{K}{y_0} - 1 \right) e^{-rt}} . $$ {#eq:ode-logistic-solution}
Una verifica diretta mostra che l'@eq:ode-logistic-solution risolve il problema per ogni $y_0 > 0$, anche per $y_0 > K$, e per ogni $t \ge 0$. Per $y_0 < K$ la soluzione cresce fino a $K$. Per l'@eq:ode-logistic il tasso $y'$ è massimo quando $y = K/2$, quindi la curva ha la pendenza maggiore quando attraversa $K/2$, in $t^* = \ln(K/y_0 - 1)/r$. Per $y_0 > K$ la soluzione decresce fino a $K$. La @fig:ode-logistic mostra cinque soluzioni.

::: figure fig:ode-logistic {fig=n1-logistic width=0.8}
Soluzioni dell'equazione logistica $y' = y(1 - y)$ con $r = K = 1$, per $y_0 = 0.02, 0.1, 0.5, 1.5, 2$. Le linee tratteggiate sono $y = K = 1$ e $y = K/2$. Ogni soluzione sotto $K$ ha la forma di una S. Ha la pendenza maggiore dove attraversa $K/2$, in $t^* = \ln(1/y_0 - 1)$, per esempio $t^* = 3.89$ per $y_0 = 0.02$.
:::

Per $r = K = 1$ e $y_0 = 0.1$, l'@eq:ode-logistic-solution dà $y(4) = 1/(1 + 9e^{-4}) = 0.858486$. La @sec:ode-euler calcola lo stesso valore con il metodo di Eulero.

::: check chk:ode-separable
1. Risolvi $y' = e^{-y}$, $y(0) = 0$. Su quale intervallo esiste la soluzione?
2. Risolvi $y' = x/y$, $y(0) = 1$.
3. Una popolazione logistica ha $r = 0.5$ all'anno, $K = 100$ e $y_0 = 10$. Quando raggiunge 50?
:::
