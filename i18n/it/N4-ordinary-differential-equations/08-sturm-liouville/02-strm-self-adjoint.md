---
title: La forma autoaggiunta
source: content/N4-ordinary-differential-equations/08-sturm-liouville/02-strm-self-adjoint.md
source_hash: "30142466"
translator: agent
reviewed_by: ""
---

Una matrice reale simmetrica ha autovalori reali e autovettori ortogonali, per il @thm:spectral-real. L'operatore $L y = -(p y')' + q y$ con le condizioni @eq:strm-conditions è simmetrico nello stesso senso, rispetto a un prodotto interno che contiene il peso $w$. Questa sezione dimostra che i suoi autovalori sono reali, che le autofunzioni relative ad autovalori diversi sono ortogonali e che ogni autovalore ha una sola autofunzione a meno di un fattore.

## Il prodotto interno pesato

::: definition def:strm-weighted (Prodotto interno pesato)
Sia $w$ continua con $w > 0$ su $[a, b]$. Il **prodotto interno pesato** di due funzioni continue $f$ e $g$ su $[a, b]$ è
$$ \langle f, g \rangle_w = \int_a^b f(t) \, \overline{g(t)} \, w(t) \, dt , $$ {#eq:strm-weighted}
con norma $\| f \|_w = \langle f, f \rangle_w^{1/2}$.
:::

::: lean def:strm-weighted
:::

È un [[inner-product|prodotto interno]] nel senso di A2: è lineare in $f$, soddisfa $\langle g, f \rangle_w = \overline{\langle f, g \rangle_w}$, e $\langle f, f \rangle_w = \int |f|^2 w \, dt > 0$ per una funzione continua $f \ne 0$, poiché la funzione integranda è continua, non negativa e positiva in qualche punto. Poiché $w$ è compresa tra due costanti positive $m_w$ e $M_w$,
$$ m_w \int_a^b |f|^2 \, dt \le \| f \|_w^2 \le M_w \int_a^b |f|^2 \, dt , $$
quindi la norma pesata e la norma ordinaria dell'integrale sono confrontabili. Per una corda, $\| y \|_w^2 = \int y^2 \rho / T \, dt$ misura l'energia cinetica di un modo. Qui ammettiamo valori complessi perché la prima dimostrazione ne ha bisogno. Tutti i coefficienti sono reali, così le parti reale e immaginaria di una soluzione sono soluzioni, e dalla sezione successiva in poi lavoriamo solo con funzioni reali.

## L'identità di Lagrange

::: proposition prop:strm-lagrange (Identità di Lagrange)
Siano $y$ e $z$ di classe $C^2$ su $[a, b]$ e sia $L y = -(p y')' + q y$ con $p$ e $q$ reali. Allora
$$ z \, L y - y \, L z = -\big( p \, (y' z - y z') \big)' , $$ {#eq:strm-lagrange}
$$ \int_a^b \big( z \, L y - y \, L z \big) \, dt = \Big[ p \, (y z' - y' z) \Big]_a^b . $$ {#eq:strm-green}
Se $y$ e $z$ soddisfano entrambe le condizioni @eq:strm-conditions, il membro di destra dell'@eq:strm-green è $0$.
:::

::: proof
La regola del prodotto dà $\big( p (y' z - y z') \big)' = (p y')' z + p y' z' - p y' z' - y (p z')' = (p y')' z - y (p z')'$. I termini con $q$ si annullano in $z L y - y L z$, quindi $z L y - y L z = -(p y')' z + y (p z')'$, che è l'@eq:strm-lagrange. Integrando su $[a, b]$ si ottiene l'@eq:strm-green.

All'estremo $a$ i vettori $\big( y(a), p(a) y'(a) \big)$ e $\big( z(a), p(a) z'(a) \big)$ sono entrambi ortogonali al vettore non nullo $(\cos\alpha, -\sin\alpha)$. Quindi stanno su una retta passante per $0$ nel piano, e il determinante $y(a) \, p(a) z'(a) - p(a) y'(a) \, z(a)$ vale $0$. Lo stesso vale in $b$.
:::

::: lean prop:strm-lagrange
:::

L'identità @eq:strm-lagrange è l'**identità di Lagrange** per l'operatore $L$. La funzione $p (y' z - y z')$ è $p$ volte il wronskiano di $z$ e $y$. Nel Capitolo 7 abbiamo incontrato la stessa identità come l'@eq:bvp-lagrange, per l'operatore $(P y')' + Q y$ di allora. L'ultimo enunciato della proposizione dice che $L$ è simmetrico rispetto al prodotto interno ordinario dato dall'integrale:
$$ \int_a^b (L y) \, z \, dt = \int_a^b y \, (L z) \, dt $$
per tutte le $y$ e le $z$ di classe $C^2$ che soddisfano le condizioni. Per $z$ complessa applichiamo questo a $\bar z$, che soddisfa anch'essa le condizioni poiché gli angoli sono reali.

## Autovalori reali e autofunzioni ortogonali

