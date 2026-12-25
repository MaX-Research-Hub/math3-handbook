---
title: Soluzioni
source: content/N1-calculus/05-continuity/solutions.md
source_hash: "2399e2b0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cont-function-limits
1. $|(5 - 3x) - (-7)| = 3|x - 4|$, quindi funziona $\delta = \varepsilon/3$, e con $\varepsilon = 0.03$ si ottiene $\delta = 0.01$.
2. Il limite da sinistra è $-1$, poiché $|x|/x = -1$ per $x < 0$. Il limite da destra è $1$. Sono diversi, quindi il limite non esiste (@prop:cont-two-sides).
3. $\left|\dfrac{x}{x + 3} - 1\right| = \dfrac{3}{x + 3}$ per $x > -3$. Questa quantità è minore di $0.01$ quando $x + 3 > 300$, quindi funziona $M = 297$.
:::

::: answer chk:cont-sequential
1. Lungo $x_n = 1/n$ i valori sono $1$, e lungo $y_n = -1/n$ sono $-1$. Per il @cor:cont-no-limit-test il limite non esiste.
2. La successione $3 + (-1)^n/n$ tende a 3 e non è mai uguale a 3, quindi $f(3 + (-1)^n/n) \to 9$.
3. La definizione considera solo gli $x$ con $0 < |x - a|$, quindi il valore $f(a)$ non deve entrarvi. Senza la condizione $x_n \ne a$ il criterio non funzionerebbe: per $f(x) = 0$ con $x \ne 0$ e $f(0) = 1$ il limite in 0 è 0, ma la successione costante $x_n = 0$ dà $f(x_n) = 1$. La dimostrazione usa $x_n \ne a$ per ottenere $0 < |x_n - a|$.
:::

::: answer chk:cont-limit-algebra
1. Per $x \ne -1$, $\dfrac{x^2 + 3x + 2}{x + 1} = x + 2$, quindi il limite è 1. Il secondo ha un denominatore con limite $2 \ne 0$, quindi la regola del quoziente dà $10/2 = 5$.
2. Dividi per $x^3$: $\dfrac{2 - 1/x^2}{5 + 4/x} \to \dfrac25$. Dividi per $x^2$: $\dfrac{1/x + 1/x^2}{1 + 1/x^2} \to 0$.
3. Sia $f(x) = g(x) = 1$ per $x \ge 0$ e $-1$ per $x < 0$. Nessuna delle due ha un limite in 0, ma $f(x) g(x) = 1$ per ogni $x$.
:::

::: answer chk:cont-continuity
1. $|x^2 - 9| = |x - 3|\,|x + 3|$, e $|x - 3| < 1$ dà $|x + 3| < 7$. Quindi funziona $\delta = \min(1, 0.1/7) = 1/70$.
2. In ogni $a$ con $a^2 \ne 4$, cioè $a \ne \pm 2$, per la @prop:polynomials-continuous, che usa la parte sul quoziente del @thm:continuity-algebra. In $\pm 2$ la funzione non è definita.
3. La successione $x_n = -1/n$ tende a 0, e $H(x_n) = 0$ per ogni $n$, quindi $H(x_n)$ non tende a $H(0) = 1$.
:::

::: answer chk:cont-discontinuities
1. Per $f$ i limiti laterali sono $-1$ e $1$: un salto di 2. Per $x \ne 0$, $g(x) = |x|$, quindi il limite in 0 è 0, ma $g(0) = 1$: una discontinuità eliminabile.
2. Su $[0, 2]$ la funzione è discontinua in $\tfrac12$, $1$ e $\tfrac32$, ognuna con un salto di 1. All'estremo 2 il limite da sinistra è 3 e il valore è 4, quindi anche lì è discontinua.
3. No. Se il limite in $a$ esiste, allora $f(a^-) = f(a^+)$, e $f(a)$ è compreso tra i due, quindi coincide con il limite e $f$ è continua in $a$.
:::

