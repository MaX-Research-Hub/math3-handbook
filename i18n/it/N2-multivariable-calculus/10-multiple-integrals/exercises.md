---
title: Esercizi
source: content/N2-multivariable-calculus/10-multiple-integrals/exercises.md
source_hash: "67d37ee5"
translator: agent
reviewed_by: ""
---

::: exercise exr:mult-box-practice {level=1}
Calcola con integrali iterati.

1. $\iint_{[0,2] \times [0,1]} (x^2 y + 3y^2) \, dA$.
2. $\iint_{[0,\pi] \times [0,\pi/2]} \sin x \cos y \, dA$.
3. $\iiint_{[0,1] \times [0,2] \times [0,3]} (x + y + z) \, dV$.
:::

::: exercise exr:mult-region-practice {level=1}
Disegna la regione e calcola l'integrale.

1. $\iint_D (x + y) \, dA$, dove $D$ è il triangolo di vertici $(0, 0)$, $(2, 0)$ e $(0, 2)$.
2. $\iint_D y \, dA$, dove $D$ è delimitata da $y = \sqrt{x}$, $y = 0$ e $x = 4$.
3. L'area della regione compresa tra le parabole $y = x^2$ e $y = 2 - x^2$.
:::

::: exercise exr:mult-sums-practice {level=1}
Sia $f(x, y) = x + 2y$ sul quadrato $Q = [0, 2] \times [0, 2]$, e sia $P$ la partizione di $Q$ in quattro quadrati unitari.

1. Calcola la somma inferiore $L(f, P)$ e la somma superiore $U(f, P)$.
2. Calcola la somma dei punti medi, cioè la somma di Riemann che usa il punto centrale di ciascun quadrato.
3. Calcola $\iint_Q f \, dA$ mediante il @thm:fubini-box. Verifica che il risultato sia compreso tra $L(f, P)$ e $U(f, P)$, e spiega perché la somma dei punti medi lo dà esattamente.
:::

::: exercise exr:mult-mass-practice {level=1}
Una lastra sottile occupa il quadrato $[0, 1]^2$ e ha densità $\rho(x, y) = 1 + x$.

1. Trova la massa della lastra.
2. Trova il suo centro di massa (@def:centre-of-mass). Si trova a sinistra o a destra del centro del quadrato, e perché?
3. Trova il suo momento d'inerzia rispetto all'asse $z$, cioè l'asse perpendicolare alla lastra passante per l'origine (@def:moment-of-inertia).
:::

::: exercise exr:mult-order-practice {level=2}
Cambia l'ordine di integrazione, poi calcola.

1. $\int_0^1 \int_{\sqrt y}^1 \sqrt{1 + x^3} \, dx \, dy$.
2. $\int_0^2 \int_{y/2}^1 e^{x^2} \, dx \, dy$.
3. $\int_0^1 \int_x^1 \frac{\sin y}{y} \, dy \, dx$.
:::

::: exercise exr:mult-cone {level=2}
1. Calcola il volume del tetraedro di vertici $(0, 0, 0)$, $(1, 0, 0)$, $(0, 1, 0)$ e $(0, 0, 1)$ come integrale triplo iterato, nell'ordine $dz \, dy \, dx$.
2. Un cono ha altezza $h$ e per base un disco di raggio $r$. Usa sezioni parallele alla base e l'@eq:mult-slices per dimostrare che il suo volume è $\frac13 \pi r^2 h$. Puoi usare il fatto che un disco di raggio $\rho$ ha area $\pi \rho^2$.
3. Allo stesso modo, trova il volume di una piramide di altezza $h$ la cui base è un quadrato di lato $s$.
:::

::: exercise exr:mult-centroid {level=2}
1. Trova il baricentro della regione sotto un arco di $y = \sin x$, per $0 \le x \le \pi$.
2. Trova il baricentro della semipalla $x^2 + y^2 + z^2 \le 1$, $z \ge 0$. Usa sezioni all'altezza $z$, e il volume $\frac23 \pi$ della semipalla.
:::

::: exercise exr:mult-parallel-axis {level=2}
Sia $D$ un corpo di massa $m$ e centro di massa $\bar{\mathbf{x}}$. Sia $L$ un asse e sia $L_0$ l'asse parallelo a $L$ passante per $\bar{\mathbf{x}}$, alla distanza $s$ da $L$.

