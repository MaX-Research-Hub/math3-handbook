---
title: Soluzioni
source: content/N1-calculus/11-fundamental-theorem-calculus/solutions.md
source_hash: "ae8ed12d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ftc-integral-function
1. Per linearità, $F(x) = 2 \int_0^x t \, dt + \int_0^x 1 \, dt = x^2 + x$.
2. Per $x \le 1$, $F(x) = x$. Per $x > 1$, $F(x) = 1 + 3(x - 1) = 3x - 2$. La stima è $|f| \le 3$, e $B = 3$ è il più piccolo, poiché $F$ ha pendenza 3 su $[1, 2]$.
3. No. La funzione di Dirichlet non è integrabile su $[0, x]$ per $x > 0$ (@prop:ri-dirichlet), quindi $\int_0^x D$ non ha significato. Una funzione limitata può non avere una funzione integrale.
:::

::: answer chk:ftc-first
1. $F'(x) = (1 + x^2)^5$, per il @cor:ftc-continuous.
2. $G(x) = -\int_3^x \frac{dt}{1 + t^4}$, quindi $G'(x) = -\frac{1}{1 + x^4}$.
3. $F(x) = |x| - 1$. È derivabile in ogni $x \ne 0$, con $F'(x) = -1$ per $x < 0$ e $F'(x) = 1$ per $x > 0$, con derivate unilaterali in $\pm 1$. In 0 la derivata sinistra è $-1$ e quella destra è $1$, quindi $F'(0)$ non esiste. La funzione $f$ è continua in ogni $x \ne 0$, come richiede la prima forma.
:::

::: answer chk:ftc-second
1. $\big[ x^3 - 2x^2 + x \big]_0^2 = 8 - 8 + 2 = 2$, e $\big[ 2 \sqrt x \big]_1^9 = 6 - 2 = 4$.
2. Le primitive su $\mathbb{R}$ sono $x^2 + C$, per la @prop:antiderivatives-differ-by-constant. La condizione $1 + C = 5$ dà $x^2 + 4$.
3. La funzione $x^{-1/3}$ non è definita in 0 e non è limitata vicino a 0, quindi non è integrabile su $[-1, 1]$. La funzione $\tfrac32 x^{2/3}$ non è derivabile in 0, poiché il suo rapporto incrementale $\tfrac32 h^{-1/3}$ non è limitato. Il Capitolo 12 dà un significato all'integrale come integrale improprio.
:::

::: answer chk:ftc-parts
1. Prendi $f(x) = x$ e $g(x) = -(1 - x)^4/4$. Allora $\int_0^1 x (1 - x)^3 \, dx = \big[ -\tfrac14 x (1 - x)^4 \big]_0^1 + \tfrac14 \int_0^1 (1 - x)^4 \, dx = \tfrac14 \cdot \tfrac15 = \tfrac{1}{20}$.
2. $I_4 = \tfrac89 \, I_3 = \tfrac89 \cdot \tfrac{16}{35} = \tfrac{128}{315}$.
3. Il termine $[fg]_a^b = f(b) g(b) - f(a) g(a)$ è 0.
:::

::: answer chk:ftc-substitution
1. Con $g(x) = 1 + x^3$ e $f(u) = u^4/3$: $\int_1^2 \frac{u^4}{3} \, du = \frac{32 - 1}{15} = \frac{31}{15}$.
2. Con $c = 2$, $d = 1$: $\frac12 \int_1^3 u^5 \, du = \frac{729 - 1}{12} = \frac{182}{3}$.
3. Con $g(x) = -x$ su $[-c, c]$, il @thm:substitution dà $\int_{-c}^{c} f(-x) \cdot (-1) \, dx = \int_{c}^{-c} f(u) \, du = -\int_{-c}^{c} f$. Il primo membro è $\int_{-c}^c f(x) \, dx$, poiché $-f(-x) = f(x)$. Quindi l'integrale è uguale al proprio opposto, ed è 0.
:::

