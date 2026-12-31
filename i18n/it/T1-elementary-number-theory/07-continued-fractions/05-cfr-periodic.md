---
title: Irrazionali quadratici
source: content/T1-elementary-number-theory/07-continued-fractions/05-cfr-periodic.md
source_hash: "5601600f"
translator: agent
reviewed_by: ""
---

Gli sviluppi di $\varphi$ e di $\sqrt 2$ sono periodici. Questa sezione mostra che gli sviluppi periodici sono esattamente quelli delle radici irrazionali delle equazioni di secondo grado.

::: definition def:cfr-quadratic-irrational (Irrazionale quadratico)
Un **irrazionale quadratico** è un numero reale irrazionale $x$ tale che $A x^2 + B x + C = 0$ per alcuni interi $A$, $B$, $C$, non tutti nulli. Equivalentemente, $x = (P + \sqrt d)/Q$ con interi $P$ e $Q \neq 0$ e un intero $d > 0$ non quadrato. Il suo coniugato è $x' = (P - \sqrt d)/Q$.
:::

Le due forme coincidono per la formula risolutiva delle equazioni di secondo grado. Le somme, i prodotti e i quozienti di numeri $r + s\sqrt d$ con $r$ e $s$ razionali hanno la stessa forma, e la coniugazione li rispetta. Quindi $(ax + b)/(cx + e)$ è un irrazionale quadratico per ogni irrazionale quadratico $x$ e interi con $ae - bc \neq 0$.

Uno sviluppo è una **frazione continua periodica** se esistono $m \geq 0$ e $k \geq 1$ tali che $a_{n+k} = a_n$ per ogni $n \geq m$. Scrivi $[a_0; \dots, a_{m-1}, \overline{a_m, \dots, a_{m+k-1}}]$, e il più piccolo $k$ con questa proprietà è la lunghezza del periodo. Lo sviluppo è puramente periodico se $m = 0$. Per esempio $\sqrt 2 = [1; \overline{2}]$ e $\varphi = [\overline{1}]$.

::: proposition prop:cfr-euler-periodic (Gli sviluppi periodici sono quadratici)
Se lo sviluppo di $x$ è periodico, allora $x$ è un irrazionale quadratico.
:::

