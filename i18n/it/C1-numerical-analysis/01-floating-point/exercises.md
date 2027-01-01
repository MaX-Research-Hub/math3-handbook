---
title: Esercizi
source: content/C1-numerical-analysis/01-floating-point/exercises.md
source_hash: "bb563a9d"
translator: agent
reviewed_by: ""
---

::: exercise exr:flp-single {level=1}
La precisione singola IEEE ha $\beta = 2$, $p = 24$, $e_{\min} = -126$ e $e_{\max} = 127$.

1. Trova $\varepsilon_{\mathrm{mach}}$, $u$, il numero massimo, il numero normale minimo e il numero subnormale minimo, come potenze di 2 e in decimale.
2. Quanti bit richiede questo formato per il segno, l'esponente e le cifre dopo $d_0$?
3. Quante cifre decimali corrette conserva approssimativamente un numero in questo formato?
:::

::: exercise exr:flp-count {level=1}
1. Conta i numeri del sistema $F(2, 3, -1, 2)$ dell'@ex:flp-toy, inclusi i numeri negativi e lo $0$.
2. Dimostra che $F(\beta, p, e_{\min}, e_{\max})$ ha $(e_{\max} - e_{\min} + 1)(\beta - 1) \beta^{p - 1}$ numeri normali positivi e $\beta^{p - 1} - 1$ numeri subnormali positivi.
3. Conta i numeri della doppia precisione. Confronta con le $2^{64}$ successioni di 64 bit e spiega la differenza.
:::

::: exercise exr:flp-tenth {level=1}
1. Trova lo sviluppo binario di $0.1$. Quale blocco di cifre si ripete?
2. Arrotondalo a 53 cifre binarie significative e dimostra che $\operatorname{fl}(0.1) = (1.1001\,1001 \ldots 1001\,1010)_2 \cdot 2^{-4}$, scritto in Go come `0x1.999999999999ap-4`.
3. $\operatorname{fl}(0.1)$ è maggiore o minore di $0.1$? Il suo errore relativo è $5.55 \cdot 10^{-17}$. Esprimilo in unità di $u$.
:::

::: exercise exr:flp-exact {level=1}
1. Quali di questi risultati in doppia precisione coincidono con il numero reale esatto: $\operatorname{fl}(2^{60} + 1)$, $\operatorname{fl}(3/2)$, $\operatorname{fl}(0.75 - 0.5)$, $\operatorname{fl}(1/3)$ e $\operatorname{fl}(2^{-1074}/2)$? Dai una motivazione per ciascuno.
2. Dimostra che per numeri $x \ne y$ della doppia precisione, $\operatorname{fl}(x - y) \ne 0$. Usa il fatto che ogni numero del formato è un multiplo intero di $2^{-1074}$.
3. Un processore che annulla i risultati subnormali portandoli a $0$ viola l'enunciato della parte 2. Trova $x \ne y$ con $x - y$ di grandezza inferiore a $2^{-1022}$.
:::

::: exercise exr:flp-delta-sharp {level=2}
Dimostra la forma più precisa del @thm:flp-rounding: $\operatorname{fl}(x) = x(1 + \delta)$ con $\lvert \delta \rvert \le u/(1 + u)$. Tratta separatamente i casi $\beta^{e} \le \lvert x \rvert < \beta^{e}(1 + u)$ e $\lvert x \rvert \ge \beta^{e}(1 + u)$, e mostra che $x = 1 + u$ raggiunge il limite.
:::

::: exercise exr:flp-product {level=2}
1. Siano $x_1, \dots, x_n$ numeri di $F$ e sia $\hat{P}$ il loro prodotto calcolato in qualsiasi ordine secondo il modello standard, senza overflow e senza risultati al di sotto dell'intervallo normale. Dimostra che $\hat{P} = x_1 \cdots x_n (1 + \theta)$ con $\lvert \theta \rvert \le \gamma_{n - 1}$.
2. Dai un limite analogo per il valore calcolato di $x_1 x_2 / (x_3 x_4)$.
3. Confronta con il @thm:flp-recursive-sum. Perché l'errore relativo di un prodotto è piccolo per tutti i dati, mentre quello di una somma non lo è?
:::

