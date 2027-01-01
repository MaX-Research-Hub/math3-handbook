---
title: Soluzioni
source: content/C1-numerical-analysis/06-quadrature/solutions.md
source_hash: "98233d8f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:qdr-differences
1. $\frac{h}{2} f''(\xi) \approx \frac{10^{-3}}{2} e = 1.36 \cdot 10^{-3}$.
2. Con $h = 10^{-12}$ la sottrazione cancella circa 12 cifre e l'errore di arrotondamento $u e/h \approx 3 \cdot 10^{-4}$ domina. Con $h = 10^{-4}$ domina l'errore di troncamento $e h^{2}/6 \approx 4.5 \cdot 10^{-9}$.
3. $\operatorname{Im}(1 + 0.1i)^{3} = 0.3 - 0.001 = 0.299$, quindi il passo complesso dà $2.99 = 3 - h^{2}$, come prevede $-\frac{h^{2}}{6} f'''(1) = -h^{2}$.
:::

::: answer chk:qdr-interpolatory
1. Per simmetria $\alpha_0 = \alpha_3 = p$ e $\alpha_1 = \alpha_2 = q$, con $2p + 2q = 3$ e $9p + 5q = 9$. Quindi $p = \frac{3}{8}$ e $q = \frac{9}{8}$.
2. La regola è esatta per $f = 1$, quindi $\sum_j w_j = \int_a^b 1 = b - a$.
3. Al più $10^{-10} \sum_j \lvert w_j \rvert$: $7.5 \cdot 10^{-10}$ per $n = 12$ e $10^{-10}$ per la regola di Simpson.
:::

::: answer chk:qdr-peano
1. $K(t) = \int_0^1 (x - t)_+^{0} \, dx - (0 - t)_+^{0} = 1 - t$ per $0 < t \le 1$, con $\int_0^1 K = \frac{1}{2}$. Quindi $E(f) = \frac{1}{2} f'(\xi)$.
2. Applica l'@eq:qdr-peano a $f = x^{m + 1}/(m + 1)!$, la cui derivata di ordine $m + 1$ è 1.
3. $E(x^{4}) = \frac{243}{5} - \frac{3}{8}(0 + 3 + 48 + 81) = -0.9$, e $-0.9/4! = -\frac{3}{80}$. Quindi $E(f) = -\frac{3}{80} f''''(\xi)$ su $[0, 3]$.
:::

::: answer chk:qdr-euler-maclaurin
1. $B_3 = x^{3} - \frac{3}{2} x^{2} + \frac{1}{2} x + c$ da $B_3' = 3B_2$, e $\int_0^1 B_3 = c = 0$.
2. $T_1(x^{2}) - \frac{1}{3} = \frac{1}{6}$, e $\frac{B_2}{2}(f'(1) - f'(0)) = \frac{1}{12} \cdot 2 = \frac{1}{6}$.
3. La regola dà $\frac{2\pi}{n} \sum_{j} e^{2\pi i jk/n}$, una somma di radici dell'unità, che vale 0 quando $n$ non divide $k$, come l'integrale. Prendi le parti reali.
:::

::: answer chk:qdr-gauss
1. I nodi sono $\frac{a + b}{2} + \frac{b - a}{2} x_j$ e i pesi $\frac{b - a}{2} w_j$.
2. Gli zeri di $p_n$ stanno in $(a, b)$ per il Capitolo 4. Quindi la regola non valuta mai $x^{-1/2} \cos x$ in 0, ma converge lentamente.
3. Il polinomio caratteristico è $\lambda(\lambda^{2} - \frac{1}{3} - \frac{4}{15}) = \lambda(\lambda^{2} - \frac{3}{5})$, con zeri $0$ e $\pm \sqrt{3/5}$.
:::

::: answer chk:qdr-clenshaw-curtis
1. Con $b_1 = 1$: $w_0 = w_2 = \frac{1}{2}(1 - \frac{1}{3}) = \frac{1}{3}$ e $w_1 = 1 + \frac{1}{3} = \frac{4}{3}$, i pesi di Simpson.
2. $\frac{1 + 8 + 12 + 8 + 1}{15} = 2$.
3. Per la funzione intera $e^{x}$, dove Gauss ha bisogno di circa la metà dei valori. Per gli altri due gli errori sono vicini, e Clenshaw-Curtis riutilizza i propri valori quando $n$ raddoppia.
:::