::: answer chk:ftc-logarithm
1. $\ell(12) = \ell(2^2 \cdot 3) = 2 \ell(2) + \ell(3)$, e $\ell(\tfrac89) = 3 \ell(2) - 2 \ell(3)$.
2. Per la regola della catena, $\frac{2x}{x^2 + 1}$.
3. $\ell(4) = 2 \ell(2)$, e la riga $n = 1000$ dà $1.385794 < \ell(4) < 1.386794$, un intervallo di lunghezza $0.001$.
:::

## Esercizi

::: solution exr:ftc-antiderivatives
1. $\big[ \tfrac{x^3}{3} + x \big]_{-1}^{2} = \tfrac{14}{3} - \big( -\tfrac43 \big) = 6$.
2. $\big[ \tfrac{(x - 2)^3}{3} \big]_0^4 = \tfrac83 + \tfrac83 = \tfrac{16}{3}$.
3. $\big[ \tfrac34 x^{4/3} \big]_1^8 = \tfrac34 (16 - 1) = \tfrac{45}{4}$.
4. $\big[ 2 \sqrt x + \tfrac{x^2}{2} \big]_1^4 = (4 + 8) - \big( 2 + \tfrac12 \big) = \tfrac{19}{2}$.
5. $\int_1^2 (1 - x^{-2}) \, dx = \big[ x + \tfrac1x \big]_1^2 = \tfrac52 - 2 = \tfrac12$.
6. $G(x) = x^3 - 2x + C$ con $1 - 2 + C = 4$, quindi $G(x) = x^3 - 2x + 5$.
:::

::: solution exr:ftc-derivatives-of-integrals
1. $\sqrt{1 + x^4}$.
2. $-\frac{x^3}{1 + x^2}$.
3. $\frac{3x^2}{1 + x^6}$, per la regola della catena.
4. Sia $F(u) = \int_0^u \sqrt{1 + t^2} \, dt$. La funzione è $F(x) - F(-x)$, con derivata $\sqrt{1 + x^2} + \sqrt{1 + x^2} = 2 \sqrt{1 + x^2}$.
:::

::: solution exr:ftc-parts-practice
1. Con $g(x) = -(1 - x)^3/3$: $\int_0^1 x^2 (1 - x)^2 = \tfrac23 \int_0^1 x (1 - x)^3$, poiché il termine agli estremi è 0. Per il @chk:ftc-parts questo vale $\tfrac23 \cdot \tfrac1{20} = \tfrac1{30}$. Sviluppando: $\int_0^1 (x^2 - 2x^3 + x^4) = \tfrac13 - \tfrac12 + \tfrac15 = \tfrac1{30}$.
2. Con $f(x) = x$ e $g(x) = -\tfrac23 (1 - x)^{3/2}$: $\big[ -\tfrac23 x (1 - x)^{3/2} \big]_0^1 + \tfrac23 \int_0^1 (1 - x)^{3/2} \, dx = \tfrac23 \cdot \tfrac25 = \tfrac{4}{15}$. La funzione $g$ ha derivata sinistra $\sqrt{1 - x} = 0$ in 1, quindi la regola si applica su $[0, 1]$.
3. Con $f(x) = x$ e $g(x) = (x - 1)^6/6$: $\big[ \tfrac{x (x - 1)^6}{6} \big]_1^2 - \int_1^2 \tfrac{(x - 1)^6}{6} \, dx = \tfrac13 - \tfrac1{42} = \tfrac{13}{42}$.
4. Integra per parti due volte: $\int_a^b f g'' = [f g']_a^b - \int_a^b f' g'$ e $\int_a^b f' g' = [f' g]_a^b - \int_a^b f'' g$.
:::

::: solution exr:ftc-substitution-practice
1. $u = x^2 + 1$: $\frac12 \int_1^5 u^{-2} \, du = \frac12 \big( 1 - \frac15 \big) = \frac25$.
2. $u = 3x + 1$: $\frac13 \int_1^4 \sqrt u \, du = \frac13 \cdot \frac23 (8 - 1) = \frac{14}{9}$.
3. $u = 1 + \sqrt x$, con $u' = \frac{1}{2 \sqrt x}$: $2 \int_2^3 u^{-2} \, du = 2 \big( \frac12 - \frac13 \big) = \frac13$.
4. L'integranda è dispari, quindi l'integrale è 0 per il @chk:ftc-substitution.
:::

