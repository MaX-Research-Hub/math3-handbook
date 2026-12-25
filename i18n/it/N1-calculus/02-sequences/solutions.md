---
title: Soluzioni
source: content/N1-calculus/02-sequences/solutions.md
source_hash: "76dc4202"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:seq-sequences
1. $-\tfrac12, \tfrac23, -\tfrac34, \tfrac45, -\tfrac56$.
2. $c_2 = 4 - 4 + 2 = 2$. La regola manda 2 in 2, quindi la successione è costante: $c_3 = c_{10} = 2$.
3. Per esempio $0, 1, 0, 1, \dots$ e $0, 1, 1, 1, \dots$.
:::

::: answer chk:seq-limit-definition
1. $\lvert a_n - 2 \rvert = 1/(n + 1)$, e $1/(n + 1) < 0.02$ significa $n + 1 > 50$. Quindi $N = 50$.
2. $\lvert (n - 1)/(2n) - \tfrac12 \rvert = 1/(2n)$. Dato $\varepsilon > 0$, prendi $N > 1/(2\varepsilon)$; allora $1/(2n) < \varepsilon$ per $n \ge N$.
3. Esiste un $\varepsilon > 0$ tale che per ogni $N$ esiste un $n \ge N$ con $\lvert a_n \rvert \ge \varepsilon$. Per $a_n = 1 + 1/n$ prendi $\varepsilon = 1$: ogni termine ha $\lvert a_n \rvert > 1$.
:::

::: answer chk:seq-unique-bounded
1. La definizione di limite parla solo di $\varepsilon > 0$. La scelta $\varepsilon = \lvert L - M \rvert / 2$ è ammessa perché $L \ne M$ la rende positiva.
2. $\lvert a_n - \tfrac12 \rvert = 21/(2(2n - 1))$, che è minore di 1 per $n \ge 6$. Per $n \ge 6$ si ha $\lvert a_n \rvert < \tfrac32$. I primi cinque termini sono $11, 4, 2.6, 2, 1.67$, quindi $M = 11$ va bene.
3. Per esempio $0, 1, 2, 0, 1, 2, \dots$.
:::

::: answer chk:seq-limit-algebra
1. $\tfrac25$ e $0$.
2. $(4 + 1)/(2 + 1) = \tfrac53$. La parte 3 dà $a_n^2 \to 4$, la parte 1 dà i limiti del numeratore e del denominatore, e la parte 4 dà il quoziente, poiché il denominatore tende a $3 \ne 0$.
3. $a_n = b_n = (-1)^n$. Entrambe divergono, e $a_n b_n = 1$.
:::

::: answer chk:seq-limits-order
1. $0 \le a \le \tfrac12$, per la @prop:limit-preserves-le applicata due volte.
2. $(n - 1)/(n + 1) \le a_n \le (n + 1)/(n + 1) = 1$, ed entrambe le espressioni esterne tendono a 1. Quindi il limite è 1.
3. Per esempio $a_n = 0$ e $b_n = 1/n$.
:::

::: answer chk:seq-standard-limits
1. $(2^n + 3^n)/4^n = (1/2)^n + (3/4)^n \to 0$. Dividendo per $5^n$: $(1 + n/5^n)/(1 - n/5^n) \to 1$, per la @prop:seq-power-over-exp.
2. $0.9 = 1/(1 + h)$ con $h = 1/9$, quindi $0.9^n < 1/(nh) = 9/n$. Questo è minore di $0.01$ per $n > 900$, quindi $N = 901$ funziona. Il più piccolo $N$ è 44.
3. Per $n = 10$: $n^3 = 1000$ e $1.5^{10} \approx 57.7$. Per $n = 30$: $n^3 = 27000$ e $1.5^{30} \approx 191751$. La potenza $1.5^n$ prende il sopravvento per $n = 24$ e lo mantiene.
:::

