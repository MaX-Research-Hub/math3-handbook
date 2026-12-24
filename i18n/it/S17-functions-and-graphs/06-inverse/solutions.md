---
title: Soluzioni
source: content/S17-functions-and-graphs/06-inverse/solutions.md
source_hash: "e3ff7087"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:finv-one-to-one
1. $5 - 3x$ è iniettiva: $5 - 3x_1 = 5 - 3x_2$ dà $x_1 = x_2$. $x^2 - 2x$ non lo è: 0 e 2 danno entrambi 0. $\frac{2}{x + 4}$ è iniettiva: due frazioni uguali con lo stesso numeratore 2 hanno denominatori uguali, quindi $x_1 + 4 = x_2 + 4$. $|x - 1|$ non lo è: 0 e 2 danno entrambi 1.
2. Scrivi la parabola in forma canonica $y = a(x - p)^2 + q$. Gli ingressi $p - 1$ e $p + 1$ danno entrambi $a + q$. Quindi la retta orizzontale $y = a + q$ incontra il grafico due volte.
3. Sia $2 \le x_1 < x_2$. Allora $0 \le x_1 - 2 < x_2 - 2$. Per la @prop:finv-square-increasing, $(x_1 - 2)^2 < (x_2 - 2)^2$.
:::

::: answer chk:finv-inverse
1. Risolvi $y = \frac{x - 4}{3}$: $x = 3y + 4$. Quindi $f^{-1}(x) = 3x + 4$. Verifica: $f^{-1}(f(x)) = 3 \cdot \frac{x - 4}{3} + 4 = x$ e $f(f^{-1}(x)) = \frac{3x + 4 - 4}{3} = x$.
2. Da $y(x + 2) = 3x$ si ottiene $x(3 - y) = 2y$. Per $y = 3$ questo dice $0 = 6$, quindi 3 non è un'uscita. Per $y \ne 3$, $x = \frac{2y}{3 - y}$. L'immagine di $f$ è l'insieme degli $y \ne 3$, e $f^{-1}(x) = \frac{2x}{3 - x}$ per $x \ne 3$.
3. $f^{-1}(7) = 2$, $f^{-1}(-1) = 5$ e $f\big(f^{-1}(7)\big) = f(2) = 7$.
:::

::: answer chk:finv-mirror
1. $(2, 0)$, $(3, 1)$ e $(11, 3)$.
2. $f(x) = 4x - 2$. Il grafico di $f^{-1}$ ha pendenza $\frac14$ e passa per $(-2, 0)$. Risolvi $y = 4x - 2$: $f^{-1}(x) = \frac{x + 2}{4}$.
3. $f$ è crescente, come nell'@ex:finv-sum-increasing. Per la @prop:finv-meet i grafici si incontrano solo dove $f(a) = a$, cioè $a^3 - 8 = 0$. Quindi $a = 2$ e il punto è $(2, 2)$.
:::

::: answer chk:finv-restrict
1. Risolvi $y = (x + 1)^2$ con $x \ge -1$: $x + 1 = \sqrt y$. Quindi $f^{-1}(x) = \sqrt x - 1$ per $x \ge 0$.
2. $f(x) = (x + 3)^2 - 4$. Per $x \le -3$, $x + 3 = -\sqrt{y + 4}$. Quindi $f^{-1}(x) = -3 - \sqrt{x + 4}$ per $x \ge -4$.
3. L'intervallo $(-\infty, 0]$. Lì $|x| = -x$, l'immagine è $[0, \infty)$ e $y = -x$ dà $x = -y$.
:::

::: answer chk:finv-rules
1. $f = s_7 \circ m_{1/4}$: dividi per 4, poi aggiungi 7. La fila inversa è $m_4 \circ s_{-7}$: sottrai 7, poi moltiplica per 4. Quindi $f^{-1}(x) = 4(x - 7) = 4x - 28$.
2. $(g \circ f)(x) = 2x^3 - 1$, e $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$ dà $\sqrt[3]{\frac{x + 1}{2}}$. $(f \circ g)(x) = (2x - 1)^3$, e $(f \circ g)^{-1} = g^{-1} \circ f^{-1}$ dà $\frac{\sqrt[3]{x} + 1}{2}$.
3. $f(f(x)) = 6 - (6 - x) = x$. Il grafico incontra $y = x$ dove $6 - x = x$, nel punto $(3, 3)$.
:::

