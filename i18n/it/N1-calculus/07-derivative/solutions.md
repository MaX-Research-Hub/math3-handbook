---
title: Soluzioni
source: content/N1-calculus/07-derivative/solutions.md
source_hash: "a361b92f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:der-definition
1. Il rapporto è $\big((2 + h)^2 - 3(2 + h) - (4 - 6)\big)/h = (h + h^2)/h = 1 + h$, che tende a 1. Quindi $f'(2) = 1$.
2. La derivata di $1/x$ in 2 è $-\tfrac14$, quindi la retta tangente è $y = \tfrac12 - \tfrac14(x - 2) = 1 - \tfrac x4$.
3. Qui $f(1) = 1$ e $f(1 + h) = |h| + 1 + h$, quindi il rapporto è $(|h| + h)/h$. È 2 per $h > 0$ e 0 per $h < 0$. Quindi $f'_+(1) = 2$ e $f'_-(1) = 0$.
:::

::: answer chk:der-linear
1. La tangente a $1/x$ in 1 dà $1/(1 + h) \approx 1 - h$, quindi $1/1.02 \approx 0.98$. L'errore è $h^2/(1 + h) = 0.0004/1.02 < 0.0004$. Infatti $1/1.02 = 0.98039\dots$.
2. $(1 + h)^2 = 1 + 2h + h \cdot h$, quindi $\varepsilon(h) = h$.
3. Supponi $|h| = Lh + h\,\varepsilon(h)$. Per $h > 0$, dividendo per $h$ si ottiene $1 = L + \varepsilon(h)$, quindi $L = 1$ al limite per $h \to 0^+$. Per $h < 0$ si ottiene $-1 = L + \varepsilon(h)$, quindi $L = -1$. Le due cose non possono valere insieme.
:::

::: answer chk:der-continuity
1. Per $x > 2$ vicino a 2, $f(x) = x^2 - 4$, e il rapporto è $(4h + h^2)/h \to 4$. Per $x < 2$ vicino a 2, $f(x) = 4 - x^2$, e il rapporto è $(-4h - h^2)/h \to -4$. Quindi $f'_+(2) = 4$ e $f'_-(2) = -4$, e $f$ non è derivabile in 2.
2. $f(1) = 1$. Da destra il rapporto è $\big(2(1 + h) - 1 - 1\big)/h = 2$, e da sinistra è $\big((1 + h)^2 - 1\big)/h = 2 + h \to 2$. Quindi $f'(1) = 2$.
3. Sì. Il rapporto è $h|h|/h = |h|$, che tende a 0. Quindi la derivata in 0 è 0.
:::

::: answer chk:der-rules
1. Per la regola del quoziente la derivata è
$$ \frac{(3x^2 - 2)(x^2 + 1) - (x^3 - 2x) \cdot 2x}{(x^2 + 1)^2} = \frac{x^4 + 5x^2 - 2}{(x^2 + 1)^2} . $$
2. $\big((2x + 1)^5\big)' = 5(2x + 1)^4 \cdot 2 = 10(2x + 1)^4$, in cui $x^4$ ha coefficiente $10 \cdot 2^4 = 160$. Lo sviluppo di $(2x + 1)^5$ inizia con $32x^5$, la cui derivata è $160x^4$, e i termini di grado inferiore non contribuiscono a $x^4$.
3. La regola della catena dà $(2x - 2)/\big(2\sqrt{x^2 - 2x + 5}\big) = (x - 1)/\sqrt{x^2 - 2x + 5}$. Poiché $x^2 - 2x + 5 = (x - 1)^2 + 4 \ge 4$, si calcola la radice quadrata solo di numeri positivi, dove è derivabile.
:::

::: answer chk:der-inverse
1. $f$ è strettamente crescente come somma di funzioni strettamente crescenti. $f(1) = 2$ e $f'(x) = 5x^4 + 2$, quindi $g'(2) = 1/f'(1) = \tfrac17$.
2. $(x^{2/3})' = \tfrac23 x^{-1/3}$. Con la regola della catena, $\big((x^2 + 1)^{1/3}\big)' = \tfrac13 (x^2 + 1)^{-2/3} \cdot 2x = \dfrac{2x}{3(x^2 + 1)^{2/3}}$.
3. $x^2$ non è monotona su $(-1, 1)$: $f(-\tfrac12) = f(\tfrac12)$. Quindi non ha inversa su questo intervallo.
:::

