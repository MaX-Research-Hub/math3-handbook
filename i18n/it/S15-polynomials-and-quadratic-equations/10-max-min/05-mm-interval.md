---
title: Su un intervallo
source: content/S15-polynomials-and-quadratic-equations/10-max-min/05-mm-interval.md
source_hash: "49f19b2d"
translator: agent
reviewed_by: ""
---

Nei problemi reali la variabile spesso ha dei limiti. Una larghezza è compresa tra due valori, oppure un tempo tra l'inizio e la fine di un movimento. Allora il vertice può trovarsi fuori dai valori ammissibili, e la risposta cambia. Scriviamo $p \le x \le q$ per l'intervallo dei numeri da $p$ a $q$.

## Crescente e decrescente

Una parabola con concavità verso l'alto decresce a sinistra del vertice e cresce a destra. Cominciamo dalla dimostrazione di questo fatto.

::: proposition prop:mm-monotone (Decrescente, poi crescente)
Sia $a > 0$, sia $f(x) = ax^2 + bx + c$ e sia $h = -\frac{b}{2a}$.

1. Se $h \le x_1 < x_2$, allora $f(x_1) < f(x_2)$: a destra di $h$, la funzione cresce.
2. Se $x_1 < x_2 \le h$, allora $f(x_1) > f(x_2)$: a sinistra di $h$, la funzione decresce.
:::

::: proof
Scrivi $f(x) = a(x - h)^2 + k$. Allora
$$ f(x_2) - f(x_1) = a\left((x_2 - h)^2 - (x_1 - h)^2\right) = a(x_2 - x_1)(x_2 + x_1 - 2h). $$
Qui $a > 0$ e $x_2 - x_1 > 0$. Nella parte 1, $x_2 > h$ e $x_1 \ge h$, quindi $x_2 + x_1 - 2h > 0$, e la differenza è positiva. Nella parte 2, $x_1 < h$ e $x_2 \le h$, quindi $x_2 + x_1 - 2h < 0$, e la differenza è negativa.
:::

Per $a < 0$ i ruoli si scambiano: la funzione cresce a sinistra di $h$ e decresce a destra. Applica la @prop:mm-monotone a $-f$.

## Tre casi

::: theorem thm:mm-interval (Valori estremi su un intervallo)
Sia $a > 0$, sia $f(x) = ax^2 + bx + c$, sia $h = -\frac{b}{2a}$ e sia $p < q$. Sull'intervallo $p \le x \le q$:

1. Il valore minimo di $f$ è $f(h)$ se $p \le h \le q$, $f(p)$ se $h < p$ e $f(q)$ se $h > q$.
2. Il valore massimo di $f$ è il più grande tra i due numeri $f(p)$ e $f(q)$.
:::

::: proof
*Caso $h < p$.* L'intervallo intero si trova a destra di $h$. Per la @prop:mm-monotone, $f$ cresce lì, quindi $f(p) \le f(x) \le f(q)$ per $p \le x \le q$. Il minimo è $f(p)$ e il massimo è $f(q)$, che è il più grande.

*Caso $h > q$.* L'intervallo intero si trova a sinistra di $h$, e $f$ decresce lì. Il minimo è $f(q)$ e il massimo è $f(p)$, il più grande.

*Caso $p \le h \le q$.* Per il @thm:mm-quadratic-extreme, $f(x) \ge f(h)$ per ogni $x$, e $h$ è nell'intervallo. Quindi il minimo è $f(h)$. Per il massimo, sia $x$ nell'intervallo. Se $x \le h$, allora $f$ decresce su $p \le x \le h$, quindi $f(x) \le f(p)$. Se $x \ge h$, allora $f$ cresce su $h \le x \le q$, quindi $f(x) \le f(q)$. In entrambi i casi $f(x)$ è al massimo il più grande tra $f(p)$ e $f(q)$, e questo numero è un valore di $f$ sull'intervallo.
:::

Per $a < 0$, il massimo è $f(h)$ quando il vertice è nell'intervallo, e il minimo è il più piccolo tra $f(p)$ e $f(q)$.

::: example ex:mm-interval
Sia $f(x) = x^2 - 4x + 1$, con $h = 2$ e $f(2) = -3$ (@fig:mm-interval).