::: answer chk:seq-infinity
1. Per $n \ge 11$ si ha $n - 10 \ge 1$, quindi $n^2 - 10n = n(n - 10) \ge n$. Dato $M$, prendi $N > \max(11, M)$.
2. $a_n = n + (-1)^n$ e $b_n = n$. Allora $a_n - b_n = (-1)^n$.
3. I termini sono $1, 0, -3, 0, 5, 0, -7, \dots$. La successione non è limitata, ma non tende all'infinito: ha infiniti termini uguali a 0.
:::

## Esercizi

::: solution exr:seq-rational-limits
1. $(3 - 1/n)/(2 + 5/n^2) \to \tfrac32$.
2. $(1/n + 1/n^2)/(1 + 1/n^2) \to 0$.
3. $(2 - 1/\sqrt{n})/(1 + 3/n) \to 2$.
4. $(1/n - 2)^3/(1 + 1/n^2) \to (-2)^3 = -8$.
:::

::: solution exr:seq-epsilon-proofs
1. $\lvert a_n - 2 \rvert = 3/n$. Dato $\varepsilon$, prendi $N > 3/\varepsilon$. Per $\varepsilon = 0.01$ serve $n > 300$, quindi il più piccolo $N$ è 301.
2. $\lvert a_n - 1 \rvert = 2/(n^2 + 1) < 2/n$. Dato $\varepsilon$, prendi $N > 2/\varepsilon$. Per $\varepsilon = 0.01$ serve $n^2 + 1 > 200$. Poiché $14^2 + 1 = 197$ e $15^2 + 1 = 226$, il più piccolo $N$ è 15.
3. $0 < 1/(n + \sqrt{n}) < 1/n$, quindi $N > 1/\varepsilon$ funziona. Per $\varepsilon = 0.01$ serve $n + \sqrt{n} > 100$. Poiché $90 + \sqrt{90} \approx 99.5$ e $91 + \sqrt{91} \approx 100.5$, il più piccolo $N$ è 91.
:::

::: solution exr:seq-negation
1. Esiste un $\varepsilon > 0$ tale che per ogni $N$ esiste un $n \ge N$ con $\lvert a_n - L \rvert \ge \varepsilon$.
2. Prendi $\varepsilon = 0.05$. Per $n \ge 20$ si ha $1/n \le 0.05$, quindi $\lvert 1/n - 0.1 \rvert = 0.1 - 1/n \ge 0.05$. Dato un qualsiasi $N$, l'indice $n = \max(N, 20)$ è almeno $N$ e ha $\lvert a_n - 0.1 \rvert \ge \varepsilon$.
3. Prendi $\varepsilon = 0.01$. Ogni termine ha $\lvert 5 - 5.01 \rvert = 0.01 \ge \varepsilon$.
:::

::: solution exr:seq-standard-limits
1. $0.99^n n^5 = n^5/(100/99)^n \to 0$ per la @prop:seq-power-over-exp con $r = 100/99$.
2. $\sqrt[n]{5} \to 1$ per la @prop:seq-root-of-constant, e $\sqrt[n]{n^2} = (\sqrt[n]{n})^2 \to 1$ per la @prop:seq-nth-root-n e il @thm:limit-algebra.
3. $n^3/3^n + (2/3)^n \to 0 + 0 = 0$.
4. $(1 + n/2^n)/(1 - n/2^n) \to 1$, poiché $n/2^n \to 0$.
:::

::: solution exr:seq-cesaro
1. Sia $\varepsilon > 0$, e prendi $K$ tale che $\lvert a_k - L \rvert < \varepsilon/2$ per $k > K$. Sia $C = \lvert a_1 - L \rvert + \dots + \lvert a_K - L \rvert$. Per $n > K$,
$$ \lvert s_n - L \rvert \le \frac{1}{n} \sum_{k=1}^{K} \lvert a_k - L \rvert + \frac{1}{n} \sum_{k=K+1}^{n} \lvert a_k - L \rvert < \frac{C}{n} + \frac{n - K}{n} \cdot \frac{\varepsilon}{2} . $$
Il secondo termine è minore di $\varepsilon/2$. Il primo è minore di $\varepsilon/2$ per $n > 2C/\varepsilon$. Quindi $N > \max(K, 2C/\varepsilon)$ funziona.
2. Le somme parziali di $(-1)^n$ sono $-1, 0, -1, 0, \dots$, quindi $s_n$ vale $0$ oppure $-1/n$. Quindi $s_n \to 0$, mentre $(-1)^n$ diverge.
:::

