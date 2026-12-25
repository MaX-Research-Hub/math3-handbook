---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/solutions.md
source_hash: "ffa7d377"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:uni-roots
1. $1$, $i$, $-1$, $-i$ e $\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$ (tutte e quattro le combinazioni di segni).
2. $\omega^{12} = \omega^{10}\,\omega^2 = \omega^2$, $\omega^{-1} = \omega^4$ e $\overline{\omega^2} = \omega^3$.
3. $(-i)^6 = ((-i)^2)^3 = (-1)^3 = -1$, quindi $-i$ non è una radice sesta dell'unità. $(-i)^{12} = ((-i)^6)^2 = 1$, quindi è una radice dodicesima dell'unità.
:::

::: answer chk:uni-nth-roots
1. $-8$ ha modulo $8$ e argomento $\pi$. Le radici hanno modulo $2$ e gli angoli $\frac{\pi}{3}$, $\pi$, $\frac{5\pi}{3}$: sono $1 + \sqrt{3}\,i$, $-2$ e $1 - \sqrt{3}\,i$.
2. $a^2 - b^2 = -5$, $2ab = 12$ e $a^2 + b^2 = 13$. Quindi $a^2 = 4$, e le radici sono $2 + 3i$ e $-2 - 3i$.
3. Per esempio $(1 + i)\,\omega^3 = -1 - i$, e $(1 + i)\,\omega = \frac{1 - \sqrt{3}}{2} + \frac{1 + \sqrt{3}}{2}\,i$, con $\omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$.
:::

::: answer chk:uni-sums
1. I 100 termini formano 25 gruppi di quattro, $i^{4j}(1 + i + i^2 + i^3)$, e ogni gruppo è $0$ per il @thm:uni-sum-zero con $n = 4$. La somma è $0$.
2. $\omega^k$ con $k = 1, 3, 5, 7$: $\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$, con tutte e quattro le combinazioni di segni.
3. $1 \cdot \omega \cdot \omega^2 = \omega^3 = 1$, e la @prop:uni-product dà $(-1)^2 = 1$.
:::

::: answer chk:uni-polygons
1. $(1 + 2i)\,i^k$: $1 + 2i$, $-2 + i$, $-1 - 2i$, $2 - i$.
2. $2\omega = -1 + \sqrt{3}\,i$ e $\omega^2(1 + \sqrt{3}\,i) = 1 - \sqrt{3}\,i$. La somma $0 + 2\omega + \omega^2(1 + \sqrt{3}\,i)$ è $0$, quindi il triangolo è equilatero.
3. $2i$, $2i\,\omega = -\sqrt{3} - i$ e $2i\,\omega^2 = \sqrt{3} - i$.
:::

## Esercizi

::: solution exr:uni-list
(a) $\pm 1$ e $\pm\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$. (b) $\pm 1$, $\pm i$ e $\pm\frac{\sqrt{2}}{2} \pm \frac{\sqrt{2}}{2}\,i$. (c) $1$, $\frac{\sqrt{3}}{2} + \frac{1}{2}\,i$, $\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$ e $i$, agli angoli $0^\circ$, $30^\circ$, $60^\circ$, $90^\circ$. I disegni sono un esagono regolare, un ottagono regolare e un quarto di un dodecagono regolare.
:::

::: solution exr:uni-powers
(a) $15 = 2 \cdot 7 + 1$, quindi $\omega^{15} = \omega$. (b) $\omega^{-3} = \omega^{-3}\,\omega^7 = \omega^4$. (c) $50 = 7 \cdot 7 + 1$, quindi $\omega^{50} = \omega$. (d) $\overline{\omega^5} = \omega^2$ per la @prop:uni-powers. (e) $\omega^4\,\omega^6 = \omega^{10} = \omega^3$.
:::

::: solution exr:uni-cube-roots
(a) $3$, $3\omega = -\frac{3}{2} + \frac{3\sqrt{3}}{2}\,i$ e $3\omega^2 = -\frac{3}{2} - \frac{3\sqrt{3}}{2}\,i$.

(b) $-i$ ha modulo $1$ e angolo $\frac{3\pi}{2}$. Le radici hanno angoli $\frac{\pi}{2}$, $\frac{7\pi}{6}$, $\frac{11\pi}{6}$: sono $i$, $-\frac{\sqrt{3}}{2} - \frac{1}{2}\,i$ e $\frac{\sqrt{3}}{2} - \frac{1}{2}\,i$. Verifica: $i^3 = -i$.

