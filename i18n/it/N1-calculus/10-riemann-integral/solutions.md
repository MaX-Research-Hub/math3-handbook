---
title: Soluzioni
source: content/N1-calculus/10-riemann-integral/solutions.md
source_hash: "f2be6317"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ri-area
1. $L_5 = \frac{4 \cdot 5 \cdot 9}{6 \cdot 125} = \frac{6}{25} = 0.24$ e $U_5 = \frac{5 \cdot 6 \cdot 11}{6 \cdot 125} = \frac{11}{25} = 0.44$. La differenza è $\frac{5}{25} = \frac15$.
2. La funzione $1 - x^2$ decresce su $[0, 1]$, quindi l'estremo destro di ogni pezzo dà il rettangolo interno e quello sinistro dà quello esterno. L'area interna è $\frac1n \sum_{k=1}^{n} \big(1 - (\tfrac kn)^2\big) = 1 - U_n$, e quella esterna è $1 - L_n$.
3. Se $A \ne \tfrac13$, allora $|A - \tfrac13| > 0$, e per il @cor:reals-one-over-n esiste un $n$ tale che $\frac1n < |A - \tfrac13|$. Questo contraddice $|A - \tfrac13| \le \frac1n$. Quindi la disuguaglianza per ogni $n$ impone $A = \tfrac13$.
:::

::: answer chk:ri-darboux
1. La funzione decresce. Su $[0, \tfrac12]$, $m_1 = 2.5$ e $M_1 = 3$; su $[\tfrac12, 2]$, $m_2 = 1$ e $M_2 = 2.5$. Quindi $L(f, P) = 1.25 + 1.5 = 2.75$ e $U(f, P) = 1.5 + 3.75 = 5.25$.
2. I pezzi ora sono $[0, \tfrac12]$, $[\tfrac12, 1]$ e $[1, 2]$, quindi $L = 1.25 + 1 + 1 = 3.25$ e $U = 1.5 + 1.25 + 2 = 4.75$. Infatti $2.75 \le 3.25 \le 4.75 \le 5.25$.
3. $P \cup Q = \{0, \tfrac13, \tfrac12, 1\}$.
:::

::: answer chk:ri-definition
1. Su qualche pezzo di ogni partizione la funzione non ha estremo superiore o estremo inferiore in $\mathbb{R}$, quindi la somma inferiore o superiore non è definita. La definizione richiede una funzione limitata.
2. L'integrale appartiene a $[L(f, P), U(f, P)]$, quindi $2.37 \le \int_a^b f < 2.38$.
3. Con $n$ pezzi uguali, $L_n = \frac1n \sum_{k=0}^{n-1} \frac kn = \frac{n - 1}{2n}$ e $U_n = \frac{n + 1}{2n}$. Lo scarto è $\frac1n \to 0$, ed entrambe le somme tendono a $\tfrac12$. Quindi $\int_0^1 x \, dx = \tfrac12$.
:::

::: answer chk:ri-integrable-classes
1. La funzione $\sqrt x$ cresce, quindi lo scarto è $\frac{(f(4) - f(0))(4 - 0)}{n} = \frac8n$. È inferiore a $10^{-3}$ quando $n > 8000$.
2. Per $x, y \in [-1, 1]$, $|x^3 - y^3| = |x - y| \, |x^2 + xy + y^2| \le 3|x - y|$. La dimostrazione richiede $|f(x) - f(y)| < \varepsilon/(b - a) = 0.1/2 = 0.05$, quindi $\delta = 0.05/3 = \tfrac1{60}$ funziona.
3. Per $x \in (\tfrac{1}{n + 1}, \tfrac1n]$, $f(x) = \tfrac1n \le \tfrac{2}{n + 1} < 2x$. Quindi $0 \le f(x) < 2x$ per $x > 0$, e $f(x) \to 0 = f(0)$ per $x \to 0^+$: $f$ è continua in 0. È integrabile per il @thm:monotone-integrable.
:::