(a) Su $0 \le x \le 5$: il vertice è interno. Il minimo è $-3$, in $x = 2$. Gli estremi danno $f(0) = 1$ e $f(5) = 6$, quindi il massimo è $6$, in $x = 5$.

(b) Su $3 \le x \le 5$: il vertice è a sinistra. La funzione cresce, quindi il minimo è $f(3) = -2$ e il massimo è $f(5) = 6$.

(c) Su $-2 \le x \le 1$: il vertice è a destra. La funzione decresce, quindi il minimo è $f(1) = -2$ e il massimo è $f(-2) = 13$.
:::

::: figure fig:mm-interval {fig=s15-mm-interval width=1}
La funzione $y = x^2 - 4x + 1$ su tre intervalli, disegnata in tratto pieno; il resto della parabola è tratteggiato. (a) $0 \le x \le 5$: il punto più basso è il vertice. (b) $3 \le x \le 5$: il punto più basso è l'estremo sinistro. (c) $-2 \le x \le 1$: il punto più basso è l'estremo destro.
:::

::: pitfall pit:mm-vertex-outside
Il vertice dà il minimo su un intervallo solo quando è nell'intervallo. Controlla sempre dove si trova $h$ prima di usare $f(h)$.
:::

## Un muro corto

::: example ex:mm-wall
L'agricoltore dell'apertura del capitolo scopre che il muro del fienile è lungo solo 16 m. Qual è ora il recinto più grande?

Il lato lungo il muro non può essere più lungo del muro: $40 - 2x \le 16$, quindi $x \ge 12$. Inoltre $x < 20$. Il vertice $x = 10$ di $A(x) = -2x^2 + 40x$ si trova a sinistra dei valori ammissibili. Poiché $a < 0$, la funzione $A$ decresce a destra del vertice. Quindi l'area massima è all'estremo sinistro: $A(12) = 12 \cdot 16 = 192\ \text{m}^2$ (@fig:mm-wall).
:::

::: figure fig:mm-wall {fig=s15-mm-wall width=0.8}
L'area $A(x) = x(40 - 2x)$ del recinto, in tratto pieno sui valori ammissibili $12 \le x < 20$. Il vertice $(10, 200)$ è fuori da essi, e la più grande area ammissibile è $A(12) = 192$.
:::

## Il punto più vicino di una retta

::: example ex:mm-distance
Quale punto della retta $y = 10 - 2x$ è più vicino all'origine $O$?

Un punto della retta è $P = (x, 10 - 2x)$. Per il teorema di Pitagora, il quadrato della sua distanza da $O$ è
$$ d^2 = x^2 + (10 - 2x)^2 = 5x^2 - 40x + 100 = 5(x - 4)^2 + 20. $$
Il valore minimo di $d^2$ è $20$, in $x = 4$. Una distanza non è mai negativa, quindi il più piccolo $d^2$ dà il più piccolo $d$. Il punto più vicino è $(4, 2)$, e la sua distanza dall'origine è $\sqrt{20} = 2\sqrt5$ (@fig:mm-distance).
:::

::: figure fig:mm-distance {fig=s15-mm-distance width=0.7}
La retta $y = 10 - 2x$, l'origine $O$ e tre segmenti da $O$ a punti della retta. Il più breve va a $(4, 2)$ e ha lunghezza $2\sqrt5$. Incontra la retta ad angolo retto.
:::

La figura mostra che il segmento più breve incontra la retta ad angolo retto. La pendenza di $OP$ è $\frac{2}{4} = \frac12$, e la pendenza della retta è $-2$. Il loro prodotto è $-1$.

::: pitfall pit:mm-distance-square
Per trovare la distanza minima, minimizza il quadrato della distanza. Il quadrato non ha il segno di radice ed è una funzione quadratica. Questo funziona perché per $d \ge 0$ un $d^2$ più piccolo significa un $d$ più piccolo.
:::

::: check chk:mm-interval
1. Trova il valore massimo e il valore minimo di $x^2 - 2x - 3$ su (a) $-2 \le x \le 2$ (b) $2 \le x \le 4$.
2. Trova il valore massimo di $-x^2 + 6x$ su $0 \le x \le 2$.
3. Trova il punto della retta $y = x + 2$ più vicino all'origine.
:::
