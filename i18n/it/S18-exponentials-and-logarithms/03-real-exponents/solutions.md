---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/03-real-exponents/solutions.md
source_hash: "fd2ae41d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rexp-order
1. $0.6 < 0.65 < \frac{2}{3}$ e $3 > 1$, quindi $3^{0.6} < 3^{0.65} < 3^{2/3}$.
2. La base $0.8$ è minore di 1 e $\frac{1}{3} < \frac{1}{2}$, quindi $0.8^{1/3} > 0.8^{1/2}$.
3. $9^r = 3^{2r} = 3^{-1/2}$, quindi $2r = -\frac{1}{2}$ e $r = -\frac{1}{4}$.
4. Sia $c = b^{1/3}$. Se $c \le 1$, allora $c^3 \le 1$. Ma $c^3 = b > 1$. Quindi $c > 1$.
:::

::: answer chk:rexp-squeeze
1. $2^{1.7} < 2^{\sqrt{3}} < 2^{1.8}$, cioè $3.249 < 2^{\sqrt{3}} < 3.482$.
2. $9^{1/2} - 1 = 2$ e $\frac{9 - 1}{2} = 4$, e $2 \le 4$.
3. Minore di $\frac{3}{10^6} = 0.000003$.
4. Se $u < v$ appartenessero entrambi a tutti gli intervalli, ogni ampiezza sarebbe almeno $v - u$. Ma leampiezze diventano minori di qualsiasi numero positivo.
:::

::: answer chk:rexp-laws
1. $5^{\sqrt{3} + 2 - \sqrt{3}} = 5^2 = 25$ e $7^{\sqrt{2} \cdot \sqrt{8}} = 7^{4} = 2401$.
2. $4^{\pi} = 2^{2\pi}$, quindi $\frac{4^{\pi}}{2^{\pi}} = 2^{2\pi - \pi} = 2^{\pi}$.
3. $\left(3^{\sqrt{2}}\right)^2 = 3^{2\sqrt{2}}$, per la proprietà della potenza di potenza.
4. Per esempio $1.4143$ e $1.4145$. Poiché $1.4143^2 = 2.00024\ldots > 2$, entrambi sono maggiori di $\sqrt{2}$.
:::

::: answer chk:rexp-bases
1. $\left(\frac{1}{3}\right)^{\pi} = 3^{-\pi}$. La base $\frac{1}{3}$ è minore di 1 e $\pi > 3$, quindi $\left(\frac{1}{3}\right)^{\pi} < \left(\frac{1}{3}\right)^3$.
2. $(0, 1)$ e $(-1, 2)$ appartengono al grafico. Il punto $(1, 2)$ non vi appartiene, poiché $\left(\frac{1}{2}\right)^1 = \frac{1}{2}$.
3. $\sqrt[3]{-2} \approx -1.26$, sotto l'asse. $\left(\sqrt[3]{-2}\right)^2 \approx 1.59$, sopra. $(-2)^1 = -2$, sotto.
4. Vicino all'esponente $\sqrt{2}$, le potenze di $-3$ con denominatori dispari si avvicinano sia a $3^{\sqrt{2}}$ sia a $-3^{\sqrt{2}}$, quindi non c'è nessuna morsa. Inoltre non varrebbero le proprietà delle potenze, come nella @prop:rexp-no-negative.
:::

::: answer chk:rexp-compare
1. $5^{30} = 125^{10}$ e $2^{70} = 128^{10}$, quindi $2^{70}$ è maggiore.
2. $0.5^{-\sqrt{2}} = 2^{\sqrt{2}}$ e $0.5^{-1.5} = 2^{1.5}$. Poiché $\sqrt{2} < 1.5$, il numero $0.5^{-1.5}$ è maggiore.
3. $\sqrt{2}^{\,2} = 2 = 2^1$, e $\sqrt{2} > 1$, quindi $2^{\sqrt{2}}$ è maggiore.
4. $4 < 5 < 9$ dà $2 < \sqrt{5} < 3$, quindi $3^2 < 3^{\sqrt{5}} < 3^3$.
:::

