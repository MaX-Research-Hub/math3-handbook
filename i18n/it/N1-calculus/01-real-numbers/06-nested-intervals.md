---
title: Intervalli e intervalli incapsulati
source: content/N1-calculus/01-real-numbers/06-nested-intervals.md
source_hash: "9b7cfcd5"
translator: agent
reviewed_by: ""
---

Il metodo di bisezione intrappola $\sqrt{2}$ in intervalli sempre più corti, ciascuno contenuto nel precedente. Lo sviluppo decimale fa lo stesso con intervalli di lunghezza $1$, $0.1$, $0.01$, e così via. Questa sezione dimostra che una simile catena di intervalli si chiude sempre su un numero reale, e su uno solo quando le lunghezze tendono a 0.

## Intervalli

::: definition def:reals-interval (Intervalli)
Siano $a \le b$ numeri reali. Gli insiemi detti **intervallo** limitato di estremi $a$ e $b$ sono
$$ \begin{gathered} [a, b] = \{ x : a \le x \le b \}, \quad (a, b) = \{ x : a < x < b \}, \\[4pt] [a, b) = \{ x : a \le x < b \}, \quad (a, b] = \{ x : a < x \le b \} . \end{gathered} $$
Il primo è chiuso, il secondo è aperto, e la lunghezza di ciascuno è $b - a$. Gli intervalli non limitati sono le semirette
$$ [a, \infty) = \{ x : x \ge a \}, \quad (a, \infty) = \{ x : x > a \}, \quad (-\infty, b] = \{ x : x \le b \}, \quad (-\infty, b) = \{ x : x < b \}, $$
e $(-\infty, \infty) = \mathbb{R}$.
:::

Il simbolo $\infty$ non è un numero reale. In $[a, \infty)$ dice solo che l'insieme non ha estremo destro. Una parentesi quadra dice che l'estremo appartiene all'insieme, una tonda dice che non vi appartiene. Per l'@eq:reals-abs-interval, l'intervallo aperto $(c - r, c + r)$ è l'insieme degli $x$ con $\lvert x - c \rvert < r$, e l'intervallo chiuso $[c - r, c + r]$ è l'insieme degli $x$ con $\lvert x - c \rvert \le r$.

L'estremo superiore di $[a, b)$ è $b$, e $b$ non appartiene all'insieme; l'estremo superiore di $[a, b]$ è $b$, ed è il massimo. L'intervallo $(a, a) = \varnothing$ è vuoto, e $[a, a] = \{a\}$ è un solo punto.

## Intervalli incapsulati

Una catena di intervalli $I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$, ciascuno contenuto nel precedente, si dice **incapsulata**.

::: proposition prop:reals-nested-intervals (Proprietà degli intervalli incapsulati)
Siano $I_n = [a_n, b_n]$, per $n = 1, 2, 3, \dots$, intervalli chiusi e limitati con $I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$. Allora l'intersezione di tutti gli $I_n$ non è vuota. È l'intervallo $[\sup_n a_n, \inf_n b_n]$. Se per ogni $\varepsilon > 0$ qualche $I_n$ ha lunghezza minore di $\varepsilon$, l'intersezione è un solo punto.
:::

::: proof
incapsulato significa $a_1 \le a_2 \le a_3 \le \dots$ e $b_1 \ge b_2 \ge b_3 \ge \dots$, con $a_n \le b_n$. Per prima cosa, ogni estremo sinistro sta sotto ogni estremo destro: per $n$ e $m$ sia $k$ il maggiore dei due, così che $a_n \le a_k \le b_k \le b_m$.

Quindi l'insieme $\{a_n\}$ è non vuoto e ogni $b_m$ ne è un maggiorante. Per la completezza ha un estremo superiore $s$, e $s \le b_m$ per ogni $m$, perché $s$ è il minimo dei maggioranti. Inoltre $a_n \le s$ per ogni $n$. Quindi $a_n \le s \le b_n$, e $s$ appartiene a ogni $I_n$.

 Allo stesso modo $t = \inf_m b_m$ appartiene a ogni $I_n$, e $s \le t$ perché $s$ è un minorante di $\{b_m\}$. Un punto $x$ appartiene a tutti gli $I_n$ quando $a_n \le x \le b_n$ per ogni $n$, cioè quando $x$ è un maggiorante degli $a_n$ e un minorante dei $b_n$, cioè quando $s \le x \le t$.

Supponiamo ora che le lunghezze si possano rendere minori di ogni $\varepsilon > 0$. Se $s < t$, prendiamo $\varepsilon = t - s$: qualche $I_n$ ha $b_n - a_n < t - s$, ma $I_n$ contiene sia $s$ sia $t$, quindi $b_n - a_n \ge t - s$. Questa è una contraddizione, quindi $s = t$ e l'intersezione è $\{s\}$.
:::

::: lean prop:reals-nested-intervals
:::

Tutte e tre le condizioni sono necessarie. La @fig:reals-nested-intervals mostra che cosa succede senza di esse.

