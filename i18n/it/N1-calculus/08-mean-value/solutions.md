---
title: Soluzioni
source: content/N1-calculus/08-mean-value/solutions.md
source_hash: "3476f361"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mvt-fermat
1. $f'(x) = 3x^2 - 3$, con il punto critico 1 in $(0, 2)$. I valori sono $f(0) = 0$, $f(1) = -2$ e $f(2) = 2$. Il valore massimo è 2, in 2, e il valore minimo è $-2$, in 1.
2. $f'(x) = 4x^3 - 4x = 4x(x - 1)(x + 1)$, con i punti critici $-1$, 0 e 1. Poiché $f(x) + 1 = (x^2 - 1)^2 \ge 0$, la funzione ha un minimo, anche globale, in $-1$ e in 1, con valore $-1$. Per $|x| < \sqrt2$ si ha $f(x) = x^2(x^2 - 2) \le 0 = f(0)$, quindi 0 è un massimo locale.
3. Il teorema di Fermat richiede un intervallo aperto attorno a $c$ nel dominio, e 1 è un estremo di $[0, 1]$. La dimostrazione usa punti da entrambi i lati di $c$.
:::

::: answer chk:mvt-rolle
1. Il polinomio è continuo e derivabile, e $f(0) = 0 = f(2)$. Allora $f'(x) = 2x - 2$ è nullo solo in $c = 1$.
2. Sia $f(x) = x^3 + 2x + 1$. Allora $f(-1) = -2 < 0 < 1 = f(0)$, quindi il @thm:intermediate-value dà una radice in $(-1, 0)$. Poiché $f'(x) = 3x^2 + 2 > 0$, per il teorema di Rolle c'è al massimo una radice.
3. Per $x \ne 0$, $f'(x) = -\tfrac23 x^{-1/3} \ne 0$. In 0 il rapporto è $-h^{2/3}/h = -h^{-1/3}$, che non è limitato, quindi $f'(0)$ non esiste. Quindi un tale $c$ non esiste; l'ipotesi non soddisfatta è la derivabilità su $(-1, 1)$.
:::

::: answer chk:mvt-mean-value
1. La pendenza della corda è $(27 - 0)/3 = 9$, e $3c^2 = 9$ dà $c = \sqrt3$, l'unica soluzione in $(0, 3)$.
2. Per $x > 0$ il teorema di Lagrange applicato a $\sqrt{1 + t}$ su $[0, x]$ dà $\sqrt{1 + x} - 1 = x/\big(2\sqrt{1 + c}\big)$ con $0 < c < x$. Poiché $\sqrt{1 + c} > 1$, questo è minore di $x/2$.
3. Sia $f(t)$ la distanza in chilometri dopo $t$ ore, su $[0, \tfrac76]$. La velocità media è $100/\tfrac76 = \tfrac{600}7 > 85.7$. Per il teorema di Lagrange, $f'(c) = \tfrac{600}7$ in un certo istante $c$.
:::

::: answer chk:mvt-consequences
1. La derivata $3x^2 + 1$ è positiva, quindi la funzione è strettamente crescente per la @prop:derivative-sign-monotone.
2. $f'(x) = 3x^2 - 12 = 3(x - 2)(x + 2)$. La funzione cresce su $(-\infty, -2]$ e su $[2, \infty)$, e decresce su $[-2, 2]$. Ha un massimo locale $f(-2) = 16$ e un minimo locale $f(2) = -16$.
3. $(x^2 + x)' = 2x + 1$, quindi per il @cor:mvt-same-derivative $f(x) = x^2 + x + C$, e $f(0) = 3$ dà $f(x) = x^2 + x + 3$.
:::

::: answer chk:mvt-darboux
1. No. Su $[-1, 1]$ avremmo $f'(-1) = 0$ e $f'(1) = 1$, e per la @prop:darboux il valore $\tfrac12$ sarebbe assunto in un punto intermedio. Non è così.
2. Per $x > 0$ si ha $f'(x) = 3x^2$, e per $x < 0$ si ha $f'(x) = -3x^2$. Entrambe tendono a 0 per $x \to 0$, e $f$ è continua in 0. Per la @prop:mvt-derivative-limit da ciascun lato, $f'(0) = 0$.
3. Il valore 0 è strettamente compreso tra $f'(0) = -1$ e $f'(2) = 3$. Applica la @prop:darboux su $[0, 2]$.
:::