::: solution exr:ftc-variable-limits
1. Sia $F(u) = \int_0^u f$, con $F' = f$ su $\mathbb{R}$. Allora $G(x) = F(x^2) - F(x)$, e la regola della catena dà $G'(x) = 2x f(x^2) - f(x)$.
2. $G(x) = \frac{x^4 - x^2}{2}$, quindi $G'(x) = 2x^3 - x = 2x \cdot x^2 - x$.
3. $H'(x) = \frac{2}{1 + 4x^2} - \frac{1}{1 + x^2} = \frac{1 - 2x^2}{(1 + 4x^2)(1 + x^2)}$. Questa è positiva per $x < 1/\sqrt2$ e negativa per $x > 1/\sqrt2$, quindi $H$ cresce e poi decresce, con valore massimo in $1/\sqrt2$ (@prop:derivative-sign-monotone). Su $[x, 2x]$ l'integranda è al massimo $\frac{1}{1 + x^2}$, e l'intervallo ha lunghezza $x$.
:::

::: solution exr:ftc-jumps
1. Sia $\varepsilon > 0$, e prendi $\delta > 0$ con $|f(t) - f(c^+)| < \varepsilon$ per $c < t < c + \delta$. Per $0 < h < \delta$, come nell'@eq:ftc-quotient,
$$ \frac{F(c + h) - F(c)}{h} - f(c^+) = \frac1h \int_c^{c + h} \big( f(t) - f(c^+) \big) \, dt . $$
Il valore dell'integranda in $t = c$ non cambia l'integrale (@exr:ri-change-one-point), quindi il secondo membro è in valore assoluto al massimo $\varepsilon$. La derivata sinistra si ottiene con lo stesso ragionamento con $h < 0$.
2. Una funzione è derivabile in un punto interno se e solo se le due derivate unilaterali esistono e sono uguali. Nella @fig:ftc-chain valgono $1.5$ e $0.5$. Nell'@ex:ftc-one-point entrambi i limiti unilaterali di $f$ in 0 sono 0, quindi $F'(0) = 0$ benché $f(0) = 1$.
:::

::: solution exr:ftc-needs-integrable
1. $\big| G(h)/h \big| = |h \sin(1/h^2)| \le |h|$, quindi $G'(0) = 0$. Per $x \ne 0$, $G'(x) = 2x \sin(1/x^2) - \frac2x \cos(1/x^2)$.
2. In $x_n = 1/\sqrt{2\pi n}$, $\sin(1/x_n^2) = 0$ e $\cos(1/x_n^2) = 1$, quindi $G'(x_n) = -2 \sqrt{2\pi n}$, che non è limitata.
3. Una funzione non limitata non è integrabile, quindi l'ipotesi del @thm:ftc-second non è soddisfatta. Il primo membro dell'@eq:ftc-second non ha significato.
4. Una funzione $f$ continua è integrabile (@thm:continuous-integrable), quindi il @thm:ftc-second si applica a $G$.
:::

::: solution exr:ftc-beta
1. Prendi $f(x) = (1 - x)^n$ e $g(x) = \frac{x^{m+1}}{m + 1}$. Il termine agli estremi è 0 a entrambi gli estremi, e $f'(x) = -n (1 - x)^{n-1}$.
2. Applica il punto 1 $n$ volte: $B(m, n) = \frac{n (n - 1) \cdots 1}{(m + 1)(m + 2) \cdots (m + n)} B(m + n, 0) = \frac{n! \, m!}{(m + n)!} \cdot \frac{1}{m + n + 1}$.
3. $B(1, 4) = \frac{1 \cdot 24}{720} = \frac1{30}$ e $B(1, 3) = \frac{6}{120} = \frac1{20}$.
:::

