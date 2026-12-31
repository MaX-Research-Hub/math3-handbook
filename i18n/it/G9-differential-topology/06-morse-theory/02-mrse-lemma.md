---
title: La forma normale
source: content/G9-differential-topology/06-morse-theory/02-mrse-lemma.md
source_hash: "6ea6f806"
translator: agent
reviewed_by: ""
---

Le derivate seconde di una funzione su una varietà dipendono dalla carta. In un punto critico esse definiscono una forma quadratica che invece non dipende dalla carta. Se questa forma è non degenere, essa descrive la funzione nei pressi del punto a meno di un cambio di coordinate.

## L'hessiana in un punto critico

Sia $f \colon M \to \mathbb{R}$ una funzione liscia, $\dim M = n$, e sia $p$ un [[critical-point|punto critico]], quindi $df_p = 0$. Per $v, w \in T_pM$ scegli campi vettoriali $V$ e $W$ lisci nei pressi di $p$ tali che $V_p = v$ e $W_p = w$, e poni
$$ \operatorname{Hess}_p f(v, w) = V(Wf)(p) . $$ {#eq:mrse-hessian}
Si ha $V(Wf)(p) - W(Vf)(p) = df_p([V, W]_p) = 0$, quindi il valore è simmetrico in $v$ e $w$. Il valore è $v(Wf)$, quindi dipende da $V$ solo attraverso $v$. Per simmetria dipende da $W$ solo attraverso $w$. Quindi $\operatorname{Hess}_p f$ è una forma bilineare simmetrica su $T_pM$, e non è stata usata alcuna carta. In coordinate $x_1, \dots, x_n$ la sua matrice è la [[hessian-matrix|matrice hessiana]] $\bigl( \partial_i \partial_j f(p) \bigr)$. Per una curva $\gamma$ in $M$ con $\gamma(0) = p$ e $\gamma'(0) = v$ si ha
$$ (f \circ \gamma)''(0) = \operatorname{Hess}_p f(v, v) , $$ {#eq:mrse-second-derivative}
poiché il termine con $\gamma''(0)$ è moltiplicato per $df_p = 0$.

::: pitfall pit:mrse-hessian (Derivate seconde lontano dai punti critici)
In un punto con $df_p \neq 0$ la matrice $(\partial_i\partial_j f)$ non ha significato senza una carta. La funzione $x$ su $\mathbb{R}$ ha derivata seconda $0$ in $0$. Nella coordinata $y$ con $x = y + y^2$ essa vale $2$. Non chiedere quindi l'indice di un punto che non è critico.
:::

::: definition def:mrse-index (Punti critici non degeneri, indice, funzione di Morse) {lean="none: Mathlib has the Hessian of maps between vector spaces as a second derivative, and no Hessian of a function on a manifold"}
Sia $f \colon M \to \mathbb{R}$ una funzione liscia.

- Un punto critico $p$ è un **punto critico non degenere** se $\operatorname{Hess}_p f$ è una forma non degenere.
- L'**indice di un punto critico** $p$ è la massima dimensione di un sottospazio di $T_pM$ su cui $\operatorname{Hess}_p f$ è definita negativa. Lo indichiamo con $\lambda$.
- $f$ è una **funzione di Morse** se tutti i suoi punti critici sono non degeneri. Se la varietà ha bordo, richiediamo inoltre che nessun punto critico stia sul bordo.
:::

Per il teorema d'inerzia (@thm:form-sylvester) l'indice è il numero di autovalori negativi della matrice $(\partial_i\partial_j f(p))$ in qualsiasi carta. In dimensione $0$ ogni punto è un punto critico non degenere di indice $0$. Un minimo locale non degenere ha indice $0$, e un massimo locale ha indice $n$. I punti critici sul bordo non sono ammessi in questo capitolo. Una carta in un punto del bordo è solo la metà di una carta, e la forma normale che segue non descrive la funzione.

::: example ex:mrse-torus (Quattro posizioni di un anello)
Inclina l'anello dell'@eq:mrse-torus. Con l'angolo $\alpha \in [0, \pi/2]$ tra il suo asse e la verticale, l'altezza è
$$ h_\alpha(u, v) = r \sin u \cos\alpha + (R + r\cos u)\cos v \sin\alpha . $$

*Disteso,* $\alpha = 0$. Allora $h_0 = r \sin u$. Tutti i punti con $u = \pi/2$ oppure $u = 3\pi/2$ sono critici, due circonferenze intere. L'hessiana è $0$ lungo le circonferenze, quindi $h_0$ non è una funzione di Morse.

*Inclinato,* $\alpha > 0$. Da $\partial_v h_\alpha = 0$ ottieni $\cos v = \pm 1$, poiché $R + r \cos u > 0$. Allora $h_\alpha = \pm R\sin\alpha + r\sin(u \pm \alpha)$, e $\partial_u h_\alpha = 0$ dà $\sin(u \pm \alpha) = \pm 1$, con segni indipendenti. Ci sono quindi quattro punti critici. In essi $\partial_u\partial_v h_\alpha = 0$, e $\partial_v^2 h_\alpha$ ha il segno di $-\cos v$. Da qui si legge la tabella.

| Valore | $R\sin\alpha + r$ | $R\sin\alpha - r$ | $-R\sin\alpha + r$ | $-R\sin\alpha - r$ |
| --- | --- | --- | --- | --- |
| Indice | $2$ | $1$ | $1$ | $0$ |

Per $\sin\alpha < r/R$ il secondo punto è più basso del terzo. Per $\sin\alpha = r/R$ tutti e due hanno altezza $0$: un piano orizzontale è tangente all'anello in due punti. Per $\sin\alpha > r/R$, in particolare per l'anello in piedi con $\alpha = \pi/2$, il terzo punto è più basso. Quindi una funzione di Morse può avere due punti critici sullo stesso livello, e la @fig:mrse-tilt mostra che cosa fa una piccola inclinazione.
:::

## Il lemma di Morse

La formula di Taylor con il resto integrale scrive una funzione con un punto critico in $\mathbf{0}$ come forma quadratica i cui coefficienti dipendono dal punto.

::: lemma lem:mrse-hadamard (Lemma di Hadamard del secondo ordine) {lean="none: Mathlib has Taylor's formula with an integral remainder and no form with a symmetric matrix of smooth coefficients"}
Sia $U \subseteq \mathbb{R}^n$ aperto e convesso con $\mathbf{0} \in U$, e sia $f \colon U \to \mathbb{R}$ liscia con $f(\mathbf{0}) = 0$ e $df_{\mathbf{0}} = 0$. Allora esistono funzioni lisce $h_{ij} = h_{ji}$ su $U$ tali che
$$ f(\mathbf{x}) = \sum_{i, j} h_{ij}(\mathbf{x}) \, x_i x_j , \qquad h_{ij}(\mathbf{0}) = \tfrac12 \partial_i\partial_j f(\mathbf{0}) . $$
:::

::: proof
Fissa $\mathbf{x}$ e poni $g(t) = f(t\mathbf{x})$ per $t \in [0, 1]$. Allora $g(0) = g'(0) = 0$. Integrando per parti ottieni $g(1) = \int_0^1 g'(t) \, dt = \int_0^1 (1 - t) g''(t) \, dt$. Qui $g''(t) = \sum_{i,j} \partial_i\partial_j f(t\mathbf{x}) \, x_i x_j$. Quindi le funzioni $h_{ij}(\mathbf{x}) = \int_0^1 (1 - t) \, \partial_i\partial_j f(t\mathbf{x}) \, dt$ hanno le proprietà richieste. Sono lisce, poiché si può derivare sotto il segno di integrale.
:::

::: theorem thm:mrse-morse-lemma (Lemma di Morse) {lean="none: Mathlib has no Morse functions"}
Sia $p$ un punto critico non degenere di indice $\lambda$ di una funzione liscia $f$ su una varietà $n$-dimensionale $M$. Allora esiste una carta $(x_1, \dots, x_n)$ di $M$ in $p$, con $p$ nell'origine, in cui
$$ f = f(p) - x_1^2 - \dots - x_\lambda^2 + x_{\lambda+1}^2 + \dots + x_n^2 . $$ {#eq:mrse-normal-form}
:::

::: proof
Per $n = 0$ non c'è nulla da dimostrare. Prendi una carta con $p$ in $\mathbf{0}$ e una palla attorno a $\mathbf{0}$ come sua immagine, e sottrai la costante $f(p)$. Per il @lem:mrse-hadamard abbiamo $f(\mathbf{x}) = \mathbf{x}^T H(\mathbf{x}) \mathbf{x}$ con una matrice simmetrica liscia $H(\mathbf{x})$, e $H_0 = H(\mathbf{0})$ è invertibile. Cerchiamo una matrice $Q(\mathbf{x})$ con $Q^T H_0 Q = H$, cioè una radice quadrata.

Sia $B(\mathbf{x}) = H_0^{-1} H(\mathbf{x})$. È vicina alla matrice identità $I$ per $\mathbf{x}$ piccolo. Poiché $H$ e $H_0$ sono simmetriche,
$$ B^T H_0 = H H_0^{-1} H_0 = H = H_0 B . $$
Per induzione $(B^T)^k H_0 = H_0 B^k$ per ogni $k$, e quindi $q(B)^T H_0 = H_0 q(B)$ per ogni polinomio $q$, e per ogni serie di potenze convergente in $B$. Sia $Q = \sum_k \binom{1/2}{k} (B - I)^k$ la serie binomiale di $B^{1/2}$. Converge per $\lVert B - I \rVert < 1$ insieme alle sue derivate, quindi $Q(\mathbf{x})$ è liscia vicino a $\mathbf{0}$. Soddisfa $Q^2 = B$ e $Q(\mathbf{0}) = I$. Perciò
$$ Q^T H_0 Q = H_0 Q^2 = H_0 B = H . $$
Poni $\mathbf{y} = Q(\mathbf{x})\mathbf{x}$. La derivata di questa applicazione in $\mathbf{0}$ è $Q(\mathbf{0}) = I$, quindi $\mathbf{y}$ dà coordinate vicino a $p$. In esse $f = \mathbf{x}^T Q^T H_0 Q \mathbf{x} = \mathbf{y}^T H_0 \mathbf{y}$ è una forma quadratica fissa. Un cambiamento lineare di $\mathbf{y}$ la trasforma in una somma di quadrati con segni $\pm 1$, e il numero di segni meno è $\lambda$ per il @thm:form-sylvester.
:::

Questo è il *lemma di Morse*. Chiamiamo una carta di questo tipo una *carta di Morse* in $p$. La @fig:mrse-lemma ne mostra una in un caso con una formula.

::: figure fig:mrse-lemma {fig=g9-mrse-lemma width=0.95}
Curve di livello di $f(x, y) = x^2 + x^3 - y^2$ nei pressi del suo punto di sella. (a) Nelle coordinate $x$ e $y$. (b) Nelle coordinate $X = x\sqrt{1 + x}$ e $Y = y$, dove $f = X^2 - Y^2$. La griglia di (b) è disegnata anche in (a).
:::

::: example ex:mrse-coordinates (Una carta con una formula)
Per $f(x, y) = x^2 + x^3 - y^2$ la matrice del @lem:mrse-hadamard può essere $H = \operatorname{diag}(1 + x, -1)$. La dimostrazione dà $X = x\sqrt{1 + x}$ e $Y = y$. La derivata di $X$ è $(1 + \frac32 x)/\sqrt{1 + x}$, quindi $X$ è una coordinata solo per $x > -\frac23$. In $x = -\frac23$ si trova l'altro punto critico di $f$. Lì $f$ ha hessiana $\operatorname{diag}(-2, -2)$ e indice $2$. Una carta in cui $f = X^2 - Y^2$ non può contenerlo.
:::

::: corollary cor:mrse-isolated (I punti critici non degeneri sono isolati) {lean="none: Mathlib has no Morse functions"}
Un punto critico non degenere ha un intorno che non contiene altri punti critici. Una funzione di Morse su una varietà compatta ha solo un numero finito di punti critici.
:::

::: proof
In una carta di Morse $df = 2(-x_1, \dots, -x_\lambda, x_{\lambda+1}, \dots, x_n)$ si annulla solo nell'origine. L'insieme di tutti i punti critici è chiuso, quindi su una varietà compatta è compatto. Un insieme compatto i cui punti sono tutti isolati è finito.
:::

::: example ex:mrse-degenerate (Punti critici degeneri)
La funzione $x^3$ su $\mathbb{R}$ ha un punto critico degenere in $0$. Per $\varepsilon > 0$ la funzione $x^3 + \varepsilon x$ non ha punti critici, e $x^3 - \varepsilon x$ ne ha due, un massimo e un minimo. Quindi un punto degenere non ha una forma normale fissa che resista a una piccola perturbazione.

La sella di scimmia $f(x, y) = x^3 - 3xy^2$ ha hessiana $0$ nell'origine. Da essa scendono tre valli, due per le zampe e una per la coda. È la parte reale di $z^3$. Perturbala con una funzione lineare, la parte reale di $cz$ con $c \neq 0$. I punti critici di $\operatorname{Re}(z^3 + cz)$ sono gli zeri di $3z^2 + c$, due punti distinti. La matrice hessiana lì ha determinante $-|6z|^2 < 0$, quindi tutti e due sono punti di sella di indice $1$. Una perturbazione in qualsiasi direzione spezza la sella di scimmia in due selle ordinarie.
:::

::: check chk:mrse-lemma
1. Trova i punti critici di $f(x, y) = x^3 - 3x + y^2$ e i loro indici. Qual è l'indice degli stessi punti per $-f$?
2. Supponi che $f$ sia costante su una curva che passa per un punto critico $p$. Può $p$ essere non degenere? E se $f$ è critica in ogni punto della curva?
3. Nella dimostrazione del @thm:mrse-morse-lemma, perché non basta trovare una funzione liscia $Q$ con $Q^2 = B$?
:::
