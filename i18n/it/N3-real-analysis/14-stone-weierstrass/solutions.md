---
title: Soluzioni
source: content/N3-real-analysis/14-stone-weierstrass/solutions.md
source_hash: "52bb1a59"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sw-weierstrass
1. $\int_{-1}^{1} (1 - t^2) \, dt = \frac43$, quindi $c_1 = \frac34$. Con $\int_0^1 u(1 - u) \, du = \frac16$ e $\int_0^1 u(1 - u)(u - x)^2 \, du = \frac1{20} - \frac x6 + \frac{x^2}6$,
$$ P_1(x) = \frac34 \Big( \frac16 - \frac1{20} + \frac x6 - \frac{x^2}6 \Big) = \frac7{80} + \frac x8 - \frac{x^2}8 . $$
2. Si ottiene $f(x) = \int_{-1}^{1} f(x) Q_n(t) \, dt$, per cui $P_n(x) - f(x)$ è l'integrale di $\big( f(x + t) - f(x) \big) Q_n(t)$. Questo è il primo passo della stima nella dimostrazione del @thm:sw-weierstrass.
3. I pesi $b_{n,k}(x)$ dei punti $k/n$ con $|k/n - x| \ge \delta$ hanno somma al più $x(1 - x)/(n\delta^2)$, per la terza somma dell'@eq:fs-moments. Questa stima tende a $0$ uniformemente in $x$.
:::

::: answer chk:sw-algebras
1. La funzione $x^3$ è iniettiva, quindi i polinomi in $x^3$ separano i punti. Senza le costanti, tutti si annullano in $0$.
2. Sì, somme, multipli e prodotti conservano $f(0) = f(1)$. Queste funzioni non separano $0$ da $1$. Separano tutte le altre coppie di punti.
3. Con $g = h = k = x$, $x_1 = 1$ e $x_2 = 2$: $u = x^2 - x$ con $u(2) = 2$, e $v = x^2 - 2x$. Con $c_1 = 0$ e $c_2 = 1$ si ottiene $f = \frac12 (x^2 - x)$, e $f(1) = 0$, $f(2) = 1$.
:::

::: answer chk:sw-lattices
1. Da $p_2(t) = t - \frac{t^2}8$ si ottiene $p_3(t) = \frac32 t - \frac58 t^2 + \frac18 t^3 - \frac1{128} t^4$. Per $t = \frac14$: $p_3(\frac14) = 0.33786$ e l'errore è $0.5 - 0.33786 = 0.16214$.
2. $\max(f, g, h) = \max\big( \max(f, g), h \big)$. In ogni punto, $-\max(-a, -b)$ è l'opposto del più grande tra $-a$ e $-b$, cioè il più piccolo tra $a$ e $b$.
3. Il massimo e il minimo di due funzioni crescenti sono crescenti, quindi l'insieme è un reticolo. Non soddisfa la condizione: per $x < y$ nessuna funzione crescente $h$ ha $h(x) = 1$ e $h(y) = 0$. Non è denso, poiché è chiuso e non contiene $1 - x$.
:::

::: answer chk:sw-theorem
1. La funzione $e^x$ è iniettiva e positiva. Quindi l'algebra che genera separa i punti e non si annulla in alcun punto, ed è densa in $C[0, 1]$. Su $[0, \pi]$, $\sin \frac\pi4 = \sin \frac{3\pi}4$, quindi l'algebra generata da $\sin x$ non separa questi punti e non è densa.
2. La circonferenza è chiusa e limitata in $\mathbb{R}^2$, quindi è compatta (@thm:cpt-heine-borel). I polinomi in $x$ e $y$ contengono $1$, e le coordinate separano i punti.
3. Tutti i suoi elementi si annullano in $0$. La sua chiusura è $\{ f \in C[0, 1] : f(0) = 0 \}$ per l'@exr:sw-vanishing-point.
:::