::: answer chk:der-higher
1. $f(x) = (1 - x)^{-1}$, quindi $f'(x) = (1 - x)^{-2}$, $f''(x) = 2(1 - x)^{-3}$, e per induzione $f^{(n)}(x) = n!/(1 - x)^{n + 1}$.
2. $f'(x) = 3x^2$ per $x > 0$ e $0$ per $x < 0$; in 0 il rapporto è $h^2$ oppure 0, quindi $f'(0) = 0$. Poi $f''(x) = 6x$ per $x > 0$ e $0$ per $x \le 0$, poiché $f'(h)/h$ vale $3h$ oppure 0. Quindi $f''$ è continua e $f$ è di classe $C^2$. In 0 il rapporto $f''(h)/h$ vale 6 per $h > 0$ e 0 per $h < 0$, quindi $f'''(0)$ non esiste e $f$ non è di classe $C^3$.
3. Deriva $(fg)'' = f''g + 2f'g' + fg''$ con la regola del prodotto: $f'''g + f''g' + 2f''g' + 2f'g'' + f'g'' + fg''' = f'''g + 3f''g' + 3f'g'' + fg'''$.
:::

## Esercizi

::: solution exr:der-definition-practice
1. Il rapporto è $\big((a + h)^2 + 3(a + h) - a^2 - 3a\big)/h = 2a + 3 + h$, quindi $f'(a) = 2a + 3$.
2. Il rapporto è $\frac1h\big(\frac{1}{a + h + 1} - \frac{1}{a + 1}\big) = \frac{-1}{(a + 1)(a + h + 1)}$, quindi $f'(a) = -1/(a + 1)^2$.
3. Il rapporto è $\dfrac{\sqrt a - \sqrt{a + h}}{h \sqrt a \sqrt{a + h}} = \dfrac{-1}{\sqrt a \sqrt{a + h}\,\big(\sqrt a + \sqrt{a + h}\big)}$, quindi $f'(a) = -1/(2a\sqrt a)$.
4. Per il teorema del binomio il rapporto è $4a^3 + 6a^2 h + 4a h^2 + h^3$, quindi $f'(a) = 4a^3$.
:::

::: solution exr:der-tangent-lines
1. $f'(x) = 3x^2 - 1$, quindi $f'(1) = 2$ e la retta tangente è $y = 2x - 2$. Inoltre $x^3 - x - (2x - 2) = x^3 - 3x + 2 = (x - 1)^2 (x + 2)$, quindi la retta incontra il grafico di nuovo in $(-2, -6)$.
2. La tangente in $(t, t^2)$ è $y = t^2 + 2t(x - t) = 2tx - t^2$. Passa per $(0, -1)$ quando $t^2 = 1$. Quindi i punti sono $(1, 1)$ e $(-1, 1)$, e le rette sono $y = 2x - 1$ e $y = -2x - 1$.
:::

::: solution exr:der-rules-practice
1. Per la regola del prodotto, $2x(x^3 - x) + (x^2 + 1)(3x^2 - 1) = 5x^4 - 1$. Come verifica, il prodotto è $x^5 - x$.
2. Per la regola del quoziente, $\dfrac{-(1 + x) - (1 - x)}{(1 + x)^2} = \dfrac{-2}{(1 + x)^2}$ per $x \ne -1$.
3. Per la regola del prodotto e la regola della catena, $2x\sqrt{1 - x} - \dfrac{x^2}{2\sqrt{1 - x}} = \dfrac{4x - 5x^2}{2\sqrt{1 - x}}$ per $x < 1$.
4. Per la regola della catena, la regola delle potenze e la regola del quoziente, $3\Big(\dfrac{x + 1}{x - 1}\Big)^2 \cdot \dfrac{-2}{(x - 1)^2} = \dfrac{-6(x + 1)^2}{(x - 1)^4}$ per $x \ne 1$.
:::

