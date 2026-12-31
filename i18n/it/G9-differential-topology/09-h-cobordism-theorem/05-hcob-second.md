---
title: Dai numeri ai punti
source: content/G9-differential-topology/09-h-cobordism-theorem/05-hcob-second.md
source_hash: "4e70abc1"
translator: agent
reviewed_by: ""
---

Gli elementi della matrice $D_{\lambda+1}$ sono numeri d'intersezione. Se un numero così è $\pm 1$, il trucco di Whitney può rendere uguale a $1$ il numero di punti, e allora i due manici si cancellano a vicenda. Perché ciò avvenga, il livello tra i manici deve essere semplicemente connesso. I manici di indice $1$ richiedono un metodo diverso, perché i lacci li attraversano.

## Livelli semplicemente connessi

::: lemma lem:hcob-levels (I manici di indice medio tengono il livello semplicemente connesso) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $Y$ una varietà di dimensione $n$ con bordo compatto, e incolla un $\lambda$-manico $h$ a $Y$ lungo una componente semplicemente connessa $N$ di $\partial Y$. Sia $2 \leq \lambda \leq n - 3$. Sia $N'$ la nuova componente di bordo e $B \subset N'$ la sfera di cintura. Allora $N' \setminus B$ e $N'$ sono semplicemente connessi.
:::

