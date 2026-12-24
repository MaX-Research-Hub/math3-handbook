---
title: Soluzioni
source: content/S20-sequences-and-series/01-number-patterns/solutions.md
source_hash: "5fc2f40c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:npt-lists
1. $7, 14, 21, 28, 35$, e $a_4 = 28$.
2. I primi sono $2, 3, 5, 7, 11, \dots$, quindi $a_5 = 11$ e $n = 5$.
3. No. Hanno gli stessi numeri, ma i loro primi termini sono diversi, quindi sono successioni diverse.
4. Con l'indice da 0, $a_n = 3^n$. Con l'indice da 1, $a_n = 3^{n-1}$.
:::

::: answer chk:npt-formulas
1. $2, 7, 12, 17$, e $-1, \frac14, -\frac19, \frac1{16}$.
2. $a_n = 5n + 1$, e $a_n = \frac{1}{2^n}$.
3. $4n - 3 = 200$ dà $n = \frac{203}{4}$, quindi 200 non è un termine. $4n - 3 = 201$ dà $n = 51$, quindi $201 = a_{51}$.
4. $a_{n+1} = (n + 1)^2 - (n + 1) = n^2 + n$, e $a_{2n} = 4n^2 - 2n$.
:::

::: answer chk:npt-differences
1. Le differenze sono $5, 7, 9, 11$, e le seconde differenze sono $2, 2, 2$.
2. Qui $s = 2$. I numeri $a_n - n^2$ sono $1, 3, 5, 7$, con regola $2n - 1$. Quindi $a_n = n^2 + 2n - 1$.
3. Per la @prop:npt-linear, $a_n = 30 - 4(n - 1) = 34 - 4n$, e $a_{20} = -46$.
4. Per la @prop:npt-quadratic sono tutte $2 \cdot 5 = 10$.
:::

::: answer chk:npt-many-rules
1. Raddoppiando si ottiene $2, 4, 8$, e aggiungendo 2 si ottiene $2, 4, 6$.
2. $g(n) = 5 + (n - 1)(n - 2)(n - 3)$. Qui $t \cdot 3! = 11 - 5$, quindi $t = 1$.
3. Una regione con 1 punto, e due regioni con 2 punti.
4. No. Il termine 31 è compreso tra $2^4 = 16$ e $2^5 = 32$, quindi non è una potenza di 2.
:::

::: answer chk:npt-behaviour
1. $a_{n+1} - a_n = -3 < 0$, quindi la successione decresce.
2. $\frac{a_{n+1}}{a_n} = \frac{3^{n+1}}{n + 2} \cdot \frac{n + 1}{3^n} = \frac{3n + 3}{n + 2} > 1$, poiché $3n + 3 > n + 2$.
3. I termini sono $-1, 2, -3, 4, \dots$, quindi non è né crescente né decrescente.
4. Serve $\frac1n < 0.01$, cioè $n > 100$. Quindi da $n = 101$ in poi.
:::

## Esercizi

::: solution exr:npt-first-terms
(a) $2, 5, 8, 11, 14$ (b) $2, 5, 10, 17, 26$ (c) $-1, 2, -3, 4, -5$ (d) $\frac12, \frac13, \frac14, \frac15, \frac16$
:::

::: solution exr:npt-find-formula
(a) $4n$ (b) $13 - 3n$ (c) $\frac{n}{n + 1}$ (d) $(-1)^n$ (e) $n^2 + 1$. Anche altre regole danno questi termini.
:::

::: solution exr:npt-step-formula
$7, 12, 17, 22, 27$. Le differenze sono 5, quindi $a_n = 7 + 5(n - 1) = 5n + 2$, e $a_{50} = 252$.
:::

::: solution exr:npt-is-term
(a) $4n + 2 = 150$ dà $n = 37$, quindi $150 = a_{37}$. E $4n + 2 = 152$ dà $n = \frac{150}{4} = 37.5$, che non è un numero intero, quindi 152 non è un termine.

(b) $n^2 - n - 72 = (n - 9)(n + 8) = 0$ dà $n = 9$, quindi $72 = b_9$. Poiché $b_9 = 72$, $b_{10} = 90$ e i termini crescono, 80 non è un termine.
:::

::: solution exr:npt-table
Differenze $1, 3, 5, 7, 9$, seconde differenze $2, 2, 2, 2$. I numeri $a_n - n^2$ sono $2, 0, -2, -4, \dots$, con regola $4 - 2n$. Quindi $a_n = n^2 - 2n + 4$.
:::

::: solution exr:npt-dots-line
I punti sono $(1, 7)$, $(2, 4)$, $(3, 1)$, $(4, -2)$ e $(5, -5)$. Si trovano sulla retta $y = 10 - 3x$, con pendenza $-3$, la differenza comune.
:::

