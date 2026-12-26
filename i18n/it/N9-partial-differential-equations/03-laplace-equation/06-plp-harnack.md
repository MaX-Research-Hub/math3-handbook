---
title: La disuguaglianza di Harnack
source: content/N9-partial-differential-equations/03-laplace-equation/06-plp-harnack.md
source_hash: "27d00710"
translator: agent
reviewed_by: ""
---

## Un passo

Una funzione armonica con valori $u \ge 0$ non può essere grande in un punto e piccola in un punto vicino. Il motivo è che una palla intorno al secondo punto contiene una palla intorno al primo.

::: lemma lem:plp-harnack-step (Un passo) {lean="none: needs the mean value property for harmonic functions on balls of R^n, which Mathlib has only in the plane"}
Sia $u \ge 0$ armonica su $U$. Sia $|x - y| \le r$ e $\bar B(x, 2r) \subseteq U$. Allora $u(y) \le 2^n u(x)$.
:::

::: proof
Si ha $B(y, r) \subseteq B(x, 2r)$, e $\bar B(y, r) \subseteq \bar B(x, 2r) \subseteq U$. Poiché $u \ge 0$,
$$ u(y) = \frac{1}{\omega_n r^n} \int_{B(y, r)} u \, d\xi \le \frac{1}{\omega_n r^n} \int_{B(x, 2r)} u \, d\xi = 2^n \, \frac{1}{\omega_n (2r)^n} \int_{B(x, 2r)} u \, d\xi = 2^n u(x) . $$
:::

## Insiemi compatti

