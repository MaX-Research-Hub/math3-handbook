---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/04-exponential-functions/solutions.md
source_hash: "458f26cf"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:expf-definition
1. $y = 4^x$ e $y = 0.3^x$. Nella potenza $x^4$ la variabile è nella base, la base 1 è esclusa e $(-2)^x$ non ha significato per la maggior parte degli $x$.
2. $\frac{1}{9}$, $\frac{1}{3}$, $1$, $3$ e $27$.
3. $Q(1.25) = 500 \cdot 2^{5/4} = 1000 \cdot 2^{1/4} \approx 1189$.
4. A sinistra dell'asse $y$ la base più piccola dà la curva più alta. Infatti $1.5^{-2} = \frac{4}{9} \approx 0.44$ e $5^{-2} = 0.04$, quindi $1.5^{-2}$ è maggiore.
:::

::: answer chk:expf-properties
1. La @prop:expf-left dà $3^{-n} < \frac{1}{2n}$, quindi $n = 500$ va bene. Poiché $3^7 = 2187 > 1000$, basta già $n = 7$.
2. Ogni valore di $5^x$ è positivo, quindi $-2$ non è un valore. Il valore 2 viene assunto per il @thm:expf-range, e una sola volta, poiché $5^x$ è iniettiva.
3. $3^2 = 9 < 20 < 27 = 3^3$, quindi la soluzione appartiene a $[2, 3]$. Poiché $3^{2.5} \approx 15.6 < 20$, appartiene a $[2.5, 3]$.
4. Decrescente, poiché $0.8 < 1$. La curva si avvicina all'asse $x$ a destra.
:::

::: answer chk:expf-moving
1. $3^h = 5$. Poiché $3 < 5 < 9$, $h$ è compreso tra 1 e 2.
2. L'asintoto è $y = -1$, l'immagine è $y > -1$ e l'intercetta verticale è $2^3 - 1 = 7$.
3. La simmetria rispetto all'asse $y$, poiché $\left(\frac{1}{4}\right)^x = 4^{-x}$. E la dilatazione orizzontale del fattore 2, poiché $2^x = 4^{x/2}$.
4. Il grafico di $\left(\frac{1}{2}\right)^x$ ribaltato rispetto all'asse $x$ e traslato verso l'alto di 1. L'asintoto è $y = 1$ a destra, l'immagine è $y < 1$ e interseca l'asse $x$ in $(0, 0)$.
:::

::: answer chk:expf-two-points
1. $a = 5$ e $b^2 = 9$, quindi $y = 5 \cdot 3^x$.
2. $b^2 = \frac{1}{4}$, quindi $b = \frac{1}{2}$ e $a = 1 \cdot 2^2 = 4$. La curva $y = 4 \cdot \left(\frac{1}{2}\right)^x$ mostra un decadimento.
3. $P(t) = 8000 \cdot 1.025^t$ e $P(10) \approx 10\,241$.
4. I rapporti sono tutti $1.2$, mentre le differenze crescono. Il modello $50 \cdot 1.2^t$ si adatta bene.
:::

::: answer chk:expf-vs-powers
1. $2^3 = 8 < 9$, mentre $32 > 25$, $64 > 36$ e $128 > 49$.
2. Il primo gradino è $81 > 64$. Per $n \ge 4$, $\frac{(n + 1)^3}{n^3} \le \left(\frac{5}{4}\right)^3 < 2 < 3$, quindi $3^{n + 1} = 3 \cdot 3^n > 3n^3 > (n + 1)^3$.
3. $c = 4^{1/2} = 2$.
4. $1.01^{1000} \approx 20\,959$, quindi $1000^2 = 1\,000\,000$ è maggiore.
:::

## Esercizi

::: solution exr:expf-which
(a) base 7, (c) base $\frac{1}{3}$, (d) base $\frac{1}{2}$, poiché $2^{-x} = \left(\frac{1}{2}\right)^x$, (e) base $\pi$. La potenza $x^7$ non è una funzione esponenziale, $(-3)^x$ non ha significato per la maggior parte degli $x$ e $1^x$ è costante.
:::

::: solution exr:expf-values
$f$ dà $\frac{1}{16}$, $\frac{1}{2}$, $1$, $2$ e $8$. Poiché $g(x) = 4^{-x} = f(-x)$, $g$ dà $16$, $2$, $1$, $\frac{1}{2}$ e $\frac{1}{8}$.
:::

::: solution exr:expf-moves
(a) $y = 3$, immagine $y > 3$, intercetta 4. (b) $y = 5$, immagine $y < 5$, intercetta 4. (c) $y = 0$, immagine $y < 0$, intercetta $-2$. (d) $y = -4$, immagine $y > -4$, intercetta $-3$.
:::

::: solution exr:expf-through
(a) $a = 3$ e $b^2 = 4$, quindi $y = 3 \cdot 2^x$. (b) $b^2 = \frac{2.5}{10} = \frac{1}{4}$, quindi $b = \frac{1}{2}$ e $a = 20$: $y = 20 \cdot \left(\frac{1}{2}\right)^x$. (c) $b^3 = 64$, quindi $b = 4$ e $a = \frac{1}{2} \cdot 4 = 2$: $y = 2 \cdot 4^x$.
:::

