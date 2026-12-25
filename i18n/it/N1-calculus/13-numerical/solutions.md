---
title: Soluzioni
source: content/N1-calculus/13-numerical/solutions.md
source_hash: "7ac5a051"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:num-floating
1. $10^6$ appartiene a $[2^{19}, 2^{20})$, quindi il passo è $2^{19 - 52} = 2^{-33} \approx 1.16 \cdot 10^{-10}$. $10^{-3}$ appartiene a $[2^{-10}, 2^{-9})$, poiché $2^{-10} \approx 9.77 \cdot 10^{-4}$, quindi il passo è $2^{-62} \approx 2.17 \cdot 10^{-19}$.
2. Sì: $1 + 2^{-52} = (2^{52} + 1) \cdot 2^{-52}$. Il numero $1 + 3 \cdot 2^{-54} = 1 + 0.75 \cdot 2^{-52}$ sta tra i vicini $1$ e $1 + 2^{-52}$, più vicino al secondo, quindi $\operatorname{fl}(1 + 3 \cdot 2^{-54}) = 1 + 2^{-52}$.
3. $2u/h = 2 \cdot 1.11 \cdot 10^{-16}/10^{-12} \approx 2.2 \cdot 10^{-4}$, vicino al valore osservato $2.7 \cdot 10^{-4}$.
:::

::: answer chk:num-bisection
1. Serve $1/2^{n+1} < 10^{-9}$, cioè $2^{n+1} > 10^9$. Poiché $2^{29} \approx 5.4 \cdot 10^8$ e $2^{30} \approx 1.07 \cdot 10^9$, la risposta è $n = 29$.
2. $\lvert e_1 \rvert \le 10 \cdot 10^{-4} = 10^{-3}$, $\lvert e_2 \rvert \le 10^{-5}$ e $\lvert e_3 \rvert \le 10^{-9}$.
3. $e_{n+1}/e_n = 3^{-(2n + 1)} \to 0$, quindi la convergenza è lineare con ogni velocità $C > 0$. Non è quadratica: $e_{n+1}/e_n^2 = 3^{n^2 - 2n - 1} \to \infty$.
:::

::: answer chk:num-fixed-point
1. $\cos$ decresce su $[0, 1]$, e $\cos 1 \approx 0.540$, quindi manda $[0, 1]$ in $[0.540, 1]$. La sua derivata soddisfa $\lvert -\sin x \rvert \le \sin 1 \approx 0.842$, quindi la @prop:num-derivative-contraction dà $L = 0.85$.
2. Serve $0.9^n/0.1 \le 10^{-6}$, cioè $n \ge 7/\log_{10}(1/0.9) \approx 152.98$, quindi $n = 153$.
3. $x^2 = x$ dà $0$ e $1$. Poiché $g'(0) = 0$, il punto 0 è attrattivo; poiché $g'(1) = 2$, il punto 1 è repulsivo.
:::

::: answer chk:num-newton
1. $x_{n+1} = x_n - (x_n^2 - 5)/(2 x_n) = (x_n + 5/x_n)/2$. Quindi $x_1 = \tfrac94$ e $x_2 = \tfrac{161}{72}$.
2. $K \lvert e_3 \rvert \le (K \lvert e_0 \rvert)^8 = 0.2^8$, quindi $\lvert e_3 \rvert \le 0.2^8/2 \approx 1.3 \cdot 10^{-6}$.
3. $x_1 = 1 - 2/2 = 0$, e $f'(0) = 0$, quindi il passo successivo non è definito. Non esiste una radice reale da trovare.
:::

::: answer chk:num-quadrature
1. Con $h = 1$, $T_2 = 0/2 + 1 + 8/2 = 5$ e $S_2 = \tfrac13 (0 + 4 + 8) = 4$. La regola di Simpson è esatta, poiché è esatta per i polinomi di terzo grado.
2. Serve $h^2 \cdot 2/12 \le 10^{-4}$, cioè $n \ge \sqrt{1/(6 \cdot 10^{-4})} \approx 40.8$, quindi $n = 41$.
3. No. $\sin'' = -\sin \le 0$ su $[0, \pi]$, quindi ogni $\int w f''$ nel @lem:num-trapezoid-panel è almeno 0, e $T_n(f) \le \int_0^\pi \sin$.
:::