::: answer chk:cont-gallery
1. $T(0.75) = T(\tfrac34) = \tfrac14$. Ridotta ai minimi termini, $\tfrac69 = \tfrac23$, quindi $T(\tfrac69) = \tfrac13$. $\sqrt2 - 1$ è irrazionale, quindi $T(\sqrt2 - 1) = 0$.
2. I valori maggiori o uguali a $\tfrac14$ si hanno nelle frazioni con $q \le 4$. Le più vicine a $0.7071$ sono $\tfrac23 \approx 0.6667$ e $\tfrac34 = 0.75$, alle distanze $0.0404$ e $0.0429$. Quindi funziona $\delta = 0.04$.
3. In 0, sì: $0 \le x^2 D(x) \le x^2$, e la @prop:cont-squeeze dà il limite $0 = 0^2 D(0)$. In 1, no: i razionali $x_n \to 1$ danno valori $x_n^2 \to 1$, mentre gli irrazionali danno 0.
:::

## Esercizi

::: solution exr:cont-linear-limits
$|(3x - 1) - 5| = 3|x - 2|$, quindi per $0 < |x - 2| < \delta = \varepsilon/3$ la distanza è minore di $\varepsilon$. Per $\varepsilon = 0.01$ funziona $\delta = 0.0033$. Allo stesso modo $|(4 - 2x) - 6| = 2|x + 1|$, e funziona $\delta = \varepsilon/2$, cioè $0.005$ per $\varepsilon = 0.01$.
:::

::: solution exr:cont-quadratic-limit
$|x^2 - 9| = |x - 3|\,|x + 3|$. Se $|x - 3| < 1$, allora $2 < x < 4$ e $|x + 3| < 7$. Dato $\varepsilon > 0$, poni $\delta = \min(1, \varepsilon/7)$. Per $0 < |x - 3| < \delta$ si ottiene $|x^2 - 9| < 7\delta \le \varepsilon$. Per $\varepsilon = 0.1$, $\delta = 1/70 \approx 0.0143$. In $x = 3 + 1/70$ si ha $x^2 - 9 = 6/70 + 1/4900 \approx 0.0859$, e in $x = 3 - 1/70$ si ha $9 - x^2 = 6/70 - 1/4900 \approx 0.0855$. Entrambi sono minori di $0.1$.
:::

::: solution exr:cont-rational-limit
$\left|\dfrac{1}{x + 1} - \dfrac12\right| = \dfrac{|x - 1|}{2|x + 1|}$. Se $|x - 1| < 1$, allora $x + 1 > 1$, e l'espressione è minore di $|x - 1|/2$. Quindi funziona $\delta = \min(1, 2\varepsilon)$. Per il secondo limite, $\dfrac{x^2 - 4}{x - 2} = x + 2$ per $x \ne 2$, e $|(x + 2) - 4| = |x - 2|$, quindi funziona $\delta = \varepsilon$.
:::

::: solution exr:cont-one-sided-compute
1. $-1$ da sinistra e $1$ da destra; nessun limite.
2. In 2: $1$ da sinistra e $2$ da destra; nessun limite. In $2.5$ la funzione vale la costante 2 su $(2, 3)$, quindi entrambi i limiti laterali sono 2 e il limite è 2.
3. Per $x > 0$ la funzione è $x + 1$, e per $x < 0$ è $-(x + 1)$. I limiti laterali sono $1$ e $-1$; nessun limite.
4. Ha senso solo il limite da destra, ed è 0, perché $\sqrt{x - 1} < \varepsilon$ per $1 \le x < 1 + \varepsilon^2$. Poiché il dominio non ha punti a sinistra di 1, anche la @def:function-limit dà $\lim_{x \to 1} \sqrt{x - 1} = 0$.
:::

::: solution exr:cont-infinity-compute
Per $x > 1$, $\left|\dfrac{3x + 2}{x - 1} - 3\right| = \dfrac{5}{x - 1}$, che è minore di $\varepsilon$ quando $x > 1 + 5/\varepsilon$. Quindi funziona $M = 1 + 5/\varepsilon$, e con $\varepsilon = 0.01$ si ottiene $M = 501$. Poi, $\dfrac{x^2}{x^2 + 1} = \dfrac{1}{1 + 1/x^2} \to 1$. Infine, $\dfrac{x^3 + 1}{2x^3 - x} = \dfrac{1 + 1/x^3}{2 - 1/x^2} \to \dfrac12$ per $x \to -\infty$.
:::