::: answer chk:sw-complex
1. $\cos^3 \theta = \frac18 (e^{i\theta} + e^{-i\theta})^3 = \frac34 \cos\theta + \frac14 \cos 3\theta$.
2. Sì, poiché $\cos j\theta \cos k\theta = \frac12 \big( \cos (j + k)\theta + \cos (j - k)\theta \big)$. Su $[0, \pi]$ la funzione $\cos\theta$ è iniettiva, quindi lì l'algebra separa i punti. Su $[0, 2\pi]$ ogni elemento assume lo stesso valore in $\theta$ e $2\pi - \theta$.
3. Se $P_n \to f$ uniformemente, allora $f(\theta + 2\pi) - f(\theta) = \lim_n \big( P_n(\theta + 2\pi) - P_n(\theta) \big) = 0$.
:::

::: answer chk:sw-applications
1. Il disco è chiuso e limitato in $\mathbb{R}^2$, quindi compatto per il @thm:cpt-heine-borel. I polinomi in $x$ e $y$ sono densi per il @cor:sw-several-variables.
2. Allora $\int_0^1 g p = 0$ per ogni polinomio pari $p$. I polinomi pari sono densi in $C[0, 1]$ (@ex:sw-weierstrass-again), e la dimostrazione della @prop:sw-moments funziona con polinomi pari $p_n \to g$.
3. $t^2 = e^{-2x}$.
:::

::: answer chk:sw-chebyshev
1. Su $[-1, 2]$ il massimo di $x^2$ è $4$ e il minimo è $0$. La costante migliore è $2$, con errore $2$, e l'errore $x^2 - 2$ assume i valori $-2$ in $0$ e $2$ in $2$.
2. $T_4 = 2x T_3 - T_2 = 8x^4 - 8x^2 + 1$. In $x = \cos \frac\pi4$ si ha $x^2 = \frac12$, quindi $T_4 = 2 - 4 + 1 = -1 = \cos \pi$.
3. Per la @prop:sw-chebyshev-minimal il valore minimo è $2^{-2} = \frac14$, dato che $x^3 - \frac34 x = \frac14 T_3$.
:::

## Esercizi

::: solution exr:sw-separate
1. Un'algebra che contiene $1$, quindi non si annulla in alcun punto. Non separa $-\frac12$ da $\frac12$.
2. Su $[0, \pi]$ l'algebra non separa $\frac\pi4$ da $\frac{3\pi}4$. Su $[-\frac\pi2, \frac\pi2]$ la funzione $\sin x$ è iniettiva, quindi l'algebra separa i punti. Entrambe le algebre contengono $1$.
3. Un'algebra. La funzione $x - \frac12$ è iniettiva, quindi separa i punti. Tutti i suoi elementi si annullano in $\frac12$.
4. Un'algebra che contiene $1$. Non separa $(x, 0)$ da $(x, 1)$.
:::

::: solution exr:sw-chebyshev-small
1. $T_4 = 8x^4 - 8x^2 + 1$ e $T_5 = 2x T_4 - T_3 = 16x^5 - 20x^3 + 5x$. Gli zeri di $T_4$ sono $\cos\frac{(2k - 1)\pi}8$, cioè $\pm 0.9239$ e $\pm 0.3827$. I punti estremi sono $\cos\frac{k\pi}4$: $1$, $0.7071$, $0$, $-0.7071$, $-1$, con i valori $1, -1, 1, -1, 1$.
2. L'identità $T_n(\cos\theta) = \cos n\theta$ vale per ogni $\theta$ reale, poiché la ricorrenza deriva da una formula valida per ogni $\theta$. Quindi $T_m(T_n(\cos\theta)) = T_m(\cos n\theta) = \cos mn\theta = T_{mn}(\cos\theta)$, e ogni $x \in [-1, 1]$ è un opportuno $\cos\theta$.
3. $T_n(1) = T_n(\cos 0) = 1$. Poiché $-\cos\theta = \cos(\pi - \theta)$, si ha $T_n(-\cos\theta) = \cos(n\pi - n\theta) = (-1)^n \cos n\theta$.
:::

