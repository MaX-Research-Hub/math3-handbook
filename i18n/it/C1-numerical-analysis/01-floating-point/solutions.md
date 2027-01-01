---
title: Soluzioni
source: content/C1-numerical-analysis/01-floating-point/solutions.md
source_hash: "dd960ce7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:flp-numbers
1. I numeri normali $(1.d_1)_2 \cdot 2^{e}$ sono $1/2, 3/4$ per $e = -1$, poi $1, 3/2$ e $2, 3$. L'unico numero subnormale positivo è $(0.1)_2 \cdot 2^{-1} = 1/4$.
2. $\operatorname{ulp}(3) = 2^{1 - 52} = 2^{-51} \approx 4.4 \cdot 10^{-16}$. Poiché $2^{9} \le 1000 < 2^{10}$, $\operatorname{ulp}(1000) = 2^{-43} \approx 1.1 \cdot 10^{-13}$. Il numero $2^{-1030}$ è inferiore a $2^{-1022}$, quindi il suo passo è $2^{-1074}$.
3. $2^{24} + 1 = 16777217$. Ogni intero fino a $2^{24}$ ha al massimo 24 cifre binarie, mentre $2^{24} + 1$ ne richiede 25.
:::

::: answer chk:flp-rounding
1. In $[2, 4)$ il passo è $1/2$, quindi $2.6$ viene portato a $2.5$. In $[4, 8)$ il passo è $1$, e $4.5$ è a pari distanza tra $4 = (1.00)_2 \cdot 2^2$ e $5 = (1.01)_2 \cdot 2^2$. L'ultima cifra di $4$ è pari, quindi $4.5$ viene portato a $4$.
2. $1 + 3u$ si trova esattamente a metà tra $1 + 2u$ e $1 + 4u$, quindi è un caso di parità. L'intero $M$ è $2^{52} + 1$ per il primo e $2^{52} + 2$ per il secondo, quindi $\operatorname{fl}(1 + 3u) = 1 + 4u = 1 + 2^{-51}$.
3. No, $7 > 2 \cdot 3$. Ma $7 - 3 = 4$ è rappresentabile in ogni sistema binario, quindi il risultato è esatto comunque: il lemma è una condizione sufficiente, non necessaria.
:::

::: answer chk:flp-sums
1. $\gamma_{999999} = 999999 u / (1 - 999999 u) \approx 1.1 \cdot 10^{-10}$.
2. I termini piccoli prima: le loro somme restano esatte a lungo e, per l'@eq:flp-sum-partial, le somme parziali piccole danno un errore piccolo. Se $1$ viene per primo, $1 + 2^{-60}$ viene arrotondato a $1$ ogni volta.
3. Passo 1: $y = 1$, $t = 1$, $c = 0$, $s = 1$. Passo 2: $y = u$, $t = \operatorname{fl}(1 + u) = 1$, $c = (1 - 1) - u = -u$, $s = 1$. Passo 3: $y = u - (-u) = 2u$, $t = 1 + 2u$, $c = 2u - 2u = 0$, $s = 1 + 2u$, la somma esatta.
:::

::: answer chk:flp-cancellation
1. $\sqrt{x^2 + 1} - x = 1/(\sqrt{x^2 + 1} + x)$.
2. $\cos 10^{-4} \approx 1 - 5 \cdot 10^{-9}$, quindi il fattore è circa $4 \cdot 10^{8}$: circa 8 delle 16 cifre vengono perse, come nella @fig:flp-cancellation.
3. Per $b > 0$. Allora $\sqrt{b^2 - 4ac} \approx b$, e $-b + \sqrt{b^2 - 4ac}$ sottrae numeri quasi uguali.
:::

::: answer chk:flp-conditioning
1. Per $1/x$, $\kappa = \lvert x \cdot (-1/x^2) \cdot x \rvert = 1$. Per $\sin$, $\kappa = \lvert x \cos x / \sin x \rvert$. In $\operatorname{fl}(\pi)$ il seno vale circa $1.22 \cdot 10^{-16}$, quindi $\kappa \approx 2.6 \cdot 10^{16}$ e non ci si può aspettare alcuna cifra corretta di $\sin \pi = 0$.
2. Per $x$ vicino a 1, dove $\lvert x/(x - 1) \rvert$ è grande.
3. $\Delta r \approx 2^{-23} \cdot 20^{19} / 19! \approx 5.1$. Lo zero vero passa a $20.847$: una variazione di $5$ è ben fuori dal campo di validità della stima del primo ordine.
:::

