---
title: Serie di potenze e raggio di convergenza
source: content/N1-calculus/15-power-series/01-ps-radius.md
source_hash: "149929e6"
translator: agent
reviewed_by: ""
---

Tre serie mostrano quanto può variare il comportamento. La serie geometrica $\sum x^n$ converge esattamente per $|x| < 1$. La serie $\sum x^n/n!$ converge per ogni $x$, per il criterio del rapporto: il rapporto tra due termini consecutivi è $|x|/(n + 1) \to 0$. La serie $\sum n!\, x^n$ converge solo in $x = 0$: per $x \ne 0$ il rapporto è $(n + 1)|x| \to \infty$. Ogni insieme di convergenza è un intervallo simmetrico rispetto a 0, a meno degli estremi, e in questa sezione dimostriamo che è sempre così.

::: definition def:power-series (Serie di potenze)
Siano $c_0, c_1, c_2, \dots$ numeri reali e sia $a \in \mathbb{R}$. La **serie di potenze** con coefficienti $c_n$ e centro $a$ è la serie
$$ \sum_{n=0}^\infty c_n (x - a)^n = c_0 + c_1 (x - a) + c_2 (x - a)^2 + \cdots , $$
per $x \in \mathbb{R}$, con $(x - a)^0 = 1$ anche in $x = a$. La sua somma $f(x)$ è definita in ogni $x$ dove la serie converge.
:::

Una serie di potenze converge nel suo centro, con somma $c_0$. La sostituzione $y = x - a$ porta il centro in 0, così enunciamo i teoremi per $a = 0$. Un polinomio è una serie di potenze con solo un numero finito di coefficienti $\ne 0$.

::: example ex:ps-series-examples (Serie di potenze)
1. La serie geometrica $\sum_{n=0}^\infty x^n$ ha $c_n = 1$, e la sua somma è $1/(1 - x)$ per $|x| < 1$.
2. La serie $\sum_{n=0}^\infty (-1)^n x^{2n}$ della @fig:ps-opening ha $c_{2n} = (-1)^n$ e $c_{2n+1} = 0$.
3. La serie $\sum_{n=0}^\infty (x - 2)^n / 3^n$ ha centro 2. È la serie geometrica in $(x - 2)/3$, quindi converge esattamente per $|x - 2| < 3$, cioè su $(-1, 5)$.
:::

La serie di funzioni $\sum_{n=1}^\infty 1/(1 + x^2)^n$ non è una serie di potenze. È geometrica in $1/(1 + x^2)$, quindi converge esattamente per $x \ne 0$, e questo insieme non è un intervallo. Il lemma successivo mostra che per una serie di potenze questo non può accadere.

::: lemma lem:ps-domination (Convergenza in un punto)
Se $\sum c_n x_0^n$ converge, allora $\sum c_n x^n$ converge assolutamente per ogni $x$ con $|x| < |x_0|$.
:::

::: proof
I termini $c_n x_0^n$ tendono a 0 per la @prop:ser-terms-to-zero, quindi sono limitati: $|c_n x_0^n| \le B$ per ogni $n$. Sia $|x| < |x_0|$ e poniamo $q = |x|/|x_0| < 1$. Allora
$$ |c_n x^n| = |c_n x_0^n| \, q^n \le B q^n . $$
La serie geometrica $\sum B q^n$ converge, e $\sum |c_n x^n|$ converge per il @thm:comparison-test.
:::

::: lean lem:ps-domination
:::

Quindi la convergenza in un punto dà la convergenza in tutti i punti più vicini a 0, e il confine è un solo numero.

::: definition def:radius-of-convergence (Raggio di convergenza)
Il **raggio di convergenza** di $\sum c_n x^n$ è
$$ R = \sup \Bigl\{ |x| : \sum c_n x^n \text{ converge} \Bigr\} , $$
con $R = \infty$ quando questo insieme non è limitato superiormente. L'insieme non è mai vuoto, poiché contiene 0, quindi $0 \le R \le \infty$.
:::

::: proposition prop:ps-radius (Dentro e fuori dal raggio)
Sia $R$ il raggio di convergenza di $\sum c_n x^n$. La serie converge assolutamente per $|x| < R$ e diverge per $|x| > R$.
:::

::: proof
Sia $|x| < R$. Per la @prop:reals-sup-approx, oppure perché l'insieme non è limitato quando $R = \infty$, esiste un punto $x_0$ di convergenza con $|x_0| > |x|$. Per il @lem:ps-domination la serie converge assolutamente in $x$. Sia $|x| > R$. Se la serie convergesse in $x$, allora $|x|$ apparterrebbe all'insieme della definizione, e $|x| \le R$. Quindi diverge.
:::

La proposizione non dice nulla sui due punti $x = \pm R$. L'insieme di convergenza è quindi uno degli intervalli $(-R, R)$, $[-R, R)$, $(-R, R]$ e $[-R, R]$ quando $0 < R < \infty$. Questo insieme è l'**intervallo di convergenza**. Per $R = 0$ è $\{0\}$, e per $R = \infty$ è $\mathbb{R}$. Tutti e quattro i casi si verificano, già con $R = 1$, come mostra la @fig:ps-radius.

::: figure fig:ps-radius {fig=n1-radius width=1}
L'intervallo di convergenza di quattro serie di potenze con raggio 1. Dentro $(-1, 1)$ ciascuna converge assolutamente, e fuori $[-1, 1]$ ciascuna diverge. Agli estremi si hanno i quattro casi: un punto pieno indica la convergenza, un punto vuoto la divergenza.
:::

::: example ex:ps-ends (I quattro casi agli estremi)
Ogni serie qui sotto ha $R = 1$, per la @prop:ps-ratio-radius che segue.