(c) $1 + i = \sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$. Le radici sono $2^{1/6}\left(\cos\theta + i\sin\theta\right)$ con $\theta = \frac{\pi}{12}$, $\frac{3\pi}{4}$, $\frac{17\pi}{12}$.
:::

::: solution exr:uni-square-roots
(a) $a^2 - b^2 = -3$, $2ab = -4$, $a^2 + b^2 = 5$. Quindi $a^2 = 1$, e le radici sono $1 - 2i$ e $-1 + 2i$.

(b) $a^2 - b^2 = 8$, $2ab = -6$, $a^2 + b^2 = 10$. Quindi $a^2 = 9$, e le radici sono $3 - i$ e $-3 + i$.

(c) $a^2 - b^2 = 0$, $2ab = 2$, $a^2 + b^2 = 2$. Quindi $a^2 = 1$, e le radici sono $1 + i$ e $-1 - i$.
:::

::: solution exr:uni-is-root
Una radice dell'unità ha modulo $1$, quindi (d) e (f) non sono radici dell'unità: i loro moduli sono $\sqrt{2}$ e $\frac{\sqrt{2}}{2}$. Le altre: (a) $n = 2$; (b) $n = 4$; (c) l'angolo è $\frac{\pi}{4}$, quindi $n = 8$; (e) è $\omega$ per $n = 3$, quindi $n = 3$.
:::

::: solution exr:uni-quadratic
(a) $D = (3 + i)^2 - 4(2 + 2i) = -2i$, e $(1 - i)^2 = -2i$. Quindi $z = \frac{3 + i \pm (1 - i)}{2}$, cioè $z = 2$ oppure $z = 1 + i$. Verifica: $4 - 2(3 + i) + 2 + 2i = 0$.

(b) $D = i^2 - 8 = -9$, e $(3i)^2 = -9$. Quindi $z = \frac{-i \pm 3i}{2}$, cioè $z = i$ oppure $z = -2i$. Verifica: $i^2 + i \cdot i + 2 = 0$.
:::

::: solution exr:uni-z6
Con $u = z^3$: $u^2 + 7u - 8 = (u - 1)(u + 8) = 0$, quindi $z^3 = 1$ oppure $z^3 = -8$. La prima dà $1$ e $-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$. La seconda dà $-2$ volte queste: $-2$ e $1 \pm \sqrt{3}\,i$.
:::

::: solution exr:uni-sum-cos7
Prendi la parte reale dell'@eq:uni-sum-zero per $n = 7$: $\sum_{k = 0}^{6} \cos\frac{2\pi k}{7} = 0$. Poiché $\cos\frac{2\pi (7 - k)}{7} = \cos\left(2\pi - \frac{2\pi k}{7}\right) = \cos\frac{2\pi k}{7}$, i termini per $k$ e $7 - k$ sono uguali. Quindi $1 + 2\left(\cos\frac{2\pi}{7} + \cos\frac{4\pi}{7} + \cos\frac{6\pi}{7}\right) = 0$.
:::

::: solution exr:uni-power-sums
(a) $\omega^2$ è la $\omega$ di $n = 3$, quindi la somma è la somma delle radici cubiche dell'unità, $0$. (b) È $\omega$ volte la somma del punto (a), quindi è $0$. (c) Per la @prop:uni-power-sums con $n = 6$ e $m = 3$, la somma è $0$; infatti $\omega^3 = -1$ e i termini sono $1, -1, 1, -1, 1, -1$. (d) $\omega^5 = \overline{\omega}$, quindi il prodotto è $|1 + \omega|^2 = \left(\frac{3}{2}\right)^2 + \left(\frac{\sqrt{3}}{2}\right)^2 = 3$.
:::

::: solution exr:uni-primitive-list
Per la @prop:uni-primitive, $k$ non deve avere fattori comuni con $n$. Per $n = 6$: $k = 1, 5$, due radici. Per $n = 8$: $k = 1, 3, 5, 7$, quattro radici. Per $n = 10$: $k = 1, 3, 7, 9$, quattro radici. Le radici seste primitive dell'unità sono $\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$.
:::

::: solution exr:uni-hexagon
Per l'@eq:uni-polygon con $c = 2 + i$, $v - c = 2$ e $\omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$, i vertici sono $c + 2\omega^k$:
$$ 4 + i, \quad 3 + (1 + \sqrt{3})\,i, \quad 1 + (1 + \sqrt{3})\,i, \quad i, \quad 1 + (1 - \sqrt{3})\,i, \quad 3 + (1 - \sqrt{3})\,i. $$
:::

