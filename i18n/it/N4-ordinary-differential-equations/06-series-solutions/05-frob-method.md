---
title: Il metodo di Frobenius
source: content/N4-ordinary-differential-equations/06-series-solutions/05-frob-method.md
source_hash: "cf35a00f"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che le serie convergono e sono quindi soluzioni, e determina la forma della seconda soluzione nei casi in cui la ricorrenza fallisce.

## Convergenza

Una soluzione della forma @eq:frob-ansatz, con coefficienti dati dall'@eq:frob-frobenius-recurrence e un esponente $r$ che è radice dell'equazione indiciale, è una **serie di Frobenius**. Il metodo di Frobenius consiste nel calcolare queste soluzioni. Le soluzioni sono definite a destra del punto singolare. A sinistra lo stesso metodo funziona con $|t|^r$ al posto di $t^r$, poiché $s = -t$ trasforma l'@eq:frob-regular in un'equazione della stessa forma.

::: theorem thm:frob-frobenius (Teorema di Frobenius)
Sia $0$ un punto singolare regolare dell'@eq:frob-regular, dove le serie di $p$ e $q$ convergono per $|t| < R$. Siano $r_1 \ge r_2$ le radici reali dell'equazione indiciale.

1. Con $a_0 = 1$ e i coefficienti dell'@eq:frob-frobenius-recurrence per $r = r_1$, la serie $h_1(t) = \sum_k a_k t^k$ converge per $|t| < R$, e $y_1 = t^{r_1} h_1(t)$ risolve l'@eq:frob-regular su $(0, R)$.
2. Se $r_1 - r_2$ non è un intero, lo stesso vale per $r_2$, e le due soluzioni $y_1 = t^{r_1} h_1(t)$ e $y_2 = t^{r_2} h_2(t)$ formano un sistema fondamentale su $(0, R)$.
:::

::: proof
Poiché $F(r) = (r - r_1)(r - r_2)$, si ha $F(r_1 + k) = k (k + d)$ e $F(r_2 + k) = k (k - d)$ con $d = r_1 - r_2 \ge 0$. Il primo è almeno $k^2$ per $k \ge 1$. Se $d$ non è intero, il secondo non si annulla per $k \ge 1$, e poiché $(k - d)/k \to 1$ esiste un $\delta \in (0, 1]$ tale che $|k - d| \ge \delta k$ per ogni $k \ge 1$. Quindi per $r = r_1$, e per $r = r_2$ nel secondo caso, l'@eq:frob-frobenius-recurrence determina tutti gli $a_k$, e $|F(r + k)| \ge \delta k^2$ con $\delta = 1$ per $r_1$.

Fissiamo $\rho$ con $0 < \rho < R$. Come nella dimostrazione del @thm:frob-analytic esiste un $M$ tale che $|p_m| \le M \rho^{-m}$ e $|q_m| \le M \rho^{-m}$ per ogni $m$. Per $j < k$,
$$ \big| (r + j) p_{k-j} + q_{k-j} \big| \le M (|r| + j + 1) \rho^{-(k-j)} \le M (|r| + 1) \, k \, \rho^{-(k-j)} . $$
Con $K = M(|r| + 1)/\delta$, la ricorrenza dà
$$ |a_k| \le \frac{K}{k} \sum_{j=0}^{k-1} \rho^{-(k-j)} |a_j| , \qquad k \ge 1 . $$
Sia $c_0 = 1$ e definiamo $c_k$ tramite questa relazione con uguaglianza. Per induzione $|a_k| \le c_k$. La funzione $C(t) = (1 - t/\rho)^{-K}$ soddisfa
$$ t \, C'(t) = K \frac{t/\rho}{1 - t/\rho} \, C(t) = K \Big( \sum_{m \ge 1} \rho^{-m} t^m \Big) C(t) , $$
e confrontando i coefficienti di $t^k$ si vede che i suoi coefficienti di Taylor soddisfano la stessa relazione dei $c_k$, con lo stesso $c_0$. Quindi $\sum_k c_k t^k$ è la serie binomiale di $(1 - t/\rho)^{-K}$, che converge per $|t| < \rho$, e anche $\sum_k a_k t^k$ converge per $|t| < \rho$. Poiché $\rho < R$ era arbitrario, la serie converge per $|t| < R$.