::: answer chk:num-richardson
1. $(4 \cdot \tfrac{17}{24} - \tfrac34)/3 = \tfrac{25}{36} = S_2$.
2. Con $p = 1$, l'@eq:num-richardson dà $2 A(h/2) - A(h)$.
3. $h = \tfrac12$, quindi $T_2 - h^2/16 = \tfrac{17}{24} - \tfrac1{64} = \tfrac{133}{192} \approx 0.692708$, con errore $-4.4 \cdot 10^{-4}$, contro $1.5 \cdot 10^{-2}$ per $T_2$.
:::

## Esercizi

::: solution exr:num-float-facts
1. $[1024, 2048) = [2^{10}, 2^{11})$, quindi il passo è $2^{10 - 52} = 2^{-42} \approx 2.3 \cdot 10^{-13}$.
2. $0.375 = 3 \cdot 2^{-3}$ lo è, con $m = 3 \cdot 2^{51}$ ed $e = -54$. Il numero $0.2$ non lo è, poiché il suo sviluppo binario non termina. $10^{20} = 5^{20} \cdot 2^{20}$, e $5^{20} \approx 9.5 \cdot 10^{13}$ sta tra $2^{46}$ e $2^{47}$, quindi $m = 5^{20} \cdot 2^6$ ed $e = 14$ vanno bene: è un numero in virgola mobile. $2^{-1050}$ non lo è, poiché il più piccolo numero positivo della definizione è $2^{-1022}$; il formato lo memorizza come uno dei numeri più piccoli con meno cifre.
:::

::: solution exr:num-contraction-check
1. $g'(x) = \tfrac12 - 1/x^2$ appartiene a $[-\tfrac12, \tfrac14]$ su $I$. Il minimo di $g$ è $g(\sqrt 2) = \sqrt 2$ e il massimo è $g(1) = g(2) = \tfrac32$, quindi $g(I) \subseteq I$. Una contrazione con $L = \tfrac12$; il punto fisso è $\sqrt 2$. Questa è l'iterazione di Erone.
2. $g$ manda $I$ in $[0, \tfrac19]$, e $\lvert g' \rvert = 2x \le \tfrac23$. Una contrazione con $L = \tfrac23$ e il punto fisso 0.
3. $g$ decresce, con $g(\tfrac32) = \tfrac53$ e $g(2) = \tfrac32$, quindi $g(I) \subseteq I$, e $\lvert g'(x) \rvert = 1/x^2 \le \tfrac49$. Una contrazione con $L = \tfrac49$; il punto fisso è $(1 + \sqrt 5)/2 \approx 1.618$.
4. Non è una contrazione. $g$ manda $I$ in $[-\tfrac38, \tfrac38]$, ma per $y = 0$ e $x = 1/n$, $\lvert g(x) - g(0) \rvert / \lvert x \rvert = 1 - 1/n^2$, che supera ogni $L < 1$ per $n$ abbastanza grande.
:::

::: solution exr:num-trapezoid-hand
1. $T_2 = \tfrac{31}{40} = 0.775$, $T_4 = \tfrac{5323}{6800} \approx 0.782794$ e $S_4 = \tfrac{8011}{10200} \approx 0.785392$.
2. Gli errori sono $-1.04 \cdot 10^{-2}$, $-2.60 \cdot 10^{-3}$ e $-6.0 \cdot 10^{-6}$. Le stime sono $h^2/6 = \tfrac1{24} \approx 4.2 \cdot 10^{-2}$ per $T_2$, $\tfrac1{96} \approx 1.0 \cdot 10^{-2}$ per $T_4$, e $24 h^4/180 \approx 5.2 \cdot 10^{-4}$ per $S_4$.
:::

