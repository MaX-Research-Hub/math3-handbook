---
title: Soluzioni
source: content/S22-statistics/08-sampling-distributions/solutions.md
source_hash: "5a481b2e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sdi-parameter
1. $n = 200$, $X = 6$ e $\hat{p} = \frac{6}{200} = 0.03$. Il parametro è la proporzione delle 50 000 lampadine della settimana che non funzionano.
2. (a) Un parametro, perché un censimento misura l'intera popolazione. (b) Una statistica, calcolata da un campione di 30. (c) Una statistica.
3. Ogni estrazione ha probabilità $\frac25$, e le estrazioni sono indipendenti, quindi la probabilità è $\left(\frac25\right)^3 = \frac{8}{125} = 0.064$.
:::

::: answer chk:sdi-simulation
1. $\hat{p} = 0.76$. Nella @fig:sdi-simulate, molti campioni danno valori vicini a 0.44, e quasi nessuno dà un valore vicino a 0.76.
2. `=IF(RAND()<1/6,1,0)`.
3. $\hat{p}$ vale $0$, $\frac12$ oppure $1$ con probabilità $\frac14$, $\frac12$ e $\frac14$.
:::

::: answer chk:sdi-proportion
1. $\sqrt{\frac{0.1 \cdot 0.9}{400}} = \sqrt{0.000225} = 0.015$.
2. Per dimezzare l'errore standard serve un campione quattro volte più grande, quindi circa 2400 persone.
3. $\operatorname{Var}(X + Y) = 4 + 9 = 13$, e la deviazione standard è $\sqrt{13} \approx 3.61$. Questo è minore di $2 + 3 = 5$: le deviazioni standard non si sommano, le varianze sì.
:::

::: answer chk:sdi-mean
1. Il valore atteso è 150 g, e l'errore standard è $\frac{20}{\sqrt{16}} = 5$ g.
2. $\frac{20}{\sqrt{n}} = 2$ dà $\sqrt{n} = 10$, quindi $n = 100$.
3. $\mu = 0.5$ e $\sigma^2 = \frac{4 \cdot 0.25}{4} = 0.25$, quindi $\sigma = 0.5$. L'errore standard della media di 2 estrazioni è $\frac{0.5}{\sqrt2} \approx 0.354$.
:::

::: answer chk:sdi-clt
1. $\operatorname{SE}(\bar{x}) = \frac{12}{6} = 2$, quindi 63 ha punteggio z pari a 1.5. La probabilità è circa $1 - 0.933 = 0.067$.
2. $np = 5$, che è minore di 10. Quindi la curva normale non è una buona approssimazione.
3. $1.96 \operatorname{SE} \approx 0.031$, quindi $\hat{p}$ è compreso tra circa 0.469 e 0.531.
:::

## Esercizi

::: solution exr:sdi-name
(a) Un parametro, relativo a tutti gli studenti. (b) Una statistica, da un campione. (c) Una statistica, da un campione delle uova.
:::

::: solution exr:sdi-phat
La popolazione è l'insieme di tutti gli adulti del paese o della regione dell'indagine. Il parametro è la proporzione di quelli che hanno letto un libro il mese scorso. La statistica è $\hat{p} = \frac{840}{1500} = 0.56$.
:::

::: solution exr:sdi-se-calc
(a) $\sqrt{\frac{0.21}{100}} \approx 0.046$. (b) $\sqrt{\frac{0.21}{400}} \approx 0.023$. Il campione è quattro volte più grande, e l'errore standard è la metà.
:::

::: solution exr:sdi-se-mean
(a) $\frac{15}{5} = 3$. (b) $\frac{15}{10} = 1.5$.
:::

::: solution exr:sdi-four
Per dimezzare l'errore serve un campione quattro volte più grande: circa 200. Per ridurlo a un quarto serve un campione sedici volte più grande: circa 800.
:::

::: solution exr:sdi-var-sum
Per il @thm:sdi-variance-sum, la varianza è $1 + 4 + 4 = 9$, e la deviazione standard è 3.
:::

::: solution exr:sdi-exact-small
$\hat{p}$ assume i valori $0, 0.25, 0.5, 0.75, 1$ con probabilità $0.4096, 0.4096, 0.1536, 0.0256, 0.0016$. Allora $E(\hat{p}) = 0.25 \cdot 0.4096 + 0.5 \cdot 0.1536 + 0.75 \cdot 0.0256 + 1 \cdot 0.0016 = 0.1024 + 0.0768 + 0.0192 + 0.0016 = 0.2$.
:::

