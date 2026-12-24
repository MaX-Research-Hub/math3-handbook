---
title: Soluzioni
source: content/S17-functions-and-graphs/10-polynomial-graphs/solutions.md
source_hash: "398dc22b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pgr-ends
1. $x^4 - 3x + 5$: sale a entrambi gli estremi. $7x - 2x^5$: il termine di grado massimo è $-2x^5$, quindi sale a sinistra e scende a destra. $(2 - x)^3 (x + 1)$: il termine di grado massimo è $(-x)^3 \cdot x = -x^4$, quindi scende a entrambi gli estremi.
2. I rapporti sono $\left|\frac{-6}{2}\right| = 3$, $0$ e $\left|\frac42\right| = 2$, quindi $C = 3$ e $R = 2 \cdot 3 \cdot 3 = 18$. Poiché $|-7| < 18$, il lemma non dice nulla su $p(-7)$. Un calcolo diretto dà $p(-7) = -686 - 294 + 4 = -976 < 0$.
3. Il grado non può essere 5: un grado dispari manda i due estremi in versi opposti. Può non avere radici reali: $x^2 + 1$ e $x^4 + 1$ salgono a entrambi gli estremi e sono sempre positivi.
:::

::: answer chk:pgr-multiplicity
1. $x^3 (x - 2)^2$: 0 è radice tripla e 2 è radice doppia. $x^3 - 3x - 2 = (x - 2)(x + 1)^2$: 2 è semplice e $-1$ è doppia. $x^4 - 8x^2 + 16 = (x^2 - 4)^2 = (x - 2)^2 (x + 2)^2$: $\pm 2$ sono radici doppie.
2. In $-2$ (molteplicità 5) e in 3 (molteplicità 1). In 1 la molteplicità è 4 e il grafico tocca l'asse.
3. $-2x^2 (x - 1)^3$.
:::

::: answer chk:pgr-signs
1. $x(x + 1)^2 (2 - x) = -x(x + 1)^2 (x - 2)$ con termine di grado massimo $-x^4$. I segni: $-$ su $(2, \infty)$, $+$ su $(0, 2)$, $-$ su $(-1, 0)$ e $-$ su $(-\infty, -1)$, poiché $-1$ è radice doppia.
2. Il fattore $x^2 + 4$ è sempre positivo. Quindi il prodotto è negativo esattamente quando $(x - 1)(x + 5) < 0$, cioè per $-5 < x < 1$.
3. $p(0) = -1 < 0$ e $p(1) = 1 > 0$, quindi per il @thm:pgr-ivt c'è una radice tra 0 e 1. La quinta potenza è crescente, come il cubo, e lo è anche $x$. Quindi $p$ è crescente, e perciò iniettiva (@prop:finv-monotone), e assume il valore 0 una sola volta.
:::

::: answer chk:pgr-sketch
1. $x^3 - x^2 - 4x + 4 = x^2 (x - 1) - 4(x - 1) = (x - 1)(x - 2)(x + 2)$. Radici semplici $-2$, 1 e 2; $p(0) = 4$; scende a sinistra, sale a destra. Segni: $-$ su $(-\infty, -2)$, $+$ su $(-2, 1)$, $-$ su $(1, 2)$, $+$ su $(2, \infty)$.
2. La radice 0 è doppia (tocca) e 3 è semplice (attraversamento); $p(0) = 0$; scende a sinistra, sale a destra. $x^2 (x - 3) + 4 = x^3 - 3x^2 + 4 = (x - 2)^2 (x + 1)$. Per $x > -1$ questa espressione è maggiore o uguale a 0, quindi $x^2 (x - 3) \ge -4$, con uguaglianza solo in $x = 2$. Quindi $(2, -4)$ è il punto più basso per $x > 0$.
3. Ogni attraversamento richiede una molteplicità dispari, almeno 1, e un tocco richiede una molteplicità pari, almeno 2. La somma sarebbe almeno $1 + 1 + 1 + 2 = 5 > 4$, in contraddizione con il @thm:pgr-count.
:::