::: solution exr:cont-classify-ex
1. In ogni intero $n$ il limite da sinistra è 1 e quello da destra è $0 = f(n)$: un salto di $-1$. È continua altrove.
2. Per $x \ne 3$ la funzione vale $x + 3$, con limite 6 in 3, ma $f(3) = 0$: una discontinuità eliminabile.
3. In 1 la funzione non è limitata né da un lato né dall'altro, quindi nessuno dei due limiti laterali esiste: una discontinuità essenziale.
4. Entrambi i pezzi sono polinomi, e in 1 entrambi i limiti laterali sono 1, uguali a $f(1) = 1$. Quindi $f$ è continua ovunque, senza discontinuità.
:::

::: solution exr:cont-one-point
In 0, $|f(x) - f(0)| = |f(x)| \le |x|$, quindi funziona $\delta = \varepsilon$. Sia $a \ne 0$. Per il @thm:reals-rationals-dense e l'@ex:cont-sequential-no-limit esistono razionali $x_n \to a$ e irrazionali $y_n \to a$. Allora $f(x_n) = x_n \to a$ e $f(y_n) = 0$. Poiché $a \ne 0$, al massimo uno di questi limiti coincide con $f(a)$, e il @cor:cont-sequential mostra che $f$ non è continua in $a$. La funzione $(x - 1)(x - 2) D(x)$, con $D$ la funzione di Dirichlet, è continua esattamente in 1 e 2, con lo stesso ragionamento.
:::

::: solution exr:cont-sequential-infinity
Supponiamo che $\lim_{x \to \infty} f(x) = L$ e sia $x_n \to \infty$. Dato $\varepsilon$, prendi $M$ dalla definizione. Poiché $x_n \to \infty$, esiste un $N$ tale che $x_n > M$ per $n \ge N$, e allora $|f(x_n) - L| < \varepsilon$. Viceversa, supponiamo che il limite non sia $L$. Allora per un certo $\varepsilon > 0$ nessun $M$ funziona, in particolare non $M = n$. Quindi per ogni $n$ esiste un punto $x_n > n$ nel dominio tale che $|f(x_n) - L| \ge \varepsilon$. Allora $x_n \to \infty$, ma $f(x_n)$ non tende a $L$. I punti $x_n$ si scelgono in questa seconda implicazione, uno per ogni $n$.
:::

::: solution exr:cont-max-min
Per due numeri $u$ e $v$, $\tfrac12(u + v + |u - v|)$ è il maggiore e $\tfrac12(u + v - |u - v|)$ il minore. Quindi $\max(f, g) = \tfrac12\big(f + g + |f - g|\big)$. La funzione $f - g$ è continua in $a$ per il @thm:continuity-algebra, $|f - g|$ per il @thm:composition-continuous e l'@ex:cont-sqrt, e la somma di nuovo per il @thm:continuity-algebra. Lo stesso vale per $\min(f, g) = \tfrac12\big(f + g - |f - g|\big)$.
:::

::: solution exr:cont-cancellation
1. La prima formula coincide con $\tfrac12$ a 6 cifre per $k$ da $6$ a $11$; per $k$ più piccolo è il valore esatto a differire da $\tfrac12$ (è $0.48809$ per $k = 1$). Per $k = 12$ dà $0.500044$, per $k = 15$ dà $0.444$ e per $k \ge 16$ dà 0.
2. Il numero $1 + 10^{-k}$ viene arrotondato al numero `float64` più vicino, con un errore fino a circa $10^{-16}$. La differenza $\sqrt{1 + x} - 1 \approx x/2$ è quindi nota solo con un errore assoluto di circa $10^{-16}$, che corrisponde a un errore relativo di circa $10^{-16}/x$. Per $x = 10^{-12}$ questo vale $10^{-4}$. Per $x = 10^{-16}$ la somma $1 + x$ viene arrotondata a 1 e la differenza è 0.
3. Per $x \ne 0$ le due formule sono uguali (@ex:cont-limit-algebra) e la seconda tende a $1/(1 + 1) = \tfrac12$, poiché $\sqrt{1 + x} \to 1$ per l'@ex:cont-sqrt e il @thm:composition-continuous. La seconda formula somma due numeri positivi ed esegue una divisione, quindi ogni passo ha un piccolo errore relativo, e il risultato è preciso fino alle ultime cifre per ogni $k$.
:::

