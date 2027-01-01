---
title: Variabili sub-gaussiane
source: content/C5-data-analysis/10-random-projections/02-jll-subgaussian.md
source_hash: "17329169"
translator: agent
reviewed_by: ""
---

Ogni elemento di $Gx$ è una somma $\sum_j g_j x_j$ di termini indipendenti. Per una matrice di segni la somma non è normale, ma le sue code decrescono alla stessa velocità delle code normali.

## La definizione

::: definition def:jll-subgaussian (Variabile aleatoria sub-gaussiana)
Sia $\sigma \ge 0$. Una variabile aleatoria $X$ è **sub-gaussiana** con **parametro di varianza** $\sigma^2$ quando $\operatorname{E} X = 0$ e
$$ \operatorname{E} e^{tX} \le e^{\sigma^2 t^2 / 2} \quad \text{per ogni } t \in \mathbb{R} . $$ {#eq:jll-subgaussian}
Scrivi $X \in \operatorname{subG}(\sigma^2)$.
:::

::: lean def:jll-subgaussian
:::

Il secondo membro dell'@eq:jll-subgaussian è la funzione generatrice dei momenti di una variabile normale di media 0 e varianza $\sigma^2$ (@prop:mgf-normal). Ne seguono subito tre fatti. Se $X \in \operatorname{subG}(\sigma^2)$, allora $cX \in \operatorname{subG}(c^2 \sigma^2)$ per ogni reale $c$, e $X \in \operatorname{subG}(\tau^2)$ per ogni $\tau \ge \sigma$. La varianza di $X$ è al più $\sigma^2$ (@exr:jll-variance-proxy).

::: proposition prop:jll-gaussian-bounded (Variabili normali e limitate)
1. Se $X$ è normale di media 0 e varianza $\sigma^2$, allora $X \in \operatorname{subG}(\sigma^2)$.
2. Se $a \le X \le b$ e $\operatorname{E} X = 0$, allora $X \in \operatorname{subG}\big((b - a)^2/4\big)$.

In particolare, un segno casuale e una variabile uniforme su $[-1, 1]$ appartengono a $\operatorname{subG}(1)$.
:::

::: proof
Per la parte 1, la @prop:mgf-normal dà $\operatorname{E} e^{tX} = e^{\sigma^2 t^2/2}$, quindi l'@eq:jll-subgaussian vale con uguaglianza. Per la parte 2, il lemma di Hoeffding (@lem:lln-hoeffding-lemma) dà
$$ \operatorname{E} e^{tX} \le e^{t^2 (b - a)^2 / 8} = e^{\sigma^2 t^2 / 2} \quad \text{con } \sigma^2 = \frac{(b - a)^2}{4} . $$
Un segno casuale e la variabile uniforme hanno media 0 e appartengono a $[-1, 1]$, quindi $\sigma^2 = 2^2/4 = 1$.
:::

::: lean prop:jll-gaussian-bounded
:::

Il parametro della parte 2 non è sempre il più piccolo possibile: la variabile uniforme su $[-1, 1]$ appartiene a $\operatorname{subG}(\frac13)$ (@exr:jll-uniform-proxy).

## La stima della coda

::: proposition prop:jll-subgaussian-tail (Code sub-gaussiane)
Sia $X \in \operatorname{subG}(\sigma^2)$ con $\sigma > 0$. Per ogni $s \ge 0$,
$$ P(X \ge s) \le e^{-s^2/(2\sigma^2)} , \qquad P(\lvert X \rvert \ge s) \le 2 e^{-s^2/(2\sigma^2)} . $$ {#eq:jll-subgaussian-tail}
:::

::: proof
Per la maggiorazione di Chernoff (@thm:chernoff-bound) e l'@eq:jll-subgaussian, per ogni $t \ge 0$,
$$ P(X \ge s) \le e^{-ts} \operatorname{E} e^{tX} \le \exp\Big( -ts + \frac{\sigma^2 t^2}{2} \Big) . $$
L'esponente è minimo in $t = s/\sigma^2$, dove vale $-s^2/(2\sigma^2)$. Questa è la prima stima. La variabile $-X$ ha media 0 e $\operatorname{E} e^{t(-X)} = \operatorname{E} e^{(-t)X} \le e^{\sigma^2 t^2/2}$, quindi $-X \in \operatorname{subG}(\sigma^2)$ e $P(X \le -s) \le e^{-s^2/(2\sigma^2)}$. La disuguaglianza di Boole (@thm:union-bound) somma le due code.
:::

::: lean prop:jll-subgaussian-tail
:::

La @fig:jll-subgaussian confronta la stima con tre code esatte.

::: figure fig:jll-subgaussian {fig=c5-jll-subgaussian width=1}
Le code bilaterali $P(\lvert X \rvert \ge s)$ di tre variabili in $\operatorname{subG}(1)$ in funzione di $s$, su scala logaritmica: una variabile normale standard, un segno casuale e una variabile uniforme su $[-1, 1]$. La curva tratteggiata è la stima $2 e^{-s^2/2}$ della @prop:jll-subgaussian-tail. Il segno e la variabile uniforme non hanno coda oltre $s = 1$.
:::

Per una variabile normale standard $Z$, $P(\lvert Z \rvert \ge 3) = 0.0027$ mentre la stima è $2 e^{-4.5} = 0.0222$. La stima è troppo grande, ma il suo esponente è corretto.

## Somme di variabili indipendenti

::: theorem thm:jll-subgaussian-sum (Somme di variabili sub-gaussiane)
Siano $X_1, \dots, X_n$ variabili aleatorie indipendenti con $X_i \in \operatorname{subG}(\sigma_i^2)$, e siano $a_1, \dots, a_n$ numeri reali. Allora
$$ \sum_{i=1}^n a_i X_i \in \operatorname{subG}\Big( \sum_{i=1}^n a_i^2 \sigma_i^2 \Big) . $$ {#eq:jll-subgaussian-sum}
:::

::: proof
La somma ha media 0 per la linearità del valore atteso (@thm:linearity-expectation). Per ogni $t$ le variabili $e^{t a_i X_i}$ sono indipendenti, quindi il valore atteso del loro prodotto è il prodotto dei loro valori attesi (@thm:expectation-product-independent). Con l'@eq:jll-subgaussian nel punto $t a_i$,
$$ \operatorname{E} \exp\Big( t \sum_{i=1}^n a_i X_i \Big) = \prod_{i=1}^n \operatorname{E} e^{(t a_i) X_i} \le \prod_{i=1}^n e^{\sigma_i^2 a_i^2 t^2 / 2} = \exp\Big( \frac{t^2}{2} \sum_{i=1}^n a_i^2 \sigma_i^2 \Big) . $$
:::

::: lean thm:jll-subgaussian-sum
:::

La dimostrazione richiede l'indipendenza. Senza di essa, in generale $X + X = 2X$ appartiene a $\operatorname{subG}(4\sigma^2)$ ma non a $\operatorname{subG}(2\sigma^2)$ (@exr:jll-independence).

Il teorema dà la disuguaglianza di Hoeffding di P1 (@thm:hoeffding) in due righe. Siano $X_1, \dots, X_n$ indipendenti con $a_i \le X_i \le b_i$, e sia $S = \sum_i X_i$. Per la @prop:jll-gaussian-bounded, $X_i - \operatorname{E} X_i \in \operatorname{subG}((b_i - a_i)^2/4)$. Per il @thm:jll-subgaussian-sum e la @prop:jll-subgaussian-tail,
$$ P(S - \operatorname{E} S \ge s) \le \exp\Big( -\frac{2 s^2}{\sum_i (b_i - a_i)^2} \Big) . $$ {#eq:jll-hoeffding}

## Una riga di una proiezione

Sia $g \in \mathbb{R}^d$ con elementi indipendenti in $\operatorname{subG}(1)$, normali o segni, e sia $x \in \mathbb{R}^d$ fisso. Per il @thm:jll-subgaussian-sum, $g^{\mathsf T} x \in \operatorname{subG}(\lVert x \rVert^2)$, e per la @prop:jll-subgaussian-tail
$$ P\big( \lvert g^{\mathsf T} x \rvert \ge s \lVert x \rVert \big) \le 2 e^{-s^2/2} . $$
Quindi ogni elemento di $Gx$ ha una coda normale sulla scala $\lVert x \rVert$. La sezione successiva maggiora la coda di $\lVert Gx \rVert^2$, una somma di $k$ quadrati indipendenti di questi elementi.

::: check chk:jll-subgaussian
1. La variabile $X$ assume i valori $1$ e $-1$ con probabilità $\frac12$ ciascuno. Dimostra che $\operatorname{E} e^{tX} = \cosh t$. Quale parametro di varianza dà la @prop:jll-gaussian-bounded, e quale dà per $3X$?
2. Sia $X \in \operatorname{subG}(\sigma^2)$. $X + X$ appartiene a $\operatorname{subG}(2\sigma^2)$? Quale ipotesi del @thm:jll-subgaussian-sum non è soddisfatta?
3. Per 100 lanci di una moneta equilibrata, che cosa dà l'@eq:jll-hoeffding per $P(\lvert S - 50 \rvert \ge 20)$?
:::
