---
title: L'arrotondamento e il modello standard
source: content/C1-numerical-analysis/01-floating-point/02-flp-rounding.md
source_hash: "6d2e63e5"
translator: agent
reviewed_by: ""
---

La somma esatta di $\operatorname{fl}(0.1)$ e $\operatorname{fl}(0.2)$ è
$$ 0.3000000000000000166533453693773481063544750213623046875 . $$
Si trova esattamente a metà fra i suoi due vicini in doppia precisione, $0.29999999999999998889\ldots$ e $0.30000000000000004440\ldots$, e il calcolatore conserva quello superiore. Quale dei due viene conservato e quanto può essere lontano dal valore esatto è l'oggetto di questa sezione.

## Arrotondamento al più vicino

L'arrotondamento al più vicino associa a un reale $x$ nell'intervallo di $F$ il valore $\operatorname{fl}(x)$, l'elemento di $F$ più vicino a $x$. In caso di parità si sceglie il vicino la cui ultima cifra $d_{p - 1}$ è pari. Questa regola, detta arrotondamento al pari, è quella predefinita dello standard [@ieee2019] e evita che nei casi di parità gli errori vadano tutti nella stessa direzione. Nella @fig:flp-opening il caso di parità $5.5$ va a $6 = (1.10)_2 \cdot 2^2$, non a $5 = (1.01)_2 \cdot 2^2$. Per lo stesso motivo la somma qui sopra viene arrotondata verso l'alto.

::: theorem thm:flp-rounding (L'errore di arrotondamento è relativo)
Sia $x$ un numero reale con $\beta^{e_{\min}} \le \lvert x \rvert \le x_{\max}$, il numero più grande di $F$. Allora
$$ \operatorname{fl}(x) = x (1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:flp-rounding}
e inoltre $\operatorname{fl}(x) = x / (1 + \eta)$ con $\lvert \eta \rvert \le u$.
:::

::: proof
Sia $x > 0$, poiché l'arrotondamento è simmetrico, e sia $\beta^{e} \le x < \beta^{e + 1}$. Allora $e \ge e_{\min}$ e $x$ si trova fra due elementi di $F$ alla distanza $\operatorname{ulp}(x) = \beta^{e - p + 1}$; per $e = e_{\max}$ si usa $x \le x_{\max}$. Dal più vicino $x$ dista al massimo metà di $\operatorname{ulp}(x)$, quindi
$$ \lvert \operatorname{fl}(x) - x \rvert \le \frac{1}{2} \beta^{e - p + 1} = \frac{1}{2} \beta^{1 - p} \beta^{e} \le u \lvert x \rvert . $$
Poni $\delta = (\operatorname{fl}(x) - x)/x$. Per la seconda forma, $\operatorname{fl}(x) \ge \beta^{e}$, perché $\beta^{e}$ appartiene a $F$ e l'arrotondamento conserva l'ordine, quindi lo stesso limite è al massimo $u \operatorname{fl}(x)$; poni $\eta = (x - \operatorname{fl}(x))/\operatorname{fl}(x)$.
:::

::: lean thm:flp-rounding
:::

Questa è la @prop:num-rounding di N1 per qualsiasi sistema. Il caso di parità $x = 1 + u$ dà $\lvert \delta \rvert = u/(1 + u)$, ed è il peggiore. La @fig:flp-rounding mostra l'errore relativo per molti numeri reali.

::: figure fig:flp-rounding {fig=c1-flp-rounding width=0.9}
L'errore relativo di arrotondamento $\lvert \operatorname{fl}(x) - x \rvert / (u x)$ in doppia precisione per 2000 numeri reali casuali $x$ in $[1, 8]$ con 80 cifre binarie ciascuno. Ogni punto sta sotto 1, il limite del @thm:flp-rounding. In $[2^{E}, 2^{E + 1})$ l'errore assoluto è al massimo $2^{E} u$, quindi i punti stanno sotto la curva $2^{E}/x$ (in colore).
:::

Sotto $\beta^{e_{\min}}$ la distanza tra i numeri è fissa e l'errore relativo può arrivare a 1. Per ogni $x$ nell'intervallo, $\operatorname{fl}(x) = x(1 + \delta) + \eta$ con $\lvert \delta \rvert \le u$, $\lvert \eta \rvert \le \frac{1}{2} \beta^{e_{\min} - p + 1}$ e $\delta \eta = 0$. Questo libro si avvicina di rado a quella zona, e da qui in avanti lo escludiamo.

## Il modello standard

Lo standard richiede che $+$, $-$, $\times$, $/$ e $\sqrt{\phantom{x}}$ diano il risultato esatto arrotondato una sola volta (@rem:num-ieee). Quindi il @thm:flp-rounding fornisce un modello per ogni operazione, e l'analisi di questo capitolo usa solo questo modello.

::: definition def:flp-standard-model (Modello standard)
Siano $x$ e $y$ numeri di $F$ e sia $\operatorname{op}$ uno fra $+$, $-$, $\times$, $/$. Il **modello standard dell'aritmetica in virgola mobile** afferma che il risultato calcolato soddisfa
$$ \operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)(1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:flp-model}
e $\operatorname{fl}(\sqrt{x}) = \sqrt{x} (1 + \delta)$ con $\lvert \delta \rvert \le u$, purché nessun risultato vada in overflow o scenda sotto $\beta^{e_{\min}}$ in valore assoluto. Il valore di $\delta$ può cambiare da un'operazione all'altra.
:::