::: theorem thm:strm-real-orthogonal (Gli autovalori sono reali, le autofunzioni sono ortogonali)
In un problema regolare di Sturm-Liouville ogni autovalore è reale. Se $y$ e $z$ sono autofunzioni relative ad autovalori $\lambda \ne \mu$, allora $\langle y, z \rangle_w = 0$.
:::

::: proof
Sia $L y = \lambda w y$ con $y \ne 0$. La funzione $\bar y$ soddisfa le condizioni e risolve $L \bar y = \bar\lambda w \bar y$, poiché $p$, $q$ e $w$ sono reali. Per la @prop:strm-lagrange con $z = \bar y$,
$$ 0 = \int_a^b \big( \bar y \, L y - y \, L \bar y \big) \, dt = (\lambda - \bar\lambda) \int_a^b |y|^2 w \, dt . $$
L'integrale è positivo, quindi $\lambda = \bar\lambda$.

Siano ora $L y = \lambda w y$ e $L z = \mu w z$ con $\lambda \ne \mu$ reali. Possiamo prendere $y$ e $z$ reali, poiché la parte reale o quella immaginaria di un'autofunzione è un'autofunzione reale. Allora l'@eq:strm-green dà $0 = \int (z L y - y L z) \, dt = (\lambda - \mu) \int y z w \, dt$, quindi $\langle y, z \rangle_w = 0$.
:::

::: lean thm:strm-real-orthogonal
:::

Il peso entra nell'ortogonalità. Per l'@ex:strm-euler il teorema dice
$$ \int_0^1 \sin\Big( \frac{k\pi \ln(1 + t)}{\ln 2} \Big) \sin\Big( \frac{j\pi \ln(1 + t)}{\ln 2} \Big) \frac{dt}{1 + t} = 0 \qquad (j \ne k) , $$
poiché $y_j y_k w = \sin(\cdot) \sin(\cdot) / (1 + t)$. La sostituzione $s = \ln(1 + t) / \ln 2$ lo trasforma in $\ln 2 \int_0^1 \sin k\pi s \, \sin j\pi s \, ds = 0$, che è l'@eq:bvp-sine-orthogonal. Senza il peso l'integrale non è $0$: per $j = 1$ e $k = 2$ l'integrale ordinario $\int_0^1 y_1 y_2 \, dt$ vale circa $-0.18$.

## Autovalori semplici

::: proposition prop:strm-simple (Gli autovalori sono semplici)
In un problema regolare di Sturm-Liouville le autofunzioni relative a un autovalore $\lambda$ sono i multipli $c \, y$, $c \ne 0$, di un'autofunzione reale $y$. Un'autofunzione non si annulla insieme alla sua derivata in un punto.
:::

::: proof
Siano $y$ e $z$ autofunzioni relative a $\lambda$. Entrambe risolvono un'equazione lineare del secondo ordine e soddisfano entrambe la condizione in $a$. Come nella dimostrazione della @prop:strm-lagrange, il loro wronskiano si annulla in $a$, quindi per la @prop:lvar-wronskian-zero sono linearmente dipendenti. La parte reale di un'autofunzione o la sua parte immaginaria non è $0$, ed è un'autofunzione reale $y$, quindi ogni autofunzione è $c y$. Se $y(t_0) = y'(t_0) = 0$ in un punto, allora $y = 0$ per l'unicità del problema di Cauchy, il che è falso per un'autofunzione.
:::

La dimostrazione usa solo un estremo. Non funziona con le condizioni periodiche $y(a) = y(b)$, $p(a) y'(a) = p(b) y'(b)$, che legano tra loro i due estremi. Queste condizioni rendono comunque $L$ simmetrico, poiché il termine di bordo dell'@eq:strm-green vale allora $p(b) W(b) - p(a) W(a) = 0$ quando $p(a) = p(b)$. Quindi il @thm:strm-real-orthogonal vale anche con queste condizioni, ma gli autovalori possono non essere semplici: per la @prop:bvp-dirichlet-eigen il problema periodico per $-y'' = \lambda y$ su $[0, 2\pi]$ ha le due autofunzioni $\cos nt$ e $\sin nt$ per $\lambda = n^2$. L'@exr:strm-periodic chiede i dettagli.

Le autofunzioni normalizzate sono $\varphi_k = y_k / \| y_k \|_w$. Formano un insieme ortonormale rispetto a $\langle \cdot , \cdot \rangle_w$, reali e determinate a meno del segno. Restano due domande. Gli autovalori esistono davvero, e quanti sono? E ogni funzione si può sviluppare nelle $\varphi_k$, come un vettore in uno spazio di dimensione finita si sviluppa in una base ortonormale di autovettori? La @sec:strm-pruefer e la @sec:strm-oscillation rispondono alla prima domanda con l'angolo di Prüfer, e la @sec:strm-expansion risponde alla seconda con la funzione di Green.

::: check chk:strm-self-adjoint
1. Dimostra che $\langle 1, t \rangle_w = 0$ su $[-1, 1]$ per $w = 1 + t^2$.
2. Calcola $L y = -(t^2 y')'$ per $y = t$ e verifica l'@eq:strm-lagrange per $y = t$ e $z = 1$.
3. Un problema regolare può avere le autofunzioni $\sin t$ e $\cos t$ relative allo stesso autovalore?
:::