::: answer chk:pgr-from-graph
1. $p(x) = c(x - 3)^2 (x + 1)$ e $p(0) = 9c = -9$, quindi $p(x) = -(x - 3)^2 (x + 1)$.
2. Per simmetria il grafico tocca anche l'asse in $-2$. Le molteplicità $2 + 2$ esauriscono il grado, quindi $p(x) = c(x - 2)^2 (x + 2)^2 = c(x^2 - 4)^2$. Da $p(0) = 16c = 8$ si ottiene $p(x) = \frac12 (x^2 - 4)^2$.
3. $x(16 - 2x)(10 - 2x) = 144$ con $0 < x < 5$ dà $x^3 - 13x^2 + 40x - 36 = 0$, cioè $(x - 2)^2 (x - 9) = 0$. Quindi $x = 2$ cm. Poiché 2 è radice doppia, la retta $V = 144$ tocca il grafico in $x = 2$: per $0 < x < 5$ si ha $V(x) - 144 = 4(x - 2)^2 (x - 9) \le 0$. Quindi 144 cm³ è il volume massimo.
:::

## Esercizi

::: solution exr:pgr-ends
(a) Sale a entrambi gli estremi. (b) Il termine di grado massimo è $-x^3$: sale a sinistra, scende a destra. (c) Il termine di grado massimo è $-x^6$: scende a entrambi gli estremi. (d) Il termine di grado massimo è $x \cdot (-x) \cdot x = -x^3$: sale a sinistra, scende a destra. (e) Il termine di grado massimo è $(-2x)^3 x^2 = -8x^5$: sale a sinistra, scende a destra.
:::

::: solution exr:pgr-leading
(a) Grado 4, termine di grado massimo $x^4$. (b) $x \cdot x^2 \cdot 2x = 2x^4$, grado 4. (c) $x^2 \cdot (-x^2) \cdot x = -x^5$, grado 5.
:::

::: solution exr:pgr-mult
(a) 2 è doppia (tocca), $-1$ è semplice (attraversamento). (b) 0 è tripla (attraversamento, piatto), 4 è semplice (attraversamento). (c) $-3$ ha molteplicità 4 (tocca), 1 è tripla (attraversamento, piatto). (d) $(x^2 - 9)^2 = (x - 3)^2 (x + 3)^2$: sia 3 sia $-3$ sono radici doppie e il grafico tocca l'asse in entrambi i punti.
:::

::: solution exr:pgr-chart
(a) Radici semplici $-3$, 1 e 4, coefficiente direttore 1. Segni: $-$ su $(-\infty, -3)$, $+$ su $(-3, 1)$, $-$ su $(1, 4)$, $+$ su $(4, \infty)$.

(b) 0 è doppia e 2 è semplice. Segni: $-$ su $(-\infty, 0)$, $-$ su $(0, 2)$, $+$ su $(2, \infty)$.

(c) Il termine di grado massimo è $-x^5$. $-1$ è tripla e 2 è doppia. Segni: $-$ su $(2, \infty)$, $-$ su $(-1, 2)$, $+$ su $(-\infty, -1)$.
:::

::: solution exr:pgr-intercepts
$p(0) = (-2) \cdot 1 \cdot (-5) = 10$. Le intercette orizzontali sono $-1$, 2 e 5. Il termine di grado massimo $x^3$ dà: scende a sinistra, sale a destra. Segni: $-$ su $(-\infty, -1)$, $+$ su $(-1, 2)$, $-$ su $(2, 5)$, $+$ su $(5, \infty)$. Il grafico sale dal basso a sinistra, attraversa l'asse in $-1$, passa per $(0, 10)$, scende attraversando l'asse in 2, risale da sotto l'asse e lo attraversa di nuovo in 5.
:::

::: solution exr:pgr-ivt-basic
$p(1) = -1 < 0$ e $p(2) = 7 > 0$, quindi c'è una radice tra 1 e 2 (@thm:pgr-ivt). Inoltre $p(1.2) = -0.072 < 0$ e $p(1.25) \approx 0.203 > 0$, quindi la radice sta tra 1.2 e 1.25. Con una cifra decimale è 1.2. È l'unica radice, poiché $x^3 + x$ è crescente (@ex:finv-sum-increasing).
:::

::: solution exr:pgr-sketch-cubic
$p(x) = x^2 (x + 2) - (x + 2) = (x + 2)(x - 1)(x + 1)$. Le radici semplici sono $-2$, $-1$ e 1, e $p(0) = -2$. Segni: $-$ su $(-\infty, -2)$, $+$ su $(-2, -1)$, $-$ su $(-1, 1)$, $+$ su $(1, \infty)$. Quindi $p(x) \le 0$ esattamente per $x \le -2$ e per $-1 \le x \le 1$.
:::

::: solution exr:pgr-sketch-quartic
(a) $p(x) = x^2 (x^2 - 4x + 4) = x^2 (x - 2)^2 = \big(x(x - 2)\big)^2 \ge 0$. Le radici 0 e 2 sono radici doppie e il grafico tocca l'asse in entrambi i punti.

