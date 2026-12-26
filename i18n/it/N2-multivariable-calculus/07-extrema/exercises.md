---
title: Esercizi
source: content/N2-multivariable-calculus/07-extrema/exercises.md
source_hash: "9aaef259"
translator: agent
reviewed_by: ""
---

::: exercise exr:ext-critical-practice {level=1}
Trova i punti critici di ciascuna funzione e classifica ciascuno come minimo locale, massimo locale o punto di sella.

1. $f(x, y) = x^2 + xy + y^2 - 3y$.
2. $f(x, y) = x^3 + y^3 - 3xy$.
3. $f(x, y) = x^3 - 12x + y^2 + 4y$.
:::

::: exercise exr:ext-definiteness-practice {level=1}
Stabilisci se ciascuna matrice simmetrica è definita positiva, definita negativa, indefinita o semidefinita.

1. $\begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$
2. $\begin{bmatrix} -1 & 2 \\ 2 & -5 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 3 \\ 3 & 4 \end{bmatrix}$
4. $\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$
:::

::: exercise exr:ext-compact-practice {level=1}
1. Trova il valore massimo e il valore minimo di $f(x, y) = x^2 + y^2 - 2x$ sul disco chiuso $x^2 + y^2 \le 4$, e i punti in cui $f$ li assume.
2. Fai lo stesso per $f(x, y) = x + 2y$ sul disco unitario chiuso.
:::

::: exercise exr:ext-convex-practice {level=1}
Quali di queste funzioni su $\mathbb{R}^2$ sono convesse e quali strettamente convesse?

1. $x^2 + xy + y^2$.
2. $e^{x + y}$.
3. $x^2 - y^2$.
4. $\sqrt{x^2 + y^2}$.
:::

::: exercise exr:ext-descent-practice {level=1}
Sia $f(x, y) = x^2 + 3y^2$.

1. Esegui due passi della discesa del gradiente con passo fisso $t = 0.1$ a partire da $(1, 1)$.
2. Per quali passi fissi $t > 0$ il metodo converge a $(0, 0)$ da qualsiasi punto di partenza?
3. Quale passo fisso è il migliore nel senso dell'@eq:ext-descent-rate, e qual è allora il fattore?
:::

::: exercise exr:ext-triangle {level=2}
Sia $T$ il triangolo chiuso con vertici $(0, 0)$, $(6, 0)$ e $(0, 6)$, e sia $f(x, y) = xy(4 - x - y)$. Trova il valore massimo e il valore minimo di $f$ su $T$, e i punti in cui $f$ li assume.
:::

::: exercise exr:ext-two-by-two-from-general {level=2}
Questo esercizio deriva la @prop:two-by-two-test dal @thm:second-derivative-test-rn usando gli autovalori, al posto del completamento del quadrato della @prop:ext-two-by-two-forms.

1. Sia $H = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ con autovalori $\lambda_1$ e $\lambda_2$. Dimostra che $\lambda_1 \lambda_2 = ac - b^2$ e $\lambda_1 + \lambda_2 = a + c$.
2. Sia $D = ac - b^2 > 0$. Dimostra che $a$ e $c$ hanno lo stesso segno, e che entrambi gli autovalori hanno tale segno.
3. Deduci i punti da 1 a 3 della @prop:two-by-two-test.
:::

::: exercise exr:ext-degenerate {level=2}
Ciascuna funzione ha un punto critico nell'origine con $D = 0$. Stabilisci in ogni caso se l'origine è un minimo locale stretto, un minimo locale non stretto, o un punto di sella.

1. $x^2 y^2$.
2. $x^4 + y^4 - 4x^2$.
3. $(x + y)^2 + y^4$.
4. $x^3 + y^3$.
:::

::: exercise exr:ext-descent-quadratic {level=2}
Sia $A$ una matrice simmetrica definita positiva $n \times n$, sia $\mathbf{b} \in \mathbb{R}^n$ e sia $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x}$, con punto di minimo $\mathbf{x}^* = A^{-1}\mathbf{b}$.

1. Dimostra che la discesa del gradiente con passo fisso $t$ soddisfa $\mathbf{x}_{k+1} - \mathbf{x}^* = (I - tA)(\mathbf{x}_k - \mathbf{x}^*)$.
2. Deduci che il metodo converge da qualsiasi punto iniziale esattamente quando $0 < t < 2/\lambda_{\max}$.
3. Sia $A = \operatorname{diag}(2, 8)$. Trova l'intervallo dei passi che convergono, il passo migliore e il suo fattore. Quanti passi dividono l'errore per $10^{6}$?
:::

::: exercise exr:ext-hessian-necessary {level=2}
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $f \colon U \to \mathbb{R}$ di classe $C^2$, e supponi che $f$ abbia un minimo locale in $\mathbf{a}$.