::: proof
Lo sviluppo è infinito, quindi $x$ è irrazionale. Sia $y = x_m = [\overline{a_m, \dots, a_{m+k-1}}]$. Allora $y = [a_m; \dots, a_{m+k-1}, y]$. Per il @thm:cfr-recurrence, $y = (y P + P')/(y Q + Q')$ con interi $P, P', Q, Q'$ e $Q > 0$. Quindi $Q y^2 + (Q' - P) y - P' = 0$, e $y$ è un irrazionale quadratico. Ancora per il @thm:cfr-recurrence, $x = (y p_{m-1} + p_{m-2})/(y q_{m-1} + q_{m-2})$, e il determinante di questi coefficienti è $\pm 1$. Quindi anche $x$ è un irrazionale quadratico.
:::

## Il teorema di Lagrange

Il viceversa è più difficile. La sua dimostrazione calcola lo sviluppo usando solo interi. Moltiplicando numeratore e denominatore di $(P + \sqrt D)/Q$ per $|Q|$ si ottiene la forma $x = (P_0 + \sqrt d)/Q_0$ con $Q_0 \mid d - P_0^2$, dove $d = D Q^2$.

::: proposition prop:cfr-sqrt-algorithm (Lo sviluppo con interi)
Sia $x = (P_0 + \sqrt d)/Q_0$ con interi, $d > 0$ non quadrato, $Q_0 \neq 0$ e $Q_0 \mid d - P_0^2$. Definisci
$$
a_k = \left\lfloor \frac{P_k + \sqrt d}{Q_k} \right\rfloor, \qquad P_{k+1} = a_k Q_k - P_k, \qquad Q_{k+1} = \frac{d - P_{k+1}^2}{Q_k} .
$$
Allora $P_k$ e $Q_k$ sono interi con $Q_k \neq 0$ e $Q_k \mid d - P_k^2$, e $x_k = (P_k + \sqrt d)/Q_k$ sono i quozienti completi di $x$. Se $Q_k > 0$, allora $a_k = \lfloor (P_k + \lfloor \sqrt d \rfloor)/Q_k \rfloor$.
:::

::: proof
Supponi che l'enunciato valga per $k$. Allora $P_{k+1} \equiv -P_k \pmod{Q_k}$, quindi $d - P_{k+1}^2 \equiv d - P_k^2 \equiv 0 \pmod{Q_k}$, e $Q_{k+1}$ è un intero. Non è 0, poiché $d$ non è un quadrato. Divide $d - P_{k+1}^2 = Q_k Q_{k+1}$. Inoltre,
$$
\frac{1}{x_k - a_k} = \frac{Q_k}{\sqrt d - P_{k+1}} = \frac{Q_k (\sqrt d + P_{k+1})}{d - P_{k+1}^2} = \frac{P_{k+1} + \sqrt d}{Q_{k+1}} .
$$
Per l'ultimo enunciato, sia $r = \lfloor \sqrt d \rfloor$, quindi $r < \sqrt d < r + 1$. Un intero $j$ con $(P_k + r)/Q_k < j \leq (P_k + \sqrt d)/Q_k$ darebbe un intero $j Q_k$ strettamente compreso tra $P_k + r$ e $P_k + r + 1$.
:::

::: theorem thm:cfr-lagrange-periodic (Teorema di Lagrange)
Lo sviluppo di ogni irrazionale quadratico è periodico.
:::

::: proof
Scrivi $x = (P_0 + \sqrt d)/Q_0$ come nella @prop:cfr-sqrt-algorithm. Coniugando $x = [a_0; \dots, a_{k-1}, x_k]$ ottieni $x' = (x_k' p_{k-1} + p_{k-2})/(x_k' q_{k-1} + q_{k-2})$. Risolvendo rispetto a $x_k'$,
$$
x_k' = -\frac{q_{k-2}}{q_{k-1}} \cdot \frac{x' - p_{k-2}/q_{k-2}}{x' - p_{k-1}/q_{k-1}} .
$$
Quando $k \to \infty$, tutte e due le convergenti tendono a $x \neq x'$, quindi la frazione finale tende a 1. Quindi $x_k' < 0$ per ogni $k$ sufficientemente grande. Per questi $k$ si ha $x_k > 1 > 0 > x_k'$. Inoltre $x_k - x_k' = 2\sqrt d/Q_k > 0$ dà $Q_k > 0$. Anche $x_k x_k' = (P_k^2 - d)/Q_k^2 < 0$ dà $|P_k| < \sqrt d$. E $Q_k \leq Q_k Q_{k+1} = d - P_{k+1}^2 \leq d$. Quindi le coppie $(P_k, Q_k)$ per $k$ sufficientemente grande assumono solo un numero finito di valori, e qualche coppia si ripete: $(P_j, Q_j) = (P_{j+l}, Q_{j+l})$ con $l \geq 1$. Allora $x_j = x_{j+l}$, e poiché ogni quoziente completo determina tutti i successivi, $a_{n+l} = a_n$ per ogni $n \geq j$.
:::

Eulero dimostrò nel 1737 che gli sviluppi periodici risolvono equazioni di secondo grado [@euler1744], e Lagrange dimostrò il viceversa nel 1770 [@lagrange1770a].

## Sviluppi puramente periodici

Quali irrazionali quadratici hanno sviluppi puramente periodici? Chiama $x$ ridotto se $x > 1$ e $-1 < x' < 0$. Galois rispose alla domanda nel suo primo articolo, del 1829 [@galois1829].

::: proposition prop:cfr-galois (Teorema di Galois)
Un irrazionale quadratico $x$ ha uno sviluppo puramente periodico se e solo se è ridotto. Inoltre, se $x = [\overline{a_0; a_1, \dots, a_{k-1}}]$, il numero $-1/x'$ ha il periodo invertito $[\overline{a_{k-1}; \dots, a_1, a_0}]$.
:::

La dimostrazione è nell'@exr:cfr-galois. La @fig:cfr-reduced mostra i numeri ridotti come una striscia nel piano $(x, x')$.

