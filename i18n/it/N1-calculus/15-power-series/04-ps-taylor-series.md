---
title: Serie di Taylor
source: content/N1-calculus/15-power-series/04-ps-taylor-series.md
source_hash: "e691d655"
translator: agent
reviewed_by: ""
---

Per l'@eq:ps-coefficient, le derivate della somma nel centro determinano una serie di potenze. Ora rovesciamo il ragionamento: partiamo da una funzione liscia $f$ e formiamo la serie con i coefficienti $f^{(n)}(a)/n!$. Le sue somme parziali sono i polinomi di Taylor del Capitolo 9 (@def:taylor-polynomial). La serie converge e la sua somma è $f$?

::: definition def:taylor-series (Serie di Taylor)
Supponiamo che $f$ abbia derivate di ogni ordine su un intervallo aperto contenente $a$. La **serie di Taylor** di $f$ in $a$ è la serie di potenze
$$ \sum_{n=0}^\infty \frac{f^{(n)}(a)}{n!} (x - a)^n . $$
La sua somma parziale di grado $n$ è il polinomio di Taylor $T_n(x)$ di $f$ in $a$.
:::

::: definition def:analytic-at (Funzione analitica)
Una funzione $f$ è **analitica** in $a$ quando esistono un $\delta > 0$ e dei coefficienti $c_n$ tali che
$$ f(x) = \sum_{n=0}^\infty c_n (x - a)^n \qquad\text{per ogni } x \text{ con } |x - a| < \delta . $$
È analitica su un intervallo aperto $I$ quando è analitica in ogni punto di $I$.
:::

Se $f$ è analitica in $a$, allora per il @cor:ps-smooth, spostando il centro in $a$, la serie della definizione è la serie di Taylor di $f$ in $a$. Quindi $f$ è analitica in $a$ esattamente quando la sua serie di Taylor in $a$ converge a $f$ su qualche intervallo intorno ad $a$.

::: example ex:ps-taylor-examples (Funzioni analitiche)
1. Un polinomio è analitico in ogni punto: la sua serie di Taylor in $a$ finisce dopo un numero finito di termini e la sua somma è il polinomio (@exr:ps-recenter contiene la dimostrazione per tutte le serie di potenze).
2. $f(x) = 1/x$ in $a = 1$. Qui $f^{(n)}(x) = (-1)^n n!/x^{n+1}$, quindi $f^{(n)}(1)/n! = (-1)^n$ e la serie di Taylor è $\sum (-1)^n (x - 1)^n$. È una serie geometrica in $1 - x$, con somma $1/(1 + (x - 1)) = 1/x$ per $|x - 1| < 1$. Quindi $f$ è analitica in 1 e la serie converge esattamente su $(0, 2)$, fino al punto 0, dove $f$ non è definita.
:::

Il teorema seguente risponde alla domanda sulla somma con una stima del resto.

::: theorem thm:taylor-series-converges (Convergenza di una serie di Taylor)
Supponiamo che $f$ abbia derivate di ogni ordine su $I = (a - r, a + r)$ e che esistano costanti $M$ e $K$ tali che
$$ |f^{(n)}(x)| \le M K^n \qquad\text{per ogni } n \ge 0 \text{ e ogni } x \in I . $$
Allora la serie di Taylor di $f$ in $a$ converge a $f(x)$ per ogni $x \in I$.
:::

