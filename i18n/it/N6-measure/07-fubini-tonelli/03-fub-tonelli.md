---
title: Il teorema di Tonelli
source: content/N6-measure/07-fubini-tonelli/03-fub-tonelli.md
source_hash: "23a28c23"
translator: agent
reviewed_by: ""
---

Il volume sotto una superficie si può calcolare con fette in entrambe le direzioni. La @fig:fub-tonelli mostra il solido sotto $f(x, y) = \frac12 + x^2 y$ sul quadrato unitario. La fetta con $x$ fissato ha area
$$ A(x) = \int_0^1 \Big(\frac12 + x^2 y\Big) \, dy = \frac12 + \frac{x^2}{2} , $$
e la fetta con $y$ fissato ha area $B(y) = \frac12 + \frac{y}{3}$. Entrambe danno il volume: $\int_0^1 A = \frac12 + \frac16 = \frac23$ e $\int_0^1 B = \frac12 + \frac16 = \frac23$.

::: figure fig:fub-tonelli {fig=n6-fub-tonelli width=0.95}
Il solido sotto $z = \frac12 + x^2 y$ sul quadrato unitario. A sinistra: fette con $x$ fissato, con le aree $A(x) = \frac12 + \frac{x^2}{2}$. A destra: fette con $y$ fissato, con le aree $B(y) = \frac12 + \frac{y}{3}$. Sia $\int_0^1 A$ sia $\int_0^1 B$ danno il volume $\frac23$.
:::

Per una funzione $f \ge 0$ e misure σ-finite l'ordine non conta mai, e non serve alcuna condizione di integrabilità.

::: theorem thm:fub-tonelli (Teorema di Tonelli)
Siano $\mu$ e $\nu$ σ-finite, e sia $f : X \times Y \to [0, \infty]$ $\mathcal{A} \otimes \mathcal{B}$-misurabile. Allora $x \mapsto \int_Y f_x \, d\nu$ è $\mathcal{A}$-misurabile, $y \mapsto \int_X f^y \, d\mu$ è $\mathcal{B}$-misurabile, e in $[0, \infty]$
$$ \int_{X \times Y} f \, d(\mu \otimes \nu) = \int_X \Big( \int_Y f(x, y) \, d\nu(y) \Big) d\mu(x) = \int_Y \Big( \int_X f(x, y) \, d\mu(x) \Big) d\nu(y) . $$ {#eq:fub-tonelli}
:::

::: proof
Per $f = \mathbf{1}_E$ gli integrali interni sono $\nu(E_x)$ e $\mu(E^y)$, e l'@eq:fub-tonelli è il @thm:fub-product-measure. Entrambi i membri dell'@eq:fub-tonelli sono additivi in $f$ e rispettano la moltiplicazione per costanti $c \ge 0$ (@thm:lint-additive e le regole dopo la @def:lint-nonnegative), quindi l'uguaglianza vale per le funzioni semplici $f \ge 0$. Per una $f$ generale, prendi funzioni semplici $\varphi_n \ge 0$ che crescono verso $f$ (@thm:mfn-simple-approx). Per ogni $x$, $\int \varphi_n(x, y) \, d\nu(y)$ cresce verso $\int f(x, y) \, d\nu(y)$ per il @thm:mct-monotone, quindi il limite è misurabile in $x$ (@thm:mfn-limits). Applica di nuovo il @thm:mct-monotone all'integrale esterno e al primo membro dell'@eq:fub-tonelli. L'altro ordine è analogo.
:::

Per le misure di conteggio su $\mathbb{N}$, il teorema di Tonelli afferma che una serie doppia a termini $a_{mn} \ge 0$ si può sommare per righe o per colonne, con lo stesso risultato in $[0, \infty]$. I test Go della @sec:fub-counterexamples lo verificano con $a_{mn} = 2^{-m} 3^{-n}$.

::: example ex:fub-frullani
Per $0 < a < b$,
$$ \int_0^\infty \frac{e^{-ax} - e^{-bx}}{x} \, dx = \ln \frac{b}{a} . $$
La funzione integranda non ha una primitiva elementare in $x$, ma è un integrale in una seconda variabile: $\frac{e^{-ax} - e^{-bx}}{x} = \int_a^b e^{-xy} \, dy$. La funzione $e^{-xy}$ è continua e positiva su $(0, \infty) \times [a, b]$, quindi per il teorema di Tonelli si può scambiare l'ordine:
$$ \int_0^\infty \int_a^b e^{-xy} \, dy \, dx = \int_a^b \int_0^\infty e^{-xy} \, dx \, dy = \int_a^b \frac{dy}{y} = \ln \frac{b}{a} . $$
Per $a = 1$ e $b = 2$ il valore è $\ln 2 \approx 0.6931$.
:::

::: check chk:fub-tonelli
1. Calcola $\int_0^1 \int_0^1 (x + y)^2 \, dx \, dy$ nei due ordini.
2. Usa il teorema di Tonelli per dimostrare che $\int_0^1 \int_0^1 \frac{dx \, dy}{(x + y)^{3/2}}$ è finito.
3. Perché la dimostrazione del @thm:fub-tonelli richiede $f \ge 0$?
:::