1. Dimostra che $\nabla f(\mathbf{a}) = \mathbf{0}$ e che $H_f(\mathbf{a})$ è semidefinita positiva. Usa $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$.
2. Mostra con $x^2 + y^3$ che il viceversa non vale: un punto critico con matrice hessiana semidefinita positiva non è sempre un minimo locale.
:::

::: exercise exr:ext-distance-lines {level=2}
Sia $L_1$ la retta dei punti $t(1, 1, 0)$ e $L_2$ la retta dei punti $(1, 0, 0) + s(0, 1, 1)$ in $\mathbb{R}^3$, con $s, t \in \mathbb{R}$.

1. Trova la distanza minima tra un punto di $L_1$ e un punto di $L_2$, minimizzando il quadrato della distanza come funzione di $(s, t)$.
2. Dimostra che il segmento tra i due punti più vicini è ortogonale a entrambe le rette.
3. Spiega perché il punto critico è un minimo globale, senza usare il criterio della derivata seconda.
:::

::: exercise exr:ext-second-test-full {level=3}
Questo esercizio dimostra di nuovo i punti 1 e 3 del @thm:second-derivative-test-rn, con la forma di Lagrange del resto (@eq:hder-taylor-lagrange) al posto della forma di Peano. Siano $f$, $\mathbf{a}$ e $H = H_f(\mathbf{a})$ come nel teorema. Per una matrice $B$ poni $\lVert B \rVert_F = \big(\sum_{i,j} b_{ij}^2\big)^{1/2}$.

1. Dimostra che $|\mathbf{h}^{\mathsf T} B \mathbf{h}| \le \lVert B \rVert_F \lVert \mathbf{h} \rVert^2$ per ogni matrice $B$ di tipo $n \times n$. Usa la @prop:operator-norm-bound e la disuguaglianza di Cauchy-Schwarz.
2. Sia $H$ definita positiva, con $m$ come nel @lem:ext-definite-bound. Dimostra che esiste un $\delta > 0$ tale che $\mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h} \ge \tfrac{m}{2} \lVert \mathbf{h} \rVert^2$ per ogni $\mathbf{h}$ e ogni $\mathbf{c} \in B(\mathbf{a}, \delta)$.
3. Deduci che $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) \ge \tfrac{m}{4} \lVert \mathbf{h} \rVert^2$ per $\lVert \mathbf{h} \rVert < \delta$.
4. Sia $H$ indefinita, con $\mathbf{u}^{\mathsf T} H \mathbf{u} > 0$. Mostra nello stesso modo, senza il criterio di N1, che $f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$ per ogni $t \ne 0$ sufficientemente piccolo.
5. Che cosa dice il punto 2 sulla matrice hessiana sull'intera palla $B(\mathbf{a}, \delta)$? Concludi che $f$ è strettamente convessa su questa palla.
:::

::: exercise exr:ext-least-squares-line {level=3}
Siano dati i quattro punti $(t_i, y_i)$: $(0, 1)$, $(1, 2)$, $(2, 2)$ e $(3, 4)$.

1. Sia $E(c, d) = \sum_{i=1}^{4} (c + dt_i - y_i)^2$. Scrivi le equazioni $\partial E/\partial c = 0$ e $\partial E/\partial d = 0$, e mostra che sono le equazioni normali $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{y}$ di A1 per la matrice $A$ con righe $(1, t_i)$.
2. Risolvile e trova il valore minimo di $E$.
3. Mostra con la @prop:two-by-two-test che il punto critico è un minimo locale stretto, e spiega perché è il minimo globale.
4. Verifica il risultato con le formule di A1 per la retta di regressione (@prop:regression-line).
:::

::: exercise exr:ext-one-critical-point {level=3}
Sia $f(x, y) = x^2 + y^2(1 + x)^3$ su $\mathbb{R}^2$.

1. Dimostra che l'origine è l'unico punto critico di $f$, e che è un minimo locale stretto.
2. Dimostra che l'origine non è un minimo globale.
3. Sia $g \colon \mathbb{R} \to \mathbb{R}$ derivabile, con un unico punto critico $c$, in cui $g$ ha un minimo locale stretto. Dimostra che $g(x) > g(c)$ per ogni $x \ne c$. Quindi la situazione dei punti 1 e 2 non può verificarsi in una variabile.
:::

::: exercise exr:ext-strongly-convex {level=3}
Sia $f \colon \mathbb{R}^n \to \mathbb{R}$ di classe $C^2$, e sia $m > 0$ tale che $\mathbf{h}^{\mathsf T} H_f(\mathbf{x}) \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2$ per ogni $\mathbf{x}$ e $\mathbf{h}$.

