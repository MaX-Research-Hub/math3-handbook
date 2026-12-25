---
title: Soluzioni
source: content/N1-calculus/03-completeness/solutions.md
source_hash: "df7e8b82"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cpl-monotone
1. Sì, è strettamente decrescente da $a_1 = \tfrac12$. Riducendo allo stesso denominatore,
$$ a_n - a_{n+1} = \frac{n((n+1)^2 + 1) - (n+1)(n^2 + 1)}{(n^2 + 1)((n+1)^2 + 1)} = \frac{n^2 + n - 1}{(n^2 + 1)((n+1)^2 + 1)} > 0 . $$
2. $x_1 = 2$, $x_2 = \tfrac74 = 1.75$, $x_3 = \tfrac{97}{56} \approx 1.73214$. Confronta con $\sqrt{3} \approx 1.73205$.
3. Per induzione $a_n < 4$: se $a_n < 4$, allora $a_{n+1} < (4 + 4)/2 = 4$. Inoltre $a_{n+1} - a_n = (4 - a_n)/2 > 0$, quindi la successione cresce. Converge per il @thm:monotone-convergence, e il limite soddisfa $L = (L + 4)/2$, quindi $L = 4$.
:::

::: answer chk:cpl-number-e
1. $e_2 = \tfrac94 = 2.25$, $e_3 = \tfrac{64}{27} \approx 2.370$, $f_3 = \tfrac{256}{81} \approx 3.160$, $f_2 = \tfrac{27}{8} = 3.375$.
2. $3/n < 10^{-4}$ per $n > 30000$, quindi $n = 30001$ basta.
3. Per $n = 1$ il termine $f_{n-1} = f_0$ non è definito, poiché contiene $1/0$; inoltre $n^2 - 1 = 0$.
:::

::: answer chk:cpl-subsequences
1. Sì, con $n_k = 2k + 1$. Sì, con $n_k = k^2$. No, l'indice 2 è usato due volte.
2. $a_{4k+1} = \sin(2k\pi + \pi/2) = 1$ e $a_{4k+3} = \sin(2k\pi + 3\pi/2) = -1$.
3. Per $1/n$ ogni termine è una vetta, poiché $1/m > 1/n$ per $n > m$. Per $a_n = n$ nessun termine è una vetta.
:::

::: answer chk:cpl-cauchy
1. Esiste un $\varepsilon > 0$ tale che per ogni $N$ esistono $m, n \ge N$ con $\lvert a_m - a_n \rvert \ge \varepsilon$.
2. $N = 100$. Per $m, n \ge 100$ sia $1/m$ sia $1/n$ appartengono a $(0, \tfrac1{100}]$, quindi differiscono per meno di $\tfrac1{100}$.
3. $\lvert a_{n+1} - a_n \rvert = 1/3^n$, quindi la proposizione si applica con $C = 1$ e $r = \tfrac13$. Dà $\lvert a_5 - L \rvert \le 3^{-5} / (1 - \tfrac13) = \tfrac{1}{162}$. In realtà $L = -\tfrac14$ e $a_5 = -\tfrac{20}{81}$, quindi l'errore è $\tfrac{1}{324}$.
:::

::: answer chk:cpl-limsup
1. $\limsup a_n = 1$ e $\liminf a_n = -1$.
2. $\sup_n a_n = a_2 = \tfrac32$ e $\limsup a_n = 1$.
3. No: per la condizione 1 della @prop:limsup-characterization solo un numero finito di termini supera $3.01$. Sì, e devono farlo: per la condizione 2 un numero infinito di termini supera $2.99$.
:::

## Esercizi

