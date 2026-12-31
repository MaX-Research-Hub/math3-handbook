---
title: Dimensioni 3 e 4
source: content/G9-differential-topology/07-handle-decompositions/08-hndl-low.md
source_hash: "cf9f0643"
translator: agent
reviewed_by: ""
---

In dimensione $3$ una decomposizione in manici è un disegno di curve su una superficie. In dimensione $4$ è un disegno di un link nello spazio con interi. Questa sezione legge l'omologia e la forma di intersezione da questi disegni.

## Due corpi con manici

Il corpo con manici $V_g$ è una palla con $g$ manici di indice $1$ (@ex:hndl-solid). Il suo bordo è la superficie di genere $g$.

::: definition def:hndl-heegaard (Spezzamento di Heegaard) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $M$ una 3-varietà chiusa, connessa e orientata. Uno **spezzamento di Heegaard** di $M$ di genere $g$ è una superficie chiusa $\Sigma \subset M$ che divide $M$ in due corpi con manici di genere $g$ con bordo comune $\Sigma$.
:::

::: proposition prop:hndl-heegaard (Gli spezzamenti di Heegaard esistono) {lean="none: Mathlib has no Morse functions"}
Ogni 3-varietà chiusa, connessa e orientata ammette uno spezzamento di Heegaard.
:::