(b) $(x - 1)^2 (x^2 - 2x - 1) = \big((x^2 - 2x) + 1\big)\big((x^2 - 2x) - 1\big) = (x^2 - 2x)^2 - 1 = p(x) - 1$. Quindi 1 è radice doppia di $p(x) - 1$. Intorno a $x = 1$ il fattore $x^2 - 2x - 1$ è vicino a $-2$, quindi è negativo, e $p(x) - 1 \le 0$. Per la @prop:pgr-level-touch la retta $y = 1$ tocca il grafico in $(1, 1)$ da sopra: questo punto è un massimo locale tra i due minimi.

(c) Il grafico ha forma di W, simmetrico rispetto alla retta $x = 1$. Tocca l'asse in $(0, 0)$ e $(2, 0)$, ha il massimo $(1, 1)$ e sale a entrambi gli estremi.
:::

::: solution exr:pgr-division
$p(x) = x^2 (x^3 - 3x^2 + 3x - 1)$ e il secondo fattore vale $-1$ in 0. Quindi 0 ha molteplicità 2. Dividi $x^3 - 3x^2 + 3x - 1$ per $x - 1$: i coefficienti $1, -3, 3, -1$ danno $1, -2, 1$ con resto 0. Dividi $x^2 - 2x + 1$ per $x - 1$: $1, -1$ con resto 0. Dividi $x - 1$ per $x - 1$: il quoziente è 1, resto 0. Il quoziente 1 non è 0 in 1, quindi 1 ha molteplicità 3, e $p(x) = x^2 (x - 1)^3$.
:::

::: solution exr:pgr-find
(a) $p(x) = c(x + 3) x (x - 2)$ e $p(1) = c \cdot 4 \cdot 1 \cdot (-1) = -4c = -8$. Quindi $c = 2$ e $p(x) = 2x(x + 3)(x - 2)$.

(b) Le due radici in cui tocca l'asse esauriscono il grado 4: $p(x) = c(x - 1)^2 (x + 2)^2$, e $p(0) = 4c = 12$. Quindi $p(x) = 3(x - 1)^2 (x + 2)^2$.

(c) $p(x) = c x^3 (x - 1)(x + 1)$, e $p(2) = c \cdot 8 \cdot 1 \cdot 3 = 24c = 6$. Quindi $p(x) = \frac14 x^3 (x^2 - 1)$.
:::

::: solution exr:pgr-inequality
(a) I segni sono $-$, $+$, $-$, $+$ su $(-\infty, 1)$, $(1, 2)$, $(2, 3)$, $(3, \infty)$. Comprese le radici: $1 \le x \le 2$ oppure $x \ge 3$.

(b) $x^3 - 4x = x(x - 2)(x + 2) < 0$. I segni sono $-$, $+$, $-$, $+$ su $(-\infty, -2)$, $(-2, 0)$, $(0, 2)$, $(2, \infty)$. Quindi $x < -2$ oppure $0 < x < 2$.

(c) $(x - 3)^2 > 0$ per $x \ne 3$, quindi il prodotto è positivo esattamente quando $x > -1$ e $x \ne 3$.
:::

::: solution exr:pgr-three-roots
(a) I valori sono $-1$, 3, 1, $-1$ e 3. Il segno cambia tra $-2$ e $-1$, tra 0 e 1, e tra 1 e 2. Per il @thm:pgr-ivt c'è una radice in ciascuno di questi tre intervalli.

(b) Una cubica ha al massimo 3 radici (@thm:rft-at-most-n). Per il @thm:rrt-rational-root gli unici candidati razionali sono $\pm 1$, e $p(1) = -1$ e $p(-1) = 3$. Quindi nessuna radice è razionale.
:::

::: solution exr:pgr-level
(a) $p(x) - 2 = x^3 - 3x - 2 = (x + 1)^2 (x - 2)$ e $p(x) + 2 = x^3 - 3x + 2 = (x - 1)^2 (x + 2)$.

(b) Per $x \le 2$, $(x + 1)^2 \ge 0$ e $x - 2 \le 0$, quindi $p(x) - 2 \le 0$. Per $x \ge -2$, $(x - 1)^2 \ge 0$ e $x + 2 \ge 0$, quindi $p(x) + 2 \ge 0$. Il massimo locale è $(-1, 2)$ e il minimo locale è $(1, -2)$. Non sono i punti più alto e più basso dell'intero grafico, poiché $p(x) \to \pm\infty$ agli estremi.

