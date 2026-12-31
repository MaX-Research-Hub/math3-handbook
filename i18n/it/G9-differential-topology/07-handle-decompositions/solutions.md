---
title: Soluzioni
source: content/G9-differential-topology/07-handle-decompositions/solutions.md
source_hash: "0f2438bf"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hndl-opening
1. Il disco con due strisce diritte affiancate ha tre circonferenze di bordo. Quindi servono tre coperchi. La superficie è una sfera, con $\chi = 1 - 2 + 3 = 2$.
2. Un bordo. Un filo lungo di esso attraversa tutti e quattro i lati delle strisce prima di tornare indietro.
3. È una palla $D^n$ per ogni $\lambda$, dopo che gli spigoli sono stati arrotondati. I mattoni differiscono solo per la parte di bordo che incolliamo.
4. Tutti e due hanno un disco e una striscia, quindi $\chi = 1 - 1 = 0$.
:::

::: answer chk:hndl-handles
1. La sfera di attaccamento e la sfera di cintura sono $S^0$ e $S^2$ per l'indice $1$, $S^1$ e $S^1$ per l'indice $2$, $S^2$ e $S^0$ per l'indice $3$.
2. Quella proposizione incolla lungo componenti di bordo intere. I due estremi di una striscia sono intervalli nelle circonferenze di bordo e agli estremi di questi intervalli il risultato ha degli spigoli, almeno all'inizio.
3. L'angolo $3\pi/2$: mezzo giro dal lato di $W$ e un quarto di giro dal mattone.
4. Nel Passo 2 e nel Passo 3. Nel Passo 2 il campo deve attraversare l'angolo arrotondato da dentro verso fuori, e per questo si usano sia $\eta s > 0$ sia $\eta t > 0$. Nel Passo 3 una linea di flusso che ha lasciato l'attaccamento non deve tornare indietro.
5. Due. Per la parte 3 della @prop:hndl-isotopy i framing corrispondono alle classi di omotopia di applicazioni $S^1 \to \mathrm{O}(1) = \{ \pm 1 \}$. Danno lo stesso risultato, poiché il riflesso $y \mapsto -y$ di $D^1$ si prolunga al mattone.
:::

::: answer chk:hndl-morse
1. Sul lato $|\mathbf{x}|^2 = \varepsilon$ del prodotto si ha $f = c - \varepsilon + |\mathbf{y}|^2$. Questo è maggiore di $c - \varepsilon$ per $\mathbf{y} \neq \mathbf{0}$, quindi solo la sfera di attaccamento sta sul livello $c - \varepsilon$. Con il fattore l'intero lato $|x| = 1$ sta su questo livello, per l'@eq:hndl-morse-level.
2. Un $n$-manico. Una componente dell'insieme di livello che è una piccola sfera $S^{n-1}$ si riduce a un punto e scompare.
3. Per definizione è un prodotto, $W \cong V \times [0, 1]$.
4. Sì. Il manico seguono l'ordine dei valori critici, e due funzioni di Morse possono avere i punti critici in ordini diversi. Il @thm:hndl-rearrangement li dispone nell'ordine degli indici.
:::

::: answer chk:hndl-order
1. Nel conteggio delle dimensioni. Per $\mu = \lambda + 1$ le dimensioni della sfera di attaccamento e della sfera di cintura hanno somma $\dim N$. Un'applicazione trasversale non manca la sfera di cintura ma la incontra in un numero finito di punti.
2. Il coperchio diventa un disco, il disco diventa un coperchio e la striscia diventa una striscia. La superficie è la stessa, quindi la striscia ha di nuovo un mezzo giro. Si ottiene una decomposizione della stessa forma.
3. L'1-manico deve unire la palla al collare $V \times [0, 1]$, poiché $W$ è connesso. Quindi $V$ è connesso e $W \cong V \times [0, 1]$ per l'@ex:hndl-ball-pair.
4. No. La funzione della @prop:hndl-function ha un massimo su una varietà compatta, quindi c'è almeno un 3-manico.
:::

::: answer chk:hndl-complex
1. Per ogni striscia con un mezzo giro il coperchio la percorre due volte nella stessa direzione. Quindi $D_1 = 0$ e $D_2 = \begin{pmatrix} 2 \\ 2 \end{pmatrix}$ per opportune orientazioni. Perciò $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$ e $H_2 = 0$.
2. Il segno in un incrocio richiede un'orientazione della sfera di attaccamento e una dello spazio normale alla sfera di cintura. Le orientazioni delle anime le danno tutte e due.
3. La trasposta. Per l'@eq:hndl-dual-matrix $D_2^* = (-1)^{\lambda+1} D_2^{\mathsf{T}} = D_2^{\mathsf{T}}$.
4. $H_2(W) = \mathbb{Z}$, e $H_1(W, \partial W) \cong H^3(W) = 0$ per l'@eq:hndl-duality, poiché $W$ non ha manici di indice $3$ e $H_2(W)$ è libero.
5. No. La sua caratteristica di Eulero è $2 + 3 = 5$, e per l'@eq:hndl-euler-boundary la caratteristica di Eulero di un bordo è pari.
:::

::: answer chk:hndl-slides
1. È una striscia attorta. Percorre una volta l'half turn di $h_j$ in aggiunta alla sua direzione propria.
2. $D_\lambda' D_{\lambda+1}' = D_\lambda P P^{-1} D_{\lambda+1} = D_\lambda D_{\lambda+1} = 0$.
3. Allora $v$ e $w$ nell'@eq:hndl-finger-chart hanno almeno una coordinata ognuno. Possiamo far ruotare il riferimento lungo l'arco in modo che una direzione di $v$ e una di $w$ cambino segno. Il determinante mantiene il suo segno, e la sfera $S_i$ arriva in $B_j$ con l'altra orientazione.
4. $D_1$ riceve una nuova colonna di zeri, poiché gli estremi del nuovo 1-manico stanno sulla stessa componente dello 0-manico. $D_2$ riceve una nuova riga e una nuova colonna, con $\pm 1$ dove si incontrano e $0$ altrove. $D_3$ riceve una nuova riga, ed essa è $0$ poiché $D_2D_3 = 0$.
:::

