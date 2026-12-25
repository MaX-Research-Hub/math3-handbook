---
title: Soluzioni
source: content/S24-precalculus/12-ready-for-calculus/solutions.md
source_hash: "109ff18b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rfc-sketch
1. Il dominio è tutta la retta, l'unico zero è 0 e $f$ ha il segno di $x$. Per la @prop:rfc-ends, $f(x) \to 0$ al crescere di $x$. Per $x \le -1$, $f(x) \le -e^{|x|}$, quindi $f$ scende sotto ogni livello.
2. $g(-x) = g(x)$, quindi $g$ è pari: basta disegnarla per $x \ge 0$ e riflettere.
3. $30^5 = 24\,300\,000$, mentre $e^{30} = 1.07 \cdot 10^{13}$. Quindi $e^x$ è più grande, e per la @prop:rfc-ends vince anche al crescere di $x$.
4. La cornice è $|x| \le 4$, $|y| \le 1$, i vertici sono $(\pm 4, 0)$ e $(0, \pm 1)$ e i fuochi sono $(\pm\sqrt{15}, 0)$.
:::

::: answer chk:rfc-equations
1. $f(x) = x^3 + x - 1$ ha $f(0) = -1$ e $f(1) = 1$. Allora $f(0.5) = -0.375$ e $f(0.75) = 0.172$, quindi la soluzione appartiene a $[0.5, 0.75]$. È $0.6823$.
2. Serve $\frac{1}{2^{n+1}} < 0.001$, cioè $2^{n+1} > 1000$. Poiché $2^{10} = 1024$, servono $n = 9$ passi.
3. Sì. Gli asintoti verticali di $\tan x$ in $\frac{\pi}{2}$ e $\frac{3\pi}{2}$ sono fuori da $[2, 4]$, quindi il cambio di segno dimostra l'esistenza di uno zero, $x = \pi$.
4. Due. Con $k(x) = \ln x - x + 2$, si ha $k(0.1) < 0 < k(1)$ e $k(3) > 0 > k(4)$, che danno $0.159$ e $3.146$. Per il @lem:rfc-log-bounds, $k$ cresce su $(0, 1]$ e decresce dopo, quindi non ce ne sono altre.
:::

::: answer chk:rfc-slope-area
1. $\frac{3^{0.01} - 1}{0.01} = 1.1047$, poco più di $\ln 3 = 1.0986$.
2. $L_2 = \frac12\left(1 + \sqrt2\right) = 1.2071$ e $R_2 = \frac12\left(\sqrt2 + 2\right) = 1.7071$.
3. La calcolatrice conserva $2^h$ con circa 16 cifre. Per $h = 10^{-15}$, $2^h - 1$ è circa $7 \cdot 10^{-16}$ e restano solo una o due cifre giuste.
4. La pendenza della retta secante è $6 + h$, che tende a 6, l'altezza di $y = 2x$ in 3.
:::

::: answer chk:rfc-approximation
1. $\sqrt{25 + h} \approx 5 + \frac{h}{10}$, quindi $\sqrt{26} \approx 5.1$, con un errore di al massimo $5 \cdot \frac18 \cdot \frac{1}{25^2} = 0.001$ (valore esatto $5.0990$).
2. $0.99^{20} \approx 0.8$ (valore esatto $0.8179$) e $e^{-0.03} \approx 0.97$ (valore esatto $0.97045$).
3. Il seno: il suo errore è minore di $\frac{0.2^3}{2} = 0.004$, mentre per $e^x$ la stima è $\frac{0.04}{0.8} = 0.05$.
4. $\ln x \approx x - 1$, quindi $\ln 0.98 \approx -0.02$ (valore esatto $-0.0202$).
:::

::: answer chk:rfc-review
1. $x = 2\cos t$, $y = 2\sin t$ per $0 \le t \le 2\pi$, e $r = 2$ in coordinate polari.
2. $\pi \cdot 5 \cdot 4 = 20\pi = 62.83$.
3. I Capitoli 1 e 2 per i grafici, il Capitolo 8 per il tasto del coseno e questo capitolo per la bisezione.
:::

## Esercizi

::: solution exr:rfc-sketch-xex
Il dominio è tutta la retta, lo zero è $x = 0$ e $y$ ha il segno di $x$. Per la @prop:rfc-ends il grafico tende all'asse $x$ a destra, e a sinistra scende sotto ogni livello. La tabella:

| $x$ | $-1$ | 0 | 0.5 | 1 | 2 | 3 | 5 |
|---|---|---|---|---|---|---|---|
| $y$ | $-2.718$ | 0 | 0.303 | 0.368 | 0.271 | 0.149 | 0.034 |

Il punto più alto è $(1, \frac1e)$, per l'@exr:rfc-hump-general con $k = 1$.
:::

::: solution exr:rfc-sketch-rational
$f(-x) = \frac{-x}{x^2 + 1} = -f(x)$, quindi $f$ è dispari. Per $x \ne 0$, $f(x) = \frac{1}{x + 1/x}$, e $x + \frac1x$ cresce senza limite a entrambe le estremità, quindi $f$ tende a 0. Infine $\frac12 - \frac{x}{x^2 + 1} = \frac{(x - 1)^2}{2(x^2 + 1)} \ge 0$, con uguaglianza solo per $x = 1$, e poiché $f$ è dispari si ha $f \ge -\frac12$, con uguaglianza solo per $x = -1$. Da sinistra il grafico parte appena sotto l'asse, scende fino a $(-1, -\frac12)$, risale attraverso l'origine fino a $(1, \frac12)$ e ridiscende verso l'asse.
:::

::: solution exr:rfc-domain-hunt
Il dominio è $-2 < x < 2$ con $x \ne 1$. Il numeratore è 0 quando $4 - x^2 = 1$, cioè $x = \pm\sqrt3 = \pm 1.732$. È positivo per $|x| < \sqrt3$ e negativo per $\sqrt3 < |x| < 2$. Con il segno di $x - 1$, il diagramma dei segni dà $f > 0$ su $(-2, -\sqrt3)$ e $(1, \sqrt3)$, e $f < 0$ su $(-\sqrt3, 1)$ e $(\sqrt3, 2)$. Vicino a $x = -2$ il numeratore scende sotto ogni livello e il denominatore è vicino a $-3$, quindi $f$ cresce senza limite. Vicino a $x = 2$, $f$ scende sotto ogni livello. Vicino a $x = 1$ il numeratore è vicino a $\ln 3$, quindi $f$ scende senza limite a sinistra e cresce a destra: un asintoto verticale.
:::

::: solution exr:rfc-ellipse-hyperbola
Poiché $\frac{x^2}{9} = 1 + \frac{y^2}{4} \ge 1$, la curva sta dove $|x| \ge 3$, e $y$ può essere un numero qualsiasi. I vertici sono $(\pm 3, 0)$, e sull'asse $y$ non ci sono punti. La curva è simmetrica rispetto a entrambi gli assi. Con $y = \frac23\sqrt{x^2 - 9}$, la tabella per $x = 3, 4, 5, 6$ dà $y = 0, 1.764, 2.667, 3.464$. L'ellisse sta dentro un rettangolo, mentre l'iperbole ha due rami che escono da ogni rettangolo, avvicinandosi alle rette $y = \pm\frac23 x$.
:::

::: solution exr:rfc-bisect-cubic
Con $f(x) = x^3 - x - 1$, $f(1) = -1$ e $f(2) = 5$. I punti medi $1.5$, $1.25$, $1.375$, $1.3125$, $1.34375$ danno $f = 0.875$, $-0.297$, $0.225$, $-0.052$, $0.083$. La soluzione appartiene a $[1.3125, 1.34375]$. È $1.3247$.
:::

::: solution exr:rfc-steps
Serve $\frac{4}{2^{n+1}} < 10^{-4}$, cioè $2^{n+1} > 40\,000$. Poiché $2^{16} = 65\,536$ e $2^{15} = 32\,768$, si ha $n = 15$. Per $10^{-8}$ serve $2^{n+1} > 4 \cdot 10^8$, e $2^{29} = 536\,870\,912$, quindi $n = 28$.
:::