::: answer chk:ri-properties
1. $\int_0^1 (x^2 - 2x + 1) \, dx = \tfrac13 - 2 \cdot \tfrac12 + 1 = \tfrac13$.
2. Su $[0, 1]$, $x(1 - x) = \tfrac14 - (x - \tfrac12)^2 \le \tfrac14$, quindi $0 \le x^2(1 - x)^2 \le \tfrac1{16}$. Il confronto con la costante $\tfrac1{16}$ dà la stima.
3. $\int_2^5 f - \int_3^5 f = \int_2^5 f + \int_5^3 f = \int_2^3 f$.
:::

::: answer chk:ri-mean-value
1. $\int_a^b x \, dx = (b^2 - a^2)/2$ per l'@exr:ri-integral-x, quindi $\mu = (a + b)/2$, e $c = (a + b)/2$, il punto medio.
2. $\int_{-1}^1 x^2 \, dx = \tfrac23$, quindi $\mu = \tfrac13$, e $c^2 = \tfrac13$ dà $c = \pm 1/\sqrt3$.
3. Il peso $g(x) = x$ è continuo e non negativo su $[0, 1]$, e $\int_0^1 x \, dx = \tfrac12$. La @prop:ri-weighted-mean-value dà $\int_0^1 x f(x) \, dx = f(c) \cdot \tfrac12$.
:::

::: answer chk:ri-riemann-sums
1. I punti medi sono $\tfrac14$, $\tfrac34$ e $\tfrac32$, con ampiezze $\tfrac12$, $\tfrac12$ e 1. La somma è $\tfrac1{16} \cdot \tfrac12 + \tfrac9{16} \cdot \tfrac12 + \tfrac94 \cdot 1 = \tfrac{41}{16} = 2.5625$. L'integrale è $\tfrac83 \approx 2.667$.
2. Le ampiezze sono $0.1$, $0.4$, $0.1$ e $0.4$, quindi la maglia è $0.4$. Il raffinamento $\{0, 0.1, 0.3, 0.5, 0.6, 0.8, 1\}$ ha maglia $0.2$.
3. $\frac{n + k}{n^2} = \frac1n \big( 1 + \frac kn \big)$, una somma di Riemann di $1 + x$ su $[0, 1]$. Il limite è $\int_0^1 (1 + x) \, dx = 1 + \tfrac12 = \tfrac32$.
:::

::: answer chk:ri-not-integrable
1. Ogni pezzo contiene punti irrazionali, quindi $m_k = 0$ e $L(f, P) = 0$ per ogni $P$. I punti razionali sono densi, quindi $M_k = x_k$, l'estremo destro, e $U(f, P_n) = \frac1n \sum_{k=1}^{n} \frac kn = \frac{n + 1}{2n}$. Per ogni $P$, $U(f, P)$ è la somma superiore della funzione $x$, che è almeno $\tfrac12$. Quindi $U(f) \ge \tfrac12 > 0 = L(f)$, e $f$ non è integrabile.
2. Copri $\tfrac1n$ con un intervallo aperto di lunghezza $\varepsilon/2^{n+1}$. Le lunghezze hanno somma $\varepsilon/2 < \varepsilon$.
3. La funzione è discontinua in ogni punto $\tfrac1n$ e in 0, e continua altrove. Questo insieme è numerabile, quindi ha misura zero, e la funzione è integrabile.
:::

## Esercizi