All'interno del raggio di convergenza il calcolo che ha portato all'@eq:frob-frobenius-recurrence è valido: $t^r h(t)$ può essere derivata termine a termine, e i prodotti con $p$ e $q$ sono prodotti di Cauchy. Quindi il coefficiente di ogni potenza $t^{r+k}$ in $t^2 y'' + t p y' + q y$ è il primo membro dell'@eq:frob-frobenius-recurrence, che è $0$. Nel secondo caso $y_1 / y_2 = t^{d} h_1(t) / h_2(t)$, dove $h_1(0) = h_2(0) = 1$. Vicino a $0$ questo rapporto si comporta come $t^d$ con $d > 0$, quindi non è costante, e le due soluzioni sono linearmente indipendenti.
:::

Se $p$ e $q$ sono polinomi, le serie di Frobenius convergono per ogni $t$. Per radici complesse $\alpha \pm i \beta$ la stessa dimostrazione si applica con coefficienti complessi, e le parti reale e immaginaria di $t^{\alpha + i\beta} h(t)$ formano un sistema fondamentale.

## Il caso logaritmico

Se $r_1 - r_2 = N$ è un intero, la prima parte del teorema fornisce comunque $y_1$. La riduzione d'ordine dà la seconda soluzione e la sua forma.

::: proposition prop:frob-log-case (La seconda soluzione quando le radici differiscono di un intero)
Nel @thm:frob-frobenius sia $r_1 - r_2 = N$ con un intero $N \ge 0$. Esiste una seconda soluzione $y_2$, indipendente da $y_1$, della seguente forma.

1. Se $N = 0$, allora $y_2(t) = y_1(t) \ln t + t^{r_1} \sum_{k \ge 1} b_k t^k$.
2. Se $N \ge 1$, allora $y_2(t) = c \, y_1(t) \ln t + t^{r_2} \sum_{k \ge 0} b_k t^k$ con $b_0 = 1$ e una costante $c$, che può essere $0$.

Le serie convergono per $|t| < R$.
:::

::: proof
Mostriamo la forma per $t > 0$ piccolo. Scriviamo $y_1 = t^{r_1} h_1(t)$ con $h_1(0) = 1$, e scegliamo $\rho > 0$ tale che $h_1$ non abbia zeri su $[0, \rho)$. Dividendo per $t^2$, l'@eq:frob-regular diventa $y'' + \frac{p(t)}{t} y' + \frac{q(t)}{t^2} y = 0$. La funzione $w$ della @prop:lvar-reduction è, a meno di un fattore costante,
$$ w(t) = \exp\Big( -\int \frac{p(s)}{s} \, ds \Big) = t^{-p_0} \, g(t) , \qquad g(t) = \exp\Big( -\int_0^t \frac{p(s) - p_0}{s} \, ds \Big) , $$
dove $(p(s) - p_0)/s$ è una serie di potenze, quindi $g$ è analitica con $g(0) = 1$. La somma delle radici dell'equazione indiciale è $r_1 + r_2 = 1 - p_0$, quindi $-p_0 - 2 r_1 = r_2 - r_1 - 1 = -N - 1$, e
$$ \frac{w}{y_1^2} = t^{-N-1} \, \frac{g(t)}{h_1(t)^2} = t^{-N-1} \sum_{k \ge 0} h_k t^k , \qquad h_0 = 1 , $$
con una serie di potenze che converge per $|t| < \rho$. Integriamo termine a termine. Il termine $k = N$ dà $h_N \ln t$, e gli altri danno $h_k t^{k-N}/(k - N)$. Per la @prop:lvar-reduction,
$$ y_2 = y_1 \int \frac{w}{y_1^2} = h_N \, y_1 \ln t + t^{r_1} h_1(t) \sum_{k \ne N} \frac{h_k}{k - N} \, t^{k - N} $$
è una seconda soluzione, indipendente da $y_1$. Poiché $t^{r_1 - N} = t^{r_2}$, l'ultimo termine è $t^{r_2}$ per una serie di potenze. Per $N = 0$ il fattore di $\ln t$ è $h_0 = 1$ e la serie inizia a $k = 1$, che è la prima forma. Per $N \ge 1$ la serie inizia con $h_0/(0 - N) = -1/N$, e $-N y_2$ ha la seconda forma con $c = -N h_N$.