## Esercizi

::: solution exr:finv-test
(a) Iniettiva: $4 - 7x_1 = 4 - 7x_2$ dà $x_1 = x_2$.

(b) Non iniettiva: $f(1) = f(-1) = 2$.

(c) Non iniettiva: $f(0) = f(1) = 0$.

(d) Iniettiva: $\frac{1}{x_1 + 2} = \frac{1}{x_2 + 2}$ dà $x_1 + 2 = x_2 + 2$.

(e) Non iniettiva: $|1| = |-1|$.

(f) Iniettiva: $\sqrt{x_1} = \sqrt{x_2}$ dà $x_1 = x_2$ elevando al quadrato entrambi i membri.
:::

::: solution exr:finv-formula
(a) $y = 5x - 2$ dà $f^{-1}(x) = \frac{x + 2}{5}$ per ogni $x$ reale.

(b) $f^{-1}(x) = 3x - 4$ per ogni $x$ reale.

(c) $x^3 = y + 8$ dà $f^{-1}(x) = \sqrt[3]{x + 8}$ per ogni $x$ reale.

(d) $y - 2 = \frac1x$. Poiché $\frac1x \ne 0$, l'uscita 2 non si presenta. Per $y \ne 2$, $x = \frac{1}{y - 2}$. Quindi $f^{-1}(x) = \frac{1}{x - 2}$ per $x \ne 2$.
:::

::: solution exr:finv-table
(a) Leggi la tabella di $f$ dalla riga inferiore alla riga superiore.

| $x$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $f^{-1}(x)$ | 3 | 5 | 4 | 1 | 2 |

Quindi $f^{-1}\big(f^{-1}(1)\big) = f^{-1}(3) = 4$.

(b) $g(1) = g(3) = 2$, quindi $g$ non è iniettiva. L'uscita 2 ha due ingressi, e $g^{-1}(2)$ non può essere definita. Inoltre 4 non è un'uscita di $g$.
:::

::: solution exr:finv-values
La funzione $f$ è crescente, poiché il cubo è crescente. Quindi ogni uscita ha un solo ingresso. $2x^3 + 1 = 17$ dà $x^3 = 8$, quindi $f^{-1}(17) = 2$. Allo stesso modo $f^{-1}(1) = 0$, $f^{-1}(-15) = -2$ e $f^{-1}(-53) = -3$.
:::

::: solution exr:finv-graph-points
(a) Scambia le coordinate: $(-3, -2)$, $(1, 0)$, $(4, 1)$ e $(5, 3)$. Poiché $f(1) = 4$, $f^{-1}(4) = 1$.

(b) Ogni punto di $f^{-1}$ è il simmetrico di un punto di $f$ rispetto alla retta $y = x$, per il @thm:finv-mirror.
:::

::: solution exr:finv-kelvin
(a) $C = K - 273.15$. La funzione inversa è $K \mapsto K - 273.15$.

(b) $100 + 273.15 = 373.15$ kelvin. E 0 kelvin è $0 - 273.15 = -273.15$ gradi Celsius.
:::

::: solution exr:finv-fraction
Da $y(x + 3) = 2x - 1$ si ottiene $x(y - 2) = -1 - 3y$. Per $y = 2$ questo dice $0 = -7$, quindi 2 non è un'uscita. Per $y \ne 2$,
$$ x = \frac{3y + 1}{2 - y}. $$
Quindi $f^{-1}(x) = \frac{3x + 1}{2 - x}$ per $x \ne 2$. L'immagine di $f$ è l'insieme degli $y \ne 2$. L'immagine di $f^{-1}$ è il dominio di $f$, tutti gli $x \ne -3$. Verifica: $f(0) = -\frac13$ e $f^{-1}\big(-\frac13\big) = \frac{-1 + 1}{2 + 1/3} = 0$.
:::

::: solution exr:finv-restrict
(a) $x^2 + 6x = (x + 3)^2 - 9$.

