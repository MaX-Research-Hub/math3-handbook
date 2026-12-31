---
title: Esercizi
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/exercises.md
source_hash: "aa199dd8"
translator: agent
reviewed_by: ""
---

::: exercise exr:cheb-small-values {level=1}
Calcola $\pi(30)$, $\theta(30)$ e $\psi(30)$, scrivendo $\theta$ e $\psi$ come logaritmi di interi. Verifica che $e^{\psi(30)}$ è il minimo comune multiplo di $1, 2, \dots, 30$.
:::

::: exercise exr:cheb-legendre-guess {level=1}
Confronta $\pi(x)$ con $x/\log x$ e con l'espressione di Legendre $x/(\log x - 1.08366)$ per $x = 10^3$, $10^6$ e $10^9$, usando i valori della @sec:cheb-counting. Quale è più vicino, e quali sono gli errori relativi a $10^9$?
:::

::: exercise exr:cheb-factorial-zeros {level=1}
Quanti zeri finali ha $1000!$? Calcola $v_7(1000!)$ con tutte e due le forme del @thm:cheb-legendre-formula.
:::

::: exercise exr:cheb-legendre-digits {level=2}
Dimostra che $v_2(n!) = n - s_2(n)$. Deduci che $2^n \nmid n!$ per $n \geq 1$, e che $v_2(n!) = n - 1$ esattamente quando $n$ è una potenza di 2.
:::

::: exercise exr:cheb-kummer-rows {level=2}
Usa la @prop:cheb-kummer per dimostrare che la riga $n$ del triangolo di Pascal ha esattamente $2^{s_2(n)}$ elementi dispari. Quali righe hanno solo elementi dispari? Verifica i conti per le righe 30 e 31 nella @fig:cheb-kummer.
:::

::: exercise exr:cheb-central-lower {level=2}
Dimostra per induzione che $\binom{2n}{n} \geq 4^n/(2\sqrt n)$ per $n \geq 1$. Confronta con la @prop:cheb-central-bounds.
:::

::: exercise exr:cheb-lcm {level=2}
Dimostra che $\psi(n) = \log \operatorname{lcm}(1, 2, \dots, n)$ per $n \geq 1$. Poi usa la @prop:cheb-central-primes per dimostrare che $\binom{2n}{n}$ divide $\operatorname{lcm}(1, \dots, 2n)$, e deduci $\psi(2n) \geq n \log 4 - \log 2n$.
:::

::: exercise exr:cheb-theta-pi {level=3}
Dimostra che i tre enunciati $\pi(x) \log x / x \to 1$, $\theta(x)/x \to 1$ e $\psi(x)/x \to 1$ sono equivalenti. Suggerimento: per $0 < \varepsilon < 1$, i primi nell'intervallo $(x^{1 - \varepsilon}, x]$ danno $\theta(x) \geq (1 - \varepsilon) \log x \, \bigl(\pi(x) - x^{1 - \varepsilon}\bigr)$.
:::

::: exercise exr:cheb-nth-prime {level=3}
Sia $p_k$ il $k$-esimo primo. Usa il @thm:cheb-bounds per dimostrare che esistono costanti $a, b > 0$ tali che $a\, k \log k \leq p_k \leq b\, k \log k$ per ogni $k \geq 2$.
:::

::: exercise exr:cheb-factorial-square {level=2}
Usa il @thm:cheb-bertrand per dimostrare che $n!$ non è un quadrato perfetto per $n \geq 2$.
:::

::: exercise exr:cheb-harmonic-integer {level=2}
Dimostra che $1 + \frac12 + \cdots + \frac1n$ non è un intero per $n \geq 2$. Suggerimento: prendi un primo $p$ con $n/2 < p \leq n$ e moltiplica per $\operatorname{lcm}(1, \dots, n)$.
:::

::: exercise exr:cheb-erdos-reciprocals {level=3}
Questa è la dimostrazione di Erdős che $\sum 1/p$ diverge [@erdos1938]. Supponi che converga e scegli $k$ tale che $\sum_{i > k} 1/p_i < 1/2$. Dimostra che meno di $N/2$ numeri $n \leq N$ hanno un fattore primo $p_i$ con $i > k$. Dimostra che al più $2^k \sqrt N$ numeri $n \leq N$ hanno tutti i loro fattori primi tra $p_1, \dots, p_k$, scrivendo $n = r s^2$ con $r$ privo di quadrati. Arriva a una contraddizione con $N = 4^{k + 1}$.
:::

::: exercise exr:cheb-cyclotomic-compute {level=1}
Calcola $\Phi_8$, $\Phi_9$, $\Phi_{10}$ e $\Phi_{12}$. Verifica che $\Phi_9(x) = \Phi_3(x^3)$ e $\Phi_{10}(x) = \Phi_5(-x)$.
:::

::: exercise exr:cheb-run-proof {level=1}
Esegui la dimostrazione del @thm:cheb-primes-one-mod-n per $n = 4$, partendo dall'elenco vuoto, per due passi con $k = 1$. Poi esegui un passo per $n = 3$ e per $n = 5$.
:::

::: exercise exr:cheb-five-mod-six {level=2}
Dimostra che esistono infiniti primi $p \equiv 5 \pmod 6$. Suggerimento: considera $6 p_1 \cdots p_r - 1$. Perché questo ragionamento non funziona per la classe $1 \pmod 6$?
:::

::: exercise exr:cheb-chebyshev-source {level=4 source=chebyshev1852}
Chebyshev lavorò con $T(x) = \log \lfloor x \rfloor !$ e con $U(x) = T(x) + T(x/30) - T(x/2) - T(x/3) - T(x/5)$. Dimostra che $T(x) = \sum_{n \leq x} \psi(x/n)$. Spiega perché $\psi(x) - \psi(x/6) \leq U(x) \leq \psi(x)$. Mostra come la stima $U(x) = Ax + O(\log x)$, con $A = \log\bigl(2^{1/2} 3^{1/3} 5^{1/5} 30^{-1/30}\bigr)$, fornisca le costanti dell'@rem:cheb-chebyshev-constants.
:::

::: exercise exr:cheb-gaps-compute {level=2 compute=true}
Usa la funzione Go `Pi` per calcolare $\pi(10^9)$. Poi trova il più lungo intervallo tra primi consecutivi sotto $10^6$. Per ogni $n$ con $1000 \leq n \leq 10^6$, sia $p$ il più piccolo primo tale che $p > n$. Trova il valore massimo di $(p - n)/n$ e confrontalo con la disuguaglianza $p \leq 2n$ del postulato di Bertrand.
:::