::: solution exr:cpl-recursions
1. I termini sono $1, \tfrac73, \tfrac{25}{9}, \tfrac{79}{27}, \dots$. Se $a_n < 3$ allora $a_{n+1} < (3 + 6)/3 = 3$, quindi $a_n < 3$ per ogni $n$. Inoltre $a_{n+1} - a_n = (6 - 2a_n)/3 > 0$. Il limite soddisfa $L = (L + 6)/3$, quindi $L = 3$.
2. Se $0 \le a_n < 3$ allora $0 < a_{n+1} < \sqrt{9} = 3$. Inoltre $a_{n+1}^2 - a_n^2 = 6 + a_n - a_n^2 = (3 - a_n)(2 + a_n) > 0$. Il limite soddisfa $L^2 = 6 + L$ e $L \ge 0$, quindi $L = 3$.
3. Se $0 < a_n \le \tfrac12$ allora $0 < a_{n+1} = a_n \cdot a_n \le \tfrac12 a_n < a_n$. La successione decresce ed è limitata inferiormente da 0. Il limite soddisfa $L = L^2$ e $L \le \tfrac12$, quindi $L = 0$. In realtà $a_n = 2^{-2^{n-1}}$.
:::

::: solution exr:cpl-divergence
1. $a_{2k} = 2k/(2k + 1) \to 1$ e $a_{2k+1} \to -1$.
2. $a_{3k} = \cos(2k\pi) = 1$ e $a_{3k+1} = \cos(2k\pi + 2\pi/3) = -\tfrac12$.
3. $a_{8k} = 1/(8k) \to 0$ e $a_{8k+2} = 1 + 1/(8k + 2) \to 1$.
4. Per $n$ dispari, $\sin^2(n\pi/2) = 1$, quindi $a_{2k+1} = 2k + 1$ non è limitata. Una successione convergente è limitata (@prop:convergent-bounded).
:::

::: solution exr:cpl-limsup-compute
1. I termini pari $2 - 1/n$ crescono verso 2 e i termini dispari $-(2 - 1/n)$ decrescono verso $-2$. Quindi $\sup_n a_n = \limsup a_n = 2$ e $\inf_n a_n = \liminf a_n = -2$, e né 2 né $-2$ è un termine.
2. L'esponente $n(n+1)/2$ è dispari per $n = 1, 2$ e pari per $n = 3, 4$, e lo schema si ripete con periodo 4. I termini sono $-1, -1, 1, 1, -1, -1, \dots$. Quindi $\sup = \limsup = 1$ e $\inf = \liminf = -1$, entrambi raggiunti.
3. I termini sono $2, 3, 0, \tfrac54, \tfrac{12}{5}, 0, \tfrac87, \tfrac94, 0, \dots$. L'estremo superiore è $a_2 = 3$ e l'estremo inferiore è 0, entrambi termini. I termini con $r_n = 2$ tendono a 2, e ogni termine è al massimo $2(1 + 1/n)$, quindi $\limsup a_n = 2$ per la @prop:limsup-characterization. I termini con $r_n = 0$ sono 0, quindi $\liminf a_n = 0$.
:::

::: solution exr:cpl-cauchy-check
1. Di Cauchy: per $m, n \ge N$, $\lvert a_m - a_n \rvert = \lvert 1/m - 1/n \rvert < 1/N$, che è minore di $\varepsilon$ quando $N > 1/\varepsilon$.
2. Non di Cauchy: $\lvert a_{n+1} - a_n \rvert = 2$ per ogni $n$, quindi per $\varepsilon = 1$ non esiste $N$.
3. Di Cauchy: $a_{n+1} - a_n = 1/(n+1)! \le 1/2^n$, poiché $(n+1)! \ge 2^n$ per induzione. Applica la @prop:cpl-geometric-steps con $C = 1$ e $r = \tfrac12$.
4. Non di Cauchy: $a_{2n} - a_n$ è una somma di $n$ termini, ciascuno almeno $1/\sqrt{2n}$, quindi è almeno $\sqrt{n/2} \ge 1/\sqrt{2}$. Quindi per $\varepsilon = \tfrac12$ non esiste $N$.
:::

::: solution exr:cpl-e-variants
1. $(1 + 1/n)^{2n} = e_n^2 \to e^2$.
2. $(1 + 1/n)^{n+5} = e_n (1 + 1/n)^5 \to e \cdot 1 = e$.
3. Per $n \ge 2$, $(1 - 1/n)^n = \bigl( n/(n-1) \bigr)^{-n} = \bigl( 1 + 1/(n-1) \bigr)^{-n} = 1/f_{n-1} \to 1/e$.
4. Sia $g_n = (1 + 1/(2n))^n$. Allora $g_n^2 = (1 + 1/(2n))^{2n} = e_{2n}$, una sottosuccessione di $(e_n)$, quindi $g_n^2 \to e$ per la @prop:cpl-subsequence-limit. Per l'@exr:seq-root-limit, $g_n \to \sqrt{e}$.
:::