(b) L'immagine di ogni restrizione è $[-9, \infty)$. Da $(x + 3)^2 = y + 9$: su $[-3, \infty)$, $x + 3 = \sqrt{y + 9}$, quindi $f^{-1}(x) = -3 + \sqrt{x + 9}$. Su $(-\infty, -3]$, $x + 3 = -\sqrt{y + 9}$, quindi $f^{-1}(x) = -3 - \sqrt{x + 9}$. Entrambe le inverse hanno dominio $[-9, \infty)$.

(c) $f^{-1}(16) = -3 + \sqrt{25} = 2$. Verifica: $f(2) = 4 + 12 = 16$, e $2 \ge -3$.
:::

::: solution exr:finv-increasing
(a) Il cubo è crescente, come nell'@ex:finv-sum-increasing, e lo è anche $3x$. Sia $x_1 < x_2$. Allora $x_1^3 < x_2^3$ e $3x_1 < 3x_2$. Sommando: $f(x_1) < f(x_2)$.

(b) $f(1) = 4$, $f(2) = 14$ e $f(-3) = -36$. Quindi $f^{-1}(4) = 1$, $f^{-1}(14) = 2$ e $f^{-1}(-36) = -3$.

(c) Per la @prop:finv-meet i grafici si incontrano solo dove $f(a) = a$: $a^3 + 2a = 0$, cioè $a(a^2 + 2) = 0$. Poiché $a^2 + 2 > 0$, $a = 0$. L'unico punto comune è $(0, 0)$.
:::

::: solution exr:finv-compose
(a) $(g \circ f)(x) = (2x + 1)^3$. Risolvi $y = (2x + 1)^3$: $2x + 1 = \sqrt[3]{y}$, quindi $(g \circ f)^{-1}(x) = \frac{\sqrt[3]{x} - 1}{2}$. Con il @thm:finv-composite: $f^{-1}(x) = \frac{x - 1}{2}$ e $g^{-1}(x) = \sqrt[3]{x}$, quindi $f^{-1}\big(g^{-1}(x)\big) = \frac{\sqrt[3]{x} - 1}{2}$. Le due risposte coincidono.

(b) $(f \circ g)(x) = 2x^3 + 1$, e $(f \circ g)^{-1}(x) = g^{-1}\big(f^{-1}(x)\big) = \sqrt[3]{\frac{x - 1}{2}}$.
:::

::: solution exr:finv-self
(a) Per $x \ne 3$,
$$ 3f(x) + 4 = \frac{3(3x + 4) + 4(x - 3)}{x - 3} = \frac{13x}{x - 3}, \qquad f(x) - 3 = \frac{(3x + 4) - 3(x - 3)}{x - 3} = \frac{13}{x - 3}. $$
La seconda frazione non è mai 0, quindi $f(x) \ne 3$ e $f(f(x))$ è definita. Dividendo: $f(f(x)) = x$. Per la @prop:finv-self, $f^{-1} = f$.

(b) Se $g$ è la propria inversa, allora $g(g(0)) = 0$. Qui $g(0) = -\frac12$ e $g\big(-\frac12\big) = \frac{1 - k/2}{-5/2} = \frac{k - 2}{5}$. Quindi $k = 2$. Per $k = 2$ il calcolo del punto (a) dà $2g(x) + 1 = \frac{5x}{x - 2}$ e $g(x) - 2 = \frac{5}{x - 2}$, quindi $g(g(x)) = x$.
:::

::: solution exr:finv-meet
(a) La funzione $x^2$ è crescente su $[0, \infty)$, quindi si applica la @prop:finv-meet. $x^2 = x$ dà $x = 0$ oppure $x = 1$. I punti comuni sono $(0, 0)$ e $(1, 1)$.

(b) La funzione è crescente su $[0, \infty)$. L'equazione $x^2 + 1 = x$ ha discriminante $1 - 4 < 0$, quindi non ha soluzioni. Per la @prop:finv-meet i due grafici non si incontrano. Nella figura il grafico di $f$ sta sopra la retta $y = x$, e quello di $f^{-1}$ sta sotto.
:::

::: solution exr:finv-moved
(a) $y - 1 = (x - 2)^3$ dà $x = 2 + \sqrt[3]{y - 1}$. Quindi $g^{-1}(x) = \sqrt[3]{x - 1} + 2$.

(b) Qui $f(x) = x^3$, $h = 2$ e $k = 1$. L'@ex:finv-moved dà $g^{-1}(x) = f^{-1}(x - 1) + 2 = \sqrt[3]{x - 1} + 2$, la stessa risposta.

