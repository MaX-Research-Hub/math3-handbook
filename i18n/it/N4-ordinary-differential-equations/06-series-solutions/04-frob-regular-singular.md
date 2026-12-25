---
title: Punti singolari regolari
source: content/N4-ordinary-differential-equations/06-series-solutions/04-frob-regular-singular.md
source_hash: "92c46e8d"
translator: agent
reviewed_by: ""
---

In un punto singolare le soluzioni non sono per forza analitiche. L'equazione di Eulero-Cauchy $t^2 y'' + a t y' + b y = 0$ della @prop:lvar-euler-cauchy mostra che cosa può accadere in $t = 0$: soluzioni $t^r$ con una potenza reale o complessa $r$, e soluzioni $t^r \ln t$. Questa sezione individua i punti singolari in cui l'equazione è vicina a un'equazione di Eulero-Cauchy, e determina le potenze possibili.

## Punti singolari regolari e irregolari

Moltiplichiamo l'@eq:frob-second-order per $t^2$. Se $t p(t)$ e $t^2 q(t)$ sono analitiche in $0$, possiamo scrivere l'equazione come
$$ t^2 y'' + t \, \tilde p(t) \, y' + \tilde q(t) \, y = 0 , \qquad \tilde p(t) = \sum_m \tilde p_m t^m , \quad \tilde q(t) = \sum_m \tilde q_m t^m , $$ {#eq:frob-regular-form}
con $\tilde p = t p$ e $\tilde q = t^2 q$ analitiche. Se $\tilde p$ e $\tilde q$ sono costanti si ottiene l'equazione di Eulero-Cauchy, e in generale gli altri termini sono più piccoli per un fattore $t$ vicino a $0$.

::: definition def:frob-regular-singular (Punti singolari regolari e irregolari)
Un punto singolare $t_0$ di $y'' + p(t) y' + q(t) y = 0$ è un **punto singolare regolare** se $(t - t_0) p(t)$ e $(t - t_0)^2 q(t)$ sono analitiche in $t_0$. Un punto singolare che non è regolare è un **punto singolare irregolare**.
:::

::: lean def:frob-regular-singular
:::

Per un punto singolare regolare in $t_0 \ne 0$ spostiamo la variabile in $s = t - t_0$ e usiamo l'@eq:frob-regular-form in $s$. In ciò che segue il punto è $0$, e omettiamo le tilde: d'ora in poi $p$ e $q$ denotano i coefficienti analitici dell'@eq:frob-regular-form,
$$ t^2 y'' + t \, p(t) \, y' + q(t) \, y = 0 . $$ {#eq:frob-regular}

::: example ex:frob-singular-kinds (Tre punti singolari)
1. L'equazione $t^2 y'' + t y' + (t^2 - \nu^2) y = 0$ ha la forma @eq:frob-regular con $p = 1$ e $q = t^2 - \nu^2$. Quindi $0$ è un punto singolare regolare.
2. L'equazione di Legendre @eq:frob-legendre in $t_0 = 1$: dividendo per $1 - t^2$, i suoi coefficienti sono $-2t/(1 - t^2)$ e $\lambda/(1 - t^2)$. Allora $(t - 1) \cdot \frac{-2t}{1 - t^2} = \frac{2t}{1 + t}$ e $(t - 1)^2 \cdot \frac{\lambda}{1 - t^2} = -\frac{\lambda (t - 1)}{1 + t}$ sono analitiche in $1$, e $1$ è un punto singolare regolare. Per simmetria lo è anche $-1$.
3. L'equazione $t^2 y'' + (3t - 1) y' + y = 0$ ha $t p(t) = (3t - 1)/t$, che non è analitica in $0$. Il punto $0$ è un punto singolare irregolare.
:::

In un punto singolare irregolare una serie può fallire completamente. Per la terza equazione proviamo $y = \sum_k a_k t^k$. Il coefficiente di $t^k$ è $k(k - 1) a_k + 3k a_k - (k + 1) a_{k+1} + a_k$, quindi $(k + 1) a_{k+1} = (k + 1)^2 a_k$ e $a_k = k! \, a_0$. La serie $\sum_k k! \, t^k$ soddisfa l'equazione termine a termine, ma converge solo in $t = 0$.

## L'equazione indiciale