::: solution exr:cpl-e-bounds
1. $e > e_6 \approx 2.5216 > 2.5$; il termine $e_5 \approx 2.4883$ non basta. $e < f_5 = (6/5)^6 = 46656/15625 \approx 2.9860 < 3$; il termine $f_4 \approx 3.0518$ non basta.
2. $f_n - e_n = e_n / n < 3/n$, quindi $n \ge 3000$ basta. Con la differenza esatta $e_n / n$, il più piccolo $n$ che va bene è 2718.
3. Entrambe le successioni sono strettamente monotone, quindi $e_n < e_{n+1} \le e$ e $e \le f_{n+1} < f_n$. Quindi $e$ differisce da ogni $e_n$ e da ogni $f_n$.
:::

::: solution exr:cpl-heron-compute
1. $3, \tfrac{19}{6}, \tfrac{721}{228}, \tfrac{1039681}{328776}$. Ciascun $p/q$ dopo il primo soddisfa $p^2 - 10 q^2 = 1$, quindi i difetti sono $-1$, $\tfrac1{36}$, $\tfrac1{51984}$ e $1/108093658176 \approx 9.3 \times 10^{-12}$.
2. $2, \tfrac94, \tfrac{161}{72}, \tfrac{51841}{23184}$, con $p^2 - 5q^2 = 1$ e difetti $-1$, $\tfrac1{16}$, $\tfrac1{5184}$ e $1/537497856$.
3. $1, \tfrac{11}{2}, \tfrac{161}{44} \approx 3.659, \tfrac{45281}{14168} \approx 3.196$. Poiché $x_1 = 1$ è molto inferiore a $\sqrt{10}$, il numero $c/x_1 = 10$ è molto maggiore, e la media $5.5$ va troppo oltre. Tre passi portano il termine sotto $3.2$, e da lì in poi ogni passo eleva l'errore al quadrato.
4. Per $n \ge 2$, $x_n \ge \sqrt{c}$, quindi $2 x_n \ge 2 \sqrt{c}$ nell'@eq:cpl-heron-error. Per $c = 10$: $x_3 - \sqrt{10} \approx 3.04 \times 10^{-6}$, quindi $x_4 - \sqrt{10} \le (3.04 \times 10^{-6})^2 / 6.32 \approx 1.5 \times 10^{-12}$. Infatti $x_4 = 3.16227766016984\dots$ e $\sqrt{10} = 3.16227766016838\dots$, quindi $x_4$ ha 11 decimali corretti.
:::

::: solution exr:cpl-pell-recursion
1. $0, \tfrac12, \tfrac25, \tfrac5{12}, \tfrac{12}{29}, \tfrac{29}{70}$. Non è monotona: i termini vanno su, giù, su, giù.
2. Se $0 \le a_n \le \tfrac12$, allora $2 \le 2 + a_n \le \tfrac52$ e $\tfrac25 \le a_{n+1} \le \tfrac12$. Inoltre $a_{n+1} - a_n = \dfrac{1}{2 + a_n} - \dfrac{1}{2 + a_{n-1}} = \dfrac{a_{n-1} - a_n}{(2 + a_n)(2 + a_{n-1})}$, e il denominatore è almeno 4.
3. Per induzione $\lvert a_{n+1} - a_n \rvert \le 4^{-(n-1)} \lvert a_2 - a_1 \rvert = 2 \cdot 4^{-n}$. Quindi la @prop:cpl-geometric-steps si applica con $C = 2$ e $r = \tfrac14$. Il limite $L \in [0, \tfrac12]$ soddisfa $L(2 + L) = 1$, quindi $L = \sqrt{2} - 1 \approx 0.41421$. Confronta con $\tfrac{29}{70} \approx 0.41429$.
:::

