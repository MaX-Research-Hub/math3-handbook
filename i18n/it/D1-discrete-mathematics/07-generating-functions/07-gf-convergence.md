---
title: Quando una serie formale è una funzione
source: content/D1-discrete-mathematics/07-generating-functions/07-gf-convergence.md
source_hash: "9ebbed5d"
translator: agent
reviewed_by: ""
---

Finora $x$ era un simbolo, e nessun teorema di questo capitolo aveva bisogno di un valore per esso. Molte funzioni generatrici sono anche funzioni di una variabile reale, e l'analisi allora dà di più: le formule di N1 per funzioni note, e stime dell'ordine di grandezza dei coefficienti. Questa sezione è un collegamento con N1, Capitolo 15. Nient'altro nel libro dipende da essa.

## Serie formali con un raggio {#sec:gf-convergence-link link=N1}

Sia $A(x) = \sum a_n x^n$ una serie formale di potenze il cui [[radius-of-convergence|raggio di convergenza]] $R$ è positivo (@def:radius-of-convergence). Allora la [[power-series|serie di potenze]] definisce una funzione $f_A(x) = \sum a_n x^n$ per $\lvert x \rvert < R$. Tre risultati di N1, Capitolo 15, dicono che le operazioni formali di questo capitolo coincidono con le operazioni su queste funzioni:

- se $A$ e $B$ hanno raggi positivi, allora il prodotto formale $AB$ ha raggio positivo e $f_{AB} = f_A f_B$ vicino a 0, per il prodotto di serie di potenze (@prop:ps-product); lo stesso vale per le somme;
- la derivata formale $A'$ ha lo stesso raggio, e $f_{A'} = (f_A)'$ (@thm:power-series-differentiable);
- due serie che definiscono la stessa funzione vicino a 0 hanno gli stessi coefficienti (@cor:ps-uniqueness).

Quindi un'identità tra funzioni vicino a 0 dà un'identità tra serie formali, e vale il viceversa quando tutte le serie nell'identità hanno raggi positivi. Per esempio $f_E(x) = e^x$ per ogni $x$, per la serie della [[exponential-function|funzione esponenziale]] (@ex:ps-exp-sin-cos), e la @prop:gf-exp-add diventa la regola $e^{ax} e^{bx} = e^{(a+b)x}$. La serie formale $\frac{1}{1 - cx}$ è la somma di una [[geometric-series|serie geometrica]] per $\lvert x \rvert < 1/\lvert c \rvert$.

## Il raggio dice la crescita {#sec:gf-radius-growth link=N1}

Per la formula del rapporto (@prop:ps-ratio-radius), se $\lvert a_{n+1}/a_n \rvert$ tende a un limite $L > 0$, allora $R = 1/L$. Quindi il raggio misura quanto rapidamente crescono i coefficienti.

- Per i numeri di Fibonacci, $F_{n+1}/F_n$ tende a $\phi$, quindi la serie @eq:gf-fibonacci ha raggio $1/\phi = \phi - 1 \approx 0.618$. Questa è la radice di $1 - x - x^2$ più vicina a 0, dove la funzione $\frac{x}{1 - x - x^2}$ non è definita. N1 tratta questa serie nell'@ex:ps-fibonacci.
- Per i numeri di Catalan, per l'@eq:gf-catalan-ratio, $C_{n+1}/C_n = \frac{4n + 2}{n + 2}$ tende a 4, quindi $R = \frac14$.
- Per i numeri di partizione, poiché $p(n) \ge 1$, il raggio dell'@eq:gf-euler-product è al più 1. L'@exr:gf-partition-radius mostra che è esattamente 1: $p(n)$ cresce più lentamente di $c^n$ per ogni $c > 1$.
- Per i fattoriali, la serie ordinaria $\sum n! \, x^n$ ha raggio 0. Non definisce alcuna funzione, eppure il metodo formale della Sezione 6 ha funzionato con essa. La serie esponenziale dei dismutazioni, $\frac{E(-x)}{1 - x}$, ha raggio 1, ed è la funzione $\frac{e^{-x}}{1 - x}$. I suoi coefficienti $D_n/n!$ tendono a $e^{-1}$, come ha mostrato il Capitolo 5 (@prop:ie-derangement-limit).

## La serie di Catalan come funzione {#sec:gf-catalan-function link=N1}

La dimostrazione del @thm:catalan-formula ha usato la serie $D(x) = 1 - 2x C(x)$ con $D(x)^2 = 1 - 4x$ e con termine noto 1. Una sola serie formale possiede queste due proprietà. Infatti se $G^2 = H^2$ e sia $G$ sia $H$ hanno termine noto 1, allora $(G - H)(G + H) = 0$. La serie $G + H$ ha termine noto 2, quindi è invertibile (@prop:gf-inverse), e quindi $G = H$. Per la serie binomiale (@thm:binomial-series) con $\alpha = \frac12$, la funzione $\sqrt{1 - 4x}$ è una serie di potenze per $\lvert x \rvert < \frac14$, con termine noto 1, il cui quadrato è $1 - 4x$. Per unicità i suoi coefficienti sono quelli di $D$:
$$ D(x) = \sum_{n \ge 0} \binom{1/2}{n} (-4)^n x^n , \qquad C_n = -\frac12 \, d_{n+1} = -\frac12 \binom{1/2}{n+1} (-4)^{n+1} . $$
Il coefficiente $\binom{1/2}{n+1}$ di N1 (@def:ps-binomial-series) riporta a $\frac{1}{n+1}\binom{2n}{n}$, come si verifica nell'@exr:gf-catalan-binomial. Come funzioni,
$$ C(x) = \frac{1 - \sqrt{1 - 4x}}{2x} \qquad \text{per } 0 < \lvert x \rvert < \tfrac14 , $$
che è la soluzione dell'@eq:gf-catalan-equation fornita dalla formula risolutiva delle equazioni di secondo grado, con il segno scelto in modo che $C(0) = 1$.

::: check chk:gf-convergence
1. Qual è il raggio di convergenza della funzione generatrice esponenziale $\sum n! \, x^n/n!$ delle permutazioni?
2. Qual è il raggio di $\frac{1}{(1 - 2x)(1 - 3x)}$?
3. Calcola $\binom{1/2}{2}$ e verifica che $-\frac12 \binom{1/2}{2} (-4)^2 = C_1$.
:::
