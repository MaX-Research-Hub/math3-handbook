---
title: Esistenza e unicità
source: content/N1-calculus/17-differential-equations/06-ode-picard.md
source_hash: "3337c029"
translator: agent
reviewed_by: ""
---

Le formule delle sezioni precedenti risolvono equazioni speciali. La maggior parte delle equazioni, come $y' = x^2 + y^2$, non ha soluzioni che si scrivano con funzioni elementari. Nascono allora due domande: il problema di Cauchy ammette una soluzione? Ne ammette una sola? La risposta alla seconda non è sempre sì.

::: example ex:ode-non-unique (Molte soluzioni da un punto)
Considera $y' = 3y^{2/3}$, $y(0) = 0$, dove $y^{2/3} = (y^2)^{1/3} \ge 0$. La funzione $y = 0$ è una soluzione, e anche $y = x^3$, poiché $(x^3)' = 3x^2 = 3(x^3)^{2/3}$. Per ogni $c \ge 0$ la funzione
$$ y_c(x) = \begin{cases} 0, & x \le c , \\ (x - c)^3, & x > c \end{cases} $$
è anch'essa una soluzione: i due pezzi risolvono l'equazione, e in $x = c$ hanno entrambi valore 0 e derivata 0. Quindi il problema ha infinite soluzioni (@fig:ode-non-uniqueness). È come una biglia ferma in cima a questa curva, che può iniziare a rotolare in qualsiasi momento.
:::

::: figure fig:ode-non-uniqueness {fig=n1-non-uniqueness width=0.8}
Soluzioni di $y' = 3y^{2/3}$ con $y(0) = 0$: la funzione nulla e le funzioni $y_c$ per $c = 0, \tfrac12, 1, \tfrac32$, che restano a 0 fino a $c$ e poi seguono $(x - c)^3$. Per $x < 0$ è disegnata anche la curva $x^3$. Per ogni punto $(p, 0)$ con $p > 0$ passano infinite soluzioni: la funzione nulla, che resta sull'asse, e ciascuna $y_c$ con $c \ge p$, che lascia l'asse in $c$.
:::

Il secondo membro $3y^{2/3}$ è continuo, ma vicino a $y = 0$ cresce troppo rapidamente come funzione di $y$: $3y^{2/3}/y = 3y^{-1/3} \to \infty$ per $y \to 0^+$. La condizione che segue esclude questo caso.

::: definition def:lipschitz (Condizione di Lipschitz)
Sia $D \subseteq \mathbb{R}^2$. Una funzione $f : D \to \mathbb{R}$ soddisfa una **condizione di Lipschitz** in $y$ su $D$ con costante $L \ge 0$ se
$$ |f(x, y) - f(x, z)| \le L\, |y - z| \quad\text{per ogni } (x, y), (x, z) \in D . $$
:::

Se per ogni $x$ fissato la funzione $y \mapsto f(x, y)$ è derivabile con derivata di modulo al massimo $L$, la condizione vale per la @prop:mvt-lipschitz. Quindi $f(x, y) = y - x$ la soddisfa con $L = 1$ su $\mathbb{R}^2$, e $f(x, y) = y^2$ con $L = 2b$ sulla striscia $|y| \le b$, poiché $|y^2 - z^2| = |y + z|\,|y - z|$. La funzione $3y^{2/3}$ non la soddisfa su nessun rettangolo che contenga un punto con $y = 0$.

Chiamiamo $f : D \to \mathbb{R}$ continua se $f(x_n, y_n) \to f(x, y)$ ogni volta che $(x, y) \in D$, tutti gli $(x_n, y_n) \in D$, $x_n \to x$ e $y_n \to y$. Allora, per una funzione continua $y$ su un intervallo, con il grafico contenuto in $D$, la funzione $t \mapsto f(t, y(t))$ è continua, per il @thm:sequential-criterion.

## L'equazione integrale

Il primo passo della dimostrazione trasforma l'equazione differenziale in un'equazione con un integrale, più facile da trattare con i limiti.

