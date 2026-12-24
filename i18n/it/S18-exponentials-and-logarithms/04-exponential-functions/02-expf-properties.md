---
title: "La forma del grafico"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/02-expf-properties.md
source_hash: "e3525294"
translator: agent
reviewed_by: ""
---

Ogni grafico della @fig:expf-family cresce da sinistra a destra, resta sopra l'asse $x$ e si avvicina sempre di più all'asse a sinistra. In questa sezione dimostriamo questi fatti per ogni base $b > 1$. Le basi comprese tra 0 e 1 si ottengono per simmetria.

## Quattro proprietà

::: theorem thm:expf-shape (Il grafico di $b^x$ per $b > 1$)
Sia $b > 1$ e $f(x) = b^x$. Allora:

1. $f(x) > 0$ per ogni numero reale $x$;
2. $f$ è una [[increasing-function|funzione crescente]]: se $x < y$, allora $b^x < b^y$;
3. $f$ è [[one-to-one-function|iniettiva]]: se $b^x = b^y$, allora $x = y$;
4. $f(0) = 1$, $f(x) > 1$ per $x > 0$ e $0 < f(x) < 1$ per $x < 0$.
:::

::: proof
La parte 1 è l'ultimo enunciato della @sec:rexp-bases. La parte 2 è la regola d'ordine per gli esponenti reali, @prop:rexp-order-real. Per la parte 3, sia $x \ne y$, diciamo $x < y$. Allora $b^x < b^y$ per la parte 2, quindi $b^x \ne b^y$. Per la parte 4, $b^0 = 1$, e la parte 2 confronta $b^x$ con $b^0$.
:::

Una funzione crescente è iniettiva, come in S17 (@prop:finv-monotone). Quindi ogni retta orizzontale incontra il grafico al più una volta. La @fig:expf-hline mostra che una retta $y = c$ con $c > 0$ incontra il grafico esattamente una volta, mentre una retta con $c \le 0$ non lo incontra mai. I due risultati seguenti lo dimostrano.

::: figure fig:expf-hline {fig=s18-expf-hline width=0.7}
Rette orizzontali e il grafico di $y = 2^x$. Le rette $y = \frac{1}{2}$, $y = 3$ e $y = 6$ incontrano il grafico esattamente una volta. La retta $y = -1$ non lo incontra.
:::

## Vicino all'asse, ma mai sull'asse

::: proposition prop:expf-left (Piccolo a sinistra, grande a destra)
Sia $b > 1$ e sia $n \ge 1$ un numero intero. Allora
$$ b^{n} > n(b - 1) \qquad \text{e} \qquad 0 < b^{-n} < \frac{1}{n(b - 1)}. $$
:::

::: proof
Poniamo $b = 1 + r$ con $r = b - 1 > 0$. La disuguaglianza di Bernoulli, @prop:dbl-bernoulli, dà $b^n \ge 1 + nr > nr = n(b - 1)$. Allora $b^{-n} = \frac{1}{b^n} < \frac{1}{n(b - 1)}$, e $b^{-n} > 0$ per il @thm:expf-shape.
:::

Quindi $b^x$ supera ogni numero a destra. A sinistra scende sotto ogni numero positivo e resta positivo. Nel linguaggio di S17 l'asse $x$ è un [[horizontal-asymptote|asintoto orizzontale]] del grafico all'estremità sinistra (@def:rfn-horizontal).

::: example ex:expf-gap
Quanto bisogna andare a sinistra perché $2^x < 0.01$? Per la @prop:expf-left con $b = 2$, si ottiene $2^{-n} < \frac{1}{n}$, quindi $n = 100$ basta: $2^x \le 2^{-100} < 0.01$ per ogni $x \le -100$. Questa stima è abbondante. Poiché $2^7 = 128 > 100$, già $2^{-7} < 0.01$, e quindi $2^x < 0.01$ per ogni $x \le -7$. La @fig:expf-asymptote mostra il grafico all'interno di una fascia di altezza $0.01$.
:::

::: figure fig:expf-asymptote {fig=s18-expf-asymptote width=0.85}
L'estremità sinistra di $y = 2^x$. (a) Da $x = -8$ a $x = 1$ la curva si avvicina sempre di più all'asse $x$. (b) Le altezze vicino a 0, per $-10 \le x \le -5$. Per $x \le -7$ la curva resta nella fascia colorata $0 < y < 0.01$, ma non incontra mai l'asse.
:::

Per una soglia qualsiasi $\varepsilon > 0$, scegliamo un numero intero $n$ con $n > \frac{1}{\varepsilon(b - 1)}$. Allora $b^x \le b^{-n} < \varepsilon$ per ogni $x \le -n$. Questa è la condizione della definizione con $M = n$.

::: pitfall pit:expf-zero (La calcolatrice dice 0)
Kim calcola $2^{-2000}$ sulla calcolatrice e ottiene 0. Conclude che il grafico di $2^x$ incontra l'asse $x$ da qualche parte. Ma $2^{-2000} = \frac{1}{2^{2000}}$, un numero positivo con circa 600 zeri dopo la virgola. La calcolatrice lo arrotonda a 0, perché il suo numero positivo più piccolo è molto più grande. Il valore esatto non è mai 0, per il @thm:expf-shape.
:::

