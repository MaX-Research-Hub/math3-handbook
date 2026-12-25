---
title: Soluzioni
source: content/S24-precalculus/08-sequence-limits/solutions.md
source_hash: "575ef504"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sql-tables
1. I termini sono $1, \frac32, \frac53, \frac74, \frac95$. Poiché $a_n = 2 - \frac1n$, i punti salgono verso l'altezza 2 e non la raggiungono mai.
2. I termini sono $0$, $\sqrt2 = 1.414$, $1.848$, $1.962$ e $1.990$. Sembrano avvicinarsi a 2.
3. $x_1 = \frac12\left(2 + \frac32\right) = 1.75$ e $x_2 = \frac12\left(1.75 + \frac{3}{1.75}\right) = 1.732\,14$. Approssimano $\sqrt3 = 1.732\,05\ldots$
4. Il percorso si avvicina al punto $(L, L)$. I suoi vertici stanno a turno sul grafico e sulla retta, quindi il punto a cui si avvicinano sta su entrambi: $L = g(L)$.
:::

::: answer chk:sql-tends
1. $\frac3n < 0.01$ quando $n > 300$, quindi $N = 301$.
2. $\left|\frac{n}{n + 1} - 1\right| = \frac{1}{n + 1}$, che è minore di $\varepsilon$ quando $n + 1 > \frac{1}{\varepsilon}$. Qualsiasi intero $N > \frac1\varepsilon - 1$ va bene. Per $\varepsilon = 0.05$ serve $n + 1 > 20$, quindi il più piccolo $N$ è 20.
3. No. Se tendesse a $L$, con $\varepsilon = \frac12$ sia l'1 sia lo 0 comparirebbero da $N$ in poi, quindi $|1 - L| < \frac12$ e $|L - 0| < \frac12$. Allora $1 \le |1 - L| + |L| < 1$, il che è impossibile.
4. $(-1)^n$ è limitata da 1 e non ha limite. $a_n = n$ non è limitata.
:::

::: answer chk:sql-rules
1. Dividendo per $n^3$ si ottiene $\frac{5 - 1/n^2}{2 + 7/n^3} \to \frac52$. Dividendo per $n^2$ si ottiene $\frac{4/n + 1/n^2}{1 + 1/n^2} \to \frac01 = 0$.
2. $-\frac{1}{\sqrt n} \le \frac{\cos(n^2)}{\sqrt n} \le \frac{1}{\sqrt n}$, e $\frac{1}{\sqrt n} \to 0$ per la @sec:sql-tends. Il teorema del confronto dà limite 0.
3. $\sqrt{n + 1} - \sqrt n = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt n} = \frac{1}{\sqrt{n + 1} + \sqrt n}$, che sta tra 0 e $\frac{1}{\sqrt n}$. Il teorema del confronto dà limite 0.
4. $L = \frac{L}{2} + 3$ dà $L = 6$.
:::

::: answer chk:sql-growth
1. $n^2 - 10n > 1000$ quando $n > 5 + \sqrt{1025} = 37.02\ldots$, poiché $n^2 - 10n$ cresce per $n \ge 5$. Quindi $N = 38$: $38^2 - 380 = 1064$, mentre $37^2 - 370 = 999$.
2. Il rapporto è $\frac{(n + 1)^3}{3^{n+1}} \cdot \frac{3^n}{n^3} = \frac13\left(1 + \frac1n\right)^3 \to \frac13 < 1$.
3. $1.01^n$ cresce più in fretta, per la @prop:sql-ladder con $k = 100$ e $b = 1.01$. Eppure a $n = 100$ si ha $n^{100} = 10^{200}$ mentre $1.01^{100} = 2.70\ldots$
4. La successione ha un limite $L$. Per l'@ex:sql-fixed, $L = 2$.
:::