::: proof
Sia $S = \varphi(S^{\lambda-1} \times 0)$ la sfera di attaccamento. Con l'embedding $c$ dell'@eq:hcob-new-boundary l'applicazione
$$ \varphi(u, \rho w) \mapsto c(\rho u, w) \qquad (0 < \rho < 1 + 2\beta , \ u \in S^{\lambda-1} , \ w \in S^{n-\lambda-1}) $$ {#eq:hcob-complements}
è l'identità per $\rho \geq 1$. Si prolunga quindi con l'identità a un diffeomorfismo da $N \setminus S$ a $N' \setminus B$. La sfera $S$ ha codimensione $n - \lambda \geq 3$ in $N$. Quindi $N \setminus S$ è semplicemente connesso per la parte 2 della @prop:trnv-complement, e quindi anche $N' \setminus B$. La sfera $B$ ha codimensione $\lambda \geq 2$ in $N'$. Quindi $N' \setminus B$ è denso in $N'$, e $N'$ è connesso. Per la parte 1 della stessa proposizione $\pi_1(N' \setminus B) \to \pi_1(N')$ è suriettiva. Quindi $N'$ è semplicemente connesso.
:::

L'@eq:hcob-complements merita una seconda occhiata. Fuori dalle due sfere, una chirurgia non cambia niente.

## Il secondo teorema di cancellazione

::: theorem thm:hcob-second-cancellation (Secondo teorema di cancellazione) {lean="none: Mathlib has no handle decompositions"}
Sia $W$ una varietà compatta di dimensione $n \geq 6$ con $\partial W = V \sqcup V'$, e sia $V$ semplicemente connessa. Prendi una decomposizione ordinata in manici di $W$ relativa a $V$ senza manici di indice $0$ e $1$. Sia $2 \leq \lambda$ e $\lambda + 1 \leq n - 3$, e siano $h_\alpha$ e $h_\beta$ manici degli indici $\lambda$ e $\lambda + 1$ con
$$ S_\beta \cdot B_\alpha = \pm 1 . $$ {#eq:hcob-number-one}
Allora la coppia si cancella: $W$ ammette una decomposizione ordinata relativa a $V$ con un $\lambda$-manico e un $(\lambda+1)$-manico in meno, e con lo stesso numero di manici di ogni altro indice.
:::

::: proof
Le due sfere stanno nel livello $P = N_\lambda$ di dimensione $n - 1 \geq 5$. Poni $M = S_\beta$ e $N = B_\alpha$, con
$$ r = \dim S_\beta = \lambda \geq 2 , \qquad s = \dim B_\alpha = n - \lambda - 1 \geq 3 . $$ {#eq:hcob-second-dimensions}
Possiamo supporre che siano in posizione trasversale. Non essendoci manici di indice $0$ e $1$, si ha $N_1 \cong V$. Incolla i manici degli indici da $2$ a $\lambda$ uno dopo l'altro, con $h_\alpha$ per ultimo. Per il @lem:hcob-levels tutti i livelli sono semplicemente connessi, e $P \setminus B_\alpha$ è semplicemente connesso. In particolare $P$ è orientabile. Quindi la condizione 2 del @thm:hcob-whitney-trick è soddisfatta.

Per il @cor:hcob-whitney-count un'isotopia ambiente $\Phi$ di $P$ trasforma $S_\beta$ in una sfera che incontra $B_\alpha$ in esattamente un punto, in modo trasversale. Componiamo le applicazioni di attaccamento di tutti i $(\lambda+1)$-manici con $\Phi_1$. Le loro immagini restano disgiunte, e per la @prop:hndl-isotopy otteniamo la stessa varietà. Ora il @cor:hcob-remove-pair cancella la coppia.
:::

Il limite superiore su $\lambda$ deriva dalla sfera di cintura. Per $\lambda = n - 3$ essa è una superficie, e il complementare della sfera di attaccamento dovrebbe essere semplicemente connesso. Consideriamo allora il cobordismo dall'altro lato.

## Manici di indice 0 e 1

Per la @prop:hndl-one-zero-handle una $W$ connessa con $V \neq \emptyset \neq V'$ non necessita di manici di indice $0$ e $n$. Un 1-manico $h$ è più difficile. Per cancellarlo serve un 2-manico che passi su $h$ esattamente una volta, e forse non ce n'è nessuno. Allora ne introduciamo uno: una coppia standard degli indici $2$ e $3$ non costa nulla. Il suo 2-manico è attaccato lungo una piccola circonferenza banale. Se questa circonferenza può spostarsi su una circonferenza sopra $h$, allora il 2-manico cancella $h$, e il 3-manico resta, come nella @fig:hcob-trade. Diciamo che $h$ viene *scambiato* con un 3-manico.

::: figure fig:hcob-trade {fig=g9-hcob-trade width=1.0}
Lo scambio, in una figura di dimensione $3$. (a) Un 1-manico $h$ su $V$ e una circonferenza $C$ che lo attraversa una volta. (b) Accanto compare una coppia standard, un 2-manico $k$ su una piccola circonferenza $C_0$ e un 3-manico $k'$. (c) La circonferenza $C_0$ si è spostata su $C$. Ora $h$ e $k$ si cancellano a vicenda, e $k'$ resta.
:::

Bisogna sapere che due circonferenze omotope sono anche isotope. In dimensione $3$ questo è falso, perché esistono i nodi.

::: lemma lem:hcob-circles (Circonferenze omotope sono isotope) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Sia $P$ una varietà senza bordo di dimensione $m \geq 4$, e siano $f_0, f_1 \colon S^1 \to P$ embedding omotopi. Allora sono isotopi.
:::

::: proof
*Piano.* Perturbiamo l'omotopia con una famiglia di piccoli movimenti e contiamo le dimensioni, come nella dimostrazione della @prop:trnv-discs. Le terne (punto, punto, tempo) hanno dimensione $3$, che è minore di $m$.

Sia $P \subseteq \mathbb{R}^K$ con una retrazione $\rho$ come nel @lem:trnv-retraction. Per il @thm:trnv-whitney-approximation esiste un'omotopia liscia $f(z, t)$ uguale a $f_0$ per $t \leq \varepsilon$ e uguale a $f_1$ per $t \geq 1 - \varepsilon$. Sia $\chi(t)$ liscia, positiva su $(\frac\varepsilon2, 1 - \frac\varepsilon2)$ e $0$ altrove. Per piccoli $\mathbf{a}, \mathbf{b}, \mathbf{c} \in \mathbb{R}^K$ poni
$$ F(z, t) = \rho\bigl( f(z, t) + \chi(t) A(z) \bigr) , \qquad A(z) = \mathbf{a} + \mathbf{b} \cos z + \mathbf{c} \sin z , $$ {#eq:hcob-circle-family}
con $z$ come angolo. Considera i tempi con $\chi(t) > 0$. Per $z \neq z'$ i due vettori $A(z)$ e $A(z')$ possono assumere due valori qualsiasi. Quindi l'applicazione $(z, z', t, A) \mapsto (F(z, t), F(z', t))$ è una submersione nei punti con $z \neq z'$. Per la @prop:pou-parametric essa è trasversale alla diagonale di $P \times P$ per quasi ogni $A$ fissato. La diagonale ha codimensione $m > 3$, quindi nessuna di queste coppie ha $F(z, t) = F(z', t)$. Allo stesso modo $A(z)$ e $A'(z)$ possono assumere due valori qualsiasi. Quindi per quasi ogni $A$ l'applicazione $(z, t) \mapsto \partial F/\partial z$ in $TP$ è trasversale alla sezione nulla, la cui codimensione è $m > 2$, e non è mai $0$. Scegli un $A$ che sia buono per tutti e due. Allora $F(\cdot, t)$ è un'immersione iniettiva della circonferenza per ogni $t$. Per i tempi con $\chi(t) = 0$ essa è $f_0$ oppure $f_1$. Quindi $F$ è un'isotopia.
:::

::: proposition prop:hcob-index-0-1 (Manici bassi e alti) {lean="none: Mathlib has no handle decompositions"}
Sia $W$ una varietà compatta semplicemente connessa di dimensione $n \geq 5$ con $\partial W = V \sqcup V'$, dove $V$ e $V'$ sono connesse e non vuote. Allora $W$ ammette una decomposizione ordinata in manici relativa a $V$ in cui tutti gli indici sono compresi tra $2$ e $n - 2$.
:::

::: proof
*Piano.* Prima eliminiamo i manici di indice $0$ e $n$. Poi ogni 1-manico viene scambiato con un 3-manico. Il cobordismo, capovolto, dà lo stesso risultato per i manici di indice $n - 1$.

*Passo 1. La circonferenza.* Per la @prop:hndl-one-zero-handle esiste una decomposizione ordinata senza 0-manici e $n$-manici. Sia $h$ un 1-manico con sfera di cintura $B \cong S^{n-2}$ in $N_1$. Cerchiamo una circonferenza incorporata $C$ in $N_1$ che incontri $B$ in esattamente un punto, in modo trasversale, e che non incontri le circonferenze di attaccamento dei 2-manici.

Prendi le curve $x \mapsto c(x, w)$, $|x| \leq 1 + \beta$, dell'@eq:hcob-new-boundary per $\lambda = 1$. Attraversano $h$, incontrano $B$ una volta e terminano in $V$. Le circonferenze di attaccamento dei 2-manici si proiettano su insiemi di misura $0$ in $S^{n-2}$, poiché $n - 2 \geq 3$ (@thm:pou-sard). Quindi possiamo scegliere $w$ in modo che la curva non le incontri. Uniamo poi i suoi due estremi con un cammino in $V$ che eviti i piedi di tutti gli 1-manici. I piedi sono un numero finito di dischi disgiunti, e $V$ resta connessa senza di essi, poiché $\dim V \geq 2$. Abbiamo una curva chiusa che è un embedding liscio sopra $h$. Come si osserva dopo la dimostrazione della @prop:trnv-discs, una piccola omotopia del cammino in $V$ trasforma tutta la curva in una circonferenza incorporata $C$ che non incontra le circonferenze di attaccamento. Per questo si usa $n - 1 \geq 3$ e la codimensione $n - 2 > 1$ di queste circonferenze. Infine rendiamo le applicazioni di attaccamento dei 2-manici così sottili che le loro immagini non incontrino $C$. Così $C$ sta anche in $N_2$.

*Passo 2. La circonferenza è contraibile in $N_2$.* Guarda $W_{(2)}$ dall'alto. Relativamente a $N_2$ essa ha una decomposizione in manici di indici $n - 2$ e $n - 1$, che sono almeno $3$ (@prop:hndl-dual). Per il @lem:hndl-core essa è, a meno di omotopia, $N_2$ con celle di dimensione almeno $3$. Quindi $N_2$ è connesso, e $\pi_1(N_2) \cong \pi_1(W_{(2)})$ per la @prop:svk-higher-cells. Inoltre $W$ è, a meno di omotopia, $W_{(2)}$ con celle di dimensione almeno $3$. Quindi $\pi_1(W_{(2)}) \cong \pi_1(W) = 1$. Quindi $N_2$ è semplicemente connesso.

*Passo 3. Lo scambio.* Per la @prop:hndl-standard-pair possiamo incollare un 2-manico $k$ e un 3-manico $k'$ a $W_{(2)}$ senza modificare $W_{(2)}$, a meno di un diffeomorfismo che è l'identità vicino a $V$. La circonferenza di attaccamento $C_0$ di $k$ è omotopa a $C$ in $N_2$. Per il @lem:hcob-circles essa è isotopa a $C$. Quindi, dopo un'isotopia, la sfera di attaccamento di $k$ è $C$. Rendi l'applicazione di attaccamento di $k$ sottile. Allora la sua immagine non tocca i 2-manici, e $k$ si attacca a $W_{(1)}$, insieme ai vecchi 2-manici.

Incolla prima $k$. La sua sfera di attaccamento $C$ incontra la sfera di cintura di $h$ in un punto, in modo trasversale. Per il @thm:hcob-first-cancellation tutti e due i manici spariscono. Gli altri manici si attaccano con nuove applicazioni: i 2-manici, poi $k'$, poi i vecchi manici di indice $3$ e superiori. Per il @thm:hndl-rearrangement possiamo ordinarle. Quindi
$$ c_1 \to c_1 - 1 , \qquad c_2 \to c_2 , \qquad c_3 \to c_3 + 1 . $$ {#eq:hcob-trade-numbers}
Dopo lo scambio di $c_1$ non ci sono più 1-manici.

*Passo 4. Dall'alto.* Capovolgi la decomposizione. I suoi manici di indice $1$ relativi a $V'$ sono i vecchi di indice $n - 1$, e non ce ne sono di indice $0$ e $n$. I Passi da 1 a 3 li scambiano con manici di indice $3$ relativi a $V'$, cioè di indice $n - 3$ relativi a $V$. Poiché $n - 3 \geq 2$, non compare nessun nuovo manico di indice $1$ o $0$.
:::

L'ipotesi $\pi_1(W) = 1$ entra in gioco solo nel Passo 2. Rende $C$ contraibile, ed è proprio ciò che un complesso di catene non può rilevare.

::: pitfall pit:hcob-framing-of-trade (Nessun problema di framing)
Il 2-manico $k$ arriva su $C$ con un certo framing, e non sappiamo quale sia. In dimensione $4$ un framing così è un intero, e decide la varietà. Per la cancellazione non importa: il @thm:hcob-first-cancellation non ha alcuna condizione su di esso. Il framing compare nella sfera di attaccamento di $k'$, che dopo lo scambio può apparire complicata.
:::

::: check chk:hcob-second
1. Sia $n = 6$. Per quali $\lambda$ si applica il @thm:hcob-second-cancellation?
2. Quale parte del @lem:hcob-levels non vale per $\lambda = n - 2$? Dai un esempio con $n = 4$.
3. In dimensione $n = 4$ due passi della dimostrazione della @prop:hcob-index-0-1 non funzionano. Quali?
4. Come cambiano i numeri dei manici in uno scambio, e che cosa succede a $\sum (-1)^\lambda c_\lambda$?
:::