::: solution exr:num-panels
Per $1/x$ su $[1, 3]$, $M_2 = 2$ e $M_4 = 24$. La stima per i trapezi è $2 h^2 \cdot 2/12 = h^2/3$, e $h^2/3 \le 10^{-8}$ con $h = 2/n$ richiede $n^2 \ge 4/(3 \cdot 10^{-8})$, cioè $n \ge 11548$. La stima di Simpson è $2 h^4 \cdot 24/180 = 4h^4/15$, che richiede $h \le 0.013916$, cioè $n \ge 144$.
:::

::: solution exr:num-heron-newton
1. $f'(x) = -1/x^2$, quindi $x - (1/x - a)/(-1/x^2) = x + x - a x^2 = x(2 - ax)$.
2. $1 - a x (2 - a x) = 1 - 2ax + a^2 x^2 = (1 - ax)^2$. Quindi $r_n = 1 - a x_n$ soddisfa $r_n = r_0^{2^n}$, che tende a 0 se e solo se $\lvert r_0 \rvert < 1$, cioè $0 < x_0 < 2/a$. Poiché $e_n = -r_n/a$, si ha $e_{n+1} = -a e_n^2$.
:::

::: solution exr:num-exactness
1. La sostituzione $t \mapsto t - c$ conserva il grado, quindi prendiamo $c = 0$. Per $1$: $\int_{-h}^h 1 = 2h = \tfrac{h}{3}(1 + 4 + 1)$. Per $t$: entrambi i membri sono 0. Per $t^2$: $\int_{-h}^h t^2 = \tfrac{2h^3}{3} = \tfrac{h}{3}(h^2 + 0 + h^2)$. Entrambi i membri sono lineari nella funzione, quindi la formula vale per ogni $q = \alpha + \beta t + \gamma t^2$.
2. Per $t^3$ entrambi i membri sono 0, poiché $t^3$ è dispari. Per $t^4$ il membro di sinistra è $\tfrac{2h^5}{5}$ e il membro di destra è $\tfrac{2h^5}{3}$.
:::

::: solution exr:num-cube-root
1. $x - (x^3 - 2)/(3x^2) = (2x^3 + 2)/(3x^2) = \tfrac13 (2x + 2/x^2)$.
2. $x_1 = \tfrac43$, $x_2 = \tfrac{91}{72}$, $x_3 = \tfrac{1126819}{894348}$, con errori $7.3 \cdot 10^{-2}$, $4.0 \cdot 10^{-3}$ e $1.2 \cdot 10^{-5}$. L'iterata successiva ha errore $1.2 \cdot 10^{-10}$.
3. Su $(0, \infty)$, $f'(x) = 3x^2 > 0$ e $f''(x) = 6x > 0$. Per $x_0 \ge \sqrt[3]{2}$, la @prop:num-newton-convex su $[\sqrt[3]{2}, x_0]$ dà la convergenza. Per $0 < x_0 < \sqrt[3]{2}$, la disuguaglianza tra media aritmetica e media geometrica dà $x_1 = \tfrac13 (x_0 + x_0 + 2/x_0^2) \ge \sqrt[3]{x_0 \cdot x_0 \cdot 2/x_0^2} = \sqrt[3]{2}$, e da $x_1$ in poi si applica il primo caso.
:::

::: solution exr:num-richardson-difference
1. Il teorema di Taylor con il resto di ordine 5 dà $f(x \pm h) = f \pm h f' + \tfrac{h^2}{2} f'' \pm \tfrac{h^3}{6} f''' + \tfrac{h^4}{24} f^{(4)} \pm \tfrac{h^5}{120} f^{(5)}(\xi_\pm)$, con le derivate valutate in $x$. Nella differenza i termini pari si annullano, e $D(h) = f'(x) + \tfrac{h^2}{6} f'''(x) + \tfrac{h^4}{240} (f^{(5)}(\xi_+) + f^{(5)}(\xi_-))$.
2. $D(0.1) = -1.0101010$, $D(0.05) = -1.0025063$, e $(4 D(0.05) - D(0.1))/3 = -0.9999747$. Gli errori sono $1.0 \cdot 10^{-2}$, $2.5 \cdot 10^{-3}$ e $2.5 \cdot 10^{-5}$.
:::

