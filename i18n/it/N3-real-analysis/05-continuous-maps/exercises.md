---
title: Esercizi
source: content/N3-real-analysis/05-continuous-maps/exercises.md
source_hash: "4d12d5b3"
translator: agent
reviewed_by: ""
---

::: exercise exr:mcont-epsilon-delta {level=1}
Dimostra con $\varepsilon$ e $\delta$, senza usare la @prop:mcont-composition, che queste applicazioni sono continue.

1. Il prodotto $(x, y) \mapsto xy$ da $\mathbb{R}^2$ con $d_\infty$ in $\mathbb{R}$, nel punto $(a, b)$. Usa $xy - ab = (x - a) y + a (y - b)$.
2. L'applicazione $x \mapsto 1/x$ su $(0, \infty)$, nel punto $a$. Dimostra che $\delta = \min(a/2, a^2 \varepsilon / 2)$ funziona.
3. L'applicazione $(x, y) \mapsto \max(x, y)$ da $\mathbb{R}^2$ con $d_\infty$ in $\mathbb{R}$. Dimostra che è un'applicazione lipschitziana con costante $1$.
:::

::: exercise exr:mcont-evaluation-lipschitz {level=1}
Sia $C[0, 1]$ munito della distanza uniforme $d_\infty$.

1. Dimostra che $f \mapsto f(0) + f(1)$ è un'applicazione lipschitziana con costante $2$, e che nessuna costante minore funziona.
2. Dimostra che $f \mapsto \max_{[0, 1]} f$ è un'applicazione lipschitziana con costante $1$.
3. Dimostra che $f \mapsto \int_0^1 f(t)^2\, dt$ è continua, ma non è un'applicazione lipschitziana. Usa le funzioni costanti $f = c$.
:::

::: exercise exr:mcont-half-line {level=1}
1. Dimostra che $x \mapsto x/(1 - x)$ è un omeomorfismo da $(0, 1)$ su $(0, \infty)$, e trova la sua inversa.
2. Trova un omeomorfismo da $(0, 1)$ su $\mathbb{R}$ costruito a partire dall'applicazione del punto 1 e dal logaritmo.
3. Dimostra che il disco unitario aperto di $\mathbb{R}^2$ è omeomorfo a $\mathbb{R}^2$, mediante l'applicazione $x \mapsto x/(1 - d_2(x, 0))$.
:::

::: exercise exr:mcont-distance-continuous {level=2}
Sia $X$ uno spazio metrico e poni su $X \times X$ la metrica prodotto $d_1((x, y), (x', y')) = d(x, x') + d(y, y')$ (@def:ms-product-metric).

1. Dimostra che $|d(x, y) - d(x', y')| \le d(x, x') + d(y, y')$. Deduci che la distanza $d \colon X \times X \to \mathbb{R}$ è un'applicazione lipschitziana con costante $1$.
2. Deduci che $x_n \to x$ e $y_n \to y$ implicano $d(x_n, y_n) \to d(x, y)$.
3. Dimostra che la diagonale $\{ (x, x) : x \in X \}$ è chiusa in $X \times X$.
:::

::: exercise exr:mcont-lipschitz-uniform {level=2}
1. Dimostra che la composizione di un'applicazione lipschitziana con costante $L_1$ e un'applicazione lipschitziana con costante $L_2$ è un'applicazione lipschitziana con costante $L_1 L_2$.
2. Dimostra che un'applicazione hölderiana con un esponente $\alpha$ è uniformemente continua.
3. Sia $f \colon [a, b] \to \mathbb{R}$ tale che $|f(x) - f(y)| \le C |x - y|^\alpha$ con $\alpha > 1$. Dimostra che $f$ è derivabile con $f' = 0$, e deduci che $f$ è costante.
4. Dimostra che un'applicazione hölderiana con esponente $\alpha$ su uno spazio metrico limitato è hölderiana con ogni esponente $\beta < \alpha$.
:::