::: figure fig:cfr-reduced {fig=t1-cfr-reduced width=0.95}
Gli irrazionali quadratici $x$ nei punti $(x, x')$. Quelli puramente periodici, come $\varphi$, $1 + \sqrt 2$ e $2 + \sqrt 7$, stanno nella striscia ombreggiata $x > 1$, $-1 < x' < 0$. I numeri $\sqrt 2$, $\sqrt 7$, $2 + \sqrt 3$ e $\sqrt{13}/2$ stanno all'esterno, e i loro sviluppi sono periodici solo a partire da $a_1$.
:::

## La radice quadrata di $d$

Sia $d > 0$ non quadrato e sia $a_0 = \lfloor \sqrt d \rfloor$. Il numero $a_0 + \sqrt d$ è ridotto, poiché il suo coniugato $a_0 - \sqrt d$ appartiene a $(-1, 0)$. Per il teorema di Galois è puramente periodico, e il suo primo quoziente parziale è $2a_0$. Sottraendo $a_0$ si ottiene
$$
\sqrt d = [a_0; \overline{a_1, a_2, \dots, a_{k-1}, 2a_0}] .
$$
Qui $-1/(a_0 - \sqrt d) = 1/(\sqrt d - a_0) = x_1 = [\overline{a_1; \dots, a_{k-1}, 2a_0}]$, e per il teorema di Galois è uguale a $[\overline{a_{k-1}; \dots, a_1, 2a_0}]$. Confrontando i due sviluppi, $(a_1, \dots, a_{k-1})$ è uguale se letto al contrario. La ricorrenza della @prop:cfr-sqrt-algorithm parte con $P_0 = 0$ e $Q_0 = 1$, e il periodo termina al primo $k \geq 1$ con $Q_k = 1$, dove $a_k = 2a_0$. La funzione Go `Sqrt` usa solo interi:

```go file=examples/T1/contfrac/contfrac.go region=sqrt
// Sqrt returns a_0 and one period of the expansion of the square root of d,
// for d > 0 not a square, by the recurrence m' = d_k a_k - m,
// d' = (d - m'^2)/d_k, a' = floor((a_0 + m')/d'), in integers only. The
// period ends at the first partial quotient 2 a_0.
func Sqrt(d int64) (int64, []int64) {
    a0 := int64(math.Sqrt(float64(d)))
    for a0*a0 > d {
        a0--
    }
    for (a0+1)*(a0+1) <= d {
        a0++
    }
    if a0*a0 == d {
        return a0, nil
    }
    var period []int64
    m, dk, a := int64(0), int64(1), a0
    for a != 2*a0 {
        m = dk*a - m
        dk = (d - m*m) / dk
        a = (a0 + m) / dk
        period = append(period, a)
    }
    return a0, period
}
```

dà $\sqrt 3 = [1; \overline{1, 2}]$, $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$, $\sqrt{13} = [3; \overline{1, 1, 1, 1, 6}]$, $\sqrt{19} = [4; \overline{2, 1, 3, 1, 2, 8}]$ e $\sqrt{61} = [7; \overline{1, 4, 3, 1, 2, 2, 1, 3, 4, 1, 14}]$. La @fig:cfr-sqrt-periods mostra le lunghezze dei periodi. I test verificano per $d \leq 1000$ che ogni periodo è un palindromo prima di $2a_0$, e che la convergente $p_{k-1}/q_{k-1}$ alla fine del primo periodo soddisfa $p_{k-1}^2 - d q_{k-1}^2 = (-1)^k$. Il Capitolo 8 dimostra questo fatto e e lo usa per risolvere l'equazione di Pell.

::: figure fig:cfr-sqrt-periods {fig=t1-cfr-sqrt-periods width=0.95}
La lunghezza $k$ del periodo di $\sqrt d$ per i $d \leq 200$ non quadrati. Le lunghezze dispari sono arancioni, quelle pari sono blu. Il periodo più lungo è 22, per $d = 166$; il periodo per $d = 61$ ha lunghezza 11.
:::

::: check chk:cfr-periodic
1. Trova il valore di $[\overline{2; 1}]$ sotto la forma $(P + \sqrt d)/Q$.
2. Esegui la ricorrenza della @prop:cfr-sqrt-algorithm per $\sqrt{14}$.
3. $(1 + \sqrt{13})/2$ è ridotto? Che cosa dice il teorema di Galois sul suo sviluppo?
:::