::: proof
Sia $x \in I$. Per il teorema di Taylor con resto di Lagrange (@thm:taylor-lagrange) esiste un $\xi$ compreso tra $a$ e $x$, quindi $\xi \in I$, tale che
$$ f(x) - T_n(x) = \frac{f^{(n+1)}(\xi)}{(n + 1)!} (x - a)^{n+1} . $$
Quindi $|f(x) - T_n(x)| \le M \, b^{n+1}/(n + 1)!$ con $b = K|x - a|$. Per ogni $b \ge 0$ la serie $\sum b^n/n!$ converge per il @thm:ratio-test, poiché il rapporto $b/(n + 1)$ tende a 0 (per $b = 0$ non c'è nulla da dimostrare). I suoi termini tendono a 0 per la @prop:ser-terms-to-zero, quindi $T_n(x) \to f(x)$.
:::

::: lean thm:taylor-series-converges
:::

::: example ex:ps-exp-sin-cos (Esponenziale, seno e coseno)
Con le funzioni del Capitolo 16: tutte le derivate di $\exp$ sono $\exp$ e su $(-r, r)$ valgono al massimo $e^r$, quindi vanno bene $M = e^r$ e $K = 1$. Le derivate di $\sin$ e $\cos$ sono $\pm \sin$ e $\pm \cos$, limitate da $M = 1$ con $K = 1$, su ogni intervallo. Quindi per ogni numero reale $x$
$$ e^x = \sum_{n=0}^\infty \frac{x^n}{n!} , \qquad \sin x = \sum_{n=0}^\infty \frac{(-1)^n x^{2n+1}}{(2n + 1)!} , \qquad \cos x = \sum_{n=0}^\infty \frac{(-1)^n x^{2n}}{(2n)!} . $$
Il Capitolo 16 procede nella direzione opposta e definisce le tre funzioni con queste serie.
:::

L'ipotesi non è necessaria: le derivate $n!/(1 - x)^{n+1}$ di $1/(1 - x)$ non ammettono una stima $M K^n$ vicino a 0, eppure la funzione è analitica lì. L'esempio successivo riguarda una funzione liscia la cui serie di Taylor converge ovunque, ma non alla funzione.

::: example ex:ps-flat (Una funzione liscia non analitica)
Sia $g(x) = e^{-1/x^2}$ per $x \ne 0$ e $g(0) = 0$. Nell'ultima sezione del Capitolo 9 si dimostra che $g$ ha derivate di ogni ordine su $\mathbb{R}$ e che $g^{(n)}(0) = 0$ per ogni $n$. Quindi la serie di Taylor di $g$ in 0 è la serie nulla. Converge per ogni $x$, con somma 0, ma $g(x) > 0$ per $x \ne 0$. La serie di Taylor coincide con $g$ solo in 0 e $g$ non è analitica in 0. La @fig:ps-analytic-smooth confronta $g$ con $\exp$.
:::

::: figure fig:ps-analytic-smooth {fig=n1-analytic-vs-smooth width=1}
Analitica e soltanto liscia. (a) $e^x$ e i suoi polinomi di Taylor $T_1$, $T_2$ e $T_4$ in 0, che la approssimano su tutto l'intervallo. (b) $g(x) = e^{-1/x^2}$ e i suoi polinomi di Taylor in 0, che sono tutti il polinomio nullo sull'asse. In 0 il grafico di $g$ è troppo piatto perché un polinomio di Taylor se ne accorga.
:::

::: example ex:ps-taylor-no-derivatives (Una serie di Taylor senza derivate)
Trova la serie di Taylor di $f(x) = 1/(1 + x^2)$ in $a = 0$ e il suo raggio, senza calcolare derivate.

Per la @prop:ser-geometric con $-x^2$ si ha $f(x) = \sum_{n=0}^\infty (-1)^n x^{2n}$ per $|x| < 1$. Questa è una serie di potenze con somma $f$ vicino a 0, quindi per il @cor:ps-uniqueness è la serie di Taylor di $f$ in 0. I coefficienti danno le derivate: $f^{(2n)}(0) = (-1)^n (2n)!$ e $f^{(2n+1)}(0) = 0$. Per $x = 1$ i termini sono $\pm 1$, quindi il raggio è esattamente 1, benché $f$ sia liscia su tutto $\mathbb{R}$. Le note spiegano questo raggio.
:::

::: pitfall pit:ps-taylor-converges
«La serie di Taylor converge» e «la serie di Taylor converge a $f$» sono due enunciati diversi. La serie di $g$ nell'@ex:ps-flat converge ovunque, ma alla funzione sbagliata. Per dimostrare che la somma è $f$, stima il resto $f - T_n$ come nel @thm:taylor-series-converges, oppure trova una serie di potenze per $f$ per un'altra via e usa il @cor:ps-uniqueness.
:::

::: check chk:ps-taylor-series
1. Trova la serie di Taylor di $f(x) = 1/(2 - x)$ in $a = 0$ e il suo raggio.
2. Trova la serie di Taylor di $x^3$ in $a = 1$.
3. Una funzione $f$ è liscia su $\mathbb{R}$ con $|f^{(n)}(x)| \le 2^n$ per ogni $n$ e $x$, e $f^{(n)}(0) = 0$ per ogni $n$. Che cos'è $f$?
:::