::: answer chk:sql-e
1. $\left(1 + \frac{1}{2n}\right)^{2n} = a_{2n}$, un termine della stessa successione, quindi tende a $e$. Inoltre $\left(1 + \frac1n\right)^{n+5} = a_n\left(1 + \frac1n\right)^5 \to e \cdot 1 = e$.
2. L'errore è circa $\frac{e}{2n}$, e per quattro decimali serve un errore inferiore a $0.000\,05$. Quindi $n > \frac{e}{0.0001} \approx 27\,000$.
3. $\frac{1}{8! \cdot 8} = 3.1 \cdot 10^{-6}$ è troppo grande, mentre $\frac{1}{9! \cdot 9} = 3.1 \cdot 10^{-7}$ è abbastanza piccolo. Quindi $n = 9$.
4. $p_4 = 4 \cdot \frac{\sqrt2}{2} = 2\sqrt2 = 2.828$ e $p_8 = 8\sin\frac{\pi}{8} = 3.061$. Le stime dal basso sono $\pi - \frac{\pi^3}{32} = 2.173$ e $\pi - \frac{\pi^3}{128} = 2.899$, ed entrambi i valori stanno tra la stima dal basso e $\pi$.
:::

## Esercizi

::: solution exr:sql-terms
(a) $0, \frac13, \frac12, \frac35, \frac23$. Poiché $a_n = 1 - \frac{2}{n + 1}$, i punti salgono verso 1. (b) $-2, 4, -8, 16, -32$: i punti saltano da una parte all'altra dello 0 e se ne allontanano, quindi non c'è limite. (c) $-1, 1, -1, 1, -1$: è $(-1)^n$, senza limite. (d) $d_n = 1 + \frac{(-1)^n}{n}$ dà $0, \frac32, \frac23, \frac54, \frac45$, che saltano attorno a 1 e se ne avvicinano.
:::

::: solution exr:sql-find-n
$|a_n - 1| = \frac{2}{n} < 0.01$ quando $n > 200$, quindi $N = 201$. Per ogni $\varepsilon > 0$, un intero $N > \frac{2}{\varepsilon}$ garantisce $\frac2n \le \frac2N < \varepsilon$ per ogni $n \ge N$. Quindi $a_n \to 1$.
:::

::: solution exr:sql-rational
(a) Dividi per $n$: $\frac{7 - 2/n}{3 + 4/n} \to \frac73$. (b) Dividi per $n^3$: $\frac{1/n + 1/n^3}{2 - 1/n^2} \to 0$. (c) $\frac{4n^2 + 4n + 1}{n^2 + 5} \to 4$. (d) $\frac{n^3}{n^2 + 1} = n - \frac{n}{n^2 + 1} > n - 1$, che supera ogni valore, quindi non c'è limite.
:::

::: solution exr:sql-cobweb-draw
Da 0: $0, 1, 1.5, 1.75, 1.875$. Da 4: $4, 3, 2.5, 2.25, 2.125$. Entrambi si avvicinano a 2, dove la retta $y = \frac{x}{2} + 1$ incontra $y = x$. Il primo diagramma a ragnatela sale a gradini da sotto e il secondo scende da sopra. Poiché $x_{n+1} - 2 = \frac{x_n}{2} - 1 = \frac{x_n - 2}{2}$, si ottiene $x_n - 2 = \frac{x_0 - 2}{2^n}$, che tende a 0 per il @thm:gsq-size.
:::

::: solution exr:sql-heron5
$x_1 = 2.25$, $x_2 = 2.236\,111$ e $x_3 = 2.236\,067\,978$. Hanno 1, 3 e 9 decimali esatti. Gli errori $0.014$, $4.3 \cdot 10^{-5}$ e $4 \cdot 10^{-10}$ seguono la regola $x_{n+1} - \sqrt5 = \frac{(x_n - \sqrt5)^2}{2x_n}$.
:::