::: answer chk:qdr-adaptive
1. Circa $(0.74 - 0.75)/15 \approx -6.7 \cdot 10^{-4}$; il valore migliorato è $0.7393$.
2. In modo che le tolleranze degli intervalli accettati, $\mathit{tol} \, \lvert J \rvert/(b - a)$, si sommino a $\mathit{tol}$.
3. $\sin^{2}(4\pi x)$, che è nulla in $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ e ha integrale $\frac{1}{2}$.
4. $5^{12} \approx 2.4 \cdot 10^{8}$.
:::

## Esercizi

::: hint exr:qdr-central-sin
Gli errori previsti sono $-0.0900 \, h^{2}$.
:::

::: solution exr:qdr-central-sin
Gli errori sono $-9.0005 \cdot 10^{-4}$, $-9.0050 \cdot 10^{-6}$ e $-9.0050 \cdot 10^{-8}$. Poiché $-\frac{1}{6} \cos 1 = -0.090050$, la previsione è $-9.0050 \cdot 10^{-4}$, $-9.0050 \cdot 10^{-6}$ e $-9.0050 \cdot 10^{-8}$.
:::

::: hint exr:qdr-midpoint-degree
Prova $1$, $x$ e $x^{2}$ su $[-1, 1]$. Il polinomio di Legendre $P_1(x) = x$ ha zero $0$.
:::

::: solution exr:qdr-midpoint-degree
1. Su $[-1, 1]$ la regola è $2f(0)$. Dà $2$ e $0$ per $1$ e $x$, che sono corretti, e $0$ per $x^{2}$, contro $\frac{2}{3}$. Il grado è 1.
2. La regola di Gauss con un nodo ha il nodo nello zero $0$ di $P_1$ e il peso $\int_{-1}^{1} 1 = 2$, quindi è $2f(0)$.
:::

::: hint exr:qdr-two-point-gauss
Le potenze dispari danno 0 su entrambi i membri per simmetria.
:::

::: solution exr:qdr-two-point-gauss
1. Per $1$: $2 = \int 1$. Per $x$ e $x^{3}$: entrambi i membri valgono 0. Per $x^{2}$: $\frac{1}{3} + \frac{1}{3} = \frac{2}{3} = \int x^{2}$.
2. La regola dà $\frac{1}{9} + \frac{1}{9} = \frac{2}{9}$, e l'errore è $\frac{2}{5} - \frac{2}{9} = \frac{8}{45}$.
3. La regola dà $2 \cosh(1/\sqrt{3}) = 2.342696$, mentre $\int_{-1}^{1} e^{x} = 2 \sinh 1 = 2.350402$. La regola sbaglia per difetto di $7.7 \cdot 10^{-3}$.
:::

::: hint exr:qdr-second-difference-step
Il numeratore ha tre valori arrotondati, con coefficienti $1, -2, 1$, quindi il suo errore è al più $4 \varepsilon M_0$.
:::

::: solution exr:qdr-second-difference-step
1. Il numeratore calcolato è $f(x + h)(1 + \delta_+) - 2f(x)(1 + \delta_0) + f(x - h)(1 + \delta_-)$, che differisce da quello esatto al più di $(1 + 2 + 1) \varepsilon M_0$. Dividi per $h^{2}$ e aggiungi l'errore di troncamento $\frac{h^{2}}{12} f^{(4)}(\xi)$ della @prop:qdr-central-error.
2. Sia $g(h) = \frac{M_4 h^{2}}{12} + \frac{4 \varepsilon M_0}{h^{2}}$. Allora $g'(h) = \frac{M_4 h}{6} - \frac{8 \varepsilon M_0}{h^{3}}$ si annulla per $h_*^{4} = 48 \varepsilon M_0/M_4$. Lì i due termini di $g$ sono uguali, e $g(h_*) = \frac{8 \varepsilon M_0}{h_*^{2}} = \frac{2}{\sqrt{3}} \sqrt{\varepsilon M_0 M_4}$, che è dell'ordine di $\sqrt{\varepsilon}$.
3. Con $\varepsilon = u = 1.1 \cdot 10^{-16}$ e $M_0 = M_4 = e$: $h_* = (48u)^{1/4} \approx 2.7 \cdot 10^{-4}$, e la stima è $\frac{2}{\sqrt{3}} e \sqrt{u} \approx 3.3 \cdot 10^{-8}$. Quindi la seconda differenza dà circa 8 cifre di $f''$.
:::