::: solution exr:ri-sums-by-hand
1. La funzione cresce, quindi $m_k$ e $M_k$ sono i valori agli estremi. $L(f, P) = 1 \cdot \tfrac12 + 2 \cdot \tfrac12 + 3 \cdot 1 = 4.5$ e $U(f, P) = 2 \cdot \tfrac12 + 3 \cdot \tfrac12 + 5 \cdot 1 = 7.5$.
2. L'intervallo $[0, \tfrac12]$ si divide in due pezzi di ampiezza $\tfrac14$. Il suo termine inferiore $0.5$ diventa $1 \cdot \tfrac14 + 1.5 \cdot \tfrac14 = 0.625$, e il suo termine superiore $1$ diventa $1.5 \cdot \tfrac14 + 2 \cdot \tfrac14 = 0.875$. Quindi $L = 4.625$ e $U = 7.375$: entrambe le somme sono cambiate, ciascuna di $0.125$. L'integrale è 6.
3. Sui quattro pezzi, $(m_k, M_k)$ è $(\tfrac14, 1)$, $(0, \tfrac14)$, $(0, \tfrac14)$ e $(\tfrac14, 1)$, e ogni ampiezza è $\tfrac12$. Quindi $L = \tfrac12 \cdot \tfrac12 = \tfrac14$ e $U = \tfrac12 \cdot \tfrac52 = \tfrac54$.
:::

::: solution exr:ri-integral-x
1. Con $n$ pezzi uguali di $[0, b]$, la funzione crescente $x$ ha $L_n = \frac bn \sum_{k=0}^{n-1} \frac{kb}{n} = \frac{b^2 (n - 1)}{2n}$ e $U_n = \frac{b^2(n + 1)}{2n}$. Lo scarto $b^2/n$ tende a 0, ed entrambe le somme tendono a $b^2/2$. Per $x^2$, le somme dell'@ex:ri-squares si moltiplicano per il fattore $b^3$: $L_n = b^3 \frac{(n - 1)(2n - 1)}{6n^2}$ e $U_n = b^3 \frac{(n + 1)(2n + 1)}{6n^2}$, con scarto $b^3/n$ e limite $b^3/3$.
2. Su $[-c, 0]$ la funzione $x^2$ decresce, e la sua somma inferiore per $n$ pezzi uguali è $\frac cn \sum_{k=0}^{n-1} (\frac{kc}{n})^2$, la somma inferiore di $x^2$ su $[0, c]$; le somme superiori coincidono nello stesso modo. Quindi l'integrale è $c^3/3$. La funzione $x$ cresce su $[-c, 0]$, con $L_n = \frac cn \sum_{k=1}^{n} (-\frac{kc}{n}) = -\frac{c^2(n + 1)}{2n}$ e $U_n = -\frac{c^2(n - 1)}{2n}$, quindi l'integrale è $-c^2/2$.
3. Per ogni reale $a$, $\int_0^a x^2 \, dx = a^3/3$: per $a > 0$ dalla parte 1, per $a = 0$ per convenzione, e per $a < 0$ perché $\int_0^a x^2 \, dx = -\int_a^0 x^2 \, dx = -|a|^3/3 = a^3/3$. Allo stesso modo $\int_0^a x \, dx = a^2/2$. Per l'@eq:ri-additivity-any-order, $\int_a^b = \int_a^0 + \int_0^b = \int_0^b - \int_0^a$, il che dà entrambe le formule.
:::

::: solution exr:ri-bounds
1. Su $[0, 1]$, $1 \le 1 + x^3 \le 2$, quindi $1 \le \sqrt{1 + x^3} \le \sqrt2$. La funzione è continua, quindi è integrabile, e l'@eq:ri-integral-bounds dà le stime. Cresce, quindi per $\{0, \tfrac12, 1\}$ la somma inferiore è $\tfrac12 (1 + \sqrt{9/8}) \approx 1.0303$ e quella superiore è $\tfrac12 (\sqrt{9/8} + \sqrt2) \approx 1.2374$. L'integrale appartiene a $[1.030, 1.238]$.
2. Su $[0, 1]$, $1 \le 1 + x \le 2$, quindi $\tfrac12 x^2 \le \frac{x^2}{1 + x} \le x^2$. Il confronto e l'@ex:ri-x-squared danno $\tfrac16 \le \int_0^1 \frac{x^2}{1 + x} \, dx \le \tfrac13$.
:::

