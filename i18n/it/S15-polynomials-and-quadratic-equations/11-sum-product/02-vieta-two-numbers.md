---
title: "Due numeri dalla loro somma e dal loro prodotto"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/02-vieta-two-numbers.md
source_hash: "651484e3"
translator: agent
reviewed_by: ""
---

Le formule di Viète passano da un'equazione alla somma e al prodotto delle sue radici. In questa sezione facciamo il percorso inverso: da una somma e un prodotto ai numeri. Quindi rispondiamo alle domande dell'apertura del capitolo.

## Il teorema inverso

::: proposition prop:vieta-converse (Numeri con una data somma e un dato prodotto)
Siano $S$ e $P$ due numeri.

1. Se due numeri $u$ e $v$ soddisfano $u + v = S$ e $uv = P$, allora $u$ e $v$ sono le radici dell'equazione
$$ t^2 - St + P = 0. $$
2. Due numeri di questo tipo esistono esattamente quando $S^2 \ge 4P$. Allora sono
$$ \frac{S + \sqrt{S^2 - 4P}}{2} \quad \text{e} \quad \frac{S - \sqrt{S^2 - 4P}}{2}, $$
in un ordine o nell'altro.
:::

::: proof
1. Per ogni $t$,
$$ (t - u)(t - v) = t^2 - (u + v)t + uv = t^2 - St + P. $$
Quindi $t^2 - St + P = 0$ esattamente quando $(t - u)(t - v) = 0$, cioè quando $t = u$ oppure $t = v$.

2. L'equazione $t^2 - St + P = 0$ ha discriminante $S^2 - 4P$. Supponi che $S^2 < 4P$. Allora l'equazione non ha radici, quindi per la parte 1 i numeri $u$ e $v$ non esistono. Supponi invece che $S^2 \ge 4P$. Siano $u$ e $v$ le due radici date dalla formula risolutiva: sono i due numeri qui sopra. Per il @thm:vieta-formulas, $u + v = -\frac{-S}{1} = S$ e $uv = \frac{P}{1} = P$. Per la parte 1, ogni altra coppia con questa somma e questo prodotto è a sua volta la coppia delle radici, quindi è la stessa coppia, a parte l'ordine.
:::

La formula della proposizione è il metodo babilonese dell'apertura del capitolo. Scrivila come
$$ \frac{S}{2} + \sqrt{\left(\frac{S}{2}\right)^2 - P} \quad \text{e} \quad \frac{S}{2} - \sqrt{\left(\frac{S}{2}\right)^2 - P}. $$
Prendi la metà della somma, eleva al quadrato, sottrai il prodotto ed estrai la radice. I due numeri sono la metà della somma più e meno questa radice.

::: example ex:vieta-two-numbers
(a) Somma 10, prodotto 21. L'equazione $t^2 - 10t + 21 = 0$ ha radici $5 \pm \sqrt{25 - 21} = 5 \pm 2$. I numeri sono 7 e 3.

(b) Somma 10, prodotto 20. Le radici sono $5 \pm \sqrt{25 - 20} = 5 \pm \sqrt5$. I numeri sono $5 + \sqrt5$ e $5 - \sqrt5$. Non sono interi, quindi andando per tentativi con i numeri interi non li avremmo mai trovati.

(c) Somma 10, prodotto 26. Qui $S^2 = 100 < 104 = 4P$, quindi non esistono due numeri reali con questa somma e questo prodotto.
:::

La parte (c) è in accordo con il Capitolo 10. Due numeri di somma 10 hanno prodotto al massimo 25 (@prop:mm-square-largest). La @fig:vieta-rectangles mostra rettangoli con semiperimetro 10: le loro aree crescono quando la forma si avvicina al quadrato, e nessuna area supera 25.

::: figure fig:vieta-rectangles {fig=s15-vieta-rectangles width=1}
Rettangoli con semiperimetro 10 (la somma di base e altezza). Le aree sono 9, 16, 21, 24 e 25. Il quadrato ha l'area più grande, quindi nessun rettangolo di questo tipo ha area 26.
:::

## Il piano somma-prodotto

Ogni coppia $(S, P)$ è un punto di un piano. Per la @prop:vieta-converse, la coppia proviene da due numeri reali esattamente quando $P \le \frac{S^2}{4}$, cioè quando il punto sta sulla parabola $P = \frac{S^2}{4}$ o sotto di essa (@fig:vieta-sp-plane). Sulla parabola i due numeri sono uguali, $u = v = \frac{S}{2}$.

