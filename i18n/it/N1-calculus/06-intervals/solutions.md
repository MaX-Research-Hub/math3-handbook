---
title: Soluzioni
source: content/N1-calculus/06-intervals/solutions.md
source_hash: "9da91c5e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:int-ivt
1. Sia $f(x) = x^3 + 2x - 5$. Allora $f(1) = -2 < 0 < 7 = f(2)$, e $f$ è continua, quindi il @thm:intermediate-value garantisce una radice in $[1, 2]$. Poi $f(1.5) = 1.375 > 0$ dà $[1, 1.5]$, e $f(1.25) = -0.546875 < 0$ dà $[1.25, 1.5]$.
2. Serve $4/2^n \le 10^{-3}$, cioè $2^n \ge 4000$. Poiché $2^{11} = 2048$ e $2^{12} = 4096$, la risposta è $n = 12$.
3. No. Il dominio $[-1, 1] \setminus \{0\}$ non è un intervallo, e $1/x$ non è continua su $[-1, 1]$; non è nemmeno definita in 0.
:::

::: answer chk:int-roots-fixed-points
1. I coefficienti, escluso quello del termine di grado massimo, sono $0, 4, -2$, quindi $S = 6$ e $M = 12$. Allora $p(12) = 1774 > 0$ e $p(-12) = -1778 < 0$.
2. L'applicazione manda $[0, 1]$ in $[0, 1]$ ed è continua, quindi si applica la @prop:fixed-point-interval. Con $g(x) = 1 - x^3 - x$: $g(0.5) = 0.375 > 0$ e $g(0.75) = -0.171875 < 0$, quindi il punto fisso sta in $[0.5, 0.75]$.
3. L'applicazione non manda $[0, 1]$ in $[0, 1]$: $f(1) = 2$. La proposizione fornisce una condizione sufficiente; un'applicazione che non la soddisfa può comunque avere un punto fisso.
:::

::: answer chk:int-evt
1. I valori $x^2$ per $x \in (-1, 2]$ stanno in $[0, 4]$; il massimo 4 è in $x = 2$, e il minimo 0 in $x = 0$. Entrambi esistono, benché il teorema non si applichi, perché l'intervallo non è chiuso.
2. $f(x) = \min(1, |4x - 2|)$ ha il minimo 0 in $\tfrac12$ e il massimo 1 in ogni $x \ge \tfrac34$. La funzione $f(x) = x$ non ha né l'uno né l'altro.
3. Nel passo $f(x_{n_k}) \to f(c)$, per il @cor:cont-sequential. Per la funzione della @fig:int-evt-failures (c) i punti $x_n$ tendono a $c = 1$, ma $f(x_n) \to 1 \ne 0 = f(1)$.
:::

::: answer chk:int-uniform
1. Per $x, y \in [-1, 1]$, $|x^3 - y^3| = |x - y|\,|x^2 + xy + y^2| \le 3|x - y|$. Quindi funziona $\delta = 0.03/3 = 0.01$.
2. Prendi $x_n = n + 1/n$ e $y_n = n$. Allora $x_n - y_n \to 0$, e $x_n^3 - y_n^3 = 3n + 3/n + 1/n^3 \ge 3$.
3. Sì, per il @thm:heine-cantor. Direttamente: $|1/x - 1/y| = |x - y|/(xy) \le 10^4 |x - y|$ per $x, y \in [0.01, 1]$, quindi funziona $\delta = 10^{-4}$ per $\varepsilon = 1$.
:::

::: answer chk:int-inverse
1. Per $x < y$, $x^3 < y^3$ e $x < y$, quindi $f(x) < f(y)$. L'immagine è un intervallo per il @cor:int-image-interval. Non è maggiorata, poiché $f(n) \ge n$, e non è minorata, poiché $f(-n) \le -n$, quindi è $\mathbb{R}$. L'inversa è continua per il @thm:continuous-inverse.
2. $f(1) = 2$ e $f(2) = 10$, quindi $f^{-1}(2) = 1$ e $f^{-1}(10) = 2$.
3. $f(x) = x$ per $x < \tfrac12$ e $f(x) = x + 1$ per $x \ge \tfrac12$. La sua immagine $[0, \tfrac12) \cup [\tfrac32, 2]$ non è un intervallo.
:::

## Esercizi

::: solution exr:int-roots-intervals
1. $f(x) = x^3 + x - 1$ ha $f(0) = -1$ e $f(1) = 1$. Allora $f(0.5) = -0.375$ e $f(0.75) = 0.171875$, quindi una radice sta in $[0.5, 0.75]$.
2. $g(x) = x^4 - x - 1$ ha $g(1) = -1$ e $g(2) = 13$.
3. $h(x) = x^2 - \sqrt{x + 1}$ è continua su $[1, 2]$ per il @thm:composition-continuous, con $h(1) = 1 - \sqrt2 < 0$ e $h(2) = 4 - \sqrt3 > 0$.