::: lean def:flp-standard-model
:::

Per la seconda forma del @thm:flp-rounding possiamo usare anche $\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y) / (1 + \eta)$ con $\lvert \eta \rvert \le u$. Il modello ammette un errore arbitrario di ordine $u$, quindi i suoi limiti valgono su ogni calcolatore che segue lo standard. Alcune proprietà esatte dei calcolatori non seguono dal modello, e qualche algoritmo le sfrutta. Ecco la più utile.

::: lemma lem:flp-sterbenz (Lemma di Sterbenz)
Siano $x$ e $y$ numeri di $F$ con $\beta = 2$ e $y/2 \le x \le 2y$. Allora $x - y$ appartiene a $F$, quindi $\operatorname{fl}(x - y) = x - y$ esattamente.
:::

::: proof
Entrambi i numeri sono positivi. Supponi $y \le x$; l'altro caso è identico con $x$ e $y$ scambiati. Sia $y = M_y 2^{e - p + 1}$ con $e$ l'esponente di $y$ e un intero $0 < M_y < 2^{p}$. L'esponente di $x$ è almeno $e$, quindi $x = M_x 2^{e - p + 1}$ con un intero $M_x$. Allora
$$ x - y = (M_x - M_y) \, 2^{e - p + 1} , \qquad 0 \le x - y \le 2y - y = y , $$
quindi $0 \le M_x - M_y \le M_y < 2^{p}$. Ogni $M 2^{e - p + 1}$ con un intero $0 \le M < 2^{p}$ e $e \ge e_{\min}$ appartiene a $F$, quindi $x - y$ appartiene a $F$.
:::

::: lean lem:flp-sterbenz
:::

Quindi la sottrazione di due numeri vicini non introduce un nuovo errore. Ma la @sec:flp-cancellation mostra il lato oscuro: conserva gli errori già presenti in $x$ e $y$, che diventano grandi rispetto al risultato.

::: example ex:flp-model-chain (Una catena di operazioni)
Calcola $z = (x + y) \cdot w$ per numeri $x$, $y$, $w$ di $F$. Usando due volte l'@eq:flp-model ottieni
$$ \hat{z} = \bigl((x + y)(1 + \delta_1)\bigr) w (1 + \delta_2) = z (1 + \delta_1)(1 + \delta_2) , \qquad \lvert \delta_1 \rvert, \lvert \delta_2 \rvert \le u . $$
Quindi $\hat{z} = z(1 + \theta)$ con $\lvert \theta \rvert \le 2u + u^2$. In generale un prodotto di $n$ fattori $1 + \delta_i$ è $1 + \theta$ con $\lvert \theta \rvert \le \gamma_n = nu/(1 - nu)$ quando $nu < 1$, per il @lem:nla-gamma.
:::

Molti processori hanno un'operazione che moltiplica e somma in un colpo solo, $\operatorname{fma}(x, y, z) = \operatorname{fl}(xy + z)$, che arrotonda una sola volta. È più veloce e più accurata, ma cambia le cifre calcolate. Go può fondere `x*y + z` su alcuni processori; la conversione `float64(x*y) + z` lo vieta, e i nostri programmi la usano dove le cifre contano.

::: pitfall pit:flp-model-range
Il modello standard vale solo nell'intervallo normale. Il prodotto $10^{200} \cdot 10^{200}$ va in overflow a $+\infty$, e $10^{-200} \cdot 10^{-200}$ scende a $0$. Scala i dati, oppure usa i logaritmi, quando i numeri possono uscire dall'intervallo.
:::

::: check chk:flp-rounding
1. Arrotonda $x = 2.6$ e $x = 4.5$ a $F(2, 3, -1, 2)$ della @fig:flp-opening.
2. In doppia precisione, quanto vale $\operatorname{fl}(1 + 3u)$? È un caso di parità?
3. $x = 3$ e $y = 7$ soddisfano la condizione del @lem:flp-sterbenz? $\operatorname{fl}(7 - 3)$ è esatto comunque?
:::
