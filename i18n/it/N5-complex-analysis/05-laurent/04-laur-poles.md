---
title: Poli e funzioni meromorfe
source: content/N5-complex-analysis/05-laurent/04-laur-poles.md
source_hash: "2130d61e"
translator: agent
reviewed_by: ""
---

In un polo la parte principale è un polinomio in $1/(z - a)$. Il suo grado misura quanto rapidamente la funzione cresce vicino al punto.

## L'ordine di un polo

::: definition def:laur-order (Ordine di un polo)
Sia $a$ un polo di $f$. L'**ordine di un polo** di $f$ in $a$ è il più grande $m \ge 1$ tale che $c_{-m} \ne 0$ nell'@eq:laur-punctured. Un polo di ordine $1$ è un **polo semplice**, e un polo di ordine $2$ è un polo doppio.
:::

::: lean def:laur-order
:::

::: theorem thm:laur-pole-order (Poli e i loro ordini)
Sia $a$ una singolarità isolata di $f$, olomorfa su $D'(a, r)$, e sia $m \ge 1$.

1. Il punto $a$ è un polo di ordine $m$ esattamente quando $f(z) = g(z)/(z - a)^m$ su $D'(a, r)$ per una funzione $g$ olomorfa su $D(a, r)$ con $g(a) \ne 0$.
2. Il punto $a$ è un polo esattamente quando $|f(z)| \to \infty$ per $z \to a$.
:::

::: proof
1. Se $a$ è un polo di ordine $m$, allora $f(z) = \sum_{n \ge -m} c_n (z - a)^n$. Poniamo $g(z) = \sum_{n \ge -m} c_n (z - a)^{n + m}$, una serie di potenze che converge su $D(a, r)$ con $g(a) = c_{-m} \ne 0$. Viceversa, la serie di Taylor $g(z) = \sum_{k \ge 0} b_k (z - a)^k$ con $b_0 = g(a) \neq 0$ dà la serie di Laurent $\sum_k b_k (z - a)^{k - m}$ di $f$. La sua più bassa potenza è $(z - a)^{-m}$.

2. Se $a$ è un polo di ordine $m$, il punto 1 dà $s > 0$ con $|g(z)| \ge |g(a)|/2$ su $D(a, s)$, per continuità. Allora $|f(z)| \ge \frac{|g(a)|}{2 |z - a|^m} \to \infty$. Viceversa, supponi che $|f(z)| \to \infty$. Allora $|f| \ge 1$ su qualche $D'(a, s)$, quindi $h = 1/f$ è olomorfa lì con $|h| \le 1$. Per il @thm:laur-riemann-removable si estende a $D(a, s)$, con $h(a) = 0$ poiché $h(z) \to 0$. La funzione $h$ non ha altri zeri, quindi non è identicamente nulla. Per la @prop:cif-factor, $h(z) = (z - a)^m k(z)$ con $m \ge 1$, $k$ olomorfa su $D(a, s)$ e $k(a) \ne 0$. Poiché $h$ non ha zeri su $D'(a, s)$, nemmeno $k$ ne ha, quindi $1/k$ è olomorfa su $D(a, s)$. Allora $f = (1/k)/(z - a)^m$, e il punto 1 mostra che $a$ è un polo di ordine $m$.
:::

::: lean thm:laur-pole-order
:::

La dimostrazione del punto 2 mostra anche che i poli di $f$ corrispondono agli zeri di $1/f$.

::: proposition prop:laur-reciprocal (Poli e zeri del reciproco)
Sia $m \ge 1$. Se $f$ ha un polo di ordine $m$ in $a$, allora $1/f$ ha una singolarità eliminabile in $a$, e la sua estensione ha uno zero di ordine $m$ in quel punto. Se $h$ è olomorfa in un intorno di $a$ e ha uno zero di ordine $m$ in $a$, allora $1/h$ ha un polo di ordine $m$ in $a$.
:::

::: proof
Se $f = g/(z - a)^m$ come nel @thm:laur-pole-order, allora $1/f = (z - a)^m/g$ vicino ad $a$, dove $g \ne 0$. Le derivate di $(z - a)^m/g$ in $a$ di ordine inferiore a $m$ si annullano, e la $m$-esima vale $m!/g(a) \ne 0$. Per la seconda affermazione scrivi $h = (z - a)^m k$ per la @prop:cif-factor, e applica il punto 1 del @thm:laur-pole-order con $g = 1/k$.
:::

::: lean prop:laur-reciprocal
:::

La @fig:laur-pole mostra la crescita per due ordini. Lungo una semiretta che esce da un polo di ordine $m$, $|f(z)|$ si comporta come $|c_{-m}|/|z - a|^m$, quindi su scala logaritmica il suo grafico è vicino a una retta di pendenza $-m$.