::: hint exr:qdr-open-two
Lavora su $[0, 3]$ con $h = 1$ e i nodi $1$ e $2$. Per il nucleo, tratta separatamente i tre intervalli $[0, 1]$, $[1, 2]$, $[2, 3]$.
:::

::: solution exr:qdr-open-two
1. Su $[0, 3]$ le equazioni dei momenti sono $w_1 + w_2 = 3$ e $w_1 + 2w_2 = \frac{9}{2}$, quindi $w_1 = w_2 = \frac{3}{2}$. Riportando all'ampiezza $3h$ ottieni $\frac{3h}{2}$.
2. La regola è esatta per $1$ e $x$. Per $x^{2}$ dà $\frac{3}{2}(1 + 4) = 7.5$ contro $9$. Il grado è 1.
3. $K(t) = \frac{(3 - t)^{2}}{2} - \frac{3}{2} \bigl( (1 - t)_+ + (2 - t)_+ \bigr)$. Su $[0, 1]$ questa vale $\frac{(3 - t)^{2}}{2} - \frac{3}{2}(3 - 2t) = \frac{t^{2}}{2}$. Su $[1, 2]$ vale $\frac{(3 - t)^{2}}{2} - \frac{3}{2}(2 - t) = \frac{t^{2} - 3t + 3}{2}$, che è positivo poiché $9 - 12 < 0$. Su $[2, 3]$ vale $\frac{(3 - t)^{2}}{2}$. Quindi $K \ge 0$, e per l'@eq:qdr-peano-mean $E(f) = \frac{E(x^{2})}{2} f''(\xi) = \frac{9 - 7.5}{2} f''(\xi) = \frac{3}{4} f''(\xi)$. Su un intervallo di larghezza $3h$ il nucleo si scala per $h^{2}$ e l'integrale per $h$, il che dà $\frac{3h^{3}}{4} f''(\xi)$.
:::

::: hint exr:qdr-midpoint-kernel
$K(t) = \int_0^1 (x - t)_+ \, dx - (\frac{1}{2} - t)_+$.
:::

::: solution exr:qdr-midpoint-kernel
$\int_0^1 (x - t)_+ \, dx = \frac{(1 - t)^{2}}{2}$. Per $t \ge \frac{1}{2}$ il secondo termine è 0, quindi $K(t) = \frac{(1 - t)^{2}}{2}$. Per $t < \frac{1}{2}$, $K(t) = \frac{(1 - t)^{2}}{2} - (\frac{1}{2} - t) = \frac{t^{2}}{2}$. Entrambi i pezzi sono positivi, e $\int_0^1 K = 2 \int_0^{1/2} \frac{t^{2}}{2} \, dt = \frac{1}{24}$. Inoltre $E(x^{2})/2 = (\frac{1}{3} - \frac{1}{4})/2 = \frac{1}{24}$. Quindi $E(f) = \frac{1}{24} f''(\xi)$, che è positivo per $f$ convessa: la regola del punto medio sbaglia per difetto.
:::

::: hint exr:qdr-simpson-kernel
Per $t \ge 0$ solo il nodo $1$ dà un valore non nullo di $(x - t)_+^{3}$. Per la simmetria usa $(x - t)^{3} = (x - t)_+^{3} - (t - x)_+^{3}$ e il fatto che $E$ è nulla sui polinomi di terzo grado.
:::

