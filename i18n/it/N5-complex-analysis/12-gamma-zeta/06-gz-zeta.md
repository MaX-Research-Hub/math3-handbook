---
title: La funzione zeta
source: content/N5-complex-analysis/12-gamma-zeta/06-gz-zeta.md
source_hash: "34063499"
translator: agent
reviewed_by: ""
---

Eulero studiò le somme $\sum n^{-k}$ per interi $k \ge 2$ e trovò la loro forma come prodotto sui numeri primi. Riemann estese gli esponenti ai numeri complessi e studiò la somma come funzione di una variabile complessa. Seguendolo, scriviamo $s = \sigma + it$ con $\sigma, t$ reali.

## La serie

Per $n \ge 1$ poniamo $n^{-s} = e^{-s \ln n}$. Allora $|n^{-s}| = n^{-\sigma}$ e $n^{-s}$ è una funzione intera di $s$.

::: definition def:gz-zeta (Funzione zeta di Riemann)
Per $\operatorname{Re} s > 1$ la **funzione zeta di Riemann** è
$$ \zeta(s) = \sum_{n = 1}^{\infty} \frac{1}{n^s} . $$ {#eq:gz-zeta}
:::

::: lean def:gz-zeta
:::

Su ogni semipiano $\sigma \ge \sigma_0 > 1$ i termini sono limitati da $n^{-\sigma_0}$ e $\sum n^{-\sigma_0}$ converge. Per il criterio di Weierstrass (@prop:nsp-m-test) la serie vi converge uniformemente, quindi $\zeta$ è olomorfa su $\operatorname{Re} s > 1$ per il @thm:cif-weierstrass. Per $s = \sigma$ reale è la somma di N1 e $\zeta(\sigma) \to \infty$ per $\sigma \to 1^+$, poiché la [[harmonic-series|serie armonica]] diverge. Nel Capitolo 6 abbiamo calcolato $\zeta(2) = \frac{\pi^2}{6}$ (@prop:res-basel). I valori nei numeri pari arrivano nella @sec:gz-functional-equation.

## Il prodotto di Eulero

::: theorem thm:gz-euler-product (Prodotto di Eulero)
Per $\operatorname{Re} s > 1$,
$$ \zeta(s) = \prod_{p} \frac{1}{1 - p^{-s}} = \lim_{N \to \infty} \prod_{p \le N} \frac{1}{1 - p^{-s}} , $$ {#eq:gz-euler-product}
dove $p$ percorre i primi in ordine crescente. Inoltre $\zeta(s) \ne 0$ per $\operatorname{Re} s > 1$.
:::

::: proof
Per un primo $p$ si ha $|p^{-s}| < 1$ e la serie geometrica dà $\frac{1}{1 - p^{-s}} = \sum_{k \ge 0} p^{-ks}$. Moltiplichiamo queste serie assolutamente convergenti relative ai primi $p \le N$. Un prodotto di termini è della forma $(p_1^{k_1} \cdots p_r^{k_r})^{-s}$ e, per il [[fundamental-theorem-of-arithmetic|teorema fondamentale dell'aritmetica]], ogni intero i cui fattori primi sono tutti al più $N$ compare esattamente una volta. Quindi
$$ \prod_{p \le N} \frac{1}{1 - p^{-s}} = \sum_{n \in S_N} \frac{1}{n^s} , $$
dove $S_N$ è l'insieme degli interi $n \ge 1$ tutti i cui fattori primi sono al più $N$. Ogni $n \le N$ appartiene a $S_N$, quindi la differenza da $\zeta(s)$ è al più $\sum_{n > N} n^{-\sigma}$, che tende a $0$.

Per la seconda affermazione, $|1 - p^{-s}| \le 1 + p^{-\sigma}$ e, per lo stesso sviluppo, $\prod_{p \le N} (1 + p^{-\sigma}) \le \sum_{n \le M} n^{-\sigma} \le \zeta(\sigma)$ per un $M$ grande. Ciascun prodotto parziale nell'@eq:gz-euler-product ha modulo almeno $\frac{1}{\zeta(\sigma)}$, e lo stesso vale per il limite.
:::

::: lean thm:gz-euler-product
:::

La formula @eq:gz-euler-product è il **prodotto di Eulero** di $\zeta$. È l'unicità della fattorizzazione, scritta come identità tra funzioni. La @fig:gz-euler-product mostra i prodotti parziali per $s = 2$.

::: figure fig:gz-euler-product {fig=n5-gz-euler-product width=0.52}
I prodotti parziali di Eulero $\prod_{p \le x} (1 - p^{-2})^{-1}$ (colorati) e le somme parziali $\sum_{n \le x} n^{-2}$ (tratteggiata) per $1 \le x \le 60$, rispetto a $\frac{\pi^2}{6} = 1.6449$. Il prodotto salta solo nei primi e sta sopra la somma, poiché contiene tutti i termini $n^{-2}$ con $n \le x$ e altri ancora. Per $x = 60$ il prodotto vale $1.6396$ e la somma vale $1.6284$.
:::

Il teorema dà la dimostrazione di Eulero che i primi sono infiniti. Se fossero finiti, il prodotto per $s = \sigma > 1$ rimarrebbe limitato per $\sigma \to 1^+$, mentre $\zeta(\sigma) \to \infty$. Prendendo i logaritmi si ottiene di più. Per $\sigma > 1$,
$$ \ln \zeta(\sigma) = \sum_p -\ln(1 - p^{-\sigma}) = \sum_p \frac{1}{p^\sigma} + O(1) , $$
poiché i termini dei logaritmi con $p^{-2\sigma}$ e potenze superiori danno al più $\sum_p \frac{1}{p(p - 1)} < 1$. Per $\sigma \to 1^+$ il primo membro tende a $\infty$, quindi $\sum_p \frac1p$ diverge.

## Il prolungamento al semipiano Re s > 0 {#sec:gz-zeta-half-plane}

::: theorem thm:gz-zeta-continuation (Prolungamento della funzione zeta a Re s > 0)
La funzione $\zeta(s) - \frac{1}{s - 1}$ si estende a una funzione olomorfa sul semipiano $\operatorname{Re} s > 0$. Quindi $\zeta$ si estende a una funzione meromorfa su $\operatorname{Re} s > 0$ il cui unico polo è un polo semplice in $1$ di residuo $1$.
:::

::: proof
Per $\operatorname{Re} s > 1$ si ha $\frac{1}{s - 1} = \int_1^\infty x^{-s} \, dx$, e dunque
$$ \zeta(s) - \frac{1}{s - 1} = \sum_{n = 1}^{\infty} \int_n^{n + 1} \big( n^{-s} - x^{-s} \big) \, dx . $$ {#eq:gz-zeta-minus-pole}
Ciascun termine è una funzione intera, per la @prop:cif-integral-holomorphic. Per $n \le x \le n + 1$,
$$ |n^{-s} - x^{-s}| = \Big| s \int_n^x u^{-s - 1} \, du \Big| \le \frac{|s|}{n^{\sigma + 1}} . $$
Quindi sull'insieme $\sigma \ge \sigma_0 > 0$, $|s| \le R$ l'$n$-esimo termine è al più $R n^{-\sigma_0 - 1}$. Per il criterio di Weierstrass la serie vi converge uniformemente e la sua somma è olomorfa su $\operatorname{Re} s > 0$. Questo dà il prolungamento. La funzione $\frac{1}{s - 1}$ ha un polo semplice in $1$ di residuo $1$.
:::

::: lean thm:gz-zeta-continuation
:::

Una seconda formula per il prolungamento usa la serie alternata. Per $\operatorname{Re} s > 1$,
$$ \big( 1 - 2^{1 - s} \big) \zeta(s) = \sum_{n = 1}^{\infty} \frac{(-1)^{n + 1}}{n^s} , $$ {#eq:gz-eta}
poiché $2^{1 - s} \zeta(s) = \sum 2 (2n)^{-s}$ sottrae due volte i termini pari. Il secondo membro converge per $\operatorname{Re} s > 0$ e qui la sua somma è olomorfa (@exr:gz-eta). Quindi l'@eq:gz-eta vale su $\operatorname{Re} s > 0$. Per $\sigma$ reale con $0 < \sigma < 1$ la serie alternata è positiva e $1 - 2^{1 - \sigma} < 0$. Quindi $\zeta(\sigma) < 0$ su $(0, 1)$ e qui $\zeta$ non ha zeri reali.

::: check chk:gz-zeta
1. Trova i fattori dell'@eq:gz-euler-product per $p = 2$ e $p = 3$ con $s = 2$, e il loro prodotto.
2. Perché l'@eq:gz-euler-product mostra che $\zeta(\sigma) > 1$ per $\sigma > 1$ reale?
3. Calcola il residuo di $\zeta(s)^2$ in $s = 1$, sapendo che $\zeta(s) - \frac{1}{s - 1} \to \gamma$ per $s \to 1$.
:::
