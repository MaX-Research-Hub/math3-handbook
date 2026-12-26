---
title: Le disuguaglianze di Young, Hölder e Minkowski
source: content/N6-measure/08-lp-spaces/02-lsp-holder.md
source_hash: "7f0c3d83"
translator: agent
reviewed_by: ""
---

Due esponenti $p, q \in [1, \infty]$ con $\frac1p + \frac1q = 1$, dove $\frac1\infty = 0$, sono **esponenti coniugati**. Quindi $1$ e $\infty$ sono coniugati, $2$ è coniugato a se stesso, e $3$ e $\frac32$ sono coniugati. Per $1 < p < \infty$ il coniugato è $q = \frac{p}{p - 1}$, e $(p - 1)(q - 1) = 1$.

## La disuguaglianza di Young per i prodotti

La @fig:lsp-young disegna la curva $y = x^{p - 1}$ per $p = 3$. Poiché $(p - 1)(q - 1) = 1$, la stessa curva è $x = y^{q - 1}$.

::: figure fig:lsp-young {fig=n6-lsp-young width=0.85}
La curva $y = x^{p - 1}$ per $p = 3$, con $a = 1.2$. L'area sotto la curva su $[0, a]$ è $\frac{a^p}{p}$ (blu), e l'area a sinistra della curva fino all'altezza $b$ è $\frac{b^q}{q}$ (arancione). Insieme ricoprono il rettangolo $[0, a] \times [0, b]$. A sinistra: $b = 1 < a^{p - 1}$. A destra: $b = 2 > a^{p - 1}$. La parte esterna al rettangolo è il difetto nell'@eq:lsp-young-ab.
:::

