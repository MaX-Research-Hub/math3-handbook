---
title: Il nucleo di Peano
source: content/C1-numerical-analysis/06-quadrature/03-qdr-peano.md
source_hash: "a168befa"
translator: agent
reviewed_by: ""
---

N1 dimostrò che l'errore della regola dei trapezi su un pannello è $\int w f''$ per un peso $w$ che ha segno costante (@lem:num-trapezoid-panel), e dedusse la costante $\frac{1}{12}$. La dimostrazione dell'errore di Simpson richiedeva un espediente a parte. G. Peano trovò un ragionamento che vale per ogni regola: un funzionale d'errore che si annulla sui polinomi di grado $m$ è un integrale di $f^{(m + 1)}$ rispetto a una funzione fissa. Quella funzione è l'oggetto di questa sezione.

## Il nucleo

Sia $E(f) = I(f) - Q_n(f)$ l'errore di una regola su $[a, b]$ con nodi in $[a, b]$. Per un intero $m \ge 0$ e un punto $t$, scrivi $(x - t)_+^{m}$ per la funzione di $x$ che vale $(x - t)^{m}$ quando $x > t$ e $0$ altrimenti. Ha $m - 1$ derivate continue, e per $m = 0$ è un gradino.

::: definition def:qdr-peano-kernel (Nucleo di Peano)
Sia $E$ l'errore di una regola di grado di esattezza almeno $m$. Il **nucleo di Peano** di $E$ di ordine $m$ è
$$ K(t) = \frac{1}{m!} \, E\bigl( x \mapsto (x - t)_+^{m} \bigr) , \qquad a \le t \le b , $$
dove $E$ agisce su $(x - t)_+^{m}$ come funzione di $x$.
:::

::: lean def:qdr-peano-kernel
:::