::: solution exr:cpl-nested-roots
Sia $L = \tfrac12 (1 + \sqrt{1 + 4c})$, la radice positiva di $L^2 = c + L$. Poiché $L^2 > c$, si ha $a_1 = \sqrt{c} < L$, e se $a_n < L$ allora $a_{n+1} = \sqrt{c + a_n} < \sqrt{c + L} = L$. Inoltre $a_2 = \sqrt{c + \sqrt{c}} > a_1$, e se $a_n > a_{n-1}$ allora $a_{n+1} = \sqrt{c + a_n} > \sqrt{c + a_{n-1}} = a_n$. Quindi la successione cresce ed è limitata superiormente da $L$. Il suo limite $M$ soddisfa $M^2 = c + M$ e $M \ge \sqrt{c} > 0$, quindi $M = L$. Per $c = 6$ il limite è 3, e per $c = 12$ è 4.
:::

::: solution exr:cpl-subsequence-tests
1. Sia $(a_n)$ crescente e $a_{n_k} \to L$. La sottosuccessione è crescente, quindi $a_{n_k} \le L$ per ogni $k$. Per ogni $n$ esiste un $k$ con $n_k \ge n$, e allora $a_n \le a_{n_k} \le L$. Quindi $(a_n)$ è limitata superiormente e converge per il @thm:monotone-convergence. Il suo limite coincide con il limite $L$ della sottosuccessione, per la @prop:cpl-subsequence-limit.
2. Supponiamo che $a_n \not\to L$. Allora esiste un $\varepsilon > 0$ tale che $\lvert a_n - L \rvert \ge \varepsilon$ per un numero infinito di $n$. Questi termini formano una sottosuccessione limitata, che ha una sottosuccessione convergente per il @thm:bolzano-weierstrass, con un limite $x$. Allora $\lvert x - L \rvert \ge \varepsilon$ per la @prop:limit-preserves-le. Questa è una sottosuccessione convergente di $(a_n)$ con un limite diverso da $L$: una contraddizione.
3. Sia $a_n = n$ per $n$ dispari e $a_n = 0$ per $n$ pari. Una sottosuccessione convergente è limitata, quindi da un certo $k$ in poi usa solo indici pari, e tende a 0. Ma $(a_n)$ diverge.
:::

::: solution exr:cpl-limsup-sum
1. Per ogni $n$ e $k \ge n$, $a_k + b_k \le S_n(a) + S_n(b)$, dove $S_n$ è l'estremo superiore della coda. Quindi $S_n(a + b) \le S_n(a) + S_n(b)$. Fai tendere $n$ a $\infty$.
2. $a_n = (-1)^n$ e $b_n = -(-1)^n$. Allora $a_n + b_n = 0$, quindi il membro di sinistra è 0 e quello di destra è 2.
3. Sia $b_n \to b$, quindi $\limsup b_n = b$ e $\limsup (-b_n) = -b$. La parte 1 dà $\limsup (a_n + b_n) \le \limsup a_n + b$. La parte 1 applicata a $a_n = (a_n + b_n) + (-b_n)$ dà $\limsup a_n \le \limsup (a_n + b_n) - b$.
4. $\inf \{ a_k : k \ge n \} = -\sup \{ -a_k : k \ge n \}$ per ogni $n$. Fai tendere $n$ a $\infty$.
:::

::: solution exr:cpl-subsequential-limits
1. $E = \{-1, 1\}$; $E = \{0\}$; $E = \{0, 1, 2\}$.
2. Per la @prop:cpl-limsup-subsequence, $\limsup a_n \in E$ e ogni $x \in E$ soddisfa $x \le \limsup a_n$.
3. Scegli gli indici uno alla volta. Poiché $x_k \in E$, qualche sottosuccessione tende a $x_k$, quindi $\lvert a_n - x_k \rvert < 1/k$ per un numero infinito di $n$. Scegli $n_k > n_{k-1}$ tra essi. Allora $\lvert a_{n_k} - x \rvert \le 1/k + \lvert x_k - x \rvert \to 0$, quindi $x \in E$.
4. Elenca le frazioni $j/q$ per $q = 1, 2, 3, \dots$ e $j = 0, 1, \dots, q$ in questo ordine: $0, 1, 0, \tfrac12, 1, 0, \tfrac13, \tfrac23, 1, \dots$. Ogni razionale in $[0, 1]$ compare infinite volte, quindi appartiene a $E$. Ogni $x \in [0, 1]$ è limite di razionali in $[0, 1]$ (@thm:reals-rationals-dense), quindi $x \in E$ per la parte 3. Tutti i termini appartengono a $[0, 1]$, quindi $E \subseteq [0, 1]$.
:::

