---
title: Esercizi
source: content/N10-dynamical-systems/03-stable-manifolds/exercises.md
source_hash: "d0b0493e"
translator: agent
reviewed_by: ""
---

::: exercise exr:stm-linear-sets {level=1}
Trova gli insiemi stabile e instabile del punto fisso $0$ per le applicazioni lineari del piano con matrici
$$ \begin{pmatrix} 3 & 0 \\ 0 & \frac13 \end{pmatrix}, \qquad \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad \begin{pmatrix} \frac12 & 0 \\ 0 & \frac13 \end{pmatrix} . $$
:::

::: exercise exr:stm-conjugate-sets {level=1}
1. Sia $h$ un omeomorfismo tale che $h \circ f = g \circ h$ e $f(p) = p$. Dimostra che $h$ manda $W^s(p)$ per $f$ su $W^s(h(p))$ per $g$, e $W^u(p)$ su $W^u(h(p))$.
2. Sia $f(x, y) = (2x, \, \frac12 y + x^2)$. Trova un numero $c$ tale che $h(x, y) = (x, \, y - c x^2)$ soddisfi $h \circ f = A \circ h$ con $A = \operatorname{diag}(2, \frac12)$.
3. Deduci gli insiemi stabile e instabile di $0$ per $f$.
:::

::: exercise exr:stm-henon-tangents {level=1}
Per l'applicazione di Hénon $H(x, y) = (1 - 1.4 x^2 + y, \, 0.3 x)$ e il suo punto fisso $p_+$, trova gli autovettori di $DH(p_+)$ e scrivi le equazioni delle rette tangenti a $W^s(p_+)$ e $W^u(p_+)$ in $p_+$. Quale delle due rette è più ripida?
:::

::: exercise exr:stm-flow-sets {level=1}
Per il sistema $x' = -x$, $y' = y + x^2$, trova un numero $c$ tale che la curva $y = c x^2$ sia invariante. Dimostra che è la varietà stabile di $0$ e che la varietà instabile è l'asse $y$.
:::

::: exercise exr:stm-cone-check {level=1}
Per $\gamma > 0$ sia $C^u_\gamma = \{ (v_u, v_s) : |v_s| \le \gamma |v_u| \}$.

1. Dimostra che $A = \operatorname{diag}(3, \frac12)$ manda $C^u_1$ in $C^u_{1/6}$, e che dilata ogni vettore di $C^u_1$ di un fattore almeno $\frac{3}{\sqrt2}$ nella norma euclidea.
2. Trova il più piccolo $\gamma'$ tale che la matrice con righe $(3, 0.1)$ e $(0.1, \frac12)$ mandi $C^u_1$ in $C^u_{\gamma'}$, per la norma $\max(|v_u|, |v_s|)$.
:::

::: exercise exr:stm-invariance-maps {level=2}
1. Per $f(x, y) = (2x, \, \frac12 y + x^3)$, scrivi l'equazione di invarianza per una varietà instabile della forma $y = \sigma(x)$, trova una soluzione $\sigma(x) = c x^3$ e verifica che è l'insieme instabile completo.
2. Per $f(x, y) = (2x + y^2, \, \frac12 y)$, dimostra che l'asse $x$ è invariante e trova la varietà stabile nella forma $x = \tau(y)$.
:::

::: exercise exr:stm-linear-graph-transform {level=2}
Sia $A$ la matrice con righe $(2, 0)$ e $(1, \frac12)$.

1. Dimostra che $A$ manda la retta $y = s x$ sulla retta $y = s' x$ con $s' = \frac12 + \frac14 s$.
2. Trova il limite delle pendenze $s_k$ di $A^k$ applicata all'asse $x$, e la velocità di convergenza. Quale autovettore di $A$ hai trovato, e come è legato il tasso agli autovalori?
:::

::: exercise exr:stm-perron-flow {level=2}
Per il sistema dell'@exr:stm-flow-sets, scrivi l'@eq:stm-perron-flow per una soluzione $(x(t), y(t))$ che parte da $(\xi, y_0)$ e resta limitata per $t \ge 0$. Risolvila e ricava la varietà stabile.
:::

::: exercise exr:stm-twisted {level=2}
Sia $J$ la rotazione di $\frac\pi2$, $R(\phi)$ la rotazione di $\phi$ e $S(\theta)$ la riflessione con righe $(\cos\theta, \sin\theta)$ e $(\sin\theta, -\cos\theta)$.

1. Dimostra che $R(-\phi) \, S(\theta) \, R(\phi) = S(\theta - 2\phi)$ e che $R(\phi)$ commuta con $J$.
2. Dimostra che le coordinate $(\tilde u, \tilde z) = R(-\theta/2)(u, z)$ trasformano l'@eq:stm-twisted in $\tilde u' = -0.2 \tilde u$, $\tilde z' = 0.1 \tilde z$.
3. Sostituisci $\frac12 J$ con $J$ e $S(\theta)$ con $S(2\theta)$ nell'@eq:stm-twisted. Dimostra che i moltiplicatori del ciclo sono allora positivi e che le sue varietà sono annuli.
:::

::: exercise exr:stm-nonhyperbolic {level=2}
Per il sistema $x' = x^2$, $y' = -y$, trova l'insieme stabile dell'equilibrio $0$ e dimostra che non è una varietà. Quale ipotesi del @thm:stm-stable-manifold-flows non è soddisfatta?
:::

