---
title: Funzioni integrabili
source: content/N6-measure/05-lebesgue-integral/04-lint-integrable.md
source_hash: "121d7d1c"
translator: agent
reviewed_by: ""
---

Una funzione con entrambi i segni ha un'area sopra l'asse e un'area sotto. L'integrale dovrebbe essere la prima meno la seconda. Nella @fig:lint-parts la funzione $f$ è suddivisa nella parte sopra l'asse e nella parte sotto, ciascuna disegnata come funzione non negativa. Ciascuna parte ha un integrale per la @sec:lint-nonnegative, e poi si fa la differenza.

::: figure fig:lint-parts {fig=n6-lint-parts width=0.95}
A sinistra: $f(x) = \cos x + 0.4$ su $[0, 2\pi]$. Al centro: la sua parte positiva $f^+ = \max(f, 0)$. A destra: la sua parte negativa $f^- = \max(-f, 0)$, disegnata sopra l'asse. Allora $f = f^+ - f^-$ e $|f| = f^+ + f^-$.
:::

## La definizione

Per una funzione misurabile $f : X \to \overline{\mathbb{R}}$, la **parte positiva** di $f$ è $f^+ = \max(f, 0)$ e la **parte negativa** è $f^- = \max(-f, 0)$. Entrambe sono non negative e misurabili, poiché $\{f^+ > t\}$ è $\{f > t\}$ per $t \ge 0$ e $X$ per $t < 0$, e $f^- = (-f)^+$. In ogni punto almeno una delle due è $0$. Quindi
$$ f = f^+ - f^- , \qquad |f| = f^+ + f^- . $$

::: definition def:lint-integrable (Funzione integrabile)
Una funzione misurabile $f : X \to \overline{\mathbb{R}}$ è una **funzione integrabile** su $(X, \mathcal{A}, \mu)$ se $\int |f| \, d\mu < \infty$.
:::

::: definition def:lint-integral (Integrale di una funzione integrabile)
L'integrale di una funzione integrabile $f$ è
$$ \int f \, d\mu = \int f^+ \, d\mu - \int f^- \, d\mu . $$
:::

Entrambi i termini sono al più $\int |f| \, d\mu < \infty$ per il @thm:lint-additive, quindi la differenza ha un significato. Per $f \ge 0$ si ha $f^- = 0$, e l'integrale è quello della @def:lint-nonnegative. Su $\mathbb{N}$ con la misura di conteggio, $a$ è integrabile esattamente quando $\sum |a_n| < \infty$, e allora $\int a = \sum a_n^+ - \sum a_n^- = \sum a_n$. Quindi le successioni integrabili sono le serie assolutamente convergenti. La successione $a_n = (-1)^n / n^2$ è integrabile. La successione $a_n = (-1)^{n+1} / n$ non lo è, benché la sua serie converga a $\log 2$: la sua parte positiva e la sua parte negativa hanno entrambe somma $\infty$, e l'integrale non dà alcun significato a $\infty - \infty$.

## Linearità

::: theorem thm:lint-linear (Linearità e monotonia)
Siano $f$ e $g$ integrabili, a valori reali, e siano $a, b \in \mathbb{R}$. Allora $af + bg$ è integrabile, e
$$ \int (af + bg) \, d\mu = a \int f \, d\mu + b \int g \, d\mu . $$
Se $f \le g$, allora $\int f \, d\mu \le \int g \, d\mu$. Inoltre $\big| \int f \, d\mu \big| \le \int |f| \, d\mu$.
:::

::: proof
Da $|af + bg| \le |a| |f| + |b| |g|$, il @thm:lint-additive e la regola per le costanti mostrano che $af + bg$ è integrabile. Per $a \ge 0$, $(af)^\pm = a f^\pm$, e $(-f)^\pm = f^\mp$. Quindi $\int af = a \int f$ per ogni $a$ reale. Per la somma sia $h = f + g$. Allora $h^+ - h^- = f^+ - f^- + g^+ - g^-$, quindi
$$ h^+ + f^- + g^- = h^- + f^+ + g^+ . $$
Entrambi i membri sono somme di funzioni non negative con integrali finiti. Il @thm:lint-additive dà lo stesso numero per i due membri, e spostando i termini si ottiene $\int h = \int f + \int g$. Se $f \le g$, allora $\int g - \int f = \int (g - f) \ge 0$. Infine, $-|f| \le f \le |f|$ dà $-\int |f| \le \int f \le \int |f|$.
:::

Il teorema richiede valori reali, poiché $f + g$ non ha significato in un punto dove $f = \infty$ e $g = -\infty$. I risultati seguenti mostrano che punti di questo tipo formano un insieme di misura nulla, quindi non creano problemi.