::: solution exr:qdr-simpson-kernel
1. Per $0 \le t \le 1$, $\int_{-1}^{1} (x - t)_+^{3} \, dx = \frac{(1 - t)^{4}}{4}$, e la regola dà $\frac{1}{3}(1 - t)^{3}$. Quindi $K(t) = \frac{1}{6} \Bigl( \frac{(1 - t)^{4}}{4} - \frac{(1 - t)^{3}}{3} \Bigr) = \frac{(1 - t)^{3}}{6} \cdot \frac{3(1 - t) - 4}{12} = -\frac{(1 - t)^{3}(1 + 3t)}{72}$.
2. Poiché $E$ si annulla sul cubico $(x - t)^{3}$, $E((x - t)_+^{3}) = E((t - x)_+^{3})$. La regola e l'integrale non cambiano con $x \mapsto -x$, quindi $E((t - x)_+^{3}) = E((x + t)_+^{3})$, e questo vale $6K(-t)$. Quindi $K(t) = K(-t)$. Poi con $s = 1 - t$, $\int_{-1}^{1} K = -\frac{2}{72} \int_0^{1} s^{3}(4 - 3s) \, ds = -\frac{2}{72} \cdot \frac{2}{5} = -\frac{1}{90}$.
:::

::: hint exr:qdr-bernoulli-small
Scrivi l'@eq:qdr-bernoulli-recurrence per $k = 1, 2, 3, 4$ in ordine; ogni passo ha una nuova incognita.
:::

::: solution exr:qdr-bernoulli-small
1. $k = 1$: $1 + 2B_1 = 0$, quindi $B_1 = -\frac{1}{2}$. $k = 2$: $1 + 3B_1 + 3B_2 = 0$, quindi $B_2 = \frac{1}{6}$. $k = 3$: $1 + 4B_1 + 6B_2 + 4B_3 = 4B_3 = 0$, quindi $B_3 = 0$. $k = 4$: $1 + 5B_1 + 10B_2 + 10B_3 + 5B_4 = \frac{1}{6} + 5B_4 = 0$, quindi $B_4 = -\frac{1}{30}$.
2. $B_4(x) = x^{4} - 2x^{3} + x^{2} - \frac{1}{30}$, e $\int_0^1 B_4 = \frac{1}{5} - \frac{1}{2} + \frac{1}{3} - \frac{1}{30} = 0$.
3. Con $B_5 = 0$, il caso $k = 6$ è $1 - \frac{7}{2} + 21 \cdot \frac{1}{6} - 35 \cdot \frac{1}{30} + 7B_6 = -\frac{1}{6} + 7B_6 = 0$, quindi $B_6 = \frac{1}{42}$.
:::

::: hint exr:qdr-three-point-gauss
I pesi in $\pm \sqrt{3/5}$ sono uguali per simmetria.
:::

::: solution exr:qdr-three-point-gauss
1. $5x^{3} - 3x = x(5x^{2} - 3)$, con zeri $0$ e $\pm \sqrt{3/5}$.
2. Sia $w_0$ il peso in 0 e $w_1$ gli altri due. Allora $w_0 + 2w_1 = 2$ e $2w_1 \cdot \frac{3}{5} = \frac{2}{3}$, quindi $w_1 = \frac{5}{9}$ e $w_0 = \frac{8}{9}$.
3. La regola dà $\frac{1}{9}(8 + 5e^{\sqrt{0.6}} + 5e^{-\sqrt{0.6}}) = 2.350337$, che sbaglia per difetto di $6.5 \cdot 10^{-5}$.
:::

::: hint exr:qdr-gauss-weights
Per il nodo $1/\sqrt{3}$, $\ell(x) = (\sqrt{3} x + 1)/2$.
:::

::: solution exr:qdr-gauss-weights
1. $\int_{-1}^{1} \ell = 1$ e $\int_{-1}^{1} \ell^{2} = \frac{1}{4} \int (3x^{2} + 2\sqrt{3} x + 1) = \frac{1}{4}(2 + 2) = 1$.
2. $\ell_0(x) = \frac{x(x - 1)}{2}$. Allora $\int_{-1}^{1} \ell_0 = \frac{1}{3}$, il peso, ma $\int_{-1}^{1} \ell_0^{2} = \frac{1}{4} \int (x^{4} - 2x^{3} + x^{2}) = \frac{1}{4} \bigl( \frac{2}{5} + \frac{2}{3} \bigr) = \frac{4}{15}$. Il polinomio $\ell_0^{2}$ ha grado 4, e la regola di Simpson è esatta solo fino al grado 3, quindi il ragionamento della @prop:qdr-gauss-weights-positive non si applica.
:::