## Ogni altezza positiva

::: theorem thm:expf-range (L'immagine di $b^x$)
Sia $b > 0$ con $b \ne 1$. Per ogni numero $c > 0$ esiste esattamente un numero reale $x$ tale che $b^x = c$. Quindi l'[[function-range|immagine]] di $x \mapsto b^x$ è l'insieme di tutti i numeri positivi.
:::

::: proof
Esiste al più un tale $x$, perché la funzione è iniettiva. Mostriamo che ne esiste uno per $b > 1$. Per $0 < b < 1$, applichiamo il risultato alla base $\frac{1}{b}$ e all'esponente $-x$.

Per la @prop:expf-left esistono interi $m < n$ con $b^m \le c \le b^n$. Ora dimezziamo più volte l'intervallo degli esponenti. Partiamo con $r_0 = m$ e $s_0 = n$. Se $r_k$ e $s_k$ sono noti, sia $u$ il loro punto medio. Se $b^u \le c$, poniamo $r_{k+1} = u$ e $s_{k+1} = s_k$; altrimenti poniamo $r_{k+1} = r_k$ e $s_{k+1} = u$. A ogni passo $b^{r_k} \le c \le b^{s_k}$, e l'ampiezza dell'intervallo degli esponenti è $\frac{n - m}{2^k}$.

Gli intervalli $[r_k, s_k]$ sono uno dentro l'altro e le loroampiezze tendono a 0. Per la completezza dei numeri reali (@rem:rexp-complete), un numero $x$ appartiene a tutti. Sia $b^x$ sia $c$ stanno tra $b^{r_k}$ e $b^{s_k}$, per la regola d'ordine. Poniamo $B = b^{n - m}$. Allora $b^{s_k - r_k} = B^{1/2^k}$, e la @prop:rexp-root-bound dà
$$ b^{s_k} - b^{r_k} = b^{r_k}\left(B^{1/2^k} - 1\right) \le b^{n} \cdot \frac{B - 1}{2^k}. $$
Questa ampiezza diventa minore di ogni numero positivo, e due numeri che appartengono a intervalli di ampiezza arbitrariamente piccola sono uguali. Quindi $b^x = c$.
:::

La @fig:expf-bisection mostra i primi passi della dimostrazione per $2^x = 5$. La ricerca parte da $2^2 = 4 \le 5 \le 8 = 2^3$, e i punti medi stringono $x$ tra $2.3125$ e $2.375$ dopo quattro passi. Il Capitolo 7 dà un nome a questo numero: è il logaritmo $\log_2 5 \approx 2.3219$.

::: figure fig:expf-bisection {fig=s18-expf-bisection width=0.85}
La dimostrazione del @thm:expf-range per $2^x = 5$. (a) La retta orizzontale $y = 5$ incontra la curva sopra un punto tra 2 e 3. (b) Dimezzare l'intervallo quattro volte produce $[2, 3]$, $[2, 2.5]$, $[2.25, 2.5]$, $[2.25, 2.375]$ e $[2.3125, 2.375]$, ciascuno disegnato sotto il precedente. La linea tratteggiata indica la soluzione, circa $2.3219$.
:::

## Basi tra 0 e 1

Per $0 < b < 1$ la funzione $b^x = \left(\frac{1}{b}\right)^{-x}$ è l'immagine simmetrica rispetto all'asse $y$ di una funzione esponenziale con base maggiore di 1 (@def:rexp-small-base). Quindi è una [[decreasing-function|funzione decrescente]], è iniettiva e il suo immagine è di nuovo l'insieme di tutti i numeri positivi. Il suo asintoto orizzontale, l'asse $x$, si trova all'estremità destra.

::: proposition prop:expf-summary (La tabella delle proprietà)
Sia $b > 0$ con $b \ne 1$, e sia $f(x) = b^x$.

| | $b > 1$ | $0 < b < 1$ |
|---|---|---|
| dominio | tutti i numeri reali | tutti i numeri reali |
| immagine | tutti i $y > 0$ | tutti i $y > 0$ |
| punto sull'asse $y$ | $(0, 1)$ | $(0, 1)$ |
| ordine | crescente | decrescente |
| asintoto $y = 0$ | all'estremità sinistra | all'estremità destra |
:::

::: proof
La colonna $b > 1$ è data dal @thm:expf-shape, dalla @prop:expf-left e dal @thm:expf-range. La colonna $0 < b < 1$ segue per simmetria rispetto all'asse $y$, che conserva le altezze e trasforma sinistra in destra.
:::

::: check chk:expf-properties
1. Trova un numero intero $n$ tale che $3^x < 0.001$ per ogni $x \le -n$. Usa la @prop:expf-left, poi trova un $n$ più piccolo con una tabella di potenze di 3.
2. Spiega perché l'equazione $5^x = -2$ non ha soluzione e perché $5^x = 2$ ne ha esattamente una.
3. Tra quali due numeri interi si trova la soluzione di $3^x = 20$? Dimezza l'intervallo una volta.
4. Per $b = 0.8$, la funzione $f(x) = b^x$ è crescente o decrescente? Da quale parte si trova il suo asintoto?
:::
