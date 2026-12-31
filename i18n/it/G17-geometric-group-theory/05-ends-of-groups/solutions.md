---
title: Soluzioni
source: content/G17-geometric-group-theory/05-ends-of-groups/solutions.md
source_hash: "7a40b9a5"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:gend-opening
1. Due. Un lato ha lunghezza $1$ oppure $3$, quindi nessun lato salta oltre $\{ 0, 1, 2 \}$. I numeri maggiori di $2$ sono collegati a passi di $1$, e così anche i numeri minori di $0$.
2. Due. Ogni vertice appartiene a un triangolo e a un lato $c$. Una componente contiene gli altri due vertici del triangolo e l'altra contiene l'estremo del lato $c$.
3. Per esempio, togli tutti i vicini dei punti $(0, 0)$, $(10, 0)$, $(20, 0)$ e $(30, 0)$. I quattro punti diventano componenti, e il resto è connesso.
:::

::: answer chk:gend-graph
1. L'insieme $K$ che contiene solo il centro lascia infinite componenti, e tutte sono finite. Quindi un insieme infinito $C \setminus K$ può non contenere una componente infinita. Questo passo usa che ci sono solo un numero finito di componenti.
2. L'applicazione $f(x) = 2x$. I vicini vanno in punti con distanza $2$. L'applicazione $f_*$ è l'identità sulle due estremità.
:::

::: answer chk:gend-number
1. $F_2 \times \mathbb{Z}$ ha un'estremità per la @prop:gend-product. $F_2 \times \mathbb{Z}/2$ contiene $F_2$ con indice $2$, quindi ha infinite estremità.
2. L'insieme $K$ sta in una componente di $X \setminus gK$. Ce ne vogliono altre due per le due nuove estremità $\eta_1$ e $\eta_2$. Se ci sono solo due componenti infinite, allora resta una nuova estremità, e può essere $\varepsilon$.
3. Tre: due passi dell'uomo verso sinistra, e poi accende la lampadina al posto $3$. I posti $5, 4, 3$ sono maggiori di $2$, quindi il cammino resta fuori da $K_2$. L'uomo ha bisogno di almeno due passi e una lampadina cambia, quindi non esiste un cammino più breve.
4. Tutti e due i grafi sono quasi-isometrici a $F_2$ (@prop:qiso-trees). Quindi per il @thm:gend-invariant e il @thm:gend-number tutti e due gli spazi sono insiemi di Cantor, e sono omeomorfi.
:::

::: answer chk:gend-two
1. $hA = \{ (n, i) : n \geq 6 \}$, quindi $\varphi(h) = |A \setminus hA| = 5 \cdot 2 = 10$.
2. $H$ è costituito dalle traslazioni $x \mapsto x + n$, poiché le riflessioni scambiano le due estremità. Per i generatori $x \mapsto -x$ e $x \mapsto 1 - x$ il grafo di Cayley è una retta, e $x \mapsto x + 1$ la sposta di due passi. Quindi $\varphi(x \mapsto x + n) = 2n$ per una scelta di $\varepsilon^+$, e $-2n$ per l'altra scelta.
3. Sì, per esempio $\mathbb{Z} \times (\mathbb{Z}/2)^3$. Non può contenere $\mathbb{Z}^2$. Se $\langle g \rangle$ ha indice finito in $G$, allora $\langle g \rangle \cap \mathbb{Z}^2$ ha indice finito in $\mathbb{Z}^2$. Ma un sottogruppo ciclico di $\mathbb{Z}^2$ ha indice infinito.
:::

::: answer chk:gend-cuts
1. Sì, tutte e due le sponde sono infiniti. Il bordo ha cinque lati: da $-1$ a $0$, da $-1$ a $1$, da $-2$ a $-1$, da $-2$ a $-3$ e da $-2$ a $-4$. Il lato da $-2$ a $0$ è interno all'insieme.
2. $k = 5$. Le cinque rette $\{ (n, i) : n \in \mathbb{Z} \}$ non hanno un lato in comune, e ognuna ha un lato nel bordo di ogni taglio. Il taglio $\{ n \geq 0 \}$ ha cinque lati di bordo.
3. L'insieme degli elementi la cui parola ridotta inizia con $a$, e il suo complementare.
:::

