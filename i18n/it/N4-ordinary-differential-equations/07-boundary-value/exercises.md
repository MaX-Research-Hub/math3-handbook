---
title: Esercizi
source: content/N4-ordinary-differential-equations/07-boundary-value/exercises.md
source_hash: "7a0ace08"
translator: agent
reviewed_by: ""
---

::: exercise exr:bvp-simple {level=1}
1. Risolvi $y'' = 1$ su $[0, 1]$ con $y(0) = y(1) = 0$, e confronta la risposta con l'@ex:bvp-green-tent.
2. Risolvi $y'' = 1$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) = 0$.
3. Dimostra che $y'' = 1$ con $y'(0) = y'(1) = 0$ non ha soluzione, e spiega il perché con il @thm:bvp-alternative.
:::

::: exercise exr:bvp-which {level=1}
Per ciascun problema stabilisci se ha nessuna soluzione, una sola o infinite, e trova le soluzioni.

1. $y'' + y = 0$ su $[0, \pi]$ con $y(0) = 0$ e $y'(\pi) = 1$.
2. $y'' + y = 0$ su $[0, \pi]$ con $y'(0) = 0$ e $y'(\pi) = 1$.
3. $y'' + y = 0$ su $[0, \frac{\pi}{2}]$ con $y(0) = 1$ e $y(\frac{\pi}{2}) = 0$.
4. $y'' + 4y = 0$ su $[0, \pi]$ con $y(0) = y(\pi) = 0$.
:::

::: exercise exr:bvp-neumann {level=1}
Considera $-y'' = \lambda y$ su $[0, \pi]$ con $y'(0) = y'(\pi) = 0$.

1. Per $\lambda = -\mu^2 < 0$, scrivi le soluzioni con $\cosh$ e $\sinh$, e mostra direttamente che solo $y = 0$ soddisfa le condizioni.
2. Trova gli autovalori e le autofunzioni, e confronta con la @prop:bvp-dirichlet-eigen.
:::

::: exercise exr:bvp-cable {level=1}
1. Dimostra che $y = \frac1k \cosh\big( k (t - t_0) \big) + c$ risolve l'equazione $y'' = k \sqrt{1 + y'^2}$ del cavo pendente per ogni $t_0$ e $c$.
2. Trova la catenaria con $k = 1$ passante per i punti $(-1, 2)$ e $(1, 2)$, e il suo punto più basso.
3. I pali sono ora a quote diverse, $y(-1) = 0$ e $y(1) = 1$, con $k = 1$. Scrivi le due equazioni per $t_0$ e $c$, e risolvile numericamente.
:::

::: exercise exr:bvp-green-mixed {level=2}
Considera $-y'' = g$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) = 0$.

1. Dimostra che il problema omogeneo ha solo la soluzione $0$.
2. Trova $u$ e $v$ come nel @thm:bvp-green, e mostra che la funzione di Green di $-y''$ con queste condizioni è $G(t, s) = \min(t, s)$.
3. Usala per risolvere il problema con $g = 1$, e confronta la risposta con l'@exr:bvp-simple.
:::

::: exercise exr:bvp-green-helmholtz {level=2}
Considera $-y'' + y = g$ su $[0, 1]$ con $y(0) = y(1) = 0$.

1. Dimostra che la sua funzione di Green è
$$ G(t, s) = \frac{\sinh\big( \min(t, s) \big) \, \sinh\big( 1 - \max(t, s) \big)}{\sinh 1} . $$
2. Verifica che $G \ge 0$, come prevede la @prop:bvp-green-sign, e che $G$ è simmetrica.
3. Risolvi il problema con $g = 1$, e mostra che la soluzione è $1 - \frac{\cosh(t - \frac12)}{\cosh \frac12}$.
:::

::: exercise exr:bvp-shooting-linear {level=2}
Considera $y'' = -y + t$ su $[0, 1]$ con $y(0) = 0$ e $y(1) = 2$.

1. Trova $y(t; m)$ in forma chiusa e la funzione $F(m)$ dell'@eq:bvp-miss.
2. Dimostra che la pendenza della soluzione è $m = 1 + \frac{1}{\sin 1} = 2.18840$.
3. Esegui un passo di secante da $m_0 = 0$ e $m_1 = 1$, e spiega con la @prop:bvp-shooting perché dà la pendenza esatta.
:::

::: exercise exr:bvp-tridiagonal-small {level=2}
Considera $-y'' = t$ su $[0, 1]$ con $y(0) = y(1) = 0$, e la griglia con $h = \frac14$.

