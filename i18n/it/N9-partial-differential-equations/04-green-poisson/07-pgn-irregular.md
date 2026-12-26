---
title: Quando non esiste soluzione
source: content/N9-partial-differential-equations/04-green-poisson/07-pgn-irregular.md
source_hash: "52c191ad"
translator: agent
reviewed_by: ""
---

## Un singolo punto

L'insieme più semplice con un punto di bordo non regolare è una palla privata del suo centro.

::: example ex:pgn-punctured-ball (La palla forata)
Sia $U = \{ x \in \mathbb{R}^3 : 0 < |x| < 1 \}$. Il suo bordo è la sfera unitaria insieme al punto $0$. Sia $g = 0$ sulla sfera e $g(0) = 1$. Questa $g$ è continua su $\partial U$, poiché $0$ è un punto isolato di $\partial U$. Calcoliamo la soluzione di Perron. La costante $0$ appartiene a $S_g$, quindi $u_g \ge 0$.

Sia $v \in S_g$ e $\varepsilon > 0$. La funzione $q(x) = \varepsilon \big( \frac{1}{|x|} - 1 \big)$ è armonica su $U$ e vale $0$ sulla sfera. Per $|x| = s$ con $s \le \frac{\varepsilon}{1 + \varepsilon}$ è almeno $1$. Poiché $v \le 1$, il confronto sul guscio $s < |x| < 1$ dà $v \le q$ lì. Questo vale per tutti gli $s$ piccoli, quindi $v \le q$ su $U$. Sia $\varepsilon \to 0$. Allora $v \le 0$.

Quindi $u_g = 0$, e $u_g(x)$ non tende a $g(0) = 1$. Il punto $0$ non è regolare. Per il @thm:pgn-perron il problema di Dirichlet per questa $g$ non ha soluzione.
:::

In termini fisici non si può mantenere un singolo punto alla temperatura $1$ e scaldare la palla con esso. Il calore emesso da una palla calda minuscola tende a $0$ con il suo raggio. La stessa dimostrazione funziona in ogni dimensione $n \ge 2$ con $\Phi$ al posto di $\frac{1}{|x|}$, e l'@exr:pgn-punctured-disc tratta il caso $n = 2$.

## Una spina sottile

Il bordo può non essere regolare anche alla punta di un ago sottile che entra nell'insieme. Lebesgue trovò una regione di questo tipo nello spazio [@lebesgue1912].