::: solution exr:sw-square-root-line
1. Il massimo è $1$ e il minimo è $0$, quindi la costante migliore è $\frac12$, con errore $\frac12$.
2. Sia $e(x) = \sqrt x - x - \frac18$. È concava e $e'(x) = \frac1{2\sqrt x} - 1$ si annulla in $x = \frac14$. Quindi il suo massimo è $e(\frac14) = \frac18$ e il suo minimo è $e(0) = e(1) = -\frac18$. I valori $-\frac18$, $\frac18$, $-\frac18$ in $0$, $\frac14$, $1$ si alternano e $n + 2 = 3$. Per il @thm:sw-equioscillation, $x + \frac18$ è la migliore approssimazione.
:::

::: solution exr:sw-even
1. Su $[0, 1]$ vale l'@ex:sw-weierstrass-again. Su $[-1, 1]$, supponiamo che un polinomio pari $p$ soddisfi $\lVert x - p \rVert < 1$. Allora $p(1) > 0$ e $p(-1) < 0$, ma $p(1) = p(-1)$.
2. I limiti uniformi di funzioni pari sono pari, quindi la chiusura è contenuta nell'insieme delle funzioni pari. Viceversa, sia $f$ pari e $\varepsilon > 0$. Scegliamo un polinomio pari $p$ con $|f - p| < \varepsilon$ su $[0, 1]$. Per $x \in [-1, 0]$, $|f(x) - p(x)| = |f(-x) - p(-x)| < \varepsilon$.
3. I polinomi in $x^3$ senza termine costante separano i punti e tutti si annullano in $0$. Per l'@exr:sw-vanishing-point la loro chiusura è $\{ f : f(0) = 0 \}$. Aggiungendo $1$ l'algebra è densa in $C[-1, 1]$.
:::

::: solution exr:sw-landau-constants
1. Integriamo $1 \cdot (1 - t^2)^n$ per parti:
$$ I_n = \big[ t(1 - t^2)^n \big]_{-1}^{1} + 2n \int_{-1}^{1} t^2 (1 - t^2)^{n-1} \, dt = 2n (I_{n-1} - I_n) , $$
poiché $t^2 = 1 - (1 - t^2)$. Quindi $(2n + 1) I_n = 2n I_{n-1}$. Con $I_0 = 2$,
$$ I_n = 2 \prod_{k=1}^{n} \frac{2k}{2k + 1} = \frac{2 \, (2^n n!)^2}{(2n + 1)!} , $$
poiché $\prod_{k=1}^{n} (2k + 1) = (2n + 1)!/(2^n n!)$.
2. $I_1 = \frac43$, $I_2 = \frac{16}{15}$ e $I_3 = \frac{32}{35}$, quindi $c_1 = 0.75 < 1$, $c_2 = 0.9375 < \sqrt2$ e $c_3 = 1.09375 < \sqrt3$.
3. Con $\int_0^1 \sin \pi u \, du = \frac2\pi$, $\int_0^1 u \sin \pi u \, du = \frac1\pi$ e $\int_0^1 u^2 \sin \pi u \, du = \frac1\pi - \frac4{\pi^3}$,
$$ P_1(x) = \frac34 \int_0^1 \sin(\pi u) \big( 1 - (u - x)^2 \big) \, du = \frac3{4\pi} + \frac3{\pi^3} + \frac3{2\pi} (x - x^2) . $$
Il suo valore in $\frac12$ è $0.455$, lontano da $1$: il nucleo $Q_1$ è largo.
:::

::: solution exr:sw-exponentials
1. Nella sostituzione, $f(\infty) = 0$ significa $g(0) = 0$, e le somme $\sum_{k \ge 1} c_k e^{-kx}$ sono i polinomi in $t$ senza termine costante. Questi sono densi in $\{ g \in C[0, 1] : g(0) = 0 \}$ per l'@exr:sw-vanishing-point, e la sostituzione conserva la norma.
2. Per $R > 0$, il @thm:substitution con $t = e^{-x}$ dà $\int_0^R f(x) e^{-kx} \, dx = \int_{e^{-R}}^{1} g(t) t^{k-1} \, dt$. Per $R \to \infty$: $\int_0^1 g(t) t^{k-1} \, dt = 0$ per ogni $k \ge 1$. Per la @prop:sw-moments, $g = 0$, quindi $f = 0$.
3. No. Supponiamo che $|\sin x - s(x)| < \frac12$ per ogni $x \ge 0$, per una somma di questo tipo $s$ con limite $c$ all'infinito. Per $x$ grande, $|s(x) - c| < \frac14$, quindi $|\sin x - c| < \frac34$. In punti abbastanza grandi in cui $\sin x = 1$ e in cui $\sin x = -1$ questo dà $|1 - c| < \frac34$ e $|1 + c| < \frac34$, quindi $2 < \frac32$.
:::

