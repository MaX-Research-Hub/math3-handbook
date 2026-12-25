---
title: Soluzioni
source: content/S24-precalculus/03-inequalities-and-means/solutions.md
source_hash: "e0c38af2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ieq-rules
1. Sommando si ottiene $2 < x + y < 6$. Da $-1 < x < 2$ si ricava $-2 < -x < 1$, quindi $1 < y - x < 5$. Da $-2 < 2x < 4$ e $-4 < -y < -3$ si ottiene $-6 < 2x - y < 1$.
2. Entrambi i numeri sono positivi, quindi confronta i loro quadrati: $\left(\sqrt{5} + \sqrt{7}\right)^2 = 12 + 2\sqrt{35}$ e $\left(\sqrt{3} + 3\right)^2 = 12 + 6\sqrt{3} = 12 + 2\sqrt{27}$. Poiché $35 > 27$, si ha $\sqrt{35} > \sqrt{27}$ e $\sqrt{5} + \sqrt{7}$ è il maggiore.
3. $\frac{3}{x - 1} - 1 = \frac{4 - x}{x - 1} > 0$. Il numeratore è 0 in 4 e il denominatore in 1. La frazione è positiva esattamente per $1 < x < 4$.
4. Falso: $-3 < 1$, ma $9 > 1$. È vero quando $0 \le a < b$, per la @prop:ieq-squares.
:::

::: answer chk:ieq-absolute
1. $-7 < 3x + 2 < 7$ dà $-9 < 3x < 5$, quindi $-3 < x < \frac{5}{3}$. Questo è l'intervallo aperto da $-3$ a $\frac{5}{3}$.
2. Il centro è il punto medio 3 e il raggio è la metà della lunghezza 14, quindi l'intervallo è $|x - 3| \le 7$.
3. $x - 2 \le -5$ oppure $x - 2 \ge 5$, quindi $x \le -3$ oppure $x \ge 7$.
4. Nessuno dei due membri è negativo, quindi eleva al quadrato: $x^2 - 8x + 16 \le x^2$, cioè $x \ge 2$. A parole, $x$ è vicino a 4 almeno quanto a 0.
:::

::: answer chk:ieq-triangle
1. Per $a = 1$ e $b = -1$: $|a + b| = 0 < 2$. Per $a = 2$ e $b = 3$: $|a + b| = 5 = |a| + |b|$.
2. $|x^2 - 9| = |x - 3|\,|x + 3|$, e $|x + 3| \le |x - 3| + 6 < 6.01$. Quindi $|x^2 - 9| < 0.01 \cdot 6.01 = 0.0601$.
3. Per la disuguaglianza triangolare, $|x^2 + x - 1| \le |x|^2 + |x| + 1 \le 4 + 2 + 1 = 7$.
4. Per il @cor:ieq-reverse, $\big||x| - 5\big| \le |x - 5| < 1$, quindi $|x| - 5 > -1$ e $|x| > 4$.
:::

::: answer chk:ieq-am-gm
1. Per 2 e 18: la media è 10 e la media geometrica è $\sqrt{36} = 6$. Per 3, 9 e 27: la media è 13 e la media geometrica è $\sqrt[3]{729} = 9$.
2. $a^2 + b^2 - 2ab = (a - b)^2 \ge 0$.
3. La media armonica di 10 e 30: $\frac{2 \cdot 10 \cdot 30}{40} = 15$ km/h.
4. Per il @thm:ieq-mean-three, il prodotto è al massimo $\left(\frac{12}{3}\right)^3 = 64$, raggiunto per $4, 4, 4$.
:::

::: answer chk:ieq-optimize
1. Per la @prop:ieq-fixed, il prodotto è al massimo $\frac{14^2}{4} = 49$, raggiunto per $7$ e $7$.
2. $4x + \frac{9}{x} \ge 2\sqrt{36} = 12$, con uguaglianza quando $4x = \frac{9}{x}$, cioè $x = \frac{3}{2}$.
3. Siano $x$ la lunghezza dei due lati perpendicolari al fiume e $y$ il lato parallelo, con $xy = 800$. La recinzione misura $2x + y \ge 2\sqrt{2xy} = 2\sqrt{1600} = 80$. L'uguaglianza richiede $2x = y$, quindi $x = 20$ e $y = 40$. La recinzione più corta è di 80 m.
4. Scomponi: $x + \frac{4}{x^2} = \frac{x}{2} + \frac{x}{2} + \frac{4}{x^2} \ge 3\sqrt[3]{\frac{x^2}{4} \cdot \frac{4}{x^2}} = 3$. L'uguaglianza richiede $\frac{x}{2} = \frac{4}{x^2}$, quindi $x = 2$. Il valore minimo è 3.
:::