1. Dimostra il teorema degli assi paralleli: $I_L = I_{L_0} + m s^2$. Metti $L_0$ sull'asse $z$ e $L$ passante per il punto $(s, 0, 0)$, e usa $\int_D x \rho = 0$.
2. Per il cubo $[0, 1]^3$ con densità 1, calcola il momento d'inerzia rispetto allo spigolo sull'asse $z$ e rispetto all'asse parallelo passante per il suo centro, e verifica il punto 1.
:::

::: exercise exr:mult-improper-practice {level=2}
Come nel @chk:mult-improper, l'integrale di una funzione continua $f \ge 0$ su $[1, \infty)^2$ è il limite dei suoi integrali sui quadrati $[1, a]^2$ per $a \to \infty$, quando tale limite è finito. Sia $p > 0$.

1. Dimostra che $\iint_{[1,\infty)^2} (xy)^{-p} \, dA$ è finito esattamente quando $p > 1$, e trova il suo valore in tal caso.
2. Dimostra che $\iint_{[1,\infty)^2} (x + y)^{-p} \, dA$ è finito quando $p > 2$, e che vale $\frac14$ per $p = 3$.
3. Dimostra che l'integrale nel punto 2 è infinito per $p = 2$, e quindi per ogni $p \le 2$. Usa la disuguaglianza $x + y \le xy + 1 \le 2xy$ sulla regione per spiegare perché l'integrale nel punto 2 richiede un esponente maggiore rispetto a quello nel punto 1.
:::

::: exercise exr:mult-differentiate-under {level=3}
Siano $f$ e $\partial f/\partial x$ continue su $[a, b] \times [c, d]$, e sia $F(x) = \int_c^d f(x, y) \, dy$. Dimostra che $F$ è derivabile e che
$$ F'(x) = \int_c^d \frac{\partial f}{\partial x}(x, y) \, dy . $$
Sia $G$ il secondo membro. Dimostra che $G$ è continua, calcola $\int_a^x G(t) \, dt$ mediante il @thm:fubini-box e il teorema fondamentale del calcolo, e deriva. Confronta con il @lem:tech-differentiate-under.
:::

::: exercise exr:mult-graph-content-zero {level=3}
1. Sia $f \colon [a, b] \to \mathbb{R}$ integrabile nel senso di N1. Dimostra che il grafico di $f$ ha contenuto nullo in $\mathbb{R}^2$. Usa una partizione con $U(f, P) - L(f, P) < \varepsilon$, come nella @fig:mult-content-zero.
2. Sia $\boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}^2$ tale che $\lVert \boldsymbol{\gamma}(s) - \boldsymbol{\gamma}(t) \rVert \le K |s - t|$. Dimostra che l'immagine di $\boldsymbol{\gamma}$ ha contenuto nullo. Dividi $[0, 1]$ in $k$ parti uguali e copri l'immagine di ciascuna parte con un quadrato.
3. Siano $D_1$ e $D_2$ di Jordan misurabili. Dimostra che $D_1 \cap D_2$ e $D_1 \setminus D_2$ sono di Jordan misurabili.
:::

::: exercise exr:mult-iterated-differ {level=3}
Sia $f(x, y) = \dfrac{x - y}{(x + y)^3}$ per $(x, y)$ in $[0, 1]^2$ esclusa l'origine.

1. Dimostra che $\frac{\partial}{\partial y} \frac{y}{(x + y)^2} = f(x, y)$ e calcola $\int_0^1 \big( \int_0^1 f(x, y) \, dy \big) dx$.
2. Calcola l'integrale nell'altro ordine. Perché ciò non contraddice il @thm:fubini-box?
3. Dimostra che $\iint_{[\delta, 1]^2} f \, dA = 0$ per ogni $\delta$ in $(0, 1)$. Quindi il limite sui quadrati $[\delta, 1]^2$ è 0, una terza risposta.
:::

::: exercise exr:mult-cubature-compute {level=2 compute=true}
Usa le funzioni `Product`, `MidpointRule` e `MonteCarlo` di `examples/N2/cubature`.

1. Stima $\iint_D e^{-(x^2 + y^2)} \, dA$ sul disco unitario $D$, il cui valore esatto è $\pi(1 - e^{-1})$ nel Capitolo 11. Estendi la funzione a 0 su $[-1, 1]^2$. Metti in tabella gli errori della regola del punto medio e di Monte Carlo per $N = k^2$ punti con $k = 10, 30, 100, 300, 1000$.
2. Stima $\int_{[0,1]^6} e^{x_1 + \dots + x_6} \, d\mathbf{x} = (e - 1)^6$ con la regola del punto medio per $k = 2, \dots, 6$, quindi $N = k^6$, e con Monte Carlo per lo stesso $N$. Traccia gli errori relativi in funzione di $N$ su scala logaritmica e stima le pendenze. Quale metodo vince, e a partire da quale $N$?
:::