## Esercizi

::: solution exr:rexp-order-list
Gli esponenti sono $-0.5 < \frac{1}{4} < 0.3 < \frac{1}{3}$, e la base 4 è maggiore di 1. Quindi $4^{-0.5} < 4^{1/4} < 4^{0.3} < 4^{1/3}$.
:::

::: solution exr:rexp-order-small
La base è minore di 1, quindi l'esponente maggiore dà la potenza minore: $\left(\frac{2}{3}\right)^{1.5} < \left(\frac{2}{3}\right)^{0.5} < \left(\frac{2}{3}\right)^{0} < \left(\frac{2}{3}\right)^{-1}$.
:::

::: solution exr:rexp-solve-rational
Scriviamo entrambi i membri con un'unica base e usiamo la @prop:rexp-equal. (a) $2^{2r} = 2^3$, quindi $r = \frac{3}{2}$. (b) $3^{3r} = 3^{-1}$, quindi $r = -\frac{1}{3}$. (c) $2^{-r} = 2^4$, quindi $r = -4$. (d) $10^{2r} = 10^{-3}$, quindi $r = -\frac{3}{2}$.
:::

::: solution exr:rexp-squeeze-three
$5^{1.7} \approx 15.43$ e $5^{1.8} \approx 18.12$, con ampiezza $2.69$. Poi $5^{1.73} \approx 16.19$ e $5^{1.74} \approx 16.45$, con ampiezza $0.26$.
:::

::: solution exr:rexp-simplify
(a) $4^0 = 1$. (b) $3^{5} = 243$. (c) $\left(\frac{6}{2}\right)^{\pi} = 3^{\pi}$. (d) $2^{(\sqrt{2} + 1)(\sqrt{2} - 1)} = 2^{2 - 1} = 2$.
:::

::: solution exr:rexp-graph-points
$\left(\frac{1}{3}\right)^{-1} = 3$, $\left(\frac{1}{3}\right)^{2} = \frac{1}{9}$ e $\left(\frac{1}{3}\right)^{1/2} = \frac{1}{\sqrt{3}} = \frac{\sqrt{3}}{3}$. Quindi tutti i punti tranne $(0, 0)$ appartengono al grafico. In 0 il valore è 1.
:::

::: solution exr:rexp-same-exponent
(a) $4^{\sqrt{2}}$, poiché $\sqrt{2} > 0$ e $4 > 3$. (b) $0.7^{-\pi}$, poiché l'esponente è negativo e $0.7 < 0.8$. (c) $5^{0.3}$, poiché la base è maggiore di 1 e $0.3 > -0.3$.
:::

::: solution exr:rexp-races
(a) $2^{300} = 8^{100}$ e $3^{200} = 9^{100}$, quindi $3^{200}$ è maggiore. (b) $5^{40} = 25^{20}$ e $3^{60} = 27^{20}$, quindi $3^{60}$ è maggiore. (c) $2^{\sqrt{8}} = 2^{2\sqrt{2}}$ e $4^{\sqrt{2}} = 2^{2\sqrt{2}}$. Sono uguali.
:::

::: solution exr:rexp-roots-bases
$\sqrt{2}^{\,\sqrt{3}} = 2^{\sqrt{3}/2}$ e $\sqrt{3}^{\,\sqrt{2}} = 3^{\sqrt{2}/2}$. I loro quadrati sono $2^{\sqrt{3}}$ e $3^{\sqrt{2}}$, e $3^{\sqrt{2}}$ è maggiore per l'@ex:rexp-roots-race. Tra numeri positivi, il numero maggiore è quello con il quadrato maggiore. Quindi $\sqrt{3}^{\,\sqrt{2}}$ è maggiore.
:::