::: answer chk:gend-nested
1. Il primo insieme $A$ ha i lati di bordo da $-1$ a $0$ e due a $-3$, e il secondo insieme $B$ ne ha uno, quindi tutti e due sono tagli. Gli angoli sono $A \cap B = \{ x \geq 0 \}$, $A \cap B^* = \{ -3 \}$, $A^* \cap B = \{ -1 \}$ e $A^* \cap B^*$ con i numeri $-2$ e $x \leq -4$. Nessuno è vuoto. I due angoli con un punto sono finiti.
2. $A \cap B^* = \emptyset$. Qui $A \cap B = A$ e $A \cup B = B$, quindi c'è uguaglianza.
3. Usa che $B$ e $B^*$ sono connessi (@prop:gend-connected-sides). Anche la finitezza nel @lem:gend-finitely-many richiede questa proprietà.
:::

::: answer chk:gend-tree
1. Due tagli: $C = \{ x \geq 0 \}$ e $D = \{ x \leq 0 \}$. Si ha $C^* = \{ x \leq -1 \} \subsetneq D$, e non c'è nulla in mezzo. Quindi il vertice dell'albero è il numero $0$ con un lato su ogni sponda.
2. Tutti i vertici hanno valenza $2$. I tagli stretti sono le sponde dei singoli lati della retta, e $A$ dà i lati $c$. Quindi $T$ è una retta, e così anche $T'$.
3. Un gruppo finito che agisce su un albero senza inversioni fissa un vertice. Il Capitolo 6 dimostra questo. Qui puoi vederlo direttamente. I lati formano un'orbita, quindi l'albero è finito. Togli tutte le foglie, più e più volte, finché non resta un vertice o un lato. Il gruppo lo fissa, e senza inversioni fissa un vertice.
:::

::: answer chk:gend-computing
1. $c(5) \leq 4$. Non sappiamo niente sul numero di estremità. Le parti possono unirsi per un $R$ più grande, e ci possono essere più componenti fuori da una palla più grande.
2. Dimostra $c(n) \leq 1$ per questo $n$. Per una palla più grande ci possono essere più componenti. Per $\mathbb{Z}$ con i generatori $1$ e $2$ niente si spezza se togli il punto $0$, ma ci sono due estremità.
3. $n = 2$ e ogni numero più grande, poiché le uniche due estremità sono separate da un taglio stretto.
:::

## Esercizi

::: solution exr:gend-comb
Sia $B_n$ l'insieme dei vertici $(m, j)$ con $m, j \leq n$. Fuori da $B_n$ ci sono queste componenti: per ogni $m \leq n$ il resto $T_m = \{ (m, j) : j > n \}$ di un dente, e l'insieme $R_n$ di tutti i vertici con $m > n$, che è connesso lungo la riga $j = 0$. Tutte sono infinite. Ogni insieme finito si trova in qualche $B_n$, quindi un'estremità è una successione decrescente di queste componenti. Se una di queste è il resto del dente $m$, allora anche quelle successive lo sono. Questo dà un'estremità $\tau_m$ per ogni $m \geq 0$. Altrimenti la successione è $R_0 \supseteq R_1 \supseteq \cdots$, e questa è un'estremità aggiuntiva $\sigma$.

L'insieme $U(B_n, T_m) = \{ \tau_m \}$ è aperto per $m \leq n$, quindi ogni $\tau_m$ è isolata. L'insieme $U(B_n, R_n)$ è formato da $\sigma$ e da tutte le $\tau_m$ con $m > n$. Quindi $\sigma$ non è isolata, e $\tau_m \to \sigma$ per $m \to \infty$. Lo spazio delle estremità è omeomorfo a $\{ 0 \} \cup \{ \frac1n : n \geq 1 \}$.
:::