::: solution exr:ri-mean-values
1. $\int_0^3 x^2 \, dx = 9$, quindi $\mu = 3$. L'equazione $c^2 = 3$ ha una radice in $[0, 3]$, $c = \sqrt3$.
2. $\int_0^2 (2x + 1) \, dx = 4 + 2 = 6$, quindi $\mu = 3$, e $2c + 1 = 3$ dà $c = 1$.
3. $\int_{-1}^2 x^2 \, dx = \frac{8 + 1}{3} = 3$, quindi $\mu = 1$, e $c^2 = 1$ dà $c = -1$ e $c = 1$, entrambi in $[-1, 2]$.
:::

::: solution exr:ri-change-one-point
Sia $h = g - f$, che è 0 tranne nei punti $p_1, \dots, p_m$, e sia $B$ un maggiorante di $|h|$. Sia $\eta > 0$, e sia $P$ una partizione con $\operatorname{mesh}(P) < \eta$. Ciascun $p_j$ appartiene al massimo a due pezzi, quindi al massimo $2m$ pezzi contengono uno dei punti. Sugli altri pezzi $h = 0$, quindi $m_k = M_k = 0$. Su ciascuno di questi pezzi, che sono al massimo $2m$, $-B \le m_k \le M_k \le B$. Quindi $U(h, P) \le 2mB\eta$ e $L(h, P) \ge -2mB\eta$. Per il @thm:riemann-criterion $h$ è integrabile, e il suo integrale appartiene a $[-2mB\eta, 2mB\eta]$ per ogni $\eta > 0$, quindi è 0. Per linearità $g = f + h$ è integrabile con $\int g = \int f + 0$.
:::

::: solution exr:ri-step-functions
Sul pezzo $[x_{k-1}, x_k]$ la funzione $s$ differisce dalla costante $c_k$ al massimo nei due estremi. La costante è integrabile con integrale $c_k (x_k - x_{k-1})$ per l'@ex:ri-constant, quindi per l'@exr:ri-change-one-point $s$ è integrabile sul pezzo con lo stesso integrale. L'additività (parte 2 del @thm:integral-properties), applicata $n - 1$ volte, dà che $s$ è integrabile su $[a, b]$ e che il suo integrale è la somma degli integrali sui pezzi.
:::

::: solution exr:ri-abs-integral
1. La funzione $|f|$ è integrabile per la parte 4 del @thm:integral-properties. Poiché $-|f| \le f \le |f|$, il confronto e la linearità danno $-\int |f| \le \int f \le \int |f|$, cioè $|\int f| \le \int |f|$.
2. $|f| \le B$, quindi $\int |f| \le B(b - a)$ per il confronto e per l'@ex:ri-constant. Poi si usa la parte 1.
3. $|2D - 1| = 1$ in ogni punto, una costante, che è integrabile. Se $2D - 1$ fosse integrabile, allora per linearità $D = \frac12 \big( (2D - 1) + 1 \big)$ sarebbe integrabile, il che contraddice la @prop:ri-dirichlet.
:::

::: solution exr:ri-odd-even
1. Per additività $f$ è integrabile su $[0, c]$ e su $[-c, 0]$. Sia $S_n$ la somma di Riemann di $f$ su $[0, c]$ con $n$ pezzi uguali e gli estremi destri $t_k = kc/n$ come punti scelti. La partizione simmetrica di $[-c, 0]$, con i punti $-kc/n$, ha i punti scelti $-t_k$, uno in ogni pezzo, e la sua somma di Riemann è $\sum f(-t_k) \frac cn = -S_n$. Entrambe le maglie tendono a 0, quindi per il @cor:ri-riemann-sequence, $\int_{-c}^0 f = \lim (-S_n) = -\int_0^c f$. L'additività dà $\int_{-c}^c f = 0$.
2. Allo stesso modo la somma simmetrica è $S_n$, quindi $\int_{-c}^0 f = \int_0^c f$, e il totale è $2 \int_0^c f$.
3. Il polinomio $x^5 - 3x^3$ è dispari e continuo, quindi il suo integrale è 0. La funzione $x^2$ è pari, quindi il suo integrale è $2 \cdot \tfrac83 = \tfrac{16}{3}$. La risposta è $\tfrac{16}{3}$.
:::