::: solution exr:ftc-wallis-integrals
1. Per $n = 0$ entrambi i membri valgono 1. Il rapporto tra la formula per $n$ e quella per $n - 1$ è $\frac{4 n^2}{(2n)(2n + 1)} = \frac{2n}{2n + 1}$, che è il fattore in $(2n + 1) I_n = 2n I_{n-1}$.
2. $(1 - x^2)^n = \sum_{k=0}^{n} \binom{n}{k} (-1)^k x^{2k}$, e $\int_0^1 x^{2k} \, dx = \frac{1}{2k + 1}$.
3. Su $[0, 1]$ si ha $0 \le 1 - x^2 \le 1$, quindi $(1 - x^2)^n \le (1 - x^2)^{n-1}$, e la proprietà del confronto dà $I_n \le I_{n-1}$. Inoltre $(1 - x^2)^n \ge (1 - x)^n$, e $\int_0^1 (1 - x)^n \, dx = \frac{1}{n + 1}$.
:::

::: solution exr:ftc-functional-equation
Sia $F(x) = \int_0^x f$. Allora $F(0) = 0$, quindi $f(0) = 0$. Per $x > 0$, $f > 0$ su $(0, x]$, quindi $F(x) > 0$ (@prop:ri-positive-integral). Allora $f = \sqrt{2F}$ su $(0, \infty)$, e la regola della catena con $F' = f$ (@cor:ftc-continuous) mostra che lì $f$ è derivabile. Derivando $f^2 = 2F$ si ha $2 f f' = 2 f$, quindi $f' = 1$ su $(0, \infty)$. Per la @prop:zero-derivative-constant, $f(x) - x$ è costante su $(0, \infty)$, e la continuità in 0 dà la costante $f(0) = 0$. Quindi $f(x) = x$, e questa funzione soddisfa l'equazione.
:::

::: solution exr:ftc-log-rules
1. Sia $r = p/q$ con $q \ge 1$. Per la @prop:ftc-log-properties, $q \, \ell(x^{p/q}) = \ell\big( (x^{p/q})^q \big) = \ell(x^p) = p \, \ell(x)$.
2. Per $x > 1$, $\frac1x \le \frac1t \le 1$ su $[1, x]$, quindi $\frac{x - 1}{x} \le \ell(x) \le x - 1$. Per $0 < x < 1$, $1 \le \frac1t \le \frac1x$ su $[x, 1]$, quindi $1 - x \le -\ell(x) \le \frac{1 - x}{x}$, che è la stessa coppia di disuguaglianze. Le funzioni $1 - 1/t$ e $1/t - 1/x$ sono continue, non identicamente nulle e di un solo segno sull'intervallo, quindi le disuguaglianze sono strette per $x \ne 1$ (@prop:ri-positive-integral).
3. Per $x > 1$, $0 < \ell(x) = 2 \ell(\sqrt x) \le 2 (\sqrt x - 1) < 2 \sqrt x$, quindi $0 < \ell(x)/x < 2/\sqrt x \to 0$.
4. Applica il punto 2 a $x^{1/n}$ e usa $\ell(x^{1/n}) = \ell(x)/n$. Per $x = 2$ e $n = 10$ i due valori sono $0.669670$ e $0.717735$.
:::

::: solution exr:ftc-log-two
1. Lo scarto è $\frac{1}{2n}$, quindi serve $n > 500000$.
2. Sia $H_m = 1 + \frac12 + \dots + \frac1m$. Il secondo membro è $H_{2n} - 2 \big( \frac12 + \frac14 + \dots + \frac1{2n} \big) = H_{2n} - H_n$, che è il primo membro.
3. Sia $S_m$ la somma parziale della serie. Per il punto 2, $S_{2n}$ è la somma inferiore, quindi $S_{2n} \to \ell(2)$ per il @cor:ri-sequence-of-partitions. Inoltre $S_{2n+1} = S_{2n} + \frac{1}{2n + 1} \to \ell(2)$. Quindi $S_m \to \ell(2)$.
:::