::: example ex:pgn-spine (La spina di Lebesgue)
Metti delle cariche sul segmento da $0$ a $e_1$ in $\mathbb{R}^3$, con una densità che vale $0$ nel punto $0$:
$$ w(x) = \int_0^1 \frac{t \, dt}{|x - t e_1|} . $$ {#eq:pgn-spine}
Questa funzione è armonica e positiva all'esterno del segmento. Nei punti $t e_1$ con $0 < t < 1$ tende a $\infty$, poiché lì la densità è positiva. D'altra parte, in $x = -s e_1$ con $s > 0$, il valore è $\int_0^1 \frac{t}{t + s} \, dt < 1$, e tende a $1$ per $s \to 0$. I valori infiniti e il valore $1$ si incontrano in $0$, e tutti i valori intermedi compaiono vicino a $0$.

Sia $U$ l'insieme dei punti $x$ con $|x| < \frac12$ che non stanno sul segmento e soddisfano $w(x) < 2$. Abbiamo rimosso dalla palla una spina chiusa con la punta in $0$ (@fig:pgn-spine). All'altezza $x_1 > 0$ il raggio della spina è circa $2\sqrt{x_1(1 - x_1)} \, e^{-(1 + 2x_1)/(2x_1)}$. Per $x_1 = 0.3$ questo dà $0.064$, e per $x_1 = 0.1$ dà $0.0015$.

Sia $g = w$ su $\partial U$ escluso $0$, e $g(0) = 2$. Sulla superficie della spina $w = 2$, quindi $g$ è continua. Supponi che $u$ risolva il problema di Dirichlet per $U$ e $g$. Allora $u - w$ è armonica e limitata su $U$, e tende a $0$ in tutti i punti di bordo tranne $0$. Per $\varepsilon > 0$ le funzioni $\pm(u - w) - \frac{\varepsilon}{|x|}$ hanno limite al più $0$ in questi punti, e tendono a $-\infty$ in $0$. Il principio del massimo mostra che sono al più $0$. Sia $\varepsilon \to 0$. Allora $u = w$. Ma $w \to 1$ sull'asse negativo, e $g(0) = 2$. Quindi non esiste soluzione.
:::

::: figure fig:pgn-spine {fig=n9-pgn-spine width=0.75}
Una sezione per l'asse della palla di raggio $\frac12$ senza la spina $w \ge 2$. Sono disegnate le curve $w = 0.8, 1, 1.2, 1.5$. I livelli tra $1$ e $2$ terminano tutti nella punta della spina, quindi $w$ non ha limite lì.
:::

Se al posto della spina c'è un cono con la punta in $0$, il punto diventa regolare. La spina è troppo sottile per mantenere la temperatura alla sua punta. Nel piano una spina non crea problemi, come mostra l'@exr:pgn-exterior-cone.

## Il criterio di Wiener

Quanto sottile è troppo sottile? Wiener rispose a questa domanda nel 1924 [@wiener1924]. Sia $n \ge 3$ e sia $E$ un insieme compatto. La *capacità* $\operatorname{cap}(E)$ è la carica totale massima su $E$ il cui potenziale è ovunque al più $1$. Per una palla di raggio $\rho$ la carica si distribuisce sulla sfera, e $\operatorname{cap}(\bar B(0, \rho)) = n(n - 2)\omega_n \rho^{n-2}$, che in $\mathbb{R}^3$ vale $4\pi\rho$. Un punto ha capacità $0$.

::: remark rem:pgn-wiener (Criterio di Wiener)
Sia $U \subset \mathbb{R}^n$ limitato e aperto, $n \ge 3$ e $x_0 \in \partial U$. Sia $E_j$ l'insieme dei punti $y \notin U$ con $|y - x_0| \le 2^{-j}$. Allora $x_0$ è un punto di bordo regolare se e solo se
$$ \sum_{j=1}^\infty 2^{j(n-2)} \operatorname{cap}(E_j) = \infty . $$ {#eq:pgn-wiener}
Enunciamo questo risultato senza dimostrazione. [@gilbargtrudinger2001, Sezione 2.9] lo tratta, con la capacità definita con un'energia. Nessun risultato successivo di questo libro lo usa.
:::

Se $U$ ha una palla esterna in $x_0$, allora $E_j$ contiene una palla di raggio $c \, 2^{-j}$ per una costante $c > 0$. Quindi tutti i termini della serie sono almeno una costante positiva, e la serie diverge. Lo stesso vale per un cono esterno. Per un punto di bordo isolato tutti i termini abbastanza grandi sono $0$. Per la spina, $E_j$ è un ago di lunghezza $\ell = 2^{-j}$ e raggio vicino a $e^{-1/(2\ell)}$. La capacità di un ago sottile è circa $\ell$ diviso per il logaritmo del rapporto tra lunghezza e raggio, a meno di un fattore costante. Qui questo è circa $\ell^2$. Quindi i termini sono circa $2^j \cdot 4^{-j}$, e la serie converge.

::: check chk:pgn-irregular
1. Nell'@ex:pgn-punctured-ball sia $g(0) = -1$. Trova la soluzione di Perron.
2. La famiglia $S_g$ nell'@ex:pgn-punctured-ball ha un elemento massimo?
3. Rimuovi dalla palla unitaria di $\mathbb{R}^3$ il segmento da $0$ a $e_1$. I punti del segmento possono essere regolari, se un segmento ha capacità $0$?
:::