::: exercise exr:flp-sterbenz-fails {level=2}
1. Nel sistema $F(2, 3, -1, 2)$ dell'@ex:flp-toy, trova due numeri $x > y > 0$ la cui differenza non appartiene al sistema. Verifica che non soddisfano $y/2 \le x \le 2y$.
2. Dimostra che la condizione del @lem:flp-sterbenz non può essere indebolita a $y/2 \le x \le 3y$: trova numeri di $F(2, 3, -1, 2)$ con $2y < x \le 3y$ la cui differenza non appartiene al sistema.
3. Verifica che la dimostrazione del @lem:flp-sterbenz funziona in qualsiasi base $\beta$. Poi trova, nel sistema decimale con $p = 3$, numeri $x > 2y > 0$ la cui differenza richiede più di tre cifre.
:::

::: exercise exr:flp-rewrite {level=2}
Riscrivi ogni espressione in modo che non ci sia cancellazione per il dato $x$, e verifica la tua formula in Go per un valore di $x$.

1. $\dfrac{1}{x + 1} - \dfrac{1}{x}$ per $x$ grande.
2. $\sqrt{x^2 + 1} - 1$ per $x$ piccolo.
3. $\sin(a + x) - \sin a$ per $x$ piccolo e $a$ fissato.
:::

::: exercise exr:flp-condition-examples {level=2}
1. Trova $\kappa_f(x)$ per $f(x) = \log x$. Dove è grande?
2. Trova $\kappa_f(x)$ per $f(x) = x^{n}$. Perché non dipende da $x$?
3. Per la somma $f(x) = x_1 + \dots + x_n$, misura una variazione dei dati con $\varepsilon = \max_i \lvert \Delta x_i \rvert / \lvert x_i \rvert$. Dimostra che il numero di condizionamento è $\sum_i \lvert x_i \rvert / \lvert \sum_i x_i \rvert$, e che l'@ex:flp-backward-sum e il @thm:flp-forward-backward danno di nuovo l'@eq:flp-sum-forward.
:::

::: exercise exr:flp-backward-subtraction {level=2}
1. Dimostra che la differenza calcolata $\operatorname{fl}(x - y)$ di due numeri di $F$ è la differenza esatta di $x(1 + \delta)$ e $y(1 + \delta)$, quindi il suo errore all'indietro è al più $u$ quando entrambi i dati possono variare.
2. Ora lascia variare solo $x$. Trova la variazione relativa di $x$ che rende $\operatorname{fl}(x - y)$ esatta, e mostra con un esempio che può essere molto maggiore di $u$.
3. Che cosa ci dice questo sulla scelta della norma nell'@eq:flp-backward-error?
:::

::: exercise exr:flp-float32-sum {level=2 compute=true}
Copia `SumRecursive`, `SumPairwise` e `SumKahan` di `examples/C1/floating` in versioni per `float32`. Estrai $n = 10^{8}$ numeri casuali distribuiti in modo uniforme in $[0, 1]$, conservali in `float32` e sommali con i tre metodi in `float32` e con `SumKahan` in `float64`.

1. Prendi la somma compensata in `float64` come valore esatto e stampa l'errore relativo di ciascun risultato in `float32`.
2. La somma ricorsiva in `float32` smette di crescere vicino a $2^{24} \approx 1.7 \cdot 10^{7}$. Spiega perché, usando $\operatorname{ulp}$.
3. Confronta i tre errori con i limiti del @thm:flp-recursive-sum, della @prop:flp-pairwise e del @thm:flp-kahan, e con la @fig:flp-summation.
:::

::: exercise exr:flp-dekker {level=3}
Questo esercizio dimostra il caso principale dell'enunciato alla base del @thm:flp-kahan. Siano $s \ge y \ge 0$ numeri di un sistema con $\beta = 2$, e sia $t = \operatorname{fl}(s + y)$.