::: solution exr:ftc-mean-value-link
1. La funzione integrale $F$ è continua su $[a, b]$ e derivabile con $F' = f$ (@cor:ftc-continuous). Il teorema di Lagrange dà $c \in (a, b)$ con $F(b) - F(a) = f(c)(b - a)$, e $F(b) - F(a) = \int_a^b f$.
2. Per il @thm:ftc-second, $G(b) - G(a) = \int_a^b G'$, e la @prop:mean-value-integral dà $c \in [a, b]$ con $\int_a^b G' = G'(c)(b - a)$. Questo dimostra il teorema di Lagrange per funzioni con derivata continua, con $c$ nell'intervallo chiuso.
:::

::: solution exr:ftc-log-characterization
1. $h(1) = h(1 \cdot 1) = 2 h(1)$.
2. Per $x > 0$ e $x + k > 0$, $h(x + k) = h\big( x (1 + k/x) \big) = h(x) + h(1 + k/x)$. Quindi
$$ \frac{h(x + k) - h(x)}{k} = \frac1x \cdot \frac{h(1 + k/x) - h(1)}{k/x} \to \frac{h'(1)}{x} $$
per $k \to 0$.
3. La funzione $h - h'(1) \ell$ ha derivata 0 su $(0, \infty)$ e valore 0 in 1. Per la @prop:zero-derivative-constant è identicamente 0.
:::

::: solution exr:ftc-riemann-lebesgue
1. Su un pezzo $(x_{k-1}, x_k)$ dove $s = c_k$, $\big| \int_{x_{k-1}}^{x_k} c_k \sin(\lambda x) \, dx \big| = |c_k| \, \frac{|\cos(\lambda x_{k-1}) - \cos(\lambda x_k)|}{\lambda} \le \frac{2|c_k|}{\lambda}$. I valori nei punti $x_k$ non cambiano l'integrale. Quindi $\big| \int_a^b s(x) \sin(\lambda x) \, dx \big| \le \frac{2}{\lambda} \sum_k |c_k| \to 0$.
2. Sia $\varepsilon > 0$. Per il @thm:riemann-criterion esiste una partizione $P$ con $\int_a^b f - L(f, P) < \varepsilon/2$. Sia $s = m_k$ sui pezzi aperti e sia $s(x_k)$ il minore tra i valori sui due pezzi vicini. Allora $s \le f$ e $\int_a^b s = L(f, P)$ (@exr:ri-step-functions). Il prodotto $f(x) \sin(\lambda x)$ è integrabile per l'@exr:ri-product. Per l'@exr:ri-abs-integral,
$$ \Big| \int_a^b f(x) \sin(\lambda x) \, dx \Big| \le \int_a^b (f - s) + \Big| \int_a^b s(x) \sin(\lambda x) \, dx \Big| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} $$
per ogni $\lambda$ abbastanza grande, per il punto 1.
:::

::: solution exr:ftc-young
1. La regione sotto il grafico di $f$ su $[0, a]$ ha area $\int_0^a f$. La regione a sinistra del grafico su $[0, b]$ sull'asse verticale ha area $\int_0^b f^{-1}$, poiché il grafico di $f^{-1}$ è il grafico di $f$ riflesso rispetto alla retta $y = x$. Insieme le due regioni coprono il rettangolo $[0, a] \times [0, b]$. Se $b = f(a)$ lo riempiono esattamente, altrimenti una delle due sporge dal rettangolo.
2. L'inversa $f^{-1}$ è continua (Capitolo 6). Per il @thm:substitution con $g = f$ su $[0, a]$, e poi per parti,
$$ \int_0^{f(a)} f^{-1}(y) \, dy = \int_0^a f^{-1}\big( f(x) \big) f'(x) \, dx = \int_0^a x f'(x) \, dx = a f(a) - \int_0^a f . $$
3. Sia $b > f(a)$. Per $y > f(a)$, $f^{-1}(y) > a$, quindi $\int_{f(a)}^{b} f^{-1} > a (b - f(a))$ per la @prop:ri-positive-integral. Con il punto 2, $\int_0^a f + \int_0^b f^{-1} > a f(a) + a (b - f(a)) = ab$. Per $b < f(a)$, $f^{-1}(y) < a$ su $(b, f(a))$, quindi $\int_b^{f(a)} f^{-1} < a (f(a) - b)$, e $\int_0^a f + \int_0^b f^{-1} = a f(a) - \int_b^{f(a)} f^{-1} > ab$.
4. Se $p \ge 2$, prendi $f(x) = x^{p-1}$, che ha derivata continua su $[0, \infty)$. La sua inversa è $y^{1/(p-1)} = y^{q-1}$, poiché $(p - 1)(q - 1) = 1$. Allora $\int_0^a f = a^p/p$ e $\int_0^b f^{-1} = b^q/q$. Se $1 < p < 2$, allora $q > 2$, e lo stesso ragionamento con $f(y) = y^{q-1}$ e con $a$ e $b$ scambiati dà il risultato.
:::

