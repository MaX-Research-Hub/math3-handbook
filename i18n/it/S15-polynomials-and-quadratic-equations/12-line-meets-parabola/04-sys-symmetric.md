---
title: "Sistemi in x + y e xy"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/04-sys-symmetric.md
source_hash: "9a08d5f1"
translator: agent
reviewed_by: ""
---

Il sistema $x + y = 3$, $xy = -10$ dell'@ex:sys-two-unknowns aveva come soluzioni $(5, -2)$ e $(-2, 5)$. La seconda soluzione è la prima con $x$ e $y$ scambiate. Non è un caso: il sistema stesso non cambia quando si scambiano $x$ e $y$. In questa sezione risolviamo questi sistemi con la somma e il prodotto, come nel Capitolo 11.

## Sistemi simmetrici

::: definition def:sys-symmetric (Sistema simmetrico)
Un sistema di equazioni in $x$ e $y$ è un **sistema simmetrico** quando ciascuna delle sue equazioni non cambia se si scambiano $x$ e $y$.
:::

Il sistema $x + y = 5$, $xy = 6$ è simmetrico. Lo è anche $x^2 + y^2 = 13$, $x + y = 5$. Il sistema $x - y = 1$, $xy = 6$ non è simmetrico: lo scambio trasforma $x - y$ in $y - x$. Ogni equazione di un sistema simmetrico ha un'espressione simmetrica al membro di sinistra (@def:vieta-symmetric).

::: proposition prop:sys-symmetric-swap (Soluzioni scambiate)
Se $(u, v)$ è una soluzione di un sistema simmetrico, allora anche $(v, u)$ è una soluzione.
:::

::: proof
Ogni equazione non cambia quando si scambiano $x$ e $y$. Quindi l'equazione vale per $x = v$, $y = u$ esattamente quando vale per $x = u$, $y = v$.
:::

## Il metodo

Sia $S = x + y$ e $P = xy$. Per la @prop:vieta-symmetric, molte espressioni simmetriche si scrivono con $S$ e $P$. Per esempio, $x^2 + y^2 = S^2 - 2P$ e $x^3 + y^3 = S^3 - 3PS$. Inoltre $x^2 y + x y^2 = xy(x + y) = PS$.

1. Scrivi ogni equazione con $S$ e $P$.
2. Risolvi il nuovo sistema nelle incognite $S$ e $P$. Spesso è più semplice di quello di partenza.
3. Per ogni coppia $(S, P)$, trova $x$ e $y$ come radici di $t^2 - St + P = 0$ (@prop:vieta-converse). Le radici reali esistono esattamente quando $S^2 \ge 4P$.
4. Se le radici $u$ e $v$ sono diverse, la coppia $(S, P)$ dà le due soluzioni $(u, v)$ e $(v, u)$. Se $u = v$, dà l'unica soluzione $(u, u)$.

Il passo 3 è corretto in entrambi i versi. Se $x$ e $y$ hanno somma $S$ e prodotto $P$, allora sono le radici di $t^2 - St + P = 0$ per la @prop:vieta-converse. Viceversa, se $u$ e $v$ sono le radici, allora $u + v = S$ e $uv = P$ per le formule di Viète.

::: example ex:sys-sp
Risolvi il sistema $x + y = 5$, $xy = 6$.

Qui $S = 5$ e $P = 6$ sono dati. L'equazione $t^2 - 5t + 6 = 0$ ha radici 2 e 3. Le soluzioni sono quindi $(2, 3)$ e $(3, 2)$.
:::

::: example ex:sys-squares
Risolvi il sistema $x^2 + y^2 = 13$, $x + y = 5$.

Scrivi $x^2 + y^2 = S^2 - 2P$. Con $S = 5$, la prima equazione diventa $25 - 2P = 13$, quindi $P = 6$. Come nell'@ex:sys-sp, le soluzioni sono $(2, 3)$ e $(3, 2)$.
:::

Anche la sostituzione risolve questo sistema: $y = 5 - x$ dà $x^2 + (5 - x)^2 = 13$, cioè $2x^2 - 10x + 12 = 0$. Il metodo con $S$ e $P$ è più breve e mostra subito che le soluzioni vengono a coppie scambiate.

::: example ex:sys-rectangle
La diagonale di un rettangolo è 13 cm e il suo perimetro è 34 cm. Trova i lati.

Siano $x$ cm e $y$ cm i lati. Allora $x + y = 17$ e, per il teorema di Pitagora, $x^2 + y^2 = 169$ (@fig:sys-rectangle). Quindi $S = 17$ e $S^2 - 2P = 169$, cioè $289 - 2P = 169$ e $P = 60$. I lati sono le radici di $t^2 - 17t + 60 = 0$, cioè 5 e 12. Il rettangolo ha lati 5 cm e 12 cm.
:::