::: theorem thm:qdr-peano (Teorema del nucleo di Peano) {lean="none: the proof needs the Peano kernel of a rule and Taylor's theorem with the integral remainder, and it is long"}
Sia $E$ l'errore di una regola su $[a, b]$ con nodi in $[a, b]$ e grado di esattezza almeno $m$, e sia $f \in C^{m + 1}[a, b]$. Allora
$$ E(f) = \int_a^b K(t) \, f^{(m + 1)}(t) \, dt . $$ {#eq:qdr-peano}
Se $K$ non cambia segno su $[a, b]$, esiste un $\xi \in [a, b]$ tale che
$$ E(f) = \frac{E(x^{m + 1})}{(m + 1)!} \, f^{(m + 1)}(\xi) . $$ {#eq:qdr-peano-mean}
:::

::: proof
La formula di Taylor con il resto integrale, che segue dal teorema fondamentale del calcolo per $m$ integrazioni per parti, dà per $x \in [a, b]$
$$ f(x) = q(x) + \frac{1}{m!} \int_a^x (x - t)^{m} f^{(m + 1)}(t) \, dt = q(x) + \frac{1}{m!} \int_a^b (x - t)_+^{m} f^{(m + 1)}(t) \, dt , $$
dove $q$ è il polinomio di Taylor di grado $m$ in $a$. Applica $E$. Poiché $E(q) = 0$, resta solo il termine integrale. La parte della regola $E$ valuta questo termine nei nodi, il che dà $\sum_j w_j \frac{1}{m!} \int_a^b (x_j - t)_+^{m} f^{(m + 1)}(t) \, dt$. La parte integrale dà un integrale doppio su $x$ e $t$ di una funzione limitata continua tranne sulla retta $x = t$, quindi si può cambiare l'ordine di integrazione. In entrambe le parti $E$ entra nell'integrale rispetto a $t$, e
$$ E(f) = \int_a^b \frac{1}{m!} E\bigl( (x - t)_+^{m} \bigr) f^{(m + 1)}(t) \, dt = \int_a^b K(t) f^{(m + 1)}(t) \, dt . $$
Se $K$ ha segno costante, il teorema del valor medio per gli integrali dà un $\xi$ tale che $E(f) = f^{(m + 1)}(\xi) \int_a^b K$. Per trovare $\int_a^b K$, applica l'@eq:qdr-peano a $f = x^{m + 1}/(m + 1)!$, la cui derivata di ordine $m + 1$ è 1: $\int_a^b K = E(x^{m + 1})/(m + 1)!$.
:::

La costante nell'@eq:qdr-peano-mean non richiede un integrale: è l'errore della regola su un monomio. Quando $K$ cambia segno, l'@eq:qdr-peano dà comunque la stima ottimale $\lvert E(f) \rvert \le \max \lvert f^{(m + 1)} \rvert \int_a^b \lvert K \rvert$.

## Le regole dei trapezi e di Simpson

Per la regola dei trapezi su $[0, 1]$ e $m = 1$,
$$ K(t) = \int_0^1 (x - t)_+ \, dx - \frac{1}{2} \bigl( (0 - t)_+ + (1 - t)_+ \bigr) = \frac{(1 - t)^{2}}{2} - \frac{1 - t}{2} = -\frac{t (1 - t)}{2} , $$
che è $\le 0$, con $\int_0^1 K = -\frac{1}{12}$. Quindi $E(f) = -\frac{1}{12} f''(\xi)$. Su un pannello di ampiezza $h$, la sostituzione $x = c + sh$ moltiplica il nucleo per $h^{2}$ e l'integrale per $h$, quindi $E = -\frac{h^{3}}{12} f''(\xi)$, e la regola composta ha
$$ I(f) - T_n(f) = -\frac{(b - a) h^{2}}{12} f''(\xi) , $$ {#eq:qdr-trapezoid-exact}
dove i valori $f''(\xi_k)$ dei pannelli sono stati mediati in un unico valore per il teorema dei valori intermedi. Così la disuguaglianza del @thm:trapezoidal-error diventa un'uguaglianza.

Per la regola di Simpson su $[-1, 1]$ il grado è 3, quindi prendi $m = 3$. Il calcolo dell'@exr:qdr-simpson-kernel dà
$$ K(t) = -\frac{(1 - \lvert t \rvert)^{3} (1 + 3 \lvert t \rvert)}{72} , \qquad \int_{-1}^{1} K = -\frac{1}{90} . $$
La costante segue anche dall'@eq:qdr-peano-mean senza il nucleo: $E(x^{4}) = \frac{2}{5} - \frac{1}{3}(1 + 0 + 1) = -\frac{4}{15}$, e $-\frac{4}{15}/4! = -\frac{1}{90}$. Su un pannello doppio di semiampiezza $h$, l'errore è $-\frac{h^{5}}{90} f^{(4)}(\xi)$, e la regola composta ha $I - S_n = -\frac{(b - a) h^{4}}{180} f^{(4)}(\xi)$, di nuovo un'uguaglianza. La @fig:qdr-peano-kernels disegna entrambi i nuclei.

::: figure fig:qdr-peano-kernels {fig=c1-qdr-peano-kernels width=0.95}
I nuclei di Peano di due regole. (a) La regola dei trapezi su $[0, 1]$ con $m = 1$: $K(t) = -t(1 - t)/2$, con minimo $-\frac{1}{8}$. (b) La regola di Simpson su $[-1, 1]$ con $m = 3$: $K(t) = -(1 - \lvert t \rvert)^{3}(1 + 3\lvert t \rvert)/72$, con minimo $-\frac{1}{72}$, disegnato 9 volte più alto rispetto a (a). Entrambi hanno segno costante, quindi si applica la forma del valor medio (@eq:qdr-peano-mean).
:::

Un caso contrario: la regola di Simpson è esatta anche per le funzioni lineari, quindi ha un nucleo di ordine $m = 1$. Per $0 \le t \le 1$ tale nucleo è $\frac{(1 - t)^{2}}{2} - \frac{1 - t}{3} = \frac{(1 - t)(1 - 3t)}{6}$, che cambia segno in $t = \frac{1}{3}$, ed è pari in $t$. Per questo nucleo la forma del valor medio non vale. Il suo integrale è $E(x^{2})/2 = 0$, quindi la forma del valor medio darebbe $E(f) = 0$ per ogni $f$, il che è falso, poiché $E(x^{4}) = -\frac{4}{15}$. Il nucleo utile è quello di ordine più alto.

## Usare la formula dell'errore

L'uguaglianza dell'@eq:qdr-trapezoid-exact dice più di una stima. Se $f'' > 0$ su $[a, b]$, la regola dei trapezi dà un valore troppo grande, e la regola del punto medio, il cui nucleo è positivo (@exr:qdr-midpoint-kernel), un valore troppo piccolo. Quindi le due regole racchiudono l'integrale. Per $\int_0^1 e^{x}$ con un pannello, la regola del punto medio dà $1.6487$, la regola dei trapezi $1.8591$, e $e - 1 = 1.7183$ è compreso tra i due.

::: pitfall pit:qdr-peano-sign
La forma del valor medio (@eq:qdr-peano-mean) vale solo quando il nucleo ha segno costante. Per molte regole di grado elevato non è così. Usa allora la stima con $\int \lvert K \rvert$, che è maggiore di $\lvert \int K \rvert$, oppure controlla numericamente il segno del nucleo prima di citare una costante d'errore.
:::

::: check chk:qdr-peano
1. Trova il nucleo di ordine $m = 0$ per la regola $Q(f) = f(0)$ su $[0, 1]$, e deduci $E(f) = \frac{1}{2} f'(\xi)$.
2. Perché $\int_a^b K = E(x^{m + 1})/(m + 1)!$?
3. Usa l'@eq:qdr-peano-mean per trovare la costante d'errore della regola $\frac{3}{8}$ su $[0, 3]$, sapendo che il suo nucleo di ordine 3 ha segno costante.
:::