::: solution exr:ftc-taylor-integral
1. Per $n = 0$ la formula è $f(x) = f(a) + \int_a^x f'$, che è il @thm:ftc-second. Per il passo da $n - 1$ a $n$, integra per parti il resto $\frac{1}{(n-1)!} \int_a^x (x - t)^{n-1} f^{(n)}(t) \, dt$, con primitiva $-\frac{(x - t)^n}{n!}$ di $\frac{(x - t)^{n-1}}{(n-1)!}$ rispetto a $t$. Il termine agli estremi è $\frac{f^{(n)}(a)}{n!} (x - a)^n$, e il nuovo integrale è il resto per $n$.
2. Per $x > a$, $\big| \frac{1}{n!} \int_a^x (x - t)^n f^{(n+1)}(t) \, dt \big| \le \frac{M}{n!} \int_a^x (x - t)^n \, dt = \frac{M (x - a)^{n+1}}{(n + 1)!}$. Il caso $x < a$ è analogo con la convenzione sull'orientamento. È la stessa stima che si ottiene dalla forma di Lagrange del resto nel Capitolo 9.
:::

::: solution exr:ftc-integral-inequality
1. $f(x) = \int_0^x f'$, e Cauchy-Schwarz con $g = 1$ su $[0, x]$ dà $f(x)^2 \le x \int_0^x f'^2 \le x \int_0^1 f'^2$.
2. Integra la disuguaglianza del punto 1 su $[0, 1]$: $\int_0^1 f^2 \le \int_0^1 x \, dx \cdot \int_0^1 f'^2 = \frac12 \int_0^1 f'^2$.
3. Per $f(x) = x$: $\frac13 \le \frac12 \cdot 1$. Per $f(x) = 2x - x^2$: $\int_0^1 f^2 = \frac{8}{15}$ e $\int_0^1 f'^2 = \int_0^1 4(1 - x)^2 = \frac43$, quindi $\frac{8}{15} \le \frac23$.
:::

::: hint exr:ftc-volterra
1. La lunghezza totale è $\sum_{k \ge 1} 2^{k-1} 4^{-k} = \frac14 \sum_{k \ge 0} 2^{-k} = \frac12$. Dopo il passo $k$ ogni intervallo rimanente ha lunghezza inferiore a $2^{-k}$, quindi nessun intervallo sopravvive a tutti i passi.
2. Su un intervallo rimosso di lunghezza al massimo $\frac14$, $|k'(x)| = |2x \sin(1/x) - \cos(1/x)| \le 2 \cdot \frac18 + 1 < 3$. In $\gamma$ la derivata di $k(x - \alpha)$ è 0, come quella della parte costante.
3. $|V(x) - V(c)|/|x - c| \le |x - c|$.
4. Un pezzo con un punto di $C$ all'interno contiene un estremo di un intervallo rimosso al suo interno, diciamo $\alpha$, e $k'(x - \alpha) = 2(x - \alpha) \sin \frac{1}{x - \alpha} - \cos \frac{1}{x - \alpha}$ assume valori vicini a $-1$ e $1$ in punti vicini ad $\alpha$.
5. $U - L \ge 1 \cdot \big( 1 - \frac12 \big)$.
:::
