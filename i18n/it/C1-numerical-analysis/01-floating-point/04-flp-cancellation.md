---
title: Cancellazione
source: content/C1-numerical-analysis/01-floating-point/04-flp-cancellation.md
source_hash: "a1616cb7"
translator: agent
reviewed_by: ""
---

Per $0 < x < 1$ la funzione $f(x) = (1 - \cos x)/x^2$ sta tra $1/2 - x^2/24$ e $1/2$. In doppia precisione con $x = 1.2 \cdot 10^{-8}$, il vero $\cos x = 1 - 7.2 \cdot 10^{-17}$ viene arrotondato a $1 - 2^{-53}$, e $2^{-53}/x^2$ dà $0.77098821\ldots$, senza una sola cifra corretta. Con $x = 10^{-8}$ la risposta è $0$. Ogni operazione aveva un errore relativo al massimo pari a $u$; il danno è arrivato da una sottrazione.

## Sottrarre numeri che contengono errori

Siano $\hat{x} = x(1 + \delta_1)$ e $\hat{y} = y(1 + \delta_2)$ approssimazioni di numeri reali $x \ne y$, con $\lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le \varepsilon$. Possono derivare da arrotondamenti o da calcoli precedenti. La differenza $\hat{x} - \hat{y}$, anche se viene calcolata esattamente, come promette il @lem:flp-sterbenz quando $\hat{x}$ e $\hat{y}$ sono vicini, ha errore relativo
$$ \frac{\lvert (\hat{x} - \hat{y}) - (x - y) \rvert}{\lvert x - y \rvert} = \frac{\lvert x \delta_1 - y \delta_2 \rvert}{\lvert x - y \rvert} \le \varepsilon \, \frac{\lvert x \rvert + \lvert y \rvert}{\lvert x - y \rvert} . $$ {#eq:flp-cancel}
Il fattore $(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$ è grande quando $x$ e $y$ sono vicini. La sottrazione non crea alcun errore, ma conserva gli errori assoluti di $\hat{x}$ e $\hat{y}$ mentre il risultato diventa piccolo.

::: definition def:flp-cancellation (Cancellazione catastrofica)
La sottrazione di due numeri approssimati $\hat{x}$ e $\hat{y}$ dello stesso segno con $\lvert x - y \rvert \ll \lvert x \rvert + \lvert y \rvert$ è una **cancellazione catastrofica** quando gli errori di $\hat{x}$ e $\hat{y}$ sono grandi rispetto a $x - y$. Allora le cifre più significative di $\hat{x}$ e $\hat{y}$ coincidono e si cancellano, e le cifre che restano sono per la maggior parte i vecchi errori.
:::

::: lean def:flp-cancellation
:::

Nell'esempio, $\operatorname{fl}(\cos x)$ ha errore $3.9 \cdot 10^{-17}$ e $1 - \cos x \approx 7.2 \cdot 10^{-17}$, quindi l'@eq:flp-cancel consente un errore relativo vicino a 1.

Un caso contrario: se $x$ e $y$ sono numeri esatti di $F$, allora $\varepsilon = 0$, e per il @lem:flp-sterbenz la loro differenza è esatta quando sono entro un fattore 2. Questa cancellazione è innocua: non si perde nulla. Ma $1.000001 - 1$ è sbagliato a partire circa dalla decima cifra, perché il dato $1.000001$ è stato arrotondato quando è stato letto.

## Riscrivere la formula

La cancellazione è una proprietà di una formula, non della funzione. L'identità $1 - \cos x = 2 \sin^2(x/2)$ dà
$$ \frac{1 - \cos x}{x^2} = \frac{2 \sin^2 (x/2)}{x^2} , $$ {#eq:flp-cos-stable}
con soli prodotti e quozienti a secondo membro. La @fig:flp-cancellation confronta le due formule.

::: figure fig:flp-cancellation {fig=c1-flp-cancellation width=0.9}
Il valore calcolato di $(1 - \cos x)/x^2$ (punti) e di $2 \sin^2(x/2)/x^2$ (in colore) in doppia precisione, per 400 valori di $x$ da $10^{-8.3}$ a $10^{-0.5}$ in scala logaritmica. La seconda formula ha errore relativo inferiore a $8u$ ovunque. La prima perde circa metà delle sue cifre a $x = 10^{-4}$, dà $0.77$ a $x = 1.2 \cdot 10^{-8}$, e dà $0$ sotto circa $10^{-8}$, dove $\cos x$ viene arrotondato a $1$.
:::

Ecco altre tre riscritture di uso comune. Per $x$ grande, $\sqrt{x + 1} - \sqrt{x} = 1/(\sqrt{x + 1} + \sqrt{x})$. Per $x$ piccolo, Go calcola $e^{x} - 1$ come `math.Expm1(x)` e $\log(1 + x)$ come `math.Log1p(x)`, con piena precisione relativa. Nessuna formula che parta da $1 + x$ può riuscirci, perché le cifre di $x$ che si perdono in $1 + x$ sono già sparite prima di chiamare $\log$.

## La formula risolutiva

Le radici di $ax^2 + bx + c$ con $b^2 > 4ac$ sono $(-b \pm \sqrt{b^2 - 4ac})/(2a)$. Quando $b^2 \gg 4\lvert ac \rvert$, con uno dei due segni si sottraggono numeri quasi uguali: la radice quadrata ha un errore vicino a $u \lvert b \rvert$, e la radice piccola è circa $\lvert c/b \rvert$, quindi il suo errore relativo può essere circa $u b^2 / \lvert ac \rvert$.

Per $x^2 + 10^{8} x + 1$ la radice piccola è $-1.0000000000000001 \cdot 10^{-8}$ a 17 cifre. La formula scolastica dà $-7.450580596923828 \cdot 10^{-9}$, sbagliata del 25 per cento. Il rimedio usa il segno di $b$: la formula
$$ q = -\frac{b + \operatorname{sign}(b) \sqrt{b^2 - 4ac}}{2} $$ {#eq:flp-q}
somma due numeri dello stesso segno, e le radici sono $x_1 = q/a$ e $x_2 = c/q$, perché $x_1 x_2 = c/a$.

```go file=examples/C1/floating/cancel.go region=quadratic
d := math.Sqrt(b*b - 4*a*c)
q := -(b + math.Copysign(d, b)) / 2 // b and sign(b) d have one sign
if q == 0 {                         // b = 0 and c = 0: a double root 0
    return 0, 0
}
return q / a, c / q // x1 x2 = c/a gives the second root
```

::: proposition prop:flp-quadratic-stable (La formula risolutiva stabile)
Siano $a$, $b \ne 0$ e $c$ numeri di $F$ con $b^2 > 4ac$, e sia il discriminante calcolato $d(1 + \epsilon)$ con $d = b^2 - 4ac$ e $\lvert \epsilon \rvert \le \epsilon_d < 1$. Nel modello standard, le radici calcolate con l'@eq:flp-q soddisfano
$$ \hat{x}_i = x_i (1 + \rho_i) , \qquad \lvert \rho_i \rvert \le \frac{\epsilon_d}{2} + 3u + O(u^2 + \epsilon_d^2) , \quad i = 1, 2 . $$
:::

::: proof
La radice quadrata calcolata è $\sqrt{d (1 + \epsilon)} \, (1 + \delta_1) = \sqrt{d} \, (1 + \eta)$ con $\lvert \eta \rvert \le \epsilon_d/2 + u + O(u^2 + \epsilon_d^2)$, poiché $\sqrt{1 + \epsilon} = 1 + \epsilon/2 + O(\epsilon^2)$. I numeri $b$ e $\operatorname{sign}(b) \sqrt{d}$ hanno lo stesso segno, quindi la somma nell'@eq:flp-q ha valore assoluto $\lvert b \rvert + \sqrt{d}$, e la somma calcolata è
$$ \bigl( \lvert b \rvert + \sqrt{d} (1 + \eta) \bigr)(1 + \delta_2) = \bigl( \lvert b \rvert + \sqrt{d} \bigr) \Bigl( 1 + \frac{\sqrt{d}}{\lvert b \rvert + \sqrt{d}} \, \eta \Bigr) (1 + \delta_2) $$
a meno del suo segno. La frazione è al massimo 1. La divisione per 2 è esatta, quindi $\hat{q} = q(1 + \rho)$ con $\lvert \rho \rvert \le \epsilon_d/2 + 2u + O(u^2 + \epsilon_d^2)$. Allora $\hat{x}_1 = (q/a)(1 + \rho)(1 + \delta_3)$ e $\hat{x}_2 = (c/q)(1 + \delta_4)/(1 + \rho)$, ed entrambi gli errori relativi sono al massimo $\epsilon_d/2 + 3u$ al primo ordine.
:::

::: lean prop:flp-quadratic-stable
:::

Quando $ac \le 0$ il discriminante somma due termini non negativi e $\epsilon_d \le 2u + u^2$. Quando $0 < 4ac \le b^2/2$, l'@eq:flp-cancel dà $\epsilon_d \le 4u$ al primo ordine. Quindi le radici hanno errori relativi al massimo di circa $5u$. Solo quando $b^2 \approx 4ac$ c'è cancellazione nel discriminante; le radici sono allora vicine a una radice doppia, dove ogni metodo perde cifre (@sec:flp-conditioning). La @fig:flp-quadratic mostra entrambe le formule per $x^2 + bx + 1$.

::: figure fig:flp-quadratic {fig=c1-flp-quadratic width=0.9}
L'errore relativo della radice piccola di $x^2 + bx + 1$ in doppia precisione, per $b$ da $10$ a $10^{9}$, entrambi gli assi in potenze di dieci. La formula scolastica (punti) ha un errore che cresce come $b^2 u$ (tratteggiata) e raggiunge 1 vicino a $b = 10^{8}$. La formula stabile, l'@eq:flp-q (in colore), resta sotto $2u$. Gli errori sotto $10^{-17}$ sono disegnati a $10^{-17}$.
:::

L'esempio Go stampa la radice piccola scolastica e quella stabile per $b = 10^{8}$:

```text
-7.450580596923828e-09 -1e-08
```

## La varianza

La cancellazione si nasconde anche in formule dall'aspetto innocuo. La varianza campionaria di $x_1, \dots, x_n$ con media $m$ è
$$ s^2 = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_i - m)^2 = \frac{1}{n - 1} \Bigl( \sum_{i = 1}^{n} x_i^2 - n m^2 \Bigr) . $$ {#eq:flp-variance}
La seconda forma richiede una sola passata sui dati, ma sottrae due numeri grandi:

```go file=examples/C1/floating/cancel.go region=variance-one-pass
s, q := 0.0, 0.0 // the sums of x_i and of x_i^2
for _, xi := range x {
    s += xi
    q += float64(xi * xi)
}
n := float64(len(x))
m := s / n
return (q - float64(n*m*m)) / (n - 1) // two large numbers, nearly equal
```

La forma a due passate sottrae prima la media e somma i quadrati di differenze piccole con errori piccoli.

```go file=examples/C1/floating/cancel.go region=variance-two-pass
n := float64(len(x))
m := SumRecursive(x) / n
q := 0.0
for _, xi := range x {
    d := xi - m // small numbers, computed with a small error
    q += float64(d * d)
}
return q / (n - 1)
```

Per i dati $c + 4$, $c + 7$, $c + 13$, $c + 16$ la varianza è $30$. Il programma Go stampa i valori a una e a due passate per $c = 10^{8}$ e $c = 10^{9}$:

```text
29.333333333333332 30
-170.66666666666666 30
```

Per $c = 10^{9}$ la somma dei quadrati è vicina a $4 \cdot 10^{18}$, dove la distanza tra due numeri vicini è $512$, più grande della differenza $90$ che dovrebbe restare. La formula a una passata è un cattivo algoritmo per un problema innocuo.

::: pitfall pit:flp-hidden-cancel
Non cercare solo un segno meno. C'è cancellazione anche in una somma di termini con segni diversi, come nella serie $e^{-x} = \sum_k (-x)^k / k!$ per $x = 20$. I suoi termini raggiungono $4.3 \cdot 10^{7}$, quindi la somma porta errori vicini a $10^{-8}$, mentre $e^{-20} \approx 2.1 \cdot 10^{-9}$. Calcola invece $1/e^{20}$.
:::

::: check chk:flp-cancellation
1. Riscrivi $\sqrt{x^2 + 1} - x$ per $x > 0$ grande in modo da evitare la cancellazione.
2. Trova il fattore $(\lvert x \rvert + \lvert y \rvert)/\lvert x - y \rvert$ dell'@eq:flp-cancel per $x = 1$ e $y = \cos 10^{-4}$.
3. Per quale segno di $b$ la formula scolastica perde la radice $(-b + \sqrt{b^2 - 4ac})/(2a)$?
:::