::: solution exr:rfc-count-roots
Poniamo $h(x) = e^x - 3x$. Per $x \le 0$, $h(x) > 0$. Per $s < t$, il @lem:rfc-exp-line dà $e^t - e^s = e^s\left(e^{t-s} - 1\right) \ge e^s(t - s)$ e $e^t - e^s = e^t\left(1 - e^{-(t-s)}\right) \le e^t(t - s)$. Quindi $h(t) - h(s) \le (e^t - 3)(t - s) < 0$ quando $t < \ln 3$, e $h(t) - h(s) \ge (e^s - 3)(t - s) > 0$ quando $s > \ln 3$. Quindi $h$ decresce su $(-\infty, \ln 3]$ e cresce dopo, con $h(\ln 3) = 3 - 3\ln 3 = -0.30$. Ci sono esattamente due soluzioni. Poiché $h(0.6) = 0.022$, $h(0.7) = -0.086$, $h(1.5) = -0.018$ e $h(1.6) = 0.153$, le soluzioni appartengono a $[0.6, 0.7]$ e $[1.5, 1.6]$. Sono $0.619$ e $1.512$.
:::

::: solution exr:rfc-iterate
I termini sono $0.6065$, $0.5452$, $0.5797$, $0.5601$, $0.5712$, $0.5649$. Stanno alternativamente sopra e sotto $0.567$. Il grafico di $e^{-x}$ scende dove taglia la retta $y = x$, quindi il diagramma a ragnatela si avvolge attorno all'intersezione in una spirale quadrata, come per il tasto del coseno.
:::

::: solution exr:rfc-secant-3x
$s(0.1) = 1.1612$, $s(-0.1) = 1.0404$, $s(0.01) = 1.1047$ e $s(-0.01) = 1.0926$. La dimostrazione della @prop:rfc-secant funziona con 3 al posto di 2, quindi la pendenza è compresa tra $1.0926$ e $1.1047$. È $\ln 3 = 1.0986$.
:::

::: solution exr:rfc-secant-sym
$\frac12\left(s(h) + s(-h)\right) = \frac{(2^h - 1) + (1 - 2^{-h})}{2h} = \frac{2^h - 2^{-h}}{2h}$. Per $h = 0.1$ è $0.69370$, che dista meno di $0.0006$ da $\ln 2 = 0.69315$, mentre $s(0.1)$ e $s(-0.1)$ sbagliano rispettivamente di $0.025$ e $0.023$. I due errori hanno segni opposti, per la @prop:rfc-secant, e grandezza quasi uguale, quindi nella media si compensano quasi del tutto.
:::

::: solution exr:rfc-area-x2
$R_n = \frac1n \sum_{k=1}^{n} \left(\frac{k}{n}\right)^2 = \frac{n(n + 1)(2n + 1)}{6n^3} = \frac13\left(1 + \frac1n\right)\left(1 + \frac{1}{2n}\right)$, che tende a $\frac13$. La pendenza della retta secante di $A$ in $x$ è $\frac{(x + h)^3 - x^3}{3h} = x^2 + xh + \frac{h^2}{3}$, che tende a $x^2$. L'area sotto $x^2$ su $[0, 1]$ è $A(1) - A(0) = \frac13$, come previsto.
:::

::: hint exr:rfc-area-ex
I termini $e^{k/n}$ formano una successione geometrica di ragione $e^{1/n}$. Per il limite, stima $n\left(e^{1/n} - 1\right)$ con il punto 4.
:::

::: solution exr:rfc-area-ex
$L_n = \frac1n \sum_{k=0}^{n-1} e^{k/n} = \frac1n \cdot \frac{e - 1}{e^{1/n} - 1}$. Il punto 4 del @thm:rfc-five con $x = \frac1n$ dà $\frac1n \le e^{1/n} - 1 \le \frac1n + \frac{1}{n(n - 1)}$ per $n \ge 2$, quindi $1 \le n\left(e^{1/n} - 1\right) \le 1 + \frac{1}{n - 1}$. Il termine in mezzo tende a 1, e $L_n$ tende a $e - 1 = 1.718$.
:::

::: solution exr:rfc-approx-mental
$\sqrt{4.2} = 2\sqrt{1.05} \approx 2.05$ (valore esatto $2.04939$). $\sqrt{8.9} = 3\sqrt{1 - \frac{1}{90}} \approx 3 - \frac{1}{60} = 2.98333$ (valore esatto $2.98329$). $1.003^{10} \approx 1.03$ (valore esatto $1.03041$). $e^{-0.02} \approx 0.98$ (valore esatto $0.98020$). $\ln 0.97 \approx -0.03$ (valore esatto $-0.03046$). $\sin 0.05 \approx 0.05$ (valore esatto $0.049979$).
:::