::: answer chk:flp-stability
1. $\operatorname{fl}(xy) = xy(1 + \delta) = \bigl( x(1 + \delta) \bigr) y$, quindi una variazione relativa $\lvert \delta \rvert \le u$ di $x$ rende esatto il risultato.
2. Entrambi gli errori sono $0$. Per il @lem:flp-sterbenz la differenza $2^{-52}$ viene calcolata esattamente, quindi non serve alcuna variazione dei dati.
3. Per la @prop:flp-recurrence-unstable è al massimo $\frac{1}{31} \cdot 10!/30! \approx 4.4 \cdot 10^{-28}$, ben al di sotto degli errori di arrotondamento degli ultimi passi.
:::

::: answer chk:flp-horner
1. $q_3 = 1$, $q_2 = -2$, $q_1 = (-2)(-2) - 2 = 2$, $q_0 = (-2)(2) + 5 = 1$. Quindi $p(-2) = 1$ e $p(x) = (x + 2)(x^2 - 2x + 2) + 1$.
2. Due operazioni in ciascuno degli $n$ passi, quindi $2n$: un prodotto e una somma.
3. Tutti i termini sono positivi in $x = 1$, quindi $\operatorname{cond}(p, 1) = 3/3 = 1$. Una somma di termini positivi non produce cancellazione.
:::

## Esercizi

::: solution exr:flp-single
1. $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.19 \cdot 10^{-7}$ e $u = 2^{-24} \approx 5.96 \cdot 10^{-8}$. Il numero più grande è $(2 - 2^{-23}) \cdot 2^{127} \approx 3.40 \cdot 10^{38}$, il numero normale più piccolo è $2^{-126} \approx 1.18 \cdot 10^{-38}$ e il numero subnormale più piccolo è $2^{-126 - 23} = 2^{-149} \approx 1.40 \cdot 10^{-45}$.
2. Un bit per il segno, 23 per $d_1, \dots, d_{23}$ e 8 per i 254 esponenti e i due valori speciali dell'esponente: 32 bit.
3. Circa $-\log_{10} u \approx 7.2$ cifre decimali.
:::

::: solution exr:flp-count
1. Ci sono 16 numeri normali positivi e 3 numeri subnormali positivi. Con i numeri negativi e $0$ si hanno $2 \cdot 19 + 1 = 39$ numeri.
2. Un numero normale ha $\beta - 1$ scelte per $d_0$, $\beta$ per ciascuna delle altre cifre e $e_{\max} - e_{\min} + 1$ esponenti. Un numero subnormale ha $\beta^{p - 1} - 1$ scelte di cifre non nulle $d_1, \dots, d_{p - 1}$.
3. La doppia precisione ha $2046 \cdot 2^{52}$ numeri normali positivi e $2^{52} - 1$ numeri subnormali positivi, quindi $2(2047 \cdot 2^{52} - 1) + 1 = 2^{64} - 2^{53} - 1$ numeri. La differenza corrisponde alle $2^{53}$ successioni di bit degli infiniti e dei NaN e allo zero $-0$.
:::

::: solution exr:flp-tenth
1. $0.1 = (0.0\,0011\,0011\,0011\ldots)_2$, e il blocco $0011$ si ripete. Quindi $0.1 = (1.1001\,1001\,1001\ldots)_2 \cdot 2^{-4}$, con il blocco $1001$ dopo la virgola.
2. Conserva 13 blocchi dopo la virgola. Le cifre che seguono, $1001\ldots$, superano metà unità nell'ultima posizione, quindi l'ultimo blocco viene arrotondato per eccesso a $1010$. In esadecimale è `0x1.999999999999ap-4`.
3. È maggiore, perché l'arrotondamento è per eccesso. L'errore relativo $5.55 \cdot 10^{-17}$ è circa $u/2$.
:::

::: solution exr:flp-exact
1. Esatto: $3/2$, e $0.75 - 0.5$ per il @lem:flp-sterbenz. Non esatto: $2^{60} + 1$ (intorno a $2^{60}$ la distanza tra i numeri è $2^{8}$), $1/3$ (uno sviluppo binario infinito) e $2^{-1075}$, un caso di parità che viene portato a $0$.
2. $x - y = k \cdot 2^{-1074}$ con $k \ne 0$ intero, quindi $\lvert x - y \rvert \ge 2^{-1074}$, e l'arrotondamento conserva questa disuguaglianza, poiché $2^{-1074}$ è nel formato.
3. $x = 1.5 \cdot 2^{-1022}$ e $y = 2^{-1022}$ sono normali, mentre $x - y = 2^{-1023}$ è subnormale. Se il processore lo azzera, ottieni $\operatorname{fl}(x - y) = 0$ con $x \ne y$.
:::

