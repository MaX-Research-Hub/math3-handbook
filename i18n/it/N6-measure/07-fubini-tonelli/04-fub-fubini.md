---
title: Il teorema di Fubini
source: content/N6-measure/07-fubini-tonelli/04-fub-fubini.md
source_hash: "1eb8ba0a"
translator: agent
reviewed_by: ""
---

Una funzione che assume entrambi i segni si scompone come $f = f^+ - f^-$, e il teorema di Tonelli si applica a ciascuna parte. Questo funziona quando le parti hanno integrali finiti, cioè quando $f$ è integrabile.

::: theorem thm:fub-fubini (Teorema di Fubini)
Siano $\mu$ e $\nu$ σ-finite e sia $f$ integrabile su $X \times Y$ rispetto a $\mu \otimes \nu$. Allora:

1. per quasi ogni $x$, $f_x$ è $\nu$-integrabile, e per quasi ogni $y$, $f^y$ è $\mu$-integrabile;
2. le funzioni $x \mapsto \int_Y f_x \, d\nu$ e $y \mapsto \int_X f^y \, d\mu$, definite quasi ovunque, sono integrabili;
3. i tre integrali coincidono:
$$ \int_{X \times Y} f \, d(\mu \otimes \nu) = \int_X \Big( \int_Y f(x, y) \, d\nu(y) \Big) d\mu(x) = \int_Y \Big( \int_X f(x, y) \, d\mu(x) \Big) d\nu(y) . $$ {#eq:fub-fubini}
:::

::: proof
Per il @thm:fub-tonelli applicato a $|f|$, $\int_X \big(\int_Y |f_x| \, d\nu\big) d\mu = \int |f| < \infty$. Quindi l'integrale interno è finito per $x$ fuori da un insieme di misura nulla $N$ (@prop:lint-finite-ae), e $N = \{x : \int |f_x| \, d\nu = \infty\}$ è misurabile per il @thm:fub-tonelli. Per $x \notin N$, poniamo
$$ g(x) = \int_Y f_x^+ \, d\nu - \int_Y f_x^- \, d\nu , $$
e poniamo $g = 0$ su $N$. Il teorema di Tonelli per $f^+$ e $f^-$ mostra che entrambi i termini sono misurabili con integrali finiti, quindi $g$ è integrabile e $\int_X g \, d\mu = \int f^+ - \int f^- = \int f$. L'altro ordine è analogo.
:::

Il modo abituale di usare i due teoremi è una verifica in due passi.

1. Applica il teorema di Tonelli a $|f|$, nell'ordine più comodo, e mostra che $\int\!\!\int |f| < \infty$.
2. A questo punto il teorema di Fubini permette qualunque ordine per $f$.

Nel primo passo non c'è nulla da indovinare: il teorema di Tonelli dà il valore di $\int |f|$, finito o infinito.

::: example ex:fub-null-sections
Le parole «quasi ogni» nella parte 1 sono necessarie. Su $[0, 1] \times (0, 1]$ sia $f(x, y) = \frac{1}{y}$ quando $x$ è razionale e $f(x, y) = 0$ altrimenti. L'insieme $\mathbb{Q} \times (0, 1]$ ha misura $0$, quindi $f = 0$ quasi ovunque e $\int f = 0$. Per $x$ razionale, la sezione $f_x(y) = \frac1y$ non è integrabile. Per gli altri $x$ è $0$. Quindi l'integrale interno è $0$ per quasi ogni $x$, e l'@eq:fub-fubini vale.
:::

N2 ha dimostrato il teorema di Fubini per integrali di Riemann su una scatola (@thm:fubini-box). Lì, $f$ e ogni sezione $f_x$ dovevano essere integrabili secondo Riemann. Qui serve solo una condizione su $f$, ed è quella naturale. Questo dà i teoremi di Fubini e Tonelli in forma completa, come promesso nell'@rem:mult-lebesgue.

## Misure complete

La misura di Lebesgue su $\mathbb{R}^2$ è definita su una σ-algebra più grande di $\mathcal{L} \otimes \mathcal{L}$ (@sec:fub-product-measure). I teoremi valgono anche per questa misura, con un «quasi ogni» in più.

::: theorem thm:fub-complete (Fubini e Tonelli per misure complete)
Siano $\mu$ e $\nu$ complete e σ-finite, e sia $\lambda$ il completamento di $\mu \otimes \nu$. Sia $f$ $\lambda$-misurabile, con $f \ge 0$ oppure $\lambda$-integrabile. Allora per quasi ogni $x$ la sezione $f_x$ è $\nu$-misurabile, e per quasi ogni $y$ la sezione $f^y$ è $\mu$-misurabile. Se $f$ è $\lambda$-integrabile, allora $f_x$ è $\nu$-integrabile per quasi ogni $x$ e $f^y$ è $\mu$-integrabile per quasi ogni $y$. Gli integrali interni sono misurabili dove sono definiti, e l'@eq:fub-tonelli o l'@eq:fub-fubini vale con $\lambda$ al posto di $\mu \otimes \nu$.
:::

L'@exr:fub-complete-proof dà la dimostrazione. L'idea è che una funzione $\lambda$-misurabile $f$ coincide con una funzione $\mathcal{A} \otimes \mathcal{B}$-misurabile $g$ fuori da un insieme di misura $\lambda$ nulla, e che le sezioni di un insieme di misura nulla hanno misura nulla per quasi ogni $x$. Con $\mu = \nu = m$, il teorema si applica a ogni funzione misurabile secondo Lebesgue su $\mathbb{R}^2$ che sia $\ge 0$ o integrabile.

::: check chk:fub-fubini
1. Sia $f(x, y) = (x - y) e^{-x - y}$ su $(0, \infty)^2$. Dimostra che $f$ è integrabile e calcola $\int f$ con l'@eq:fub-fubini.
2. Nella dimostrazione del @thm:fub-fubini, perché non si può definire $g(x) = \int f_x \, d\nu$ per ogni $x$?
3. Sia $f$ integrabile su $\mathbb{R}$ e $g$ integrabile su $\mathbb{R}$. Dimostra che $h(x, y) = f(x) g(y)$ è integrabile su $\mathbb{R}^2$ con $\int h = \int f \int g$.
:::