::: solution exr:sdi-four-rolls
Il valore atteso è 3.5, e l'errore standard è $\frac{1.708}{\sqrt4} \approx 0.854$. Questo valore è compreso tra le deviazioni standard 1.21 per 2 lanci e 0.76 per 5 lanci nella @fig:sdi-dice.
:::

::: solution exr:sdi-poll-normal
$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.25}{400}} = 0.025$, quindi 0.55 ha punteggio z pari a 2. La probabilità è circa $1 - 0.977 = 0.023$.
:::

::: solution exr:sdi-bags
L'errore standard è $\frac{6}{\sqrt9} = 2$ g. Il valore 497 ha punteggio z pari a $-1.5$, quindi la probabilità è circa $\Phi(-1.5) = 1 - 0.933 = 0.067$.
:::

::: solution exr:sdi-rule
(a) $np = 6 < 10$, quindi no. (b) $np = 20$ e $n(1 - p) = 180$, quindi sì. (c) $np = 5 < 10$, quindi no, anche se $n$ è grande.
:::

::: solution exr:sdi-total
Il totale è $X_1 + \cdots + X_{25}$. Il suo valore atteso è $25 \cdot 150 = 3750$ g. Per il @thm:sdi-variance-sum la sua varianza è $25 \cdot 20^2 = 10000$, quindi la sua deviazione standard è 100 g.
:::

::: solution exr:sdi-town-country
I due errori standard sono uguali, circa $\sqrt{\frac{0.25}{1000}} \approx 0.016$. La formula del @thm:sdi-proportion contiene solo $p$ e $n$, non le dimensioni della popolazione. Il sondaggio in città è estratto da una popolazione più piccola, quindi senza reinserimento il suo errore è leggermente minore, ma la differenza è piccola, come nella Sezione 4.
:::

::: solution exr:sdi-margin
$\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.25}{2500}} = \frac{0.5}{50} = 0.01$. Per la @prop:sdi-95, $\hat{p}$ è entro $1.96 \cdot 0.01 \approx 0.02$ da 0.5, quindi tra circa 0.48 e 0.52. Il sondaggio di 1000 persone ha margine d'errore 0.031; un sondaggio 2.5 volte più grande ha un margine $\sqrt{2.5} \approx 1.58$ volte più piccolo.
:::

::: hint exr:sdi-product-fail
$XY = X^3 = X$, quindi $E(XY) = 0 = E(X)$, e $E(X)E(Y) = 0$. Ma $P(X = 0 \text{ e } Y = 1) = 0$, mentre $P(X = 0)P(Y = 1) = \frac13 \cdot \frac23 = \frac29$. Quindi il viceversa del lemma è falso.
:::

::: hint exr:sdi-difference
La variabile $-Y$ è indipendente da $X$, perché $-Y = -b$ esattamente quando $Y = b$. Applica il @thm:sdi-variance-sum a $X$ e $-Y$, e usa $\operatorname{Var}(-Y) = (-1)^2\operatorname{Var}(Y)$.
:::

::: hint exr:sdi-max-pq
Dimostra che $\frac14 - p(1 - p) = \left(p - \frac12\right)^2$. Un quadrato non è mai negativo, ed è 0 solo quando $p = \frac12$.
:::

::: hint exr:sdi-sample-size
Per l'@exr:sdi-max-pq basta che $\frac{1}{2\sqrt{n}} \le 0.01$, cioè $\sqrt{n} \ge 50$. Per $p = \frac12$ questa condizione è necessaria, quindi la risposta è $n = 2500$.
:::

::: hint exr:sdi-two-groups
I due campioni sono indipendenti, quindi $\hat{p}_1$ e $-\hat{p}_2$ sono indipendenti. Usa l'@exr:sdi-difference e il @thm:sdi-proportion. Il valore è $\sqrt{0.000625 + 0.0004} \approx 0.032$.
:::

::: hint exr:sdi-sim-check
La deviazione standard di 1000 valori simulati è a sua volta una statistica: varia da una simulazione all'altra. Con più campioni simulati, l'istogramma si avvicina alla distribuzione campionaria, e la deviazione standard dei valori si avvicina a 0.098.
:::