::: proof
Prendi una decomposizione con uno 0-manico e un 3-manico, ordinata per indice (@prop:hndl-one-zero-handle). Sia $H_1 = W_{(1)}$, lo 0-manico con tutti i $g$ manici di indice $1$. È orientabile, poiché lo è $M$. Quindi $H_1 \cong V_g$ per l'@ex:hndl-solid. Sia $H_2$ il resto, i 2-manici e il 3-manico. Nella decomposizione duale (@prop:hndl-dual) questa è uno 0-manico con $g'$ manici di indice $1$. Quindi $H_2 \cong V_{g'}$. Tutti e due hanno lo stesso bordo $\Sigma$, e $\chi(\Sigma) = 2 - 2g = 2 - 2g'$. Quindi $g = g'$.
:::

Due famiglie di curve su $\Sigma$ descrivono lo spezzamento: le circonferenze di cintura degli 1-manici, che limitano dischi in $H_1$, e le circonferenze di attaccamento dei 2-manici, che limitano dischi in $H_2$. Per $g = 1$ queste sono due curve su un toro, come nella @fig:hndl-heegaard.

::: figure fig:hndl-heegaard {fig=g9-hndl-heegaard width=0.85}
Uno spezzamento di genere $1$. Il quadrato è il toro $\Sigma$, con lati opposti identificati. La linea verticale è la circonferenza di cintura $B$ dell'1-manico. L'altra curva è la circonferenza di attaccamento $S$ del 2-manico per lo spazio lenticolare $L(5, 2)$. Le due curve si incontrano in cinque punti.
:::

::: example ex:hndl-genus-one (Genere $1$)
Per l'@ex:tubn-solid-tori due tori solidi danno $S^3$, $S^2 \times S^1$ o uno spazio lenticolare $L(p, q)$ con $p \geq 2$. Per $S^3$ si ha $D_2 = (1)$, per $S^2 \times S^1$ si ha $D_2 = (0)$, e per $L(p, q)$ si ha $D_2 = (p)$, a meno di segni. Questo è il numero di punti di $S \cap B$ nella @fig:hndl-heegaard, dove tutti i segni sono uguali. Una coppia standard di indici $1$ e $2$ aumenta il genere di ogni spezzamento di $1$ (@prop:hndl-standard-pair).
:::

## Chirurgia

Un manico cambia il bordo. È utile descrivere questo cambiamento senza la varietà sottostante.

::: definition def:hndl-surgery (Chirurgia su una sfera) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $M$ una $m$-varietà senza bordo, $0 \leq \lambda \leq m + 1$, e sia $\varphi \colon S^{\lambda-1} \times D^{m-\lambda+1} \to M$ un embedding. La varietà
$$ M_\varphi = \bigl( M \setminus \varphi(S^{\lambda-1} \times \operatorname{int} D^{m-\lambda+1}) \bigr) \cup_{\varphi} \bigl( D^\lambda \times S^{m-\lambda} \bigr) , $$ {#eq:hndl-surgery}
incollata lungo $S^{\lambda-1} \times S^{m-\lambda}$, si ottiene da $M$ per **chirurgia su una sfera** di dimensione $\lambda - 1$. La **traccia di una chirurgia** è la $(m+1)$-varietà $M \times [0, 1] \cup_\varphi (D^\lambda \times D^{m+1-\lambda})$ con il manico su $M \times 1$.
:::

Quindi un tubo viene rimosso e un tubo con lo stesso bordo entra. Per $\lambda = 0$ appare una nuova sfera $S^m$ accanto a $M$, e per $\lambda = m + 1$ una sfera $S^m$ scompare. Per $m = 2$ e $\lambda = 1$ due dischi di una superficie vengono sostituiti da un tubo.

::: proposition prop:hndl-trace (La traccia) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Siano $M$ e $M'$ $m$-varietà chiuse.

1. La traccia di una chirurgia da $M$ a $M_\varphi$ ha bordo $M \sqcup M_\varphi$. Ammette una funzione di Morse con esattamente un punto critico, di indice $\lambda$, costante su $M$ e su $M_\varphi$.
2. La chirurgia sulla sfera di cintura $0 \times S^{m-\lambda} \subset M_\varphi$ con il suo tubo $D^\lambda \times S^{m-\lambda}$ restituisce $M$. La sua traccia è la traccia della prima chirurgia, capovolta.
3. Esiste una varietà compatta $W$ con $\partial W \cong M \sqcup M'$ esattamente quando $M'$ si ottiene da $M$ con un numero finito di chirurgie, a meno di diffeomorfismo.
4. Sia $M$ orientata. Per $\lambda \neq 1$ la traccia ha un'orientazione che è l'orientazione prodotto su $M \times [0, 1]$. Per $\lambda = 1$ questo vale esattamente quando $\varphi$ conserva l'orientazione su uno dei due dischi $\pm 1 \times D^m$ e la inverte sull'altro.
:::

::: proof
*Parte 1.* Il bordo superiore è $M_\varphi$ per la parte 1 del @lem:hndl-side, con i bordi a collare come nella @prop:tubn-gluing. La funzione è quella della @prop:hndl-function per un manico.

*Parte 2.* Per la @prop:hndl-dual la traccia è anche un collare di $M_\varphi$ con un manico di indice $m + 1 - \lambda$. La sua sfera di attaccamento è la sfera di cintura, e la sua applicazione di attaccamento è l'inclusione di $D^\lambda \times S^{m-\lambda}$. La parte 1 per questo manico dice che l'altro estremo, che è $M$, si ottiene da $M_\varphi$ per questa chirurgia.

*Parte 3.* Se ci sono chirurgie, disponi le loro tracce una sopra l'altra (@prop:tubn-gluing). Se $W$ è data, prendi una decomposizione in manici relativa a $M$ (@cor:hndl-existence). Per la parte 1 ogni manico cambia il bordo superiore con una chirurgia. Si comincia con $M$ e si finisce con $M'$.

*Parte 4.* Per la parte 5 del @lem:hndl-side $\varphi$ deve invertire l'orientazione del lato del mattone. Per $\lambda = 0$ non c'è lato. Per $\lambda \geq 2$ il lato è connesso, e una delle due orientazioni del mattone è quella giusta. Per $\lambda = 1$ le orientazioni di bordo dei due dischi $\pm 1 \times D^m$ sono opposte tra loro, per tutte e due le orientazioni del mattone.
:::

::: example ex:hndl-surgery-sphere (Una chirurgia sulla 3-sfera)
Prendi il nodo banale in $S^3$ con il framing $0$ e $\lambda = 2$. Il resto $S^3 \setminus \varphi_0(S^1 \times \operatorname{int} D^2)$ è il toro solido attorno alla circonferenza $z_1 = 0$. Per l'@eq:hndl-unknot-framing i suoi meridiani sono i nodi paralleli $\varphi_0(S^1 \times w)$ con $|w| = 1$. Il nuovo pezzo $D^2 \times S^1$ ha come meridiani $S^1 \times w$, e $\varphi_0$ li incolla a queste curve. Per l'@ex:tubn-solid-tori il risultato è $S^2 \times S^1$.
:::

## Link con framing

Sia $L = K_1 \sqcup \dots \sqcup K_c$ un link in $S^3$, cioè un'unione disgiunta di nodi, ognuno con un'orientazione. Assegna a ogni $K_i$ un framing. Per l'@eq:hndl-framing-number il framing è un intero $n_i = \operatorname{lk}(K_i, K_i')$. Attacca $c$ manici di indice $2$ a $D^4$ lungo $L$ con questi framing, e chiama il risultato $W_L$. È orientabile, e scegli l'orientazione che prolunga quella di $D^4 \subset \mathbb{C}^2$. Ammette una decomposizione con uno 0-manico e $c$ manici di indice $2$. Quindi $H_2(W_L) = \mathbb{Z}^c$ con la base $e_i$ delle anime orientate, e $H_1(W_L) = H_3(W_L) = 0$. Il bordo $\partial W_L$ è una 3-varietà chiusa e connessa, e si ottiene da $S^3$ con $c$ chirurgie.

La *matrice di allacciamento* del link orientato con framing è la matrice simmetrica
$$ Q_L = (q_{ij}) , \qquad q_{ij} = \operatorname{lk}(K_i, K_j) \ \text{ per } i \neq j , \qquad q_{ii} = n_i . $$ {#eq:hndl-linking-matrix}
La @fig:hndl-link mostra un esempio. Due strumenti la mettono in relazione con la forma di intersezione.

::: lemma lem:hndl-seifert (Un nodo limita una superficie) {lean="none: Mathlib has no regular values of maps between manifolds"}
Ogni nodo orientato $K \subset S^3$ è il bordo orientato di una superficie compatta orientata $F \subset S^3$. Su un tubo piccolo di $K$ questa superficie è un anello lungo un nodo parallelo con numero di framing $0$.
:::

::: proof
Il nodo non tocca un punto della sfera, quindi lavoriamo in $\mathbb{R}^3$. L'integrale dell'@eq:oint-gauss, calcolato solo sulla seconda curva $K$, dà una $1$-forma $\omega$ su $\mathbb{R}^3 \setminus K$ tale che $\int_\gamma \omega = \operatorname{lk}(\gamma, K)$ per ogni curva chiusa $\gamma$. Il numero di allacciamento è un invariante omotopico, quindi $\omega$ è chiusa. Tutti i suoi periodi sono interi.

*Vicino al nodo.* Prendi un tubo $S^1 \times D^2$ di $K$ con coordinate $(z, y)$ e con un riferimento di numero di framing $0$. I periodi di $\omega$ sulle curve $S^1 \times w_0$ e $z_0 \times S^1$ sono $0$ e $\pm 1$. Queste due curve generano la prima omologia di $S^1 \times (D^2 \setminus 0)$. Quindi su questo insieme $\omega = \pm \frac{1}{2\pi} d(\arg y) + dh$ con una funzione liscia $h$. Sia $\rho$ una funzione liscia che vale $1$ vicino a $K$ e ha supporto nel tubo, e sostituisci $\omega$ con $\omega - d(\rho h)$. I periodi restano gli stessi.

*Un'applicazione verso la circonferenza.* Fissa un punto $x_0$. Poiché i periodi sono interi, $g(x) = \int_{x_0}^x \omega$ è un'applicazione liscia ben definita $\mathbb{R}^3 \setminus K \to \mathbb{R}/\mathbb{Z}$ con $dg = \omega$. Per $|x|$ grande la forma è limitata più di un multiplo di $|x|^{-2}$. Quindi $g$ ha un limite $g_\infty$ all'infinito. Per il @thm:pou-sard esiste un valore regolare $c \neq g_\infty$. Sia $F = g^{-1}(c) \cup K$. Questo insieme è limitato e chiuso. Al di fuori di $K$ è una superficie orientabile senza bordo, e vicino a $K$ è l'insieme in cui $\arg y$ vale una costante, insieme a $K$. Quindi $F$ è una superficie compatta orientabile con bordo $\pm K$. Se il segno è $-1$, cambia l'orientazione di $F$.
:::

::: lemma lem:hndl-form-count (La forma conta gli incroci) {lean="none: Mathlib has no intersection numbers of submanifolds"}
Sia $W$ una $4k$-varietà compatta orientata, $k \geq 1$, e siano $S, T \subset \operatorname{int} W$ sottovarietà chiuse orientate di dimensione $2k$. Siano $a, b \in H^{2k}(W, \partial W)$ con $D(a) = [S]$ e $D(b) = [T]$ in $H_{2k}(W)$. Allora $Q_W(a, b) = S \cdot T$.
:::

::: proof
Sia $X$ il doppio di $W$ (@def:tubn-double), chiuso e orientato in modo che $i \colon \operatorname{int} W \to X$ preservi l'orientazione. Se $\partial W = \emptyset$, sia $X = W$. Il prolungamento per zero è un'applicazione $e \colon H^{2k}(W, \partial W) \cong H^{2k}_c(\operatorname{int} W) \to H^{2k}(X)$. La sua restrizione a $\operatorname{int} W$ è $j^*$, e per la naturalezza del prodotto cap $D_X(e(b)) = i_* D(b) = [T]$.

Lavoriamo su $\mathbb{R}$ e usiamo il @thm:drc-de-rham. Sia $\eta_T$ la forma duale di $T$ in $X$. Per la @prop:oint-dual-form $\langle \omega, [T] \rangle = \int_X \eta_T \wedge \omega = \langle \omega, D_X[\eta_T] \rangle$ per ogni $2k$-forma chiusa $\omega$. Quindi $D_X[\eta_T] = [T]$, e per il @thm:pdual-closed $[\eta_T] = e(b)$ in $H^{2k}(X; \mathbb{R})$. Per la parte 1 della @prop:hndl-radical e per la simmetria della forma
$$ Q_W(a, b) = \langle j^*b, D(a) \rangle = \langle e(b), i_*[S] \rangle = \int_S \eta_T = S \cdot T , $$
dove l'ultimo passo è il @thm:oint-intersection-form.
:::

::: proposition prop:hndl-linking-matrix (La matrice di allacciamento) {lean="none: Mathlib has no intersection form of a manifold"}
Sia $L \subset S^3$ un link con framing e matrice di allacciamento $Q_L$.

1. Nella base $D^{-1}(e_1), \dots, D^{-1}(e_c)$ di $H^2(W_L, \partial W_L)$ la forma di intersezione di $W_L$ ha matrice $Q_L$.
2. $H_1(\partial W_L) \cong \mathbb{Z}^c / Q_L \mathbb{Z}^c$. Quindi questo gruppo è finito esattamente quando $\det Q_L \neq 0$, e in tal caso ha $|\det Q_L|$ elementi.
3. $\partial W_L$ ha l'omologia di $S^3$ esattamente quando $\det Q_L = \pm 1$.
:::

::: proof
*Parte 1.* Sia $\overline{F}_i$ una superficie compatta orientata in $S^3$ con bordo $K_i$ (@lem:hndl-seifert). Costruiamo una superficie chiusa $\Sigma_i \subset W_L$ con tre pezzi. Il primo è l'anima del manico $h_i$. Il secondo è l'anello dei punti $rx$ in $D^4$ con $x \in K_i$ e $r_i \leq r \leq 1$. Il terzo è la superficie $r_i \overline{F}_i$ nella sfera di raggio $r_i < 1$. Arrotondiamo lungo il bordo $r_iK_i$. Orienta $\Sigma_i$ in modo che abbia l'orientazione dell'anima sull'anima. Allora ha la classe $e_i$ in $H_2(W_L) \cong H_2(W_L, D^4)$. Sul bordo dell'anima il vettore uscente dell'anima punta dentro $D^4$. Quindi sull'anello $(-\partial_r, \dot{K}_i)$ è positivo. Il vettore uscente dell'anello all'altro estremo è $-\partial_r$, quindi lì $\Sigma_i$ deve indurre su $r_iK_i$ dal lato di $\overline{F}_i$ l'opposta dell'orientazione di bordo. Quindi $\Sigma_i$ ha l'orientazione opposta di $\overline{F}_i$ sul terzo pezzo.

Sia $i \neq j$ e scegli $r_i < r_j$. I due anime sono disgiunti, i nodi sono disgiunti, e la superficie $r_i \overline{F}_i$ sta più in profondità di tutto $\Sigma_j$. Quindi $\Sigma_i$ e $\Sigma_j$ si incontrano solo nella sfera di raggio $r_j$, dove l'anello sopra $K_i$ attraversa $r_j \overline{F}_j$. Possiamo supporre che $K_i$ sia trasversale a $\overline{F}_j$. A un incrocio il segno è quello della base
$$ \bigl( (-\partial_r, \dot{K}_i), \, -T\overline{F}_j \bigr) \ \sim \ \bigl( \partial_r, \dot{K}_i, T\overline{F}_j \bigr) , $$
dove due segni si cancellano. Poiché $S^3$ è il bordo della palla, questo è il segno di $(\dot{K}_i, T\overline{F}_j)$ in $S^3$. È uguale al segno di $(T\overline{F}_j, \dot{K}_i)$, poiché $\overline{F}_j$ ha dimensione pari. Per la @prop:oint-linking-bound la somma è $\operatorname{lk}(K_j, K_i)$. Quindi $\Sigma_i \cdot \Sigma_j = q_{ij}$.

Per $i = j$ sia $\Sigma_i'$ la superficie che si ottiene nello stesso modo dal disco parallelo $D^2 \times w_0$ in $h_i$, dal nodo parallelo $K_i'$ e da una superficie che $K_i'$ limita. Ha anch'essa la classe $e_i$, poiché il disco parallelo è omotopo all'anima nel manico. Lo stesso conteggio dà $\Sigma_i \cdot \Sigma_i' = \operatorname{lk}(K_i', K_i) = n_i$. Ora usa il @lem:hndl-form-count.

*Parte 2.* Sia $W = W_L$. La successione della coppia contiene
$$ H^2(W, \partial W) \xrightarrow{j^*} H^2(W) \to H^2(\partial W) \to H^3(W, \partial W) \cong H_1(W) = 0 . $$ {#eq:hndl-boundary-sequence}
Per il @thm:coh-uct $H^2(W) = \operatorname{Hom}(H_2(W), \mathbb{Z}) = \mathbb{Z}^c$ con la base duale degli $e_i$. Poiché $\langle j^*D^{-1}(e_j), e_i \rangle = Q_W(D^{-1}(e_j), D^{-1}(e_i)) = q_{ij}$, la matrice di $j^*$ è $Q_L$. Quindi $H^2(\partial W) \cong \mathbb{Z}^c / Q_L\mathbb{Z}^c$, e $H^2(\partial W) \cong H_1(\partial W)$ per il @thm:pdual-closed. Il numero di elementi segue dalla forma normale di Smith (@thm:fab-smith).

*Parte 3.* Se $\det Q_L = \pm 1$, allora $H_1(\partial W) = 0$. Per dualità $H_2(\partial W) \cong H^1(\partial W) = \operatorname{Hom}(H_1(\partial W), \mathbb{Z}) = 0$. La direzione inversa è la parte 2.
:::

::: figure fig:hndl-link {fig=g9-hndl-link width=0.95}
Un link con framing con tre componenti e la sua matrice di allacciamento. I vicini nella catena sono allacciati una volta, e il primo e l'ultimo nodo non sono allacciati.
:::

Se $h_i$ scorre su $h_j$ con segno $m$, l'elemento di base $e_i$ di $H_2(W_L)$ viene sostituito con $e_i + m e_j$. Quindi
$$ Q_L' = P^{\mathsf{T}} Q_L P , \qquad n_i' = n_i + n_j + 2m \operatorname{lk}(K_i, K_j) . $$ {#eq:hndl-slide-form}
## Esempi

::: example ex:hndl-framed-unknot (Il nodo banale con framing $n$)
Sia $W_n$ la palla $D^4$ con un 2-manico lungo $\varphi_n$ dell'@eq:hndl-unknot-framing. La sua forma è $(n)$, e $H_1(\partial W_n) = \mathbb{Z}/n$. Possiamo dire di più: $\partial W_n$ è

- $S^2 \times S^1$ per $n = 0$ e $S^3$ per $n = \pm 1$;
- lo spazio lenticolare $L(|n|, 1)$ per $|n| \geq 2$, con una delle sue due orientazioni.

*Dimostrazione.* Il nuovo bordo consiste di $V_1 = D^2 \times S^1$ dal manico, con coordinate $(x, y)$, e del toro solido $V_2 = S^3 \setminus \varphi_n(S^1 \times \operatorname{int} D^2)$. In $V_2$ la coordinata del disco è $z_1$, a meno di un fattore, e la coordinata della circonferenza è $z_2/|z_2|$. Il punto $(x, y)$ con $|x| = |y| = 1$ è incollato a $\varphi_n(x, y)$, con $z_1$ nella direzione $x$ e $z_2$ nella direzione $yx^n$. Negli angoli questo è
$$ (\alpha, \beta) \mapsto (\alpha, \ \beta + n\alpha) , \qquad A = \begin{pmatrix} 1 & 0 \\ n & 1 \end{pmatrix} . $$ {#eq:hndl-unknot-gluing}
Ora l'@ex:tubn-solid-tori dà l'elenco, con $c = n$ e $a = 1$. Per l'@eq:tubn-lens-matrix $L(m, r)$ ha $a \equiv \pm r$ modulo $m$, quindi $r = 1$.

*Il framing $1$.* Per l'@ex:mrse-cpn $\mathbb{C}P^2$ privata di una palla aperta è una palla attorno a $p_0$ con un 2-manico. L'anima del manico sta sulla retta complessa $z_2 = 0$ per $p_0$ e $p_1$. Questa retta incontra una sfera piccola attorno a $p_0$ in una circonferenza della forma $\{(z, 0)\}$, quindi la sfera di attaccamento è il nodo banale. La superficie chiusa $\Sigma_1$ è omologa alla retta, e per l'@ex:oint-projective-plane la sua autointersezione è $1$ nell'orientazione complessa. Quindi il framing è $1$: $W_1$ è $\mathbb{C}P^2$ privata di una palla, e $W_{-1}$ è la stessa varietà con l'altra orientazione.
:::

::: example ex:hndl-hopf-link (Il link di Hopf con framing $0$, $0$)
Taglia ogni fattore di $S^2 \times S^2$ in due dischi, $S^2 = D_- \cup D_+$. Questo dà quattro pezzi. Il pezzo $D_- \times D_-$ è una palla (@ex:tubn-disc-product). Il pezzo $D_+ \times D_-$ è un 2-manico con sfera di attaccamento $\partial D_- \times 0$, e $D_- \times D_+$ è una con sfera di attaccamento $0 \times \partial D_-$. L'ultimo pezzo $D_+ \times D_+$ è un 4-manico. Un link con framing richiede tubi disgiunti. Quindi rendiamo i tubi dei due 2-manici un po' più sottili e diamo il resto al 4-manico. Quindi $S^2 \times S^2$ privata di una palla aperta è $W_L$ per un link $L$ di due nodi banali, le circonferenze $\{(z_1, 0)\}$ e $\{(0, z_2)\}$ nel bordo di $D_- \times D_-$. Questo è il link di Hopf, come nell'@ex:hndl-unknot-framings.

Leggiamo la matrice dalle superfici in $W_L$. La sfera $S^2 \times 0$ è l'anima del primo manico con il disco $D_- \times 0$ della palla, quindi ha la classe $e_1$. Per $w \in \operatorname{int} D_-$, $w \neq 0$, la sfera $S^2 \times w$ ha la stessa classe, ed è disgiunta da $S^2 \times 0$. Quindi per il @lem:hndl-form-count e la @prop:hndl-linking-matrix $n_1 = 0$, e $n_2 = 0$ per lo stesso motivo. Le sfere $S^2 \times 0$ e $0 \times S^2$ si incontrano in un punto, trasversalmente. Quindi $q_{12} = \pm 1$, e orientiamo la seconda circonferenza in modo che sia $1$:
$$ Q = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$ {#eq:hndl-hopf-matrix}
Il bordo è $S^3$, in accordo con $\det Q = -1$ e la parte 3. La segnatura è $0$.
:::

::: example ex:hndl-e8 (Otto nodi e la matrice $E_8$)
Il grafo $E_8$ è un albero con otto vertici: un vertice con tre rami di lunghezze $1$, $2$ e $4$. Prendi un nodo banale con framing $2$ per ogni vertice. Comincia dal vertice centrale e procedi verso l'esterno lungo i rami. Il nodo di ogni nuovo vertice è una piccola circonferenza attorno al nodo del vertice precedente, e i due formano un piccolo link di Hopf lungo l'arco. Quindi due nodi sono allacciati una volta se i loro vertici sono uniti da un arco, e non lo sono altrimenti. Poiché il grafo è un albero, possiamo orientare i nodi uno dopo l'altro in modo che i numeri di allacciamento lungo gli archi siano $1$. Allora $Q$ ha l'elemento $2$ sulla diagonale, $1$ per ogni arco e $0$ altrove.

*Il determinante.* Elimina un ramo dalla sua estremità. I pivot lungo un ramo sono $2$, $2 - \frac12 = \frac32$, $2 - \frac23 = \frac43$, $\frac54$, quindi un ramo di lunghezza $k$ ha il prodotto $k + 1$ e prende $\frac{k}{k+1}$ dall'elemento diagonale del vertice centrale. L'ultimo pivot è
$$ 2 - \tfrac12 - \tfrac23 - \tfrac45 = \tfrac{1}{30} , \qquad \det Q = 2 \cdot 3 \cdot 5 \cdot \tfrac{1}{30} = 1 . $$ {#eq:hndl-e8-determinant}
Tutti i pivot sono positivi. Quindi $Q$ è definita positiva, e la 4-varietà $W$ ha segnatura $8$. Per la @prop:hndl-linking-matrix la 3-varietà $\partial W$ ha l'omologia di $S^3$. Non è $S^3$: questa è la varietà che Poincaré trovò nel 1904, e il suo gruppo fondamentale ha $120$ elementi [@gompfstipsicz1999]. L'@exr:hndl-poincare-sphere la esamina. Il programma della @sec:hndl-computing calcola il determinante e il conucleo ancora una volta.
:::

## Due teoremi sui link

Quali 3-varietà chiuse sono bordi di un $W_L$ di questo tipo? E quando due link con framing danno lo stesso bordo?

::: theorem thm:hndl-lickorish-wallace (Lickorish e Wallace) {lean="none: Mathlib has no surgery on manifolds"}
Ogni 3-varietà chiusa, connessa e orientata è diffeomorfa a $\partial W_L$ per un link con framing $L$ in $S^3$.
:::

Non lo dimostriamo [@lickorish1962; @wallace1960]. La dimostrazione di Lickorish parte da uno spezzamento di Heegaard e scrive l'applicazione di incollaggio della superficie come prodotto di torsioni lungo curve. Ogni torsione è una chirurgia su una curva con framing $\pm 1$. Il fatto che queste torsioni generino il gruppo delle applicazioni di incollaggio è un teorema sulle superfici che questo libro non contiene.

::: theorem thm:hndl-kirby (Kirby) {lean="none: Mathlib has no surgery on manifolds"}
Siano $L$ e $L'$ link con framing in $S^3$. Esiste un diffeomorfismo che conserva l'orientazione da $\partial W_L$ a $\partial W_{L'}$ esattamente quando un link si ottiene dall'altro con isotopie e un numero finito di mosse di due tipi. Il primo tipo aggiunge o rimuove un nodo banale con framing $\pm 1$ che una sfera separa dal resto. Il secondo tipo fa scorrere un 2-manico su un'altra.
:::

Abbiamo visto una direzione. Uno scorrimento non cambia $W_L$, a meno di diffeomorfismo. La prima mossa aggiunge una copia di $W_{\pm 1}$ dell'@ex:hndl-framed-unknot con somma connessa sul bordo, e $\partial W_{\pm 1} = S^3$. Non dimostriamo l'altra direzione [@kirby1978]. Richiede famiglie di funzioni nelle quali i punti critici nascono e muoiono, e non abbiamo strumenti per questo.

::: check chk:hndl-low
1. Qual è il genere dello spezzamento di $S^3$ che deriva dalla funzione con due punti critici? E dopo aver aggiunto una coppia standard di indici $1$, $2$?
2. Esegui una chirurgia su due punti di $S^2$. Quali sono i risultati possibili?
3. Calcola $H_1(\partial W_L)$ per il link di Hopf con framing $2$ e $3$.
4. Il bordo di $W_L$ è $S^2 \times S^1$. Quanto vale $\det Q_L$?
5. Fai scorrere una componente del link di Hopf con framing $0$, $0$ sull'altra. Qual è la nuova matrice?
:::
