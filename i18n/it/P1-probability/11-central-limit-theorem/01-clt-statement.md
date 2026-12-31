---
title: Che cosa afferma il teorema
source: content/P1-probability/11-central-limit-theorem/01-clt-statement.md
source_hash: "b3f20088"
translator: agent
reviewed_by: ""
---

Siano $X_1, X_2, \ldots$ variabili aleatorie i.i.d. con media $\mu$ e varianza $\sigma^2$, dove $0 < \sigma^2 < \infty$, e sia $S_n = X_1 + \cdots + X_n$. Per linearità e per la regola della varianza di una somma di variabili indipendenti (@thm:variance-of-sum),
$$ \mathbb{E}[S_n] = n\mu , \qquad \operatorname{Var}(S_n) = n\sigma^2 . $$
La legge di $S_n$ si sposta a destra come $n\mu$ e si allarga come $\sigma\sqrt n$. Per vederne la forma, dobbiamo annullare tutti e due gli effetti.

## La somma standardizzata

::: definition def:standardized-sum (La somma standardizzata)
Siano $X_1, X_2, \ldots$ i.i.d. con media $\mu$ e varianza $\sigma^2 \in (0, \infty)$, e sia $S_n = X_1 + \cdots + X_n$. La **somma standardizzata** è
$$ Z_n = \frac{S_n - n\mu}{\sigma \sqrt n} = \frac{\sqrt n \, (\overline{X}_n - \mu)}{\sigma} . $$ {#eq:clt-standardized}
:::

::: lean def:standardized-sum
:::

Le due forme sono uguali perché $S_n - n\mu = n(\overline{X}_n - \mu)$. Le regole per la media e la varianza di $aX + b$ (@prop:variance-formula) danno
$$ \mathbb{E}[Z_n] = \frac{\mathbb{E}[S_n] - n\mu}{\sigma\sqrt n} = 0 , \qquad \operatorname{Var}(Z_n) = \frac{\operatorname{Var}(S_n)}{\sigma^2 n} = 1 . $$
Quindi ogni $Z_n$ ha media 0 e varianza 1, come la legge normale standard. Il teorema del limite centrale afferma che tutta la legge di $Z_n$ si avvicina alla legge normale standard:
$$ \mathbb{P}(Z_n \le x) \to \Phi(x) \quad \text{per ogni numero reale } x , $$ {#eq:clt-limit}
dove $\Phi$ è la funzione di ripartizione della normale standard (@def:standard-normal-cdf). Nel linguaggio del Capitolo 10, $Z_n$ converge in distribuzione a una variabile normale standard. La @sec:clt-mgf-proof lo dimostra quando $X_1$ ha una funzione generatrice dei momenti vicino a 0 (@thm:clt-mgf), mentre la @sec:clt-general lo enuncia assumendo solo una varianza finita (@thm:clt).

Le condizioni sono poche. Le variabili devono essere indipendenti, avere la stessa legge e avere varianza finita. Nient'altro della legge di $X_1$ conta: può essere discreta o continua, simmetrica o asimmetrica. Solo $\mu$ e $\sigma$ entrano in gioco, attraverso la standardizzazione.

## L'approssimazione normale

In pratica leggiamo @eq:clt-limit al contrario. Per $n$ grande e numeri $a < b$,
$$ \mathbb{P}(a < S_n \le b) = \mathbb{P}\Big(\frac{a - n\mu}{\sigma\sqrt n} < Z_n \le \frac{b - n\mu}{\sigma\sqrt n}\Big) \approx \Phi\Big(\frac{b - n\mu}{\sigma\sqrt n}\Big) - \Phi\Big(\frac{a - n\mu}{\sigma\sqrt n}\Big) . $$ {#eq:clt-approx}
Questo trasforma una domanda su una somma di $n$ variabili, la cui legge esatta può essere difficile da calcolare, in due valori di $\Phi$. Vale la pena ricordare tre valori: $\Phi(1) - \Phi(-1) \approx 0.683$, $\Phi(1.96) - \Phi(-1.96) \approx 0.95$ e $\Phi(3) - \Phi(-3) \approx 0.997$. Una somma cade entro una deviazione standard dalla sua media circa due volte su tre, e entro tre deviazioni standard quasi sempre.

::: example ex:clt-dice-600 (600 dadi)
Lancia 600 dadi equilibrati. Un dado ha $\mu = 3.5$ e $\sigma^2 = \frac{35}{12}$, quindi la somma ha media 2100 e deviazione standard $\sqrt{600 \cdot 35/12} = \sqrt{1750} \approx 41.83$. Qual è la probabilità che la somma sia almeno 2150?

Il valore 2150 è $\frac{50}{41.83} \approx 1.195$ deviazioni standard sopra la media. Per l'@eq:clt-approx,
$$ \mathbb{P}(S_{600} \ge 2150) \approx 1 - \Phi(1.195) \approx 0.116 . $$
Un calcolo esatto, trovando la legge della somma per convoluzione ripetuta, dà $0.1184$. L'approssimazione ha un errore di circa $0.002$, e la @sec:clt-uses mostra come renderlo più piccolo.

Confronta con la legge debole. Nell'@ex:lln-dice, la disuguaglianza di Chebyshev dava $\mathbb{P}(|S_{600} - 2100| \ge 300) \le 0.019$. Il valore 300 corrisponde a $7.17$ deviazioni standard, e l'approssimazione normale dà $2(1 - \Phi(7.17)) \approx 7.4 \cdot 10^{-13}$. Il valore esatto è $6.5 \cdot 10^{-13}$. La maggiorazione di Chebyshev è vera, ma è maggiore del valore reale di un fattore $10^{10}$.
:::

## Forma e asimmetria

La @fig:clt-dice mostrava dadi, la cui legge è simmetrica rispetto alla media. Una legge asimmetrica ha bisogno di un $n$ più grande. Sia $X_i$ esponenziale con media 1 (@def:exponential-law), quindi $\mu = \sigma = 1$. La somma $S_n$ ha densità gamma $\frac{x^{n-1} e^{-x}}{(n-1)!}$ per $x > 0$ (@def:gamma-law), e $Z_n = \frac{S_n - n}{\sqrt n}$ ha densità $\sqrt n \, g_n(n + \sqrt n z)$, dove $g_n$ è quella densità gamma. La @fig:clt-exponential la disegna. Il picco di $Z_n$ è in $z = -\frac{1}{\sqrt n}$, a sinistra di 0, e la coda destra è più lunga della sinistra. Tutti e due i difetti si annullano al crescere di $n$, ma lentamente.

::: figure fig:clt-exponential {fig=p1-clt-exponential width=1}
La densità della somma standardizzata $Z_n$ di $n$ variabili esponenziali con media 1, per $n = 1, 3, 10, 50$, con la densità normale standard $\varphi$ (tratteggiata). Per $n = 1$ la densità salta da 0 a 1 in $z = -1$. Le altre curve sono asimmetriche a destra, con il picco in $z = -\frac{1}{\sqrt n}$. Le loro distanze massime da $\varphi$ sono $0.161$, $0.070$ e $0.028$.
:::

Il terzo momento misura l'asimmetria. Sia $Y_i = \frac{X_i - \mu}{\sigma}$ e $\gamma = \mathbb{E}[Y_1^3]$. Allora $Z_n = \frac{1}{\sqrt n}(Y_1 + \cdots + Y_n)$. Sviluppa il cubo della somma. Un termine $Y_i Y_j Y_k$ con un indice che appare una sola volta ha media 0, perché le variabili sono indipendenti e ognuna ha media 0 (@thm:expectation-product-independent). Restano solo gli $n$ termini $Y_i^3$, quindi
$$ \mathbb{E}[Z_n^3] = \frac{n\gamma}{n^{3/2}} = \frac{\gamma}{\sqrt n} . $$
La legge normale standard ha terzo momento 0. Per la legge esponenziale $\gamma = 2$, e l'asimmetria di $Z_n$ è $\frac{2}{\sqrt n}$. È $0.28$ per $n = 50$ e $0.02$ per $n = 10000$. Per una legge simmetrica $\gamma = 0$, e l'approssimazione è migliore fin dall'inizio. La @sec:clt-berry-esseen trasforma questo in una maggiorazione dell'errore.

::: pitfall pit:clt-not-the-data (Il teorema riguarda le somme, non i dati)
Il teorema del limite centrale non afferma che i dati diventino normali quando sono molti. Un campione di 10000 tempi di attesa esponenziali ha un istogramma che sembra esponenziale, non normale. Il teorema riguarda un numero calcolato dal campione, la somma o la media, su molte ripetizioni dell'intero campione. Non afferma nemmeno che $S_n$ converga: $S_n$ si allarga come $\sqrt n$ e non ha legge limite. Solo la somma standardizzata $Z_n$ ne ha una.
:::

::: check chk:clt-statement
1. Sia $X_i$ uguale a 1 o 0 con probabilità $p$ e $1 - p$. Scrivi $Z_n$ in termini di $S_n$, $n$ e $p$.
2. I tempi di attesa a uno sportello sono i.i.d. con media 2 minuti e deviazione standard 2 minuti. Approssima la probabilità che 100 clienti aspettino in tutto più di 230 minuti.
3. Perché il teorema richiede $\sigma^2 > 0$?
:::