(c) Il grafico è dispari. Attraversa l'asse in 0 e $\pm\sqrt3$, tocca $y = 2$ in $(-1, 2)$ e la incontra di nuovo in $(2, 2)$, tocca $y = -2$ in $(1, -2)$ e la incontra di nuovo in $(-2, -2)$.
:::

::: solution exr:pgr-square-box
(a) La base è un quadrato di lato $12 - 2x$ e l'altezza è $x$, quindi $V(x) = x(12 - 2x)^2$ con $0 < x < 6$.

(b) $V(x) = 4x(x - 6)^2$. La radice 0 è semplice (attraversamento) e 6 è doppia (tocca). Il termine di grado massimo $4x^3$ dà: scende a sinistra, sale a destra. Segni: $-$ su $(-\infty, 0)$, $+$ su $(0, 6)$ e su $(6, \infty)$.

(c) $4(x - 2)^2 (x - 8) = 4(x^3 - 12x^2 + 36x - 32) = 4x^3 - 48x^2 + 144x - 128 = V(x) - 128$. Per $0 < x < 6$, $(x - 2)^2 \ge 0$ e $x - 8 < 0$, quindi $V(x) \le 128$, con uguaglianza solo in $x = 2$. Il volume massimo è 128 cm³, per il taglio $x = 2$ cm.
:::

::: solution exr:pgr-bound
Suggerimento. Se $C = 0$, allora $p = a_n x^n$ e l'unica radice è 0. Altrimenti sia $|x| \ge 1 + C$. Allora $|a_{n - 1} x^{n - 1} + \dots + a_0| \le |a_n| C (|x|^{n - 1} + \dots + 1) = |a_n| C \frac{|x|^n - 1}{|x| - 1} < |a_n| \, |x|^n$, poiché $|x| - 1 \ge C$. Quindi $p(x) \ne 0$. Per $x^5 - 10x + 3$, $C = 10$, e ogni radice reale appartiene a $(-11, 11)$.
:::

::: solution exr:pgr-even-two
Suggerimento. Per il @thm:pgr-ends, $p(x) \to \infty$ a entrambi gli estremi. Scegli $b > 0$ con $p(b) > 0$ e $a < 0$ con $p(a) > 0$, e usa il @thm:pgr-ivt su $[0, b]$ e su $[a, 0]$. Esempio: $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$.
:::

::: solution exr:pgr-shift
Suggerimento. (a) $p(x) = (x - a)^k q(x)$ con $q(a) \ne 0$ equivale a $p(a + t) = t^k q(a + t)$, e il termine noto di $q(a + t)$ è $q(a) = c_k$. (b) $x^4 - 4x^3 + 6x^2 - 4x + 1 = (x - 1)^4$, quindi $p(1 + t) = t^4$: molteplicità 4. $x^3 + 3x^2 + 3x + 1 = (x + 1)^3$: molteplicità 3.
:::

::: solution exr:pgr-count-solutions
Suggerimento. (a) $p(x) + 1 = (x^2 - 1)^2$, quindi il valore minimo è $-1$, in $x = \pm 1$. (b) Poni $u = x^2 \ge 0$ e risolvi $u^2 - 2u = k$: $u = 1 \pm \sqrt{1 + k}$. Conta i valori $u \ge 0$ e le loro radici quadrate. Nessuna soluzione per $k < -1$, due per $k = -1$, quattro per $-1 < k < 0$, tre per $k = 0$, due per $k > 0$.
:::

::: solution exr:pgr-odd-cubic
Suggerimento. (a) $p(-x) = -p(x)$. Per $b < 0$ le radici sono 0 e $\pm\sqrt{-b}$; per $b \ge 0$ solo 0, poiché $x^2 + b > 0$ per $x \ne 0$. (b) Poni $s = \sqrt{-b/3}$, quindi $b = -3s^2$. Allora $p(x) - 2s^3 = (x + s)^2 (x - 2s)$, che è al massimo 0 per $x \le 2s$.
:::

::: solution exr:pgr-parity
Suggerimento. (a) Nel prodotto, ogni fattore di secondo grado ha grado 2 e nessuna radice reale. Quindi il grado $n$ è uguale al numero di radici reali contate con molteplicità più un numero pari. (b) Se $n$ è dispari, il numero di radici reali è dispari, quindi è almeno 1. (c) Le molteplicità $k_1$ e $k_2$ hanno somma dispari al massimo 5, e ciò che resta è un fattore di secondo grado oppure nessun fattore. Esempi: $(x - 1)(x - 2)^2 (x^2 + 1)$ e $(x - 1)^2 (x - 2)^3$.
:::
