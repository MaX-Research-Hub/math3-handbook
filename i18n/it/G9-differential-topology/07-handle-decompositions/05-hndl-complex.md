---
title: Il complesso di catene
source: content/G9-differential-topology/07-handle-decompositions/05-hndl-complex.md
source_hash: "f434e6ef"
translator: agent
reviewed_by: ""
---

Sia $W$ una $n$-varietà compatta con $\partial W = V \sqcup V'$, con una decomposizione ordinata come nel @thm:hndl-rearrangement. Quante volte un $(\lambda+1)$-manico scorre sopra un $\lambda$-manico? La sua sfera di attaccamento $S_\beta$ e la sfera di cintura $B_\alpha$ stanno in $N_\lambda$, e le loro dimensioni $\lambda$ e $n - \lambda - 1$ sommano a $\dim N_\lambda$. Quindi contiamo gli incroci con segno.

## L'operatore di bordo

Orientiamo l'anima $D^\lambda$ di ogni manico, con qualsiasi scelta. Questo dà due orientazioni. La sfera di attaccamento è il bordo dell'anima e prende l'orientazione del bordo. Il fibrato normale della sfera di cintura $B_\alpha$ in $N_\lambda$ è $T D^\lambda$ lungo $B_\alpha = 0 \times S^{n-\lambda-1}$, e prende l'orientazione dell'anima. Quindi il numero di intersezione orientato $S_\beta \cdot B_\alpha$ della @def:oint-intersection-number è definito, e $W$ non deve essere orientabile.

