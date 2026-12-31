---
title: L'equazione di Hamilton-Jacobi
source: content/C8-classical-mechanics/09-hamilton-jacobi/02-hjac-equation.md
source_hash: "6c96b1bb"
translator: agent
reviewed_by: ""
---

Vogliamo una funzione $S(q, P)$ che trasformi $H$ in una funzione $K(P)$. Poiché $p = \partial S/\partial q$, si tratta di un'equazione alle derivate parziali per $S$ [@arnold1989, §47], [@landau1976, Capitolo VII].

## L'equazione

::: definition def:hjac-equation (Equazione di Hamilton-Jacobi)
Sia $H(q, p, t)$ una funzione hamiltoniana. L'**equazione di Hamilton-Jacobi** per una funzione $S(q, t)$ è
$$ \frac{\partial S}{\partial t} + H\Bigl( q, \frac{\partial S}{\partial q}, t \Bigr) = 0 . $$ {#eq:hjac-time}
Se $H$ non dipende da $t$, l'equazione stazionaria per una funzione $S(q)$ e un numero $E$ è
$$ H\Bigl( q, \frac{\partial S}{\partial q} \Bigr) = E . $$ {#eq:hjac-stationary}
:::

Se $S(q)$ risolve l'@eq:hjac-stationary, allora $S(q) - Et$ risolve l'@eq:hjac-time. In meccanica i momenti compaiono in $H$ come quadrati, e allora l'equazione non è lineare. Compaiono solo le derivate di $S$. Quindi con $S$ anche $S + c$ è una soluzione per ogni costante $c$.

Per $H = \frac1{2m}\lvert p \rvert^2 + U(q)$ in $\mathbb{R}^3$ l'equazione stazionaria dice $\lvert \nabla S \rvert^2 = 2m(E - U)$.

## Integrali completi

::: definition def:hjac-complete-integral (Integrale completo)
Un **integrale completo** dell'@eq:hjac-time è una funzione liscia $S(q, P, t)$ su un aperto di $\mathbb{R}^n \times \mathbb{R}^n \times \mathbb{R}$ che risolve l'@eq:hjac-time per ogni $P$ fissato e soddisfa
$$ \det\Bigl( \frac{\partial^2S}{\partial q^i\,\partial P_j} \Bigr) \ne 0 . $$ {#eq:hjac-complete}
Un integrale completo dell'equazione stazionaria è una funzione liscia $S(q, P)$ con l'@eq:hjac-complete e con una funzione $K$ tale che
$$ H\Bigl( q, \frac{\partial S}{\partial q}(q, P) \Bigr) = K(P) . $$ {#eq:hjac-kp}
:::

- La costante aggiunta non è uno degli $n$ parametri. Se $S = S_0 + P_n$, dove $S_0$ non dipende da $P_n$, allora una colonna della matrice è $0$.
- Nell'@eq:hjac-kp l'energia $E = K(P)$ è una funzione dei parametri. Spesso $E$ stessa è uno di essi, diciamo $P_1 = E$. Allora $K(P) = P_1$.
- Se $S(q, P)$ è un integrale completo dell'equazione stazionaria, allora $S(q, P) - K(P)t$ è un integrale completo dell'@eq:hjac-time. Le due funzioni hanno la stessa matrice, quella dell'@eq:hjac-complete.

Un integrale completo non è la soluzione generale. Quella dipende da una funzione, non solo da $n$ numeri. Ma per la meccanica $n$ numeri bastano.

## Teorema di Jacobi

::: theorem thm:hjac-jacobi (Teorema di Jacobi)
1. Sia $S(q, P, t)$ un integrale completo dell'@eq:hjac-time. Siano $P$ e $Q$ costanti e sia $q(t)$ una curva di classe $C^1$ con
$$ \frac{\partial S}{\partial P_i}(q(t), P, t) = Q^i , \qquad i = 1, \dots, n . $$ {#eq:hjac-jacobi}
Allora $q(t)$ e $p(t) = \frac{\partial S}{\partial q}(q(t), P, t)$ risolvono le equazioni di Hamilton.
2. Sia $(q_0, P, t_0)$ un punto dove $S$ è definita e sia $p_0 = \frac{\partial S}{\partial q}(q_0, P, t_0)$. Allora il moto con $q(t_0) = q_0$ e $p(t_0) = p_0$ soddisfa l'@eq:hjac-jacobi per $t$ vicino a $t_0$, con costanti $Q^i$.
3. Sia $S(q, P)$ un integrale completo dell'equazione stazionaria con $K(P)$. Allora le trasformazioni canoniche generate da $S$ portano $H$ in $K(P)$. Lungo ogni moto $P$ è costante, e
$$ \frac{\partial S}{\partial P_i}(q(t), P) = Q^i(0) + \frac{\partial K}{\partial P_i}(P)\,t . $$ {#eq:hjac-jacobi-stationary}
:::

Lo dimostri nell'@exr:hjac-jacobi. L'idea è la @prop:hjac-time: la nuova funzione hamiltoniana è $H + \partial S/\partial t = 0$, quindi tutte le nuove coordinate sono costanti. Nella parte 3 la nuova funzione è $K(P)$. Allora le nuove equazioni sono $P' = 0$ e $Q' = \partial K/\partial P$.

Quindi un integrale completo contiene tutti i moti che partono con un momento della forma $\partial S/\partial q$. Le $n$ equazioni dell'@eq:hjac-jacobi determinano $q(t)$ vicino a ogni suo punto, grazie all'@eq:hjac-complete.

::: example ex:hjac-free (La particella libera)
Per $H = \frac1{2m}\lvert p \rvert^2$ su $\mathbb{R}^n$ la funzione $S = q \cdot P - \frac1{2m}\lvert P \rvert^2t$ è un integrale completo, e la sua matrice è $I$. L'@eq:hjac-jacobi diventa $q - \frac1mPt = Q$. Quindi $q(t) = Q + \frac1mPt$: il parametro $P$ è il momento, e $Q$ è la posizione a $t = 0$.
:::

## Un grado di libertà

Per $n = 1$ e $H = \frac12p^2 + U(q)$ l'equazione stazionaria è $\frac12S'(q)^2 + U(q) = E$. La sua soluzione è un integrale:
$$ S(q, E) = \int_{q_0}^q\sqrt{2(E - U(s))}\,ds , \qquad \frac{\partial S}{\partial E} = \int_{q_0}^q\frac{ds}{\sqrt{2(E - U(s))}} . $$ {#eq:hjac-one-degree}
Qui $U < E$ su tutto l'intervallo di integrazione, e $q_0$ non dipende da $E$. La derivata di $S$ rispetto a $q$ viene dal teorema fondamentale del calcolo (@exr:hjac-lean). La derivata mista è $1/\sqrt{2(E - U)} \ne 0$. Con $P = E$ e $K(E) = E$, l'@eq:hjac-jacobi-stationary dice $\partial S/\partial E = t + \text{const}$, la formula per il tempo che ha portato alla @prop:nwtn-period.

::: example ex:hjac-oscillator (L'oscillatore)
Sia $H = \frac12(p^2 + \nu^2q^2)$ con $\nu > 0$. Per $p > 0$ e $\nu\lvert q \rvert < \sqrt{2E}$,
$$ S(q, E) = \int_0^q\sqrt{2E - \nu^2s^2}\,ds , \qquad \frac{\partial S}{\partial E} = \int_0^q\frac{ds}{\sqrt{2E - \nu^2s^2}} = \frac1\nu\arcsin\frac{\nu q}{\sqrt{2E}} . $$
Per l'@eq:hjac-jacobi-stationary l'ultimo valore è $t - t_0$ con una costante $t_0$. Quindi
$$ q(t) = \frac{\sqrt{2E}}{\nu}\sin\nu(t - t_0) , \qquad p(t) = \sqrt{2E}\cos\nu(t - t_0) . $$
Il calcolo copre la metà del moto con $p > 0$. L'altra metà usa $-S$. Nell'@exr:hjac-oscillator un altro parametro al posto di $E$ dà la coppia $(\varphi, I)$ dell'@ex:cano-polar.
:::

::: example ex:hjac-falling (Il corpo che cade)
Una massa unitaria all'altezza $q$ ha $U = bq$ con una costante $b > 0$. Mentre sale, $S(q, E) = -(2(E - bq))^{3/2}/(3b)$, e $\partial S/\partial E = -\sqrt{2(E - bq)}/b = t - t_0$ per $t < t_0$. Risolvendo rispetto a $q$ si trova $q(t) = \frac Eb - \frac b2(t - t_0)^2$. Il corpo raggiunge il suo punto più alto $E/b$ al tempo $t_0$. Per $t > t_0$ la funzione $-S$ dà la stessa formula.
:::

::: pitfall pit:hjac-branch (Il segno della radice quadrata)
L'equazione determina $p^2$, non $p$. Ogni scelta del segno dà una sua soluzione $S$, sulla regione $U < E$. In un punto di inversione $U = E$ le due soluzioni si incontrano, e lì nessuna delle due è liscia come funzione di $q$.
:::

In generale è più facile risolvere le equazioni di Hamilton che un'equazione alle derivate parziali. L'equazione di Hamilton-Jacobi è utile quando si può trovare a mano un integrale completo, come nella @sec:hjac-separation.

::: check chk:hjac-equation
1. Scrivi l'equazione di Hamilton-Jacobi stazionaria per una massa unitaria nel piano con $U = -1/r$, nelle coordinate $x$, $y$.
2. È $S(q, P) = P_1q^1 + P_1q^2$, con i parametri $P_1$ e $P_2$, è un integrale completo per la particella libera nel piano?
3. Sia $H = \frac12p^2$ e $n = 1$. Trova gli integrali completi con $K(P) = P$ e con $K(P) = \frac12P^2$. Che cosa significa $Q$ nei due casi?
:::