::: solution exr:der-one-sided
1. $f(x) = x^2 - 1$ per $|x| \ge 1$ e $f(x) = 1 - x^2$ per $|x| < 1$. Vicino a ogni $x \ne \pm 1$ la funzione coincide con uno di questi polinomi, quindi lì è derivabile. In 1 il rapporto destro è $(2h + h^2)/h \to 2$ e quello sinistro è $(-2h - h^2)/h \to -2$. In $-1$ il rapporto destro è $(2h - h^2)/h \to 2$ e quello sinistro è $(-2h + h^2)/h \to -2$. Quindi $f$ è derivabile in ogni punto tranne $\pm 1$.
2. Per il @thm:differentiable-continuous, $g$ deve essere continua in 1, quindi $a + b = 1$. Allora il rapporto destro è $\big(a(1 + h) + b - 1\big)/h = a$ e quello sinistro tende a 2. Quindi $a = 2$ e $b = -1$.
:::

::: solution exr:der-higher-practice
1. $f'(x) = x(1 + x^2)^{-1/2}$ e $f''(x) = (1 + x^2)^{-1/2} - x^2 (1 + x^2)^{-3/2} = (1 + x^2)^{-3/2}$.
2. $f'(x) = -2(2x + 1)^{-2}$, $f''(x) = 2 \cdot 2^2 (2x + 1)^{-3}$, e per induzione $f^{(n)}(x) = (-1)^n \, n! \, 2^n / (2x + 1)^{n + 1}$.
3. $p''(1) = 2a = 4$ dà $a = 2$, $p'(1) = 2a + b = 3$ dà $b = -1$, e $p(1) = a + b + c = 2$ dà $c = 1$. Quindi $p(x) = 2x^2 - x + 1$.
:::

::: solution exr:der-integer-powers
1. $(1/x^m)' = -m x^{m - 1}/x^{2m} = -m x^{-m - 1}$.
2. Sia $a \ne 0$ e $0 < |h| < |a|$, così che $u = a + h$ abbia il segno di $a$. Con $v = a$,
$$ \frac1h \Big( \frac{1}{u^m} - \frac{1}{v^m} \Big) = \frac{v^m - u^m}{h \, u^m v^m} = - \frac{u^{m - 1} + u^{m - 2} v + \dots + v^{m - 1}}{u^m v^m} , $$
poiché $u - v = h$. Per $h \to 0$, $u \to a$, il numeratore tende a $m a^{m - 1}$ e il denominatore a $a^{2m}$. Il limite è $-m a^{-m - 1}$.

Per $n \ge 1$ la regola è la @prop:power-rule, per $n = 0$ entrambi i membri sono 0, e per $n = -m < 0$ è il risultato qui sopra.
:::

::: solution exr:der-x2-sin
1. Per $x \ne 0$, la regola del prodotto e la regola della catena con $(1/x)' = -1/x^2$ danno $k'(x) = 2x \sin(1/x) + x^2 \cos(1/x) \cdot (-1/x^2) = 2x \sin(1/x) - \cos(1/x)$.
2. In $x_n = 1/(2\pi n)$ si ottiene $k'(x_n) = 0 - 1 = -1$, e in $y_n = 1/(2\pi n + \pi)$ si ottiene $k'(y_n) = 0 + 1 = 1$. Entrambe le successioni tendono a 0, quindi per il @thm:sequential-criterion $k'$ non ha limite in 0.
3. $k'$ esiste in ogni punto, per il punto 1 e con $k'(0) = 0$. Non è continua in 0, perché lì non ha limite. Quindi $k$ non è di classe $C^1$.
4. Sia $m(x) = x^3 \sin(1/x)$ con $m(0) = 0$. In 0 il rapporto è $h^2 \sin(1/h)$, con $|h^2 \sin(1/h)| \le h^2$, quindi $m'(0) = 0$. Per $x \ne 0$, $m'(x) = 3x^2 \sin(1/x) - x\cos(1/x)$, e $|m'(x)| \le 3x^2 + |x| \to 0$. Quindi $m'$ è continua in 0, e negli altri punti per le regole di continuità.
:::