::: figure fig:sys-rectangle {fig=s15-sys-rectangle width=0.6}
Un rettangolo con lati $x$ e $y$ e diagonale 13. Il perimetro dà $x + y = 17$ e il teorema di Pitagora dà $x^2 + y^2 = 169$. La risposta è $x = 12$, $y = 5$, oppure lo stesso rettangolo con i lati scambiati.
:::

::: example ex:sys-two-values
Risolvi il sistema $x^2 + y^2 + x + y = 18$, $xy = 6$.

Con $S$ e $P$ il sistema diventa $S^2 - 2P + S = 18$, $P = 6$. Quindi $S^2 + S - 30 = 0$, cioè $(S - 5)(S + 6) = 0$. Ci sono due casi.

Se $S = 5$ e $P = 6$: allora $S^2 = 25 \ge 24 = 4P$ e $t^2 - 5t + 6 = 0$ dà 2 e 3.

Se $S = -6$ e $P = 6$: allora $S^2 = 36 \ge 24$ e $t^2 + 6t + 6 = 0$ dà $-3 + \sqrt3$ e $-3 - \sqrt3$.

Il sistema ha quattro soluzioni: $(2, 3)$, $(3, 2)$, $\left(-3 + \sqrt3, -3 - \sqrt3\right)$ e $\left(-3 - \sqrt3, -3 + \sqrt3\right)$.
:::

## Una retta e una circonferenza

La circonferenza $x^2 + y^2 = r^2$, con centro $(0, 0)$ e raggio $r$, non cambia quando si scambiano $x$ e $y$. Con una retta $x + y = S$ forma un sistema simmetrico.

::: example ex:sys-circle-lines
Trova i punti comuni della circonferenza $x^2 + y^2 = 25$ con le rette $x + y = 7$, $x + y = 1$ e $x + y = 8$ (@fig:sys-circle).

In ogni caso $x^2 + y^2 = S^2 - 2P = 25$, quindi $P = \frac{S^2 - 25}{2}$.

Per $S = 7$: $P = 12$ e $t^2 - 7t + 12 = 0$ dà 3 e 4. I punti comuni sono $(3, 4)$ e $(4, 3)$.

Per $S = 1$: $P = -12$ e $t^2 - t - 12 = 0$ dà 4 e $-3$. I punti comuni sono $(4, -3)$ e $(-3, 4)$.

Per $S = 8$: $P = \frac{39}{2}$ e $S^2 - 4P = 64 - 78 < 0$. Non c'è alcun punto comune. La retta è esterna alla circonferenza.
:::

::: figure fig:sys-circle {fig=s15-sys-circle width=0.6}
La circonferenza $x^2 + y^2 = 25$ e tre rette parallele. La retta $x + y = 7$ la interseca in $(3, 4)$ e $(4, 3)$. La retta $x + y = 1$ la interseca in $(4, -3)$ e $(-3, 4)$. La retta $x + y = 8$ non la interseca.
:::

Una retta e una circonferenza possono incontrarsi in due punti, in un solo punto oppure in nessun punto. Una retta con un solo punto comune è tangente alla circonferenza; in S16 studiamo queste tangenti con la geometria. L'@exr:sys-circle-tangent trova i valori di $S$ per cui la retta $x + y = S$ è tangente alla circonferenza.

::: pitfall pit:sys-forgot-swap (La soluzione dimenticata e la coppia impossibile)
Con i sistemi simmetrici sono comuni due errori. Primo, uno studente risolve $t^2 - 5t + 6 = 0$ e scrive l'unica soluzione $x = 2$, $y = 3$. Ma anche $(3, 2)$ è una soluzione. Secondo, uno studente risolve $x + y = 2$, $xy = 5$ e scrive «$x$ e $y$ sono le radici di $t^2 - 2t + 5 = 0$» senza verificare. Qui $S^2 = 4 < 20 = 4P$, quindi non ci sono radici reali e il sistema non ha soluzioni.
:::

::: check chk:sys-symmetric
1. Quali sistemi sono simmetrici? (a) $x + y = 4$, $x^2 + y^2 = 10$ (b) $x - y = 4$, $xy = 5$ (c) $x^2 y + x y^2 = 6$, $x + y = 3$
2. Risolvi il sistema $x + y = 4$, $x^2 + y^2 = 10$.
3. Risolvi il sistema $x + y = 3$, $x^2 y + x y^2 = 6$.
4. Trova i punti comuni della circonferenza $x^2 + y^2 = 5$ e della retta $x + y = 3$.
:::