::: solution exr:sql-sign
Supponiamo che $L < 0$ e sia $\varepsilon = -L > 0$. Da un certo $N$ in poi, $|a_n - L| < -L$, quindi $a_n < L + (-L) = 0$. Questo contraddice $a_n \ge 0$. Quindi $L \ge 0$. Per la seconda parte, $b_n - a_n \ge 0$ e $b_n - a_n \to B - A$ per il @thm:sql-rules, quindi $B - A \ge 0$. Con $a_n = 0$ e $b_n = \frac1n$ si ha $a_n < b_n$ per ogni $n$, ma entrambi i limiti sono 0.
:::

::: solution exr:sql-squeeze-use
(a) $\frac{1}{n^2} \le \frac{2 + \sin n}{n^2} \le \frac{3}{n^2}$, quindi il limite è 0. (b) I termini stanno tra $-\frac{1}{\sqrt n}$ e $\frac{1}{\sqrt n}$, quindi il limite è 0. (c) $1 - \frac1n \le \frac{n + \cos n}{n} \le 1 + \frac1n$, quindi il limite è 1. (d) $\frac{10n}{3} - 1 < \lfloor \frac{10n}{3} \rfloor \le \frac{10n}{3}$, quindi i termini stanno tra $\frac{10}{3} - \frac1n$ e $\frac{10}{3}$, e il limite è $\frac{10}{3}$.
:::

::: solution exr:sql-conjugate
$$ \sqrt{n^2 + n} - n = \frac{(n^2 + n) - n^2}{\sqrt{n^2 + n} + n} = \frac{n}{\sqrt{n^2 + n} + n} = \frac{1}{\sqrt{1 + \frac1n} + 1}. $$
Per la @prop:sql-inside, $\sqrt{1 + \frac1n} \to 1$, quindi il limite è $\frac12$. Dire «sono entrambi circa $n$» non tiene conto di quanto è grande l'errore. Entrambi i numeri sono grandi, e un errore piccolo rispetto a $n$ può comunque essere $\frac12$. Infatti $\sqrt{n^2 + n}$ è vicino a $n + \frac12$.
:::

::: solution exr:sql-infinity
Per $n \ge 4$, $n^2 - 3n = n(n - 3) \ge n$. Data una soglia $M$, sia $N$ un numero intero con $N \ge 4$ e $N > M$. Allora $n^2 - 3n \ge n \ge N > M$ per ogni $n \ge N$. Per la seconda successione, $(n + 1)(n - 1) + 2 = n^2 + 1$, quindi $\frac{n^2 + 1}{n + 1} = n - 1 + \frac{2}{n + 1} > n - 1$, che è maggiore di $M$ per ogni $n > M + 1$.
:::

::: solution exr:sql-geometric
$S_n = \frac{a}{1 - r} - \frac{a}{1 - r}\,r^n$. Poiché $|r| < 1$, $r^n \to 0$ per il @thm:gsq-size e il teorema del confronto. Per le parti 1 e 2 del @thm:sql-rules, $S_n \to \frac{a}{1 - r} - 0 = \frac{a}{1 - r}$.
:::

::: solution exr:sql-compare
(a) $\log_2 n$, $\sqrt n$, $n^3$, $1.5^n$, $3^n$, $n!$, $n^n$. Per la prima coppia, prendi $k$ con $2^k \le n < 2^{k+1}$: allora $\frac{\log_2 n}{\sqrt n} < \frac{k + 1}{(\sqrt2)^k}$, che tende a 0 per la @prop:sql-ladder con $b = \sqrt2$. Inoltre $\frac{1.5^n}{3^n} = \left(\frac12\right)^n \to 0$. Gli altri passi sono nella @prop:sql-ladder. (b) $\frac{n^5}{2^n} \to 0$, quindi $\frac{2^n}{n^5} \to \infty$ per la @prop:sql-reciprocal. $\frac{10^n}{n!} \to 0$. E $\frac{n^2 \cdot 2^n}{3^n} = \frac{n^2}{1.5^n} \to 0$.
:::

