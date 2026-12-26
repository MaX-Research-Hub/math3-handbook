---
title: Il teorema di fattorizzazione di Weierstrass
source: content/N5-complex-analysis/11-entire/03-ent-weierstrass.md
source_hash: "14115956"
translator: agent
reviewed_by: ""
---

Siano $a_1, a_2, \dots$ numeri complessi non nulli con $|a_n| \to \infty$. Esiste una funzione intera con esattamente questi zeri? Se $\sum 1/|a_n| < \infty$, il prodotto $\prod (1 - z/a_n)$ converge localmente uniformemente per il @thm:ent-product-holomorphic, ed è una funzione di questo tipo. Per $a_n = n$ il prodotto diverge in ogni $z \ne 0$: i suoi fattori sono positivi per $z = -x < 0$, e $\sum x/n = \infty$. Il prodotto del seno evitava questo problema accoppiando $n$ con $-n$. Weierstrass trovò un metodo che funziona per ogni successione.

## Fattori elementari

L'idea è moltiplicare $1 - w$ per un'esponenziale che annulli i primi termini del suo logaritmo. Poiché $\operatorname{Log}(1 - w) = -w - \frac{w^2}{2} - \cdots$ per $|w| < 1$, il fattore $(1 - w) e^{w + w^2/2 + \cdots + w^p/p}$ è $e$ elevato a una serie di potenze che inizia con $w^{p + 1}$.

::: definition def:ent-elementary-factor (Fattore elementare)
I **fattori elementari** sono le funzioni intere
$$ E_0(w) = 1 - w , \qquad E_p(w) = (1 - w) \exp \Big( w + \frac{w^2}{2} + \cdots + \frac{w^p}{p} \Big) \quad (p \ge 1) . $$
:::

::: lean def:ent-elementary-factor
:::

Ogni $E_p$ ha un solo zero, in $w = 1$, ed è semplice. Vicino a $w = 0$, $E_p(w)$ è uguale a $1$ a meno dell'ordine $p + 1$, con una stima che vale su tutto il disco chiuso.