::: solution exr:npt-up-down
(a) Decrescente: le differenze sono $-2$. (b) Decrescente: $(n + 1)^2 > n^2$, quindi $\frac{1}{(n+1)^2} < \frac{1}{n^2}$. (c) Nessuna delle due: $-3, -4, -3, 0$. (d) Crescente: $\frac{n-1}{n} = 1 - \frac1n$, e $\frac1n$ decresce.
:::

::: solution exr:npt-sticks
Differenze $6, 9, 12$, seconde differenze 3. I numeri $a_n - \frac32 n^2$ sono $\frac32, 3, \frac92, 6$, con regola $\frac32 n$. Quindi $a_n = \frac{3n(n + 1)}{2}$, e il triangolo di lato 10 usa 165 fiammiferi.
:::

::: solution exr:npt-three
Le differenze sono 5 e 9, e la seconda differenza è 4, quindi $p = 2$. I numeri $a_n - 2n^2$ sono $0, -1, -2$, con regola $1 - n$. Con il sistema: $p + q + r = 2$, $4p + 2q + r = 7$, $9p + 3q + r = 16$ si ottiene $3p + q = 5$ e $5p + q = 9$, quindi $p = 2$, $q = -1$, $r = 1$. Con entrambi i metodi, $a_n = 2n^2 - n + 1$ e $a_{10} = 191$.
:::

::: solution exr:npt-cubes
(a) $1, 8, 27, 64, 125, 216$; differenze $7, 19, 37, 61, 91$; seconde differenze $12, 18, 24, 30$; terze differenze $6, 6, 6$.

(b) $(n + 1)^3 - n^3 = 3n^2 + 3n + 1$. Per la @prop:npt-quadratic con $p = q = 3$, le sue differenze sono $6n + 6$. Queste hanno differenze 6 per la @prop:npt-linear.
:::

::: solution exr:npt-pancake
Differenze $2, 3, 4$, seconde differenze 1. I numeri $a_n - \frac12 n^2$ sono $\frac32, 2, \frac52, 3$, con regola $\frac n2 + 1$. Quindi $a_n = \frac{n^2 + n + 2}{2}$, e 10 tagli danno 56 pezzi.
:::

::: solution exr:npt-hundred
Prendiamo $f(n) = n^2$ con $f(5) = 25$ nella @prop:npt-any-next. Serve $t \cdot 24 = 75$, quindi $g(n) = n^2 + \frac{25}{8}(n - 1)(n - 2)(n - 3)(n - 4)$.
:::

::: solution exr:npt-big-term
Per 990 il discriminante di $n^2 - 3n - 990 = 0$ è $9 + 3960 = 3969 = 63^2$, quindi $n = \frac{3 + 63}{2} = 33$ e $990 = a_{33}$. Per 1000 è $4009$, che è compreso tra $63^2$ e $64^2$. Quindi $n$ non è un numero intero, e 1000 non è un termine.
:::

::: solution exr:npt-towards-two
(a) $a_{n+1} - a_n = \frac{2n + 3}{n + 4} - \frac{2n + 1}{n + 3} = \frac{(2n + 3)(n + 3) - (2n + 1)(n + 4)}{(n + 3)(n + 4)} = \frac{5}{(n + 3)(n + 4)} > 0$.

(b) $2 - a_n = \frac{2n + 6 - 2n - 1}{n + 3} = \frac{5}{n + 3} > 0$.

(c) Serve $\frac{5}{n + 3} < 0.01$, cioè $n + 3 > 500$. Quindi da $n = 498$ in poi.
:::

::: solution exr:npt-ratios
(a) Il rapporto è $\frac{n + 1}{3n}$, e $n + 1 < 3n$ per ogni $n \ge 1$. Quindi la successione decresce dal primo termine in poi.

(b) Il rapporto è $\frac{2}{n + 1}$. È 1 per $n = 1$, quindi $a_1 = a_2 = 2$, ed è minore di 1 per $n \ge 2$. La successione decresce dal secondo termine in poi.
:::

::: solution exr:npt-no-quadratic
Le differenze di $2^n$ sono $2^{n+1} - 2^n = 2^n$, e quindi le seconde differenze sono di nuovo $2^n$: $2, 4, 8, \dots$ Non sono costanti. Per la @prop:npt-quadratic, ogni formula $pn^2 + qn + r$ ha seconde differenze costanti $2p$. Quindi nessuna formula di questo tipo dà $2^n$.
:::

::: hint exr:npt-third
Togli $\frac s6 n^3$. Per l'@exr:npt-cubes le sue terze differenze sono $s$, quindi il resto ha terze differenze 0. Allora le sue seconde differenze sono costanti. Usa il @thm:npt-second.
:::

::: hint exr:npt-hexagons
La differenza $a_{n+1} - a_n$ è il nuovo anello, con $6n$ punti. Quindi le seconde differenze sono tutte 6. Usa il @thm:npt-second e i termini $a_1 = 1$ e $a_2 = 7$.
:::

::: hint exr:npt-sums
Le differenze di $(S_n)$ sono $S_{n+1} - S_n = a_{n+1}$. Per $a_n = n$, le somme iniziano con $1, 3, 6$.
:::