::: answer chk:mvt-lhopital
1. Il rapporto delle derivate è $\tfrac13 (1 + x)^{-2/3}$, che tende a $\tfrac13$.
2. Il rapporto delle derivate è $4x^3/(3x^2)$, che tende a $\tfrac{32}{12} = \tfrac83$.
3. Sia $f(x) = (1 + x)^{1/2} - 1 - x/2 + x^2/8$ e $g(x) = x^3$. Allora $f'(x) = \tfrac12 (1 + x)^{-1/2} - \tfrac12 + \tfrac x4$, $f''(x) = -\tfrac14 (1 + x)^{-3/2} + \tfrac14$ e $f'''(x) = \tfrac38 (1 + x)^{-5/2}$. Le funzioni $f$, $f'$, $f''$ tendono a 0 in 0, e $g' = 3x^2$, $g'' = 6x$ non sono 0 per $x \ne 0$. L'ultimo rapporto $f'''/g''' = \tfrac38 (1 + x)^{-5/2}/6$ tende a $\tfrac1{16}$, e lo stesso vale per il primo.
:::

::: answer chk:mvt-convex
1. Sì. La derivata seconda è $12x^2 \ge 0$, quindi la funzione è convessa per la @prop:convex-second-derivative.
2. La derivata seconda è $6x$. Quindi $x^3 - 3x$ è convessa su $(0, \infty)$ e concava su $(-\infty, 0)$.
3. La disuguaglianza di Jensen per $x^2$ con i pesi $\tfrac13$ dà $\big((a + b + c)/3\big)^2 \le (a^2 + b^2 + c^2)/3$. Moltiplica per 9.
:::

::: answer chk:mvt-sketch
1. $f'(x) = 4x^3 - 12x^2 = 4x^2(x - 3)$, che è $\le 0$ per $x \le 3$ e $> 0$ per $x > 3$. Quindi $f$ decresce su $(-\infty, 3]$ e cresce su $[3, \infty)$, con il minimo $f(3) = -27$. Inoltre, $f''(x) = 12x^2 - 24x = 12x(x - 2)$. Quindi $f$ è convessa su $(-\infty, 0]$ e su $[2, \infty)$ e concava su $[0, 2]$, con i punti di flesso 0 e 2, dove $f(0) = 0$ e $f(2) = -16$. Per $x \to \pm\infty$, $f(x) \to \infty$.
2. No. Poiché $f(x) = x^3(x - 4)$, si ha $f(x) > 0$ per $x < 0$ e $f(x) < 0$ per $0 < x < 4$. Il punto 0 è un punto di infissione con tangente orizzontale.
:::

## Esercizi

::: solution exr:mvt-extrema-practice
1. $f'(x) = 3x^2 - 12x + 9 = 3(x - 1)(x - 3)$. I valori sono $f(0) = 0$, $f(1) = 4$, $f(3) = 0$ e $f(4) = 4$. Il valore massimo è 4, in 1 e in 4, e quello minimo è 0, in 0 e in 3.
2. $f'(x) = 1 - 4/x^2$, che è 0 in 2. I valori sono $f(1) = 5$, $f(2) = 4$ e $f(4) = 5$. Il valore massimo è 5, in 1 e in 4, e quello minimo è 4, in 2.
3. Su $(-1, 1)$, $f'(x) = \sqrt{1 - x^2} - x^2/\sqrt{1 - x^2} = (1 - 2x^2)/\sqrt{1 - x^2}$, che è 0 in $\pm 1/\sqrt2$. I valori sono $f(\pm 1/\sqrt2) = \pm\tfrac12$ e $f(\pm 1) = 0$. Il valore massimo è $\tfrac12$, in $1/\sqrt2$, e quello minimo è $-\tfrac12$, in $-1/\sqrt2$.
:::

::: solution exr:mvt-rolle-practice
1. $f(1) = 0 = f(3)$ e $f'(x) = 2x - 4$, quindi $c = 2$.
2. La corda ha pendenza $(6 - 0)/2 = 3$, e $3c^2 - 1 = 3$ dà $c = 2/\sqrt3 \approx 1.155$.
3. La corda ha pendenza $(\tfrac13 - 1)/2 = -\tfrac13$, e $-1/c^2 = -\tfrac13$ dà $c = \sqrt3$.
4. La corda ha pendenza $(2 - 1)/3 = \tfrac13$, ma $f'$ vale $-1$ oppure $1$. Non esiste nessun $c$. Il teorema non si applica, poiché $|x|$ non è derivabile in $0 \in (-1, 2)$.
:::

::: solution exr:mvt-bounds
1. Su $[1, \infty)$ la derivata $1/(2\sqrt x)$ è al massimo $\tfrac12$. Applica la @prop:mvt-lipschitz con $M = \tfrac12$.
2. Il teorema di Lagrange applicato a $\sqrt[3]{x}$ su $[27, 28]$ dà $\sqrt[3]{28} - 3 = \tfrac13 c^{-2/3}$ con $27 < c < 28$. Qui $9 = 27^{2/3} < c^{2/3} < 28^{2/3} < 64^{2/3} = 16$. Quindi $\tfrac1{48} < \tfrac13 c^{-2/3} < \tfrac1{27}$.
3. Per $x \ne y$ esiste un $c$ tra i due con $|\sin x - \sin y| = |\cos c|\,|x - y| \le |x - y|$.
:::

::: solution exr:mvt-monotone-practice
1. $f'(x) = 3x^2 - 6x - 9 = 3(x - 3)(x + 1)$. La funzione cresce su $(-\infty, -1]$ e su $[3, \infty)$ e decresce su $[-1, 3]$, con un massimo locale $f(-1) = 6$ e un minimo locale $f(3) = -26$.
2. $f'(x) = 4x^3 - 16x = 4x(x - 2)(x + 2)$. La funzione decresce su $(-\infty, -2]$ e su $[0, 2]$ e cresce su $[-2, 0]$ e su $[2, \infty)$. Ha minimi locali $f(\pm 2) = -16$ e un massimo locale $f(0) = 0$.
3. $f'(x) = (4 - x^2)/(x^2 + 4)^2$. La funzione decresce su $(-\infty, -2]$ e su $[2, \infty)$ e cresce su $[-2, 2]$, con un minimo locale $f(-2) = -\tfrac14$ e un massimo locale $f(2) = \tfrac14$.
4. La derivata $5x^4 + 3x^2 + 1 \ge 1$ è positiva, quindi si applica la @prop:derivative-sign-monotone.
:::

::: solution exr:mvt-lhopital-practice
1. La regola dà $(3x^2 - 3)/(2x - 2)$, ancora della forma $0/0$, e una seconda volta $6x/2 \to 3$. Quindi il limite è 3. Come verifica, il rapporto è $(x - 1)^2(x + 2)/(x - 1)^2 = x + 2$.
2. Il rapporto tra le derivate è $\tfrac12 (1 + x)^{-1/2} + \tfrac12 (1 - x)^{-1/2}$, che tende a 1.
3. Il rapporto tra le derivate è $\tfrac13 x^{-2/3}$, che tende a $\tfrac13 \cdot \tfrac14 = \tfrac1{12}$.
4. Il rapporto tra le derivate è $3\cos 3x/(5\cos 5x)$, che tende a $\tfrac35$.
:::

::: solution exr:mvt-poly-roots
1. Per $n = 0$ il polinomio è una costante non nulla, senza radici. Supponi che l'enunciato valga per $n$ e sia $p$ di grado $n + 1$. Supponi che $p$ abbia $n + 2$ radici $r_0 < r_1 < \dots < r_{n+1}$. Per il @thm:rolle su ciascun $[r_{i-1}, r_i]$, la derivata $p'$ ha una radice in ciascuno dei $n + 1$ intervalli aperti $(r_{i-1}, r_i)$, e queste radici sono distinte. Ma $p'$ ha grado $n$, con coefficiente direttore $(n + 1)a \ne 0$ quando $a$ è il coefficiente direttore di $p$. Ciò contraddice l'enunciato per $n$.
2. Sia $f(x) = x^4 + 4x + c$. Allora $f'(x) = 4x^3 + 4 = 4(x + 1)(x^2 - x + 1)$, e $x^2 - x + 1 = (x - \tfrac12)^2 + \tfrac34 > 0$. Quindi $f'$ ha l'unica radice $-1$. Tre radici di $f$ darebbero due radici di $f'$ per il teorema di Rolle.
:::

::: solution exr:mvt-exp-unique
1. La funzione $f$ è continua, quindi $|f|$ ha un valore massimo $M$ su $[0, \tfrac12]$ per il @thm:extreme-value. Per $0 < x \le \tfrac12$, il teorema di Lagrange dà un $\xi \in (0, x)$ con $f(x) = f(x) - f(0) = f'(\xi) x = f(\xi) x$. Quindi $|f(x)| \le M \cdot \tfrac12$. Prendendo il massimo del membro di sinistra si ottiene $M \le M/2$, quindi $M = 0$.
2. Supponi che $f = 0$ su $[0, k/2]$. Su $[k/2, (k + 1)/2]$ lo stesso ragionamento, con $f(k/2) = 0$ al posto di $f(0) = 0$, dà $f = 0$ anche lì. Per induzione $f = 0$ su $[0, \infty)$. Su $[-\tfrac12, 0]$ il teorema dà $|f(x)| = |f(\xi)|\,|x| \le M/2$ nello stesso modo, e l'induzione verso sinistra dà $f = 0$ su $(-\infty, 0]$.
3. Se $f' = f$ e $g' = g$ con $f(0) = g(0)$, allora $h = f - g$ soddisfa $h' = h$ e $h(0) = 0$. Per il punto 2, $h = 0$.
:::

::: solution exr:mvt-inequalities
1. Sia $g(x) = 1 + \tfrac x2 - \sqrt{1 + x}$. Allora $g(0) = 0$ e $g'(x) = \tfrac12 - \tfrac1{2\sqrt{1 + x}} \ge 0$ per $x \ge 0$, quindi $g \ge 0$ su $[0, \infty)$. Sia $h(x) = \sqrt{1 + x} - 1 - \tfrac x2 + \tfrac{x^2}8$. Allora $h(0) = 0$, $h'(x) = \tfrac1{2\sqrt{1 + x}} - \tfrac12 + \tfrac x4$ con $h'(0) = 0$, e $h''(x) = \tfrac14 - \tfrac14 (1 + x)^{-3/2} \ge 0$ per $x \ge 0$. Quindi $h'$ cresce e $h' \ge 0$, e allora $h$ cresce e $h \ge 0$.
2. Il teorema di Lagrange applicato a $\sqrt x$ su $[a, b]$ dà $\sqrt b - \sqrt a = (b - a)/(2\sqrt c)$ con $a < c < b$, e $\sqrt a < \sqrt c < \sqrt b$.
3. Sia $g(x) = (1 + x)^r - 1 - rx$ su $(-1, \infty)$. Per il @cor:der-rational-power e la regola della catena, $g'(x) = r\big((1 + x)^{r - 1} - 1\big)$. Per $r = 1$, $g = 0$. Per $r > 1$ la funzione $t^{r - 1}$ ha derivata $(r - 1)t^{r - 2} > 0$ su $(0, \infty)$, quindi è strettamente crescente, con valore 1 in 1. Quindi $g' < 0$ su $(-1, 0)$ e $g' > 0$ su $(0, \infty)$, e $g(x) \ge g(0) = 0$.
:::

::: solution exr:mvt-cauchy-practice
1. Il teorema chiede $(8 - 1) \cdot 2c = (4 - 1) \cdot 3c^2$, cioè $14c = 9c^2$, quindi $c = \tfrac{14}9 \approx 1.556$.
2. Per $f$, $3c_1^2 = 7$ dà $c_1 = \sqrt{7/3} \approx 1.528$. Per $g$, $2c_2 = 3$ dà $c_2 = 1.5$. Dividendo $f(2) - f(1) = f'(c_1)$ per $g(2) - g(1) = g'(c_2)$ si ottiene $\tfrac73 = 3c_1^2/(2c_2)$. I due punti sono diversi, e con $c_1 = c_2 = c$ l'equazione $3c/2 = \tfrac73$ dà il punto $\tfrac{14}9$ del punto 1, che nessuno dei due teoremi separati fornisce.
:::

::: solution exr:mvt-convex-practice
1. $(x^4 - 6x^2)'' = 12x^2 - 12 = 12(x - 1)(x + 1)$. La funzione è convessa su $(-\infty, -1]$ e su $[1, \infty)$ e concava su $[-1, 1]$, con i punti di flesso $\pm 1$. Per $f(x) = 1/(1 + x^2)$, $f'(x) = -2x(1 + x^2)^{-2}$ e
$$ f''(x) = \frac{-2(1 + x^2) + 8x^2}{(1 + x^2)^3} = \frac{6x^2 - 2}{(1 + x^2)^3} . $$
Dunque $f$ è convessa per $|x| \ge 1/\sqrt3$ e concava su $[-1/\sqrt3, 1/\sqrt3]$, con i punti di flesso $\pm 1/\sqrt3$.
2. Sommando le disuguaglianze @eq:mvt-convex per $f$ e per $g$ si ottiene quella per $f + g$. Sia $m = \max(f, g)$ e $z = tx + (1 - t)y$. Allora $f(z) \le t f(x) + (1 - t) f(y) \le t m(x) + (1 - t) m(y)$, e lo stesso vale per $g(z)$. Quindi $m(z) \le t m(x) + (1 - t) m(y)$.
3. Sia $f(x) \ge f(c)$ per $|x - c| < \delta$, e sia $y \in I$. Per un $t \in (0, 1)$ abbastanza piccolo il punto $z = (1 - t)c + t y$ soddisfa $|z - c| < \delta$. Allora $f(c) \le f(z) \le (1 - t) f(c) + t f(y)$, quindi $t f(c) \le t f(y)$, e $f(c) \le f(y)$.
:::

::: solution exr:mvt-cancellation
1. In Python, con `math.sqrt`, i valori di $q(10^{-k})$ per $k = 1, \dots, 10$ sono circa $-0.119115$, $-0.124379$, $-0.124938$, $-0.124994$, $-0.1249997$, $-0.124941$, $-0.119205$, $-0.303874$, $41.37$ e $413.70$. I valori si avvicinano a $-0.125$ fino a $k = 5$, poi se ne allontanano.
2. Il valore calcolato di $\sqrt{1 + x}$ ha un errore assoluto di circa $10^{-16}$. La sottrazione tra i numeri quasi uguali $\sqrt{1 + x}$ e $1 + x/2$ conserva questo errore, e la divisione per $x^2 = 10^{-2k}$ lo moltiplica per $10^{2k}$. Quindi l'errore in $q$ è circa $10^{2k - 16}$: circa $10^{-4}$ per $k = 6$, $10^{-2}$ per $k = 7$, 1 per $k = 8$ e 100 per $k = 9$, come si osserva.
3. Sia $s = \sqrt{1 + x}$, quindi $s - 1 = x/(s + 1)$. Allora
$$ s - 1 - \frac x2 = \frac{x}{s + 1} - \frac x2 = \frac{x(1 - s)}{2(s + 1)} = -\frac{x^2}{2(s + 1)^2} . $$
Dividi per $x^2$. La nuova formula non contiene sottrazioni tra numeri quasi uguali, e dà $-0.11911518298484527$ per $k = 1$ e $-0.12499999999375$ per $k = 10$, corretti in tutte le cifre mostrate.
:::

::: hint exr:mvt-positive-at-point
1. Il rapporto in 0 è $1 + 2h\sin(1/h)$, e $|2h\sin(1/h)| \le 2|h|$.
2. Per $x \ne 0$, $f'(x) = 1 + 4x\sin(1/x) - 2\cos(1/x)$. In $x_n = 1/(2\pi n)$ vale $1 - 2 = -1$. La funzione $f'$ è continua vicino a $x_n \ne 0$, quindi $f' < 0$ in un intorno di $x_n$, dove $f$ decresce. Inoltre $x_n \to 0$.
:::

::: hint exr:mvt-darboux-monotone
1. Se $f'(x) < 0 < f'(y)$ per due punti di $I$, allora la @prop:darboux dà una radice di $f'$ tra i due. Quindi $f'$ ha sempre lo stesso segno su $I$; usa la @prop:derivative-sign-monotone.
2. Se $f'$ assumesse entrambi i valori, la @prop:darboux darebbe un punto con $f' = \tfrac12$. Quindi $f' = 0$ su $I$ oppure $f' = 1$ su $I$. Poi usa il @cor:mvt-same-derivative.
:::

::: hint exr:mvt-jensen-amgm
1. Poiché $\ln'' (x) = -1/x^2 < 0$, la funzione $-\ln$ è convessa per la @prop:convex-second-derivative, quindi $\ln$ è concava. La disuguaglianza di Jensen per $-\ln$ con i pesi $1/n$ dà $\ln\big(\tfrac1n \sum x_i\big) \ge \tfrac1n \sum \ln x_i = \ln \sqrt[n]{x_1 \cdots x_n}$. La tesi segue, perché $\ln$ è strettamente crescente.
2. Poiché $(-\ln)'$ è strettamente crescente, la dimostrazione della @prop:convex-second-derivative dà disuguaglianze strette nel @lem:mvt-three-chords. Quindi l'@eq:mvt-convex per $-\ln$ è stretta per $x \ne y$ e $0 < t < 1$. Segui l'induzione della @prop:jensen-finite con questa forma stretta.
:::

::: hint exr:mvt-lhopital-infinity
1. Sia $\varepsilon > 0$ e prendi $y$ vicino ad $a$ con $|f'(t)/g'(t) - L| < \varepsilon$ per $a < t < y$. Per $a < x < y$, il teorema di Cauchy su $[x, y]$ dà un $c$ con $\big(f(x) - f(y)\big)/\big(g(x) - g(y)\big) = f'(c)/g'(c)$. Scrivi
$$ \frac{f(x)}{g(x)} = \frac{f(x) - f(y)}{g(x) - g(y)} \Big(1 - \frac{g(y)}{g(x)}\Big) + \frac{f(y)}{g(x)} , $$
e fai tendere $x \to a^+$ con $y$ fisso. Allora $g(y)/g(x) \to 0$ e $f(y)/g(x) \to 0$.
2. Scrivi $x^r \ln x = \ln x / x^{-r}$. Il rapporto tra le derivate è $(1/x)/(-r x^{-r-1}) = -x^r/r$, che tende a 0.
:::

::: hint exr:mvt-contraction
1. Se $f(u) = u$ e $f(v) = v$, allora $|u - v| = |f(u) - f(v)| \le q|u - v|$ per la @prop:mvt-lipschitz, quindi $u = v$.
2. $|x_{n+1} - x_n| = |f(x_n) - f(x_{n-1})| \le q|x_n - x_{n-1}|$. Poi usa la @prop:cpl-geometric-steps e il @thm:cauchy-criterion. Per il limite $p$, la continuità di $f$ dà $f(p) = \lim f(x_n) = \lim x_{n+1} = p$.
3. $|f'(x)| = 2|x|/(2 + x^2)^2$, e $(2 + x^2)^2 \ge 4(1 + x^2) \ge 8|x|$, quindi funziona $q = \tfrac14$. Le iterate sono $x_1 = 0.5$, $x_2 = 0.4444$, $x_3 = 0.4551$, $x_4 = 0.4531$. Il punto fisso è la radice $0.45340$ di $x^3 + 2x - 1$.
:::

::: hint exr:mvt-convex-continuous
1. Per $c < x' < x$, il @lem:mvt-three-chords dà $s(c, x') \le s(c, x)$. Per $w < c < x$ dà $s(w, c) \le s(c, x)$. Una funzione monotona e limitata ha i limiti laterali, come nella @prop:cont-monotone-one-sided. La derivata sinistra è il limite delle pendenze crescenti $s(w, c)$ per $w \to c^-$, e ciascuna di esse è minore o uguale a ogni $s(c, x)$.
2. Se esistono entrambe le derivate laterali in $c$, allora $f(c + h) - f(c)$ è $h$ volte un rapporto limitato per $h$ piccolo, quindi tende a 0.
3. $f(x) = 0$ per $0 \le x < 1$ e $f(1) = 1$.
:::

::: hint exr:mvt-landau
1. Per la @prop:convex-second-derivative, $f(x) \ge f(c) + f'(c)(x - c)$ per ogni $x$ e $c$. Se $f'(c) \ne 0$, il membro di destra non è limitato superiormente.
2. Qui $\varphi(0) = \psi(0) = 0$ e $\psi'(t) = 2t \ne 0$ su $(0, 2h)$. Il teorema di Cauchy dà un $s \in (0, 2h)$ con $\varphi(2h)/(4h^2) = \big(f'(x + s) - f'(x)\big)/(2s)$, e il teorema di Lagrange per $f'$ su $[x, x + s]$ trasforma il membro di destra in $f''(\xi)/2$.
3. Dal punto 2, $2h|f'(x)| \le |f(x + 2h)| + |f(x)| + 2h^2 M_2 \le 2M_0 + 2h^2 M_2$. Se $M_2 > 0$, prendi $h = \sqrt{M_0/M_2}$. Se $M_2 = 0$, fai tendere $h \to \infty$.
:::