::: solution exr:flp-delta-sharp
Sia $x > 0$ e $\beta^{e} \le x < \beta^{e + 1}$, quindi $\lvert \operatorname{fl}(x) - x \rvert \le \frac{1}{2} \beta^{e - p + 1} = u \beta^{e}$. Se $x \ge \beta^{e} (1 + u)$, allora $\lvert \delta \rvert \le u \beta^{e} / x \le u/(1 + u)$. Se $\beta^{e} \le x < \beta^{e}(1 + u)$, allora $x$ è inferiore a metà passo sopra $\beta^{e}$, quindi $\operatorname{fl}(x) = \beta^{e}$ e $\lvert \delta \rvert = 1 - \beta^{e}/x < 1 - 1/(1 + u) = u/(1 + u)$. Per $x = 1 + u$ il caso di parità viene portato a $1$, e $\lvert \delta \rvert = u/(1 + u)$ esattamente.
:::

::: solution exr:flp-product
1. Per induzione su $n$. Qualsiasi ordine delle $n - 1$ moltiplicazioni forma il prodotto a partire da due prodotti parziali, ciascuno con meno fattori. Un prodotto parziale di $m$ numeri porta con sé al massimo $m - 1$ fattori $1 + \delta$, e l'ultima moltiplicazione ne aggiunge uno. Quindi l'intero prodotto porta $n - 1$ fattori, e il @lem:nla-gamma dà $\lvert \theta \rvert \le \gamma_{n - 1}$.
2. Scrivi ogni operazione nella forma dell'@eq:flp-model, anche la divisione: $\operatorname{fl}(a/b) = (a/b)(1 + \delta)$. Il valore calcolato è $\hat{z} = z(1 + \delta_1)(1 + \delta_2)(1 + \delta_3)$ per i due prodotti e il quoziente, quindi $\hat{z} = z(1 + \theta)$ con $\lvert \theta \rvert \le \gamma_3$.
3. Gli errori relativi dei fattori si sommano al primo ordine, mentre una somma aggiunge errori assoluti e può essere molto minore dei suoi termini.
:::

::: solution exr:flp-sterbenz-fails
1. $x = 7$ e $y = 5/4$: $x - y = 23/4 = (101.11)_2$ richiede cinque cifre, quindi non è rappresentabile nel sistema. Qui $x > 2y$.
2. $x = 7$ e $y = 5/2$: $2y = 5 < 7 \le 7.5 = 3y$, e $x - y = 9/2 = (100.1)_2$ richiede quattro cifre.
3. La dimostrazione usa solo che $x$ e $y$ sono multipli interi di $\beta^{e - p + 1}$ e che $0 \le M_x - M_y \le M_y < \beta^{p}$. Entrambe valgono in qualsiasi base. In base 10 con $p = 3$, prendi $x = 100$ e $y = 0.123$: $x - y = 99.877$ richiede cinque cifre.
:::

::: solution exr:flp-rewrite
1. $\dfrac{1}{x + 1} - \dfrac{1}{x} = \dfrac{-1}{x(x + 1)}$.
2. $\sqrt{x^2 + 1} - 1 = \dfrac{x^2}{\sqrt{x^2 + 1} + 1}$.
3. $\sin(a + x) - \sin a = 2 \cos\bigl(a + \tfrac{x}{2}\bigr) \sin \tfrac{x}{2}$.

Le nuove formule non sottraggono numeri quasi uguali. Per $x = 10^{8}$ la prima forma della parte 1 dà $-1.0000000003187713 \cdot 10^{-16}$, errata dall'ottava cifra, mentre la seconda dà $-9.999999900000002 \cdot 10^{-17}$, il valore vero arrotondato.
:::