::: solution exr:der-quotient-compute
1. In Go o in Python si ottengono gli errori $3.1 \cdot 10^{-1}$, $3.0 \cdot 10^{-2}$ e così via, che diminuiscono di un fattore 10 a ogni passo fino a circa $4 \cdot 10^{-9}$ per $h = 10^{-8}$. Poi crescono: circa $2.5 \cdot 10^{-7}$ per $h$ da $10^{-9}$ a $10^{-11}$, circa $2.4 \cdot 10^{-3}$ per $h = 10^{-13}$ e $3$ per $h = 10^{-16}$, dove $1 + h$ viene arrotondato a 1 e il rapporto è 0. Per $h$ grande domina l'errore del rapporto esatto. Per $h$ piccolo la sottrazione $f(1 + h) - f(1)$ perde quasi tutte le cifre e la divisione per $h$ amplifica l'errore di arrotondamento.
2. Il rapporto esatto è $\big((1 + h)^3 - 1\big)/h = 3 + 3h + h^2$, quindi il suo errore è $3h + h^2$. I numeri $1 + h$, $f(1 + h)$ e $f(1)$ sono vicini a 1 e ciascuno porta un errore di arrotondamento di circa $10^{-16}$. Questi errori non si annullano nella differenza e, dopo la divisione per $h$, sono dell'ordine di $10^{-16}/h$. La somma $3h + 10^{-16}/h$ è minima quando $3h = 10^{-16}/h$, cioè per $h \approx 6 \cdot 10^{-9}$, con un errore totale vicino a $10^{-8}$, in accordo con il punto 1.
3. $(1 + h)^3 - (1 - h)^3 = 6h + 2h^3$, quindi il rapporto simmetrico è esattamente $3 + h^2$, con errore $h^2$. La somma $h^2 + 10^{-16}/h$ è minima vicino a $h \approx 4 \cdot 10^{-6}$, con un errore di circa $10^{-10}$. Il programma dà errori vicini a $10^{-10}$ per $h$ da $10^{-5}$ a $10^{-7}$, cento volte migliori del miglior rapporto incrementale del punto 1.
:::

::: solution exr:der-even-odd
1. Derivando $f(-x) = f(x)$ con la regola della catena si ha $-f'(-x) = f'(x)$, quindi $f'$ è dispari. Per $f$ dispari, $f(-x) = -f(x)$ dà $-f'(-x) = -f'(x)$, quindi $f'$ è pari.
2. Derivando $f(x + p) = f(x)$ con la regola della catena si ha $f'(x + p) \cdot 1 = f'(x)$.
3. $f(x) = x + 1$ ha derivata pari 1, e $f(-x) = 1 - x \ne -f(x)$.
:::

::: solution exr:der-tangent-pair
1. La tangente in $(t, t^2)$ è $y = 2tx - t^2$. Passa per $(1, -3)$ quando $-3 = 2t - t^2$, cioè $t^2 - 2t - 3 = (t - 3)(t + 1) = 0$. Quindi $t = 3$ oppure $t = -1$, e le rette sono $y = 6x - 9$ e $y = -2x - 1$.
2. In $(a, 1/a)$ con $a > 0$ la tangente è $y = 1/a - (x - a)/a^2 = 2/a - x/a^2$. Incontra l'asse $x$ in $x = 2a$ e l'asse $y$ in $y = 2/a$. Il triangolo ha cateti $2a$ e $2/a$, quindi la sua area è $\tfrac12 \cdot 2a \cdot 2/a = 2$.
:::

::: solution exr:der-inverse-practice
1. Per $x < y$ si ha $x^3 < y^3$ e $3x < 3y$, quindi $f(x) < f(y)$. Inoltre $f(1) = 5$ e $f(0) = 1$, e $f'(x) = 3x^2 + 3$. Quindi $g'(5) = 1/f'(1) = \tfrac16$ e $g'(1) = 1/f'(0) = \tfrac13$.
2. Per il @thm:inverse-derivative, $g'(y) = 1/f'(g(y))$. La regola della catena e la regola del quoziente danno $g''(b) = -f''(g(b))\,g'(b)/f'(g(b))^2 = -f''(a)/f'(a)^3$. Qui $f''(x) = 6x$, quindi $g''(5) = -6/6^3 = -\tfrac1{36}$.
:::

::: hint exr:der-caratheodory
1. Per $x \ne a$ la funzione $\varphi$ deve essere il rapporto incrementale; poni $\varphi(a) = f'(a)$. Per il viceversa, il rapporto è uguale a $\varphi(x)$ per $x \ne a$.
2. $f(g(x)) - f(g(a)) = \psi(g(x))\big(g(x) - g(a)\big) = \psi(g(x))\,\varphi(x)\,(x - a)$. Il fattore $\psi(g(x))\varphi(x)$ è continuo in $a$ per il @thm:composition-continuous e le regole di continuità, e il suo valore in $a$ è $f'(b)g'(a)$. Non si divide mai per $g(x) - g(a)$.
3. $f(x)g(x) - f(a)g(a) = \big(\varphi_f(x) g(x) + f(a) \varphi_g(x)\big)(x - a)$.
:::