::: hint exr:qdr-adaptive-hand
Usa $\sqrt{0.25} = 0.5$, $\sqrt{0.125} = 0.353553$, $\sqrt{0.375} = 0.612372$, $\sqrt{0.625} = 0.790569$ e $\sqrt{0.875} = 0.935414$.
:::

::: solution exr:qdr-adaptive-hand
1. $S_1 = \frac{1}{6}(0 + 4 \cdot 0.707107 + 1) = 0.638071$. Le metà danno $0.225592$ e $0.430934$, quindi $S_2 = 0.656526$ e $\delta = 0.018455 > 15 \cdot 10^{-3}$. Dividi.
2. Su $[0, \frac{1}{2}]$: $S_1 = 0.225592$, $S_2 = 0.232117$, $\delta = 0.006525 \le 15 \cdot 5 \cdot 10^{-4} = 0.0075$. Accetta $0.232117 + 0.006525/15 = 0.232552$. Su $[\frac{1}{2}, 1]$: $\delta = 2.8 \cdot 10^{-5}$, accetta $0.430964$. Il risultato è $0.663516$.
3. L'errore è $\frac{2}{3} - 0.663516 = 3.2 \cdot 10^{-3}$, tre volte la tolleranza. Quasi tutto deriva da $[0, \frac{1}{2}]$, dove l'errore vero di $S_2$ è $3.6 \cdot 10^{-3}$ mentre la stima $\delta/15$ è solo $4.4 \cdot 10^{-4}$. La stima suppone che dimezzare l'intervallo divida l'errore per 16. Per $\sqrt{x}$ su $[0, h]$ l'errore di Simpson è una costante per $h^{3/2}$, quindi dimezzare lo divide solo per $2^{3/2} \approx 2.8$.
:::

::: hint exr:qdr-midpoint-euler-maclaurin
La regola $T_{2n}$ usa i nodi vecchi e i punti medi, con passo $h/2$.
:::

::: solution exr:qdr-midpoint-euler-maclaurin
1. $T_{2n} = \frac{h}{2} \bigl( \frac{1}{2} f(a) + \sum_{k = 1}^{n - 1} f(a + kh) + \frac{1}{2} f(b) \bigr) + \frac{h}{2} \sum_{k = 0}^{n - 1} f(a + (k + \frac{1}{2})h) = \frac{1}{2}(T_n + M_n)$.
2. Scrivi $\Delta_k = f^{(2k - 1)}(b) - f^{(2k - 1)}(a)$. Per il @thm:qdr-euler-maclaurin con i passi $h/2$ e $h$,
$$ M_n - I = 2(T_{2n} - I) - (T_n - I) = \sum_{k = 1}^{m} \frac{B_{2k}}{(2k)!} \bigl( 2 \cdot 2^{-2k} - 1 \bigr) h^{2k} \Delta_k + 2R_m(h/2) - R_m(h) . $$
Il resto è al più $C_m (b - a) \max \lvert f^{(2m)} \rvert \bigl( 2 \cdot 2^{-2m} h^{2m} + h^{2m} \bigr) \le 3 C_m (b - a) h^{2m} \max \lvert f^{(2m)} \rvert$.
3. Per $k = 1$ il fattore $2^{-1} - 1 = -\frac{1}{2}$ moltiplica il coefficiente della regola dei trapezi $\frac{B_2}{2}$. Quindi l'errore principale di $M_n$ è $-\frac{h^{2}}{24} \Delta_1$, meno la metà dell'errore principale $\frac{h^{2}}{12} \Delta_1$ di $T_n$.
:::

::: hint exr:qdr-no-degree-2n
Per la parte 2, moltiplica il polinomio nodale per un polinomio di grado minore di $n$ e applica la regola.
:::

