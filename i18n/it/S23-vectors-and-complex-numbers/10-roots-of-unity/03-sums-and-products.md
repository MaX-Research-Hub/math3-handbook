---
title: Somme e prodotti delle radici dell'unità
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/03-sums-and-products.md
source_hash: "8fcd11be"
translator: agent
reviewed_by: ""
---

Disegna le cinque radici quinte dell'unità come frecce da $0$, e sommale come vettori, mettendole una in coda all'altra. Il cammino finisce dove è iniziato (@fig:unity-sum-zero). Quindi la somma dei cinque numeri è $0$. Lo stesso vale per ogni $n \ge 2$.

::: figure fig:unity-sum-zero {fig=s23-unity-sum-zero width=0.75}
(a) Le radici quinte dell'unità come frecce da $0$. (b) Le stesse frecce, una in coda all'altra. Ciascuna freccia è quella che la precede ruotata di $72^\circ$, il percorso è un pentagono regolare, e si chiude in $0$.
:::

::: theorem thm:uni-sum-zero (La somma delle radici dell'unità è zero)
Sia $n \ge 2$, e sia $\omega$ come nell'@eq:uni-omega. Allora
$$ 1 + \omega + \omega^2 + \dots + \omega^{n - 1} = 0. $$ {#eq:uni-sum-zero}
:::

::: proof
Sia $S$ la somma. Moltiplichiamola per $\omega$:
$$ \omega S = \omega + \omega^2 + \dots + \omega^{n - 1} + \omega^n = \omega + \omega^2 + \dots + \omega^{n - 1} + 1 = S, $$
perché $\omega^n = 1$. Quindi $(\omega - 1)\,S = 0$. L'angolo di $\omega$ è $\frac{2\pi}{n}$, che sta strettamente tra $0$ e $2\pi$ per $n \ge 2$, quindi $\omega \ne 1$. Un prodotto di due numeri complessi è $0$ solo quando uno di essi è $0$, perché $|uv| = |u|\,|v|$. Quindi $S = 0$.
:::

::: lean thm:uni-sum-zero
:::

La dimostrazione si può disegnare. La moltiplicazione per $\omega$ trasforma l'intero insieme delle radici in sé stesso, quindi trasforma la somma $S$ in sé stessa. Una rotazione attorno a $0$ di un angolo strettamente tra $0$ e $2\pi$ sposta ogni punto tranne $0$. Quindi $S = 0$.

La parte reale e la parte immaginaria dell'@eq:uni-sum-zero danno due somme di coseni e seni:
$$ \sum_{k = 0}^{n - 1} \cos\frac{2\pi k}{n} = 0, \qquad \sum_{k = 0}^{n - 1} \sin\frac{2\pi k}{n} = 0 \qquad (n \ge 2). $$
Per $n = 3$ la prima diventa $1 - \frac{1}{2} - \frac{1}{2} = 0$.

Lo stesso ragionamento vale per somme di potenze di $\omega$ con un passo fisso.

::: proposition prop:uni-power-sums (Somme di potenze)
Sia $n \ge 1$ e sia $m$ un intero. Allora
$$ 1 + \omega^m + \omega^{2m} + \dots + \omega^{(n - 1)m} = \begin{cases} n & \text{se } n \text{ divide } m, \\ 0 & \text{altrimenti.} \end{cases} $$
:::

::: proof
Sia $\zeta = \omega^m$. Se $n$ divide $m$, allora $\zeta = 1$ per la @prop:uni-powers, e ciascuno degli $n$ termini è $1$. Altrimenti $\zeta \ne 1$ e $\zeta^n = (\omega^n)^m = 1$. Come nella dimostrazione del @thm:uni-sum-zero, la somma $S$ soddisfa $\zeta S = S$, quindi $S = 0$.
:::

::: lean prop:uni-power-sums
:::

::: example ex:uni-cos72
Calcoliamo il valore esatto di $\cos 72^\circ$.

Prendiamo $n = 5$, quindi $\omega = \cos 72^\circ + i\sin 72^\circ$. Accoppiamo ogni radice con il suo coniugato, $\overline{\omega} = \omega^4$ e $\overline{\omega^2} = \omega^3$, e sia
$$ a = \omega + \omega^4 = 2\cos 72^\circ, \qquad b = \omega^2 + \omega^3 = 2\cos 144^\circ. $$
Per il @thm:uni-sum-zero, $1 + a + b = 0$, quindi $a + b = -1$. Moltiplichiamo e usiamo $\omega^5 = 1$:
$$ ab = \omega^3 + \omega^4 + \omega^6 + \omega^7 = \omega^3 + \omega^4 + \omega + \omega^2 = -1. $$
Quindi $a$ e $b$ sono le due radici di $t^2 + t - 1 = 0$, che sono $\frac{-1 \pm \sqrt{5}}{2}$. Poiché $72^\circ < 90^\circ$, si ha $a > 0$ (@fig:unity-cos72). Quindi $a = \frac{\sqrt{5} - 1}{2}$, e
$$ \cos 72^\circ = \frac{\sqrt{5} - 1}{4} \approx 0.309. $$ {#eq:uni-cos72}
:::

::: figure fig:unity-cos72 {fig=s23-unity-cos72 width=0.55}
Le somme $a = \omega + \omega^4$ e $b = \omega^2 + \omega^3$ di radici quinte dell'unità coniugate stanno sull'asse reale. Con $a + b = -1$ e $ab = -1$ sono le radici di $t^2 + t - 1 = 0$, quindi $a \approx 0.618$ e $b \approx -1.618$.
:::

## Il prodotto delle radici

::: proposition prop:uni-product (Il prodotto delle radici n-esime dell'unità)
Sia $n \ge 1$. Il prodotto delle $n$ diverse radici $n$-esime dell'unità è $(-1)^{n - 1}$.
:::

::: proof
Per il @thm:uni-roots-of-unity il prodotto è $\omega^0\,\omega^1 \cdots \omega^{n - 1} = \omega^{0 + 1 + \dots + (n - 1)} = \omega^{n(n - 1)/2}$. Se $n$ è dispari, $\frac{n - 1}{2}$ è un numero intero e $\omega^{n(n - 1)/2} = (\omega^n)^{(n - 1)/2} = 1 = (-1)^{n - 1}$. Se $n$ è pari, $\omega^{n/2} = \cos\pi + i\sin\pi = -1$, e $\omega^{n(n - 1)/2} = (\omega^{n/2})^{n - 1} = (-1)^{n - 1}$.
:::

::: lean prop:uni-product
:::

Per $n = 4$: $1 \cdot i \cdot (-1) \cdot (-i) = i^2 = -1 = (-1)^3$. Una seconda dimostrazione accoppia ogni radice $z$ non reale con il suo coniugato: $z\,\overline{z} = |z|^2 = 1$. Ciò che resta è il prodotto delle radici reali, $1$ per $n$ dispari e $1 \cdot (-1) = -1$ per $n$ pari.

## Radici primitive dell'unità

Le radici quarte dell'unità sono $1, i, -1, -i$. Le potenze di $i$ sono $i, -1, -i, 1$: tutte e quattro. Le potenze di $-1$ sono solo $-1$ e $1$. Quindi le potenze di alcune radici dell'unità danno tutte le altre, e quelle di altre no.

::: definition def:uni-primitive (Radice primitiva dell'unità)
Sia $n \ge 1$. Una radice $n$-esima dell'unità $\zeta$ è **primitiva** se $\zeta^m \ne 1$ per $m = 1, 2, \dots, n - 1$. Quindi $n$ è il più piccolo esponente positivo per cui la potenza di $\zeta$ è $1$.
:::

::: lean def:uni-primitive
:::

Il numero $i$ è una radice quarta primitiva dell'unità, mentre $-1$ non lo è, perché $(-1)^2 = 1$. Il numero $\omega$ dell'@eq:uni-omega è una radice $n$-esima primitiva dell'unità, perché le sue potenze $\omega, \omega^2, \dots, \omega^{n - 1}$ hanno gli angoli $\frac{2\pi}{n}, \dots, \frac{2\pi(n - 1)}{n}$, e nessuna è $1$.

::: proposition prop:uni-primitive (Radici primitive)
Sia $n \ge 1$.

1. Se $\zeta$ è una radice $n$-esima primitiva dell'unità, allora $1, \zeta, \zeta^2, \dots, \zeta^{n - 1}$ sono tutte le radici $n$-esime dell'unità, ciascuna una sola volta.
2. Per $0 \le k \le n - 1$, la radice $\omega^k$ è primitiva esattamente quando $k$ e $n$ non hanno fattori comuni maggiori di $1$.
:::

::: proof
1. Ogni potenza $\zeta^j$ è una radice $n$-esima dell'unità, perché $(\zeta^j)^n = (\zeta^n)^j = 1$. Supponiamo $\zeta^j = \zeta^l$ con $0 \le j < l \le n - 1$. Allora $\zeta^{l - j} = 1$ con $0 < l - j < n$, il che non è possibile per una radice primitiva. Quindi le $n$ potenze sono tutte diverse. Le radici dell'unità sono solo $n$ (@thm:uni-roots-of-unity), quindi le potenze sono proprio tutte le radici.

2. Per la @prop:uni-powers, $(\omega^k)^m = \omega^{km}$ è $1$ esattamente quando $n$ divide $km$. Sia $d$ il massimo comun divisore di $k$ e $n$. Se $d > 1$, prendiamo $m = \frac{n}{d}$. Allora $1 \le m < n$ e $km = \frac{k}{d}\,n$ è un multiplo di $n$, quindi $\omega^k$ non è primitiva. Se $d = 1$ e $n$ divide $km$, allora $n$ divide $m$. Questo è un fatto dell'aritmetica dei numeri interi: un numero che divide un prodotto e non ha divisori comuni con un fattore divide l'altro fattore. Quindi il più piccolo $m \ge 1$ tale che $(\omega^k)^m = 1$ è $m = n$, e $\omega^k$ è primitiva. La @fig:unity-primitive mostra entrambi i casi per $n = 12$.
:::

::: lean prop:uni-primitive
:::

::: figure fig:unity-primitive {fig=s23-unity-primitive width=1.0}
Le radici dodicesime dell'unità. (a) Quelle primitive sono $\omega$, $\omega^5$, $\omega^7$ e $\omega^{11}$, poiché $1$, $5$, $7$ e $11$ non hanno divisori comuni con $12$. (b) Le potenze di $\omega^5$ passano per tutti e dodici i punti. (c) Le potenze di $\omega^4$ ne toccano solo tre, perché $(\omega^4)^3 = 1$.
:::

Nella @fig:unity-primitive (c), $\omega^4$ è una radice dodicesima dell'unità, ma è anche una radice cubica primitiva dell'unità. Ogni radice $n$-esima dell'unità è una radice $d$-esima primitiva dell'unità per esattamente un numero $d$, e $d$ divide $n$ (@exr:uni-order-divides).

::: check chk:uni-sums
1. Calcola $1 + i + i^2 + \dots + i^{99}$.
2. Elenca le radici ottave primitive dell'unità nella forma $a + bi$.
3. Calcola il prodotto delle tre radici cubiche dell'unità in due modi.
:::
