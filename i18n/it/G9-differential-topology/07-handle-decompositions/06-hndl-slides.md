---
title: Scorrimenti
source: content/G9-differential-topology/07-handle-decompositions/06-hndl-slides.md
source_hash: "72c19e90"
translator: agent
reviewed_by: ""
---

Un'isotopia dell'applicazione di attaccamento non cambia la varietà (@prop:hndl-isotopy). La sfera di attaccamento di un manico può anche spostarsi sopra un altro manico dello stesso indice e scendere dall'altra parte. Questo è uno scorrimento. In termini di matrici aggiunge una colonna a un'altra.

## Che cosa fa uno scorrimento

Usiamo una decomposizione ordinata con i $\lambda$-manici $h_1, \dots, h_c$, $\lambda \geq 1$, attaccati contemporaneamente al bordo superiore di $W_{(\lambda-1)}$ con le applicazioni $\varphi_1, \dots, \varphi_c$. Fissa $i$. Sia $Y$ l'insieme $W_{(\lambda-1)}$ con tutti i $\lambda$-manici tranne $h_i$, e sia $N$ il bordo superiore di $Y$. Contiene le sfere di cintura $B_j$ per $j \neq i$. Sia $\varphi_i^r$, $0 \leq r \leq 1$, un'isotopia di applicazioni di attaccamento in $N$ che parte da $\varphi_i$ e termina con un'applicazione $\varphi_i'$ la cui immagine non incontra gli altri manici. La *traccia* della sfera di attaccamento è
$$ F \colon [0, 1] \times S^{\lambda-1} \to N , \qquad F(r, u) = \varphi_i^r(u, 0) . $$ {#eq:hndl-track}
Agli estremi essa non incontra le sfere di cintura. Quindi i numeri $m_j = I(F, B_j)$ sono ben definiti, con l'orientazione prodotto di $[0, 1] \times S^{\lambda-1}$, e le omotopie che fissano gli estremi non li cambiano.

::: definition def:hndl-slide (Scorrimento di un manico) {lean="none: Mathlib has no handle decompositions"}
Supponi che la traccia intersechi la sfera di cintura $B_j$ in esattamente un punto, in modo trasversale, e nessuna altra sfera di cintura. Allora diciamo che il manico $h_i'$ con applicazione di attaccamento $\varphi_i'$ deriva da $h_i$ con uno **scorrimento di un manico** sopra $h_j$. Il suo *segno* è $m_j = \pm 1$.
:::

La @fig:hndl-slide mostra il caso $\lambda = 1$ in dimensione $2$. La sfera di attaccamento di $h_i$ è una coppia di punti, e uno di essi si muove.

::: figure fig:hndl-slide {fig=g9-hndl-slide width=1.0}
Uno scorrimento su una superficie. (a) Due strisce $h_i$ e $h_j$ su un disco. (b) Un estremo di $h_i$ si sposta verso l'alto lungo il bordo di $h_j$. Attraversa la sfera di cintura di $h_j$, che è fatta dei due punti al centro dei suoi bordi. (c) L'estremo scende accanto all'altro piede di $h_j$.
:::

In generale $\varphi_i'$ ha l'aspetto seguente. Pochi istanti prima dell'attraversamento un piccolo disco della sfera $S_i$ si trova vicino al centro di una fibra $D^\lambda \times w_0$ di $h_j$, su un lato di essa. Dopo l'attraversamento lo spingiamo fuori dal manico nella direzione radiale, come nella dimostrazione del @thm:hndl-rearrangement. Allora esso copre la sfera $S^{\lambda-1} \times w_0$, tranne un piccolo disco. Quindi $S_i'$ è $S_i$, unita con un tubo sottile a una copia parallela di $S_j$.

::: proposition prop:hndl-slide (Gli scorrimenti sono operazioni sulle colonne) {lean="none: Mathlib has no handle decompositions"}
Nella situazione precedente, sia $E_{ji}$ la matrice con l'elemento $1$ nella riga $j$ e nella colonna $i$ e $0$ altrove, e sia
$$ P = I + \sum_{j \neq i} m_j E_{ji} . $$ {#eq:hndl-slide-matrix}

1. $W_{(\lambda)}$ è diffeomorfa alla varietà $W_{(\lambda)}'$ con $h_i'$ al posto di $h_i$. Il diffeomorfismo è l'identità su $h_i \to h_i'$ e all'esterno di un intorno di $N$. I manici successivi sono attaccati a $W_{(\lambda)}'$ con le applicazioni che corrispondono a quelle originali, e il risultato è $W$.
2. Le matrici della nuova decomposizione sono
$$ D_\lambda' = D_\lambda P , \qquad D_{\lambda+1}' = P^{-1} D_{\lambda+1} , $$ {#eq:hndl-slide-action}
e le altre non cambiano. Quindi la colonna $i$ di $D_\lambda$ diventa la colonna $i$ più $\sum_j m_j \cdot$ colonna $j$, e per ogni $j \neq i$ la riga $j$ di $D_{\lambda+1}$ diventa la riga $j$ meno $m_j \cdot$ riga $i$.
3. Sia $\gamma$ un arco incorporato in $N$ che inizia su $S_i$, termina su $B_j$, non incontra $S_i$ né le sfere di cintura in nessun altro punto, e non è tangente a $S_i$ e $B_j$ nei suoi estremi. Allora esiste uno scorrimento di $h_i$ sopra $h_j$ lungo $\gamma$. Per $2 \leq \lambda \leq n - 2$ tutti e due i segni sono possibili, ed esiste un tale arco se $S_i$ e $B_j$ stanno nella stessa componente connessa di $N$.
:::

::: proof
*Parte 1.* Per il @thm:tubn-isotopy-extension esiste un'isotopia ambiente $\Psi_r$ di $N$ con $\varphi_i^r = \Psi_r \circ \varphi_i$. Con un collare $\kappa$ di $N$ in $Y$ e una funzione liscia $\chi$ uguale a $1$ vicino a $0$ e uguale a $0$ per $s \geq \delta$, sia
$$ \alpha(\kappa(p, s)) = \kappa(\Psi_{\chi(s)}(p), s) \ \text{ su } Y , \qquad \alpha = \mathrm{id} \colon h_i \to h_i' . $$
Per il @lem:hndl-side questo è un diffeomorfismo $\alpha \colon Y \cup h_i \to Y \cup h_i'$. Se $\psi$ è l'applicazione di attaccamento di un manico successivo, lo attacchiamo a $W_{(\lambda)}'$ con $\alpha \circ \psi$.

*Parte 2, la matrice $D_\lambda$.* La traccia è un'omotopia in $Y$. Definisce una classe $[F]$ in $H_\lambda(Y, W_{(\lambda-1)})$ dopo aver spinto i suoi estremi in $W_{(\lambda-1)}$, e il suo bordo è $[S_i'] - [S_i]$, poiché $1$ è il punto finale e $0$ quello iniziale di $[0, 1]$. Il gruppo ha base $e_j$, $j \neq i$. Come nella dimostrazione del @thm:hndl-boundary-operator, il coefficiente di $e_j$ è il grado di $c_j \circ F$, dove $c_j$ contrae a un punto tutto ciò che sta fuori da $h_j$, e questo è $I(F, B_j) = m_j$. Quindi $[F] = \sum_j m_j e_j$, e in $H_{\lambda-1}(W_{(\lambda-1)})$
$$ [S_i'] = [S_i] + \sum_{j \neq i} m_j [S_j] . $$ {#eq:hndl-slide-class}
Le immagini di queste classi in $C_{\lambda-1}$ sono le colonne di $D_\lambda'$ e $D_\lambda$.

*Parte 2, la matrice $D_{\lambda+1}$.* Confrontiamo $\alpha$ con un'applicazione che non muove $Y$. Sia $g \colon Y \cup h_i \to Y \cup h_i'$ l'identità su $Y$ e su $h_i$
$$ g(x, y) = (2x, y) \in h_i' \ \text{ per } |x| \leq \tfrac12 , \qquad g(x, y) = \varphi_i^{2 - 2|x|}\bigl( \tfrac{x}{|x|}, y \bigr) \in N \ \text{ per } |x| \geq \tfrac12 . $$ {#eq:hndl-slide-map}
Tutte e due le formule coincidono per $|x| = \frac12$ e per $|x| = 1$ ottieni $\varphi_i$. Le applicazioni $g$ e $\alpha$ sono omotope. Per $a \in [0, 1]$ usa $\kappa(p, s) \mapsto \kappa(\Psi_{a\chi(s)}(p), s)$ su $Y$. Su $h_i$ si manda la parte interna, con $|x| \leq \frac{1+a}{2}$, in $h_i'$ con una variazione del raggio, e il resto con $\varphi_i^{r}$ con $r$ che passa da $1$ ad $a$. Per $a = 0$ ottieni $g$ e per $a = 1$ ottieni $\alpha$.

Quindi $\alpha$ e $g$ inducono le stesse applicazioni in omologia. L'applicazione $g$ manda $W_{(\lambda-1)}$ in sé, $e_j$ in $e_j$ per $j \neq i$, e $e_i$ nella classe della nuova anima insieme alla traccia, percorsa all'indietro. Quindi $g_* e_i = e_i' - \sum_j m_j e_j$. La matrice di $g_*$ nelle due basi è $P^{-1}$. Se $S_\beta$ è la sfera di attaccamento di un $(\lambda+1)$-manico, quella nuova è $\alpha(S_\beta)$. La sua classe in $C_\lambda' = H_\lambda(W_{(\lambda)}', W_{(\lambda-1)})$ è $g_*$ della classe vecchia. Questa è l'affermazione per $D_{\lambda+1}'$.

*Parte 3.* Scegli un tubo di $\gamma$, cioè coordinate $(t, v, w) \in \mathbb{R} \times \mathbb{R}^{\lambda-1} \times \mathbb{R}^{n-\lambda-1}$ vicino a $\gamma$ con $|v|, |w| < 3$ e
$$ \gamma = \{ (t, 0, 0) : 0 \leq t \leq 1 \} , \qquad S_i = \{ t = 0, w = 0 \} , \qquad B_j = \{ t = 1, v = 0 \} . $$ {#eq:hndl-finger-chart}
Un tale tubo esiste: il fibrato normale dell'arco è banale, e ai suoi estremi possiamo imporre un riferimento tale che $v$ appartenga a $S_i$ e $w$ a $B_j$. Sia $\chi \colon [0, \infty) \to [0, 1]$ una funzione liscia con $\chi(0) = 1$, $\chi(a) < 1$ per $a > 0$ e $\chi(a) = 0$ per $a \geq 1$. L'isotopia
$$ (0, v, 0) \mapsto (\tfrac32 r \chi(|v|^2), v, 0) , \qquad 0 \leq r \leq 1 , $$ {#eq:hndl-finger}
di $S_i$ incontra $B_j$ solo per $v = 0$ e $r = \frac23$. La velocità in quel punto è $\partial/\partial t$, e le direzioni $v$ sono tangenti alla sfera mobile, quindi l'attraversamento è trasversale. Per il @thm:tubn-isotopy-extension l'isotopia si prolunga a $\varphi_i$. Alla fine la sfera non incontra le sfere di cintura. Come nella dimostrazione del @thm:hndl-rearrangement rendiamo l'applicazione di attaccamento sottile e la spingiamo fuori da tutti i manici $h_j$ senza attraversare alcuna sfera di cintura. Questo dà $\varphi_i'$.

Il segno è $+1$ esattamente quando $(\partial/\partial t, v)$ ha l'orientazione dell'anima di $h_j$ in finale, dove $v$ è un riferimento positivo per $S_i$ all'inizio. Sia $2 \leq \lambda \leq n - 2$. Allora $v$ e $w$ hanno ogni almeno una coordinata. Se cambiamo una direzione di $v$ e una di $w$ in finale rispetto a $\gamma$, il riferimento resta nella stessa componente connessa di $\mathrm{GL}_{n-2}(\mathbb{R})$. Quindi può ancora essere unito al riferimento iniziale, e il segno è l'altro. Le sfere di cintura hanno codimensione $\lambda \geq 2$ in $N$, e $S_i$ ha codimensione $n - \lambda \geq 2$. La varietà $N$ ha dimensione $n - 1 \geq 3$. Supponi che $S_i$ e $B_j$ stiano nella stessa componente connessa di $N$. Allora esiste un cammino da $S_i$ a $B_j$ i cui estremi sono archi incorporati brevi non tangenti a $S_i$ e $B_j$. Mantieni il cammino vicino ai suoi estremi. Come @prop:trnv-discs e l'osservazione dopo la sua dimostrazione affermano, una piccola omotopia lo trasforma in un arco incorporato $\gamma$ che incontra $S_i$ e le sfere di cintura solo nei suoi estremi.
:::

La condizione su $N$ è soddisfatta se il bordo superiore di $W_{(\lambda-1)}$ è connesso e $2 \leq \lambda \leq n - 2$. Attaccare i manici elimina tubi di sfere di codimensione almeno $2$ e incolla pezzi connessi $D^\lambda \times S^{n-\lambda-1}$. Per $\lambda = 1$ il segno di uno scorrimento dipende da quale dei due estremi di $h_i$ si muove e in quale direzione percorre $h_j$.

::: pitfall pit:hndl-slide-row (Quale riga cambia?)
Se $h_i$ scorre sopra $h_j$, la colonna $i$ di $D_\lambda$ cambia, ma in $D_{\lambda+1}$ è la riga $j$, non la riga $i$. Le piastre che percorrevano $h_i$ ora percorrono $h_i'$ e devono tornare a percorrere $h_j$. Il numero di volte in cui percorrono $h_i$ resta lo stesso.
:::

::: example ex:hndl-slide-klein (Due mezzi giri)
Prendi un disco con due strisce $h_1$, $h_2$ affiancate, tutte e due con un mezzo giro, e un coperchio. Questa superficie è la bottiglia di Klein, $\mathbb{R}P^2 \# \mathbb{R}P^2$. Come nell'@ex:hndl-projective-plane il coperchio percorre due volte ogni striscia nella stessa direzione, quindi
$$ D_1 = \begin{pmatrix} 0 & 0 \end{pmatrix} , \qquad D_2 = \begin{pmatrix} 2 \\ 2 \end{pmatrix} . $$
Fai scorrere $h_1$ sopra $h_2$ con segno $+1$. Allora la riga $2$ diventa la riga $2$ meno la riga $1$, e $D_2' = \begin{pmatrix} 2 \\ 0 \end{pmatrix}$. Ricaviamo $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$. La nuova striscia $h_1'$ compie due mezzi giri, il proprio e quello di $h_2$, quindi è una striscia diritta.
:::

## Matrici di una decomposizione

Gli scorrimenti cambiano le matrici con operazioni elementari sulle colonne e sulle righe. Una nuova numerazione e una nuova orientazione di un'anima permutano e cambiano i segni. Sia $2 \leq \lambda \leq n - 2$ e sia il bordo superiore di $W_{(\lambda-1)}$ connesso. Allora con questi passi possiamo moltiplicare $D_\lambda$ a destra e $D_{\lambda+1}$ a sinistra per $P$ e $P^{-1}$ per ogni $P \in \mathrm{GL}_c(\mathbb{Z})$, poiché queste matrici generano questo gruppo. Quindi i passi della forma normale di Smith sono moti di manici. La @sec:hndl-computing mantiene un elenco di questi passi.

Manca ancora un'operazione sulle matrici. Per $1 \leq \lambda \leq n - 2$ possiamo aggiungere a $D_{\lambda+1}$ una riga e una colonna con un elemento $1$ nel punto di attraversamento e $0$ altrove. Questa è una coppia di manici che si cancellano a vicenda.

::: proposition prop:hndl-standard-pair (La coppia standard) {lean="none: Mathlib has no Morse functions"}
Sia $W$ una varietà di dimensione $n$ con bordo compatto, sia $q$ un punto di $\partial W$, sia $U$ un intorno di $q$ in $W$, e sia $0 \leq \lambda \leq n - 1$. Allora $W$ è diffeomorfa a $W \cup h \cup h'$, dove $h$ è un $\lambda$-manico e $h'$ un $(\lambda+1)$-manico, tutti e due attaccati all'interno di $U$. La sfera di attaccamento di $h'$ incontra la sfera di cintura di $h$ in esattamente un punto, in modo trasversale. Il diffeomorfismo è l'identità all'esterno di $U$.
:::

::: proof
Incolla un collare esterno. Quindi consideriamo $N \times \mathbb{R}$ con $N = \partial W$ e la coordinata $t$, e le coordinate $z = (x, y) \in \mathbb{R}^\lambda \times \mathbb{R}^{n-1-\lambda}$ di $N$ vicino a $q$. Con un cambio di scala possiamo supporre che queste coordinate esistano per tutti $|z| \leq R$, con un numero $R$ che scegli più avanti.

*Una funzione senza punti critici.* Sia $\rho$ una funzione liscia di $|z|^2$ con $\rho = 1$ vicino a $|z| \leq R/2$ e $\rho = 0$ vicino a $|z| = R$, e sia $F_0 = t + \rho \cdot (|y|^2 - |x|^2)$, prolungata come $t$. Poiché $\partial F_0/\partial t = 1$, non ci sono punti critici.

*Due punti critici.* Sia $u \colon \mathbb{R} \to \mathbb{R}$ una funzione liscia con $u(t) = t^3/3 - t$ per $|t| \leq 2$, con $u' > 0$ per $|t| > 1$, e $u(t) = t$ per $|t| \geq 3$. Sia $c$ il massimo di $|u(t) - t|$. Sia $\chi$ una funzione liscia di $\sigma = |z|^2$, con valori $1$ per $\sigma$ piccolo e $0$ per $\sigma \geq R^2/4$, e con $|\chi'| \leq 8/R^2$. Scegli $R$ in modo che $8c/R^2 < 1$. Sia
$$ F = F_0 + \chi(|z|^2) \cdot (u(t) - t) . $$ {#eq:hndl-pair-function}
All'esterno del supporto di $\chi$ si ha $\partial F/\partial t = 1$. Sul supporto $\rho = 1$, e posto $b = \chi'(|z|^2) (u(t) - t)$, con $|b| < 1$,
$$ \frac{\partial F}{\partial x} = 2(b - 1) \, x , \qquad \frac{\partial F}{\partial y} = 2(b + 1) \, y . $$
Quindi un punto critico ha $z = 0$, e lì $\partial F/\partial t = u'(t)$. I punti critici sono $p = (t, z) = (1, 0)$ e $p' = (-1, 0)$. Vicino a essi $F = u(t) - |x|^2 + |y|^2$. In $p$ la funzione $u$ ha un minimo di valore $-\frac23$, quindi $p$ ha indice $\lambda$. In $p'$ essa ha un massimo di valore $\frac23$, quindi $p'$ ha indice $\lambda + 1$.

*I manici.* La funzione $F - t$ è limitata. Scegli $L$ abbastanza grande affinché tutti gli insiemi $\{ F = \pm L \}$ stiano nella regione dove $\chi(u - t) = 0$. Lì essi sono grafici su $N$. Quindi $W$ con la parte $\{ F \leq -L \}$ del collare esterno $\{ t \geq -2L \}$, e anche con la parte $\{ F \leq L \}$, è diffeomorfa a $W$, per spinta lungo $\partial/\partial t$. La parte compresa tra i due livelli ha i due punti critici, e per il @thm:hndl-morse la seconda varietà deriva dalla prima con un $\lambda$-manico $h$ e poi un $(\lambda+1)$-manico $h'$. Per $|z| \geq R$ si ha $F = t$ e il campo $\partial/\partial t$, quindi in quella regione tutte e due le varietà sono $W$ con lo stesso collare prodotto. Rimettendo a posto il collare si ottiene un diffeomorfismo che è l'identità all'esterno di $U$.

*Il passaggio.* Abbiamo bisogno di un campo di tipo gradiente. Vicino a $z = 0$ prendi $\xi = (v(t), -x, y)$ con $v(t) u'(t) > 0$ per $t \neq \pm 1$ e con $v$ lineare vicino a $\pm 1$ nella coordinata in cui $u$ è $\pm$ un quadrato più una costante. Altrove prendi il gradiente di $F$ in queste coordinate, e $\partial/\partial t$ all'esterno, con una partizione dell'unità in $t$ e $|z|^2$. Tutte le funzioni sono simmetriche rispetto a $\mathrm{O}(\lambda) \times \mathrm{O}(n - 1 - \lambda)$, quindi $\xi$ è tangente a $\{ x = 0 \}$ e a $\{ y = 0 \}$. Il disco ascendente di $p$ parte nelle direzioni $t$ e $y$, quindi sta in $\{ x = 0 \}$. Il disco discendente di $p'$ sta in $\{ y = 0 \}$ per lo stesso motivo. I loro punti comuni stanno sull'asse $z = 0$. Sull'asse $\xi$ decresce in $t$ tra $p$ e $p'$, cresce per $t > 1$ e cresce per $t < -1$. Quindi il disco ascendente di $p$ contiene i punti dell'asse con $t > -1$, e il disco discendente di $p'$ quelli con $t < 1$. Sul livello $F = 0$ esattamente il punto $t = 0$ sta in tutti e due. Vicino a questo punto il livello ha le coordinate $z$, la sfera di cintura è $\{ x = 0 \}$ e la sfera di attaccamento $\{ y = 0 \}$. Quindi si incontrano in modo trasversale.
:::

Per $\lambda = 0$ questo è l'@ex:hndl-ball-pair con un 1-manico speciale. La coppia può essere inserita in qualsiasi punto di una decomposizione. Sia $1 \leq \lambda \leq n - 2$. Allora possiamo scegliere la sfera piccola lontano da tutte le applicazioni di attaccamento di indice al più $n - 1$. Quindi, per opportune orientazioni delle anima, $D_{\lambda+1}$ riceve una nuova riga e una nuova colonna con l'elemento $1$ nel loro punto di attraversamento e $0$ altrove. Le matrici vicine ricevono una colonna o una riga di zeri. Una tale coppia può anche essere rimossa.

::: check chk:hndl-slides
1. Nella @fig:hndl-slide sia $h_i$ una striscia diritta e $h_j$ con un mezzo giro. Che cos'è $h_i'$?
2. Dimostra che $D_\lambda' D_{\lambda+1}'= 0$ segue dall'@eq:hndl-slide-action.
3. Perché tutti e due i segni possono verificarsi per $2 \leq \lambda \leq n - 2$?
4. Una varietà chiusa riceve una nuova coppia standard di indici $1$ e $2$. Come cambiano le matrici $D_1$, $D_2$ e $D_3$?
:::