::: figure fig:vieta-sp-plane {fig=s15-vieta-sp-plane width=0.8}
Il piano delle somme $S$ e dei prodotti $P$. Le coppie sulla parabola $P = \frac{S^2}{4}$ o sotto di essa provengono da due numeri reali. Il punto $(10, 21)$ proviene da 3 e 7, e il punto $(10, 25)$ da 5 e 5. Il punto $(4, 8)$ sta sopra la parabola: nessuna coppia di numeri reali ha somma 4 e prodotto 8.
:::

## Risolvere a mente

Per un'equazione $x^2 + px + q = 0$, la @prop:vieta-converse dice: le radici sono i due numeri di somma $-p$ e prodotto $q$. Quando le radici sono numeri interi piccoli, spesso riesci a trovarle senza scrivere nulla.

::: example ex:vieta-mental
(a) $x^2 - 9x + 20 = 0$. Cerchiamo due numeri di somma 9 e prodotto 20. Sono 4 e 5.

(b) $x^2 + 2x - 35 = 0$. Cerchiamo la somma $-2$ e il prodotto $-35$. Il prodotto è negativo, quindi i numeri hanno segni diversi: $5$ e $-7$.

(c) $x^2 - 15x + 26 = 0$. La somma è 15 e il prodotto è 26: i numeri sono 2 e 13.
:::

Questa è la regola della somma e del prodotto del Capitolo 5, letta come enunciato sulle radici.

::: pitfall pit:vieta-sign-sum (Il segno della somma)
L'equazione con radici $u$ e $v$ è $t^2 - (u + v)t + uv = 0$, con il segno meno davanti alla somma. Per le radici $2$ e $5$ è $t^2 - 7t + 10 = 0$, non $t^2 + 7t + 10 = 0$. La seconda equazione ha radici $-2$ e $-5$.
:::

## Un'equazione con radici assegnate

La @prop:vieta-converse serve anche a scrivere un'equazione con radici assegnate. Calcola la somma $S$ e il prodotto $P$, e scrivi $t^2 - St + P = 0$. Moltiplica per un numero per eliminare le frazioni, se vuoi coefficienti interi.

::: example ex:vieta-given-roots
(a) Radici $2 + \sqrt3$ e $2 - \sqrt3$. La somma è 4 e il prodotto è $4 - 3 = 1$. L'equazione è $x^2 - 4x + 1 = 0$.

(b) Radici $\frac23$ e $-1$. La somma è $-\frac13$ e il prodotto è $-\frac23$. L'equazione $x^2 + \frac13 x - \frac23 = 0$, moltiplicata per 3, diventa $3x^2 + x - 2 = 0$.
:::

## La differenza e il prodotto

Il problema babilonese dell'@exr:vieta-babylon dà la differenza di due numeri, non la loro somma. Un rettangolo ha area 60 e il suo lato lungo è 7 più del lato corto. La @fig:vieta-babylon mostra il metodo dello scriba con le aree.

::: example ex:vieta-difference
Trova il lato lungo $l$ e il lato corto $w$ con $l - w = 7$ e $lw = 60$.

I numeri $l$ e $-w$ hanno somma $l - w = 7$ e prodotto $-lw = -60$. Per la @prop:vieta-converse sono le radici di $t^2 - 7t - 60 = 0$. Il discriminante è $49 + 240 = 289 = 17^2$, quindi le radici sono $\frac{7 \pm 17}{2}$, cioè $12$ e $-5$. Il lato lungo è $l = 12$ e il lato corto è $w = 5$.
:::

::: figure fig:vieta-babylon {fig=s15-vieta-babylon width=1}
(a) Un rettangolo di lato corto $w$ e lato lungo $w + 7$. Taglia la striscia in più, larga 7, in due metà larghe 3.5. (b) Sposta una metà in alto. La figura è un quadrato di lato $w + 3.5$ a cui manca, in un angolo, un quadrato di lato 3.5. Quindi $(w + 3.5)^2 = 60 + 12.25 = 72.25$ e $w + 3.5 = 8.5$.
:::

::: check chk:vieta-two-numbers
1. Trova due numeri con (a) somma 11 e prodotto 30 (b) somma $-3$ e prodotto $-10$ (c) somma 6 e prodotto 10.
2. Risolvi a mente: (a) $x^2 - 7x + 12 = 0$ (b) $x^2 + x - 20 = 0$ (c) $x^2 + 9x + 14 = 0$.
3. Scrivi un'equazione a coefficienti interi con radici $\frac12$ e $-\frac13$.
4. Un rettangolo ha perimetro 26 e area 40. Trova i suoi lati.
:::