::: hint exr:der-leibniz
1. Nel passo da $n$ a $n + 1$, deriva ogni termine $f^{(k)} g^{(n - k)}$ con la regola del prodotto e raccogli i termini con $f^{(k)} g^{(n + 1 - k)}$. Il loro coefficiente è $\binom nk + \binom n{k-1}$.
2. Prendi $f(x) = x^2$ e $g(x) = 1/(1 - x)$ con $g^{(j)}(x) = j!/(1 - x)^{j + 1}$. Restano solo i termini con $k \le 2$, e la loro somma è $\dfrac{n!}{(1 - x)^{n + 1}}\big(x^2 + 2x(1 - x) + (1 - x)^2\big) = \dfrac{n!}{(1 - x)^{n + 1}}$.
:::

::: hint exr:der-symmetric
1. Il rapporto simmetrico è la media dei rapporti con incrementi $h$ e $-h$. Per $|x|$ in 0 è 0 per ogni $h$.
2. Con $\lambda_n = (y_n - a)/(y_n - x_n) \in (0, 1)$, il rapporto è $\lambda_n Q(y_n - a) + (1 - \lambda_n) Q(x_n - a)$, dove $Q$ è il rapporto incrementale in $a$. Sottrai $f'(a) = \lambda_n f'(a) + (1 - \lambda_n) f'(a)$.
3. Prendi $y_n = 1/(2\pi n + \pi/2)$ e $x_n = 1/(2\pi n + 3\pi/2)$. Allora $f(y_n) = y_n^2$ e $f(x_n) = -x_n^2$, e il rapporto tende a $2/\pi$, mentre $f'(0) = 0$.
:::

::: hint exr:der-only-at-zero
1. $|f(0)| \le 0$ dà $f(0) = 0$, e $|f(h)/h| \le |h|$.
2. In 0 usa il punto 1. Per $a \ne 0$, su successioni di razionali e di irrazionali che tendono ad $a$ i valori di $f$ tendono ad $a^2 \ne 0$ e a 0, quindi $f$ non è continua in $a$. Applica il @thm:differentiable-continuous.
3. Prendi $x^2(x - 1)^2$ nei punti razionali e 0 nei punti irrazionali.
:::

::: hint exr:der-double-root
1. Sviluppa ogni potenza $x^j = \big((x - a) + a\big)^j$ con il teorema del binomio, così che $p(x) = \sum_k c_k (x - a)^k$. Allora $p(a) = c_0$ e $p'(a) = c_1$.
2. Applica il punto 1 a $p(x) - mx - c$. Il suo valore in $a$ è 0 quando la retta passa per $(a, p(a))$, e la sua derivata in $a$ è 0 quando $m = p'(a)$.
3. $x^4 - 2x^3 + 2x - 1 = (x - 1)^2 (x^2 - 1)$, quindi la retta tangente in 1 è $y = -2x + 1$. Per la seconda domanda, $x^4 - 2x^2 + 1 = (x^2 - 1)^2$, quindi $y = -1$ è tangente sia in $x = 1$ sia in $x = -1$.
:::

::: hint exr:der-baire
Per $x \in I$ i valori $g_n(x)$ tendono a $f'(x)$, poiché $1/n$ è un passo $h \to 0$. Fissa $\varepsilon > 0$ e un intervallo chiuso $K$ contenuto nell'intervallo aperto dato. Gli insiemi $F_N = \{x \in K : |g_m(x) - g_n(x)| \le \varepsilon \text{ per ogni } m, n \ge N\}$ sono chiusi, e la loro unione è $K$. Se nessun $F_N$ contenesse un intervallo, potresti scegliere intervalli chiusi incapsulati $K_1 \supseteq K_2 \supseteq \dots$ con $K_N$ disgiunto da $F_N$; il loro punto comune non starebbe in nessun $F_N$. Quindi qualche $F_N$ contiene un intervallo $J$, e su $J$ vale la disuguaglianza $|f' - g_N| \le \varepsilon$. Poiché $g_N$ è continua, i valori di $f'$ su un intervallo più piccolo differiscono al massimo di $3\varepsilon$. Ripeti con $\varepsilon = 1/k$ all'interno dell'intervallo del passo precedente, e prendi il punto comune degli intervalli incapsulati.
:::