1. Scrivi le tre equazioni @eq:bvp-scheme, e risolvile a mano con l'@alg:bvp-tridiagonal. Dai i pivot $m_1$, $m_2$, $m_3$.
2. Trova la soluzione esatta, e mostra che i valori calcolati sono esatti nei punti della griglia. Spiega il perché con la dimostrazione del @thm:bvp-finite-difference.
:::

::: exercise exr:bvp-solvability {level=2}
Considera $y'' + y = g$ su $[0, \pi]$ con $y(0) = y(\pi) = 0$.

1. Per $g = \sin 2t$, verifica la condizione della @prop:bvp-solvability, e mostra che le soluzioni sono $-\frac13 \sin 2t + c \sin t$.
2. Per $g = \sin t$, mostra che non esiste soluzione.
3. Per $g = t - \frac{\pi}{2}$, stabilisci se esiste una soluzione, e trovane una in caso affermativo.
:::

::: exercise exr:bvp-compute {level=2 compute=true}
1. Programma l'@alg:bvp-shooting con il tuo risolutore di Runge-Kutta, oppure usa il pacchetto Go `bvp`. Calcola $F(m)$ per $y'' = \frac32 y^2$, $y(0) = 4$, $y(1) = 1$ con $m$ da $-50$ a $0$ a passi di $1$, individua i cambi di segno, e trova entrambe le pendenze a $8$ cifre. Controlla la prima con la soluzione esatta $4/(1 + t)^2$.
2. Risolvi $-y'' + y = 1$ su $[0, 1]$ con $y(0) = y(1) = 0$ con l'@alg:bvp-tridiagonal per $n = 10, 20, 40, 80$. Confronta con la soluzione esatta dell'@exr:bvp-green-helmholtz, e verifica che l'errore diminuisce di circa un fattore $4$ quando $n$ raddoppia e resta sotto la maggiorazione del @thm:bvp-finite-difference.
3. Risolvi lo stesso problema con il metodo di tiro, e confronta i due metodi in $t = \frac12$.
:::

::: exercise exr:bvp-lean {level=2 lean=true}
In $t = \frac12$ la tenda $G_0(\frac12, s)$ dell'@eq:bvp-green-tent vale $\frac{s}{2}$ per $s \le \frac12$ e $\frac{1 - s}{2}$ per $s \ge \frac12$, e la soluzione di $-y'' = 1$ con valori agli estremi nulli ha $y(\frac12) = \frac18$. Dimostra in Lean che
$$ \int_0^{1/2} \frac{s}{2} \, ds + \int_{1/2}^1 \frac{1 - s}{2} \, ds = \frac18 , $$
con gli integrali scritti come `intervalIntegral`.
:::

::: lean exr:bvp-lean
:::

::: exercise exr:bvp-periodic {level=3}
Considera $y'' + y = g$ su $[0, 2\pi]$ con le condizioni periodiche $y(0) = y(2\pi)$, $y'(0) = y'(2\pi)$.

1. Mostra che il problema omogeneo ha uno spazio delle soluzioni di dimensione $2$.
2. Mostra che il problema ha una soluzione se e solo se $\int_0^{2\pi} g(t) \cos t \, dt = 0$ e $\int_0^{2\pi} g(t) \sin t \, dt = 0$. Usa la soluzione $y_p(t) = \int_0^t \sin(t - s) g(s) \, ds$ con $y_p(0) = y_p'(0) = 0$.
3. Trova tutte le soluzioni per $g = \cos 2t$.
:::

::: exercise exr:bvp-maximum-q {level=3}
1. Mostra che $y = \sin t$ soddisfa $y'' + q y \ge 0$ su $[0, \pi]$ con $q = 1$ e ha un massimo interno, quindi il @thm:bvp-maximum non si estende a $q > 0$.
2. Sia $\omega = \frac32$. Mostra che $y = \frac{1}{\omega^2} \Big( \frac{\cos\big( \omega (t - \frac{\pi}{2}) \big)}{\cos \frac{\omega \pi}{2}} - 1 \Big)$ risolve $-y'' - \omega^2 y = 1$ su $[0, \pi]$ con $y(0) = y(\pi) = 0$, e che $y(\frac{\pi}{2}) < 0$.
3. Quale passo della dimostrazione della @prop:bvp-green-sign non vale per $q = -\omega^2$?
:::

::: exercise exr:bvp-monotone {level=3}
Sia $f$ continua su $[a, b] \times \mathbb{R}$ e non decrescente in $y$ per ogni $t$.