::: solution exr:rexp-bound-check
(a) Per $n = 1, 2, 3, 4$ il membro di sinistra è $2$, $0.732$, $0.442$ e $0.316$, e il membro di destra è $2$, $1$, $0.667$ e $0.5$. (b) $10^{1/100} - 1 \le \frac{10 - 1}{100} = 0.09$.
:::

::: solution exr:rexp-width
Una riga ha esponenti $r$ e $s = r + \frac{1}{10^k}$ con $r < 1.5$. La suaampiezza è $3^r\left(3^{1/10^k} - 1\right) \le 3^{1.5} \cdot \frac{2}{10^k}$ per la @prop:rexp-root-bound. Poiché $3^{1.5} = 3\sqrt{3} < 5.2$, l'ampiezza è minore di $\frac{10.4}{10^k} < \frac{11}{10^k}$. Per $k = 5$ si ottiene $0.00011 < 0.001$, quindi 5 decimali bastano.
:::

::: solution exr:rexp-solve-real
Per la @prop:rexp-order-real, due esponenti diversi danno due potenze diverse. (a) $4 \cdot 2^{\sqrt{3}} = 2^{2 + \sqrt{3}}$, quindi $x = 2 + \sqrt{3}$. (b) $3^{-x} = 3^{2\sqrt{2}}$, quindi $x = -2\sqrt{2}$. (c) $x^2 = 4$, quindi $x = 2$ oppure $x = -2$.
:::

::: solution exr:rexp-base-order
Sia $q = \frac{1}{n}$, e siano $p = u^{1/n}$ e $w = v^{1/n}$. Se $p \ge w$, allora $p^n \ge w^n$, come prodotto di $n$ disuguaglianze tra numeri positivi. Ciò significa $u \ge v$, che è falso. Quindi $p < w$. Per $q = \frac{m}{n}$, moltiplichiamo $m$ copie di $p < w$: $u^q = p^m < w^m = v^q$.
:::

::: solution exr:rexp-estimate-pi
$3 < \pi < 3.5$, quindi $8 = 2^3 < 2^{\pi} < 2^{3.5} = 8\sqrt{2} < 8 \cdot 1.5 = 12$. Con $3.1 < \pi < 3.2$ si ottiene $8.57 < 2^{\pi} < 9.19$.
:::

::: solution exr:rexp-minus-27
(a) $\sqrt[3]{-27} = -3$ e $(-3)^2 = 9$. (b) $\sqrt[6]{(-27)^2} = \sqrt[6]{729} = 3$. L'esponente $\frac{1}{3}$ è uguale a $\frac{2}{6}$, ma le due letture danno $-3$ e $3$. Quindi il simbolo $(-27)^{1/3}$ avrebbe due valori.
:::

::: hint exr:rexp-irrational-power
Se $c$ è razionale, prendi $a = b = \sqrt{2}$. Se $c$ è irrazionale, prendi $a = c$ e $b = \sqrt{2}$: allora $a^b = \sqrt{2}^{\,\sqrt{2} \cdot \sqrt{2}} = \sqrt{2}^{\,2} = 2$.
:::

::: hint exr:rexp-product-bases
Per $r \le x \le s$ razionale con $s - r \le \frac{1}{n}$, sia $(ab)^x$ sia $a^x b^x$ sono compresi tra $(ab)^r = a^r b^r$ e $(ab)^s = a^s b^s$. L'ampiezza è al massimo $(ab)^s \cdot \frac{ab - 1}{n}$ per la @prop:rexp-root-bound.
:::

::: hint exr:rexp-near-zero
Per $0 \le x \le \frac{1}{n}$ usa $1 \le 2^x \le 2^{1/n}$ e la @prop:rexp-root-bound. Per $x < 0$ usa $2^x \ge 2^{-1/n} = \frac{1}{2^{1/n}} \ge \frac{n}{n + 1}$.
:::