::: solution exr:sw-vanishing-point
1. $A + \mathbb{R}$ è un sottospazio lineare, e $(f + c)(g + d) = fg + dg + cf + cd$ vi appartiene. Contiene $1$ e separa i punti, poiché li separa $A$.
2. L'insieme $\{ f : f(x_0) = 0 \}$ è chiuso e contiene $A$, quindi contiene $\overline A$. Viceversa, sia $f(x_0) = 0$ e $\varepsilon > 0$. Per il punto 1 e il @thm:sw-stone-weierstrass esiste $g + c$ con $g \in A$ tale che $\lVert f - g - c \rVert_\infty < \varepsilon$. In $x_0$ ciò dà $|c| < \varepsilon$, quindi $\lVert f - g \rVert_\infty < 2\varepsilon$.
3. I polinomi senza termine costante si annullano solo in $0$, e $x$ separa i punti. La loro chiusura è $\{ f \in C[0, 1] : f(0) = 0 \}$.
:::

::: solution exr:sw-cosines
1. Questa è la @def:sw-chebyshev-polynomial per $0 \le \theta \le \pi$.
2. Primo modo: le somme formano un'algebra per il punto 2 del @chk:sw-complex, contengono $1$ e $\cos\theta$ è iniettiva su $[0, \pi]$. Secondo modo: sia $F(x) = f(\arccos x)$, che è continua su $[-1, 1]$. Scegliamo un polinomio $p$ con $\lVert F - p \rVert < \varepsilon$ e scriviamolo come $p = \sum a_k T_k$: si può fare poiché $T_k$ ha grado $k$. Allora $\sum a_k \cos k\theta = p(\cos\theta)$ e $|f(\theta) - p(\cos\theta)| = |F(\cos\theta) - p(\cos\theta)| < \varepsilon$.
3. No. Tutte queste somme si annullano in $0$ e in $\pi$.
:::

::: solution exr:sw-abs-best
1. Sia $e(x) = |x| - x^2 - \frac18$. È pari e su $[0, 1]$ vale $x - x^2 - \frac18$, con massimo $\frac18$ in $\frac12$ e minimo $-\frac18$ in $0$ e $1$. In $-1$, $-\frac12$, $0$, $\frac12$, $1$ assume i valori $-\frac18$, $\frac18$, $-\frac18$, $\frac18$, $-\frac18$. Questi sono $5 \ge 2 + 2$ estremi alternati.
2. Gli stessi $5 = 3 + 2$ punti funzionano per $n = 3$.
3. Sia $p$ la migliore per la funzione pari $f$ e sia $q(x) = p(-x)$. Allora $|f(x) - q(x)| = |f(-x) - p(-x)|$, quindi $\lVert f - q \rVert = \lVert f - p \rVert$ e anche $q$ è migliore. Per l'@exr:sw-unique, $q = p$.
:::

::: solution exr:sw-abs-weierstrass
I numeri $q_n(0)$ tendono a $|0| = 0$. Quindi $r_n = q_n - q_n(0)$ tende ancora a $|t|$ uniformemente e non ha termine costante. Per $f \in A$ con $M = \lVert f \rVert_\infty > 0$, la funzione $M r_n(f/M)$ è un polinomio in $f$ senza termine costante, quindi appartiene ad $A$, e $\lVert |f| - M r_n(f/M) \rVert_\infty \le M \lVert |t| - r_n \rVert_{[-1, 1]} \to 0$. Il passaggio è necessario perché $A$ può non contenere le costanti.
:::