::: solution exr:gend-prism
Prendi i generatori $(1, 0)$ e $(0, 1)$, e sia $K_n = \{ (x, i) : |x| \leq n \}$. Nessun lato unisce un punto con $x > n$ a un punto con $x < -n$. I punti con $x > n$ sono connessi: cambia prima $i$ e poi $x$. Lo stesso vale per $x < -n$. Quindi $X \setminus K_n$ ha due componenti, e tutte e due sono infinite.

Ogni insieme finito $K$ si trova in qualche $K_n$. Ogni componente infinita di $X \setminus K$ contiene punti fuori da $K_n$, quindi contiene una delle due componenti di $X \setminus K_n$. Quindi $K$ non lascia mai più di due componenti infinite. Le successioni di componenti fuori da $K_0, K_1, \dots$ sono le due scelte costanti della sponda, quindi ci sono due estremità.
:::

::: solution exr:gend-free-parts
Il grafo è l'albero $T_{2r}$. Sia $g$ di lunghezza $n + 1$, e sia $W_g$ l'insieme degli elementi la cui parola ridotta inizia con la parola ridotta di $g$. Ogni elemento di lunghezza maggiore di $n$ appartiene a esattamente un $W_g$. L'insieme $W_g$ è connesso, poiché puoi eliminare l'ultima lettera di una parola più lunga e restare in $W_g$. Un lato che lascia $W_g$ termina nell'elemento con la parola ridotta di $g$ senza la sua ultima lettera, e questo ha lunghezza $n$. Quindi gli insiemi $W_g$ sono le componenti. Ci sono $2r$ scelte per la prima lettera e $2r - 1$ per ognuna delle successive $n$ lettere. Quindi il numero è $2r(2r - 1)^n$, e tutte le componenti sono infinite. Per $r = 2$ è $4 \cdot 3^n$. Se eliminiamo solo i vertici di lunghezza minore di $n$ con $n \geq 1$, eliminiamo la palla $B(n - 1)$. Quindi il numero è $2r(2r - 1)^{n - 1}$.
:::

::: solution exr:gend-ladder
Scegli $n$ tale che tutti gli estremi dei lati di $\partial A$ abbiano $|x| \leq n$. Gli insiemi $\{ x > n \}$ e $\{ x < -n \}$ sono connessi, quindi ognuno di essi sta in $A$ o in $A^*$. Si trovano su sponde diverse, altrimenti una sponda sarebbe finito. Ognuna delle due guide va da un insieme all'altro. Quindi ogni guida ha almeno un lato in $\partial A$, e $|\partial A| \geq 2$. Se anche un piolo sta in $\partial A$, allora $|\partial A| \geq 3$. Ma $\{ x \geq 0 \}$ ha solo due lati di bordo, quindi $A$ non è stretto.

Sia $A$ stretto. Allora nessun piolo sta in $\partial A$, e ogni guida ha esattamente un lato in $\partial A$. Sostituendo $A$ con $A^*$, se necessario, $\{ x > n \} \subseteq A$. Allora $A$ è formato dai punti $(x, 0)$ con $x \geq n_0$ e $(x, 1)$ con $x \geq n_1$. Nessun piolo lascia $A$, quindi $n_0 = n_1$. I tagli stretti sono gli insiemi $\{ x \geq n \}$ e i loro complementari.
:::

::: solution exr:gend-finite-normal
La proiezione $G \to G/N$ è una quasi-isometria per la @prop:qiso-first. Quindi per il @thm:gend-invariant induce un omeomorfismo degli spazi delle estremità.

Sia $n \in N$ e sia $M$ la lunghezza massima di un elemento di $N$. La metrica delle parole non cambia per moltiplicazione a sinistra, quindi
$$ d(g, ng) = |g^{-1}ng| \leq M \quad \text{per ogni } g \in G , $$
poiché $g^{-1}ng \in N$. Quindi l'applicazione $f(g) = ng$ ha distanza limitata dall'identità. Nella dimostrazione del @thm:gend-invariant abbiamo visto che due applicazioni così danno la stessa applicazione tra le estremità. Quindi $n\varepsilon = f_*(\varepsilon) = \varepsilon$ per ogni estremità $\varepsilon$.
:::