::: answer chk:hndl-surfaces
1. Segui i bordi secondo la regola della @fig:hndl-surface-edges. Ci sono due circonferenze di bordo. Quindi un coperchio non basta. Con due coperchi $\chi = 1 - 2 + 2 = 1$ e la superficie è $\mathbb{R}P^2$.
2. Per il @lem:hndl-three-bands ogni toro conta come due piani proiettivi. Quindi è $\#^5 \, \mathbb{R}P^2$, con $\chi = -3$.
3. Nel caso in cui tutte le strisce siano piane. Se nessuna striscia $b$ avesse i suoi piedi sulle due circonferenze di bordo diverse dell'anello, allora $\partial A$ avrebbe almeno due componenti.
4. No. Uno scorrimento è un diffeomorfismo del disco con le sue strisce, e il numero di circonferenze di bordo è un invariante.
:::

::: answer chk:hndl-low
1. La funzione dà uno 0-manico e un 3-manico, quindi due palle e il genere $0$. Una coppia standard di indici $1$ e $2$ dà il genere $1$.
2. Due dischi sono sostituiti con un tubo. Il risultato è un toro se il tubo rispetta l'orientazione, e una bottiglia di Klein se non lo fa.
3. $\det \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix} = 5$, e una matrice con un elemento $1$ ha un conucleo ciclico. Quindi il gruppo è $\mathbb{Z}/5$.
4. Il determinante è $0$, poiché $H_1(S^2 \times S^1) = \mathbb{Z}$ è infinito.
5. Per l'@eq:hndl-slide-form è $\begin{pmatrix} \pm 2 & 1 \\ 1 & 0 \end{pmatrix}$. Il framing della componente che si muove è ora $\pm 2$.
:::

::: answer chk:hndl-computing
1. Vale $D_2 = 3 \cdot (1, 2)^{\mathsf{T}}$, e $(1, 2)$ è parte di una base di $\mathbb{Z}^2$. Quindi $H_1 = \mathbb{Z}/3 \oplus \mathbb{Z}$, e $h_1 + 2h_2$ genera la parte finita.
2. La riga di $g_2$. Diventa riga $2$ meno riga $1$.
3. Non lo sappiamo. L'elemento conta gli incroci con i segni. Possono esserci tre incroci con i segni $+$, $+$, $-$, e una coppia standard ha un solo incrocio. Il Capitolo 9 elimina gli incroci in eccesso, sotto alcune condizioni.
:::