::: solution exr:seq-abs-limit
1. Dato $\varepsilon$, prendi l'$N$ per $a_n \to L$. Allora $\big\lvert \lvert a_n \rvert - \lvert L \rvert \big\rvert \le \lvert a_n - L \rvert < \varepsilon$ per $n \ge N$.
2. $\lvert (-1)^n \rvert = 1 \to 1$, ma $(-1)^n$ diverge.
3. $\lvert a_n - 0 \rvert = \big\lvert \lvert a_n \rvert - 0 \big\rvert$, quindi i due enunciati dicono la stessa cosa.
:::

::: solution exr:seq-root-limit
Sia $a > 0$. Allora
$$ \lvert \sqrt{a_n} - \sqrt{a} \rvert = \frac{\lvert a_n - a \rvert}{\sqrt{a_n} + \sqrt{a}} \le \frac{\lvert a_n - a \rvert}{\sqrt{a}} . $$
Dato $\varepsilon$, prendi $N$ tale che $\lvert a_n - a \rvert < \varepsilon \sqrt{a}$ per $n \ge N$. Sia $a = 0$. Dato $\varepsilon$, prendi $N$ tale che $a_n < \varepsilon^2$ per $n \ge N$. Allora $0 \le \sqrt{a_n} < \varepsilon$.
:::

::: solution exr:seq-sqrt-difference
1. $\sqrt{n + 1} - \sqrt{n} = 1/(\sqrt{n + 1} + \sqrt{n}) < 1/(2\sqrt{n})$, che tende a 0.
2. Per $n = 100$ il termine è $\sqrt{10100} - 100 \approx 0.49876$. In generale
$$ \sqrt{n^2 + n} - n = \frac{n}{\sqrt{n^2 + n} + n} = \frac{1}{\sqrt{1 + 1/n} + 1} \to \frac{1}{2} , $$
per l'@exr:seq-root-limit e il @thm:limit-algebra.
3. In entrambe le parti le due radici, o la radice e $n$, tendono all'infinito, e la differenza può avere qualsiasi limite. La forma $\infty - \infty$ è indeterminata (@sec:seq-infinity).
:::

::: solution exr:seq-squeeze-roots
1. $3^n \le 2^n + 3^n \le 2 \cdot 3^n$, quindi $3 \le \sqrt[n]{2^n + 3^n} \le 3 \sqrt[n]{2} \to 3$.
2. Per $n \ge 1$, $n^2 \le n^2 + 5 \le 6 n^2$. Quindi $1 \le \sqrt[n]{n^2 + 5} \le \sqrt[n]{6} \, (\sqrt[n]{n})^2 \to 1$.
3. $5$, $3.0752$ e $3.0000$.
:::

::: solution exr:seq-index-compute
1. $\lvert d_n - 1 \rvert = 10/n^2 < \varepsilon$ significa $n^2 > 10/\varepsilon$. Per $\varepsilon = 1/10$: $n^2 > 100$, quindi $N = 11$. Per $1/100$: $n^2 > 1000$, e $31^2 = 961$, $32^2 = 1024$, quindi $N = 32$. Per $1/1000$: $n^2 > 10000$, quindi $N = 101$.
2. Il test `TestIndexExercise` in `examples/N1/limits/index_test.go` definisce $d_n$ come `wobble` e ottiene 11, 32 e 101.
3. Restituisce 21, cioè `max` più 1, perché $d_{20} = 1.025$ è fuori dalla fascia. Il programma ha esaminato solo 20 termini. Tutti i termini da $n = 101$ in poi stanno nella fascia, quindi il risultato non contraddice la convergenza.
:::