Per l'@eq:frob-regular proviamo una potenza per una serie,
$$ y = t^r \sum_{k \ge 0} a_k t^k , \qquad a_0 \ne 0 , \quad t > 0 . $$ {#eq:frob-ansatz}
Il termine $a_k t^{r+k}$ contribuisce con $(r + k)(r + k - 1) a_k t^{r+k}$ a $t^2 y''$ e con $(r + k) a_k t^{r+k}$ a $t y'$. Moltiplichiamo per le serie di $p$ e $q$ e raccogliamo il coefficiente di $t^{r+k}$. Con
$$ F(r) = r(r - 1) + p_0 r + q_0 $$ {#eq:frob-indicial}
il risultato è
$$ F(r + k) \, a_k + \sum_{j=0}^{k-1} \big( (r + j) \, p_{k-j} + q_{k-j} \big) a_j = 0 , \qquad k \ge 0 . $$ {#eq:frob-frobenius-recurrence}
Per $k = 0$ la somma è vuota, e poiché $a_0 \ne 0$ dobbiamo avere $F(r) = 0$.

::: definition def:frob-indicial (Equazione indiciale)
L'equazione di secondo grado $F(r) = r(r - 1) + p_0 r + q_0 = 0$ con $p_0 = p(0)$ e $q_0 = q(0)$ è l'**equazione indiciale** dell'@eq:frob-regular in $0$. Le sue radici sono gli esponenti in $0$.
:::

::: lean def:frob-indicial
:::

L'equazione indiciale dell'@eq:frob-regular è l'equazione @eq:lvar-indicial dell'equazione di Eulero-Cauchy $t^2 y'' + p_0 t y' + q_0 y = 0$, in cui i coefficienti sono fissati ai loro valori in $0$. La somma delle radici è $1 - p_0$ e il loro prodotto è $q_0$.

Per una radice $r$ la relazione @eq:frob-frobenius-recurrence determina $a_k$ a partire da $a_0, \dots, a_{k-1}$ purché $F(r + k) \ne 0$. Fallisce se $r + k$ è l'altra radice per un certo $k \ge 1$, cioè se le due radici differiscono di un intero positivo. Questo porta a tre casi per le radici $r_1$ e $r_2$, con $r_1 \ge r_2$ quando sono reali:

1. $r_1 - r_2$ non è un intero. Entrambe le radici danno una serie.
2. $r_1 = r_2$. C'è una sola radice, e la seconda soluzione deve avere un'altra forma.
3. $r_1 - r_2 = N$ è un intero positivo. La radice $r_1$ dà una serie. Per $r_2$ il passo $k = N$ ha $F(r_2 + N) = 0$, e la ricorrenza si può risolvere rispetto ad $a_N$ solo se la somma che contiene si annulla.

La @fig:frob-indicial mostra i tre casi per l'equazione dell'@ex:frob-singular-kinds, dove $F(r) = r^2 - \nu^2$.

::: figure fig:frob-indicial {fig=n4-frob-indicial width=1.0}
Il polinomio indiciale $F(r) = r^2 - \nu^2$ di $t^2 y'' + t y' + (t^2 - \nu^2) y = 0$, con le radici cerchiate; i pallini segnano i valori $r_2 + k$, $k = 0, 1, 2, 3$, nei quali la ricorrenza a partire dalla radice inferiore $r_2 = -\nu$ divide per $F$. A sinistra, $\nu = \frac13$: nessun punto $r_2 + k$ con $k \ge 1$ coincide con una radice. Al centro, $\nu = 0$: le due radici coincidono. A destra, $\nu = 1$: il punto $r_2 + 2$ è la radice superiore, dove $F = 0$.
:::

## Esponenti complessi

Le radici di $F$ possono essere complesse, come per l'equazione di Eulero-Cauchy $t^2 y'' + t y' + y = 0$ con $F(r) = r^2 + 1$. Per $t > 0$ definiamo $t^r = e^{r \ln t}$, e il calcolo dell'@eq:frob-frobenius-recurrence vale con $r$ complesso e $a_k$ complessi. Se i coefficienti sono reali, il coniugato di una soluzione è una soluzione, quindi la parte reale e la parte immaginaria di $t^r \sum a_k t^k$ sono soluzioni reali. Le due radici complesse $\alpha \pm i\beta$ differiscono di $2i\beta$, che non è un intero, quindi siamo nel primo caso. Nel resto del capitolo le radici sono reali.

::: check chk:frob-regular-singular
1. Classifica i punti singolari di $t^3 y'' + y = 0$ e di $t^2 (1 - t) y'' + t y' - y = 0$.
2. Trova l'equazione indiciale e gli esponenti di $t^2 y'' + 3 t y' + (1 + t) y = 0$ in $0$.
3. Dimostra che gli esponenti di un'equazione in un punto ordinario, scritta nella forma @eq:frob-regular, sono $0$ e $1$.
:::
