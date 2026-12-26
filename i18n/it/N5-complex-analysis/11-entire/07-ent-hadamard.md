---
title: Il teorema di fattorizzazione di Hadamard
source: content/N5-complex-analysis/11-entire/07-ent-hadamard.md
source_hash: "6bd61e50"
translator: agent
reviewed_by: ""
---

Il fattore $e^{g}$ nel teorema di Weierstrass può essere qualsiasi funzione intera priva di zeri. Per le funzioni di ordine finito Hadamard dimostrò che $g$ è un polinomio e che il prodotto si può prendere con un unico fattore elementare fisso. Allora gli zeri determinano la funzione a meno di un numero finito di costanti.

## Genere

::: definition def:ent-genus (Genere)
Siano $a_1, a_2, \dots$ numeri complessi non nulli con $|a_n| \to \infty$ ed esponente di convergenza finito. Il [genere]{.idx} della successione è il più piccolo intero $p \ge 0$ tale che $\sum_n |a_n|^{-(p + 1)} < \infty$. Il prodotto $\prod_n E_p(z/a_n)$ per questo $p$ è il [prodotto canonico]{.idx} della successione.
:::

::: lean def:ent-genus
:::

Per il @thm:ent-weierstrass con tutti i $p_n$ uguali a $p$, il prodotto canonico converge ed è intero. Se $\lambda$ è l'esponente di convergenza, allora $p \le \lambda \le p + 1$. Gli zeri di $\sin \pi z$ diversi da $0$ hanno genere $1$, e quelli di $\cos \sqrt{z}$ hanno genere $0$.

## Il teorema