1. Dimostra che $f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) + \tfrac{m}{2} \lVert \mathbf{y} - \mathbf{x} \rVert^2$ per ogni $\mathbf{x}$ e $\mathbf{y}$.
2. Dimostra che $f$ è coerciva e che ha un unico punto di minimo $\mathbf{x}^*$.
3. Dimostra che $\lVert \mathbf{x} - \mathbf{x}^* \rVert \le \lVert \nabla f(\mathbf{x}) \rVert / m$ per ogni $\mathbf{x}$. Quindi un gradiente piccolo significa che $\mathbf{x}$ è vicino al punto di minimo.
4. La funzione $x^4 + y^4$ è strettamente convessa. Mostra che non esiste un tale $m$, e che la disuguaglianza del punto 3 per essa non vale vicino all'origine.
:::

::: exercise exr:ext-mountain-pass {level=4 source=courant1950}
Sia $f \colon \mathbb{R}^n \to \mathbb{R}$ di classe $C^1$ e coerciva, con minimi locali stretti in due punti $\mathbf{p} \ne \mathbf{q}$. Pensa a $f$ come all'altezza del terreno. Per andare da una valle all'altra devi attraversare una cresta, e il punto più basso in cui si attraversa è un valico di montagna. Questo esercizio mostra che $f$ ha un terzo punto critico, all'altezza del valico. Sia $\Gamma$ l'insieme dei cammini continui $\boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}^n$ con $\boldsymbol{\gamma}(0) = \mathbf{p}$ e $\boldsymbol{\gamma}(1) = \mathbf{q}$, e poni
$$ c = \inf_{\boldsymbol{\gamma} \in \Gamma} \ \max_{0 \le s \le 1} f\big(\boldsymbol{\gamma}(s)\big) . $$

1. Scegli $r > 0$ con $r < \lVert \mathbf{q} - \mathbf{p} \rVert$ e $f(\mathbf{x}) > f(\mathbf{p})$ per $0 < \lVert \mathbf{x} - \mathbf{p} \rVert \le r$. Dimostra che ogni cammino in $\Gamma$ incontra la sfera $\lVert \mathbf{x} - \mathbf{p} \rVert = r$. Deduci che $c > \max\big(f(\mathbf{p}), f(\mathbf{q})\big)$.
2. Dimostra che l'insieme $K = \{\mathbf{x} : f(\mathbf{x}) \le c + 1\}$ è compatto, e che ogni cammino con $\max f \circ \boldsymbol{\gamma} \le c + 1$ è contenuto in $K$.
3. Supponi che $f$ non abbia punti critici con valore $c$. Dimostra che esistono $\varepsilon > 0$ e $\alpha > 0$ tali che $\lVert \nabla f(\mathbf{x}) \rVert \ge \alpha$ ogni volta che $|f(\mathbf{x}) - c| \le \varepsilon$. Usa il @thm:bolzano-weierstrass-rn.
4. Sotto la stessa ipotesi, deforma un cammino con $\max f \circ \boldsymbol{\gamma} < c + \eta$ tramite l'applicazione $\mathbf{x} \mapsto \mathbf{x} - \tau \rho(\mathbf{x}) \nabla f(\mathbf{x})$. Qui $\rho$ è continua a valori in $[0, 1]$, uguale a 1 dove $f \ge c - \varepsilon/2$ e a 0 dove $f \le c - \varepsilon$, e $\tau, \eta > 0$ sono piccoli. Dimostra che il nuovo cammino appartiene a $\Gamma$ e ha $\max f < c$. Ciò contraddice la definizione di $c$, quindi $f$ ha un punto critico con valore $c$, diverso da $\mathbf{p}$ e $\mathbf{q}$.
5. Trova i tre punti critici di $f(x, y) = (x^2 - 1)^2 + y^2$, il valore $c$ e la natura del terzo punto.
:::

## Riflessioni

- La regola di Fermat in $\mathbb{R}^n$ deriva dalla regola di Fermat in una variabile lungo ciascun asse. Il criterio della derivata seconda richiede tutte le direzioni insieme. Dove esattamente nella dimostrazione si usano più direzioni contemporaneamente?
- L'esempio di Peano ha un minimo stretto su ogni retta per l'origine, ma non ha un minimo. Che cosa insegna sulla verifica di un enunciato in più variabili retta per retta?
- Su un insieme compatto puoi trovare gli estremi confrontando i valori, senza il criterio della derivata seconda. Quando è comunque utile classificare i punti critici?
- La discesa del gradiente usa solo il gradiente. Perché è lento in una valle stretta, e quale informazione aggiuntiva lo aiuterebbe ad andare direttamente verso il fondo?