::: definition def:hndl-complex (Complesso di catene del manico) {lean="none: Mathlib has no handle decompositions"}
Il **complesso di catene del manico** della decomposizione consiste nei gruppi e nelle applicazioni
$$ C_\lambda = H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}) , \qquad d \colon H_{\lambda+1}(W_{(\lambda+1)}, W_{(\lambda)}) \xrightarrow{\partial} H_\lambda(W_{(\lambda)}) \to H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}) . $$ {#eq:hndl-complex}
:::

Come nella @def:cell-cellular-complex otteniamo $d \circ d = 0$, poiché due applicazioni di una successione esatta si susseguono in questa composizione. Per dare una base scegli generatori $\iota_\lambda$ di $H_\lambda(D^\lambda, S^{\lambda-1})$, uno dopo l'altro. Sia $\iota_0$ il punto. Se $\iota_\lambda$ è scelto, scegli $\iota_{\lambda+1}$ tale che $\partial \iota_{\lambda+1}$ dia in ogni punto di $S^\lambda$ la classe locale che $\iota_\lambda$ dà in una carta positiva della sfera orientata $S^\lambda = \partial D^{\lambda+1}$. Per $\lambda = 0$ questo significa $\partial\iota_1 = [1] - [-1]$. L'anima di un manico $h_\alpha$ e la sua orientazione definiscono una classe $e_\alpha \in C_\lambda$, l'immagine di $\iota_\lambda$. Scrivi $[S_\beta] = \partial e_\beta$ per la classe della sfera di attaccamento.

::: theorem thm:hndl-boundary-operator (L'operatore di bordo) {lean="none: Mathlib has no handle decompositions"}
1. $C_\lambda$ è un gruppo abeliano libero con base $e_\alpha$, un elemento per ogni $\lambda$-manico.
2. Per ogni manico $(\lambda+1)$ $h_\beta$
$$ d e_\beta = \sum_{\alpha} (S_\beta \cdot B_\alpha) \, e_\alpha , $$ {#eq:hndl-boundary-operator}
dove la somma è sul $\lambda$-manico.
3. $H_k(C) \cong H_k(W, V)$ per ogni $k$. Per ogni gruppo abeliano $G$ il complesso $C \otimes G$ ha omologia $H_k(W, V; G)$.
:::

::: proof
*Parte 1.* Per il @lem:hndl-core la coppia $(W_{(\lambda)}, W_{(\lambda-1)})$ è a meno di una deformazione $W_{(\lambda-1)}$ con una $\lambda$-cella per ogni $\lambda$-manico. La dimostrazione della parte 1 del @lem:cell-skeleta usa solo questo, quindi $H_k(W_{(\lambda)}, W_{(\lambda-1)})$ è libero sugli $e_\alpha$ per $k = \lambda$ e $0$ per $k \neq \lambda$.

*Parte 2.* Per il manico $\lambda$ $h_\alpha$ sia
$$ c_\alpha \colon W_{(\lambda)} \to D^\lambda / S^{\lambda-1} , \qquad c_\alpha(x, y) = x \ \text{ su } h_\alpha , $$ {#eq:hndl-collapse}
e sia $c_\alpha$ che manda tutto il resto al punto base $S^{\lambda-1}/S^{\lambda-1}$. Questa è continua, poiché i punti di $h_\alpha$ che stanno anche in un'altra parte hanno $|x| = 1$. L'applicazione $c_\alpha$ manda $W_{(\lambda-1)}$ al punto base, $e_\alpha$ alla classe di $\iota_\lambda$, e tutti gli altri $e_{\alpha'}$ a $0$. Per definizione $d e_\beta$ è l'immagine di $[S_\beta]$. Quindi il suo coefficiente in $e_\alpha$ è il coefficiente di $(c_\alpha|_{S_\beta})_* [S_\beta]$ nella classe di $\iota_\lambda$.

Sia $\lambda \geq 1$. Allora $S_\beta$ e $D^\lambda/S^{\lambda-1}$ sono sfere di dimensione $\lambda$, e il coefficiente è il grado di $c_\alpha|_{S_\beta}$. Possiamo muovere $S_\beta$ con una piccola isotopia finché è trasversale a $B_\alpha$. Questo non cambia né il grado né il numero di intersezione. I punti di $S_\beta$ sopra $0 \in D^\lambda$ sono i punti di $S_\beta \cap B_\alpha$. In un tale punto $p$ la derivata di $x|_{S_\beta}$ è l'applicazione $T_pS_\beta \to T_pN_\lambda \to T_pN_\lambda/T_pB_\alpha = T_0D^\lambda$. Per la trasversalità è un isomorfismo. Il punto ha segno $+1$ in $S_\beta \cdot B_\alpha$ esattamente se questo isomorfismo conserva l'orientazione. Per la scelta dei generatori il grado locale di $c_\alpha|_{S_\beta}$ in $p$ è allora $+1$, e nell'altro caso $-1$. Per il @lem:cell-local-sum il grado è la somma, cioè $S_\beta \cdot B_\alpha$.

Sia $\lambda = 0$. Allora $B_\alpha$ è tutta la sfera di bordo della palla $h_\alpha$, e $[S_\beta] = [\varphi(1, 0)] - [\varphi(-1, 0)]$. Quindi il coefficiente è $+1$ se l'1-manico termina in questa palla, $-1$ se inizia lì, e $0$ se fa tutte e due le cose o nessuna delle due. Questo è $S_\beta \cdot B_\alpha$, poiché i punti $\pm 1$ di $S^0 = \partial D^1$ hanno i segni $\pm 1$. Qui l'anima di $h_\alpha$, che è un punto, ha segno $+$. Con il segno $-$ cambiano sia $e_\alpha$ sia l'orientazione dello spazio normale di $B_\alpha$, e la formula resta valida.

*Parte 3.* L'insieme $W_{(-1)} = V \times [0, 1]$ si retrae su $V$. Dalle successioni delle terne $(W_{(\lambda)}, W_{(\lambda-1)}, V)$ e dai valori nella parte 1 otteniamo per induzione $H_k(W_{(\lambda)}, V) = 0$ per $k > \lambda$, e $H_k(W_{(\lambda)}, V) \cong H_k(W, V)$ per $k < \lambda$. La dimostrazione del @thm:cell-cellular-singular usa solo questi fatti. Leggila con $(W_{(\lambda)}, V)$ al posto di $X^\lambda$. Con coefficienti $G$ i gruppi sono $H_\lambda(W_{(\lambda)}, W_{(\lambda-1)}; G) = C_\lambda \otimes G$, e la stessa dimostrazione funziona.
:::

In dimensione $3$ e per $\lambda = 1$ possiamo disegnare i numeri $S_\beta \cdot B_\alpha$ come incroci di curve su una superficie, come nella @fig:hndl-matrix.

::: figure fig:hndl-matrix {fig=g9-hndl-matrix width=0.95}
La superficie $N_1$, che limita una palla con due aste, aperta lungo le circonferenze di cintura $B_1$ e $B_2$. Il risultato è una sfera con quattro buchi, due per ogni circonferenza di cintura, disegnata come un piano. I punti con lo stesso numero sono incollati. La circonferenza di attaccamento $S$ di una piastra attraversa $B_1$ tre volte, con i segni $+$, $+$, $-$, e $B_2$ una volta con segno $-$. Quindi la piastra ha $d e = e_1 - e_2$.
:::

Quindi la matrice $D_{\lambda+1}$ di $d \colon C_{\lambda+1} \to C_\lambda$ ha una riga per ogni $\lambda$-manico e una colonna per ogni $(\lambda+1)$-manico, e i suoi elementi sono i numeri $S_\beta \cdot B_\alpha$. Una nuova orientazione di un'anima cambia il segno di una riga e di una colonna in due matrici vicine.

::: example ex:hndl-projective-plane (Il piano proiettivo)
$\mathbb{R}P^2$ è un disco, una striscia con un mezzo giro e un coperchio. La striscia inizia e finisce nello stesso disco, quindi $D_1 = (0)$. La circonferenza di attaccamento del coperchio è il bordo del nastro di Möbius. La sfera di cintura della striscia consiste nei due punti $(0, 1)$ e $(0, -1)$, con la direzione normale $\partial/\partial x$. Il bordo corre lungo il lato $y = 1$ nella direzione di $x$, poi lungo il disco, e a causa del mezzo giro ritorna all'estremità $x = -1$, dove è iniziato. Quindi corre lungo $y = -1$ anch'esso nella direzione di $x$. Tutti e due i punti hanno segno $+1$, e $D_2 = (2)$. Otteniamo $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$ e $H_2 = 0$. Modulo $2$ tutte e due le matrici sono $0$, in accordo con l'@ex:mrse-rpn.

Per una striscia diritta il bordo sul lato $y = -1$ corre contro $x$. Quindi ci sono due bordi e due coperchi, con $D_2 = \begin{pmatrix} 1 & -1 \end{pmatrix}$, $H_1 = 0$ e $H_2 = \mathbb{Z}$, come per la sfera.
:::

::: example ex:hndl-lens-matrices (Spazi lenticolari)
Sia $V_1$ il toro solido, uno 0-manico con un 1-manico. La sua circonferenza di cintura è un meridiano $B$ del toro $\partial V_1$. Sia $p \geq 1$ e sia $S$ una curva su questo toro che si avvolge $p$ volte lungo il toro solido e $q$ volte attorno al meridiano, con $q$ primo rispetto a $p$. Come curva retta sul toro attraversa $B$ esattamente $p$ volte, sempre nella stessa direzione. Attacca un 2-manico lungo $S$. Il bordo del risultato è il toro, aperto lungo $S$ e chiuso con due dischi, ed è una sfera. Un 3-manico lo chiude. Il 2-manico e il 3-manico formano un secondo toro solido il cui meridiano è $S$. Quindi per l'@ex:tubn-solid-tori la varietà chiusa è $S^3$ per $p = 1$ e lo spazio lenticolare $L(p, q)$ per $p \geq 2$. Le matrici sono
$$ D_1 = (0) , \qquad D_2 = (p) , \qquad D_3 = (0) . $$ {#eq:hndl-lens-matrices}
La sfera $S_\beta$ del 3-manico scorre su tutti e due i lati della piastra, in direzioni opposte, quindi $D_3 = 0$. Quindi l'omologia è $\mathbb{Z}$, $\mathbb{Z}/p$, $0$, $\mathbb{Z}$. Le matrici non vedono $q$.
:::

## La dualità dal disegno

Capovolgi la decomposizione (@prop:hndl-dual). Le sfere di attaccamento e le sfere di cintura cambiano il loro ruolo. Quindi i numeri $S_\beta \cdot B_\alpha$ sono anche gli elementi delle matrici duali, a meno di segni e con righe e colonne scambiate. Questa è la ragione della dualità di Poincaré, e dà una dimostrazione.

::: theorem thm:hndl-duality (Dualità per un cobordismo) {lean="none: Mathlib has no Poincaré duality for manifolds"}
Sia $W$ una $n$-varietà compatta con $\partial W = V \sqcup V'$. Se $W$ è orientata, allora
$$ H_k(W, V) \cong H^{n-k}(W, V') , \qquad H^k(W, V) \cong H_{n-k}(W, V') $$ {#eq:hndl-duality}
per ogni $k$. Senza orientazione vale lo stesso con coefficienti in $\mathbb{Z}/2$.
:::

::: proof
Sia $W$ orientata. Prendi una decomposizione ordinata relativa a $V$ con le matrici $D_{\lambda+1}$ nelle basi $e_\alpha$. La decomposizione duale relativa a $V'$ ha i coanima del manico come anima. Orienta ogni coanima in modo che l'orientazione dell'anima, seguita da quella della coanima, sia l'orientazione di $W$ sul manico. Sia $C^*$ il complesso di catene della decomposizione duale ed $e_\alpha^*$ la sua base. Se $h_\alpha$ ha indice $\lambda$, allora $e_\alpha^*$ sta in $C^*_{n-\lambda}$.

*I segni.* Sia $p$ un incrocio di $S_\beta$ e $B_\alpha$ in $N_\lambda$. Sia $\mathbf{s}$ una base positiva di $T_pS_\beta$ e $\mathbf{b}$ una base positiva di $T_pB_\alpha$, dove $B_\alpha$ è orientata come bordo della coanima. Sia $\mathbf{u}$ un vettore che punta in alto, da $W_{(\lambda)}$ verso il $(\lambda+1)$-manico. L'incrocio conta in $D_{\lambda+1}$ con segno $\varepsilon$ e nella matrice duale con segno $\varepsilon^*$.

- Guarda dal basso, da $h_\alpha$. Lungo l'anima $\mathbf{s}$ ha orientazione $\varepsilon$. Una base positiva della coanima è $(\mathbf{u}, \mathbf{b})$, poiché $\mathbf{u}$ punta fuori da $h_\alpha$. Quindi $(\mathbf{s}, \mathbf{u}, \mathbf{b})$ ha orientazione $\varepsilon$ in $W$.
- Guarda dall'alto, da $h_\beta$. La direzione esterna della sua anima in $p$ è $-\mathbf{u}$, quindi $(-\mathbf{u}, \mathbf{s})$ è una base positiva dell'anima. Lungo la coanima di $h_\beta$ la base $\mathbf{b}$ ha orientazione $\varepsilon^*$. Quindi $(-\mathbf{u}, \mathbf{s}, \mathbf{b})$ ha orientazione $\varepsilon^*$ in $W$.

Per portare $\mathbf{u}$ oltre i $\lambda$ vettori di $\mathbf{s}$ si ottiene il fattore $(-1)^\lambda$, e il segno di $\mathbf{u}$ ancora una volta. Quindi
$$ \varepsilon^* = (-1)^{\lambda+1} \varepsilon , \qquad D^*_{n-\lambda} = (-1)^{\lambda+1} D_{\lambda+1}^{\mathsf{T}} , $$ {#eq:hndl-dual-matrix}
dove $D^*_{n-\lambda}$ è la matrice di $d^* \colon C^*_{n-\lambda} \to C^*_{n-\lambda-1}$.

*L'isomorfismo.* Il complesso di cocatene $\operatorname{Hom}(C, \mathbb{Z})$ ha in grado $\lambda$ la base duale $e_\alpha^\vee$, e la sua applicazione $\delta$ da grado $\lambda$ a $\lambda + 1$ ha matrice $D_{\lambda+1}^{\mathsf{T}}$. Definisci i segni con $\theta_0 = 1$ e $\theta_{\lambda+1} = (-1)^{\lambda+1} \theta_\lambda$, e
$$ T \colon \operatorname{Hom}(C_\lambda, \mathbb{Z}) \to C^*_{n-\lambda} , \qquad T(e_\alpha^\vee) = \theta_\lambda \, e_\alpha^* . $$
Allora $d^* T = T \delta$ per l'@eq:hndl-dual-matrix. Quindi $T$ è un isomorfismo di complessi, e
$$ H^\lambda(\operatorname{Hom}(C, \mathbb{Z})) \cong H_{n-\lambda}(C^*) \cong H_{n-\lambda}(W, V') . $$
Il gruppo a sinistra è $H^\lambda(W, V)$. Per il @thm:coh-uct tutti e due sono $\operatorname{Hom}(H, \mathbb{Z}) \oplus \operatorname{Ext}(H', \mathbb{Z})$ con $H \cong H_\lambda(W, V)$ e $H' \cong H_{\lambda-1}(W, V)$, per la parte 3 del @thm:hndl-boundary-operator. Questo è il secondo isomorfismo dell'@eq:hndl-duality con $k = \lambda$. Il primo è il secondo con $V'$ al posto di $V$ e $n - k$ al posto di $k$.

*Modulo $2$.* La stessa dimostrazione funziona senza segni e senza orientazioni. Nel @thm:coh-uct sostituiamo $\mathbb{Z}$ con il campo $\mathbb{Z}/2$: la coomologia di $\operatorname{Hom}(C \otimes \mathbb{Z}/2, \mathbb{Z}/2)$ è lo spazio duale dell'omologia di $C \otimes \mathbb{Z}/2$, e lo stesso vale per $H^\lambda(W, V; \mathbb{Z}/2)$.
:::

Una conseguenza non richiede omologia. Prendi $V = \emptyset$. Per l'@eq:hndl-euler, per la decomposizione con $c_\lambda$ manici di indice $\lambda$ e per quella duale,
$$ \chi(W) = \sum_\lambda (-1)^\lambda c_\lambda , \qquad \chi(W) = \chi(\partial W) + \sum_\lambda (-1)^{n-\lambda} c_\lambda . $$ {#eq:hndl-euler-boundary}
Quindi $\chi(\partial W) = 2\chi(W)$ per $n$ dispari. Per $n$ pari il bordo ha dimensione dispari, e $\chi(\partial W) = 0$ per la @prop:pdual-odd-euler. Quindi la caratteristica di Eulero di un bordo è sempre pari, e né $\mathbb{R}P^2$ né $\mathbb{C}P^2$ è il bordo di una varietà compatta.

## La forma di una varietà con bordo

Sia $W$ una varietà compatta orientata di dimensione $4k$, $k \geq 1$. Una $W$ chiusa ha la forma di intersezione della @def:pdual-intersection-form. Abbiamo bisogno della forma anche se $W$ ha un bordo. Un collare dà insiemi compatti $K \subset \operatorname{int} W$ tali che $W$ meno $K$ sia un collare aperto di $\partial W$. Per l'escissione e l'omotopia $H_m(\operatorname{int} W, \operatorname{int} W \setminus K) \cong H_m(W, \partial W)$, e lo stesso vale per la coomologia. Quindi la classe $\mu_K$ dell'orientazione dà una classe $[W, \partial W] \in H_{4k}(W, \partial W)$. Questi insiemi $K$ sono cofinali tra i compatti, quindi $H^m_c(\operatorname{int} W) \cong H^m(W, \partial W)$, e il @thm:pdual-duality dice che
$$ D \colon H^m(W, \partial W) \to H_{4k-m}(W) , \qquad D(a) = a \frown [W, \partial W] , $$ {#eq:hndl-lefschetz}
è un isomorfismo per ogni $m$.

::: definition def:hndl-form-boundary (Forma e segnatura con bordo) {lean="none: Mathlib has no fundamental class of a manifold"}
Sia $W$ una $4k$-varietà compatta orientata, $k \geq 1$. La sua *forma di intersezione* è
$$ Q_W \colon H^{2k}(W, \partial W) \times H^{2k}(W, \partial W) \to \mathbb{Z} , \qquad Q_W(a, b) = \langle a \smile b, [W, \partial W] \rangle . $$ {#eq:hndl-form}
Il suo *radicale* è l'insieme di tutti gli $a$ con $Q_W(a, b) = 0$ per ogni $b$. Su $\mathbb{R}$ la forma induce una forma simmetrica non degenere sul quoziente per il radicale, e la *segnatura* è il numero $\sigma(W) = n_+ - n_-$, dove $(n_+, n_-)$ è la segnatura di questa forma (@def:form-signature).
:::

::: proposition prop:hndl-radical (Quando la forma è non degenere?) {lean="none: Mathlib has no fundamental class of a manifold"}
Sia $j^* \colon H^{2k}(W, \partial W) \to H^{2k}(W)$ l'applicazione della coppia, per una $4k$-varietà compatta orientata $W$ con $k \geq 1$.

1. $Q_W$ è simmetrica, e $Q_W(a, b) = \langle j^*a, D(b) \rangle$. Il suo radicale consiste degli $a$ per cui $j^*a$ è un elemento di torsione. Il rango di $Q_W$ è il rango di $j^*$.
2. Se $W$ è chiusa, o se ogni componente di $\partial W$ ha l'omologia di $S^{4k-1}$, allora $Q_W$ è unimodulare su $H^{2k}(W, \partial W)$ modulo torsione: la sua matrice in una base ha determinante $\pm 1$.
:::

::: proof
*Parte 1.* Tutte e due le classi hanno grado pari, quindi $a \smile b = b \smile a$ (@thm:cup-commutative). Per la parte 2 della @prop:pdual-cap-cup, per la coppia, $\langle b \smile a, [W, \partial W] \rangle = \langle j^*a, b \frown [W, \partial W] \rangle$. Per l'@eq:hndl-lefschetz l'elemento $D(b)$ percorre tutto $H_{2k}(W)$. Quindi $a$ è nel radicale esattamente se $j^*a$ ha valore $0$ su tutto $H_{2k}(W)$. Per il @thm:coh-uct le classi con questa proprietà formano $\operatorname{Ext}(H_{2k-1}(W), \mathbb{Z})$, che è il sottogruppo di torsione di $H^{2k}(W)$. Il rango della forma è il rango del gruppo meno il rango del radicale.

*Parte 2.* La successione esatta della coppia contiene
$$ H^{2k-1}(\partial W) \to H^{2k}(W, \partial W) \xrightarrow{j^*} H^{2k}(W) \to H^{2k}(\partial W) . $$
Se $W$ è chiusa, i gruppi esterni sono $0$. Altrimenti sono $0$ poiché $0 < 2k - 1$ e $2k < 4k - 1$. Quindi $j^*$ è un isomorfismo. Modulo torsione, la valutazione è un isomorfismo da $H^{2k}(W)$ a $\operatorname{Hom}(H_{2k}(W), \mathbb{Z})$, e $D$ è un isomorfismo da $H^{2k}(W, \partial W)$ a $H_{2k}(W)$. Quindi $a \mapsto Q_W(a, \cdot)$ è un isomorfismo dal gruppo modulo torsione al suo duale, e la matrice è invertibile su $\mathbb{Z}$.
:::

::: check chk:hndl-complex
1. Calcola l'omologia della bottiglia di Klein a partire da un disco, due strisce con un mezzo giro e un coperchio.
2. Perché non è necessaria un'orientazione di $W$ nell'@eq:hndl-boundary-operator?
3. Quale matrice ha gli elementi $S_\beta \cdot B_\alpha$ se si guarda dall'alto, e qual è il suo segno per $n = 3$ e $\lambda = 1$?
4. Una 4-varietà compatta orientata $W$ ha uno 0-manico e un 2-manico. Quanto valgono $H_2(W)$ e $H_1(W, \partial W)$?
5. Il bordo di una 5-varietà compatta può essere $S^4 \sqcup \mathbb{C}P^2$?
:::
