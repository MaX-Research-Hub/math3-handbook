---
title: "Segni tra le radici"
source: content/S17-functions-and-graphs/10-polynomial-graphs/03-pgr-signs.md
source_hash: "6a44ef5f"
translator: agent
reviewed_by: ""
---

Le radici dividono l'asse $x$ in intervalli. In questa sezione dimostriamo che un polinomio scomposto mantiene il suo segno su ciascuno di questi intervalli. Poi uno schema dei segni ci dirà dove il grafico sta sopra l'asse e dove sta sotto. Incontriamo anche il fatto che sta alla base di tutto: un polinomio non può cambiare segno senza avere una radice.

## Fattori di secondo grado senza radici

Alcuni polinomi hanno fattori di grado 2 senza radici reali, come $x^2 + 1$ oppure $x^2 - 2x + 5$. Questi fattori non cambiano mai segno.

::: proposition prop:pgr-quadratic-positive (Un polinomio di secondo grado senza radici)
Sia $b^2 - 4c < 0$. Allora $x^2 + bx + c > 0$ per ogni $x$ reale.
:::

::: proof
Completiamo il quadrato, come nella @prop:cs-general-form:
$$ x^2 + bx + c = \left(x + \frac b2\right)^2 + \frac{4c - b^2}{4}. $$
Il quadrato è maggiore o uguale a 0 e la frazione finale è positiva. Quindi la somma è positiva.
:::

Un polinomio di secondo grado $ax^2 + bx + c$ con discriminante negativo ha quindi il segno di $a$ per ogni $x$: è $a$ moltiplicato per un polinomio come quello della proposizione.

## Il segno su ogni intervallo

::: theorem thm:pgr-sign-between (Il segno tra radici consecutive)
Sia
$$ p(x) = c\,(x - r_1)^{k_1} (x - r_2)^{k_2} \cdots (x - r_m)^{k_m} \, Q(x) $$
con $c \ne 0$, radici reali $r_1 < r_2 < \dots < r_m$, e $Q$ un prodotto di polinomi $x^2 + bx + d$ con $b^2 - 4d < 0$, oppure $Q = 1$. Allora $p$ ha segno costante su ciascuno degli intervalli
$$ (-\infty, r_1), \; (r_1, r_2), \; \dots, \; (r_{m - 1}, r_m), \; (r_m, \infty). $$
Su $(r_m, \infty)$ il segno è quello di $c$. Quando ci si sposta a sinistra attraverso $r_i$, il segno cambia se $k_i$ è dispari e resta invariato se $k_i$ è pari.
:::

::: proof
Il fattore $Q(x)$ è positivo per ogni $x$, per la @prop:pgr-quadratic-positive. Fissiamo uno degli intervalli $I$. Ciascuna radice $r_i$ sta fuori da $I$, quindi ogni fattore $x - r_i$ è positivo su tutto $I$ oppure negativo su tutto $I$. Un prodotto di numeri con segni fissi ha un segno fisso. Quindi $p$ ha segno costante su $I$.

Per $x > r_m$ ogni fattore $x - r_i$ è positivo, quindi $p(x)$ ha il segno di $c$. Ora consideriamo una radice $r_i$ e i due intervalli adiacenti. Ogni fattore tranne $(x - r_i)^{k_i}$ ha lo stesso segno su entrambi gli intervalli, perché la sua radice non sta tra i due. Il fattore $(x - r_i)^{k_i}$ è positivo a destra di $r_i$. A sinistra è negativo quando $k_i$ è dispari e positivo quando $k_i$ è pari. Questo dimostra l'ultimo enunciato.
:::

Il teorema fornisce un metodo rapido. Si parte dall'estremo destro con il segno del coefficiente direttore. Ci si sposta verso sinistra e si cambia il segno a ogni radice di molteplicità dispari. Scriviamo il risultato come schema dei segni: l'asse $x$ con le radici segnate e un segno sopra ogni intervallo.

::: example ex:pgr-chart (Uno schema dei segni)
Costruisci uno schema dei segni di $p(x) = (x + 2)(x - 1)^2 (x - 3)$ e disegna il grafico.

Le radici sono $-2$, 1 e 3, con molteplicità 1, 2 e 1. Il coefficiente direttore è 1. Su $(3, \infty)$ il segno è $+$. Attraverso 3 (dispari) cambia: $-$ su $(1, 3)$. Attraverso 1 (pari) resta invariato: $-$ su $(-2, 1)$. Attraverso $-2$ (dispari) cambia: $+$ su $(-\infty, -2)$.

| $x$ | $x < -2$ | $-2 < x < 1$ | $1 < x < 3$ | $x > 3$ |
|---|---|---|---|---|
| segno di $p(x)$ | $+$ | $-$ | $-$ | $+$ |

L'intercetta verticale è $p(0) = 2 \cdot 1 \cdot (-3) = -6$. La @fig:pgr-signs mostra il grafico sopra lo schema. Il grafico interseca l'asse in $-2$ e 3, e lo tocca da sotto in 1.
:::

