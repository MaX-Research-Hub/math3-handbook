---
title: Esercizi
source: content/N3-real-analysis/08-contractions/exercises.md
source_hash: "09c49c61"
translator: agent
reviewed_by: ""
---

::: exercise exr:cmap-constants {level=1}
Decidi quali applicazioni sono contrazioni. Per ogni contrazione, indica una costante di contrazione e il punto fisso.

1. L'applicazione $f(x) = \tfrac12 \sin x + 1$ su $\mathbb{R}$.
2. L'applicazione $f(x) = 1/(1 + x)$ su $[0, \infty)$, e la stessa applicazione su $[\tfrac12, 1]$.
3. L'applicazione $f(x, y) = (y/2, \, x/3 + 1)$ su $\mathbb{R}^2$ con la norma del massimo.
4. L'applicazione $f(x) = \sqrt{x}$ su $[1, \infty)$, e la stessa applicazione su $[0, 1]$.
:::

::: exercise exr:cmap-cosine {level=1}
Sia $x_0 = 0$ e $x_{n+1} = \cos x_n$, come nella @fig:cmap-opening.

1. Calcola $x_1, \dots, x_5$ con quattro cifre decimali.
2. Usa l'@eq:cmap-apriori con $L = \sin 1$ per trovare un $n$ tale che $|x_n - p| \le 10^{-6}$.
3. Usa la stima a posteriori della @prop:cmap-a-posteriori per fermare l'iterazione. Confronta i due numeri di passi.
:::

::: exercise exr:cmap-neumann-matrix {level=1}
Sia $T$ la matrice con righe $(a, b)$ e $(0, a)$, dove $|a| < 1$.

1. Dimostra per induzione che $T^k$ ha righe $(a^k, \, k a^{k-1} b)$ e $(0, a^k)$.
2. Somma la serie di Neumann, e verifica che la somma è l'inversa di $I - T$.
3. Sia $a = \tfrac12$ e $b = 4$. Dimostra che $\lVert T \rVert > 1$ per la norma del massimo su $\mathbb{R}^2$, mentre $\sum_k \lVert T^k \rVert < \infty$. Quale ipotesi della @prop:cmap-neumann vale qui?
:::

::: exercise exr:cmap-jacobi-practice {level=1}
Considera il sistema $4x + y + z = 6$, $x + 5y + 2z = 8$, $x + 2y + 6z = 9$, con soluzione $(1, 1, 1)$.

1. Trova la costante $L$ dell'iterazione di Jacobi per la norma del massimo.
2. Esegui tre passi dell'iterazione di Jacobi partendo da $0$. Confronta la stima a priori, la stima a posteriori e l'errore effettivo.
3. Esegui tre passi del metodo di Gauss-Seidel partendo da $0$, dove ogni nuova coordinata viene usata immediatamente nelle equazioni successive.
4. Sia $A$ a dominanza diagonale stretta per righe, con costante di Jacobi $L$. Dimostra che un passo del metodo di Gauss-Seidel è una contrazione con costante $L$ per la norma del massimo.
:::

::: exercise exr:cmap-a-posteriori {level=2}
Sia $f$ una contrazione di uno spazio metrico completo con costante $L$, punto fisso $p$ e iterate $x_n$.

1. Dimostra che $d(x_n, p) \ge d(x_n, x_{n+1})/(1 + L)$.
2. Dimostra che la stima a posteriori $L \, d(x_{n-1}, x_n)/(1 - L)$ non supera mai la stima a priori dell'@eq:cmap-apriori.
3. Per $f(x) = Lx$ su $\mathbb{R}$ con $0 < L < 1$ e $x_0 = 1$, trova $d(x_n, p)$ e le due stime. Quali stime sono esatte?
:::

::: exercise exr:cmap-volterra-sine {level=2}
Considera l'equazione di Volterra $f(t) = t - \int_0^t (t - s) f(s) \, ds$ su $[0, b]$.

1. Trova le iterate $f_1$, $f_2$ e $f_3$ partendo da $f_0 = 0$.
2. Indovina la soluzione dalle iterate, e verificala.
3. Dimostra che l'equazione è equivalente a $f'' = -f$ con $f(0) = 0$ e $f'(0) = 1$, per $f \in C^2[0, b]$.
:::

::: exercise exr:cmap-segment-square {level=2}
Sia $S$ il segmento da $(0, 0)$ a $(1, 0)$, sia $Q = [0, 1]^2$ il quadrato unitario, e sia $V$ l'insieme dei quattro vertici di $Q$. Usa la distanza euclidea.

1. Trova $d_H(S, Q)$, $d_H(S, V)$ e $d_H(V, Q)$.
2. Trova la distanza di Hausdorff da $Q$ al suo bordo.
3. Dimostra che $d_H(A, B)$ è il più piccolo $\varepsilon \ge 0$ tale che $A \subseteq B_\varepsilon$ e $B \subseteq A_\varepsilon$.
:::

::: exercise exr:cmap-no-fixed-point {level=2}
Sia $f(x) = x + 1/x$ su $X = [1, \infty)$.

