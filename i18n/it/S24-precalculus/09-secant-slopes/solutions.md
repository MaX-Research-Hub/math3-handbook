---
title: Soluzioni
source: content/S24-precalculus/09-secant-slopes/solutions.md
source_hash: "249d374f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sec-average-rate
1. Tra 1 e 3: $\frac{27 - 1}{2} = 13$. Tra $-1$ e 1: $\frac{1 - (-1)}{2} = 1$.
2. I punti sono $(1, 1)$ e $\left(4, \frac14\right)$, quindi la pendenza è $\frac{1/4 - 1}{3} = -\frac14$. La retta è $y = 1 - \frac14(x - 1)$, cioè $y = \frac{5 - x}{4}$.
3. $\frac{30\,000 - 24\,000}{2020 - 2005} = \frac{6000}{15} = 400$ persone all'anno.
4. $\frac{(a + h)^2 - a^2}{h} = \frac{2ah + h^2}{h} = 2a + h$.
:::

::: answer chk:sec-shrinking
1. La pendenza della secante è $6 + h$: la tabella dà $6.1$, $5.9$, $6.01$ e $5.99$, che suggeriscono 6. Per passi $h_n \to 0$, $6 + h_n \to 6$, quindi la pendenza è $6 = 2 \cdot 3$.
2. $\frac{5(2 + h)^2 - 20}{h} = \frac{20h + 5h^2}{h} = 20 + 5h$, che tende a 20. Il sasso cade a 20 metri al secondo.
3. La pendenza è $-4$, e la tangente è $y = 4 - 4(x + 2)$, cioè $y = -4x - 4$.
4. In $(2, 0)$ le pendenze delle secanti sono $\frac{|h|}{h} = \pm 1$, come per $|x|$ in 0, quindi non esiste una pendenza. In $(5, 3)$, per $|h| < 3$ il numero $5 + h - 2$ è positivo e ogni pendenza della secante è 1. La pendenza è 1.
:::

::: answer chk:sec-powers
1. La pendenza di $x^5$ è $5a^4$: 5 in $a = -1$, e 80 in $a = 2$.
2. La pendenza è $3a^2 - 4a$, che vale 4 in $a = 2$. Il punto è $(2, 4)$, e la tangente è $y = 4 + 4(x - 2) = 4x - 4$.
3. $-\frac{1}{2^2} = -\frac14$, e $\frac{1}{2\sqrt9} = \frac16$.
4. La pendenza è $3a^2 - 12$, che vale 0 per $a = \pm 2$. Le tangenti sono orizzontali in $(2, -16)$ e $(-2, 16)$.
:::

::: answer chk:sec-exp-sin
1. $e^2 \approx 7.389$, e $e^{\ln 5} = 5$.
2. $\ln 3 \approx 1.099$. Con base $\frac12$ la pendenza è $\ln\frac12 = -\ln 2 \approx -0.693$: il grafico decresce.
3. La pendenza di $\sin$ in $\pi$ è $\cos\pi = -1$, quindi la tangente è $y = -(x - \pi) = \pi - x$. La pendenza di $\cos$ in $\frac{\pi}{2}$ è $-\sin\frac{\pi}{2} = -1$, quindi la tangente è $y = \frac{\pi}{2} - x$.
4. La pendenza è $-\sin a = -1$ quando $\sin a = 1$, cioè solo in $a = \frac{\pi}{2}$, il punto $\left(\frac{\pi}{2}, 0\right)$.
:::

::: answer chk:sec-slope-function
1. $20x^4 - 2x$; $3e^x - \sin x$; $(\ln 10)\, 10^x \approx 2.303 \cdot 10^x$.
2. La funzione pendenza è positiva a sinistra di 2, vale 0 in $x = 2$ ed è negativa a destra di 2.
3. La funzione pendenza è $3x^2 - 12 = 3(x - 2)(x + 2)$. È positiva per $x < -2$, negativa tra $-2$ e 2 e positiva per $x > 2$. Quindi c'è un massimo in $(-2, 16)$ e un minimo in $(2, -16)$.
4. $x^4 \ge 0 = f(0)$ per ogni $x$, quindi l'origine è un minimo.
:::

