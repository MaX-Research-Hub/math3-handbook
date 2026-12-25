---
title: Radici e coefficienti
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/04-roots-and-coefficients.md
source_hash: "082cfdc9"
translator: agent
reviewed_by: ""
---

Nei volumi precedenti hai incontrato la somma e il prodotto delle radici di un'equazione di secondo grado. La scomposizione dell'@eq:fta-linear-factors dà le stesse regole per ogni grado, e in $\mathbb{C}$ valgono senza eccezioni.

## Equazioni di secondo e di terzo grado

Moltiplichiamo due fattori:
$$ (z - z_1)(z - z_2) = z^2 - (z_1 + z_2)\,z + z_1 z_2. $$
Quindi per $z^2 + bz + c = (z - z_1)(z - z_2)$ basta confrontare i coefficienti: $z_1 + z_2 = -b$ e $z_1 z_2 = c$. Nell'@ex:fta-quadratic le radici $2 + i$ e $-i$ hanno somma $2$ e prodotto $(2 + i)(-i) = 1 - 2i$, e il polinomio è $z^2 - 2z + (1 - 2i)$.

Con tre fattori, moltiplichiamo ancora una volta:
$$ (z - z_1)(z - z_2)(z - z_3) = z^3 - (z_1 + z_2 + z_3)\,z^2 + (z_1 z_2 + z_1 z_3 + z_2 z_3)\,z - z_1 z_2 z_3. $$ {#eq:fta-cubic}
Ogni coefficiente è una somma di prodotti di radici e i segni si alternano.

## La regola generale

::: theorem thm:fta-vieta (Formule di Viète)
Sia $p(z) = a_n z^n + a_{n - 1} z^{n - 1} + \dots + a_0$ con $a_n \ne 0$ e siano $z_1, \dots, z_n$ le sue radici, ciascuna contata con la propria molteplicità. Per $k = 1, \dots, n$ sia $e_k$ la somma di tutti i prodotti di $k$ radici con indici distinti. Allora
$$ e_k = (-1)^k\,\frac{a_{n - k}}{a_n}. $$
In particolare,
$$ z_1 + z_2 + \dots + z_n = -\frac{a_{n - 1}}{a_n}, \qquad z_1 z_2 \cdots z_n = (-1)^n\,\frac{a_0}{a_n}. $$ {#eq:fta-vieta}
:::

::: proof
Per il @cor:fta-linear-factors, $p(z) = a_n (z - z_1) \cdots (z - z_n)$. Per svolgere il prodotto delle $n$ parentesi, scegliamo da ciascuna $z$ oppure $-z_j$ e sommiamo i risultati di tutte le scelte. Una scelta che prende $-z_j$ da esattamente $k$ parentesi dà $(-1)^k$ volte un prodotto di $k$ radici per $z^{n - k}$. Quindi il coefficiente di $z^{n - k}$ nel prodotto delle parentesi è $(-1)^k e_k$. Lo stesso coefficiente in $p$ è $a_{n - k}$. Quindi $a_n (-1)^k e_k = a_{n - k}$. Moltiplichiamo per $\frac{(-1)^k}{a_n}$ e usiamo $(-1)^{2k} = 1$.
:::

::: lean thm:fta-vieta
:::

La somma delle radici divisa per $n$ è il baricentro delle radici, il loro punto medio. Per l'@eq:fta-vieta vale $-\frac{a_{n - 1}}{n\,a_n}$ e possiamo leggerlo da due coefficienti, senza risolvere l'equazione (@fig:fta-vieta).

::: figure fig:fta-vieta {fig=s23-fta-vieta width=0.95}
Il baricentro delle radici (punto vuoto) è $-\frac{a_{n - 1}}{n\,a_n}$. (a) Le radici $3$, $i$, $-i$ di $z^3 - 3z^2 + z - 3$ hanno baricentro $\frac{3}{3} = 1$. (b) Le radici di $z^3 - z + 1$ hanno baricentro $0$, perché il coefficiente di $z^2$ è $0$.
:::

::: example ex:fta-unity-vieta
Per $n \ge 2$, applichiamo l'@eq:fta-vieta a $z^n - 1$, le cui radici sono le radici $n$-esime dell'unità. Il coefficiente di $z^{n - 1}$ è $0$, quindi la somma delle radici è $0$. Il termine noto è $-1$, quindi il prodotto delle radici è $(-1)^n \cdot (-1) = (-1)^{n + 1} = (-1)^{n - 1}$. Sono la somma e il prodotto del Capitolo 10, trovati qui senza angoli.
:::

::: example ex:fta-sum-squares
Siano $z_1, z_2, z_3$ le radici di $z^3 - z + 1$. Calcoliamo $z_1^2 + z_2^2 + z_3^2$.

Le radici non sono numeri comodi, ma non ci servono. Per l'@eq:fta-cubic, $e_1 = z_1 + z_2 + z_3 = 0$ e $e_2 = z_1 z_2 + z_1 z_3 + z_2 z_3 = -1$. Ora
$$ (z_1 + z_2 + z_3)^2 = z_1^2 + z_2^2 + z_3^2 + 2\,e_2, $$
quindi $z_1^2 + z_2^2 + z_3^2 = e_1^2 - 2e_2 = 0 + 2 = 2$. Una verifica con le radici approssimate $-1.3247$ e $0.6624 \pm 0.5623\,i$ dà $1.7549 + 2(0.4387 - 0.3162) = 2.0000$.
:::

::: example ex:fta-build
Troviamo il polinomio a coefficienti reali, con coefficiente direttore $1$ e grado minimo, che ha per radici $2$ e $1 + i$.

Per il @thm:fta-conjugate-roots, anche $1 - i$ è una radice. Le tre radici hanno somma $e_1 = 4$, somma dei prodotti $e_2 = 2(1 + i) + 2(1 - i) + (1 + i)(1 - i) = 4 + 2 = 6$ e prodotto $e_3 = 2 \cdot 2 = 4$. Per l'@eq:fta-cubic il polinomio è $z^3 - 4z^2 + 6z - 4$.
:::

::: pitfall pit:fta-vieta-signs (Segni e coefficiente direttore)
I segni nel @thm:fta-vieta si alternano e ogni formula divide per $a_n$. Per $2z^3 + 4z^2 - 6$ la somma delle radici è $-\frac{4}{2} = -2$, non $4$, e il prodotto è $(-1)^3\,\frac{-6}{2} = 3$. Le formule contano anche ogni radice con la propria molteplicità: le radici di $(z - 1)^2(z + 2)$ hanno somma $1 + 1 - 2 = 0$.
:::

::: check chk:fta-vieta
1. Scrivi la somma e il prodotto delle radici di $z^4 - 2z^3 + iz + 5$.
2. Trova il polinomio con coefficiente direttore $1$ e radici $1$, $-1$ e $2i$.
3. Le radici di $z^2 + bz + c$ sono $3 + i$ e $1 - 2i$. Trova $b$ e $c$.
:::