## Disuguaglianza di Markov

Una funzione non negativa con un integrale piccolo non può essere grande su un insieme grande. La @fig:lint-markov mostra il motivo: il rettangolo di altezza $t$ sull'insieme $\{f \ge t\}$ sta sotto il grafico di $f$.

::: figure fig:lint-markov {fig=n6-lint-markov width=0.7}
La funzione $f(x) = x^2$ su $[0, 2]$ e l'altezza $t = 1$. L'insieme $\{f \ge 1\}$ è $[1, 2]$, e il rettangolo in ombra $t \cdot m\{f \ge t\} = 1$ sta sotto il grafico. Quindi è al più $\int_0^2 x^2 \, dx = \frac83$.
:::

::: proposition prop:lint-markov (Disuguaglianza di Markov)
Sia $f$ misurabile e $t > 0$. Allora
$$ \mu\{|f| \ge t\} \le \frac1t \int |f| \, d\mu . $$
:::

::: proof
La funzione semplice $t \mathbf{1}_{\{|f| \ge t\}}$ è al più $|f|$, quindi il suo integrale $t \, \mu\{|f| \ge t\}$ è al più $\int |f| \, d\mu$.
:::

Questa è la **disuguaglianza di Markov** per una misura. Per una probabilità è la disuguaglianza di P1, e N3 ha usato la stessa stima per le funzioni a gradini (@eq:leb-chebyshev).

::: proposition prop:lint-finite-ae (Le funzioni integrabili sono finite quasi ovunque)
Se $f$ è integrabile, allora $\mu\{|f| = \infty\} = 0$.
:::

::: proof
Per ogni $n$, $\{|f| = \infty\} \subseteq \{|f| \ge n\}$, quindi la sua misura è al più $\frac1n \int |f| \, d\mu$ per la @prop:lint-markov. Fai tendere $n$ a $\infty$.
:::

## Gli insiemi di misura nulla non contano

::: proposition prop:lint-zero-ae (Integrale nullo)
1. Sia $f \ge 0$ misurabile. Allora $\int f \, d\mu = 0$ esattamente quando $f = 0$ quasi ovunque.
2. Siano $f$ e $g$ misurabili con $f = g$ quasi ovunque. Se $f, g \ge 0$, allora $\int f \, d\mu = \int g \, d\mu$. Se $f$ è integrabile, allora $g$ è integrabile e $\int g \, d\mu = \int f \, d\mu$.
:::

::: proof
1. Se $\int f = 0$, allora $\mu\{f \ge 1/n\} \le n \int f = 0$ per ogni $n$ per la @prop:lint-markov, e $\{f > 0\}$ è l'unione di questi insiemi. Viceversa, sia $\mu\{f > 0\} = 0$ e sia $0 \le \varphi \le f$ semplice. Ogni valore non nullo di $\varphi$ è assunto su un sottoinsieme di $\{f > 0\}$, quindi $\int \varphi = 0$. Dunque $\int f = 0$.

2. Sia $N$ un insieme di misura nulla con $f = g$ fuori da $N$. Supponi prima che $f, g \ge 0$. Allora $f = f \mathbf{1}_{N^c} + f \mathbf{1}_N$, e $f \mathbf{1}_N = 0$ fuori da $N$, quindi il suo integrale è $0$ per la parte 1. Per il @thm:lint-additive, $\int f = \int f \mathbf{1}_{N^c} = \int g \mathbf{1}_{N^c} = \int g$. In generale, $f^\pm = g^\pm$ fuori da $N$. Quindi $\int |g| = \int |f| < \infty$, e applichiamo il primo caso alle parti.
:::

Quindi possiamo modificare una funzione integrabile su un insieme di misura nulla, o non definirla affatto su quell'insieme, e l'integrale non cambia. Con la @prop:lint-finite-ae, ogni funzione integrabile è uguale quasi ovunque a una funzione a valori reali, e il @thm:lint-linear si applica a quest'ultima. In particolare $\int |f| \, d\mu = 0$ esattamente quando $f = 0$ quasi ovunque. Il Capitolo 8 ne ricava lo spazio $L^1$, i cui elementi sono classi di funzioni che coincidono quasi ovunque.

::: check chk:lint-integrable
1. Trova $f^+$ e $f^-$ per $f(x) = x^3 - x$ su $[-2, 2]$.
2. La funzione $f(x) = 1/x$ è integrabile su $[1, \infty)$ con la misura di Lebesgue? E $1/x^2$?
3. Sia $\int |f| \, dm = 5$. Dai una maggiorazione di $m\{|f| \ge 10\}$.
:::