::: solution exr:gend-no-group
Prendi la retta $\mathbb{Z}$, e per ogni $n \neq 0$ attacca un cammino con $|n|$ lati al vertice $n$. Fuori dall'insieme finito di tutti i punti che appartengono a $-n, \dots, n$ e ai loro cammini ci sono due componenti. Quindi il grafo ha due estremità.

Il vertice $n \neq 0$ della retta ha valenza $3$. L'estremo libero del suo cammino ha valenza $1$, e tutti gli altri vertici hanno valenza $2$. Un automorfismo conserva le valenze e le distanze. Quindi per un vertice di valenza $1$ conserva la distanza dal vertice di valenza $3$ più vicino. Per l'estremo del cammino in $n$ questa distanza è $|n|$. Quindi gli estremi dei cammini in $1, 2, 3, \dots$ stanno in orbite diverse per ogni gruppo che agisce.
:::

::: solution exr:gend-torsion
Se $G$ ha due estremità, allora per il @thm:gend-two contiene un elemento di ordine infinito. Quindi un gruppo infinito in cui ogni elemento ha ordine finito non ha due estremità.

$G$ abbia due estremità, e sia $H$ il sottogruppo degli elementi che fissano tutte e due le estremità. Se $H = G$, allora per la dimostrazione del @thm:gend-two gli elementi di ordine finito formano il sottogruppo $N$. Sia $H \neq G$. La dimostrazione mostra che ogni $x \in G \setminus H$ soddisfa $x^2 \in N$, quindi $x$ ha ordine finito. Sia $g \in H$ un elemento di ordine infinito e $x \in G \setminus H$. Allora $gx \notin H$, quindi $gx$ e $x^{-1}$ hanno ordine finito. Ma il loro prodotto $g$ no. Quindi gli elementi di ordine finito non formano un sottogruppo.
:::

::: solution exr:gend-hyperbolic-plane
Fissa un punto $0$. Ogni insieme limitato $K$ sta in un disco di qualche raggio $r$ attorno a $0$. Siano $p$ e $q$ punti con distanze $s \geq s' > r$ da $0$. Vai da $q$ lungo la geodetica da $0$ per $q$, allontanandoti da $0$, fino alla distanza $s$. Poi vai lungo la circonferenza di raggio $s$ attorno a $0$ fino a $p$. La circonferenza è un cammino, poiché è l'immagine dell'applicazione continua che manda un angolo nel punto alla distanza $s$ in quella direzione. L'intero cammino resta fuori dal disco. Quindi l'esterno del disco è connesso per lati. Ogni componente non limitata di $\mathbb{H}^2 \setminus K$ contiene un punto fuori dal disco, quindi contiene tutto l'esterno. Quindi c'è una sola componente così per ogni $K$, e $\mathbb{H}^2$ ha un'estremità.
:::

::: solution exr:gend-bs
La coppia $(k, d)$ è l'applicazione $u \mapsto 2^ku + d$ con $d \in \mathbb{Z}[\frac12]$. I lati in $(k, d)$ vanno in $(k \pm 1, d)$ e in $(k, d \pm 2^k)$. Gli insiemi $Q_n$ sono finiti, e ogni insieme finito sta in uno di essi. Mostriamo che l'esterno di $Q_n$ è connesso. Allora ogni componente infinita di $X \setminus K$ con $K \subseteq Q_n$ contiene tutto l'esterno, e c'è un'estremità.

Chiama $d$ *libero* se $|d| > n$ oppure $2^nd \notin \mathbb{Z}$. Se $d$ è libero, allora $(k, d)$ è fuori da $Q_n$ per ogni $k$, e possiamo cambiare $k$ a piacere.

*Ogni punto fuori da $Q_n$ è unito a un punto con $k = n + 1$.* Se $d$ è libero o $k > n$, cambiamo $k$ in $n + 1$. Il caso rimanente è $k < -n$. Tutti i punti con questo $k$ sono fuori da $Q_n$. Cambiamo $d$ a passi di $2^k$ finché non è maggiore di $n$. Ora è libero.