## Esercizi

::: solution exr:ieq-bounds
$-1 < x + y < 7$. Da $-3 < -y < 2$: $-2 < x - y < 6$. Da $3 < 3x < 12$ e $-6 < -2y < 4$: $-3 < 3x - 2y < 16$.
:::

::: solution exr:ieq-compare-roots
Osserva che $\sqrt{3} + \sqrt{12} = 3\sqrt{3}$, con quadrato 27. Inoltre $\left(\sqrt{6} + \sqrt{8}\right)^2 = 14 + 2\sqrt{48} = 14 + 8\sqrt{3}$. Confronta $8\sqrt{3}$ con 13: i quadrati sono 192 e 169. Quindi $8\sqrt{3} > 13$, $14 + 8\sqrt{3} > 27$ e $\sqrt{6} + \sqrt{8}$ è il maggiore.
:::

::: solution exr:ieq-abs-solve
(a) $1 < x < 7$. (b) $-1 \le 5 - 2x \le 1$ dà $2 \le x \le 3$. (c) $x \le -6$ oppure $x \ge 2$. (d) $x < -2$ oppure $x > 2$.
:::

::: solution exr:ieq-intervals
(a) $|x - 5| < 4$. (b) $|x + 4| < 3$. (c) $|x - 1| < 0.02$.
:::

::: solution exr:ieq-means-compute
La media armonica è $\frac{2 \cdot 16}{10} = 3.2$, la media geometrica è $\sqrt{16} = 4$, la media aritmetica è 5 e la media quadratica è $\sqrt{34} \approx 5.83$. Crescono in questo ordine.
:::

::: solution exr:ieq-fraction
$\frac{x + 1}{x - 2} - 2 = \frac{5 - x}{x - 2} \le 0$. Il numeratore è 0 in 5 e il denominatore in 2. Per $x < 2$ la frazione è negativa, per $2 < x < 5$ è positiva, e per $x > 5$ è negativa. È 0 per $x = 5$. La risposta è $x < 2$ oppure $x \ge 5$.
:::

::: solution exr:ieq-two-abs
Eleva al quadrato: $4x^2 - 4x + 1 < x^2 + 8x + 16$, cioè $3x^2 - 12x - 15 < 0$, ossia $(x - 5)(x + 1) < 0$. La risposta è $-1 < x < 5$.
:::

::: solution exr:ieq-sum-abs
Per $0 \le x \le 4$ la somma è 4. Per $x < 0$ è $4 - 2x \le 10$, quindi $x \ge -3$. Per $x > 4$ è $2x - 4 \le 10$, quindi $x \le 7$. La risposta è $-3 \le x \le 7$. Per il @cor:ieq-distances, $|0 - 4| \le |0 - x| + |x - 4|$, quindi la somma vale sempre almeno 4 e non è mai minore di 4.
:::

::: solution exr:ieq-triangle-three
(a) Esattamente quando $a$, $b$ e $c$ sono tutti $\ge 0$ oppure tutti $\le 0$. In questo caso l'uguaglianza è chiara. Se due di loro, per esempio $a$ e $b$, hanno segni opposti, allora $|a + b + c| \le |a + b| + |c| < |a| + |b| + |c|$ per il @thm:ieq-triangle. (b) $|2x^2 - 3x + 5| \le 2 \cdot 9 + 3 \cdot 3 + 5 = 32$.
:::

::: solution exr:ieq-close-cube
Da $|x - 1| < 0.05$ si ottiene $|x| < 1.05$. Allora $|x^2 + x + 1| \le 1.05^2 + 1.05 + 1 = 3.1525$. Quindi $|x^3 - 1| < 0.05 \cdot 3.1525 \approx 0.158 < 0.16$.
:::

::: solution exr:ieq-min-sum
(a) $9x + \frac{1}{x} \ge 2\sqrt{9} = 6$, con uguaglianza quando $9x = \frac{1}{x}$, cioè per $x = \frac{1}{3}$. (b) I fattori $x$ e $8 - x$ hanno somma 8, quindi il prodotto è al massimo 16, raggiunto per $x = 4$.
:::

::: solution exr:ieq-fence-river
Siano $x$ la lunghezza dei due lati perpendicolari al fiume e $y$ il lato parallelo, con $2x + y = 120$. L'area è $xy = \frac{1}{2}(2x)y \le \frac{1}{2} \cdot \frac{120^2}{4} = 1800$ m$^2$, per la @prop:ieq-fixed. L'uguaglianza richiede $2x = y = 60$, quindi il campo è di 30 m per 60 m.
:::

