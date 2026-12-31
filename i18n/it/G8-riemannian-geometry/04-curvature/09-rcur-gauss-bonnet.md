---
title: Gauss-Bonnet per ogni metrica
source: content/G8-riemannian-geometry/04-curvature/09-rcur-gauss-bonnet.md
source_hash: "60cfa710"
translator: agent
reviewed_by: ""
---

Sia $M$ una superficie compatta con una metrica riemanniana, connessa o meno. Sia $dA$ la sua misura di area e $\chi(M) = V - E + F$, calcolata da una triangolazione liscia (@thm:pou-triangulation). G4 enuncia l'esistenza delle triangolazioni senza dimostrarla. G3 dimostrò $\int K \, dA = 2\pi \chi$ per superfici in $\mathbb{R}^3$. La dimostrazione qui usa un campo vettoriale, che è solo continuo. L'indice di uno zero isolato è il numero di avvolgimento della @def:ggb-index.

## Gli indici di un campo

::: lemma lem:rcur-index-sum (L'integrale di $K$ e gli indici)
Sia $M$ orientata e sia $X$ un campo vettoriale continuo su $M$ i cui zeri $p_1, \dots, p_k$ sono isolati. Allora
$$ \int_M K \, dA = 2\pi \sum_{j} \operatorname{ind}_{p_j}(X) . $$ {#eq:rcur-index-sum}
:::

::: proof
Siano $D_1, \dots, D_k$ dischi chiusi disgiunti attorno agli zeri in carte positive, e sia $M'$ la superficie $M$ privata dei loro interni. Sull'insieme compatto $M'$ si ha $|X| \ge c > 0$. Per una partizione dell'unità esiste un campo liscio $Y$ con $|Y - X| < c$ su $M'$. Quindi $Y \ne 0$ su $M'$, e il segmento da $X$ a $Y$ non passa mai per lo zero. Quindi $X$ e $Y$ hanno lo stesso numero di avvolgimento lungo $\partial D_j$, che è $\operatorname{ind}_{p_j}(X)$.

Su $M'$ sia $e_1 = Y/|Y|$, e sia $e_2$ tale che $(e_1, e_2)$ sia un riferimento ortonormale positivo. Sia $\alpha = \omega^2_1$, così $\nabla e_1 = \alpha \, e_2$. Per il @thm:rcur-cartan-second, $d\alpha = \Omega^2_1 = -K \, dA$. Il teorema di Stokes dà
$$ \int_{M'} K \, dA = -\int_{\partial M'} \alpha = \sum_j \int_{\partial D_j} \alpha , $$ {#eq:rcur-outside}
dove $\partial D_j$ è orientato come bordo di $D_j$.

In un intorno di $D_j$ sia $(f_1, f_2)$ il riferimento ortonormale positivo che il procedimento di Gram-Schmidt ricava dal riferimento della carta. Sia $\beta = \langle \nabla f_1, f_2 \rangle$. Lungo $\partial D_j$ scrivi $e_1 = \cos\psi \, f_1 + \sin\psi \, f_2$. Allora $\nabla e_1 = (d\psi + \beta) e_2$, quindi $\alpha = \beta + d\psi$. Un giro completo fa crescere $\psi$ di $2\pi \operatorname{ind}_{p_j}(X)$. L'indice è definito con il riferimento della carta, ma questi passi deformano quel riferimento in $(f_1, f_2)$ passando sempre per riferimenti. Inoltre $\int_{\partial D_j} \beta = \int_{D_j} d\beta = -\int_{D_j} K \, dA$. Quindi il secondo membro dell'@eq:rcur-outside è $\sum_j \big( 2\pi \operatorname{ind}_{p_j}(X) - \int_{D_j} K \, dA \big)$. Porta gli integrali su $D_j$ al primo membro.
:::

Il primo membro non contiene $X$, e il secondo membro non contiene la metrica. Quindi un solo campo scelto bene dà il valore per tutte le metriche.

## Un campo su una triangolazione

::: lemma lem:rcur-triangulation-field (Un campo con $V + E + F$ zeri)
Sia $M$ una superficie compatta orientata con una triangolazione liscia. Esiste un campo vettoriale continuo su $M$ i cui zeri sono i vertici, i punti medi degli spigoli e i centri dei triangoli, con indici $1$, $-1$ e $1$.
:::

::: proof
Siano $\lambda_0, \lambda_1, \lambda_2$ le coordinate baricentriche su un triangolo $T$, e prendi il campo
$$ \lambda_i' = \lambda_i \, (s - \lambda_i) , \qquad s = \lambda_0^2 + \lambda_1^2 + \lambda_2^2 . $$ {#eq:rcur-replicator}
Poiché $\lambda_0 + \lambda_1 + \lambda_2 = 1$, la somma dei tre secondi membri è $0$. Sullo spigolo $\lambda_0 = 0$ si ha $\lambda_0' = 0$. Quindi il campo è tangente allo spigolo lì, e dipende solo da $\lambda_1$ e $\lambda_2$. La triangolazione è un embedding liscio $h_T$ su ogni triangolo chiuso, e due triangoli danno la stessa applicazione su uno spigolo comune. Quindi i campi $dh_T(\lambda')$ coincidono sugli spigoli comuni e formano un campo continuo $X$ su $M$. In uno zero ogni $\lambda_i$ vale $0$ oppure $s$. Quindi tutti i $\lambda_i \ne 0$ sono uguali, e gli zeri sono i punti enunciati nel lemma.

Ora prendi una carta positiva attorno a uno zero, con lo zero in $0$, e scrivi $o$ per un termine $r(x)$ con $r(x)/|x| \to 0$.

*Un vertice.* Sia $\lambda_0 = 1$. Vicino al vertice $\lambda_i' = \lambda_i + o$ per $i = 1, 2$. Con $x = h_T(\lambda)$ ottieni $X = x + o$ su ogni triangolo con quel vertice. Quindi $X$ ruota come il campo $x$, e l'indice è $1$.

*Un centro.* Per $\lambda_i = \frac{1}{3} + \epsilon_i$ si ha $\sum_i \epsilon_i = 0$, $s = \frac{1}{3} + o$ e $\epsilon_i' = -\frac{1}{3} \epsilon_i + o$. Quindi $X = -\frac{1}{3} x + o$, e l'indice è $1$ anche qui.

*Un punto medio.* Sia $t = \lambda_0$ e $q = \frac{1}{2} (\lambda_1 - \lambda_2)$. Allora $s = \frac{1}{2} - t + o$, e
$$ t' = \tfrac{1}{2} t + o , \qquad q' = -\tfrac{1}{2} q + o . $$ {#eq:rcur-saddle}
Scegli la carta in modo che lo spigolo abbia direzione $(1, 0)$ in $0$, con $x = q \, (1, 0) + t \, (a_\pm, b_\pm) + o$ sui due triangoli. Stanno sui due lati dello spigolo, quindi si può prendere $b_+ > 0 > b_-$. Allora
$$ X = \big( {-\tfrac{1}{2}} x_1 + a_\pm t , \; \tfrac{1}{2} x_2 \big) + o , \qquad t = x_2 / b_\pm + o . $$
Sostituisci $a_\pm$ con $\tau a_\pm$ e fai variare $\tau$ da $1$ a $0$. La parte principale si annulla solo in $x = 0$ per ogni $\tau$. Quindi $X$ ha l'indice di $(-x_1, x_2)$, che è $-1$.
:::

::: theorem thm:rcur-gauss-bonnet (Teorema di Gauss-Bonnet per una metrica riemanniana)
Per ogni metrica riemanniana su una superficie compatta $M$
$$ \int_M K \, dA = 2\pi \chi(M) . $$ {#eq:rcur-gauss-bonnet}
:::

::: proof
Se $M$ è orientata, usa tutti e due i lemmi: la somma degli indici è $V - E + F$. Altrimenti, sia $\pi \colon \tilde{M} \to M$ il rivestimento doppio degli orientamenti (@prop:stk-double-cover) con la metrica $\pi^* g$. È compatto e orientato, e $\pi$ è un'isometria locale e due a uno. Quindi $\int_{\tilde{M}} K \, dA = 2 \int_M K \, dA$. Ogni triangolo, spigolo e vertice di $M$ ha esattamente due sollevamenti, quindi $\chi(\tilde{M}) = 2 \chi(M)$.
:::

Quindi $V - E + F$ è lo stesso per tutte le triangolazioni, e $\int K \, dA$ è lo stesso per tutte le metriche. Una superficie con $K > 0$ ovunque ha $\chi > 0$. Una metrica su un toro ha $K = 0$ ovunque, oppure $K$ assume tutti e due i segni.

## Un toro che non entra nello spazio

::: example ex:rcur-torus (Un toro che non è una superficie in $\mathbb{R}^3$)
Sul toro $\mathbb{R}^2 / (2\pi \mathbb{Z})^2$ sia $g = e^{2u} (dx^2 + dy^2)$ con $u = \frac{1}{4} \cos x \cos y$. Per la @prop:rcur-conformal $K \, dA = -\Delta u \, dx \, dy = \frac{1}{2} \cos x \cos y \, dx \, dy$, con il laplaciano della metrica piatta. L'integrale di $|\cos|$ su un periodo è $4$, quindi l'integrale di $|K|$ è $8$. Le parti con $K > 0$ e $K < 0$ danno $+4$ e $-4$ (@fig:rcur-gauss-bonnet).

Una superficie compatta e connessa in $\mathbb{R}^3$ ha una normale esterna unitaria (@thm:stk-jordan-brouwer), e $\int K \, dA \ge 4\pi = 12.566$ sulla sua parte con $K > 0$. Infatti sia $\langle x, v \rangle$ massimo in $x$ per un versore $v$. I punti $x + sv$ con $s > 0$ stanno all'esterno, quindi $v$ è la normale esterna in $x$, e $K \ge 0$ lì. Quindi le normali nei punti con $K \ge 0$ ricoprono $S^2$. L'integrale di $K$ è almeno l'area dell'immagine della normale, e i punti con $K = 0$ danno area $0$ per il @thm:pou-sard. Quindi il nostro toro non è isometrico a nessuna superficie liscia in $\mathbb{R}^3$.
:::

::: figure fig:rcur-gauss-bonnet {fig=g8-rcur-gauss-bonnet width=1.0}
Il toro dell'@ex:rcur-torus. (a) La curvatura $K$ sul quadrato di lato $2\pi$, positiva nelle parti scure e negativa in quelle chiare. (b) L'integrale di $K$ sulla parte con $K > 0$, sulla parte con $K < 0$, e la somma $0$. La linea tratteggiata è $4\pi$, il valore minimo del primo per una superficie compatta liscia in $\mathbb{R}^3$.
:::

::: algorithm alg:rcur-gauss-bonnet (L'integrale di $K$)
In ingresso: una metrica $g$ su un rettangolo di una carta, e un numero $n$.

1. Prendi gli $n^2$ punti medi di una griglia nel rettangolo.
2. In ogni punto calcola $K \sqrt{\det g} = R_{1221} / \sqrt{\det g}$ con l'@alg:rcur-riemann.
3. Restituisci la somma di questi numeri moltiplicata per l'area di una cella.
:::

Questa è la funzione `Total` del pacchetto. Una sfera richiede due dischi, uno da ogni carta stereografica, con coordinate polari in ognuna (`TotalDisc`). Per dieci metriche sul toro la somma è $0$ entro $4 \cdot 10^{-16}$. Per dieci metriche sulla sfera è $12.566371$, che è $4\pi$.

::: check chk:rcur-gauss-bonnet
1. Calcola $\int K \, dA$ per ogni metrica su $\mathbb{R}P^2$.
2. Quali superfici compatte e connesse possono avere una metrica con $K < 0$ ovunque, secondo il teorema?
3. Verifica il @lem:rcur-triangulation-field sulla superficie di un tetraedro: quanti zeri di ogni indice ci sono?
:::