::: solution exr:ri-sums-compute
1. Per $n = 10$: $L = 0.2025$ e $U = 0.3025$. Per $n = 100$: $L = 0.245025$ e $U = 0.255025$. Per $n = 1000$: $L = 0.24950025$ e $U = 0.25050025$.
2. $L_n = \frac1n \sum_{k=0}^{n-1} \frac{k^3}{n^3} = \frac{1}{n^4} \Big( \frac{(n - 1)n}{2} \Big)^2 = \frac{(n - 1)^2}{4n^2}$, e nello stesso modo $U_n = \frac{(n + 1)^2}{4n^2}$.
3. $U_n - L_n = \frac{(n + 1)^2 - (n - 1)^2}{4n^2} = \frac1n$, ed entrambe le somme tendono a $\tfrac14$. Per il @cor:ri-sequence-of-partitions l'integrale è $\tfrac14$. Lo scarto è inferiore a $10^{-6}$ quando $n > 10^6$, quindi il minimo $n$ è $1000001$.
4. Le somme dei punti medi sono $0.24875$, $0.2499875$ e $0.249999875$. Con la formula data la somma dei punti medi è $\frac{1}{n^4} \cdot \frac{n^2(2n^2 - 1)}{8} = \frac14 - \frac{1}{8n^2}$, quindi l'errore è $\frac{1}{8n^2}$.
:::

::: solution exr:ri-positive
1. Se $f(x_0) > 0$ per un certo $x_0$, allora $\int_a^b f > 0$ per la @prop:ri-positive-integral. Quindi $f = 0$ ovunque.
2. Sia $f(\tfrac12) = 1$ e $f(x) = 0$ altrove. Per l'@exr:ri-change-one-point, $\int_0^1 f = 0$.
3. Prendi $g = f$. Allora $f^2$ è continua e non negativa, con $\int f^2 = 0$, quindi $f^2 = 0$ per la parte 1, e $f = 0$.
:::

::: solution exr:ri-limits-of-sums
1. $\sum_{k=1}^{n} \frac{k}{n^2} = \frac1n \sum_{k=1}^{n} \frac kn$, una somma di Riemann di $x$ su $[0, 1]$. Il limite è $\tfrac12$.
2. $\frac{(n + k)^2}{n^3} = \frac1n \big( 1 + \frac kn \big)^2$, una somma di Riemann di $x^2$ su $[1, 2]$ con $n$ pezzi uguali e gli estremi destri come punti scelti. Il limite è $\int_1^2 x^2 \, dx = \frac{8 - 1}{3} = \frac73$.
3. $\frac{k(n - k)}{n^3} = \frac1n \cdot \frac kn \big( 1 - \frac kn \big)$, una somma di Riemann di $x - x^2$ su $[0, 1]$. Il limite è $\tfrac12 - \tfrac13 = \tfrac16$.
:::

::: solution exr:ri-product
Per $x, y$ in uno stesso pezzo,
$$ f(x) g(x) - f(y) g(y) = f(x) \big( g(x) - g(y) \big) + g(y) \big( f(x) - f(y) \big) , $$
quindi $|f(x) g(x) - f(y) g(y)| \le B |g(x) - g(y)| + B |f(x) - f(y)|$. Per il @lem:ri-oscillation lo scarto di $fg$ su ogni pezzo è al massimo $B$ volte lo scarto di $g$ più $B$ volte lo scarto di $f$. Moltiplica per $\Delta x_k$ e somma:
$$ U(fg, P) - L(fg, P) \le B \big( U(g, P) - L(g, P) \big) + B \big( U(f, P) - L(f, P) \big) . $$
Dato $\varepsilon > 0$, prendi un raffinamento comune $P$ con entrambi gli scarti minori di $\varepsilon/(2B)$, con $B > 0$. Lo scarto di $fg$ è allora minore di $\varepsilon$, e il @thm:riemann-criterion si applica.
:::