In ogni caso il @thm:intermediate-value fornisce la soluzione.
:::

::: solution exr:int-bisection-steps
1. Serve $2^{-n} \le 10^{-6}$, cioè $2^n \ge 10^6$. Poiché $2^{19} = 524288$ e $2^{20} = 1048576$, la risposta è 20. Per $10^{-12}$ la risposta è 40, poiché $2^{39} \approx 5.5 \times 10^{11}$ e $2^{40} \approx 1.1 \times 10^{12}$.
2. $1.5^2 = 2.25 < 3$ dà $[1.5, 2]$; $1.75^2 = 3.0625 > 3$ dà $[1.5, 1.75]$; $1.625^2 = 2.640625 < 3$ dà $[1.625, 1.75]$; $1.6875^2 = 2.84765625 < 3$ dà $[1.6875, 1.75]$. Gli intervalli si avvicinano a $\sqrt3 = 1.7320\dots$.
:::

::: solution exr:int-fixed-check
1. Per $0 \le x \le 1$ i valori stanno in $[\tfrac14, \tfrac34]$, quindi la proposizione si applica. L'equazione $x^2/2 - x + \tfrac14 = 0$ ha le radici $1 \pm 1/\sqrt2$, e solo $1 - 1/\sqrt2 \approx 0.293$ sta in $[0, 1]$.
2. Si applica. L'unico punto fisso è $\tfrac12$.
3. Non si applica, poiché $f(1) = \tfrac32$. Non c'è alcun punto fisso: $x^2 - x + \tfrac12 = (x - \tfrac12)^2 + \tfrac14 > 0$.
4. Si applica. I punti fissi sono 0 e 1, le soluzioni di $\sqrt x = x$.
:::

::: solution exr:int-evt-which
1. Il massimo 1 è in 0, e il minimo $-1$ è in $-2$. Il teorema si applica.
2. Poiché $1 + x^2 \ge 2x$, i valori sono al massimo $\tfrac12$, che è il valore in 1: il massimo. I valori sono almeno 0, che è il valore in 0: il minimo. Entrambi esistono, benché l'intervallo non sia limitato.
3. Il minimo 0 è in 0, 1 e 2. A sinistra di 1 e di 2 i valori si avvicinano a 1 dal basso, senza mai raggiungerlo, quindi non c'è massimo. La funzione non è continua in 1 e in 2.
4. Il massimo 1 è in 1. I valori $1/x$ sono positivi e tendono a 0, quindi non c'è minimo. L'intervallo non è limitato.
:::

::: solution exr:int-odd-degree-bound
Dividi per 2: $x^3 - 3.5x + 15$. Allora $S = 0 + 3.5 + 15 = 18.5$ e $M = 37$. Si ottiene $p(37) = 101077 > 0$ e $p(-37) = -101017 < 0$. Poiché $p(-3) = -3$ e $p(-2) = 28$, una radice sta in $(-3, -2)$. Per $x^2 + 1$ la stima dà $x^2(1 + r(x)) > 0$ per $|x| \ge M$ da entrambe le parti, perché $(-M)^2 > 0$. Non c'è cambio di segno.
:::

::: solution exr:int-onto-coincidence
Poiché $g$ è suriettiva, esistono $s, t \in [0, 1]$ con $g(s) = 0$ e $g(t) = 1$. Sia $h = f - g$, che è continua. Allora $h(s) = f(s) \ge 0$ e $h(t) = f(t) - 1 \le 0$. Il @thm:intermediate-value sull'intervallo tra $s$ e $t$ fornisce un $c$ con $h(c) = 0$. Se $g$ non è suriettiva, la conclusione può essere falsa: $f(x) = 0$ e $g(x) = \tfrac12$ non si incontrano mai.
:::

::: solution exr:int-sqrt-uniform
1. Sia $x \ge y \ge 0$. Elevando al quadrato si vede che $\sqrt y + \sqrt{x - y} \ge \sqrt x$: il quadrato del membro di sinistra è $y + 2\sqrt{y(x - y)} + x - y \ge x$. Quindi $\sqrt x - \sqrt y \le \sqrt{x - y}$, e $\sqrt x - \sqrt y \ge 0$.
2. Se $|x - y| < \varepsilon^2$, allora $|\sqrt x - \sqrt y| \le \sqrt{|x - y|} < \varepsilon$.
3. Prendi $y = 0$ e $x = 1/n^2$. Allora $|\sqrt x - \sqrt y| = 1/n$ e $K|x - y| = K/n^2$. La disuguaglianza $1/n \le K/n^2$ non vale per $n > K$.
:::

