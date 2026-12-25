---
title: Il teorema di oscillazione
source: content/N4-ordinary-differential-equations/08-sturm-liouville/05-strm-oscillation.md
source_hash: "7e63d8d1"
translator: agent
reviewed_by: ""
---

L'angolo della sezione precedente cresce da $0$ a infinito mentre $\lambda$ percorre $\mathbb{R}$. Ogni livello $\beta + (k - 1)\pi$ viene attraversato esattamente una volta, e ogni attraversamento corrisponde a un autovalore. Questo dà insieme l'esistenza degli autovalori, il loro ordine e il numero di zeri di ciascuna autofunzione.

## Autovalori e zeri

::: theorem thm:strm-oscillation (Teorema di oscillazione di Sturm)
Un problema regolare di Sturm-Liouville ha infiniti autovalori. Sono reali e semplici e formano una successione
$$ \lambda_1 < \lambda_2 < \lambda_3 < \cdots , \qquad \lambda_k \to \infty . $$
L'autovalore $\lambda_k$ è l'unica soluzione di $\theta(b, \lambda) = \beta + (k - 1)\pi$, e ogni autofunzione relativa a $\lambda_k$ ha esattamente $k - 1$ zeri nell'intervallo aperto $(a, b)$.
:::

::: proof
Per l'@eq:strm-eigen-angle, $\lambda$ è un autovalore esattamente quando $\theta(b, \lambda) = \beta + j\pi$ per un intero $j \ge 0$. Per la @prop:strm-pruefer-monotone la funzione $\lambda \mapsto \theta(b, \lambda)$ è continua e strettamente crescente, con limiti $0$ e $\infty$. I livelli $\beta + (k - 1)\pi$ con $k \ge 1$ sono positivi, quindi per il teorema dei valori intermedi ciascuno di essi è raggiunto per un unico $\lambda_k$, e $\lambda_1 < \lambda_2 < \cdots$ poiché i livelli crescono. I $\lambda_k$ non sono limitati, poiché $\theta(b, \cdot)$ è finita per ogni $\lambda$. Non ci sono altri autovalori reali, e per il @thm:strm-real-orthogonal non ce ne sono complessi. Sono semplici per la @prop:strm-simple.

Sia $y$ l'autofunzione relativa a $\lambda_k$ con angolo $\theta = \theta(\cdot, \lambda_k)$. I suoi zeri in $(a, b)$ sono i punti $t$ con $\theta(t) = j\pi$ per un intero $j$. L'angolo parte da $\alpha < \pi$, attraversa ogni livello $j\pi$ al massimo una volta e solo in senso crescente, e termina in $\theta(b) = \beta + (k - 1)\pi$. Poiché $0 < \beta \le \pi$, si ha $(k - 1)\pi < \theta(b) \le k\pi$. Quindi $\theta$ attraversa i livelli $\pi, 2\pi, \dots, (k - 1)\pi$ all'interno di $(a, b)$ e nessun altro: non attraversa $0$ dopo $a$, e raggiunge $k\pi$ solo se $\beta = \pi$, e in tal caso in $t = b$. Ogni autofunzione relativa a $\lambda_k$ è un multiplo di $y$, con gli stessi zeri.
:::

Il teorema riconosce gli autovalori dalle loro autofunzioni: la prima autofunzione non ha zeri all'interno, la seconda ne ha uno, e così via. La prima autofunzione non cambia segno, ed è la forma del modo fondamentale. Questo conteggio è il contenuto dell'articolo di Sturm del 1836, che lo dimostrò con il teorema di confronto. La dimostrazione data qui, con l'angolo, è di Prüfer.