::: solution exr:uni-third-vertex
Qui $b - a = 3 + i$. Per il triangolo a sinistra della freccia da $a$ a $b$, $c = b + \omega(b - a)$ con $\omega = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i$:
$$ c = \frac{5 - \sqrt{3}}{2} + \frac{3 + 3\sqrt{3}}{2}\,i. $$
Per l'altro, $c' = b + \overline{\omega}(b - a) = \frac{5 + \sqrt{3}}{2} + \frac{3 - 3\sqrt{3}}{2}\,i$ (@pit:uni-orientation).
:::

::: solution exr:uni-z4-real
(a) $-4$ ha modulo $4$ e argomento $\pi$. Una radice quarta è $\sqrt{2}\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right) = 1 + i$. Moltiplica per $1, i, -1, -i$: le soluzioni sono $1 + i$, $-1 + i$, $-1 - i$ e $1 - i$.

(b) $(z - 1 - i)(z - 1 + i) = (z - 1)^2 - i^2 = z^2 - 2z + 2$ e $(z + 1 - i)(z + 1 + i) = (z + 1)^2 + 1 = z^2 + 2z + 2$. Il loro prodotto è $(z^2 + 2)^2 - (2z)^2 = z^4 + 4z^2 + 4 - 4z^2 = z^4 + 4$.
:::

::: hint exr:uni-cos-sum-alpha
Moltiplica l'@eq:uni-sum-zero per $\cos\alpha + i\sin\alpha$.
:::

::: solution exr:uni-cos-sum-alpha
Per la regola dei prodotti in forma trigonometrica, $(\cos\alpha + i\sin\alpha)\,\omega^k = \cos\left(\alpha + \frac{2\pi k}{n}\right) + i\sin\left(\alpha + \frac{2\pi k}{n}\right)$. La somma di questi numeri per $k = 0, \dots, n - 1$ è $(\cos\alpha + i\sin\alpha)$ volte la somma dell'@eq:uni-sum-zero, quindi è $0$. La sua parte reale è la somma dei coseni, e la sua parte immaginaria è la somma dei seni.
:::

::: hint exr:uni-golden
$1 - \omega^2 = (1 - \omega)(1 + \omega)$. Calcola $|1 + \omega|^2 = (1 + \omega)(1 + \overline{\omega})$ con l'@eq:uni-cos72.
:::

::: solution exr:uni-golden
(a) $|1 - \omega^2| = |1 - \omega|\,|1 + \omega|$, quindi il rapporto tra la diagonale e il lato è $|1 + \omega|$. Ora
$$ |1 + \omega|^2 = 2 + \omega + \overline{\omega} = 2 + 2\cos 72^\circ = 2 + \frac{\sqrt{5} - 1}{2} = \frac{3 + \sqrt{5}}{2} = \left(\frac{1 + \sqrt{5}}{2}\right)^2. $$
Quindi $|1 + \omega| = \frac{1 + \sqrt{5}}{2}$.

(b) Per la formula di duplicazione, $2 + 2\cos 72^\circ = 2 + 2(2\cos^2 36^\circ - 1) = 4\cos^2 36^\circ$. Quindi $|1 + \omega| = 2\cos 36^\circ$ e $\cos 36^\circ = \frac{1 + \sqrt{5}}{4}$.
:::

::: hint exr:uni-order-divides
Dividi $n$ per $d$ con resto: $n = qd + r$ con $0 \le r < d$. Dimostra che $\zeta^r = 1$.
:::

::: solution exr:uni-order-divides
Con il suggerimento, $\zeta^r = \zeta^n\,(\zeta^d)^{-q} = 1 \cdot 1 = 1$. Poiché $0 \le r < d$ e $d$ è il più piccolo esponente $d \ge 1$ che dà $1$, si ha $r = 0$. Quindi $d$ divide $n$. Il numero $\zeta$ è una radice $d$-esima dell'unità, e nessuna potenza inferiore $\zeta^m$ con $1 \le m < d$ è uguale a $1$, quindi è una radice $d$-esima primitiva dell'unità.

Per $n = 12$: $d = 1$ dà $1$; $d = 2$ dà $\omega^6 = -1$; $d = 3$ dà $\omega^4, \omega^8$; $d = 4$ dà $\omega^3, \omega^9$; $d = 6$ dà $\omega^2, \omega^{10}$; $d = 12$ dà $\omega, \omega^5, \omega^7, \omega^{11}$. In tutto $1 + 1 + 2 + 2 + 2 + 4 = 12$.
:::

