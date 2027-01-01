---
title: Esercizi
source: content/C1-numerical-analysis/04-best-approximation/exercises.md
source_hash: "a5d134e4"
translator: agent
reviewed_by: ""
---

::: exercise exr:bap-t4-t5 {level=1}
1. Calcola $T_4$ e $T_5$ dall'@eq:bap-chebyshev-rec.
2. Verifica che $T_4(\cos \theta) = \cos 4\theta$ per $\theta = \frac{\pi}{3}$.
3. Scrivi $x^4$ come combinazione di $T_0$, $T_2$ e $T_4$.
:::

::: exercise exr:bap-zeros-t3 {level=1}
1. Trova gli zeri e i punti estremi di $T_3$ su $[-1, 1]$ dall'@eq:bap-chebyshev-zeros.
2. Verifica che $\frac{1}{4} T_3$ è monico e che la sua norma del massimo è $\frac{1}{4}$.
3. Confronta con la norma del massimo del polinomio monico di terzo grado $x (x^2 - 1)$, i cui zeri sono equispaziati.
:::

::: exercise exr:bap-ls-line {level=1}
Sia $f(x) = e^{x}$ su $[0, 1]$.

1. Risolvi le equazioni normali (@eq:bap-normal) per la retta migliore nella norma 2. Dovresti trovare $0.8731 + 1.6903 x$.
2. Trova l'errore massimo di questa retta su $[0, 1]$.
3. La retta minimax ha pendenza $e - 1$. Trovala con il @thm:bap-equioscillation e confronta i due errori massimi.
:::

::: exercise exr:bap-check-alternation {level=1}
Usa il @thm:bap-equioscillation per stabilire se ciascuna affermazione è vera.

1. Su $[-1, 1]$ la retta migliore per $x^2$ è la costante $\frac{1}{2}$.
2. Su $[-1, 1]$ il polinomio di grado 2 migliore per $x^3$ è $\frac{3}{4} x$.
3. Su $[0, 1]$ la retta migliore per $x^2$ è $x$.
:::

::: exercise exr:bap-strict-convex {level=2}
Una norma è strettamente convessa se $\lVert u \rVert = \lVert v \rVert = 1$ e $u \ne v$ implicano $\lVert \frac{1}{2}(u + v) \rVert < 1$.

1. Dimostra che in una norma strettamente convessa la migliore approssimazione da un sottospazio di dimensione finita è unica.
2. Dimostra che la norma 2 è strettamente convessa.
3. Dimostra che la norma del massimo su $C[0, 1]$ non è strettamente convessa, con $u = 1$ e $v = x$.
:::

::: exercise exr:bap-nonhaar {level=2}
Sia $f(x) = 1 - \lvert x \rvert$ su $[-1, 1]$ e $W = \operatorname{span}\{x\}$.

1. Dimostra che $\lVert f - c x \rVert_\infty = 1$ per ogni $c$ con $\lvert c \rvert \le 1$, e che è maggiore per $\lvert c \rvert > 1$.
2. Concludi che la migliore approssimazione uniforme da $W$ non è unica.
3. Ogni elemento non nullo di $W$ si annulla in $0$. Spiega perché ciò fa cadere la dimostrazione di unicità del @thm:bap-equioscillation.
:::

::: exercise exr:bap-legendre-rec {level=2}
Usa la ricorrenza del @thm:bap-three-term per $w = 1$ su $[-1, 1]$.

1. Dimostra che tutti gli $\alpha_k$ sono $0$, per simmetria.
2. Calcola $\beta_1 = \frac{1}{3}$ e $\beta_2 = \frac{4}{15}$, e trova i polinomi monici $p_2 = x^2 - \frac{1}{3}$ e $p_3 = x^3 - \frac{3}{5} x$.
3. Verifica che $p_2$ e $p_3$ sono multipli di $P_2$ e $P_3$ dall'@eq:bap-legendre.
:::

::: exercise exr:bap-best-constant {level=2}
1. Trova la migliore approssimazione costante di $e^{x}$ su $[-1, 1]$ nella norma 1, nella norma 2 e nella norma del massimo.
2. Dimostra che nella norma 1 la migliore costante per $f$ è un valore mediano: gli insiemi dove $f > c$ e dove $f < c$ hanno la stessa lunghezza.
3. Ordina le tre costanti e spiega l'ordine dalla forma di $e^{x}$.
:::

::: exercise exr:bap-sqrt-line {level=2}
1. Trova la retta minimax per $\sqrt{x}$ su $[0, 1]$: dimostra che è $x + \frac{1}{8}$ con $E_1 = \frac{1}{8}$.
2. Trova la retta migliore per $\sqrt{x}$ su $[0, 1]$ nella norma 2 e il suo errore massimo.
3. Dimostra che la sostituzione $x = t^2$ trasforma la parte 1 nella migliore approssimazione di $t$ mediante $a + b t^2$ su $[0, 1]$, e verifica la tua risposta in questa forma.
:::

::: exercise exr:bap-abs-coeffs {level=2}
1. Dimostra dall'@eq:bap-cheb-coeff che i coefficienti di Chebyshev di $\lvert x \rvert$ sono $a_0 = \frac{2}{\pi}$, $a_{2m} = \frac{4}{\pi} \cdot \frac{(-1)^{m + 1}}{4m^2 - 1}$ per $m \ge 1$, e $0$ per $k$ dispari.
2. Stima $\lVert \lvert x \rvert - f_n \rVert_\infty$ con la somma dei coefficienti omessi, e dimostra che è $O(1/n)$.
3. Confronta con $E_n(\lvert x \rvert)$ nella @fig:bap-equioscillation.
:::