1. Dimostra che $f$ manda $X$ in sé, e che $|f(x) - f(y)| < |x - y|$ per ogni $x \ne y$ in $X$.
2. Dimostra che $f$ non ha punto fisso. Quale ipotesi del @thm:cmap-banach non vale, e quale ipotesi della @prop:cmap-edelstein?
3. Dimostra che $x_n^2 \ge 2n$ per le iterate da $x_0 = 1$, e quindi che $x_n \to \infty$.
:::

::: exercise exr:cmap-grid-constant {level=2}
Questo esercizio dimostra la costante $q$ dell'@alg:cmap-picard. Sia $K = 2L$, sia $t_i = a + ih$, e sia $\lVert v \rVert_K = \max_i e^{-K(t_i - a)} |v_i|$ per vettori $v = (v_0, \dots, v_m)$ di punti di $\mathbb{R}^n$.

1. Dimostra che la regola dei trapezi per $e^{Ks}$ su una cella $[t_{j-1}, t_j]$ supera l'integrale di un fattore $\tfrac12 Kh \coth(\tfrac12 Kh) = Lh \coth(Lh)$.
2. Il passo 5 mandi $y$ in $z$ e $y'$ in $z'$. Dimostra che $\lVert z - z' \rVert_K \le q \lVert y - y' \rVert_K$ con $q = \tfrac12 Lh \coth(Lh)$.
3. Dimostra che $q \to \tfrac12$ per $h \to 0$, e che $q < 0.55$ per $Lh \le \tfrac12$.
:::

::: exercise exr:cmap-ode-dependence {level=2}
Sia $P$ uno spazio metrico compatto, e sia $f \colon [a, b] \times \mathbb{R}^n \times P \to \mathbb{R}^n$ continua. Sia $|f(t, y, \mu) - f(t, z, \mu)| \le L |y - z|$ per ogni $t$, $y$, $z$ e $\mu$. Sia $y_\mu$ la soluzione di $y' = f(t, y, \mu)$, $y(a) = y_0$.

1. Per un fissato $y \in C([a, b], \mathbb{R}^n)$, dimostra che $\mu \mapsto \Phi_\mu y$ è continua per la norma del massimo, dove $\Phi_\mu$ è l'operatore di Picard di $f(\cdot, \cdot, \mu)$.
2. Usa la @prop:cmap-parameter per dimostrare che $\mu \mapsto y_\mu$ è continua da $P$ a $C([a, b], \mathbb{R}^n)$.
3. Per $y' = \mu y$, $y(0) = 1$ su $[0, 1]$ con $P = [0, 1]$, dimostra che il @thm:cmap-dependence non si applica così com'è. Stima direttamente $|y_\mu(t) - y_\nu(t)|$.
:::

::: exercise exr:cmap-ifs-compute {level=2 compute=true}
1. Scrivi dei programmi per l'@alg:cmap-chaos-game e per l'@alg:cmap-set-iteration, e disegna il triangolo di Sierpiński e la felce con entrambi.
2. Esegui l'iterazione di insiemi per il triangolo di Sierpiński con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$ su griglie di $2^k \times 2^k$ pixel. Conta i pixel del risultato, prima partendo dalla griglia intera e poi partendo da un solo pixel.
3. Per la felce su una griglia di $98 \times 200$ pixel, segna i punti del gioco del caos e poi esegui da questi l'iterazione di insiemi. Confronta i numeri di pixel.
:::

::: exercise exr:cmap-lean {level=2 lean=true}
Enuncia questi fatti in Lean 4 con Mathlib. Mathlib scrive `ContractingWith K f` per una contrazione $f$ con costante $K$, dove $K$ ha tipo `NNReal`.

1. Una contrazione di uno spazio metrico completo non vuoto ha un punto fisso, `ContractingWith.fixedPoint f hf`, ed è l'unico punto fisso.
2. La stima a priori dell'@eq:cmap-apriori.
3. Per un'applicazione $g$ di $[0, 1]$ in sé con valori $\cos x$, prendi come ipotesi `ContractingWith K g`, e deduci che $\cos p = p$ per esattamente un $p \in [0, 1]$.
4. In un anello normato completo, $(1 - x) \sum_k x^k = 1$ quando $\lVert x \rVert < 1$.
:::

::: lean exr:cmap-lean
:::

::: exercise exr:cmap-power-contraction {level=3}
Sia $X$ uno spazio metrico completo non vuoto, e sia $f \colon X \to X$ un'applicazione tale che $f^m$ sia una contrazione per qualche $m \ge 1$.

1. Dimostra che $f$ ha esattamente un punto fisso $p$. Suggerimento: dimostra che $f$ manda il punto fisso di $f^m$ in un punto fisso di $f^m$.
2. Dimostra che $f^n(x_0) \to p$ per ogni $x_0 \in X$.
3. Per l'operatore di Picard del @thm:cmap-picard-lindelof, dimostra che $\lVert \Phi^m y - \Phi^m z \rVert_\infty \le \dfrac{(L(b - a))^m}{m!} \lVert y - z \rVert_\infty$. Deduci il teorema con la norma del massimo al posto della norma pesata.
:::