::: lemma lem:ode-integral-equation (La forma integrale)
Sia $f : D \to \mathbb{R}$ continua, sia $I$ un intervallo con $x_0 \in I$ e sia $y : I \to \mathbb{R}$ continua con $(x, y(x)) \in D$ per $x \in I$. Allora $y$ risolve il problema di Cauchy @eq:ode-ivp su $I$ se e solo se
$$ y(x) = y_0 + \int_{x_0}^x f(t, y(t))\,dt \quad\text{per ogni } x \in I . $$ {#eq:ode-integral-equation}
:::

::: proof
L'integranda $t \mapsto f(t, y(t))$ è continua. Se $y$ è una soluzione, allora $y'$ è questa funzione continua e il @thm:ftc-second dà $y(x) - y(x_0) = \int_{x_0}^x y'$, cioè l'@eq:ode-integral-equation. Se vale l'@eq:ode-integral-equation, allora $y(x_0) = y_0$ e per il @thm:ftc-first $y$ è derivabile con $y'(x) = f(x, y(x))$.
:::

::: lean lem:ode-integral-equation
:::

## Iterazione di Picard

L'@eq:ode-integral-equation dice che $y$ è un punto fisso dell'applicazione che manda una funzione $u$ in $y_0 + \int_{x_0}^x f(t, u(t))\,dt$. Il Capitolo 6 ha trovato punti fissi di un'applicazione continua di un intervallo in sé (@prop:fixed-point-interval). Qui cerchiamo un punto fisso tra le funzioni e proviamo il metodo più semplice: applichiamola più e più volte. Partiamo dalla funzione costante $y_0$ e poniamo
$$ \varphi_0(x) = y_0, \qquad \varphi_{n+1}(x) = y_0 + \int_{x_0}^x f\big(t, \varphi_n(t)\big)\,dt . $$ {#eq:ode-picard}
Questa è l'**iterazione di Picard**, e le funzioni $\varphi_n$ sono le iterate di Picard.

::: example ex:ode-picard-exp (Iterazione di Picard per y' = y)
Per $y' = y$, $y(0) = 1$, otteniamo $\varphi_0 = 1$, $\varphi_1(x) = 1 + \int_0^x 1\,dt = 1 + x$, $\varphi_2(x) = 1 + \int_0^x (1 + t)\,dt = 1 + x + x^2/2$ e per induzione
$$ \varphi_n(x) = 1 + x + \frac{x^2}{2!} + \cdots + \frac{x^n}{n!} . $$
Le iterate sono le somme parziali della serie di $\exp$ e convergono a $e^x$, uniformemente su ogni intervallo limitato (@fig:ode-picard-iterates).
:::

::: figure fig:ode-picard-iterates {fig=n1-picard-iterates width=0.8}
Le iterate di Picard $\varphi_0, \dots, \varphi_4$ per $y' = y$, $y(0) = 1$ su $[-2, 2]$, e la soluzione $e^x$ (a colori). Ogni iterata aggiunge un termine della serie. Su $[-1, 1]$ l'errore di $\varphi_4$ è al massimo $e/5! = 0.023$.
:::

::: theorem thm:picard-lindelof (Picard e Lindelöf)
Siano $a, b > 0$ e $R = [x_0 - a, x_0 + a] \times [y_0 - b, y_0 + b]$. Sia $f : R \to \mathbb{R}$ continua, con $|f| \le M$ su $R$ per un numero $M > 0$, e supponi che $f$ soddisfi una condizione di Lipschitz in $y$ su $R$ con costante $L$. Sia $h = \min(a, b/M)$ e $J = [x_0 - h, x_0 + h]$. Allora il problema $y' = f(x, y)$, $y(x_0) = y_0$ ammette esattamente una soluzione su $J$, e le iterate di Picard convergono a questa soluzione uniformemente su $J$.
:::

::: proof
*Passo 1: le iterate restano in $R$.* Mostriamo per induzione che ogni $\varphi_n$ è continua su $J$ con $|\varphi_n(x) - y_0| \le b$. Per $\varphi_0$ è chiaro. Se vale per $\varphi_n$, allora $t \mapsto f(t, \varphi_n(t))$ è continua su $J$ con modulo al massimo $M$. Quindi $\varphi_{n+1}$ è definita e continua per il @thm:ftc-first, e $|\varphi_{n+1}(x) - y_0| \le M|x - x_0| \le Mh \le b$.

*Passo 2: le differenze decrescono rapidamente.* Mostriamo per induzione che per $x \in J$
$$ |\varphi_{n+1}(x) - \varphi_n(x)| \le \frac{M L^n |x - x_0|^{n+1}}{(n + 1)!} . $$ {#eq:ode-picard-step}
Per $n = 0$ è la stima del Passo 1. Supponila per $n$ e sia $x \ge x_0$; il caso $x < x_0$ è analogo. Per la condizione di Lipschitz,
$$ |\varphi_{n+2}(x) - \varphi_{n+1}(x)| \le \int_{x_0}^x \big| f(t, \varphi_{n+1}(t)) - f(t, \varphi_n(t)) \big|\,dt \le L \int_{x_0}^x \frac{M L^n (t - x_0)^{n+1}}{(n + 1)!}\,dt , $$
e l'ultimo integrale vale $M L^{n+1} (x - x_0)^{n+2}/(n + 2)!$.

*Passo 3: le iterate convergono.* Scrivi $\varphi_n = y_0 + \sum_{k=0}^{n-1} (\varphi_{k+1} - \varphi_k)$. Per l'@eq:ode-picard-step il $k$-esimo termine ha modulo al massimo $M_k = M L^k h^{k+1}/(k + 1)!$ su $J$, e $\sum M_k$ converge, per confronto con la serie di $\exp(Lh)$. Per il @thm:weierstrass-m-test, $\varphi_n$ converge uniformemente su $J$ a una funzione $y$, che è continua per il @thm:uniform-limit-continuous e soddisfa $|y - y_0| \le b$.

*Passo 4: il limite risolve l'equazione.* Per $t \in J$ si ha $|f(t, \varphi_n(t)) - f(t, y(t))| \le L |\varphi_n(t) - y(t)|$, quindi $f(t, \varphi_n(t)) \to f(t, y(t))$ uniformemente su $J$. Per il @thm:uniform-limit-integral gli integrali nell'@eq:ode-picard convergono e, nel limite $n \to \infty$, si ottiene l'@eq:ode-integral-equation. Per il @lem:ode-integral-equation, $y$ è una soluzione su $J$.

*Passo 5: non esiste un'altra soluzione.* Sia $z$ una soluzione su $J$; per la @def:ode-first-order il suo grafico sta in $R$. Sia $u = |y - z|$. Dall'@eq:ode-integral-equation per $y$ e $z$ e dalla condizione di Lipschitz segue $u(x) \le L \int_{x_0}^x u(t)\,dt$ per $x \ge x_0$ in $J$. La disuguaglianza di Grönwall che segue, con $C = 0$, dà $u = 0$ in questi punti. Il caso $x < x_0$ si tratta nello stesso modo con il cambio di variabile $x \mapsto 2x_0 - x$.
:::

::: theorem thm:gronwall (Disuguaglianza di Grönwall)
Sia $u$ continua e $u \ge 0$ su $[x_0, x_1]$, e siano $C, L \ge 0$ con
$$ u(x) \le C + L \int_{x_0}^x u(t)\,dt \quad\text{per ogni } x \in [x_0, x_1] . $$
Allora $u(x) \le Ce^{L(x - x_0)}$ per ogni $x \in [x_0, x_1]$.
:::

::: proof
Sia $U(x) = C + L \int_{x_0}^x u(t)\,dt$. Per il @thm:ftc-first, $U' = Lu \le LU$. Quindi
$$ \big( e^{-L(x - x_0)} U(x) \big)' = e^{-L(x - x_0)} \big( U'(x) - L U(x) \big) \le 0 , $$
e la funzione $e^{-L(x - x_0)} U(x)$ è decrescente per la @prop:derivative-sign-monotone. In $x_0$ vale $C$. Quindi $u(x) \le U(x) \le Ce^{L(x - x_0)}$.
:::

Con $C > 0$ lo stesso ragionamento mostra che le soluzioni dipendono continuamente dal dato iniziale: due soluzioni con $y(x_0) = y_0$ e $z(x_0) = z_0$ soddisfano $|y(x) - z(x)| \le |y_0 - z_0|\, e^{L|x - x_0|}$ (@exr:ode-continuous-dependence). Il fattore $e^{L|x - x_0|}$ è la crescita che mostrava la @fig:ode-direction-field.

L'intervallo $J$ del teorema può essere molto più corto dell'intervallo su cui la soluzione esiste. Per $y' = y^2$, $y(0) = 1$, il rettangolo con $a = b = 1$ dà $M = 4$, $L = 4$ e $h = \tfrac14$, mentre la soluzione $1/(1 - x)$ dell'@ex:ode-separable-blowup esiste su $(-\infty, 1)$. Il teorema si può applicare di nuovo agli estremi di $J$ per estendere la soluzione passo dopo passo; lo fa un volume successivo sulle equazioni differenziali. Per le equazioni lineari il @thm:linear-first-order dà già la soluzione su tutto l'intervallo. Senza la condizione di Lipschitz, un secondo membro continuo garantisce comunque almeno una soluzione vicino a $x_0$. È il teorema di Peano (@exr:ode-peano), e l'@ex:ode-non-unique mostra che l'unicità può allora fallire.

::: check chk:ode-picard
1. Calcola le iterate di Picard $\varphi_1, \varphi_2, \varphi_3$ per $y' = 2xy$, $y(0) = 1$. A quale funzione si avvicinano?
2. $f(x, y) = |y|$ soddisfa una condizione di Lipschitz in $y$ su $\mathbb{R}^2$? E $\sqrt{|y|}$?
3. Per $y' = 1 + y^2$, $y(0) = 0$ e $a = b = 1$, trova $M$, $L$ e $h$. Confronta $h$ con l'@ex:ode-tan.
:::