::: solution exr:seq-even-odd
Sia $\varepsilon > 0$. Prendi $K_1$ tale che $\lvert a_{2k} - L \rvert < \varepsilon$ per $k \ge K_1$, e $K_2$ tale che $\lvert a_{2k+1} - L \rvert < \varepsilon$ per $k \ge K_2$. Sia $N = \max(2K_1, 2K_2 + 1)$. Se $n \ge N$ è pari, $n = 2k$ con $k \ge K_1$; se $n \ge N$ è dispari, $n = 2k + 1$ con $k \ge K_2$. In entrambi i casi $\lvert a_n - L \rvert < \varepsilon$. Per l'esempio prendi $(-1)^n$: i termini pari tendono a 1 e i dispari a $-1$.
:::

::: solution exr:seq-infinity-rules
1. Per $n \ge 6$ si ha $3n \le n^2/2$, quindi $n^2 - 3n \ge n^2/2$, e $n + 1 \le 2n$. Allora $(n^2 - 3n)/(n + 1) \ge (n^2/2)/(2n) = n/4$. Dato $M$, prendi $N > \max(6, 4M)$.
2. $n^2/2^n \to 0$ e $n^2/2^n > 0$, quindi $2^n/n^2 \to \infty$ per la parte 2 della @prop:seq-reciprocal-infinity.
3. Con $b_n = n$: $a_n = \sqrt{n}$ dà $a_n/b_n \to 0$, $a_n = 5n$ dà 5, e $a_n = n^2$ dà $\infty$.
:::

::: hint exr:seq-nth-root-amgm
Il prodotto degli $n$ numeri è $n$ e la loro somma è $2\sqrt{n} + n - 2$. Quindi $\sqrt[n]{n} \le 1 + (2\sqrt{n} - 2)/n < 1 + 2/\sqrt{n}$. Per $n = 100$ questa stima è $1.2$, mentre $1 + \sqrt{2/99} \approx 1.142$: la stima binomiale è migliore, perché $\sqrt{2} < 2$.
:::

::: hint exr:seq-golden-ratio
I termini sono $1, 2, \tfrac32, \tfrac53, \tfrac85, \tfrac{13}{8}$, quozienti di numeri di Fibonacci. Per la parte 3 calcola $a_{n+1} - \varphi = 1/a_n - 1/\varphi = (\varphi - a_n)/(a_n \varphi)$ e usa $a_n \varphi \ge \varphi$. Poi usa l'induzione e $\lvert a_1 - \varphi \rvert < 1$, e concludi con la @prop:geometric-sequence-limit.
:::

::: hint exr:seq-ratio-limit
Scegli $r$ con $q < r < 1$. Da un certo $N$ in poi, $a_{n+1} < r a_n$, quindi $a_n \le a_N r^{n-N}$ per $n \ge N$. I rapporti di $n^5/2^n$ tendono a $\tfrac12$ e quelli di $10^n/n!$ sono $10/(n + 1) \to 0$, quindi entrambi i limiti sono 0. Per $1/n$ e $n$ i rapporti tendono a 1, e i limiti sono 0 e $\infty$.
:::

::: hint exr:seq-root-ratio
Per $0 < \varepsilon < q$, da un certo $N$ in poi, $(q - \varepsilon) a_n < a_{n+1} < (q + \varepsilon) a_n$. Quindi $C_1 (q - \varepsilon)^n \le a_n \le C_2 (q + \varepsilon)^n$ con costanti $C_1, C_2 > 0$. Prendi le radici $n$-esime e usa $\sqrt[n]{C} \to 1$. I rapporti di $\binom{2n}{n}$ sono $(2n + 2)(2n + 1)/(n + 1)^2 \to 4$, quindi il limite è 4.
:::

::: hint exr:seq-sine-iteration
Da $a_2 = \sin a_1$ in poi, i termini stanno in $(0, 1]$ e decrescono. Il Capitolo 3 dimostra che una tale successione converge, e il suo limite $a$ soddisfa $\sin a = a$, quindi $a = 0$. Poi dimostra che $1/a_{n+1}^2 - 1/a_n^2 \to \tfrac13$, e applica l'@exr:seq-cesaro a queste differenze: $1/(n a_n^2) \to \tfrac13$.
:::