## Esercizi

::: solution exr:sec-rates
(a) $f(0) = 0$ e $f(2) = -4$ danno $\frac{-4}{2} = -2$. $f(1) = -3$ e $f(4) = 0$ danno $\frac{3}{3} = 1$. (b) $\frac{3 - 1}{8} = \frac14$. (c) $\frac{1 - 0}{\pi/2} = \frac{2}{\pi} \approx 0.637$.
:::

::: solution exr:sec-units
Il primo tratto è di 6 km in $\frac16$ d'ora, quindi 36 km/h. Il secondo è di 15 km in $\frac14$ d'ora, quindi 60 km/h. Il terzo è di 9 km in $\frac14$ d'ora, quindi 36 km/h. L'intero viaggio è di 30 km in $\frac23$ d'ora, quindi 45 km/h.
:::

::: solution exr:sec-cube-table
$(1 + h)^3 - 1 = 3h + 3h^2 + h^3$, e dividendo per $h$ si ottiene $3 + 3h + h^2$. La tabella dà $3.31$ e $2.71$ per $h = \pm 0.1$, e $3.0301$ e $2.9701$ per $h = \pm 0.01$. Per passi $h_n \to 0$ le pendenze tendono a 3.
:::

::: solution exr:sec-polys
La pendenza è $6a^2 - 5$: $-5$ in 0, $1$ in 1 e $19$ in 2. Poiché $f(1) = -2$, la tangente in $x = 1$ è $y = -2 + (x - 1) = x - 3$.
:::

::: solution exr:sec-train
I primi 60 km richiedono $\frac{60}{80} = 0.75$ ore e i 60 km successivi richiedono $0.5$ ore. La velocità media è $\frac{120}{1.25} = 96$ km/h. Il treno trascorre più tempo alla velocità minore, quindi la velocità minore pesa di più, come nel @pit:sec-average-of-rates.
:::

::: solution exr:sec-reciprocal-square
$$ \frac{1}{h}\left(\frac{1}{(a + h)^2} - \frac{1}{a^2}\right) = \frac{a^2 - (a + h)^2}{h\,a^2 (a + h)^2} = -\frac{2a + h}{a^2 (a + h)^2}. $$
Per passi $h_n \to 0$ il numeratore tende a $2a$ e il denominatore ad $a^4 \ne 0$, quindi la pendenza è $-\frac{2a}{a^4} = -\frac{2}{a^3}$. Questo è $n a^{n-1}$ con $n = -2$.
:::

::: solution exr:sec-root-tangent
La pendenza è $\frac{1}{2\sqrt4} = \frac14$, e la tangente è $y = 2 + \frac14(x - 4)$. In $x = 4.1$ dà $2.025$, mentre $\sqrt{4.1} = 2.024\,85\ldots$. L'errore è inferiore a $0.000\,2$.
:::

::: solution exr:sec-e-tangent
In $(0, 1)$ la pendenza è 1, e la tangente è $y = 1 + x$. In $(1, e)$ la pendenza è $e$, e la tangente è $y = e + e(x - 1) = ex$, che passa per $(0, 0)$.
:::

::: solution exr:sec-sin-cos
La funzione pendenza è $\cos x - \sin x$. È 0 quando $\tan x = 1$, cioè in $x = \frac{\pi}{4}$ e $x = \frac{5\pi}{4}$. È positiva su $\left[0, \frac{\pi}{4}\right)$, negativa tra gli zeri (in $\pi$ vale $-1$) e positiva dopo $\frac{5\pi}{4}$. Quindi $f$ ha un massimo in $\frac{\pi}{4}$, con $f = \sqrt2$, e un minimo in $\frac{5\pi}{4}$, con $f = -\sqrt2$.
:::

