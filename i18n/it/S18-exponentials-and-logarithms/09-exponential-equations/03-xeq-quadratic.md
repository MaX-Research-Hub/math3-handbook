---
title: "Equazioni di secondo grado nascoste"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/03-xeq-quadratic.md
source_hash: "06adf213"
translator: agent
reviewed_by: ""
---

L'equazione $4^x - 6 \cdot 2^x + 8 = 0$ ha due potenze con basi diverse e una costante. Non possiamo scriverla come $b^s = b^t$, e prendere i logaritmi non aiuta con una somma. Ma $4^x = \left(2^2\right)^x = \left(2^x\right)^2$. Quindi l'equazione è un'equazione di secondo grado in $2^x$.

## La sostituzione $u = b^x$

::: example ex:xeq-four-two
Risolvi $4^x - 6 \cdot 2^x + 8 = 0$.

Poni $u = 2^x$. Allora $4^x = u^2$, e l'equazione diventa
$$ u^2 - 6u + 8 = 0, \qquad (u - 2)(u - 4) = 0. $$
Per la legge di annullamento del prodotto, $u = 2$ oppure $u = 4$. Ora torniamo a $x$. Da $2^x = 2$ si ottiene $x = 1$, e da $2^x = 4$ si ottiene $x = 2$. Verifica: $4 - 12 + 8 = 0$ e $16 - 24 + 8 = 0$. La @fig:xeq-two-steps mostra i due passi.
:::

::: figure fig:xeq-two-steps {fig=s18-xeq-two-steps width=0.95}
I due passi dell'@ex:xeq-four-two. (a) La parabola $y = u^2 - 6u + 8$ incontra l'asse $u$ in $u = 2$ e $u = 4$. (b) La curva $u = 2^x$ incontra le rette $u = 2$ e $u = 4$ rispettivamente in $x = 1$ e $x = 2$.
:::

Il metodo ha due passi, e il secondo è facile da dimenticare. L'equazione di secondo grado dà i valori di $u$, non di $x$. Ogni valore di $u$ è una nuova equazione esponenziale $b^x = u$.

::: proposition prop:xeq-substitution (Quante soluzioni)
Sia $b > 0$ con $b \ne 1$, e siano $A \ne 0$, $B$ e $C$ numeri. Le soluzioni di
$$ A \cdot b^{2x} + B \cdot b^x + C = 0 $$
sono i numeri $x$ tali che $b^x = u$, dove $u$ è una radice positiva di $A u^2 + B u + C = 0$. Ogni radice positiva dà esattamente una soluzione $x$, e una radice $u \le 0$ non ne dà nessuna.
:::

::: proof
Poiché $b^{2x} = \left(b^x\right)^2$, un numero $x$ risolve l'equazione esattamente quando $u = b^x$ è una radice di $A u^2 + B u + C = 0$. I valori di $b^x$ sono positivi, quindi una radice $u \le 0$ non è mai della forma $b^x$. Per una radice $u > 0$ esiste esattamente un $x$ tale che $b^x = u$, per il @thm:expf-range. Due radici diverse danno due numeri $x$ diversi, perché $x \mapsto b^x$ è una funzione.
:::

Quindi l'equazione ha al massimo due soluzioni, tante quante sono le radici positive dell'equazione di secondo grado. La stessa idea ha risolto le equazioni biquadrate di S15 con $u = x^2$ (@def:qf-biquadratic). Lì abbiamo scartato le radici negative $u$ perché un quadrato non è mai negativo. Qui le scartiamo perché una potenza $b^x$ non è mai negativa né nulla.

::: example ex:xeq-reject
Risolvi $9^x - 3^x - 6 = 0$.

Con $u = 3^x$, l'equazione è $u^2 - u - 6 = (u - 3)(u + 2) = 0$, quindi $u = 3$ oppure $u = -2$. La radice $u = -2$ dà $3^x = -2$, che non ha soluzione. La radice $u = 3$ dà $x = 1$. Quindi l'unica soluzione è $x = 1$. La @fig:xeq-reject mostra perché la seconda radice si perde.
:::