::: figure fig:reals-nested-intervals {fig=n1-nested-intervals width=1}
Intervalli incapsulati. (a) Intervalli chiusi $I_1 \supseteq I_2 \supseteq \dots$: gli estremi sinistri crescono, quelli destri calano, e il punto $s = \sup a_n$ appartiene a tutti. (b) Gli intervalli aperti $(0, 1/n)$ sono anch'essi incapsulati, ma nessun punto appartiene a tutti: si stringono verso 0, e 0 non appartiene a nessuno.
:::

::: example ex:reals-nested-fail (Quando l'intersezione è vuota)
1. Intervalli aperti: $(0, 1)$, $(0, \tfrac12)$, $(0, \tfrac13)$ e così via sono incapsulati. Un punto $x$ cheche appartiene a tutti ha $x > 0$ e $x < 1/n$ per ogni $n$, cosa che il @cor:reals-one-over-n esclude. Quindi l'intersezione è vuota.
2. Intervalli non limitati: $[1, \infty) \supseteq [2, \infty) \supseteq [3, \infty) \supseteq \dots$ hanno intersezione vuota, per il @thm:reals-archimedean.
3. Intervalli razionali: gli intervalli della bisezione dell'@alg:reals-bisection-sqrt, presi in $\mathbb{Q}$, sono intervalli chiusi e limitati incapsulati di $\mathbb{Q}$. Il loro unico punto comune in $\mathbb{R}$ è $\sqrt{2}$, quindi in $\mathbb{Q}$ non hanno alcun punto comune. In $\mathbb{Q}$ la proprietà non vale, perché l'estremo superiore usato nella dimostrazione potrebbe non esistere lì.
:::

Il punto 3 mostra che la proprietà degli intervalli incapsulati è una forma di completezza. L'@exr:reals-nested-implies-complete dimostra il viceversa: un campo ordinato archimedeo con la proprietà degli intervalli incapsulati è completo. Con tale proprietà, la bisezione dà una seconda dimostrazione del @thm:reals-nth-root per $n = 2$. Gli intervalli della bisezione per $\sqrt{x}$ sono incapsulati, e le loro lunghezze $(b - a)/2^k$ diventano minori di ogni $\varepsilon$, quindi hanno in comune un solo punto $y$. L'@exr:reals-bisection-proof mostra che $y^2 = x$.

## Sviluppi decimali

Uno sviluppo decimale è una catena di intervalli incapsulati di lunghezza $10^{-k}$. Prendi $x = \sqrt{2}$. La sua parte intera è 1, quindi $x \in [1, 2]$. La sua prima cifra decimale è la cifra $d$ più grande tale che $1 + d/10 \le x$, che è 4, quindi $x \in [1.4, 1.5]$. La successiva è 1, quindi $x \in [1.41, 1.42]$, e così via.

In generale, per $x \ge 0$ poni $D_k = \lfloor 10^k x \rfloor / 10^k$, il numero $x$ troncato dopo $k$ decimali. Allora
$$ D_k \le x < D_k + 10^{-k} , $$
e gli intervalli $[D_k, D_k + 10^{-k}]$ sono incapsulati, perché troncare dopo $k + 1$ decimali conserva i primi $k$. Le loro lunghezze tendono a 0, quindi $x$ è il loro unico punto comune. La $k$-esima cifra decimale è $d_k = 10^k (D_k - D_{k-1})$, una cifra da 0 a 9, e scriviamo $x = d_0 . d_1 d_2 d_3 \dots$, dove $d_0 = \lfloor x \rfloor$.

Viceversa, ogni elenco di cifre $d_0 . d_1 d_2 \dots$ è lo sviluppo decimale di un numero reale: gli intervalli $[D_k, D_k + 10^{-k}]$ con $D_k = d_0 . d_1 \dots d_k$ sono incapsulati, perché $D_{k+1} + 10^{-(k+1)} \le D_k + 10^{-k}$ (la cifra $d_{k+1}$ è al massimo 9). Quindi per la @prop:reals-nested-intervals hanno un punto in comune. Due elenchi possono dare lo stesso punto: gli intervalli per $0.999\dots$ sono $[0.9, 1]$, $[0.99, 1]$, $[0.999, 1]$ e così via, e il loro unico punto comune è 1. Quindi $0.999\dots = 1$, e la regola di troncamentoscritta sopra sceglie lo sviluppo $1.000\dots$.

::: example ex:reals-decimal-intervals (I decimali di 1/7)
Per $x = 1/7$, i primi troncamenti sono $D_1 = 0.1$, $D_2 = 0.14$, $D_3 = 0.142$, $D_4 = 0.1428$, poiché $10^4/7 = 1428.57\dots$. Le cifre si ripetono con periodo 6: $1/7 = 0.142857\,142857\dots$. Il Capitolo 11 di F1 mostra che i decimali di ogni numero razionale finiscono per ripetersi. Quindi uno sviluppo decimale che non si ripete mai è un numero irrazionale. Un esempio è $0.101001000100001\dots$, con uno 0 in più in ogni gruppo.
:::

::: check chk:nested-intervals
1. Scrivi gli insiemi $\{x : \lvert x - 3 \rvert \le 0.5\}$ e $\{x : x^2 < 4\}$ come intervalli.
2. Qual è l'intersezione degli intervalli $[-1/n, 1/n]$ per $n = 1, 2, 3, \dots$?
3. Trova i primi tre intervalli decimali incapsulati di $x = 2/3$.
:::