::: exercise exr:mcont-square-not-uniform {level=2}
1. Dimostra che $f(x) = x^2$ non è uniformemente continua su $\mathbb{R}$, usando i punti $n$ e $n + 1/n$.
2. Trova il modulo di continuità di $x^2$ su $[-R, R]$, e verifica che tende a $0$.
3. Dimostra che $\sin(1/x)$ non è uniformemente continua su $(0, 1]$, mentre $x \sin(1/x)$ lo è.
4. Dimostra che $\sqrt{x}$ è uniformemente continua su $[0, \infty)$ ma lì non è lipschitziana.
:::

::: exercise exr:mcont-closed-graph {level=2}
Il grafico di un'applicazione $f \colon X \to Y$ è l'insieme $G = \{ (x, f(x)) : x \in X \}$ in $X \times Y$, munito della metrica prodotto $d_1$.

1. Dimostra che il grafico di un'applicazione continua è chiuso.
2. Sia $f(x) = 1/x$ per $x \ne 0$ e $f(0) = 0$. Dimostra che il grafico di $f$ è chiuso in $\mathbb{R}^2$ ma che $f$ non è continua.
3. Sia $Y$ compatto e sia il grafico di $f$ chiuso. Dimostra che $f$ è continua. Prendi $x_n \to x$, e mostra che ogni sottosuccessione di $f(x_n)$ ha una sottosuccessione che converge a $f(x)$.
:::

::: exercise exr:mcont-pasting {level=2}
1. Sia $X = A \cup B$ con $A$ e $B$ chiusi, e sia $f \colon X \to Y$ continua su $A$ e su $B$. Dimostra che $f$ è continua, usando il punto (3) del @thm:mcont-open-preimage.
2. Dimostra che lo stesso vale quando $A$ e $B$ sono aperti.
3. Mostra con un esempio con $X = \mathbb{R}$ che l'affermazione non vale quando $A$ è chiuso e $B$ è aperto.
4. Dimostra che l'applicazione che è $x \mapsto x$ su $[0, 1]$ e $x \mapsto 2 - x$ su $[1, 2]$ è continua.
:::

::: exercise exr:mcont-lean {level=2 lean=true}
In Mathlib, `Continuous f` afferma che `f` è continua, e `LipschitzWith K f` afferma che `f` è un'applicazione lipschitziana con costante `K`. Dimostra in Lean che $x \mapsto d(x, p)$ è continua su uno spazio metrico, con `Continuous.dist`, e che la distanza è continua su $X \times X$, con `continuous_dist`. Dimostra che un'applicazione lipschitziana è continua, con `LipschitzWith.continuous`. Poi ricava la forma $\varepsilon$ e $\delta$ della continuità da `Metric.continuous_iff`.
:::

::: lean exr:mcont-lean
:::

::: exercise exr:mcont-closed-map {level=3}
Un'applicazione $f \colon X \to Y$ è chiusa quando $f(F)$ è chiuso in $Y$ per ogni insieme chiuso $F$ di $X$.

1. Dimostra che un'applicazione continua da uno spazio compatto a uno spazio metrico è chiusa.
2. Dimostra che una biiezione continua chiusa è un omeomorfismo. Deduci di nuovo il @thm:mcont-compact-bijection.
3. Dimostra che l'applicazione $f$ dell'@ex:mcont-circle-bijection non è chiusa, usando l'insieme chiuso $[\pi, 2\pi)$ di $[0, 2\pi)$.
4. Dimostra che la proiezione $(x, y) \mapsto x$ da $\mathbb{R}^2$ a $\mathbb{R}$ non è chiusa, usando l'iperbole $xy = 1$. Dimostra che la sua restrizione a $\mathbb{R} \times K$ è chiusa quando $K$ è compatto.
:::

::: exercise exr:mcont-heine-cantor-lebesgue {level=3}
Dimostra il @thm:mcont-heine-cantor con un numero di Lebesgue. Sia $f \colon K \to Y$ continua sullo spazio compatto $K$, e sia $\varepsilon > 0$.