::: hint exr:uni-circle-triangle
Per i numeri complessi, come per i vettori, $|u + v|^2 + |u - v|^2 = 2|u|^2 + 2|v|^2$. Usa questa identità con $u = a$ e $v = b$.
:::

::: solution exr:uni-circle-triangle
Poiché $a + b = -c$, $|a + b| = |c| = 1$. Per l'identità del suggerimento, $|a - b|^2 = 2 + 2 - 1 = 3$, quindi $|a - b| = \sqrt{3}$. Allo stesso modo $|b - c| = |c - a| = \sqrt{3}$. Tutti e tre i lati sono uguali.
:::

::: hint exr:uni-sum-squares
Scrivi $|z - \omega^k|^2 = (z - \omega^k)(\overline{z} - \overline{\omega^k})$ e usa $|z| = |\omega^k| = 1$.
:::

::: solution exr:uni-sum-squares
Con il suggerimento, $|z - \omega^k|^2 = 2 - z\,\overline{\omega^k} - \overline{z}\,\omega^k$. Somma per $k = 0, \dots, n - 1$. La somma delle $\omega^k$ è $0$ per il @thm:uni-sum-zero, e lo è anche la somma dei loro coniugati. Il totale è $2n$.
:::

::: hint exr:uni-binomial
Sia $\omega$ come nell'@eq:uni-omega per $n = 3$. Sviluppa $(1 + 1)^n + (1 + \omega)^n + (1 + \omega^2)^n$ con il teorema del binomio, e usa la @prop:uni-power-sums. Poi osserva che $1 + \omega = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$.
:::

::: solution exr:uni-binomial
Per il teorema del binomio la somma del suggerimento è $\sum_{k} \binom{n}{k}(1 + \omega^k + \omega^{2k})$. Per la @prop:uni-power-sums la parentesi vale $3$ quando 3 divide $k$ e $0$ altrimenti. Quindi la somma è $3$ volte il primo membro dell'esercizio. Ora $1 + \omega = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i = \cos\frac{\pi}{3} + i\sin\frac{\pi}{3}$ e $1 + \omega^2$ è il suo coniugato. Per la formula di De Moivre, $(1 + \omega)^n + (1 + \omega^2)^n = 2\cos\frac{n\pi}{3}$. Quindi la somma è $2^n + 2\cos\frac{n\pi}{3}$.
:::

::: hint exr:uni-napoleon
Siano $a$, $b$, $c$ in senso antiorario, e sia $\omega$ come nella @prop:uni-equilateral. Il triangolo sul lato $bc$ è $c$, $b$, $p$ in senso antiorario, quindi $c + \omega b + \omega^2 p = 0$. Trova $p$ e il centro $g_1 = \frac{b + c + p}{3}$. Procedi allo stesso modo per gli altri lati, e verifica $g_1 + \omega g_2 + \omega^2 g_3$.
:::

::: solution exr:uni-napoleon
Dal suggerimento, $p = -\omega c - \omega^2 b$ e $g_1 = \frac{1}{3}\left((1 - \omega^2)\,b + (1 - \omega)\,c\right)$. Allo stesso modo, con i triangoli $a, c, q$ e $b, a, r$, i centri sono $g_2 = \frac{1}{3}\left((1 - \omega^2)\,c + (1 - \omega)\,a\right)$ e $g_3 = \frac{1}{3}\left((1 - \omega^2)\,a + (1 - \omega)\,b\right)$. In $3(g_1 + \omega g_2 + \omega^2 g_3)$ il coefficiente di $a$ è $\omega(1 - \omega) + \omega^2(1 - \omega^2) = \omega - \omega^4 = 0$. Il coefficiente di $b$ è $(1 - \omega^2) + \omega^2(1 - \omega) = 1 - \omega^3 = 0$, e il coefficiente di $c$ è $(1 - \omega) + \omega(1 - \omega^2) = 1 - \omega^3 = 0$. Quindi $g_1 + \omega g_2 + \omega^2 g_3 = 0$. I tre centri non coincidono. Infatti $g_1 + g_2 + g_3 = \frac{1}{3}(2 - \omega - \omega^2)(a + b + c) = a + b + c$, quindi un eventuale punto comune sarebbe il baricentro di $abc$, che è interno al triangolo, mentre $g_1$ è esterno al triangolo. Se due centri fossero uguali, per l'equazione lo sarebbe anche il terzo. Per la @prop:uni-equilateral, $g_1$, $g_2$, $g_3$ formano un triangolo equilatero.
:::