::: proposition prop:ent-elementary-bound (Stima per i fattori elementari) {lean="none: needs the signs of the Taylor coefficients of an elementary factor; the proof is long"}
Per $p \ge 0$ e $|w| \le 1$,
$$ |1 - E_p(w)| \le |w|^{p + 1} . $$ {#eq:ent-elementary-bound}
:::

::: proof
Per $p = 0$ vale l'uguaglianza. Sia $p \ge 1$ e $q(w) = w + \cdots + w^p/p$. Allora $q'(w) = 1 + w + \cdots + w^{p-1}$ e $(1 - w) q'(w) = 1 - w^p$, quindi
$$ E_p'(w) = -e^{q(w)} + (1 - w) q'(w) e^{q(w)} = -w^p e^{q(w)} . $$
La serie di potenze di $e^{q(w)}$ ha coefficienti non negativi, poiché $q$ ha coefficienti positivi. Quindi $-E_p'(w) = \sum_{k \ge p} c_k w^k$ con tutti i $c_k \ge 0$. Integra da $0$: $1 - E_p(w) = \sum_{k \ge p} \frac{c_k}{k + 1} w^{k + 1} = \sum_{j \ge p + 1} b_j w^j$ con tutti i $b_j \ge 0$. Per $w = 1$ si ottiene $\sum_j b_j = 1 - E_p(1) = 1$. Quindi per $|w| \le 1$,
$$ |1 - E_p(w)| \le \sum_{j \ge p + 1} b_j |w|^{j} \le |w|^{p + 1} \sum_{j} b_j = |w|^{p + 1} . $$
:::

La @fig:ent-elementary confronta i primi tre fattori sul segmento reale $[-1, 1]$. Intorno a $0$ ogni nuovo termine dell'esponenziale guadagna una potenza di $|w|$.

::: figure fig:ent-elementary {fig=n5-ent-elementary width=0.55}
I valori $|1 - E_p(x)|$ per $p = 0$, $1$ e $2$ e $-1 \le x \le 1$, su scala logaritmica (linea piena), con le stime $|x|^{p+1}$ dell'@eq:ent-elementary-bound (linea tratteggiata). Per $x = 1/2$ i valori sono $0.5$, $0.176$ e $0.066$, sotto le stime $0.5$, $0.25$ e $0.125$. Per $x = 1$ tutti i valori e le stime sono $1$.
:::

## Funzioni intere con zeri assegnati

::: theorem thm:ent-weierstrass (Teorema di fattorizzazione di Weierstrass) {lean="none: rests on prop:ent-elementary-bound"}
1. Siano $a_1, a_2, \dots$ numeri complessi non nulli con $|a_n| \to \infty$, dove un numero può comparire più volte, e sia $m \ge 0$. Siano $p_1, p_2, \dots$ interi $p_n \ge 0$ tali che
$$ \sum_{n} \Big( \frac{r}{|a_n|} \Big)^{p_n + 1} < \infty \qquad \text{per ogni } r > 0 . $$ {#eq:ent-weierstrass-condition}
Allora
$$ P(z) = z^m \prod_{n=1}^{\infty} E_{p_n} \Big( \frac{z}{a_n} \Big) $$ {#eq:ent-weierstrass-product}
converge localmente uniformemente su $\mathbb{C}$. È una funzione intera i cui zeri sono $0$, di ordine $m$, e i punti $a_n$, ciascuno di ordine pari al numero di volte in cui compare. La scelta $p_n = n - 1$ soddisfa l'@eq:ent-weierstrass-condition per ogni successione di questo tipo.
2. Sia $f \ne 0$ intera, con uno zero di ordine $m \ge 0$ in $0$ e con gli altri zeri $a_n$, ripetuti secondo i loro ordini. Allora $f = e^{g} P$ per una funzione intera $g$ e il prodotto $P$ del punto 1.
:::

::: proof
1. Fissa $r > 0$. Per tutti tranne un numero finito di $n$ si ha $|a_n| \ge r$, e allora $|z/a_n| \le 1$ per $|z| \le r$. Per questi $n$, la @prop:ent-elementary-bound dà $|1 - E_{p_n}(z/a_n)| \le (r/|a_n|)^{p_n + 1}$ per $|z| \le r$. I fattori rimanenti, in numero finito, sono limitati sul disco. Quindi l'@eq:ent-weierstrass-condition dà $\sum_n \sup_{|z| \le r} |1 - E_{p_n}(z/a_n)| < \infty$, e il @thm:ent-product-holomorphic si applica su $D(0, r)$ per ogni $r$. Il fattore $E_{p_n}(z/a_n)$ ha un solo zero semplice, in $a_n$, quindi il punto 2 del @thm:ent-product-holomorphic dà gli zeri e i loro ordini. Per $p_n = n - 1$, tutti tranne un numero finito di $n$ hanno $|a_n| \ge 2r$, e per essi $(r/|a_n|)^{n} \le 2^{-n}$.

2. La funzione $f/P$ è olomorfa su $\mathbb{C}$ privato degli zeri di $P$. In ogni zero, $f$ e $P$ hanno lo stesso ordine, quindi per la @prop:cif-factor il quoziente ha una singolarità eliminabile con valore non nullo. Dunque $f/P$ è una funzione intera senza zeri. Per il @cor:cint-log-simply-connected ammette un logaritmo $g$ su $\mathbb{C}$: $f/P = e^{g}$.
:::

Il nome **teorema del prodotto di Weierstrass** è usato anche per il @thm:ent-weierstrass. Il fattore $e^{g}$ nel punto 2 non è in generale unico: il prodotto dipende dalla scelta dei $p_n$, e cambiare i $p_n$ cambia $g$. Il teorema di Hadamard nella @sec:ent-hadamard fa una scelta canonica per le funzioni di crescita finita.

Due casi sono comuni. Se $\sum 1/|a_n| < \infty$, allora $p_n = 0$ funziona, e $P(z) = z^m \prod (1 - z/a_n)$. Se $\sum 1/|a_n|^{2} < \infty$, allora $p_n = 1$ funziona, e
$$ P(z) = z^m \prod_{n=1}^{\infty} \Big( 1 - \frac{z}{a_n} \Big) e^{z/a_n} . $$
Per $a_n = n$ e $a_n = -n$ si ottiene $z \prod_{n \ne 0} (1 - z/n) e^{z/n}$. I fattori per $n$ e $-n$ moltiplicati danno $1 - z^2/n^2$, quindi questo prodotto è $\sin(\pi z)/\pi$.

Per i soli zeri $a_n = -n$, $p_n = 1$ dà
$$ G(z) = z \prod_{n=1}^{\infty} \Big( 1 + \frac{z}{n} \Big) e^{-z/n} , $$
una funzione intera con zeri semplici in $0, -1, -2, \dots$. Il Capitolo 12 mostra che $1/\Gamma(z) = e^{\gamma z} G(z)$, dove $\gamma$ è la costante di Eulero. Per la successione lenta $a_n = \log(n + 1)$ nessuna costante $p$ funziona, poiché $\sum (\log n)^{-k} = \infty$ per ogni $k$. La scelta $p_n = n - 1$ funziona ancora (@exr:ent-weierstrass-proof).

::: check chk:ent-weierstrass
1. Scrivi $E_1(w)$ e $E_2(w)$, e verifica che $E_1(w) = 1 - \frac{w^2}{2} + \cdots$ intorno a $0$.
2. Quale $p$ fa convergere $\prod E_p(z/a_n)$ per $a_n = n^{2/3}$?
3. Sia $f$ intera senza zeri. Che cosa dice il punto 2 del @thm:ent-weierstrass su $f$?
:::