::: solution exr:sw-injective
1. I polinomi in $g_1, \dots, g_n$ formano un'algebra con $1$. Se $x \ne y$, allora $g(x) \ne g(y)$, quindi qualche $g_j$ separa $x$ da $y$. Applichiamo il @thm:sw-stone-weierstrass.
2. $g(K)$ è compatta per il @thm:mcont-compact-image. Per un insieme chiuso $C \subseteq K$, l'insieme $g(C)$ è compatto, quindi chiuso. Dunque $g^{-1} \colon g(K) \to K$ è continua, e $F = f \circ g^{-1}$ è continua. Un polinomio $P$ con $|F - P| < \varepsilon$ su $g(K)$ dà $|f - P \circ g| < \varepsilon$ su $K$.
3. La prima affermazione è il punto 1 con $n = 1$. Sulla circonferenza $S$ non esiste alcuna $h \colon S \to \mathbb{R}$ continua e iniettiva. La circonferenza è connessa, essendo l'immagine di $[0, 2\pi]$, quindi $h(S)$ è un intervallo compatto $[m, M]$ con $m < M$ per il @thm:mcon-image e il @thm:mcon-intervals. Prendiamo $c = h(s)$ con $m < c < M$. L'insieme $S \setminus \{s\}$ è connesso, essendo l'immagine di un intervallo aperto, ma la sua immagine $[m, M] \setminus \{c\}$ non lo è.
:::

::: solution exr:sw-products
1. Il prodotto di due somme di questo tipo è una somma di termini $f_j f'_k(x) \, g_j g'_l(y)$, quindi le somme formano un'algebra. Contiene $1$ e separa i punti, come mostra la @sec:sw-applications. Lo spazio $K \times L$ è compatto per la @prop:cpt-product-two. Applichiamo il @thm:sw-stone-weierstrass.
2. Per $F = f(x) g(y)$ entrambi i membri valgono $\int_a^b f \cdot \int_c^d g$ e per linearità la formula vale per le somme del punto 1. La funzione $F$ è uniformemente continua sul rettangolo compatto, quindi $\varphi(x) = \int_c^d F(x, y) \, dy$ soddisfa $|\varphi(x) - \varphi(x')| \le (d - c) \max_y |F(x, y) - F(x', y)|$ ed è continua. Lo stesso vale per l'altro integrale interno. Scegliamo una somma $G$ con $\lVert F - G \rVert_\infty < \varepsilon$. Ciascun membro cambia al più di $(b - a)(d - c)\varepsilon$ quando si sostituisce $F$ con $G$. Quindi i due membri della formula per $F$ differiscono al più di $2(b - a)(d - c)\varepsilon$, per ogni $\varepsilon > 0$.
:::

::: solution exr:sw-unique
1. Se $p$ e $q$ sono entrambi migliori con errore $E$ e $0 \le s \le 1$, allora $\lVert f - sp - (1 - s)q \rVert \le s \lVert f - p \rVert + (1 - s) \lVert f - q \rVert = E$.
2. Per il punto 1, $r$ è migliore, quindi il @thm:sw-equioscillation dà punti $x_i$ con $f(x_i) - r(x_i) = \sigma(-1)^i E$. Questa è la media di $(f - p)(x_i)$ e $(f - q)(x_i)$, entrambi di valore assoluto al più $E$. Quindi entrambi sono uguali a $\sigma(-1)^i E$, e $p(x_i) = q(x_i)$ in $n + 2$ punti. Il polinomio $p - q \in P_n$ ha $n + 2$ zeri, dunque $p = q$.
3. Con $n = 0$ su $[-1, 1]$ la costante migliore per $f$ è $(\max f + \min f)/2$. Per $|x|$ vale $\frac12$, per $x$ vale $0$, e per $|x| + x$, con massimo $2$ e minimo $0$, vale $1 \ne \frac12 + 0$.
:::