::: solution exr:int-bisection-cubic
1. Serve $2^{-n} \le 10^{-10}$. Poiché $2^{33} \approx 8.6 \times 10^9$ e $2^{34} \approx 1.7 \times 10^{10}$, la previsione è di 34 passi, e `FindRoot` ne riporta 34.
2. L'intervallo finale è $[1.324717957235\dots, 1.324717957293\dots]$, di lunghezza $2^{-34} \approx 5.8 \times 10^{-11}$. Il punto medio $1.3247179572645$ dista da una radice meno di $2^{-35} \approx 2.9 \times 10^{-11}$. La radice è $1.3247179572447\dots$.
3. Per $0 \le x < 1$, $x^3 \le x$, quindi $f(x) \le -1$. Per $-1 \le x < 0$, $x^3 - x = |x|(1 - x^2) < 1$, poiché entrambi i fattori sono al massimo 1 e non sono entrambi 1. Per $x < -1$, $x^3 - x = x(x^2 - 1) < 0$. Quindi $f(x) < 0$ per $x < 1$. Per $1 \le y < x$, $f(x) - f(y) = (x - y)(x^2 + xy + y^2 - 1) > 0$, poiché $x^2 + xy + y^2 \ge 3$. Quindi $f$ ha al massimo una radice in $[1, \infty)$ e nessuna sotto 1.
4. I due estremi devono differire al massimo di $10^{-17}$, ma due numeri `float64` diversi in $[1, 2]$ differiscono almeno di $2^{-52}$. Il programma si ferma a due numeri contigui, con la seconda regola di arresto.
:::

::: solution exr:int-uniform-sequences
1. Uniformemente continua: $|x^3 - y^3| = |x - y|\,|x^2 + xy + y^2| \le 12|x - y|$ su $[-2, 2]$, quindi $\delta = \varepsilon/12$.
2. Non uniformemente continua: $x_n = 1/n$ e $y_n = 1/(n + 1)$ danno $|f(x_n) - f(y_n)| = 2n + 1 \ge 3$.
3. Uniformemente continua: $\left|\dfrac{x}{1 + x} - \dfrac{y}{1 + y}\right| = \dfrac{|x - y|}{(1 + x)(1 + y)} \le |x - y|$, quindi $\delta = \varepsilon$.
4. Uniformemente continua: la differenza è $\dfrac{|x - y|\,|x + y|}{(1 + x^2)(1 + y^2)}$, e $|x| \le \tfrac12(1 + x^2)$ dà $|x + y| \le (1 + x^2)(1 + y^2)$. Quindi funziona $\delta = \varepsilon$.
:::

::: solution exr:int-images
1. $f(x) = \min(1, |4x - 1|)$ è continua su $(0, 1)$, con $f(\tfrac14) = 0$ e $f(x) = 1$ per $x \ge \tfrac12$; i suoi valori appartengono a $[0, 1]$, quindi per il @cor:int-image-interval l'immagine è $[0, 1]$. La funzione $4x(1 - x)$ assume valori in $(0, 1]$, il valore 1 in $\tfrac12$, e valori vicini a 0 per $x$ vicino a 0; per il @cor:int-image-interval l'immagine è $(0, 1]$.
2. $f(x) = \dfrac{2x - 1}{x(1 - x)}$. È continua su $(0, 1)$. Tende a $-\infty$ per $x \to 0^+$ e a $\infty$ per $x \to 1^-$, quindi l'immagine è un intervallo non limitato da nessuna delle due parti, cioè $\mathbb{R}$.
3. Per il @cor:int-image-closed l'immagine di $[0, 1]$ è un intervallo chiuso e limitato $[m, M]$. Né $(0, 1)$ né $\mathbb{R}$ sono di questa forma.
:::

::: solution exr:int-uniform-pieces
1. Sia $\varepsilon > 0$, e siano $\delta_1$ e $\delta_2$ validi per $\varepsilon/2$ su $[a, b]$ e su $[b, c]$. Poni $\delta = \min(\delta_1, \delta_2)$, e sia $|x - y| < \delta$ con $x < y$. Se i due punti stanno nello stesso pezzo, la stima è immediata. Se $x \le b \le y$, allora $|x - b| < \delta$ e $|b - y| < \delta$, quindi $|f(x) - f(y)| \le |f(x) - f(b)| + |f(b) - f(y)| < \varepsilon$.
2. Per il @thm:heine-cantor, $f$ è uniformemente continua su $[0, 1]$. Il ragionamento del punto 1 vale allo stesso modo per $[0, 1]$ e $[1, \infty)$.
3. $\sqrt x$ è continua su $[0, \infty)$. Su $[1, \infty)$, $|\sqrt x - \sqrt y| = |x - y|/(\sqrt x + \sqrt y) \le \tfrac12|x - y|$, quindi è uniformemente continua lì. Il punto 2 dà il risultato.
:::