::: exercise exr:cmap-attractor-points {level=3}
Sia $F$ l'attrattore di un sistema di funzioni iterate $f_1, \dots, f_m$ con costante $L$. Per ogni parola $w = i_1 \cdots i_k$ sia $f_w = f_{i_1} \circ \cdots \circ f_{i_k}$, e sia $p_w$ il punto fisso di $f_w$.

1. Dimostra che $f_w$ è una contrazione con costante $L^k$, e che $p_w \in F$.
2. Dimostra che $F$ è l'unione degli insiemi $f_w(F)$ al variare di $w$ tra le parole di lunghezza $k$, e che ciascuno ha diametro al più $L^k \operatorname{diam} F$.
3. Deduci che $F$ è la chiusura dell'insieme dei punti $p_w$.
4. Trova i punti $p_w$ per il sistema $x/2$, $x/2 + \tfrac12$ su $\mathbb{R}$.
:::

::: exercise exr:cmap-cantor-ifs {level=3}
Siano $f_1(x) = x/3$ e $f_2(x) = x/3 + \tfrac23$ su $\mathbb{R}$, e sia $C$ l'insieme di Cantor con stadi $C_n$.

1. Usa le cifre ternarie della @prop:cpt-cantor-digits per dimostrare che $f_1(C) \cup f_2(C) = C$. Deduci che $C$ è l'attrattore del sistema.
2. Dimostra che $H^n([0, 1]) = C_n$, e confronta il @thm:cmap-hutchinson con l'@ex:cmap-hausdorff-cantor.
3. Descrivi l'attrattore del sistema $x/4$, $x/4 + \tfrac34$ tramite le cifre in base $4$ dei suoi punti, e confrontalo con l'insieme $D$ dell'@exr:cpt-box-dimension.
:::

::: exercise exr:cmap-edelstein-iterates {level=3}
Siano $X$, $f$ e $p$ come nella @prop:cmap-edelstein, e sia $x_n = f^n(x_0)$.

1. Dimostra che la successione $d(x_n, p)$ decresce, e sia $r$ il suo limite.
2. Sia $x_{n_k}$ una sottosuccessione che converge a $q$. Dimostra che $d(q, p) = r$ e $d(f(q), p) = r$.
3. Deduci che $r = 0$, e quindi che $x_n \to p$.
4. Per $f = \sin$ su $[0, 1]$, dimostra che nessun numero $L < 1$ è una costante di contrazione di $f$ su $[0, 1]$.
:::

::: exercise exr:cmap-bielecki {level=4 source=bielecki1956}
Sia $k$ continua su $\Delta \times \mathbb{R}$, dove $\Delta = \{ (t, s) : a \le s \le t \le b \}$, con $|k(t, s, u) - k(t, s, v)| \le L |u - v|$. Sia $g \in C[a, b]$, e considera l'equazione di Volterra non lineare
$$ f(t) = g(t) + \int_a^t k(t, s, f(s)) \, ds . $$

1. Dimostra che il secondo membro $Ff$ è una funzione continua per ogni $f \in C[a, b]$.
2. Dimostra che $F$ è una contrazione con costante $\tfrac12$ per la norma $\lVert \cdot \rVert_K$ con $K = 2L$. Deduci che l'equazione ha esattamente una soluzione in $C[a, b]$.
3. Dimostra che $f(t) = t + \int_0^t e^{s - t} \arctan f(s) \, ds$ ha esattamente una soluzione continua su $[0, b]$ per ogni $b > 0$.
4. Dimostra che il @thm:cmap-picard-lindelof per $n = 1$ è un caso del punto 2.
:::

::: exercise exr:cmap-self-similar {level=4 source=hutchinson1981}
Siano $f_1, \dots, f_m$ similitudini di $\mathbb{R}^n$ con rapporti $r_1, \dots, r_m$ in $(0, 1)$, cioè tali che $|f_i(x) - f_i(y)| = r_i |x - y|$.

1. Dimostra che esiste esattamente un numero $s \ge 0$ tale che $r_1^s + \cdots + r_m^s = 1$. È la dimensione di similitudine del sistema.
2. Trova $s$ per l'insieme di Cantor, per il triangolo di Sierpiński, per le quattro applicazioni di rapporto $\tfrac13$ della curva di Koch, e per i rapporti $\tfrac12$ e $\tfrac14$.
3. Sia $F$ il triangolo di Sierpiński con vertici $(0, 0)$, $(1, 0)$ e $(0, 1)$, e sia $N(s)$ il minimo numero di quadrati di lato $s$ che coprono $F$. Dimostra che $3^k/4 \le N(2^{-k}) \le 3^k$. Deduci che la dimensione di conteggio delle scatole di $F$ è uguale alla sua dimensione di similitudine.
4. Trova la dimensione di similitudine e l'attrattore del sistema $x/2$, $x/2 + \tfrac14$, $x/2 + \tfrac12$ su $\mathbb{R}$. Perché qui le due dimensioni sono diverse?
:::