(c) Il grafico di $y = \sqrt[3]{x}$ traslato di 1 a destra e di 2 in alto.
:::

::: solution exr:finv-disc
(a) Un raggio non è mai negativo. Su $[0, \infty)$ l'area è crescente, quindi lì $A$ è iniettiva. Da $A = \pi r^2$ con $r \ge 0$ si ottiene $r = \sqrt{A / \pi}$ per $A \ge 0$.

(b) $r = \sqrt{50/\pi} \approx 3.99$ cm.
:::

::: solution exr:finv-mobius
Suggerimento. (a) Risolvi $y(cx + d) = ax + b$ rispetto a $x$, e dimostra che $y = \frac ac$ non è un'uscita. (b) L'equazione $f^{-1} = f$ significa $(dx - b)(cx + d) = (ax + b)(-cx + a)$ per ogni $x$ ammissibile. Sviluppa e confronta i coefficienti di $x^2$: $c(a + d) = 0$. (c) Qui $\frac{2x + 4}{x + 2} = 2$ per ogni $x \ne -2$. La funzione è costante e non ha inversa.
:::

::: solution exr:finv-root-sum
Suggerimento. (a) Sia $x$ sia $\sqrt x$ sono crescenti. Ogni $y \ge 0$ è un'uscita, per il punto (c). (b) $f(4) = 6$ e $f(9) = 12$. (c) Con $u = \sqrt x \ge 0$, risolvi $u^2 + u = y$. La radice con $u \ge 0$ è $u = \frac{-1 + \sqrt{1 + 4y}}{2}$, quindi $f^{-1}(x) = \left(\frac{-1 + \sqrt{1 + 4x}}{2}\right)^2$.
:::

::: solution exr:finv-pieces
Suggerimento. (a) Considera tre casi: entrambi gli ingressi minori o uguali a 1, entrambi maggiori di 1, e $x_1 \le 1 < x_2$. Nell'ultimo caso $f(x_1) \le 2 < f(x_2)$. (b) Il primo pezzo ha immagine $(-\infty, 2]$ e il secondo ha immagine $(2, \infty)$. Quindi $f^{-1}(x) = \frac x2$ per $x \le 2$ e $f^{-1}(x) = x - 1$ per $x > 2$.
:::

::: solution exr:finv-one-sided
Suggerimento. (a) $(\sqrt x)^2 = x$ per $x \ge 0$. (b) $f(g(-1)) = \sqrt{1} = 1$. (c) La @prop:finv-check richiede che il dominio di $g$ sia l'immagine di $f$, cioè $[0, \infty)$. L'inversa è la restrizione di $g$ a $[0, \infty)$. (d) Applica $g$ a $f(x_1) = f(x_2)$, come nella dimostrazione della @prop:finv-check.
:::

::: solution exr:finv-cubic
Suggerimento. (a) $(x + 1)^3 = x^3 + 3x^2 + 3x + 1$, quindi $f(x) = (x + 1)^3 + 4$. (b) $f$ è il cubo traslato, e $f^{-1}(x) = \sqrt[3]{x - 4} - 1$. (c) $f^{-1}(12) = 1$ e $f^{-1}(4) = -1$.
:::

::: solution exr:finv-herschel
Suggerimento. (a) Usa l'induzione su $n$. Per il @thm:finv-composite, $(f^{n + 1})^{-1} = (f \circ f^n)^{-1} = (f^n)^{-1} \circ f^{-1}$, e la legge associativa dà $(f^{-1})^n \circ f^{-1} = (f^{-1})^{n + 1}$. (b) Annulla una coppia $f \circ f^{-1} = \mathrm{id}$ alla volta. (c) Qui $f^{-1}(x) = \frac{x - 1}{2}$, quindi $f(x) + 1 = 2(x + 1)$ e $f^{-1}(x) + 1 = \frac{x + 1}{2}$. Usa l'induzione in ciascun verso, oppure applica il @thm:fcomp-linear-iterate a $f$ e a $f^{-1}$, entrambe con punto fisso $-1$. (d) $f(\frac{1}{f(2)}) = f(\frac14) = \frac12 \ne 2$. La regola $f \circ f^{-1} = f^0 = \mathrm{id}$ non vale.
:::