1. $\sum x^n$: in $x = \pm 1$ i termini non tendono a 0. L'intervallo è $(-1, 1)$.
2. $\sum x^n/n$: in $x = 1$ è la serie armonica, che diverge (@prop:harmonic-diverges). In $x = -1$ converge per il @thm:alternating-series-test. L'intervallo è $[-1, 1)$.
3. $\sum (-1)^{n+1} x^n/n$: la stessa serie con $-x$ al posto di $x$. L'intervallo è $(-1, 1]$.
4. $\sum x^n/n^2$: in $x = \pm 1$ la serie dei valori assoluti è $\sum 1/n^2$, che converge per la @prop:p-series. L'intervallo è $[-1, 1]$.
:::

Il criterio del rapporto dà il raggio nella maggior parte degli esempi.

::: proposition prop:ps-ratio-radius (La formula del rapporto)
Sia $c_n \ne 0$ per ogni $n$, e sia $|c_{n+1}|/|c_n| \to L$, dove $L$ è un numero $\ge 0$ o $\infty$. Allora $R = 1/L$, con $1/0 = \infty$ e $1/\infty = 0$.
:::

::: proof
Per $x \ne 0$ poniamo $a_n = |c_n x^n| > 0$. Allora $a_{n+1}/a_n \to L|x|$. Se $L|x| < 1$, allora $\sum a_n$ converge per il @thm:ratio-test. Se $L|x| > 1$, allora $a_{n+1} > a_n$ da un certo indice in poi, quindi i termini non tendono a 0, e la serie diverge per la @prop:ser-terms-to-zero. Quindi $R = 1/L$.
:::

La formula del rapporto non funziona quando infiniti coefficienti sono nulli, come in $\sum (-1)^n x^{2n}$. Il criterio della radice con il limite superiore del Capitolo 3 funziona sempre, con $\limsup b_n = \infty$ quando $(b_n)$ non è limitata superiormente.

::: theorem thm:cauchy-hadamard (Formula di Cauchy-Hadamard)
Sia $\rho = \limsup_{n \to \infty} \sqrt[n]{|c_n|}$, un numero $\ge 0$ o $\infty$. Il raggio di convergenza di $\sum c_n x^n$ è
$$ R = \frac{1}{\rho} , \qquad\text{con } \frac10 = \infty \text{ e } \frac{1}{\infty} = 0 . $$ {#eq:ps-cauchy-hadamard}
:::

::: proof
Fissiamo $x \ne 0$ e poniamo $b_n = \sqrt[n]{|c_n x^n|} = |x| \sqrt[n]{|c_n|}$. Se si moltiplica una successione per la costante $|x| > 0$, anche il suo limite superiore si moltiplica per $|x|$, quindi $\limsup b_n = \rho |x|$, anche quando entrambi sono $\infty$.

Sia $\rho |x| < 1$, e scegliamo $q$ con $\rho |x| < q < 1$. Per la condizione 1 della @prop:limsup-characterization esiste un $N$ tale che $b_n < q$ per $n \ge N$, cioè $|c_n x^n| < q^n$. La serie $\sum |c_n x^n|$ converge per confronto con $\sum q^n$ (@thm:comparison-test).

Sia $\rho |x| > 1$. Se $\rho < \infty$, la condizione 2 della @prop:limsup-characterization con $\varepsilon = \rho |x| - 1$ dà $b_n > 1$ per infiniti $n$. Se $\rho = \infty$, la successione $(b_n)$ non è limitata superiormente, e di nuovo $b_n > 1$ per infiniti $n$. Per questi $n$, $|c_n x^n| > 1$, quindi i termini non tendono a 0, e la serie diverge per la @prop:ser-terms-to-zero.

Quindi la serie converge per $|x| < 1/\rho$ e diverge per $|x| > 1/\rho$. Per la @def:radius-of-convergence, $R = 1/\rho$.
:::

Quando i rapporti hanno limite $L$ con $0 < L < \infty$, anche le radici $\sqrt[n]{|c_n|}$ tendono a $L$ (@exr:ser-root-stronger), quindi le due formule coincidono.

::: example ex:ps-gap-series (Una serie con lacune)
Trova il raggio di $\sum_{n=0}^\infty 2^n x^{2n} = 1 + 2x^2 + 4x^4 + \cdots$.

I coefficienti sono $c_{2n} = 2^n$ e $c_{2n+1} = 0$, quindi la formula del rapporto non si applica. Le radici sono $\sqrt[2n]{2^n} = \sqrt 2$ nelle posizioni pari e 0 nelle posizioni dispari. Il loro limite superiore è $\rho = \sqrt 2$, quindi $R = 1/\sqrt 2 \approx 0.7071$ per il @thm:cauchy-hadamard. Per verifica: la serie è geometrica in $2x^2$, e diverge in tutti e due gli estremi.
:::

::: pitfall pit:ps-ends
Il raggio non dice nulla sugli estremi. Il criterio del rapporto in $x = R$ dà rapporto 1 e non decide, quindi usa i criteri del Capitolo 4, come nell'@ex:ps-ends. Un secondo errore riguarda il centro: per $\sum c_n (x - a)^n$ gli estremi sono $a - R$ e $a + R$.
:::

::: check chk:ps-radius
1. Trova il raggio di $\sum_{n=0}^\infty n^2 x^n / 3^n$.
2. Trova l'intervallo di convergenza di $\sum_{n=1}^\infty (x - 2)^n / (n \, 2^n)$.
3. Una serie di potenze $\sum c_n x^n$ può convergere in $x = 3$ e divergere in $x = -2$?
:::