1. Dimostra che $s \le t \le 2s$, e concludi per il @lem:flp-sterbenz che $\operatorname{fl}(t - s) = t - s$.
2. Dimostra che $(t - s) - y$ appartiene a $F$, così che la riga 5 dell'@alg:flp-kahan è esatta.
3. Concludi che per termini non negativi la dimostrazione del @thm:flp-kahan non richiede alcuna ipotesi, purché ogni somma parziale sia almeno pari al termine successivo.
:::

::: exercise exr:flp-running-bound {level=3}
Ripeti la derivazione dell'@eq:flp-running senza eliminare alcun termine. Dimostra che
$$ \lvert \hat{q}_0 - p(x) \rvert \le \frac{u}{1 - u} \Bigl( 2 \sum_{i = 0}^{n} \lvert \hat{q}_i \rvert \lvert x \rvert^{i} - \lvert \hat{q}_0 \rvert - \lvert \hat{q}_n \rvert \lvert x \rvert^{n} \Bigr) $$
quando $\mu$ è calcolato esattamente. Poi calcola a mano il limite per $p(x) = x^2 - 2x + 1$ in $x = 1 + 2^{-27}$, dove il valore calcolato è $0$ e quello esatto è $2^{-54}$.
:::

::: exercise exr:flp-root-condition {level=3}
Sia $r$ uno zero semplice di un polinomio $p$, e sia $p_t(x) = p(x) + t x^{k}$.

1. Dimostra che per $\lvert t \rvert$ abbastanza piccolo il polinomio $p_t$ ha esattamente uno zero $r(t)$ in un intervallo fisso attorno a $r$, e che $r(t)$ è derivabile in $t = 0$ con $r'(0) = -r^{k}/p'(r)$.
2. Concludi l'@eq:flp-root-shift, e che il numero di condizionamento relativo di $r$ come funzione di $a_k \ne 0$ è $\lvert a_k r^{k - 1}/p'(r) \rvert$.
3. Per uno zero $r$ di molteplicità 2, dimostra che una variazione $t$ può spostare lo zero di circa $\sqrt{\lvert t \rvert}$.
:::

::: exercise exr:flp-kahan-full {level=4 source=kahan1965}
Dimostra il @thm:flp-kahan nella sua interezza, senza ipotesi sulla riga 5 dell'@alg:flp-kahan, e trova la costante nel termine $O(nu^2)$. Poi leggi la nota di una pagina di Kahan, che presentò il metodo, e la dimostrazione di [@goldberg1991, Teorema 8].
:::

::: exercise exr:flp-wilkinson-roots {level=4 source=wilkinson1959}
Usa l'@eq:flp-root-shift per calcolare il numero di condizionamento relativo di ogni zero del polinomio di Wilkinson dell'@eq:flp-wilkinson rispetto a $a_{19}$. Spiega perché gli zeri da 10 a 19 diventano complessi con una variazione di $2^{-23}$, mentre quelli fino a 8 restano reali, e confronta con il racconto di Wilkinson.
:::

## Approfondimenti

- Spiega a un amico perché `0.1 + 0.2 == 0.3` è falso in un programma, e perché il valore stampato `0.1` non significa che il numero memorizzato sia esatto.
- Un programma fornisce una risposta errata. Discuti come stabilire se il problema è mal condizionato o se l'algoritmo è instabile, usando la @fig:flp-error-model e gli esempi di questo capitolo.
- È meglio usare un metodo di somma lento ma sempre accurato, oppure uno veloce che è accurato per la maggior parte dei dati? Discuti tenendo conto dei costi e dei limiti della @sec:flp-sums.
- Piccolo progetto: scrivi un programma Go che valuti $(x - 2)^9$ in forma sviluppata in molti punti vicini a 2, con il metodo di Horner e il limite d'errore in esecuzione. Realizza un grafico come la @fig:flp-horner, e mostra dove il segno del valore calcolato è affidabile.
