---
title: Esercizi
source: content/S17-functions-and-graphs/10-polynomial-graphs/exercises.md
source_hash: "73d9495a"
translator: agent
reviewed_by: ""
---

::: exercise exr:pgr-ends {level=1}
Indica il comportamento agli estremi di ciascun polinomio.

(a) $3x^4 - x + 7$ (b) $2 - x^3$ (c) $-x^6 + 100x^5$ (d) $(x - 1)(2 - x)(x + 4)$ (e) $(1 - 2x)^3 (x + 1)^2$
:::

::: exercise exr:pgr-leading {level=1}
Trova il grado e il termine di grado massimo senza svolgere il prodotto.

(a) $(x + 1)^3 (x - 2)$ (b) $x(3 - x)^2 (2x + 1)$ (c) $(x^2 + 1)(4 - x^2)(x - 5)$
:::

::: exercise exr:pgr-mult {level=1}
Elenca le radici con le loro molteplicità. Indica in quali radici il grafico attraversa l'asse $x$ e in quali lo tocca.

(a) $(x - 2)^2 (x + 1)$ (b) $x^3 (x - 4)$ (c) $-(x + 3)^4 (x - 1)^3$ (d) $(x^2 - 9)^2$
:::

::: exercise exr:pgr-chart {level=1}
Costruisci uno schema dei segni per ciascun polinomio.

(a) $(x - 1)(x + 3)(x - 4)$ (b) $x^2 (x - 2)$ (c) $-(x + 1)^3 (x - 2)^2$
:::

::: exercise exr:pgr-intercepts {level=1}
Per $p(x) = (x - 2)(x + 1)(x - 5)$, trova l'intercetta verticale, le intercette orizzontali e il comportamento agli estremi. Poi traccia il grafico.
:::

::: exercise exr:pgr-ivt-basic {level=1}
Dimostra che $x^3 + x - 3$ ha una radice tra 1 e 2. Trova la radice con una cifra decimale.
:::

::: exercise exr:pgr-sketch-cubic {level=2}
Scomponi $p(x) = x^3 + 2x^2 - x - 2$ in fattori, costruisci uno schema dei segni e traccia il grafico. Trova tutti gli $x$ per cui $p(x) \le 0$.
:::

::: exercise exr:pgr-sketch-quartic {level=2}
Sia $p(x) = x^4 - 4x^3 + 4x^2$.

(a) Scomponi $p$ in fattori, trova le sue radici con le loro molteplicità e spiega perché $p(x) \ge 0$ per ogni $x$.

(b) Dimostra che $p(x) - 1 = (x - 1)^2 (x^2 - 2x - 1)$. Che cosa ci dice questo sul punto $(1, 1)$ del grafico?

(c) Traccia il grafico.
:::

::: exercise exr:pgr-division {level=2}
Usa la regola di Ruffini per trovare le molteplicità delle radici 0 e 1 di $p(x) = x^5 - 3x^4 + 3x^3 - x^2$. Scrivi $p$ come prodotto di potenze di fattori di primo grado.
:::

::: exercise exr:pgr-find {level=2}
Trova ciascun polinomio.

(a) Una cubica attraversa l'asse $x$ in $-3$, 0 e 2, e passa per $(1, -8)$.

(b) Un polinomio di grado 4 tocca l'asse $x$ in 1 e in $-2$, e passa per $(0, 12)$.

(c) Un polinomio di grado 5 ha la radice tripla 0, attraversa l'asse in $\pm 1$, e passa per $(2, 6)$.
:::

::: exercise exr:pgr-inequality {level=2}
Trova tutti gli $x$ per cui

(a) $(x - 1)(x - 2)(x - 3) \ge 0$; (b) $x^3 < 4x$; (c) $(x - 3)^2 (x + 1) > 0$.
:::

::: exercise exr:pgr-three-roots {level=2}
Sia $p(x) = x^3 - 3x + 1$.

(a) Calcola $p(-2)$, $p(-1)$, $p(0)$, $p(1)$ e $p(2)$, e dimostra che $p$ ha tre radici reali.

(b) Spiega perché $p$ non ha altre radici reali e perché nessuna delle radici è razionale.
:::

::: exercise exr:pgr-level {level=2}
Sia $p(x) = x^3 - 3x$.

(a) Scomponi in fattori $p(x) - 2$ e $p(x) + 2$.

(b) Dimostra che $p(x) \le 2$ per $x \le 2$, e $p(x) \ge -2$ per $x \ge -2$. Quali punti del grafico sono il massimo e il minimo?

