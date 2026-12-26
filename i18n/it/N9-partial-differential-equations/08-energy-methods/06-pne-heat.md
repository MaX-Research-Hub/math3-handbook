---
title: Il calore perde energia
source: content/N9-partial-differential-equations/08-energy-methods/06-pne-heat.md
source_hash: "a0541f1b"
translator: agent
reviewed_by: ""
---

Per il calore usiamo $\frac12 \int u^2 \, dx$. Non è il contenuto di calore, che è $\int u \, dx$. Con la disuguaglianza di Poincaré dà un tasso di decadimento.

::: proposition prop:pne-heat-decay (Decadimento e regolarizzazione) {lean="none: needs the energy identity for the heat equation on a bounded domain with the Poincare inequality, which Mathlib does not have"}
Sia $U$ un insieme limitato con bordo regolare e sia $\lambda_1$ il suo primo autovalore di Dirichlet. Sia $u$ continua su $\bar U \times [0, T]$ e di classe $C^2$ su $\bar U \times (0, T]$, con $u_t = \Delta u$ in $U \times (0, T]$, $u = 0$ su $\partial U \times [0, T]$ e $u = g$ per $t = 0$. Allora per $0 < t \le T$
$$ \lVert u(\cdot, t) \rVert \le e^{-\lambda_1 t} \lVert g \rVert , \qquad \int_U |\nabla u(x, t)|^2 \, dx \le \frac{\lVert g \rVert^2}{2t} . $$ {#eq:pne-heat-bounds}
:::

Quindi $\lVert u \rVert^2$ decresce almeno con tasso $2\lambda_1$. In particolare $g = 0$ dà $u = 0$: due soluzioni di questa classe con la stessa sorgente, gli stessi valori al bordo e lo stesso dato iniziale sono uguali. Il principio del massimo dimostra questo per classi più ampie di funzioni (@cor:pht-uniqueness-bounded), ma non dice niente sui tassi di decadimento né sui gradienti. La dimostrazione è l'oggetto dell'@exr:pne-heat-decay. Ecco l'idea. Sia $y(t) = \lVert u(\cdot, t) \rVert^2$ e $D(t) = D(u(\cdot, t))$. Per l'@eq:pne-heat-energy e la disuguaglianza di Poincaré nella forma ottimale $D(v) \ge \lambda_1 \lVert v \rVert^2$ (@thm:psv-eigenfunctions), $y' = -2D \le -2\lambda_1 y$ per $t > 0$. Per $t = 0$ la derivata potrebbe non esistere, perché $g$ potrebbe essere solo continua. Quindi si lavora su $[\varepsilon, t]$ e si fa tendere $\varepsilon \to 0$: basta che $y$ sia continua. Per la seconda maggiorazione l'@eq:pne-by-ut mostra che $D$ non cresce, e
$$ y(\varepsilon) - y(t) = 2 \int_\varepsilon^t D(s) \, ds \ge 2 (t - \varepsilon) D(t) . $$ {#eq:pne-heat-balance}

Il secondo membro della seconda maggiorazione non contiene derivate di $g$. Un dato iniziale qualsiasi con energia $\lVert g \rVert^2$ ha un gradiente in $L^2(U)$ a ogni istante successivo, e la maggiorazione dice quanto può essere grande. Con la serie di autofunzioni la @prop:psv-heat-general dà la costante migliore $\frac{1}{2et}$. La dimostrazione per energia perde il fattore $e$, ma non richiede autofunzioni.

::: example ex:pne-rod (La barra di lunghezza uno)
Per $U = (0, 1)$ vale $\lambda_1 = \pi^2$, quindi $\lVert u \rVert^2$ decresce con tasso $2\pi^2 = 19.74$. Prendi $g(x) = 4x(1 - x)$ come nell'@ex:psv-ice. Allora $\lVert g \rVert^2 = 16 \int_0^1 x^2 (1 - x)^2 \, dx = \frac{8}{15}$. Per $t = 0.1$ le stime sono $\lVert u \rVert^2 \le \frac{8}{15} e^{-0.2\pi^2} = 0.0741$ e $\int_0^1 u_x^2 \, dx \le \frac{8}{15} \cdot 5 = 2.67$. Nella serie conta solo il primo termine: $\lVert u \rVert^2 = \frac12 \big( \frac{32}{\pi^3} \big)^2 e^{-0.2\pi^2} = 0.0740$, e $\int_0^1 u_x^2 \, dx = \pi^2 \cdot 0.0740 = 0.730$. La prima stima è quasi ottimale, poiché $g$ è quasi un multiplo di $\sin \pi x$. La seconda è prudente di un fattore $3.7$.
:::

Con pareti isolate, $\partial_\nu u = 0$, la media di $u$ è costante. Quindi l'energia tende a $0$ solo se questa media è $0$ (@exr:pne-insulated).

::: check chk:pne-heat
1. Un cubo di lato $a$ ha la superficie a $0$. Qual è il tasso di $\lVert u \rVert^2$? Come cambia se raddoppi $a$?
2. Sia $u_t = \Delta u + 3u$ su $U$ con $u = 0$ su $\partial U$. Per quali $\lambda_1$ il metodo dell'energia dimostra che $u \to 0$ in $L^2(U)$?
3. Nell'@eq:pne-heat-balance, dove si usa che $D$ non cresce?
:::