*Ogni punto $(n + 1, d)$ è unito a $(n + 1, n + 1)$.* Tutti i punti con $k = n + 1$ sono fuori da $Q_n$. Aggiungi $2^{n+1}$ a $d$ finché $d > n$, così che sia libero. Scegli $j > n$ con $2^jd \in \mathbb{Z}$, e vai in $(-j, d)$. Tutti i punti con $k = -j$ sono fuori da $Q_n$. La differenza tra $d$ e $n + 1$ è un multiplo di $2^{-j}$, quindi possiamo andare in $(-j, n + 1)$. Il numero $n + 1$ è libero, e saliamo fino a $(n + 1, n + 1)$.
:::

::: solution exr:gend-free-product
Possiamo supporre $|G_2| \geq 3$. Scegli $a \in G_1 \setminus \{ 1 \}$ e due elementi distinti $b, b' \in G_2 \setminus \{ 1 \}$. Prendi l'unione degli insiemi finiti di generatori di $G_1$ e $G_2$ come generatori. Ogni elemento di $G_1 * G_2$ ha una forma ridotta, un prodotto di elementi non banali che provengono a turno da $G_1$ e $G_2$. Li chiamiamo sillabe.

Sia $W$ l'insieme degli elementi la cui forma ridotta inizia con una sillaba di $G_1$. La moltiplicazione a destra per un generatore cambia, elimina o aggiunge solo l'ultima sillaba. Quindi un lato che lascia $W$ termina in $1$. Segue che ogni lato che lascia $bW$ termina in $b$, e ogni lato che lascia $b'W$ termina in $b'$. Gli elementi di $bW$ hanno prima sillaba $b$ e almeno due sillabe, e analogamente per $b'$. Quindi $W$, $bW$ e $b'W$ sono disgiunti, e non contengono $1, b, b'$. Sono infiniti, poiché $W$ contiene $a, aba, ababa, \dots$.