::: solution exr:sw-muntz
1. Per $\lambda, m \ge 0$ si ha $|\lambda - m| < \lambda + m + 1$, quindi ogni fattore di $D_n$ è minore di $1$. Per $\lambda_k > m$ il fattore è $1 - \frac{2m + 1}{\lambda_k + m + 1}$ e per $k$ grande $\lambda_k + m + 1 \le 2\lambda_k$. Allora il logaritmo del fattore è al più $-\frac{2m + 1}{2\lambda_k}$. La somma di questi logaritmi è $-\infty$, quindi $D_n \to 0$.
2. Poiché $m \ge 1$ e $\lambda_k > 1$, la funzione $h$ ha derivata continua su $[0, 1]$ e $h(0) = 0$. Quindi $|h(x)| = \big| \int_0^x h' \big| \le \int_0^1 |h'|$. Posto $c = \int_0^1 |u|$, si ha $0 \le \int_0^1 (|u| - c)^2 = \int_0^1 u^2 - c^2$.
3. Un numero finito di $\lambda_k$ è al più $1$. Eliminiamoli: la somma $\sum 1/\lambda_k$ diverge ancora e il sottospazio generato diventa più piccolo. Se $m = \lambda_k$ per qualche $k$, non c'è nulla da dimostrare. Altrimenti applichiamo il punto 1 a $\mu_k = \lambda_k - 1 > 0$, con $\sum 1/\mu_k = \infty$, e a $m - 1$. Si ottengono $b_1, \dots, b_n$ con $\int_0^1 \big( x^{m-1} - \sum b_k x^{\mu_k} \big)^2 < (\varepsilon/m)^2$. Poniamo $a_k = m b_k / \lambda_k$ e $h = x^m - \sum a_k x^{\lambda_k}$. Allora $h' = m \big( x^{m-1} - \sum b_k x^{\mu_k} \big)$ e il punto 2 dà $\lVert h \rVert_\infty < \varepsilon$. Quindi la chiusura del sottospazio generato contiene $1$ e tutti gli $x^m$, dunque tutti i polinomi, ed è $C[0, 1]$ per il teorema di Weierstrass.
:::

::: solution exr:sw-c0
1. $p(x) e^{-jx^2} \cdot q(x) e^{-kx^2} = p(x) q(x) e^{-(j + k)x^2}$, e $p(x) e^{-kx^2} \to 0$ per $x \to \pm\infty$ per ogni polinomio $p$ e $k \ge 1$.
2. Ponendo $x = \tan(\theta/2)$ con $-\pi < \theta < \pi$, si ha $\phi(x) = (\cos\theta, \sin\theta)$. Sull'arco $\{ (\cos\theta, \sin\theta) : |\theta| \le \pi - \delta \}$ l'inversa della biiezione continua $\theta \mapsto (\cos\theta, \sin\theta)$ è continua, con lo stesso ragionamento della @sec:sw-complex. Quindi $F(\cos\theta, \sin\theta) = f(\tan(\theta/2))$ lì è continua. Vicino a $s_0$ l'angolo $\theta$ è vicino a $\pm\pi$, dunque $|\tan(\theta/2)|$ è grande e $|F|$ è piccolo. Quindi $F$ è continua in $s_0$ con $F(s_0) = 0$.
3. Le funzioni $F$ con $f \in A$ formano un'algebra $B$ in $C(S)$, e tutte si annullano in $s_0$. La funzione $e^{-x^2}$ è positiva, quindi $B$ non si annulla in nessun altro punto e separa $s_0$ dagli altri punti. Due punti $\phi(x) \ne \phi(y)$ con $|x| \ne |y|$ sono separati da $e^{-x^2}$, e $x$ da $-x$ tramite $x e^{-x^2}$. Per l'@exr:sw-vanishing-point la chiusura di $B$ è $\{ F : F(s_0) = 0 \}$. Per $f \in C_0(\mathbb{R})$ e $G \in B$ si ha $\sup_{\mathbb{R}} |f - G \circ \phi| \le \lVert F - G \rVert_\infty$.
:::