::: figure fig:xeq-reject {fig=s18-xeq-reject width=0.6}
La curva $u = 3^x$ incontra la retta $u = 3$ una volta, in $x = 1$. Non incontra mai la retta $u = -2$, perché ogni valore di $3^x$ è positivo.
:::

::: pitfall pit:xeq-stop-at-u (Fermarsi a $u$)
Ben risolve $4^x - 6 \cdot 2^x + 8 = 0$ e scrive «le soluzioni sono 2 e 4». Questi sono i valori di $u = 2^x$, non di $x$. Sostituisci $x = 4$ nell'equazione: $256 - 96 + 8 = 168$, non 0. Finisci sempre con le equazioni $2^x = 2$ e $2^x = 4$.
:::

## Forme nascoste

La sostituzione è utile ogni volta che le potenze si possono scrivere con $b^x$ e il suo quadrato. Cerca $b^{2x}$, $b^{x + k} = b^k \cdot b^x$ e $b^{-x} = \frac{1}{b^x}$.

::: example ex:xeq-shifted
Risolvi $2^{2x + 1} - 5 \cdot 2^x + 2 = 0$.

Poiché $2^{2x + 1} = 2 \cdot \left(2^x\right)^2$, la sostituzione $u = 2^x$ dà $2u^2 - 5u + 2 = (2u - 1)(u - 2) = 0$. Quindi $u = \frac{1}{2}$ oppure $u = 2$, e $x = -1$ oppure $x = 1$.
:::

::: example ex:xeq-reciprocal
Risolvi $e^x + e^{-x} = 4$.

Con $u = e^x$ si ha $e^{-x} = \frac{1}{u}$. Moltiplica l'equazione $u + \frac{1}{u} = 4$ per $u > 0$: $u^2 - 4u + 1 = 0$. La formula risolutiva dà $u = 2 + \sqrt{3}$ oppure $u = 2 - \sqrt{3}$. Entrambi sono positivi, poiché $\sqrt{3} < 2$. Quindi ci sono due soluzioni, $x = \ln\left(2 + \sqrt{3}\right) \approx 1.317$ e $x = \ln\left(2 - \sqrt{3}\right) \approx -1.317$.

Le due soluzioni sono opposte, perché $\left(2 + \sqrt{3}\right)\left(2 - \sqrt{3}\right) = 1$. Non è un caso: il membro di sinistra non cambia quando si sostituisce $x$ con $-x$. La @fig:xeq-symmetric mostra la curva.
:::

::: figure fig:xeq-symmetric {fig=s18-xeq-symmetric width=0.65}
La curva $y = e^x + e^{-x}$ è simmetrica rispetto all'asse $y$, con il punto più basso in $(0, 2)$. La retta $y = 4$ la incontra in $x \approx -1.317$ e $x \approx 1.317$.
:::

Il discriminante dell'equazione di secondo grado ci dice altro. Per $e^x + e^{-x} = k$ si ottiene $u^2 - ku + 1 = 0$, con discriminante $k^2 - 4$. Per $-2 < k < 2$ è negativo, quindi non esiste nessuna radice reale $u$. Per $k \le -2$ ci sono radici reali, ma il loro prodotto è $1$ e la loro somma è $k$, quindi entrambe sono negative, e $u = e^x$ non è mai negativo. Quindi non c'è soluzione per $k < 2$. Questo dimostra che $e^x + e^{-x} \ge 2$ per ogni $x$, come mostra la @fig:xeq-symmetric.

::: check chk:xeq-quadratic
1. Risolvi $4^x - 3 \cdot 2^x + 2 = 0$.
2. Risolvi $25^x + 5^x - 2 = 0$.
3. Risolvi $3^x + 3^{2 - x} = 10$.
4. Per quali valori di $k$ l'equazione $4^x - 2^x = k$ ha esattamente una soluzione?
:::