(c) Traccia il grafico con le rette $y = 2$ e $y = -2$.
:::

::: exercise exr:pgr-square-box {level=2}
Da un quadrato di lato 12 cm si ritagliano quadrati di lato $x$ cm agli angoli e si piega una scatola aperta.

(a) Dimostra che il volume è $V(x) = x(12 - 2x)^2$, e indica i valori possibili di $x$.

(b) Trova le radici di $V$ con le loro molteplicità, e traccia il grafico di $V$ su tutto $\mathbb{R}$.

(c) Dimostra che $V(x) - 128 = 4(x - 2)^2 (x - 8)$. Qual è il volume massimo della scatola?
:::

::: exercise exr:pgr-bound {level=3}
Sia $p(x) = a_n x^n + \dots + a_0$ con $a_n \ne 0$, e sia $C$ come nel @lem:pgr-tail. Dimostra che ogni radice reale $r$ di $p$ soddisfa $|r| < 1 + C$. Applica il risultato a $x^5 - 10x + 3$.
:::

::: exercise exr:pgr-even-two {level=3}
Sia $p$ un polinomio di grado pari, con coefficiente direttore positivo, e $p(0) < 0$. Dimostra che $p$ ha una radice positiva e una negativa. Dai un esempio di grado 4 con esattamente due radici reali.
:::

::: exercise exr:pgr-shift {level=3}
Sia $p$ un polinomio e $a$ un numero. Scrivi $p(a + t) = c_0 + c_1 t + \dots + c_n t^n$, come nella dimostrazione del @lem:pgr-near.

(a) Dimostra che $a$ è una radice di molteplicità $k$ esattamente quando $c_0 = c_1 = \dots = c_{k - 1} = 0$ e $c_k \ne 0$.

(b) Usa il punto (a) per trovare la molteplicità della radice 1 di $x^4 - 4x^3 + 6x^2 - 4x + 1$, e della radice $-1$ di $x^3 + 3x^2 + 3x + 1$.
:::

::: exercise exr:pgr-count-solutions {level=3}
Sia $p(x) = x^4 - 2x^2$.

(a) Dimostra che $p(x) + 1 = (x - 1)^2 (x + 1)^2$, e trova il valore minimo di $p$.

(b) Per ogni numero $k$, trova il numero di soluzioni reali di $p(x) = k$.
:::

::: exercise exr:pgr-odd-cubic {level=3}
Sia $p(x) = x^3 + bx$ con $b$ un numero reale.

(a) Dimostra che $p$ è dispari, e trova le sue radici per $b < 0$, per $b = 0$ e per $b > 0$.

(b) Per $b < 0$, dimostra che il massimo del grafico a sinistra dell'origine si trova in $x = -\sqrt{-b/3}$. Suggerimento: trova $c$ tale che $p(x) - c$ abbia una radice doppia in questo numero.
:::

::: exercise exr:pgr-parity {level=4 source=oconnor1996a}
Nel 1629 Albert Girard affermò che un'equazione di grado $n$ ha sempre $n$ soluzioni. Gauss diede la prima dimostrazione di un teorema di questo tipo nel 1799. Usa il fatto di S23 (@thm:fta-fundamental) in questa forma: ogni polinomio reale è un prodotto di una costante, fattori di primo grado e polinomi $x^2 + bx + d$ con $b^2 - 4d < 0$.

(a) Dimostra che il numero di radici reali di un polinomio reale di grado $n$, contate con molteplicità, ha la stessa parità di $n$.

(b) Deduci di nuovo che un polinomio di grado dispari ha una radice reale, e confronta con il @cor:pgr-odd-root.

(c) Un polinomio di grado 5 ha esattamente due radici reali, 1 e 2. Che cosa puoi dire delle loro molteplicità e delle altre radici? Dai due esempi diversi tra loro.
:::

## Parliamone

1. Uno schizzo fatto a mano e un grafico prodotto da un computer possono sembrare diversi. Che cosa mostra meglio lo schizzo, e che cosa mostra meglio il computer?
2. Perché è utile conoscere un limite come $R$ nel @lem:pgr-tail, anche quando è troppo grande?
3. Un grafico tocca l'asse $x$. Come potresti verificare, da una tabella di valori, se lo tocca o se lo attraversa due volte in punti molto vicini?
4. Nel problema della scatola, il polinomio ha senso per ogni $x$, ma la scatola esiste solo per $0 < x < 10$. Trova altri problemi in cui un modello vale solo su una parte del proprio dominio.