::: solution exr:cont-lipschitz
Dato $\varepsilon > 0$, poni $\delta = \varepsilon/K$ (qualsiasi $\delta$ se $K = 0$). Per $|x - a| < \delta$ si ha $|f(x) - f(a)| \le K|x - a| < \varepsilon$. Il $\delta$ non dipende da $a$. Per $|x|$, $K = 1$ per la disuguaglianza $\big||x| - |y|\big| \le |x - y|$. Per $\sqrt{x^2 + 1}$,
$$ \left|\sqrt{x^2 + 1} - \sqrt{y^2 + 1}\right| = \frac{|x - y|\,|x + y|}{\sqrt{x^2 + 1} + \sqrt{y^2 + 1}} \le |x - y| , $$
perché $|x + y| \le |x| + |y|$ è minore del denominatore. Quindi $K = 1$. Per $1/x$ su $[1, \infty)$, $|1/x - 1/y| = |x - y|/(xy) \le |x - y|$, quindi $K = 1$.
:::

::: solution exr:cont-limit-composition
Sia $\varepsilon > 0$. La continuità di $f$ in $b$ dà un $\eta > 0$ tale che $|f(y) - f(b)| < \varepsilon$ per $|y - b| < \eta$. Il limite di $g$ dà un $\delta > 0$ tale che $|g(x) - b| < \eta$ per $0 < |x - a| < \delta$. Per tali $x$ si ha $|f(g(x)) - f(b)| < \varepsilon$. Questo copre anche i punti con $g(x) = b$, perché la continuità in $b$ include il caso $y = b$. Quindi $\lim_{x \to 0} \sqrt{4 + x^2} = \sqrt4 = 2$, e da $\dfrac{9x + 1}{x + 2} \to 9$ si ottiene il limite $\sqrt9 = 3$. Nel @pit:cont-limit-of-composition la funzione esterna non è continua in 0, quindi il risultato non si applica.
:::

::: hint exr:cont-monotone-jumps
Per la parte 1, scegli i punti $t_0 = a < c_1 < t_1 < c_2 < \dots < c_k < t_k = b$. Per la @prop:cont-monotone-one-sided, $j_i \le f(t_i) - f(t_{i-1})$, e la somma è telescopica. Per la parte 2, se più salti fossero maggiori di $1/n$, la parte 1 non varrebbe per essi. Per la parte 3, le discontinuità in $(a, b)$ sono l'unione, al variare di $n$, di insiemi finiti, quindi si possono elencare. Un intervallo aperto è l'unione di un'infinità numerabile di intervalli chiusi $[a_k, b_k]$.
:::

::: hint exr:cont-additive
Per la parte 1, poni $x = y = 0$, poi $y = -x$, poi usa l'induzione su $n$. Per la parte 2, scrivi $c = f(1) = f(q \cdot \tfrac1q) = q f(\tfrac1q)$. Per la parte 3, prendi razionali $r_n \to x$. Allora $f(r_n) = c r_n \to cx$, e per il @cor:cont-sequential anche $f(r_n) \to f(x)$.
:::

::: hint exr:cont-jumps-at-rationals
Le somme parziali della serie sono al massimo $\sum 2^{-n} = 1$, quindi la serie converge per il Capitolo 4. Per $x < y$, $f(y) - f(x)$ è la somma dei $2^{-n}$ sugli $n$ con $x \le r_n < y$. Fissa $N$. Intorno a un punto $c$ c'è un intervallo che non contiene nessuno degli $r_1, \dots, r_N$, forse tranne $c$ stesso. Su di esso, la somma sugli altri $n$ è al massimo $\sum_{n > N} 2^{-n} = 2^{-N}$.
:::

::: hint exr:cont-doubling
Applica l'equazione $n$ volte per ottenere $f(x) = f(x/2^n)$, e passa al limite per $n \to \infty$ con il @cor:cont-sequential. Senza continuità il risultato non vale: poni $f(x) = 1$ quando $x = 2^k$ per un intero $k$, e $f(x) = 0$ altrimenti.
:::

::: hint exr:cont-thomae-volterra
Nella parte 3, ogni $G_n$ contiene tutti i razionali, e la parte 2 mostra che contiene un intervallo aperto attorno a ciascuno di essi. Costruisci $I_n$ dentro $I_{n-1}$: l'interno di $I_{n-1}$ contiene un razionale, quindi contiene un intervallo aperto dentro $G_n$, e un intervallo chiuso dentro quest'ultimo che esclude $r_n$. Un punto che appartiene a tutti gli $I_n$ è buono per ogni $n$, quindi $f$ è continua lì, ma non coincide con nessuno degli $r_n$, quindi è irrazionale.
:::