::: solution exr:ri-thomae
Ogni pezzo di una partizione contiene punti irrazionali, dove $T = 0$, quindi $L(T, P) = 0$ per ogni $P$. Sia $\varepsilon > 0$. I punti di $[0, 1]$ con $T(x) \ge \varepsilon/2$ sono le frazioni $p/q$ con $q \le 2/\varepsilon$, un insieme finito; sia $m$ il numero dei suoi punti. Prendi una partizione $P$ con $\operatorname{mesh}(P) < \varepsilon/(8m)$. Al massimo $2m$ pezzi contengono uno di questi punti, e su di essi $M_k \le 1$; la somma dei loro termini è al massimo $2m \cdot \varepsilon/(8m) = \varepsilon/4$. Sugli altri pezzi $M_k \le \varepsilon/2$, e la somma dei loro termini è al massimo $\varepsilon/2$. Quindi $U(T, P) < \varepsilon$. Per il @thm:riemann-criterion $T$ è integrabile, e il suo integrale appartiene a $[0, \varepsilon)$ per ogni $\varepsilon > 0$, quindi è 0.
:::

::: hint exr:ri-finitely-many-discontinuities
Sia $|f| \le B$, e supponi che $f$ sia continua su $(a, b]$. Dato $\varepsilon > 0$, prendi $\eta$ con $0 < \eta < b - a$ e $2B\eta < \varepsilon/2$. Su $[a + \eta, b]$ la funzione è continua, quindi è integrabile, e qualche partizione di $[a + \eta, b]$ ha uno scarto minore di $\varepsilon/2$. Aggiungi il punto $a$: l'intervallo $[a, a + \eta]$ aggiunge al massimo $2B\eta$ allo scarto. Per una discontinuità in $b$ il ragionamento è lo stesso. In generale, taglia $[a, b]$ in punti compresi tra le discontinuità, in modo che ogni parte abbia discontinuità solo ai propri estremi, e usa l'additività.
:::

::: hint exr:ri-darboux-mesh
Per la parte 1, scegli $P_0$ con $U(f, P_0) < U(f) + \varepsilon/2$, e ripeti il confronto tra $U(f, P)$ e $U(f, P \cup P_0)$ dalla dimostrazione del @thm:riemann-sums-converge: per $\operatorname{mesh}(P) < \delta$ si ottiene $U(f, P) < U(f, P_0) + 2NB\delta$. Per la parte 2, la maglia di $P_n$ tende a 0, quindi per la parte 1 $U(f, P_n) \to U(f)$ e $L(f, P_n) \to L(f)$, e lo scarto tende a $U(f) - L(f)$.
:::

::: solution exr:ri-cauchy-schwarz
1. Per l'@exr:ri-product le funzioni $f^2$, $fg$ e $g^2$ sono integrabili. Per ogni reale $t$, $(f + tg)^2 \ge 0$, quindi
$$ 0 \le \int_a^b (f + tg)^2 = \int_a^b f^2 + 2t \int_a^b fg + t^2 \int_a^b g^2 . $$
Se $\int g^2 > 0$, questo polinomio di secondo grado in $t$ non ha due radici reali distinte, quindi il suo discriminante è al massimo 0: $4 (\int fg)^2 - 4 \int f^2 \int g^2 \le 0$. Se $\int g^2 = 0$, l'espressione $\int f^2 + 2t \int fg$ è maggiore o uguale a 0 per ogni $t$, il che impone $\int fg = 0$, e la disuguaglianza vale.
2. Prendi $g = 1$ su $[0, 1]$, con $\int_0^1 g^2 = 1$.
:::