::: answer chk:hndl-g18-link
1. La 4-varietà è la somma connessa sul bordo $W_L \natural W_{L'}$, quindi il nuovo bordo è $\partial W_L \# \partial W_{L'}$. La matrice di allacciamento ha i blocchi $Q_L$ e $Q_{L'}$ sulla diagonale e $0$ altrove, poiché nodi separati non sono allacciati.
:::

## Esercizi

::: solution exr:hndl-annulus-mobius
1. Un disco con una striscia diritta è un anello, e un disco con una striscia attorta è un nastro di Möbius. Serve un 0-manici, e senza un secondo manici si ottiene un disco. Quindi il numero minimo è due manici.
2. Rispetto a una circonferenza $V$, l'anello è un collare di $V$, e non serve alcun manico. Sia $V$ composto da tutte e due le circonferenze. Per l'@eq:hndl-euler $0 = c_0 - c_1 + c_2$. L'anello non ha nessuna componente di bordo esterna a $V$, quindi una funzione su di esso ha un massimo interno e $c_2 \geq 1$. Quindi $c_1 \geq 1$. Un 1-manico e un 2-manico bastano: si capovolge la decomposizione della parte 1 (@prop:hndl-dual). La striscia unisce i due collari, e il coperchio chiude il buco.
:::

::: solution exr:hndl-extreme-index
Per l'indice $0$ la sfera di attaccamento è vuota e la sfera di cintura è tutta la sfera $S^{n-1}$, il bordo di una nuova palla. Per $n \geq 2$ il bordo superiore ottiene una nuova componente.

Per l'indice $n$ la sfera di attaccamento è $S^{n-1}$ e la sfera di cintura è vuota. Il manico copre una componente intera del bordo superiore, e questa componente scompare.

Per $n = 1$ la sfera $S^0$ è fatta di due punti, quindi due componenti compaiono o scompaiono.
:::

::: solution exr:hndl-count
1. Una varietà chiusa di dimensione dispari ha $\chi = 0$ (@prop:pdual-odd-euler). Quindi $1 - 5 + c_2 - 1 = 0$ e $c_2 = 5$.
2. $\chi = 1 + b + 1 = b + 2$. Non esistono due indici che differiscano di $1$, quindi tutte le applicazioni $d$ sono $0$. I gruppi sono $\mathbb{Z}$, $0$, $\mathbb{Z}^b$, $0$, $\mathbb{Z}$.
3. Per il @thm:hndl-boundary-operator $H_\lambda$ è un quoziente di un sottogruppo di $\mathbb{Z}^{c_\lambda}$, quindi $c_\lambda$ è almeno il rango di $H_\lambda$. Questi ranghi sono $1$, $2g$, $1$. Quindi ci sono almeno $2g + 2$ manici, e un disco con $2g$ strisce e un coperchio ha questo numero.
:::

::: solution exr:hndl-dual-projective
1. La decomposizione duale ha di nuovo un manico di ogni indice. La sua striscia ha un mezzo giro, poiché la superficie è $\mathbb{R}P^2$. Quindi per l'@ex:hndl-projective-plane si ha $D_1^* = (0)$ e $D_2^* = (\pm 2)$.
2. Con $n = 2$ la formula darebbe $D_2^* = -D_1^{\mathsf{T}} = (0)$ e $D_1^* = D_2^{\mathsf{T}} = (\pm 2)$. Tutti e due sono falsi. La dimostrazione dell'@eq:hndl-dual-matrix orienta l'anima del manico duale con l'aiuto di un'orientazione di $W$, e $\mathbb{R}P^2$ non ne ha nessuna. Con coefficienti in $\mathbb{Z}/2$ nessuna orientazione è necessaria, e tutte e quattro le matrici sono $0$.
:::

::: solution exr:hndl-sphere-product
1. Taglia ogni sfera in due dischi, $S^p = D_-^p \cup D_+^p$ e $S^q = D_-^q \cup D_+^q$. Il pezzo $D_-^p \times D_-^q$ è una palla, lo 0-manico.

Il pezzo $D_+^p \times D_-^q$ è un $p$-manico. La sua sfera di attaccamento è $\partial D_-^p \times 0$. Dopo questo passaggio si ha $S^p \times D_-^q$, con bordo $S^p \times \partial D_-^q$. Il pezzo $D_-^p \times D_+^q$ è un $q$-manico, attaccato lungo $D_-^p \times \partial D_+^q$, e la sua sfera di attaccamento è $0 \times \partial D_-^q$. L'ultimo pezzo $D_+^p \times D_+^q$ è attaccato lungo tutto il suo bordo. Quindi è un $(p+q)$-manico.

Le due sfere di attaccamento stanno in $S^{p+q-1} = \partial(D_-^p \times D_-^q)$. Sono le sfere $S^{p-1}$ e $S^{q-1}$ nei due fattori di $\mathbb{R}^p \times \mathbb{R}^q$. Limitano i dischi $D_-^p \times 0$ e $0 \times D_-^q$, e questi dischi si incontrano in un punto, in modo trasversale. Così le due sfere sono legate una volta, come le due circonferenze del link di Hopf per $p = q = 2$.

2. Sia $n = p + q$. La varietà $S^p \times S^q$ è chiusa e orientabile. È inoltre connessa e c'è un singolo $n$-manico. Quindi $H_n = \mathbb{Z}$ è il nucleo di $D_n$, e $D_n = 0$. Per lo stesso motivo $D_1 = 0$: c'è un singolo 0-manico e $H_0 = \mathbb{Z}$.

Se $\lambda$ non è né $1$ né $n$, allora $D_\lambda$ può essere diverso da $0$ solo quando $\{ \lambda - 1, \lambda \} = \{ p, q \}$. Allora la sfera di cintura dell'indice di indice $\lambda - 1$ e la sfera di attaccamento dell'altro non si incontrano. Poni ad esempio $q = p + 1$. La sfera di cintura del $p$-manico sta in $\operatorname{int} D_+^p \times \partial D_-^q$, mentre la sfera di attaccamento del $q$-manico sta in $D_-^p \times \partial D_-^q$. Per $p = q + 1$ si scambiano i due fattori.

Quindi l'omologia è libera, con un generatore in ognuno dei gradi $0$, $p$, $q$ e $p + q$. Per $p = q$ questo significa $\mathbb{Z}^2$ nel grado $p$.
:::

::: solution exr:hndl-torus-slope
1. Sia $S$ la curva. I numeri $p$ e $q$ sono coprimi, quindi $(p, q)$ è una colonna di una matrice in $\mathrm{GL}_2(\mathbb{Z})$. Questa matrice dà un diffeomorfismo del toro che manda $S^1 \times 1$ in $S$. Quindi il toro tagliato lungo $S$ è un anello. Il 2-manico ne chiude i due bordi con due dischi, quindi $\partial W$ è una sfera.
2. $W$ ha uno 0-manico, un 1-manico e un 2-manico. Per il @thm:svk-attach-cell $\pi_1(W) = \mathbb{Z}/p$. Questo è $\mathbb{Z}$ per $p = 0$. Le matrici sono $D_1 = (0)$ e $D_2 = (p)$. Quindi $H_2(W) = 0$ per $p \geq 1$ e $H_2(W) = \mathbb{Z}$ per $p = 0$.
3. Incolla un 3-manico alla sfera $\partial W$. Il 2-manico e il 3-manico insieme formano un secondo toro solido il cui meridiano è $S$. Per l'@ex:hndl-lens-matrices la varietà chiusa è $S^3$ per $p = 1$ e lo spazio lenticolare $L(p, q)$ per $p \geq 2$. Per $p = 0$ la curva $S$ è un meridiano di $V$, e per l'@ex:tubn-solid-tori otteniamo $S^2 \times S^1$. Quindi $W$ è questa varietà privata di una palla aperta. Per $S^3$ il resto è una palla, per l'osservazione dopo il @cor:tubn-disc-complement.
:::

::: solution exr:hndl-surface-one-disc
Prendi una decomposizione della superficie con dischi, strisce e coperchi. Sia $\Gamma$ il grafo con un vertice per ogni disco e un arco per ogni striscia.

*Il grafo è connesso.* Ogni coperchio è incollato lungo una circonferenza, quindi senza i coperchi la superficie resta comunque connessa. L'unione dei dischi e delle strisce è connessa esattamente quando lo è $\Gamma$.

*Un passo.* Se ci sono due o più dischi, allora qualche striscia $h$ unisce due dischi diversi $D_1$ e $D_2$, poiché $\Gamma$ è connesso. Disegnali: $D_1 \cup h \cup D_2$ è di nuovo un disco. Gli estremi di tutte le altre strisce stanno sul bordo di questo nuovo disco, e i coperchi restano come sono. Abbiamo un disco e una striscia in meno, e il grafo è ancora connesso. Dopo un numero finito di passi si ha un solo disco.

*Dall'alto.* Ora leggi la figura capovolta. I coperchi sono dischi, le strisce sono strisce e il disco è un coperchio. Con gli stessi passaggi il numero dei coperchi scende a uno. Ogni passaggio elimina un coperchio e una striscia, e il numero dei dischi non cambia.
:::

::: solution exr:hndl-simply-connected
1. Se $\pi_1(\Sigma)$ è banale, allora $H_1(\Sigma) = 0$. Sia $\Sigma$ un disco con $k \geq 1$ strisce e un coperchio. Allora $D_1 = 0$ e $D_2$ ha una colonna con $k$ elementi. Per $k \geq 2$ il gruppo $H_1 = \mathbb{Z}^k / D_2\mathbb{Z}$ è infinito. Per $k = 1$ la striscia è attorta, poiché un coperchio chiude la superficie. Quindi $H_1 = \mathbb{Z}/2$. Quindi $k = 0$ e $\Sigma$ è $S^2$. Nell'elenco @eq:hndl-surface-list tutte le altre superfici hanno $k \geq 1$.
2. Per la @prop:hndl-one-zero-handle con $V = \emptyset$ e $V' = \partial F$, la superficie $F$ ammette una decomposizione con uno 0-manico e nessun 2-manico. Sia $c$ il numero degli 1-manici. Per il @lem:hndl-core $F$ ha lo stesso tipo di omotopia di un grafo con un vertice e $c$ archi, quindi $\pi_1(F)$ è libero con $c$ generatori. È banale, quindi $c = 0$. Perciò $F$ è uno 0-manico, un disco.
:::

::: solution exr:hndl-boundary-sum
Sia $X = W \natural W'$. Gli insiemi $\operatorname{int} W$ e $\operatorname{int} W'$ sono aperti disgiunti di $\operatorname{int} X$. Il prolungamento per zero delle classi a supporto compatto dà le applicazioni
$$ e \colon H^{2k}(W, \partial W) \to H^{2k}(X, \partial X) , \qquad e' \colon H^{2k}(W', \partial W') \to H^{2k}(X, \partial X) . $$

*Formano una base.* Per la naturalezza del prodotto cap $D(e(a)) = i_*D(a)$ rispetto all'inclusione $i \colon W \to X$, e lo stesso vale per $e'$. A meno di omotopia $X$ è $W$ e $W'$ con un arco che le unisce. Quindi $H_{2k}(X) = H_{2k}(W) \oplus H_{2k}(W')$. Poiché $D$ è un isomorfismo per tutte e tre le varietà, $e \oplus e'$ è un isomorfismo.