::: exercise exr:stm-pendulum-heteroclinic {level=2}
Il pendolo $\theta'' + \sin\theta = 0$ ha punti di sella in $(\pm\pi, 0)$ nel piano $(\theta, \theta')$.

1. Dimostra che $\theta(t) = 4 \arctan e^t - \pi$ è una soluzione, che $\theta'(t) = 2 \operatorname{sech} t$, e che la soluzione tende a $-\pi$ per $t \to -\infty$ e a $\pi$ per $t \to \infty$.
2. Deduci che $(0, 2)$ è un punto eteroclinico del pendolo nel piano, e un punto omoclinico del pendolo sul cilindro, dove $\theta$ è preso modulo $2\pi$.
:::

::: exercise exr:stm-center-family {level=2}
Sia $x' = a x^3 + x y$, $y' = -y + x^2$, con un parametro reale $a$.

1. Trova la varietà centrale $y = h(x)$ fino ai termini di grado $4$, e l'equazione ridotta fino ai termini di grado $5$.
2. Per quali valori di $a$ l'origine è asintoticamente stabile, e per quali è instabile?
3. Per $a = -1$, dimostra che la parabola $y = x^2$ è formata da equilibri. L'origine è stabile?
:::

::: exercise exr:stm-pendulum-melnikov {level=3}
Considera il pendolo forzato $\theta'' + \sin\theta = \varepsilon (\gamma \cos t - \delta \theta')$ con $\gamma, \delta \ge 0$, una perturbazione del sistema hamiltoniano con $H(\theta, y) = \frac12 y^2 - \cos\theta$.

1. Usa la soluzione dell'@exr:stm-pendulum-heteroclinic e il @thm:stm-melnikov per mostrare che $M(t_0) = -8\delta + 2\pi\gamma \operatorname{sech}\frac\pi2 \cos t_0$. Puoi usare $\int_{\mathbb{R}} \operatorname{sech} t \cos t \, dt = \pi \operatorname{sech}\frac\pi2$.
2. Deduci che per $\delta = 0$ e ogni $\gamma > 0$ le varietà si intersecano trasversalmente per $\varepsilon > 0$ abbastanza piccolo.
3. Trova la soglia di $\gamma/\delta$ sopra la quale $M$ ha zeri semplici.
:::

::: exercise exr:stm-duffing-frequency {level=3}
Nell'@ex:stm-duffing la soglia (@eq:stm-duffing-threshold) dipende dalla frequenza $\omega$ della forza.

1. Dimostra che la soglia tende a $\infty$ per $\omega \to 0$ e per $\omega \to \infty$, e spiega perché una forza lenta e una forza veloce hanno tutte e due un effetto scarso.
2. Dimostra che la soglia è minima dove $x \tanh x = 1$ per $x = \pi\omega/2$, e calcola questo $\omega$ e la soglia minima.
:::

::: exercise exr:stm-compute-henon {level=2 compute=true}
Per l'applicazione di Hénon con $a = 1.4$ e $b = 0.3$, usa l'@alg:stm-unstable, con il pacchetto `manifold` o un tuo programma, per calcolare i due rami di $W^u(p_+)$, con $s_0 = \pm 10^{-4}$, $h = 0.002$ e $10$ pezzi.

1. Riporta il numero di punti e la lunghezza di ogni ramo. Di quale fattore cresce la lunghezza da un pezzo al successivo, e perché?
2. Itera l'orbita di $(0, 0)$ $1000$ volte, e poi prendi i $2000$ punti successivi. Quanto dista ciascuno di questi dalla curva calcolata?
3. Che cosa succede se esegui l'algoritmo con $f$ al posto di $f \circ f$?
:::

::: exercise exr:stm-lean {level=2 lean=true}
Definisci l'applicazione dell'@eq:stm-parabola-map in Lean su `ℝ × ℝ`. Dimostra che $w(x, y) = y - x^2$ soddisfa $w \circ f = 2w$ con `ring`, deduci che la parabola $y = x^2$ è invariante, e dimostra $w(f^k(p)) = 2^k w(p)$ per le iterate `f^[k]` per induzione su $k$.
:::

::: exercise exr:stm-hadamard {level=4 source=hadamard1901}
La nota di Hadamard [@hadamard1901] costruisce le curve invarianti di una sella di un'applicazione del piano.

1. Esponi le ipotesi che Hadamard pone sull'applicazione e confrontale con quelle del @thm:stm-unstable-manifold.
2. Individua il passaggio in cui itera una curva e spiega in che senso è la trasformazione del grafico della @def:stm-graph-transform.
3. Hadamard tratta anche superfici in dimensioni superiori. Che cosa dice di questo caso, e quale parte di questo capitolo lo dimostra?
:::

::: exercise exr:stm-perron-paper {level=4 source=perron1929}
L'articolo di Perron [@perron1929] studia le soluzioni di $x' = Bx + g(t, x)$ che tendono a $0$.

1. Esponi il suo teorema principale su queste soluzioni: le ipotesi su $B$ e su $g$, e la dimensione della famiglia di soluzioni che tendono a $0$.
2. Trova l'equazione integrale che risolve e confrontala con l'@eq:stm-perron-flow.
3. In Perron $g$ può dipendere da $t$. Quale passaggio della dimostrazione del @thm:stm-stable-manifold-flows funziona ancora quando $g$ dipende da $t$, e in che cosa cambia la conclusione?
:::