::: solution exr:rfc-cube-root
$\left(1 + \frac{x}{3}\right)^3 = 1 + x + \frac{x^2}{3} + \frac{x^3}{27}$, che differisce da $1 + x$ di un termine dell'ordine di $x^2$. Quindi $1 + \frac{x}{3}$ è un po' più grande della radice cubica di $1 + x$ per $x > 0$ piccolo. Allora $\sqrt[3]{28} = 3\sqrt[3]{1 + \frac{1}{27}} \approx 3\left(1 + \frac{1}{81}\right) = 3.0370$ (valore esatto $3.0366$), e $\sqrt[3]{1.06} \approx 1.02$ (valore esatto $1.0196$).
:::

::: solution exr:rfc-tangent-at-4
$\sqrt{4 + h} = 2\sqrt{1 + \frac{h}{4}} \approx 2 + \frac{h}{4}$, quindi la retta è $L(x) = 2 + \frac{x - 4}{4}$. Per il punto 1 del @thm:rfc-five l'errore è al massimo $2 \cdot \frac18\left(\frac{h}{4}\right)^2 = \frac{h^2}{64}$. Per $h = 0.41$ la stima è $2.1025$, e il valore esatto è $2.1$: l'errore $0.0025$ è inferiore a $\frac{0.41^2}{64} = 0.0026$.
:::

::: hint exr:rfc-rule-70
Poni $x = \frac{r}{100}$ in $\frac{x}{1 + x} \le \ln(1 + x) \le x$, e prendi i reciproci.
:::

::: solution exr:rfc-rule-70
Con $x = \frac{r}{100}$, il @lem:rfc-log-bounds dà $\frac{1}{x} \le \frac{1}{\ln(1 + x)} \le \frac{1 + x}{x} = \frac1x + 1$. Moltiplichiamo per $\ln 2$: $\frac{100\ln 2}{r} \le n \le \frac{100\ln 2}{r} + \ln 2$, e $100\ln 2 = 69.3$, $\ln 2 = 0.693 < 0.7$. Per $r = 2, 5, 10$, i valori esatti sono $35.0$, $14.2$ e $7.27$, contro $\frac{70}{r} = 35$, $14$ e $7$.
:::

::: hint exr:rfc-hump-general
Segui la dimostrazione della @prop:rfc-hump con $k$ al posto di 2: confronta $k\ln\frac{t}{s}$ con $t - s$.
:::

::: solution exr:rfc-hump-general
Per $0 < s < t$, $\ln\frac{f(t)}{f(s)} = k\ln\frac{t}{s} - (t - s)$. Come nella @prop:rfc-hump, $\frac{t - s}{t} < \ln\frac{t}{s} < \frac{t - s}{s}$. Se $t \le k$, allora $k\ln\frac{t}{s} > \frac{k}{t}(t - s) \ge t - s$, quindi $f$ cresce. Se $s \ge k$, allora $k\ln\frac{t}{s} < \frac{k}{s}(t - s) \le t - s$, quindi $f$ decresce. I valori massimi sono $\frac1e = 0.368$, $\frac{4}{e^2} = 0.541$ e $\frac{27}{e^3} = 1.344$, in $x = 1, 2, 3$. Tutte e tre le curve partono dall'origine e scendono verso l'asse a destra; più $k$ è grande, più la cima è lontana e alta.
:::

::: hint exr:rfc-log-area
La striscia da $q^k$ a $q^{k+1}$ ha larghezza $q^k(q - 1)$. Moltiplica per le altezze $q^{-k}$ e $q^{-k-1}$.
:::

::: solution exr:rfc-log-area
Sulla striscia da $q^k$ a $q^{k+1}$, la curva $\frac1x$ scende da $q^{-k}$ a $q^{-k-1}$. Il rettangolo con l'altezza destra ha area $q^k(q - 1) \cdot q^{-k-1} = 1 - \frac1q$, e quello con l'altezza sinistra ha area $q - 1$. Le due aree sono le stesse per tutte le $n$ strisce, quindi le somme sono $n\left(1 - 2^{-1/n}\right) = s\left(-\frac1n\right)$ e $n\left(2^{1/n} - 1\right) = s\left(\frac1n\right)$. Poiché $\frac1x$ decresce, l'area è compresa tra le due, e per la @prop:rfc-secant entrambe tendono a $\ln 2$. Quindi l'area sotto $\frac1x$ da 1 a 2 è $\ln 2$. È il punto di partenza di una seconda definizione del logaritmo, usata in N1.
:::