*Il prodotto.* Vale $e(a) \smile e(b) = e(a \smile b)$ e $e$ conserva il valore sulla classe dell'orientazione. Quindi $Q_X(e(a), e(b)) = Q_W(a, b)$. Le classi $e(a)$ e $e'(a')$ hanno supporti disgiunti e il loro prodotto è $0$. Quindi $Q_X = Q_W \oplus Q_{W'}$. Su $\mathbb{R}$ scegli una matrice diagonale per ognuna delle due forme e conta i segni: $\sigma(X) = \sigma(W) + \sigma(W')$.

*Il link.* Metti $L$ e $L'$ in due palle disgiunte di $S^3$, con gli stessi framing. Lo 0-manico è $D^4 = D^4 \natural D^4$, e i manici di $L$ e di $L'$ sono attaccati a parti diverse. Quindi questo link dà $W_L \natural W_{L'}$.
:::

::: solution exr:hndl-free-group
1. Per il @lem:hndl-core $W$ ha il tipo di omotopia di una palla con $g$ archi. Si restringe la palla a un punto. Si ottiene un bouquet di $g$ circonferenze e il suo gruppo fondamentale è libero con $g$ generatori (@prop:svk-wedge).
2. Il gruppo $\pi_1(T^2 \times [0, 1]) = \mathbb{Z}^2$ è abeliano e non ciclico. Un gruppo libero è abeliano solo se ha al più un generatore, e in tal caso è ciclico. Quindi il toro spesso è escluso. Per una 3-varietà chiusa $M$ il gruppo $H_3(M; \mathbb{Z}/2)$ non è $0$. Il tipo di omotopia di un grafo darebbe $0$.
:::

::: solution exr:hndl-lens-sum
1. Sia $W$ lo spazio $L(p, q)$ privato di una palla aperta e $W'$ lo stesso per $L(p', q')$. Prendi le loro decomposizioni con i manici di indice $0$, $1$, $2$ dell'@exr:hndl-torus-slope. La somma è $M = W \cup (S^2 \times [0, 1]) \cup W'$.

Taglia la sfera in due dischi, $S^2 = D_- \cup D_+$. Il pezzo $D_- \times [0, 1]$ è un 1-manico che unisce $W$ e $W'$. Il pezzo $D_+ \times [0, 1]$ è una palla che viene attaccata lungo tutto il proprio bordo, un 3-manico. I due 0-manici e l'1-manico di giunzione formano una palla (@ex:hndl-ball-pair). I manici di $W$ e quelle di $W'$ vengono attaccate a parti diverse del suo bordo.

Abbiamo quindi uno 0-manico, due manici di indice $1$, due di indice $2$ e un 3-manico. La circonferenza di attaccamento di ogni 2-manico incontra solo l'1-manico della propria parte. Perciò
   $$ D_1 = 0 , \qquad D_2 = \begin{pmatrix} p & 0 \\ 0 & p' \end{pmatrix} , \qquad D_3 = 0 , $$
   dove $D_3 = 0$ poiché $M$ è chiusa e orientata. L'omologia è $\mathbb{Z}$, $\mathbb{Z}/p \oplus \mathbb{Z}/p'$, $0$, $\mathbb{Z}$.

2. Siano $h_1, h_2$ i 2-manici e $g_1, g_2$ gli 1-manici. Un possibile elenco è questo, e `TestSum` in `examples/G9/handles` lo ripete:

| Slide | Volte | Matrice dopo |
   | --- | --- | --- |
   | $h_2$ su $h_1$ | $1$ | $\begin{pmatrix} 2 & 2 \\ 0 & 3 \end{pmatrix}$ |
   | $g_1$ su $g_2$ | $1$ | $\begin{pmatrix} 2 & 2 \\ -2 & 1 \end{pmatrix}$ |
   | $h_1$ su $h_2$ | $2$ | $\begin{pmatrix} 6 & 2 \\ 0 & 1 \end{pmatrix}$ |
   | $g_2$ su $g_1$ | $2$ | $\begin{pmatrix} 6 & 0 \\ 0 & 1 \end{pmatrix}$ |

Quindi $H_1(M) = \mathbb{Z}/6$, e $M$ e $L(6, 1)$ hanno la stessa omologia.

3. No. Per il @thm:svk-attach-cell $\pi_1(M)$ ha due generatori $a$, $b$ e le relazioni $a^2 = b^3 = 1$. La regola $a \mapsto (1\,2)$, $b \mapsto (1\,2\,3)$ definisce un omomorfismo suriettivo sul gruppo simmetrico $S_3$. Quindi $\pi_1(M)$ non è abeliano, mentre $\pi_1(L(6, 1)) = \mathbb{Z}/6$ lo è.
:::

::: solution exr:hndl-heegaard-genus
1. Prendi la decomposizione e le parti $H_1$ e $H_2$ dalla dimostrazione della @prop:hndl-heegaard, con $g$ manici di indice $1$ e $g'$ di indice $2$. Per l'@eq:hndl-euler-boundary con $n = 3$
   $$ \chi(\Sigma) = 2\chi(H_1) = 2(1 - g) , \qquad \chi(\Sigma) = 2\chi(H_2) = 2(1 - g') . $$
   Quindi $g = g'$ e $\chi(M) = 1 - g + g' - 1 = 0$. Questo calcolo non richiede un'orientazione.

2. Il corpo con manici $H_2$, visto da $\Sigma$, è composto da manici di indice $2$ e $3$. Quindi $M$ si ottiene da $H_1$ attaccando celle di dimensione $2$ e $3$, a meno di omotopia. Per il @thm:svk-attach-cell e la @prop:svk-higher-cells, $\pi_1(M)$ è un quoziente di $\pi_1(H_1)$, un gruppo libero con $g$ generatori (@exr:hndl-free-group). Quindi le immagini di questi generatori generano $\pi_1(M)$. Per $T^3$ il gruppo è $\mathbb{Z}^3$, e il suo quoziente $(\mathbb{Z}/2)^3$ non può essere generato da meno di tre elementi.

3. Su $T^3 = \mathbb{R}^3/\mathbb{Z}^3$ considera $f(x, y, z) = \cos 2\pi x + \cos 2\pi y + \cos 2\pi z$. I punti critici hanno tutte le coordinate in $\{ 0, \frac12 \}$. Sono non degeneri e l'indice è il numero delle coordinate nulle. Quindi i valori sono $-3$ per un punto di indice $0$, $-1$ per tre punti di indice $1$, $1$ per tre di indice $2$ e $3$ per uno di indice $3$. Per il @thm:hndl-morse $\{ f \leq 0 \}$ è una palla con tre 1-manici, ed è orientabile. Quindi è $V_3$ per l'@ex:hndl-solid. La traslazione di $(\frac12, \frac12, \frac12)$ cambia il segno di $f$ e la scambia con $\{ f \geq 0 \}$. Quindi la superficie $f = 0$ dà uno spezzamento di genere $3$.
:::

::: solution exr:hndl-hopf-attaching
1. La palla piccola è $\{ |z_0|^2 + |z_1|^2 < \delta |z_2|^2 \}$. Su $W$ la coppia $(z_0, z_1)$ non è $0$. Quindi $([z_0, z_1, z_2], t) \mapsto [z_0, z_1, (1 - t)z_2]$ è una retrazione per deformazione di $W$ sulla retta $z_2 = 0$. Il 4-manico è la palla con coordinate $(z_0/z_2, z_1/z_2)$ e il suo bordo è una sfera $S^3$ attorno a $0$. La retrazione manda il punto $(z_0, z_1)$ di questa sfera in $[z_0, z_1]$.
2. Vale $\varphi_1(z, y) = z \cdot (\sqrt{1 - r^2|y|^2}, \, ry)$. Quindi, fissato $y$, la curva è un'orbita della moltiplicazione per i numeri $z \in S^1$, e $h$ ha valore costante $[\sqrt{1 - r^2|y|^2}, \, ry]$ su di essa. Le fibre $y = 0$ e $y = 1$ hanno numero di allacciamento $1$ per l'@ex:hndl-unknot-framings. Le coppie ordinate di due punti distinti di $\mathbb{C}P^1$ formano uno spazio connesso. Se una tale coppia si muove lungo un cammino, le due fibre si muovono senza incontrarsi e il numero di allacciamento è costante. Quindi tutte le coppie di fibre sono legate una volta.
3. Supponi che $h$ sia omotopa a un'applicazione costante. Allora $h$ si prolunga a un'applicazione $D^4 \to \mathbb{C}P^1$. Insieme alla retrazione $W \to \mathbb{C}P^1$ dà una retrazione $r \colon \mathbb{C}P^2 \to \mathbb{C}P^1$. Sia $x$ un generatore di $H^2(\mathbb{C}P^2)$ e $x'$ la sua restrizione a $\mathbb{C}P^1$. La restrizione $H^2(\mathbb{C}P^2) \to H^2(\mathbb{C}P^1)$ è un isomorfismo, poiché $\mathbb{C}P^2$ ha una cella in più, di dimensione $4$. Quindi $x = r^*x'$ e $x \smile x = r^*(x' \smile x') = 0$, poiché $H^4(\mathbb{C}P^1) = 0$. Invece $x \smile x$ genera $H^4(\mathbb{C}P^2)$ (@thm:cup-projective). Questa è una contraddizione.
:::

::: solution exr:hndl-surgery-product
1. La palla $D^{p+q+1}$ è $D^{p+1} \times D^q$ con lo spigolo arrotondato (@ex:tubn-disc-product). Quindi
   $$ S^{p+q} = (S^p \times D^q) \cup (D^{p+1} \times S^{q-1}) , $$
   e il primo pezzo è il tubo standard di $S^p$. La chirurgia lo rimuove e incolla una seconda copia di $D^{p+1} \times S^{q-1}$ lungo $S^p \times S^{q-1}$ con l'identità. Due copie di $D^{p+1}$, incollate con l'identità di $S^p$, danno $S^{p+1}$. Il risultato è $S^{p+1} \times S^{q-1}$.
2. La palla $D^{p+1} \times D^q$ riceve il manico $D^{p+1} \times D^q$ lungo $S^p \times D^q$, con l'identità. Si ottiene $S^{p+1} \times D^q$ e il suo bordo è la varietà della parte 1.
3. Ora il punto $(x, y)$ del nuovo pezzo viene incollato a $(x, A(x)y)$ in quello vecchio, per $x \in S^p$ e $y \in S^{q-1}$. Le proiezioni dei due pezzi su $D^{p+1}$ coincidono su $S^p \times S^{q-1}$, quindi definiscono un'applicazione verso $D^{p+1} \cup D^{p+1} = S^{p+1}$. Si prolunga $A$ a un collare di $S^p$ ponendo $A(x)$ su ogni raggio. Allora i due pezzi sono banalizzazioni sui due dischi e il cambiamento tra essi è $(x, y) \mapsto (x, A(x)y)$. Quindi si tratta di un fibrato con fibra $S^{q-1}$. È il fibrato in sfere del fibrato vettoriale su $S^{p+1}$ con funzione di incollaggio $A$.
:::

::: solution exr:hndl-unimodular
1. Sia $Q$ una matrice con $c$ righe. Si comincia con $c$ nodi banali in palle disgiunte. Si modifica $\operatorname{lk}(K_i, K_j)$ di $\pm 1$ senza cambiare gli altri numeri di allacciamento. Si prende una piccola circonferenza $\mu$ attorno a $K_i$, con una qualsiasi delle due orientazioni. Limita un piccolo disco che incontra $K_i$ una sola volta e nessun altro nodo. Si unisce $K_j$ a $\mu$ con una striscia sottile che evita il resto del link e rispetta le orientazioni. Il nuovo nodo $K_j'$ è omologo a $K_j + \mu$ nel complementare degli altri nodi. Quindi $\operatorname{lk}(K_i, K_j)$ cambia di $\operatorname{lk}(K_i, \mu) = \pm 1$, mentre $\operatorname{lk}(K_k, K_j)$ resta invariato per $k \neq i$. Dopo un numero finito di passi tutti i numeri di allacciamento sono quelli voluti. Infine si dà a $K_i$ il framing $q_{ii}$. Ogni intero è realizzabile per la parte 3 della @prop:hndl-isotopy.
2. Per la parte 3 della @prop:hndl-linking-matrix la condizione è $\det Q = \pm 1$. Con due righe
   $$ Q = \begin{pmatrix} a & k \\ k & b \end{pmatrix} , \qquad ab = k^2 + 1 \ \text{ oppure } \ ab = k^2 - 1 . $$
   Si sceglie quindi un intero $k$, un divisore $a$ di uno dei due numeri, positivo o negativo, e si prende $b$ come quoziente. Per $k = \pm 1$ il secondo numero è $0$. Allora una delle due, $a$ o $b$, è $0$ e l'altra è un intero qualsiasi.
3. La matrice è $\begin{pmatrix} n_1 & 1 \\ 1 & n_2 \end{pmatrix}$. Ha un elemento $1$, quindi il primo elemento della forma normale è $1$ e il conucleo è ciclico di ordine $|n_1n_2 - 1|$. I framing $n_1 = 1$ e $n_2 = m + 1$ danno ordine $m$, per ogni $m \geq 1$.
:::

::: solution exr:hndl-poincare-sphere
*Il programma.* I rami del grafo stanno in tubi attorno a tre circonferenze che sono parallele tra loro. una chirurgia sul nodo centrale mantiene il prodotto con una circonferenza all'esterno dei tubi. Una chirurgia su un ramo trasforma il tubo in un nuovo toro solido.

*Uno strumento.* Sia $F$ una superficie compatta, connessa e orientabile con almeno due componenti di bordo, e sia $B$ una di esse. Incolla un toro solido a $F \times S^1$ lungo $B \times S^1$ in modo che il suo meridiano intersechi ogni circonferenza $x \times S^1$, con $x \in B$, una volta. Allora il risultato è $\hat{F} \times S^1$ con $\hat{F} = F \cup_B D^2$, per un diffeomorfismo che rispetta le circonferenze $x \times S^1$. Per la dimostrazione scegli la coordinata $\theta$ su $B$ tale che il meridiano sia $s = m\theta$ a meno di isotopia, per un intero $m$. Collega $B$ a un'altra componente di bordo con un arco in $F$. Sia $u \colon F \to S^1$ un'applicazione liscia che compie un giro attorno alla circonferenza attraverso una striscia sottile lungo l'arco ed è costante fuori dalla striscia. Per una direzione opportuna del giro il suo grado su $B$ è $1$. Il diffeomorfismo $(x, s) \mapsto (x, s - m u(x))$ di $F \times S^1$, scritto additivamente, rende il meridiano isotopo a $B \times 0$. Ora il toro solido è $D^2 \times S^1$ con lo stesso secondo fattore.

*Il nodo centrale.* Sia $K_0$ il nodo del vertice centrale. Il resto di un piccolo tubo di $K_0$ in $S^3$ è un toro solido $D^2 \times S^1$. Le sue circonferenze $x \times S^1$ sono meridiani di $K_0$, e due qualsiasi di esse hanno numero di allacciamento $0$, come le curve parallele di $\varphi_0$ nell'@ex:hndl-unknot-framings. I tre vicini di $K_0$ nel legame sono circonferenze del tipo $x_i \times S^1$. Gli altri nodi del ramo $i$ si trovano vicino al primo. Quindi l'intero ramo è contenuto in $U_i = E_i \times S^1$, con dischi disgiunti $E_1, E_2, E_3 \subset D^2$.

La chirurgia su $K_0$ incolla un toro solido il cui meridiano è una curva parallela di $K_0$ con il framing $2$. Interseca la circonferenza $x \times S^1$ una volta. Con lo strumento con $F = D^2 \setminus \bigcup \operatorname{int} E_i$ il risultato è $P \times S^1$, dove $P$ è una sfera priva di tre dischi aperti. Quindi $M = (P \times S^1) \cup T_1 \cup T_2 \cup T_3$, dove $T_i$ deriva da $U_i$ con la chirurgia sul ramo $i$.

1. *$T_i$ è un toro solido.* Sia il ramo costituito da $J_1, \dots, J_k$, dove $J_1$ è l'anima di $U = U_i$. Al di fuori di un tubo di $J_1$ il toro solido $U$ è $S^1 \times S^1 \times [0, 1]$. Il primo fattore è il meridiano $m_1$ di $J_1$. Per $k = 1$ si tratta solo di un collare, e $T_i$ è il toro solido della chirurgia con un collare.

Sia $k \geq 2$. Il nodo $J_2$ è un meridiano di $J_1$, una delle circonferenze del primo fattore. Sia $U'$ un tubo di esso che contiene $J_2, \dots, J_k$. Il resto di $U'$ in $S^1 \times S^1 \times [0, 1]$ è una sfera priva di tre dischi aperti, per la circonferenza $m_1$. Il toro solido della chirurgia su $J_1$ ha un meridiano che percorre una volta $J_1$. Quindi incontra $m_1$ una volta. Per il risultato il risultato è un anello per la circonferenza, che è un collare di $\partial U'$. Quindi la chirurgia su $J_1, \dots, J_k$ in $U$ dà lo stesso risultato della chirurgia su $J_2, \dots, J_k$ in $U'$. Per induzione su $k$ si ottiene un toro solido.

*La classe di $t$.* Sia $m_j$ il meridiano di $J_j$ e sia $m_0 = t$, il meridiano di $K_0$. L'omologia di $U$ private dei nodi $J_1, \dots, J_k$ è l'omologia del complementare del link $K_0, J_1, \dots, J_k$ in $S^3$. È libera con base $m_0, \dots, m_k$, e i coefficienti di una curva sono i suoi numeri di allacciamento con questi nodi. La chirurgia su $J_j$ uccide la curva parallela di $J_j$ con il framing $2$. Quindi $H_1(T_i)$ ha le relazioni
   $$ m_{j-1} + 2m_j + m_{j+1} = 0 , \qquad 1 \leq j \leq k , \quad m_{k+1} = 0 . $$
   Dall'ultima risalendo ottieni $m_{k-1} = -2m_k$, $m_{k-2} = 3m_k$ e in generale $m_{k-i} = (-1)^i (i + 1) m_k$. Quindi $m_k$ genera $H_1(T_i) \cong \mathbb{Z}$ e $t = \pm (k + 1) m_k$. I rami con $k = 1, 2, 4$ danno $\pm 2$, $\pm 3$ e $\pm 5$.

2. Sia $\gamma$ un arco in $P$ dalla circonferenza di bordo di $T_1$ a quella di $T_2$, e sia $R = \gamma \times [-\delta, \delta]$ una striscia attorno ad esso in $P$. Dividi la circonferenza in due intervalli, $S^1 = J \cup J'$. Sia
   $$ H_1 = T_1 \cup T_2 \cup (R \times J) . $$
   L'ultimo pezzo è un 1-manico $\gamma \times ([-\delta, \delta] \times J)$ che unisce i due tori solidi. Quindi $H_1$ è un corpo con manici di genere $2$ (@ex:hndl-ball-pair e @ex:hndl-solid).

Il resto è $H_2 = \bigl( (P \setminus R) \times S^1 \bigr) \cup T_3 \cup (R \times J')$. Se tagliamo $P$ lungo $\gamma$, rimane un anello attorno alla terza circonferenza di bordo. Così i primi due pezzi formano $T_3$ con un collare, un toro solido. Il pezzo $R \times J' = [-\delta, \delta] \times (\gamma \times J')$ vi è incollato lungo i due estremi $\pm \delta$. Questo è un 1-manico, e anche $H_2$ è un corpo con manici di genere $2$. Dopo che gli spigoli sono stati arrotondati, $H_1$ e $H_2$ formano uno spezzamento.

3. Siano $c_1, c_2, c_3$ le circonferenze di bordo di $P$, collegate a un punto base e orientate in modo che $c_1c_2c_3 = 1$. Allora $\pi_1(P \times S^1)$ è generato da $c_1$, $c_2$, $c_3$ e $t$, dove $t$ commuta con gli altri. Il toro solido $T_i$ aggiunge una relazione, il suo meridiano $c_i^{\alpha_i} t^{\beta_i}$. Il numero $\alpha_i$ è, a meno del segno, il numero di intersezione del meridiano con $t$ sul toro. Questo è il numero di volte che $t$ percorre $T_i$, quindi $\alpha_i = \pm 2, \pm 3, \pm 5$. Se poni anche $t = 1$, otteniamo un quoziente di $\pi_1(M)$:
   $$ \langle c_1, c_2, c_3 \mid c_1c_2c_3 = c_1^2 = c_2^3 = c_3^5 = 1 \rangle . $$
   In $A_5$ prendi $c_1 = (1\,2)(3\,4)$ e $c_2 = (2\,3\,5)$, e leggi i prodotti da sinistra a destra. Allora $c_1c_2 = (1\,3\,4\,5\,2)$ ha ordine $5$, e $c_3 = (c_1c_2)^{-1}$ soddisfa tutte le relazioni. L'ordine del sottogruppo che essi generano è divisibile per $2$, $3$ e $5$, quindi è $30$ oppure $60$. Un sottogruppo di ordine $30$ sarebbe normale, e $A_5$ è semplice. Quindi essi generano $A_5$.

Perciò $\pi_1(M)$ non è banale e $M$ non è omotopicamente equivalente a $S^3$. Per l'@ex:hndl-e8 essa ha l'omologia di $S^3$. Che $\pi_1(M)$ abbia esattamente $120$ elementi è dimostrato in [@gompfstipsicz1999].
:::

::: solution exr:hndl-random-links
1. La funzione `RandomLinks` in `examples/G9/handles/links.go` genera le matrici e usa `Smith`. Il gruppo è finito se nella forma normale ci sono quattro elementi non nulli, ed è banale se sono tutte uguali a $1$. Il test confronta il prodotto dei quattro elementi con il valore assoluto di `Determinant`, che usa un metodo diverso, per $100$ matrici. I risultati coincidono.
2. La tabella mostra un'esecuzione con il seme $2026$ e $100$ matrici per ogni $s$.

| $s$ | finita | banale |
   | --- | --- | --- |
   | $1$ | $69$ | $25$ |
   | $3$ | $97$ | $4$ |
   | $100$ | $100$ | $0$ |

Per $s = 1$ ci sono $3^{10} = 59049$ matrici. La funzione `AllLinks` le esamina tutte. Trova $44868$ gruppi finiti e $16700$ banali, quindi le proporzioni esatte sono $0.760$ e $0.283$. I conteggi $69$ e $25$ sono entro due deviazioni standard, che valgono circa $4.3$ e $4.5$.

Per un $s$ grande il determinante è un intero di grandezza $s^4$, e assume un valore fisso come $0$, $1$ o $-1$ solo raramente. Ci si aspetta quindi che quasi tutti i gruppi siano finiti e che quasi nessuno sia banale.
:::

::: solution exr:hndl-lean-matrices
Il primo fatto usa la matrice inversa, i cui elementi sono interi poiché il determinante è invertibile. Per il secondo, `step` afferma che ogni spazio ha la dimensione dell'immagine della sua applicazione, più quella dell'omologia, più quella dell'immagine dell'applicazione precedente. Nella somma alternata le immagini si cancellano.

```lean
import Mathlib.LinearAlgebra.Dimension.RankNullity
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse
import Mathlib.Algebra.Field.Rat
import Mathlib.Tactic.Ring

open Module

example {n : ℕ} (A : Matrix (Fin n) (Fin n) ℤ) (h : A.det = 1 ∨ A.det = -1)
    (v : Fin n → ℤ) : ∃ w, A.mulVec w = v := by
  have hu : IsUnit A.det := Int.isUnit_iff.mpr h
  exact ⟨A⁻¹.mulVec v, by
    rw [Matrix.mulVec_mulVec, Matrix.mul_nonsing_inv _ hu, Matrix.one_mulVec]⟩

/-- The dimension of the homology at `B` for `A → B → C`. -/
noncomputable def homologyDim {A B C : Type} [AddCommGroup A] [Module ℚ A]
    [AddCommGroup B] [Module ℚ B] [AddCommGroup C] [Module ℚ C]
    (f : A →ₗ[ℚ] B) (g : B →ₗ[ℚ] C) : ℕ :=
  finrank ℚ (LinearMap.ker g ⧸ (LinearMap.range f).submoduleOf (LinearMap.ker g))

example (C : ℕ → Type) [∀ k, AddCommGroup (C k)] [∀ k, Module ℚ (C k)]
    [∀ k, FiniteDimensional ℚ (C k)] (d : ∀ k, C (k + 1) →ₗ[ℚ] C k)
    (hd : ∀ k, d k ∘ₗ d (k + 1) = 0) (n : ℕ) (h0 : d 0 = 0) (hn : d (n + 1) = 0) :
    ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (n + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) := by
  have step : ∀ k, (finrank ℚ (C (k + 1)) : ℤ) = finrank ℚ (LinearMap.range (d k)) +
      homologyDim (d (k + 1)) (d k) + finrank ℚ (LinearMap.range (d (k + 1))) := by
    intro k
    have hle : LinearMap.range (d (k + 1)) ≤ LinearMap.ker (d k) :=
      LinearMap.range_le_ker_iff.mpr (hd k)
    have h1 := LinearMap.finrank_range_add_finrank_ker (d k)
    have h2 := Submodule.finrank_quotient_add_finrank
      ((LinearMap.range (d (k + 1))).submoduleOf (LinearMap.ker (d k)))
    have h3 := (Submodule.submoduleOfEquivOfLe hle).finrank_eq
    unfold homologyDim
    omega
  have sums : ∀ m, ∑ k ∈ Finset.range (m + 1), (-1 : ℤ) ^ k * finrank ℚ (C (k + 1)) =
      ∑ k ∈ Finset.range (m + 1), (-1 : ℤ) ^ k * homologyDim (d (k + 1)) (d k) +
      (-1) ^ m * finrank ℚ (LinearMap.range (d (m + 1))) := by
    intro m
    induction m with
    | zero => simp [step 0, h0]
    | succ m ih =>
      rw [Finset.sum_range_succ, ih, Finset.sum_range_succ _ (m + 1), step (m + 1), pow_succ]
      ring
  rw [sums n, hn]
  simp
```
:::