::: hint exr:int-injective-path
Per il punto 1, i due argomenti di $f$ sono punti di $I$, poiché $I$ è un intervallo, e la loro differenza è $(1 - t)(x' - x) + t(y' - y) > 0$. Quindi sono distinti, e l'iniettività dà $g(t) \ne 0$. Per il punto 2, se $g(0)$ e $g(1)$ avessero segni opposti, il @thm:intermediate-value fornirebbe uno zero di $g$. Per il punto 3, fissa una coppia $x < x'$; allora tutte le coppie hanno lo stesso segno di $f(y') - f(y)$.
:::

::: hint exr:int-exactly-twice
Supponiamo che $f$ assuma ogni valore esattamente due volte. Prendi $a < b$ con $f(a) = f(b) = y$. Allora $f(x) \ne y$ su $(a, b)$, quindi lì $f - y$ ha segno costante; se si sostituisce $f$ con $-f$ l'ipotesi resta vera, quindi puoi supporre $f > y$. Per il @thm:extreme-value $f$ ha un massimo $M > y$ su $[a, b]$. Se $M$ è assunto due volte in $(a, b)$, in $c_1 < c_2$, i valori appena minori di $M$ sono assunti in $(a, c_1)$, $(c_1, c_2)$ e $(c_2, b)$. Se $M$ è assunto una sola volta in $[a, b]$, in $c$, è assunto un'altra volta in un punto $d$ fuori da $[a, b]$; supponi $d > b$. Allora i valori appena minori di $M$ sono assunti in $(a, c)$, $(c, b)$ e $(b, d)$. In entrambi i casi si ottiene un valore assunto tre volte. Per tre volte funziona uno zigzag: una funzione continua, lineare su ogni $[k, k + 1]$, con valori opportuni nei numeri interi.
:::

::: hint exr:int-periodic
Ogni valore di $f$ è un valore su $[0, 1]$, poiché $f(x) = f(x - \lfloor x \rfloor)$. Applica il @thm:extreme-value su $[0, 1]$. Per la continuità uniforme, usa il @thm:heine-cantor su $[0, 2]$ con un $\delta \le 1$. Se $|x - y| < \delta$, trasla entrambi i punti di un intero in modo che il più piccolo stia in $[0, 1]$; allora entrambi stanno in $[0, 2]$.
:::

::: hint exr:int-monotone-ivp
Per la @prop:cont-monotone-one-sided, $f$ ha limiti laterali in ogni punto $c$, con $f(c^-) \le f(c) \le f(c^+)$. Se $f(c^-) < f(c^+)$, allora nessun valore di $f$ sta negli intervalli aperti $(f(c^-), f(c))$ e $(f(c), f(c^+))$, ma uno di essi è non vuoto e sta tra due valori di $f$. A un estremo di $I$ usa un solo lato. Per la seconda parte, $f^{-1}$ è crescente, e la sua immagine è l'intervallo $I$.
:::

::: hint exr:int-uc-extension
Per il punto 1, prendi il $\delta$ che corrisponde a $\varepsilon$; poiché $(x_n)$ è una successione di Cauchy, $|x_m - x_n| < \delta$ per $m, n$ grandi. Per il punto 2, unisci due successioni in una alternando i loro termini; la successione unita tende ad $a$, quindi i suoi valori convergono, e i due limiti coincidono. Poi usa il @thm:sequential-criterion. Per il punto 3, un'implicazione è il punto 2 ai due estremi, e l'altra è il @thm:heine-cantor su $[a, b]$. La funzione $1/x$ non ha limite finito per $x \to 0^+$.
:::

::: hint exr:int-universal-chord
Per il punto 1, sia $g(x) = f(x + \tfrac1n) - f(x)$ su $[0, 1 - \tfrac1n]$. La somma $g(0) + g(\tfrac1n) + \dots + g(\tfrac{n-1}{n})$ è telescopica e vale $f(1) - f(0) = 0$. Quindi o un termine è 0, o due termini hanno segni opposti, e il @thm:intermediate-value si applica tra loro. Per il punto 2, $\sin^2$ ha periodo $\pi$, quindi $\sin^2(\pi(x + h)/h) = \sin^2(\pi x/h)$, e $f(x + h) - f(x) = -h \sin^2(\pi/h)$. Questo non è 0, poiché $1/h$ non è un intero. Il risultato è di Paul Lévy [@levy1934]; vedi anche [@boas1996].
:::