::: solution exr:flp-condition-examples
1. $\kappa = \lvert x \cdot (1/x) / \log x \rvert = 1/\lvert \log x \rvert$, che è grande vicino a $x = 1$, dove $\log x$ è vicino a $0$.
2. $\kappa = \lvert x \cdot n x^{n - 1} / x^{n} \rvert = n$, poiché $(1 + \varepsilon)^{n} \approx 1 + n\varepsilon$.
3. Con $\lvert \Delta x_i \rvert \le \varepsilon \lvert x_i \rvert$ ottieni $\lvert \sum_i \Delta x_i \rvert \le \varepsilon \sum_i \lvert x_i \rvert$, con uguaglianza per $\Delta x_i = \varepsilon \lvert x_i \rvert \operatorname{sign}(s)$. Quindi $\kappa = \sum_i \lvert x_i \rvert / \lvert s \rvert$. La funzione è lineare, quindi il @thm:flp-forward-backward vale con $C = 0$, e l'errore all'indietro $\gamma_{n - 1}$ dell'@ex:flp-backward-sum dà l'@eq:flp-sum-forward divisa per $\lvert s \rvert$.
:::

::: solution exr:flp-backward-subtraction
1. $\operatorname{fl}(x - y) = (x - y)(1 + \delta) = x(1 + \delta) - y(1 + \delta)$ con $\lvert \delta \rvert \le u$. Ciascun dato cambia della quantità relativa $\lvert \delta \rvert \le u$.
2. Serve $\hat{x} - y = (x - y)(1 + \delta)$, quindi $\hat{x} = x + \delta(x - y)$, una variazione relativa $\lvert \delta \rvert \lvert x - y \rvert / \lvert x \rvert$. Per $x = 2^{-60}$ e $y = 1$, il risultato $\operatorname{fl}(2^{-60} - 1) = -1$ ha $\delta = 2^{-60}/(1 - 2^{-60})$, e la variazione relativa di $x$ è circa $2^{-60} / 2^{-60} = 1$, molto maggiore di $u$.
3. L'errore all'indietro dipende da quali dati possono cambiare, quindi un'affermazione di stabilità all'indietro deve specificare quali.
:::

::: solution exr:flp-float32-sum
1. La somma ricorsiva ha un errore relativo vicino a $0.66$, per il motivo della parte 2. Le somme a coppie e quella compensata hanno errori vicini a $u = 2^{-24}$ o minori.
2. Quando la somma corrente raggiunge $2^{24}$, il passo è $2$ e la sua metà è $1$. Un termine inferiore a $1$ va perso nell'arrotondamento, quindi la somma resta a $2^{24} = 16777216$, mentre la somma vera è vicina a $5 \cdot 10^{7}$.
3. Il limite ricorsivo $(n - 1)u \approx 6$ è inutile qui. L'errore della somma a coppie è inferiore a $\gamma_{31} \approx 1.8 \cdot 10^{-6}$, e quello della somma compensata è entro $2u$.
:::

::: hint exr:flp-dekker
Per la parte 1, $s \le s + y \le 2s$, e l'arrotondamento mantiene l'ordine e i numeri $s$ e $2s$. Per la parte 2, $t - s$ è esatto, quindi $(t - s) - y = t - (s + y)$ è meno l'errore di arrotondamento di $\operatorname{fl}(s + y)$, in $F$ per il @lem:flp-two-sum. La sottrazione della riga 5 arrotonda quindi un elemento di $F$, il che non cambia niente.
:::

::: hint exr:flp-running-bound
Conserva $\lvert t_i \rvert \le \lvert x \rvert \lvert \hat{q}_{i + 1} \rvert / (1 - u)$ da $t_i (1 + \epsilon_i) = x \hat{q}_{i + 1}$, e limita $\lvert \hat{q}_i \rvert \le \lvert \hat{q}_i \rvert / (1 - u)$. Per l'esempio, $\hat{q}_2 = 1$, $\hat{q}_1 = -1 + 2^{-27}$ e $\hat{q}_0 = 0$, quindi il limite è circa $3u \approx 3.3 \cdot 10^{-16}$, e l'errore vero $2^{-54} \approx 5.6 \cdot 10^{-17}$ è inferiore a tale limite.
:::

::: hint exr:flp-root-condition
Per la parte 1, $p$ cambia segno in $r$ perché $p'(r) \ne 0$. Scegli $\rho > 0$ con $p(r - \rho) p(r + \rho) < 0$ e $p' \ne 0$ su $[r - \rho, r + \rho]$. Per $\lvert t \rvert$ piccolo vale lo stesso per $p_t$, il che garantisce esattamente uno zero, per il teorema dei valori intermedi e la monotonia. Allora $0 = p_t(r(t)) - p(r) = p'(\xi)(r(t) - r) + t\, r(t)^{k}$ per il teorema del valor medio; dividi per $t$ e fai tendere $t \to 0$. Per la parte 3, vicino a uno zero doppio $p(x) \approx \frac{1}{2} p''(r)(x - r)^2$.
:::