::: solution exr:sw-heat
1. La sostituzione $u = (t - x)/\sqrt s$ mostra che $\frac1{\sqrt{\pi s}} \int e^{-(x - t)^2/s} \, dt = 1$. Quindi $W_s f(x) - f(x)$ è l'integrale di $\big( f(t) - f(x) \big)$ rispetto a questo nucleo. La funzione $f$ è uniformemente continua su $\mathbb{R}$ e $|f| \le M$. Scegliamo $\delta$ tale che $|f(t) - f(x)| < \varepsilon/2$ per $|t - x| < \delta$. La parte con $|t - x| < \delta$ è al più $\varepsilon/2$. La parte con $|t - x| \ge \delta$ è al più $\frac{2M}{\sqrt\pi} \int_{|u| \ge \delta/\sqrt s} e^{-u^2} \, du$, che tende a $0$ per $s \to 0$, indipendentemente da $x$.
2. Per $x, t \in [0, 1]$, $u = (x - t)^2/s \le 1/s$. Sia $S_N$ la somma parziale di grado $N$ della serie di $e^{-u}$, con $|e^{-u} - S_N(u)| \le \eta_N$ per $0 \le u \le 1/s$ e $\eta_N \to 0$. Allora $\frac1{\sqrt{\pi s}} \int_0^1 f(t) S_N\big( (x - t)^2/s \big) \, dt$ è un polinomio in $x$, e differisce da $W_s f(x)$ di al più $M \eta_N / \sqrt{\pi s}$ per $x \in [0, 1]$.
3. Scegliamo $s$ tale che $\lVert W_s f - f \rVert < \varepsilon/2$, poi $N$ tale che $M \eta_N / \sqrt{\pi s} < \varepsilon/2$. Il caso generale si deduce come nella dimostrazione del @thm:sw-weierstrass.
:::

::: solution exr:sw-remez-compute
1. I rapporti tra $E_n(e^x)$ e $1/\big(2^n (n + 1)!\big)$ per $n = 1, \dots, 6$ sono $1.1152$, $1.0804$, $1.0614$, $1.0496$, $1.0415$ e $1.0357$. Tendono a $1$. Il termine $x^{n+1}/(n + 1)!$ domina il resto della serie di $e^x$ e, per la @prop:sw-chebyshev-minimal, la sua approssimazione migliore lascia l'errore $2^{-n}/(n + 1)!$.
2. Per $n = 2$ il programma dà l'errore $0.125000$ con il riferimento $-1$, $-0.5$, $0$, $0.5$, e per $n = 3$ l'errore $0.125000$ con il riferimento $-1$, $-0.5$, $0$, $0.5$, $1$. Entrambi si accordano con $x^2 + \frac18$.
3. Il riferimento iniziale è simmetrico, con $x_{5-i} = -x_i$. Se $(p, E)$ risolve le equazioni del passo 3 per la funzione pari $f = |x|$, allora le risolve anche $(p(-x), -E)$, poiché $(-1)^{5-i} = -(-1)^i$. La soluzione è unica, per il ragionamento della @prop:sw-vallee-poussin, quindi $E = 0$ e $p$ interpola $|x|$ nei sei punti. I punti estremi del passo 4 sono allora meno di $n + 2$ e il programma si ferma dopo un giro con le stime $0 \le E_4(|x|) \le 0.2$. Per $n = 5$ il programma dà $E_5(|x|) = 0.067621$ con il riferimento $0$, $\pm 0.28443$, $\pm 0.77708$, $\pm 1$. L'approssimazione migliore di grado $5$ è pari per l'@exr:sw-abs-best, quindi ha grado $4$, e $E_4(|x|) = 0.067621$.
:::

::: solution exr:sw-lean
Il punto 1 è il teorema di Weierstrass in Mathlib, applicato alla funzione continua $|x|$. Il punto 2 è il teorema di Stone-Weierstrass, con il fatto che i polinomi separano i punti.

```lean
import Mathlib

open Set

theorem abs_near : ∃ p : Polynomial ℝ, ∀ x ∈ Icc (-1 : ℝ) 1, |p.eval x - abs x| < 1 / 100 :=
  exists_polynomial_near_of_continuousOn (-1) 1 (fun x => |x|) continuous_abs.continuousOn
    (1 / 100) (by norm_num)

theorem poly_dense :
    (polynomialFunctions (Icc (0 : ℝ) 1)).topologicalClosure = ⊤ :=
  ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints _
    (polynomialFunctions_separatesPoints _)
```
:::
