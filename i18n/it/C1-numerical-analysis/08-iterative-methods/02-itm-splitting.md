---
title: Splitting e convergenza
source: content/C1-numerical-analysis/08-iterative-methods/02-itm-splitting.md
source_hash: "76a6bda2"
translator: agent
reviewed_by: ""
---

Supponi di avere una stima $x$ della soluzione di $Ax = b$, e una matrice $M$ vicina ad $A$ ma facile da invertire, come la diagonale di $A$. Il residuo $r = b - Ax$ misura quanto $x$ è lontano dal soddisfare il sistema. L'errore $e = x^{*} - x$ soddisfa $Ae = r$. Risolviamo invece $M d = r$ e prendiamo $x + d$ come nuova stima. Se $M = A$, si ottiene la risposta in un solo passo. Se $M$ è solo vicina ad $A$, si ripete.

## Splitting

::: definition def:itm-splitting (Splitting)
Uno **splitting** di una matrice quadrata $A$ (scissione) è un modo di scrivere $A = M - N$ con $M$ invertibile. L'iterazione dello splitting è
$$ M x_{k + 1} = N x_k + b , \qquad \text{cioè} \qquad x_{k + 1} = x_k + M^{-1}(b - A x_k) , $$ {#eq:itm-splitting}
e $G = M^{-1} N = I - M^{-1} A$ è la sua [matrice di iterazione]{.idx}.
:::

::: lean def:itm-splitting
:::

Le due forme nell'@eq:itm-splitting coincidono perché $N = M - A$. Se $Ax^{*} = b$, allora $M x^{*} = N x^{*} + b$, quindi la soluzione è un punto fisso. Sottraendo le due equazioni si ottiene l'errore $e_k = x^{*} - x_k$:
$$ e_{k + 1} = G e_k , \qquad e_k = G^{k} e_0 . $$ {#eq:itm-error}
Ogni passo moltiplica l'errore per la stessa matrice. Ci sono due richieste opposte. Un sistema con matrice $M$ deve essere economico da risolvere, quindi $M$ dovrebbe essere diagonale o triangolare. Inoltre $G = I - M^{-1}A$ deve essere piccola, quindi $M$ dovrebbe essere vicina ad $A$.

Esempio: la scelta più semplice è $M = \tau^{-1} I$ per un numero $\tau > 0$. Allora l'@eq:itm-splitting è l'[iterazione di Richardson]{.idx}, $x_{k + 1} = x_k + \tau (b - A x_k)$, che Richardson usò nel 1910 per gli sforzi in una diga [@richardson1911]. La sua matrice di iterazione è $G = I - \tau A$.

Un caso contrario: $A = M - N$ con $M = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ non è uno splitting, qualunque sia $N$, perché questa $M$ è singolare e l'@eq:itm-splitting non definisce $x_{k + 1}$.

## Quando l'iterazione converge

::: theorem thm:itm-splitting-converges (Convergenza di uno splitting) {lean="none: Mathlib has Gelfand's formula in a Banach algebra, but not its form for the eigenvalues of a matrix and the bound with rho plus epsilon"}
Sia $A = M - N$ uno splitting di una matrice invertibile e $G = M^{-1} N$. L'iterazione @eq:itm-splitting converge a $x^{*} = A^{-1} b$ per ogni $b$ e ogni punto di partenza $x_0$ se e solo se $\rho(G) < 1$. In tal caso, per ogni $\varepsilon > 0$ esiste una costante $C$ tale che
$$ \lVert e_k \rVert \le C (\rho(G) + \varepsilon)^{k} \lVert e_0 \rVert \qquad \text{per ogni } k . $$
:::

::: proof
Supponi $\rho(G) < 1$ e sia $\varepsilon > 0$ con $\rho(G) + \varepsilon < 1$. Per la formula di Gelfand (@thm:man-gelfand), $\lVert G^{k} \rVert^{1/k} \to \rho(G)$, quindi $\lVert G^{k} \rVert \le (\rho(G) + \varepsilon)^{k}$ per ogni $k$ maggiore di un certo $k_0$. Sia $C$ il massimo tra 1 e i numeri $\lVert G^{k} \rVert / (\rho(G) + \varepsilon)^{k}$ per $k \le k_0$. Allora l'@eq:itm-error dà la stima e $e_k \to 0$.

Viceversa, supponi $\rho(G) \ge 1$. Sia $\lambda$ un autovalore con $\lvert \lambda \rvert \ge 1$ e $v = a + \mathrm{i} c$ un autovettore, con $a, c$ reali. Allora $G^{k} v = \lambda^{k} v$ non tende a 0. Poiché $G^{k} v = G^{k} a + \mathrm{i}\, G^{k} c$ e $G$ è reale, $G^{k} a$ oppure $G^{k} c$ non tende a 0. Prendi $x_0 = x^{*} - a$ oppure $x_0 = x^{*} - c$ per ottenere un punto di partenza reale per cui $e_k$ non tende a 0.
:::

Il numero $\rho(G)$ è il [tasso asintotico]{.idx} dell'iterazione: nel lungo periodo ogni passo moltiplica l'errore per circa $\rho(G)$. Ogni passo fa guadagnare circa $-\log_{10} \rho(G)$ cifre decimali, e $d$ cifre richiedono circa
$$ k \approx \frac{d \ln 10}{-\ln \rho(G)} $$ {#eq:itm-steps}
passi. Se $\rho(G) = 1 - \delta$ con $\delta$ piccolo, allora $-\ln \rho(G) \approx \delta$ e il numero di passi è circa $2.3 d / \delta$. Il divario $\delta = 1 - \rho(G)$ è ciò che misuriamo nelle sezioni seguenti.

::: example ex:itm-richardson (Il passo di Richardson ottimale)
Sia $A$ simmetrica definita positiva con autovalori $\lambda_1 \le \dots \le \lambda_n$. Gli autovalori di $G = I - \tau A$ sono $1 - \tau\lambda_i$, quindi
$$ \rho(G) = \max(\lvert 1 - \tau\lambda_1 \rvert, \lvert 1 - \tau\lambda_n \rvert) . $$
Al crescere di $\tau$ da 0, il primo termine cala e il secondo sale. L'iterazione converge per $0 < \tau < 2/\lambda_n$, e $\rho$ è minimo quando $1 - \tau\lambda_1 = \tau\lambda_n - 1$, cioè $\tau = 2/(\lambda_1 + \lambda_n)$. Allora
$$ \rho(G) = \frac{\lambda_n - \lambda_1}{\lambda_n + \lambda_1} = \frac{\kappa - 1}{\kappa + 1} , \qquad \kappa = \frac{\lambda_n}{\lambda_1} . $$
Quindi $1 - \rho \approx 2/\kappa$. Per il problema modello con $m = 64$, dove $\kappa \approx 1{,}712$, dieci cifre richiedono circa $2.3 \cdot 10 \cdot 1{,}712 / 2 \approx 20{,}000$ passi.
:::

Per una semplice iterazione il divario $1 - \rho$ è dell'ordine di $1/\kappa$, e per il problema modello $\kappa \approx 0.4/h^{2}$. Dimezzando $h$ si moltiplicano sia il numero di incognite per 4 sia il numero di passi per 4.

::: pitfall pit:itm-transient
Il raggio spettrale descrive solo il lungo periodo. Una matrice con $\rho(G) < 1$ può far crescere l'errore per molti passi prima che decresca. Per
$$ G = \begin{pmatrix} 0.5 & 10 \\ 0 & 0.5 \end{pmatrix} , \qquad G^{k} = \begin{pmatrix} 0.5^{k} & 20 k \, 0.5^{k} \\ 0 & 0.5^{k} \end{pmatrix} , $$
si ha $\rho(G) = 0.5$, ma $\lVert G \rVert_\infty = 10.5$ e $\lVert G^{k} \rVert_\infty$ resta superiore a 1 per $k \le 7$. Il punto di partenza $e_0 = (0, 1)$ dà $e_1 = (10, 0.5)$, un errore dieci volte più grande. Questo accade quando $G$ è lontana dall'essere normale. Quando $G$ è simmetrica, o simile a una matrice simmetrica con un cambio di base ben condizionato, $\lVert G^{k} \rVert_2$ è vicino a $\rho(G)^{k}$ per ogni $k$.
:::

::: check chk:itm-splitting
1. Quali sono $M$, $N$ e $G$ per l'iterazione di Richardson?
2. Un'iterazione ha $\rho(G) = 0.9$. Quanti passi servono all'incirca per guadagnare sei cifre?
3. Trova una matrice $2 \times 2$ $G$ con $\rho(G) = 0$ e $G \ne 0$. Quanti passi richiede la sua iterazione?
:::