::: proposition prop:lsp-young-ab (Disuguaglianza di Young per i prodotti)
Sia $1 < p < \infty$, sia $q$ il suo coniugato e siano $a, b \ge 0$. Allora
$$ ab \le \frac{a^p}{p} + \frac{b^q}{q} , $$ {#eq:lsp-young-ab}
con uguaglianza esattamente quando $b = a^{p - 1}$.
:::

::: proof
Le aree sono $\int_0^a x^{p - 1} \, dx = \frac{a^p}{p}$ e $\int_0^b y^{q - 1} \, dy = \frac{b^q}{q}$. Ogni punto $(x, y)$ del rettangolo $[0, a] \times [0, b]$ soddisfa $y \le x^{p - 1}$, quindi sta sotto la curva, oppure $y > x^{p - 1}$, cioè $x < y^{q - 1}$, quindi sta a sinistra della curva. Dunque $ab \le \frac{a^p}{p} + \frac{b^q}{q}$. Le due regioni si incontrano solo sulla curva, che ha area $0$, quindi la differenza tra i due membri è l'area delle parti delle regioni esterne al rettangolo. Se $b = a^{p - 1}$, la curva passa per l'angolo $(a, b)$. Allora la regione sotto la curva sta sotto l'altezza $b$, e la regione a sinistra della curva sta a sinistra di $x = a$, quindi la differenza è $0$. Se $b < a^{p - 1}$, allora $b^{q - 1} < a$, e la regione sotto la curva contiene i punti con $b^{q - 1} < x < a$ e $b < y < x^{p - 1}$. Questo insieme ha area positiva e sta sopra il rettangolo. Se $b > a^{p - 1}$, la regione a sinistra della curva contiene allo stesso modo un insieme di area positiva a destra del rettangolo. In entrambi i casi la disuguaglianza è stretta.
:::

## La disuguaglianza di Hölder

Per esempio, siano $f(x) = x$ e $g(x) = x^2$ su $[0, 1]$. Allora $\int f g = \frac14$, mentre $\lVert f \rVert_2 \lVert g \rVert_2 = (\frac13 \cdot \frac15)^{1/2} \approx 0.258$. Il teorema afferma che il primo numero non supera mai il secondo.

::: theorem thm:lsp-holder (Disuguaglianza di Hölder)
Siano $p$ e $q$ esponenti coniugati e siano $f$ e $g$ funzioni. Allora
$$ \lVert f g \rVert_1 \le \lVert f \rVert_p \, \lVert g \rVert_q . $$ {#eq:lsp-holder}
Per $1 < p < \infty$ e $0 < \lVert f \rVert_p, \lVert g \rVert_q < \infty$, vale l'uguaglianza esattamente quando $|f|^p / \lVert f \rVert_p^p = |g|^q / \lVert g \rVert_q^q$ quasi ovunque.
:::

::: proof
Per $p = 1$, $|f g| \le |f| \, \lVert g \rVert_\infty$ quasi ovunque: basta integrare. Il caso $p = \infty$ è analogo. Sia $1 < p < \infty$. Se $\lVert f \rVert_p = 0$, allora $f = 0$ quasi ovunque, ed entrambi i membri sono $0$. Lo stesso vale per $g$. Se una norma è $\infty$ e l'altra non è $0$, non c'è nulla da dimostrare. Altrimenti poni $F = |f| / \lVert f \rVert_p$ e $G = |g| / \lVert g \rVert_q$, così che $\int F^p = \int G^q = 1$. Per l'@eq:lsp-young-ab in ogni punto,
$$ \int F G \, d\mu \le \frac1p \int F^p \, d\mu + \frac1q \int G^q \, d\mu = 1 , $$
e si ottiene l'@eq:lsp-holder. L'uguaglianza vale esattamente quando la funzione $\frac{F^p}{p} + \frac{G^q}{q} - F G \ge 0$ ha integrale $0$, quindi è $0$ quasi ovunque. Per la @prop:lsp-young-ab questo significa $G = F^{p - 1}$, cioè $G^q = F^p$, quasi ovunque.
:::

Questa è la **disuguaglianza di Hölder**. Per $p = q = 2$ è la disuguaglianza di Cauchy-Schwarz $\int |f g| \le \lVert f \rVert_2 \lVert g \rVert_2$. Nell'esempio precedente $g / f = x$ non è costante, quindi la disuguaglianza è stretta.

## La disuguaglianza di Minkowski

::: theorem thm:lsp-minkowski (Disuguaglianza di Minkowski)
Sia $1 \le p \le \infty$ e siano $f, g \in L^p(\mu)$. Allora $\lVert f + g \rVert_p \le \lVert f \rVert_p + \lVert g \rVert_p$.
:::

::: proof
Per $p = 1$, integra $|f + g| \le |f| + |g|$. Per $p = \infty$ è la stima della @sec:lsp-norms. Sia $1 < p < \infty$. Per l'@eq:lsp-sum-bound, $\lVert f + g \rVert_p < \infty$. Poiché $(p - 1) q = p$, la disuguaglianza di Hölder dà
$$ \int |f| \, |f + g|^{p - 1} \le \lVert f \rVert_p \Big( \int |f + g|^p \Big)^{1/q} = \lVert f \rVert_p \, \lVert f + g \rVert_p^{p - 1} , $$
e lo stesso con $g$ al posto di $f$. Somma le due disuguaglianze e usa $|f + g|^p \le (|f| + |g|) \, |f + g|^{p - 1}$:
$$ \lVert f + g \rVert_p^p \le \big( \lVert f \rVert_p + \lVert g \rVert_p \big) \lVert f + g \rVert_p^{p - 1} . $$
Se $\lVert f + g \rVert_p > 0$, dividi per $\lVert f + g \rVert_p^{p - 1}$.
:::

Questa è la **disuguaglianza di Minkowski**, la disuguaglianza triangolare per $\lVert \cdot \rVert_p$. Dunque $L^p(\mu)$ è uno spazio normato per $1 \le p \le \infty$, con distanza $\lVert f - g \rVert_p$. Per $p = 1$, l'uguaglianza vale ogni volta che $f g \ge 0$. È per questo che la palla unitaria per $p = 1$ nella @fig:lsp-unit-balls ha lati piatti.

## La disuguaglianza di Jensen

Su uno spazio di probabilità l'integrale è una media, e una funzione convessa di una media è al più la media della funzione convessa. Con $\varphi(t) = t^2$ questo dice che $(\int f)^2 \le \int f^2$.

::: proposition prop:lsp-jensen (Disuguaglianza di Jensen)
Sia $\mu(X) = 1$, sia $\varphi$ convessa su un intervallo aperto $I$ e sia $f$ integrabile a valori in $I$. Allora $\int f \, d\mu \in I$, e
$$ \varphi\Big( \int f \, d\mu \Big) \le \int \varphi \circ f \, d\mu , $$ {#eq:lsp-jensen}
dove il secondo membro può essere $\infty$.
:::

::: proof
Sia $t_0 = \int f$. Se $I$ ha un estremo sinistro $\alpha$, allora $f - \alpha > 0$, quindi $\int (f - \alpha) > 0$ per la @prop:lint-zero-ae, e $t_0 > \alpha$. Lo stesso vale per un estremo destro, quindi $t_0 \in I$. Per il @lem:mvt-three-chords, ogni pendenza di una corda di $\varphi$ a sinistra di $t_0$ è minore o uguale a ogni pendenza di una corda a destra. Esiste quindi un numero $c$ compreso tra le une e le altre, tale che
$$ \varphi(t) \ge \varphi(t_0) + c \, (t - t_0) \qquad (t \in I) . $$
Da queste stime sulle pendenze segue anche che $\varphi$ è continua, quindi $\varphi \circ f$ è misurabile. Sta sopra la funzione integrabile $\varphi(t_0) + c (f - t_0)$, quindi il suo integrale è definito, e integrando si ottiene $\int \varphi \circ f \ge \varphi(t_0) + c (t_0 - t_0) = \varphi(t_0)$.
:::

Questa è la **disuguaglianza di Jensen**. P1 la enuncia per i valori attesi (@thm:jensen), e la @sec:lsp-link-p1 confronta le due formulazioni.

## Inclusioni

Su $(0, 1)$ la funzione $x^{-a}$ con $a > 0$ appartiene a $L^p$ esattamente quando $a p < 1$, poiché $\int_0^1 x^{-ap} \, dx$ è finito esattamente in quel caso. Su $(1, \infty)$ appartiene a $L^p$ esattamente quando $a p > 1$. Una potenza grande peggiora un picco vicino a $0$ e migliora una coda vicino a $\infty$. La @fig:lsp-inclusions disegna i due casi.

::: figure fig:lsp-inclusions {fig=n6-lsp-inclusions width=0.95}
A sinistra: $x^{-1/2}$ su $(0, 1]$ (blu) ha area $2$, ma il suo quadrato $x^{-1}$ (arancione) ha area infinita, quindi $x^{-1/2}$ appartiene a $L^1(0, 1)$ e non a $L^2(0, 1)$. A destra: $x^{-1}$ su $[1, \infty)$ (blu) ha area infinita, ma il suo quadrato $x^{-2}$ (arancione) ha area $1$, quindi $x^{-1}$ appartiene a $L^2(1, \infty)$ e non a $L^1(1, \infty)$.
:::

Nessuno dei due spazi $L^1(\mathbb{R})$ e $L^2(\mathbb{R})$ contiene l'altro. Una misura finita non ha code, e la misura di conteggio non ha picchi, quindi in questi due casi vale un'inclusione.

::: proposition prop:lsp-inclusions (Inclusioni)
Sia $1 \le p < r \le \infty$.

1. Se $\mu(X) < \infty$, allora $\lVert f \rVert_p \le \mu(X)^{1/p - 1/r} \lVert f \rVert_r$, quindi $L^r(\mu) \subseteq L^p(\mu)$.
2. Per la misura di conteggio su $\mathbb{N}$, $\lVert x \rVert_r \le \lVert x \rVert_p$, quindi $\ell^p \subseteq \ell^r$.
:::

::: proof
1. Per $r = \infty$, $\int |f|^p \le \lVert f \rVert_\infty^p \, \mu(X)$. Per $r < \infty$, applica la disuguaglianza di Hölder a $|f|^p \cdot 1$ con esponente $\frac{r}{p}$ e il suo coniugato $\frac{r}{r - p}$:
$$ \int |f|^p \le \Big( \int |f|^r \Big)^{p/r} \mu(X)^{1 - p/r} . $$
Eleva entrambi i membri alla potenza $\frac1p$.
2. Se moltiplichi $x$ per una costante, i due membri si moltiplicano per lo stesso numero, quindi puoi supporre $\lVert x \rVert_p = 1$. Allora ogni $|x_k| \le 1$, quindi $|x_k|^r \le |x_k|^p$ e $\sum_k |x_k|^r \le 1$. Per $r = \infty$, ogni $|x_k| \le \lVert x \rVert_p$.
:::

Su uno spazio di probabilità la parte 1 afferma che $\lVert f \rVert_p$ cresce con $p$, come per la $f$ della @fig:lsp-opening.

::: check chk:lsp-holder
1. Trova i coniugati di $4$ e di $\frac54$.
2. Verifica l'@eq:lsp-young-ab per $p = 2$, $a = 3$ e $b = 1$. Quando è un'uguaglianza per $a = 3$?
3. Per quali $p$ la funzione $x^{-1/3}$ appartiene a $L^p(0, 1)$?
:::