::: hint exr:sql-nth-root
Tutti i termini dello sviluppo binomiale di $(1 + d_n)^n$ sono almeno 0. Tieni solo il termine $\binom{n}{2} d_n^2$.
:::

::: solution exr:sql-nth-root
Per $n \ge 2$, il teorema del binomio dà $n = (1 + d_n)^n \ge \binom{n}{2} d_n^2 = \frac{n(n - 1)}{2}\,d_n^2$. Quindi $d_n^2 \le \frac{2}{n - 1}$ e $0 \le d_n \le \sqrt{\frac{2}{n - 1}}$. Il secondo membro tende a 0 per la @prop:sql-inside, quindi $d_n \to 0$ per il teorema del confronto, e $n^{1/n} = 1 + d_n \to 1$.
:::

::: hint exr:sql-nested
Se $a < b$, allora $\sqrt{2 + a} < \sqrt{2 + b}$, e $\sqrt{2 + b} < 2$ quando $b < 2$.
:::

::: solution exr:sql-nested
Per $n = 1$: $x_1 = 1$ e $x_2 = \sqrt3 = 1.73$, quindi $1 \le x_1 < x_2 < 2$. Se $1 \le x_n < x_{n+1} < 2$, allora $x_{n+2} = \sqrt{2 + x_{n+1}} > \sqrt{2 + x_n} = x_{n+1}$, e $x_{n+2} < \sqrt{2 + 2} = 2$. Inoltre $x_{n+1} > x_n \ge 1$. Per induzione l'affermazione vale per ogni $n$. La successione cresce ed è limitata superiormente da 2, quindi ha un limite per il @thm:sql-monotone, e per l'@ex:sql-fixed il limite è 2. Da $x_1 = 3$ i termini $3, \sqrt5 = 2.236, 2.058, \dots$ decrescono e restano sopra 2, con la stessa induzione con le disuguaglianze invertite. Quindi tendono ancora a 2.
:::

::: hint exr:sql-e-squared
$\left(1 + \frac1n\right)^{2n} = a_n \cdot a_n$, e $\left(1 + \frac{1}{2n}\right)^{n} = \sqrt{a_{2n}}$.
:::

::: solution exr:sql-e-squared
Per la regola del prodotto, $a_n^2 \to e^2$. Per il secondo, sia $\varepsilon > 0$ e prendi $N$ tale che $|a_n - e| < \varepsilon$ per $n \ge N$. Per $n \ge N$ si ha anche $2n \ge N$, quindi $|a_{2n} - e| < \varepsilon$. Quindi $a_{2n} \to e$. Poiché $\left(1 + \frac{1}{2n}\right)^{n} = \sqrt{a_{2n}}$, la @prop:sql-inside dà limite $\sqrt{e} = 1.648\ldots$
:::

::: hint exr:sql-fibonacci
$\frac{F_{n+2}}{F_{n+1}} = \frac{F_{n+1} + F_n}{F_{n+1}}$. Per la disuguaglianza, scrivi $r_{n+1} - \varphi = \frac{1}{r_n} - \frac{1}{\varphi}$ con denominatore comune.
:::

::: solution exr:sql-fibonacci
$r_{n+1} = \frac{F_{n+1} + F_n}{F_{n+1}} = 1 + \frac{F_n}{F_{n+1}} = 1 + \frac{1}{r_n}$, e $r_n \ge 1$ poiché $F_{n+1} \ge F_n$. Allora
$$ |r_{n+1} - \varphi| = \left|\frac{1}{r_n} - \frac{1}{\varphi}\right| = \frac{|\varphi - r_n|}{r_n\varphi} \le \frac{|r_n - \varphi|}{\varphi}. $$
Per induzione $|r_n - \varphi| \le \frac{|r_1 - \varphi|}{\varphi^{n-1}}$. Poiché $\frac{1}{\varphi} = 0.618 < 1$, il secondo membro tende a 0 per il @thm:gsq-size, e $r_n \to \varphi$.
:::