::: solution exr:cpl-mct-implies-complete
Sia $A$ non vuoto con un maggiorante $b$, e scegli $a \in A$. Costruisci gli intervalli $[c_k, d_k]$ con $c_0 = a$ e $d_0 = b$. Mantieni due proprietà: $d_k$ è un maggiorante di $A$, e qualche elemento di $A$ è almeno $c_k$. Sia $m$ il punto medio. Se $m$ è un maggiorante, poni $[c_{k+1}, d_{k+1}] = [c_k, m]$; altrimenti poni $[c_{k+1}, d_{k+1}] = [m, d_k]$. Entrambe le proprietà valgono di nuovo, e $d_k - c_k = (b - a)/2^k$.

La successione $(c_k)$ cresce ed è limitata superiormente da $b$, quindi converge a un certo $s$. La successione $(-d_k)$ cresce ed è limitata superiormente da $-a$, quindi $(d_k)$ converge a un certo $t$. Per la proprietà archimedea $1/2^k \le 1/k \to 0$, quindi $t - s = \lim (d_k - c_k) = 0$.

Ora $s$ è un maggiorante: ogni $x \in A$ soddisfa $x \le d_k$ per ogni $k$, quindi $x \le t = s$. E nessun $u < s$ è un maggiorante: scegli $k$ con $c_k > u$; qualche $x \in A$ soddisfa $x \ge c_k > u$. Quindi $s = \sup A$.
:::

::: hint exr:cpl-cauchy-implies-complete
Costruisci $c_k$ e $d_k$ come nella soluzione dell'@exr:cpl-mct-implies-complete. Per $m > n$ sia $c_m$ sia $c_n$ appartengono a $[c_n, d_n]$, quindi $\lvert c_m - c_n \rvert \le (b - a)/2^n$. Per la proprietà archimedea $(c_k)$ è una successione di Cauchy, quindi converge a un certo $s$. Allora anche $d_k = c_k + (b - a)/2^k \to s$, e l'ultimo paragrafo di quella soluzione mostra che $s = \sup A$.
:::

::: solution exr:cpl-root-test-limsup
1. Se $q < 1$, scegli $r$ con $q < r < 1$. La condizione 1 della @prop:limsup-characterization con $\varepsilon = r - q$ dà $\sqrt[n]{a_n} < r$, quindi $a_n < r^n$ per $n \ge N$. La serie converge per confronto con la serie geometrica (@thm:comparison-test). Se $q > 1$, la condizione 2 con $\varepsilon = q - 1$ dà $\sqrt[n]{a_n} > 1$, quindi $a_n > 1$ per un numero infinito di $n$. Allora $a_n \not\to 0$, e la serie diverge per la @prop:ser-terms-to-zero.
2. Le radici sono $\tfrac12$ per $n$ pari e $\tfrac13$ per $n$ dispari, quindi non hanno limite, e $q = \tfrac12 < 1$. La serie converge. Nemmeno il criterio del rapporto decide: $a_{n+1}/a_n$ è $(2/3)^n / 3$ per $n$ pari e $(3/2)^n / 2$ per $n$ dispari.
:::

::: hint exr:cpl-sin-n-dense
Il principio dei cassetti fornisce interi $k < l$ con $\lvert (l - k) - 2\pi m \rvert < 2\pi / N$ per un opportuno intero $m$. Sia $h = l - k$ e $\delta = h - 2\pi m$. Allora $\delta \ne 0$, poiché $\pi$ è irrazionale, e $\sin(n + jh) = \sin(n + j\delta)$ per ogni $j$. I punti $j\delta$ per $j = 1, 2, 3, \dots$ percorrono un intervallo di lunghezza $2\pi$ con passi più corti di $2\pi/N$. Quindi per ogni $t$ qualche $jh$ ha $\sin(jh)$ a meno di $2\pi/N$ da $\sin t$, poiché $\lvert \sin x - \sin y \rvert \le \lvert x - y \rvert$. Fai crescere $N$ e scegli gli indici in modo crescente.
:::