::: theorem thm:plp-harnack (Disuguaglianza di Harnack) {lean="none: Mathlib has no Harnack inequality"}
Sia $U$ aperto e connesso, e sia $K \subset U$ compatto e non vuoto. Esiste una costante $C$, che dipende solo da $n$, $U$ e $K$, tale che
$$ \max_K u \le C \min_K u $$ {#eq:plp-harnack}
per ogni funzione armonica $u$ su $U$ con $u \ge 0$.
:::

::: proof
Il piano prevede tre passi. Racchiudi $K$ in un compatto connesso $L \subset U$. Collega due punti di $L$ con una catena di palle di un raggio fisso, con un numero limitato di passi. Poi usa il @lem:plp-harnack-step in ogni passo.

*Passo 1.* Ricopri $K$ con un numero finito di palle aperte la cui chiusura sta in $U$. Per il @thm:mcon-open-path-connected il centro della prima palla si può collegare a ogni altro centro con una spezzata in $U$. Sia $L$ l'unione delle palle chiuse e di questi cammini. Allora $L$ è compatto, $K \subseteq L \subset U$, e due punti qualsiasi di $L$ si possono collegare con un cammino in $L$. Quindi $L$ è connesso.

*Passo 2.* Scegli $r > 0$ tale che $\bar B(x, 2r) \subseteq U$ per ogni $x \in L$. Questo è possibile perché l'insieme compatto $L$ ha distanza positiva dal complementare di $U$. (Se $U = \mathbb{R}^n$, prendi $r = 1$.) Ricopri $L$ con un numero finito di palle $B_j = B(x_j, \frac{r}{2})$ con $x_j \in L$, $1 \le j \le N$.

Diciamo che $j$ e $k$ sono vicini se $B_j \cap B_k \ne \emptyset$. Allora ogni indice si può raggiungere da ogni altro attraverso i vicini. Altrimenti gli indici si dividerebbero in due classi non vuote senza vicini tra loro. Le unioni delle palle delle due classi sarebbero aperti disgiunti. Ognuno di loro interseca $L$, e insieme ricoprono $L$. Questo è impossibile, poiché $L$ è connesso.

*Passo 3.* Sia $x, y \in L$, con $x \in B_j$ e $y \in B_k$. Prendi una catena minima di vicini da $j$ a $k$. Ha al più $N$ indici. I punti $x$, poi i centri delle palle della catena, poi $y$ formano una catena di punti di $L$ con al più $N + 1$ passi. Ogni passo ha lunghezza minore di $r$: il primo e l'ultimo minore di $\frac{r}{2}$, e gli altri minore di $\frac{r}{2} + \frac{r}{2}$. Il @lem:plp-harnack-step si applica a ogni passo, quindi
$$ u(x) \le 2^{n(N+1)} u(y) . $$
Il numero $N$ dipende da $U$ e $K$ attraverso la scelta di $L$, $r$ e della copertura, ma non da $u$. Prendi per $x$ un punto di massimo e per $y$ un punto di minimo di $u$ su $K$. Questo dimostra l'@eq:plp-harnack con $C = 2^{n(N+1)}$.
:::

Quindi se $u \ge 0$ è uguale a $0$ in un punto di un insieme connesso, allora è uguale a $0$ in tutto l'insieme. Questo è di nuovo il principio del massimo forte, ora con i numeri. Ogni ipotesi è necessaria. Su due palle disgiunte prendi $u = 1$ su una e $0$ sull'altra. Per una funzione che cambia segno, come $x_1$, il minimo può essere $0$ mentre il massimo non lo è. E $C$ può crescere senza limite quando $K$ si avvicina al bordo.

## Quanto è grande la costante

::: example ex:plp-harnack-ball (Stime in una palla)
Sia $u \ge 0$ armonica su $B(0, R)$, e sia $|x| = \rho < R$. Per ogni $s < R - \rho$ vale $B(x, s) \subseteq B(0, s + \rho)$. Come nel @lem:plp-harnack-step questo dà $u(x) \le \big( \frac{s + \rho}{s} \big)^n u(0)$. Sia $s \to R - \rho$:
$$ u(x) \le \Big( \frac{R}{R - \rho} \Big)^n u(0) . $$ {#eq:plp-harnack-simple}
Per $n = 3$ e $\rho = \frac{R}{2}$ il fattore è $8$. Il miglior fattore è $6$, e la migliore minorazione è $\frac29 u(0)$.

Il Capitolo 4 dimostra le migliori stime con il nucleo di Poisson della palla. Per $n = 3$ sono
$$ \frac{R(R - \rho)}{(R + \rho)^2} \, u(0) \le u(x) \le \frac{R(R + \rho)}{(R - \rho)^2} \, u(0) . $$ {#eq:plp-harnack-r3}
Non le usiamo qui. Non possono essere migliorate: per $|e| = 1$ la funzione $\frac{R(R^2 - |x|^2)}{|x - Re|^3}$ è positiva e armonica nella palla, e vale $1$ in $0$. Raggiunge le due stime in $x = -\rho e$ e $x = \rho e$. La @fig:plp-harnack confronta le stime.
:::

::: figure fig:plp-harnack {fig=n9-plp-harnack width=0.75}
Le migliori stime dell'@eq:plp-harnack-r3 per una funzione armonica positiva su una palla di raggio $R$ in $\mathbb{R}^3$ con $u(0) = 1$, in funzione di $\rho/R$. Per $\rho = \frac{R}{2}$ valgono $\frac29$ e $6$. La curva tratteggiata è la stima semplice dell'@eq:plp-harnack-simple. Le stime superiori tendono a $\infty$ sul bordo, e la stima inferiore tende a $0$.
:::

Nel piano le stime sono $\frac{R - \rho}{R + \rho}$ e $\frac{R + \rho}{R - \rho}$ (@thm:harm-harnack).

## Successioni monotone

::: corollary cor:plp-harnack-principle (Principio di Harnack) {lean="none: Mathlib has no Harnack inequality and no Harnack principle"}
Sia $U$ aperto e connesso, e siano $u_1 \le u_2 \le \dots$ funzioni armoniche su $U$. Se i numeri $u_k(x_0)$ sono limitati per un punto $x_0 \in U$, allora $u_k$ converge uniformemente su ogni sottoinsieme compatto di $U$ a una funzione armonica. Altrimenti $u_k \to \infty$ uniformemente su ogni sottoinsieme compatto di $U$.
:::

::: proof
Sia $K \subset U$ compatto. Possiamo aggiungere $x_0$ a $K$. Sia $C$ la costante del @thm:plp-harnack per $K$. Per $m > k$ la funzione $u_m - u_k$ è armonica ed è almeno $0$, quindi
$$ \max_K (u_m - u_k) \le C \big( u_m(x_0) - u_k(x_0) \big) , \qquad \min_K (u_m - u_k) \ge \frac1C \big( u_m(x_0) - u_k(x_0) \big) . $$
Se $(u_k(x_0))$ è limitata, converge, perché è monotona. La prima disuguaglianza mostra allora che $(u_k)$ è di Cauchy uniformemente su $K$. Quindi converge uniformemente su $K$ (@prop:nsp-uniformly-cauchy), e il limite è armonico per la @prop:plp-limits. Se $(u_k(x_0))$ non è limitata, tende a $\infty$. La seconda disuguaglianza con $k = 1$ mostra che $\min_K u_m \to \infty$, poiché $u_1$ è limitata su $K$.
:::

Un punto decide per tutto l'insieme. Il Capitolo 4 usa questo principio per costruire una soluzione del problema di Dirichlet come limite di funzioni crescenti.

::: check chk:plp-harnack
1. Una funzione armonica positiva su $B(0, 1) \subset \mathbb{R}^3$ ha $u(0) = 2$. Tra quali numeri è compreso $u(x)$ per $|x| = \frac13$?
2. Sia $u_k = k x_1$ su $\mathbb{R}^n$. La successione è limitata in $0$, e non converge. Quale ipotesi del principio di Harnack non è soddisfatta?
3. Per un intervallo $U \subset \mathbb{R}$ le funzioni armoniche sono le affini. Trova il miglior $C$ nell'@eq:plp-harnack per $U = (-1, 1)$ e $K = [-\frac12, \frac12]$.
:::
