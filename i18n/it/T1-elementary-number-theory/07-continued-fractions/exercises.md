---
title: Esercizi
source: content/T1-elementary-number-theory/07-continued-fractions/exercises.md
source_hash: "35bebfb5"
translator: agent
reviewed_by: ""
---

::: exercise exr:cfr-expand-rationals {level=1}
Sviluppa $355/113$, $89/55$ e $-17/5$ come frazioni continue, ed elenca le convergenti di ognuna.
:::

::: exercise exr:cfr-sqrt-small {level=1}
Sviluppa $\sqrt 3$ e $\sqrt 7$ con la ricorrenza della @prop:cfr-sqrt-algorithm. Elenca le loro convergenti $p/q$ con $q < 50$, e calcola $p^2 - d q^2$ per ognuna.
:::

::: exercise exr:cfr-linear {level=1}
Usa le convergenti di $43/19$ per trovare tutte le soluzioni intere di $43x - 19y = 5$. Poi trova tutte le soluzioni intere di $89x + 55y = 1$.
:::

::: exercise exr:cfr-value {level=2}
Trova il valore di $[1; \overline{2, 3}]$ nella forma $(P + \sqrt d)/Q$.
:::

::: exercise exr:cfr-constant {level=2}
Sia $a \geq 1$ un intero. Dimostra che $[a; a, a, \dots] = \bigl(a + \sqrt{a^2 + 4}\bigr)/2$. Quali valori di $a$ danno $\varphi$ e $1 + \sqrt 2$?
:::

::: exercise exr:cfr-sqrt-families {level=2}
Sia $a \geq 1$ un intero. Dimostra che $\sqrt{a^2 + 1} = [a; \overline{2a}]$ e $\sqrt{a^2 + 2} = [a; \overline{a, 2a}]$. Trova una formula analoga per $\sqrt{a^2 - 1}$ con $a \geq 2$.
:::

::: exercise exr:cfr-between {level=2}
Siano $p_n/q_n$ e $p_{n+1}/q_{n+1}$ convergenti consecutive di $x$, e sia $p/q$ con $q \geq 1$ strettamente compresa tra loro. Dimostra che $q > q_{n+1}$. Quale frazione tra loro ha il denominatore più piccolo?
:::

::: exercise exr:cfr-reverse {level=2}
Sia $a_0 \geq 1$. Dimostra che $p_n/p_{n-1} = [a_n; a_{n-1}, \dots, a_0]$ per $n \geq 0$ e $q_n/q_{n-1} = [a_n; a_{n-1}, \dots, a_1]$ per $n \geq 1$. Verifica tutti e due per $67/29$ con $n = 3$.
:::

::: exercise exr:cfr-periods {level=2 compute=true}
Usa `Sqrt` per calcolare la lunghezza del periodo di $\sqrt d$ per ogni non quadrato $d \leq 10^5$. Quante sono le lunghezze dispari? Quale $d$ ha il periodo più lungo?
:::

::: exercise exr:cfr-best-converse {level=3}
Sia $x$ irrazionale. Dimostra che ogni migliore approssimazione di $x$ è una convergente di $x$. Anche $p_0/q_0$ è sempre una migliore approssimazione?
:::

::: exercise exr:cfr-two-consecutive {level=3}
Sia $x$ irrazionale. Dimostra che tra due convergenti consecutive $p_n/q_n$ e $p_{n+1}/q_{n+1}$, almeno una soddisfa $|x - p/q| < 1/(2q^2)$. Usa il fatto che $x$ è compreso tra loro.
:::

::: exercise exr:cfr-gauss-measure {level=3}
Sia $x$ un numero casuale in $(0, 1)$ con $P(x \leq t) = \log_2(1 + t)$ per $0 \leq t \leq 1$. Dimostra che $1/x - \lfloor 1/x \rfloor$ ha la stessa distribuzione. Poi dimostra che $P(\lfloor 1/x \rfloor = k) = \log_2\bigl(1 + \frac{1}{k(k + 2)}\bigr)$. Spiega perché questo è coerente con la @prop:cfr-gauss-kuzmin.
:::

::: exercise exr:cfr-hurwitz-proof {level=4 source=hurwitz1891}
Dimostra la prima affermazione della @prop:cfr-hurwitz: tra tre convergenti consecutive di $x$, almeno una soddisfa $|x - p/q| < 1/(\sqrt 5\, q^2)$. Supponi che né $p_n/q_n$ né $p_{n+1}/q_{n+1}$ la soddisfi. Mostra che $\lambda = q_{n+1}/q_n$ soddisfa $\lambda + 1/\lambda \leq \sqrt 5$, quindi $\lambda < \varphi$. Poi mostra che $p_{n+2}/q_{n+2}$ allora deve soddisfarla. La dimostrazione originale di Hurwitz usa le frazioni di Farey.
:::

::: exercise exr:cfr-galois {level=4 source=galois1829}
Dimostra la @prop:cfr-galois in quattro passi. Primo, se $x$ è ridotto, allora anche $x_1$ lo è. Secondo, se $x$ è ridotto, allora $a_0 = \lfloor -1/x_1' \rfloor$, quindi $x_1$ determina $x$. Terzo, combina ciò con il @thm:cfr-lagrange-periodic. Quarto, per $x = [\overline{a_0; \dots, a_{k-1}}]$, mostra che $x'$ è una radice in $(-1, 0)$ di $q_{k-1} t^2 + (q_{k-2} - p_{k-1}) t - p_{k-2}$, e prendi la trasposta del prodotto di matrici della @sec:cfr-convergents per il periodo invertito.
:::

::: exercise exr:cfr-niven {level=4 source=niven1947}
Questa è la dimostrazione di Niven che $\pi$ è irrazionale. Supponi $\pi = a/b$ con $a$ e $b$ interi positivi. Sia $f(x) = x^n (a - bx)^n/n!$ e $F = f - f'' + f^{(4)} - \cdots + (-1)^n f^{(2n)}$. Dimostra che $f$ e tutte le sue derivate assumono valori interi in $0$ e in $\pi$. Dimostra che $\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$. Poi mostra che questo integrale è strettamente compreso tra $0$ e $1$ per $n$ sufficientemente grande.
:::