Questo dimostra la forma su $(0, \rho)$. Per arrivare a $R$, sostituiamo la forma nell'equazione: dà una ricorrenza per i $b_k$ con gli stessi fattori $F(r_2 + k)$ di prima, e la maggiorante della dimostrazione del @thm:frob-frobenius si applica. Omettiamo i dettagli.
:::

In pratica non si usa l'integrale. Si sostituisce la forma della @prop:frob-log-case nell'equazione e si determinano $c$ e i $b_k$. Per $N \ge 1$ la ricorrenza da $r_2$ procede come nell'@eq:frob-frobenius-recurrence fino a $k = N - 1$. Per $k = N$ il fattore $F(r_2 + N)$ è $0$. Se in questo passo anche il resto dell'equazione è $0$, allora $b_N$ è libero, $c = 0$, e non c'è logaritmo. Altrimenti $c \ne 0$ è determinato da questo passo.

::: example ex:frob-log-needed (Un logaritmo per $N = 1$)
L'equazione $t^2 y'' - t y = 0$ ha $p = 0$ e $q = -t$, quindi $F(r) = r(r - 1)$, con radici $r_1 = 1$ e $r_2 = 0$. Per $r_1$ la ricorrenza @eq:frob-frobenius-recurrence è $(k + 1) k \, a_k = a_{k-1}$, quindi
$$ y_1(t) = \sum_{k \ge 0} \frac{t^{k+1}}{k! \, (k + 1)!} = t + \frac{t^2}{2} + \frac{t^3}{12} + \cdots . $$
Per $r_2 = 0$ la ricorrenza è $k(k - 1) b_k = b_{k-1}$, e per $k = 1$ dice $0 = b_0 = 1$. Quindi non esiste una soluzione senza logaritmo. Con $y_2 = c \, y_1 \ln t + \sum_k b_k t^k$, la regola del prodotto dà
$$ t^2 (y_1 \ln t)'' - t (y_1 \ln t) = \ln t \, (t^2 y_1'' - t y_1) + 2t y_1' - y_1 = 2t y_1' - y_1 = t + \cdots , $$
e il coefficiente di $t$ nell'equazione per $y_2$ è $c - b_0 = 0$. Quindi $c = 1$.
:::

## La derivata di Frobenius rispetto all'esponente

Per una radice doppia c'è un secondo modo di arrivare al logaritmo, che è quello di [@frobenius1873]. Trattiamo $r$ come una variabile. Risolviamo l'@eq:frob-frobenius-recurrence per $k \ge 1$ con $a_0 = 1$; i $a_k(r)$ sono funzioni razionali di $r$, definite in un intorno di $r_1$. Per $Y(t, r) = t^r \sum_k a_k(r) t^k$ tutti i coefficienti si annullano tranne il primo, quindi
$$ t^2 Y_{tt} + t p Y_t + q Y = F(r) \, t^r . $$
In una radice doppia, $F(r) = (r - r_1)^2$. Deriviamo rispetto a $r$: il secondo membro diventa $2(r - r_1) t^r + (r - r_1)^2 t^r \ln t$, che si annulla per $r = r_1$. Le derivate rispetto a $t$ e rispetto a $r$ commutano, quindi
$$ \frac{\partial Y}{\partial r}(t, r_1) = y_1(t) \ln t + t^{r_1} \sum_{k \ge 1} a_k'(r_1) \, t^k $$
è una soluzione. Questo dà direttamente i $b_k = a_k'(r_1)$ della @prop:frob-log-case. L'@exr:frob-frobenius-paper segue più a lungo l'articolo.

::: check chk:frob-method
1. Trova i primi tre termini di entrambe le serie di Frobenius di $2 t^2 y'' + t y' - (1 + t) y = 0$ in $0$.
2. Quale caso della @prop:frob-log-case si applica a $t^2 y'' + t y' - (1 + t^2) y = 0$, e qual è $N$?
3. Perché la dimostrazione del @thm:frob-frobenius fallisce per $r_2$ quando $r_1 - r_2$ è un intero positivo?
:::