::: exercise exr:mult-fubini-lean {level=2 lean=true}
In Mathlib l'integrale è l'integrale di Lebesgue (@rem:mult-lebesgue), e il rettangolo $[a, b] \times [c, d]$ è `Set.Icc a b ×ˢ Set.Icc c d`. Sia `f : ℝ × ℝ → ℝ` continua. Dimostra in Lean che l'integrale di `f` sul rettangolo è uguale all'integrale iterato, usando `MeasureTheory.setIntegral_prod`. Poi dimostra che i due integrali iterati sono uguali, usando `MeasureTheory.integral_integral_swap`. In entrambi i casi, prima mostra che `f` è integrabile sul rettangolo, perché è continua su un insieme compatto.
:::

::: lean exr:mult-fubini-lean
:::

::: exercise exr:mult-basel {level=4 source=beukers1993}
Questo esercizio dimostra che $\sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}$ mediante un integrale doppio, seguendo Beukers, Calabi e Kolk. Usa il teorema di cambio di variabili del Capitolo 11 (@thm:change-of-variables) nel punto 4.

1. Sia $0 < a < 1$. Sviluppa $\frac{1}{1 - xy}$ come serie geometrica e dimostra che $\iint_{[0,a]^2} \frac{dA}{1 - xy} = \sum_{n=1}^\infty \frac{a^{2n}}{n^2}$. Fai tendere $a \to 1$ per ottenere $\iint_{[0,1]^2} \frac{dA}{1 - xy} = \sum_{n \ge 1} \frac{1}{n^2}$ come integrale improprio.
2. Allo stesso modo mostra che $\iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2} = \sum_{k \ge 0} \frac{1}{(2k + 1)^2}$.
3. Dimostra che $\sum_{n \ge 1} \frac{1}{n^2} = \frac43 \sum_{k \ge 0} \frac{1}{(2k + 1)^2}$.
4. Sia $T$ il triangolo aperto $u > 0$, $v > 0$, $u + v < \pi/2$. Dimostra che $\Phi(u, v) = \big( \frac{\sin u}{\cos v}, \frac{\sin v}{\cos u} \big)$ manda $T$ in modo biunivoco sul quadrato aperto $(0, 1)^2$, e che il suo determinante jacobiano è $1 - x^2 y^2$ nel punto immagine $(x, y)$. Concludi che $\iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2}$ è l'area di $T$, che vale $\pi^2/8$.
5. Concludi che $\sum_{n \ge 1} \frac{1}{n^2} = \frac{\pi^2}{6}$.
:::

## Riflessioni

- Nell'@exr:mult-iterated-differ i due integrali iterati della stessa funzione sono diversi. Quale ipotesi del @thm:fubini-box non è soddisfatta? Rifletti su come un programma che calcola solo integrali iterati potrebbe dare una risposta sbagliata senza nessun avviso.
- L'insieme dei punti del quadrato con entrambe le coordinate razionali non ha area nel senso di questo capitolo (@pit:mult-not-jordan), ma è un insieme numerabile. Discuti se dovrebbe avere area 0, e che cosa dice l'@rem:mult-lebesgue su questo.
- La regola prodotto del punto medio richiede $k^n$ punti in dimensione $n$, mentre Monte Carlo richiede circa $\sigma^2 / \varepsilon^2$ punti per l'errore standard $\varepsilon$, in ciascuna dimensione. Rifletti sulla dimensione in cui Monte Carlo inizia a vincere.
- Spiega a un amico come cambiare l'ordine di integrazione nell'@ex:mult-order-swap. Disegna la regione, tagliala prima con rette verticali e poi con rette orizzontali, e leggi i nuovi estremi di integrazione dal disegno.
- Un piccolo progetto: scrivi un programma che copre una regione del piano con una griglia di quadratini piccoli e somma le aree dei quadrati i cui centri appartengono alla regione. Usalo per stimare l'area del disco unitario e quella della regione compresa tra $y = x^2$ e $y = 2 - x^2$, e mostra come l'errore diminuisce al diminuire dei quadrati.