::: hint exr:sql-outside
Scrivi $\tan\frac{\pi}{n} = \frac{\sin(\pi/n)}{\cos(\pi/n)}$, così che $q_n = \frac{p_n}{\cos(\pi/n)}$.
:::

::: solution exr:sql-outside
$q_6 = 6\tan\frac{\pi}{6} = \frac{6}{\sqrt3} = 2\sqrt3 = 3.464$ e $q_{96} = 3.142\,71$, che è minore di $3\frac17 = 3.142\,857$. Poiché $\frac{\pi}{n} \to 0$, la @prop:sql-inside dà $\cos\frac{\pi}{n} \to \cos 0 = 1$. Con $p_n \to \pi$ dalla @prop:sql-pi, la regola del quoziente dà $q_n = \frac{p_n}{\cos(\pi/n)} \to \frac{\pi}{1} = \pi$.
:::

::: hint exr:sql-cesaro
Dato $\varepsilon$, scegli $N$ tale che $|a_n| < \frac{\varepsilon}{2}$ per $n > N$. Dividi la somma nei primi $N$ termini, che danno un numero fisso, e nel resto.
:::

::: solution exr:sql-cesaro
Sia $\varepsilon > 0$, scegli $N$ come nel suggerimento e poni $C = |a_1| + \dots + |a_N|$. Per $n > N$,
$$ |m_n| \le \frac{C}{n} + \frac{|a_{N+1}| + \dots + |a_n|}{n} < \frac{C}{n} + \frac{n - N}{n} \cdot \frac{\varepsilon}{2} < \frac{C}{n} + \frac{\varepsilon}{2}. $$
Per $n > \frac{2C}{\varepsilon}$ si ha anche $\frac{C}{n} < \frac{\varepsilon}{2}$, quindi $|m_n| < \varepsilon$. Se $a_n \to L$, applica questo a $a_n - L \to 0$: la media di $a_k - L$ è $m_n - L$, quindi $m_n \to L$. Per $a_n = (-1)^n$, $m_n$ vale $-\frac1n$ oppure 0, quindi $m_n \to 0$, mentre $a_n$ non ha limite.
:::

::: hint exr:sql-sine-button
Dopo una pressione, $x_1$ sta in $[-1, 1]$. Per $0 < x_1 \le 1$, dimostra che i termini decrescono e restano positivi, e usa il @thm:sql-monotone. Per $x_1 < 0$ usa $\sin(-x) = -\sin x$.
:::

::: solution exr:sql-sine-button
$x_1 = \sin x_0$ sta in $[-1, 1]$. Se $x_1 = 0$, tutti i termini successivi sono 0. Se $0 < x_1 \le 1$, allora per induzione $0 < x_{n+1} = \sin x_n < x_n \le 1$. I termini decrescono e sono limitati inferiormente da 0, quindi hanno un limite $L$ in $[0, 1]$, e $\sin L = L$ come nell'@ex:sql-fixed. Se $L > 0$ allora $\sin L < L$, quindi $L = 0$. Se $x_1 < 0$, i termini sono gli opposti dei termini generati da $-x_1$, e anch'essi tendono a 0.

Per il tasto del coseno, ogni pressione moltiplica l'errore per un fattore al massimo $\sin 1 < 1$, quindi l'errore cala come una successione geometrica. Per il tasto del seno, $\frac{x_{n+1}}{x_n} = \frac{\sin x_n}{x_n}$ sta tra $\cos x_n$ e 1 per il @thm:nfo-sinc, quindi tende a 1. Non c'è un fattore fisso inferiore a 1, e i termini vanno verso 0 molto lentamente: dopo 100 pressioni valgono ancora $0.17$.
:::