::: solution exr:qdr-no-degree-2n
1. Sia $q(x) = \prod_j (x - x_j)^{2}$, di grado $2n$. La regola dà $0$, poiché $q$ si annulla in ogni nodo. Ma $q \ge 0$ ed è positiva tranne in $n$ punti, quindi $\int \omega q > 0$.
2. Sia $r(x) = \prod_j (x - x_j)$ e sia $p$ un polinomio di grado minore di $n$. Allora $rp$ ha grado al più $2n - 1$, quindi $\int \omega rp = \sum_j w_j r(x_j) p(x_j) = 0$. Quindi $r$ è un polinomio monico di grado $n$ ortogonale a tutti i polinomi di grado inferiore, e per l'unicità del Capitolo 4 coincide con $p_n$. I nodi sono gli zeri di $p_n$, e la regola è esatta su ogni $\ell_j$, quindi $w_j = \int \omega \ell_j$: la regola è quella di Gauss.
:::

::: hint exr:qdr-golub-welsch-weights
Una matrice quadrata con $PP^{T} = I$ è invertibile, con inversa $P^{T}$.
:::

::: solution exr:qdr-golub-welsch-weights
1. Per $k, l < n$, $\pi_k \pi_l$ ha grado al più $2n - 2$, quindi la regola è esatta: $\sum_j w_j \pi_k(x_j) \pi_l(x_j) = \int \omega \pi_k \pi_l = \delta_{kl}$. Il primo membro è $(PP^{T})_{kl}$.
2. $P$ è $n \times n$ e $PP^{T} = I$, quindi $P^{T} = P^{-1}$ e $P^{T}P = I$. L'elemento diagonale $j$ di $P^{T}P$ è $w_j \sum_k \pi_k(x_j)^{2}$, quindi vale 1.
3. $\lVert \pi(x_j) \rVert^{2} = \sum_k \pi_k(x_j)^{2} = 1/w_j$, e $\pi_0 = (\int \omega)^{-1/2}$. Quindi $v^{(j)}_1 = \pi_0 \sqrt{w_j}$ e $(v^{(j)}_1)^{2} = w_j/\int \omega$.
:::

::: hint exr:qdr-complex-step-error
Le derivate $f^{(k)}(x)$ sono reali, e $i^{2j + 1} = (-1)^{j} i$.
:::

::: solution exr:qdr-complex-step-error
1. Per $0 < h < r$ la serie di Taylor $f(x + ih) = \sum_k f^{(k)}(x) (ih)^{k}/k!$ converge, e i suoi coefficienti sono reali. La parte immaginaria deriva dagli indici dispari $k = 2j + 1$: $\operatorname{Im} f(x + ih) = \sum_{j \ge 0} (-1)^{j} f^{(2j + 1)}(x) h^{2j + 1}/(2j + 1)!$. Dividi per $h$.
2. L'errore è $\sum_{j \ge 1} (-1)^{j} f^{(2j + 1)}(x) h^{2j}/(2j + 1)!$, e ogni termine ha modulo al più $M h^{2j}/r^{2j + 1}$. La somma geometrica è $\frac{M}{r} \cdot \frac{h^{2}/r^{2}}{1 - h^{2}/r^{2}} = \frac{M h^{2}}{r^{3}(1 - h^{2}/r^{2})}$.
:::

::: hint exr:qdr-compute-gauss-cc
Per la parte 2, usa $\rho = \lvert z + \sqrt{z^{2} - 1} \rvert$ in $z = i/4$, scegliendo la radice che dà $\rho > 1$.
:::

::: solution exr:qdr-compute-gauss-cc
1. Per $n = 64$ l'errore di Gauss è circa $2 \cdot 10^{-14}$, al livello dell'arrotondamento, e l'errore di Clenshaw-Curtis è $9.5 \cdot 10^{-13}$. Per $n = 128$ entrambi gli errori sono al livello dell'arrotondamento, da qualche unità di $10^{-16}$ a $10^{-15}$.
2. $\sqrt{z^{2} - 1} = i\sqrt{17}/4$, quindi $\rho = \frac{1 + \sqrt{17}}{4} \approx 1.281$. Allora $\rho^{-2n}$ vale $0.019$, $3.6 \cdot 10^{-4}$ e $1.3 \cdot 10^{-7}$ per $n = 8, 16, 32$, vicino agli errori di Gauss $2.3 \cdot 10^{-2}$, $4.4 \cdot 10^{-4}$ e $1.6 \cdot 10^{-7}$. Anche Clenshaw-Curtis qui segue $\rho^{-2n}$, ben al di sotto di $\rho^{-n} = 3.6 \cdot 10^{-4}$ per $n = 32$.
:::