::: solution exr:sec-sketch
(a) La funzione pendenza è $-1$ per $x < 0$ e $1$ per $x > 0$, due semirette orizzontali con un salto in 0. (b) Vale $\frac{1}{2\sqrt x}$: grande vicino a 0, poi decresce verso 0, sempre positiva. (c) È positiva e quasi costante mentre la strada sale, scende a 0 in $x = 3$, e poi diventa sempre più negativa.
:::

::: solution exr:sec-chord-midpoint
$\frac{b^2 - a^2}{b - a} = a + b$, e la pendenza in $\frac{a + b}{2}$ è $2 \cdot \frac{a + b}{2} = a + b$. Per $px^2 + qx + r$ la pendenza della secante è $\frac{p(b^2 - a^2) + q(b - a)}{b - a} = p(a + b) + q$, e la pendenza nel punto medio è $2p \cdot \frac{a + b}{2} + q$, lo stesso numero.
:::

::: solution exr:sec-ball
La funzione pendenza è $20 - 10t$. In $t = 1$ la palla sale a 10 m/s, e in $t = 3$ scende a 10 m/s. La pendenza è 0 in $t = 2$, dove la parabola ha il suo vertice, quindi l'altezza massima è $40 - 20 = 20$ metri. La palla tocca terra quando $20t - 5t^2 = 0$, cioè in $t = 4$, cadendo a 20 m/s.
:::

::: solution exr:sec-symmetric
$\frac{f(a + h) - f(a - h)}{2h} = \frac12\left(\frac{f(a + h) - f(a)}{h} + \frac{f(a - h) - f(a)}{-h}\right)$. Per $x^2$ vale $\frac{4ah}{2h} = 2a$, il valore esatto per ogni $h$. Per $x^3$ vale $\frac{6a^2 h + 2h^3}{2h} = 3a^2 + h^2$. Per $2^x$ in 0 la tabella dà $\frac{0.7177 + 0.6697}{2} = 0.6937$ e $\frac{0.6956 + 0.6908}{2} = 0.6932$. I valori esatti sono $0.693\,70$ e $0.693\,153$, con errori $0.000\,6$ e $0.000\,006$, molto più piccoli di quelli delle pendenze calcolate da una sola parte.
:::

::: hint exr:sec-factor
Moltiplica il secondo membro: tutti i termini tranne $b^n$ e $-a^n$ si cancellano a coppie. Con $b = a + h$, la pendenza della secante è una somma di $n$ termini.
:::

::: solution exr:sec-factor
Moltiplicando, $b \cdot b^{n-1-j} a^j$ e $a \cdot b^{n-j} a^{j-1}$ si cancellano per $j = 1, \dots, n - 1$, e resta $b^n - a^n$. Con $b = a + h$, la pendenza della secante è $\sum_{j=0}^{n-1} (a + h)^{n-1-j} a^j$. Per passi $h_k \to 0$, ciascuno degli $n$ termini tende a $a^{n-1}$ per la regola del prodotto, quindi la somma tende a $n a^{n-1}$. Per $0 < a < b$, ogni termine $b^{n-1-j} a^j$ è compreso tra $a^{n-1}$ e $b^{n-1}$, e per $n \ge 2$ il primo termine $b^{n-1}$ è maggiore di $a^{n-1}$, mentre l'ultimo termine $a^{n-1}$ è minore di $b^{n-1}$. Sommando gli $n$ termini si ottengono le due disuguaglianze strette.
:::

::: hint exr:sec-tan
Scrivi $\tan(a + h) - \tan a$ come un'unica frazione, e usa la formula di sottrazione del seno al numeratore.
:::

::: solution exr:sec-tan
$$ \tan(a + h) - \tan a = \frac{\sin(a + h)\cos a - \cos(a + h)\sin a}{\cos(a + h)\cos a} = \frac{\sin h}{\cos(a + h)\cos a}. $$
Quindi la pendenza della secante è $\frac{\sin h}{h} \cdot \frac{1}{\cos(a + h)\cos a}$. Per passi $h_n \to 0$, il primo fattore tende a 1 per il @lem:sec-sin-zero, e $\cos(a + h_n) \to \cos a \ne 0$ per la @prop:sql-inside. La pendenza è $\frac{1}{\cos^2 a}$, e nell'origine vale 1.
:::