::: solution exr:num-compute
1. Le iterate sono $2.1$, $2.094568121104185$, $2.094551481698199$, $2.0945514815423265$, e il quinto passo non cambia nulla: quattro passi danno tutte le cifre. Il metodo della bisezione su $[2, 3]$ richiede 51 passi perché gli estremi diventino consecutivi.
2. $T_n$ ha errore $-1/(6n^2)$ con ottima precisione, quindi richiede circa 41 000 pannelli. $S_n$ richiede $n = 28$, con errore $-8.2 \cdot 10^{-11}$. I suoi errori diminuiscono di un fattore 64 a ogni raddoppio di $n$, poiché $f'''(0) = f'''(1) = 0$ rende nullo il termine in $h^4$ dell'errore dei trapezi. Il metodo di Romberg raggiunge l'obiettivo alla riga 5, con 33 valori di $f$; l'elemento $R(5, 3)$ ha errore $2.4 \cdot 10^{-13}$.
:::

::: solution exr:num-simpson-sharp
Con $h = 1$, $S_2 = \tfrac13 (1 + 0 + 1) = \tfrac23$ e $\int_{-1}^1 x^4\,dx = \tfrac25$, quindi l'errore è $\tfrac4{15}$. La stima è $(b - a) h^4 M_4/180 = 2 \cdot 24/180 = \tfrac4{15}$.
:::

::: hint exr:num-double-root
Per il punto 1, calcola $N(x) = x - f(x)/f'(x)$ con $f' = (x - p)(2q + (x - p) q')$, e trova $(N(x) - p)/(x - p)$. Per il punto 2, fai lo stesso con il fattore 2. Per il punto 3, $f$ non cambia segno vicino a $p$, e $\lvert f(x) \rvert \le \eta$ vale per ogni $x$ con $(x - p)^2 \lvert q(x) \rvert \le \eta$, un intervallo di semiampiezza circa $\sqrt{\eta/\lvert q(p) \rvert}$.
:::

::: hint exr:num-midpoint
Su un singolo pannello $[c, d]$ con punto medio $\bar t$, usa il peso $v(t) = (t - c)^2/2$ su $[c, \bar t]$ e $(t - d)^2/2$ su $[\bar t, d]$, e integra per parti due volte come nel @lem:num-trapezoid-panel. Per il punto 3, scrivi entrambi i membri con i valori nei nodi e nei punti medi.
:::

::: hint exr:num-secant
Per il punto 2, scrivi il passo come $x_{n+1} - p = (x_n - p)(x_{n-1} - p) \cdot \dfrac{f[x_{n-1}, x_n, p]}{f[x_{n-1}, x_n]}$ con le differenze divise $f[x, y] = (f(y) - f(x))/(y - x)$ e $f[x, y, z] = (f[y, z] - f[x, y])/(z - x)$, e usa due volte il @thm:mean-value. Per il punto 3, prova con $d_n = \alpha^n$.
:::

::: hint exr:num-kantorovich
Per il punto 1, $\phi$ è una quadratica convessa con $\phi(0) = \eta > 0$ e una radice, poiché $\kappa \le \tfrac12$; applica la @prop:num-newton-convex a $\psi(s) = \phi(-s)$ su $[-t^*, 0]$ da $s_0 = 0$; il metodo di Newton per $\psi$ dà le iterate $-t_n$. Per il punto 2, $f(x_{n+1}) = f(x_{n+1}) - f(x_n) - f'(x_n)(x_{n+1} - x_n)$, e $\lvert f'(x_{n+1}) \rvert \ge (1 - \beta\gamma t_{n+1})/\beta$.
:::