1. Dimostra che $y'' = f(t, y)$ con $y(a) = \alpha$, $y(b) = \beta$ ha al massimo una soluzione, su ogni intervallo $[a, b]$.
2. Applica questo a $y'' = y^3$ e a $y'' = 2 \arctan y$.
3. L'equazione $y'' = \frac32 y^2$ della @fig:bvp-opening ha due soluzioni con gli stessi valori agli estremi. Mostra dove il ragionamento della prima parte non funziona per queste due.
:::

::: exercise exr:bvp-green-trace {level=3}
Sia $G_0$ il nucleo dell'@eq:bvp-green-tent.

1. Calcola $\int_0^1 G_0(t, t) \, dt$.
2. Usa l'@eq:bvp-green-eigen per mostrare che i coefficienti dello sviluppo in seni di $s \mapsto G_0(t, s)$ sono $\frac{2 \sin n\pi t}{n^2 \pi^2}$.
3. Supponi, come dimostra il Capitolo 8, che $G_0(t, s) = \sum_{n \ge 1} \frac{2 \sin (n\pi t) \sin (n\pi s)}{n^2 \pi^2}$ con convergenza uniforme sul quadrato. Poni $s = t$, integra, e concludi che $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$.
:::

::: exercise exr:bvp-fourier-tent {level=3}
1. Calcola i coefficienti $b_n$ dell'@ex:bvp-sine-series con due integrazioni per parti.
2. Supponi, come dimostra il Capitolo 8, che la serie di seni di $t(1 - t)$ converga a $t(1 - t)$. Poni $t = \frac12$ e dimostra che
$$ 1 - \frac{1}{3^3} + \frac{1}{5^3} - \frac{1}{7^3} + \cdots = \frac{\pi^3}{32} . $$
3. Calcola la somma dei primi $10$ termini di questa serie, e confronta con $\frac{\pi^3}{32}$.
:::

::: exercise exr:bvp-green-paper {level=4 source=green1828}
Il saggio di Green del 1828 [@green1828] risolve il problema del potenziale $V$ all'interno di una superficie chiusa quando sono assegnati i valori $\bar V$ di $V$ sulla superficie. Nell'Articolo 5 introduce una funzione $U$ che si annulla sulla superficie e si comporta come $1/r$ vicino a un punto interno $p$, dove $r$ è la distanza da $p$. Ottiene $V$ in $p$ come integrale di $\bar V$ per la derivata normale di $U$ sulla superficie.

1. Leggi l'Articolo 5, e spiega che cos'è $U$ in termini di un conduttore collegato a terra e una carica unitaria in $p$.
2. In una dimensione, sia $-y'' = g$ su $[0, 1]$ con $y(0) = \alpha$, $y(1) = \beta$. Applica l'integrale dell'identità di Lagrange @eq:bvp-lagrange con $z = G_0(\cdot, s)$ su $[0, s]$ e su $[s, 1]$, e mostra che
$$ y(s) = \int_0^1 G_0(t, s) \, g(t) \, dt + \alpha \, \partial_t G_0(0, s) - \beta \, \partial_t G_0(1, s) = \int_0^1 G_0(t, s) \, g(t) \, dt + \alpha (1 - s) + \beta s . $$
3. Confronta le parti di questa formula con quelle della formula di Green: quale oggetto gioca il ruolo di $U$, e quale quello della sua derivata normale sulla superficie?
:::

::: exercise exr:bvp-bratu-paper {level=4 source=bratu1914}
Bratu tratta il problema @eq:bvp-bratu nelle Sezioni 27-31 di [@bratu1914], dopo un metodo di Picard.

1. Mostra che l'@eq:bvp-bratu-solution risolve $u'' + \lambda e^u = 0$ con $u(0) = u(1) = 0$ quando $\theta = \sqrt{2\lambda} \cosh \frac{\theta}{4}$.
2. Mostra che la retta e la curva nella seconda equazione si toccano quando $x \tanh x = 1$ con $x = \frac{\theta}{4}$. Risolvi questa equazione numericamente, e mostra che $\lambda_c = 3.5138$.
3. Bratu afferma che ci sono due soluzioni quando $\lambda$ è inferiore a $(1.8745 \ldots)^2 / b^2$ su un intervallo di lunghezza $b$, una a questo valore e nessuna sopra. Confronta con la seconda parte per $b = 1$, e spiega il fattore $1/b^2$ con un cambio di variabile $t = b \tau$.
4. Risolvi il problema per $\lambda = 1$ con le differenze finite e il metodo di Newton, a partire dalle due funzioni iniziali $y = 0$ e $y = 4 \sin \pi t$, e confronta $u(\frac12)$ con la tabella della @sec:bvp-nonlinear.
:::