La @fig:strm-eigenfunctions mostra il teorema per un tamburo a forma di anello. Una membrana compresa tra le circonferenze di raggio $1$ e $2$, fissata su entrambe, ha modi radiali $y(r)$ con $(r y')' + \lambda r y = 0$ e $y(1) = y(2) = 0$. Ponendo $t = r - 1$ si ottiene il problema
$$ -\big( (1 + t) y' \big)' = \lambda (1 + t) y , \qquad y(0) = y(1) = 0 , $$
con $p = w = 1 + t$ e $q = 0$. Le soluzioni sono combinazioni di $J_0(\sqrt{\lambda} r)$ e $Y_0(\sqrt{\lambda} r)$ del Capitolo 6, e non si conosce una formula per gli autovalori. L'@alg:strm-pruefer-shoot dà $\lambda_1 = 9.7533$, $\lambda_2 = 39.3560$, $\lambda_3 = 88.7026$ e $\lambda_4 = 157.7894$.

::: figure fig:strm-eigenfunctions {fig=n4-strm-eigenfunctions width=1.0}
Le prime quattro autofunzioni di $-((1 + t) y')' = \lambda (1 + t) y$ su $[0, 1]$ con $y(0) = y(1) = 0$, i modi radiali di un anello compreso tra i raggi $1$ e $2$, per $k = 1$ (continua), $2$ (tratteggiata), $3$ (punteggiata) e $4$ (tratto-punteggiata). Hanno norma pesata $1$, e la $k$-esima ha $k - 1$ zeri all'interno dell'intervallo. I loro autovalori sono $9.7533$, $39.3560$, $88.7026$ e $157.7894$.
:::

Gli autovalori sono vicini a quelli della corda, $(k\pi)^2 = 9.8696, 39.4784, 88.8264, 157.9137$. Le differenze sono $-0.116$, $-0.122$, $-0.124$, $-0.124$, e tendono a $-\frac18$. Il motivo è la sostituzione $u = \sqrt{1 + t} \, y$, la stessa che ha portato all'@eq:frob-bessel-normal. Trasforma l'equazione in
$$ -u'' - \frac{1}{4 (1 + t)^2} \, u = \lambda u , \qquad u(0) = u(1) = 0 . $$
Questa è la corda con un piccolo potenziale $q = -\frac{1}{4 (1 + t)^2}$. Per $k$ grande l'autofunzione è vicina a $\sqrt2 \sin k\pi t$, e l'autovalore si sposta di circa la media del potenziale, $-\frac14 \int_0^1 \frac{dt}{(1 + t)^2} = -\frac18$.

## Crescita degli autovalori

Con quale rapidità crescono gli autovalori? Per la corda di lunghezza $\ell$, $\lambda_k = (k\pi / \ell)^2$. Per un problema generale la lunghezza va misurata nel modo giusto. Con la nuova variabile $s = \int_a^t \sqrt{w / p} \, d\tau$ e una nuova funzione $u = (p w)^{1/4} y$, l'equazione prende la forma $-u_{ss} + \tilde q \, u = \lambda u$ su un intervallo di lunghezza
$$ \ell = \int_a^b \sqrt{\frac{w(t)}{p(t)}} \, dt , $$
quando $p$ e $w$ sono di classe $C^2$. Questa è la trasformazione di Liouville dell'@exr:strm-liouville. Il confronto dell'angolo con quello delle equazioni a coefficienti costanti $u'' + (\lambda \pm C) u = 0$, dove $C$ maggiora $|\tilde q|$, mostra allora che $\sqrt{\lambda_k}$ differisce da $k \pi / \ell$ di una quantità limitata. Quindi
$$ \lambda_k = \Big( \frac{k \pi}{\ell} \Big)^2 \big( 1 + O(1/k) \big) , \qquad k \to \infty . $$ {#eq:strm-weyl}
Questo è il caso unidimensionale della legge di Weyl, che N9 dimostra per il laplaciano di un dominio. Per l'@ex:strm-euler dà $\ell = \int_0^1 \frac{dt}{1 + t} = \ln 2$, e gli autovalori esatti sono $(k\pi / \ln 2)^2 + \frac14$. Per l'anello, $\ell = 1$.

La @fig:strm-weyl verifica la legge su un problema con tutti e tre i coefficienti e una condizione del terzo tipo:
$$ -\big( (1 + t) y' \big)' + t \, y = \lambda y , \qquad y(0) = 0 , \quad y'(1) + y(1) = 0 . $$
Qui $\ell = \int_0^1 (1 + t)^{-1/2} \, dt = 2 (\sqrt2 - 1) = 0.8284$, e la condizione in $t = 1$ è $\cos\beta \, y(1) - 2 \sin\beta \, y'(1) = 0$ con $\cot\beta = -2$. I primi autovalori sono $6.6374$, $35.7098$, $93.2728$, $179.5706$ e $294.6239$. Il pannello di destra mostra il termine successivo della legge. Lo scarto $\ell \sqrt{\lambda_k} / \pi - k$ tende a $-\frac12$, non a $0$. Per $\lambda$ grande la derivata $y'(1)$ è dell'ordine di $\sqrt{\lambda}$ volte $y$, quindi il termine $y(1)$ nella condizione conta sempre meno. La condizione agisce come $y'(1) = 0$, e per la corda con $y(0) = 0$ e $y'(\ell) = 0$ gli autovalori sono $\big( (k - \frac12) \pi / \ell \big)^2$.

::: figure fig:strm-weyl {fig=n4-strm-weyl width=1.0}
Gli autovalori di $-((1 + t) y')' + t y = \lambda y$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) + y(1) = 0$. A sinistra: $\lambda_k$ per $k = 1, \dots, 12$ (punti) e il termine $(k \pi / \ell)^2$ della legge @eq:strm-weyl (tratteggiata), con $\ell = 2(\sqrt2 - 1)$. A destra: lo scarto $\ell \sqrt{\lambda_k} / \pi - k$, che passa da $-0.32$ per $k = 1$ verso $-\frac12$ (tratteggiata). Vale $-0.490$ per $k = 12$.
:::

## Due conseguenze

La prima autofunzione non ha zeri in $(a, b)$, e ogni altra autofunzione ne ha uno. Questo dà un criterio per l'autovalore più basso: se $\lambda$ ha un'autofunzione senza zeri in $(a, b)$, allora $\lambda = \lambda_1$. Per i problemi con $q \ge 0$, $\alpha \in [0, \frac{\pi}{2}]$ e $\beta \in [\frac{\pi}{2}, \pi]$ tutti gli autovalori sono almeno $0$, come mostra l'@exr:strm-lower-bound. Con il teorema di oscillazione questo ci dice dove si trovano gli autovalori sulla retta.

Gli zeri di autofunzioni consecutive si alternano: tra due zeri consecutivi di $y_k$ si trova uno zero di $y_{k + 1}$. Con condizioni di Dirichlet gli estremi $a$ e $b$ contano come zeri. Questo segue dal @thm:strm-comparison, poiché $y_{k+1}$ risolve l'equazione con il coefficiente maggiore $\lambda_{k+1} w - q$. L'@exr:strm-interlace-modes chiede i dettagli, e la @fig:strm-eigenfunctions mostra lo schema.

::: check chk:strm-oscillation
1. Quanti zeri in $(0, 1)$ ha la quinta autofunzione del problema dell'anello?
2. Calcola $\ell$ per $-y'' = \lambda (1 + t)^2 y$ su $[0, 1]$ con $y(0) = y(1) = 0$, e prevedi $\lambda_{10}$ dall'@eq:strm-weyl.
3. Un problema regolare ha un'autofunzione con esattamente due zeri in $(a, b)$. A quale autovalore appartiene?
:::