::: solution exr:expf-percent
(a) $P(t) = 400 \cdot 1.04^t$ e $P(5) \approx 486.66$. (b) $A(t) = 50 \cdot 0.94^t$ e $A(5) \approx 36.7$ $\text{km}^2$.
:::

::: solution exr:expf-tables
Nella riga $P$ ogni rapporto è $0.75$, quindi $P = 80 \cdot 0.75^t$. Nella riga $R$ ogni differenza è $-15$, quindi $R = 80 - 15t$.
:::

::: solution exr:expf-shift
(a) $8 \cdot 2^x = 2^3 \cdot 2^x = 2^{x + 3}$. (b) $3^{x - 2} = 3^{-2} \cdot 3^x = \frac{1}{9} \cdot 3^x$. (c) $4 \cdot 2^x = 2^{x + 2}$. Per il @thm:tr-horizontal, il grafico di $y = f(x + 2)$ è il grafico di $f$ traslato di 2 unità a sinistra.
:::

::: solution exr:expf-stretch
(a) $9^x = 3^{2x}$, quindi il grafico è quello di $y = f(2x)$ con $f(x) = 3^x$. Per il @thm:tr-horizontal-stretch, ogni punto $(p, q)$ va in $\left(\frac{p}{2}, q\right)$. (b) $8^x = 2^{3x}$: la compressione del fattore 3. (c) $\sqrt{2}^{\,x} = 2^{x/2}$: la dilatazione del fattore 2.
:::

::: solution exr:expf-gap
(a) $2^{-n} < \frac{1}{n}$, quindi $n = 1000$ va bene. Poiché $2^{10} = 1024 > 1000$ e $2^9 = 512 < 1000$, il più piccolo $n$ è 10. (b) $0.9^x = \left(\frac{10}{9}\right)^{-x}$ e $\frac{10}{9} - 1 = \frac{1}{9}$. Quindi per $x \ge n$ si ha $0.9^x \le \left(\frac{10}{9}\right)^{-n} < \frac{9}{n}$ e $n = 900$ va bene. Una calcolatrice dà $0.9^{43} \approx 0.0108$ e $0.9^{44} \approx 0.0097$, quindi il più piccolo $n$ è 44.
:::

::: solution exr:expf-halving
$2^3 = 8 < 10 < 16$. Poi $2^{3.5} \approx 11.3 > 10$ dà $[3, 3.5]$, $2^{3.25} \approx 9.51 < 10$ dà $[3.25, 3.5]$ e $2^{3.375} \approx 10.37 > 10$ dà $[3.25, 3.375]$. La soluzione è circa $3.32$.
:::

::: solution exr:expf-colony
$b^2 = \frac{4800}{1200} = 4$, quindi $b = 2$ e $a = \frac{1200}{2^3} = 150$. Il modello è $Q(t) = 150 \cdot 2^t$ e la colonia è iniziata con 150 cellule. $150 \cdot 2^t = 19\,200$ dà $2^t = 128 = 2^7$, quindi $t = 7$ ore.
:::

::: solution exr:expf-cube
Il primo gradino: $2^{10} = 1024 > 1000 = 10^3$. Il passo: sia $n \ge 10$ con $2^n > n^3$. Allora $\frac{(n + 1)^3}{n^3} = \left(1 + \frac{1}{n}\right)^3 \le 1.1^3 = 1.331 < 2$. Quindi $2^{n + 1} = 2 \cdot 2^n > 2n^3 > (n + 1)^3$.
:::

::: solution exr:expf-paper
$0.1 \cdot 2^x > 1000$ significa $2^x > 10^4$. Poiché $2^{13} = 8192$ e $2^{14} = 16\,384$, servono 14 pieghe. Per 100 km $= 10^8$ mm serve $2^x > 10^9$ e $2^{29} \approx 5.4 \cdot 10^8$ mentre $2^{30} \approx 1.07 \cdot 10^9$. Quindi servono 30 pieghe. Il modello dimentica che ogni piega dimezza la lunghezza del foglio. Presto il foglio sarebbe più spesso che lungo e non si potrebbe piegare.
:::

::: solution exr:expf-world
$b^{37} = 2$, quindi $b = 2^{1/37} \approx 1.0189$ e $P(t) = 2.5 \cdot 2^{t/37}$ miliardi. Per il 2022, $t = 72$ e $P(72) \approx 9.6$ miliardi. Il modello dà un valore troppo alto di circa il 20%. Il fattore di crescita della popolazione non è rimasto costante: è diminuito dopo gli anni Sessanta.
:::

::: hint exr:expf-three
Se la curva passa per i punti dati, entrambi i rapporti $\frac{y_2}{y_1}$ e $\frac{y_3}{y_2}$ sono uguali a $b^d$. Per il viceversa, prendi la curva per i primi due punti per il @thm:expf-two-points e calcola il suo valore in $x_3$.
:::

::: hint exr:expf-near-four
$1.6^4 = 6.5536 < 8$, quindi $2^{3/4} > 1.6$ e $2^{4.75} > 25.6$. Sull'intervallo, $2^x \ge 2^{4.75}$ e $x^2 \le 25$.
:::

::: hint exr:expf-slow
Prova con $N = 13$: $1.5^{13} \approx 194.6 > 169$, mentre $1.5^{12} \approx 129.7 < 144$. Per il passo, usa $\left(\frac{14}{13}\right)^2 < 1.17 < 1.5$.
:::