1. Dimostra che gli insiemi $U_x = f^{-1}(B(f(x), \varepsilon/2))$, per $x \in K$, formano un ricoprimento aperto di $K$.
2. Sia $\delta$ un numero di Lebesgue di questo ricoprimento (@thm:cpt-lebesgue-number). Dimostra che $d(y, z) < \delta$ implica $d(f(y), f(z)) < \varepsilon$.
3. Spiega perché la dimostrazione non funziona su $(0, 1]$ per $f(x) = 1/x$.
:::

::: exercise exr:mcont-circle-interval {level=3}
Sia $S$ la circonferenza unitaria di $\mathbb{R}^2$. Questo esercizio mostra che $S$ e $[0, 1]$ non sono omeomorfi, benché entrambi siano compatti, rimuovendo un punto.

1. Supponi che $h \colon S \to [0, 1]$ sia un omeomorfismo, e sia $p \in S$ con $h(p) = \tfrac12$. Dimostra che esiste un'applicazione continua $\gamma \colon [0, 1] \to S$ tale che $p$ non appartiene alla sua immagine, $h(\gamma(0)) < \tfrac12$ e $h(\gamma(1)) > \tfrac12$. Usa un arco della circonferenza.
2. Applica il teorema dei valori intermedi (@thm:intermediate-value) a $h \circ \gamma$, e giungi a una contraddizione.
3. Mostra nello stesso modo che $\mathbb{R}^2$ e $\mathbb{R}$ non sono omeomorfi.
4. Dimostra che $[0, 1]$ e $[0, 1)$ non sono omeomorfi, e che $(0, 1)$ e $[0, 1)$ non sono omeomorfi.
:::

::: exercise exr:mcont-totally-bounded-image {level=3}
1. Sia $f \colon X \to Y$ uniformemente continua e sia $A \subseteq X$ totalmente limitato. Dimostra che $f(A)$ è totalmente limitato.
2. Dimostra che un'applicazione continua non sempre manda un insieme totalmente limitato in un insieme totalmente limitato.
3. Deduci che una funzione uniformemente continua su un insieme limitato di $\mathbb{R}^m$ è limitata.
4. Sia $f \colon (0, 1) \to \mathbb{R}$ uniformemente continua. Dimostra che $f$ si estende a una funzione continua su $[0, 1]$, con il @thm:cmpl-extension.
:::

::: exercise exr:mcont-distance-compact-closed {level=3}
Per insiemi non vuoti $A$ e $B$ di uno spazio metrico, poni $d(A, B) = \inf \{ d(a, b) : a \in A, b \in B \}$.

1. Siano $K$ e $L$ insiemi compatti non vuoti. Dimostra che esistono punti $a \in K$ e $b \in L$ tali che $d(a, b) = d(K, L)$.
2. Sia $K$ compatto e $F$ chiuso in $\mathbb{R}^m$, entrambi non vuoti. Dimostra che esistono punti $a \in K$ e $b \in F$ tali che $d(a, b) = d(K, F)$. Usa l'insieme chiuso e limitato dei punti di $F$ entro distanza $d(K, F) + 1$ da $K$.
3. Dimostra che il punto 2 non vale in $\ell^2$. Usa l'insieme $K = \{ 0 \}$ e i punti $(1 + 1/n) e^{(n)}$.
:::

::: exercise exr:mcont-tietze {level=4 source=tietze1915}
Tietze dimostrò nel 1915 che una funzione continua su un insieme chiuso di uno spazio metrico si estende allo spazio intero, con le stesse limitazioni quando è limitata. Sia $A$ un insieme chiuso non vuoto di uno spazio metrico $X$ e sia $f \colon A \to [-1, 1]$ continua.