::: figure fig:pgr-signs {fig=s17-pgr-signs width=0.8}
Il grafico di $y = (x + 2)(x - 1)^2 (x - 3)$ e il suo schema dei segni. Il grafico sta sopra l'asse $x$ sugli intervalli contrassegnati con $+$ e sotto sugli intervalli contrassegnati con $-$. Alla radice doppia 1 il segno non cambia.
:::

Possiamo anche provare un numero in ogni intervallo, invece di spostarci da destra a sinistra. Per $(x + 2)(x - 1)^2 (x - 3)$, il numero 2 in $(1, 3)$ dà $4 \cdot 1 \cdot (-1) = -4$. Per il teorema, un solo numero di prova decide il segno dell'intero intervallo.

::: example ex:pgr-chart-quadratic (Un fattore senza radici)
Trova dove $p(x) = (x^2 + x + 1)(x - 2)(4 - x)$ è positivo.

Il discriminante di $x^2 + x + 1$ è $1 - 4 = -3 < 0$, quindi questo fattore è sempre positivo. Scriviamo $4 - x = -(x - 4)$. Allora $p(x) = -(x^2 + x + 1)(x - 2)(x - 4)$, con $c = -1$ e le radici semplici 2 e 4. I segni da destra: $-$ su $(4, \infty)$, $+$ su $(2, 4)$, $-$ su $(-\infty, 2)$. Quindi $p(x) > 0$ esattamente quando $2 < x < 4$.
:::

## Nessun cambio di segno senza una radice

Il @thm:pgr-sign-between richiede un polinomio scomposto. E se non si riesce a scomporre? Il fatto seguente vale per ogni polinomio. È un caso del teorema dei valori intermedi di N1 (@thm:intermediate-value), e la sua dimostrazione richiede proprietà dei numeri reali di quel volume.

::: theorem thm:pgr-ivt (Un cambio di segno dà una radice)
Sia $p$ un polinomio e $a < b$. Se $p(a)$ e $p(b)$ hanno segni opposti, allora $p$ ha una radice tra $a$ e $b$.
:::

Usiamo questo teorema senza dimostrazione. Per un polinomio scomposto come nel @thm:pgr-sign-between, segue da quel teorema. Se non ci fosse una radice tra $a$ e $b$, allora $a$ e $b$ starebbero nello stesso intervallo o ai suoi estremi, e i segni coinciderebbero. S23 dimostra che ogni polinomio a coefficienti reali si scompone in questo modo, con fattori di primo grado e fattori di secondo grado senza radici reali, grazie al teorema fondamentale dell'algebra (@thm:fta-fundamental).

::: example ex:pgr-ivt (Individuare una radice)
Dimostra che $p(x) = x^3 - 2x - 5$ ha una radice tra 2 e 3, e troviala con una cifra decimale.

Per il teorema delle radici razionali (@thm:rrt-rational-root) gli unici candidati sono $\pm 1$ e $\pm 5$, e nessuno di loro è una radice. Quindi non possiamo scomporre $p$ con radici razionali. Ma $p(2) = 8 - 4 - 5 = -1 < 0$ e $p(3) = 27 - 6 - 5 = 16 > 0$. Per il @thm:pgr-ivt c'è una radice tra 2 e 3. Ora dimezziamo l'intervallo: $p(2.1) = 9.261 - 4.2 - 5 = 0.061 > 0$. Quindi la radice sta tra 2 e 2.1, e $p(2.09) \approx -0.051 < 0$ la colloca tra 2.09 e 2.1. Con una cifra decimale, la radice è 2.1. La @fig:pgr-ivt mostra il grafico.
:::

::: figure fig:pgr-ivt {fig=s17-pgr-ivt width=0.6}
Il grafico di $y = x^3 - 2x - 5$ sta sotto l'asse $x$ in $x = 2$ e sopra in $x = 3$, quindi interseca l'asse in mezzo, vicino a $x = 2.09$.
:::

Dimezzare più volte un intervallo è il metodo di bisezione. Ogni passo dimezza l'intervallo che contiene la radice, quindi dieci passi lo rendono circa mille volte più piccolo.

::: pitfall pit:pgr-no-change (Nessun cambio di segno non significa assenza di radici)
Se $p(a)$ e $p(b)$ hanno lo stesso segno, tra $a$ e $b$ possono comunque esserci radici. Per $p(x) = (x - 1)(x - 2)$ si ha $p(0) = 2$ e $p(3) = 2$, entrambi positivi, ma le radici 1 e 2 stanno tra 0 e 3. Una radice doppia, come 1 per $(x - 1)^2$, non si manifesta mai come cambio di segno.
:::

::: check chk:pgr-signs
1. Costruisci uno schema dei segni di $x(x + 1)^2 (2 - x)$.
2. Trova tutti gli $x$ tali che $(x^2 + 4)(x - 1)(x + 5) < 0$.
3. Dimostra che $x^5 + x - 1$ ha una radice tra 0 e 1. Perché non ha un'altra radice reale? Suggerimento: confrontalo con l'@ex:finv-sum-increasing.
:::