::: hint exr:sec-hyperbola-triangle
La tangente è $y = \frac1a - \frac{1}{a^2}(x - a)$. Trova dove interseca i due assi.
:::

::: solution exr:sec-hyperbola-triangle
La tangente è $y = \frac{2}{a} - \frac{x}{a^2}$, interseca l'asse $x$ in $(2a, 0)$ e l'asse $y$ in $\left(0, \frac2a\right)$. Il triangolo ha area $\frac12 \cdot 2a \cdot \frac2a = 2$. Il punto medio dei due punti è $\left(a, \frac1a\right)$, il punto di contatto.
:::

::: hint exr:sec-fermat
Il quoziente è $10 - 2x - e$. Per la lattina, usa il @thm:sec-power, la @prop:sec-reciprocal e la @prop:sec-sum-rule.
:::

::: solution exr:sec-fermat
$\frac{(x + e)(10 - x - e) - x(10 - x)}{e} = \frac{10e - 2xe - e^2}{e} = 10 - 2x - e$. Ponendo $e = 0$ si ottiene $10 - 2x = 0$, quindi $x = 5$ e il prodotto è 25. Per la lattina, la funzione pendenza è $4\pi r - \frac{2000}{r^2}$, che è 0 quando $r^3 = \frac{500}{\pi}$, cioè $r \approx 5.42$ cm. Allora l'altezza è $\frac{1000}{\pi r^2} \approx 10.84$ cm $= 2r$, e $S \approx 553.6$ cm$^2$, come nell'@ex:ieq-can.
:::

::: hint exr:sec-cube-root
Poni $u = \sqrt[3]{a + h}$ e $v = \sqrt[3]{a}$. Allora $h = u^3 - v^3 = (u - v)(u^2 + uv + v^2)$, e $u^2 + uv + v^2 = \left(u + \frac{v}{2}\right)^2 + \frac{3v^2}{4} \ge \frac{3v^2}{4}$.
:::

::: solution exr:sec-cube-root
Con il suggerimento, la pendenza della secante è $\frac{u - v}{h} = \frac{1}{u^2 + uv + v^2}$, e $|u - v| = \frac{|h|}{u^2 + uv + v^2} \le \frac{4|h|}{3v^2}$. Per passi $h_n \to 0$ con $a \ne 0$, il teorema del confronto dà $u_n \to v$. Il denominatore tende a $3v^2 > 0$, quindi la pendenza è $\frac{1}{3v^2} = \frac{1}{3\sqrt[3]{a^2}}$. Questo è $n a^{n-1}$ con $n = \frac13$. Nell'origine la pendenza della secante è $\frac{\sqrt[3]{h}}{h} = \frac{1}{\sqrt[3]{h^2}}$, che cresce senza limite, quindi non esiste una pendenza: la tangente è l'asse $y$ verticale.
:::

::: hint exr:sec-product
Aggiungi e sottrai $f(a + h)\,g(a)$ al numeratore della pendenza della secante di $fg$. Per la prima affermazione, scrivi $f(a + h_n) - f(a)$ come $h_n$ moltiplicato per una pendenza della secante.
:::

::: solution exr:sec-product
$f(a + h_n) - f(a) = h_n \cdot \frac{f(a + h_n) - f(a)}{h_n} \to 0 \cdot p = 0$. Allora
$$ \frac{f(a + h)g(a + h) - f(a)g(a)}{h} = f(a + h)\,\frac{g(a + h) - g(a)}{h} + g(a)\,\frac{f(a + h) - f(a)}{h}, $$
e per passi $h_n \to 0$ le regole del prodotto e della somma danno $f(a)\,q + g(a)\,p$. La funzione pendenza di $x \sin x$ è $\sin x + x\cos x$, e quella di $x e^x$ è $e^x + x e^x = (1 + x)e^x$. È 0 solo in $x = -1$, negativa a sinistra e positiva a destra, quindi $x e^x$ ha un minimo in $\left(-1, -\frac1e\right)$.
:::