1. Sia $u \colon A \to [-c, c]$ continua, con $c > 0$. Dimostra che esiste una funzione continua $v \colon X \to [-c/3, c/3]$ tale che $|u(x) - v(x)| \le 2c/3$ per ogni $x \in A$. Usa la @prop:mcont-urysohn per gli insiemi in cui $u \le -c/3$ e in cui $u \ge c/3$, e tratta il caso in cui uno di essi è vuoto.
2. Applica il punto 1 più volte, a $f$ e poi agli errori, e ottieni funzioni continue $v_n \colon X \to \mathbb{R}$ con $|v_n| \le \tfrac13 (\tfrac23)^{n-1}$ e $|f - (v_1 + \dots + v_n)| \le (\tfrac23)^n$ su $A$.
3. Dimostra che $F = \sum_n v_n$ è una funzione continua su $X$ a valori in $[-1, 1]$ con $F = f$ su $A$. Per la continuità, confronta $F$ con una somma parziale su una palla e usa un ragionamento con $\varepsilon/3$.
4. Sia $f \colon A \to \mathbb{R}$ continua e non limitata. Dimostra che $f$ si estende a una funzione continua su $X$. Applica il punto 3 a un omeomorfismo di $\mathbb{R}$ su $(-1, 1)$ composto con $f$, e correggi l'estensione sull'insieme chiuso in cui assume i valori $\pm 1$.
:::

::: exercise exr:mcont-hilbert-curve {level=4 source=hilbert1891}
Hilbert diede nel 1891 un'applicazione continua da $[0, 1]$ sul quadrato $Q = [0, 1]^2$. Per $n \ge 0$, dividi $Q$ in $4^n$ quadrati chiusi di lato $2^{-n}$ e dividi $[0, 1]$ nei $4^n$ intervalli $I_{n,k} = [k 4^{-n}, (k + 1) 4^{-n}]$. Hilbert elenca i quadrati come $Q_{n,0}, \dots, Q_{n,4^n - 1}$, in modo che due quadrati con numeri consecutivi condividano un lato, e che $Q_{n,k}$ sia l'unione di $Q_{n+1,4k}, \dots, Q_{n+1,4k+3}$. Considera dato un elenco di questo tipo.

1. Per ogni $n$, sia $h_n \colon [0, 1] \to Q$ un'applicazione continua con $h_n(I_{n,k}) \subseteq Q_{n,k}$ per ogni $k$, per esempio il poligono che passa per i centri dei quadrati. Dimostra che $d_2(h_m(t), h_n(t)) \le \sqrt 2 \cdot 2^{-n}$ per $m \ge n$ e per ogni $t$.
2. Deduci che $h_n$ converge uniformemente a un'applicazione continua $h \colon [0, 1] \to Q$, e che $h(I_{n,k}) \subseteq Q_{n,k}$.
3. Dimostra che $h$ è suriettiva. Usa il @thm:mcont-compact-image, e mostra che $h([0, 1])$ è chiuso e interseca ogni quadrato $Q_{n,k}$.
4. Dimostra che $d_2(h(s), h(t)) \le \sqrt 5 \cdot 2^{-n}$ quando $|s - t| \le 4^{-n}$. Deduci che $h$ è hölderiana con esponente $\tfrac12$.
5. Dimostra che $h$ non è iniettiva, usando il @thm:mcont-compact-bijection e il metodo dell'@exr:mcont-circle-interval.
:::

::: exercise exr:mcont-modulus-compute {level=2 compute=true}
1. Scrivi un programma per l'@alg:mcont-modulus. Verificalo su $\sqrt{x}$ nei punti $i/1024$, $i = 0, \dots, 1024$, confrontandolo con $\omega(\delta) = \sqrt{\delta}$, e con un controllo di tutte le coppie su dati casuali.
2. Sia $f(x) = x \log x$ su $[0, 1]$, con $f(0) = 0$. Calcola il modulo dei campioni nei punti $i/4096$ per i passi $\delta = 2^{-k}$, $k = 2, \dots, 10$. Confrontalo con $\delta \log(1/\delta)$, e adatta una retta ai punti $(\log \delta, \log \omega(\delta))$. La funzione $f$ è lipschitziana? È hölderiana con esponente $\tfrac12$?
3. Sia $W(x) = \sum_{k=0}^{11} 2^{-k/2} \cos(2^k \pi x)$. Ripeti il punto 2 per $W$, e confronta la pendenza con $\tfrac12$.
:::