::: exercise exr:bap-remez-exp {level=2 compute=true}
Usa la funzione Go `Remez` del pacchetto `approx` per calcolare $E_n(e^{x})$ su $[-1, 1]$ per $n = 1, \dots, 10$.

1. Stampa $E_n \cdot 2^{n} (n + 1)!$ e verifica che tende a $1$; dovresti trovare circa $1.0496$ per $n = 4$ e $1.0278$ per $n = 8$.
2. Spiega il limite con i coefficienti $a_k = 2 I_k(1)$ della @sec:bap-series e della @prop:bap-de-la-vallee-poussin.
3. Confronta $E_n$ con l'errore dell'interpolante di Chebyshev dello stesso grado.
:::

::: exercise exr:bap-weak-alternation {level=3}
Siano $x_0 < x_1 < \dots < x_n$ e sia $q \in \mathcal{P}_{n - 1}$ tale che $(-1)^{j} q(x_j) \ge 0$ per ogni $j$.

1. Dimostra che $\sum_j q(x_j)/\ell'(x_j) = 0$, con il polinomio nodale $\ell$ della @def:itp-node-polynomial.
2. Trova il segno di $\ell'(x_j)$ e concludi che $q = 0$.
3. Usa questo risultato per dimostrare che $2^{1 - n} T_n$ è l'unico polinomio monico di grado $n$ con norma del massimo $2^{1 - n}$ su $[-1, 1]$.
4. Dai una seconda dimostrazione della parte di unicità del @thm:bap-equioscillation.
:::

::: exercise exr:bap-gauss-nodes {level=3}
Sia $p_n$ il polinomio ortogonale di grado $n$ rispetto a un peso $w$ su $[a, b]$, con zeri $x_1, \dots, x_n$ (@prop:bap-zeros-real).

1. Dimostra che esistono pesi $w_1, \dots, w_n$ tali che $\sum_j w_j q(x_j) = \int_a^b q \, w \, dx$ per ogni $q \in \mathcal{P}_{n - 1}$.
2. Dividi $q \in \mathcal{P}_{2n - 1}$ per $p_n$ e dimostra che la stessa formula vale per $q$.
3. Applica la formula a $\ell_j^2$, con il polinomio base di Lagrange $\ell_j$, per dimostrare che $w_j > 0$.
:::

::: exercise exr:bap-hilbert-cond {level=3}
1. Dimostra che $\lambda_{\max}(H_n) \ge 1$ e che $\lambda_{\min}(H_n) \le c^{\mathsf T} H_n c / c^{\mathsf T} c$ per ogni $c \ne 0$.
2. Prendi come $c$ i coefficienti del polinomio monico di grado $n - 1$ con norma del massimo minima su $[0, 1]$. Dimostra che questa norma è $2 \cdot 4^{1 - n}$.
3. Concludi $\kappa_2(H_n) \ge 16^{n}/64$, e confronta con la @fig:bap-hilbert.
:::

::: exercise exr:bap-bv-one {level=3}
Sia $f$ continua su $[-1, 1]$ con coefficienti di Chebyshev $a_k$, e sia $f'$ del tipo della @prop:bap-bv-decay con coefficienti $b_k$ e variazione totale $V$.

1. Usa $T_{k + 1}'/(k + 1) - T_{k - 1}'/(k - 1) = 2T_k$ per dimostrare che $a_k = (b_{k - 1} - b_{k + 1})/(2k)$ per $k \ge 2$.
2. Deduci $\lvert a_k \rvert \le 2V/(\pi (k^2 - 1))$ dal caso $\nu = 0$.
3. Dimostra che il limite è ottimale per $\lvert x \rvert$.
:::

::: exercise exr:bap-remez-convergence {level=4 source=remez1934}
Segui l'articolo di Remez. Dimostra che gli errori livellati $\lvert E \rvert$ dell'algoritmo di Remez crescono e convergono a $E_n(f)$, e che per $f$ liscia la convergenza è quadratica.
:::

::: exercise exr:bap-cheb-lebesgue {level=4 source=trefethen2019}
Dimostra che la costante di Lebesgue degli $n + 1$ punti di Chebyshev soddisfa $\Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1$, e che la costante $\frac{2}{\pi}$ non si può rendere più piccola.
:::

## Approfondimenti

- La norma 2 dà la migliore approssimazione risolvendo un sistema lineare, mentre la norma del massimo richiede un'iterazione. Perché si preferisce comunque la norma del massimo per funzioni di libreria come $e^{x}$ e $\sin x$?
- L'interpolante di Chebyshev ha un errore che è al più poche volte quello della migliore approssimazione. Quando conviene eliminare questo fattore pagando il costo dell'algoritmo di Remez?
- Il tasso di decadimento dei coefficienti di Chebyshev ci dice quanto è liscia $f$. Come potrebbe un programma usare questo per decidere dove fermarsi?
- Piccolo progetto: scrivi un programma Go che prende una funzione, calcola i suoi coefficienti di Chebyshev per $n$ crescente e si ferma quando gli ultimi coefficienti scendono sotto $10^{-15}$. Poi riporta il grado, l'integrale e l'errore massimo su una griglia fine.