Sia $K = \{ 1, b, b' \}$. Nessun lato di $X \setminus K$ lascia uno dei tre insiemi, quindi ognuno è un'unione di componenti di $X \setminus K$. Ci sono solo un numero finito di componenti, quindi ognuno dei tre insiemi ne contiene una infinita. Quindi ci sono almeno tre estremità, e per il @thm:gend-number ce ne sono infinite.
:::

::: solution exr:gend-normal
Scegli un insieme finito di generatori di $G$ che contenga un insieme finito di generatori di $N$. Il numero di estremità non dipende da questa scelta. Una classe laterale $gN$ è connessa, poiché puoi andare da $gn$ a ogni $gn'$ con i generatori di $N$. Poiché $N$ è normale, $gN = Ng$.

Sia $K$ un insieme finito di vertici. Chiamiamo una classe laterale *libera* se non incontra $K$. Ci sono infinite classi laterali, e solo un numero finito di esse non è libero.

Siano $g, h \in G$, e sia $\pi$ un cammino da $g$ a $h$. Per $n \in N$ il cammino $n\pi$ va da $ng \in gN$ a $nh \in hN$. Il gruppo agisce liberamente sui vertici, quindi ogni coppia di un vertice di $\pi$ e un punto di $K$ esclude al più un $n$. Quindi $n\pi$ evita $K$ per tutti tranne un numero finito di $n \in N$. Usiamo questo due volte.

- Siano $gN$ e $hN$ libere. $N$ è infinito, quindi esiste un $n$ tale che $n\pi$ evita $K$. Quindi le due classi laterali stanno nella stessa componente di $X \setminus K$. Quindi tutte le classi laterali libere stanno in una componente $D$.
- Sia $gN$ una classe laterale non libera, e sia $hN$ libera. Allora tutti tranne un numero finito di punti $ng$ di $gN$ sono uniti a $hN$ fuori da $K$. Quindi stanno in $D$.

Una componente di $X \setminus K$ diversa da $D$ non contiene punti di alcuna classe laterale libera e solo un numero finito di punti di ognuna delle altre, che sono in numero finito. Quindi è finita, e $D$ è l'unica componente infinita. Questo vale per ogni $K$, quindi $G$ ha un'estremità.
:::

::: solution exr:gend-dunwoody
In questa soluzione chiamiamo $A$ un *taglio spesso* se $\partial A$ è finito e sia $A$ che $A^*$ contengono un raggio. Sia $k$ il numero minimo di lati nel bordo di un taglio spesso, e chiamiamo *stretti* i tagli spessi con $k$ lati di bordo. Scorriamo le Sezioni 5.5-5.7 e sostituiamo «è infinito» con «contiene un raggio». L'osservazione che serve è questa. Se $B$ ha bordo finito e un insieme $P$ contiene un raggio, allora $P \cap B$ oppure $P \cap B^*$ contiene un raggio. Infatti il raggio usa ogni lato di $\partial B$ al più una volta, quindi da un certo punto in poi resta su una sponda di $B$.

*Sponde connesse.* Sia $A$ stretto. Senza i lati di $\partial A$ l'insieme $A$ si spezza in componenti, e ognuna ha un lato di $\partial A$ nel proprio bordo. Un raggio in $A$ sta in una componente $D$. Il complementare di $D$ contiene $A^*$, quindi contiene un raggio, e $D$ è un taglio spesso. Se ci fosse una seconda componente, allora $|\partial D| < |\partial A| = k$, il che è falso. Quindi $A$ è connesso, e così anche $A^*$.

*Un numero finito di tagli.* La dimostrazione del @lem:gend-finitely-many usa solo che il grafo è connesso. Quindi ogni lato sta nel bordo solo di un numero finito di tagli stretti.

*Angoli.* La parte 1 del @lem:gend-corners vale per tutti gli insiemi con bordo finito. Siano $A$ e $B$ stretti. Per l'osservazione fondamentale con $P = A$ e $P = A^*$, e con $A$ e $B$ scambiati, un angolo senza raggio ha due angoli vicini che contengono un raggio. Questi due sono opposti. Quindi c'è sempre una coppia di angoli opposti che contengono tutti e due un raggio. Siano $C$ e $D$ una coppia così. Allora $C^* \supseteq D$ e $D^* \supseteq C$, quindi tutti e due sono tagli spessi. Per la parte 1 i loro bordi hanno insieme al più $2k$ lati, quindi tutti e due sono stretti.

*Intersezioni.* Sia $m(A)$ il numero di tagli stretti che incontrano $A$. Esiste un insieme finito e connesso $K$ che contiene gli estremi dei lati di $\partial A$. Come nel @thm:gend-nested, ogni taglio stretto che incontra $A$ ha un lato di bordo tra due vertici di $K$. Ci sono solo un numero finito di questi lati, quindi $m(A)$ è finito. Il confronto delle intersezioni nella parte 2 usa solo che tutti i tagli, e $C$ e $D$, sono non vuoti. Quindi l'@eq:gend-crossings vale, e due qualsiasi tagli stretti con il minimo $m(A)$ sono annidati. Se $A$ è uno di essi e $g$ è un automorfismo, allora lo è anche $gA$. Quindi $A$ è annidato con ogni $gA$.

*L'albero.* Sia $\mathcal{E}$ l'insieme di tutti i $gA$ e $gA^*$ per gli automorfismi $g$ di $X$. Questi tagli sono a due a due annidati. Se $C \subseteq E \subseteq D$ in $\mathcal{E}$, allora un cammino da $C$ a $D^*$ contiene un lato di $\partial E$. Quindi ci sono solo un numero finito di $E$ così per $C$ e $D$ dati. Quindi $\mathcal{E}$ ha le tre proprietà della Sezione 5.7. La dimostrazione della @prop:gend-structure-tree usa solo queste e che gli elementi di $\mathcal{E}$ e i loro complementari sono non vuoti. Quindi $T(\mathcal{E})$ è un albero. Gli automorfismi agiscono su di esso con $g[C] = [gC]$, e i lati formano un'orbita.
:::

::: solution exr:gend-extra-generator
Il programma `Cuts` della Sezione 5.8 non trova alcun insieme con uno o due lati di bordo attraverso i lati in $1$. Per tre lati trova, a meno di complementari, un insieme attraverso i lati da $1$ a $c$ e a $cu$, e un insieme attraverso il lato da $1$ a $u^{-1}c$. Non trova alcun insieme attraverso i lati da $1$ a $u$ e a $u^{-1}$. Il primo insieme ha i lati di bordo $\{ 1, c \}$, $\{ 1, cu \}$ e $\{ u, c \}$.

Ora la dimostrazione per il grafo infinito $X$. Il *triangolo* in $g$ è $\{ g, gu, gu^{-1} \}$. Ogni vertice $g$ dà due triangoli vicini, quello in $g$ e quello in $gc$. Tre lati li uniscono: da $g$ a $gc$, da $g$ a $gcu$, e da $gu$ a $gc$. L'ultimo appartiene al generatore $cu$, poiché $gc \cdot cu = gu$. Per $gc$ al posto di $g$ questi sono gli stessi tre lati. Non ci sono altri lati tra triangoli diversi. I triangoli con queste coppie di vicini formano l'albero $T_3$, come per i generatori $c$ e $u$.

Sia $A$ un taglio di $X$.

- *Nessun triangolo ha punti su tutte e due le sponde.* Allora $A$ è unione di triangoli e ci sono triangoli contigui su sponde diverse. Tutti e tre i lati tra loro appartengono a $\partial A$. Quindi $|\partial A| \geq 3$. Se vale l'uguaglianza, allora solo una coppia di triangoli contigui sta su sponde diverse. Quindi $A$ è una delle due sponde di questo punto dell'albero.
- *Un triangolo ha punti su tutte e due le sponde.* Allora due suoi lati appartengono a $\partial A$. Uno dei suoi punti, diciamo $v$, sta su una sponda e gli altri due stanno sull'altra sponda. Il cammino da $v$ per $vc$ fino a $vu$ e il cammino da $vu^{-1}$ per $vu^{-1}c$ fino a $v$ collegano $v$ agli altri due punti. Non hanno un lato in comune e non usano nessun lato del triangolo, quindi ognuno contiene un lato di $\partial A$. Quindi $|\partial A| \geq 4$.

Quindi $k = 3$, e i tagli stretti sono le sponde dei posti tra due triangoli vicini. Sono gli stessi insiemi dei tagli stretti per i generatori $c$ e $u$, anche se ora $k$ è $3$ e non $1$. Sono annidati, e l'albero strutturale non cambia.
:::

::: solution exr:gend-lean-corners
Mathlib ha le coppie di vertici adiacenti $(x, y)$ con $x \in A$ e $y \in B$ come `G.interedges A B`. Quindi $|\partial A|$ è il numero di elementi di `G.interedges A Aᶜ`. Il primo teorema lo scrive come somma su tutte le coppie di vertici con termini $0$ e $1$. Allora basta confrontare i termini per ogni coppia, e questo è un elenco di $32$ casi.

```lean
open Finset

theorem card_boundary {V : Type*} [Fintype V] [DecidableEq V]
    (G : SimpleGraph V) [DecidableRel G.Adj] (A : Finset V) :
    #(G.interedges A Aᶜ) = ∑ p : V × V,
      if p.1 ∈ A ∧ p.2 ∉ A ∧ G.Adj p.1 p.2 then 1 else 0 := by
  rw [← card_filter]
  congr 1
  ext p
  simp [SimpleGraph.mem_interedges_iff]

theorem card_boundary_corners {V : Type*} [Fintype V] [DecidableEq V]
    (G : SimpleGraph V) [DecidableRel G.Adj] (A B : Finset V) :
    #(G.interedges (A ∩ B) (A ∩ B)ᶜ) + #(G.interedges (A ∪ B) (A ∪ B)ᶜ)
      ≤ #(G.interedges A Aᶜ) + #(G.interedges B Bᶜ) := by
  simp only [card_boundary, ← sum_add_distrib]
  refine sum_le_sum fun p _ => ?_
  by_cases h₁ : p.1 ∈ A <;> by_cases h₂ : p.1 ∈ B <;>
    by_cases h₃ : p.2 ∈ A <;> by_cases h₄ : p.2 ∈ B <;>
    by_cases h₅ : G.Adj p.1 p.2 <;> simp [h₁, h₂, h₃, h₄, h₅]
```
:::