::: hint exr:ieq-reciprocal-sum
Usa la disuguaglianza tra le medie su ogni fattore e moltiplica i due risultati.
:::

::: solution exr:ieq-reciprocal-sum
Per il @thm:ieq-mean, $a + b \ge 2\sqrt{ab}$ e $\frac{1}{a} + \frac{1}{b} \ge \frac{2}{\sqrt{ab}}$. Entrambi i membri sono positivi, quindi il prodotto è almeno $4$. Per tre numeri, il @thm:ieq-mean-three dà $a + b + c \ge 3\sqrt[3]{abc}$ e $\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \ge \frac{3}{\sqrt[3]{abc}}$, e il prodotto è almeno 9. L'uguaglianza vale esattamente quando i numeri sono uguali.
:::

::: hint exr:ieq-delta
Parti da $d \le 1$, così che $|x + 3| < 7$, come nell'@ex:ieq-bound-square.
:::

::: solution exr:ieq-delta
Prendi $d = 0.001$. Se $|x - 3| < 0.001$, allora $|x + 3| \le |x - 3| + 6 < 6.001$ e $|x^2 - 9| < 0.001 \cdot 6.001 < 0.01$. Per un numero $t > 0$ al posto di 0.01, prendi $d$ come il minore tra 1 e $\frac{t}{7}$. Allora $|x + 3| < 7$ e $|x^2 - 9| < 7d \le t$.
:::

::: hint exr:ieq-least-box
Con il lato $x$ della base e l'altezza $h$, il cartone ha area $x^2 + 4xh$, e $h = \frac{32}{x^2}$. Scomponi il secondo termine in due metà uguali.
:::

::: solution exr:ieq-least-box
L'area è $S = x^2 + \frac{128}{x} = x^2 + \frac{64}{x} + \frac{64}{x} \ge 3\sqrt[3]{64^2} = 3 \cdot 16 = 48$. L'uguaglianza richiede $x^2 = \frac{64}{x}$, quindi $x = 4$ e $h = 2$. La scatola è di 4 cm per 4 cm per 2 cm e usa 48 cm$^2$ di cartone.
:::

::: hint exr:ieq-reciprocal-close
Scrivi $\frac{1}{x} - \frac{1}{2}$ come un'unica frazione e trova una limitazione inferiore per $x$.
:::

::: solution exr:ieq-reciprocal-close
Da $|x - 2| < 1$ si ottiene $1 < x < 3$, quindi $2x > 2$. Poiché $|x - 2| > 0$, dividere per $2x$ invece che per 2 dà un numero più piccolo:
$$ \left|\frac{1}{x} - \frac{1}{2}\right| = \frac{|2 - x|}{2x} < \frac{|x - 2|}{2}. $$
Senza la condizione $|x - 2| > 0$ la disuguaglianza non vale per $x = 2$, dove entrambi i membri sono 0.
:::

::: hint exr:ieq-cauchy-five
Per otto numeri, dividili in due gruppi di quattro. Per cinque numeri $a, \ldots, e$ con media $m$, usa gli otto numeri $a, b, c, d, e, m, m, m$.
:::

::: solution exr:ieq-cauchy-five
Per otto numeri, la media è la media delle medie dei due gruppi di quattro. Per la @prop:ieq-mean-four e il @thm:ieq-mean,
$$ \frac{a_1 + \cdots + a_8}{8} \ge \frac{1}{2}\left(\sqrt[4]{a_1 \cdots a_4} + \sqrt[4]{a_5 \cdots a_8}\right) \ge \sqrt[8]{a_1 \cdots a_8}. $$
Ora sia $m$ la media di $a$, $b$, $c$, $d$ ed $e$, e sia $m > 0$ (se $m = 0$, tutti e cinque sono 0). Gli otto numeri $a, b, c, d, e, m, m, m$ hanno media $\frac{5m + 3m}{8} = m$. Quindi $abcde\, m^3 \le m^8$ e $abcde \le m^5$. L'uguaglianza vale esattamente quando tutti i numeri sono uguali.
:::

::: hint exr:ieq-two-products
Sviluppa entrambi i membri e sottrai. La differenza è un quadrato.
:::

::: solution exr:ieq-two-products
$(a^2 + b^2)(c^2 + d^2) - (ac + bd)^2 = a^2 d^2 - 2abcd + b^2 c^2 = (ad - bc)^2 \ge 0$. L'uguaglianza vale esattamente quando $ad = bc$. Con $c = d = 1$ si ottiene $(a + b)^2 \le 2(a^2 + b^2)$. Per $a$ e $b$ positivi, dividi per 4 ed estrai le radici quadrate: $\frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}}$.
:::