::: figure fig:laur-pole {fig=n5-laur-pole width=0.6}
I valori $\log_{10} |f(t e^{i\pi/4})|$ in funzione di $\log_{10} t$ per $10^{-3} \le t \le 1$. La funzione $1/\sin z$ ha un polo semplice in $0$ e dà una retta di pendenza $-1$. La funzione $1/(1 - \cos z)$ ha un polo doppio in $0$ e dà una retta di pendenza $-2$, traslata verso l'alto di $\log_{10} 2 = 0.301$.
:::

## Zeri e poli di quozienti

La maggior parte dei poli nasce da zeri di un denominatore. Siano $g$ e $h$ olomorfe in un intorno di $a$, non identicamente nulle, con zeri di ordini rispettivamente $j \ge 0$ e $k \ge 0$ in $a$ (ordine $0$ significa nessuno zero). Per la @prop:cif-factor, $g = (z - a)^j g_1$ e $h = (z - a)^k h_1$ con $g_1(a) \ne 0$ e $h_1(a) \ne 0$. Quindi vicino ad $a$
$$ \frac{g(z)}{h(z)} = (z - a)^{j - k} \, \frac{g_1(z)}{h_1(z)} , $$ {#eq:laur-quotient}
e $g_1/h_1$ è olomorfa in un intorno di $a$ e non nulla in $a$. Se $j \ge k$, il quoziente ha una singolarità eliminabile, con uno zero di ordine $j - k$. Se $j < k$, ha un polo di ordine $k - j$.

::: example ex:laur-quotients (Ordini dalla formula)
1. La funzione $\sin z$ ha zeri semplici in $k\pi$, poiché la sua derivata $\cos k\pi = \pm 1$ non è $0$. Quindi $1/\sin z$ ha poli semplici nei punti $k\pi$, e nessuna altra singolarità.
2. In $0$, la funzione $1 - \cos z = z^2/2 - z^4/24 + \cdots$ ha uno zero di ordine $2$, quindi $(1 - \cos z)/z^5$ ha un polo di ordine $3$. La serie dà la sua parte principale $\frac{1}{2z^3} - \frac{1}{24 z}$.
3. La funzione $\sin z / z^3$ ha un polo di ordine $2$ in $0$, non $3$, poiché il numeratore ha uno zero semplice in quel punto.
:::

Se $f$ ha un polo semplice in $a$ e $f = g/h$ con $g(a) \ne 0$ e $h$ con uno zero semplice in $a$, allora
$$ c_{-1} = \lim_{z \to a} (z - a) f(z) = \frac{g(a)}{h'(a)} . $$ {#eq:laur-simple-pole}
Il Capitolo 6 usa questa formula molte volte.

## Funzioni meromorfe

::: definition def:laur-meromorphic (Funzione meromorfa)
Sia $U$ aperto. Una funzione $f$ è **meromorfa** su $U$ quando esiste un insieme $P \subseteq U$ privo di punti di accumulazione in $U$ tale che $f$ è olomorfa su $U \setminus P$ e ha un polo in ogni punto di $P$.
:::

::: lean def:laur-meromorphic
:::

L'insieme $U \setminus P$ è aperto, poiché $P$ non ha punti di accumulazione in $U$. Ogni funzione olomorfa è meromorfa, con $P$ vuoto. Per l'@eq:laur-quotient, se $g$ e $h$ sono olomorfe su una regione $U$ e $h$ non è identicamente nulla, allora $g/h$ è meromorfa su $U$, dopo aver rimosso le sue singolarità eliminabili. I suoi poli sono tra gli zeri di $h$, che non hanno punti di accumulazione in $U$ per la @prop:cif-zeros-isolated. Le funzioni razionali, $\tan z = \sin z/\cos z$ e $\cot z$ sono meromorfe su $\mathbb{C}$. Somme, prodotti e derivate di funzioni meromorfe sono meromorfe, dopo aver rimosso le singolarità eliminabili.

::: pitfall pit:laur-meromorphic-limit (I poli non devono accumularsi)
La funzione $1/\sin(1/z)$ ha poli nei punti $1/(k\pi)$, che tendono a $0$. È meromorfa su $\mathbb{C} \setminus \{0\}$, ma non su $\mathbb{C}$. Il punto $0$ non è affatto una singolarità isolata, quindi non è di nessuno dei tre tipi.
:::

::: check chk:laur-poles
1. Trova l'ordine del polo in $0$ di $\frac{1}{z^2 \sin z}$ e di $\frac{e^z - 1}{z^4}$.
2. Trova $c_{-1}$ di $\frac{z}{z^4 - 1}$ in $z = i$ con l'@eq:laur-simple-pole.
3. Dove sono i poli di $\frac{1}{e^z - 1}$, e quali sono i loro ordini?
:::