::: theorem thm:ent-hadamard (Teorema di fattorizzazione di Hadamard) {lean="none: the factorization theorem of Hadamard is not in Mathlib; the proof is long"}
Sia $f$ intera di ordine finito $\rho$, con uno zero di ordine $m \ge 0$ in $0$ e gli altri zeri $a_1, a_2, \dots$, contati con le loro molteplicità. Sia $p$ l'intero con $p \le \rho < p + 1$. Allora $\sum_n |a_n|^{-(p + 1)} < \infty$ e
$$ f(z) = z^m e^{g(z)} \prod_{n} E_p \Big( \frac{z}{a_n} \Big) $$ {#eq:ent-hadamard}
con un polinomio $g$ di grado al più $p$.
:::

::: proof
Sia $f_0(z) = f(z)/z^m$. È intera con $f_0(0) \ne 0$. Su $|z| = r \ge 1$ si ha $|f_0| \le |f|$, quindi $f_0$ soddisfa le stesse maggiorazioni $M(r) \le e^{r^{\lambda}}$. Fissa $\lambda$ con $\rho < \lambda < p + 1$. Per la @prop:ent-zero-count, $\sum |a_n|^{-(p + 1)} < \infty$ e $n(R) \le R^{\lambda}$ per $R$ sufficientemente grande. Per il @thm:ent-weierstrass con $p_n = p$, si ha $f_0 = e^{g} P$ con $P = \prod E_p(z/a_n)$ e $g$ intera.

Passo 1. Dalla dimostrazione della @prop:ent-elementary-bound, $E_p'(w)/E_p(w) = -w^p/(1 - w)$. Quindi l'@eq:ent-log-derivative dà, al di fuori degli zeri,
$$ \frac{f_0'}{f_0}(z) = g'(z) + \sum_n \frac{(z/a_n)^p}{z - a_n} . $$
Ogni termine è $\frac{1}{z - a_n}$ più un polinomio di grado inferiore a $p$. Deriva $p$ volte, termine a termine (@cor:cif-series):
$$ \Big( \frac{f_0'}{f_0} \Big)^{(p)}(z) = g^{(p + 1)}(z) + (-1)^p p! \sum_n \frac{1}{(z - a_n)^{p + 1}} . $$ {#eq:ent-hadamard-product}

Passo 2. Fissa $R$ senza zeri su $|z| = R$, e poni $\beta_a(z) = \frac{R(z - a)}{R^2 - \bar a z}$ come nella @sec:ent-jensen. Come nella dimostrazione del @thm:ent-jensen, $F = f_0 / \prod_{|a_n| < R} \beta_{a_n}$ non ha zeri in un disco $D(0, R')$ con $R' > R$, e $|F| = |f_0|$ su $|z| = R$. Qui scrivi $F = e^{H}$. La formula di Schwarz (@prop:harm-schwarz-formula) per $H(Rz)$ dà, per $|z| < R$,
$$ H(z) = \frac{1}{2\pi} \int_0^{2\pi} \frac{Re^{it} + z}{Re^{it} - z} \log |f_0(Re^{it})| \, dt + i \operatorname{Im} H(0) . $$
Deriviamo $p + 1$ volte sotto il segno di integrale (@prop:cif-integral-holomorphic). D'altra parte, $H' = F'/F$ è $f_0'/f_0$ meno la somma di $\beta_a'/\beta_a = \frac{1}{z - a} + \frac{\bar a}{R^2 - \bar a z}$ su $|a_n| < R$. Con l'@eq:ent-hadamard-product si ottiene
$$ \begin{aligned} g^{(p + 1)}(z) = {} & - (-1)^p p! \sum_{|a_n| > R} \frac{1}{(z - a_n)^{p + 1}} + p! \sum_{|a_n| < R} \frac{\bar a_n^{\, p + 1}}{(R^2 - \bar a_n z)^{p + 1}} \\ & + \frac{(p + 1)!}{\pi} \int_0^{2\pi} \frac{Re^{it}}{(Re^{it} - z)^{p + 2}} \log |f_0(Re^{it})| \, dt . \end{aligned} $$

Passo 3. Fissa $z$ e fai tendere $R$ a $\infty$ lungo valori senza zeri su $|z| = R$. Prendi $R \ge 2|z|$. La prima somma è la coda di una serie convergente, poiché $|z - a_n| \ge |a_n|/2$ per $|a_n| \ge 2|z|$. Nella seconda somma, $|R^2 - \bar a_n z| \ge R^2/2$ e $|a_n| < R$, quindi ogni termine è al più $(2/R)^{p+1}$. Ci sono $n(R) \le R^{\lambda}$ termini, e la loro somma totale è al più $2^{p+1} R^{\lambda - p - 1} \to 0$. Nell'integrale, la frazione è al più $2^{p + 2} R^{-(p + 1)}$. Scrivi $u = \log |f_0(Re^{it})|$ e $u^+ = \max(u, 0)$. Allora $|u| = 2u^+ - u$, l'integrale di $u^+$ è al più $2\pi R^{\lambda}$, e $-\int u \, dt \le -2\pi \log |f_0(0)|$ per l'@eq:ent-jensen. Quindi
$$ \int_0^{2\pi} |u| \, dt \le 4\pi R^{\lambda} - 2\pi \log |f_0(0)| , $$
e il termine integrale è al più una costante moltiplicata per $R^{\lambda - p - 1} \to 0$. Dunque $g^{(p + 1)}(z) = 0$ per ogni $z$, e $g$ è un polinomio di grado al più $p$.
:::

Il **teorema di fattorizzazione di Hadamard** trasforma domande su $f$ in domande sui suoi zeri e su un polinomio. L'intero $p$ è al più $\rho$, quindi anche il grado di $g$ è al più $\rho$. L'@exr:ent-hadamard-borel fornisce una seconda dimostrazione, con un lemma di Borel e Carathéodory al posto della formula di Schwarz.

## Conseguenze

Il seno è un primo esempio. La funzione $\sin \pi z$ ha ordine $1$ per la @prop:ent-order-examples, e zeri semplici negli interi. Qui $p = 1$, quindi
$$ \sin \pi z = z e^{az + b} \prod_{n \ne 0} \Big( 1 - \frac{z}{n} \Big) e^{z/n} = z e^{az + b} \prod_{n \ge 1} \Big( 1 - \frac{z^2}{n^2} \Big) . $$
Il seno e $z \prod (1 - z^2/n^2)$ sono dispari, quindi $e^{az + b}$ è pari e $a = 0$. Per $z \to 0$, il primo membro diviso per $z$ tende a $\pi$, il secondo a $e^{b}$. Questa è una seconda dimostrazione del @thm:ent-sine-product.

Per $\cos \sqrt{z}$ l'ordine è $\frac{1}{2}$ e $p = 0$. Gli zeri sono $a_k = ((k - \frac{1}{2})\pi)^2$ per $k \ge 1$, e il valore in $0$ è $1$, quindi
$$ \cos \sqrt{z} = \prod_{k = 1}^{\infty} \Big( 1 - \frac{4z}{(2k - 1)^2 \pi^2} \Big) . $$
La @fig:ent-hadamard mostra la funzione e i suoi zeri sull'asse positivo. Sull'asse negativo $\cos \sqrt{z} = \cosh \sqrt{|z|}$ non ha zeri.

::: figure fig:ent-hadamard {fig=n5-ent-hadamard width=0.56}
La funzione $\cos \sqrt{x}$ per $-3 \le x \le 130$, una funzione di ordine $\frac{1}{2}$. I suoi zeri sull'asse positivo sono $((k - \frac{1}{2})\pi)^2$: $2.47$, $22.2$, $61.7$ e $120.9$ in questo intervallo. Crescono come $k^2$, quindi $n(r)$ è vicino a $\sqrt{r}/\pi$, e $\sum_k a_k^{-s} < \infty$ esattamente per $s > \frac{1}{2}$.
:::

Un polinomio $g$ di grado $d$ dà $e^{g}$ di ordine $d$, un intero. Quindi una funzione di ordine finito con un numero finito di zeri ha ordine intero. Ne segue questo fatto.

::: corollary cor:ent-noninteger-order (Funzioni di ordine non intero) {lean="none: rests on thm:ent-hadamard"}
Una funzione intera di ordine finito $\rho$ non intero ha infiniti zeri. Assume ogni valore $w \in \mathbb{C}$ infinite volte.
:::

La dimostrazione è nell'@exr:ent-noninteger-proof. La funzione $\cos \sqrt{z}$ è un esempio. Per ordini interi il corollario non vale: $e^{z}$ ha ordine $1$ e omette il valore $0$.

Una funzione di ordine finito priva di zeri è $e^{g}$ con un polinomio $g$, per l'@eq:ent-hadamard senza prodotto. Questo dà il piccolo teorema di Picard per le funzioni di ordine finito: una funzione intera non costante di ordine finito omette al più un valore. L'@exr:laur-little-picard del Capitolo 5 sviluppa la dimostrazione.

::: check chk:ent-hadamard
1. Scrivi $\cos \pi z$ nella forma dell'@eq:ent-hadamard. Quanto valgono $m$, $p$ e $g$?
2. Una funzione intera di ordine $\frac{3}{2}$ non ha zeri. Perché è impossibile?
3. Sia $f$ intera di ordine $1$, con $f(0) = 1$ e priva di zeri. Che funzione può essere $f$?
:::
